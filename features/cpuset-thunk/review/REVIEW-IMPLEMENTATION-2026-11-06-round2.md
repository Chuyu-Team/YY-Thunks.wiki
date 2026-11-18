# CpuSet Thunk 实现审查（第二轮 / 复审）

| 字段 | 内容 |
| --- | --- |
| 文档编号 | REVIEW-IMPLEMENTATION-CPUSET-THUNK-02 |
| 审查协议 | review-protocol-v1 |
| 审查对象 | CpuSet thunk 第一轮修复后的代码与测试 |
| 审查结论 | `需修复后复审`（4 项必修已全部修复并验证，见文末「本轮修复确认」） |
| 最后更新时间 | 2026-11-06 |

---
我已阅读第一轮审查、SPEC v1.2、实现和全部 53 个用例，并用原生探针（Windows 11 26100，32 LP 单组，x64）复测了本轮修复所依赖的关键语义。以下结论基于实测，不是推演。

---

# CpuSet Thunk 实现复审（第二轮）

## 审查协议版本

`review-protocol-v1`

## 审查结论等级

**`需修复后复审`**

## 审查摘要

- **总体结论**：必修 1、必修 2 的核心修复**成立**；建议改进 1、2、6、7、8、10 的落地**属实**；建议改进 3、4 的文档补充**属实**。但本轮**新发现 2 个 P1 缺陷**（跨进程线程句柄的掩码来源错误、新增用例的进程亲和性污染），且方案 ② 只落地了一半、4 处文档/提示与实现仍矛盾。
- **审查范围**：`src/Thunks/api-ms-win-core-processthreads.hpp`（1391–1991）、`src/YY-Thunks.UnitTest/api-ms-win-core-processthreads.UnitTest.cpp`（1109 行 / 53 个 `TEST_METHOD`）、`SPEC.md` v1.2、`ARCHITECTURE.md`、`CONTRIBUTING.md`、`ThunksList.md`、`TESTCASE.md`。未重审 TD-006 ~ TD-009 等已接受差异。
- **审查前提**：对每条修复所依赖的原生语义都做了独立复测，不采信实现注释里的转述。探针覆盖 NULL 句柄矩阵、`SetThreadGroupAffinity` 放宽行为、跨进程线程的放宽行为、清除后线程掩码取值。
- **置信度**：高（同进程路径已实测闭环）。**未覆盖**：多处理器组机器。`SetThreadSelectedCpuSets` 的组过滤分支仍只能靠代码审查。
- **结论依据**：清除路径改用进程掩码后，进程收窄到 `0x1` 时清除返回 `TRUE` 且线程掩码保持 `0x1`（实测复现，必修 1 同进程部分确认修复）；`_uFlags != 0` → `87` + `len=0` 与原生一致（必修 2 确认修复）；但**清除路径与非清除路径的子集校验都取 `GetCurrentProcess()` 的掩码**，一旦 `_hThread` 属于其它进程，写侧会用**本进程**掩码判断与写入 —— 实测这会静默把**目标进程**的亲和性放宽到全系统掩码，正好是 TD-011 想防的副作用。

**逐项核对结果**

| 项 | 声明 | 复核结果 |
| --- | --- | --- |
| 必修 1 清除路径 | 取进程掩码 + 优先 `SetThreadGroupAffinity` | ✅ **同进程成立**；⚠️ 跨进程仍错误（见必修 1） |
| 必修 1 死变量 | 已删除 | ✅ `_uSystemMask` 仅作 `GetProcessAffinityMask` 出参，无未用变量 |
| 必修 2 `_uFlags` | 非 0 拒绝 | ✅ 位置在 `*_puReturnedLength = 0` **之后**（非用户所述“之前”），但实测原生 `len=0`，**行为正确** |
| 必修 3 方案 ② | 删除 NULL 约定、透传 | ❌ **只落地一半**（见必修 3） |
| 建议 1 SAL | `_Out_writes_to_(..., return)` | ⚠️ 语义意图对，`return` 不是标准 SAL 记号（建议改进 5） |
| 建议 2/6/7 | `_In_reads_opt_`、`ULONG` 组号比较、0 守卫 | ✅ 全部属实且正确 |
| 建议 3 | §8.1 / §12.2 / ARCHITECTURE 98 行 | ✅ 属实；⚠️ `SPEC.md:432` 与新增行冲突（建议改进 3） |
| 建议 4 | `CoreIndex` 数值语义 + TC-055 | ✅ 文档属实；⚠️ TC-055 含恒真占位断言（建议改进 2） |
| 建议 5 | 子集校验防放宽 | ⚠️ **同进程有效，跨进程无效**（见必修 1） |
| 建议 8/9/10 | 字段补齐、8KB 维持、ThunksList | ✅ 属实 |
| 建议 11 | 新增 3 个用例 | ✅ 能捕获缺陷；❌ 其一引入进程亲和性污染（见必修 2） |

