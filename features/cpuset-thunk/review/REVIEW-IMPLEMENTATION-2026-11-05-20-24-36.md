# CpuSet Thunk 实现审查

| 字段 | 内容 |
| --- | --- |
| 文档编号 | REVIEW-IMPLEMENTATION-CPUSET-THUNK-01 |
| 审查协议 | review-protocol-v1 |
| 审查对象 | `src/Thunks/api-ms-win-core-processthreads.hpp` CpuSet 段、`src/YY-Thunks.UnitTest/api-ms-win-core-processthreads.UnitTest.cpp` 等 |
| 审查结论 | `需修复后复审`（已修复，见 REVIEW-IMPLEMENTATION-02） |
| 最后更新时间 | 2026-11-05 20:24:36 |

---
## 审查协议版本

`review-protocol-v1`

## 审查结论等级

**`需修复后复审`**

## 审查摘要

- **审查范围**：`src/Thunks/api-ms-win-core-processthreads.hpp` CpuSet 段（1391–1944 行）、`src/YY-Thunks.UnitTest/api-ms-win-core-processthreads.UnitTest.cpp`（994 行 / 50 个 `TEST_METHOD`）、`YY-Thunks.UnitTest.vcxproj.filters`（1 行缩进）、`ThunksList.md`（5 条）、`ARCHITECTURE.md`、`CONTRIBUTING.md`。改动统计 +1119 / −369。
- **审查前提**：以 `docs/features/cpuset-thunk/` 下 PRD/SPEC/ARCH/TESTPLAN/TESTCASE/PLAN 为约束基线；对每组返回值/错误码语义做了**原生实测核对**（Windows 11 26100、32 逻辑处理器、单处理器组、x64；VS 18 / SDK 10.0.28000），共 20 余组探针，结论均以「fallback 行为 vs 原生实测」成对给出。
- **置信度**：高。唯一尚未覆盖的是多处理器组机器（本机单组，相关分支只能靠代码审查）与 x86 实机（已通过同一套源码在 x86 编译 + 掩码位宽推导覆盖）。
- **结论依据**：P0-1 / P0-2 / P0-2b / P0-3 / P0-5 / R-005 / R-006 / R-009 / R-013 各项修复经实测**确认成立**（见下方「已验证修复」）；但新增/遗留 **1 个功能性缺陷 + 2 处契约与实现不一致**，其中功能性缺陷会让「清除线程 CpuSet」在最常见的进程收窄场景下返回 `87`。
- **不重复报告的已接受差异**：方案 B（TD-006 维度错位）、TD-007（仅组 0）、TD-008（无法区分未设置/全部）、TD-009（读侧随进程收窄继承变化）、越界 Id 813 vs 87、`Set*(h,NULL,n>0)` 原生崩溃不复刻。本报告只列这些之外的新问题。

**已验证修复（无需再改动）**

| 项 | 验证方式 | 结果 |
| --- | --- | --- |
| P0-1 记录长度门槛 | 实测 GLPIEx `RelationProcessorCore` 记录 `Size` = 48(x64)/44(x86)；`RTL_SIZEOF_THROUGH_FIELD(...,Processor)` = 48/44，`sizeof(...)` = 80/76 | 修复正确，遍历可正常产出记录 |
| P0-2 两阶段查询 | `Get*(h,NULL,0,&n)`：集合非空 → `FALSE + 122 + n=所需`；`(buf,0)`/`(buf,1)` 同样 122；集合空 → `TRUE + 0` | 与 fallback 完全一致 |
| P0-2b 清除合法 | `Set*(h,NULL,0)`、`Set*(h,ids,0)` 原生均 `TRUE` 且不改 `LastError` | 一致（但语义实现有缺陷，见必修 1） |
| P0-3 忽略 `_hProcess` | 传其他进程有效句柄 `(NULL,0)` → `len=1024` 不裁剪 | 结论成立 |
| P0-5 跨组码 | 跨组/大组号 → `ERROR_CALL_NOT_IMPLEMENTED(120)` | 与 Specs 一致 |
| R-006 AllFlags | 32 条记录：`ALLOCATED`=0、`PARKED`=27~28、`flags==0`=4~5 | 恒 0 决策正确 |
| 守卫包含关系 | `GetLogicalProcessorInformationEx` / `GetThreadGroupAffinity` / `SetThreadGroupAffinity` 守卫均为 `< __WindowsNT6_1`，CpuSet 段为 `< __WindowsNT10_10240`，**不被包含** | 动态解析确有必要；未发现遗漏的直接调用（`Get/SetProcessAffinityMask`、`SetThreadAffinityMask`、`GetSystemInfo` 在本仓库无 thunk，XP 起即有，直接静态导入安全） |
| VC6 兼容 | 新增段无 range-for / lambda / 初始化列表；`nullptr`(9 处)、`const auto`(多处)、`= {}` 均为该文件**既有**写法（HEAD 已有 41 处 `nullptr`、45 处 `const auto`） | 未引入新的 VC6 阻塞项 |

