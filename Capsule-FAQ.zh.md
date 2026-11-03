# Capsule 常见问题

Language: Simplified Chinese (zh-CN). Last reviewed: 2026-11-03.

本页是对当前会话中可见问题及既有报告的整理，不是主会话或 side chat 的逐字完整归档。范围与状态以各测试报告为准。

## Capsule 与 Workload 有何区别？

Workload 是业务程序；Capsule 是它的能力声明与受约束运行边界。Capsule 不是进程的同义词。Syd / gVisor 是实施隔离的候选引擎，Broker 是 Host 能力入口。

## Capsule 声明与 `.syd-3` 有何区别？

前者表达引擎无关的契约；后者是面向 Syd 的具体规则。编译器结合声明和实例路径生成规则；Broker 另行检查 Host 调用权限。gVisor 使用 OCI 配置和 seccomp 等机制，不读取 `.syd-3`。

## Syd 怎样运行 Workload？

原生实验调用 Syd 并传入策略，Syd 启动受约束进程。预期 OCI 路径为 Hyper 准备 bundle 和策略注解，调用 syd-oci create/start，再由 Syd 监督 Workload。生产 Hyper 后端尚未验收。

## Workload 如何调用 Broker？Broker 是一个线程吗？

本轮使用实例专用 Unix socket；Syd 限制连接，Broker 检查具体 HostCall 授权。Broker 是职责，不要求每实例独占一个线程。原生实验代码在实验 Hyper 进程内异步处理；OCI 测试由独立测试程序模拟 Broker，生产部署方式尚待确定。

## 控制方是 Capsule 吗？

不是同一概念。测试中的控制进程负责启动、通信和超时；Capsule 是 Workload 的受约束执行边界。控制进程强杀后仍有 Workload 运行，暴露测试支架缺乏独立收口；该结果本身不证明发生泄漏。

## dm-verity / Force 是否需要 TEE？

在信任内核、校验器和可信根哈希时，可以没有 TEE 地测试内容完整性。对不可信宿主的隔离与远端可信证明，需要适当的 TEE / CVM 和远程证明；TEE 不会自动证明后续加载的全部内容。

## 当前主分支有 `capsule-engine` 吗？

2026-11-03 检查远端 Actrium/actrium main 时没有该 feature。实验工作树中存在它，但实验 Hyper 接入不等于生产交付。主分支会变化，使用前需重新核对。

[[概览|Capsule-Overview.zh]] · [[详细架构|Capsule-Architecture.zh]] · [[验收缺口|Capsule-Open-Items.zh]]
