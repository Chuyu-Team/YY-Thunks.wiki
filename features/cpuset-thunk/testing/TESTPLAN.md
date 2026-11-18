# CpuSet 系列 API Thunk 测试策略与测试计划

| 字段 | 内容 |
| --- | --- |
| 文档编号 | TESTPLAN-CPUSET-THUNK |
| 版本 | v2.1 |
| 状态 | 评审中 |
| 负责人 | YY-Thunks 维护者 |
| 来源 | [PRD](../prd/PRD.md) v1.1、[SPEC.md](../specs/SPEC.md) v1.9、[ARCH.md](../architecture/ARCH.md) v2.0 |
| 最后更新时间 | 2026-11-11 15:10:00 |

---

## 1. 测试目标

| 目标 | 说明 |
| --- | --- |
| G-1 | 验证 5 个 CpuSet API 的 fallback 分支在**任意 Windows 版本**都可被强制触发并正确工作 |
| G-2 | 验证两阶段查询语义严格对齐原生实测矩阵（PRD §4.3） |
| G-3 | 验证设置与清除语义（PRD §4.4） |
| G-4 | 验证拓扑枚举的记录结构与遍历契约 |
| G-5 | 验证 x86 / x64 编译与行为一致；ARM64 按环境可达性处理 |
| G-6 | 防止已修复的 5 个 P0 缺陷回归 |
| **G-7** | **验证 v1.9 新架构**：进程默认「只记录不碰线程」、TLS 回调延迟应用、位打包原子性 |
| **G-8** | **验证位计数正确性**：`internal::BitsCount` 在 CpuSet 各调用点返回正确结果（指令集兼容性由 TD-006 统一处理，不在本 feature 范围） |

---

## 2. 测试策略

### 2.1 测试层次划分

| 层次 | 覆盖内容 | 工具 | 是否本 PR 范围 |
| --- | --- | --- | --- |
| 单元测试 | 每个 API 的全部 fallback 分支与边界 | MSTest C++ + `AwaysNullGuard` | **是（主要）** |
| 集成测试 | 与本项目既有 thunk（GLPIEx / ThreadGroupAffinity）的协作 | 单元测试内即可覆盖 | 是（并入单测） |
| 系统测试 | 在真实旧系统（XP / Win7）上运行 | 人工 | **否**（本 PR 不含旧系统实机验证） |
| 性能测试 | 系统调用次数与栈占用 | 代码审查 + 必要时埋点 | 否（设计保证零堆分配） |
| 回归测试 | 既有 thunk 未受影响 | 全量单元测试 | 是 |

### 2.2 为什么以单元测试为主

- 项目的 `__YY_Thunks_Unit_Test` + `aways_null_try_get_<Api>` 机制可以在**现代 Windows 上**强制走 fallback 分支，无需真实旧系统。
- CpuSet fallback 的逻辑主体是「Id ↔ 掩码映射」「两阶段查询分支」「拓扑枚举」，全部可在单进程内验证。
- 唯一无法在单测中验证的是「在真实旧系统上系统调用本身的行为」。这部分已在开发阶段通过实机探针验证过（见 Specs §3.7 实测表）。

### 2.3 单元测试组织

| 约定 | 内容 |
| --- | --- |
| 文件 | `src/YY-Thunks.UnitTest/api-ms-win-core-processthreads.UnitTest.cpp` |
| 命名空间 | `api_ms_win_core_processthreads` |
| `TEST_CLASS` 粒度 | **每个 API 一个**（符合用户明确要求） |
| 测试方法命名 | 中文场景名，格式「方法名_场景_预期结果」 |
| 强制 fallback | 类成员 `AwaysNullGuard Guard;` + 构造函数 `Guard \|= YY::Thunks::aways_null_try_get_<Api>;` |
| 断言 | MSTest 宏（`Assert::AreEqual` / `Assert::IsTrue` / `Assert::AreNotEqual`），禁用 `assert` |

### 2.4 测试隔离

| 风险 | 缓解 |
| --- | --- |
| `Set*CpuSets` 修改线程掩码，污染后续用例 | 每个用例末尾用 `RestoreThreadAffinity` 恢复；`TEST_METHOD_CLEANUP` 兜底 |
| **进程默认记录跨用例残留** | 每个用例开头显式 `SetProcessDefaultCpuSets(GetCurrentProcess(), nullptr, 0)` 清除 |
| 用例执行顺序影响结果 | 每个用例开头显式清除状态 |
| **TLS 回调在测试进程中改变其它线程掩码** | 单测全程串行，且不创建额外线程；涉及新线程的用例（V-09 / V-16）单独控制 |
| **一次性标记可能误跳过一个线程** | 涉及新线程的用例必须允许「首个线程可能被跳过」，用重试或创建 2 个线程规避 |
| 单进程内并发 | 除 **TP-F-12**（原子读写撕裂检测）明确需要多线程外，其余全部串行。TP-F-12 用 1 写 N 读，且只在专用 `TEST_CLASS` 内运行，不影响其它用例 |

**需改写的既有 `TEST_METHOD` 清单（v2.1 新增，M7）**

现有 `api-ms-win-core-processthreads.UnitTest.cpp` 中以下用例断言的是 v1.7 语义，必须按 v1.9 改写：

