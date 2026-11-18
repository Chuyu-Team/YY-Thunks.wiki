# CpuSet 系列 API Thunk 架构文档

| 字段 | 内容 |
| --- | --- |
| 文档编号 | ARCH-CPUSET-THUNK |
| 版本 | v2.0 |
| 状态 | 评审中 |
| 负责人 | YY-Thunks 维护者 |
| 来源 | [Specs](../specs/SPEC.md) v1.9 |
| 最后更新时间 | 2026-11-11 14:40:00 |
| 关联链接 | `docs/features/cpuset-thunk/SDD-status.md` |

> **v2.0 说明**：v1.7 及更早版本把「进程默认 CpuSet」映射为进程亲和性。v1.9 起改为
> 「只记录状态 + TLS 回调延迟应用」。本文档已同步重写，与 v1.9 Specs 一致。

---

## 1. 架构目标与范围

### 1.1 目标

在 Windows XP ~ 8.1 上为 5 个 CpuSet API 提供 fallback，使其语义尽可能贴近原生：

| API | 原生语义 | Fallback 手段 |
| --- | --- | --- |
| `GetProcessDefaultCpuSets` | 读进程默认 CpuSet | 读 `YY_ThunksSharedData` 记录 |
| `SetProcessDefaultCpuSets` | 设置新线程的默认 CpuSet，不影响已有线程 | 只写记录 |
| `GetThreadSelectedCpuSets` | 读线程自有 CpuSet | 读线程组亲和性 |
| `SetThreadSelectedCpuSets` | 写线程自有 CpuSet | `SetThreadGroupAffinity` |
| `GetSystemCpuSetInformation` | 枚举系统 CpuSet | `GetLogicalProcessorInformationEx` |

### 1.2 范围

- 5 个 thunk 的 fallback 实现
- 进程默认状态的存放与跨模块共享
- 新线程的延迟应用机制（TLS 回调）
- 跨进程读写支持

### 1.3 非范围

- 真正的内核 CpuSet 调度（分配、驻留、实时类别）
- 缓存与 NUMA 拓扑枚举
- 多处理器组的完整表达（受 `SetThreadGroupAffinity` 单组约束）

---

## 2. 组件视图

```mermaid
graph TB
    subgraph App["应用层"]
        A1["业务代码"]
    end

    subgraph Thunks["src/Thunks"]
        T1["Get/SetProcessDefaultCpuSets"]
        T2["Get/SetThreadSelectedCpuSets"]
        T3["GetSystemCpuSetInformation"]
        F1["Fallback 设施<br/>原子读写 / 映射 / 有效性校验"]
        CB["CpuSetThreadAttachCallback<br/>.CRT$XLY TLS 回调"]
    end

    subgraph Shared["YY_ThunksSharedData<br/>进程内跨模块共享映射"]
        S1["CpuSetDefaultRecord<br/>共享数据结构成员<br/>原子记录"]
    end

    subgraph Sys["系统 API"]
        Y1["GetThreadGroupAffinity / SetThreadGroupAffinity"]
        Y2["GetLogicalProcessorInformationEx"]
        Y3["GetActiveProcessorCount / GetProcessId / OpenFileMappingW"]
    end

    A1 --> T1
    A1 --> T2
    A1 --> T3
    T1 --> F1
    T2 --> F1
    T3 --> F1
    T1 --> S1
    CB --> S1
    F1 --> Y3
    T2 --> Y1
    T3 --> Y2
    CB --> Y1

    classDef store fill:#ffe,stroke:#990
    class S1 store
```

**文字总结**：5 个 thunk 共用一套 `Fallback` 设施；进程默认记录是唯一共享状态；
TLS 回调与新线程是唯一的"自动生效"路径。

---

## 3. 模块关系说明

### 3.1 分层职责

