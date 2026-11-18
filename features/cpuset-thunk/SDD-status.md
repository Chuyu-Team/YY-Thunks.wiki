# SDD 执行状态 - cpuset-thunk

- 特性：cpuset-thunk
- 整体状态：🔄 验证中
- 风险等级：`L3`
- 步骤进度：19 / 19
- 当前步骤：无
- 当前决策门：G1 - 范围基线
- 最后更新：2026-11-18 20:44:44 +08:00

## 关联文档与已生成文件

- implementation：[src/Thunks/api-ms-win-core-processthreads.hpp](../../../src/Thunks/api-ms-win-core-processthreads.hpp)（v2.0）
- prd：[prd/PRD.md](prd/PRD.md)（v1.1）
- change：[docs/features/cpuset-thunk/changes/change-002-cross-arch-reject-and-multigroup.md](changes/change-002-cross-arch-reject-and-multigroup.md)（v1.0）
- test-plan：[docs/features/cpuset-thunk/testing/TESTPLAN.md](testing/TESTPLAN.md)（v2.2）
- architecture：[docs/features/cpuset-thunk/architecture/ARCH.md](architecture/ARCH.md)（v2.2）
- plan：[docs/features/cpuset-thunk/plan/PLAN.md](plan/PLAN.md)（v2.2）
- wiki：[ThunksList.md](../../../ThunksList.md)
- contributing：[CONTRIBUTING.md](../../../CONTRIBUTING.md)
- spec：[docs/features/cpuset-thunk/specs/SPEC.md](specs/SPEC.md)（v1.15）
- test-case：[docs/features/cpuset-thunk/testing/TESTCASE.md](testing/TESTCASE.md)（v2.2）
- review：[docs/features/cpuset-thunk/review/REVIEW-IMPLEMENTATION-2026-11-18-20-26-50.md](review/REVIEW-IMPLEMENTATION-2026-11-18-20-26-50.md)（v1.0）
- architecture-overview：[ARCHITECTURE.md](../../../ARCHITECTURE.md)

## 决策门

- 🟡 待确认 G1 - 范围基线
- 🟡 待确认 G2 - 高影响设计
- ✅ 已完成 G3 - 交付

## 步骤

> 图例：⬜ 未开始　🔄 进行中　✅ 已完成　⏭ 已跳过　🟡 待确认、待重新验证或已阻塞　❌ 未通过

- ✅ 1 - 需求接收
- ✅ 2 - 可行性检查
- ✅ 3 - 生成需求文档（PRD）
- ✅ 4 - 生成规格说明（Specs）
- ✅ 5 - AI 技术审查
- ✅ 6 - 生成需求架构文档
- ✅ 7 - 更新 Wiki
  - ✅ 已完成 T-19：更新 ThunksList.md 5 条 CpuSet 条目
    - 已完成：精简至最长 160 字符，加 * 前缀，标注跨进程 Id 不一致与错误码差异
  - ⬜ 未开始 T-41：更新 ThunksList.md
- ✅ 8 - 测试策略与测试计划
- ✅ 9 - AI 测试策略与计划审查
- ✅ 10 - 生成实施计划
- ✅ 11 - 详细测试用例
- ✅ 12 - AI 详细测试用例审查
- ✅ 13 - 骨架构建验证
- ✅ 14 - 实现
  - ✅ 已完成 T-04：移除 __CountAffinityMask 复用 internal::BitsCount
    - 已完成：删除 Fallback::__CountAffinityMask，2 处改用 internal::BitsCount(static_cast<size_t>(...))，x86/x64 编译 EXIT=0
  - ✅ 已完成 T-26：重写 SetProcessDefaultCpuSets
    - v1.12 完成
  - ✅ 已完成 T-27：重写 GetProcessDefaultCpuSets
    - v1.12 完成
  - ✅ 已完成 T-28：重写 SetThreadSelectedCpuSets
    - v1.12 完成
  - ✅ 已完成 T-29：重写 GetThreadSelectedCpuSets
    - 重新验证通过：代码未因缓存下沉/常量收敛而改变行为，双平台 75/75 通过
  - ✅ 已完成 T-30：GetSystemCpuSetInformation 错误码透传
    - 重新验证通过：代码未因缓存下沉/常量收敛而改变行为，双平台 75/75 通过
  - ✅ 已完成 T-31：实现 TLS 回调
    - v1.12 完成
  - ✅ 已完成 T-20：扩展 YY_ThunksSharedData
    - 重新验证通过：代码未因缓存下沉/常量收敛而改变行为，双平台 75/75 通过
  - ✅ 已完成 T-21：实现位打包/解包
    - Mask 在前/Group 在后；无 align，static_assert 固化
  - ✅ 已完成 T-22：实现原子读写
    - 重新验证通过：代码未因缓存下沉/常量收敛而改变行为，双平台 75/75 通过
  - ✅ 已完成 T-23：实现 CpuSetBitsCount
    - 各调用点已用 internal::BitsCount，无本地实现
  - ✅ 已完成 T-24：重写 Id 组掩码转换
    - TryGroupMaskFromCpuSetIds 撤销自建记忆化，直接调 ValidCpuSetMask；补齐跨组 Id 的有效性校验（丢弃前先校验）；x64/x86 双平台各 75/75 通过
  - ✅ 已完成 T-25：实现跨进程映射打开
    - OpenSharedDataForProcess 已改用目标进程 _uProcessId 拼映射名（修复跨进程写到本进程的 P0）；回归测试「跨进程Set不得污染本进程记录」通过
  - ✅ 已完成 T-43：ValidCpuSetMask 多组实现
    - 改为按组号缓存处理器数量（g_ProcessorCountCache[64]，值=数量+1），抽出 kMaxProcessorGroupCount 常量，删除匿名 namespace 改用 static；x64/x86 双平台各 75/75 通过
