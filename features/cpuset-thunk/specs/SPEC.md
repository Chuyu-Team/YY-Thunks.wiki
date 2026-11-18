# CpuSet 系列 API Thunk 技术规格说明（Specs）

| 字段 | 内容 |
| --- | --- |
| 文档编号 | SPEC-CPUSET-THUNK |
| 版本 | v1.15 |
| 状态 | 评审中 |
| 负责人 | YY-Thunks 维护者 |
| 评审人 | 待指定 |
| 来源 | [PRD](../prd/PRD.md) v1.0 |
| 最后更新时间 | 2026-11-18 15:32:11 |
| 关联链接 | `docs/features/cpuset-thunk/SDD-status.md` |

---

## 1. 总体设计概览

### 1.1 目标

在 Windows XP ~ 8.1 上为 5 个 CpuSet API 提供 fallback。核心模型：

- `SetProcessDefaultCpuSets` **只记录状态**（写入 `YY_ThunksSharedData`），不改变任何现有线程，也不改变进程亲和性；
- 新建线程由 **TLS 回调（`DLL_THREAD_ATTACH`）延迟应用**该状态；
- `SetThreadSelectedCpuSets` **直接映射到 `SetThreadGroupAffinity`**。

该模型与原生语义同构：原生同样「只影响此后新建的线程，且线程自有选择优先于进程默认」。

### 1.2 设计原则

| 原则 | 说明 |
| --- | --- |
| 严格对齐两阶段查询 | 原生实测语义优先于「看起来更友好」的实现 |
| 不篡改进程亲和性 | CpuSet 优先级低于进程 Affinity（微软文档），越界时宁可失败也不放宽进程掩码 |
| 保守失败 | 无法等价表达时返回明确错误码，不做静默截断 |
| 安全优先 | 不复刻原生的空指针崩溃行为 |
| 零堆分配 | thunk 层禁用 STL 容器，全部使用栈上固定数组 |
| 守卫包含关系 | 不引入跨守卫区间的静态导入 |
| 状态单点存放 | 进程级状态只存 `YY_ThunksSharedData` 一份，多模块天然共享，不做模块本地副本 |

### 1.3 非目标

- 不实现真正的 CpuSet 调度（不涉及内核 CpuSet 分配、驻留、实时类别）。
- 不改动既有 thunk。
- 不追求「线程自有选择 vs 继承进程默认」的可区分性（见 §12.2 第 6 条）。

---

## 2. 模块划分与职责

| 模块 | 位置 | 职责 |
| --- | --- | --- |
| CpuSet 辅助设施 | `processthreads.hpp` 的 `Fallback` 命名空间 | Id ↔ 组/掩码映射、有效性判定 |
| 5 个 thunk | `processthreads.hpp` 各守卫段 | 对外 API 实现 |
| 进程默认状态 | `YY_Thunks.h` 的 `YY_ThunksSharedData` | 进程级状态唯一事实源 |
| TLS 回调 | `processthreads.hpp` 的 `Fallback` + `.CRT$XLY` | 新线程延迟应用进程默认 |
| 跨进程映射访问 | `processthreads.hpp` 的 `Fallback` | 按 PID 打开目标进程的共享映射 |
| 单元测试 | `YY-Thunks.UnitTest/api-ms-win-core-processthreads.UnitTest.cpp` | fallback 行为验证 |
| 文档 | `ThunksList.md` | 对外能力清单 |

### 2.1 辅助设施清单（v1.12）

| 名称 | 类型 | 职责 |
| --- | --- | --- |
| `kCpuSetIdBitCount` | 常量 `ULONG` | `sizeof(KAFFINITY) * 8`，单组掩码位宽（x86 = 32，x64 = 64）。Id 编码同样是 `组号 × 位宽 + 组内位序` |
| `kMaxProcessorGroupCount` | 常量 `WORD` | `64`，Windows 处理器组数内核上限；同时是 `g_ProcessorCountCache` 与 `_uGroupCoreIndex` 的容量 |
| `g_ProcessorCountCache` | `ValidCpuSetMask` 内函数级静态 `volatile DWORD[64]` | 按组号缓存处理器数量（`0` = 未查询、`UINT32_MAX` = 查询失败）。由 `ValidCpuSetMask` 独占访问 |
| `TryGroupMaskFromCpuSetIds` | 函数 | Id 列表 → `YY_ThunksCpuSetRecord`（`Group` + `Mask`）；校验全部 Id，跨组时只取第一组。**自身不做记忆化**，重复组号由 `ValidCpuSetMask` 的缓存兜住 |
| `ValidCpuSetMask` | 函数 | `ValidCpuSetMask(_In_ WORD _uGroup)`：指定组内实际存在的处理器位掩码，内部按组号缓存 `GetActiveProcessorCount` 结果（本库已有该 API 的 thunk，XP/Vista 自动退化）。**该 API 成功时会把 LastError 置为 122**，由调用方 thunk 在入口保存、成功出口还原 |
| `CpuSetIdsFromGroupMask` | 函数 | 单个（组号 + 掩码）→ Id 列表 |
| `LoadCpuSetRecord` | 函数 | 原子读取 `YY_ThunksCpuSetRecord` 快照（x86 CAS64 / x64 CAS128，空操作 CAS） |
| `StoreCpuSetRecord` | 函数 | 原子写入 `YY_ThunksCpuSetRecord`（x86 CAS64 / x64 CAS128） |
| `OpenSharedDataForProcess` | 函数 | `(_In_ HANDLE _hProcess)`：按**目标进程** PID + 架构后缀打开 `YY_ThunksSharedData` 映射。架构后缀按「本进程位宽对应的架构族」依次尝试 |
| `GetCpuSetDefault` | 函数 | `(_In_ HANDLE _hProcess, _Out_ record*)`：读取目标进程的进程默认记录；同进程走本地指针，跨进程内部开/关映射 |
| `SetCpuSetDefault` | 函数 | `(_In_ HANDLE _hProcess, _In_ const record&)`：写入目标进程的进程默认记录 |
| `CpuSetThreadAttachCallback` | 函数 | `DLL_THREAD_ATTACH` 时应用进程默认 |
| `s_lAttachThreadId` | 模块级静态 `LONG` | `DLL_PROCESS_ATTACH` 的线程 ID，用于识别 CRT 内部补发的伪 `THREAD_ATTACH` |

> **v1.12 统一约定**：跨进程相关的辅助函数**一律直接接收进程句柄**，不接收 PID。
> `GetProcessDefaultCpuSets` / `SetProcessDefaultCpuSets` 本身就有 `_hProcess`，
> 再用 `GetProcessId` → `OpenProcess` 反推是多余的一次系统调用（还可能因权限失败）。
> 只有 `GetThreadSelectedCpuSets` 需要 `GetProcessIdOfThread` → `OpenProcess`，
> 因为它拿到的是线程句柄。

### 2.2 命名调整（对齐 `C++编码风格约定.md`）

| PR 现状 | 调整后 | 理由 |
| --- | --- | --- |
| `namespace { ... }` | `static` 函数/常量 | 项目约定用 `static` 而非匿名 namespace |
| `__uCpuSetIdBitCount` | `kCpuSetIdBitCount` | `k` 前缀表示常量 |
| `__CPU_SET_PROCESSOR` | `CpuSetProcessor` | 去掉 `__`，`__` 保留给保留标识符 |
| `__PFN_GetThreadGroupAffinity` | 删除 | 改为直接 `::GetThreadGroupAffinity` |
| `__TryGetKernel32Proc` | 删除 | 直接 `::` 调用同项目 thunk 即可 |
| `__EnumCpuSetProcessorsEx` | 删除 | 逻辑已内联到 `GetSystemCpuSetInformation` |
| `__EnumCpuSetProcessors` | 删除 | 同上 |
| `TryGetProcessAffinityMaskById` | 删除（v1.8） | 不再需要判断进程亲和性超集 |

---

## 3. API 设计

### 3.1 进程默认状态的数据结构（v1.12）

进程默认 CpuSet 是**进程级状态**，存放在按 PID 命名共享的 `YY_ThunksSharedData` 映射中
（[YY_Thunks.cpp](../../../../src/Thunks/YY_Thunks.cpp) 的 `GetYY_ThunksSharedData`），
因此同一进程内的多个 DLL / 静态库实例**看到同一份数据**。

**为什么只记录一组，不用数组**

`SetThreadGroupAffinity` 一次只能设置一个 `GROUP_AFFINITY`（一个组号 + 一个组内掩码），
而线程在任意时刻只属于一个处理器组。进程默认最终要靠 `SetThreadGroupAffinity` 落到线程上，
因此记录多组时，新线程只会落在它当前所属的那一组，**其它组的选择永远不会生效**。

**跨组集合的处理：取第一组，不报错**

| 输入 | 行为 |
| --- | --- |
| 所有 Id 同组 | 正常写入该组掩码 |
| Id 分属多个组 | **以输入中第一个 Id 所属的组为准**；其它组的 Id 直接丢弃，不报错 |
| 存在不属于本机处理器的 Id（无论哪个组） | `FALSE + ERROR_CPU_SET_INVALID (813)` |

> **校验范围**：有效性校验覆盖**全部输入 Id**，包括之后会被丢弃的其它组 Id。
> 只要有一个 Id 无效就报 `813`；全部合法时只取第一组建掩码。这样既保住了对非法输入的拒绝，
> 又不会因为「集合跨越多个组」而拒绝一个其余部分完全合法的请求。

**记录布局：Mask 在前、Group 在后，靠自然对齐整体原子读写（v1.12 定稿）**

```cpp
union YY_ThunksCpuSetRecord
{
    struct
    {
        KAFFINITY Mask;    // 必须在最前
        WORD      Group;
    };

    ULONG_PTR Raw[2];      // 原子访问视图，恒为 2 个指针
};
```

| 平台 | `Mask` 偏移 | `Group` 偏移 | 大小 | 对齐 | 原子操作 |
| --- | --- | --- | --- | --- | --- |
| x86 | 0（4 字节） | 4（2 字节） | 8 | 4 | `InterlockedCompareExchange64` |
| x64 | 0（8 字节） | 8（2 字节） | 16 | 8 | `InterlockedCompareExchange128`（cmpxchg16b） |

> **字段顺序是关键**：若写成 `{ WORD Group; KAFFINITY Mask; }`，x86 上 `Mask` 会因 4 字节
> 对齐落到偏移 4，与 `Group` 分居两个 32 位单元，单次 64 位 CAS 无法原子覆盖两者。
> `Mask` 在前则 `Group` 天然落在 `Mask` 之后，一次 CAS 即可整体替换。
>
> **因此不需要任何位打包 / 解包函数**：`Mask` / `Group` 直接读写即可。
> v1.8 曾引入 `PackCpuSetDefault` / `UnpackCpuSetDefault` 做手工位打包，v1.11 已全部删除 ——
> 那不是复杂度换正确性，而是字段顺序选错后的无谓补救。

**不使用 `__declspec(align(16))`，改用对齐断言**

`InterlockedCompareExchange128` 在 x64 上要求 16 字节目标对齐。实测当前
`offsetof(YY_ThunksSharedData, CpuSetDefaultRecord)` 为 x86 `0x238`（mod 8 = 0）、
x64 `0x460`（mod 16 = 0）。但 x64 的这个 16 对齐是前面字段累加出来的**巧合**，
任何人往前插字段都会破坏它，导致 `cmpxchg16b` 直接 `#GP` 崩溃。

改用断言把「巧合」变成「硬约束」：

```cpp
// InterlockedCompareExchange128 在 x64 上要求 16 字节对齐。
// 结构体只在末尾追加字段，因此该偏移一旦成立即长期稳定；
// 若有人在前置字段里插入内容破坏对齐，立即编译失败。
static_assert(
    offsetof(YY_ThunksSharedData, CpuSetDefaultRecord) % (2 * sizeof(void*)) == 0,
    "CpuSetDefaultRecord 必须 2 指针对齐（x64=16 字节 / x86=8 字节）");
```

`2 * sizeof(void*)` 一条断言同时覆盖 x64（16）与 x86（8），且**不引入任何结构体布局变化**。

**存储位置：`YY_ThunksSharedData` 的成员，不使用固定绝对偏移（v1.12 修订）**

```cpp
struct YY_ThunksSharedData
{
    // ...既有字段...
    volatile YY_ThunksCpuSetRecord CpuSetDefaultRecord;
};
```

v1.11 曾把记录改到共享映射的固定绝对偏移 `0x1000`，理由是「跨 CPU 体系寻址」。
**该理由在 v1.12 已不成立** —— 跨架构访问改为拒绝（见下），因此同架构跨进程时
`&_pData->CpuSetDefaultRecord` 两边天然算出同一地址（项目 ABI 稳定），不需要任何偏移常量。

v1.12 因此**删除 `YY_THUNKS_CPUSET_DEFAULT_OFFSET`**，记录恢复为结构体成员。

**跨 CPU 体系（WOW64）：读写都拒绝，用「映射名即可达性」表达**

| 场景 | 处理 |
| --- | --- |
| 同进程 | 用本模块映射，记录按本进程位数解释 |
| 同位数跨进程（x86→x86 或 x64→x64） | 打开对方映射，记录按对方位数解释（与自身相同） |
| **跨位数跨进程**（x86↔x64） | **`ERROR_CALL_NOT_IMPLEMENTED(120)`**，**读与写均拒绝** |

跨位数不支持的硬理由：

- 32 位进程的 `KAFFINITY` 只有 32 位，无法表示 64 位进程的 64 位掩码；
- 记录宽度不同（8 vs 16 字节），原子操作宽度也不同，语义无法对齐。

**实现方式（v1.12 用户方案）：不做 `IsWow64Process` 探测，改为「按本进程位宽对应的架构族依次尝试映射名」**

```cpp
#if defined(_AMD64_) || defined(_ARM64_)
    static const LPCWSTR s_szArchs[] = { L"_amd64", L"_arm64" };
#elif defined(_X86_) || defined(_ARM_)
    static const LPCWSTR s_szArchs[] = { L"_x86", L"_arm" };
#else
#error "未知CPU架构"
#endif
```

映射名由 `GetYY_ThunksSharedData` 生成，格式为
`YY_ThunksSharedData_<GUID>_<PID>_<arch>`。

**为什么这等价于「跨位数拒绝」**：64 位进程只会尝试 `_amd64` / `_arm64`，因此
它**永远打不开**一个 32 位进程的 `_x86` / `_arm` 映射；反之亦然。两个都无法打开时统一
返回 `ERROR_CALL_NOT_IMPLEMENTED`。这样做的收益：

- 删除 `IsSameProcessMachine` 整个函数与全部 `IsWow64Process` 探测；
- 删除「打开映射前先 OpenProcess 探测位数」这一次多余的系统调用；
- 语义由「代码判断」变成「映射是否存在」，与共享映射的实际布局天然一致。

代价：**64 位 x64 进程可以打开 ARM64 进程的映射**（两者都是 64 位、布局一致），
比 v1.11 的严格位数检查略宽松，但语义上仍然正确。

> **`_uProcessId` 必须取自目标进程**（`::GetProcessId(_hProcess)`），不是
> `GetCurrentProcessId()`。后者会让「写目标进程」变成「写自己」—— 已由
> 单元测试 `跨进程Set不得污染本进程记录` 守住。

**跨进程访问：收敛为 `GetCpuSetDefault` / `SetCpuSetDefault` 两个函数**

v1.11 采用「打开映射 → 返回记录指针 → 调用方使用」的三段式，导致
`TryGetTargetCpuSetRecord` 里 `MapViewOfFile` 后**从不 `UnmapViewOfFile`**，
每次跨进程调用泄漏 8KB 地址空间。

v1.12 改为两个自包含函数（用户指定命名），**直接接收进程句柄**：

```cpp
// 读取目标进程的进程默认记录。同进程走本地指针；跨进程内部打开并关闭映射。
static bool __fastcall GetCpuSetDefault(
    _In_ HANDLE _hProcess,
    _Out_ YY_ThunksCpuSetRecord* _pRecord);

// 写入目标进程的进程默认记录。同进程走本地指针；跨进程内部打开并关闭映射。
static bool __fastcall SetCpuSetDefault(
    _In_ HANDLE _hProcess,
    _In_ const YY_ThunksCpuSetRecord& _Record);
```

映射生命周期严格限制在函数内部，`MapViewOfFile` / `UnmapViewOfFile` 成对出现，
调用方**结构上不可能**遗漏释放。

同进程判定保留两条快速路径：`_hProcess == NtGetCurrentProcess()`（伪句柄）与
`GetProcessId(_hProcess) == GetCurrentProcessId()`（复制的句柄）。

