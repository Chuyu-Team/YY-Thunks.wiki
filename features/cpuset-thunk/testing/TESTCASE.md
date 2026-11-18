# CpuSet 系列 API Thunk 详细测试用例

| 字段 | 内容 |
| --- | --- |
| 文档编号 | TESTCASE-CPUSET-THUNK |
| 版本 | v2.1 |
| 状态 | 评审中 |
| 负责人 | YY-Thunks 维护者 |
| 来源 | [SPEC.md](../specs/SPEC.md) v1.9、[TESTPLAN.md](./TESTPLAN.md) v2.1、[PLAN.md](../plan/PLAN.md) v2.0 |
| 最后更新时间 | 2026-11-11 15:55:00 |

---

## 0. 通用约定

| 项 | 约定 |
| --- | --- |
| 测试框架 | MSTest C++ |
| 文件 | `src/YY-Thunks.UnitTest/api-ms-win-core-processthreads.UnitTest.cpp` |
| 命名空间 | `api_ms_win_core_processthreads` |
| 类粒度 | 每个 API 一个 `TEST_CLASS` |
| 强制 fallback | 类成员 `AwaysNullGuard Guard;` + 构造函数 `Guard \|= YY::Thunks::aways_null_try_get_<Api>;` |
| 守卫生效断言 | 每个类的 `TEST_METHOD_INITIALIZE` 断言 `aways_null_try_get_<Api> == true`（TP-N-08） |
| 状态隔离 | 每个类的 `TEST_METHOD_CLEANUP` 恢复原进程/线程亲和性 |
| 断言 | MSTest 宏：`Assert::IsTrue` / `Assert::IsFalse` / `Assert::AreEqual` / `Assert::AreNotEqual` |
| 「成功时 LastError 不变」的验证方式 | 先 `SetLastError(12345)`，调用后断言 `GetLastError() == 12345` |
| **进程默认记录隔离**（v2.0 新增） | 每个用例开头 `SetProcessDefaultCpuSets(GetCurrentProcess(), nullptr, 0)` 清除，避免跨用例污染 |
| **假通过防护**（v2.0 新增） | 「不改变某状态」类用例必须先断言前置状态**不等于**目标值，否则「两次相同」恒真 |

---

## 0.1 本轮变更清单（v2.0）

**变更来源**：Specs v1.8 → v1.9（架构级方案变更）+ TESTPLAN v2.0 → v2.1（审查修订）

| 类别 | 内容 |
| --- | --- |
| **新增 TC** | TC-068 ~ TC-099（见 §12）、TC-100 ~ TC-105（见 §12.7，审查后补充） |
| **修改 TC** | TC-012（跨组：`FALSE+120` → 未覆盖登记）；TC-013（同上）；TC-034/TC-035（`120` → 未覆盖登记）；TC-036（`87` → `813`）；TC-037（失败分支改为可断言的具体输入）；TC-044（**撤销废弃**，见 TC-100）；TC-058（`122` → `6`）；TC-059（Flags 被忽略 → 非零报 87） |
| **废弃 TC** | ~~TC-044~~（v2.1 撤销废弃：原废弃理由写错，实为 TP-I-17 与 §3.8 冲突） |
| **未覆盖登记** | 跨组取首组（单组机不可执行）、跨进程正向写入、跨位数 WOW64 —— 见 §9 |

---

## 1. GetProcessDefaultCpuSets

**TEST_CLASS**：`GetProcessDefaultCpuSets_UnitTest`  
**任务映射**：T-12  
**测试计划映射**：TESTPLAN §4.1

| TC 编号 | 用例名称 | 前置条件 | 输入 | 执行步骤 | 预期结果 | 失败判定 |
| --- | --- | --- | --- | --- | --- | --- |
| TC-001 | GetProcessDefaultCpuSets_RequiredIdCount为NULL_返回FALSE并报参数错误 | fallback 已强制 | `(GetCurrentProcess(), NULL, 0, NULL)` | 1. `SetLastError(0)`<br>2. 调用 | 返回 `FALSE`；`GetLastError() == ERROR_INVALID_PARAMETER (87)` | 返回 `TRUE` 或错误码非 87 |
| TC-002 | GetProcessDefaultCpuSets_集合为空且缓冲区为NULL_返回TRUE且数量为0 | 先 `SetProcessDefaultCpuSets(h, NULL, 0)` 清除 | `SetLastError(12345)` 后 `(h, NULL, 0, &n)` | 1. 清除<br>2. `SetLastError(12345)`<br>3. 调用 | 返回 `TRUE`；`n == 0`；`GetLastError() == 12345`（不变） | 返回 `FALSE` 或 `n != 0` 或错误码被改 |
| TC-003 | GetProcessDefaultCpuSets_集合非空且缓冲区为NULL_返回FALSE并报缓冲区不足 | 先 `SetProcessDefaultCpuSets(h, {Id0}, 1)` | `(h, NULL, 0, &n)` | 1. 设置 1 个 Id<br>2. `SetLastError(0)`<br>3. 调用 | 返回 `FALSE`；`GetLastError() == ERROR_INSUFFICIENT_BUFFER (122)`；`n == 1` | 返回 `TRUE`（**这是 P0-2 回归**） |
| TC-004 | GetProcessDefaultCpuSets_缓冲区恰好够_返回TRUE并填充Id | 先设置 1 个 Id | `(h, buf[1], 1, &got)` | 1. 设置 1 个 Id<br>2. 调用 | 返回 `TRUE`；`got == 1`；`buf[0]` 属于设置时的集合 | 返回 `FALSE` 或 `got != 1` 或 Id 不匹配 |
| TC-005 | GetProcessDefaultCpuSets_缓冲区不足一个_返回FALSE且回填所需数量 | 先设置 1 个 Id | `(h, buf[8], 0, &got)` | 1. 设置 1 个 Id<br>2. `SetLastError(0)`<br>3. 调用 | 返回 `FALSE`；`GetLastError() == 122`；`got == 1`（回填**所需**数，非实际写入数） | 返回 `TRUE` 或 `got != 1` |
| TC-006 | GetProcessDefaultCpuSets_缓冲区超出所需_返回TRUE且数量为实际值 | 先设置 1 个 Id | `(h, buf[8], 8, &got)` | 1. 设置 1 个 Id<br>2. 调用 | 返回 `TRUE`；`got == 1` | `got != 1` |
| TC-007 | GetProcessDefaultCpuSets_设置三个Id后读回_数量为3且内容一致 | 系统处理器数 >= 3 | `(h, ids[3], 3)` 设置后 `(h, buf[3], 3, &got)` 查询 | 1. 设置 3 个 Id<br>2. 两阶段查询（先 `NULL,0` 拿 n，再填充）<br>3. 比对集合 | 两阶段：第一次 `FALSE + 122 + n==3`；第二次 `TRUE + got==3`；`buf` 与 `ids` 集合相等（顺序无关） | 数量不符或集合内容不符 |
| TC-008 | GetProcessDefaultCpuSets_成功路径不修改LastError | 先设置 1 个 Id | `SetLastError(12345)` 后 `(h, buf[1], 1, &got)` | 1. 设置<br>2. `SetLastError(12345)`<br>3. 调用成功 | 返回 `TRUE`；`GetLastError() == 12345` | 错误码被修改 |

---

## 2. SetProcessDefaultCpuSets

**TEST_CLASS**：`SetProcessDefaultCpuSets_UnitTest`  
**任务映射**：T-13  
**测试计划映射**：TESTPLAN §4.2