| 层 | 位置 | 职责 |
| --- | --- | --- |
| API 层 | `processthreads.hpp` 的 5 个 `__DEFINE_THUNK` | 参数校验、错误码映射、转发原生或走 fallback |
| 设施层 | `processthreads.hpp` 的 `namespace Fallback` | 原子读写、Id↔掩码转换、有效性校验、跨进程映射打开 |
| 状态层 | `YY_ThunksSharedData::CpuSetDefaultRecord` | 进程默认状态（进程级唯一事实源）。作为结构体成员访问：跨 CPU 体系访问已改为拒绝（x86↔x64 返回 120），同架构跨进程时两边按同一 ABI 算出同一地址，因此不需要固定偏移 |
| 触发层 | `.CRT$XLY` TLS 回调 | 新线程创建时应用进程默认 |

### 3.2 依赖方向

```mermaid
graph LR
    A["API 层"] --> B["设施层"]
    A --> C["状态层"]
    D["触发层"] --> B
    D --> C
    B --> E["系统 API"]
    A --> E
    C -.-> F["共享映射<br/>CreateFileMappingW"]
```

**约束**：API 层与触发层**不得**直接对记录做非原子读写，一律通过设施层的
`LoadCpuSetDefault` / `StoreCpuSetDefault`。记录地址统一由 `GetCpuSetDefaultRecord` 计算
（同进程走本地指针），跨进程由 `GetCpuSetDefault` / `SetCpuSetDefault` 收敛，两者直接接收进程句柄，映射在函数内成对释放。

---

## 4. 调用链与数据流

### 4.1 SetProcessDefaultCpuSets（只记录，不碰线程）

```mermaid
sequenceDiagram
    participant App as 应用
    participant API as SetProcessDefaultCpuSets
    participant FB as Fallback
    participant Sh as CpuSetDefault

    App->>API: (hProcess, ids[], count)
    API->>API: try_get 原生可用？
    Note over API: 可用则直接转发
    API->>FB: TryGroupMaskFromCpuSetIds(ids, count)
    FB->>FB: 校验全部 Id 有效性
    alt 任一 Id 无效
        FB-->>API: false
        API-->>App: FALSE + 813
    else 全部有效
        FB-->>API: (Group, Mask) 取首个 Id 所属组
        API->>Sh: StoreCpuSetDefault(Group, Mask)
        Note over Sh: 单次 64/128 位原子写
        API-->>App: TRUE
        Note over App: 已存在线程不受影响
    end
```

**关键点**：全流程**没有任何线程被修改，也没有 `SetProcessAffinityMask` 调用**。

### 4.2 新线程继承进程默认（TLS 回调）

```mermaid
sequenceDiagram
    participant OS as 加载器/CRT
    participant CB as CpuSetThreadAttachCallback
    participant Sh as CpuSetDefault
    participant Sys as SetThreadGroupAffinity

    OS->>CB: DLL_PROCESS_ATTACH
    CB->>Sh: GetYY_ThunksSharedData() 惰性初始化
    CB->>CB: s_lAttachThreadId = 当前 TID

    OS->>CB: DLL_THREAD_ATTACH（每个新线程）
    CB->>CB: 一次性取走 s_lAttachThreadId
    alt TID 命中
        CB-->>OS: 跳过（伪 ATTACH）
    else TID 不命中
        CB->>Sh: LoadCpuSetDefault()
        alt Mask == 0
            CB-->>OS: 无进程默认，直接返回
        else Mask != 0
            CB->>CB: GetThreadGroupAffinity(当前线程)
            alt 组号不符
                CB-->>OS: 不适用，返回
            else 组号相符
                alt Mask 已等于目标值
                    CB-->>OS: 多模块去重，返回
                else 需要写入
                    CB->>Sys: SetThreadGroupAffinity(target)
                end
            end
        end
    end
```

### 4.3 SetThreadSelectedCpuSets（直接映射）

```
1. try_get 原生可用 → 转发
2. count == 0 → 透传 SetThreadGroupAffinity({Group=0, Mask=0})
   （本项目 fallback 已在 0c48283 中实现"Mask=0 表示恢复进程掩码"）
3. ids == NULL && count > 0 → FALSE + 87
4. TryGroupMaskFromCpuSetIds → 校验全部 Id
   - 任一无效 → FALSE + 813
   - 跨组 → 取首个 Id 所属组，其它丢弃
5. SetThreadGroupAffinity({Group, Mask})
   - 失败 → 透传系统错误码（如请求位超出进程亲和性 → 87）
```

