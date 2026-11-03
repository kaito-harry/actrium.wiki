# 4. Service Host：持久 Actor 身份与 A_S

Language: Simplified Chinese (zh-CN). Last reviewed: 2026-11-03.

> 本页是 [[Service Host 专题|Service-Host.zh]] 第 4 部分，区分 Host 的 Realm 客户端身份与 Notes Service 实例的 Actor 身份。A_S 的独立公钥绑定与完整恢复协议仍是目标能力。

[[上一页：Realm membership 与 C_S|Service-Host-Realm-Membership.zh]] 说明 Host 凭什么注册。接下来要理解：**被创建出来的 Notes Service 实例是谁？**

## 4.1 注册需要两类独立材料

首次注册时，Service Host 同时提供：

- **Realm 注册授权**：C_S 签署的 client proof；
- **包来源证明**：包中已有的 manifest 与 P1 签名，不需要运行时持有 P1 私钥。

Issuer 验证后签发 ActorId 和短期 Actor credential。目标设计还要求 Host 创建或读取 A_S，并把 Actor 长期公钥、ActorId、credential 和私钥持有证明绑定起来。

```mermaid
flowchart LR
    CS["C_S<br/>Realm 客户端 key"]
    P["已签名包材料<br/>manifest + P1 签名"]
    AS["A_S<br/>Actor 长期 key（目标设计）"]
    I["Issuer"]
    ID["ActorId<br/>+ 短期 Actor credential"]
    S["Notes Service Actor"]
    H["Service Host<br/>持久化身份与续期状态"]

    CS -->|"client proof<br/>注册 / 重签 / 续期授权"| I
    P -->|"包来源证明"| I
    I -->|"分配或 reclaim ActorId，签发 credential"| ID
    AS -->|"长期公钥绑定与持有证明<br/>目标设计"| ID
    ID -->|"标识"| S
    H -->|"保存"| CS
    H -->|"保存"| AS
    H -->|"保存身份与续期状态"| ID
```

读图时要分开两条链：**C_S 与包材料进入 Issuer，解决“是否允许注册以及代码来自哪里”；A_S 与 ActorId 进入长期身份链，解决“以后还是不是同一个 Service 实例”。** 图中 A_S 的绑定明确标为目标设计，不代表现有 wire 已完成。

## 4.2 C_S 与 A_S 不识别同一个对象

| 问题 | C_S | A_S |
| --- | --- | --- |
| 识别谁 | Realm 中某成员的客户端 | 某个具体 Service Actor |
| 在哪里登记或绑定 | Membership 的 member_id 与 key_id | 目标设计中的 ActorId 与 credential Actor 公钥 claim |
| 主要用途 | join、membership 管理、register / reissue / renew client proof | 对端持有证明、ActorId reclaim、恢复与迁移 |
| 是否提供成员管理权 | 权限来自所属成员角色 | 不直接提供；仍受 membership 与成员归属约束 |

一个 Host 在一个 Realm 内可以使用已登记的 C_S 为多个获准 Actor 请求 credential；目标设计中的每个 Actor 则有自己的长期身份 key。

## 4.3 为什么 ActorId 必须持久

product v1 把持久 ActorId 视为关键路径，因为 Attach URI、历史、收藏、Service Inventory 和精确重连都依赖它。

以下操作不应改变 Service 的 ActorId：

- Actrium / Service 进程重启；
- credential 正常续期或满足条件的重新认证；
- signaling reconnect 或 Provider failover；
- endpoint、IP、P2P / TURN 路径变化；
- Realm 内主机迁移。

以下操作产生新 ActorId：

- 创建新 Service；
- Service 升级为新 Program Release；
- 迁移到另一个 Realm；
- 长期 key 被撤销且不能恢复；
- 显式 clone / fork。

ActorId 是公开的逻辑身份和寻址信息，不是 bearer secret。知道 ActorId 不等于有权连接，仍需 credential、ACL、会话验证和 Service 授权。

## 4.4 不能把什么当成 A_S

以下材料各有用途，但都不能直接证明独立 A_S 绑定已经实现：

- 包签名 public key；
- Realm 客户端 key C_S；
- renewal token；
- 当前注册响应中的短期 credential；
- Host 证据键或设备证明 key。

目标设计中的 A_S 公钥绑定、持有证明与 reclaim 语义仍需由正式协议定义，不能从概念图反推现有 wire 字段。

## 下一部分

Service 的持久身份已经明确，接下来回答：**这个实例持有哪些数据和能力，Front 又为什么不能直接访问它们？**

[[下一页：Workspace 与 Service Host Broker|Service-Host-Workspace.zh]] · [[返回专题导览|Service-Host.zh]]

---

依据：`02-domain-model.zh.md`、`07-realm-network-and-identity.zh.md`，路径相对于 Actrium 仓库的 `docs/product/actrium-v1/`。
