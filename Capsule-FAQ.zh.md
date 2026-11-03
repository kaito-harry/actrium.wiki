# Capsule 常见问题

Language: Simplified Chinese (zh-CN). Last reviewed: 2026-11-03.

本页是对当前会话中可见问题及既有报告的整理，不是主会话或 side chat 的逐字完整归档。范围与状态以各测试报告为准。

## Capsule 与 Workload 有何区别？

Workload 是业务程序；Capsule 在本方案中指它的受约束执行封装，不等于某一份声明文件。Capsule 不是进程的同义词。Syd / gVisor 是实施隔离的候选引擎，Broker 是 Host 能力入口。

## Capsule 声明与 `.syd-3` 有何区别？

前者是实验中的引擎无关请求与约束输入；后者是面向 Syd 的具体规则。两者均不等同于含 Host / 环境效果的有效能力声明或已签发的 Actor Grant。编译器结合声明和实例路径生成规则；Broker 另行检查 Host 调用权限。gVisor 使用 OCI 配置和 seccomp 等机制，不读取 `.syd-3`。

## Syd 怎样运行 Workload？

原生实验调用 Syd 并传入策略，Syd 启动受约束进程。预期 OCI 路径为 Hyper 准备 bundle 和策略注解，调用 syd-oci create/start，再由 Syd 监督 Workload。生产 Hyper 后端尚未验收。

## Workload 如何调用 Broker？Broker 是一个线程吗？

本轮使用实例专用 Unix socket；Syd 限制连接，Broker 检查具体 HostCall 授权。Broker 是职责，不要求每实例独占一个线程。原生实验代码在实验 Hyper 进程内异步处理；OCI 测试由独立测试程序模拟 Broker，生产部署方式尚待确定。

## 控制方是 Capsule 吗？

不是同一概念。测试中的控制进程负责启动、通信和超时；Capsule 是 Workload 的受约束执行边界。控制进程强杀后仍有 Workload 运行，暴露测试支架缺乏独立收口；该结果本身不证明发生泄漏。

## dm-verity / Force 是否需要 TEE？

在信任内核、校验器和可信根哈希时，可以没有 TEE 地测试内容完整性。防范不可信宿主的目标需要另选匹配的可信执行与证明方案；本方案考虑 TEE / CVM，但不能将任何 TEE 都视为充分条件。普通可信 OS Profile 的机制测试无需先具备 TEE。

## 当前主分支有 `capsule-engine` 吗？

2026-11-03 本次复核上游 Actrium/actrium 的 `746df044` 时，`actr-hyper/Cargo.toml` 没有该 feature；这是所检查包和版本的结论。[实验参考分支](https://github.com/kaito-harry/actrium/tree/harry/capsule-syd-reference)包含该 feature；实验 Hyper 接入不等于生产交付。主分支会变化，使用前需重新核对。

## ELF 和静态 PIE 是什么？

ELF 是 Linux 常用的可执行文件、动态库和目标文件格式。静态 PIE 实验程序将所需依赖主要放在程序内，加载地址可以随机化；当前严格测试加载器只接受特定静态 PIE ELF，并检查架构、动态依赖和可执行栈等。文件符合 ELF 条件不代表业务代码安全；其他动态程序只在不同的诊断配置中做过有限对照。

## HWE、Linux 版本与 mseal 有什么关系？

Ubuntu HWE 是为 LTS 提供较新内核和驱动的硬件支持栈，不等于升级整个发行版。`mseal()` 于上游 Linux 6.10 引入，发行版可能回移，因此应实际探测功能，不应只看内核版本号。anhr 的 6.8 曾完成部分无 `mseal` 网络等验证，但未完成该特性的验证；当前已记录的主要结果使用 7.0 内核。Syd 版本、构建选项及具体策略也会影响可运行性，不能由单一版本号推断所有契约已满足。

## 未声明的 HostCall 被拒绝是故障吗？

不是。已测契约要求 Broker 同时核对声明与 Host 授权；未授权调用返回 PermissionDenied 且 Host 回调不执行，是预期通过。Actor Grant 的签名、状态绑定、过期和撤销仍需验收。详见 [[声明与 Broker 授权|Capsule-Policy-Broker.zh]]。

## 控制方崩溃后怎样独立收口？

可信宿主内可考虑独立监督服务管理实例专属 cgroup 和本地期限，但 cgroup.kill 只解决进程终止的一部分；授权、密钥与可恢复副本仍需各自验证。这是设计方向，尚未完成生产测试。详见 [[独立收口|Capsule-Independent-Closure.zh]]。

## TEE 能自动防止校验后替换吗？

不能自动保证。在约定可信边界和正确实现下，可由受信任启动器保护材料并把验证绑定到实际执行对象，再由验证方核验覆盖实例、镜像与策略的可信证据。具体 TCB 和真实 CVM 端到端验证仍开放。详见 [[TEE 与 TCB|Capsule-TEE-TCB.zh]]。

[[概览|Capsule-Overview.zh]] · [[详细架构|Capsule-Architecture.zh]] · [[验收缺口|Capsule-Open-Items.zh]]