---

## 必须修复

### 1. P0 — `SetThreadSelectedCpuSets` 清除路径在进程亲和性被收窄时必然失败（返回 87）

**位置**：`api-ms-win-core-processthreads.hpp` 约 1806–1816 行

```cpp
const HANDLE _hTargetThread = _hThread != nullptr ? _hThread : GetCurrentThread();
DWORD_PTR _uProcessMask = 0;   // ← 取到了但从未使用（死变量）
DWORD_PTR _uSystemMask = 0;
if (GetProcessAffinityMask(GetCurrentProcess(), &_uProcessMask, &_uSystemMask) == FALSE)
    return FALSE;
return SetThreadAffinityMask(_hTargetThread, _uSystemMask) != 0;
```

**实测证据**（同一台机器，进程掩码先收窄为 `0x1`）：

| 调用 | 结果 |
| --- | --- |
| `SetThreadAffinityMask(thread, 0xFFFFFFFF)` | `old=0`，`LastError=87`，线程掩码保持 `0x1` |
| `SetThreadGroupAffinity(thread, {Mask=0xFFFFFFFF, Group=0})` | `TRUE`，线程掩码 `0xFFFFFFFF` |
| `SetThreadAffinityMask(thread, 0x2)`（进程 `0x1`） | `old=0`，`LastError=87` |

**根因**：`SetThreadAffinityMask` 会校验「线程掩码 ⊆ 进程亲和性掩码」，`SetThreadGroupAffinity` 不会。清除路径用的是前者 + 系统掩码，因此**只要进程亲和性被收窄（包括被本模块自己的 `SetProcessDefaultCpuSets({k},1)` 收窄），清除就失败**。这与本段其它两条路径都不对称：

- 读路径 `GetThreadSelectedCpuSets` 读的是 `GetThreadGroupAffinity`（可超出进程掩码）；
- 写路径（非清除）用的是 `SetThreadGroupAffinity`。

**影响**：
1. 真实调用方典型序列 `SetProcessDefaultCpuSets(h,{0},1)` → `SetThreadSelectedCpuSets(t,NULL,0)` 返回 `FALSE + 87`，线程仍被限制在 CPU0。
2. 测试隔离：`CpuSetCrossApi::MethodCleanup` 首步就是线程清除，进程被收窄时该步静默失败（后续 `SetProcessDefaultCpuSets` 清除把进程放宽、`RestoreThreadAffinity` 才补上，问题被掩盖）。
3. `_uProcessMask` 取了却不用，本身就是实现意图未落地的痕迹。

**建议**：清除目标改为「进程亲和性掩码」（语义上正是「回到不再额外限制、受进程亲和性约束」的默认态），并优先沿用已解析的 `SetThreadGroupAffinity`，与写路径保持一致：

```cpp
GROUP_AFFINITY _Cleared = {};
_Cleared.Mask  = (KAFFINITY)_uProcessMask;   // 不是 _uSystemMask
_Cleared.Group = 0;
```

