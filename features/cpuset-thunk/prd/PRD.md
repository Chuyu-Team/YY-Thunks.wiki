# CpuSet 系列 API Thunk 支持 PRD

| 字段 | 内容 |
| --- | --- |
| 文档编号 | PRD-CPUSET-THUNK |
| 版本 | v1.1 |
| 状态 | 评审中 |
| 负责人 | YY-Thunks 维护者 |
| 评审人 | 待指定 |
| 来源 | 本地提交 `b920d2f CpuSet支持的PR`（父提交 `2b0711f`） |
| 最后更新时间 | 2026-11-06 15:51:15 |
| 关联链接 | `docs/features/cpuset-thunk/SDD-status.md` |

---

## 1. 背景与目标

### 1.1 背景

Windows 10 起系统引入 **CPU Set（CpuSet）** 调度抽象，允许进程与线程把自己的调度偏好表达为「一组不透明的 CpuSet Id」，而不再局限于传统的 `KAFFINITY` 位掩码。相关 API 位于 `api-ms-win-core-processthreads-l1-1-3.dll`，在 Windows 10.0.10240 的 `kernel32` / `kernelbase` 中均已导出。

YY-Thunks 的定位是为旧系统补上「缺失时」的 API Fallback，让使用现代 API 的程序能在 Windows XP / Vista / 7 / 8 / 8.1 等旧系统上正常加载并运行。目前仓库尚未覆盖 CpuSet 这一族 API，使用方一旦调用就会在旧系统上因缺失导出而加载失败。

### 1.2 现状（PR 已提交的内容）

本地提交 `b920d2f` 新增 5 个 thunk 及其单元测试：

| API | 栈字节 | PR 中的版本守卫 | 真实最低版本 |
| --- | --- | --- | --- |
| `GetProcessDefaultCpuSets` | 16 | `__WindowsNT10_14393` | 10.0.10240 |
| `SetProcessDefaultCpuSets` | 12 | `__WindowsNT10_14393` | 10.0.10240 |
| `GetThreadSelectedCpuSets` | 16 | `__WindowsNT10_14393` | 10.0.10240 |
| `SetThreadSelectedCpuSets` | 12 | `__WindowsNT10_14393` | 10.0.10240 |
| `GetSystemCpuSetInformation` | 20 | `__WindowsNT10_16299` | 10.0.10240 |

变更规模：5 个文件、828 行新增（`ThunksList.md` +5、`api-ms-win-core-processthreads.hpp` +523、单元测试 +296、工程文件登记各 1~3 行）。

### 1.3 目标

1. 让 5 个 CpuSet API 在 Windows XP ~ 8.1 上可链接、可运行，不再因缺少导出而加载失败。
2. Fallback 行为**尽可能贴近原生语义**，尤其是两阶段查询模式、清除语义、错误码可区分度。
3. 保持 YY-Thunks 既有工程约定（thunk 布局、跨 thunk 直接调用、SAL、命名风格、单元测试守卫）。
4. 修正 PR 中已确认的 5 个阻塞级正确性缺陷。

### 1.4 非目标

1. **不**在旧系统上真正实现 CPU Set 调度。旧系统内核没有该能力，Fallback 一律基于亲和性模拟。
2. **不**追求跨处理器组（Processor Group > 0）的完整支持。`KAFFINITY` 位宽限制使得跨组集合无法等价表达。
3. **不**在本 PR 中改造 `api-ms-win-core-sysinfo.hpp` / `api-ms-win-core-systemtopology.hpp` 的既有 thunk。
4. **不**新增 NuGet 包、构建配置或对外导出符号。

---

## 2. 问题定义

### 2.1 要解决的核心问题

旧系统没有 CpuSet 概念。若 `GetProcessDefaultCpuSets` 等 5 个 API 在旧系统上缺失导出，则任何静态引用它们程序都**加载失败**（不是调用失败）。YY-Thunks 需要在链接期为这些符号提供本地实现。

### 2.2 当前痛点