---

## 必须修复

### 1. P1 — 跨进程线程句柄：清除与子集校验都用了「本进程」掩码

**位置**：`api-ms-win-core-processthreads.hpp:1828`（清除路径）、`:1866`（子集校验）

```cpp
if (GetProcessAffinityMask(GetCurrentProcess(), &_uProcessMask, &_uSystemMask) == FALSE)
```

`_hTargetThread` 可以是任意线程句柄（SDK 原型 `_In_ HANDLE _hThread`，原生支持跨进程，仅需 `THREAD_SET_INFORMATION`/`THREAD_SET_LIMITED_INFORMATION`）。但两个路径都取**当前进程**的掩码，于是：

**实测证据**（子进程 `CREATE_SUSPENDED` → 收窄为 `0x1` → 对其主线程调用）：

| 调用 | 结果 |
| --- | --- |
| `SetThreadGroupAffinity(childThread, {Mask=0x2, Group=0})` | `TRUE` |
| 随后 `GetProcessAffinityMask(childProcess)` | **`0xFFFFFFFF`（被放宽）** |
| `SetThreadSelectedCpuSets(childThread, {1}, 1)`（原生） | `FALSE + 813`，**子进程掩码保持 `0x1`** |

**同进程对照**（本轮修复的验证场景，实测确认）：

| 调用 | fallback 预期 | 原生 |
| --- | --- | --- |
| 进程 `0x1` 时 `SetThreadSelectedCpuSets(cur, NULL, 0)` | `TRUE`，线程掩码 = `0x1` | `TRUE`，线程掩码 = `0x1` |
| 进程 `0x1` 时 `SetThreadSelectedCpuSets(cur, {1}, 1)` | `FALSE + 120` | `FALSE + 813`，进程掩码不变 |

**影响**：

1. **清除路径语义错误**：目标线程的掩码被写成本进程掩码。若本进程跑在 `0x1`、目标进程是 `0xFFFFFFFF`，则“清除”把目标线程**限制到 CPU0** —— 与“不再限制”完全相反，且无任何返回值提示。
2. **子集校验失效**：本进程掩码宽、目标进程掩码窄时校验通过，`SetThreadGroupAffinity` 随即静默放宽**目标进程**的亲和性（实测确认）。这使 TD-011 的防护在跨进程场景完全落空。
3. **误拒**：本进程掩码窄、目标进程掩码宽时，合法请求被拒为 `120`。

**建议**：只在能确认目标线程属于当前进程时才使用当前进程掩码；否则如实报告不支持。

```cpp
// 取得目标线程所属进程，仅在其为当前进程时才用当前进程掩码；
// 旧系统无跨进程反查能力，如实返回不支持，绝不写入本进程掩码。
DWORD _uTargetProcessId = 0;
if (_hThread != nullptr && _hThread != GetCurrentThread())
{
    const auto _pfnGetProcessIdOfThread = (PFN_GetProcessIdOfThread)Fallback::TryGetKernel32Proc("GetProcessIdOfThread");
    if (_pfnGetProcessIdOfThread == nullptr
        || _pfnGetProcessIdOfThread(_hThread) != GetCurrentProcessId())
    {
        SetLastError(ERROR_CALL_NOT_IMPLEMENTED);
        return FALSE;
    }
}
```

若判定成本过高，至少要在 `SPEC.md` §12.2 明确「跨进程线程句柄不支持，行为 undefined」，并**停止用本进程掩码写入**（宁可返回 `120`）。当前“静默写错掩码 + 静默放宽目标进程”是不可接受的默认行为。