（实测 `SetThreadGroupAffinity(processMask)` 在进程 `0x1` 时返回 `TRUE` 且**不会**放宽进程掩码。）若坚持用系统掩码，则必须改用 `SetThreadGroupAffinity`，否则 87 依旧。

---

### 2. P1 — `_uFlags` 非 0 未拒绝，且 Specs 对该参数的语义定性有误

**位置**：`api-ms-win-core-processthreads.hpp` 1900 行 `UNREFERENCED_PARAMETER(_uFlags);`；`SPEC.md` §3.5「`_uFlags` 中的过滤器位不改变结果集」

**实测证据**：SDK 原型标注为 `_Reserved_ ULONG Flags`（**保留字段，必须为 0**，不是过滤器）：

| `_uFlags` | 原生返回 |
| --- | --- |
| `0` | `FALSE + 122 + len=1024`（查询态） |
| `0x1` / `0x2` / `0x4` / `0x8` / `0x10` / `0x80000000` | `FALSE + 87`，`len=0` |

校验顺序：`_uFlags` 先于 `_hProcess` 有效性（坏句柄 + `flags=0x2` → `87` 而非 `6`）。fallback 完全忽略该参数，返回 `TRUE/122`，与原生相反。

**影响**：Specs 把「保留字段」误读为「过滤器位」，据此得出「不改变结果集」；单测 `Flags参数不影响返回长度` 把这个错误行为固化为期望。任何传非 0 的调用方在原生下失败、在 fallback 下静默成功。

**建议**：在 `_puReturnedLength` 判空之后、写 `*_puReturnedLength = 0` 之前加 `if (_uFlags != 0) { SetLastError(ERROR_INVALID_PARAMETER); return FALSE; }`；同步修订 `SPEC.md` §3.5 与 §8.1，并改写该单测。

---

### 3. P1 — `_hThread` 为 `NULL` 的归一化只在清除路径生效，与 Specs 及进程侧做法不一致

**位置**：1741 行（Get 路径）`_pfnGetThreadGroupAffinity(_hThread, ...)`；1844 / 1849 行（Set 非清除路径）`_pfnSetThreadGroupAffinity(_hThread, ...)` / `SetThreadAffinityMask(_hThread, _uMask)`

**现状对比**：

| 路径 | 代码行为 | 原生实测 | Specs |
| --- | --- | --- | --- |
| `GetProcessDefaultCpuSets` | `NULL → GetCurrentProcess()` | `FALSE + 6` | §3.1 声明 NULL=当前进程 |
| `SetProcessDefaultCpuSets`（两分支） | 同上 | `FALSE + 6` | 同上 |
| `GetThreadSelectedCpuSets` | **直接透传 `NULL`** → `FALSE + 6` | `FALSE + 6` | §3.3 声明 NULL=当前线程 ❌ |
| `SetThreadSelectedCpuSets`（非清除） | **直接透传 `NULL`** → `FALSE + 6` | `FALSE + 6` | §3.4 同构 ❌ |
| `SetThreadSelectedCpuSets`（清除） | `NULL → GetCurrentThread()` → `TRUE` | `FALSE + 6` | — |

进程侧三条路径已统一归一化，线程侧只有清除路径归一化，其余两条既没归一化、也没按 `FALSE + 6` 的语义记录。**当前是「两套语义各占一半」，与 Specs 和自身实现都不一致**，且单元测试完全没有 NULL 句柄用例。

**建议**：二选一并全线对齐——① 在每个线程入口统一 `const HANDLE _hTargetThread = _hThread != nullptr ? _hThread : GetCurrentThread();`（与进程侧一致，属「安全优先」的已声明偏差）；② 删除 `SPEC.md` §3.3/§3.4 的 NULL 约定、改为与原生一致的 `ERROR_INVALID_HANDLE`。推荐 ①（与既有进程侧设计同构）。

---

## 建议改进

