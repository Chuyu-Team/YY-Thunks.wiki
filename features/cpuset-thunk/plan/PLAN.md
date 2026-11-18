# CpuSet 系列 API Thunk 实施计划

| 字段 | 内容 |
| --- | --- |
| 文档编号 | PLAN-CPUSET-THUNK |
| 版本 | v2.0 |
| 状态 | 评审中 |
| 负责人 | YY-Thunks 维护者 |
| 来源 | [SPEC.md](../specs/SPEC.md) v1.9、[ARCH.md](../architecture/ARCH.md) v2.0、[TESTPLAN.md](../testing/TESTPLAN.md) v2.1 |
| 最后更新时间 | 2026-11-11 15:20:00 |

> **v2.0 说明**：v1.7 及更早版本的 Plan 基于「进程默认映射为进程亲和性」。v1.9 起改为
> 「只记录状态 + TLS 回调延迟应用」，任务列表已完全重排。已完成的 T-04 / T-19 保留，
> 其余旧任务编号废弃（见 §2.5）。

---

## 1. 目标

按 Specs v1.9 重写 CpuSet 系列 5 个 thunk 的实现，使进程默认 CpuSet 只记录状态、
新线程由 TLS 回调继承、线程选择直接映射 `SetThreadGroupAffinity`。

---

## 2. 任务列表

> **约定**：任务编号是 SDD 状态文件的绑定键，不得改号、跳号或重合并。

### 2.1 阶段 A：共享状态与基础设施（依赖最少，先行）

| 任务编号 | 任务名称 | 目标 | 输入 | 输出 | 依赖 | 优先级 | 复杂度 | 完成定义 | 验证方式 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T-20 | 扩展 `YY_ThunksSharedData` | 追加 `CpuSetDefaultRecord CpuSetDefaultRecord` 成员（`{KAFFINITY Mask; WORD Group;}` + `Raw[2]`，不加 align，用 `static_assert(offsetof % (2*sizeof(void*)) == 0)` 兜对齐） | SPEC §3.1 | `YY_Thunks.h` 追加字段 | 无 | P0 | S | 字段就位；`static_assert(sizeof == 2*sizeof(void*))`；不影响既有字段偏移 | 最小构建（x86+x64）+ TP-F-11 |
| T-21 | 定义 `YY_ThunksCpuSetDefaultRecord` 布局 | `Mask` 在前、`Group` 在后，靠自然对齐整体原子读写；**无位打包函数** | SPEC §3.1 | `YY_Thunks.h` | T-20 | P0 | S | x86 8 字节 / x64 16 字节；`static_assert(sizeof == 2*sizeof(void*))` | 单测 TP-F-01/02/03/13 |
| T-22 | 实现原子读写与固定偏移访问 | `GetCpuSetDefault` / `SetCpuSetDefault`（**直接接收进程句柄**；同进程走本地指针，跨进程内部开/关映射）、`LoadCpuSetDefault`、`StoreCpuSetDefault`；x86 用 `InterlockedCompareExchange64`，x64 用 `InterlockedCompareExchange128` | SPEC §3.1 | 同上 | T-21 | P0 | M | 无撕裂；x64 对齐满足 `cmpxchg16b` 要求；跨位数返回 120 | 单测 TP-F-11/12 |
| T-23 | 统一使用 `internal::BitsCount` | 按用户裁决直接复用既有设施，不自带实现 | SPEC §3.1 | `processthreads.hpp` 各调用点 | 无 | P0 | XS | 各调用点改用 `internal::BitsCount`；POPCNT 依赖记录为 TD-006 由用户统一处理 | 单测 TP-F-04 |
| T-24 | 重写 Id ↔ 组/掩码转换 | `TryGroupMaskFromCpuSetIds`（校验全部 Id，跨组取首组）、`CpuSetIdsFromGroupMask`、`ValidCpuSetMask(_uGroup)`（用 `GetActiveProcessorCount`，保存还原 LastError） | SPEC §5.3、§4.2 | 同上 | T-23 | P0 | M | 跨组取首组；非法 Id → 813；组号越界 → 813 | 单测 TP-S-08/09 |
| T-25 | 实现跨进程映射打开 | `OpenSharedDataForProcess(_In_ HANDLE _hProcess)`，直接复用调用方句柄；架构后缀取本进程架构 | SPEC §2.1、§3.2 | 同上 | T-22 | P1 | M | 同位数可打开；失败返回 false | 单测 TP-F-10（负向） |