| 位置（约） | 现有断言 | v1.9 新预期 |
| --- | --- | --- |
| L309-324（`SetProcessDefaultCpuSets` 跨组） | 跨组 Id → `FALSE + 813` | 若两个 Id 都合法 → `TRUE` 取首组（单组机上该用例应改为 TM 环境依赖的未覆盖登记，见 §3.2） |
| L630-645（`SetThreadSelectedCpuSets` 跨组） | 同上 | 同上 |
| `线程CpuSet落在进程默认之外_返回未实现且保留进程默认` | `FALSE + 120` | **`TRUE`**（v1.9 支持，见 TP-X-04） |
| `请求超出目标进程亲和性_不得放宽目标进程掩码` | `FALSE + 120` | **`FALSE + 87`**（透出系统错误码，见 TP-S-20） |
| `跨进程线程_正常写入而非误报未实现` | `TRUE` | 保持 `TRUE`，但需确认跨进程映射路径 |

---

## 3. 测试范围

### 3.0 本轮变更清单（v2.0）

**变更来源**：Specs v1.8 → v1.9（架构级方案变更）

| 类别 | 内容 |
| --- | --- |
| **新增测试点** | TP-F-01~TP-F-10（§4.5 全新章节）；TP-S-12/13/14/15/16/17；TP-G-00/TP-G-00b；TP-X-03/TP-X-04；TP-B-05 |
| **修改测试点** | TP-S-06（跨组：`FALSE+120` → v2.1 改为**未覆盖登记**）；TP-S-07（同上）；TP-S-09（越界：`87` → `813`）；TP-I-17（**废弃**，与 Specs §3.8 矛盾）；TP-I-10（无效句柄：`122` → `6`）；TP-I-09（标题改为"不影响长度"）；§3.1 覆盖模块表（设施重命名）；准出条件；§2.4 并发例外 |
| **v2.1 按审查新增** | M1：TP-I-21/TP-I-22（`_uFlags` → 87，且先于句柄）；M3：TP-F-11（对齐）/TP-F-12（无撕裂）/TP-F-13（Mask=0 归零）；M5：TP-S-12/TP-F-08/TP-S-15 加前置断言；M6：TP-S-17 改为纯负向；M7：新增「需改写的既有 TEST_METHOD 清单」；M8：TP-G-09/TP-G-10、TP-T-01~TP-T-09（线程侧，此前完全缺失）、TP-I-19/TP-I-20（`6` 与 `5`）、TP-F-14/15/16（多模块 / DllMain / 重入）、TP-R-05/TP-R-06；M9：TP-B-05 改为扫产物整体助记符 |
| **废弃测试点** | TP-I-17（与 Specs §3.8 直接矛盾，编号保留占位）；TP-F-05（反汇编扫单函数体不可靠，由 TP-B-05 取代，编号保留占位）。TP-S-08b 内容已并入 TP-S-09，编号保留占位 |
| **冲突处置建议** | 若 QA 已有基于 v1.2 的用例集，只需按上表更新对应用例；未列出的用例原样保留 |

### 3.1 覆盖模块

| 模块 | 覆盖方式 |
| --- | --- |
| `GetProcessDefaultCpuSets` fallback | 单测（§4.1） |
| `SetProcessDefaultCpuSets` fallback | 单测（§4.2） |
| `GetThreadSelectedCpuSets` fallback | 单测（§4.1） |
| `SetThreadSelectedCpuSets` fallback | 单测（§4.2） |
| `GetSystemCpuSetInformation` fallback | 单测（§4.3） |
| **`CpuSetThreadAttachCallback`** | 单测（§4.5 新增） |
| `PackCpuSetDefault` / `UnpackCpuSetDefault` | 单测（§4.5，位打包往返） |
| `LoadCpuSetDefault` / `StoreCpuSetDefault` | 单测（§4.5，原子读写） |
| **`internal::BitsCount`**（CpuSet 调用点） | 单测（§4.5，正确性对照）。指令集兼容性由 TD-006 处理 |
| `TryGroupMaskFromCpuSetIds` | 通过 5 个 API 单测间接覆盖 + 边界用例（跨组取首组、混合无效） |
| `CpuSetIdsFromGroupMask` | 同上 |
| `ValidCpuSetMask(_uGroup)` | 通过 Id 有效性用例覆盖 |

### 3.2 不覆盖范围

| 项 | 原因 |
| --- | --- |
| `try_get_*` 成功时的原生转发路径 | 属于既有 thunk 机制，已被项目其他测试覆盖 |
| 真实旧系统上的系统调用行为 | 需真机；开发阶段已用探针验证 |
| ARM64 实机运行 | 环境限制；仅做编译验证（执行由 CI） |
| **跨组 Id 集合（TP-S-06 / TP-S-07 / TP-S-18 / TP-S-19）** | **测试机为单处理器组。组 1 在本机不存在，`TryGroupMaskFromCpuSetIds` 会因「组号超出 `GetActiveProcessorGroupCount()`」返回 813，与「跨组取首组」的预期相反。该分支无自动化覆盖**，仅由代码审查确认。用户裁决（v2.1）：登记为未覆盖，不加测试钩子 |
| **`GetThreadSelectedCpuSets` 的 `Group != 0` 展开（TP-T-07）** | 单组机上无法构造非零组线程。同上 |
| **跨进程正向写入（TP-S-17 的 `TRUE` 路径）** | 需目标进程加载 YY-Thunks + 跨进程读回（IPC）。用户裁决（v2.1）：只保留负向用例（未加载库 → 6），正向路径登记为未覆盖 |
| **跨位数（WOW64）跨进程** | x86 记录只有 `Raw[0]` 有效、x64 用 `Raw[0..1]`，跨位数语义需单独裁决。登记为未覆盖 |
| **共享映射 ACL / PID 复用 / 映射抢占** | 需构造对抗性环境，超出单元测试范围。由代码审查确认「映射名含 PID，需同权限」 |
| 多组机器的 8KB 栈缓冲溢出 | 需 > 170 核机器；仅代码审查 |

