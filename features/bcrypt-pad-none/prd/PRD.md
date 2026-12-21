# BCrypt RSA `BCRYPT_PAD_NONE` Fallback PRD

| 元数据 | 内容 |
| --- | --- |
| 文档编号 | PRD-BCRYPT-PAD-NONE |
| 版本 | v1.1 |
| 状态 | 评审中 |
| 负责人 | YY-Thunks 维护者 |
| 评审人 | 待定 |
| 来源 | 策略实验平台 `/exp/v1/evaluate` 加解密客户端对接需求 |
| 最后更新时间 | 2026-12-21 13:59:56 +08:00 |
| 关联文档 | `specs/SPEC.md`、`plan/PLAN.md`、`testing/TESTPLAN.md` |

## 1. 背景与目标

### 1.1 背景

策略实验平台 `POST /exp/v1/evaluate` 要求客户端完成两段与 RSA 相关的运算：

1. **请求侧**：用服务端 2048-bit 公钥对 `{"key":"<b64>","iv":"<b64>"}` 做 **RSA PKCS#1 v1.5 公钥加密**（随机填充），标准 base64 后作为 `SKEY` 请求头。
2. **响应侧**：对响应信封中的 `t_str`（256 字节）做 **无填充（raw）RSA 公钥运算** `em = sig^e mod n`，结果固定 256 字节；随后手工校验 `00 01 FF...FF 00` 的 PKCS#1 v1.5 type-1 填充并取出 `{"key":"...","iv":"..."}`，再用其中的 AES-128 key/iv 解密 `data`。

在 CNG（`bcrypt.dll`）中，第 2 步对应 `BCryptEncrypt(hPubKey, sig, 256, NULL, NULL, 0, em, 256, &cb, BCRYPT_PAD_NONE)`；CNG 的 `BCryptDecrypt` 不支持"公钥解密"，因此 **`BCRYPT_PAD_NONE` 是客户端还原 `t_str` 的唯一可用路径**。

YY-Thunks 的 `bcrypt` fallback 目前在 Windows XP / Server 2003 等没有 `bcrypt.dll` 的系统上把 `BCRYPT_PAD_NONE` 直接映射到 CryptoAPI 的 `CryptEncrypt/CryptDecrypt(Final = FALSE)`；经实测该映射不成立（见 §2），导致客户端在旧系统上无法完成实验平台对接。

### 1.2 目标

- 让 `bcrypt` fallback 在**所有目标系统**（含 Windows XP / Server 2003）上按 CNG 语义实现 RSA 的 `BCRYPT_PAD_NONE` 加密与解密。
- 保证 `BCRYPT_PAD_NONE` 的返回值、`*pcbResult`、缓冲区不足、参数非法、公钥/私钥方向等可观测行为与原生 CNG 逐项一致。
- 不回归既有 `BCRYPT_PAD_PKCS1`（SKEY 加密、私钥解密）行为。

### 1.3 非目标

- 不实现 `BCRYPT_PAD_OAEP`、`BCRYPT_PAD_PSS`（继续返回 `STATUS_INVALID_PARAMETER` / `STATUS_NOT_SUPPORTED`，与当前一致）。
- 不改变 AES / DES / 3DES 等对称算法的既有 fallback。
- 不引入 OpenSSL、libtomcrypt 等第三方密码库。
- 不实现"公钥 `BCryptDecrypt`"——原生 CNG 亦不支持（实测 `STATUS_INVALID_PARAMETER`），fallback 需保持一致。

## 2. 问题定义

### 2.1 现状

`src/Thunks/bcrypt.hpp` 中 `BCryptKeyPair::Encrypt/Decrypt` 对 `BCRYPT_PAD_NONE` 的实现是：

```cpp
BOOL _bFinal = FALSE;                                    // PAD_NONE -> Final = FALSE
auto _cbOutputBufferNeed = _cbInput;
CryptEncrypt(hKey, NULL, _bFinal, 0, nullptr, &_cbOutputBufferNeed, 0);
...
CryptEncrypt(hKey, NULL, _bFinal, 0, _pOutput, &_cbInput, _cbOutput);
```