### 2.2 阶段 B：5 个 thunk 重写

| 任务编号 | 任务名称 | 目标 | 输入 | 输出 | 依赖 | 优先级 | 复杂度 | 完成定义 | 验证方式 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T-26 | 重写 `SetProcessDefaultCpuSets` | **只记录状态**；不碰线程、不碰进程亲和性；`NULL` 句柄 → 6；`count==0` → 清除 | SPEC §3.3 | `processthreads.hpp` | T-22, T-24 | P0 | M | 无 `SetProcessAffinityMask` 调用；已存在线程掩码不变 | 单测 TP-S-01/02/03/12/13/14/15/16 |
| T-27 | 重写 `GetProcessDefaultCpuSets` | 读记录；`Mask==0` → `n=0`；**`NULL` 句柄 → 6** | SPEC §3.2 | 同上 | T-22, T-24 | P0 | M | 两阶段查询语义正确 | 单测 TP-G-00/00b/01~09 |
| T-28 | 重写 `SetThreadSelectedCpuSets` | 直接映射 `SetThreadGroupAffinity`；清除用 `{0,0}`；透出系统错误码 | SPEC §3.5 | 同上 | T-24 | P0 | M | 无 `120`；超亲和性 → 87 | 单测 TP-S-18~21、TP-X-03/04 |
| T-29 | 重写 `GetThreadSelectedCpuSets` | `GetThreadGroupAffinity` 读回；`Group==0 && Mask==~0` → `n=0` | SPEC §3.4 | 同上 | T-24 | P0 | M | 未设置态返回 0 | 单测 TP-T-01~09 |
| T-30 | `GetSystemCpuSetInformation` 错误码透传 | 删除 3 处 `SetLastError(ERROR_CALL_NOT_IMPLEMENTED)`，改为透传 | SPEC §3.8 | 同上 | 无 | P0 | XS | 无 `120` | TP-I-21/22、TP-R-05 |
| T-31 | 实现 TLS 回调 | `CpuSetThreadAttachCallback` + 一次性标记 + `.CRT$XLY` 注册 + `PROCESS_ATTACH` 预初始化共享映射 | SPEC §3.6 | 同上 | T-22, T-27 | P0 | L | 新线程继承；已存在线程不受影响；多模块只写一次 | 单测 TP-F-06~09/14/15/16 |

### 2.3 阶段 C：单元测试