| TC 编号 | 用例名称 | 前置条件 | 输入 | 执行步骤 | 预期结果 | 失败判定 |
| --- | --- | --- | --- | --- | --- | --- |
| TC-009 | SetProcessDefaultCpuSets_清除使用NULL和零_返回TRUE且读回为空 | 先设置 1 个 Id | `(h, NULL, 0)` | 1. 设置 1 个 Id<br>2. 调用清除<br>3. `GetProcessDefaultCpuSets(h, NULL, 0, &n)` | 清除返回 `TRUE`；随后 `n == 0` | 清除失败或 `n != 0` |
| TC-010 | SetProcessDefaultCpuSets_清除使用非空指针和零_返回TRUE且读回为空 | 先设置 1 个 Id | `ULONG dummy = 0; (h, &dummy, 0)` | 1. 设置 1 个 Id<br>2. 调用清除（非空指针 + count 0）<br>3. 查询 | 返回 `TRUE`；`n == 0` | 返回 `FALSE` + 87（**这是 P0-2b 回归**） |
| TC-011 | SetProcessDefaultCpuSets_空指针但count大于零_返回FALSE并报参数错误 | fallback 已强制 | `(h, NULL, 1)` | 1. `SetLastError(0)`<br>2. 调用 | 返回 `FALSE`；`GetLastError() == ERROR_INVALID_PARAMETER (87)`；**不崩溃** | 崩溃，或返回 `TRUE` |
| TC-012 | SetProcessDefaultCpuSets_设置单个Id_返回TRUE | 系统处理器数 >= 1 | `(h, {Id0}, 1)` | 1. `SetLastError(0)`<br>2. 调用 | 返回 `TRUE` | 返回 `FALSE` |
| TC-013 | SetProcessDefaultCpuSets_设置三个同组Id_返回TRUE | 系统处理器数 >= 3 | `(h, {Id0, Id1, Id2}, 3)` | 1. `SetLastError(0)`<br>2. 调用 | 返回 `TRUE` | 返回 `FALSE` |
| TC-014 | SetProcessDefaultCpuSets_跨组Id_单组机不可执行_登记为未覆盖 | 单处理器组环境 | `(h, {bitCount}, 1)`（组 1 位 0） | 1. 检查 `GetActiveProcessorGroupCount() == 1` → `Assert::Inconclusive`<br>2. 多组环境下才执行 | **单组机上跳过**（组 1 不存在 → 实际返回 813，与"取首组"预期相反）。**v2.0 变更**：原预期为 `FALSE + 120`，v1.9 起 `120` 完全消除，跨组改为「取首组 + 其它组丢弃」。该分支**无自动化覆盖**（用户裁决），由代码审查确认 | 单组机上未跳过 |
| TC-015 | SetProcessDefaultCpuSets_跨组多个Id_单组机不可执行_登记为未覆盖 | 同上 | `(h, {0, bitCount}, 2)` | 同 TC-014 | **单组机上跳过**。多组环境下预期 `TRUE` 且记录的组号 = 第一个 Id 所属组 | 单组机上未跳过 |
| TC-016 | SetProcessDefaultCpuSets_大组号Id_返回FALSE并报无效CpuSet | 同上 | `(h, {bitCount * 3}, 1)`（组 3 位 0） | 1. `SetLastError(0)`<br>2. 调用 | 返回 `FALSE`；`GetLastError() == ERROR_CPU_SET_INVALID (813)`。**v2.0 变更**：原为 `120`，v1.9 起对所有「不属于本机处理器」的 Id 统一返回 813 | 错误码非 813 |
| TC-017 | SetProcessDefaultCpuSets_组零内位序越界_返回FALSE并报无效CpuSet | **前置断言** `dwNumberOfProcessors < bitCount`；不满足则 `Assert::Inconclusive` | `(h, {dwNumberOfProcessors}, 1)`（组号 = nProc/64 = 0，位序越界） | 1. `SetLastError(0)`<br>2. 调用 | 返回 `FALSE`；`GetLastError() == ERROR_CPU_SET_INVALID (813)`（由 `ValidCpuSetMask` 判定）。**v2.0 变更**：原为 `87`（由 `SetProcessAffinityMask` 拦截），v1.9 起不再调用 `SetProcessAffinityMask`，改由本库自行判定 | 错误码非 813 |
| TC-018 | SetProcessDefaultCpuSets_失败路径设置LastError | 任意失败分支 | 见 TC-014 | 调用失败后检查 | `GetLastError() != 0` | 错误码为 0 |
| TC-019 | SetProcessDefaultCpuSets_成功路径不修改LastError | 系统处理器数 >= 1 | `SetLastError(12345)` 后 `(h, {Id0}, 1)` | 1. `SetLastError(12345)`<br>2. 调用成功 | 返回 `TRUE`；`GetLastError() == 12345` | 错误码被改 |
| TC-020 | SetProcessDefaultCpuSets_清除路径不修改LastError | 先设置 1 个 Id | `SetLastError(12345)` 后 `(h, NULL, 0)` | 1. 设置<br>2. `SetLastError(12345)`<br>3. 清除成功 | `GetLastError() == 12345` | 错误码被改 |

---

## 3. GetThreadSelectedCpuSets

**TEST_CLASS**：`GetThreadSelectedCpuSets_UnitTest`  
**任务映射**：T-14  
**测试计划映射**：TESTPLAN §4.1

| TC 编号 | 用例名称 | 前置条件 | 输入 | 执行步骤 | 预期结果 | 失败判定 |
| --- | --- | --- | --- | --- | --- | --- |
| TC-021 | GetThreadSelectedCpuSets_RequiredIdCount为NULL_返回FALSE并报参数错误 | fallback 已强制 | `(GetCurrentThread(), NULL, 0, NULL)` | 1. `SetLastError(0)`<br>2. 调用 | 返回 `FALSE`；`GetLastError() == 87` | 返回 `TRUE` |
| TC-022 | GetThreadSelectedCpuSets_集合为空且缓冲区为NULL_返回TRUE且数量为0 | 先 `SetThreadSelectedCpuSets(h, NULL, 0)` 清除 | `(h, NULL, 0, &n)` | 1. 清除<br>2. `SetLastError(12345)`<br>3. 调用 | 返回 `TRUE`；`n == 0`；`LastError == 12345` | `n != 0` 或错误码被改 |
| TC-023 | GetThreadSelectedCpuSets_集合非空且缓冲区为NULL_返回FALSE并报缓冲区不足 | 先设置 1 个 Id | `(h, NULL, 0, &n)` | 1. 设置<br>2. `SetLastError(0)`<br>3. 调用 | 返回 `FALSE`；`LastError == 122`；`n == 1` | 返回 `TRUE`（**P0-2 回归**） |
| TC-024 | GetThreadSelectedCpuSets_缓冲区恰好够_返回TRUE并填充Id | 先设置 1 个 Id | `(h, buf[1], 1, &got)` | 1. 设置<br>2. 调用 | 返回 `TRUE`；`got == 1`；`buf[0]` 匹配 | 失败 |
| TC-025 | GetThreadSelectedCpuSets_缓冲区不足_返回FALSE且回填所需数量 | 先设置 1 个 Id | `(h, buf[8], 0, &got)` | 1. 设置<br>2. 调用 | 返回 `FALSE`；`got == 1` | `got != 1` |
| TC-026 | GetThreadSelectedCpuSets_缓冲区超出_返回TRUE | 先设置 1 个 Id | `(h, buf[8], 8, &got)` | 1. 设置<br>2. 调用 | 返回 `TRUE`；`got == 1` | 失败 |
| TC-027 | GetThreadSelectedCpuSets_设置三个Id后读回数量为3 | 系统处理器数 >= 3 | 设置 `{Id0,Id1,Id2}` | 两阶段查询 | 第一次 `FALSE + 122 + n==3`；第二次 `TRUE + got==3` | 数量不符 |
| TC-028 | GetThreadSelectedCpuSets_成功路径不修改LastError | 先设置 1 个 Id | `SetLastError(12345)` 后查询 | 调用成功 | `LastError == 12345` | 被改 |

