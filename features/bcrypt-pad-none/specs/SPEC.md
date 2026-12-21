# BCrypt RSA `BCRYPT_PAD_NONE` Fallback Specs

| 元数据 | 内容 |
| --- | --- |
| 文档编号 | SPEC-BCRYPT-PAD-NONE |
| 版本 | v1.4 |
| 状态 | 评审中 |
| 负责人 | YY-Thunks 维护者 |
| 来源 | `prd/PRD.md` v1.1 |
| 最后更新时间 | 2026-12-21 13:59:56 +08:00 |
| 关联文档 | `prd/PRD.md`、`plan/PLAN.md`、`testing/TESTPLAN.md` |

## 1. 总体设计概览

### 1.1 目标

在不引入第三方密码库、不改变 `BCryptKeyPair` 公开 ABI 的前提下，为 `bcrypt` fallback 补齐 RSA `BCRYPT_PAD_NONE`（无填充裸模幂）语义：

- `BCryptEncrypt(PAD_NONE)`：`c = m^e mod n`（无论句柄为公钥还是私钥，恒用公钥指数 `e`）。
- `BCryptDecrypt(PAD_NONE)`：`m = c^d mod n`（仅私钥句柄；公钥句柄返回 `STATUS_INVALID_PARAMETER`）。

### 1.2 设计原则

1. **行为对齐原生 CNG**：返回值、`*pcbResult`、缓冲区不足、参数校验顺序全部以 Windows 11 实测的 CNG 行为为准（见 PRD §2.2）。
2. **不重复造轮子，但 CryptoAPI 无可用能力**：实测 CryptoAPI 不存在 raw RSA 模式，只能在 Thunks 层内实现模幂。
3. **不污染既有路径**：`BCRYPT_PAD_PKCS1` 继续走 CryptoAPI `CryptEncrypt/CryptDecrypt(Final = TRUE)`，代码路径与现状一致。
4. **不引入现代设施**：Thunks 层仅使用 Win32 类型 + C 风格内存管理（`_malloca` / `_freea`），兼容 VC6~VC2026。

### 1.3 非目标

- 不实现 `BCRYPT_PAD_OAEP` / `BCRYPT_PAD_PSS`（保持 `STATUS_INVALID_PARAMETER` / `STATUS_NOT_SUPPORTED`）。
- 不实现 RSA 密钥生成算法本身（继续走 `CryptGenKey`）。
- 不改变对称密钥（AES/DES/3DES/RC2/RC4）的既有 fallback。

## 2. 模块划分与职责

| 模块 | 文件 | 职责 |
| --- | --- | --- |
| 大数模幂（新增） | `src/Thunks/bcrypt.hpp` → `YY::Thunks` 匿名命名空间 | 提供 `RsaModPow`：定长大端字节的 `base^exp mod modulus`；Montgomery 乘法 + 常数时间阶梯 |
| 密钥材料导出（新增） | 同上 | `ExportRsaPublicKeyMaterial` / `ExportRsaPrivateKeyMaterial`：通过 `CryptExportKey` 取得 `n`、`e`、`d` 并转换为大端字节 |
| 密钥对加解密（改造） | `src/Thunks/bcrypt.hpp` → `BCryptKeyPair::Encrypt/Decrypt` | 按 `_fFlags` 分流：`PAD_NONE` 走自研模幂；`PAD_PKCS1` 保持 CryptoAPI |
| 单元测试（新增用例） | `src/YY-Thunks.UnitTest/bcrypt.UnitTest.cpp` | `PAD_NONE` 用例并入既有 `TEST_CLASS(BCryptEncrypt)` / `TEST_CLASS(BCryptDecrypt)`，密钥位长用例并入 `TEST_CLASS(BCryptImportKeyPair)` / `TEST_CLASS(CryptImportPublicKeyInfoEx2)`；密码学输出用固定密钥的离线预期值（KAT）与文档向量校验，不做运行时原生对拍 |
| 文档（更新） | `ThunksList.md` | 补充 `BCryptEncrypt` / `BCryptDecrypt` 的 `PAD_NONE` 说明与已知限制 |

### 2.1 关键设计决策（ADR 摘要）

