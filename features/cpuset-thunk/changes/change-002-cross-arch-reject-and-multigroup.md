# 变更分析 - cpuset-thunk

| 字段 | 内容 |
| --- | --- |
| 文档编号 | CHANGE-CPUSET-THUNK-002 |
| 版本 | v1.0 |
| 状态 | 已批准 |
| 负责人 | YY-Thunks 维护者 |
| 评审人 | 用户（已确认） |
| 来源 | Specs v1.11 实现评审 |
| 最后更新时间 | 2026-11-18 11:15:00 |

---

## 1. 变更摘要

对 Specs v1.11 的「跨 CPU 体系寻址」与「多组支持」做四项修正：

1. **跨架构访问改为读写都拒绝**，并简化为「打开映射前就拒绝」；
2. **删除固定绝对偏移 `YY_THUNKS_CPUSET_DEFAULT_OFFSET (0x1000)`**，恢复为 `YY_ThunksSharedData` 成员 + 对齐断言；
3. **`GetSystemCpuSetInformation` 与 `ValidCpuSetMask` 支持多处理器组**（原实现只看组 0）；
4. **修正 `GetThreadSelectedCpuSets` 的「未设置」判据**（原判据 `Mask == ~0` 与实际不符）。

同时修正实现缺陷：跨进程映射泄漏、`GetThreadSelectedCpuSets` 的「未设置」判据。

## 2. 变更原因

### 2.1 跨架构：从「支持读」回到「不支持」

v1.11 试图通过固定绝对偏移让 x86 进程读取 x64 进程的记录。实际不可行，且方案本身引入了不必要的复杂度：

| 复杂度 | 只因为跨架构才存在 |
| --- | --- |
| `MaskLow` / `MaskHigh` 拆分 | 是 |
| `Sequence` 自增 + 读侧二次验证 | 是 |
| 硬编码偏移常量 | 是 |
| x86 两次 64 位交换 | 是 |

用户裁决：**跨架构读写都拒绝，先简化问题。** 同架构跨进程时 `&pData->CpuSetDefaultRecord` 两边天然算出同一地址（项目 ABI 稳定），不需要任何偏移量。

### 2.2 `Group` 必须保留

此前曾考虑删除 `Group`（因为 fallback 的 `ValidCpuSetMask` 只支持组 0）。该判断错误：

- `GetLogicalProcessorInformationEx` 的 thunk 只覆盖 `< __WindowsNT6_1`（XP/Vista）；**Windows 7/8/8.1 上是原生**，能真实枚举多处理器组；
- CpuSet thunk 作用域是 `< __WindowsNT10_10240`，**恰好包含 Win7/8/8.1**；
- 原生 Id 编码为 `Group * 64 + bit`，丢失 `Group` 会返回错误的组号 —— 这是可观测输出错误。

### 2.3 `GetThreadSelectedCpuSets` 判据修正

原判据 `Group == 0 && Mask == ~(KAFFINITY)0` 只在「处理器数恰好等于掩码位宽」时成立。8 核机器上新线程掩码是 `0xFF`，不等于 `0xFFFFFFFF`，会被误判成「已设置」并返回 8 个 Id，而原生返回 `n = 0`。

正确判据基于物理事实：**线程亲和性不可能大于进程亲和性，最大值就是进程亲和性。** 因此「线程掩码 == 所属进程的亲和性掩码」即「未设置自有选择」。

### 2.4 三个实现缺陷

| 缺陷 | 现状 | 影响 |
| --- | --- | --- |
| 跨进程映射泄漏 | `TryGetTargetCpuSetRecord` 里 `MapViewOfFile` 后从不 `UnmapViewOfFile` | 每次跨进程调用泄漏 8KB 地址空间 |
| `kCpuSetIdBitCount` 位宽错误 | 写成 `sizeof(KAFFINITY) * 8` | x86 上 Id 编码变成 `Group * 32 + bit`，原生是 `Group * 64 + bit`，组 1 首个处理器返回 `32`（原生 `64`） |
| Id 位号越界误报错 | 位号超 `KAFFINITY` 宽度会被折算成越界位 | x86 进程在 64 核系统上收到合法 Id（如 `40`）时报 `813`，而原生成功 |

## 3. 变更类型

**中等变更**：影响 Specs §3.1/§3.4/§3.8/§4.2/§5.3、架构文档、Plan 任务 T-20~T-30、实现代码与单元测试。不改变对外 API 契约的基本形状（5 个 API 签名与错误码集合不变），但改变内部数据结构与多组行为。

## 4. 影响范围

### 4.1 目标影响