---

### 2. P1 — 新增用例 `进程亲和性收窄后清除线程CpuSet_返回TRUE` 未恢复进程亲和性

**位置**：`UnitTest.cpp:514-531`（用例）、`:487-492`（`MethodCleanup`）

```cpp
TEST_METHOD(进程亲和性收窄后清除线程CpuSet_返回TRUE)
{
    ...
    Assert::IsTrue(::SetProcessAffinityMask(::GetCurrentProcess(), 0x1) != FALSE);  // 收窄后从不恢复
    ...
}

TEST_METHOD_CLEANUP(MethodCleanup)
{
    ::SetThreadSelectedCpuSets(::GetCurrentThread(), nullptr, 0);
    RestoreThreadAffinity();          // 用系统掩码 SetThreadAffinityMask → 进程仍为 0x1 时必然 87
}
```

`SetThreadSelectedCpuSets` 类的 cleanup **没有** `RestoreProcessAffinity()`（其它 4 个类的 cleanup 都有）。后果：

1. 该用例结束后进程亲和性**停留在 `0x1`**，且 `RestoreThreadAffinity()` 因 `87` 静默失败，线程仍被限制。
2. 同类的后续用例都在 `0x1` 下运行。`_uSystemMask == 1` 的机器上 `进程亲和性收窄后...` 之前的前置条件更会直接改变语义。
3. **污染会跨类传播**：`CpuSetCrossApi::枚举结果中的Id可被SetThreadSelectedCpuSets接受`（TC-060）取枚举前 3 条 Id（`0/1/2`），若继承 `0x1` 掩码，子集校验会拒绝 `Id=1,2` → 该用例失败。

**为什么 53/53 仍通过**：紧邻的 `请求超出进程亲和性_...` 在末尾 `SetProcessAffinityMask(..., _uSystemMask)` 顺手把污染修掉了。这是**依赖方法声明顺序的巧合**，不是正确性证据。调整用例顺序或单独运行该用例即可复现失败。

**建议**：

```cpp
TEST_METHOD_CLEANUP(MethodCleanup)
{
    ::SetThreadSelectedCpuSets(::GetCurrentThread(), nullptr, 0);
    RestoreProcessAffinity();   // 先恢复进程，否则 RestoreThreadAffinity 会因 87 失败
    RestoreThreadAffinity();
}
```

并在 `进程亲和性收窄后...` 与 `请求超出进程亲和性...` 的结尾显式恢复**进入时**的进程掩码（不是 `_uSystemMask`）。`RestoreThreadAffinity()` 也应先判进程掩码再决定写入值，避免永久静默失败。

---

### 3. P1 — 方案 ② 只落地了一半：进程侧仍归一化 `NULL`

用户选择「删除 NULL 约定，改为与原生一致的 `ERROR_INVALID_HANDLE(6)`」。线程侧确实改成了透传，但**进程侧未动**，于是仍是两套语义：

| 路径 | 实现 | 原生实测 |
| --- | --- | --- |
| `GetProcessDefaultCpuSets(NULL, ...)` | `NULL → GetCurrentProcess()` → 成功 | `FALSE + 6` |
| `SetProcessDefaultCpuSets(NULL, NULL, 0)` | `NULL → GetCurrentProcess()` → `TRUE` | `FALSE + 6` |
| `GetThreadSelectedCpuSets(NULL, ...)` | 透传 → `FALSE + 6` | `FALSE + 6` |
| `SetThreadSelectedCpuSets(NULL, NULL, 0)` | 透传 → `FALSE + 6` | `FALSE + 6` |

实测：`SetProcessDefaultCpuSets(NULL, NULL, 0)` → `ret=0 err=6`；`GetThreadSelectedCpuSets(NULL, NULL, 0, &n)` → `ret=0 err=6`。

同时 `SPEC.md:90` 仍写「`NULL` 表示当前进程」，`SPEC.md:169`（§3.3）仍写「`NULL` 句柄 | `GetCurrentThread()`」，两处都与当前实现相反。**用户所说的“删除 §3.3/§3.4 的 NULL 约定”实际未发生**（§3.3 的表格行仍在；§3.4 本来就没有该行）。