---

## 4. 关键测试点

### 4.1 GetProcessDefaultCpuSets / GetThreadSelectedCpuSets

| 编号 | 场景 | 输入 | 预期结果 |
| --- | --- | --- | --- |
| TP-G-01 | `_puRequiredIdCount` 为 NULL | `(h, NULL, 0, NULL)` | `FALSE`，`LastError = 87` |
| **TP-G-00** | **`_hProcess` 为 NULL（v1.9 变更）** | `GetProcessDefaultCpuSets(NULL, NULL, 0, &n)` | **`FALSE` + `LastError = 6`**（原生实测；v1.8 及更早误写为"NULL 表示当前进程"）。对应 P0-3 回归 |
| **TP-G-00b** | 当前进程须显式传句柄 | `GetProcessDefaultCpuSets(GetCurrentProcess(), NULL, 0, &n)` | `TRUE`（或 `FALSE + 122` 若集合非空），**不是** 6 |
| TP-G-02 | 集合为空 + 缓冲区 NULL | 先清除，再 `(h, NULL, 0, &n)` | `TRUE`，`n = 0`，`LastError` 不变 |
| TP-G-03 | 集合非空 + 缓冲区 NULL | 先 `Set(1 id)`，再 `(h, NULL, 0, &n)` | `FALSE`，`LastError = 122`，`n = 1` |
| TP-G-04 | 缓冲区恰好够 | `(h, buf, 1, &got)` | `TRUE`，`got = 1`，`buf[0]` 等于设置的 Id |
| TP-G-05 | 缓冲区不足 | `(h, buf, 0, &got)` | `FALSE`，`LastError = 122`，`got = 1`（回填**所需**数） |
| TP-G-06 | 缓冲区超出 | `(h, buf, 5, &got)` | `TRUE`，`got = 1` |
| TP-G-07 | 多 Id 集合 | 先 `Set(3 ids)`，再两阶段查询 | `n = 3`，第二次 `TRUE` 且 `got = 3`，集合内容一致 |
| TP-G-08 | `n > 0` 时 `LastError` 不为 122 | 先 `Set(1 id)`，再 `(h, NULL, 0, &n)` | 返回值必须是 `FALSE`（**回归 P0-2**：PR 曾返回 `TRUE`） |
| **TP-G-09** | **「从未设置」与「已清除」等价**（v2.1 新增，V-02） | ① 进程启动后首次 `Get`；② `Set(1 id)` → `Set(NULL,0)` → `Get` | 两种状态都返回 `TRUE + n=0`。Specs D-10：掩码 0 是唯一哨兵 |
| **TP-G-10** | **`GetProcessDefaultCpuSets(NULL, ...)` 优先于 `_puRequiredIdCount` 判空？** | `(NULL, NULL, 0, NULL)` | `FALSE` + `LastError = 87`（`_puRequiredIdCount` 判空先于句柄校验，与 §3.2 实现逻辑第 2 步一致） |

**线程侧（`GetThreadSelectedCpuSets`，v2.1 补充——此前完全缺失）**

| 编号 | 场景 | 输入 | 预期结果 |
| --- | --- | --- | --- |
| **TP-T-01** | `_puRequiredIdCount` 为 NULL | `(h, NULL, 0, NULL)` | `FALSE` + `LastError = 87` |
| **TP-T-02** | **未设置态 → n = 0**（D-11） | 前置：线程掩码等于进程亲和性掩码（`Group=0, Mask=进程掩码`）；再 `Get` | `TRUE` + `n = 0` |
| **TP-T-03** | **线程掩码等于所属进程亲和性掩码时视为未设置**（v2.2 修正） | 同 TP-T-02 | `n = 0`，不是 `n = 位宽`。判据依据：线程亲和性不可能大于进程亲和性，最大值就是进程亲和性 |
| **TP-T-04** | 已设置态 → 返回实际 Id | 前置：`SetThreadSelectedCpuSets(cur, {CPU4})`；再 `Get` | `n = 1`，`ids[0] == CPU4 的 Id` |
| **TP-T-05** | 两阶段查询（非空集合） | 前置 `Set({CPU4})`；`(cur, NULL, 0, &n)` | `FALSE` + `LastError = 122`，`n = 1` |
| **TP-T-06** | 缓冲区不足 / 恰好 / 超出 | 前置 `Set({CPU4, CPU5})` | 不足 → `FALSE + 122` + 回填 2；恰好 → `TRUE + got=2`；超出 → `TRUE + got=2` |
| **TP-T-07** | **`Group != 0` 时按 `组号 × 位宽 + 位序` 展开** | 单组机上不可构造非零组线程 → **登记为未覆盖**（见 §3.2） | — |
| **TP-T-08** | **`NULL` 线程句柄 → 6** | `(NULL, NULL, 0, &n)` | `FALSE` + `LastError = 6`（不归一化为当前线程） |
| **TP-T-09** | **清除后回到未设置态** | 前置 `Set({CPU4})` → `Set(cur, NULL, 0)` → `Get` | `TRUE` + `n = 0` |