| 编号 | 决策 | 原因 | 备选方案与弃用理由 |
| --- | --- | --- | --- |
| ADR-101 | 自研 Montgomery 模幂，而非继续复用 CryptoAPI | 实测 CryptoAPI `CryptEncrypt/CryptDecrypt(Final = FALSE)` 仍执行 PKCS#1 v1.5 随机填充，且对模长输入直接 `NTE_BAD_LEN`；没有任何 API 暴露裸模幂 | ① `CryptVerifySignature` 只能校验不能取回明文；② 引入 OpenSSL 违反项目"零第三方依赖"约束 |
| ADR-102 | 使用 **32 位 limb + 64 位中间量** | x86/x64/ARM64 通用；VC6 起支持 `unsigned __int64`；避免 `_umul128` / `__int128` 的平台差异 | 64 位 limb 需要 `__int128` 或 `_umul128`，在 x86 上不可用 |
| ADR-103 | 使用 **Montgomery 阶梯（ladder）+ 条件交换**，而非固定窗口查表 | 阶梯每 bit 固定 2 次乘法，指数位不参与内存寻址，避免私钥指数位经缓存时序泄漏 | 固定窗口查表更快，但表索引依赖私钥位，引入缓存侧信道 |
| ADR-104 | 私钥指数直接用 `d`，不使用 CRT | `BCryptDecrypt(PAD_NONE)` 在本需求中不是主路径；CRT 会引入 2 套模数、额外逆元校验与更多错误分支 | CRT 可提速约 4 倍，列为后续优化项（Specs §14 V-6） |
| ADR-105 | 每次调用通过 `CryptExportKey` 现场导出密钥材料，不缓存 | 避免在 `BCryptKeyPair` 内新增可被并发访问的可变状态；导出成本为微秒级，相对模幂可忽略 | 缓存需要额外的生命周期与并发设计，收益不足 |
| ADR-106 | `PAD_NONE` 的 `pOutput == nullptr` 尺寸探测对所有输入长度返回 `uBitLength / 8` | 与 CNG 实测一致（`cbInput = 0/1/127/128/129` 均返回 `STATUS_SUCCESS` + 模长）；调用方普遍依赖"先探测后分配"两段式调用 | 若按输入长度返回，会破坏 `CBuffer` 型两段式调用 |

## 3. API 设计

### 3.1 内部辅助 API

```cpp
namespace YY::Thunks
{
    namespace
    {
        // 便于阅读的定长大端字节视图
        struct RsaKeyMaterial
        {
            const BYTE* pModulus;     // 大端，长度 cbModulus
            ULONG       cbModulus;
            const BYTE* pExponent;    // 大端，长度 cbExponent
            ULONG       cbExponent;
        };

        static NTSTATUS __fastcall ExportRsaPublicKeyMaterial(
            _In_ HCRYPTKEY _hKey,
            _Out_writes_bytes_(_cbBuffer) BYTE* _pBuffer,
            _In_ ULONG _cbBuffer,
            _Out_ RsaKeyMaterial* _pMaterial,
            _Out_ ULONG* _pcbUsed) noexcept;

        static NTSTATUS __fastcall ExportRsaPrivateKeyMaterial(
            _In_ HCRYPTKEY _hKey,
            _Out_writes_bytes_(_cbBuffer) BYTE* _pBuffer,
            _In_ ULONG _cbBuffer,
            _Out_ RsaKeyMaterial* _pMaterial,
            _Out_ ULONG* _pcbUsed) noexcept;

        static NTSTATUS __fastcall RsaModPow(
            _In_reads_bytes_(_cbModulus) const BYTE* _pModulus,
            _In_ ULONG _cbModulus,
            _In_reads_bytes_(_cbExponent) const BYTE* _pExponent,
            _In_ ULONG _cbExponent,
            _In_reads_bytes_(_cbModulus) const BYTE* _pBase,
            _Out_writes_bytes_(_cbModulus) BYTE* _pOutput) noexcept;
    }
}
```

#### 3.1.1 `ExportRsaPublicKeyMaterial`

- **summary**：调用 `CryptExportKey(_hKey, NULL, PUBLICKEYBLOB, ...)`，把 `PUBLICKEYBLOB` 中的小端模数与 `pubexp` 转为大端，填入调用方缓冲区。
- **参数**：`_hKey` 为 `BCryptKeyPair` 内部的 CryptoAPI 句柄；`_pBuffer` / `_cbBuffer` 由调用方提供，容量需求为 `sizeof(PUBLICKEYSTRUC) + sizeof(RSAPUBKEY) + 模长`（最大 20 + 2048 字节）。
- **返回**：`STATUS_SUCCESS`；`CryptExportKey` 失败时返回其映射后的 `NTSTATUS`；`STATUS_BUFFER_TOO_SMALL` 表示缓冲区不足。
- **特殊值**：`_hKey` 为 `NULL` 时返回 `STATUS_INVALID_HANDLE`。
- **线程上下文**：可在任意线程调用；只读句柄，不修改 CryptoAPI 密钥状态。