### 2.2 实测证据（Windows 11 24H2，Microsoft Enhanced RSA and AES Cryptographic Provider）

| 探测项 | 结果 |
| --- | --- |
| CNG `BCryptEncrypt(1024-bit, cbInput=16, PAD_NONE)` | `STATUS_INVALID_PARAMETER (0xC000000D)` |
| CNG `BCryptEncrypt(1024-bit, cbInput=128, PAD_NONE)` | `STATUS_SUCCESS`，输出 128 字节 |
| CNG `BCryptEncrypt(PAD_NONE)` 尺寸探测（`pOutput = nullptr`） | `STATUS_SUCCESS`，`*pcbResult = 模长`（与输入长度无关） |
| CNG 私钥句柄 / 公钥句柄 `BCryptEncrypt(PAD_NONE)` 同一输入 | 结果**完全相同**（加密恒用公钥指数 `e`） |
| CNG 私钥 `BCryptDecrypt(PAD_NONE)` | 成功，输出定长模长（左侧补 `0x00`） |
| CNG **公钥** `BCryptDecrypt(PAD_NONE)` / `(PAD_PKCS1)` | `STATUS_INVALID_PARAMETER`（不支持公钥解密） |
| CNG 输入 `>= n`（全 `0xFF`） | `STATUS_INVALID_PARAMETER` |
| CNG Encrypt 输出缓冲区不足 | `STATUS_BUFFER_TOO_SMALL (0xC0000023)`，`*pcbResult = 模长` |
| CNG Decrypt 输出缓冲区不足（私钥句柄） | `STATUS_INVALID_PARAMETER`，`*pcbResult = 模长`（与 Encrypt 不同） |
| CNG `flags = 0` | 等价 `BCRYPT_PAD_NONE`（裸模幂），`STATUS_SUCCESS` |
| CNG `flags = BCRYPT_PAD_OAEP` | 不支持，`STATUS_NOT_SUPPORTED (0xC00000BB)` |
| CryptoAPI `CryptEncrypt(Final = FALSE)`，16 字节输入 | 成功，但**两次调用结果不同**（仍执行 PKCS#1 v1.5 随机填充） |
| CryptoAPI `CryptEncrypt(Final = FALSE)`，118~128 字节输入 | `NTE_BAD_LEN (0x80090004)` → fallback 返回 `STATUS_INVALID_PARAMETER` |
| CryptoAPI `CryptDecrypt(Final = FALSE)` 解 CNG raw 密文 | `ERROR_GEN_FAILURE (31)` |

### 2.3 结论

1. **用户的判断成立**：当前 fallback 对 `BCRYPT_PAD_NONE` 的**任何**实际调用都无法成功——CNG 唯一合法的输入长度（= 模长）在 CryptoAPI 上必然返回 `NTE_BAD_LEN`；其余长度在 CNG 侧本就不合法。
2. CryptoAPI **不存在**可用的 raw RSA 模式：`Final = FALSE` 依旧执行 PKCS#1 v1.5 随机填充，且没有其他 API 能暴露裸模幂结果。
3. 因此修复方向只能是**自行实现模幂（modular exponentiation）**，密钥材料通过 `CryptExportKey` 导出 `PUBLICKEYBLOB` / `PRIVATEKEYBLOB` 获得。

## 3. 使用场景 / 用户故事

- **US-1（SKEY 生成，不得回归）**：客户端在 Windows XP 上导入服务端公钥（`BCRYPT_RSAPUBLIC_BLOB`），用 `BCryptEncrypt(..., BCRYPT_PAD_PKCS1)` 生成 256 字节 `SKEY`。
- **US-2（`t_str` 还原，本需求核心）**：客户端收到响应信封后，对 `t_str` 做标准 base64 解码得到 256 字节，调用 `BCryptEncrypt(hPubKey, sig, 256, NULL, NULL, 0, em, 256, &cb, BCRYPT_PAD_NONE)` 得到 `em`，再按 `00 01 FF{>=8} 00` 校验并截取 JSON，最终 AES 解密 `data`。
- **US-3（私钥 raw 解密）**：其他协议需要在客户端用私钥做裸模幂（`BCryptDecrypt(..., BCRYPT_PAD_NONE)`），fallback 需支持。
- **US-4（密钥规模）**：服务端使用 2048-bit 密钥；同时需兼容 1024-bit（既有单测）与最大 16384-bit。