### 4.2 SetProcessDefaultCpuSets / SetThreadSelectedCpuSets

| 编号 | 场景 | 输入 | 预期结果 |
| --- | --- | --- | --- |
| TP-S-01 | 清除（`NULL, 0`） | 先设 1 id，再 `(h, NULL, 0)` | `TRUE`，随后 `Get` 的 `n = 0` |
| TP-S-02 | 清除（`ids, 0`，ids 非空） | 先设 1 id，再 `(h, &dummy, 0)` | `TRUE`，随后 `Get` 的 `n = 0` |
| TP-S-03 | `NULL` + count > 0 | `(h, NULL, 1)` | `FALSE`，`LastError = 87`（**不复刻崩溃**） |
| TP-S-04 | 单 Id 设置 | `(h, &id_of_LP0, 1)` | `TRUE`，`LastError` 不变 |
| TP-S-05 | 多个同组 Id | `(h, ids3, 3)` | `TRUE` |
| **TP-S-06** | **跨组 Id（v2.1 改为环境依赖，见 §3.2）** | 构造 `{组0 Id, 组1 Id}`，两者都是本机合法 Id | **在单组测试机上无法执行**：组 1 不存在 → 会得到 `FALSE + 813`，与预期相反。**登记为「跨组丢弃分支无自动化覆盖」**，仅由代码审查确认 |
| **TP-S-07** | **跨组集合含非法 Id** | 第一组合法 + 第二组位序越界 | 同上，单组机上不可执行。**登记为未覆盖** |
| TP-S-08 | 本机不存在的 Id（组号越界） | 构造 `Id = kCpuSetIdBitCount * GetActiveProcessorGroupCount()` | `FALSE` + `LastError = 813`（单组机上该 Id 的组号 = 1 > 0 = 组数 → 越界） |
| TP-S-09 | 组 0 内位序越界 | 构造 `Id = dwNumberOfProcessors`（本机 32，组号 0，位序 32） | `FALSE` + `LastError = 813`（由 `ValidCpuSetMask` 判定，**不是** 87） |
| TP-S-10 | 失败时 `LastError` 设置 | 任意失败分支 | `GetLastError() != 0` |
| TP-S-11 | 成功时 `LastError` 不变 | 先 `SetLastError(12345)`，再成功 `Set`（含清除路径） | `GetLastError() == 12345` |
| **TP-S-12** | **`SetProcessDefaultCpuSets` 不改变已存在线程**（v1.9 核心） | **前置**：先把当前线程掩码设成与目标**不同**的值（如目标 `{CPU0}` 时先设 `{CPU1}`）。然后 `SetProcessDefaultCpuSets({CPU0})` → 再读当前线程掩码 | 两次掩码**完全相同**（且等于前置值，不等于目标值）。前置断言失败与断言失败用不同消息区分 |
| **TP-S-13** | **`SetProcessDefaultCpuSets` 不改变进程亲和性**（v1.9 核心） | 记录 `GetProcessAffinityMask` → `Set({CPU0})` → 再读 | 两次进程掩码**完全相同** |
| **TP-S-14** | **`NULL` 句柄返回 6** | `SetProcessDefaultCpuSets(NULL, &id, 1)` | `FALSE` + `LastError = 6` |
| **TP-S-15** | **位打包往返（x86/x64 分别验证）** | **前置**：先清除进程默认；再 `Set({Id})` → `Get` 读回 | 读回的 Id 与设置的**完全相同**。前置清除保证不会因"恰好已等于目标值"而假通过。直接覆盖 P0-1 回归 |
| **TP-S-16** | **全掩码往返** | `Set(所有本机 Id)` → `Get` | 读回集合与设置集合完全一致（覆盖 `Mask = ~0` 边界） |
| **TP-S-17** | **跨进程：目标进程未加载 YY-Thunks → 6**（v2.1 改为纯负向用例） | 对 `CREATE_SUSPENDED` 子进程（未链入 YY-Thunks）设置 | `FALSE` + `LastError = 6`。**正向路径（跨进程成功写入）与跨位数（WOW64）登记为未覆盖**，见 §3.2 |
| **TP-S-18** | **`SetThreadSelectedCpuSets` 跨组取首组**（v2.1 新增，与 TP-S-06 同环境限制） | 同 TP-S-06 的构造 | 单组机上不可执行。**登记为未覆盖** |
| **TP-S-19** | **`SetThreadSelectedCpuSets` 跨组含非法 Id → 813** | 同 TP-S-07 的构造 | 单组机上不可执行。**登记为未覆盖** |
| **TP-S-20** | **请求位超出进程亲和性 → 87 且不放宽进程掩码**（v2.1 新增） | 前置：收窄进程亲和性到 `0x1`；再 `SetThreadSelectedCpuSets(cur, {CPU1})` | `FALSE` + `LastError = 87`；**进程掩码仍为 `0x1`**（不被放宽） |
| **TP-S-21** | **跨进程线程需 `THREAD_SET_INFORMATION`**（v2.1 新增） | 对子进程线程用仅 `THREAD_SET_LIMITED_INFORMATION` 的句柄 | `FALSE` + `LastError = 5` |

