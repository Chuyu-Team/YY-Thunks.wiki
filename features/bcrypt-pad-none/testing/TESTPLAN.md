# BCrypt RSA `BCRYPT_PAD_NONE` Fallback 测试策略与测试计划

| 元数据 | 内容 |
| --- | --- |
| 文档编号 | TESTPLAN-BCRYPT-PAD-NONE |
| 版本 | v1.4 |
| 状态 | 评审中 |
| 负责人 | YY-Thunks 维护者 |
| 来源 | `prd/PRD.md` v1.1、`specs/SPEC.md` v1.4 |
| 最后更新时间 | 2026-12-21 13:59:56 +08:00 |

## 1. 测试目标

- 验证 fallback 的 `BCryptEncrypt/BCryptDecrypt` 在 `BCRYPT_PAD_NONE` 下的返回值、错误码与 `*pcbResult` 与原生 CNG 一致；密码学输出则用固定密钥的离线预期值（KAT）与文档向量确定性校验。
- 验证策略实验平台 `t_str` 还原链路（RSA 公钥裸模幂 + type-1 去填充 + AES 解密）端到端可用。
- 验证 `BCRYPT_PAD_PKCS1` 既有行为无回归。

## 2. 测试范围

### 2.1 覆盖范围

- `src/Thunks/bcrypt.hpp` 新增的 `RsaModPow`、`ExportRsaPublicKeyMaterial`、`ExportRsaPrivateKeyMaterial`。
- `BCryptKeyPair::Encrypt` / `BCryptKeyPair::Decrypt` 的 `BCRYPT_PAD_NONE` 分支。
- 既有 `BCRYPT_PAD_PKCS1` 分支的回归。

### 2.2 不覆盖范围

- 对称算法（AES/DES/3DES/RC2/RC4）fallback。
- `BCRYPT_PAD_OAEP` / `BCRYPT_PAD_PSS` 的成功路径（继续保持不支持；其错误返回已由 TC-011 / TC-024 / TC-028 / TC-029 覆盖）。
- 真实 Windows XP 环境（本机无 XP 环境；通过 `AwaysNullGuard` 在现代系统上强制走 fallback 分支）。
- 16384-bit 私钥性能（仅保证可正确完成，不设时间断言）。

## 3. 测试策略与层次

| 层次 | 手段 | 说明 |
| --- | --- | --- |
| 单元测试 | MSTest Native Unit Test（`src/YY-Thunks.UnitTest/bcrypt.UnitTest.cpp`） | 主手段；通过 `AwaysNullGuard` 强制 fallback，输出用固定密钥的离线预期值（KAT）与文档向量校验 |
| 构建验证 | `src/YY_Thunks.sln` x86/x64 Debug/Release | 必须全部通过 |
| 静态分析 | MSBuild `/analyze`（Native Code Analysis） | 无高置信度安全告警 |
| 端到端验证 | 对接文档 §7 的公钥与示例响应信封 | 单元测试内完成（不依赖网络） |
| 手工验证 | 无（全部可自动化） | 若需真实旧系统，另建人工矩阵，见 §7 |

### 3.1 强制 fallback 与预期值约定

- `PAD_NONE` 用例直接并入被测 API 所属的既有测试类：加密用例在 `TEST_CLASS(BCryptEncrypt)`，解密用例在 `TEST_CLASS(BCryptDecrypt)`，密钥位长探测用例在 `TEST_CLASS(BCryptImportKeyPair)` / `TEST_CLASS(CryptImportPublicKeyInfoEx2)`；不为 `PAD_NONE` 单独新建测试类。
- 对应测试类构造函数中 `Guard |= YY::Thunks::aways_null_try_get_BCryptEncrypt;` 等；并由该类的 `TEST_METHOD_INITIALIZE` 逐一 `Assert::IsTrue(YY::Thunks::aways_null_try_get_<ApiName>)` 复核（覆盖该类全部 `Guard |=`），防止误测原生 API。
- 密码学输出**不做运行时原生对拍**：加密用例断言输出等于固定 1024 位密钥 + 固定明文的离线预期密文（TC-005），解密用例断言输出等于固定密文的预期明文（TC-032）；端到端使用对接文档 §7 向量（TC-015）。
- 这样可在没有原生 `bcrypt.dll` 的旧系统上执行，且预期值不随机器/系统版本漂移。

## 4. 关键风险点