PR 已提交但存在阻塞级正确性缺陷，若直接合入会造成：

1. **`GetSystemCpuSetInformation` fallback 恒返回 0 条记录**（P0-1），调用方无法枚举任何 CpuSet。
2. **两阶段查询语义反了**（P0-2），按原生契约编写的调用方会陷入死循环。
3. **`Process` 参数被误用为集合过滤器**（P0-3），进程被限制亲和性时结果缺失。
4. **亲和性与 CpuSet 两个维度被混为一谈**（P0-4），方案 B 明确接受这一错位，但必须在文档中显式声明。
5. **非法 Id 错误码不可区分**（P0-5），调用方无法判断是「Id 非法」还是「跨组不支持」。

### 2.3 影响范围

| 维度 | 影响 |
| --- | --- |
| 受影响文件 | `src/Thunks/api-ms-win-core-processthreads.hpp`、`ThunksList.md`、单元测试 `.cpp` / `.vcxproj` / `.vcxproj.filters` |
| 受影响 API | 5 个 CpuSet API |
| 受影响平台 | Windows XP / Vista / 7 / 8 / 8.1（x86 / x64 / ARM64） |
| 受影响调用方 | 使用 CpuSet 做线程调度绑核的现代应用 |
| 不涉及 | 构建系统、NuGet 打包、ABI 兼容性 |

---

## 3. 使用场景 / 用户故事

### 3.1 用户故事 1：两阶段查询 CpuSet 列表

> 作为一个使用 CpuSet 做绑核的应用开发者，我想先查询需要多少条记录、再分配缓冲区获取 Id 列表，这样我不用猜缓冲区大小。

**验收**：`GetProcessDefaultCpuSets(h, NULL, 0, &n)` 在集合非空时返回 `FALSE` + `ERROR_INSUFFICIENT_BUFFER` + `n = 所需数`；分配 `n` 个 `ULONG` 后再次调用返回 `TRUE` + `got = n`。

### 3.2 用户故事 2：设置并读回保持一致

> 作为一个开发者，我设置了一组 CpuSet 后，想知道当前生效的是哪一组。

**验收**：`SetProcessDefaultCpuSets(h, ids, n)` 返回 `TRUE` 后，`GetProcessDefaultCpuSets(h, buf, n, &got)` 返回 `TRUE` 且 `got = n`，`buf` 内容与输入一致（顺序不保证）。

### 3.3 用户故事 3：清除已设置的 CpuSet

> 作为一个开发者，我想把 CpuSet 选择恢复成「未设置」状态。

**验收**：`SetProcessDefaultCpuSets(h, ids, 0)`（`ids` 为非空指针）与 `SetProcessDefaultCpuSets(h, NULL, 0)` 均返回 `TRUE`，随后 `GetProcessDefaultCpuSets(h, NULL, 0, &n)` 返回 `TRUE` + `n = 0`。

### 3.4 用户故事 4：枚举系统 CpuSet 拓扑

> 作为一个开发者，我想枚举系统上所有 CpuSet 及其组号、逻辑处理器编号、核心编号、效率等级，用来做拓扑感知的调度规划。

**验收**：`GetSystemCpuSetInformation(NULL, 0, &len, NULL, 0)` 返回 `FALSE` + `ERROR_INSUFFICIENT_BUFFER` + `len = 记录数 × sizeof(SYSTEM_CPU_SET_INFORMATION)`；分配后调用返回 `TRUE` 且每条记录 `Size` 字段可正确遍历。

### 3.5 用户故事 5：明确的失败语义

> 作为一个开发者，当我传入跨越处理器组的 CpuSet 集合，或传入不存在的 Id 时，我希望拿到可区分的错误码。

**验收**：跨组集合返回 `ERROR_CALL_NOT_IMPLEMENTED`；不存在的 Id 返回 `ERROR_INVALID_CPU_SET`（813）。

---

## 4. 功能需求

### 4.1 主功能