- ✅ 15 - 构建与验证闭环
  - ✅ 已完成 T-32：位打包与 CpuSetBitsCount 单测
    - x64/x86 各 75/75 processthreads 通过；位打包往返、结构对齐、掩码为零归零均覆盖
  - ✅ 已完成 T-33：重写 GetProcessDefaultCpuSets 测试
    - x64/x86 各 75/75 processthreads 用例通过（含跨进程污染回归）
  - ✅ 已完成 T-34：重写 SetProcessDefaultCpuSets 测试
    - x64/x86 各 75/75 processthreads 用例通过（含跨进程污染回归）
  - ✅ 已完成 T-35：重写 GetThreadSelectedCpuSets 测试
    - x64/x86 各 75/75 processthreads 用例通过（含跨进程污染回归）
  - ✅ 已完成 T-36：重写 SetThreadSelectedCpuSets 测试
    - x64/x86 各 75/75 processthreads 用例通过（含跨进程污染回归）
  - ✅ 已完成 T-37：重写 GetSystemCpuSetInformation 测试
    - GetSystemCpuSetInformation 多组枚举、长度探测、Flags 校验用例 x64/x86 通过
  - ✅ 已完成 T-38：新增 TLS 回调测试
    - CpuSetThreadAttach 两用例（继承进程默认、无默认时不改动）x64/x86 通过
  - ✅ 已完成 T-39：改写既有 v1.7 语义用例
    - x64/x86 各 75/75 通过
  - ✅ 已完成 T-40：新增跨 API 一致性测试
    - CpuSetCrossApi 4 用例 x64/x86 通过
- ✅ 16 - AI 审查
- ✅ 17 - 人工审查
- ✅ 18 - 维护项目架构总览
- ⏭ 19 - 维护编码规范
  - 原因：已检查 CONTRIBUTING.md（含 LastError 规范），本轮无新增编码/测试规范

## 已废除任务