| 编号 | 风险 | 测试关注 |
| --- | --- | --- |
| R-1 | Montgomery 实现正确性 | TC-005 / TC-032 固定密钥预期值 + TC-004 / TC-019 / TC-021 多长度往返 + TC-015 文档向量 |
| R-2 | 错误码/`*pcbResult` 与 CNG 不一致 | TC-001~TC-012 逐项断言 |
| R-3 | 输入输出重叠导致数据被破坏 | TC-013 |
| R-4 | 既有 PKCS#1 回归 | TC-014 |
| R-5 | 性能不达标 | TC-016 / TC-017 |

## 5. 关键测试用例

> 说明：L2 风险等级不启用详细测试用例步骤（步骤 11），此处用例即为实现阶段的验收依据；实现时按此表逐项落地为 `TEST_METHOD`，命名与表格一致。

| 编号 | 用例名称 | 前置条件 | 输入 | 预期结果 | 自动化 |
| --- | --- | --- | --- | --- | --- |
| TC-001 | PAD_NONE尺寸探测_任意输入长度应返回模长 | 1024-bit 密钥对 | `pOutput=nullptr`，`cbInput ∈ {0,1,127,128,129}` | `STATUS_SUCCESS` 且 `*pcbResult == 128` | 单元测试 |
| TC-002 | PAD_NONE加密_输入长度小于模长应返回INVALID_PARAMETER | 1024-bit 密钥对 | `cbInput ∈ {0,1,127}`，输出缓冲 128 | `STATUS_INVALID_PARAMETER (0xC000000D)`，且 `*pcbResult` 保持模长 128 | 单元测试 |
| TC-003 | PAD_NONE加密_公钥与私钥句柄结果应一致 | 1024-bit 密钥对 + 导出的公钥句柄 | 128 字节固定输入 | 两个句柄输出 128 字节且逐字节相同 | 单元测试 |
| TC-004 | PAD_NONE解密_往返应还原明文 | 1024-bit 密钥对 | 128 字节固定输入 | 加密后私钥解密得到原输入 | 单元测试 |
| TC-005 | PAD_NONE加密_固定密钥应输出预期密文 | 内置固定 1024-bit 密钥（`BCRYPT_RSAFULLPRIVATE_BLOB`，由 `InitFixed()` 导入） | 固定明文 `00 01 02 … 7F`（128 字节，首字节为 0 保证小于模数） | 输出 128 字节等于离线计算的期望密文 `4413FDCD…152614BC1`（`c = m^e mod n`，用 .NET `BigInteger.ModPow` 独立算出）；不调用原生 CNG 对拍 | 单元测试 |
| TC-006 | PAD_NONE加密_输入大于等于模长应返回INVALID_PARAMETER | 1024-bit 密钥对 | 128 字节全 `0xFF` | `STATUS_INVALID_PARAMETER` | 单元测试 |
| TC-007 | PAD_NONE加密_输出缓冲区不足应返回BUFFER_TOO_SMALL | 1024-bit 密钥对 | `cbOutput = 127` | `STATUS_BUFFER_TOO_SMALL (0xC0000023)` 且 `*pcbResult == 128` | 单元测试 |
| TC-008 | PAD_NONE解密_公钥句柄应返回INVALID_PARAMETER | 公钥句柄 | 128 字节合法密文 | `STATUS_INVALID_PARAMETER` | 单元测试 |
| TC-009 | PAD_NONE解密_输入长度小于模长应返回INVALID_PARAMETER | 私钥句柄 | `cbInput ∈ {0,1,127}` | `STATUS_INVALID_PARAMETER`，且 `*pcbResult == 0` | 单元测试 |
| TC-010 | PAD_NONE解密_密文大于等于模长应返回INVALID_PARAMETER | 私钥句柄 | 128 字节全 `0xFF` | `STATUS_INVALID_PARAMETER` | 单元测试 |
| TC-011 | PAD_NONE加密_未知Flags应返回INVALID_PARAMETER / PAD_NONE解密_未知Flags应返回INVALID_PARAMETER | 公钥/私钥句柄 | `flags ∈ {BCRYPT_PAD_PSS, 0x80000000}` | `STATUS_INVALID_PARAMETER`，且 `*pcbResult == 0`；`flags = 0` 等价 `PAD_NONE`，见 TC-023 | 单元测试 |
| TC-012 | PAD_NONE加密_pcbResult为空应返回INVALID_PARAMETER / PAD_NONE解密_pcbResult为空应返回INVALID_PARAMETER | 公钥/私钥句柄 | `pcbResult = nullptr` | `STATUS_INVALID_PARAMETER` | 单元测试 |
| TC-013 | PAD_NONE加密_输入输出重叠应正确 / PAD_NONE解密_输入输出重叠应正确 | 私钥句柄 | `pInput == pOutput` 的 128 字节缓冲 | 结果与不重叠时相同 | 单元测试 |
| TC-014 | PAD_PKCS1_既有加密解密应无回归 | 1024-bit 密钥对 | 16 字节明文 | 既有 `RSA加密测试` / `RSA解密测试` / `RSA密钥导出` 全部通过 | 单元测试 |
| TC-015 | 文档向量_响应信封应能还原Response | 对接文档 §7 公钥 | 文档示例 `t_str` / `data` | 还原出 `{"code":0,"config_version":"1","degraded":false,"params":{"ad_popup":{"enable":true}},"ttl":300,"valid_until":1765950300,"vids":[1001001]}` | 单元测试 |
| TC-016 | PAD_NONE加密_2048位公钥性能应满足宽松上限 | 2048-bit 密钥对 | 100 次 `PAD_NONE` 公钥加密 | 输出平均耗时日志；断言为「总耗时 ≤ 单次上限 × 次数」，单次上限 200 ms（Debug 500 ms），避免 CI 抖动 | 单元测试 |
| TC-017 | PAD_NONE解密_2048位私钥性能应满足宽松上限 | 2048-bit 私钥句柄 | 20 次 `PAD_NONE` 私钥解密 | 输出平均耗时日志；断言为「总耗时 ≤ 单次上限 × 次数」，单次上限 1000 ms（Debug 3000 ms）；实测 Release 平均 96 ms（未用 CRT，见 SPEC ADR-104） | 单元测试 |
| TC-018 | ~~BCryptImportKeyPair公钥_解密应返回INVALID_PARAMETER~~（已废弃，合并入 TC-008） | — | — | 与 TC-008 检查对象与预期完全相同，保留编号占位 | 已废弃 |
| TC-019 | PAD_NONE解密_512位密钥应正确往返 | 512-bit 密钥对（最小支持长度） | 64 字节固定输入 | 加密后私钥解密还原原输入 | 单元测试 |
| TC-020 | PAD_NONE加密_空输入指针应返回INVALID_PARAMETER / PAD_NONE解密_空输入指针应返回INVALID_PARAMETER | 公钥/私钥句柄 | `pInput = nullptr` 且 `cbInput = 0` 且 `pOutput != nullptr` | `STATUS_INVALID_PARAMETER` | 单元测试 |
| TC-021 | PAD_NONE解密_4096位密钥应正确往返 | 4096-bit 密钥对 | 512 字节固定输入 | 加密后私钥解密还原原输入 | 单元测试 |
| TC-022 | PAD_NONE加密_输入长度大于模长应截断为前模长字节 | 1024-bit 密钥对 | 128 字节输入尾部追加 1 个多余字节（共 129） | 输出与 128 字节输入完全一致（多余尾字节被忽略），返回 `STATUS_SUCCESS` | 单元测试 |
| TC-023 | PAD_NONE加密_Flags为零应按裸模幂处理 / PAD_NONE解密_Flags为零应按裸模幂处理 | 1024-bit 密钥对 | 加密侧测 `flags ∈ {0, BCRYPT_PAD_NONE \| BCRYPT_PAD_PKCS1}`（`0` 与 `0x3`）；解密侧测 `flags ∈ {0, BCRYPT_PAD_NONE \| BCRYPT_PAD_OAEP}`（`0` 与 `0x5`，见 SPEC §3.2.4） | 输出与 `BCRYPT_PAD_NONE` 完全相同 | 单元测试 |
| TC-024 | PAD_NONE加密_OAEP应返回NOT_SUPPORTED | 1024-bit 密钥对 | `flags = BCRYPT_PAD_OAEP`，32 字节输入 | `STATUS_NOT_SUPPORTED (0xC00000BB)`，且 `*pcbResult == 128`（有意差异，见 SPEC §3.2.4） | 单元测试 |
| TC-025 | PAD_NONE解密_密文大于模长应截断为前模长字节 | 1024-bit 私钥句柄 | 128 字节合法密文尾部追加 1 个多余字节 | 输出与 128 字节密文完全一致 | 单元测试 |
| TC-026 | PAD_NONE解密_输出缓冲区不足应返回INVALID_PARAMETER | 1024-bit 私钥句柄 | `cbOutput = 127` | `STATUS_INVALID_PARAMETER (0xC000000D)`，且 `*pcbResult == 128` | 单元测试 |
| TC-027 | BCryptImportKeyPair公钥位长_尺寸探测应返回模长 | 通过 `BCryptImportKeyPair(BCRYPT_RSAPUBLIC_BLOB)` 导入的公钥句柄 | `pOutput = nullptr` | `STATUS_SUCCESS` 且 `*pcbResult == 128`（验证 `uBitLength` 补齐，见 SPEC §3.2.5） | 单元测试 |
| TC-028 | PAD_NONE加密_Flags同时包含PKCS1与OAEP应返回INVALID_PARAMETER | 1024-bit 密钥对 | `flags = BCRYPT_PAD_PKCS1 \| BCRYPT_PAD_OAEP`（`0x6`） | `STATUS_INVALID_PARAMETER` 且 `*pcbResult == 128`（先写模长，见 SPEC §3.2.4） | 单元测试 |
| TC-029 | PAD_NONE解密_Flags同时包含PKCS1与OAEP应返回INVALID_PARAMETER | 1024-bit 私钥句柄 | `flags = BCRYPT_PAD_PKCS1 \| BCRYPT_PAD_OAEP`（`0x6`） | `STATUS_INVALID_PARAMETER` 且 `*pcbResult == 0`（先写 0，见 SPEC §3.2.4） | 单元测试 |
| TC-030 | PAD_NONE解密_输出为空应返回模长 | 1024-bit 私钥句柄 | `pOutput = nullptr`、`cbOutput = 0`、128 字节合法密文 | `STATUS_SUCCESS` 且 `*pcbResult == 128` | 单元测试 |
| TC-031 | RSA公钥导入后PAD_NONE尺寸探测应返回模长 | 通过 `CryptImportPublicKeyInfoEx2` 导入的公钥句柄 | `pOutput = nullptr`、`cbInput = 0` | `STATUS_SUCCESS` 且 `*pcbResult == 128`（验证第二条导入路径同样补齐 `uBitLength`，见 SPEC §3.2.5） | 单元测试 |
| TC-032 | PAD_NONE解密_固定密钥应输出预期明文 | 内置固定 1024-bit 私钥（`InitFixed()` 导入） | TC-005 的期望密文（128 字节） | 输出等于固定明文 `00 01 02 … 7F`（`m = c^d mod n`，与 TC-005 构成闭环但各自独立断言完整预期值）；4096 位由 TC-021 覆盖 | 单元测试 |