| 编号 | 功能 | 说明 |
| --- | --- | --- |
| F-01 | `GetProcessDefaultCpuSets` thunk | 查询进程默认 CpuSet 集合；按 `GetProcessAffinityMask` 模拟 |
| F-02 | `SetProcessDefaultCpuSets` thunk | 设置进程默认 CpuSet 集合；按 `SetProcessAffinityMask` 模拟 |
| F-03 | `GetThreadSelectedCpuSets` thunk | 查询线程选中的 CpuSet 集合；按 `GetThreadGroupAffinity` 模拟 |
| F-04 | `SetThreadSelectedCpuSets` thunk | 设置线程选中的 CpuSet 集合；按 `SetThreadGroupAffinity` / `SetThreadAffinityMask` 模拟 |
| F-05 | `GetSystemCpuSetInformation` thunk | 枚举系统 CpuSet 拓扑；按「一个逻辑处理器 = 一个 CpuSet」模拟 |

### 4.2 辅助功能

| 编号 | 功能 | 说明 |
| --- | --- | --- |
| F-06 | CpuSet Id ↔ 亲和性掩码映射 | Id = 组号 × 掩码位宽 + 组内位序；提供双向转换辅助函数 |
| F-07 | 拓扑枚举辅助 | 优先用 `GetLogicalProcessorInformationEx`，XP 退化到 `GetSystemInfo` |
| F-08 | `ERROR_INVALID_CPU_SET` 常量 | SDK 未定义宏，thunk 内自建常量 `813` |
| F-09 | `__WarningMessage__` 编译期提示 | 每个无法完全等价的分支均需提示差异 |

### 4.3 两阶段查询语义（强制）

**这是本 PR 最核心的兼容性契约**，必须严格对齐原生实测行为：

| 调用形态 | 集合为空 | 集合非空 |
| --- | --- | --- |
| `Get*(h, NULL, 0, &n)` | `TRUE`, `n = 0`, `LastError` 不变 | `FALSE`, `LastError = ERROR_INSUFFICIENT_BUFFER (122)`, `n = 所需数` |
| `Get*(h, buf, 恰好够, &n)` | — | `TRUE`, `n = 记录数` |
| `Get*(h, buf, 不足, &n)` | — | `FALSE`, `LastError = 122`, `n = 所需数`（回填所需，不是实际写入） |
| `Get*(h, buf, 超出, &n)` | — | `TRUE`, `n = 记录数` |
| `Get*(h, buf, 0, &n)` | — | `FALSE`, `LastError = 122`, `n = 所需数` |
| `Get*(h, ..., NULL)` | — | `FALSE`, `LastError = ERROR_INVALID_PARAMETER` |

### 4.4 设置与清除语义（强制）

| 调用形态 | 原生行为 | Fallback 要求 |
| --- | --- | --- |
| `Set*(h, NULL, 0)` | `TRUE`，清除 | `TRUE`，清除 |
| `Set*(h, ids, 0)`（`ids` 非空） | `TRUE`，清除 | `TRUE`，清除 |
| `Set*(h, ids, n)` | `TRUE` / `FALSE` | 同左 |
| `Set*(h, NULL, n>0)` | **原生崩溃**（空指针解引用） | 返回 `FALSE` + `ERROR_INVALID_PARAMETER`（不做崩溃复刻） |
| 跨组集合 | `TRUE`（原生支持跨组） | `FALSE` + `ERROR_CALL_NOT_IMPLEMENTED` |
| 超出掩码位宽的 Id | `TRUE`（原生支持） | `FALSE` + `ERROR_INVALID_CPU_SET (813)` |
| 不存在的 Id | `FALSE` + `813` | `FALSE` + `813` |

### 4.5 错误码常量

```cpp
// Windows SDK 未定义该常量，原生 Set*CpuSets 在 Id 非法时返回 813。
static const DWORD ERROR_INVALID_CPU_SET = 813;
```

---

## 5. 非功能需求

### 5.1 兼容性