1. **P1｜`CpuSetIdsFromAffinityMask` 的 SAL 表达不准确**（审查重点 5）。`_Out_writes_to_(_uCpuSetIdCount, _uCpuSetIdCount)`（1453 行）第二参数应为「实际写入数」，当前传的是容量；函数在掩码位数少于容量时提前停止写入，二者不等。现有调用点恰好 `容量 == BitsCount(mask)` 才未暴露。建议改为 `_Out_writes_to_(_uCpuSetIdCount, _cWritten)` 并在函数内计数。

2. **P1｜`Set*CpuSets` 的 SAL 与 SDK 不一致**。SDK 为 `_In_reads_opt_(CpuSetIdCount)`，实现用 `_In_reads_(_uCpuSetIdCount)`，但代码明确接受 `NULL + count==0`。建议改为 `_In_reads_opt_`，让静态分析能正确理解「允许为空」。

3. **P1｜两处已声明偏差未进入错误码映射表，且 ARCHITECTURE 与实现互相矛盾**。
   - `GetSystemCpuSetInformation(NULL, 4096, ...)`：原生 `FALSE + ERROR_NOACCESS(998)`、`len=0`；fallback `FALSE + ERROR_INSUFFICIENT_BUFFER(122)` 且回填长度。`ARCHITECTURE.md` 第 98 行**自己记录了 998**，与实现相反；`TESTCASE` TC-043 有注记，但 `SPEC.md` §8.1 错误码表未收录。
   - 无效 `_hProcess`：原生 `FALSE + ERROR_INVALID_HANDLE(6)`；fallback 返回 `122`（TC-058 明确禁止 6）。
   两组偏差都是有意的、且成本合理的取舍，但应补进 `SPEC.md` §8.1 与 `ThunksList.md`，否则下一轮审查仍会当作缺陷。
   （补充实测结论供文档引用：`(NULL,0)`→122/1024；`(NULL,16/1024/4096)`→998/0；`(buf,0/16/1020)`→122/1024；`(buf,1024/1088)`→TRUE/1024。）

4. **P1｜`CoreIndex` 与原生数值语义不同，Specs 未声明**。实测原生（32 LP / 16 核 SMT2）：`0,0,2,2,4,4,8,8,…`（物理核 id，非紧凑）。fallback 用 `_uCoreIndex` 递增给出紧凑序号 `0,0,1,1,2,2,…`，满足 §3.5「同核 LP 共享」的表述，但数值不等。建议在 §3.5 明确「CoreIndex 为紧凑序号，不等同原生物理核 id」，并补 TC-055（该用例目前在 TESTCASE 中但未实现，是「同核共享」性质的唯一验证手段）。

5. **P1｜新发现：`SetThreadGroupAffinity` 会静默放宽进程亲和性掩码，与代码/测试中的假设冲突**。实测（可重复）：进程收窄为 `0x1` 或 `0x5` 后，`SetThreadGroupAffinity(thread, mask=0x2/0x4/0xF/0xFFFFFFFF)` 返回 `TRUE`，随后 `GetProcessAffinityMask` 返回**全系统掩码**，且新建线程确实跑到了多个 CPU 上（执行验证）；写入 `mask ⊆ 进程掩码` 时不发生放宽。
   这直接否证了单测注释「`SetThreadSelectedCpuSets` 只写线程亲和性，不碰进程亲和性」和 TD-006 的假设前提。属 TD-006 / TD-009 之外的**写侧副作用**。建议：记为新的技术债条目，或在写入前判定「请求集合是否 ⊆ 进程掩码」并按需返回 `ERROR_CALL_NOT_IMPLEMENTED`。

6. **P2｜`TryAffinityMaskFromCpuSetIds` 的 `WORD` 截断可导致「静默接受跨组集合」**。1432 行 `const WORD _uGroup = (WORD)(_puCpuSetIds[0] / kCpuSetIdBitCount);`：当首个 Id 的组号 > 0xFFFF（如 `Id = 4194304`，组号 65536 → 截断为 0）时，后续组号同为 0 的 Id（如 `Id = 5`）会与之「匹配」，函数返回 `true` 并把 `4194304` 静默丢弃，而不是返回 `120`。建议先用 `ULONG` 比较、再做 `< 0x10000` 范围校验。