> 说明：内部 `RsaModPow` / `ExportRsaXXXKeyMaterial` 位于 `bcrypt.hpp` 的匿名命名空间，只能通过公开的 `BCryptEncrypt` / `BCryptDecrypt` 间接覆盖，因此不安排“直测内部函数”的用例。

## 6. 非功能验证

| 类别 | 验证方式 | 通过标准 |
| --- | --- | --- |
| 性能 | TC-016 / TC-017 | 满足上表阈值（Debug 配置放宽 5 倍） |
| 稳定性 | 所有用例连续执行 10 次 | 无崩溃、无内存泄漏（ASan 启用时无告警） |
| 静态分析 | MSBuild Native Code Analysis | 无高置信度告警（C6xxx 安全类） |
| 兼容性 | x86 / x64 全配置构建 | 全部成功 |

## 7. 手工验证矩阵（仅当具备旧系统环境时执行）

| 环境 | 步骤 | 预期 |
| --- | --- | --- |
| Windows XP SP3 x86 | 使用服务端公钥生成 SKEY 并调用测试环境 `?debug=0` 接口 | 返回 `errno=0` 且能还原 `Response` |
| Windows Server 2003 x86 | 同上 | 同上 |

> 若 CI 无旧系统，可在交付说明中标注"未在真实 XP 环境验证，行为以固定预期值向量（TC-005 / TC-032）+ 文档向量（TC-015）+ 错误码断言为准"。