#### 3.1.2 `ExportRsaPrivateKeyMaterial`

- **summary**：调用 `CryptExportKey(_hKey, NULL, PRIVATEKEYBLOB, ...)`，取出模数与私有指数 `privateExponent`（`PRIVATEKEYBLOB` 最后一字段），并转为大端。
- **返回**：`STATUS_SUCCESS`；`NTE_BAD_KEY_STATE` / `NTE_BAD_FLAGS` 等（密钥不可导出）→ `STATUS_NOT_SUPPORTED`（PRD F-11）。
- **备注**：本仓库创建/导入的 RSA 密钥均带 `CRYPT_EXPORTABLE`（`bcrypt.hpp` 中 `CryptGenKey` / `CryptImportKey` 调用点可查），正常路径不会触发不可导出分支。

#### 3.1.3 `RsaModPow`

- **summary**：计算 `base^exp mod modulus`，输入输出均为**定长大端**字节（长度 = `_cbModulus`）。内部使用 Montgomery 乘法 + 常数时间阶梯。
- **参数**：
  - `_pModulus` / `_cbModulus`：奇数模数，长度必须是 4 的倍数（`(bitLength + 31) / 32 * 4`），且 `>= 64` 字节。
  - `_pExponent` / `_cbExponent`：大端指数，允许前导零；`_cbExponent == 0` 视为指数 0。
  - `_pBase` / `_cbModulus`：大端底数，**必须 `< modulus`**（调用方负责校验）。
  - `_pOutput` / `_cbModulus`：输出缓冲区，与输入允许重叠（内部先复制）。
- **返回**：`STATUS_SUCCESS`；`STATUS_INVALID_PARAMETER`（模数为偶数、`_cbModulus == 0`、`_cbModulus % 4 != 0`）；`STATUS_NO_MEMORY`（`_malloca` 失败）。
- **备注**：不是通用大数库，只服务 RSA；不做符号处理。虽然 `BCryptGenerateKeyPair` 保证 `bitLength` 为 64 的倍数，但 `BCryptImportKeyPair` 可能收到任意 `BitLength`，因此 `_cbModulus % 4 != 0` 必须显式拒绝，避免 limb 截断产生错误结果。

### 3.2 对外 API 行为契约（`BCryptEncrypt` / `BCryptDecrypt`，RSA 密钥对 + `BCRYPT_PAD_NONE`）

下表为 **原生 CNG 实测语义**，fallback 必须逐项一致。

#### 3.2.1 `BCryptEncrypt(hKey, pInput, cbInput, pPaddingInfo, pIV, cbIV, pOutput, cbOutput, pcbResult, BCRYPT_PAD_NONE)`

| 顺序 | 条件 | 返回 | `*pcbResult` | 备注 |
| --- | --- | --- | --- | --- |
| 1 | `pcbResult == nullptr` | `STATUS_INVALID_PARAMETER` | 不写 | 最先校验 |
| 2 | 恒成立 | — | 写入模长 `uBitLength / 8` | **在任何输入校验之前**；以下各分支均保持该值 |
| 3 | `pOutput == nullptr` | `STATUS_SUCCESS` | 模长 | 任意 `cbInput`（含 0），不校验 `pInput` |
| 4 | `cbOutput < 模长` | `STATUS_BUFFER_TOO_SMALL` | 模长 | **优先于输入指针/长度/数值校验** |
| 5 | `pInput == nullptr` | `STATUS_INVALID_PARAMETER` | 模长 | |
| 6 | `cbInput < 模长` | `STATUS_INVALID_PARAMETER` | 模长 | |
| 7 | 输入值 `>= n` | `STATUS_INVALID_PARAMETER` | 模长 | 大端比较 |
| 8 | 其他 | `STATUS_SUCCESS` | 模长 | 输出 `m^e mod n` 定长大端 |

- `pPaddingInfo` / `pIV` / `cbIV` 在 `PAD_NONE` 下被忽略（与 CNG 一致）。
- `cbInput > 模长` 时 **不报错**，只取前「模长」字节，尾部多余字节被忽略（实测 CNG 行为）。