## 4. 功能需求

| 编号 | 需求 | 优先级 |
| --- | --- | --- |
| F-1 | `BCryptEncrypt(PAD_NONE)`：`pOutput == nullptr` 时返回 `STATUS_SUCCESS` 且 `*pcbResult = uBitLength / 8`（任意 `cbInput`，含 0） | P0 |
| F-2 | `BCryptEncrypt(PAD_NONE)`：`cbInput < uBitLength / 8` → `STATUS_INVALID_PARAMETER`；`cbInput >` 模长时截断为前模长字节（对齐 CNG 实测） | P0 |
| F-3 | `BCryptEncrypt(PAD_NONE)`：输入值 `>= n` → `STATUS_INVALID_PARAMETER` | P0 |
| F-4 | `BCryptEncrypt(PAD_NONE)`：`cbOutput < 模长` → `STATUS_BUFFER_TOO_SMALL` 且 `*pcbResult = 模长` | P0 |
| F-5 | `BCryptEncrypt(PAD_NONE)`：成功时输出 `m^e mod n` 的定长大端字节，`*pcbResult = 模长`；**公钥句柄与私钥句柄结果一致** | P0 |
| F-6 | `BCryptDecrypt(PAD_NONE)`：仅私钥句柄可用，输出 `c^d mod n` 定长大端字节；公钥句柄返回 `STATUS_INVALID_PARAMETER` | P0 |
| F-7 | `BCryptDecrypt(PAD_NONE)`：`cbInput < 模长` 或 `c >= n` → `STATUS_INVALID_PARAMETER`；`cbInput >` 模长时截断为前模长字节 | P0 |
| F-8 | `pcbResult == nullptr`、`pInput == nullptr`（任意 `cbInput`）、未知 `flags` → `STATUS_INVALID_PARAMETER` | P1 |
| F-9 | 支持 512 ~ 16384 位、64 位对齐的 RSA 密钥 | P1 |
| F-10 | `BCRYPT_PAD_PKCS1` 既有路径（CryptoAPI `Final = TRUE`）行为不变 | P0 |
| F-11 | 密钥不可导出（`CryptExportKey` 失败）时返回 `STATUS_NOT_SUPPORTED`，不得崩溃 | P1 |

## 5. 非功能需求

| 类别 | 要求 |
| --- | --- |
| 性能 | 2048-bit `PAD_NONE` 单次运算在 Windows XP 单核基准下 < 100 ms；公钥指数 65537 时 < 20 ms |
| 兼容性 | Thunks 层代码兼容 VC6~VC2026 与 x86 / x64 / ARM64；不得使用 `std::vector`、`std::string`、`strcpy_s` 等现代设施；不得依赖 C++ 异常 |
| 安全 | 私钥运算使用 Montgomery ladder 或固定窗口 + 常数时间选择，避免明显的数据相关分支；不得记录密钥材料到日志；临时缓冲区使用 `_malloca` / `SecureZeroMemory` 清理 |
| 可靠性 | 任何输入组合都不得越界读写或崩溃；失败必须返回 NTSTATUS |
| 可维护性 | 模幂实现独立成内部辅助类型，配 why 注释说明算法来源与常量推导 |
| 可追溯性 | 同步更新仓库根 `ThunksList.md` 中 `BCryptEncrypt` / `BCryptDecrypt` 条目 |

## 6. 约束与边界

- 只能依赖 `advapi32` / `crypt32` 已有的 CryptoAPI（`CryptExportKey`）获取密钥材料，不能依赖 `bcrypt.dll`。
- 不得改变 `BCryptKeyPair` 的公开 ABI（`BCRYPT_KEY_HANDLE` 仍是内部对象指针）。
- 密钥句柄可能来自 `BCryptGenerateKeyPair`、`BCryptImportKeyPair`（`BCRYPT_RSAPUBLIC_BLOB` / `BCRYPT_RSAPRIVATE_BLOB` / `BCRYPT_RSAFULLPRIVATE_BLOB` / `LEGACY_*`），均以 `CRYPT_EXPORTABLE` 导入。
- 旧系统上 `_malloca` 上限较低（默认 1MB 栈阈值），16384-bit（2KB）密钥 + 中间量在安全范围内。
- 不得影响 `YY_Thunks_Target >= __WindowsNT6` 的原生路径（该分支直接转发系统 `BCryptEncrypt`）。