7. **P2｜`TryAffinityMaskFromCpuSetIds` 缺 `_uCpuSetIdCount == 0` 守卫**。函数首行即读 `_puCpuSetIds[0]`；当前两个调用点都已先判 0，但作为独立 static 工具函数，`_In_reads_(0)` 语义下读索引 0 是静态分析可见风险。建议加 `if (_uCpuSetIdCount == 0) return false;`。

8. **P2｜SPEC §3.5「记录内容」表缺 `SchedulingClass` / `AllocationTag`**。fallback 恒 0；原生本机 `SchedulingClass ∈ {0,1,2}`（按 CPU 分组不同）、`AllocationTag = 0`。建议补表并声明差异。

9. **P2｜8KB 栈缓冲上限偏紧**。`EnumCpuSetProcessorsEx` 8KB ÷ 48 B ≈ 170 条记录；>170 核时 GLPIEx 返回 `ERROR_INSUFFICIENT_BUFFER` → 返回 0 → 退化到 `GetSystemInfo` 路径，**静默丢失 `EfficiencyClass` 与同核 `CoreIndex` 归并**。当前注释只写了「更大机器会退化」，建议写明具体上限，或把缓冲加大到 16/32 KB。

10. **P2｜清除语义会丢弃调用方先前的收窄**。`SetProcessDefaultCpuSets(...,0)` 与 `SetThreadSelectedCpuSets(...,0)` 都把掩码写成系统掩码，若调用方此前把亲和性收窄过，清除后会被放宽。Specs §3.2 已声明，但 `ThunksList.md` 五条里没有提，建议补一句。

11. **P2｜部分单测断言偏弱（存在假通过空间）**：
    - `设置单个Id_返回TRUE`（TC-012）只断言 `TRUE`，不校验掩码内容——一个「忽略 `_puCpuSetIds` 内容、恒设 bit0」的实现也能通过。
    - `记录字段与唯一性正确`（TC-052/053/054）只校验 `Type` / `Group` / LPI 唯一性，**未校验 `Id` 公式、`CoreIndex` 归并、`EfficiencyClass`**。
    - `枚举结果中的Id可被SetThreadSelectedCpuSets接受`（TC-060）只取前 3 条。
    - `设置线程CpuSet不改变进程的读回数量`（TC-062）实现比 TESTCASE 描述弱：TESTCASE 要求 `GetActiveProcessorCount >= 4` 前置并用 3 个 Id 双向断言，代码只做了进程侧数量不变；且因为选用 `Id=0`（⊆ 进程掩码），恰好绕开了建议改进 5 的放宽行为。

---

## 可选优化

1. `TryGetKernel32Proc` 每次调用都执行一次 `GetProcAddress`（`GetThreadSelectedCpuSets` / `SetThreadSelectedCpuSets` 各一次）。CpuSet 调用频率低，可不加缓存；若要加，用函数内 `static` 局部变量即可。
2. `EnumCpuSetProcessorsEx` 的循环条件 `_pCurrent + _cbMinimumRecordSize <= _pBufferEnd` 在严格标准下会构造「越过 one-past-end」的指针；改成 `(size_t)(_pBufferEnd - _pCurrent) >= _cbMinimumRecordSize` 更稳妥。
3. `Fallback::TryGetKernel32Proc` 返回值用 C 风格强转 `(PFN_xxx)FARPROC`；与项目既有风格一致，若追求声明意图清晰可改 `reinterpret_cast`。
4. 工作区仍有未跟踪的调试残留：`probe_cpuset2/`（含 `p.exe`、`p.obj`）、`.github/.agent-build.json`、`docs/`。提交前需清理或加入 ignore（`docs/` 属 SDD 产出，应按仓库惯例决定是否入库）。
5. `ThunksList.md` 五条新条目缺少行尾 `|`——经全表核对，该文件 **851 行全部**不带行尾管道，因此与既有风格一致，**无需改动**（此项从问题清单撤销）。