**为什么传句柄而不是 PID**（用户裁决）：`GetProcessDefaultCpuSets` / `SetProcessDefaultCpuSets`
本身就有 `_hProcess`，先 `GetProcessId` 再 `OpenProcess` 反推是多余的一次系统调用，
还会因权限不足而失败。`OpenSharedDataForProcess` 同样改为接收句柄。

**`OpenSharedDataForProcess` 按「本进程位宽对应的架构族」依次尝试映射名**

不需要 `IsSameProcessMachine`，也不需要 `IsWow64Process` 探测目标位数 —— 跨位数由
「映射名不可达」天然拒绝：

```cpp
static YY_ThunksSharedData* __fastcall OpenSharedDataForProcess(_In_ HANDLE _hProcess)
{
    const DWORD _uProcessId = ::GetProcessId(_hProcess);
    if (_uProcessId == 0)
        return nullptr;

    // 拼映射名，格式与 GetYY_ThunksSharedData 完全一致。
    wchar_t _szBuffer[MAX_PATH] = {};
    YY::Thunks::internal::StringBuffer<wchar_t> _szName(_szBuffer, _countof(_szBuffer));
    _szName.AppendString(L"YY_ThunksSharedData_53302349-F6BE-49C4-AC98-DA275C0CE653_");
    _szName.AppendUint32(_uProcessId);          // 必须用目标进程 PID
    const auto _cchBase = _szName.uLength;

#if defined(_AMD64_) || defined(_ARM64_)
    static const LPCWSTR s_szArchs[] = { L"_amd64", L"_arm64" };
#elif defined(_X86_) || defined(_ARM_)
    static const LPCWSTR s_szArchs[] = { L"_x86", L"_arm" };
#else
#error "未知CPU架构"
#endif
    for (auto _szArch : s_szArchs)
    {
        _szName.SetLength(_cchBase);
        _szName.AppendString(_szArch);

        const HANDLE _hMapping = ::OpenFileMappingW(FILE_MAP_READ | FILE_MAP_WRITE, FALSE, _szName.GetC_String());
        if (_hMapping == nullptr)
            continue;

        auto _pData = (YY_ThunksSharedData*)::MapViewOfFile(_hMapping, FILE_MAP_READ | FILE_MAP_WRITE, 0, 0, 0);
        ::CloseHandle(_hMapping);

        if (_pData != nullptr)
            return _pData;

        break;
    }

    SetLastError(ERROR_CALL_NOT_IMPLEMENTED);
    return nullptr;
}
```

失败统一置 `ERROR_CALL_NOT_IMPLEMENTED`，让「跨位数」「目标进程未加载 YY-Thunks」
「架构后缀都不匹配」三种原因对外收敛为同一个错误码。

> **`${PID}` 必须取自目标进程**：写成 `GetCurrentProcessId()` 会让「写目标进程」
> 变成「写自己」—— 静默污染自身状态，比直接失败更危险。
> 由单元测试 `跨进程Set不得污染本进程记录` 守住。

**掩码 0 是「未设置」哨兵**

| 状态 | `Mask` | 是否可区分 |
| --- | --- | --- |
| 从未设置 | `0` | — |
| 清除（`count == 0`） | `0` | 与「从未设置」不可区分，**但对外表现一致**（都返回 `n = 0`，都不限制新线程） |
| 设置为全部处理器 | `~(KAFFINITY)0` | ✅ 与「未设置」区分开 |
| 设置为部分处理器 | 任意非 0 值 | ✅ |

`SetProcessDefaultCpuSets` 在 `_uCpuSetIdCount == 0` 时把局部记录整体初始化为 `{}`，
因此 `Mask == 0` 必然伴随 `Group == 0`，不会出现 `{Mask=0, Group=2}` 这类会被误判成
「组 2 有默认」的中间态。

空集合（掩码 0）本身不可能由合法 Id 列表产生，因此用 0 作哨兵是安全的。这**解决了 v1.7
及更早版本 TD-012 的「无法区分未设置与设置为全部」问题**。

**位计数：统一使用 `internal::BitsCount`**

用户裁决：本 feature **必须使用 `internal::BitsCount`**，不自带本地实现。`internal::BitsCount`
的指令集兼容性（`__popcnt` / `__popcnt64` → SSE4.2）由用户在后续统一处理，本 feature 不重复造轮子。

```cpp
const ULONG _cIds = internal::BitsCount(static_cast<size_t>(_uMask));
```

> **待办（用户已确认后续统一处理）**：`internal::BitsCount`（`YY_Thunks.cpp`）在
> `_M_IX86` / `_M_AMD64` 下无条件使用 `__popcnt` / `__popcnt64` 内建，实测反汇编为裸 `POPCNT`
> （SSE4.2，Nehalem 2008 起）。在更老的 CPU 上会 `#UD`。
>
> 该问题**属既有问题**（`api-ms-win-core-sysinfo.hpp` 在本 feature 之前就已调用 `BitsCount`），
> 记录为 `ARCHITECTURE.md` TD-006。用户将在后续统一为 `internal::BitsCount` 补 CPUID 分派，
> 届时本 feature 自动受益，无需改动。

**`BitsCount` 的调用点**：`GetProcessDefaultCpuSets`（§3.2）、`GetThreadSelectedCpuSets`（§3.4）、
`GetSystemCpuSetInformation`（§3.8）全部使用 `internal::BitsCount`。


### 3.2 GetProcessDefaultCpuSets

```cpp
BOOL WINAPI GetProcessDefaultCpuSets(
    _In_ HANDLE _hProcess,
    _Out_writes_to_opt_(_uCpuSetIdCount, *_puRequiredIdCount) PULONG _puCpuSetIds,
    _In_ ULONG _uCpuSetIdCount,
    _Out_ PULONG _puRequiredIdCount);
```

**参数语义**

| 参数 | 语义 |
| --- | --- |
| `_hProcess` | 进程句柄，需 `PROCESS_QUERY_INFORMATION` / `PROCESS_QUERY_LIMITED_INFORMATION`。**`NULL` 不是当前进程**：原生实测 `GetProcessDefaultCpuSets(NULL, NULL, 0, &n)` 返回 `FALSE + ERROR_INVALID_HANDLE(6)`；当前进程必须显式传 `GetCurrentProcess()` |
| `_puCpuSetIds` | 输出缓冲区；`NULL` 表示只查询所需数量 |
| `_uCpuSetIdCount` | 缓冲区容量（Id 个数）；`_puCpuSetIds` 为 `NULL` 时忽略 |
| `_puRequiredIdCount` | 输出所需/实际数量；`NULL` 导致 `FALSE` + `ERROR_INVALID_PARAMETER` |

**返回语义**

| 场景 | 返回 | LastError | `*_puRequiredIdCount` |
| --- | --- | --- | --- |
| `_puRequiredIdCount == NULL` | `FALSE` | `ERROR_INVALID_PARAMETER` | 未写入 |
| `_hProcess` 为 `NULL` 或无效/不可查 | `FALSE` | `ERROR_INVALID_HANDLE(6)` 或 `ERROR_ACCESS_DENIED(5)`（由 `GetProcessId` 给出，与 §3.8 一致） | 未写入 |
| 进程默认**从未设置** | `TRUE` | 不变 | `0` |
| 集合为空（显式清除后） | `TRUE` | 不变 | `0` |
| 集合非空 + 缓冲区 `NULL` | `FALSE` | `ERROR_INSUFFICIENT_BUFFER` | 所需数 |
| 缓冲区容量 < 所需 | `FALSE` | `ERROR_INSUFFICIENT_BUFFER` | 所需数 |
| 缓冲区容量 ≥ 所需 | `TRUE` | 不变 | 实际写入数 |
| 目标进程映射打不开 | `FALSE` | `ERROR_INVALID_HANDLE` | 未写入 |

**关键语义（Q1 用户裁决）**：**「从未设置」返回 `n = 0`**，这正是系统行为，不是「返回全部处理器」。

**Fallback 实现逻辑**

```
1. 若 try_get_GetProcessDefaultCpuSets() 可解析 → 直接转发
2. 若 _puRequiredIdCount == NULL → FALSE + ERROR_INVALID_PARAMETER
3. 入口保存 LastError（原生成功路径不修改 LastError）
4. GetCpuSetDefault(_hProcess, &_Record) 读取目标进程记录
     同进程 → 本地指针；跨进程 → 内部打开/关闭映射
     句柄无效 / 权限不足 → FALSE + 透传 6 或 5
     跨位数 / 目标进程未加载 YY-Thunks → FALSE + ERROR_CALL_NOT_IMPLEMENTED(120)
5. 若 _Record.Mask == 0 → *_puRequiredIdCount = 0，还原 LastError，返回 TRUE
6. n = internal::BitsCount(_Record.Mask)
7. *_puRequiredIdCount = n
8. 若 _puCpuSetIds == NULL → FALSE + ERROR_INSUFFICIENT_BUFFER
9. 若 _uCpuSetIdCount < n → FALSE + ERROR_INSUFFICIENT_BUFFER
10. 按「组内位序升序」填充 Id（Id = 组号 × kCpuSetIdBitCount + 位序），还原 LastError，返回 TRUE
```

> **句柄校验内聚在 `GetCpuSetDefault`**：`GetProcessId(_hProcess) == 0` 的判断、
> 同进程快速路径、跨进程映射开关都在该函数内部完成，thunk 本身不再重复探测。

> **关键点（沿用 v1.7 的 P0-2 修正）**：第 6 步必须先于第 9 步。集合为空时无论缓冲区是否为空都返回 `TRUE`。
>
> **计数统一用 `internal::BitsCount`**（用户裁决）。其 POPCNT 指令集依赖属既有问题（TD-006），由用户后续统一处理，详见下方「位计数」小节。

### 3.3 SetProcessDefaultCpuSets

```cpp
BOOL WINAPI SetProcessDefaultCpuSets(
    _In_ HANDLE _hProcess,
    _In_reads_(_uCpuSetIdCount) const ULONG* _puCpuSetIds,
    _In_ ULONG _uCpuSetIdCount);
```

**返回语义**

| 场景 | 返回 | LastError | 效果 |
| --- | --- | --- | --- |
| `_uCpuSetIdCount == 0` + 句柄有效 | `TRUE` | 不变 | **清除**：掩码置 0。**不改变任何线程** |
| `_uCpuSetIdCount == 0` + 句柄 `NULL` | `FALSE` | `ERROR_INVALID_HANDLE` | 无 |
| `_puCpuSetIds == NULL && _uCpuSetIdCount > 0` | `FALSE` | `ERROR_INVALID_PARAMETER` | 无（原生崩溃，不复刻） |
| Id 不属于本机处理器 | `FALSE` | `ERROR_CPU_SET_INVALID (813)` | 无 |
| **Id 分属多个处理器组** | `TRUE` | 不变 | 只取**第一组**建掩码，其它组的 Id 丢弃（见 §3.1） |
| 目标进程映射打不开 | `FALSE` | `ERROR_INVALID_HANDLE` | 无 |
| 成功 | `TRUE` | 不变 | 记录写入；**现有线程不受影响** |

**校验顺序（与原生一致）**

| 调用 | 原生返回 | Fallback |
| --- | --- | --- |
| `SetProcessDefaultCpuSets(NULL, {合法Id}, 1)` | `FALSE + 6` | 同 |
| `SetProcessDefaultCpuSets(0xDEAD, {非法Id}, 1)` | `FALSE + 813` | 同 |
| `SetProcessDefaultCpuSets(NULL, NULL, 0)` | `FALSE + 6` | 同 |

即：`count == 0` 时先解析句柄；`count > 0` 时先校验 Id，Id 全合法后才解析句柄。

**实现要点**

```cpp
// 只记录状态。绝不调用 SetProcessAffinityMask，也绝不遍历/修改任何线程。
// 这与原生一致：原生 SetProcessDefaultCpuSets 只影响「此后新建」的线程。
if (_uCpuSetIdCount == 0)
{
    // 清除。掩码置 0 即为「无默认」，与「从未设置」对外表现一致。
    Fallback::StoreCpuSetDefault(&_pData->CpuSetDefault, 0, 0);
    return TRUE;
}

// Id → 单个（组号, 掩码）。
// 校验全部 Id 的有效性；跨组时只取第一组，其它组的 Id 丢弃（不报错）。
WORD      _uGroup = 0;
KAFFINITY _uMask  = 0;
if (!Fallback::TryGroupMaskFromCpuSetIds(_puCpuSetIds, _uCpuSetIdCount, &_uGroup, &_uMask))
{
    SetLastError(ERROR_CPU_SET_INVALID);
    return FALSE;
}

Fallback::StoreCpuSetDefault(&_pData->CpuSetDefault, _uGroup, _uMask);
return TRUE;
```

### 3.4 GetThreadSelectedCpuSets

```cpp
BOOL WINAPI GetThreadSelectedCpuSets(
    _In_ HANDLE _hThread,
    _Out_writes_to_opt_(_uCpuSetIdCount, *_puRequiredIdCount) PULONG _puCpuSetIds,
    _In_ ULONG _uCpuSetIdCount,
    _Out_ PULONG _puRequiredIdCount);
```

**返回语义**

| 场景 | 返回 | LastError | `*_puRequiredIdCount` |
| --- | --- | --- | --- |
| `_puRequiredIdCount == NULL` | `FALSE` | `ERROR_INVALID_PARAMETER` | 未写入 |
| `GetThreadGroupAffinity` 失败 | `FALSE` | 透传（`NULL` 句柄 → `6`） | 未写入 |
| 线程掩码 == 所属进程亲和性掩码 | `TRUE` | 不变 | `0` |
| 其它 + 缓冲区 `NULL` | `FALSE` | `ERROR_INSUFFICIENT_BUFFER` | 所需数 |
| 其它 + 容量不足 | `FALSE` | `ERROR_INSUFFICIENT_BUFFER` | 所需数 |
| 其它 + 容量足够 | `TRUE` | 不变 | 实际写入数 |

**「未设置」判定（v1.12 修正）**

v1.11 用 `Group == 0 && Mask == ~(KAFFINITY)0` 判定「未设置」。该判据只在
「处理器数恰好等于掩码位宽」时成立，**在多数机器上是错的**：

- 8 核机器上新线程掩码是 `0xFF`，不等于 `0xFFFFFFFF`；
- 因此会被误判成「已设置」，返回 8 个 Id，而原生返回 `n = 0`。

v1.12 改用物理事实作为判据：**线程亲和性不可能大于进程亲和性，最大值就是进程亲和性。**
因此「线程掩码 == 所属进程的亲和性掩码」正是「未设置自有选择」的形态。

```cpp
GROUP_AFFINITY _Affinity = {};
if (::GetThreadGroupAffinity(_hThread, &_Affinity) == FALSE)
    return FALSE;                            // 透出 6 / 87

// 取目标线程所属进程（跨进程线程也要对）。本进程直接用伪句柄，
// 跨进程才 OpenProcess 一次；句柄在函数返回前必须关闭。
const DWORD _uProcessId = ::GetProcessIdOfThread(_hThread);
if (_uProcessId == 0)
    return FALSE;

HANDLE _hOwnerProcess = NtGetCurrentProcess();
if (_uProcessId != ::GetCurrentProcessId())
{
    _hOwnerProcess = ::OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, FALSE, _uProcessId);
    if (_hOwnerProcess == nullptr)
        return FALSE;
}

DWORD_PTR _uProcessMask = 0;
DWORD_PTR _uSystemMask  = 0;
const bool _bGotAffinity = ::GetProcessAffinityMask(_hOwnerProcess, &_uProcessMask, &_uSystemMask);

if (_hOwnerProcess != NtGetCurrentProcess())
    ::CloseHandle(_hOwnerProcess);

if (_bGotAffinity == false)
    return FALSE;

// 线程亲和性不可能大于进程亲和性，最大值就是进程亲和性。
// 因此「等于进程亲和性掩码」即「未设置自有选择」。
const bool _bUnset = (_Affinity.Group == 0 && _Affinity.Mask == (KAFFINITY)_uProcessMask);

const ULONG _cIds = _bUnset ? 0 : internal::BitsCount(static_cast<size_t>(_Affinity.Mask));

*_puRequiredIdCount = _cIds;
if (_cIds == 0)
    return TRUE;

if (_puCpuSetIds == nullptr || _uCpuSetIdCount < _cIds)
{
    SetLastError(ERROR_INSUFFICIENT_BUFFER);
    return FALSE;
}

Fallback::CpuSetIdsFromGroupMask(_Affinity.Mask, _Affinity.Group, _puCpuSetIds, _cIds);
return TRUE;
```