### 4.3 GetSystemCpuSetInformation

| 编号 | 场景 | 输入 | 预期结果 |
| --- | --- | --- | --- |
| TP-I-01 | `_puReturnedLength` 为 NULL | `(NULL, 0, NULL, NULL, 0)` | `FALSE`，`LastError = 87` |
| TP-I-02 | 两阶段查询 | `(NULL, 0, &len, NULL, 0)` | `FALSE`，`LastError = 122`，`len > 0` |
| TP-I-03 | `len` 是记录大小的整数倍 | 同 TP-I-02 | `len % sizeof(SYSTEM_CPU_SET_INFORMATION) == 0` |
| TP-I-04 | 缓冲区不足 | `(buf, len-1, &got, NULL, 0)` | `FALSE`，`LastError = 122`，`got = len` |
| TP-I-05 | 缓冲区恰好 | `(buf, len, &got, NULL, 0)` | `TRUE`，`got = len` |
| TP-I-06 | 缓冲区超出 | `(buf, len+64, &got, NULL, 0)` | `TRUE`，`got = len` |
| TP-I-07 | 记录遍历（回归 P0-1） | 拿到缓冲后按 `Size` 前进 | **遍历出的记录数 == `len / sizeof(SYSTEM_CPU_SET_INFORMATION)`**，且每条 `Size == sizeof(SYSTEM_CPU_SET_INFORMATION)`（不能只断言 `>= 1`，否则 off-by-one 无法捕获） |
| TP-I-08 | 记录数等于逻辑处理器数 | 同 TP-I-07 | 记录数 == `GetSystemInfo().dwNumberOfProcessors`（单组场景） |
| TP-I-09 | `Process` 参数不影响长度 | 分别传 `NULL` 与 `GetCurrentProcess()` | 两次 `len` 完全相同 |
| TP-I-10 | `Process` 传无效句柄 + 空缓冲 | `(NULL, 0, &len, (HANDLE)0x1234, 0)` | `FALSE` + `LastError = 6`（无效句柄先于缓冲区判定） |
| **TP-I-19** | **`Process` 传无效句柄 + 有效缓冲**（v2.1 新增，V-06） | `(buf, 4096, &len, (HANDLE)0x1234, 0)` | `FALSE` + `LastError = 6` |
| **TP-I-20** | **仅 `SYNCHRONIZE` 权限的句柄 → 5**（v2.1 新增，V-06） | `CreateProcess` 子进程 → `OpenProcess(SYNCHRONIZE, ...)` → 传入 | `FALSE` + `LastError = 5`（`ERROR_ACCESS_DENIED`） |
| **TP-I-21** | **`_uFlags != 0` → 87 且 len = 0**（v2.1 新增，修 M1） | `(NULL, 0, &len, NULL, 1)` / `2` / `4` / `8` / `0x10` / `0x80000000` | 全部 `FALSE` + `LastError = 87`，`len == 0`。**SDK 把该参数标为 `_Reserved_`，不是过滤器位** |
| **TP-I-22** | **`_uFlags` 先于 `_hProcess` 校验**（v2.1 新增，V-07） | `(NULL, 0, &len, (HANDLE)0xDEAD, 1)` | `FALSE` + `LastError = 87`（**不是 6**） |
| TP-I-11 | `AllFlags` 恒 0（回归 R-006） | 遍历所有记录 | 每条 `AllFlags == 0` |
| TP-I-12 | `Type` 字段 | 遍历所有记录 | 每条 `Type == CpuSetInformation` |
| TP-I-13 | `Group` 字段 | 遍历所有记录 | 每条 `Group == 0` |
| TP-I-14 | `Id` 与 LP 索引一致 | 遍历所有记录（记录顺序不保证） | 存在 `Id == LogicalProcessorIndex` 的记录（组 0、位宽内） |
| TP-I-15 | `CoreIndex` 归并（SMT） | 遍历所有记录统计 `CoreIndex` 去重数；另调 `GetLogicalProcessorInformationEx(RelationProcessorCore)` 取物理核数 | `去重数 <= 记录数` **且** `去重数 == 物理核数`（若 GLPIEx 可用）。这样断言不依赖「测试机是否启用 SMT」 |
| TP-I-16 | `LogicalProcessorIndex` 无重复 | 遍历所有记录 | 无两个记录有相同 `LogicalProcessorIndex` |
| TP-I-18 | `_pInformation == NULL` 但 `_cbInformation > 0` | `(NULL, 4096, &len, NULL, 0)` | 原生实测：`FALSE` + `LastError = 998`（`ERROR_NOACCESS`）+ `len = 0`。Fallback 返回 `FALSE` + `ERROR_INSUFFICIENT_BUFFER` + `len = 所需`；**任何情况下都不得崩溃** |
| **TP-I-17（已废弃）** | ~~`Flags` 参数被忽略~~ | — | **v2.1 废弃**：与 Specs §3.8「`_uFlags != 0` → 87」直接矛盾。编号保留占位，内容由 TP-I-21 / TP-I-22 取代 |

### 4.4 跨 API 一致性

