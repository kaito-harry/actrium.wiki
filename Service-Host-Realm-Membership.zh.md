# 3. Service Host：Realm membership 与 C_S

Language: Simplified Chinese (zh-CN). Last reviewed: 2026-11-03.

> 本页是 [[Service Host 专题|Service-Host.zh]] 第 3 部分，回答“Host 属于哪个信任域，以及凭什么申请 Actor credential”。

[[上一页：Program Release 与包验证|Service-Host-Package.zh]] 解决“运行什么”。本页解决“谁允许它在这个 Realm 中注册和运行”。

## 3.1 Service Host 如何加入 Realm

管理员与 Service Host 是两个独立客户端。本例不为 Service Host 新建一个成员，而是让 owner 管理客户端创建指向同一 owner member 的“添加客户端”邀请：

```mermaid
sequenceDiagram
    autonumber
    participant O as owner 管理客户端
    participant H as Service Host
    participant M as Membership

    O->>M: create_invite，指向 owner member_id
    M-->>O: 同一 owner 的添加客户端邀请
    O-->>H: 安全交付邀请
    H->>H: 生成并保存独立 C_S
    H->>M: join，提交邀请与 C_S 公钥，由 C_S 签名
    M->>M: 验证持有证明，原子消费邀请并登记公钥
    M-->>H: 同一 member_id，独立 key_id，role=owner
    Note over H,M: Realm membership 已登记，但尚未取得 Service Actor credential
```

图中最重要的结果是 **member 相同、客户端 key 不同**。最后一个 Note 也划出了本页边界：join 完成只表示 Host 已登记为 Realm 客户端，不代表 Notes Service 已注册或已获得 credential。

join 成功后，Service Host 得到：

- 与 owner 管理客户端相同的 `member_id`；
- 属于本 Host 的独立 `key_id`；
- owner 角色对应的注册权限。

同一 member 的多台客户端因此可以分别撤销和审计，不需要共享一把 Realm 客户端 key。

## 3.2 C_S 证明什么

C_S 后续用于签署 register / reissue / renew 的 client proof。它回答的是：

> **这个请求是否来自该 Realm 中一个已登记、未撤销、属于 active 成员的客户端？**

首次注册 Realm Profile 所指的实例 Service 时，Issuer 还会检查：

- C_S 是否属于 active owner 客户端；
- 请求 Realm、Provider、请求体 digest、时间窗口和 nonce 是否匹配；
- 请求的 Service publisher / program 是否命中 owner-only 规则；
- 包来源材料是否独立通过验证。

C_S 是 **Realm 注册授权**，不是包来源证明，也不是 Service Actor 的长期身份。

## 3.3 三个容易混淆的边界

1. **C_S 不是 A_S**：C_S 识别 Realm 中的成员客户端；A_S 识别具体 Service Actor。
2. **membership 不等于 Actor credential**：join 只登记成员客户端，后续还要注册 Actor 并取得 credential。
3. **owner 权限需要纳入部署风险**：本例的 C_S 属于 owner 客户端，泄露后的影响可能超出 Service 运行本身，包括成员、邀请和 Realm 管理操作。

邀请响应丢失时，Host 应使用同一把 C_S 和同一邀请重试，每个请求信封采用新的 nonce 与签名，而不是重新生成客户端身份。

## 下一部分

Host 已获得 Realm 注册授权，接下来回答：**Notes Service 这个具体实例由什么身份标识，重启后如何保持同一个 ActorId？**

[[下一页：持久 Actor 身份与 A_S|Service-Host-Actor-Identity.zh]] · [[返回专题导览|Service-Host.zh]]

---

依据：`07-realm-network-and-identity.zh.md`、`actr/protocols/realm-membership.zh.md`，路径分别相对于 Actrium 仓库的 `docs/product/actrium-v1/` 与仓库根目录。