> **与 TLS 回调的一致性**：TLS 回调（§3.6）用同一判据决定「是否覆盖线程掩码」。
> 两处必须使用同一个 helper，避免判据漂移。

> **v1.8 变更**：不再对 `Group != 0` 报 `ERROR_CPU_SET_INVALID`。多组场景下组号 1 的掩码可正常展开为 Id（`组号 × kCpuSetIdBitCount + 位序`）。

### 3.5 SetThreadSelectedCpuSets

```cpp
BOOL WINAPI SetThreadSelectedCpuSets(
    _In_ HANDLE _hThread,
    _In_reads_(_uCpuSetIdCount) const ULONG* _puCpuSetIds,
    _In_ ULONG _uCpuSetIdCount);
```

**返回语义**

| 场景 | 返回 | LastError |
| --- | --- | --- |
| `_uCpuSetIdCount == 0` | 透传 `SetThreadGroupAffinity(hThread, {Group=0, Mask=0})` | 透传 |
| `_puCpuSetIds == NULL && _uCpuSetIdCount > 0` | `FALSE` | `ERROR_INVALID_PARAMETER` |
| Id 不属于本机处理器 | `FALSE` | `ERROR_CPU_SET_INVALID (813)` |
| 位序超出该组处理器数 | `FALSE` | `ERROR_CPU_SET_INVALID (813)` |
| 请求位超出进程亲和性 | `FALSE` | `ERROR_INVALID_PARAMETER (87)`（系统返回，**不放宽进程掩码**） |
| 成功 | `TRUE` | 不变 |

**清除语义（Q2 用户裁决 + `0c48283`）**

```cpp
// 用户实测：传 {Group=0, Mask=0} 时系统会自动重置线程掩码为所属进程的亲和性掩码。
// 本项目 SetThreadGroupAffinity 的 fallback 已在提交 0c48283 中实现该语义
// （api-ms-win-core-systemtopology.hpp:170-220），且正确处理跨进程线程。
// 故直接透传，无需自行取进程掩码。
GROUP_AFFINITY _Target = {};      // Group = 0, Mask = 0
return ::SetThreadGroupAffinity(_hThread, &_Target, nullptr);
```

**权限要求**：`SetThreadGroupAffinity` 跨进程需 `THREAD_SET_INFORMATION`（不认 `THREAD_SET_LIMITED_INFORMATION`，实测 `FALSE + 5`）。

**v1.8 删除的行为**：

- 不再返回 `ERROR_CALL_NOT_IMPLEMENTED(120)`：请求位超出进程亲和性时透出系统的 `87`。依据——微软文档明确 CpuSet 优先级**低于**进程 Affinity，因此此时不生效是符合预期的行为。
- 不再调用 `TryGetProcessAffinityMaskById`：无需提前判断超集。

### 3.6 新线程的延迟应用（TLS 回调）

**为什么需要**：`SetProcessDefaultCpuSets` 只记录状态，不会影响当前已存在的线程（与原生一致）。新建线程必须在 `DLL_THREAD_ATTACH` 时机应用该状态。

**是否存在「为 `DllMain` 执行线程补发一次 `THREAD_ATTACH`」—— 由 CRT 决定，随 CRT 而异**

**补发者是 CRT 运行库，不是加载器**（用户澄清）。这一点决定了「补发是否存在」取决于**链接了哪个 CRT**，而不是取决于 Windows 版本：

- 加载器只负责对**正在执行 `DllMain` 的当前线程**发一次 `DLL_PROCESS_ATTACH`，以及对**真正的新线程**发 `DLL_THREAD_ATTACH`。
- 部分 CRT 的初始化逻辑会在进入 `DllMain` 前/后自行构造一次 `DLL_THREAD_ATTACH` 调用（即「补发」），以便让依赖「线程局部初始化」的运行时库在该线程上完成初始化。这是 **CRT 的实现细节**，不同 CRT 版本、不同 `TlsMode`（本项目的 `DllMainCRTStartupForYY_Thunks` / `ByFirstCallback` / `None`）行为可能不同。

因此：

- **不能假设补发一定存在**（审查在 Win11 + 当前 CRT 上的探针实测：动态 `LoadLibraryA` 与隐式静态导入，加载线程都只收到 `PROCESS_ATTACH`）。
- **也不能假设补发一定不存在**（CRT 版本、静态/动态链接、本项目自己的 `DllMainCRTStartup` 路径都可能不同）。

**方案：标记一次性化，无论是否命中都清零**

关键改动：`s_lAttachThreadId` 不是「等到命中才清零」的长期标记，而是**一次性标记** ——
任何一个 `THREAD_ATTACH` 到达时，先把标记取走（清零），再判断这次是不是伪 ATTACH。
这样两种前提下的行为都是安全的：

| 前提 | 行为 |
| --- | --- |
| 伪 ATTACH **会**到来 | 第一个 `THREAD_ATTACH` 就是它 → 命中 → 跳过。之后标记已清零，后续线程正常处理 ✅ |
| 伪 ATTACH **不会**到来 | 第一个真实新线程的 `THREAD_ATTACH` 被误认为伪 ATTACH 而跳过 → **该线程不继承进程默认**（一次偏差），之后标记清零，后续线程正常 ✅ |

对比「命中才清零」：前提不成立时标记**永不清零**，加载线程退出后 TID 被系统回收，后续新线程拿到同一 TID 就会被永久误跳过 —— 在长驻进程里会反复发生。一次性标记把最坏情况压缩成「每个模块最多误跳过 1 个线程」。

```cpp
namespace Fallback
{
    // DLL_PROCESS_ATTACH 时的线程 ID；0 表示没有待消费的标记。
    //
    // 一次性语义：任何 THREAD_ATTACH 到达时都先把它取走（CAS 到 0），
    // 再比对线程 ID 决定是否跳过。因此无论「伪 ATTACH 是否真的会到来」，
    // 标记都不会长期残留，TID 被系统回收复用也不会造成持久误判。
    static volatile LONG s_lAttachThreadId;

    static VOID NTAPI CpuSetThreadAttachCallback(PVOID, DWORD _uReason, PVOID)
    {
        if (_uReason == DLL_PROCESS_ATTACH)
        {
            // 顺带完成共享映射的惰性初始化，避免首个 THREAD_ATTACH 在 loader lock 内
            // 做 CreateFileMappingW / MapViewOfFile / CloseHandle（见 §11）。
            (void)GetYY_ThunksSharedData();

            InterlockedExchange(&s_lAttachThreadId, (LONG)::GetCurrentThreadId());
            return;
        }

        if (_uReason == DLL_PROCESS_DETACH)
        {
            InterlockedExchange(&s_lAttachThreadId, 0);
            return;
        }

        if (_uReason != DLL_THREAD_ATTACH)
            return;

        // 一次性取出标记。无论后面判断结果如何，标记都已失效。
        const LONG _lPendingThreadId = InterlockedExchange(&s_lAttachThreadId, 0);
        if (_lPendingThreadId != 0 && _lPendingThreadId == (LONG)::GetCurrentThreadId())
            return;                          // 伪 ATTACH（若存在）→ 跳过

        auto* _pData = GetYY_ThunksSharedData();
        const auto _Default = LoadCpuSetDefault(&_pData->CpuSetDefaultRecord);

        // 掩码 0 = 无进程默认（从未设置或已清除）→ 不限制线程。
        if (_Default.Group == 0 && _Default.Mask == 0)
            return;

        GROUP_AFFINITY _Current = {};
        if (::GetThreadGroupAffinity(::GetCurrentThread(), &_Current) == FALSE)
            return;

        // 线程同一时刻只属于一个处理器组；进程默认只记录单组，组号不符则不适用。
        if (_Current.Group != _Default.Group)
            return;

        // 已是目标值 → 多模块重复回调在此返回。
        if (_Current.Mask == _Default.Mask)
            return;

        // 线程已被限制到非零组 → 不再覆盖。
        if (_Current.Group != 0)
            return;

        // 线程掩码必须等于「进程亲和性掩码」才说明它处于「未设置自有选择」的初始态。
        // 若线程掩码是进程掩码的真子集，说明调用方已经对该线程做过限制，不能覆盖。
        //
        // 注意方向：线程亲和性不可能大于进程亲和性，最大值就是进程亲和性，
        // 因此「等于进程掩码」正是新线程刚创建时的形态 —— 此时才**需要**应用进程默认。
        DWORD_PTR _uProcessAffinityMask = 0;
        DWORD_PTR _uSystemAffinityMask  = 0;
        if (::GetProcessAffinityMask(::GetCurrentProcess(), &_uProcessAffinityMask, &_uSystemAffinityMask) == FALSE)
            return;

        if (_Current.Mask != (KAFFINITY)_uProcessAffinityMask)
            return;

        GROUP_AFFINITY _Target = {};
        _Target.Group = _Default.Group;
        _Target.Mask  = _Default.Mask;
        ::SetThreadGroupAffinity(::GetCurrentThread(), &_Target, nullptr);
    }
}
```

**代价与取舍**

| 项 | 说明 |
| --- | --- |
| 最坏偏差 | 若「伪 ATTACH 不存在」（审查实测的 Win11 行为），每个模块会有**一个**真实新线程被误跳过，不继承进程默认 |
| 为什么可接受 | ① 只影响每个模块的 1 个线程，不是持续影响；② 该线程后续调用 `SetThreadSelectedCpuSets` 时仍会正常生效；③ 相比「标记永不清零 + TID 复用」的持续误判，这是严格更优的取舍 |
| V-11 的验证方式 | 不能只断言「伪 ATTACH 被跳过」—— 若它根本不来，测试会空转通过。必须**先计数**：在回调内统计 `THREAD_ATTACH` 的实际到达次数，再断言跳过行为 |

**在多模块场景**

每个模块各有独立的一次性标记（模块级静态）。模块 A 的 `PROCESS_ATTACH` 只写 A 的标记，A 的第一个 `THREAD_ATTACH` 只消费 A 的标记，互不干扰。代价随模块数线性（每个模块最多误跳过 1 个线程），不会累积到单个线程上。

**静态库场景**

静态库没有 `DllMain`，但 TLS 回调由链接器按 `.CRT$XLY` 注册，仍能工作（用户已确认）。此时不存在 CRT 补发的伪 ATTACH，`s_lAttachThreadId` 恒为 0（从未被 `PROCESS_ATTACH` 写过）→ 所有 `THREAD_ATTACH` 都被正常处理，**没有偏差**。

**XP 上的额外说明**

XP 的 TLS 回调经 `DllMainCRTStartup.hpp` 的 `CallTlsCallback` 派发，而 `DllMainCRTStartupForYY_Thunks` 的 `DLL_PROCESS_ATTACH` 分支不调用 `CallTlsCallback`。即本回调在 XP 上**收不到 `PROCESS_ATTACH`**，`s_lAttachThreadId` 恒为 0 → 所有 `THREAD_ATTACH` 都被正常处理，同样**没有偏差**。

**注册方式**

```cpp
#pragma section(".CRT$XLY", long, read)      // MS CRT Loader TLS Callback（后段）
extern "C" extern bool _tls_used;

__declspec(allocate(".CRT$XLY")) static PIMAGE_TLS_CALLBACK const s_CpuSetThreadAttachCallback =
    Fallback::CpuSetThreadAttachCallback;

__foreinclude(s_CpuSetThreadAttachCallback);
__foreinclude(Fallback::_tls_used);           // 必须！否则链接器裁掉整个 TLS 段
```

**场景验证表**

| 场景 | 线程 | 行为 | 是否有偏差 |
| --- | --- | --- | --- |
| 正常 `CreateThread`（伪 ATTACH 存在时） | 不同线程 | 标记已清零 → 正常应用 | 无 |
| 正常 `CreateThread`（伪 ATTACH 不存在时，每模块首个） | 不同线程 | 标记命中 → 跳过 | **有**，1 个线程 |
| 正常 `CreateThread`（第 2 个及以后） | 不同线程 | 标记已清零 → 正常应用 | 无 |
| CRT 补发的伪 `THREAD_ATTACH` | 与 `PROCESS_ATTACH` 同线程 | 命中 → 跳过 | 无 |
| `DllMain` 内 `CreateThread` | 不同线程 | 同上表首两行 | 视前提而定 |
| 多模块，新线程触发 N 次 | 同一线程 | 第 1 次写入，第 2..N 次读到目标值返回 | 无 |
| 进程默认从未设置 / 已清除 | — | 掩码 0 即返回，零系统调用 | 无 |
| 静态库 / XP | — | 标记恒为 0 → 全部正常应用 | 无 |

**已知限制**

| 限制 | 说明 |
| --- | --- |
| 一次性标记的误跳过 | 见上方「代价与取舍」 |
| 线程创建到 `THREAD_ATTACH` 之间 | 极短窗口内线程不受限。原生同样如此，符合预期 |
| `DisableThreadLibraryCalls` | 本方案强制生成 TLS 段，该 API 实际无效（Win8.1+ 恒返回 `TRUE`，但 DLL 有 TLS 时 `THREAD_ATTACH` 仍会发送，见 [api-ms-win-core-libraryloader.hpp:1272](../../../../src/Thunks/api-ms-win-core-libraryloader.hpp)）。**对本方案是好事**：回调一定生效 |

### 3.7 进程默认与线程选择的关系（v1.8 重写）

**原生实测**（Windows 11 26100，32 逻辑处理器）：

| 操作序列 | 原生结果 |
| --- | --- |
| `SetProcessDefaultCpuSets({CPU0})` | 读回进程 `{256}`；线程读回 `n=0` |
| 再 `SetThreadSelectedCpuSets({CPU4})` | `TRUE`；线程读回 `{260}`，进程读回仍 `{256}` |
| `SetProcessDefaultCpuSets({CPU8})` 后再 `GetThreadSelectedCpuSets`（该线程已有自有选择） | 线程读回仍 `{260}`，不受影响 |
| 线程 `{CPU2}` 后清空进程默认 | 线程读回仍 `{258}` |
| 进程默认设置**前**已存在的线程 | **不受新的进程默认约束** |
| 进程默认设置**后**新建的线程 | **继承**进程默认 |

结论：原生中**进程默认 CpuSet 只是「新线程的默认选择」，不是硬性允许范围**；线程一旦显式设置，就完全接管自己的调度范围，可以落在进程默认之外。

**v1.8 方案与原生完全同构**：

| 场景 | 原生 | v1.8 Fallback |
| --- | --- | --- |
| 设进程默认，已存在线程 | 不生效 | ✅ 不生效（只写记录） |
| 设进程默认，新建线程 | 继承 | ✅ TLS 回调应用 |
| 线程自有选择优先 | ✅ | ✅ 直接写线程掩码 |
| 线程选择落在进程默认之外 | ✅ 成功 | ✅ 成功（进程亲和性足够时） |
| 清除进程默认 | 新线程回到继承态 | ✅ 掩码置 0 |

> **v1.7 及更早版本的错误**：当时把进程默认映射为「进程亲和性」，而亲和性是**硬约束**而非默认值，导致：
> ① 已存在线程被立即限制（原生不会）；
> ② 线程无法落在进程默认之外（必须返回 `120`）；> ③ 无法区分「未设置」与「设置为全部」。v1.8 全部消除。

### 3.8 GetSystemCpuSetInformation

```cpp
BOOL WINAPI GetSystemCpuSetInformation(
    _Out_writes_bytes_to_opt_(_cbInformation, *_puReturnedLength) PSYSTEM_CPU_SET_INFORMATION _pInformation,
    _In_ ULONG _cbInformation,
    _Out_ PULONG _puReturnedLength,
    _In_opt_ HANDLE _hProcess,
    _In_ ULONG _uFlags);
```

**返回语义**

| 场景 | 返回 | LastError | `*_puReturnedLength` |
| --- | --- | --- | --- |
| `_puReturnedLength == NULL` | `FALSE` | `ERROR_INVALID_PARAMETER` | 未写入 |
| `_pInformation == NULL` | `FALSE` | `ERROR_INSUFFICIENT_BUFFER` | 所需字节数 |
| `_cbInformation < 所需` | `FALSE` | `ERROR_INSUFFICIENT_BUFFER` | 所需字节数 |
| `_cbInformation >= 所需` | `TRUE` | 不变 | 实际写入字节数 |
| 拓扑查询失败 | `FALSE` | **透传系统错误码** | 未写入 |

**`_hProcess` 处理**

**必须校验句柄有效性，但不影响返回集合与长度。** 实测原生：

