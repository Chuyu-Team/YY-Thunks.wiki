# CpuSet Thunk 实现审查

- 协议版本：review-protocol-v1
- 特性：cpuset-thunk（L3）
- 审查对象：`src/Thunks/api-ms-win-core-processthreads.hpp`、`src/Thunks/YY_Thunks.h`、单元测试
- 最后更新时间：2026-11-18 20:26:50

## 输入摘要

相关文档：SPEC v1.15、TESTCASE v2.2。已知约束：跨 CPU 体系一律拒绝（120）、TD-013 `BitsCount` 依赖 POPCNT、缓存不刷新（TD-015）、全量 2 个「可链接性」失败需 CI 环境，均已裁决忽略。

## 审查结论等级

**可由控制器继续调度**（首轮：需修复后复审；复审：修复成立）。

> 说明：首轮由 `代码审查` 智能体执行；复审时该智能体两次调用被中断，复审由 SDD Agent 直接读码、实机探针与测试完成，未获独立第二方意见。

## 首轮发现与复审结果

| 编号 | 问题 | 处置 | 复审 |
| --- | --- | --- | --- |
| P0-1 | x86 `Load` 仅用 `Raw[0]`（4 字节）做 CAS64，死循环并清 Group | 改 `Value64` 整体 CAS；`Load` 用空操作 CAS | 成立 |
| P0-2 | x86 `Store` 不写 Group | 同上 | 成立 |
| P0-3 | x64 `_uMaskBit` 截断，位序 ≥32 的合法 Id 被拒 | 改 `KAFFINITY` | 成立 |
| P0-4 | `GetThreadSelectedCpuSets`/`GetSystemCpuSetInformation` 未保留 LastError | 5 个 thunk 均快照/还原 | 成立（5 快照点均有成功出口还原） |
| P1-5 | `s_DefaultSharedData` 可能仅 8 对齐，x64 `cmpxchg16b` #GP | `__declspec(align(16))` + `static_assert(__alignof >= 16)`；映射视图为 64KB 对齐 | 成立 |

## 必须修复

无。

## 建议改进

1. 匿名 `namespace { }` 与 `C++编码风格约定.md` §3.1.1（要求 `static`）存在偏差。
2. TC-106/TC-107 仅在多组或 >32 核机器上执行，需 CI 机器提供保护。

## 安全检查点

- 原生内存安全：CAS 位宽、对齐已核对；跨进程写入目标已核对（`OpenSharedDataForProcess`）。
- 资源滥用：无无上限分配；缓存上限 64 组。
- 未发现 DLL 劫持、路径穿越、注入类问题。

## 测试缺口

- 多组 / >32 核机器上的 TC-106/TC-107 实际执行；XP~8.1 真实环境；跨位数跨进程（已登记未覆盖）。

## 验证

x64 与 x86 `processthreads` 测试各 78/78 通过；静态分析新增代码段无告警。

## 下一步建议

登记证据后完成步骤 16，进入步骤 17 人工审查。是否建议专项安全审查：否。是否建议回退阶段：无。
