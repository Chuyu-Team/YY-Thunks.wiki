# BCrypt RSA `BCRYPT_PAD_NONE` Fallback 实施计划

| 元数据 | 内容 |
| --- | --- |
| 文档编号 | PLAN-BCRYPT-PAD-NONE |
| 版本 | v1.1 |
| 状态 | 评审中 |
| 负责人 | YY-Thunks 维护者 |
| 来源 | `specs/SPEC.md` v1.4、`testing/TESTPLAN.md` v1.4 |
| 最后更新时间 | 2026-12-21 13:59:56 +08:00 |

## 1. 目标

在 `src/Thunks/bcrypt.hpp` 内实现 RSA `BCRYPT_PAD_NONE` 的裸模幂语义，使 `BCryptEncrypt` / `BCryptDecrypt` 在旧系统上与原生 CNG 逐字节、逐返回值一致；不回归 `BCRYPT_PAD_PKCS1`。

## 2. 任务列表

| 任务编号 | 任务名称 | 目标 | 输入 | 输出 | 依赖 | 优先级 | 复杂度 | 验收标准 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | 实现 `RsaModPow` 大数模幂内核 | 提供定长大端字节的 `base^exp mod modulus` | Specs §5.3~§5.5 | `bcrypt.hpp` 内 `RsaModPow` + 大数辅助（limb 转换、`MontMul`、`cswap`、`n0inv` 计算） | - | P0 | L | 512/1024/2048/4096 位往返一致，固定密钥输出等于预期密文/明文；TC-004/005/019/021/032 通过 |
| T2 | 实现密钥材料导出辅助 | 通过 `CryptExportKey` 取 `n`、`e`、`d` 并转大端 | Specs §3.1.1、§3.1.2 | `ExportRsaPublicKeyMaterial` / `ExportRsaPrivateKeyMaterial` | T1 | P0 | M | 公钥/私钥句柄均能导出；不可导出返回 `STATUS_NOT_SUPPORTED` |
| T3 | 改造 `BCryptKeyPair::Encrypt` 的 `PAD_NONE` 分支 | 按 Specs §3.2.1 错误矩阵实现 | Specs §3.2.1、§5.1 | `BCryptKeyPair::Encrypt` 新分支 | T1、T2 | P0 | M | TC-001~TC-003、TC-006、TC-007、TC-011~TC-013 通过 |
| T4 | 改造 `BCryptKeyPair::Decrypt` 的 `PAD_NONE` 分支 | 按 Specs §3.2.2 错误矩阵实现，仅私钥可用 | Specs §3.2.2、§5.2 | `BCryptKeyPair::Decrypt` 新分支 | T1、T2 | P0 | M | TC-008~TC-010 通过（TC-018 已废弃） |
| T5 | 补齐单元测试 | 把 TESTPLAN TC-001~TC-032 落为 `TEST_METHOD`（并入被测 API 既有 `TEST_CLASS`） | TESTPLAN §5 | `src/YY-Thunks.UnitTest/bcrypt.UnitTest.cpp` 新增 `TEST_METHOD` 与辅助函数 | T3、T4 | P0 | L | 全部用例通过；`TEST_METHOD_INITIALIZE` 守卫断言生效 |
| T6 | 端到端文档向量验证 | 用对接文档 §7 公钥与示例信封还原 `Response` | 对接文档 §7 | TC-015 用例 | T3、T4 | P0 | M | 还原 JSON 与文档逐字段一致 |
| T7 | 构建与静态分析闭环 | x86/x64 Debug/Release 构建 + 代码分析 | 全部代码 | 构建/测试/分析证据 | T1~T6 | P0 | M | 全部配置通过；无高置信度告警 |
| T8 | 性能验证 | 2048 位公钥/私钥运算耗时 | T7 产物 | 性能日志 | T5 | P1 | S | 满足 TESTPLAN 宽松阈值 |
| T9 | 文档收口 | 校对 `ThunksList.md`、更新 `ARCHITECTURE.md` / `CONTRIBUTING.md`（如有新沉淀） | 实现结果 | 文档 | T7 | P1 | S | 条目与实现一致 |

> 任务归属：T1~T6 归属步骤 14（实现）；T7、T8 归属步骤 15（构建与验证闭环）；T9 归属步骤 18/19（项目级文档收口）。

## 3. 实现要点

### 3.1 T1 `RsaModPow` 大数模幂内核

#### 3.1.1 类型与内存

```cpp
typedef ULONG RsaLimb;   // 小端序 limb 数组，limb[0] 为最低 32 位

// 全部中间量在调用内用 _malloca 一次性分配，退出前 SecureZeroMemory + _freea
struct RsaModPowScratch
{
    RsaLimb* pLimbs;      // 连续分配：n、t(L+2)、r0、r1、base、one、R2 ...
    ULONG    cLimbs;
};
```

