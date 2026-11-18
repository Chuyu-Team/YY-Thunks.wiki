# CpuSet Thunk 实现审查（第三轮 · 复审）

| 字段 | 内容 |
| --- | --- |
| 审查协议版本 | `review-protocol-v1` |
| 审查对象 | `src/Thunks/api-ms-win-core-processthreads.hpp`（CpuSet 段 1391–1964）、`src/YY-Thunks.UnitTest/api-ms-win-core-processthreads.UnitTest.cpp`（57 个用例） |
| 审查前提 | 所有原生语义以独立探针在 Windows 11 26100（32 LP 单组，x64）复测；链接验证用 VS2026 + SDK 10.0.28000 |
| 最后更新时间 | 2026-11-06 16:58:49 |

---

## 审查结论等级

**`可由控制器继续调度`**

---

## 审查摘要

本轮审查聚焦「删除 `TryGetKernel32Proc` 动态解析」这一 P0 修复及其连带的错误码修正。

**核心结论：修复成立，且已用链接期实验双向实证。**

审查智能体独立复现了「守卫互补」论证，不依赖实现注释：

| 档位 | 做法 | 结果 |
| --- | --- | --- |
| `__WindowsNT6_1`（x64） | 编译 `YY_Thunks.cpp` → 链接探针 EXE | 链接 `EXIT=0`。导入表：`GetLogicalProcessorInformationEx` / `GetThreadGroupAffinity` / `SetThreadGroupAffinity` / `GetProcessIdOfThread` **全部来自 KERNEL32**；`GetSystemCpuSetInformation` 不在导入表（由 thunk 接管） |
| `__WindowsNT6_1` 导出核查 | 查 `src/YY.Depends.Analyzer/Config/x64/6.1.7600.txt` | `[kernel32.dll]` 确认导出上述 4 个 API → 中间档静态导入在 Win7/2008 R2 上确实有效 |
| `__WindowsNT5_1`（x64，钳制到 5_2_SP1） | 同上 | 链接 `EXIT=0`。导入表**只有** `GetProcessIdOfThread` / `GetSystemInfo` / `GetLogicalProcessorInformation`，**没有** 另外 3 个 API → 证明 `::` 已绑定到本项目 fallback |
| 符号级 | `dumpbin /symbols` | `__imp_GetThreadGroupAffinity` 等在 XP 档 obj 中 **DEFINED**（`selectany` IAT 重定向生效），在 6_1 档 obj 中 **UNDEF**（真实导入） |

**删除 `TryGetKernel32Proc` 未引入任何真实风险。**

---

## 必须修复（本轮已全部处理）

### 1. P1 — `ARCH.md` 整篇仍以已删除的 `TryGetKernel32Proc` 为核心设计 ✅ 已修复

原 `ARCH.md` 的 §2 架构图、§2 文字回退、§6 集成点表、§8 部署视图、§9 故障表均残留该符号，且 §8 断言「直接 `::` 会导致 Win7/8 加载失败」——与代码、SPEC v1.3、ADR-005、CONTRIBUTING 全部冲突。该错误结论恰好会诱导后人把 `GetProcAddress` 加回来，即 P0 缺陷的复现路径。

**处置**：
- §2 图：删除 `H5[TryGetKernel32Proc]` 节点与 3 条「动态解析」边，新增 `D4[GetProcessIdOfThread]`，`H4` / `T3` / `T4` 改为指向具体被调 thunk
- §2 文字回退：改为「一律直接 `::ApiName()`……**不使用** `GetProcAddress` 动态解析」
- §3.5 时序图参与者：`(动态解析)` → `(直接 :: 调用)`
- §6 集成点表：删除 `try_get_module_kernel32()` 行；把「不能依赖被调用方在前」改为正确解释（`__DEFINE_THUNK_EXTERN_PREFIX` 在声明遍生成 `EXTERN_C` 声明，与 include 顺序无关）
- §8 部署视图：整段重写，附上述链接期实证表
- §9 故障表：把「解析失败 / 指针为 `nullptr`」改为「返回 `FALSE`」，与实现一致

### 2. P1 — lib 模式链接验证 ✅ 已验证为既有机制，非本轮新增风险

审查智能体实测 `Target=5_1` + `__FALLBACK_PREFIX=YY_Thunks_` 下，unprefixed `__imp_GetThreadGroupAffinity` 等为 `UNDEF`。

