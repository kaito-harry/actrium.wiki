# 7. Service Host：信令、连接恢复与应用 Ready

Language: Simplified Chinese (zh-CN). Last reviewed: 2026-11-03.

> 本页是 [[Service Host 专题|Service-Host.zh]] 第 7 部分，说明 Service 如何被找到，以及为什么 signaling presence 不能直接代表应用可用。

[[上一页：Service 创建事务与生命周期|Service-Host-Lifecycle.zh]] 已说明 Service 如何创建和运行。最后需要区分：**逻辑身份、网络在线状态和业务可用状态。**

## 7.1 信令、STUN 和 TURN 分别做什么

Realm 可以委派信令、STUN 和 TURN，但这些基础设施不等于 Realm 本身，也不保存 Service 的业务状态：

- **信令**负责 presence、ActorId 到当前连接的临时映射、类型发现、协商转发和 ACL 初筛；
- **STUN / TURN**帮助建立网络路径，TURN 使用短期、限 audience 的中继凭据；
- **Peer handshake**验证 Actor credential、目标设计中的 Actor key 持有证明和防重放材料；
- **Service**独立执行成员、实例和业务级授权。

信令可以发现和转发，但不应能够伪造任意 Actor 身份、解密应用消息、获得 Workspace capability 或绕过 Service ACL。

## 7.2 恢复不能更换逻辑身份

以下网络变化不应改变持久 ActorId：

- signaling reconnect；
- Provider failover；
- P2P 与 TURN 切换；
- endpoint 或 IP 变化；
- credential 续期后的连接重建；
- 满足条件的 Realm 内主机迁移。

online / offline 描述的是当前 reachability，不是 Service 是否还存在，也不是 ActorId 是否应该重新分配。

## 7.3 从加入到 Ready 是多个独立阶段

```mermaid
flowchart LR
    A["membership joined"] --> B["Actor credential issued"]
    B --> C["signaling connected<br/>网络 presence"]
    C --> D["Service on_start 完成"]
    D --> E["Workspace lease<br/>必要 capability 就绪"]
    E --> F["应用 Ready"]
    F --> G["Front Attach<br/>业务授权"]

    C -. "只证明网络在线" .-> P["presence<br/>不是 Ready"]
    D -. "初始化失败" .-> X["failed / not-ready"]
    E -. "资源未就绪" .-> X
```

这张图故意把 **presence 放在 Ready 之前，而不是画成同一个状态**。它表达目标上的就绪门槛：初始化或 Workspace 未就绪时，即使信令在线，也必须停留在 failed / not-ready，不能让 Front 把在线记录解释为应用可用。

信令在线只表示网络 presence。目标设计要求 Host 在包、身份、存储、Workspace、broker 和业务初始化完成之后，再对外宣称应用可用；仅有 presence 不足以让 Front 展示 Ready。

如果实现允许信令登记早于 workload `on_start`，就必须：

1. 把 presence 与 application readiness 分开建模；
2. 在发现、Attach 或 UI 层设置明确的 readiness gate；
3. 在初始化失败时保留 failed / not-ready 状态，而不是显示已可用；
4. 避免 Front 因看到在线记录就假设 Workspace 和业务会话已经可建立。

## 7.4 Ready 之后仍由 Service 授权

网络通道建立和应用 Ready 都不等于某个用户自动获得业务权限。Front 是不受信客户端，Service 仍需验证：

- Realm 与 Actor credential；
- Front type 到 Service type 的 Realm ACL；
- Attach / Resume 会话；
- member、role、实例与业务权限；
- Workspace 和具体命令的授权范围。

因此，完整链路应理解为：

```text
网络可达
→ 对端身份可信
→ 协议与 Program Release 兼容
→ 应用状态 Ready
→ 当前 Front / 用户获准执行具体操作
```

[[返回专题导览|Service-Host.zh]] · [[继续阅读：Publisher 到手机加入 Realm 的完整时序|Realm-Publisher-To-Membership.zh]]

---

依据：`06-runtime-and-protocol.zh.md`、`07-realm-network-and-identity.zh.md`、`08-workspace-lifecycle-and-storage.zh.md`，路径相对于 Actrium 仓库的 `docs/product/actrium-v1/`。