| 项 | 要求 |
| --- | --- |
| 编译器 | VC6 ~ VS 2026 全部可编译 |
| 运行平台 | Windows XP SP3 ~ Windows 11 |
| 架构 | x86 / x64 / ARM64 |
| 语言特性 | thunk 层禁止 `std::vector`、`strcpy_s` 及 C++11 以上特性；使用项目内部设施 |
| 版本守卫 | 5 个 API 统一使用 `#if (YY_Thunks_Target < __WindowsNT10_10240)` |

### 5.2 性能

| 项 | 要求 |
| --- | --- |
| 堆分配 | thunk 层零堆分配（辅助函数使用栈上固定数组） |
| 栈占用 | 拓扑枚举辅助数组不超过 64 项（`sizeof(KAFFINITY) * 8`） |
| 系统调用次数 | `GetSystemCpuSetInformation` fallback 单次调用最多 2 次系统调用（GLPIEx 探测 + 枚举） |

### 5.3 可靠性

- 所有 `_Out_` 指针参数在写入前必须判空。
- `_puRequiredIdCount` 为 `NULL` 时立即返回 `FALSE` + `ERROR_INVALID_PARAMETER`。
- 拓扑枚举失败时不得返回部分结果。

### 5.4 安全性

- 不得因入参异常（如 `_uCpuSetIdCount` 极大）导致越界写。
- 不得因 `NULL` 指针导致崩溃。
- 不涉及敏感数据、凭据或 PII。

### 5.5 可观测性

- 每个无法完全等价的分支必须有 `__WarningMessage__` 编译期提示。
- 提示内容需说明「模拟方式」与「已知差异」。

### 5.6 单元测试

| 项 | 要求 |
| --- | --- |
| 框架 | MSTest C++（项目既有） |
| 守卫 | 必须使用 `AwaysNullGuard` + `aways_null_try_get_<Api>` 强制走 fallback |
| 覆盖 | 两阶段查询全边界矩阵、清除语义、跨组、非法 Id、`Process` 参数、`CoreIndex`/SMT 归并 |
| 命名 | `TEST_CLASS` 按 API 拆分，测试方法用中文场景名 |

---

## 6. 约束与边界

### 6.1 平台约束

- 旧系统内核无 CpuSet 调度，Fallback 必然是**亲和性模拟**，无法真正等价。
- `KAFFINITY` 位宽即处理器上限：x86 = 32、x64 = 64。超出部分如实报告不支持。

### 6.2 语言/运行时约束

- thunk 层不可使用 STL 容器与 C++11 以上特性。
- 需兼容 VC6，因此不可使用 `auto`（除非项目已有宏）、范围 `for`、`{}` 初始化等。

### 6.3 依赖约束

- 依赖 `api-ms-win-core-sysinfo.hpp` 的 `GetLogicalProcessorInformationEx` thunk（守卫 `< __WindowsNT6_1`）。
- 依赖 `api-ms-win-core-systemtopology.hpp` 的 `GetThreadGroupAffinity` / `SetThreadGroupAffinity` thunk（守卫 `< __WindowsNT6_1`）。
- **直接调用即可，无需动态解析**：`__DEFINE_THUNK` 的声明与实现共用同一 `#if` 守卫，两种状态互补——`Target < 6_1` 时由本项目提供 fallback，`Target >= 6_1` 时最低系统即 Win7/2008 R2 保证 API 真实存在。不存在「thunk 不参与编译且系统也没有该导出」的真空区间。**禁止**用 `GetProcAddress` 自行解析：它看不到本项目的 fallback 实现，会误判为系统不支持（详见 Specs v1.3 §12.3 与 `ARCHITECTURE.md` ADR-005）。

### 6.4 部署约束

- 无新增部署要求。集成方式与现有 YY-Thunks 一致（链接 `YY_Thunks.cpp`）。

---

## 7. 风险与权衡

### 7.1 已识别的阻塞级缺陷（必须修复）