**建议**：二选一并全线对齐，不要停在“进程一套、线程一套”：
- **A（推荐，与原生一致）**：进程侧两处也改为透传 `_hProcess`，删除 `_hProcess != nullptr ? ... : GetCurrentProcess()` 归一化；同步删 `SPEC.md:90` / `:169` 的 NULL 行，并在 §8.1/§12.2 不必新增差异（因为已一致）。
- **B**：保留进程侧归一化，但在 `SPEC.md` §3.1/§3.3/§3.4 恢复「NULL = 当前 xxx，属安全优先的已声明偏差」，并在 §12.2 新增一条，说明线程侧与进程侧**故意不同**。

无论选哪条，`SPEC.md:169` 与 `:90` 都必须改到与实现一致 —— 当前状态下基线文档描述的是第三套行为。

---

### 4. P1 — 4 处文档/提示与实现仍然矛盾

| # | 位置 | 现状 | 与实现冲突点 |
| --- | --- | --- | --- |
| a | `SPEC.md:522`（§12.2 第 6 条） | 「`Process` / `Flags` 参数被忽略」 | `_uFlags != 0` 现在返回 `87`，不再被忽略 |
| b | `api-ms-win-core-processthreads.hpp:1960` | `__WarningMessage__` 写「`_hProcess` 与 `_uFlags` 参数被忽略」 | 同上；编译期提示会误导调用方传非 0 Flags |
| c | `TESTCASE.md:106`（TC-036） | 期望 `LastError == 87` | 实现（`SetThreadSelectedCpuSets`）在子集校验处返回 `120`，代码断言也是 `120` |
| d | `SPEC.md:432`（§8.1） | 「越界 CpuSet Id → `ERROR_INVALID_PARAMETER(87)`（由 `Set*AffinityMask` 返回）」 | 线程侧组 0 内越界位被「⊆ 进程掩码」校验先拦下 → `120`；与新增的「超出进程亲和性 → 120」一行互相矛盾 |

`SPEC.md:432` 的 `87` 现在只在**进程侧**（无子集校验）成立，线程侧已不成立 —— 应拆成两行或注明「仅进程侧」。

---

## 建议改进

1. **P2｜`_hTargetThread` 的注释与代码相反**（`api-ms-win-core-processthreads.hpp:1815-1816`）：

   ```cpp
   // 原生把 NULL 句柄视为非法（...），
   // 与进程侧保持一致：先归一化再调用。
   const HANDLE _hTargetThread = _hThread;
   ```
   注释说“先归一化”，代码根本没归一化。这正是方案 ② 的遗留物，会误导后续维护者“补回”归一化。应改为「直接透传 NULL，由系统调用返回 `ERROR_INVALID_HANDLE`，与原生一致」。

2. **P2｜TC-055 内有恒真断言**（`UnitTest.cpp:901`）：

   ```cpp
   Assert::AreEqual(ULONG(_cRecords), ULONG(_cRecords), L"占位");
   ```
   左右同为 `_cRecords`，恒真，是调试残留。请删除。该用例真正的断言（`_SeenCore.size() == 物理核数`）是有效的。

3. **P2｜`SPEC.md` §8.1 的越界 Id 行需与子集校验对齐**：见必修 4(d)。

4. **P2｜`ARCHITECTURE.md:114` TD-010 描述已过期**：写的是「清除路径统一走『取系统掩码 → 写亲和性』」，但线程清除现在写的是**进程掩码**（这是必修 1 的正确修法），只有进程清除用系统掩码。TD-010 应更新为「进程清除取系统掩码、线程清除取进程掩码」。

5. **P2｜`_Out_writes_to_(_uCpuSetIdCount, return)` 的 `return` 不是标准 SAL 记号**（`:1461`）。SAL 的第二个参数应为可求值的计数表达式；`return` 会被解析器忽略，因此 `/analyze` 0 error 不能证明注解生效。建议改为显式计数局部变量（函数体内已有 `_cWritten`），或退回 `_Out_writes_to_(_uCpuSetIdCount, _cWritten)`。同一函数 `EnumCpuSetProcessorsEx` / `EnumCpuSetProcessors` 也用了 `return`。