- 跨 CPU 体系访问从「支持读」变为「读写都拒绝」；
- 多处理器组从「仅组 0」变为「全组支持」；
- 三个实现缺陷修复。

### 4.2 范围影响

不变的部分：5 个 API 的签名、`ERROR_CPU_SET_INVALID` 的使用、两阶段查询语义、TLS 回调延迟应用模型。

### 4.3 架构影响

- `YY_ThunksSharedData` 结构体**不变**（记录仍是成员）；
- 删除 `YY_THUNKS_CPUSET_DEFAULT_OFFSET`；
- 删除 `SharedDataView` / `TryGetTargetCpuSetRecord` 的位数比较逻辑；
- 新增 `GetCpuSetDefault` / `SetCpuSetDefault`（用户指定命名），替代「打开→操作→关闭」三段式。

### 4.4 非功能影响

- 跨进程调用不再泄漏地址空间；
- 多组机器上 `GetSystemCpuSetInformation` 返回更多记录（与原生一致）；
- 拓扑查询从 `GetSystemInfo` 改为 `GetLogicalProcessorInformationEx(RelationGroup)`，仍是每进程少数几次调用，不在热路径。

## 5. 受影响文档

| 文档 | 变更 |
| --- | --- |
| `specs/SPEC.md` | v1.11 → v1.12：重写 §3.1 存储位置、§3.4 判据、§3.8/§4.2 多组、§3.10 Id 校验规则、§12.2 差异清单 |
| `architecture/ARCH.md` | v2.1 → v2.2：§5 交互路径、§7.3 扩展点 |
| `plan/PLAN.md` | v2.1 → v2.2：T-20/T-21/T-22/T-24/T-25/T-29/T-30 完成定义 |
| `ARCHITECTURE.md` | ADR-008 从「固定绝对偏移」改为「成员 + 对齐断言 + 跨架构拒绝」 |
| `testing/TESTPLAN.md` | 增补多组、跨架构拒绝、Id 越界忽略用例 |
| `testing/TESTCASE.md` | 同步增补 TC |
| `ThunksList.md` | 5 条 CpuSet 条目同步多组支持与 Id 越界忽略 |

## 6. 受影响任务

| 任务 | 处置 |
| --- | --- |
| T-20 扩展 `YY_ThunksSharedData` | 修改：去掉 `align(16)`，改对齐断言 |
| T-21 定义 `YY_ThunksCpuSetDefaultRecord` 布局 | 保持（`{KAFFINITY Mask; WORD Group;}` + `Raw[2]`） |
| T-22 原子读写与固定偏移访问 | 修改：删除固定偏移，改为成员访问 + 对齐断言 |
| T-24 Id ↔ 组/掩码转换 | 修改：`ValidCpuSetMask` 改用 `RelationGroup`；Id 位号越界改为忽略 |
| T-25 跨进程映射打开 | 修改：位数比较提前到打开映射前；映射/解映射成对 |
| T-29 `GetThreadSelectedCpuSets` | 修改：「未设置」判据改为对比进程亲和性掩码 |
| T-30 `GetSystemCpuSetInformation` | 修改：支持多组枚举，`CoreIndex` 按组计数 |
| T-31 TLS 回调 | 保持（判据已按进程亲和性，与本变更一致） |
| T-32~T-40 测试任务 | 需重新验证：新增多组/跨架构/越界 Id 用例 |

## 7. 从哪一步重新规划

从 **步骤 14（实现）** 重新规划。步骤 1~13 的产物（PRD、Specs v1.11、ARCH v2.1、TESTPLAN v2.1、PLAN v2.0、TESTCASE v2.1）作为基线保留并增量更新，不回退到更早步骤：本变更属于实现阶段发现的设计修正，不改变需求目标与验收标准。

## 8. 建议动作

**更新当前版本**：Specs → v1.12、ARCH → v2.2、PLAN → v2.2，随后修正实现与测试。

## 9. 版本策略

| 文档 | 当前版本 | 新版本 |
| --- | --- | --- |
| SPEC.md | v1.11 | v1.12 |
| ARCH.md | v2.1 | v2.2 |
| PLAN.md | v2.1 | v2.2 |
| TESTPLAN.md | v2.1 | v2.2 |
| TESTCASE.md | v2.1 | v2.2 |

## 10. 下一步动作

1. 重规划：`replan --from-step 14 --affected-steps 14,15,16,17 --affected-documents ...`
2. 更新 SPEC v1.12
3. 更新 ARCH v2.2、ARCHITECTURE.md ADR-008、PLAN v2.2
4. 修正实现代码
5. 更新测试
6. 双平台构建 + 测试