| `_hProcess` | 原生返回 |
| --- | --- |
| `NULL` | 成功（表示当前进程） |
| `GetCurrentProcess()` | 成功 |
| 有 `PROCESS_QUERY_INFORMATION` / `PROCESS_QUERY_LIMITED_INFORMATION` 权限的真实句柄 | 成功，长度不变 |
| 仅 `SYNCHRONIZE` 权限的句柄 | `FALSE` + `ERROR_ACCESS_DENIED(5)` |
| `0xDEAD` | `FALSE` + `ERROR_INVALID_HANDLE(6)` |

`_hProcess` 只影响 `AllocatedToTargetProcess` 标志位（实测在 32 个 CpuSet 上该位恒为 0），不裁剪集合。
Fallback 用 `::GetProcessId(_hProcess)` 一次性覆盖「句柄有效」与「可查询」两种判定：
无效句柄得 `6`、权限不足得 `5`，与原生完全一致，且不需要额外权限位组合。

**校验顺序**：`_uFlags` 先于 `_hProcess`。实测
`GetSystemCpuSetInformation(..., 0xDEAD, 1)` 返回 `FALSE + ERROR_INVALID_PARAMETER(87)`。

**`_uFlags` 处理**

SDK 原型把 `Flags` 标注为 `_Reserved_`，**必须为 0，不是过滤器位**。实测原生行为：

| `_uFlags` | 原生返回 |
| --- | --- |
| `0` | `FALSE` + `ERROR_INSUFFICIENT_BUFFER(122)` + `len = 所需` |
| `1` / `2` / `4` / `8` / `0x10` / `0x80000000` | `FALSE` + `ERROR_INVALID_PARAMETER(87)` + `len = 0` |

Fallback 在 `_puReturnedLength` 判空之后、写 `*_puReturnedLength = 0` 之前校验：`_uFlags != 0` 一律返回 `ERROR_INVALID_PARAMETER`。

**拓扑查询的错误处理（v1.8 修正）**

```cpp
// GetLogicalProcessorInformationEx 在参数合法时只会返回 ERROR_INSUFFICIENT_BUFFER。
// 其它错误（实际不可达；理论上只有 XP/Vista fallback 的 HeapAlloc 失败）
// 必须原样透传，绝不改写成 ERROR_CALL_NOT_IMPLEMENTED —— 那会伪造一个
// 原生根本不产生的错误码，把「内存不足」误报成「系统不支持 CPU Set」。
if (::GetLogicalProcessorInformationEx(RelationProcessorCore, _pBuffer, &_cbBuffer) == FALSE)
{
    if (GetLastError() != ERROR_INSUFFICIENT_BUFFER)
        return FALSE;                  // 透传 LastError

    // ... 堆扩容重试；失败同样 return FALSE 透传
}
```

**多处理器组枚举（v1.12 新增）**

v1.11 只枚举组 0，两处 `if (_GroupAffinity.Group != 0) continue;`。该限制与
「`SetProcessDefaultCpuSets` / `SetThreadSelectedCpuSets` 支持多组」自相矛盾，
且 Win7/8/8.1 上 `GetLogicalProcessorInformationEx` 是**原生**的，能真实枚举多组。

v1.12 按 `Relation.GroupCount` 全枚举，同时必须修正 `CoreIndex` 的计数方式：

```cpp
// CoreIndex 的语义是「组内物理核序号」。v1.11 用单个 BYTE 全局累加，
// 会导致组 1 的 CoreIndex 接在组 0 后面形成空洞。
// v1.12 改为按组独立计数。
BYTE _uGroupCoreIndex[64] = {};     // 索引为组号

for (WORD _uGroupIndex = 0; _uGroupIndex != _Relation.GroupCount; ++_uGroupIndex)
{
    const GROUP_AFFINITY& _GroupAffinity = _Relation.GroupMask[_uGroupIndex];
    // ...枚举该组每一位，CoreIndex 取 _uGroupCoreIndex[_GroupAffinity.Group]...
    ++_uGroupCoreIndex[_GroupAffinity.Group];
}
```

**记录内容**

| 字段 | 取值 |
| --- | --- |
| `Size` | `sizeof(SYSTEM_CPU_SET_INFORMATION)`（32） |
| `Type` | `CpuSetInformation`（0） |
| `Id` | `组号 × kCpuSetIdBitCount + 组内位序`（`kCpuSetIdBitCount = sizeof(KAFFINITY) * 8`，x86 32 / x64 64） |
| `Group` | 该处理器所属的组号（v1.12 起支持多组） |
| `LogicalProcessorIndex` | **组内**位序 |
| `CoreIndex` | 同物理核的 LP 共享同一 `CoreIndex`（由 GLPIEx 的 `RelationProcessorCore` 归并得出），**按组独立计数**。fallback 给的是紧凑序号 `0,0,1,1,2,2,…`；原生的数值是物理核 id（实测为 `0,0,2,2,4,4,8,8,…`），两者数值不等 |
| `LastLevelCacheIndex` | `0`（Fallback 不枚举缓存拓扑） |
| `NumaNodeIndex` | `0`（Fallback 不枚举 NUMA 拓扑） |
| `EfficiencyClass` | 来自 GLPIEx 的 `PROCESSOR_RELATIONSHIP.EfficiencyClass` |
| `AllFlags` | 见 §3.9 |
| `SchedulingClass` | `0`（原生本机实测为 `0/1/2`，按处理器分组不同） |
| `AllocationTag` | `0`（原生本机实测为 `0`） |

### 3.9 AllFlags 取值决策

**实测数据**（x64，32 逻辑处理器）：

| 状态 | `ALLOCATED` 计数 | `PARKED` 计数 | `flags == 0` 计数 |
| --- | --- | --- | --- |
| 未调用 `Set*` | 0 | 28 | 4 |
| `Set(256)` 后 | 0 | 28 | 4 |
| `Set(258)` 后 | 0 | 28 | 4 |
| `Set(NULL, 0)` 清除后 | 0 | 28 | 4 |

**结论**：
1. `AllFlags` 反映**系统级** CpuSet 分配与驻留状态，与「当前进程的默认 CpuSet」无关。
2. `ALLOCATED` 在本机恒为 0（本机没有进程独占分配 CpuSet）。
3. `PARKED` 由内核根据核心是否处于驻留（parked）状态决定。

**决策**：Fallback **一律填 `0`**（不置 `ALLOCATED`、不置 `PARKED`、不置 `REALTIME`）。

**理由**：
- `ALLOCATED` 的语义是「该 CpuSet 被某个进程独占分配」。旧系统没有该机制，置位会误导调用方跳过该 CpuSet。
- `PARKED` 需要内核驻留状态，Fallback 无法获知。
- 填 `0` 表示「普通、可用、非独占」，与「一个逻辑处理器 = 一个 CpuSet」的模拟语义一致。
- PR 现状填 `ALLOCATED` 与实测（0 个 ALLOCATED）相反，会让调用方误以为所有 CpuSet 都被独占。

**同时**：加 `__WarningMessage__` 说明 AllFlags 语义差异。

### 3.10 非法 Id 的处理

**原生行为实测**（Windows 11 26100，x64，32 逻辑处理器、单组）：

| 调用 | 输入 | 返回 | LastError |
| --- | --- | --- | --- |
| `SetThreadSelectedCpuSets(cur, {0}, 1)` | 非本机 CpuSet Id | `FALSE` | `813` |
| `SetThreadSelectedCpuSets(cur, {200}, 1)` | 非本机 CpuSet Id | `FALSE` | `813` |
| `SetThreadSelectedCpuSets(cur, {255}, 1)` | 非本机 CpuSet Id | `FALSE` | `813` |
| `SetThreadSelectedCpuSets(cur, {288}, 1)` | 超出实际处理器数 | `FALSE` | `813` |
| `SetThreadSelectedCpuSets(cur, {256, 288}, 2)` | 有效 + 非法混合 | `FALSE` | `813` |
| `SetThreadSelectedCpuSets(cur, {256, 256}, 2)` | 重复 Id | `TRUE` | 去重为 1 个 |
| `SetThreadSelectedCpuSets(cur, {287, 256}, 2)` | 乱序 Id | `TRUE` | 读回按 Id 升序 |
| `SetProcessDefaultCpuSets(cur, {200}, 1)` | 非本机 CpuSet Id | `FALSE` | `813` |
| `SetProcessDefaultCpuSets(cur, {1000000}, 1)` | 组号极大 | `FALSE` | `813` |

**结论**：原生对「不属于本机处理器」的 Id 只有**一个**可观测拒绝码 —— `ERROR_CPU_SET_INVALID (813)`，
不区分「组号越界」「位序超出处理器数」「Id 根本不是 CpuSet」三种成因。
因此 fallback 也不得按成因拆分错误码。

**`Set*AffinityMask` 无法替代该校验**（实测）：

| 调用 | 输入 | 返回 | LastError |
| --- | --- | --- | --- |
| `SetProcessAffinityMask(h, 1 << 40)` | 超出实际处理器数 | `FALSE` | `87` |
| `SetProcessAffinityMask(h, 有效位 \| 超界位)` | 混合 | `FALSE` | `87` |
| `SetThreadGroupAffinity(h, {Mask = 1 << 32})` | 超出（原生） | **`TRUE`** | `0`，且**静默把进程亲和性放宽到系统掩码** |
| `SetThreadGroupAffinity(h, {Mask = 1 << 32})` | 超出（本项目 fallback，`0c48283` 后） | `FALSE` | `87`（走 `SetThreadAffinityMask`） |
| `SetThreadAffinityMask(h, 1 << 32)` | 超出 | `0` | `87` |

两个问题：
1. **错误码不同**（87 vs 813）。
2. 系统原生 `SetThreadGroupAffinity` 对越界位**不报错**，反而放宽进程亲和性 —— 有副作用。

> **v1.8 说明**：本项目 `SetThreadGroupAffinity` 的 fallback 已在 `0c48283` 中改为走
> `SetThreadAffinityMask`（返回 `87`，不放宽进程掩码）。但仍然与原生 CpuSet 的 `813` 不符，
> 因此 `Fallback::ValidCpuSetMask(_uGroup)` 的**自行判定依然必要**。

**因此 fallback 必须自行判定**：`Fallback::ValidCpuSetMask(_uGroup)` 按该组实际存在的
处理器位构造掩码，`(_uMask & ~ValidCpuSetMask(_uGroup)) != 0` 即判定为无效 Id，返回
`ERROR_CPU_SET_INVALID`。

**逐项校验规则（v1.13 定稿）**

```cpp
for (每个 Id)
{
    // ① 组号超出 WORD 范围 → 813。必须先用 ULONG 比较，避免截断后误判为同组。
    if (_uIdGroup > 0xFFFF)
        return false;

    // ② 跨组 → 丢弃，但有效性同样要校验（原生对该 Id 也会报 813）。
    if (_uIdGroup != _uGroup)
    {
        if (ValidCpuSetMask(_uIdGroup) == 0)
            return false;

        continue;
    }

    // ③ 位号在本机该组不存在 → 813。原生实测报 813。
    if ((_uTargetMask & ((KAFFINITY)1 << _uBit)) == 0)
        return false;

    _uMask |= (KAFFINITY)1 << _uBit;
}
```

> **为什么「丢弃前也要校验」**：若先 `continue` 再校验，跨组无效 Id 会被静默吞掉，
> 与「只要有一个 Id 不属于本机处理器就报 813」的裁决冲突。
> 代价是每个跨组 Id 一次 `ValidCpuSetMask`，而它内部已按组号缓存，实际开销可忽略。

> **位号不会超出位宽**：Id 解码时位号取模（`Id % kCpuSetIdBitCount`），天然落在
> `[0, kCpuSetIdBitCount)` 内。32 位进程的 `kCpuSetIdBitCount` 就是 32 —— 老系统上
> 32 位进程本来也用不到超过 32 个处理器，因此不需要额外的「超宽位号」分支。

**`kCpuSetIdBitCount` 保持单一常量（v1.12 撤回）**

Id 编码位宽与掩码容量在 Fallback 里天然是同一个值：

```cpp
// 单组掩码位宽 = Id 编码位宽 = KAFFINITY 位宽（x86 32 / x64 64）。
constexpr const ULONG kCpuSetIdBitCount = sizeof(KAFFINITY) * 8;
```

> **v1.12 中途曾误拆**：一度引入 `kCpuSetIdBitCount = 64` + `kAffinityBitCount`，
> 理由是想与原生 `Group * 64 + bit` 对齐。用户指出：**32 位进程就按 32 处理** ——
> 32 位进程自己也用不到超过 32 个处理器，强行对齐 64 只会引入不可达分支。
> 已撤回为单一常量。

> **错误码来源**：`ERROR_CPU_SET_INVALID` 在 Windows SDK 10 的 `winerror.h` 中已定义（`813L`，
> 消息 “The specified CPU Set IDs are invalid.”）。本项目已通过
> `WindowsTargetPlatformVersion = GetLatestSDKTargetPlatformVersion('Windows','10.0')` 固定使用
> Windows 10 SDK，同一文件也无条件使用 `PSYSTEM_CPU_SET_INFORMATION`，因此**直接使用 SDK 宏，
> 不做 `#ifndef` 兜底**。

---

## 4. 数据结构与关键类型

### 4.1 共享记录字段

进程默认记录只占两个字段（定义见 §3.1），无数组：

```cpp
volatile YY_ThunksCpuSetRecord CpuSetDefaultRecord;   // 8 字节（x86）/ 16 字节（x64），见 §3.1
```

> 该字段是 `YY_ThunksSharedData` 的**最后一个成员**。结构体 ABIs 稳定，
> 只在末尾追加字段，因此成员偏移一旦成立即长期稳定。
> `static_assert(offsetof(...) % (2 * sizeof(void*)) == 0)` 兜住 x64 的 16 字节对齐要求。

### 4.2 组编号的取值来源

`Fallback::ValidCpuSetMask(_uGroup)` 的实现：

| 系统 | 组信息 | 实现 |
| --- | --- | --- |
| Windows 7+（组概念存在） | `GetActiveProcessorCount` 原生支持多组 | 直接调用 |
| Windows XP / 2003 / Vista | 只有组 0 | 本库该 API 的 thunk（守卫 `< 6_1`）退化为 `Downlevel::GetProcessorCount` |

**v1.12 改用 `GetActiveProcessorCount`（此前用 GLPIEx `RelationGroup`）**

用户裁决：`ValidCpuSetMask` 不必自己枚举 `GetLogicalProcessorInformationEx` ——
`GetActiveProcessorCount` 本身就支持多处理器组，而且本库已有它的 thunk
（`api-ms-win-core-processtopology-obsolete.hpp`，守卫 `< __WindowsNT6_1`），
XP/Vista 上自动退化到 `Downlevel::GetProcessorCount`（只认组 0）。
守卫区间被 CpuSet 的 `< __WindowsNT10_10240` 完全包含，因此可直接 `::` 调用。

```cpp
// 组内实际存在的处理器位掩码。返回 0 表示该组不存在或该组无处理器。
static KAFFINITY __fastcall ValidCpuSetMask(_In_ WORD _uGroup);
```

**64 组处理器数量缓存（v1.13）**

Windows 的处理器组数有内核硬上限 64（至今仍是 64 组 × 64 处理器），组号 `>= 64`
的 CpuSet Id 必然不属于本机。因此组内处理器数量可以放进定长 64 项静态数组缓存：

```cpp
static constexpr const WORD kMaxProcessorGroupCount = 64;

static KAFFINITY __fastcall ValidCpuSetMask(_In_ WORD _uGroup)
{
    if (_uGroup >= kMaxProcessorGroupCount)
        return 0;

    // 0 = 尚未查询，UINT32_MAX = 查询失败（该组不存在）
    static volatile DWORD s_ProcessorCountCache[kMaxProcessorGroupCount] = {};

    DWORD _uCount = s_ProcessorCountCache[_uGroup];
    if (_uCount == 0)
    {
        _uCount = GetActiveProcessorCount(_uGroup);
        if (_uCount == 0)
        {
            s_ProcessorCountCache[_uGroup] = UINT32_MAX;
            return 0;
        }
        s_ProcessorCountCache[_uGroup] = _uCount;
    }
    else if (_uCount == UINT32_MAX)
    {
        return 0;
    }

    if (_uCount >= kCpuSetIdBitCount)
        return ~(KAFFINITY)0;

    return ((KAFFINITY)1 << _uCount) - 1;
}
```

缓存值是**处理器数量本身**；`0` 不能直接当「该组不存在」，因为 0 个处理器恰好等价于组不存在，
所以查询失败时写入 `UINT32_MAX` 作为独立的失败哨兵。