---

## 安全检查点

| 检查项 | 结论 |
| --- | --- |
| 输入校验 | 必需输出指针均判空；`_puCpuSetIds`/`_uCpuSetIdCount` 组合已分四种情形处理；**`_uFlags` 未校验**（必修 2）；CpuSet Id 不做自校验而是折算为掩码后交由系统调用拦截，未发现可绕过的路径 |
| 认证与授权 | fallback 继承 `SetProcessAffinityMask` 的 `PROCESS_SET_INFORMATION` 门槛（高于原生的 `_LIMITED_`），已在 TD-006 声明；未发现越权或复用高权限上下文的路径；句柄一律透传给系统 API，不做伪造防护（符合既有语义） |
| 敏感数据 | 不涉及密码/令牌/密钥/PII；无硬编码机密 |
| 输出与日志 | `__WarningMessage__` 为**编译期** `#pragma message`，不产生运行期输出；失败路径不额外写日志，不泄漏内部状态 |
| 依赖与执行边界 | 仅通过 `try_get_module_kernel32()`（已加载模块句柄）+ 固定字面量导出名做动态解析；无 `LoadLibrary`、无用户可控模块名、无脚本/命令拼接 |
| 资源滥用 | 固定 8KB 栈缓冲、写量受 `_cProcessors` 与 `_uCpuSetIdCount` 双重上限约束；无重试、无分配、无状态累积；无恶意可触发的放大路径 |
| DLL 劫持与加载路径安全 | 不涉及 `LoadLibraryEx` / 搜索路径 → 不适用；`GetProcAddress` 目标为 kernel32 具名导出，无劫持面 |
| 路径穿越与临时文件安全 | 不涉及文件系统 → 不适用 |
| 命令/脚本注入 | 不涉及 → 不适用 |
| 反序列化与动态加载 | 无不可信数据反序列化；动态加载仅限于固定名称的内建导出 |
| 原生内存安全 | 未发现溢出/越界写/整数溢出/格式化串/UAF：`CpuSetIdsFromAffinityMask` 写量 ≤ `min(位宽, 容量)`；`GetSystemCpuSetInformation` 仅在 `_cbInformation >= _cbRequired` 时写且恰好写 `_cbRequired`；`(KAFFINITY)1 << (Id % 位宽)` 模数保证移位 < 位宽（无 UB）；`Group * 位宽 + LPI` 在 ULONG 内不溢出 |
| TOCTOU 与符号链接/硬链接 | 不涉及文件系统 → 不适用 |
| 权限边界与 ACL | 不创建命名对象/共享内存/管道 → 不适用 |
| SAL / 静态分析 | 三处精度问题（建议改进 1、2）；无 `_Out_` 参数在 NULL 下被解引用的路径 |
| **是否建议专项安全审查** | **否**（本段无外部输入、无文件/网络/注入面，风险集中在参数校验与权限门槛，已在轻量检查点内收敛） |

---

## 测试缺口

1. **11 个 TESTCASE 未实现**：TC-002、TC-007、TC-013、TC-018、TC-022、TC-026、TC-027、TC-033、TC-037、TC-039、TC-055（TESTCASE 63 条 vs 代码 50 条，代码侧 52 处引用）。
   - TC-002 / TC-022（集合为空 + 缓冲区 NULL）**不可构造**：进程/线程亲和性掩码不可能为 0（`SetProcessAffinityMask(0)`、`SetThreadAffinityMask(0)` 均返回 87），`if (_cCpuSetIds == 0) return TRUE;` 实际是不可达的防御分支——建议在 TESTCASE 中标注「不可测」而非留空。
   - TC-055（`CoreIndex` 去重数）是「同核 SMT 共享 `CoreIndex`」的唯一验证手段，缺失使建议改进 4 的偏差无人把关。
