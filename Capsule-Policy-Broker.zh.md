# Capsule 声明、Syd 策略与 Broker 授权

Language: Simplified Chinese (zh-CN). Last reviewed: 2026-11-03.

本页整理会话和 [Site 知识补充](https://actrium-capsule-guide-20261101.a0983765147.chatgpt.site/#knowledge)中的讨论；实验结论以 [[R04|Capsule-R04-Validation.zh]] 和 [[R05|Capsule-R05-Validation.zh]] 为准。这里的协议和限制是实验支架的受测行为，不是已交付的生产协议。

## 三层职责

| 层 | 解决什么 | 不应推断什么 |
| --- | --- | --- |
| Capsule 声明 | 实验 Workload 请求的权限和约束 | 不是 Actor 的完整有效能力声明，不能自行授予 Host 权限 |
| Syd `.syd-3` / OCI | 限制允许连接的 socket、文件、进程等操作 | socket 路径规则本身不能判断具体 HostCall 的业务权限 |
| Broker | 核对 Host 授权和已声明的调用，执行或拒绝 Host 操作 | 测试 Broker 的成功不代表生产能力撤销或身份链已经验收 |

实验声明摘录：

```toml
profile = "privacy-closed-v1"
network = "broker-only"
workspace = "broker-only"
child_process = false
ptrace = false
ipc = ["actr.capability.v1"]

[broker]
call = ["example.Host.Echo"]
```

编译器结合可信实例路径等参数生成 `.syd-3`；Host 侧还单独提供允许的调用上限。如果声明请求超出 Host 上限，实验实现拒绝启动，而不是静默扩大授权。以下是 Syd 规则**节选，不是可直接用于生产的完整策略**：

```text
sandbox/net:on
default/all:deny
allow/net/connect+/work/broker.sock
lock:on
```

OCI 测试中，生成的完整策略内容放入 `config.json` 的 `org.exherbo.syd.config` 注解；要确认最终生效策略，不能仅凭注解存在就判定隔离成功。原生 Syd 与 syd-oci 的配置适配有差异，不能随意互换；例如本次 OCI 模式避免展开不被该版本 OCI 解析器接受的 PTY 指令。

## Broker 拒绝未声明调用是正常的吗？

**是，拒绝本身是预期通过。** 在两侧同契约测试中，已声明且获 Host 授权的调用成功；未声明调用返回 `PermissionDenied`，Host 回调没有执行。这个对照证明受测路由的授权判断生效，不意味着所有能力与所有绕过路径已验收。

Actor Grant 的签名、ActorStateDigest 绑定、过期、撤销、跨实例重放和旧数据世代约束仍需端到端验收。失联时不能假定立即收到远端撤销；旧 Grant 仍须在状态变化或自身期限到达时按契约失效。

允许某条 Host 路由不等于其任意参数、实际目的地和副作用均安全。生产 Broker 需把操作映射为所有不可排除的 Transfer / Retain，强制资源与目标范围；对旧数据执行效果时使用“取得时有效声明 ∩ 当前有效声明”。只有命中精确 API 名称，不足以评为 CONTROLLED。

## 实验中的连接与消息

1. 测试控制方准备实例专用 Unix socket 和随机实例 nonce，Workload 按注入的地址连接并发送 `Hello`。
2. 原生 Syd 测试检查对端进程组及 nonce；R05 OCI 测试检查对端 cgroup 及 nonce。gVisor 的宿主端对端是 Gofer，需检查其归属并结合 nonce，不能把 Gofer PID 当作 guest PID。
3. Workload 收到 `Initialize` / `Invoke` 后返回 `Return`；调用 Host 时使用 `HostCall` / `HostReturn`，配合调用 ID。实验采用有长度前缀的 Protobuf 报文。
4. 该实验限制单包最大 1 MiB、每次调用最多 64 个 Host 调用；对错误版本、错乱 ID 和超限帧有负面测试。这些是测试配置，不是产品承诺。

上述 nonce / peer 归属检查只服务本地测试实例连接识别；nonce 有意交给 guest，不是发布者签名、Actor Grant 或 TEE 证明。该 IPC 未实现并证明双方 ActorStateDigest 的完整联合握手。应按 [[运行架构|Capsule-Architecture.zh]] 中定义的 Actor 边界决定是否还需跨 Actor 的安全通道。

Syd 对连接等受控操作施加规则，不承担应用层 RPC 消息转发。原生实验在 Hyper 测试代码中异步处理 Broker；OCI 链路使用测试程序中的 Broker；生产部署形态尚未确定。

## `.syd-3` 与 ActorAssurance 的区别

`.syd-3` 是交给 Syd 执行的规则；ActorAssurance 是验证者依据证据、规则和信任策略，对某个 Actor 在特定状态下给出的保障评定，例如 CONTROLLED、UNKNOWN 或 UNCONTROLLED。跨组件作为安全依据时，应核验验证者签名、ActorId、ActorStateDigest、证据指纹、信任策略、规则和有效期；被评估者不能自签最终保障结论。同一评定上下文中，多份被接受的结论取最弱项。

缺少证据应保持 UNKNOWN；已确认存在不符合可信边界的 Transfer 能力或 Retain，才按对应事实标记 UNCONTROLLED。确认“没有泄漏发生”不能排除未受控能力。当前状态或保障过期 / 挂起后，不得继续展示旧绿色。

当前测试已观察部分规则的执行结果，但**尚未完成签名 ActorAssurance 的签发和验收**。策略哈希是可供核对的测量值，不会自动成为可验证的证明。可信证明和 TEE 的前提见 [[TEE 与 TCB|Capsule-TEE-TCB.zh]]。

源码：[策略编译器](https://github.com/kaito-harry/actrium/blob/e539be7a6d642598bb39ae73eb07b2b9751bcfe2/crates/actr-hyper/src/capsule/policy.rs)、[Broker 实验实现](https://github.com/kaito-harry/actrium/blob/e539be7a6d642598bb39ae73eb07b2b9751bcfe2/crates/actr-hyper/src/capsule/runtime.rs)、[Workload 通信协议](https://github.com/kaito-harry/actrium/blob/e539be7a6d642598bb39ae73eb07b2b9751bcfe2/crates/actr-framework/src/guest/capsule.rs)。这些链接固定实验提交，不表示已经进入生产主分支。

来源：[[运行架构|Capsule-Architecture.zh]]、[[R04 同契约|Capsule-R04-Validation.zh]]、[[R05 OCI|Capsule-R05-Validation.zh]]、[Syd 配置格式](https://man.exherbo.org/syd.5.html)。