## 8. 准入 / 准出条件

### 8.1 准入

- Specs 与 AI 技术审查通过。
- 测试工程可构建。

### 8.2 准出

- TC-001 ~ TC-032 全部通过（TC-018 已废弃，合并入 TC-008）。
- `src/YY_Thunks.sln` x86/x64 Debug/Release 构建通过。
- 静态分析无高置信度告警。
- 既有 `bcrypt.UnitTest.cpp` 全量用例通过。
- 交付证据（build / test / analysis / review）已通过 `sdd-workflow` 登记。


## 9. 本轮变更清单（v1.2）

| 项 | 说明 |
| --- | --- |
| 变更来源 | 步骤 14 实现阶段的原生 CNG 实测（Windows 11 24H2，1024-bit 密钥）与 `SPEC.md` v1.2（§3.2.1 / §3.2.2 / §3.2.4 / §3.2.5） |
| 新增 | TC-022（加密截断）、TC-023（`flags = 0` 等价 `PAD_NONE`）、TC-024（OAEP 报告不支持）、TC-025（解密截断）、TC-026（解密输出缓冲区不足）、TC-027（导入句柄位长） |
| 修改 | TC-002 / TC-009（`129` 属于截断而非错误）、TC-005（收敛为 1024/2048，4096 由 TC-021 覆盖）、TC-011（`flags = 0` 等价 `PAD_NONE`，未知位断言 `*pcbResult == 0`）、TC-016（1000 → 100 次）、TC-017（100 → 20 次） |
| 废弃 | TC-018（与 TC-008 检查对象和预期完全重复；编号保留占位，不回收、不复用） |
| 未受影响、原样保留 | TC-001、TC-003、TC-004、TC-006 ~ TC-008、TC-010、TC-012 ~ TC-015、TC-019 ~ TC-021 |
| 冲突处置 | 无。实测结果与 `SPEC.md` v1.1 早期假设冲突处，已统一以实测为准回写 SPEC v1.2 |