---

## 4. SetThreadSelectedCpuSets

**TEST_CLASS**：`SetThreadSelectedCpuSets_UnitTest`  
**任务映射**：T-15  
**测试计划映射**：TESTPLAN §4.2

| TC 编号 | 用例名称 | 前置条件 | 输入 | 执行步骤 | 预期结果 | 失败判定 |
| --- | --- | --- | --- | --- | --- | --- |
| TC-029 | SetThreadSelectedCpuSets_清除使用NULL和零_返回TRUE且读回为空 | 先设置 1 个 Id | `(h, NULL, 0)` | 1. 设置<br>2. 清除<br>3. 查询 | 清除 `TRUE`；`n == 0` | 失败 |
| TC-030 | SetThreadSelectedCpuSets_清除使用非空指针和零_返回TRUE且读回为空 | 先设置 1 个 Id | `ULONG dummy = 0; (h, &dummy, 0)` | 1. 设置<br>2. 清除<br>3. 查询 | `TRUE`；`n == 0` | 返回 `FALSE`（**P0-2b 回归**） |
| TC-031 | SetThreadSelectedCpuSets_空指针但count大于零_返回FALSE并报参数错误 | fallback 已强制 | `(h, NULL, 1)` | 1. `SetLastError(0)`<br>2. 调用 | `FALSE`；`LastError == 87`；不崩溃 | 崩溃 |
| TC-032 | SetThreadSelectedCpuSets_设置单个Id_返回TRUE | 处理器数 >= 1 | `(h, {Id0}, 1)` | 调用 | `TRUE` | `FALSE` |
| TC-033 | SetThreadSelectedCpuSets_设置三个同组Id_返回TRUE | 处理器数 >= 3 | `(h, {Id0,Id1,Id2}, 3)` | 调用 | `TRUE` | `FALSE` |
| TC-034 | SetThreadSelectedCpuSets_跨组Id_单组机不可执行_登记为未覆盖 | 单处理器组环境 | `(h, {bitCount}, 1)`（组 1 位 0） | 1. 检查 `GetActiveProcessorGroupCount() == 1` → `Assert::Inconclusive`<br>2. 多组环境下才执行 | **单组机上跳过**。多组环境下预期 `TRUE`（取首个 Id 所属组，其它组丢弃）。**v2.0 变更**：原预期为 `FALSE + 120`；v1.9 起 `120` 完全消除。该分支无自动化覆盖（用户裁决），由代码审查确认 | 单组机上未跳过 |
| TC-035 | SetThreadSelectedCpuSets_跨组含非法Id_单组机不可执行_登记为未覆盖 | 同上 | `(h, {组0 合法 Id, 组1 越界 Id}, 2)` | 同 TC-034 | **单组机上跳过**。多组环境下预期 `FALSE + 813`（校验覆盖全部 Id）。**v2.0 变更**：原预期为 `120` | 单组机上未跳过 |
| TC-036 | SetThreadSelectedCpuSets_组零内位序越界_返回FALSE并报无效CpuSet | **前置断言** `dwNumberOfProcessors < bitCount`；不满足则 `Assert::Inconclusive` | `(h, {dwNumberOfProcessors}, 1)` | 1. `SetLastError(0)`<br>2. 调用 | `FALSE`；`LastError == ERROR_CPU_SET_INVALID (813)`（由 `ValidCpuSetMask` 判定）。**v2.0 变更**：原为 `87`（由 `SetThreadAffinityMask` 拦截），v1.9 起改由本库自行判定 | 错误码非 813 |
| TC-037 | SetThreadSelectedCpuSets_失败路径设置LastError | 任意失败分支 | `(h, NULL, 1)` | 调用失败 | `FALSE`；`LastError == 87` | 错误码为 0 |
| TC-038 | SetThreadSelectedCpuSets_成功路径不修改LastError | 处理器数 >= 1 | `SetLastError(12345)` 后设置 | 调用成功 | `LastError == 12345` | 被改 |
| TC-039 | SetThreadSelectedCpuSets_清除路径不修改LastError | 先设置 1 个 Id | `SetLastError(12345)` 后清除 | 清除成功 | `LastError == 12345` | 被改 |
| TC-040 | SetThreadSelectedCpuSets_设置后的掩码不包含其他处理器位 | 先清除线程选择再设置 `{Id0}` | 设置后查 `GetThreadGroupAffinity` | 1. 设置 `{Id0}`<br>2. `GetThreadGroupAffinity(h, &ga)` | `ga.Group == 0`；`ga.Mask == (1 << Id0)`；不包含其他位 | 掩码含额外位 |

---

## 5. GetSystemCpuSetInformation

**TEST_CLASS**：`GetSystemCpuSetInformation_UnitTest`  
**任务映射**：T-16  
**测试计划映射**：TESTPLAN §4.3

### 5.1 参数校验

| TC 编号 | 用例名称 | 前置条件 | 输入 | 执行步骤 | 预期结果 | 失败判定 |
| --- | --- | --- | --- | --- | --- | --- |
| TC-041 | GetSystemCpuSetInformation_ReturnedLength为NULL_返回FALSE并报参数错误 | fallback 已强制 | `(NULL, 0, NULL, NULL, 0)` | 1. `SetLastError(0)`<br>2. 调用 | `FALSE`；`LastError == 87` | 返回 `TRUE` |
| TC-042 | GetSystemCpuSetInformation_缓冲区为NULL且长度为零_返回FALSE并报缓冲区不足 | fallback 已强制 | `(NULL, 0, &len, NULL, 0)` | 1. `SetLastError(0)`<br>2. 调用 | `FALSE`；`LastError == 122`；`len > 0` | `len == 0` 或返回 `TRUE` |
| TC-043 | GetSystemCpuSetInformation_缓冲区为NULL但长度大于零_返回FALSE且不崩溃 | fallback 已强制 | `(NULL, 4096, &len, NULL, 0)` | 1. `SetLastError(0)`<br>2. 调用 | `FALSE`；`LastError == 122`；`len == 所需长度`（与 `(NULL,0)` 的 `len` 一致）；**不崩溃**。注：原生此处返回 `998 (ERROR_NOACCESS)`，差异已声明 | 崩溃，或 `len` 与 `(NULL,0)` 不一致 |
| TC-044 | ~~GetSystemCpuSetInformation_返回长度是记录大小整数倍~~ | — | — | — | **v2.1 撤销废弃**：审查指出原废弃理由写错（与 §3.8 冲突的是 TP-I-17「Flags 被忽略」，不是 TP-I-03）。本用例恢复执行，内容见 TC-100 | — |
| TC-045 | GetSystemCpuSetInformation_缓冲区不足一字节_返回FALSE并回填所需长度 | 已取得 `len` | `(buf, len - 1, &got, NULL, 0)` | 1. 取 `len`<br>2. 调用<br>3. 检查 `got` | `FALSE`；`LastError == 122`；`got == len` | `got != len` |
| TC-046 | GetSystemCpuSetInformation_缓冲区恰好_返回TRUE | 已取得 `len` | `(buf, len, &got, NULL, 0)` | 调用 | `TRUE`；`got == len` | `FALSE` |
| TC-047 | GetSystemCpuSetInformation_缓冲区超出_返回TRUE且数量为所需值 | 已取得 `len` | `(buf, len + 64, &got, NULL, 0)` | 调用 | `TRUE`；`got == len`（不是 `len + 64`） | `got != len` |

### 5.2 记录遍历（P0-1 回归）

