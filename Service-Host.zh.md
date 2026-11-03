# Service Host：角色、身份与运行职责

Language: Simplified Chinese (zh-CN). Last reviewed: 2026-11-03.

> 场景沿用 [[从 Publisher 注册到手机加入 Realm|Realm-Publisher-To-Membership.zh]]：dev.xxx.dev 发布 Notes，askaway.chat 运营 Realm Infra Provider，dev 的 Service Host 运行 notes@askaway.chat 的 Notes Service。
>
> 本文按**理解顺序**组织概念，不规定所有实现必须严格按同一顺序执行，也不据概念步骤发明新的 wire API。product v1 与本文均为目标设计；目标能力不表示当前代码已全部实现。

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

## 1. 角色与部署

先区分四件事：谁发布程序，谁治理实例，谁运行 Service，以及谁提供 Realm 基础设施。

本例中，dev.xxx.dev 发布 Notes 程序；askaway.chat 的运营者为 notes@askaway.chat 提供 Realm 基础设施；dev 管理员成为该实例的 owner，并在自己管理的 Service Host 上运行 Notes Service。普通用户的手机 Actrium 运行 Notes 的前端 Guest，再通过 Primary Service 访问业务状态和 Workspace。

```text
dev.xxx.dev
Publisher
发布 Publisher Profile 和 Notes Program Release
                         │
                         │ Service workload、Keel Guest、contract
                         ▼
┌─────────────────────────────────────────────────────┐
│                notes@askaway.chat                   │
│              一个 Notes 应用实例 / Realm             │
│                                                     │
│  dev Service Host              手机 Actrium Host     │
│  ┌──────────────────┐          ┌──────────────────┐ │
│  │ Notes Service    │◄────────►│ Notes Front      │ │
│  │ Service Actor    │  会话    │ Keel Guest       │ │
│  │ Workspace 能力   │          │ 用户界面         │ │
│  └──────────────────┘          └──────────────────┘ │
└─────────────────────────────────────────────────────┘
                         ▲
                         │ Issuer、Membership、信令、STUN/TURN
                         │
              askaway.chat Realm Infra Provider
```

| 角色或对象 | 本例中的部署位置 | 主要职责 | 不应误解为 |
| --- | --- | --- | --- |
| Publisher | dev.xxx.dev | 发布 Publisher Profile 和 Notes Program Release | Realm 或 Service 的运营者 |
| Realm | notes@askaway.chat | 实例的信任、身份与治理边界 | 一台信令服务器 |
| Realm owner | dev 管理员 | 管理成员、邀请和实例配置 | askaway 运营者 |
| Realm Infra Provider | askaway.chat | 提供 Issuer、Membership、信令和 ICE | Notes Service 本身 |
| Service Host | dev 管理的 Actr Host | 运行 Service，持有宿主身份和能力 | Notes 的业务逻辑 |
| Notes Service | Service Host 中的 Actor | 处理业务、会话、实例状态与 Workspace | 一台物理服务器 |
| 手机 Actrium Host | 用户的 Actrium 应用 | 运行 Front / Guest，连接 Primary Service | Service 或 Workspace 的持有者 |

本例采用以下部署选择：

- askaway 运营者代建 Provider 域名下的 Realm；
- dev 管理员通过 owner 邀请取得实例管理权；
- Notes Service 由 dev 独立托管，不由 askaway 托管；
- 手机只运行 Front / Keel Guest，不持有 Service 的 Workspace 路径、Provider credential 或底层锁。

## 2. Program Release 与包验证

角色明确后，下一个问题是：**Service Host 和手机各自从 Notes 包中取得什么？**

一个 Actrium Program Release 是不可变的程序版本，固定到精确 coordinate 和 package digest。目标包模型中：

- Primary Service workload 是可执行主体；
- Keel Guest、Front–Service contract、图标和其他资源受 manifest 签名与 hash 绑定；
- Actrium 扩展声明前台入口、能力、组件、Workspace 和兼容范围；
- Front Host 与 Keel Host 随 Actrium 客户端发布，不由 Publisher 在包中替换。

因此，同一个发布包服务两个不同的运行角色：

| 使用方 | 从包中取得什么 | 不取得什么 |
| --- | --- | --- |
| Service Host | 已验证的 Service workload、contract 和运行声明 | Publisher 的 P0/P1 私钥 |
| 手机 Actrium Host | 已验证的 Keel Guest bytes、contract 和前台声明 | Service 的 Workspace credential 或替代 Front Host |

