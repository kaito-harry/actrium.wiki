# Actrium Wiki

Language: Simplified Chinese (zh-CN). Last reviewed: 2026-11-03.

[在线文档目录（GitHub Pages）](https://kaito-harry.github.io/actrium/)

这里集中整理 Actrium 技术方案与验证记录。当前收录的专题：

## Capsule / 容器运行

这是候选容器 Profile 的研究文档，不是 actr 已发布的容器后端规范。区分 **方案 / 实测 / 未验收**；当前规范使用 ActorStateDigest 和 Actor Grant。[[本次审阅与依据|Capsule-Review-20261103.zh]]。

- [[Capsule 概览与术语|Capsule-Overview.zh]] — Capsule、Workload、Broker、Syd 策略和信任边界。
- [[运行架构与通信|Capsule-Architecture.zh]] — Syd 原生测试、预期 OCI 路径及 gVisor 对照。
- [[实验结论与选型|Capsule-Assessment.zh]] — 测试环境、结论、性能口径与未完成验收。
- [[验收缺口与后续工作|Capsule-Open-Items.zh]] — 独立期限、材料绑定、生命周期、硬件与证据。
- [[常见问题|Capsule-FAQ.zh]] — 本次会话中讨论的问题与答案。
- [[声明与 Broker 授权|Capsule-Policy-Broker.zh]]
- [[控制方崩溃与独立收口|Capsule-Independent-Closure.zh]]
- [[TEE、TCB 与执行绑定|Capsule-TEE-TCB.zh]]
- [[路线重评条件|Capsule-Decision-Gates.zh]]
- [[报告与证据索引|Capsule-Evidence.zh]] — 原始方案和 R04–R07 报告。
- [[调研总结|Capsule-Research-Summary.zh]] — 阶段结论、实测边界与后续验收顺序。

## Realm / 身份与发布

- [[从 Publisher 注册到手机加入 Realm：完整时序|Realm-Publisher-To-Membership.zh]] — Publisher 注册、Realm 创建、owner 与 Service 加入、普通用户邀请的目标时序与密钥边界。
- [[Service Host：角色、身份与运行职责|Service-Host.zh]] — 七篇专题的导览，按理解顺序展开 Service Host 的职责与边界。
  - [[1. 角色与部署|Service-Host-Deployment.zh]]
  - [[2. Program Release 与包验证|Service-Host-Package.zh]]
  - [[3. Realm membership 与 C_S|Service-Host-Realm-Membership.zh]]
  - [[4. 持久 Actor 身份与 A_S|Service-Host-Actor-Identity.zh]]
  - [[5. Workspace 与 Service Host Broker|Service-Host-Workspace.zh]]
  - [[6. Service 创建事务与生命周期|Service-Host-Lifecycle.zh]]
  - [[7. 信令、连接恢复与应用 Ready|Service-Host-Network-Readiness.zh]]

**Capsule 当前状态：** Syd 在单任务、静态 PIE、Broker-only 等受测条件下具备技术可行性；最终 Capsule 安全目标、生产后端和 ActorAssurance 尚未验收。实验 Hyper 接入是测试支架。请按各报告的日期和范围解读。

## Actrium V1 / Realm 启动流程

从收到邀请到启动程序并完成首次 RPC，涵盖域名与角色、整体架构、交互时序，以及客户端和服务端的操作步骤。

[在线查看完整网页](https://kaito-harry.github.io/actrium/realm-launch-flow/)

将 [HTML 源文件](https://raw.githubusercontent.com/wiki/kaito-harry/actrium/assets/realm-launch-flow.zh.html)另存为 `realm-launch-flow.zh.html`，即可用浏览器离线打开。

[![Actrium V1 Realm 启动流程预览](https://raw.githubusercontent.com/wiki/kaito-harry/actrium/assets/realm-launch-flow.zh.png)](https://raw.githubusercontent.com/wiki/kaito-harry/actrium/assets/realm-launch-flow.zh.png)