| TC 编号 | 用例名称 | 前置条件 | 输入 | 执行步骤 | 预期结果 | 失败判定 |
| --- | --- | --- | --- | --- | --- | --- |
| TC-048 | GetSystemCpuSetInformation_记录可按Size遍历且数量与长度自洽 | 已取得缓冲 | 遍历缓冲 | 1. 取 `len` 与 `buf`<br>2. 从偏移 0 起按 `p->Size` 前进，累加记录数<br>3. 断言遍历恰好覆盖 `len` 字节 | **遍历出的记录数 == `len / sizeof(SYSTEM_CPU_SET_INFORMATION)`**；每条 `p->Size == sizeof(SYSTEM_CPU_SET_INFORMATION)`；遍历结束偏移恰好等于 `len` | 记录数为 0（**P0-1 回归**）；或遍历偏移与 `len` 不符；或某条 `Size` 不等于 32 |
| TC-049 | GetSystemCpuSetInformation_记录数等于逻辑处理器数 | 运行时判定：`GetActiveProcessorGroupCount() == 1` | 同 TC-048 | 遍历后比对 `GetSystemInfo().dwNumberOfProcessors` | 记录数 == `dwNumberOfProcessors`。若 `GetActiveProcessorGroupCount() > 1` 则 `Assert::Inconclusive` 跳过 | 数量不符 |
| TC-050 | GetSystemCpuSetInformation_存在Id等于逻辑处理器索引的记录 | 组 0、位宽内 | 遍历所有记录查找 | 断言存在 `p->CpuSet.Id == p->CpuSet.LogicalProcessorIndex` | 至少存在 1 条 | 一条都没有 |

### 5.3 记录内容（R-006 回归）

| TC 编号 | 用例名称 | 前置条件 | 输入 | 执行步骤 | 预期结果 | 失败判定 |
| --- | --- | --- | --- | --- | --- | --- |
| TC-051 | GetSystemCpuSetInformation_所有记录的AllFlags为零 | 已取得缓冲 | 遍历 | 逐条检查 `p->CpuSet.AllFlags` | 所有记录 `AllFlags == 0` | 存在非 0（**R-006 回归**：PR 曾填 `ALLOCATED`） |
| TC-052 | GetSystemCpuSetInformation_所有记录的Type为CpuSetInformation | 同上 | 遍历 | 逐条检查 `p->Type` | 所有记录 `Type == CpuSetInformation` | 存在不符 |
| TC-053 | GetSystemCpuSetInformation_所有记录的Group为零 | 同上 | 遍历 | 逐条检查 `p->CpuSet.Group` | 所有记录 `Group == 0` | 存在非 0 |
| TC-054 | GetSystemCpuSetInformation_逻辑处理器索引无重复 | 同上 | 遍历 | 用集合记录出现过的 `LogicalProcessorIndex` | 无重复值 | 存在重复 |
| TC-055 | GetSystemCpuSetInformation_CoreIndex去重数符合拓扑 | fallback 已强制 | 遍历 + 视情况调 `GetLogicalProcessorInformationEx(RelationProcessorCore)` | 1. 遍历统计 `CoreIndex` 去重数 `c`<br>2. 若 GLPIEx 可用：数其 `RelationProcessorCore` 记录数 `k`，断言 `c == k`<br>3. 若 GLPIEx 不可用（XP 路径）：断言 `c == 记录数`（一逻辑处理器 = 一核） | 两条路径各自断言；`c > 记录数` 一律失败 | 不满足对应分支的断言 |

### 5.4 Process / Flags 参数（P0-3 回归）

| TC 编号 | 用例名称 | 前置条件 | 输入 | 执行步骤 | 预期结果 | 失败判定 |
| --- | --- | --- | --- | --- | --- | --- |
| TC-056 | GetSystemCpuSetInformation_Process参数不影响返回长度 | fallback 已强制 | 分别传 `NULL` 与 `GetCurrentProcess()` | 1. `(NULL,0,&len1,NULL,0)`<br>2. `(NULL,0,&len2,GetCurrentProcess(),0)`<br>3. 比对 | `len1 == len2` 且两者均 `> 0` | 长度不同（**P0-3 回归**：PR 曾按亲和性裁剪） |
| TC-057 | GetSystemCpuSetInformation_Process参数不影响返回长度当亲和性收窄 | 先把进程亲和性收窄到 1 个处理器 | 分别传 `NULL` 与 `GetCurrentProcess()` | 1. `SetProcessAffinityMask(h, 0x1)`<br>2. 两次查询比对<br>3. 恢复亲和性 | `len1 == len2`（**收窄后不变**） | 长度不同（**P0-3 回归关键用例**） |
| TC-058 | GetSystemCpuSetInformation_无效Process句柄_返回FALSE并报句柄无效 | fallback 已强制 | `(NULL, 0, &len, (HANDLE)0x1234, 0)` | 调用 | `FALSE`；`LastError == ERROR_INVALID_HANDLE (6)`。**v2.0 变更**：原预期为 `122` 且「不返回句柄错误」，与 Specs §3.8 不符（原生实测无效句柄 → 6） | 错误码非 6 |
| TC-059 | GetSystemCpuSetInformation_Flags非零_返回FALSE并报参数错误 | fallback 已强制 | `(NULL, 0, &len, NULL, 1)` / `2` / `4` / `8` / `0x10` / `0x80000000` | 逐个调用 | 全部 `FALSE`；`LastError == ERROR_INVALID_PARAMETER (87)`；`len == 0`。**v2.0 变更**：原预期为「Flags 不影响长度」，与 Specs §3.8 直接矛盾（SDK 标注该参数为 `_Reserved_`，不是过滤器位） | 返回 `TRUE` 或错误码非 87 |
| TC-063 | GetSystemCpuSetInformation_缓冲区非空但长度为零_返回FALSE并回填所需长度 | 已取得 `len` | `(buf, 0, &got, NULL, 0)` | 1. 取 `len`<br>2. `SetLastError(0)`<br>3. 调用 | `FALSE`；`LastError == 122`；`got == len`（回填**所需**长度，非 0） | 返回 `TRUE` 或 `got != len` |
| **TC-064** | GetSystemCpuSetInformation_Flags非零优先于无效Process句柄_报参数错误 | fallback 已强制 | `(NULL, 0, &len, (HANDLE)0xDEAD, 1)` | 调用 | `FALSE`；`LastError == 87`（**不是 6**）。校验顺序：`_puReturnedLength` → `_uFlags` → `_hProcess` | 错误码为 6 |
| **TC-065** | GetSystemCpuSetInformation_Flags为零时两阶段查询长度一致 | fallback 已强制 | `(NULL, 0, &len1, NULL, 0)` 两次 | 调用两次 | `len1 == len2` 且 `> 0` | 不同 |
| **TC-066** | GetSystemCpuSetInformation_有效Process句柄加有效缓冲_返回TRUE | fallback 已强制 | `(buf, len, &got, GetCurrentProcess(), 0)` | 调用 | `TRUE`；`got == len` | `FALSE` |
| **TC-067** | GetSystemCpuSetInformation_仅SYNCHRONIZE权限的Process句柄_报访问被拒 | 创建子进程并 `OpenProcess(SYNCHRONIZE, ...)` | `(NULL, 0, &len, hSync, 0)` | 调用 | `FALSE`；`LastError == ERROR_ACCESS_DENIED (5)` | 错误码非 5 |

---

## 6. 跨 API 一致性

**TEST_CLASS**：`CpuSetCrossApi_UnitTest`  
**任务映射**：T-17  
**测试计划映射**：TESTPLAN §4.4

