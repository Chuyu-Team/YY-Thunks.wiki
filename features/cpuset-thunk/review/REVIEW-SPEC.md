# CpuSet Thunk Specs 技术审查

| 字段 | 内容 |
| --- | --- |
| 文档编号 | REVIEW-SPEC-CPUSET-THUNK |
| 版本 | v1.0 |
| 状态 | 已完成 |
| 审查对象 | [SPEC.md](../specs/SPEC.md) v1.0 |
| 审查输入 | [PRD.md](../prd/PRD.md) v1.0、[SPEC.md](../specs/SPEC.md) v1.0、[ARCHITECTURE.md](../../../../ARCHITECTURE.md) v1.1、[CONTRIBUTING.md](../../../../CONTRIBUTING.md) |
| 最后更新时间 | 2026-11-05 18:29:39 |

---

## 1. 审查结论等级

**`可由控制器继续调度`**

Specs 已闭合，无需回退修订。发现 3 项「建议改进」（不阻塞）与 2 项「待实现时确认」（不阻塞）。

---

## 2. 审查摘要

### 2.1 方案收敛性

Specs 对 5 个 API 的参数语义、返回语义、错误码映射、Fallback 实现流程均给出了可工程实现的规格。关键的 4 项设计决策（两阶段查询严格对齐、`ERROR_CALL_NOT_IMPLEMENTED` 仅用于跨组、`Process` 完全忽略、`AllFlags` 恒 0）均有实测数据或用户裁决支撑，不存在悬空决策。

### 2.2 与项目级架构一致性

| 检查项 | 结论 |
| --- | --- |
| ADR-001（优先动态解析） | ✅ 符合。所有 fallback 入口均先 `try_get_*` |
| ADR-002（按 DLL/API 划分） | ✅ 符合。5 个 API 全属 `api-ms-win-core-processthreads-l1-1-3.dll`，放入 `processthreads.hpp` |
| ADR-005（守卫不包含时必须动态解析） | ✅ 符合。Specs §12.3 已明确列出 |
| 两阶段查询契约 | ✅ 符合。Specs §3.1 已严格对齐 |
| 错误码可区分性契约 | ✅ 符合。Specs §8.1 已分离 4 类错误码 |
| 零堆分配 | ✅ 符合。Specs §4.3 使用 8KB 栈缓冲 |
| VC6 兼容 | ⚠️ **需验证**（见 3.1） |

### 2.3 与 `CONTRIBUTING.md` 一致性

| 检查项 | 结论 |
| --- | --- |
| §4.1 Thunk 布局（每 thunk 独立 `#if` 包裹、连续两空行） | ✅ 符合 |
| §4.2 参数命名（`_szXxx` / `_pXxx` / `_ppXxx`） | ✅ 符合 |
| §4.3 API Set 归属 | ✅ 符合（`APISet.txt` 已核对） |
| §5 测试守卫（`AwaysNullGuard`） | ✅ 符合（PRD §5.6 已要求） |
| §4.3 允许 `dllimport` 直调 + 守卫包含边界 | ✅ 符合（Specs §12.3 明确不直接调用） |
| `C++编码风格约定.md` 的 `static` 替代匿名 namespace | ✅ 符合（Specs §2.2 已列出调整项） |

---

## 3. 建议改进

### 3.1 VC6 兼容性需在实现前确认（高优先级建议）

Specs §2.2 与 §5.2 使用了 `WORD& _uGroup` / `KAFFINITY& _uMask` 引用输出参数。**VC6 对引用作为输出参数支持有限**，且项目的既有 thunk 风格多使用指针输出参数。

**建议**：改为 `_Out_ WORD* _puGroup`、`_Out_ KAFFINITY* _puMask`，与项目既有风格一致。

**影响**：Specs §3.7 的 `TryAffinityMaskFromCpuSetIds` 签名。

### 3.2 `struct CpuSetProcessor` 的 `BYTE CoreIndex` 可能不足

Specs §4.1 使用 `BYTE CoreIndex`，注释称「核数 ≤ 64」。但在 **ARM64 或未来多组机器**上，单组最多 64 个 LP，核数 ≤ 64，`BYTE` 够用。**但 `EfficiencyClass` 在 `PROCESSOR_RELATIONSHIP` 中是 `BYTE`，无问题。**

**结论**：`BYTE` 够用，无需修改。但建议在注释中补明「仅组 0 场景下足够」，避免后续扩展多组时误用。

### 3.3 `GetSystemCpuSetInformation` 的 `Size` 字段遍历契约未明确

Specs §3.5 规定了记录内容，但**未明确调用方如何遍历**。原生 `SYSTEM_CPU_SET_INFORMATION.Size` 支持记录大小变化（前向兼容），调用方按 `Size` 前进。

**建议**：Specs §3.5 补充「每条记录 `Size` = `sizeof(SYSTEM_CPU_SET_INFORMATION)`，调用方可按 `Size` 前进遍历；Fallback 不支持变长记录」。

