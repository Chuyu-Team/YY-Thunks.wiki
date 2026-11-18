# CpuSet Thunk 详细测试用例审查

| 字段 | 内容 |
| --- | --- |
| 文档编号 | REVIEW-TESTCASE-CPUSET-THUNK |
| 版本 | v1.0 |
| 状态 | 已完成 |
| 审查对象 | [TESTCASE.md](../testing/TESTCASE.md) v1.0 |
| 审查输入 | [PRD.md](../prd/PRD.md) v1.0、[SPEC.md](../specs/SPEC.md) v1.1、[ARCH.md](../architecture/ARCH.md) v1.0、[TESTPLAN.md](../testing/TESTPLAN.md) v1.1、[TESTCASE.md](../testing/TESTCASE.md) v1.0、[PLAN.md](../plan/PLAN.md) v1.0 |
| 最后更新时间 | 2026-11-05 18:29:39 |

---

## 1. 覆盖结论等级

**`需补充后复审`**

62 个用例整体质量较高，P0 缺陷回归映射完整。但存在 **2 项必补缺口** 与 **3 项断言缺陷**，其中 TC-062 的预期结果与 Specs 存在**直接矛盾**。

---

## 2. 审查摘要

### 2.1 覆盖统计

| 维度 | 用例数 | 评价 |
| --- | --- | --- |
| 正常路径 | 22 | ✅ 充分 |
| 边界路径 | 18 | ✅ 充分 |
| 异常路径 | 15 | ✅ 充分 |
| 回归（P0/R） | 9（显式标注） | ⚠️ 见 §3.1 |
| 安全相关 | 3 | ✅ 基本充分 |

### 2.2 与 Plan 任务映射

| 任务 | 用例范围 | 自洽性 |
| --- | --- | --- |
| T-12 | TC-001~008（8 个） | ✅ PLAN 写「8 个」一致 |
| T-13 | TC-009~020（12 个） | ✅ PLAN 写「12 个」一致 |
| T-14 | TC-021~028（8 个） | ✅ PLAN 写「8 个」一致 |
| T-15 | TC-029~040（12 个） | ✅ PLAN 写「12 个」一致 |
| T-16 | TC-041~059（19 个） | ⚠️ PLAN 写「18 个」，TESTCASE 实际 19 个（TC-041~TC-059） |
| T-17 | TC-060~062（3 个） | ✅ 一致 |

**问题**：PLAN 与 TESTCASE 的 T-16 用例数不一致（18 vs 19）。需在 TESTCASE 或 PLAN 中统一。

---

## 3. 缺失测试点（必补）

### 3.1 必补缺口 1：`GetSystemCpuSetInformation` 缺 `_cbInformation > 0` 但缓冲区为 `NULL` 的等价用例

**问题**：TC-043 已覆盖 `(NULL, 4096, ...)`，但**没有覆盖** `(buf, 0, ...)` 这一组合（缓冲区非空但长度为 0）。而 `GetProcessDefaultCpuSets` 侧有对应的 TC-005（`(buf, 0, &got)`）。

**为什么重要**：`GetSystemCpuSetInformation` 与 `Get*CpuSets` 的参数序不同（`(buf, cbSize)` vs `(buf, idCount)`），实现时容易把 `_cbInformation == 0` 的处理写错。

**建议新增**：

| 编号 | 场景 | 输入 | 预期结果 |
| --- | --- | --- | --- |
| TC-063 | `_pInformation != NULL` 但 `_cbInformation == 0` | `(buf, 0, &got, NULL, 0)` | `FALSE` + `LastError = 122` + `got = 所需长度` |

### 3.2 必补缺口 2：缺 `GetThreadSelectedCpuSets` 的「组号非 0」路径

**问题**：SPEC §3.3 明确规定「`Group != 0` → `ERROR_CALL_NOT_IMPLEMENTED`」。但在单组测试机上，`GetThreadGroupAffinity` 永远返回 `Group == 0`，因此该分支**无法通过正常途径触发**。TESTCASE 中没有任何用例覆盖它。

**为什么重要**：这是 `GetThreadSelectedCpuSets` 唯一一个「系统调用成功但 fallback 拒绝」的分支，若实现遗漏判断，多组机器上会返回错误结果而非明确失败。

**建议**：该分支无法在单组机器上通过 API 触发。两种处理：
- **方案 A（推荐）**：在 TESTCASE 中显式标注「本分支无法在单组测试机上覆盖，由代码审查验证（TP-R-05）」，并在 TESTPLAN 的 §3.2「不覆盖范围」中登记。
- **方案 B**：把组号判断抽成可独立测试的 `static` 函数（如 `TryAffinityMaskFromCpuSetIds` 已有对组号的判断，可复用其测试）。

**当前 TESTCASE 两者都没做**，属于遗漏。

---

## 4. 断言缺陷（必改）

### 4.1 TC-062 的预期结果与 Specs 矛盾

**TESTCASE TC-062 写**：
> 步骤 2 的线程 `n` 与步骤 1 无关（线程从未设置，故为 **0**）；步骤 4 的进程 `n == 1`

**问题**：`GetThreadSelectedCpuSets` 的 fallback 实现是**读取线程组亲和性掩码**（SPEC §3.3）。线程亲和性默认是「继承进程亲和性」还是「未限制（全掩码）」？