| 任务编号 | 任务名称 | 目标 | 输入 | 输出 | 依赖 | 优先级 | 复杂度 | 完成定义 | 验证方式 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T-32 | 测试基础设施：位计数 + 记录布局单测 | 新增 `TEST_CLASS`，覆盖 TP-F-01~04/11~13 | TESTPLAN §4.5 | 单测文件 | T-21~T-23 | P0 | M | 全部通过（x86 + x64） | 单测 |
| T-33 | 重写 `GetProcessDefaultCpuSets` 测试 | 按 v1.9 语义重写，补 TP-G-00/09/10 | TESTPLAN §4.1 | 单测文件 | T-27, T-32 | P0 | M | 全部通过 | 单测 |
| T-34 | 重写 `SetProcessDefaultCpuSets` 测试 | 按 v1.9 语义重写，补 TP-S-12~17 | TESTPLAN §4.2 | 单测文件 | T-26, T-32 | P0 | L | 全部通过 | 单测 |
| T-35 | 重写 `GetThreadSelectedCpuSets` 测试 | 补线程侧 TP-T-01~09（此前完全缺失） | TESTPLAN §4.1 | 单测文件 | T-29, T-32 | P0 | M | 全部通过 | 单测 |
| T-36 | 重写 `SetThreadSelectedCpuSets` 测试 | 按 v1.9 语义重写，补 TP-S-18~21 | TESTPLAN §4.2 | 单测文件 | T-28, T-32 | P0 | M | 全部通过 | 单测 |
| T-37 | 重写 `GetSystemCpuSetInformation` 测试 | 补 TP-I-19~22 | TESTPLAN §4.3 | 单测文件 | T-30 | P0 | M | 全部通过 | 单测 |
| T-38 | 新增 TLS 回调测试 | 覆盖 TP-F-06~09/14~16（含多线程、DllMain、重入） | TESTPLAN §4.5 | 单测文件 | T-31 | P0 | L | 全部通过 | 单测 |
| T-39 | 改写既有 v1.7 语义用例 | 按 TESTPLAN §2.4「需改写的既有 TEST_METHOD 清单」逐条改写 | TESTPLAN §2.4 | 单测文件 | T-26~T-30 | P0 | M | 全部通过；无遗留旧断言 | 单测 |
| T-40 | 新增跨 API 一致性测试 | TP-X-01~04 | TESTPLAN §4.4 | 单测文件 | T-33~T-36 | P1 | S | 全部通过 | 单测 |

### 2.4 阶段 D：文档与收口

| 任务编号 | 任务名称 | 目标 | 输入 | 输出 | 依赖 | 优先级 | 复杂度 | 完成定义 | 验证方式 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T-41 | 更新 `ThunksList.md` | 5 条按 v1.9 语义重写 | **已完成**（v1.9 内容已落地） | `ThunksList.md` | — | P1 | XS | 已落地 | 已完成 |
| T-42 | 同步 `ARCHITECTURE.md` | ADR-008、TD-013、TD-014 已落地；确认与新实现一致 | **已完成** | `ARCHITECTURE.md` | — | P1 | XS | 已落地 | 已完成 |

### 2.5 已废弃的旧任务（v1.7 遗留）

| 任务编号 | 原任务 | 废弃原因 |
| --- | --- | --- |
| ~~T-01~~ | 辅助层命名与结构规范化 | 由 T-24 重写覆盖 |
| ~~T-02~~ | 修复 P0-1 GLPIEx Size 门槛 | 已在 v1.7 轮次修复，`GetSystemCpuSetInformation` 逻辑已内联 |
| ~~T-03~~ | 跨组错误码统一为 120 | v1.9 起 `120` 完全消除，跨组改为取首组 |
| ~~T-04~~ | 移除 `__CountAffinityMask` | **已完成**（保留记录） |
| ~~T-05~~ | 两阶段查询语义 | 由 T-27 覆盖 |
| ~~T-06~~ | 清除语义 | 由 T-26 / T-28 覆盖 |
| ~~T-07~~ | `Process` 参数完全忽略 | 已在 v1.7 轮次修复 |
| ~~T-08~~ | `AllFlags` 改为 0 | 已在 v1.7 轮次修复 |
| ~~T-09~~ | 版本守卫统一 | 已在 v1.7 轮次修复 |
| ~~T-10~~ | SAL 标注 | 已在 v1.7 轮次修复 |
| ~~T-11~~ ~ ~~T-18~~ | 旧测试与工程任务 | 由 T-32~T-40 覆盖 |
| ~~T-19~~ | 更新 `ThunksList.md` | **已完成**，由 T-41 承接 |

---

## 3. 依赖关系