**影响**：需在 Specs §3.5 增补一句，或在 Plan 中作为实现要点记录。

---

## 4. 设计风险

| 编号 | 风险 | 等级 | 说明 |
| --- | --- | --- | --- |
| SR-01 | 清除语义的实现依赖「系统掩码」，而非「未设置」 | 中 | `SetProcessAffinityMask(h, 系统掩码)` 等价于「不限制」，但若调用方之前手动收窄过亲和性，清除会**丢失该收窄**。原生清除只影响 CpuSet 维度，不影响亲和性维度。这是 P0-4 维度错位的具体后果，已在 TD-006 记录 |
| SR-02 | `GetProcessDefaultCpuSets` fallback 返回的是「当前亲和性」而非「默认 CpuSet」 | 中 | 若调用方从未调用过 `SetProcessDefaultCpuSets` 但手动改过亲和性，`Get` 会返回被改后的亲和性。原生返回的是「默认 CpuSet 集合」，与亲和性无关 |
| SR-03 | `GetSystemCpuSetInformation` 的 8KB 栈缓冲在极端多组机器上可能不足 | 低 | 单组场景 3KB 足够；多组由 `Group == 0` 过滤，不影响组 0 结果。但若组 0 有超过 170 个核（8KB / 48），会截断。实现时需检查 GLPIEx 返回 `ERROR_INSUFFICIENT_BUFFER` 并退化到 `GetSystemInfo` |
| SR-04 | `AllFlags` 恒 0 可能让依赖 `PARKED` 的调用方误判 | 低 | 已通过 `__WarningMessage__` 声明；填 0 比填 `ALLOCATED` 更保守（不会让调用方跳过 CpuSet） |

---

## 5. 技术模糊点

### 5.1 `TryAffinityMaskFromCpuSetIds` 的「非法 Id」校验方式未闭合

Specs §5.3 末尾提到两项校验：
1. 「Id 属于组 0 但位序 ≥ 掩码位宽」→ 在组 0 内不可能发生
2. 「Id 不在当前处理器拓扑中」→ 需先枚举拓扑

Specs **未明确第二项是否要实现**。若实现，每次 `Set*CpuSets` 都要额外枚举拓扑（1 次 GLPIEx），增加开销；若不实现，非法 Id 会被静默接受并映射成掩码位，行为与原生不同。

**建议**：在 Plan 中明确选择「不校验（性能优先，接受差异）」或「校验（语义优先，接受开销）」。**我倾向不校验**，因为：
- 原生非法 Id 返回 813 的主要场景是「Id 超出系统 CpuSet 总数」，而 Fallback 的 Id 空间是 `[0, 位宽)`，本身就是自洽的。
- 额外枚举拓扑会让每次 `Set*CpuSets` 从 1 次系统调用变成 2 次。

**若选择不校验**，则 `kErrorInvalidCpuSet` 在 Fallback 中实际不会被返回，Specs §8.1 需要标注。

### 5.2 跨组判定与越界判定的先后顺序

Specs §3.7 说「Id 分属不同组 → 120」「Id 属于组 > 0 → 120」。但如果 `_uCpuSetIdCount > 1` 且 Id 属于不同组，两者都返回 120，无歧义。**已闭合。**

---

## 6. 可优化点

| 编号 | 优化点 | 收益 | 代价 |
| --- | --- | --- | --- |
| SO-01 | 把 `kMaxCpuSetProcessors` 定义为 `sizeof(KAFFINITY) * 8` 而非 `64` | 三架构自动适配 | 无 |
| SO-02 | `GetSystemCpuSetInformation` fallback 可复用 `Fallback::EnumCpuSetProcessors` 的结果缓存 | 连续多次调用省一次 GLPIEx | 引入静态状态，破坏可重入性。**不建议** |
| SO-03 | `__WarningMessage__` 可按 API 合并为一条 | 减少编译期噪音 | 丢失分支粒度。**不建议** |

---

## 7. 是否建议回退 Specs

**否**。3 项建议改进（3.1 / 3.3）可在 Plan 阶段消化，不需要回退 Specs 重写。

---

## 8. 下一步建议

1. **控制器可推进到步骤 6（生成架构文档）**。本 feature 涉及跨模块契约（守卫包含关系）与两个正交维度的模拟，值得一份 feature 级架构文档。
2. 在 Plan 阶段把 §3.1（引用 → 指针）、§3.3（`Size` 遍历契约）、§5.1（非法 Id 校验策略）作为实现要点固化。
3. 步骤 14 实现时，`kErrorInvalidCpuSet` 是否需要实际使用取决于 §5.1 的决策；若选择不校验，Specs §8.1 的映射表需注明「Fallback 中不会触发」。

---

## 9. 变更历史

| 版本 | 日期 | 变更说明 | 作者 |
| --- | --- | --- | --- |
| v1.0 | 2026-11-05 | 首次审查。结论：可由控制器继续调度。 | SDD Agent |