| 编号 | 场景 | 预期结果 |
| --- | --- | --- |
| TP-X-01 | `GetSystemCpuSetInformation` 的 Id 可被 `SetThreadSelectedCpuSets` 接受 | **先断言**枚举结果中存在 `AllFlags == 0` 的记录（验证 R-006 已修），再取前 3 个 Id，`Set` 应返回 `TRUE` |
| TP-X-02 | 枚举→设置→读回闭环 | 取枚举的前 2 个 Id → `SetThreadSelectedCpuSets` → `GetThreadSelectedCpuSets` 返回相同集合 |
| **TP-X-03** | **进程与线程路径互不干扰（v1.9 语义）** | `SetProcessDefaultCpuSets({CPU0})` 后，对当前线程 `SetThreadSelectedCpuSets({CPU4})` → `TRUE`；`GetThreadSelectedCpuSets` 返回 `{CPU4}`；`GetProcessDefaultCpuSets` 仍返回 `{CPU0}` |
| **TP-X-04** | **线程选择可落在进程默认之外** | 进程默认 `{CPU0}` + 线程 `{CPU4}`（本机 ≥ 5 个处理器时）→ `SetThreadSelectedCpuSets` 返回 `TRUE`，`GetThreadSelectedCpuSets` 返回 `{CPU4}` |

### 4.5 v1.9 新增机制（内部设施）

| 编号 | 场景 | 输入 | 预期结果 |
| --- | --- | --- | --- |
| **TP-F-01** | **位打包往返 — x86** | `Pack({Group=7, Mask=0xA5A5A5A5})` → `Unpack` | 完全还原 `(7, 0xA5A5A5A5)`。**此用例必须在 x86 平台执行**，是 P0-1 的直接回归 |
| **TP-F-02** | **位打包往返 — x64** | `Pack({Group=7, Mask=0xA5A5A5A5A5A5A5A5})` → `Unpack` | 完全还原。验证 64 位掩码被正确拆到 `Raw[0]` + `Raw[1]` |
| **TP-F-03** | 位打包边界 | `Mask = 0`、`Mask = ~0`、`Group = 0xFFFF` | 全部往返正确；`Mask = 0` 时 `Group` 被强制归零 |
| **TP-F-04** | **`internal::BitsCount` 在 CpuSet 调用点的正确性** | `0` / 单个 bit / `~0` / `0xA5A5...` / 随机 100 个掩码 | 与参考实现（逐位计数）结果完全一致。**不验证指令集**：`internal::BitsCount` 的 POPCNT 依赖属既有问题 TD-006，由用户统一处理 |
| **TP-F-11** | **`CpuSetDefault` 对齐断言**（v2.1 新增，M3） | `static_assert` + 运行期断言 | x64：`((ULONG_PTR)&pData->CpuSetDefault & 15) == 0`（`cmpxchg16b` 未对齐会 `#GP`）；x86：`& 7 == 0`。同时 `static_assert(sizeof(CpuSetDefaultRecord) == 2 * sizeof(void*))` |
| **TP-F-12** | **原子读写无撕裂**（v2.1 新增，M3） | 1 写线程交替 `Store({0, 0x1})` 与 `Store({1, 0x80000000})`；N 读线程循环 `Load` | 每次读到的 `(Group, Mask)` 必须是 `(0, 0x1)` 或 `(1, 0x80000000)` 之一，**不得出现 `(0, 0x80000000)` 等撕裂组合**；x86 另断言 `Raw[1] == 0` |
| **TP-F-13** | **`Mask == 0` 时 `Group` 被归零**（v2.1 新增，M3） | `Store({Group=2, Mask=0})` → `Load` | 读回 `Group == 0`、`Mask == 0` |
| **TP-F-06** | **TLS 回调：新线程继承** | **前置**：设进程默认 `{CPU0}` → **创建 2 个线程**（规避一次性标记误跳过首个）→ 让两个线程都等到 `THREAD_ATTACH` 完成后各自读自己的 `GetThreadGroupAffinity` | **至少第 2 个线程**掩码 == `0x1`。用 `Logger::WriteMessage` 输出两个线程各自的实际掩码，便于诊断 |
| **TP-F-07** | **TLS 回调：已存在线程不受影响** | 与 TP-S-12 合并（同一条用例同时断言 API 侧与回调侧） | 见 TP-S-12 |
| **TP-F-08** | **TLS 回调：无进程默认时零动作** | **前置**：清除进程默认 → 记录创建线程当前掩码 M → `CreateThread` → 新线程（继承 M）读自己掩码 | 新线程掩码 == M（未被改动）。**前置断言 M 已知且非 0** |
| **TP-F-09** | **`THREAD_ATTACH` 实际到达计数**（诊断前置，非准出） | 在回调用静态计数器记录 `THREAD_ATTACH` 次数与每次 TID | 只输出观测结果，**不断言「伪 ATTACH 一定存在」**。用于解释 TP-F-06 中"首个线程是否被跳过" |
| **TP-F-14** | **多模块重复回调只写一次**（v2.1 新增，V-12） | 在回调内加静态计数器统计 `SetThreadGroupAffinity` 的实际调用次数；创建 1 个新线程 | 计数器增量 == 1（第 2..N 个模块的回调读到目标值后返回） |
| **TP-F-15** | **`DllMain` 内 `CreateThread` 能继承**（v2.1 新增，V-16） | 在测试 DLL 的 `DllMain(DLL_PROCESS_ATTACH)` 内设进程默认并 `CreateThread` | 新线程掩码 == 进程默认。**若一次性标记误跳过，需创建 2 个线程** |
| **TP-F-16** | **重入加载不动加载线程亲和性**（v2.1 新增，V-18） | **前置**：设进程默认 `{CPU0}`，记录加载线程掩码 L → 在 `DllMain(PROCESS_ATTACH)` 内重入 `LoadLibrary` 另一个 DLL | 加载线程掩码仍 == L（未被设为 `{CPU0}`） |
| **TP-F-10** | 跨进程映射打开失败语义 | `SetProcessDefaultCpuSets(未加载 YY-Thunks 的进程句柄, ...)` | `FALSE` + `LastError = 6` |