### 4.4 GetSystemCpuSetInformation（不变）

拓扑取自 `GetLogicalProcessorInformationEx`，一条逻辑处理器 = 一条 CpuSet 记录。
8KB 栈缓冲不足时 `HeapAlloc` 重试一次。拓扑查询失败时**原样透传**系统错误码。

---

## 5. 关键交互路径

| 路径 | 触发者 | 是否修改线程掩码 | 是否修改进程亲和性 |
| --- | --- | --- | --- |
| 设置进程默认 | 应用调用 `SetProcessDefaultCpuSets` | 否 | **否** |
| 新线程继承 | 加载器为真正的新线程发 `DLL_THREAD_ATTACH` | **是**（仅该新线程） | 否 |
| 设置线程选择 | 应用调用 `SetThreadSelectedCpuSets` | **是**（目标线程） | 否 |
| 读进程默认 | 应用调用 `GetProcessDefaultCpuSets` | 否 | 否 |
| 读线程选择 | 应用调用 `GetThreadSelectedCpuSets` | 否 | 否 |

> **核心收益**：本方案**完全不调用 `SetProcessAffinityMask`**。宿主对进程亲和性的设置
> 不会被本库改动。

---

## 6. 集成点

| 集成点 | 位置 | 说明 |
| --- | --- | --- |
| 共享映射 | `YY_Thunks.cpp:1624` `GetYY_ThunksSharedData()` | 按 PID + 架构后缀命名；首次调用创建 |
| TLS 段 | `.CRT$XLY` + `__foreinclude(_tls_used)` | 必须 `__foreinclude` 否则链接器裁剪 |
| 线程组亲和性 | `api-ms-win-core-systemtopology.hpp` | `SetThreadGroupAffinity` 的 fallback 已支持 `Mask=0` 与跨进程 |
| 拓扑 | `api-ms-win-core-sysinfo.hpp` `GetLogicalProcessorInformationEx` | fallback 只报告单组（XP~Vista 真实上限） |

---

## 7. 扩展性设计

### 7.1 新增 CpuSet 相关 API

按现有模式：在 `processthreads.hpp` 的对应 `#if (YY_Thunks_Target < __WindowsNT10_10240)` 段内
新增 `__DEFINE_THUNK`，复用 `namespace Fallback` 的现有设施。若需要新的 Id 编码规则，
只改 `TryGroupMaskFromCpuSetIds` / `CpuSetIdsFromGroupMask` 一处。

### 7.2 扩展到多处理器组

当前只记录单组，原因是 `SetThreadGroupAffinity` 一次只能设一个组。若要扩展：

- 记录体从单条 union 改为数组（每个组一条），并引入 generation 计数做整体替换；
- TLS 回调按线程当前所属组查表；
- 代价：记录体膨胀、原子性方案失效（需要 seqlock 或双缓冲）。

**当前决策**：不做。跨组时取第一组 + 丢弃其它组，已覆盖绝大多数调用方意图。

### 7.3 扩展点

| 扩展点 | 位置 | 说明 |
| --- | --- | --- |
| 记录布局 | `YY_ThunksCpuSetDefaultRecord` | `Mask` 必须在前、`Group` 在后，靠自然对齐整体原子读写 |
| 位计数 | `internal::BitsCount` | 直接复用既有设施。其 POPCNT 指令集依赖由 TD-006 统一处理 |
| 跨进程映射 | `OpenSharedDataForProcess` | 若映射命名规则变化，只改这一处 |

---

## 8. 部署视图

| 形态 | TLS 回调是否生效 | 伪 ATTACH 偏差 |
| --- | --- | --- |
| 隐式依赖 DLL（EXE 静态导入） | 是 | 每个模块最多误跳过 1 个线程 |
| 动态 `LoadLibrary` | 是 | 同上 |
| 静态库链入 EXE | 是（链接器按 `.CRT$XLY` 注册） | 无（收不到 `PROCESS_ATTACH`） |
| XP 动态加载 | 是（`DllMainCRTStartup` 派发） | 无（`PROCESS_ATTACH` 不派发 TLS 回调） |