实测数据表明：`GetThreadSelectedCpuSets(h, NULL, 0, &n)` 在**从未调用过 `SetThreadSelectedCpuSets`** 时返回 `n = 0`。但那是**原生**行为（原生线程没有 selected CpuSet 属性）。而 **fallback** 读的是 `GetThreadGroupAffinity` 的 `Mask`，默认值是 `0xFFFFFFFF`（全处理器），`BitsCount` 会是 **32** 而不是 0。

**结论**：TC-062 的预期「线程 `n == 0`」在 fallback 下**很可能是错的**。这和原始 PR 的单元测试 `查询所需数量_与线程亲和性一致` 犯了同样的错误——把 fallback 的亲和性语义当成原生语义。

**建议修正**：

| 编号 | 场景 | 预期结果 |
| --- | --- | --- |
| TC-062（改） | 进程与线程路径互不干扰 | **先**清除线程选择 `SetThreadSelectedCpuSets(h, NULL, 0)`，使线程 `n` 有确定值；然后 `SetProcessDefaultCpuSets(h, {Id0}, 1)`；断言线程 `n` **保持不变**（不是断言其为 0）。再 `SetThreadSelectedCpuSets(h, {Id0,Id1}, 2)`，断言进程 `n == 1` 不变 |

即：**只断言「互不干扰」，不断言绝对数值**，因为 fallback 的初始值取决于系统亲和性。

### 4.2 TC-049 的「单处理器组环境」前置条件不可判定

**问题**：TC-049 前置写「单处理器组环境」，但没有说明如何判定。若测试机有多组，该用例会失败但原因不明。

**建议**：改为运行时判定：
```cpp
if (GetActiveProcessorGroupCount() > 1)
{
    Assert::Inconclusive(L"多处理器组环境，跳过记录数==处理器数的断言");
}
```

### 4.3 TC-055 依赖 GLPIEx 但未处理其不可用

**问题**：TC-055 需要调 `GetLogicalProcessorInformationEx(RelationProcessorCore)`。若该 API 不可用（XP），用例无法执行。但 fallback 恰恰在 XP 上走 `GetSystemInfo` 路径（一逻辑处理器 = 一核），此时 `CoreIndex` 去重数 == 记录数，与 GLPIEx 路径的结果不同。

**建议**：明确「若 GLPIEx 不可用，则断言 `CoreIndex` 去重数 == 记录数（一处理器一核）」，即两条路径分别断言。

---

## 5. 模糊测试点

| 编号 | 位置 | 问题 | 建议 |
| --- | --- | --- | --- |
| F-01 | TC-016「大组号 Id `{200}`」 | `200 / 64 = 3`（组 3），但若位宽为 32（x86），`200 / 32 = 6`。用例未区分架构 | 改为用 `sizeof(KAFFINITY) * 8` 动态计算，或明确「本用例假定 x64 位宽 64」 |
| F-02 | TC-014「掩码位宽 = 64（x64）」 | 同上，x86 下 `{64}` 的组号 = `64/32 = 2`，仍非 0，结论相同但推导不同 | 明确标注「x86 下 `{64}` → 组 2 位 0，同样返回 120」 |
| F-03 | TC-017「组零内位序越界」 | 若测试机处理器数 == 位宽（如 x86 上恰好 32 核），则 `dwNumberOfProcessors == 32 == 位宽`，此时 `Id = 32` 的组号 = `32/32 = 1`，变成跨组而非位序越界，预期结果会从 87 变成 120 | 加前置断言 `dwNumberOfProcessors < 位宽`，不满足时 `Inconclusive` |
| F-04 | TC-043「`len` 为所需值或被置 0（两者皆可接受）」 | 「皆可接受」使断言失去约束力 | 明确 fallback 的行为：应置为所需值（与 `(NULL, 0)` 一致），并只断言该值 |

---

## 6. 不可验证预期

| 编号 | 位置 | 问题 |
| --- | --- | --- |
| U-01 | TC-040「不包含其他处理器位」 | 断言 `ga.Mask == (1 << Id0)` 的前提是「线程原本掩码被完全替换」。但 `SetThreadGroupAffinity` 是**替换**语义，确实如此。**该用例可验证**，但需要先清除再设置，否则顺序影响结果 |

---

## 7. 错误映射项

以下是 TESTCASE 中「任务 ↔ 用例」映射与 PLAN 不一致之处：

| 项 | PLAN | TESTCASE | 建议 |
| --- | --- | --- | --- |
| T-16 用例数 | 18 | 19（TC-041~059） | 统一为 19（TESTCASE 为准），改 PLAN |

---

## 8. 是否建议回退详细测试用例

**是**（需补充后复审）。

必改项：§3.1（新增 TC-063）、§4.1（TC-062 断言修正）、§4.2 / §4.3（前置条件可判定化）、§5 F-01~F-04（架构相关值动态化）。

§3.2 可选方案 A（标注为代码审查项）即可，不必为此改实现结构。

---

## 9. 下一步建议

1. 修订 TESTCASE 至 v1.1，处理 §3.1 / §4 / §5 全部必改项。
2. 同步修订 PLAN，把 T-16 用例数改为 19。
3. **特别提示 TC-062**：这是整份用例中最容易写错的一条，因为它试图断言 fallback 在「未曾设置」状态下的返回值，而该值在 fallback 语义下由系统亲和性决定，与原生 `n = 0` 不同。修正后只断言「互不干扰」的**相对不变性**，是唯一在 fallback 与原生下都成立的性质。

---

## 10. 变更历史

| 版本 | 日期 | 变更说明 | 作者 |
| --- | --- | --- | --- |
| v1.0 | 2026-11-05 | 首次审查。结论：需补充后复审。 | SDD Agent |