| 编号 | 缺陷 | 影响 | 处置 |
| --- | --- | --- | --- |
| P0-1 | 用 `sizeof(SYSTEM_LOGICAL_PROCESSOR_INFORMATION_EX)`（x86=76 / x64=80）作最小 `Size` 门槛，但实机 `RelationProcessorCore` 记录 `Size` 仅 44/48 | 枚举首条即 `break`，`GetSystemCpuSetInformation` 恒返回 0 条 | 改用 `RTL_SIZEOF_THROUGH_FIELD(..., Processor)`（x86=44 / x64=48） |
| P0-2 | `(NULL, 0)` 两阶段查询语义反了 | 调用方死循环 | 严格对齐 §4.3 矩阵 |
| P0-3 | `Process` 参数被误用为集合过滤器 | 进程亲和性收窄时枚举结果缺失 | 完全忽略 `Process`（实测原生不裁剪） |
| P0-4 | 亲和性与 CpuSet 是两个正交维度 | Fallback 必然错位 | **方案 B：保留亲和性模拟，接受错位并在 `__WarningMessage__` 与文档中显式声明** |
| P0-5 | 非法 Id 返回 `ERROR_NOT_SUPPORTED (50)` | 调用方无法区分「Id 非法」与「跨组不支持」 | 新增 `ERROR_INVALID_CPU_SET = 813` |

### 7.2 设计权衡

| 权衡点 | 选择 | 理由 |
| --- | --- | --- |
| CpuSet Id 编码方案 | `组号 × 掩码位宽 + 位序` | Fallback 内自洽；跨进程不一致，与原生「不透明 Id」语义相符 |
| 跨组集合 | 报告 `ERROR_CALL_NOT_IMPLEMENTED` | 旧接口无法表达；保守失败优于静默截断 |
| 超出掩码位宽的 Id | 报告 `ERROR_INVALID_CPU_SET (813)` | 与原生「Id 非法」语义对齐 |
| `Set*(h, NULL, n>0)` | 返回 `FALSE` 而非复刻崩溃 | 安全优先；调用方传空指针本身就是缺陷 |
| 动态解析 vs 直接调用 | 直接 `::` 调用 | `__DEFINE_THUNK` 的声明与实现守卫互补，不存在真空区间；`GetProcAddress` 看不到本项目 fallback 实现，会误判系统不支持 |
| `AllFlags` 取值 | 见 Specs 待定 | 实机 ALLOCATED=0、PARKED=25，硬编码 ALLOCATED 与实机不符 |

### 7.3 已知限制

1. **维度错位**：`Set*CpuSets` 实际写的是亲和性，`Get*CpuSets` 读的也是亲和性。若调用方同时用亲和性 API 与 CpuSet API，行为会互相干扰（原生两维度正交）。
2. **跨进程 Id 不一致**：Fallback 的 Id 是本地计算的，不同进程枚举结果一致，但与原生 Id 不同；且原生 Id 本身跨进程也不保证稳定。
3. **权限门槛不同**：原生 `SetProcessDefaultCpuSets` 只需 `PROCESS_SET_LIMITED_INFORMATION`，`SetProcessAffinityMask` 需要 `PROCESS_SET_INFORMATION`。Fallback 继承亲和性的更高权限要求。
4. **单组限制**：仅支持组 0。
5. **无 SMT 归并**：原生 `GetSystemCpuSetInformation` 需要按 `CoreIndex` 归并同核心的逻辑处理器；Fallback 是否归并需在 Specs 中确定。

---

## 8. 验收标准

### 8.1 功能验收