```mermaid
graph TD
    T20[T-20 记录布局定义] --> T21[T-21 布局与对齐]
    T21 --> T22[T-22 原子读写]
    T23[T-23 复用 BitsCount] --> T24[T-24 Id↔掩码]
    T22 --> T24
    T22 --> T25[T-25 跨进程映射]
    T24 --> T26[T-26 SetProcessDefault]
    T22 --> T26
    T24 --> T27[T-27 GetProcessDefault]
    T22 --> T27
    T24 --> T28[T-28 SetThreadSelected]
    T24 --> T29[T-29 GetThreadSelected]
    T22 --> T31[T-31 TLS 回调]
    T27 --> T31
    T21 --> T32[T-32 布局单测]
    T23 --> T32
    T26 --> T34[T-34 SetProcessDefault 测试]
    T27 --> T33[T-33 GetProcessDefault 测试]
    T29 --> T35[T-35 GetThreadSelected 测试]
    T28 --> T36[T-36 SetThreadSelected 测试]
    T30[T-30 GLPIEx 透传] --> T37[T-37 GetSystemCpuSetInformation 测试]
    T31 --> T38[T-38 TLS 回调测试]
    T33 --> T39[T-39 改写旧用例]
    T34 --> T39
    T35 --> T39
    T36 --> T39
    T37 --> T39
    T38 --> T39
    T39 --> T40[T-40 跨 API 一致性]
```

**关键路径**：T-20 → T-21 → T-22 → T-24 → T-26/T-27 → T-31 → T-38 → T-39

---

## 4. 实施要点

### 4.1 T-21 / T-22 记录布局与原子性（最高风险）

**字段顺序决定一切**：`Mask` 必须在最前、`Group` 在后。这样自然对齐就让两者落在同一原子单元：

| 平台 | `Mask` 偏移 | `Group` 偏移 | 大小 | 原子操作 |
| --- | --- | --- | --- | --- |
| x86 | 0（4B） | 4（2B） | 8 | `InterlockedCompareExchange64` |
| x64 | 0（8B） | 8（2B） | 16 | `InterlockedCompareExchange128` |

若写成 `{ WORD Group; KAFFINITY Mask; }`，x86 上 `Mask` 会因 4 字节对齐落到偏移 4，与 `Group` 分居两个 32 位单元，单次 64 位 CAS 无法原子覆盖两者 —— 这就是 v1.8 位打包方案的由来，属无谓补救。**不要引入任何位打包函数。**

**对齐要求**：x64 的 `cmpxchg16b` 要求 16 字节对齐，未对齐会 `#GP`（崩溃，不是错误码）。用 `static_assert(offsetof(YY_ThunksSharedData, CpuSetDefaultRecord) % (2 * sizeof(void*)) == 0)` 兜住，**不加** `__declspec(align(16))`（避免改变结构体布局）。

**原子操作名**：`InterlockedCompareExchange128`（大驼峰 `I`、无下划线前缀）。项目内先例：`api-ms-win-core-kernel32-legacy.hpp:73`。

**记录位置**：`YY_ThunksSharedData` 的最后一个成员。跨位数访问已改为拒绝（D-21），因此同架构跨进程时 `&pData->CpuSetDefaultRecord` 两边天然算出同一地址，不需要固定偏移。

### 4.2 T-31 TLS 回调（最高风险）

**一次性标记**：`s_lAttachThreadId` 在**任何** `THREAD_ATTACH` 到达时都先 `InterlockedExchange(..., 0)` 取走，再判断是否命中。这保证「伪 ATTACH 是否存在」两种前提下都不会出现标记永不清零。

**register 方式**：

```cpp
#pragma section(".CRT$XLY", long, read)
extern "C" extern bool _tls_used;
__declspec(allocate(".CRT$XLY")) static PIMAGE_TLS_CALLBACK const s_Cb = Fallback::CpuSetThreadAttachCallback;
__foreinclude(s_Cb);
__foreinclude(Fallback::_tls_used);   // 必须，否则链接器裁掉整个 TLS 段
```

**loader lock 约束**：`PROCESS_ATTACH` 时调 `(void)GetYY_ThunksSharedData()` 预热映射，使 `THREAD_ATTACH` 路径只做缓存读。

### 4.3 T-26 SetProcessDefaultCpuSets（语义核心）