并发下多个线程可能同时算出同一个值再各自写回；写入值确定、`DWORD` 对齐访问不会撕裂，
因此不需要 CAS，最坏情况只是多查一次 `GetActiveProcessorCount`。

> **`_uCount` 必须声明为可写变量（v1.13 修复的 P0）**：若写成 `const auto _uCount = ...`，
> 冷启动路径（缓存为空）下 `_uCount` 恒为 0，末尾 `(1 << 0) - 1` 得到 0，被误判成
> 「该组不存在」→ 进程内**首个** CpuSet 调用必然返回 `ERROR_CPU_SET_INVALID`。
> 该缺陷只在缓存冷启动时暴露，缓存一旦被任何更早的调用热起来就再也复现不了，
> 因此常规测试全部会错误通过；用 `/InIsolation` 隔离运行单个用例才能暴露。

> 由此 `TryGroupMaskFromCpuSetIds` **不再需要自己的记忆化**：它直接调
> `ValidCpuSetMask`，重复组号自然命中缓存。调用点保持「每个 Id 调一次」的直白写法。

**已知取舍**：服务器热添加处理器后本缓存不刷新（重启进程才生效），期间该处理器的
CpuSet Id 会被判为非法。热添加是小众场景，且旧系统上原本完全没有 CpuSet 支持，
用「重启后生效」换掉每次调用一次系统调用是划算的。

**必须保护 LastError（实测发现）**

原生 `GetActiveProcessorCount` 成功返回的同时会把 LastError 置为
`ERROR_INSUFFICIENT_BUFFER(122)`（内部走 GLPIEx）。而原生
`SetProcessDefaultCpuSets` / `SetThreadSelectedCpuSets` 成功时**不修改** LastError
（实测：预置 12345，调用后仍是 12345）。因此 `ValidCpuSetMask` 的调用方（thunk 入口）
必须保存并还原 LastError，否则会污染调用方在成功路径上观察到的错误状态。

> 缓存生效后，只有「模块生命周期内首次进入某组」那一次真的会调
> `GetActiveProcessorCount`，但首次命中同样会污染 LastError，所以 thunk 的
> `_lStatus` 保存/还原不能因为「有缓存」而取消。

```cpp
const DWORD _uLastError = ::GetLastError();
const auto _uCount = GetActiveProcessorCount(_uGroup);
::SetLastError(_uLastError);
```

**注意（`8823be5` 的影响）**：XP~Vista 上 `Downlevel::GetProcessorCount` 对非零组返回 0，
正是那些系统的真实上限。因此 `GetSystemCpuSetInformation` / `ValidCpuSetMask`
在 XP~Vista 上只有组 0，Win7+ 则真实多组。

### 4.3 GLPIEx 缓冲区（`GetSystemCpuSetInformation`）

固定 8KB 栈缓冲，不足时 `HeapAlloc` 重试一次：

```cpp
// 一条 RelationProcessorCore 记录约 48 字节，8KB 可容纳约 170 个物理核，
// 覆盖绝大多数机器；核更多时系统回填所需长度并报 ERROR_INSUFFICIENT_BUFFER，
// 此时改从堆上取。拓扑在进程生命周期内不变，重试一次足够。
BYTE _StackBuffer[8192];
DWORD _cbBuffer = sizeof(_StackBuffer);
```

---

## 5. 核心流程

### 5.1 Get*CpuSets 两阶段查询

```mermaid
flowchart TD
    A[Get*CpuSets 入口] --> B{try_get 可解析?}
    B -->|是| C[转发原生]
    B -->|否| D{_puRequiredIdCount == NULL?}
    D -->|是| E[FALSE + ERROR_INVALID_PARAMETER]
    D -->|否| F[取状态]
    F --> G{取状态成功?}
    G -->|否| H[FALSE + 透传 LastError]
    G -->|是| I[n = internal::BitsCount(mask)]
    I --> J[*_puRequiredIdCount = n]
    J --> K{n == 0?}
    K -->|是| L[TRUE]:::ok
    K -->|否| M{_puCpuSetIds == NULL?}
    M -->|是| N[FALSE + INSUFFICIENT_BUFFER]
    M -->|否| O{容量 >= n?}
    O -->|否| N
    O -->|是| P[按组内位序升序填充 Id]
    P --> L
    classDef ok fill:#cfc,stroke:#090
```

### 5.2 Set*CpuSets

```mermaid
flowchart TD
    A[Set*CpuSets 入口] --> B{try_get 可解析?}
    B -->|是| C[转发原生]
    B -->|否| D{count == 0?}
    D -->|是| E[SetProcessDefault: 记录清除<br/>SetThreadSelected: Mask=0 透传]
    D -->|否| F{ids == NULL?}
    F -->|是| G[FALSE + ERROR_INVALID_PARAMETER]
    F -->|否| H[逐项校验 Id]
    H --> I{组号超出本机组数?}
    I -->|是| J[FALSE + ERROR_CPU_SET_INVALID 813]
    I -->|否| M{跨组?}
    M -->|是| L[丢弃该项]:::warn
    M -->|否| N{位号在本机该组不存在?}
    N -->|是| J
    N -->|否| O[累加到掩码]
    L --> P[取首个 Id 所属组建掩码<br/>其它组 Id 丢弃]
    O --> P
    P --> Q[SetProcessDefault: 写共享记录<br/>SetThreadSelected: SetThreadGroupAffinity]
    Q --> R{成功?}
    R -->|否| S[FALSE + 透传]
    R -->|是| T[TRUE]:::ok
    E --> T
    classDef ok fill:#cfc,stroke:#090
    classDef warn fill:#ffd,stroke:#990
```

### 5.3 Id ↔ 组/掩码映射

```cpp
// Id 编码：组号 * kCpuSetIdBitCount + 组内位序。
// 该编码仅 Fallback 内部自洽；原生 CpuSet Id 是不透明标识，
// 跨进程不保证稳定，因此 Fallback 的确定性编码不构成兼容性缺陷。

// Id 列表 → 单个（组号, 掩码）。
// 校验全部 Id 的有效性；跨组时以第一个 Id 所属组为准，其它组 Id 丢弃。
// 返回 false 表示存在不属于本机处理器的 Id（此时 *pGroup / *pMask 未定义）。
static bool __fastcall TryGroupMaskFromCpuSetIds(
    _In_reads_(_uCpuSetIdCount) const ULONG* _puCpuSetIds,
    _In_ ULONG _uCpuSetIdCount,
    _Out_ WORD* _puGroup,
    _Out_ KAFFINITY* _puMask);

// 单个组的掩码 → Id 列表。
static ULONG __fastcall CpuSetIdsFromGroupMask(
    _In_ KAFFINITY _uMask,
    _In_ WORD _uGroup,
    _Out_writes_to_(_uCpuSetIdCount, return) PULONG _puCpuSetIds,
    _In_ ULONG _uCpuSetIdCount);
```

**校验规则**：

| 情形 | 结果 |
| --- | --- |
| 所有 Id 同组且落在本机存在的处理器上 | 成功 |
| Id 分属多个处理器组 | **成功**，只取第一个 Id 所属组的掩码，其它组 Id 丢弃 |
| 任一 Id 的组号超出 `GetActiveProcessorGroupCount()` | 失败 → `813`（即使该 Id 属于会被丢弃的组） |
| 任一 Id 的位序超出其所在组处理器数（`_puMask & ~ValidCpuSetMask(group)) != 0`） | 失败 → `813` |
| 重复 Id | 成功（掩码天然去重） |

> **校验覆盖全部输入**：有效性校验不受「该组是否会被采用」影响。这样既保住了对非法输入的拒绝，
> 又不会因为「集合跨越多组」而拒绝一个其余部分完全合法的请求。
>
> **为什么跨组丢弃而不报错**：受 `SetThreadGroupAffinity` 单组约束（§3.1），记录多组只有当前
> 线程所属的那组会生效。调用方通常只是把「所有可用 CPU」列出来，第一组往往就是它期望生效的
> 那组。尽力应用第一组比整体拒绝更接近调用方意图。

---

## 6. 生命周期 / 状态机

v1.8 引入**唯一长期状态**：进程默认 CpuSet 记录。

```mermaid
stateDiagram-v2
    [*] --> Unset: 进程/模块加载
    Unset --> Set: SetProcessDefaultCpuSets(ids, n>0)
    Set --> Set: SetProcessDefaultCpuSets(ids, n>0)
    Set --> Unset: SetProcessDefaultCpuSets(any, 0)
    Unset --> Unset: SetProcessDefaultCpuSets(any, 0)

    note right of Unset
        CpuSetDefaultRecord.Mask == 0
        GetProcessDefaultCpuSets → n = 0
        新线程不被限制
    end note
    note right of Set
        CpuSetDefaultRecord.Mask != 0
        GetProcessDefaultCpuSets → Id 列表
        新线程由 TLS 回调继承
    end note
```

| 状态 | `CpuSetDefaultRecord.Mask` | `GetProcessDefaultCpuSets` | 新线程 |
| --- | --- | --- | --- |
| 未设置 / 已清除（`Unset`） | `0` | `TRUE + n=0` | 不限制 |
| 已设置（`Set`） | `!= 0` | `TRUE + Id 列表` | 继承记录 |

> **「从未设置」与「显式清除」合并为同一状态**。它们对外行为完全一致（`n=0`、不限制新线程），
> 无需区分，因此不需要额外的 `generation` 计数器 —— 掩码 0 本身就是天然哨兵。

线程层面无长期状态：线程掩码完全由 `SetThreadGroupAffinity` / `GetThreadGroupAffinity` 反映。

---

## 7. 并发与线程模型

| 项 | 说明 |
| --- | --- |
| 进程默认记录 | 单个 64/128 位 union，用 `InterlockedCompareExchange64` / `_interlockedcompareexchange128` 整体原子读写，无撕裂窗口 |
| 为什么不用 seqlock | 记录只有 2 个指针大小，一次原子操作即可整体替换，无需额外序号字段与两阶段校验 |
| 为什么不用 SRWLOCK | TLS 回调运行在 loader lock 内，任何可能阻塞的同步原语都会放大死锁风险 |
| `s_lAttachThreadId` | 模块级 `volatile LONG`；`DLL_PROCESS_ATTACH` 写入、伪 `THREAD_ATTACH` 消费式清零。各模块独立，互不干扰 |
| 多模块重复回调 | 读-比较-跳过，无共享去重状态（§3.6） |
| 线程安全 | `GetThreadGroupAffinity` / `SetThreadGroupAffinity` 均为系统调用 |
| 可重入性 | 除 `s_lAttachThreadId` 一个线程 ID 外无模块级可变状态，可重入 |
| 重入加载 | `DllMain` 内重入 `LoadLibrary` 时，加载线程的伪 `THREAD_ATTACH` 被线程 ID 比对识别并跳过，加载线程亲和性不变 |
| 已存在线程 | `SetProcessDefaultCpuSets` **不触碰**任何现有线程（与原生一致） |
| 与亲和性 API 的关系 | 本方案**完全不调用** `SetProcessAffinityMask`，因此不会与宿主亲和性设置互相干扰 |

> **文档要求**：`__WarningMessage__` 需提示「CpuSet 与亲和性是两个独立维度，本库用亲和性模拟；
> 若宿主同时使用亲和性 API，在处理器不足时可能被系统拒绝（87）」。

---

## 8. 错误处理与日志策略

### 8.1 错误码映射

| Fallback 情形 | 错误码 | 与原生差异 |
| --- | --- | --- |
| 必需输出指针为 `NULL` | `ERROR_INVALID_PARAMETER (87)` | 一致 |
| 缓冲区不足 | `ERROR_INSUFFICIENT_BUFFER (122)` | 一致 |
| 任一 Id 不属于本机处理器（组号越界 / 位序越界） | `ERROR_CPU_SET_INVALID (813)` | **一致**（原生对所有非法 Id 只用这一个码） |
| Id 分属多个处理器组 | `TRUE`，只取第一组 | 原生支持多组；fallback 丢弃其它组（§3.1） |
| 无效句柄（`NULL` / 非法值） | `ERROR_INVALID_HANDLE (6)` | 一致 |
| `_puCpuSetIds == NULL && _uCpuSetIdCount > 0` | `ERROR_INVALID_PARAMETER (87)` | 原生崩溃 |
| `_uFlags != 0` | `ERROR_INVALID_PARAMETER (87)` | 一致 |
| `_pInformation == NULL && _cbInformation > 0` | `ERROR_INSUFFICIENT_BUFFER (122)` + 回填长度 | 原生 `ERROR_NOACCESS (998)` + `len = 0` |
| 无效 `_hProcess` 句柄 | `ERROR_INVALID_HANDLE (6)`（由 `GetProcessId` 给出） | **一致** |
| 仅 `SYNCHRONIZE` 权限的 `_hProcess` | `ERROR_ACCESS_DENIED (5)`（由 `GetProcessId` 给出） | **一致** |
| 目标进程共享映射打不开（跨进程） | `ERROR_CALL_NOT_IMPLEMENTED (120)` | 原生无此场景（原生直接内核态读写目标进程） |
| 请求位超出进程亲和性（`SetThreadSelectedCpuSets`） | `ERROR_INVALID_PARAMETER (87)`（系统返回） | 原生 `TRUE`；**CpuSet 优先级低于 Affinity**，不生效符合预期（用户裁决） |
| 拓扑查询失败（`GetSystemCpuSetInformation`） | **透传系统错误码** | 原生无此场景 |

> **`ERROR_CALL_NOT_IMPLEMENTED (120)` 在 CpuSet 系列中只剩跨 CPU 体系一处（v1.12）**。
>
> 历史变化：
> - v1.7 及更早版本用了三处（跨进程线程、请求位超出进程亲和性、拓扑枚举失败）；
> - v1.8 消除后两者：跨进程线程 → 支持；请求位超出进程亲和性 → 透传系统的 `87`；
>   拓扑枚举失败 → 该分支实际不可达（`GetLogicalProcessorInformationEx` 在参数合法时
>   只会返回 `ERROR_INSUFFICIENT_BUFFER`），不应伪造原生不产生的错误码；
> - **v1.12 重新引入一处，且仅一处**：跨 CPU 体系（x86↔x64）访问进程默认记录。
>   记录宽度（8 vs 16 字节）、原子操作宽度、`KAFFINITY` 位宽都不同，无法等价表达。
>   读与写**都**拒绝，且在打开映射之前就返回。
>
> **`ERROR_CPU_SET_INVALID (813)` 直接使用 SDK 宏**，不做 `#ifndef` 兜底（本项目固定使用 Windows 10 SDK）。

### 8.2 `__WarningMessage__` 清单

| 触发场景 | 提示内容要点 |
| --- | --- |
| `GetProcessDefaultCpuSets` fallback | 读的是本库记录的进程默认；Id 为本地确定性编码，跨进程不一致；与原生 CpuSet 是两个独立维度 |
| `SetProcessDefaultCpuSets` fallback | 只记录状态，不影响已存在线程；新线程由 TLS 回调继承；实际落到线程亲和性上 |
| `GetThreadSelectedCpuSets` fallback | 从线程组亲和性反推；全核掩码视为「未设置」 |
| `SetThreadSelectedCpuSets` fallback | 实际写的是线程亲和性；请求位超出进程亲和性时系统会拒绝（87） |
| `GetSystemCpuSetInformation` fallback | 一逻辑处理器 = 一 CpuSet；旧系统只有 1 个处理器组；AllFlags 恒 0；`Process` 与 `Flags` 仅校验不生效 |

### 8.3 日志

thunk 层不打运行时日志（与项目一致）。仅用编译期 `__WarningMessage__`。

---

## 9. 配置项设计

无新增配置项。行为受既有 `YY_Thunks_Target` 控制。

### 9.1 版本守卫（P0-1 之外的 R-005 修正）

```cpp
#if (YY_Thunks_Target < __WindowsNT10_10240)
```

**理由**：5 个 API 在 Windows 10.0.10240 的 `kernel32.dll` 与 `kernelbase.dll` 中均已导出（`APISet.txt` 记录为 `api-ms-win-core-processthreads-l1-1-3.dll`）。PR 现状用 `__WindowsNT10_14393` / `16299`，会让 Windows 10 RTM (10240) ~ 1511 (10586) 上仍然走 fallback，虽然功能可用但与"缺失时 fallback"的定位不符。

### 9.2 TLS 回调注册的守卫

TLS 回调必须**无条件注册**（不受 `YY_Thunks_Target` 影响），否则 `Target >= 10_10240` 的模块无法为新线程应用进程默认。

