# Capsule 概览与术语

Language: Simplified Chinese (zh-CN). Last reviewed: 2026-11-03.

本页整理本次会话、原始方案与 anhr 测试记录。它不是协议规范，也不代表当前实验已经通过生产验收。

| 名称 | 作用 |
| --- | --- |
| Workload | 执行业务逻辑的程序，例如 Actor 服务。它需要实现约定的通信协议，普通可执行文件不会自动成为 Actor。 |
| Capsule | 本容器方案中承载 Workload 的受约束执行封装，涉及声明、Engine、Broker 与验证；不是当前安全规范的另一种顶层节点，也不等于单一声明文件或一个进程。 |
| Capsule 声明 | 实验 `capsule.toml` 中的请求与约束输入。它不是当前 Actor 的完整有效能力声明，也不是已签发的 Actor Grant。 |
| Actor | 安全规范的节点及宏观边界；具体 Actor 可包含 Workload 与配套 Host。不能直接按进程数划分 Actor。 |
| 有效能力声明 | 当前实例实际可能造成的 Transfer / Retain 效果上限，包含 Host 与环境未排除的能力。 |
| Actor Grant | 权力来源签发、绑定 ActorId 与 ActorStateDigest 的具体动作授权；与 Linux capabilities 和声明允许列表不同。 |
| Hyper | 方案中的 Host 运行时，负责包校验、调度、后端选择、生命周期及与 Broker 的协作；生产后端尚未交付。 |
| Broker | 工作负载的受控 Host 能力入口，按声明和 Host 授权检查具体请求。它必须处于不可信 Workload 边界外。 |
| Syd / syd-oci | Syd 实施进程隔离，syd-oci 提供 OCI 入口。Host 调用外部运行时二进制，不在 Hyper 内链接 Syd；图上的入口与监督器是职责，不保证对应两个常驻独立二进制。许可与分发仍待正式确认。 |
| `.syd-3` | Syd 的文本策略格式：Capsule 声明及可信启动参数经编译后，转换成 Syd 可执行的具体约束。 |
| gVisor / runsc | gVisor 提供用户态应用内核；runsc 是 OCI runtime 入口。它不读取 `.syd-3`，需要自己的配置映射与独立验收。 |
| OCI bundle | 已准备好的根文件系统和运行时 `config.json`；它不是 OCI registry，也不自动代表镜像已验签。 |
| ELF | Linux 常用可执行文件和动态库格式。结构合法不代表程序安全；本轮严格契约使用静态 PIE。 |
| ActorAssurance | 验证者根据身份、状态、证据、规则和信任策略形成的保障结论；策略文件和哈希本身不是结论。 |

## 名称与成熟度

`actr.container/1` 是原容器方案提出的 Profile 名称，不是本次核验的上游主分支已有生产功能。实验中的 `capsule-engine` Cargo feature、`native-capsule` 包类型、`privacy-closed-v1` 声明和 `actr.capability.v1` IPC 字符串各有用途；不要把其中任一个名称当成安全等级或已完成的通用标准。后端配置、格式和机制都必须按版本与工作负载独立验收。

## 声明如何变成限制

```text
Capsule 声明 + 可信 Host 授权和实例配置
       ├─> Engine 专属限制（Syd 策略或 gVisor 配置）
       └─> Broker 的具体能力授权
```

Syd 可约束连接哪个 socket，Broker 还要检查具体动作。实验编译器拒绝不支持的声明；通用协议允许平台拒绝启动，或明确形成较宽的真实声明并切换状态，但禁止静默扩大并继续声称旧的窄权限。

安全评定使用的关系是：

```text
有效能力声明
  = 开发者 Manifest ∪ Host 提供的效果 ∪ 环境中未排除的效果
    − 已在结构上证明不可能的效果
```

运行时再由 Actor Grant、当前状态和数据取得世代决定某个动作是否允许；暂时没有授权，不会把实际存在的出口从有效声明中删除。实验中的路由 allowlist 只能证明已覆盖的检查，不能代替这套效果模型。

本次对齐的上游规范使用 `ActorStateDigest` 和 `Actor Grant`；历史材料中的 `ActorStateId` / `Capability` 为旧用语。实验 IPC 字符串 `actr.capability.v1` 是现有代码字面值，不能据其名字宣称完整 Actor Grant 已实现。规范基准和成熟度见 [[审阅记录|Capsule-Review-20261103.zh]]。

## 信任边界

Syd 的规则依赖底层可信内核；在 rootful OCI 测试中，guest 的有效 capabilities 为零，但 Syd 监督进程持有 `CAP_SYS_PTRACE`，需要纳入可信计算基。Syd 进程、Broker、Host 和不可信 Workload 的边界不能混为一谈。

[[运行架构与通信|Capsule-Architecture.zh]] · [[实验结论|Capsule-Assessment.zh]]