- `cLimbs = _cbModulus / 4`；`_cbModulus % 4 != 0 || _cbModulus == 0` → `STATUS_INVALID_PARAMETER`。
- 参数内存布局：`n(L) | t(L+2) | r0(L) | r1(L) | base(L) | one(L) | R2(L)`，总 `7L + 2` limbs；16384 位时 `L = 512`，共 3598 limbs ≈ 14 KB，`_malloca` 自动转堆分配。
- 分配失败返回 `STATUS_NO_MEMORY`；所有出口统一 `SecureZeroMemory` + `_freea`。

#### 3.1.2 关键算法

1. **`ComputeMontgomeryInv(n)`**：`x = 1; for i in 0..4: x *= 2 - n[0] * x; return (ULONG)(0 - x);`（牛顿迭代，5 轮收敛到 32 位；常量注释见 Specs §4.2）。
2. **`DoublingMod`**：`R2 = 1`，循环 `64 * cLimbs` 次执行 `R2 = (R2 * 2) mod n`（用 `AddMod`，`AddMod` 内部按 `a + a` 处理进位，不需要 64 位乘法）。
3. **`MontMul(a, b, n, n0inv, t)`**：CIOS，临时缓冲 `t` 长度 `L + 2`；返回后 `t < n`。
4. **阶梯**：`r0 = one; r1 = base;` 对 `cbExponent * 8` 位从高到低：`cswap(r0, r1, bit); r1 = MontMul(r0, r1); r0 = MontMul(r0, r0); cswap(r0, r1, bit);`。最后 `MontMul(r0, one)` 退出 Montgomery 域。
5. **`cswap`**：`mask = (ULONG)(0 - bit)`；`t = (a[i] ^ b[i]) & mask; a[i] ^= t; b[i] ^= t;`。

#### 3.1.3 边界条件

- `_cbExponent == 0` → 结果为 `1`（定长大端，仅最低字节为 1）。
- 指数前导零：不跳过，按 `cbExponent * 8` 位遍历（保持常数时间形状）。
- 底数为 0 / 1：正常路径即可覆盖（0 的 MontMul 恒为 0）。
- `_pBase` 与 `_pOutput` 重叠：先把底数复制到内部 `base` 缓冲，输出最后写入。

### 3.2 T2 密钥材料导出

```cpp
static NTSTATUS __fastcall ExportRsaPublicKeyMaterial(
    _In_ HCRYPTKEY _hKey,
    _Out_writes_bytes_(_cbBuffer) BYTE* _pBuffer,
    _In_ ULONG _cbBuffer,
    _Out_ RsaKeyMaterial* _pMaterial,
    _Out_ ULONG* _pcbUsed) noexcept;

static NTSTATUS __fastcall ExportRsaPrivateKeyMaterial(...);   // 同上
```

- 公钥：`CryptExportKey(_hKey, NULL, PUBLICKEYBLOB, 0, _pBuffer, &_cbResult)`；缓冲区不足先返回 `STATUS_BUFFER_TOO_SMALL` 并回填需求值。
- 私钥：`CryptExportKey(_hKey, NULL, PRIVATEKEYBLOB, 0, ...)`；`PRIVATEKEYBLOB` 布局为 `PUBLICKEYSTRUC + RSAPUBKEY + modulus(LE) + prime1 + prime2 + exp1 + exp2 + coefficient + privateExponent(LE)`。
- 大端转换：`MoveAndReverse`（既有工具）或直接倒序写 limb；**禁止**复用 `_PRIVATEKEYBLOB::To`（它会原地改写 blob，且不返回 `d` 的独立视图）。
- 公钥句柄导出私钥失败（`NTE_NO_KEY` / `NTE_BAD_KEY_STATE`）→ `STATUS_INVALID_PARAMETER`（对齐 CNG 公钥解密语义）。
- 死代码/未使用变量需静态分析清零。

### 3.3 T3 / T4 `BCryptKeyPair::Encrypt/Decrypt` 改造

改造后的骨架（伪代码）：

```cpp
NTSTATUS WINAPI Encrypt(..., ULONG _fFlags) override
{
    if (_pcbResult == nullptr) return STATUS_INVALID_PARAMETER;
    // 按 Specs §3.2.4 分流（顺序与实测一致）
    if ((_fFlags & ~kRsaKnownPadFlags) != 0) { *_pcbResult = 0; return STATUS_INVALID_PARAMETER; }
    if ((_fFlags & (BCRYPT_PAD_PKCS1 | BCRYPT_PAD_OAEP)) == (BCRYPT_PAD_PKCS1 | BCRYPT_PAD_OAEP))
    {
        *_pcbResult = uBitLength / 8; return STATUS_INVALID_PARAMETER;
    }
    if (_fFlags == 0 || (_fFlags & BCRYPT_PAD_NONE) != 0)
    {
        return EncryptPadNone(_pInput, _cbInput, _pOutput, _cbOutput, _pcbResult);
    }
    if ((_fFlags & BCRYPT_PAD_OAEP) != 0)
    {
        *_pcbResult = uBitLength / 8; return STATUS_NOT_SUPPORTED;
    }
    // 既有 CryptoAPI（PAD_PKCS1）路径保持不变
    ...
}
```