---

## 5. 构建验证（由 `sdd-build` 技能执行，非单元测试）

| 编号 | 项 | 命令 / 方式 | 通过标准 |
| --- | --- | --- | --- |
| TP-B-01 | x86 编译 | `msbuild /p:Platform=Win32` | 成功，无新增 warning |
| TP-B-02 | x64 编译 | `msbuild /p:Platform=x64` | 成功，无新增 warning |
| TP-B-03 | ARM64 编译 | `msbuild /p:Platform=ARM64` | 成功；若当前环境无 ARM64 工具链，明确记录为「环境不支持，已跳过」并从准出条件移除（不得写成「若环境支持」这种不可判定表述） |
| TP-B-04 | 多 `YY_Thunks_Target` 编译 + 链接期导入表比对 | `__WindowsNT5_1` / `__WindowsNT6_1` / `__WindowsNT10_10240` 三档，每档附 `dumpbin /imports` | 三档均 `EXIT=0`；`< 10_10240` 档的导入表**不含** CpuSet 5 个 API（由 thunk 接管）；`>= 10_10240` 档全部由系统提供 |
| **TP-B-05（已废弃）** | ~~产物整体无 POPCNT~~ | — | **v2.2 撤销**：用户裁决本 feature **必须使用 `internal::BitsCount`**，其 POPCNT 依赖由 TD-006 统一处理，不在本 feature 范围。编号保留占位 |

**TP-B-04 是关键项**。历史上它被写成「验证动态解析是否避免了静态导入」，方向是错的——正确的判据是：

- `Target = 5_1/6_0`：导入表**不应**出现 `GetLogicalProcessorInformationEx` / `GetThreadGroupAffinity` / `SetThreadGroupAffinity`（应绑定到本项目 fallback）；
- `Target = 6_1`：导入表**应**出现上述 3 个 API，且必须能在目标系统（Win7/2008 R2）的真实导出表中找到——这说明静态导入有效，而不是缺陷；
- `>= 10_10240`：CpuSet 5 个 API 全部由系统提供，导入表出现它们是正常的。

判定「是否误用 `::` 导致加载失败」的正确方法不是只看有无静态导入，而是**把导入表的每个 API 与目标系统的最低版本导出表比对**（可参考 `src/YY.Depends.Analyzer/Config/x64/6.1.7600.txt`）。已完成的验证结果见 `architecture/ARCH.md` §8。

## 5bis. 代码审查验证项（非自动化）

| 编号 | 项 | 验证方式 | 通过标准 |
| --- | --- | --- | --- |
| TP-R-01 | 零堆分配 | 人工阅读 fallback 路径 | 无 `new` / `malloc` / `VirtualAlloc` / STL 容器 |
| TP-R-02 | 栈占用 | 人工估算 | 单函数栈帧 < 9KB（GLPIEx 8KB 缓冲为主） |
| TP-R-03 | VC6 语法兼容 | 人工核对 + 编译 | 无 STL 容器、无范围 `for`、无 `{}` 初始化 |
| TP-R-04 | SAL 标注完整性 | 人工核对 | 全部 `_Out_` / `_In_reads_` / `_Out_writes_to_` 标注正确 |
| **TP-R-05** | **无 `SetLastError(ERROR_CALL_NOT_IMPLEMENTED)`**（v2.1 新增，V-15） | 全文搜索 CpuSet 实现段 | 0 处。拓扑查询失败必须透传系统错误码 |
| **TP-R-06** | **无 `SetProcessAffinityMask` 调用**（v2.1 新增，v1.9 核心约束） | 全文搜索 CpuSet 实现段 | 0 处。本方案完全不碰进程亲和性 |

## 5ter. 回归验证

| 编号 | 项 | 验证方式 | 通过标准 |
| --- | --- | --- | --- |
| TP-N-07 | 既有测试未回归 | 全量单测 | 全部通过。**例外**：v1.9 有意变更语义的用例（见 §3.0「需改写的既有 TEST_METHOD」）在改写后通过，不得按旧预期阻塞 |
| TP-N-08 | **fallback 守卫生效性自检** | 每个 `TEST_CLASS` 的 `TEST_METHOD_INITIALIZE` 断言 `YY::Thunks::aways_null_try_get_<ApiName> == true` | 断言通过。若某用例遗漏 `Guard \|= ...`，该断言立即失败，避免假通过原生 API |

## 6. 准入 / 准出条件

### 6.1 准入

- Specs 已经过 AI 技术审查，无阻塞项。
- Plan 已生成，测试点已映射到任务。
- 单元测试工程可构建。

### 6.2 准出

