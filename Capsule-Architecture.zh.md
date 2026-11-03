# Capsule 运行架构与通信

Language: Simplified Chinese (zh-CN). Last reviewed: 2026-11-03.

## 图示的边界与实现状态

以下是职责与通信关系，不能据此推断全部位于一个进程或属于不同 Actor。候选模型把 Workload、配套 Host / Broker 和装载闭包纳入同一 Actor 的实例事实；配套组件和宿主环境的实际效果仍须进入有效声明。

图中的 Unix socket 是该模型下的内部 IPC，并未证明 Actor 间端到端身份通道。如果 Broker 部署为独立 Actor，跨边界数据必须按 Actr 通道要求完成双方 ActorId / ActorStateDigest 绑定、认证、加密和抗重放，不能用本地 nonce 握手代替。仅把 Broker 拆为进程，不会自动使其成为独立 Actor。

## Syd 的预期 OCI 路径

```mermaid
flowchart LR
    H["Hyper：校验、调度、Broker"] -->|"准备 OCI bundle 与策略注解"| O["syd-oci：create / start"]
    O --> S["Syd 监督进程"]
    S -->|"启动并施加隔离"| W["Capsule Workload"]
    H <-->|"Unix socket：RPC / HostCall"| W
```

预期由启动器校验镜像和声明，准备 rootfs / OCI `config.json`，编译 `.syd-3` 策略，并将策略内容写入 `org.exherbo.syd.config` 注解，再调用 `syd-oci create/start`。宿主默认配置可能影响 Syd 配置选择，必须验证实际生效策略和固定信任材料。图是目标关系，生产 Hyper OCI 后端尚未验收。

之前同契约试验直接调用 `syd -P policy.syd-3 -- workload`，属于原生测试路径；OCI 补测使用测试启动器和 `syd-oci`，不应把两者混成已经交付的生产实现。

## Workload 与 Broker

1. 启动器准备实例专用 Unix socket 和策略；受测策略只允许连接指定 Broker；其他 FD、标准流、共享内存、挂载和设备通道仍需分别约束和验证。
2. Workload 连接 Broker，测试使用实例 nonce，并核对适用的对端进程归属。
3. Broker 发送 Actor 请求；Workload 回复。需要 Host 能力时，Workload 发起 HostCall，Broker 逐请求检查声明与 Host 授权，再调用 Host 服务。
4. Syd 约束操作，不承担业务消息转发；Workload 需实现 Capsule 通信协议。

Broker 是职责，不等于固定线程。原生实验代码在实验 Hyper 进程内使用 Tokio 异步 socket 处理逻辑，没有要求每个 Broker 对应专用线程。OCI 链路测试使用独立测试程序中的 Broker。最终生产进程边界、身份、撤销和故障处理尚待设计与验收。

## 业务生命周期与管理命令

OCI `create/start/state/kill/delete/exec` 是管理原语，Actor 初始化、请求处理、HostCall 和业务状态由上层协议管理。`create/start` 不会自动完成 Actor 身份或授权。

严格实验禁止 Workload 自行创建子进程；测试控制器调用 `exec` 是另外的管理权限。对生产版，建议默认不开放未声明的任意 exec / attach；允许时需定义其装载闭包、数据访问、审计和状态规则。程序、实际能力或环境发生影响安全事实的变化，必须切换 ActorStateDigest、同步废除旧授权并进入保障挂起；重新哈希配置并不足够。该过程尚未实测验收。

## gVisor 对照

```mermaid
flowchart LR
    H["测试适配器 / 预期 Hyper"] -->|"OCI 配置"| R["runsc"]
    R --> S["Sentry：应用内核"]
    R --> G["Gofer：受控宿主访问"]
    S --> W["Capsule Workload"]
    H <-->|"RPC / HostCall 逻辑通路"| W
    G -.->|"参与宿主 Unix 连接"| H
```

同契约实验显式启用 OCI seccomp、`network=none` 和指定 Broker socket。宿主端 peer credentials 识别到 Gofer；测试核对 Gofer 进程归属和实例 nonce，不把 Gofer PID 直接当作 guest PID。业务逻辑通路图不描述每次读写的内部数据复制路径。gVisor 后端只是测试适配器，未完成生产集成。

## 参考实现

以下源码固定在实验快照 [`e539be7a6d64`](https://github.com/kaito-harry/actrium/commit/e539be7a6d642598bb39ae73eb07b2b9751bcfe2)：

- [原生 Syd 启动、握手与 Broker 处理](https://github.com/kaito-harry/actrium/blob/e539be7a6d642598bb39ae73eb07b2b9751bcfe2/crates/actr-hyper/src/capsule/runtime.rs)。
- [声明校验与 Syd / OCI 策略编译](https://github.com/kaito-harry/actrium/blob/e539be7a6d642598bb39ae73eb07b2b9751bcfe2/crates/actr-hyper/src/capsule/policy.rs)。
- [Capsule Workload 通信协议](https://github.com/kaito-harry/actrium/blob/e539be7a6d642598bb39ae73eb07b2b9751bcfe2/crates/actr-framework/src/guest/capsule.rs)。
- [OCI 验证入口](https://github.com/kaito-harry/actrium/blob/e539be7a6d642598bb39ae73eb07b2b9751bcfe2/crates/actr-hyper/tests/oci_validation/run.py)与 [R06 / R07 后续补测脚本](https://github.com/kaito-harry/actrium/tree/e539be7a6d642598bb39ae73eb07b2b9751bcfe2/validation/capsule/20261102)。

这些是测试支架和历史实验快照，不代表当前 upstream main 或生产后端已具备相同实现。查看 [[报告与证据|Capsule-Evidence.zh]] 了解代码与测试结果的对应范围。

[[测试结论|Capsule-Assessment.zh]] · [[验收缺口|Capsule-Open-Items.zh]]