| TC 编号 | 用例名称 | 前置条件 | 输入 | 执行步骤 | 预期结果 | 失败判定 |
| --- | --- | --- | --- | --- | --- | --- |
| TC-060 | CpuSetCrossApi_枚举结果中的Id可被SetThreadSelectedCpuSets接受 | 处理器数 >= 3 | 枚举结果的 Id | 1. 枚举并断言**存在** `AllFlags == 0` 的记录<br>2. 取前 3 个 Id<br>3. `SetThreadSelectedCpuSets(h, ids, 3)` | 设置返回 `TRUE` | 断言「存在」失败（R-006 回归）或设置失败 |
| TC-061 | CpuSetCrossApi_枚举设置读回形成闭环 | 处理器数 >= 2 | 枚举前 2 个 Id | 1. 枚举取 2 个 Id<br>2. `SetThreadSelectedCpuSets`<br>3. `GetThreadSelectedCpuSets` 两阶段查询<br>4. 比对集合 | 读回的 2 个 Id 与设置的一致（顺序无关） | 集合不一致 |
| TC-062 | CpuSetCrossApi_进程与线程路径互不干扰 | 处理器数 >= 4 | — | 1. 先清除线程与进程的 CpuSet 选择<br>2. 记录 `tn0 = GetThreadSelectedCpuSets` 的 `n`<br>3. `SetProcessDefaultCpuSets(h, {Id0}, 1)`<br>4. 断言 `GetThreadSelectedCpuSets` 的 `n` 仍为 `tn0`（**不变**）<br>5. `SetThreadSelectedCpuSets(h, {Id0,Id1}, 2)`<br>6. 断言 `GetProcessDefaultCpuSets` 的 `n` 仍为 `1`（**不变**） | **只断言相对不变性**：步骤 4 的 `n == tn0`；步骤 6 的 `n == 1`。**不得断言 `tn0 == 0`**——fallback 下线程掩码继承自进程，清除后可能为非 0 | 任一 `n` 发生变化 |

---

## 7. 用例与任务映射汇总

| 任务 | 用例范围 | 用例数 |
| --- | --- | --- |
| T-32 位打包与位计数 | TC-099、TC-093~TC-095、TC-103、TC-105 | 6 |
| T-33 GetProcessDefaultCpuSets | TC-001 ~ TC-008、TC-068~TC-070、TC-102 | 12 |
| T-34 SetProcessDefaultCpuSets | TC-009 ~ TC-020、TC-071~TC-079 | 21 |
| T-35 GetThreadSelectedCpuSets | TC-021 ~ TC-028、TC-080~TC-088 | 17 |
| T-36 SetThreadSelectedCpuSets | TC-029 ~ TC-040、TC-089~TC-091、TC-104 | 16 |
| T-37 GetSystemCpuSetInformation | TC-041 ~ TC-043、TC-045~TC-059、TC-063~TC-067、TC-100~TC-101 | 27 |
| T-38 TLS 回调 | TC-092、TC-096~TC-098 | 4 |
| T-40 跨 API 一致性 | TC-060 ~ TC-062 | 3 |
| **T-39 改写既有 v1.7 语义用例** | 按 TESTPLAN §2.4「需改写的既有 TEST_METHOD 清单」执行 | — |
| **合计** | | **106 条 TC** |

> 编号说明：TC-001~TC-105，无缺口（TC-044 已撤销废弃并恢复）。废弃记录保留于 §0.1 的变更历史。
> 守卫生效性自检（TESTPLAN TP-N-08）由各 `TEST_CLASS` 的 `TEST_METHOD_INITIALIZE` 实现，不单独编号。

---

## 8. 关键回归用例清单

以下用例对应已确认的 P0 缺陷，必须全部通过：

| TC | 对应缺陷 | 说明 |
| --- | --- | --- |
| TC-003、TC-023 | P0-2 两阶段查询 | 集合非空 + 缓冲区 NULL 必须返回 `FALSE + 122` |
| TC-010、TC-030 | P0-2b 清除语义 | `ids != NULL && count == 0` 必须清除 |
| TC-016、TC-017 | P0-5 / v1.5 错误码 | 非本机 Id 必须返回 `813` |
| TC-048 | P0-1 记录 Size | 遍历记录数必须与 `len` 自洽，不能为 0 |
| TC-056、TC-057 | P0-3 Process 参数 | `Process` 不得裁剪集合 |
| TC-051 | R-006 AllFlags | 必须为 0 而非 `ALLOCATED` |
| TC-060 | R-006 + 跨 API | 枚举结果必须可被设置接口接受 |
| **TC-068** | **P0-3(v1.9) `NULL` 句柄** | `GetProcessDefaultCpuSets(NULL, ...)` 必须返回 `6` |
| **TC-071 / TC-072** | **v1.9 核心：不碰线程 / 不碰进程亲和性** | `SetProcessDefaultCpuSets` 不得修改任何已存在线程掩码，也不得调用 `SetProcessAffinityMask` |
| **TC-074** | **P0-1(v1.9) x86 位打包** | 设置后读回必须得到同一 Id。**此用例必须在 x86 平台执行** |
| **TC-092** | **P0-2(v1.9) TLS 回调继承** | 新线程必须继承进程默认 |

---

## 9. 无法在单测中覆盖的分支

| 分支 | 原因 | 替代验证 |
| --- | --- | --- |
| `GetThreadSelectedCpuSets` 的 `Group != 0` 分支 | 单组测试机上 `GetThreadGroupAffinity` 恒返回 `Group == 0`，无法通过 API 触发 | 代码审查（TP-R-05）：确认实现中存在 `if (Group != 0) return ERROR_CALL_NOT_IMPLEMENTED`；并复用 `TryAffinityMaskFromCpuSetIds` 的跨组用例（TC-014 等）验证同一判定逻辑 |
| `SetThreadSelectedCpuSets` 的 `SetThreadGroupAffinity` 不可用分支（XP） | 现代系统上该 API 恒可用 | 代码审查（TP-R-06）：确认 fallback 到 `SetThreadAffinityMask` 的分支存在且仅在 `_uGroup == 0` 时使用 |
| `EnumCpuSetProcessorsEx` 的 GLPIEx 失败退化分支 | 现代系统上 GLPIEx 恒可用 | 由 TC-055 的两条断言路径间接覆盖（若走 XP 路径则断言 `CoreIndex` 去重数 == 记录数） |

## 10. 已知语义差异（fallback vs 原生）

以下差异**不是缺陷**，是 P0-4 维度错位的必然结果，已记录在 [SPEC §12.2](../specs/SPEC.md) 与 `ThunksList.md`：

| 场景 | 原生 | fallback |
| --- | --- | --- |
| **从未调用过 `Set*CpuSets` 时的 `Get*` 返回值** | `n = 0`（表示"没有设置"） | **`n = 0`**（v1.9 用「掩码 0」作哨兵，与原生一致） |
| 调用方主动设置"全部处理器"后 | `n = 处理器数` | `n = 处理器数`（与原生一致） |
| 原生区分「未设置」与「设置成全部」，fallback | — | **v1.9 已可区分**（掩码 0 vs 非 0 掩码）。v1.7 及更早版本无法区分，该缺陷已修复 |
| 进程亲和性收窄后，线程的读写 | 线程 CpuSet 选择不受影响 | `GetThreadSelectedCpuSets` 读到的掩码可能**继承自进程**，会反映进程的收窄（§12.2 第 6 条） |
| **线程选择落在进程默认之外** | `TRUE` | **`TRUE`**（v1.9 支持；v1.7 返回 `120`，该缺陷已修复） |

> **测试约束**：因此 TC-062 之类的用例**只能断言相对不变性**（"操作 A 不影响 B"），不能断言绝对数值。这是设计约束，不是测试疏漏。

---

## 12. v1.9 新增用例（TC-068 ~ TC-099）

### 12.1 GetProcessDefaultCpuSets 补充（T-33）