---

## 9. 稳定性与故障处理

| 故障场景 | 处理 |
| --- | --- |
| 共享映射创建失败 | 退化为模块本地 `s_DefaultSharedData`；跨模块共享失效但仍可用 |
| 跨进程映射打不开 | `ERROR_INVALID_HANDLE(6)`（目标进程未加载 YY-Thunks） |
| TLS 回调内 `GetThreadGroupAffinity` 失败 | 静默返回，不设置 LastError（回调不对外暴露） |
| `SetThreadGroupAffinity` 失败 | 静默返回（回调无调用方可报告） |
| 拓扑查询失败 | 原样透传系统错误码（不伪造 `ERROR_CALL_NOT_IMPLEMENTED`） |

---

## 10. 典型时序

### 10.1 应用做拓扑感知绑核（正常路径）

```
1. 应用调用 SetProcessDefaultCpuSets(GetCurrentProcess(), {CPU0..CPU3}, 4)
   → 只写记录，当前线程不受影响
2. 应用创建线程池（4 个线程）
   → 每个线程收到 THREAD_ATTACH → 掩码被设为 0xF
3. 应用对某个线程调用 SetThreadSelectedCpuSets(thread, {CPU0}, 1)
   → 该线程掩码被设为 0x1
4. 应用调用 GetThreadSelectedCpuSets(thread, ...)
   → 返回 {CPU0}
```

### 10.2 跨组 Id 集合（降级路径）

```
1. 应用调用 SetProcessDefaultCpuSets(GetCurrentProcess(), {CPU0, CPU64}, 2)
   → 全部 Id 有效 → 取首个 Id 所属组（组 0）→ 记录 {Group=0, Mask=0x1}
   → 组 1 的 CPU64 被丢弃
2. 返回 TRUE
3. 应用调用 GetProcessDefaultCpuSets
   → 返回 {CPU0}（只有组 0）
```

### 10.3 重入加载（伪 ATTACH 路径）

```
1. 应用调用 LoadLibrary(A.dll)，A 的 DllMain(PROCESS_ATTACH) 执行
   → A 的 s_lAttachThreadId = 当前 TID
2. A 的 DllMain 内 LoadLibrary(B.dll)
   → B 的 DllMain(PROCESS_ATTACH) → B 的 s_lAttachThreadId = 当前 TID
   → 若 CRT 内部补发 THREAD_ATTACH，A/B 各自的标记分别消费
3. 加载线程的掩码不被改动（命中标记 → 跳过）
```

---

## 11. 运维关注点

| 关注点 | 说明 |
| --- | --- |
| 编译期提示 | 每个 fallback 内嵌 `__WarningMessage__`，说明「实际改的是线程亲和性」 |
| 与亲和性 API 混用 | CpuSet 与亲和性是正交维度；混用时须自行协调 |
| 多组机器 | 只有首个 Id 所属组会生效 |
| 进程默认的作用范围 | 只影响此后新建的线程；设置前已存在的线程不受影响（与原生一致） |

---

## 12. 变更历史

| 版本 | 日期 | 变更说明 | 作者 |
| --- | --- | --- | --- |
| v1.0 | 2026-11-05 | 首次创建。基于「进程默认映射为进程亲和性」的 v1.7 方案。 | SDD Agent |
| **v2.0** | **2026-11-11** | **按 Specs v1.9 全面重写**。核心变化：① 进程默认从「映射为进程亲和性」改为「只记录状态 + TLS 回调延迟应用」；② 删除全部 `SetProcessAffinityMask` 调用；③ 引入位打包 + 单次 64/128 位原子读写；④ 引入 TLS 回调与新线程继承路径；⑤ 跨组 Id 改为「取第一组 + 丢弃其它组」；⑥ `ERROR_CALL_NOT_IMPLEMENTED` 完全消除。新增 ADR-008（位打包原子性）与 TD-013/TD-014。 | SDD Agent |