## 7. 风险与权衡

| 编号 | 风险 | 影响 | 缓解 |
| --- | --- | --- | --- |
| R-1 | 自研大数模幂存在正确性缺陷 | 加解密失败或产生错误密文 | 固定密钥 + 离线算出的预期值逐字节断言（KAT），叠加多密钥长度往返与文档给定向量；实现后追加 2048-bit 与 16384-bit 用例 |
| R-2 | 时序侧信道 | 私钥运算可能泄漏时序信息 | 采用 Montgomery ladder + 条件交换（见 Specs ADR-103），避免依赖数据分支；在 Specs 与 `ThunksList.md` 声明残留风险，建议高安全场景使用原生 CNG |
| R-3 | 性能退化 | XP 单核上 2048-bit 运算慢 | Montgomery 乘法 + 32 位 limb；基准测试设为验收项 |
| R-4 | 密钥不可导出 | 无法获得私钥指数 | 返回 `STATUS_NOT_SUPPORTED` 并文档化；本仓库生成的密钥均 `CRYPT_EXPORTABLE` |
| R-5 | `_malloca` 在极小栈线程上失败 | 返回 `STATUS_NO_MEMORY` | 显式检查并返回错误码 |

## 8. 验收标准

| 编号 | 验收项 | 可观察结果 |
| --- | --- | --- |
| AC-1 | 与原生 CNG 输出一致 | 同一密钥、同一输入下，fallback 输出的密文/明文与系统 `BCryptEncrypt/BCryptDecrypt(PAD_NONE)` 100% 相同（1024 / 2048 位，公钥/私钥句柄各一组）。确定性验证以固定密钥的离线预期值（TC-005 / TC-032）与文档向量（TC-015）为准，不依赖运行时对比原生实现 |
| AC-2 | 端到端还原 `t_str` | 使用对接文档 §7 的公钥与示例响应信封，解密得到的 `Response` JSON 与文档给出的明文逐字段一致 |
| AC-3 | 错误矩阵一致 | F-1~F-8 全部用例返回与原生 CNG 相同的 `NTSTATUS` 与 `*pcbResult` |
| AC-4 | 无回归 | 既有 `bcrypt.UnitTest.cpp` 全部用例通过（含 `RSA加密测试`、`RSA解密测试`、`RSA密钥导出`） |
| AC-5 | 构建与静态分析 | `src/YY_Thunks.sln` x86/x64 Debug/Release 构建通过，代码分析无高置信度告警 |
| AC-6 | 文档同步 | `ThunksList.md` 与 `wiki/features/bcrypt-pad-none` 文档更新完成 |

## 9. 里程碑建议

| 里程碑 | 内容 |
| --- | --- |
| M1 | 完成 Specs 与 AI 技术审查，确定模幂实现方案与错误矩阵 |
| M2 | 实现 `BCryptKeyPair::Encrypt/Decrypt` 的 `PAD_NONE` 分支与内部大数模幂 |
| M3 | 补齐单元测试（含固定预期值 KAT、文档向量、错误矩阵），构建与静态分析通过 |
| M4 | 更新 `ThunksList.md`，完成 AI 审查与人工确认 |

## 10. 待确认事项

| 编号 | 事项 | 建议 |
| --- | --- | --- |
| Q-1 | 是否需要支持私钥 `PAD_NONE`（`BCryptDecrypt`）？本需求只用到公钥加密 | 建议支持（F-6），成本可控且与其他客户端协议兼容 |
| Q-2 | 是否接受"私钥运算存在残留时序侧信道"的声明 | 建议接受并在 `ThunksList.md` 注明 |
| Q-3 | 是否需要为 16384-bit 密钥补充测试（执行时间较长） | 建议仅在 Specs 中声明支持，单测覆盖到 4096-bit 即可 |