| 任务编号 | 任务名称 | 归属步骤 | 废除前状态 | 被解除的依赖方 | 废除原因 | 废除时间 |
| --- | --- | --- | --- | --- | --- | --- |
| T-25 | 实测进程默认CpuSet与线程CpuSet组合语义并补单测 | 步骤 15 - 构建与验证闭环 | ✅ 已完成 | - | v2.0 重排：由 T-20~T-42 覆盖（见 PLAN v2.0 §2.5） | 2026-11-11 16:38:57 +08:00 |
| T-24 | 补跨进程单测 | 步骤 15 - 构建与验证闭环 | ✅ 已完成 | T-26、T-27、T-28、T-29 | v2.0 重排：由 T-20~T-42 覆盖（见 PLAN v2.0 §2.5） | 2026-11-11 16:38:57 +08:00 |
| T-23 | 支持跨进程 SetThreadSelectedCpuSets | 步骤 14 - 实现 | ✅ 已完成 | T-32 | v2.0 重排：由 T-20~T-42 覆盖（见 PLAN v2.0 §2.5） | 2026-11-11 16:38:56 +08:00 |
| T-22 | 补 ERROR_CPU_SET_INVALID 与校验顺序相关单测 | 步骤 15 - 构建与验证闭环 | ✅ 已完成 | T-26、T-27、T-31、T-32 | v2.0 重排：由 T-20~T-42 覆盖（见 PLAN v2.0 §2.5） | 2026-11-11 16:38:56 +08:00 |
| T-21 | 修复校验顺序：先 Id 后句柄 | 步骤 14 - 实现 | ✅ 已完成 | T-32 | v2.0 重排：由 T-20~T-42 覆盖（见 PLAN v2.0 §2.5） | 2026-11-11 16:38:56 +08:00 |
| T-20 | 修复错误码偏离：跨组/位序越界统一为 ERROR_CPU_SET_INVALID(813) | 步骤 14 - 实现 | ✅ 已完成 | - | v2.0 重排：由 T-20~T-42 覆盖（见 PLAN v2.0 §2.5） | 2026-11-11 16:38:56 +08:00 |
| T-18 | 修正 vcxproj.filters 缩进 | 步骤 14 - 实现 | ✅ 已完成 | - | v2.0 重排：由 T-20~T-42 覆盖（见 PLAN v2.0 §2.5） | 2026-11-11 16:38:56 +08:00 |
| T-17 | 新增跨 API 一致性测试 | 步骤 15 - 构建与验证闭环 | ✅ 已完成 | - | v2.0 重排：由 T-20~T-42 覆盖（见 PLAN v2.0 §2.5） | 2026-11-11 16:38:55 +08:00 |
| T-16 | 重写 GetSystemCpuSetInformation 测试 | 步骤 15 - 构建与验证闭环 | ✅ 已完成 | T-17 | v2.0 重排：由 T-20~T-42 覆盖（见 PLAN v2.0 §2.5） | 2026-11-11 16:38:55 +08:00 |
| T-15 | 重写 SetThreadSelectedCpuSets 测试 | 步骤 15 - 构建与验证闭环 | ✅ 已完成 | T-17 | v2.0 重排：由 T-20~T-42 覆盖（见 PLAN v2.0 §2.5） | 2026-11-11 16:38:55 +08:00 |
| T-14 | 重写 GetThreadSelectedCpuSets 测试 | 步骤 15 - 构建与验证闭环 | ✅ 已完成 | T-17 | v2.0 重排：由 T-20~T-42 覆盖（见 PLAN v2.0 §2.5） | 2026-11-11 16:38:55 +08:00 |
| T-13 | 重写 SetProcessDefaultCpuSets 测试 | 步骤 15 - 构建与验证闭环 | ✅ 已完成 | T-17 | v2.0 重排：由 T-20~T-42 覆盖（见 PLAN v2.0 §2.5） | 2026-11-11 16:38:55 +08:00 |
| T-12 | 重写 GetProcessDefaultCpuSets 测试 | 步骤 15 - 构建与验证闭环 | ✅ 已完成 | T-17 | v2.0 重排：由 T-20~T-42 覆盖（见 PLAN v2.0 §2.5） | 2026-11-11 16:38:55 +08:00 |
| T-11 | 测试基础设施 守卫生效性自检 | 步骤 15 - 构建与验证闭环 | ✅ 已完成 | T-12、T-13、T-14、T-15、T-16 | v2.0 重排：由 T-20~T-42 覆盖（见 PLAN v2.0 §2.5） | 2026-11-11 16:38:54 +08:00 |
| T-10 | 修复 R-009 SAL 标注 | 步骤 14 - 实现 | ✅ 已完成 | - | v2.0 重排：由 T-20~T-42 覆盖（见 PLAN v2.0 §2.5） | 2026-11-11 16:38:54 +08:00 |
| T-09 | 修复 R-005 版本守卫统一 | 步骤 14 - 实现 | ✅ 已完成 | - | v2.0 重排：由 T-20~T-42 覆盖（见 PLAN v2.0 §2.5） | 2026-11-11 16:38:54 +08:00 |
| T-08 | 修复 R-006 AllFlags 改为 0 | 步骤 14 - 实现 | ✅ 已完成 | T-16 | v2.0 重排：由 T-20~T-42 覆盖（见 PLAN v2.0 §2.5） | 2026-11-11 16:38:54 +08:00 |
| T-07 | 修复 P0-3 Process 参数完全忽略 | 步骤 14 - 实现 | ✅ 已完成 | T-08、T-16 | v2.0 重排：由 T-20~T-42 覆盖（见 PLAN v2.0 §2.5） | 2026-11-11 16:38:54 +08:00 |
| T-06 | 修复 P0-2b 清除语义 | 步骤 14 - 实现 | ✅ 已完成 | T-13、T-15 | v2.0 重排：由 T-20~T-42 覆盖（见 PLAN v2.0 §2.5） | 2026-11-11 16:38:54 +08:00 |
| T-05 | 修复 P0-2 两阶段查询语义 | 步骤 14 - 实现 | ✅ 已完成 | T-06、T-12、T-14 | v2.0 重排：由 T-20~T-42 覆盖（见 PLAN v2.0 §2.5） | 2026-11-11 16:38:53 +08:00 |
| T-03 | 修复 P0-5 跨组错误码统一为 120 | 步骤 14 - 实现 | ✅ 已完成 | T-13、T-15 | v2.0 重排：由 T-20~T-42 覆盖（见 PLAN v2.0 §2.5） | 2026-11-11 16:38:53 +08:00 |
| T-02 | 修复 P0-1 GLPIEx 记录 Size 门槛 | 步骤 14 - 实现 | ✅ 已完成 | T-07、T-16 | v2.0 重排：由 T-20~T-42 覆盖（见 PLAN v2.0 §2.5） | 2026-11-11 16:38:53 +08:00 |
| T-01 | 辅助层命名与结构规范化 | 步骤 14 - 实现 | ✅ 已完成 | T-02、T-03、T-05、T-09、T-10 | v2.0 重排：由 T-20~T-42 覆盖（见 PLAN v2.0 §2.5） | 2026-11-11 16:38:53 +08:00 |