2. **无 NULL 句柄用例**：`_hThread` / `_hProcess` 为 NULL 的 4 个组合一个都没有（必修 3 的直接后果）。
3. **无 `_uFlags != 0` 用例**：现有 `Flags参数不影响返回长度` 断言的是相反行为（必修 2）。
4. **无「进程亲和性收窄后清除线程 CpuSet」用例**——正是必修 1 的复现条件，现有 50 个用例全部在满掩码下运行，因此该缺陷未被测出。
5. **无「清除会丢弃先前收窄」用例**（建议改进 10）。
6. **无 3 个同组 Id 的成功路径与掩码并集校验**（TC-007/TC-013/TC-027/TC-033 缺失所致）。
7. **静默跳过掩盖覆盖缺口**：`组零内位序越界`（TC-017/TC-036）在 `dwNumberOfProcessors >= 位宽` 时用 `Logger + return` 跳过。x86 位宽为 32、本机正好 32 个处理器，因此 **x86 上这两个用例恒被跳过**，而报告中仍计为「50/50 通过」。建议在 SDD 证据里单列「实际执行 / 跳过」计数。

---

## 下一步建议

1. 修复必修 1（P0，`SetThreadSelectedCpuSets` 清除路径）与必修 2/3（`_uFlags` 校验、`_hThread` NULL 归一化）；
2. 补三类用例：进程收窄后的线程清除、`_uFlags != 0`、NULL 句柄矩阵；并补 TC-055；
3. 同步修订 `SPEC.md` §3.5（`_uFlags` 语义、`CoreIndex` 数值语义、`SchedulingClass`/`AllocationTag`）与 §8.1（998 / 6 两组偏差），消除 `ARCHITECTURE.md` 第 98 行与实现的自相矛盾；
4. 就建议改进 5（`SetThreadGroupAffinity` 放宽进程掩码）确定处理方式：记入技术债或加子集校验；
5. **修复后复审**（复审范围限定为上述改动 + 新增用例）。

## 是否建议专项安全审查

**否。**

## 是否建议回退阶段

**实现 + 补测**。
不建议回退 PRD / Plan；`Specs` 需要随本轮一并修订（§3.5、§8.1），但不构成阶段回退。
---

## 勘误（2026-11-06 追加）

> 本节为事后勘误，不修改上方原始审查结论以保留审查历史。

**原结论（第 38 行）**：守卫包含关系判定为「不被包含」，据此认为动态解析确有必要。

**该结论错误。** __DEFINE_THUNK 的声明（__DEFINE_THUNK_EXTERN_PREFIX）与实现（__DEFINE_THUNK_IMP_PREFIX）共用同一套 #if 守卫，两种状态互补：

- YY_Thunks_Target < 6_1：本项目提供 fallback 实现，::Api() 由 YY-Thunks 接管；
- YY_Thunks_Target >= 6_1：此时最低目标系统即 Win7/2008 R2，该 API 由系统真实提供，::Api() 是有效静态导入。

不存在「thunk 不参与编译且系统也没有该导出」的真空区间。因此 < __WindowsNT6_1 被 < __WindowsNT10_10240 **完全包含**，可直接 :: 调用。

**实际后果（P0）**：引入的 TryGetKernel32Proc 用 GetProcAddress 只能看到 kernel32 的真实导出，看不到 YY-Thunks 提供的 fallback 实现。在 Target < 6_1（XP/2003/Vista/2008）时：

- GetThreadSelectedCpuSets / SetThreadSelectedCpuSets 恒返回 ERROR_CALL_NOT_IMPLEMENTED；
- GetSystemCpuSetInformation 在 XP 上退化为 GetSystemInfo（丢失 SMT 归并）。

即「为避免不存在的加载失败风险，反而让功能在旧系统上彻底不可用」。

**处置**：已删除 TryGetKernel32Proc 与 3 个 PFN_* 别名，4 处调用改为直接 ::。同步修正 Specs v1.3 §12.3、ARCHITECTURE.md ADR-005、CONTRIBUTING.md §3 边界二、PRD.md §6.3、ARCH.md §3。
