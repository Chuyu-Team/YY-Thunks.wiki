# BCrypt `BCRYPT_PAD_NONE` Fallback 实现审查

| 元数据 | 内容 |
| --- | --- |
| 文档编号 | REVIEW-IMPLEMENTATION-BCRYPT-PAD-NONE |
| 版本 | v1.0 |
| 状态 | 已批准 |
| 审查协议版本 | `review-protocol-v1` |
| 特性名称 | `bcrypt-pad-none` |
| 审查人 | 独立 AI 审查智能体（`AIReview`） |
| 最后更新时间 | 2026-12-21 12:58:52 +08:00 |

## 1. 审查对象

| 项 | 范围 |
| --- | --- |
| 实现 | `src/Thunks/bcrypt.hpp`（+851 行；Montgomery 模幂内核、`RsaKeyMaterial` 导出、`EncryptPadNone` / `DecryptPadNone`、`Encrypt` / `Decrypt` 分流、`ImportKeyPair` 与 `CryptImportPublicKeyInfoEx2` 位长补齐） |
| 测试 | `src/YY-Thunks.UnitTest/bcrypt.UnitTest.cpp`（+约 1000 行；`BCryptEncryptPadNone`、`BCryptDecryptPadNone`、`BCryptPadNone文档向量` 三个测试类，33 个用例） |
| 文档 | `prd/PRD.md`、`specs/SPEC.md` v1.3、`testing/TESTPLAN.md` v1.3、`plan/PLAN.md`、`ThunksList.md` |

## 2. 输入摘要

- 变更摘要：为 `BCryptEncrypt` / `BCryptDecrypt` 补齐 `BCRYPT_PAD_NONE`（裸 RSA 模幂）能力。实测确认 CryptoAPI 不存在 raw RSA 模式（`CryptEncrypt` / `CryptDecrypt(Final=FALSE)` 仍做 PKCS#1 v1.5 填充），因此自研 Montgomery 模幂，用 `CryptExportKey` 取出密钥材料后在同一进程内完成 `m^e mod n` / `c^d mod n`。
- 相关文档路径：`prd/PRD.md`、`specs/SPEC.md`、`testing/TESTPLAN.md`、`plan/PLAN.md`、`SDD-status.md`。
- 已知风险与阻断项：无阻断项；已知限制为“未在真实 Windows XP / Server 2003 上做端到端联调”。

## 3. 审查前提与已知约束

- 目标平台：Windows XP SP3 及以上（x86 / x64），需兼容 VC6 ~ 最新 MSVC 工具链，因此实现内不得使用 `std::vector`、`strcpy_s` 等设施。
- 内部辅助函数必须与既有内部设施一致，**不得导出符号**。
- 行为以原生 CNG 实测（Windows 11 24H2，1024-bit 密钥）为基准，无法对齐处必须在 Specs 中记录差异。

## 4. 审查结论等级

**可由控制器继续调度**

## 5. 审查摘要

实现完整覆盖了 PRD 的功能需求与 Specs 的行为契约：

- 符号不可见性：`RsaModPow`、`RsaMontgomeryMultiply`、`RsaKeyMaterial`、`TryGetRsaKeyBitLength` 等全部位于 `bcrypt.hpp` 的匿名命名空间并带 `static`，`dumpbin /symbols` 确认为 `Static` 且不出现在导出表中。
- 行为对齐：错误矩阵、缓冲区语义、原地加解密、`flags` 分流（`0` 等价 `PAD_NONE`、含 `PAD_NONE` 位优先、未定义位先写 0 再报错、OAEP 如实报告不支持）均与原生 CNG 逐项对拍通过；2048 位公钥/私钥、512 位、4096 位全部通过。
- 端到端：对接文档 §7 的 `Response` 能被完整还原（PEM 公钥 → `PAD_NONE` 加密 → type-1 去填充 → AES-128-CBC 解密 → 逐字节比对）。
- 构建与静态分析：x64/x86 Debug/Release 构建通过；`/analyze` + CppCoreCheck 未新增高置信度安全告警（新增的 C6101 属项目既有基线风格）。

## 6. 必须修复

无。

## 7. 建议改进

1. **[P1] 私钥临时 BLOB 未清零**
   `ImportKeyPair` 的 `BCRYPT_RSAFULLPRIVATE_BLOB` / `LEGACY_RSAPRIVATE_BLOB` 分支中，`_pLegacyBlob` 持有完整私钥材料（`D`、`P`、`Q`、`DP`、`DQ`、`InverseQ`），`_freea` 前未清零，堆上会残留私钥副本。
   → 已修复：两条 `_freea` 前均补 `SecureZeroMemory(_pLegacyBlob, _cbLegacyBlob)`。