Service Host 在把代码交给运行时之前，需要完成目标验证链：

```text
Realm Profile 中的 package.href / sha256 / type
→ HTTPS 下载与大小限制
→ 完整包 SHA-256
→ Publisher Profile 的域名、有效期与 P0 签名
→ manifest 的 P1 key 与签名
→ ZIP 结构限制
→ manifest 身份与 package.type
→ workload、contract、资源 hash 与 ABI/策略检查
→ 已验证包或 content-addressed cache
```

任何一步失败，都不应把部分内容交给 Service runtime。这里的“包验证通过”只证明本机准备运行的代码满足来源和完整性要求，不证明远端对端实际运行了相同代码。

依据：`02-domain-model.zh.md`、`05-program-package-and-distribution.zh.md`。

## 3. Realm membership 与 C_S

知道运行什么之后，再理解：**这台 Host 在哪个信任域中，凭什么申请 Actor credential？**

本例中，owner 管理客户端为同一个 owner member 创建“添加客户端”邀请。Service Host 使用独立生成的 C_S 兑换邀请，join 成功后得到：

- 与 owner 管理客户端相同的 `member_id`；
- 属于本 Host 的独立 `key_id`；
- owner 角色对应的注册权限。

C_S 后续用于签署 register / reissue / renew 的 client proof。它回答的是：

> **这个请求是否来自该 Realm 中一个已登记、未撤销、属于 active 成员的客户端？**

需要保持三个边界：

1. C_S 是 Realm 客户端 key，不是 Notes Service 的长期 Actor key；
2. membership 登记完成不等于已经取得 Actor credential；
3. C_S 在本例中属于 owner 客户端，权限不仅限于启动 Service，部署时应把它的泄露风险纳入威胁模型。

依据：`07-realm-network-and-identity.zh.md`、`actr/protocols/realm-membership.zh.md`。

## 4. 持久 Actor 身份与 A_S

有了 Realm 准入后，才能清楚地区分：**Host 的客户端身份**与**Notes Service 实例的 Actor 身份**。

首次注册时，Service Host 同时提供两类独立材料：

- **Realm 注册授权**：C_S 签署的 client proof；
- **包来源证明**：包中已有的 manifest 与 P1 签名，不需要运行时持有 P1 私钥。

Issuer 验证后签发 ActorId 和短期 Actor credential。目标设计还要求 Host 创建或读取 A_S，并把 Actor 长期公钥、ActorId、credential 和持有证明绑定起来。

| 问题 | C_S | A_S |
| --- | --- | --- |
| 识别谁 | Realm 中某成员的客户端 | 某个具体 Service Actor |
| 在哪里登记或绑定 | Membership 的 member_id 与 key_id | 目标设计中的 ActorId 与 credential Actor 公钥 claim |
| 主要用途 | join、membership 管理、register / reissue / renew client proof | 对端持有证明、ActorId reclaim、恢复与迁移 |
| 是否提供成员管理权 | 权限来自所属成员角色 | 不直接提供；仍受 membership 与成员归属约束 |

product v1 把持久 ActorId 视为关键路径。重启、credential 续期、信令切换、进程位置变化或 Realm 内迁移不应改变 Service 的逻辑身份；创建新 Service、升级为新 Program Release、迁移到另一个 Realm 或显式 clone/fork 则会产生新 ActorId。

A_S 的独立公钥绑定和完整恢复协议仍是目标能力，不能把现有包签名 key、renewal token 或 client proof 当作 A_S 已实现。

依据：`02-domain-model.zh.md`、`07-realm-network-and-identity.zh.md`。

## 5. Workspace 与 Service Host Broker

知道 Service 是谁之后，再理解它持有哪些数据和能力。

核心规则是：

> **Workspace 归 Service，Front 只通过 Service ActorId 连接；Front 不需要知道 Workspace 的原始路径、Provider credential 或锁。**

Service Host 通过 WorkspaceBinding 和 Service Host Broker 向 workload 提供受控能力，例如：

- Workspace capability 与 lease；
- 按 Actor 实例隔离的存储；
- Actor call / tell / discover 的声明子集；
- outbound HTTPS allowlist；
- secret reference、clock、random、logging；
- resource limit 与 lifecycle snapshot / restore。

包中的 capability 声明只是申请，不是实际授权。有效能力应理解为：