| TC 编号 | 用例名称 | 前置条件 | 输入 | 执行步骤 | 预期结果 | 失败判定 |
| --- | --- | --- | --- | --- | --- | --- |
| TC-068 | GetProcessDefaultCpuSets_Process句柄为NULL_返回FALSE并报句柄无效 | fallback 已强制 | `(NULL, NULL, 0, &n)` | 1. `SetLastError(0)`<br>2. 调用 | `FALSE`；`LastError == ERROR_INVALID_HANDLE (6)`。**这是 P0-3(v1.9) 回归**（v1.8 曾误写为"NULL 表示当前进程"） | 返回 `TRUE` |
| TC-069 | GetProcessDefaultCpuSets_显式传当前进程句柄_正常返回 | fallback 已强制；已清除进程默认 | `(GetCurrentProcess(), NULL, 0, &n)` | 调用 | `TRUE`；`n == 0`（**不是** 6） | `LastError == 6` |
| TC-070 | GetProcessDefaultCpuSets_从未设置与已清除等价 | fallback 已强制 | ① 首次调用；② `Set(1 id)` → `Set(NULL,0)` → 调用 | 两种状态各调一次 | 都返回 `TRUE` + `n == 0`。Specs D-10：掩码 0 是唯一哨兵 | 任一状态 `n != 0` |

### 12.2 SetProcessDefaultCpuSets 补充（T-34）

| TC 编号 | 用例名称 | 前置条件 | 输入 | 执行步骤 | 预期结果 | 失败判定 |
| --- | --- | --- | --- | --- | --- | --- |
| TC-071 | SetProcessDefaultCpuSets_不改变已存在的当前线程掩码 | **前置断言**：先把当前线程掩码设成与目标不同的值（目标 `{CPU0}` 时先设 `{CPU1}`） | `(GetCurrentProcess(), {CPU0}, 1)` | 1. 设线程掩码为 `0x2`<br>2. 断言 `0x2 != 0x1`<br>3. 调 `SetProcessDefaultCpuSets({CPU0})`<br>4. 读线程掩码 | 线程掩码仍 `== 0x2`（**未被设为 0x1**）。**v1.9 核心回归** | 线程掩码变成 `0x1` |
| TC-072 | SetProcessDefaultCpuSets_不改变进程亲和性 | 记录 `GetProcessAffinityMask` 的当前值 | `(GetCurrentProcess(), {CPU0}, 1)` | 1. 读进程掩码 M1<br>2. 调用<br>3. 读进程掩码 M2 | `M1 == M2`。**v1.9 核心回归**：本方案完全不调用 `SetProcessAffinityMask` | `M1 != M2` |
| TC-073 | SetProcessDefaultCpuSets_Process句柄为NULL_返回FALSE并报句柄无效 | fallback 已强制 | `(NULL, {Id0}, 1)` | 调用 | `FALSE`；`LastError == 6` | 返回 `TRUE` |
| TC-074 | SetProcessDefaultCpuSets_设置后读回同一Id_位打包往返正确 | **前置**：先清除进程默认，断言当前 `n == 0` | `Set({Id0})` → `GetProcessDefaultCpuSets` | 1. 清除<br>2. 断言 `n == 0`<br>3. `Set({Id0})`<br>4. 两阶段查询 | 读回 `n == 1` 且 `ids[0] == Id0`。**此用例必须在 x86 与 x64 双平台执行**，是 P0-1(v1.9) 直接回归 | 读回为空或 Id 不符 |
| TC-075 | SetProcessDefaultCpuSets_全掩码往返 | 前置：清除 | `Set(所有本机 Id)` → `Get` | 1. 清除<br>2. 设置全部处理器<br>3. 查询 | 读回集合与设置集合完全一致（覆盖 `Mask == ~0` 边界） | 数量或内容不符 |
| TC-076 | SetProcessDefaultCpuSets_三个Id往返一致 | 处理器数 >= 3 | `Set({Id0,Id1,Id2})` → `Get` | 同 TC-074 | 读回 `n == 3`，集合相等（顺序无关） | 不符 |
| TC-077 | SetProcessDefaultCpuSets_跨进程未加载库的目标_返回句柄无效 | 创建 `CREATE_SUSPENDED` 子进程（未链入 YY-Thunks） | `(hChildProcess, {Id0}, 1)` | 调用 | `FALSE`；`LastError == 6` | 返回 `TRUE` |
| TC-078 | SetProcessDefaultCpuSets_清除不改变线程掩码 | 前置：设进程默认 `{CPU0}`，线程掩码设为 `0x2` | `(GetCurrentProcess(), NULL, 0)` | 1. 读线程掩码<br>2. 清除<br>3. 再读 | 线程掩码不变（清除同样不碰线程） | 线程掩码被改 |
| TC-079 | SetProcessDefaultCpuSets_组零内位序越界后记录未被写入 | 前置：清除并断言 `n == 0` | `Set({dwNumberOfProcessors})` | 1. 清除<br>2. 设置越界 Id（预期失败）<br>3. 查询 | 设置返回 `FALSE + 813`；查询仍 `n == 0`（失败不污染记录） | 记录被写入 |

### 12.3 GetThreadSelectedCpuSets 补充（T-35，此前完全缺失）

| TC 编号 | 用例名称 | 前置条件 | 输入 | 执行步骤 | 预期结果 | 失败判定 |
| --- | --- | --- | --- | --- | --- | --- |
| TC-080 | GetThreadSelectedCpuSets_全核掩码视为未设置_返回数量0 | **前置**：新建一个线程（其掩码天然为全核 `0xFFFFFFFF`），在该线程内读**自己**的掩码并验证 `Mask == (KAFFINITY)~(2^dwNumberOfProcessors - 1)` 之外无置位；然后 `GetThreadSelectedCpuSets(GetCurrentThread(), ...)` | `(GetCurrentThread(), NULL, 0, &n)` | 1. 新建线程，在线程内调用<br>2. 读 `n` | `TRUE`；`n == 0`。**v2.1 变更**：原前置用 `SetThreadGroupAffinity(cur, {Mask=~0})` 不可行 —— 本项目 fallback 对越界位返回 `87`，原生会静默放宽进程掩码且读回不等于 `~0`。改用「新线程天然掩码」构造 | `n != 0` |
| TC-081 | GetThreadSelectedCpuSets_已设置单个Id_返回数量1且内容匹配 | 前置：`SetThreadSelectedCpuSets(cur, {CPU4})` | `(cur, NULL, 0, &n)` | 1. 设置<br>2. 两阶段查询 | `FALSE + 122` 第一次；第二次 `TRUE` + `got == 1` + `ids[0] == CPU4 的 Id` | 不符 |
| TC-082 | GetThreadSelectedCpuSets_两阶段查询缓冲区不足_回填所需数 | 前置 `Set({CPU4, CPU5})` | `(cur, buf[1], 1, &got)` | 调用 | `FALSE`；`LastError == 122`；`got == 2` | `got != 2` |
| TC-083 | GetThreadSelectedCpuSets_缓冲区恰好_返回TRUE | 前置 `Set({CPU4, CPU5})` | `(cur, buf[2], 2, &got)` | 调用 | `TRUE`；`got == 2` | 不符 |
| TC-084 | GetThreadSelectedCpuSets_缓冲区超出_返回实际数量 | 前置 `Set({CPU4, CPU5})` | `(cur, buf[8], 8, &got)` | 调用 | `TRUE`；`got == 2` | `got != 2` |
| TC-085 | GetThreadSelectedCpuSets_线程句柄为NULL_返回FALSE并报句柄无效 | fallback 已强制 | `(NULL, NULL, 0, &n)` | 调用 | `FALSE`；`LastError == 6`（`NULL` 不归一化为当前线程） | 返回 `TRUE` |
| TC-086 | GetThreadSelectedCpuSets_清除后回到未设置态 | 前置：`Set({CPU4})` → `Set(cur, NULL, 0)` | `(cur, NULL, 0, &n)` | 两次调用 | `TRUE` + `n == 0` | `n != 0` |
| TC-087 | GetThreadSelectedCpuSets_RequiredIdCount为NULL_返回FALSE并报参数错误 | fallback 已强制 | `(cur, NULL, 0, NULL)` | 调用 | `FALSE`；`LastError == 87` | 返回 `TRUE` |
| TC-088 | GetThreadSelectedCpuSets_设置后掩码不含其他处理器位 | 前置：`Set({CPU4})` | 读 `GetThreadGroupAffinity` | 1. 设置 `{CPU4}`<br>2. 读掩码 | 掩码 `== (1 << 4)`（仅该位） | 含其它位 |