2. **[P1] `flags = BCRYPT_PAD_PKCS1 | BCRYPT_PAD_OAEP`（`0x6`）行为与原生不一致**
   原生 CNG 视两种填充同时置位为冲突：Encrypt 先写 `*pcbResult = 模长` 再 `STATUS_INVALID_PARAMETER`；Decrypt 先写 `0` 再 `STATUS_INVALID_PARAMETER`。原实现会落到 OAEP 分支返回 `STATUS_NOT_SUPPORTED`。
   → 已修复：`Encrypt` / `Decrypt` 在未知位校验后增加冲突分流；Specs §3.2.4 与 `ThunksList.md` 已同步；新增 TC-028 / TC-029。

3. **[P2] `FillRsaKeyBitLength` 签名无法表达失败**
   原实现返回 `void` 且用 `_Inout_ ULONG&`，即使 `CryptGetKeyParam` 失败也会留下 `uBitLength == 0` 的半初始化句柄。
   → 已修复：改为 `TryGetRsaKeyBitLength(_In_ HCRYPTKEY, _Out_ ULONG*) noexcept` 返回 `bool`；`BCryptImportKeyPair` 失败时返回 `STATUS_INVALID_PARAMETER` 并释放句柄，`CryptImportPublicKeyInfoEx2` 失败时 `SetLastError(ERROR_INVALID_PARAMETER)` + `FALSE`。

## 8. 可选优化

1. `RsaModPow` 目前直接使用 `d`，未使用 CRT（`p`/`q`/`dp`/`dq`/`qInv`）；2048 位私钥约 97 ms。若后续对旧系统性能有更高要求，可另开需求实现 CRT 版本（约 3~4 倍加速）。
2. `EncryptPadNone` / `DecryptPadNone` 每次调用都重新导出密钥材料。对短生命周期句柄是合理取舍（无缓存一致性问题），若出现高频调用场景可再评估按句柄缓存。
3. 静态分析的 C6101（`_Out_` 参数“返回未初始化内存”）在当前仓库属既有基线风格，本次未批量整改；如需收敛可在全仓层面单独处理。

## 9. 安全检查点

| 检查项 | 结论 |
| --- | --- |
| 输入校验与危险执行路径 | 通过：`cbInput` / `cbOutput` / 指针都有显式校验，模长与位长不匹配返回 `STATUS_INVALID_PARAMETER` |
| 认证、授权与越权风险 | 不涉及 |
| 敏感数据、密钥、令牌与 PII 暴露 | 通过：私钥与临时 BLOB 释放前 `SecureZeroMemory`；日志不输出密钥材料 |
| 输出、日志与错误信息泄漏 | 通过：错误码映射不包含密钥细节 |
| 资源滥用、DoS 与无上限分配 | 通过：模长上限 2048 字节（16384 位），`_malloca` 失败返回 `STATUS_NO_MEMORY` |
| DLL 劫持与模块搜索顺序 | 通过：仅使用 `bcrypt.dll` / `advapi32` 系统 API |
| 路径穿越、临时文件与 TOCTOU | 不涉及 |
| 命令/脚本注入、反序列化与动态加载 | 通过：BLOB 解析有 magic / 长度校验 |
| 原生内存安全、整数溢出与格式化字符串 | 通过：limb 索引与字节数均由校验后的模长推导，未发现溢出路径 |
| 权限边界与 ACL | 不涉及 |
| SAL / 静态分析 | 通过：全部公开与内部函数均带 SAL；`/analyze` 无新增高置信度安全告警 |

**是否建议专项安全审查：否**

## 10. 测试缺口

审查时发现的缺口已在本次收口一并补齐（TC-028 ~ TC-031）：

| 缺口 | 处置 |
| --- | --- |
| `flags = 0x6` 冲突未覆盖 | TC-028 / TC-029 |
| 解密 `pOutput == nullptr` 尺寸探测未覆盖 | TC-030 |
| `CryptImportPublicKeyInfoEx2` 导入路径位长未覆盖 | TC-031 |
| `LEGACY_RSAPRIVATE_BLOB` 私钥导入路径未单独覆盖 | 未补（该路径与 `BCRYPT_RSAFULLPRIVATE_BLOB` 共用位长补齐逻辑，已由 TC-027 / TC-031 覆盖位长契约；如后续修改该分支需补用例） |
| 旧系统（XP / Server 2003）真实环境验证 | 依赖 CI / 手工矩阵，见 TESTPLAN §7 |

## 11. 下一步建议

1. 执行 `record-document --type review` 与 `evidence --type review`。
2. 完成步骤 18 / 19 的项目级文档收口（`ARCHITECTURE.md` 的 TD-016 / TD-017 置信度、性能行数值修正）。
3. G3 交付门校验，并在交付说明中标注“未在真实 XP / 2003 环境验证，行为以原生 CNG 对拍 + 文档向量为准”。

**是否建议回退阶段：无**