#### 3.2.2 `BCryptDecrypt(hKey, pInput, cbInput, pPaddingInfo, pIV, cbIV, pOutput, cbOutput, pcbResult, BCRYPT_PAD_NONE)`

| 顺序 | 条件 | 返回 | `*pcbResult` |
| --- | --- | --- | --- |
| 1 | `pcbResult == nullptr` | `STATUS_INVALID_PARAMETER` | 不写 |
| 2 | 恒成立 | — | 先写入 `0` |
| 3 | `pInput == nullptr` | `STATUS_INVALID_PARAMETER` | `0` |
| 4 | `cbInput < 模长` | `STATUS_INVALID_PARAMETER` | `0` |
| 5 | `pOutput == nullptr` | `STATUS_SUCCESS` | 模长 |
| 6 | 恒成立 | — | 写入模长 `uBitLength / 8` |
| 7 | 句柄无私有部分（公钥） | `STATUS_INVALID_PARAMETER` | 模长 |
| 8 | 输入值 `>= n` | `STATUS_INVALID_PARAMETER` | 模长 |
| 9 | `cbOutput < 模长` | `STATUS_INVALID_PARAMETER`（**不是** `BUFFER_TOO_SMALL`） | 模长 |
| 10 | 其他 | `STATUS_SUCCESS` | 模长（`c^d mod n` 定长大端） |

- `cbInput > 模长` 同样只取前「模长」字节。
- 判定"是否有私有部分"的实现方式：`CryptExportKey(hKey, NULL, PRIVATEKEYBLOB, ...)` 成功即视为私有句柄；失败返回 `STATUS_INVALID_PARAMETER`（CryptoAPI 对仅公钥句柄返回 `NTE_BAD_KEY_STATE`）。

#### 3.2.4 `_fFlags` 分流矩阵

| `_fFlags` 取值 | 处理 | 说明 |
| --- | --- | --- |
| `0` | 按 `BCRYPT_PAD_NONE` 处理 | 实测 CNG 下 `0` 与 `BCRYPT_PAD_NONE` 等价 |
| 含 `BCRYPT_PAD_NONE` 位（如 `0x3`、`0x5`） | 按 `BCRYPT_PAD_NONE` 处理 | `PAD_NONE` 位优先于 PKCS1 / OAEP 位（实测） |
| 同时含 `BCRYPT_PAD_PKCS1` 与 `BCRYPT_PAD_OAEP`（`0x6`） | Encrypt 先写模长、Decrypt 先写 0，再 `STATUS_INVALID_PARAMETER` | 实测 CNG 视两种填充同时置位为冲突 |
| 含未定义位（`BCRYPT_PAD_PSS`、`0x80000000` 等） | 先写 `*pcbResult = 0`，再 `STATUS_INVALID_PARAMETER` | 对齐 CNG |
| `BCRYPT_PAD_OAEP` | Encrypt 先写模长、Decrypt 先写 0，再 `STATUS_NOT_SUPPORTED` | **有意差异**：CryptoAPI 无法表达 OAEP，只能如实报告不支持 |
| 仅 `BCRYPT_PAD_PKCS1` | 走既有 CryptoAPI 路径（见 §3.2.3） | 行为不变 |

#### 3.2.5 密钥对位长（`uBitLength`）

`PAD_NONE` 与尺寸探测都以 `uBitLength / 8` 作为模长，因此**任何** RSA 密钥句柄都必须带有正确位长：

- `BCryptGenerateKeyPair` 路径在 `New()` 中记录位长。
- `BCryptImportKeyPair` 与 `CryptImportPublicKeyInfoEx2` 两条导入路径原本都不记录位长（为 0），导致导入后的公钥句柄尺寸探测返回 0、`PAD_NONE` 必然失败；本次统一通过内部辅助 `TryGetRsaKeyBitLength`（`CryptGetKeyParam(hKey, KP_KEYLEN, ...)`）补齐。
- 位长补齐失败（句柄无效或 `KP_KEYLEN` 不可用）时视为导入失败：`BCryptImportKeyPair` 返回 `STATUS_INVALID_PARAMETER`，`CryptImportPublicKeyInfoEx2` 置 `ERROR_INVALID_PARAMETER` 并返回 `FALSE`，不留半初始化句柄。

#### 3.2.3 `BCRYPT_PAD_PKCS1` 路径

保持现状：

- Encrypt：`CryptEncrypt(hKey, NULL, TRUE, 0, ...)`（PKCS#1 v1.5 type-2 随机填充）。
- Decrypt：`CryptDecrypt(hKey, NULL, TRUE, 0, ...)`。
- 既有单测 `RSA加密测试` / `RSA解密测试` 必须继续通过。

