# Service Host：角色、身份与运行职责

Language: Simplified Chinese (zh-CN). Last reviewed: 2026-11-03.

> 场景沿用 [[从 Publisher 注册到手机加入 Realm|Realm-Publisher-To-Membership.zh]]：dev.xxx.dev 发布 Notes，askaway.chat 运营 Realm Infra Provider，dev 的 Service Host 运行 notes@askaway.chat 的 Notes Service。
>
> 本专题按**理解顺序**组织概念，不规定所有实现必须严格按同一顺序执行，也不据概念步骤发明新的 wire API。product v1 与本专题均为目标设计；目标能力不表示当前代码已全部实现。

理解 Service Host，最方便的顺序是：

```text
角色与部署
→ Program Release 与包验证
→ Realm membership 与 C_S
→ 持久 Actor 身份与 A_S
→ Workspace 与 Service Host Broker
→ Service 创建事务与生命周期
→ 信令、连接恢复与应用 Ready
```

也就是：**先知道运行什么，再知道它是谁；先准备好身份和状态，再启动，最后才上线。**

## 专题目录

| 顺序 | 独立页面 | 本页回答的问题 |
| --- | --- | --- |
| 1 | [[角色与部署|Service-Host-Deployment.zh]] | Service Host 在哪里，和 Service、Realm、Provider 有什么关系？ |
| 2 | [[Program Release 与包验证|Service-Host-Package.zh]] | 将要运行的代码是哪一版，Service Host 和手机分别加载什么？ |
| 3 | [[Realm membership 与 C_S|Service-Host-Realm-Membership.zh]] | Host 属于哪个信任域，凭什么注册和续期？ |
| 4 | [[持久 Actor 身份与 A_S|Service-Host-Actor-Identity.zh]] | Notes Service 实例是谁，重启后如何保持同一个 ActorId？ |
| 5 | [[Workspace 与 Service Host Broker|Service-Host-Workspace.zh]] | Service 持有哪些数据和能力，Front 为什么不能直接访问？ |
| 6 | [[Service 创建事务与生命周期|Service-Host-Lifecycle.zh]] | 如何创建、启动、停止、恢复和升级？ |
| 7 | [[信令、连接恢复与应用 Ready|Service-Host-Network-Readiness.zh]] | 别人怎样找到 Service，什么时候才算真正可用？ |

## 整体关系

```text
Service Host
├── 部署与运行配置
├── 已验证的 Program Release
├── Realm 客户端授权：C_S
├── Service Actor 长期身份：A_S（目标设计）
├── Workspace 与 capability
├── 可恢复的创建事务和生命周期
└── 与 application readiness 分开管理的网络 presence
```

Notes Service 则在这个宿主边界内执行业务、管理应用会话并实施最终授权。Service Host 管理“怎样运行”，Notes Service 决定“业务上允许什么”。

## 阅读时需要保持的边界

- **C_S ≠ A_S**：前者识别 Realm 中的成员客户端，后者识别具体 Service Actor；
- **membership ≠ Actor credential**：加入 Realm 后还要注册 Actor；
- **包签名 ≠ Realm 授权**：代码来源和实例准入分别验证；
- **Workspace 归 Service**：Front 不直接持有路径、Provider credential 或底层锁；
- **lifecycle ≠ reachability ≠ health ≠ attachment**：这些状态维度分别记录；
- **signaling connected ≠ application Ready**：在线不代表初始化、Workspace 和业务会话已就绪。

## 如何阅读

- 想先建立整体概念：按第 1 页到第 7 页顺序阅读；
- 想查某个职责：直接进入对应独立页面；
- 想看具体消息顺序：继续阅读 [[Publisher 到手机加入 Realm 的完整时序|Realm-Publisher-To-Membership.zh]]。

本专题是帮助理解目标设计的导航与专题集合，不代替冻结协议或实现验收记录。

[[从第 1 页开始：角色与部署|Service-Host-Deployment.zh]] · [[首页|Home]]