| 编号 | 验收项 | 可验证结果 |
| --- | --- | --- |
| AC-01 | 5 个 API 在旧系统可链接 | 设置 `YY_Thunks_Target=__WindowsNT5_1` 编译、链接成功，无未解析符号 |
| AC-02 | 两阶段查询 - 空集合 | `GetProcessDefaultCpuSets(h, NULL, 0, &n)` 返回 `TRUE`，`n = 0` |
| AC-03 | 两阶段查询 - 非空集合 | 设置 1 个 Id 后，`Get(h, NULL, 0, &n)` 返回 `FALSE`，`GetLastError() = 122`，`n = 1` |
| AC-04 | 两阶段查询 - 缓冲区恰好 | `Get(h, buf, 1, &got)` 返回 `TRUE`，`got = 1` |
| AC-05 | 两阶段查询 - 缓冲区不足 | `Get(h, buf, 0, &got)` 返回 `FALSE`，`err = 122`，`got = 1` |
| AC-06 | 清除语义 - `NULL, 0` | `Set(h, NULL, 0)` 返回 `TRUE`，随后 `Get(h, NULL, 0, &n)` 返回 `TRUE` 且 `n = 0` |
| AC-07 | 清除语义 - `ids, 0` | `Set(h, ids, 0)` 返回 `TRUE`，随后 `n = 0` |
| AC-08 | 写读自洽 | `Set(h, ids, 2)` 返回 `TRUE` 后 `Get(h, buf, 2, &got)` 返回 `TRUE`，`got = 2`，内容集合一致 |
| AC-09 | 跨组集合 | `Set(h, ids 跨组, 2)` 返回 `FALSE`，`GetLastError() = ERROR_CALL_NOT_IMPLEMENTED` |
| AC-10 | 非法 Id | `Set(h, {0xFFFFFF}, 1)` 返回 `FALSE`，`GetLastError() = 813` |
| AC-11 | `Process` 参数忽略 | 进程亲和性收窄后 `GetSystemCpuSetInformation` 返回的 `len` 与收窄前一致 |
| AC-12 | 拓扑枚举遍历 | 枚举结果每条记录 `Size` 可正确前进，总记录数 = 逻辑处理器数 |
| AC-13 | `_puRequiredIdCount` 为 NULL | 5 个 `Get*` 返回 `FALSE`，`err = ERROR_INVALID_PARAMETER` |

### 8.2 非功能验收

| 编号 | 验收项 | 可验证结果 |
| --- | --- | --- |
| AC-14 | 三架构编译 | x86 / x64 / ARM64 下 `YY_Thunks.cpp` 编译通过，无新增警告 |
| AC-15 | VC6 语法兼容 | 无 STL 容器、无 C++11 特性（人工核对 + 编译） |
| AC-16 | 单一 `TEST_CLASS` 粒度 | 每个 API 一个 `TEST_CLASS` |
| AC-17 | fallback 守卫生效 | 所有用例均通过 `AwaysNullGuard` 强制走 fallback 分支 |

---

## 9. 里程碑建议

| 里程碑 | 内容 |
| --- | --- |
| M1 | 完成 PRD / Specs / 架构 / 测试计划 / Plan 文档（步骤 3~10） |
| M2 | 完成详细测试用例（步骤 11~12） |
| M3 | 完成代码修复与单元测试（步骤 13~15） |
| M4 | 完成 AI 审查与人工验证（步骤 16~17） |
| M5 | 项目级文档收口（步骤 18~19） |

---

## 10. 待确认事项

| 编号 | 事项 | 当前结论 |
| --- | --- | --- |
| TODO-001 | `ThunksList.md` 5 条 CpuSet 条目超长、缺 `*` 前缀、未标注跨进程 Id 不一致 | 排到步骤 18 前处理 |
| — | `GetSystemCpuSetInformation` 是否需要按 `CoreIndex` 归并同核心逻辑处理器 | Specs 阶段确定 |
| — | `AllFlags` 应该报什么值 | Specs 阶段确定 |

---

## 11. 变更历史

| 版本 | 日期 | 变更说明 | 作者 |
| --- | --- | --- | --- |
| v1.0 | 2026-11-05 | 首次创建。基于实机验证结果修正 P0-2 描述（原「语义反向」结论有误），新增 P0-5（`ERROR_INVALID_CPU_SET`），修正 R-007（动态解析是必需的而非冗余）。 | SDD Agent |