> 但 `Target >= 10_10240` 时所有 5 个 API 都转发原生，进程默认记录根本不会被写入
> （`CpuSetDefaultRecord.Mask` 恒为 0），回调会立即返回。**因此只需与 `__DEFINE_THUNK` 共用同一守卫**，
> 不需要额外放宽。这是本方案能保持最小侵入的关键。

---

## 10. 性能目标与关键路径

| 项 | 目标 |
| --- | --- |
| 堆分配 | 0 次（`GetSystemCpuSetInformation` 的 GLPIEx 重试除外） |
| `GetProcessDefaultCpuSets` | 1 次 64/128 位原子读（无系统调用）+ 1 次 `MapViewOfFile`（仅跨进程） |
| `SetProcessDefaultCpuSets` | Id 校验 + 1 次 64/128 位原子写（无系统调用） |
| `GetThreadSelectedCpuSets` | 1 次 `GetThreadGroupAffinity` |
| `SetThreadSelectedCpuSets` | 1 次 `SetThreadGroupAffinity` |
| TLS 回调（掩码 0） | 1 次 `GetYY_ThunksSharedData` 缓存读 + 1 次原子读 + 1 次比较 |
| TLS 回调（掩码非 0） | + 1 次 `GetThreadGroupAffinity` + 1 次 `SetThreadGroupAffinity` |
| `GetSystemCpuSetInformation` | 1 次 GLPIEx（或 1 次 `GetSystemInfo`） |
| 栈占用 | ≤ 8KB（GLPIEx 缓冲区） |

> **关键收益**：`SetProcessDefaultCpuSets` 从 v1.7 的「1 次 `SetProcessAffinityMask`」
> 变为「0 次系统调用」。对频繁调用进程默认的场景（如线程池预配置）显著更快。

---

## 11. 安全性与可靠性设计

| 威胁 / 风险 | 缓解 |
| --- | --- |
| `_uCpuSetIdCount` 极大导致越界读 | 只遍历 `_uCpuSetIdCount` 次 |
| `NULL` 输出指针 | 全部 `_Out_` 参数入口判空 |
| `NULL` 输入指针 + count > 0 | 返回 `ERROR_INVALID_PARAMETER`，不崩溃（与原生不同，安全优先） |
| 整数溢出 | 组号用 `ULONG` 计算后再截断为 `WORD`；`组号 × kCpuSetIdBitCount` 最大 `65535 × 64`（x64）需 `ULONG`，已满足 |
| 未初始化内存 | 所有结构体 `= {}` 初始化 |
| 拓扑查询失败 | 透传系统错误码，不伪造「不支持」 |
| 共享映射被恶意进程篡改 | 映射名含 PID，需同权限；即使被篡改，值也只用于 `SetThreadGroupAffinity`，会被系统校验拦截 |
| 原子操作 CAS 循环 | 记录只有 2 个指针大小，写侧仅一次 CAS 即成功（无竞争时）；读侧同长度，不会活锁 |
| TLS 回调内死锁 | 回调在 `THREAD_ATTACH` 路径上**只做缓存读**：`GetYY_ThunksSharedData()` 的惰性初始化已在 `DLL_PROCESS_ATTACH` 时预先完成（`(void)GetYY_ThunksSharedData();`），因此 `THREAD_ATTACH` 内不再触发 `CreateFileMappingW` / `MapViewOfFile` / `CloseHandle`。回调只用 `GetThreadGroupAffinity` / `SetThreadGroupAffinity`，均为无 loader lock 依赖的系统调用；不使用 `LoadLibrary`、不堆分配 |

---

## 12. 兼容性策略

### 12.1 平台兼容矩阵

| 平台 | Get/Set*CpuSets | GetSystemCpuSetInformation |
| --- | --- | --- |
| Windows 10 10240+ | 原生（thunk 不参与） | 原生 |
| Windows 8.1 / 8 / 7 | Fallback（亲和性） | Fallback（GLPIEx） |
| Windows Vista | Fallback（亲和性） | Fallback（GLPIEx） |
| Windows XP / 2003 | Fallback（亲和性） | Fallback（`GetSystemInfo`） |

### 12.2 已知语义差异（必须写入 `ThunksList.md`）

1. **维度错位**：CpuSet 选择与亲和性是正交维度，Fallback 用线程亲和性模拟 CpuSet 选择。
2. **跨进程 Id 不一致**：Fallback Id 为本地确定性编码（`组号 × kCpuSetIdBitCount + 位序`）；原生 Id 不透明。
3. **权限门槛**：`SetThreadSelectedCpuSets` fallback 写线程亲和性需要 `THREAD_SET_INFORMATION`，原生 `THREAD_SET_LIMITED_INFORMATION` 即可。`SetProcessDefaultCpuSets` fallback **只需能打开目标进程共享映射**，权限门槛低于原生（原生需 `PROCESS_SET_LIMITED_INFORMATION`）。
4. **多组支持受限**：受 `SetThreadGroupAffinity` 单组约束，`SetProcessDefaultCpuSets` 只保存一个组的掩码。Id 集合跨组时**以第一个 Id 所属组为准**，其它组 Id 丢弃（返回 `TRUE`）；`SetThreadSelectedCpuSets` 同理。原生完整支持多组。非法 Id（组号越界、位号在本机组内不存在）仍返回 `ERROR_CPU_SET_INVALID (813)`。
4a. **x86 的 Id 位宽就是 32（v1.12 说明）**：`kCpuSetIdBitCount = sizeof(KAFFINITY) * 8`，x86 上为 32。老系统上 32 位进程本来也用不到超过 32 个处理器，因此 Fallback 不对齐原生的 64 位编码。位号由 `Id % 位宽` 解码，天然落在 `[0, 32)`，不存在「超宽位号」需要特殊处理的情形。

4b. **组内处理器数量被缓存，热添加处理器后不刷新（v1.13）**：`ValidCpuSetMask` 内部按组号缓存 `GetActiveProcessorCount` 结果（`s_ProcessorCountCache[64]`）。若系统在运行期热添加处理器，新处理器的 CpuSet Id 在该进程内会被判为非法，直到进程重启。旧系统本来完全没有 CpuSet 支持，该取舍可接受。
5. **`AllFlags` 恒 0**。
6. **「继承态」不可区分**：原生用 `GetThreadSelectedCpuSets` 返回 `n=0` 表达「该线程无自有选择、跟随进程默认」。Fallback 中若线程掩码被 TLS 回调设为进程默认的子集，读回会返回实际 Id 而非 `n=0`。**两者描述的现实等价**（都是「该线程只跑在这些处理器上」），用户已确认可接受。
7. **`_hProcess` 不影响集合与长度**（`GetSystemCpuSetInformation`）；但仍会校验句柄有效性。
8. **`_uFlags` 被忽略**（仅校验 `!= 0` 时报错）。
9. **`Set*(h, NULL, n>0)`**：原生崩溃，Fallback 返回 `ERROR_INVALID_PARAMETER`。
10. **`GetSystemCpuSetInformation(NULL, cbSize>0, ...)`**：原生 `ERROR_NOACCESS(998)` + `len=0`；Fallback `ERROR_INSUFFICIENT_BUFFER(122)` + 回填长度。
11. **请求的 Id 掩码超出进程亲和性**：原生 `TRUE`；Fallback 由系统返回 `ERROR_INVALID_PARAMETER(87)`。**CpuSet 优先级低于进程 Affinity**（微软文档），不生效符合预期，用户已裁决不额外处理。
12. **跨进程 `SetProcessDefaultCpuSets`**：按目标进程 PID 打开它的 `YY_ThunksSharedData` 映射。若目标进程未加载 YY-Thunks（或与本进程位数不同），返回 `ERROR_CALL_NOT_IMPLEMENTED(120)`。
12a. **成功路径不修改 `LastError`（v1.12 实测）**：原生 `Get*CpuSetSets` / `Set*CpuSetSets` / `SetProcessDefaultCpuSets` 成功时都不触碰 `LastError`（预置 12345 保持不变）。Fallback 内部会调用 `GetActiveProcessorCount`（成功时置 122）、`CreateFileMappingW`（成功时置 0）、`GetLogicalProcessorInformationEx` 等会污染 `LastError` 的 API，因此 5 个 thunk 统一在入口保存、成功出口还原。失败路径仍透出系统错误码。
13. **`CoreIndex` 数值**：Fallback 为紧凑序号；原生为物理核 id，数值不等（语义「同核共享」一致）。
14. **`GetSystemCpuSetInformation` 的拓扑查询失败**：`GetLogicalProcessorInformationEx` 在参数合法时只会返回 `ERROR_INSUFFICIENT_BUFFER`，因此该失败路径实际不可达；唯一理论失败（XP/Vista fallback 的 `HeapAlloc`）**原样透传** `ERROR_NOT_ENOUGH_MEMORY`，不伪造 `ERROR_CALL_NOT_IMPLEMENTED`。
15. **进程默认记录的生命周期**：记录存放在 `YY_ThunksSharedData` 的匿名共享映射中，随进程存活。若所有 YY-Thunks 模块都被 `FreeLibrary`，映射仍由首个创建者持有（既有行为，非本方案引入）。
16. **`DisableThreadLibraryCalls` 不生效**：本方案强制生成 TLS 段。按项目已在 [api-ms-win-core-libraryloader.hpp:1272](../../../src/Thunks/api-ms-win-core-libraryloader.hpp) 记录的行为，Win8.1+ 该 API 恒返回 `TRUE`，但 DLL 存在 TLS 时 `DLL_THREAD_ATTACH` 仍会发送。用户已确认可接受。对本方案而言这是**必要条件**（否则新线程无法继承进程默认）。
17. **一次性标记可能误跳过每模块的首个新线程**：补发是 **CRT 的内部行为**，是否发生取决于链接的 CRT（版本、静态/动态、本项目的 `TlsMode`），不可假设。若当前 CRT 不补发，则 `DLL_PROCESS_ATTACH` 写入的线程标记会由第一个真实 `THREAD_ATTACH` 消费，导致该线程不继承进程默认。影响：每模块最多 1 个线程；静态库与 XP 场景不存在（回调收不到 `PROCESS_ATTACH`）。选择该取舍是为了杜绝「标记永不清零 + 线程 ID 复用」的持续误判（详见 §3.6）。

> **v1.8 已消除的差异**（v1.7 及更早版本存在）：
> - ~~线程 CpuSet 落在进程默认之外返回 `ERROR_CALL_NOT_IMPLEMENTED(120)`~~ → 现在支持
> - ~~进程默认会立即限制所有已存在线程~~ → 现在只影响新线程（与原生一致）
> - ~~无法区分「未设置」与「设置为全部处理器」~~ → 现在用「掩码 0 = 未设置」精确区分
> - ~~跨进程线程受限~~ → 现在完全支持

### 12.3 跨 thunk 调用的守卫关系（已修正）

`__DEFINE_THUNK` 的声明（`__DEFINE_THUNK_EXTERN_PREFIX`）与实现（`__DEFINE_THUNK_IMP_PREFIX`）共用**同一套 `#if` 守卫**，因此二者是互补关系而非可能存在真空区间：

| 场景 | 结果 |
| --- | --- |
| `YY_Thunks_Target < 6_1` | 被调用方 thunk 参与编译，`::Api()` 由 YY-Thunks 接管 |
| `YY_Thunks_Target >= 6_1` | 被调用方 thunk 不参与编译，但此时最低系统即 Win7/2008 R2，该 API 由系统真实提供，`::Api()` 是有效静态导入 |

**结论**：`< __WindowsNT6_1` 的守卫区间被 `< __WindowsNT10_10240` **完全包含**，可直接 `::XXX()` 调用，不存在 `Target = 6_1/6_2/6_3` 时退化为「缺少导出」的静态导入的情形。

| 调用方 thunk | 守卫 | 被调用方 thunk | 被调用方守卫 | 可直接调用 |
| --- | --- | --- | --- | --- |
| `GetThreadSelectedCpuSets` | `< 10_10240` | `GetThreadGroupAffinity` | `< 6_1` | **是** |
| `SetThreadSelectedCpuSets` | `< 10_10240` | `SetThreadGroupAffinity` | `< 6_1` | **是** |
| `GetThreadSelectedCpuSets` | `< 10_10240` | `GetActiveProcessorGroupCount` | `< 6_1` | **是** |
| `GetThreadSelectedCpuSets` | `< 10_10240` | `GetActiveProcessorCount` | `< 6_1` | **是** |
| `GetSystemCpuSetInformation` | `< 10_10240` | `GetLogicalProcessorInformationEx` | `< 6_1` | **是** |
| TLS 回调 | `< 10_10240` | `GetThreadGroupAffinity` | `< 6_1` | **是** |
| TLS 回调 | `< 10_10240` | `SetThreadGroupAffinity` | `< 6_1` | **是** |
| 跨进程映射 | `< 10_10240` | `GetProcessId` | 无 thunk（XP+ 原生） | 是 |
| 跨进程映射 | `< 10_10240` | `OpenFileMappingW` / `MapViewOfFile` / `UnmapViewOfFile` | 无 thunk（XP+ 原生） | 是 |
| `ValidCpuSetMask` | `< 10_10240` | `GetActiveProcessorCount` | `< 6_1` | **是**（XP/Vista 退化为只认组 0） |
| `GetThreadSelectedCpuSets` | `< 10_10240` | `GetProcessAffinityMask` | 无 thunk（XP+ 原生） | 是 |
| `GetSystemCpuSetInformation` | `< 10_10240` | `HeapAlloc` / `HeapFree` | 无 thunk（XP+ 原生） | 是 |

> **`SetThreadSelectedCpuSets` 清除路径**：`0c48283` 后本项目 `SetThreadGroupAffinity` 的 fallback
> 已能正确处理 `Mask = 0`（取所属进程亲和性掩码，支持跨进程），因此清除路径可直接透传 `{Group=0, Mask=0}`。

> **修正记录（v1.3）**：v1.2 曾误判为「必须动态解析」，并据此引入 `TryGetKernel32Proc`。该实现用 `GetProcAddress` 只能看到 kernel32 的**真实导出**，看不到 YY-Thunks 提供的 fallback 实现，导致 `Target < 6_1`（XP/2003/Vista/2008）时 `GetThreadGroupAffinity` / `SetThreadGroupAffinity` / `GetLogicalProcessorInformationEx` 明明已有可用 thunk 却被误判为「系统不支持」。已删除全部动态解析，改为直接 `::XXX()` 调用。

---

## 13. 命名规范与目录结构约定

### 13.1 文件布局

| 文件 | 变更 |
| --- | --- |
| `src/Thunks/api-ms-win-core-processthreads.hpp` | 重写 fallback 辅助段 + 5 个 thunk + TLS 回调 |
| `src/Thunks/YY_Thunks.h` | `YY_ThunksSharedData` 追加进程默认记录字段 |
| `ThunksList.md` | 更新 5 条 |
| `src/YY-Thunks.UnitTest/api-ms-win-core-processthreads.UnitTest.cpp` | 调整 + 新增用例 |
| `ARCHITECTURE.md` | 技术债 TD-007 / TD-011 / TD-012 收口，新增 ADR-005 / ADR-006 / ADR-007 与 TD-006 / TD-008~TD-012 |

### 13.2 命名约定（对齐 `C++编码风格约定.md`）

| 类别 | 规范 | 示例 |
| --- | --- | --- |
| 常量 | `k` 前缀 + 大驼峰 | `kCpuSetIdBitCount` |
| 结构体 | 大驼峰，无前缀 | `GROUP_AFFINITY`（复用系统类型） |
| 函数 | 大驼峰，`static` | `TryGroupMaskFromCpuSetIds` |
| 参数 | `_` 前缀 + 匈牙利 | `_puCpuSetIds` |
| 局部变量 | `_` 前缀 | `_uCpuSetIdCount` |
| 匿名 namespace | **禁用**，改用 `static` | — |

---

## 14. 未决策点与验证计划

### 14.1 已决策