### 12.4 SetThreadSelectedCpuSets 补充（T-36）

| TC 编号 | 用例名称 | 前置条件 | 输入 | 执行步骤 | 预期结果 | 失败判定 |
| --- | --- | --- | --- | --- | --- | --- |
| TC-089 | SetThreadSelectedCpuSets_请求位超出进程亲和性_返回参数错误且不放宽进程掩码 | 前置：收窄进程亲和性到 `0x1`，断言成功 | `SetThreadSelectedCpuSets(cur, {CPU1})` | 1. `SetProcessAffinityMask(cur, 0x1)`<br>2. 调 `Set({CPU1})`<br>3. 读进程掩码<br>4. 恢复 | `FALSE`；`LastError == 87`；**进程掩码仍 `0x1`**。**v1.9 变更**：原为 `120` | 返回 `TRUE` 或进程掩码被放宽 |
| TC-090 | SetThreadSelectedCpuSets_跨进程线程使用LIMITED权限_报访问被拒 | 子进程线程 + 仅 `THREAD_SET_LIMITED_INFORMATION` 句柄 | `SetThreadSelectedCpuSets(hLimited, {Id0}, 1)` | 调用 | `FALSE`；`LastError == ERROR_ACCESS_DENIED (5)` | 返回 `TRUE` |
| TC-091 | SetThreadSelectedCpuSets_清除用Group和Mask均为零_由系统重置 | 前置：`Set({CPU4})` | `SetThreadSelectedCpuSets(cur, NULL, 0)` | 1. 设置 `{CPU4}`<br>2. 清除<br>3. 读掩码 | `TRUE`；随后掩码 == 所属进程亲和性掩码（由本项目 `0c48283` 的 fallback 处理） | 清除失败 |

### 12.5 位打包与位计数（T-32）

| TC 编号 | 用例名称 | 前置条件 | 输入 | 执行步骤 | 预期结果 | 失败判定 |
| --- | --- | --- | --- | --- | --- | --- |
| TC-099 | BitsCount_各类掩码_与参考实现一致 | 可直接调用 `internal::BitsCount` | `0` / `0x1` / `0x80000000` / `~0` / `0xA5A5A5A5` / 100 个随机掩码 | 循环比对 | 全部与逐位计数结果相同。**不验证指令集**（属 TD-006，由用户统一处理） | 任一不符 |
| TC-093 | PackUnpack_位打包往返无损 | 可直接调用 Pack/Unpack | x86: `{7, 0xA5A5A5A5}`；x64: `{7, 0xA5A5A5A5A5A5A5A5}` | Pack → Unpack | 完全还原 | 不符 |
| TC-094 | PackUnpack_掩码为零时组号被归零 | 同上 | `Pack({2, 0})` → `Unpack` | 调用 | 读回 `(0, 0)` | `Group != 0` |
| TC-095 | CpuSetDefaultRecord_对齐与大小断言 | 可访问 `YY_ThunksSharedData` | `offsetof` / `sizeof` | 运行期断言 | x64: 地址 `& 15 == 0` 且 `sizeof == 16`；x86: `& 7 == 0` 且 `sizeof == 8` | 不对齐或大小不符 |

### 12.6 TLS 回调（T-38）

| TC 编号 | 用例名称 | 前置条件 | 输入 | 执行步骤 | 预期结果 | 失败判定 |
| --- | --- | --- | --- | --- | --- | --- |
| TC-092 | TLS回调_新线程继承进程默认 | 前置：设进程默认 `{CPU0}` | `CreateThread` × **2** | 1. 设 `{CPU0}`<br>2. 创建 2 个线程，各自等 `THREAD_ATTACH` 完成后读自己掩码<br>3. 收集结果 | **至少第 2 个线程**掩码 `== 0x1`。创建 2 个是为了规避一次性标记可能误跳过首个 | 两个线程掩码都不等于 `0x1` |
| TC-096 | TLS回调_无进程默认时不改动新线程 | 前置：清除进程默认，记录创建线程当前掩码 M | `CreateThread` | 新线程读自己掩码 | 掩码 `== M`（未被改动） | 掩码被改为其它值 |
| TC-097 | TLS回调_多模块重复回调只写一次 | 在回调内加静态计数器统计 `SetThreadGroupAffinity` 调用次数 | 创建 1 个新线程 | 1. 设进程默认<br>2. 创建线程<br>3. 读计数器 | 计数器增量 `== 1` | 增量 `> 1` |
| TC-098 | TLS回调_重入加载不改动加载线程掩码 | 前置：设进程默认 `{CPU0}`，记录加载线程掩码 L | 在 `DllMain(PROCESS_ATTACH)` 内重入 `LoadLibrary` | 读加载线程掩码 | 仍 `== L` | 变成 `0x1` |

---

## 12.7 审查后补充用例（TC-100 ~ TC-105，v2.1）

| TC 编号 | 用例名称 | 前置条件 | 输入 | 执行步骤 | 预期结果 | 失败判定 |
| --- | --- | --- | --- | --- | --- | --- |
| TC-100 | GetSystemCpuSetInformation_返回长度是记录大小整数倍 | fallback 已强制 | `(NULL, 0, &len, NULL, 0)` | 调用后取 `len` | `len > 0` 且 `len % sizeof(SYSTEM_CPU_SET_INFORMATION) == 0`。**v2.1 恢复**：本用例对应 TP-I-03，此前被误废弃 | 有余数或 `len == 0` |
| TC-101 | GetSystemCpuSetInformation_无效Process句柄加有效缓冲_返回FALSE并报句柄无效 | 已取得 `len` | `(buf, len, &got, (HANDLE)0x1234, 0)` | 调用 | `FALSE`；`LastError == 6`。对应 TP-I-19：缓冲区足够时仍须校验句柄 | 返回 `TRUE` 或错误码非 6 |
| TC-102 | GetProcessDefaultCpuSets_计数为NULL优先于句柄校验_报参数错误 | fallback 已强制 | `(NULL, NULL, 0, NULL)` | 调用 | `FALSE`；`LastError == 87`。对应 TP-G-10：`_puRequiredIdCount` 判空**先于**句柄校验（Specs §3.2 实现逻辑第 2 步） | 错误码为 6 或返回 `TRUE` |
| TC-103 | CpuSetDefault_原子读写无撕裂 | 1 写线程 + N 读线程（**唯一允许并发的用例**，独立 `TEST_CLASS`） | 写侧交替 `Store({0, 0x1})` 与 `Store({1, 0x80000000})`，各 10000 次；读侧循环 `Load` | 1. 启动 1 写 2 读<br>2. 收集所有读结果<br>3. 停止并比对 | 每次读到 `(Group, Mask)`必须是 `(0, 0x1)` 或 `(1, 0x80000000)` 之一，**不得出现 `(0, 0x80000000)` 等撕裂组合**。对应 TP-F-12（准出强制项）。x86 另断言 `Raw[1] == 0` | 出现任一撕裂组合 |
| TC-104 | SetThreadSelectedCpuSets_线程选择落在进程默认之外_返回TRUE | 处理器数 >= 5 | 进程默认 `{CPU0}` + 线程 `{CPU4}` | 1. `SetProcessDefaultCpuSets(GetCurrentProcess(), {CPU0}, 1)`<br>2. `SetThreadSelectedCpuSets(cur, {CPU4}, 1)`<br>3. `GetThreadSelectedCpuSets(cur, ...)` | 步骤 2 返回 `TRUE`；步骤 3 返回 `n == 1` 且 `ids[0] == CPU4 的 Id`。对应 TP-X-04 —— **v1.7→v1.9 变更的唯一可观测收益**（v1.7 返回 `120`） | 步骤 2 返回 `FALSE` |
| TC-105 | PackUnpack_边界值往返 | 可直接调用 Pack/Unpack | `{0, 0}`、`{0, ~0}`、`{0xFFFF, 0x1}`、`{0xFFFF, ~0}` | Pack → Unpack | 全部完全还原（`Group == 0xFFFF` 与 `Mask == ~0` 组合也不例外）。对应 TP-F-03 的边界补充 | 任一不符 |