## 4. 数据结构与关键类型

### 4.1 大数表示

```cpp
// limb 采用小端序：uLimbs[0] 为最低 32 位
// 数值 = Σ uLimbs[i] << (32 * i)
typedef ULONG RsaLimb;
```

- 模长 `cbModulus` 必须是 4 的倍数；`cLimbs = cbModulus / 4`。
- 所有中间量使用 `_malloca` 分配，大小按 `cLimbs` 计算；16384-bit 时 `cLimbs = 512`，单个大数 2 KB，中间量峰值约 6 个（12 KB），远低于 `_malloca` 阈值。

### 4.2 关键常量

```cpp
// 32 位 limb，Montgomery 乘法的进位缓冲需要 2 * cLimbs + 1 个 limb
// 该 +1 用于容纳 CIOS 最后一轮的最高位进位（Knuth D 算法结论）
static constexpr ULONG kRsaMontgomeryExtraLimbs = 1;

// Montgomery 乘法的模逆种子：n0' = -n^-1 mod 2^32，用牛顿迭代 5 轮收敛
// 2^32 的位宽为 32，牛顿迭代每次精度翻倍：2 -> 4 -> 8 -> 16 -> 32
static constexpr ULONG kRsaMontgomeryInvIterations = 5;
```

### 4.3 密钥材料缓冲区

| 用途 | 大小 | 说明 |
| --- | --- | --- |
| 公钥导出 | `sizeof(PUBLICKEYSTRUC) + sizeof(RSAPUBKEY) + cbModulus` | 最大 20 + 2048 字节 |
| 私钥导出 | `sizeof(PRIVATEKEYSTRUC) + sizeof(RSAPUBKEY) + cbModulus * 9 / 2 + 8` | `PRIVATEKEYBLOB` = 模长 `cbModulus` + 5 个半长字段 `5 * cbModulus / 2` + 私有指数 `cbModulus`，即 `4.5 * cbModulus`；再留 8 字节对齐余量 |

## 5. 核心流程

### 5.1 `BCryptEncrypt(PAD_NONE)` 流程

> 权威契约以 §3.2.1（错误矩阵）与 §3.2.4（`_fFlags` 分流）为准；本节仅给出实现顺序概览。

```text
1. cbModulus = uBitLength / 8
2. 若 pcbResult == nullptr         -> STATUS_INVALID_PARAMETER
3. *pcbResult = cbModulus（任何校验前先写模长，对齐实测）
4. 按 §3.2.4 分流 _fFlags：未知位 -> STATUS_INVALID_PARAMETER；OAEP -> STATUS_NOT_SUPPORTED；
   PKCS1|OAEP 冲突 -> STATUS_INVALID_PARAMETER；0 与 PAD_NONE 等价走裸模幂
5. 若 cbOutput < cbModulus        -> STATUS_BUFFER_TOO_SMALL（判定先于输入校验）
6. 若 pInput == nullptr           -> STATUS_INVALID_PARAMETER
7. 若 cbInput < cbModulus         -> STATUS_INVALID_PARAMETER
8. 导出公钥材料 (n, e)
9. cbInput > cbModulus 时截取前 cbModulus 字节（对齐实测），得到 m
10. 若 m >= n                     -> STATUS_INVALID_PARAMETER
11. RsaModPow(n, e, m) -> pOutput；*pcbResult = cbModulus；STATUS_SUCCESS
```

### 5.2 `BCryptDecrypt(PAD_NONE)` 流程

> 权威契约以 §3.2.2（错误矩阵）与 §3.2.4（`_fFlags` 分流）为准；本节仅给出实现顺序概览。

```text
1. cbModulus = uBitLength / 8
2. 若 pcbResult == nullptr         -> STATUS_INVALID_PARAMETER
3. *pcbResult = 0（解密侧任何校验前先写 0，对齐实测）
4. 按 §3.2.4 分流 _fFlags：未知位 / PKCS1|OAEP 冲突 -> STATUS_INVALID_PARAMETER；
   OAEP 且私钥 -> *pcbResult = cbModulus 后 STATUS_NOT_SUPPORTED
5. 若句柄为公钥                   -> STATUS_INVALID_PARAMETER
6. 若 pInput == nullptr 或 cbInput < cbModulus -> STATUS_INVALID_PARAMETER
7. 导出私钥材料 (n, d)；失败 -> STATUS_INVALID_PARAMETER
8. 若 pOutput == nullptr          -> *pcbResult = cbModulus; STATUS_SUCCESS
9. 若 cbOutput < cbModulus        -> *pcbResult = cbModulus; STATUS_INVALID_PARAMETER（有意差异，见 §3.2.2）
10. cbInput > cbModulus 时截取前 cbModulus 字节，得到 c；c >= n -> STATUS_INVALID_PARAMETER
11. RsaModPow(n, d, c) -> pOutput；*pcbResult = cbModulus；STATUS_SUCCESS
```