| 编号 | 决策 | 依据 |
| --- | --- | --- |
| D-01 | 两阶段查询严格对齐原生 | 用户裁决 + 实测矩阵 |
| **D-02** | **`ERROR_CALL_NOT_IMPLEMENTED` 只剩跨 CPU 体系一处（v1.12 修订）** | v1.12：跨位数访问因记录宽度与 `KAFFINITY` 位宽都不同而无法等价表达，读写都拒绝。其余场景（请求位超出亲和性、拓扑查询失败）仍不产生该错误码 |
| D-03 | 位序有效性由 `Fallback::ValidCpuSetMask(_uGroup)` 自行判定，返回 `ERROR_CPU_SET_INVALID (813)` | 实测 `Set*AffinityMask` 返回 87 而非 813（§3.10） |
| D-04 | `_hProcess` 不影响集合与长度，但必须校验句柄有效性（`GetProcessId`） | 实测（无效句柄 6 / 权限不足 5） |
| D-05 | `AllFlags` 恒 0 | 实测（ALLOCATED 恒 0） |
| D-06 | ~~保留动态解析~~ **已推翻** | v1.3 修正：`__DEFINE_THUNK` 声明与实现共用同一 `#if`，守卫区间互补而非存在真空 |
| D-07 | 版本守卫统一 `< 10_10240` | `APISet.txt` |
| **D-08** | **`SetProcessDefaultCpuSets` 只记录状态到 `YY_ThunksSharedData`，不改变任何现有线程，也不改变进程亲和性** | 用户实测：原生 `SetProcessDefaultCpuSets` 不影响已存在线程（1 分钟后线程会分回其它处理器，属调度器瞬时现象）。v1.8 核心架构决策 |
| **D-09** | **新线程由 TLS 回调（`DLL_THREAD_ATTACH`）延迟应用进程默认** | 用户提案；与原生「只影响此后新建线程」同构 |
| **D-10** | **掩码 0 表示「未设置 / 已清除」，`GetProcessDefaultCpuSets` 返回 `n = 0`** | 用户裁决：这就是系统行为；掩码 0 是天然哨兵，无需额外 generation |
| **D-11** | **「未设置自有选择」= 线程掩码等于所属进程的亲和性掩码（v1.12 修正）** | 用户裁决：线程亲和性不可能大于进程亲和性，最大值就是进程亲和性。v1.11 的 `Mask == 全 F` 判据在非满配机器上恒失效 |
| **D-12** | **清除用 `{Group=0, Mask=0}` 透传 `SetThreadGroupAffinity`，由系统重置** | 用户实测 + 提交 `0c48283` 已实现该 fallback |
| **D-13** | **不做 TLS 去重，采用读-比较-跳过处理多模块重复回调** | 用户裁决：不引入 TLS 槽位 |
| **D-14** | **进程亲和性不足时不做任何补偿，透出系统的 `87`** | 用户裁决：微软文档明确 CpuSet 优先级低于进程 Affinity，不生效符合预期 |
| **D-15** | **进程默认记录只存「一个组号 + 一个掩码」，不存多组数组；跨组 Id 集合以第一个 Id 所属组为准，其它组丢弃（不报错）** | 用户裁决：受 `SetThreadGroupAffinity` 单组约束，多组数组是死数据；跨组时默默用第一组，只有真非法 Id 才报 `813` |
| **D-16** | **进程默认记录用 union 补齐到 2 个指针大小，整体原子读写** | 用户指出「写入应该也需要考虑原子性」；`{组号, 掩码}` 只有 6/10 字节，一个 CAS 就能整体替换，无需 seqlock |
| **D-17** | **用「线程 ID + 一次性标记」识别 CRT 内部补发的伪 `THREAD_ATTACH`；标记在任一 `THREAD_ATTACH` 到达时无条件清零** | 用户澄清：补发是 **CRT 内部行为**（不是加载器），是否存在取决于 CRT 版本与 `TlsMode`，不可假设。用户指出：① 模块存在 TLS 时 `DisableThreadLibraryCalls` 失效（项目代码已记录）；② 不识别会导致重入加载时改掉加载线程亲和性。一次性标记把最坏情况压缩为「每模块最多误跳过 1 个线程」，杜绝标记永不清零 + TID 复用的持续误判 |
| **D-19** | **位计数统一使用 `internal::BitsCount`，不自带本地实现** | 用户裁决：「必需使用 `internal::BitsCount`，后面我会统一处理下 `internal::BitsCount` 的兼容性问题，先记录问题」。其 POPCNT 指令集依赖属既有问题（TD-006），不在本 feature 范围内 |
| **D-20** | **`GetProcessDefaultCpuSets(NULL, ...)` 返回 `FALSE + 6`，不把 `NULL` 当归前进程** | 审查实测：原生 `NULL` → `FALSE + err=6`；`GetCurrentProcess()` → `TRUE`。与 §3.3 的 Set 侧一致 |
| **D-18** | **`LoadCpuSetDefault` 直接返回 `CpuSetDefaultRecord`，不用输出参数** | 用户指出：参数更简单 |
| **D-21** | **跨 CPU 体系（x86↔x64）读写都拒绝，`ERROR_CALL_NOT_IMPLEMENTED`，由「映射名不可达」实现** | 用户裁决：「跨架构读写都拒绝，先简化。32 位进程 CPU 宽度就按指针长度来」。记录宽度、原子操作宽度、`KAFFINITY` 位宽全不同，无法等价表达。v1.12 实现改为「只尝试本进程位宽对应的架构族」（64 位试 `_amd64`/`_arm64`，32 位试 `_x86`/`_arm`），跨位数天然打不开对方映射，**删除 `IsSameProcessMachine` 与全部 `IsWow64Process` 探测** |
| **D-22** | **删除固定绝对偏移，记录恢复为 `YY_ThunksSharedData` 成员 + 对齐断言** | 用户裁决：「不要整 `kCpuSetStateOffset` 这种，因为 `SharedData` 的 ABI 是稳定的，只需要硬编码现状就行」。既然跨架构已拒绝，同架构两边算出的地址天然一致。对齐用 `static_assert(offset % (2 * sizeof(void*)) == 0)` 兜住 x64 的 16 字节要求，不加 `align(16)` |
| **D-23** | **`kCpuSetIdBitCount` 保持单一常量 = `sizeof(KAFFINITY) * 8`（x86 32 / x64 64）** | 32 位进程本来用不到超过 32 个处理器，Id 编码位宽与掩码容量在 Fallback 里天然同值。曾误拆为「恒 64 + 掩码容量」，用户指出后撤回 |
| **D-24** | **位号由 `Id % 位宽` 解码，天然落在位宽内，无需「超宽位号」分支** | 与 D-23 同源。跨组 Id 仍丢弃不报错 |
| **D-25** | **`ValidCpuSetMask` 用 `GetActiveProcessorCount`，LastError 由调用它的 thunk 保存还原** | 用户手写实现简化成 3 行：`GetActiveProcessorCount(_uGroup)` + 位宽夹紧。实测该 API 成功时把 LastError 置为 122，而原生 CpuSet API 成功时不修改 LastError，故各 thunk 在入口存、成功出口还原 |
| **D-26** | **`GetSystemCpuSetInformation` 按 `GroupCount` 全枚举，`CoreIndex` 按组独立计数** | 用户裁决：「`GetSystemCpuSetInformation` 确实得支持多组」。否则与 Set/Get 支持多组自相矛盾 |
| **D-27** | **跨进程访问收敛为 `GetCpuSetDefault` / `SetCpuSetDefault`，映射生命周期限制在函数内，且直接接收进程句柄** | 用户指定命名并要求改为传句柄：`GetProcessDefaultCpuSets` 本来就有 `_hProcess`，再 `GetProcessId`+`OpenProcess` 反推是多余的系统调用。同时修复 v1.11 的 `MapViewOfFile` 后从不 `UnmapViewOfFile` 导致的每次调用 8KB 地址空间泄漏 |
| **D-28** | **`YY_ThunksCpuSetDefaultRecord` 更名为 `YY_ThunksCpuSetRecord`；`StoreCpuSetDefault` 接收结构体引用而非分离字段** | 用户手写改动。记录不再只承载「进程默认」，未来可能复用于线程侧，去掉 `Default` 更准确；写入接收整体结构体可避免调用方拼出 `{Mask!=0, Group=任意}` 的非法组合 |
| **D-29** | **5 个 thunk 统一在入口 `_lStatus = GetLastError()`、成功出口 `SetLastError(_lStatus)`** | 实测原生 `SetProcessDefaultCpuSets` / `GetProcessDefaultCpuSets` 成功路径不修改 LastError（预置 12345 保持不变）。Fallback 内部会调用 `GetActiveProcessorCount` / `OpenFileMappingW` / `MapViewOfFile` 等会污染 LastError 的 API，必须由外层还原 |
| **D-30** | **`ValidCpuSetMask` 内部按组号缓存处理器数量（`g_ProcessorCountCache[64]`），缓存值 = 数量 + 1，`0` = 未查询；`TryGroupMaskFromCpuSetIds` 不再自建记忆化** | 用户裁决：「早期的 Windows 系统最多支持 64 组处理器，所以完全可以 `ValidCpuSetMask` 内部添加缓存」。`0` 个处理器是合法结果（该组不存在），不能当哨兵，故存「数量 + 1」。`BYTE` 定长写入无需 CAS。已知取舍：热添加处理器后缓存不刷新，重启进程才生效 |
| **D-31** | **`kMaxProcessorGroupCount = 64` 提为具名常量，同时约束 `g_ProcessorCountCache` 与 `_uGroupCoreIndex`** | 两处原本各写 `64` 字面量，含义相同（Windows 组数内核上限）却无关联；提成常量后 `GetSystemCpuSetInformation` 两遍循环的上界与缓存容量天然一致 |
| **D-32** | **删除 CpuSet 相关代码的匿名 `namespace`，改回 `static`** | `C++编码风格约定.md` §3.1.1：「外部不可见的变量、函数等统一使用 `static` 修饰，不要使用匿名空间」 |
| **D-33** | **`ValidCpuSetMask` 的 `_uCount` 必须可写，缓存用 `DWORD` + `UINT32_MAX` 失败哨兵；不引入测试钩子** | 冷启动时缓存为空，若 `_uCount` 为 `const`，`(1 << 0) - 1 == 0` 会被误判为组不存在，导致进程内首个 CpuSet 调用必然失败（P0）。修复方式为可写变量 + 回填。用户裁决不为此新增 `YY_Thunks_ResetProcessorCountCacheForTest` 之类测试钩子，保持实现面最小；该分支已用 `/InIsolation` 隔离单跑验证 |
| **D-34** | **CpuSet 记录原子操作必须覆盖 Group；x86 用 `Value64` 整体 CAS，静态回退实例 16 字节对齐；所有 CpuSet thunk 保持 LastError 契约** | 审查发现 x86 仅操作 `Raw[0]` 会死循环/丢 Group，x64 静态回退实例仅 8 对齐会触发 `cmpxchg16b` #GP，原生 API 成功时不改 LastError 而内部调用会污染。见 v1.15 |

### 14.2 待验证

| 编号 | 待验证项 | 验证方式 |
| --- | --- | --- |
| V-01 | 清除后 `GetProcessDefaultCpuSets` 是否读回 `n = 0` | 单元测试 |
| V-02 | 「从未设置」时是否返回 `n = 0`（而非全部处理器） | 单元测试（在首次 Set 之前调用） |
| V-03 | 位序超出本机处理器是否返回 `ERROR_CPU_SET_INVALID (813)` | 单元测试（构造 `Id = dwNumberOfProcessors`） |
| V-04 | `GetSystemCpuSetInformation` 记录遍历是否正确 | 单元测试（校验 `Size` 前进） |
| V-05 | x86 与 x64 编译通过 | `msbuild -p:Platform=x86` 与 `x64` 构建。**ARM64 需先确认工具链可用**（`src/Thunks/YY_Thunks.h` 的 `__WindowsMinTarget` 对 ARM64 有独立约束），不可用时登记为「由 CI 验证」 |
| V-06 | 无效 `_hProcess` 是否返回 `6`、仅 `SYNCHRONIZE` 是否返回 `5` | 单元测试 + 原生实测对照 |
| V-07 | `_uFlags` 是否先于 `_hProcess` 校验（返回 `87` 而非 `6`） | 单元测试 |
| V-08 | `NULL` 句柄 + 非法 Id 是否优先报 `813` | 单元测试 |
| **V-09** | **新建线程是否在 `DLL_THREAD_ATTACH` 后自动继承进程默认** | 单元测试（创建线程 → 等 `THREAD_ATTACH` 完成 → 读线程掩码） |
| **V-10** | **`SetProcessDefaultCpuSets` 后，已存在线程的掩码是否保持不变** | 单元测试（对比调用前后 `GetThreadGroupAffinity`） |
| **V-11** | **伪 `THREAD_ATTACH` 的实际行为** | 分两步：① 在回调内用计数器统计 `THREAD_ATTACH` 的实际到达次数与 TID，**先确认「伪 ATTACH 是否真的到来」**；② 再断言跳过行为。只做②会因前提不成立而空转通过 |
| **V-12** | **多模块重复回调只实际写入一次** | 单元测试（统计 `SetThreadGroupAffinity` 调用次数，或验证最终掩码正确） |
| **V-13** | **跨进程 `SetProcessDefaultCpuSets` 能否写入目标进程映射** | 单元测试（`CREATE_SUSPENDED` 子进程）。需覆盖同位数与跨位数（WOW64）两种目标 |
| **V-14** | **线程选择落在进程默认之外是否成功** | 单元测试（进程默认 `{CPU0}` + 线程 `{CPU4}`） |
| **V-15** | **`GetSystemCpuSetInformation` 的拓扑查询失败路径是否透传系统错误码** | 无法直接构造，代码审查确认无 `SetLastError(120)` |
| **V-16** | **`DllMain(DLL_PROCESS_ATTACH)` 期间创建的新线程能正常继承进程默认** | 单元测试（在测试 DLL 的 `DllMain` 内 `CreateThread`，检查新线程掩码） |
| **V-17** | **跨组 Id 集合是否只取第一组并返回 TRUE** | 单元测试（构造两个不同组的合法 Id，验证记录的组号 = 第一个 Id 的组，且返回 `TRUE`） |
| **V-18** | **重入加载时加载线程的亲和性不被改动** | 单元测试：设进程默认后，在 `DllMain(PROCESS_ATTACH)` 内重入 `LoadLibrary`，检查加载线程掩码保持原值 |
| **V-19** | **跨组集合中若含非法 Id 是否仍返回 `813`** | 单元测试（第一组合法 + 第二组位序越界，验证返回 `813`） |
| **V-20** | **x86 上 `SetProcessDefaultCpuSets` 写入后能读回同一 Id** | 单元测试：x86 平台 `Set({Id})` → `Get` 读回同一 Id。直接覆盖 x86 位打包正确性（P0-1 回归） |
| **V-21** | **x64 上 `SetProcessDefaultCpuSets` 写入后能读回同一 Id** | 单元测试：x64 平台同 V-20，覆盖 128 位 CAS 路径 |
| **V-22** | **`internal::BitsCount` 在 CpuSet 各调用点上的结果正确** | 单元测试（对 0、单 bit、全 1、随机掩码与参考实现对照）。指令集兼容性由 TD-006 统一处理，本 feature 不单独验证 |
| **V-23** | **`GetProcessDefaultCpuSets(NULL, ...)` 返回 `FALSE + 6`** | 单元测试（P0-3 回归） |

---

## 15. 变更历史