**独立验证结果**：编译 lib 模式 obj 后 `dumpbin /symbols` 显示 **341 个 `UNDEF __imp_*`**，其中包含 `__imp_CloseHandle`、`__imp_GetLastError`、`__imp_HeapAlloc` 等基础 API。这说明「lib 模式 obj 依赖 `LibMaker.exe /PREFIX:YY_Thunks_` 做 IAT 重定向」是项目的**既有架构**，不是本轮引入。

补充证据：HEAD（`2b0711f`，PR 父提交）中已存在 3 处跨 thunk 直接 `::` 调用先例：
- `api-ms-win-core-localization.hpp:2285` → `::GetThreadPreferredUILanguages`
- `api-ms-win-core-winrt-string.hpp:195` → `::WindowsCreateString`
- `api-ms-win-core-winrt-string.hpp:376` → `::CompareStringOrdinal`

本轮新增的 4 处直接 `::` 与上述先例属同一模式、同一机制，不构成新增暴露面。

**处置**：`TESTPLAN.md` 的 `TP-B-04` 判据已按正确方向重写（见下），不再要求「无静态导入」这种错误判据。

### 3. P1 — `TESTPLAN.md` 的 `TP-B-04` 判据与实现相反 ✅ 已修复

原判据：「均成功，无未解析符号」，并断言「若实现误用了直接 `::调用`，该档位链接期会缺符号或产生真实静态导入」——方向错误。

**处置**：重写为按档位分别判定，并要求**把导入表的每个 API 与目标系统最低版本的导出表比对**，而不是简单看有无静态导入。同时删除 `TESTPLAN.md:80` 的 `TryGetKernel32Proc` 残留行。

---

## 建议改进（本轮处理情况）

| # | 级别 | 问题 | 处置 |
| --- | --- | --- | --- |
| 1 | P1 | `internal::BitsCount` 实际生成 `popcnt`（SSE4.2），与 XP~Win7 目标硬件不匹配 | **确认为既有问题，本轮不修**。`git grep HEAD` 证实该设施与 `sysinfo.hpp:673` 的用法在 PR 父提交中已存在。本轮扩大了触发面（从「拓扑查询」到「每次读写 CpuSet」），建议后续单独开 issue：或给 `internal::BitsCount` 加 CPUID 分派，或 CpuSet 段改用不依赖 SSE4.2 的实现。已在「已知风险」记录 |
| 2 | P2 | 错误码优先级与原生不同：native 先验 Id，fallback 先验句柄 | ✅ 已补 `SPEC.md §12.2` 第 13 条，附实测对照表 |
| 3 | P2 | 两处纯别名变量（`_hTargetProcess` / `_hTargetThread`） | ✅ `_hTargetProcess` 已删除（3 处引用改为直接用 `_hProcess`）；`_hTargetThread` 保留但重写注释，说明「保留别名是为让下文所有写入点统一使用同一标识」 |
| 4 | P2 | `TESTPLAN.md:80` 仍列已删除的符号 | ✅ 已删行 |
| 5 | P2 | `ARCH.md` 的「不能依赖被调用方在前」结论错误 | ✅ 已重写为正确解释 |
| 6 | P2 | `EnumCpuSetProcessorsEx` 的 `_uCoreIndex` 注释与行为不符 | ✅ 注释改为「已枚举的组 0 物理核数量」，并在 `continue` 前补充 why 注释说明为何必须在此判掉其它组 |
| 7 | P3 | `_Out_writes_to_(..., return)` 非标准 SAL 记号 | **保留**。仓库已有先例（`api-ms-win-core-rtlsupport.hpp:17`），`CpuSetIdsFromAffinityMask` 已如实返回写入数，静态分析零告警 |

---

## 测试缺口（本轮处理情况）

| # | 级别 | 缺口 | 处置 |
| --- | --- | --- | --- |
| 1 | P1 | `SetThreadSelectedCpuSets` 跨进程线程分支零覆盖 | ✅ 新增 `复制的当前线程句柄_正常写入而非误报未实现`（用 `DuplicateHandle` 复制当前线程，构造 `_hThread != GetCurrentThread()` 但进程 id 相同的场景）。用例数 56 → 57 |
| 2 | P1 | `EnumCpuSetProcessorsEx` 失败 → `GetSystemInfo` 退化分支不可达 | **保留为已知未覆盖**。现代机器 GLPIEx 恒成功，无注入点。已在 `TESTPLAN.md` 标注 |
| 3 | P1 | lib 模式与多 Target 档位的链接验证缺失 | ✅ 已按审查智能体的方法完成 5_2_SP1 / 6_1 两档验证，结果记入 `ARCH.md` §8 与本文档 |
| 4 | P2 | `GetThreadSelectedCpuSets` 的 `Group != 0` 分支零覆盖 | **已知不可测**（需 >64 LP 或多处理器组机器）。代码审查已确认分支正确 |
| 5 | P2 | `GetSystemCpuSetInformation` 在 `_cProcessors == 0` 时的 120 分支零覆盖 | 同上，无注入点 |
| 6 | P3 | 真实复制的当前线程句柄路径 | ✅ 已由缺口 1 的新用例覆盖 |