> 注意步骤 5/6 的先后：实测 CNG 对"公钥 + 错误长度"返回 `STATUS_INVALID_PARAMETER` 且 `*pcbResult = 0`，两者不可区分；为简化实现，先判私钥再判长度，可观测结果一致。

### 5.3 `RsaModPow` 算法（Montgomery 阶梯）

```text
输入：n（奇数，L limbs），e（大端字节），m（< n，L limbs）
输出：m^e mod n（L limbs，大端）

1. n0inv = -n^-1 mod 2^32
2. R2 = 2^(64*L) mod n        // 由 1 连续倍长（mod n 加倍）64*L 次
3. one = MontMul(1, R2)        // = R mod n
4. base = MontMul(m, R2)       // = m * R mod n
5. r0 = one; r1 = base
6. for i = 0 .. cbExponent*8-1:        // 从最高位到最低位，按 cbExponent 的“字节长度”遍历
                                      // 前导零位照常参与 2 次 MontMul（正确但非最优），
                                      // 不跳过前导零，避免额外分支泄漏指数长度以外的信息
7.     bit = (e[i/8] >> (7 - i%8)) & 1
8.     cswap(r0, r1, bit)              // 常数时间条件交换
9.     r1 = MontMul(r0, r1)
10.    r0 = MontMul(r0, r0)
11.    cswap(r0, r1, bit)              // 还原
12. return MontMul(r0, 1)              // 退出 Montgomery 域
```

> 阶梯不变量：`r0 * base^prefix == r1`（在 Montgomery 域内），每 bit 固定 2 次 `MontMul`，与比特值无关；`cswap` 用掩码实现（`mask = 0 - bit`，逐 limb `t = (a ^ b) & mask`），避免分支。

### 5.4 `MontMul`（CIOS，Coarsely Integrated Operand Scanning）

```text
输入：a, b, n（各 L limbs），n0inv
输出：a * b * R^-1 mod n

t[0..L] = 0
for i = 0 .. L-1:
    C = 0
    for j = 0 .. L-1:
        (C, S) = t[j] + a[j] * b[i] + C
        t[j] = S
    (C, S) = t[L] + C
    t[L] = S
    t[L+1] += C                 // 需要 L+2 个 limb 的临时缓冲
    m = t[0] * n0inv mod 2^32
    (C, S) = t[0] + m * n[0]
    for j = 1 .. L-1:
        (C, S) = t[j] + m * n[j] + C
        t[j-1] = S
    (C, S) = t[L] + C
    t[L-1] = S
    t[L] = t[L+1] + C
    t[L+1] = 0
if t >= n: t -= n
return t
```

> 实现细节以 64 位中间量完成 `a[j] * b[i] + t[j] + C` 的乘加，避免溢出（`2^32-1` 平方 + `2*(2^32-1)` 仍小于 `2^64`）。

### 5.5 大端字节 ↔ limb 转换

- 输入：`pBytes[0]` 为最高有效字节；`uLimbs[i] = load_be32(pBytes + cbModulus - 4*(i+1))`。
- 输出：反向存储。
- 允许 `_pBase` 与 `_pOutput` 重叠（先复制到内部缓冲）。

## 6. 生命周期 / 状态机

无新增生命周期。模幂为无状态纯函数；密钥句柄生命周期仍由 `BCryptGenerateKeyPair` / `BCryptImportKeyPair` / `BCryptDestroyKey` 管理。

## 7. 并发与线程模型

- 不新增任何可变全局/静态状态（`n0inv`、`R2` 等均为调用内局部量）。
- 同一 `BCRYPT_KEY_HANDLE` 可被多线程并发调用（CryptoAPI `CryptExportKey` 只读，线程安全）。
- 不使用函数内 `static` 初始化，避免 XP 上的静态初始化/TLS 问题与 `atexit` 死锁。

## 8. 错误处理与日志策略