```cpp
// count == 0 → 清除
Fallback::StoreCpuSetDefault(&_pData->CpuSetDefault, 0, 0);
return TRUE;

// count > 0 → 校验全部 Id，取首组
WORD      _uGroup = 0;
KAFFINITY _uMask  = 0;
if (!Fallback::TryGroupMaskFromCpuSetIds(_puCpuSetIds, _uCpuSetIdCount, &_uGroup, &_uMask))
{
    SetLastError(ERROR_CPU_SET_INVALID);
    return FALSE;
}
Fallback::StoreCpuSetDefault(&_pData->CpuSetDefault, _uGroup, _uMask);
return TRUE;
```

**禁止**：`SetProcessAffinityMask`（会破坏宿主亲和性）、遍历线程、`ERROR_CALL_NOT_IMPLEMENTED`。

### 4.4 T-23 位计数（复用既有设施）

**用户裁决**：本 feature **必须使用 `internal::BitsCount`**，不自带本地实现。其 POPCNT（SSE4.2）指令集依赖属既有问题（`ARCHITECTURE.md` TD-006），用户将在后续统一为 `internal::BitsCount` 补 CPUID 分派，届时本 feature 自动受益。

**因此 T-23 的任务简化为**：把各调用点的计数改为 `internal::BitsCount(static_cast<size_t>(_mask))`，不新增任何位计数实现。

---

## 5. 风险任务

| 任务 | 风险 | 缓解 |
| --- | --- | --- |
| T-22 | x64 未对齐 → `#GP` 崩溃 | `static_assert(offsetof % 16 == 0)` 编译期兜底（TP-F-11） |
| T-31 | TLS 回调在 loader lock 内 | `PROCESS_ATTACH` 预初始化映射；回调内不 `LoadLibrary`、不堆分配 |
| T-31 | 一次性标记误跳过首个线程 | TP-F-06/TP-F-15 创建 2 个线程断言第 2 个生效；§12.2 第 17 条已声明 |
| T-30 | 拓扑查询失败透传错误码 | 单元测试无法构造，由 TP-R-05 代码审查确认 |
| T-38 | TLS 回调测试污染其它用例 | 独立 `TEST_CLASS`，`TEST_METHOD_CLEANUP` 恢复线程掩码 |
| T-39 | 改写旧用例时误删有效覆盖 | 按 TESTPLAN §2.4 清单逐条对照，改写而非删除 |

---

## 6. 里程碑建议

| 里程碑 | 内容 | 完成标志 |
| --- | --- | --- |
| M1 | 阶段 A 完成（T-20~T-25） | x86/x64 最小构建通过；TP-F-01~04/11~13 单测通过 |
| M2 | 阶段 B 完成（T-26~T-31） | x86/x64 构建通过；无 `SetProcessAffinityMask` / `120` |
| M3 | 阶段 C 完成（T-32~T-40） | 全部单测在 x86 与 x64 双平台通过 |
| M4 | 交付（T-41/T-42 已完成） | 静态分析无高置信度告警；AI 审查通过 |

---

## 7. 变更历史

| 版本 | 日期 | 变更说明 | 作者 |
| --- | --- | --- | --- |
| v1.0 | 2026-11-05 | 首次创建。基于「进程默认映射为进程亲和性」方案。 | SDD Agent |
| v1.1 | 2026-11-06 | 按审查意见补充 T-11 守卫自检、T-18 filters 缩进；调整依赖关系。 | SDD Agent |
| **v2.0** | **2026-11-11** | **按 Specs v1.9 / ARCH v2.0 / TESTPLAN v2.1 完全重排**。新增 T-20~T-42；旧 T-01~T-19 除 T-04/T-19（已完成）外全部废弃并登记原因（§2.5）。任务按「共享状态与基础设施 → thunk 重写 → 单测 → 文档收口」四阶段组织。新增最高风险任务 T-21/T-22（位打包与原子性）与 T-31（TLS 回调）。 | SDD Agent |