---

## 安全检查点

| 项 | 结论 |
| --- | --- |
| 输入校验 | ✅ `_puRequiredIdCount` / `_puReturnedLength` 为 NULL → 87；`_puCpuSetIds == NULL && count > 0` → 87；`_uFlags != 0` → 87；`_pInformation == NULL` / 容量不足 → 122。无「先解引用后判空」 |
| 认证与授权 | N/A。权限差异（`PROCESS_SET_INFORMATION` vs `PROCESS_SET_LIMITED_INFORMATION`）已在 SPEC §12.2 第 3 条声明 |
| 敏感数据 | 无硬编码密钥/令牌/PII；`__WarningMessage__` 仅编译期输出 |
| 输出与日志 | 错误码只回填系统语义常量，异常路径不泄漏内部实现 |
| 依赖与执行边界 | 无 `LoadLibrary` / shell / 脚本拼接 / 动态程序集加载。**被删除的 `GetProcAddress` 原本是唯一动态解析点，现已消除——安全面的净改善** |
| 资源滥用 | 无分配、无循环重试、无网络；`EnumCpuSetProcessorsEx` 单次 8KB 栈缓冲 + O(记录数 × 64) 位扫描，不可被恶意放大 |
| 原生内存安全 | ✅ `_Buffer[8192]` 用 `_pCurrent + _cbMinimumRecordSize <= _pBufferEnd` 与 `Size >= _cbMinimumRecordSize` 双重钳制；`_Processors[64]` 用 `if (_uCount == _cProcessors) return` 钳制；`(KAFFINITY)1 << (_uCpuSetId % kCpuSetIdBitCount)` 位移量恒 < 位宽；`_uGroup * kCpuSetIdBitCount + _uBit` 最大 `65535*64+63 < 2^32`；`_cProcessors * sizeof(SYSTEM_CPU_SET_INFORMATION)` ≤ 64×32。审查智能体另用真实 GLPIEx 输出核对 `RTL_SIZEOF_THROUGH_FIELD(..., Processor) == 48` 与记录 `Size == 48` 一致 |
| SetLastError 语义 | ✅ 成功路径保持原值；失败路径显式设置；系统调用失败透传。唯一偏差是「错误码优先级」，已记入 SPEC §12.2 第 13 条 |
| DLL 劫持 / 路径穿越 / 注入 / 反序列化 / TOCTOU / ACL | N/A |
| 是否建议专项安全审查 | **否** |

---

## 已知风险（不阻塞本轮）

1. **`internal::BitsCount` 使用 `popcnt`（SSE4.2）**：在 Pentium 4 / Athlon XP / Core 2 等老 CPU 上会 `#UD`。该隐患在 PR 父提交中已存在，但本轮扩大了触发面。建议后续单独处理。
2. **`GetSystemCpuSetInformation` 的 `Group != 0` 与拓扑枚举全失败分支不可测**：需多处理器组机器或注入点。
3. **lib 模式的链接正确性依赖 `LibMaker.exe /PREFIX:YY_Thunks_`**：属既有架构，本轮已验证与先例一致，但未实际运行 LibMaker 生成最终 `.lib`。
4. **未做真机验证**：所有测试在 Windows 11 上通过 `aways_null_try_get_*` 守卫强制走 fallback 分支。XP/2003/Vista/2008 上的实际加载与运行未验证。

---

## 下一步建议

1. 进入步骤 17（人工审查）。需人工确认的项目：
   - 旧系统（XP/2003/Vista/2008/7/8.1）实机加载与运行验证
   - 多处理器组机器（>64 LP）上的 `Group != 0` 分支验证
   - `LibMaker` 完整 lib 生成流程验证
2. 进入步骤 18 / 19 完成 `ARCHITECTURE.md` 与 `CONTRIBUTING.md` 收口。
3. `internal::BitsCount` 的 `popcnt` 隐患建议单独开 issue 跟踪，不在本 PR 范围内。

---

## 是否建议专项安全审查

**否。**

## 是否建议回退阶段

**无。**