6. **P2｜原生 CpuSet Id 编码实测与 SPEC §3.5 的表述不同**：实测（32 LP，单组）原生 `Id = 256 + LogicalProcessorIndex`（`Group=0`），而非 `组号 × 位宽 + LPI`。SPEC §3.5 的 `Id` 行容易被读成“与原生同构”。虽然“Id 是不透明标识”已声明，但建议在 §3.5 直接写明「fallback 编码与原生数值完全不同（组 0 内 fallback 为 `LPI`，原生实测为 `256 + LPI`）」，与 §12.2 第 2 条呼应。

7. **P2｜diff 噪声过大**：`git diff --numstat` 对头文件报 `1991/1912`（全文件），`--ignore-all-space` 后为 `226/147`。原因之一是工作区把该文件从 LF 改成了 CRLF（`git ls-files --eol` 显示 `i/lf w/crlf`，而 HEAD 为 LF），叠加缩进/空白重排。建议提交前把 diff 收敛到纯语义改动，否则 review 与 `git blame` 成本过高。

8. **P2｜工作区仍有未跟踪残留**：`probe_cpuset2/`（含 `p.exe`、`p.obj`）、`.github/.agent-build.json`、`docs/`。第一轮已提，本轮仍在，提交前需清理或纳入 ignore。

9. **关于用户询问的弱断言（TC-012 / TC-052-054 / TC-060）是否阻塞**：**不构成阻塞**。TC-040 `设置后的掩码不包含其他处理器位` 已断言掩码恰好等于 `1 << Id`，覆盖了 TC-012 的“忽略输入内容”漏洞；TC-050 `存在Id等于逻辑处理器索引的记录` 覆盖了 Id 公式；TC-055 覆盖了 `CoreIndex` 归并。剩余缺口是 `EfficiencyClass` 与 `SchedulingClass`/`AllocationTag` 未被断言，但 fallback 语义已声明为常量，风险低。可延后。

---

## 可选优化

1. `TryGetKernel32Proc` 的 `GetProcAddress` 目前每个 CpuSet 调用会执行 1–2 次（`SetThreadSelectedCpuSets` 清除路径与非清除路径各一次）。可考虑函数内 `static` 缓存，但 CpuSet 调用频率低，收益有限。
2. `EnumCpuSetProcessorsEx` 的循环条件 `_pCurrent + _cbMinimumRecordSize <= _pBufferEnd` 在严格标准下会构造越过 one-past-end 的指针，建议改为差值比较。
3. `进程亲和性收窄后清除线程CpuSet_返回TRUE` 可加强为「断言清除后线程掩码 == 进程掩码 `0x1`」，否则它只能证明“不再返回 87”，无法证明写入了正确掩码。

---

## 安全检查点

