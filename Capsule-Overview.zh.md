# Capsule 概览与术语

Language: Simplified Chinese (zh-CN). Last reviewed: 2026-11-03.

本页整理本次会话、原始方案与 anhr 测试记录。它不是协议规范，也不代表当前实验已经通过生产验收。

| 名称 | 作用 |
| --- | --- |
| Workload | 执行业务逻辑的程序，例如 Actor 服务。它需要实现约定的通信协议，普通可执行文件不会自动成为 Actor。 |
| Capsule | Workload 的约束契约及运行边界，包括能力、资源、隔离和证据要求；它不是进程的同义词。 |
| Capsule 声明 | 描述 Workload 需要的能力和限制的引擎无关输入。声明是要求，不等于强制措施已经生效。 |
| Hyper | 方案中的 Host 运行时，负责包校验、调度、后端选择、生命周期及与 Broker 的协作；生产后端尚未交付。 |
| Broker | 工作负载的受控 Host 能力入口，按声明和 Host 授权检查具体请求。它必须处于不可信 Workload 边界外。 |
| Syd / syd-oci | Syd 负责进程沙箱；syd-oci 是其 OCI runtime 入口。两者通过独立进程调用，具体许可与分发要求仍需法务确认。 |
| `.syd-3` | Syd 的文本策略格式：Capsule 声明及可信启动参数经编译后，转换成 Syd 可执行的具体约束。 |
| gVisor / runsc | gVisor 提供用户态应用内核；runsc 是 OCI runtime 入口。它不读取 `.syd-3`，需要自己的配置映射与独立验收。 |
| OCI bundle | 已准备好的根文件系统和运行时 `config.json`；它不是 OCI registry，也不自动代表镜像已验签。 |
| ELF | Linux 常用可执行文件和动态库格式。结构合法不代表程序安全；本轮严格契约使用静态 PIE。 |
| ActorAssurance | 验证者根据身份、状态、证据、规则和信任策略形成的保障结论；策略文件和哈希本身不是结论。 |

## 声明如何变成限制

```text
Capsule 声明 + 可信 Host 授权和实例配置
       ├─> Engine 专属限制（Syd 策略或 gVisor 配置）
       └─> Broker 的具体能力授权
```

Syd 可约束进程连接哪个 socket，Broker 还要逐请求检查是否允许 `HostCall`。不支持的声明必须拒绝，而不是静默扩大权限。

## 信任边界

Syd 的规则依赖底层可信内核；在 rootful OCI 测试中，guest 的有效 capabilities 为零，但 Syd 监督进程持有 `CAP_SYS_PTRACE`，需要纳入可信计算基。Syd 进程、Broker、Host 和不可信 Workload 的边界不能混为一谈。

[[运行架构与通信|Capsule-Architecture.zh]] · [[实验结论|Capsule-Assessment.zh]]