| 条件 | 标准 |
| --- | --- |
| 用例通过率 | 100% |
| **平台门禁** | 单元测试必须在 **x86 与 x64 两个平台**各执行一遍（用户确认由 CI 双平台检查）。P0-1（x86 位打包错误）**只在 x86 出现**，仅 x64 执行无法捕获 |
| 关键回归用例 | TP-G-00（NULL 句柄）、TP-G-08、TP-I-07、TP-I-21、TP-S-01、**TP-S-12**（不碰线程）、**TP-S-13**（不碰进程亲和性）、**TP-S-15**（位打包往返，x86 必过）、**TP-F-11**（对齐）、**TP-F-12**（无撕裂）必须全部通过 |
| 多 Target 编译 | TP-B-04 全部通过 |
| **位计数正确性** | TP-F-04 通过（`internal::BitsCount` 在各调用点结果正确） |
| 静态分析 | 无高置信度安全告警 |
| **代码审查项** | TP-R-05（无 `120`）、TP-R-06（无 `SetProcessAffinityMask`）通过 |
| 已知未覆盖项 | §3.2 全部在交付说明中列明 |

---

## 7. 风险与应对

| 风险 | 影响 | 应对 |
| --- | --- | --- |
| 测试机的处理器数 < 某测试假定的值 | 部分用例（如 CoreIndex 归并）行为不同 | 用例中动态取 `GetSystemInfo().dwNumberOfProcessors`，不硬编码 |
| 测试机有多处理器组 | `Group == 0` 过滤导致记录数少于处理器总数 | 用例中用 `GetActiveProcessorGroupCount()` 判断并调整期望 |
| `Set*CpuSets` 污染后续用例 | 后续用例拿到非预期亲和性 | `TEST_METHOD_CLEANUP` 统一恢复；每个用例开头显式清除 |
| `AwaysNullGuard` 未生效 | 测到的是原生而非 fallback | 增加一条「断言 fallback 生效」的前置检查（如 `aways_null_try_get_Xxx` 标志位为 `true`） |

---

## 8. 变更历史

| 版本 | 日期 | 变更说明 | 作者 |
| --- | --- | --- | --- |
| v1.0 | 2026-11-05 | 首次创建。 | SDD Agent |
| v1.1 | 2026-11-05 | 按 [REVIEW-TESTPLAN.md](../review/REVIEW-TESTPLAN.md) v1.0 修订：新增 TP-I-18（`_pInformation=NULL` + 非零 `_cbInformation`，实测原生返回 998 而非 122）、TP-N-08（fallback 守卫生效性自检，防假通过）、TP-S-08b（组 0 内位序越界的实测确认：原生 813 / Fallback 87）；强化 TP-I-07（记录数须与 `len` 自洽，不能只断言 `>= 1`）；修正 TP-I-15 / TP-X-01 / TP-S-09 / TP-S-11 的模糊或条件式断言；拆分章节 5 为构建验证（TP-B）/ 代码审查（TP-R）/ 回归（TP-N）。 | SDD Agent |
| v1.2 | 2026-11-06 | 补充 TP-N-07 / TP-N-08 回归项；明确 ARM64 的「环境不支持则跳过」判定方式。 | SDD Agent |
| **v2.0** | **2026-11-11** | **按 Specs v1.9 架构变更增量更新**（不删除既有有效测试点）。**来源**：Specs v1.8→v1.9（进程默认改为「只记录 + TLS 延迟应用」）。**新增**：§4.5 全新章节（TP-F-01~TP-F-10，覆盖位打包、原子读写、`CpuSetBitsCount`、TLS 回调）；TP-S-06/TP-S-07 重写（跨组从「813」改为「取首组 + 丢弃」，含非法 Id 仍报 813）；TP-S-09 更新（越界改由 `ValidCpuSetMask` 判定，返回 813 而非 87）；新增 TP-S-12~TP-S-17（不碰线程、不碰进程亲和性、NULL 句柄、位打包往返、全掩码、跨进程）；新增 TP-G-00/TP-G-00b（`GetProcessDefaultCpuSets(NULL)` 返回 6，P0-3 回归）；新增 TP-X-03/TP-X-04（进程/线程独立、线程可落在进程默认之外）；新增 TP-B-05（反汇编无 POPCNT）；目标新增 G-7/G-8；测试隔离补充「进程默认记录跨用例残留」与「一次性标记可能误跳过一个线程」。**修改**：§3.1 覆盖模块表按新设施名更新；准出条件新增 TP-S-12/13/15 与 TP-B-05。**废弃**：无（TP-S-08b 合并入 TP-S-09，编号保留占位）。 | SDD Agent |
| **v2.1** | **2026-11-11** | **按 AI 测试策略与计划审查（review-protocol-v1）修订**，结论「需补充后复审」。修复 M1（TP-I-17 与 Specs §3.8 矛盾 → 废弃，新增 TP-I-21/22）、M2（跨组用例在单组机不可执行 → 按用户裁决登记为未覆盖）、M3（原子读写零覆盖 → 新增 TP-F-11/12/13）、M4（x86 不执行单测 → 准出加双平台门禁，用户确认 CI 两者都查）、M5（假通过前置 → TP-S-12/TP-F-08/TP-S-15 加前置断言）、M6（跨进程不可判定 → 按用户裁决改为纯负向）、M7（与既有单测语义冲突 → 新增「需改写的既有 TEST_METHOD 清单」）、M8（补齐 V-06/07/08/11②/12/15/16/18 与线程侧 9 条）、M9（反汇编扫单函数不可靠 → 改为扫产物整体助记符）。 | SDD Agent |