| 版本 | 日期 | 变更说明 | 作者 |
| --- | --- | --- | --- |
| v1.0 | 2026-11-05 | 首次创建。基于用户裁决的 4 个设计决策与实机验证结果编写。 | SDD Agent |
| v1.1 | 2026-11-05 | 修正 §3.7 / §5.3 / §8.1 / §12.2 / §14：实测证明 `Set*AffinityMask` 自带掩码位校验（越界位与掩码 0 均返回 87），因此移除 `kErrorInvalidCpuSet` 常量与「自行枚举拓扑校验 Id」的设计，改为委托系统调用。用户在第 6 步前提出「Fallback 后的系统的 API 不会检查吗」，该质疑直接避免了冗余实现。 | SDD Agent |
| v1.2 | 2026-11-05 | 按 [REVIEW-IMPLEMENTATION](../review/REVIEW-IMPLEMENTATION-2026-11-05-20-24-36.md) 修订：§3.5 的 `_uFlags` 从「过滤器位」更正为「保留字段，必须为 0」（实测非 0 一律 `87`）；补 `CoreIndex` 数值语义差异（fallback 紧凑序号 vs 原生物理核 id）、`SchedulingClass` / `AllocationTag`；§8.1 补 `998` / `6` / 子集校验三组偏差；§12.2 补 4 条已知差异。 | SDD Agent |
| v1.3 | 2026-11-06 | 推翻 v1.2 的「必须动态解析」结论并重写 §12.3：`__DEFINE_THUNK` 的声明与实现共用同一 `#if` 守卫，区间互补而非存在真空，`< 6_1` 被 `< 10_10240` 完全包含，可直接 `::` 调用。删除 `TryGetKernel32Proc` 与 3 个 `PFN_*` 别名（§2、§3.5、§3.6）。用户提出「你怎么还没删除 `TryGetKernel32Proc` 这种代码」，该质疑暴露了原设计的 P0 缺陷：`GetProcAddress` 看不到本项目的 fallback 实现，导致 XP~2008 上 3 个 CpuSet API 误判为系统不支持。 | SDD Agent |
| v1.4 | 2026-11-06 | 按 [REVIEW-IMPLEMENTATION-2026-11-06-16-58-49](../review/REVIEW-IMPLEMENTATION-2026-11-06-16-58-49.md) 复审结论补充 §12.2 第 13 条「错误码优先级」：原生在 `Set*CpuSets` 中先校验 Id 再校验句柄，Fallback 相反，已附实测对照表。§12.3 的「守卫互补」论证经审查智能体链接期实验双向实证（`6_1` 档导入 kernel32、`5_2_SP1` 档绑定本地 thunk）。 | SDD Agent |
| v1.5 | 2026-11-06 | 用户在 v1.4 后连续追问暴露出四类偏离，全部按原生重新实测修正：**（1）错误码**——原生对任意非本机 CpuSet Id 只返回 `ERROR_CPU_SET_INVALID(813)`，不区分跨组/位序越界；`SetThreadGroupAffinity` 对越界位不报错反而静默放宽进程亲和性，故不能委托 `Set*AffinityMask` 校验（推翻 v1.1 结论），改由新增 `Fallback::ValidCpuSetMask()` 判定。v1.1 的「该错误码在 SDK 中未定义」也错——正确宏名是 `ERROR_CPU_SET_INVALID`，SDK 10 已定义，直接使用、不做 `#ifndef` 兜底。**（2）校验顺序**——原生先校验 Id 再解析句柄，已同步（推翻 v1.4 第 13 条）。**（3）`_hProcess`**——原生虽不裁剪集合，但对无效句柄返回 `6`、仅 `SYNCHRONIZE` 权限返回 `5`，改用 `GetProcessId` 校验（推翻 v1.2「完全忽略」）。**（4）`NULL` 句柄**——`Set*(NULL, ...)` 不归一化，显式返回 `ERROR_INVALID_HANDLE(6)`。同步重写 §3.1 ~ §3.5、§3.7、§5.3、§8.1、§12.2、§14。 | SDD Agent |
| v1.6 | 2026-11-09 | **跨进程支持回归**：用户质疑「为什么 SetThreadSelectedCpuSets 无法跨进程设置」，实测证明原生完全支持。原 v1.5 及更早版本的 `ERROR_CALL_NOT_IMPLEMENTED(120)` 跨进程限制是**我自行添加的错误约束**，已删除。新增 `Fallback::TryGetProcessAffinityMaskById()` 按目标进程 id 取掩码。唯一保留的 120 缩小为「请求位超出**目标进程**亲和性」。新增 2 条跨进程单测（共 62 条）。 | SDD Agent |
| v1.7 | 2026-11-09 | **组合语义实测与降级确认**：实测证明原生中「进程默认 CpuSet」只是**新线程的默认选择，不是硬性允许范围**。fallback 把进程默认映射成进程亲和性（硬约束），故无法表达，只能返回 `120`。新增单测 `线程CpuSet落在进程默认之外_返回未实现且保留进程默认`（共 63 条）。同时更正一处实现黑历史：`SetThreadSelectedCpuSets` 曾出现 `Mask &= _uProcessMask` 的静默截断与 `GetCurrentThread() == GetCurrentThread()` 死分支，已重写为完整实现并补上清除路径。 | SDD Agent |
| **v1.8** | **2026-11-11** | **架构级方案变更（用户提出并裁决）**：从「进程默认映射为进程亲和性」改为「进程默认只记录状态 + TLS 回调延迟应用」。核心收益：① 消除 TD-011/TD-012/TD-016 三个技术债；② 线程 CpuSet 可落在进程默认之外；③ 精确区分「未设置」与「设置为全部」；④ `SetProcessDefaultCpuSets` 不再篡改进程亲和性、不影响已存在线程（与原生一致）。**用户三轮复审后修正五点**：**a)** 受 `SetThreadGroupAffinity` 单组约束，删除 `CpuSetDefaultGroups[64]` 多组数组，改为「单个组号 + 单个掩码」（D-15）；用户进一步裁决跨组时不报错，改为「默默使用第一组，其它组丢弃，但全部 Id 仍需校验有效性」；**b)** 用户指出「写入应该也需要考虑原子性」，且记录只有 2 个指针大小 → 改用 union 补齐 + 一次 64/128 位 CAS 整体读写，不使用 seqlock（D-16）；用户进一步要求 `LoadCpuSetDefault` 直接返回结构体（D-18）；**c)** 用户指出线程 ID 复用风险，且进一步纠正了三点事实：① 模块存在 TLS 时 `DisableThreadLibraryCalls` 失效（项目代码已记录）；② 伪 `THREAD_ATTACH` 是加载器内部伪造的，不受该 API 影响，必然到来；③ 不识别会导致重入加载时改掉加载线程亲和性 → 最终采用「线程 ID + 消费式清零」（D-17）；**d)** 用户追问「拓扑枚举失败具体是什么」→ 该分支实际不可达，改写成 `120` 会伪造原生不产生的错误码，已改为透传系统错误码，`ERROR_CALL_NOT_IMPLEMENTED` 从 CpuSet 系列**完全消除**（D-02）；**e)** 提交 `0c48283` 修复 `SetThreadGroupAffinity` 对 `Mask=0` 的处理，使清除路径可透传。重写 §1、§2、§3（全部）、§4、§5、§6、§7、§8、§9.2、§10、§11、§12.2、§12.3、§13、§14。删除 `TryGetProcessAffinityMaskById`。 | SDD Agent |
| **v1.9** | **2026-11-11** | **按 AI 技术审查（review-protocol-v1）修订**，结论「需修复后复审」。修复 3 个 P0 + 8 个 P1：**P0-1** x86 位打包错误——`union {WORD, KAFFINITY}` 的 `Mask` 因 4 字节对齐落在 `Raw[1]`，原 CAS 只处理 `Raw[0]` 导致掩码永不落盘；改为显式位打包（x86: `Raw[0] = (Mask<<16)|Group`；x64: 跨 `Raw[0]`/`Raw[1]` 用 cmpxchg16b），并新增 V-20/V-21 回归。**P0-2** 「加载器补发伪 `THREAD_ATTACH`」前提经审查实测不成立（Win11 动态/隐式加载均只收到 `PROCESS_ATTACH`），原引用的 `libraryloader.hpp:1272` 被误用；改为「一次性标记 + 无条件清零」，最坏情况压缩为「每模块最多误跳过 1 个线程」，并新增 §12.2 第 17 条。**P0-3** `GetProcessDefaultCpuSets(NULL)` 原生返回 `FALSE+6` 而非成功；修正 §3.2 参数语义与返回表，新增 V-23。**P1-4** `_interlockedcompareexchange128` → `InterlockedCompareExchange128`（大写、无前缀）。**P1-5** 位计数改用自带 `CpuSetBitsCount`（SWAR，无 POPCNT 依赖），新增 V-22。**P1-6** §11 如实描述 loader lock：`GetYY_ThunksSharedData()` 初始化前移到 `PROCESS_ATTACH`。**P1-7** `OpenSharedDataForProcess` 补架构后缀参数（WOW64）。**P1-8** 硬编码 `64` 全部改为 `kCpuSetIdBitCount`。**P1-9** V-05 降级为 x86/x64 本地 + ARM64 由 CI。**P1-10** 清理不存在的 `TD-016` 引用。**P1-11** 重写 V-11 为两阶段验证。新增 D-19（`CpuSetBitsCount`）、D-20（`NULL` 句柄语义）。 | SDD Agent |
| **v1.10** | **2026-11-11** | **按用户两点裁决修订**：① **位计数改回 `internal::BitsCount`**（D-19 反转）：用户明确「必需使用 `internal::BitsCount`，后面我会统一处理下 `internal::BitsCount` 的兼容性问题，先记录问题」。删除自带的 `CpuSetBitsCount`（SWAR）实现与 §2.1 条目，各调用点改回 `internal::BitsCount`；POPCNT 指令集依赖保留为 TD-006，由用户后续统一补 CPUID 分派。同步撤销 TESTPLAN TP-B-05（产物无 POPCNT）。② **纠正伪 `THREAD_ATTACH` 的补发者**（D-17 修正）：用户澄清「我没说加载器补发 THREAD_ATTACH，我是说这个补发是 CRT 代码内部做的」。补发是 **CRT 内部行为**（不是加载器），因此是否存在取决于链接的 CRT 版本与静态/动态链接方式，而非 Windows 版本。§3.6、§12.2 第 17 条、ARCHITECTURE ADR-007 与「加载器伪 ATTACH 契约」同步更正。 | SDD Agent |
| **v1.11** | **2026-11-11** | **按用户两点裁决简化与修复**：① **删除 `PackCpuSetDefault` / `UnpackCpuSetDefault` 全部位打包逻辑**（用户：「`CpuSetDefaultRecord` 结构体里的 `Mask` 与 `Group` 颠倒下不就可以了？」）。字段顺序改为 `Mask` 在前、`Group` 在后，靠自然对齐让两者落在同一原子单元（x86 `Mask`@0 + `Group`@4 = 8 字节；x64 `Mask`@0 + `Group`@8 = 16 字节），一次 CAS 整体读写，`Value.Mask` / `Value.Group` 直接使用。v1.8 的位打包是字段顺序选错后的无谓补救。② **修复跨 CPU 体系的地址错算**（用户：「`OpenSharedDataForProcess` 可能跨 CPU 体系，比如 32 位进程打开 64 位进程，此时结构体偏移应该是不同的」）。记录从 `YY_ThunksSharedData` 成员改为共享映射的**固定绝对偏移** `YY_THUNKS_CPUSET_DEFAULT_OFFSET (0x1000)`，两边算出同一地址、不依赖结构体布局。新增 `Fallback::TryGetTargetCpuSetRecord` 统一收敛「取目标进程记录」；跨位数（x86↔x64）因 `KAFFINITY` 宽度与记录宽度均不同，明确返回 `ERROR_CALL_NOT_IMPLEMENTED(120)`。本地后备 `s_DefaultSharedData` 改为带 0x1100 尾部空间的联合体，保证后备路径访问 `+0x1000` 不越界。同步修复 x86 上 `Mask << 16` 高 16 位被截断导致只剩 16 个处理器位的 P0 缺陷（该缺陷由位打包引入，随位打包一并消失）。 | SDD Agent |
| **v1.12** | **2026-11-18** | **跨架构简化 + 多组支持 + 三项缺陷修复**（详见 [change-002](../changes/change-002-cross-arch-reject-and-multigroup.md)）。**简化**：① 用户裁决「跨架构读写都拒绝，先简化问题」→ 跨 CPU 体系（x86↔x64）读写都返回 `ERROR_CALL_NOT_IMPLEMENTED`，且拒绝提前到打开映射之前（D-21）；② **删除 `YY_THUNKS_CPUSET_DEFAULT_OFFSET (0x1000)` 与 `TryGetTargetCpuSetRecord`**，记录恢复为 `YY_ThunksSharedData` 成员，改用 `static_assert(offsetof(...) % (2 * sizeof(void*)) == 0)` 兜住 x64 的 16 字节对齐（不加 `align(16)`），因为项目 ABI 稳定、同架构两边地址天然一致（D-22）；③ 跨进程访问收敛为 `GetCpuSetDefault` / `SetCpuSetDefault` 两个函数（用户指定命名），`MapViewOfFile` / `UnmapViewOfFile` 严格成对，修复 v1.11 每次跨进程调用泄漏 8KB 地址空间的缺陷（D-27）。**多组支持**：④ `ValidCpuSetMask` 改用 `GetActiveProcessorCount`（本库已有 thunk，XP/Vista 自动退化），并保存还原 LastError（D-25）；⑤ `GetSystemCpuSetInformation` 按 `GroupCount` 全枚举，`CoreIndex` 改为按组独立计数（D-26）。**缺陷修复**：⑥ `GetThreadSelectedCpuSets` 的「未设置」判据从 `Mask == 全 F` 改为「线程掩码 == 所属进程亲和性掩码」，新增 `GetProcessAffinityMaskById`（D-11 修正）。**保留 `Group`**：曾考虑删除 `Group`，但 Win7/8/8.1 上 GLPIEx 是原生、能真实枚举多组，且 CpuSet thunk 作用域恰好包含这些系统，丢失 `Group` 会返回错误 Id。**中途撤回**：曾把 `kCpuSetIdBitCount` 拆成「恒 64 + 掩码容量」并加「超宽位号静默忽略」分支，用户指出「32 位进程就按 32 处理」后撤回为单一常量（D-23/D-24）。 | SDD Agent |
| **v1.15** | **2026-11-18** | **AI 实现审查（4 项 P0 + P1-5）修复同步**。① `LoadCpuSetDefault`/`StoreCpuSetDefault` 更名 `LoadCpuSetRecord`/`StoreCpuSetRecord`（用户改写）：Load 用空操作 CAS（x86 `InterlockedCompareExchange64(&Value64,0,0)`、x64 `InterlockedCompareExchange128(Raw,0,0,…)`）做真原子读；Store 失败回填 comparand（x64 自动、x86 手动用返回旧值），循环末尾 `YieldProcessor()`。② `YY_ThunksCpuSetRecord` 的 `Raw` 为 `LONG_PTR[2]`，x86 增加 `LONG64 Value64` 别名——x86 `Raw[0]` 仅 4 字节，只对它做 CAS 会死循环并丢 Group（P0-1/2）。③ `TryGroupMaskFromCpuSetIds` 的 `_uMaskBit` 改 `KAFFINITY`，修复 x64 单组 >32 核时位序 ≥32 的合法 Id 被截断拒绝（P0-3）。④ 5 个 thunk 全部在参数校验后快照 LastError、成功出口还原、失败出口保留原生错误码（P0-4）。⑤ `s_DefaultSharedData` 加 `__declspec(align(16))`，`static_assert(__alignof(...) >= 16)`，避免 x64 `cmpxchg16b` #GP（P1-5，D-34）。新增测试 TC-059b/TC-106/TC-107。 | SDD Agent |
| **v1.14** | **2026-11-18** | **修复 `ValidCpuSetMask` 冷启动 P0**。① `_uCount` 原为 `const auto`，首次进入某组（缓存为空）时恒为 0，末尾 `(1 << 0) - 1` 得到 0 → 被误判为「该组不存在」→ 进程内**首个** CpuSet 调用（如 `SetProcessDefaultCpuSets` 设置合法 Id）必然返回 `ERROR_CPU_SET_INVALID(813)`。改为可写 `DWORD` 并回填缓存。② 缓存类型由 `BYTE`（「数量+1」哨兵）改为 `DWORD`（`0` = 未查询、`UINT32_MAX` = 查询失败），代码回落 `ValidCpuSetMask` 内部 `static`，不再需要「刻意放 namespace 作用域」的测试钩子。③ §4.2 同步实现与「冷启动缺陷」说明（含 `/InIsolation` 复现方法）。 | SDD Agent |
| **v1.13** | **2026-11-18** | **缓存下沉 + 常量收敛 + 命名空间规范化**。① 用户裁决「早期的 Windows 系统最多支持 64 组处理器，所以完全可以 `ValidCpuSetMask` 内部添加缓存」→ `ValidCpuSetMask` 内部用 `static volatile BYTE g_ProcessorCountCache[64]` 缓存「处理器数量 + 1」（`0` = 未查询，因为 0 个处理器是合法结果），`TryGroupMaskFromCpuSetIds` 的自建记忆化随之删除，调用点恢复「每个 Id 调一次」的直白写法（D-30）。② `kMaxProcessorGroupCount = 64` 提为具名常量，同时约束缓存容量与 `GetSystemCpuSetInformation` 的 `_uGroupCoreIndex`（D-31）。③ 删除 CpuSet 代码的匿名 `namespace`，改回 `static`，对齐 `C++编码风格约定.md` §3.1.1（D-32）。④ 补齐 `TryGroupMaskFromCpuSetIds` 的跨组校验：丢弃前也要校验有效性，与「任一 Id 非法即 813」的裁决一致。⑤ 修正 `GetSystemCpuSetInformation` 两遍循环判据不一致导致回填长度大于实际写入数的缺陷。⑥ 修正 `OpenSharedDataForProcess` 用 `GetCurrentProcessId()` 拼映射名导致「写目标进程」实际写自己的 P0 缺陷（新增回归测试 `跨进程Set不得污染本进程记录`）。⑦ §12.2 新增 4b「处理器数量缓存与热添加取舍」。 | SDD Agent |