- `EncryptPadNone` / `DecryptPadNone` 为 `BCryptKeyPair` 私有成员，直接复用 `hKey` 与 `uBitLength`。
- 删除原 `_pOutput == nullptr && NTE_BAD_LEN` 特判（`PAD_NONE` 已不再走 CryptoAPI）。
- 校验顺序严格按 Specs §3.2.1 / §3.2.2 / §3.2.4（含 `_fFlags` 分流）。
- `_pIV` / `_cbIV` / `_pPaddingInfo` 在 `PAD_NONE` 下忽略。
- 成功路径不修改 `GetLastError`。

### 3.4 T5 单元测试

- **不新建 PAD_NONE 专用测试类**：加密用例并入 `TEST_CLASS(BCryptEncrypt)`，解密用例并入 `TEST_CLASS(BCryptDecrypt)`，位长探测用例并入 `TEST_CLASS(BCryptImportKeyPair)` / `TEST_CLASS(CryptImportPublicKeyInfoEx2)`；守卫在各自构造函数内 `Guard |= YY::Thunks::aways_null_try_get_<ApiName>` 设置。
- 密码学输出用**固定预期值（KAT）**验证：内置固定 1024 位密钥 `BCRYPT_RSAFULLPRIVATE_BLOB`（`PadNoneTestKey::InitFixed()`），加密断言输出等于离线算出的期望密文（TC-005），解密断言输出等于固定明文 `00 01 02 … 7F`（TC-032）；**不**调用 `LoadLibraryW`/`GetProcAddress` 与原生 `bcrypt.dll` 对拍。
- 固定输入与期望值均以十六进制字符串常量内嵌（`kPadNoneFixedKeyBlobHex` / `kPadNoneFixedCipherHex`），不依赖外部文件或随机源。
- 断言宏统一使用 MSTest；`ULONG`/`NTSTATUS` 比较显式转型。
- TC-015 使用文档 §7 的 PEM 公钥（`CryptDecodeObjectEx` 解析 PKIX → 由 `CryptImportPublicKeyInfoEx2` 导入），再对 `t_str`/`data` 做 base64 解码与还原。

### 3.5 T7 / T8 构建与性能

- 构建入口：`src/YY_Thunks.sln`（x86/x64 Debug/Release），由 `sdd-build` 技能执行。
- 静态分析：MSBuild `/analyze`，重点检查 C6xxx 安全类告警。
- 性能用例只输出日志 + 宽松上限断言（见 SPEC §14 V-4 与 TESTPLAN TC-016 / TC-017）。

## 4. 依赖关系

```mermaid
graph LR
    T1[T1 RsaModPow] --> T2[T2 密钥导出]
    T1 --> T3[T3 Encrypt PAD_NONE]
    T2 --> T3
    T1 --> T4[T4 Decrypt PAD_NONE]
    T2 --> T4
    T3 --> T5[T5 单元测试]
    T4 --> T5
    T3 --> T6[T6 文档向量]
    T4 --> T6
    T5 --> T7[T7 构建/静态分析]
    T6 --> T7
    T5 --> T8[T8 性能]
    T7 --> T9[T9 文档收口]
```

## 5. 风险任务

| 任务 | 风险 | 缓解 |
| --- | --- | --- |
| T1 | Montgomery 实现错误（最高风险） | 先实现并跑通 512/1024 位预期值验证与往返，再扩到 2048/4096 |
| T3/T4 | 校验顺序与 CNG 不一致 | 按 Specs §3.2 表格逐项实现，用例逐项断言 `*pcbResult` |
| T5 | 预期值常量录错或被误改 | 期望值由 .NET `BigInteger.ModPow` 离线独立算出并反向验证（`ModPow(c, d, n) == m`）；密钥与密文以字面量常量固化并附来源注释 |
| T6 | 文档向量依赖固定公钥 | 公钥直接内嵌为字符串常量，不依赖外部文件 |

## 6. 里程碑建议

| 里程碑 | 内容 | 完成标志 |
| --- | --- | --- |
| M1 | T1 + T2 完成 | 512/1024/2048/4096 位公钥模幂与预期值一致 |
| M2 | T3 + T4 完成 | 错误矩阵用例全绿 |
| M3 | T5 + T6 完成 | TESTPLAN 全部用例通过 |
| M4 | T7 + T8 + T9 完成 | 构建/分析/性能证据齐全，文档收口 |

## 7. 完成定义（DoD）

- 代码：T1~T4 实现完成，SAL 与 XML 契约注释齐全，魔数 why 注释到位。
- 测试：TC-001~TC-032 全部通过（TC-018 废弃），既有 `bcrypt.UnitTest.cpp` 无回归。
- 构建：`src/YY_Thunks.sln` x86/x64 Debug/Release 全部通过。
- 静态分析：无高置信度告警。
- 文档：`ThunksList.md` 与 feature 文档同步。