| 场景 | 返回 |
| --- | --- |
| 参数非法（长度、空指针、值 `>= n`、未知 flags） | `STATUS_INVALID_PARAMETER` |
| 输出缓冲不足 | `STATUS_BUFFER_TOO_SMALL` + `*pcbResult` 需求值 |
| 内存不足 | `STATUS_NO_MEMORY` |
| 密钥不可导出 | `STATUS_NOT_SUPPORTED` |
| CryptoAPI 其它失败 | 复用 `BCryptAlgorithm::CryptoErrorToNTStatus` |

- 不写日志、不输出密钥材料；`_freea` 前调用 `SecureZeroMemory` 清理私钥相关缓冲。
- 成功路径不得修改 `GetLastError`（`CryptExportKey` 成功时不影响；失败时由 `NTSTATUS` 表达）。

## 9. 配置项设计

无新增配置项。`PAD_NONE` 行为随 `YY_Thunks_Target < __WindowsNT6` 自动生效；`YY_Thunks_Target >= __WindowsNT6` 时直接转发系统 `bcrypt.dll`。

## 10. 性能目标与关键路径

| 场景 | 目标 | 说明 |
| --- | --- | --- |
| 公钥 `PAD_NONE`（e = 65537，2048-bit） | < 20 ms | 17 次平方 + 2 次乘 |
| 私钥 `PAD_NONE`（d 满长，2048-bit） | < 100 ms（XP 单核） | 2048 次阶梯迭代 × 2 次 `MontMul` |
| 1024-bit 公钥 | < 5 ms | 既有单测密钥长度 |

关键路径：`CryptExportKey`（微秒级）→ 字节序转换 → Montgomery 阶梯 → 输出。热点是 `MontMul` 的双重循环（`L²` 次乘加）。

> 已知限制：私钥 `PAD_NONE` 的耗时与模长三次方相关，16384-bit 私钥运算在旧 CPU 上会达到分钟级，不具备实用价值；该规模仅保证“可正确完成”，需在 `ThunksList.md` 中声明。本需求的 `t_str` 还原只使用公钥运算，不受影响。

## 11. 安全性与可靠性设计

- **常数时间**：阶梯 + 掩码交换，指数位不参与分支与内存寻址；模数、底数长度固定。
- **残留风险**：`MontMul` 内部乘法仍可能因 CPU 乘法器数据相关延迟产生微小差异；`CryptExportKey` 与内存分配时间与密钥无关。建议高安全场景使用原生 CNG（写入 `ThunksList.md`）。
- **内存安全**：所有长度先做上界校验；`_malloca` 失败返回 `STATUS_NO_MEMORY`；私钥缓冲使用 `SecureZeroMemory`。
- **整数安全**：`cbModulus * 4` 等乘法在 `ULONG` 范围内（最大 2048 字节 × 4 = 8 KB）；乘加使用 64 位中间量，无溢出。
- **句柄安全**：不对 `HCRYPTKEY` 做 `CloseHandle` 等误用；仅调用 `CryptExportKey`。
- **不引入静态导入**：全部走 `advapi32` 已有的 CryptoAPI，不新增导入。

## 12. 兼容性策略

| 维度 | 策略 |
| --- | --- |
| 操作系统 | Windows XP / Server 2003 起（`YY_Thunks_Target < __WindowsNT6`）；Vista+ 直接转发原生 API |
| 编译器 | VC6 ~ VC2026；不使用 `constexpr` 以外的 C++11 设施（既有代码已使用 `constexpr` / `nullptr` / `override`） |
| 架构 | x86 / x64 / ARM64；32 位 limb 实现无架构分支 |
| ABI | `BCryptKeyPair` 布局不变，不新增成员 |
| 行为 | 与 CNG 逐项对齐（§3.2）；已知差异仅"公钥 `BCryptDecrypt(PAD_NONE)` 返回 `STATUS_INVALID_PARAMETER`"与原生一致 |

## 13. 命名规范与目录结构约定