```text
package requested
∩ Host supported
∩ user/admin granted
∩ platform allowed
∩ current session scope
```

`requirement`、`provisioning`、`access` 和 `providers` 是 Workspace 的独立维度，不能合并成一个模糊开关。创建 Service 时，必要的 WorkspaceBinding、实例目录和权限授予也需要进入可恢复的创建事务，而不是等 workload 启动后临时补齐。

依据：`05-program-package-and-distribution.zh.md`、`06-runtime-and-protocol.zh.md`、`08-workspace-lifecycle-and-storage.zh.md`。

## 6. Service 创建事务与生命周期

到这里，再把包、Realm、Actor 身份、Workspace 和存储组合成完整的 Service。

product v1 的 CreationIntent 可以按本文前面的概念顺序理解为：

```text
PackageVerified
→ UserApproved / Realm 准备完成
→ IdentityAllocated
→ StorageCommitted / WorkspaceBinding
→ ServiceStarted
→ 网络接入
→ FrontAttached / Completed
```

每一阶段都应可重入。`result_actor_id` 一旦写入不得换 ID；身份已经签发后，失败不能靠“假装完全回滚”来复用同一身份，而应保留恢复记录或 tombstone。

Service 生命周期独立于 Tab / Front：

```text
Creating → Stopped → Starting → Running ↔ Suspended
Stopped / Running → Migrating
Running → Stopping → Stopped
Stopped → Trashed → Deleting → Deleted
```

理解这些状态时，还要把以下维度分开：

- **desired state**：running、stopped、archived；
- **reachability**：online、offline、unreachable、unknown；
- **health**：healthy、degraded、failed、unknown；
- **attachment**：idle、leased、occupied；
- **placement**：local、remote。

关闭 Tab 不删除 Service；Front 崩溃后可以重建并重新 Attach；Service 停止或进入回收站也不等于删除 Workspace。升级则通过显式迁移创建新 Actor，而不是原地替换同一个 Actor 的 workload digest。

依据：`03-user-experience.zh.md`、`08-workspace-lifecycle-and-storage.zh.md`。

## 7. 信令、连接恢复与应用 Ready

最后才讨论别人怎样找到 Service，以及什么时候才算真正可用。

Realm 可以委派信令、STUN 和 TURN，但这些基础设施不等于 Realm 本身，也不保存 Service 的业务状态：

- 信令负责 presence、临时地址映射、类型发现、协商转发和 ACL 初筛；
- TURN 使用短期、限 audience 的中继凭据；
- Peer handshake 验证 Actor credential、目标设计中的 Actor key 持有证明和防重放材料；
- Service 仍须独立执行成员、实例和业务级授权；
- Provider failover、P2P / TURN 切换和断线恢复不得改变持久 ActorId。

尤其要区分：

```text
membership joined
≠ Actor credential issued
≠ signaling connected
≠ Service on_start 已完成
≠ Workspace lease 与必要 capability 已就绪
≠ 应用 Ready
```

信令在线只表示网络 presence。目标设计要求 Host 在包、身份、存储、Workspace、broker 和业务初始化完成之后再对外宣称应用可用；仅有 presence 不足以让 Front 展示 Ready。

如果实现允许信令登记早于 workload `on_start`，就必须把 presence 与 application readiness 分开建模，并在发现、Attach 或 UI 层设置明确的 readiness gate，不能把“已上线”当成“已完成初始化”。

依据：`06-runtime-and-protocol.zh.md`、`07-realm-network-and-identity.zh.md`、`08-workspace-lifecycle-and-storage.zh.md`。

## 总结

Service Host 不是单一的“启动进程”动作，而是以下职责的组合：

```text
部署角色
+ 可信代码
+ Realm 客户端授权
+ 持久 Actor 身份
+ Workspace 与 capability
+ 可恢复的创建和生命周期
+ 与 readiness 分离的网络 presence
```

Notes Service 则在这个宿主边界内执行业务、管理应用会话并实施最终授权。先分清这两层，再继续阅读 [[Publisher 到手机加入 Realm 的完整时序|Realm-Publisher-To-Membership.zh]]，会更容易理解每个步骤由谁执行、使用哪把 key，以及失败应停在哪一层。

---

以上 product v1 文档路径均相对于 Actrium 仓库的 `docs/product/actrium-v1/`；协议与源码路径均相对于 Actrium 仓库。本页是帮助理解目标设计的专题说明，不代替冻结协议或实现验收记录。

[[首页|Home]]