## 12.8 AI 实现审查后补充用例（TC-059b、TC-106、TC-107，v2.2）

| TC 编号 | 用例名称 | 前置条件 | 输入 | 执行步骤 | 预期结果 | 失败判定 |
| --- | --- | --- | --- | --- | --- | --- |
| TC-059b | GetSystemCpuSetInformation_成功路径不修改LastError | fallback 已强制 | `SetLastError(0x1234)` 后 `(buf, len, &got, GetCurrentProcess(), 0)` | 调用后读 `GetLastError()` | 返回 `TRUE`；`GetLastError() == 0x1234`（P0-4：内部 `GetLogicalProcessorInformationEx` 等不得污染） | LastError 被改写 |
| TC-106 | CpuSetDefaultRecord_多组机器上组号可往返 | 处理器组数 >= 2，否则跳过 | `Store({Mask=1, Group=1})` | `Load` | `Group == 1` 且 `Mask == 1`（P0-1/P0-2：x86 `Value64` 整体 CAS，不丢 Group） | Group 变为 0 或 `Load` 挂起 |
| TC-107 | 单组内位序大于等于32的合法Id被接受 | 单组处理器数 > 32，否则跳过 | 位序 32 对应的 CpuSet Id | `SetProcessDefaultCpuSets(cur, &id, 1)` | 返回 `TRUE`（P0-3：`KAFFINITY _uMaskBit` 不再截断） | 返回 `FALSE` 且 `813` |

> 注：本机 32 处理器单组，TC-106/TC-107 会跳过，需多组或 >32 核 CI 机器才有保护力。

---

## 13. v1.9 相关未覆盖项（补充 §9）

| 分支 | 原因 | 替代验证 |
| --- | --- | --- |
| **跨组 Id 取首组**（TC-014 / TC-015 的多组路径） | 测试机单处理器组，组 1 不存在 → 会返回 813 而非"取首组" | 用户裁决：登记未覆盖。代码审查确认 `TryGroupMaskFromCpuSetIds` 的「取首个 Id 所属组」逻辑 |
| **`GetThreadSelectedCpuSets` 的 `Group != 0` 展开** | 同上 | 同上 |
| **跨进程正向写入**（TC-077 的 `TRUE` 路径） | 需目标进程加载 YY-Thunks + IPC 读回 | 用户裁决：只保留负向用例，正向登记未覆盖 |
| **跨位数（WOW64）跨进程** | x86 记录 `Raw[0]`、x64 用 `Raw[0..1]`，语义需单独裁决 | 登记未覆盖 |
| **`DllMain` 内 `CreateThread`**（TP-F-15 / TC-092 的变体） | 需专门的测试 DLL，MSTest 工程不提供 `DllMain` 钩子 | 由代码审查 + TC-092 间接覆盖 |
| **产物无 `POPCNT`** | **v2.2 不再要求**：用户裁决本 feature 必须使用 `internal::BitsCount`，其 POPCNT 依赖由 TD-006 统一处理 | 无需替代验证 |

---

## 14. 变更历史

| 版本 | 日期 | 变更说明 | 作者 |
| --- | --- | --- | --- |
| v1.0 | 2026-11-05 | 首次创建。62 个用例覆盖 5 个 API 的全部 fallback 分支。 | SDD Agent |
| v1.1 | 2026-11-05 | 按 [REVIEW-TESTCASE.md](../review/REVIEW-TESTCASE.md) v1.0 修订：新增 TC-063（`_pInformation != NULL && _cbInformation == 0`）；**修正 TC-062 为只断言相对不变性**（fallback 下线程掩码继承自进程，`tn0` 可能非 0，不得断言其为 0）；架构相关 Id 改为动态 `bitCount`（TC-014/015/016/034/035）；TC-017/TC-036 增加 `dwNumberOfProcessors < bitCount` 前置断言；TC-049/TC-055 增加运行时判定与双路径断言；TC-043/TC-040 消除模糊表述；新增 §9 无法覆盖分支、§10 已知语义差异。 | SDD Agent |
| **v2.0** | **2026-11-11** | **按 Specs v1.9 + TESTPLAN v2.1 增量更新**。**新增** TC-068~TC-070（`GetProcessDefaultCpuSets`：`NULL` 句柄 → 6、未设置/已清除等价）、TC-071~TC-079（`SetProcessDefaultCpuSets`：不碰线程、不碰进程亲和性、位打包往返、全掩码、跨进程负向）、TC-080~TC-088（`GetThreadSelectedCpuSets` 线程侧，此前**完全缺失**）、TC-089~TC-091（`SetThreadSelectedCpuSets`：超亲和性 → 87、LIMITED 权限 → 5、清除）、TC-061/TC-093~TC-095（位打包与 `CpuSetBitsCount`）、TC-092/TC-096~TC-098（TLS 回调：新线程继承、无默认零动作、多模块只写一次、重入加载）。**修改** TC-014/TC-015（跨组 → 未覆盖登记）、TC-016/TC-017（`120`/`87` → `813`）、TC-058（`122` → `6`）、TC-059（Flags 被忽略 → 非零报 87）。**废弃** TC-044（与 Specs §3.8 矛盾，编号保留）。**新增** §12（v1.9 新增用例）、§13（未覆盖项）。 | SDD Agent |
| **v2.2** | **2026-11-18** | 按 AI 实现审查（4 项 P0 + P1-5）修复新增 TC-059b、TC-106、TC-107（§12.8）；既有 TC 不变。 | SDD Agent |
| **v2.1** | **2026-11-11** | **按 AI 详细测试用例审查（review-protocol-v1）修订**，结论「需补充后复审」。修复 6 项 P0：**P0-1** TC-034/TC-035 仍断言 `120`（与 Specs §3.5「120 完全不存在」冲突）→ 改为未覆盖登记；**P0-2** TC-044 废弃理由写错（真正冲突的是 TP-I-17）→ 撤销废弃，内容见 TC-100；**P0-3** 缺 TESTPLAN 准出强制的 TP-F-12 → 新增 TC-103（原子读写无撕裂）；**P0-4** 缺 TP-X-04（v1.9 唯一可观测收益）→ 新增 TC-104；**P0-5** §10 首行仍是 v1.7 语义（「未设置 = BitsCount」）→ 改为「掩码 0 哨兵，与原生一致」；**P0-6** TC-080 前置 `SetThreadGroupAffinity({Mask=~0})` 在 32 处理器机不可建立 → 改用新线程天然掩码。另补 TP-G-10（TC-102）、TP-I-19（TC-101）、TP-F-03 边界（TC-105）；§7 任务映射改用 T-32~T-40（原用已废弃的 T-11~T-17）。 | SDD Agent |