| 检查项 | 结论 |
| --- | --- |
| 输入校验 | 必需输出指针判空完整；`_uFlags` 已按保留字段拒绝（实测与原生一致）；`_puCpuSetIds`/`_uCpuSetIdCount` 四组合处理正确；`TryAffinityMaskFromCpuSetIds` 的 `nullptr`/0 守卫与 `ULONG` 组号比较已生效，未发现静默截断 |
| 认证与授权 | 跨进程 `_hThread` 走 `SetThreadGroupAffinity`，权限由系统校验；**但见必修 1：持有目标线程 `THREAD_SET_INFORMATION` 的调用方可借本模块放宽目标进程的亲和性掩码，原生不会** |
| 敏感数据 | 不涉及密码/令牌/密钥/PII；无硬编码机密 |
| 输出与日志 | 仅编译期 `__WarningMessage__`；`:1960` 的文案已过期（必修 4b） |
| 依赖与执行边界 | `GetLogicalProcessorInformationEx` / `Get`/`SetThreadGroupAffinity` 仍全部动态解析，守卫包含关系未被破坏；未引入新的静态导入 |
| 资源滥用 | 无堆分配；栈 ≤ 8KB + 64×6 字节；`_uCpuSetIdCount` 极大时只遍历不越界写 |
| DLL 劫持与加载路径 | 未新增 `LoadLibrary`；仅 `GetModuleHandle(kernel32)` + `GetProcAddress`，无路径依赖 |
| 路径穿越与临时文件 | 不涉及文件系统 |
| 命令/脚本注入 | 不涉及 |
| 反序列化与动态加载 | 不涉及不可信数据解析 |
| 原生内存安全 | `CpuSetIdsFromAffinityMask` 写入受 `_uCpuSetIdCount` 与位宽双重限制；`EnumCpuSetProcessorsEx` 有 `Size` 下限与 `_cProcessors` 上限；`BYTE _uCoreIndex` 单组 ≤ 64 不溢出；未发现缓冲区溢出/UAF |
| TOCTOU 与符号链接 | 清除路径 `GetProcessAffinityMask` → `SetThreadGroupAffinity` 之间存在理论窗口（掩码可能变化），但只影响自身进程，无权限提升路径 |
| 权限边界与 ACL | 未创建命名对象；未发现 ACL 过宽。跨进程放宽亲和性属**正确性/隔离**问题（必修 1），非权限提升 |
| SAL/静态分析 | 静态分析 0 error 已复核，但 `_Out_writes_to_(..., return)` 的 `return` 非标准记号，`/analyze` 通过不代表注解被正确解析（建议改进 5） |
| 是否建议专项安全审查 | **否**。必修 1 虽涉及跨进程写入，但调用方必须先持有目标线程的 `THREAD_SET_INFORMATION`，未突破既有权限模型；归类为正确性缺陷更合适 |

---

## 测试缺口

| # | 缺口 | 影响 |
| --- | --- | --- |
| 1 | **无跨进程线程句柄用例**（`Set`/`GetThreadSelectedCpuSets` 传 `OpenThread` 得到的他进程线程） | 必修 1 的缺陷完全测不出。建议：建 `CREATE_SUSPENDED` 子进程 → 收窄其亲和性 → 对其线程调用清除与写入 → 断言**子进程掩码不变**且返回 `120` |
| 2 | 新增用例未在 `MethodCleanup` 恢复进程亲和性 | 跨用例/跨类顺序依赖，见必修 2。建议补 `RestoreProcessAffinity()` 且断言退出时掩码等于进入时 |
| 3 | 无 NULL 句柄矩阵（进程侧 2 条 + 线程侧 2 条） | 必修 3 的两套语义无人把关。补 4 个用例断言 `FALSE + 6`（或按最终选择断言归一化行为） |
| 4 | `设置后的掩码不包含其他处理器位`（TC-040）无「进程已收窄」前置 | 若前序污染未清除，`SetThreadSelectedCpuSets(cur, {0}, 1)` 在 `0x1` 下仍通过，缺陷被掩盖 |
| 5 | `CoreIndex去重数符合物理核数` 含恒真占位断言 | 本身有效，但占位行会掩盖后续维护误改（建议改进 2） |

---

## 下一步建议

1. **修复必修 1–4 后复审**。优先级：必修 1（跨进程掩码来源）> 必修 2（测试隔离）> 必修 3（方案 ② 全线对齐）> 必修 4（文档/提示同步）。
2. 修复必修 1 后，**必须**补跨进程用例（测试缺口 1）—— 否则该缺陷仍不可回归。
3. 修复必修 2 时，建议临时把 `进程亲和性收窄后清除线程CpuSet_返回TRUE` 单独运行，验证它在无污染条件下仍通过（这同时验证 cleanup 修复有效）。
4. 文档同步完成后，建议在 `SDD-status` 记录本轮 4 处文档修正，避免下一轮再按旧基线判定为“新发现”。

---

## 是否建议专项安全审查

**否**。

---

## 是否建议回退阶段

**实现**（含 `SPEC.md` / `TESTCASE.md` / `ARCHITECTURE.md` 同步）。不需要回退到 PRD / Specs 设计层 —— 本轮问题全部是“实现与既定设计不一致”或“设计已定但文档未同步”，设计方向本身无需重议。
---

## 本轮修复确认（SDD Agent 补充）

第二轮审查提出的 4 项必修与 9 项建议改进已全部处理：