## 验证与审查

- 静态分析：✅ 已完成（静态分析通过：/analyze + EnableCppCoreCheck 全量重建，0 error、571 warning（全部为既有告警，如 ntstatus.h 宏重定义、swscanf 建议）。CpuSet 段仅输出预期的 __WarningMessage__ 编译期提示，无高置信度安全告警。）
- 构建：✅ 已完成（x64/x86 Release 构建成功（P0/P1-5 修复后））
- 测试：✅ 已完成（x64/x86 processthreads 各 78/78 通过）
- static-analysis：✅ 已完成（新增代码段无告警（修复后复核））
- 审查：✅ 已完成（首轮4P0+P1-5修复复审成立，无必须修复项）
- manual：✅ 已完成（用户确认人工验证完成）

## 风险

- R-001：P0-1 __EnumCpuSetProcessorsEx 用 sizeof(SYSTEM_LOGICAL_PROCESSOR_INFORMATION_EX) 作为最小 Size 门槛；实机 RelationProcessorCore 记录 Size=48/44 远小于 80/76，导致枚举首条即 break，结果恒为 0 条。
- R-003：P0-3 GetSystemCpuSetInformation 的 Process 参数只影响 ALLOCATED_TO_TARGET_PROCESS 标志，不影响返回集合。PR 用进程亲和性裁剪记录数，进程被限制时结果缺失。
- R-004：P0-4 亲和性(CpuSet 维度)与 CpuSet 分配是正交的两个调度维度；方案 B 保留亲和性模拟，接受维度错位、权限门槛差异与全进程收窄副作用。
- R-005：版本守卫错误：5 个 API 在 10.0.10240 的 kernel32/kernelbase 均已导出，PR 写 __WindowsNT10_14393 / 16299。
- R-006：AllFlags 硬编码 SYSTEM_CPU_SET_INFORMATION_ALLOCATED；实机 32 个 CpuSet 上 ALLOCATED=0、PARKED=25，标志与实机不符。
- R-008：单元测试把错误语义固化为期望值（如 popcount 断言、数量一致性），并缺少 (NULL,0) 清除、Process 参数、CoreIndex/SMT 归并用例。
- R-009：命名与风格不合规：__ 前缀用于常量、匿名 namespace、__PFN_* 类型、SAL 用 _Out_writes_bytes_ 而非 _Out_writes_to_、filters 缩进错误、ThunksList 条目超长且缺 * 前缀。
- R-010：P0-2(修正版) 原生 Get*CpuSets(h,NULL,0,&n)：集合为空 -> TRUE+n=0；集合非空 -> FALSE+ERROR_INSUFFICIENT_BUFFER(122)+n=所需数。PR fallback 在 _puCpuSetIds==nullptr 时无条件 return TRUE，与原生不一致。原生 Set*(ids,0)（非空指针+count0）是合法清除，ret=TRUE；PR 返回 ERROR_INVALID_PARAMETER。
- R-011：P0-5(新) 非法 CpuSet Id 原生返回 ERROR_INVALID_CPU_SET=813（SDK 未定义宏，需 thunk 内自建常量）。PR 把它折成掩码位后落到 ERROR_NOT_SUPPORTED(50)，返回码不可区分。
- R-013：系统调用已自带掩码校验（实测）：SetProcessAffinityMask/SetThreadAffinityMask/SetThreadGroupAffinity 对越界位（>= dwNumberOfProcessors）与掩码 0 一律返回 FALSE + ERROR_INVALID_PARAMETER(87)。因此 fallback 无需自己枚举拓扑校验 Id 有效性；非法 Id 折算出的越界位会被系统调用拦下。但错误码是 87 而非原生 813，属可接受差异（87 = 参数非法，语义方向正确），需在 Specs/ThunksList 中声明。kErrorInvalidCpuSet 常量实际不会返回，应从设计中移除或仅保留作文档说明。
- R-014：PR 工作区残留调试代码：src/YY.Depends.Analyzer/YY.Depends.Analyzer.cpp 的 wmain 被替换为 CpuSet 探针代码，删除了原有的命名管道调试逻辑。该文件不在 PR 提交 b920d2f 中，是未提交的工作区改动。已用 git checkout 还原。
- R-015：R-012 结论作废（守卫包含关系分析错误）。__DEFINE_THUNK 的声明与实现共用同一 #if 守卫，二者互补：Target < 6_1 时提供 fallback 实现，Target >= 6_1 时最低系统即 Win7/2008R2，API 由系统真实提供且不会生成真实静态导入。故不存在真空区间，TryGetKernel32Proc 的动态解析既冗余又是 P0 功能缺陷：GetProcAddress 只能看到 kernel32 的真实导出，看不到 YY-Thunks 提供的 fallback 实现。Target < 6_1（XP/2003/Vista/2008）时 GetLogicalProcessorInformationEx / GetThreadGroupAffinity / SetThreadGroupAffinity 的 thunk 本已可用，却被误判为不支持，导致 GetThreadSelectedCpuSets、SetThreadSelectedCpuSets 在 XP~2008 恒返回 ERROR_CALL_NOT_IMPLEMENTED、GetSystemCpuSetInformation 在 XP 退化为 GetSystemInfo。修复：删除 TryGetKernel32Proc 与 3 个 PFN_ 别名，4 处调用改为直接 ::调用，与仓库既有先例（localization.hpp:2285 ::GetThreadPreferredUILanguages、winrt-string.hpp:195 ::WindowsCreateString）一致。
- R-017：R-016 处置：用户裁泱本轮不修。internal::BitsCount 的 |__popcnt 指令集依赖属既有问题（PR 父提交中 sysinfo.hpp:673 已在用），不作为本 PR 范围。已记录到 ARCHITECTURE.md TD-013 与 Specs 已知风险；建议后续单独开 issue 评估 CPUID 分派方案。
- R-018：可链接性测试（obj模式可链接性 / lib模式可链接性）在本地失败，符合预期：根因是 src/objs 与 Lib 目录下的预生成产物（YY_Thunks_for_*.obj / .lib）在当前工作区不存在（.gitignore 第 356 行忽略 /objs，需先跑 src/Build.cmd 生成）。该失败与 CpuSet 改动无关，已由用户确认由 CI 完整验证。本地验证以 CpuSet 专项 57/57 通过为判据。
- R-002：v1.11 修复了跨 CPU 体系的地址错算：CpuSetDefaultRecord 曾是 YY_ThunksSharedData 成员，32 位进程打开 64 位进程映射时会用自身布局算错地址。现改为共享映射固定偏移 0x1000，跨位数访问明确返回 ERROR_CALL_NOT_IMPLEMENTED(120)（KAFFINITY 宽度与记录宽度均不同，无法等价表达）。

## 下一步动作

- 完成适用 Gate 并验证交付状态。

## 最近回退记录

- 回退起点：步骤 14 - 实现
- 受影响步骤：步骤 14 - 实现
- 受影响文档：docs/features/cpuset-thunk/specs/SPEC.md、ThunksList.md、ARCHITECTURE.md
- 受影响任务：T-43、T-24
- 重开 Gate：无
- 原因：ValidCpuSetMask 内部按组号缓存处理器数量（64 组上限），撤销 TryGroupMaskFromCpuSetIds 的记忆化；kMaxProcessorGroupCount 提为具名常量；删除匿名 namespace 改用 static；补齐跨组校验