- 新增内部类型/函数使用帕斯卡命名（`RsaModPow`、`ExportRsaPublicKeyMaterial`）。
- 局部变量使用 `_` + 匈牙利 Y 前缀（`_cbModulus`、`_pModulus`）。
- 新增代码统一放在 `bcrypt.hpp` 现有 `#if defined(YY_Thunks_Implemented) && YY_Thunks_Target < __WindowsNT6` 块内，紧跟 `MoveAndReverse` 等既有工具函数之后。
- 函数契约注释使用 XML 风格（`<summary>` / `<param>` / `<returns>` / `<remarks>`），并补 SAL 标注。
- 魔数常量（如 `kRsaMontgomeryInvIterations`）必须在紧邻上一行写明来源与推导。
- 单元测试文件：沿用 `src/YY-Thunks.UnitTest/bcrypt.UnitTest.cpp`；测试类按 API 拆分，`PAD_NONE` 用例直接并入被测 API 所属的既有测试类（`BCryptEncrypt` / `BCryptDecrypt` / `BCryptImportKeyPair` / `CryptImportPublicKeyInfoEx2`），不为 `PAD_NONE` 单开测试类。

## 14. 未决策点与验证计划

| 编号 | 未决策点 | 验证方式 |
| --- | --- | --- |
| V-1 | Montgomery 实现正确性 | 固定 1024 位密钥 + 固定明文的离线预期密文（TC-005）、固定密文的预期明文（TC-032）、512/1024/2048/4096 位往返、对接文档向量（TC-015）；不依赖运行时原生对拍 |
| V-2 | 错误矩阵一致性 | 按 §3.2.1 / §3.2.2 / §3.2.4 与 PRD §2.2 实测矩阵逐项断言 `NTSTATUS` 与 `*pcbResult` |
| V-3 | 端到端 `t_str` 还原 | 使用对接文档 §7 的公钥与示例响应信封，断言解密后 JSON 与文档一致 |
| V-4 | 性能 | 2048-bit 公钥 100 次、私钥 20 次取平均（TC-016 / TC-017），断言低于 §10 目标的宽松上限（Release 200 ms / 1000 ms，Debug 500 ms / 3000 ms） |
| V-5 | 回归 | 既有 `bcrypt.UnitTest.cpp` 全量通过 |
| V-6 | CRT 优化（可选） | 若私钥路径性能不达标，再评估 CRT（需要额外的 p/q 校验与错误分支），不纳入本期 |
| V-7 | 16384-bit | 仅在 Specs 声明支持；单测覆盖到 4096-bit，避免测试超时 |

## 16. 版本历史

| 版本 | 日期 | 变更摘要 |
| --- | --- | --- |
| v1.1 | 2026-12-18 | 补充 Montgomery 算法细节、错误矩阵与验证计划 |
| v1.2 | 2026-12-21 | 依据原生 CNG 实测重写 §3.2.1 / §3.2.2 错误矩阵：Encrypt 在任何校验前写入模长、输出缓冲区不足判定优先于输入校验、`cbInput > 模长` 截断、Decrypt 先写 0 且输出缓冲区不足返回 `STATUS_INVALID_PARAMETER`；新增 §3.2.4 `_fFlags` 分流矩阵（`0` 等价 `PAD_NONE`、未定义位先写 0 再报错、OAEP 如实报告不支持）；新增 §3.2.5 密钥对位长要求，明确 `BCryptImportKeyPair` 必须用 `KP_KEYLEN` 补齐 `uBitLength` |
| v1.3 | 2026-12-21 | 按实现审查结论补充：§3.2.4 增加 `PKCS1 | OAEP`（`0x6`）冲突分流，§3.2.5 明确 `TryGetRsaKeyBitLength` 覆盖 `BCryptImportKeyPair` 与 `CryptImportPublicKeyInfoEx2` 两条路径及失败语义 |
| v1.4 | 2026-12-21 | 按用户反馈调整单元测试组织：§2 与 §13 取消为 `PAD_NONE` 单独建测试类，用例并入被测 API 既有测试类；§14 V-1 由「原生 CNG 逐字节对拍」改为「固定密钥 + 离线计算预期值（KAT）+ 文档向量」；§15 守卫写法改为构造函数内 `Guard |=` 与 `TEST_METHOD_INITIALIZE` 中断言复核；§14 V-2 / V-4 校正文档引用与性能次数 |

## 15. 单元测试框架

项目已使用 **MSTest Native Unit Test**（`src/YY-Thunks.UnitTest`），本需求沿用该框架，不新建测试工程。新增用例必须使用 `AwaysNullGuard` 强制走 fallback：在所属 `TEST_CLASS` 构造函数内 `Guard |= YY::Thunks::aways_null_try_get_BCryptEncrypt`（及用例涉及的其它 thunk），并由该类的 `TEST_METHOD_INITIALIZE(GuardCheck)` 对每条 `Guard |=` 逐条 `Assert::IsTrue` 复核，防止在没有原生实现的机器上误测原生 API。