## 10. 本轮变更清单（v1.3）

| 项 | 说明 |
| --- | --- |
| 变更来源 | 步骤 16 AI 实现审查提出的测试缺口（`review/REVIEW-IMPLEMENTATION-2026-12-21-12-58-52.md`）与 `SPEC.md` v1.3 |
| 新增 | TC-028 / TC-029（`flags = 0x6` 冲突分流，Encrypt 写模长、Decrypt 先写 0）、TC-030（解密 `pOutput = nullptr` 尺寸探测）、TC-031（`CryptImportPublicKeyInfoEx2` 导入路径位长） |
| 修改 | 无 |
| 废弃 | 无 |
| 未受影响、原样保留 | TC-001 ~ TC-027 |
| 冲突处置 | 无。审查确认实现与原生 CNG 实测一致，本次仅补齐缺失测试点 |

## 11. 本轮变更清单（v1.4）

| 项 | 说明 |
| --- | --- |
| 变更来源 | 用户反馈：`PAD_NONE` 用例不应单独建测试类；密码学输出不应与原生 CNG 运行时对拍，而应断言与预期值一致。同步 `SPEC.md` v1.4 |
| 组织调整 | 删除 `TEST_CLASS(BCryptEncryptPadNone)` / `TEST_CLASS(BCryptDecryptPadNone)`：16 个 PAD_NONE 加密用例与文档向量用例并入 `TEST_CLASS(BCryptEncrypt)`，17 个 PAD_NONE 解密用例并入 `TEST_CLASS(BCryptDecrypt)`；TC-027 位长用例并入 `TEST_CLASS(BCryptImportKeyPair)`；删除 `PadNoneNativeCng` / `PadNoneNativeEncrypt` 与「原生对拍」辅助设施 |
| 修改 | §1 目标、§3 单元测试行、§3.1（改写为「强制 fallback 与预期值约定」）、§4 R-1、TC-005（改名 `PAD_NONE加密_固定密钥应输出预期密文`，改为固定密钥 + 固定明文的离线期望密文）、TC-021（改名 `PAD_NONE解密_4096位密钥应正确往返`，去掉原生对拍断言）、§7 手工矩阵说明、§8.2 覆盖范围改为 TC-001 ~ TC-032 |
| 新增 | TC-032「PAD_NONE解密_固定密钥应输出预期明文」：用 TC-005 的期望密文解出固定明文 `00 01 02 … 7F` 并逐字节断言 |
| 废弃 | 无（TC-018 继续保持废弃占位） |
| 未受影响、原样保留 | TC-001 ~ TC-004、TC-006 ~ TC-020、TC-022 ~ TC-031 的检查对象、输入与预期结果均未变化 |
| 冲突处置 | 无。固定密钥与期望密文由 .NET `BigInteger.ModPow(m, e, n)` 独立离线算出，并已用 `ModPow(c, d, n) == m` 反向验证，不依赖被测实现 |