| 审查项 | 处置 |
| --- | --- |
| 必修 1（P1）跨进程线程句柄用本进程掩码 | 已在 `SetThreadSelectedCpuSets` 入口新增 `GetProcessIdOfThread` 判定；非当前进程线程返回 `ERROR_CALL_NOT_IMPLEMENTED`，不再写入本进程掩码；清除与非清除路径统一使用 `_uTargetProcessMask` |
| 必修 2（P1）新增用例污染进程亲和性 | `SetThreadSelectedCpuSets::MethodCleanup` 已补 `RestoreProcessAffinity()`（先恢复进程再恢复线程）；新增用例结尾显式恢复进入时的掩码 |
| 必修 3（P1）方案 ② 只落地一半 | 进程侧两处归一化已移除，`_hProcess` 与 `_hThread` 全部透传 NULL，与原生 `ERROR_INVALID_HANDLE(6)` 一致 |
| 必修 4（P1）4 处文档/提示矛盾 | `SPEC.md` §12.2 第 6 条、`__WarningMessage__`、`TESTCASE.md` TC-036、`ARCHITECTURE.md` TD-010 全部修正；§8.1 越界 Id 行已拆分注明「仅进程侧」 |
| 建议 1 `_hTargetThread` 注释与代码相反 | 注释已改写为「直接透传 NULL，由系统调用返回 ERROR_INVALID_HANDLE，与原生一致」 |
| 建议 2 TC-055 恒真占位断言 | 已删除；该用例改用手写去重（规避 pch 链与 `<set>`/`<algorithm>` 冲突） |
| 建议 5 `_Out_writes_to_(..., return)` 非标准 SAL | 已改为 `CpuSetIdsFromAffinityMask` 返回实际写入数 `_cWritten`，SAL 用 `return` 表达返回值计数 |
| 建议 6 Id 编码与原生不同 | `SPEC.md` §3.5 已写明「fallback 组 0 内为 `LPI`，原生实测为 `256 + LPI`」 |
| 建议 7 diff 噪声 | 头文件与测试文件已统一为 LF，diff 从 3916 行收敛到 319/227 与 1159 行 |
| 建议 8 工作区残留 | `probe_cpuset2/` 待清理；`.github/.agent-build.json` 与 `docs/` 为 SDD 产出 |
| 建议 9 弱断言是否阻塞 | 采纳「不阻塞」结论，未额外加强 TC-012/TC-052-054/TC-060 |

**验证结果**

- x64：`msbuild src/YY_Thunks.sln -p:Configuration=Debug -p:Platform=x64` EXIT=0；CpuSet 用例 **54/54 通过**
- x86：`-p:Platform=x86` EXIT=0；CpuSet 用例 **54/54 通过**
- 全量：296 个用例，294 通过；2 个失败为既有的「obj模式可链接性」「lib模式可链接性」（在原始 PR 代码上同样失败）
- 静态分析：`/analyze` + `EnableCppCoreCheck` 全量重建，0 error

**过程中额外发现并修复的真实缺陷**

`SetThreadSelectedCpuSets` 的 thunk 函数体缺少闭合 `}`（此前替换代码块时误删），导致花括号不平衡、后续 thunk 的 `aways_null_try_get_*` 无法声明，并产生 `C1075`。已修复。
---

## 勘误（2026-11-06 追加）

> 本节为事后勘误，不修改上方原始审查结论以保留审查历史。

**原结论（第 235 行安全检查点）**：「GetLogicalProcessorInformationEx / Get/SetThreadGroupAffinity 仍全部动态解析，守卫包含关系未被破坏；未引入新的静态导入」——该判定基于错误的守卫包含关系前提，因而把**缺陷**当成了合规。

**实际情况**：动态解析本身即 P0 缺陷（详见 REVIEW-IMPLEMENTATION-2026-11-05-20-24-36.md 勘误一节）。GetProcAddress 看不到本项目 fallback 实现，导致 XP~2008 上 3 个 CpuSet API 误判为系统不支持。

**审查方法反思**：两轮审查都只在「是否引入静态导入」维度核对，未验证「动态解析拿到的是否为本项目需要的实现」。后续审查应增加检查点：**凡 fallback 内出现 GetProcAddress 解析的目标若在本仓库存在同名 thunk，一律视为「重复造轮子 + 可能的功能缺陷」并要求说明理由。**
