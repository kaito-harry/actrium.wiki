# 从 Publisher 注册到手机加入 Realm：完整时序

Language: Simplified Chinese (zh-CN). Last reviewed: 2026-11-03.

> 场景：dev.xxx.dev 发布 Notes；askaway.chat 基于 Loran 运营 Realm Infra Provider；应用实例为 notes@askaway.chat。<br>
> 修订日期：2026-11-03。设计与代码参考基线：pr305-run，fff3ce0357。<br>
> 本文是目标设计的场景化说明。图中出现的目标能力，不表示该基线或 PR #305 已全部实现。

本页把原目标设计文档整理为 Wiki 分节 **Realm / 身份与发布** 下的专题页。正文保留完整时序、角色、密钥和失败边界；规范与实现引用以 Actrium 仓库中的路径标注，不在 Wiki 内复制。

## 1. 场景、角色与阅读方式

本例的目标是：开发方发布一个 Notes 程序，askaway 为其创建 Realm，开发方运行该实例的 Service，普通用户通过手机兑换邀请并加入该 Realm。

| 角色或对象 | 本例中是谁 | 负责什么 |
| --- | --- | --- |
| Publisher | dev.xxx.dev | 发布 Publisher Profile 和已签名的 Notes 程序包 |
| Realm Infra Provider 运营者 | askaway.chat 的运营团队 | 部署并运营 Issuer、Signer、Membership、信令、STUN/TURN 等服务 |
| Realm | notes@askaway.chat | 一个 Notes 应用实例的逻辑信任与治理域 |
| Realm owner | dev 的实例管理员 | 兑换 owner 邀请后，管理该 Realm 的成员和应用权限 |
| Service Host | dev 管理的一台服务器上的 Actr Host | 运行 Notes Service，持有其 Actor 身份与 Workspace capability |
| Notes Service | 运行在上述宿主中的 Actor | 执行业务、管理应用会话、访问实例状态与 Workspace |
| 手机 Actrium Host | 用户安装的 iOS / Android Actrium | 验证 Realm 域名与 Profile，保存客户端 key，兑换邀请并登记成员身份 |

本例做以下明确约定：

- 程序版本为 `dev.xxx.dev/Notes@1.0.0`；示例包地址为 `https://dev.xxx.dev/releases/Notes-1.0.0.actr`。地址只是示例，包也可以放在其他 HTTPS/CDN 位置。
- Realm 域名是 askaway.chat，所以 Realm 签名信任根由 askaway 持有。dev 的 Publisher 身份与 Realm owner 身份分别建立。
- v1 中，Provider 域名下的 Realm 由其运营者代建；dev 向运营者提交需求的页面、工单或内部接口不属于标准 Realm 管理协议。
- 本例由 dev 的管理员成为 owner，并由 dev 单独运行 Service Host。基础设施托管与业务 Service 托管是两个部署选择。
- 使用可读 RealmId `notes` 是显式选择；产品默认可以生成随机 RealmId。
- 文档中的“Issuer”“信令”等都是逻辑服务，可以由多个进程或副本提供。正式协议中的 `provider.id` 等字段名沿用原规范。
- 图中写明“目标设计”或“概念步骤”的消息不代表已经冻结的 API；尤其不能据图发明 challenge、ticket、Resume 的请求格式。

本文覆盖 Publisher 注册、程序包发布、Realm 创建、owner 加入、Service 启动和普通用户邀请，以手机完成 Realm membership 登记为终点。

依据：领域模型（`02-domain-model.zh.md`）、Realm 与身份（`07-realm-network-and-identity.zh.md`）、Realm Profile §7.3（`actr/protocols/realm-profile.zh.md`）。

## 2. 整条链路中的 key 与凭据

以下别名只用于阅读时序图，不是新增的协议字段。

| 别名 | 持有方 | 用途 |
| --- | --- | --- |
| P0：Publisher Profile 签名 key | dev 的发布管理系统 | 签 Publisher Profile 和 `register_publisher` 管理请求 |
| P1：Package 签名 key | dev 的构建发布系统 | 对包中的原始 manifest bytes 签名；公钥由已签名 Publisher Profile 公布 |
| R：Realm 签名 key | askaway 的域名签名服务 | 签署 askaway.chat 下的 Realm Profile，建立该域名下 Realm 的信任根 |
| I：Realm issuer key | askaway 的 Issuer / Signer | 为 notes@askaway.chat 签发 Actor credential；其公钥列在 Realm Profile 的 `issuer.keys` |
| C_O：owner 管理客户端 key | dev 管理员的客户端 | 兑换 owner 邀请，签成员管理和邀请请求；只用于这个 Realm |
| C_S：Service Host 的 Realm 客户端 key | dev 的 Service Host | 用于 join；登记为 owner 的一个客户端后，签申请、重签、续期 Actor credential 的 client proof |
| C_M：手机的 Realm 客户端 key | 手机安全存储 | 兑换用户邀请，登记手机在此 Realm 中的客户端身份，并签后续获准的 membership 请求 |
| A_S：Service Actor 长期身份 key | Service Host 安全存储 | 目标设计中绑定某个 Service ActorId，参与对端身份持有证明，以及该 Actor 身份恢复 |

P0、P1、R、I 各司其职。运行 Service 或手机客户端，不需要拿到 Publisher 的 P0/P1 私钥。

| 非 key 的材料 | 用途与关系 |
| --- | --- |
| 邀请 secret | 一次性随机 bearer secret；用于授权加入或添加客户端，不是 Realm key |
| Actor credential | I 签出的短期身份与 claims，包含成员、客户端和角色等信息 |
| Signaling ticket | 目标设计中的短期、限 audience 接入凭据；具体签发接口仍需冻结 |
| TURN credential | 短期中继授权；由 Issuer 或授权 broker 提供，不能用公开配置代替 |

不同客户端独立生成 Realm 客户端 key；多台客户端可属于同一个成员。Realm 客户端 key 不跨 Realm 复用。A_S 的公钥绑定、持有证明与持久身份是目标设计要求，不能直接当成当前 wire 已具备的字段。

依据：Publisher 身份与包签名（`05-program-package-and-distribution.zh.md`）、Membership（`actr/protocols/realm-membership.zh.md`）、Actor 身份（`07-realm-network-and-identity.zh.md`）。

### 2.1 C_S 与 A_S 分别识别什么

两把 key 均由 Service Host 管理，但识别的对象不同：C_S 对应“这个 Realm 中的一个成员客户端”，A_S 对应“某个具体 Service Actor 的长期身份”。一个 Host 在一个 Realm 内可用已登记的客户端身份申请多个获准 Actor 的凭证；目标设计中的每个 Actor 有自己的身份 key。

| 问题 | C_S：Realm 客户端 key | A_S：Service Actor 身份 key |
| --- | --- | --- |
| 谁生成 | Service Host 加入该 Realm 时生成 | 目标设计中，在创建 Service Actor 时生成并持久化 |
| 公钥和身份绑定到哪里 | Membership 登记到 member_id 与客户端 key_id | 目标设计中与 ActorId 及其 credential 的 Actor 公钥 claim 绑定 |
| 向谁证明什么 | 向 Membership / Issuer 证明请求来自这把已登记客户端 key 的持有方 | 向对端或身份恢复入口证明持有该 Actor 的长期身份 |
| 主要使用步骤 | 签 join、按角色执行 membership 管理，以及 register / reissue / renew 的 client proof | Actor 身份绑定、Peer handshake 的持有证明，以及保留同一 ActorId 的恢复或迁移 |
| 本例中的权限来源 | 先兑换指向 owner 成员的客户端邀请；初次注册 Notes Service 要求 owner | Actor key 本身不赋予成员管理权，恢复仍受 membership 和成员归属约束 |
| 当前参考代码状态 | 已定义 Realm 客户端签名证明及注册/续期等使用方式 | 产品目标已定义；当前 RegisterRequest / IdentityClaims 尚未表达独立 Actor 公钥绑定，完整链路不能视为已经实现 |

例如，首次启动 Notes Service：Service Host 用 C_S 对注册请求的 client proof 签名，Issuer 检查它是否属于该 Realm 的 active owner 客户端；包来源另外由 P1 预签的 manifest 证明。按目标设计，随后还要把 A_S 公钥绑定到取得的 Service ActorId / credential，使手机在 Peer handshake 中能确认对端持有该 Actor 身份。

后续正常续期仍用 C_S 提交客户端证明。Service 重启、断网重连或位置变化时，目标设计要求保留 A_S 和同一 ActorId；把 Actor 移到同一成员的另一个客户端时，要同时满足 Actor 身份持有证明与新客户端的 membership 授权。当前 wire 中的 `signing_public_key` 是包签名公钥字段，不能用它代替 A_S 公钥绑定。

这里描述的 A_S 持有证明是身份设计要求，不是在现有注册接口中新增一个可直接传入的参数；正式字段和签名覆盖内容仍须由协议定义。

## 3. 总览时序图

这张图压缩了各逻辑服务；后续各节展开验证、失败条件和用 key 的位置。

```mermaid
sequenceDiagram
    autonumber
    participant D as dev 发布方与管理员
    participant W as Publisher 托管与 CDN
    participant P as askaway 基础设施
    participant S as dev Service Host 与 Service
    participant U as 手机用户
    participant M as 手机 Actrium

    D->>W: 发布 P0 签名的 Publisher Profile，列出 P1 公钥
    D->>P: register_publisher，使用 P0 签名
    P->>W: 获取并验证 dev.xxx.dev 的 Publisher Profile
    P-->>D: 登记 Publisher
    D->>W: 发布 P1 签名的 Notes 1.0.0 包及其 SHA-256

    D->>P: 提交运营建域需求：notes@askaway.chat 与包信息
    Note over D,P: v1 为运营者代建，需求提交方式不属于标准建域协议
    P->>P: 创建 Realm、准备 I，用 R 签并发布 Realm Profile
    P-->>D: 带外交付一次性 owner 邀请
    D->>P: 使用 C_O 签名 join，成为 owner
    D->>P: 使用 C_O 创建同一 owner 的添加客户端邀请
    D-->>S: 安全交付客户端邀请与部署配置
    S->>P: 使用新 C_S 兑换邀请，登记为 owner 的另一个客户端
    S->>W: 下载并验证 Notes 包
    S->>P: 使用 C_S 的 client proof 与包来源材料申请 Service credential
    S->>S: 绑定 Workspace，持久化身份并启动 Service
    S->>P: 认证接入信令，登记在线状态与类型

    D->>P: 使用 C_O 创建 editor 或 viewer 邀请
    D-->>U: 带外交付邀请和 Realm 链接
    U->>M: 导入邀请
    M->>P: 验证 Realm Profile，使用 C_M 签名 join
    P-->>M: member_id、role、key_id 与 realm
    M-->>U: 手机已加入该 Realm
```

Service 的注册与启动细节见第 8 节；普通用户邀请与手机加入细节见第 9 节。

## 4. Publisher 准备与注册

### 4.1 askaway 先具备可用基础设施

askaway 运营者部署一套 Loran 服务或等价实现，并准备：

- HTTPS bootstrap `https://askaway.chat/.well-known/actr`，提供 `realm-management`、`realms` 等 service link。
- askaway.chat 的 Realm 签名 key R，及公开的 `realm_signing_keys`。
- Issuer / Signer、Membership、Publisher Registry、信令和 STUN/TURN。
- Provider 的成员、撤销、连接 ACL、Actor 在线状态等控制面状态。

这是运营部署，不会自动创建 dev 的 Publisher，也不会自动启动 Notes Service。一个公开 authority descriptor 可以声明多个 service link；进入某个 Realm 后，以已接受 Realm Profile 的 Issuer、信令和 ICE 端点为准。

### 4.2 dev 发布身份文档并向 askaway 登记

```mermaid
sequenceDiagram
    autonumber
    participant D as dev 发布管理员
    participant W as dev.xxx.dev HTTPS 托管
    participant P as askaway 管理入口
    participant G as Publisher Registry

    D->>D: 生成独立的 P0 与 P1
    D->>D: 构造 Publisher Profile，列出 P0 与 P1 公钥、sequence 和有效期
    D->>D: 使用 P0 对规范化的 Publisher Profile 签名
    D->>W: 发布到 authority descriptor 的 publisher 成员
    D->>P: GET askaway 的 authority descriptor，定位 realm-management
    P-->>D: 管理入口及 Provider ID
    D->>D: 构造 register_publisher 信封并使用 P0 签名
    D->>P: POST register_publisher
    P->>W: GET https://dev.xxx.dev/.well-known/actr
    W-->>P: authority descriptor 与已签名 Publisher Profile
    P->>P: 验证域名绑定、Profile 签名、有效期与 root history
    P->>P: 验证请求签名、provider_id、时间窗口和 nonce
    P->>G: 保存 Publisher、可信 key history 和包签名公钥
    G-->>P: 登记成功
    P-->>D: publisher、status、sequence
```

“注册 Publisher”在这里指向 askaway 登记 Publisher，不是申请一个全局 Publisher 账号。Publisher ID 本身来自规范化 DNS 域名；首次 key 绑定依赖 HTTPS/Web PKI 或企业预置 pin，之后依赖已接受的 key history。

管理信封的关键内容为 `op=register_publisher`、`publisher=dev.xxx.dev`、`provider_id=askaway.chat`、nonce 和有效期。它使用 P0 签名，不使用 R、P1 或 Realm 客户端 key；该请求以 `publisher` 取代 `realm`，请求有效窗口不超过五分钟。

结果是 askaway 能验证 dev 的 Publisher 身份与包来源。这个结果不会授予任何 Realm 的 owner 身份。

依据：Authority Discovery §4.5（`actr/protocols/authority-discovery.zh.md`）、Publisher Profile（`05-program-package-and-distribution.zh.md`）、注册实现（`crates/loran-issuer/src/realm_management.rs`）。

## 5. 构建、签名与发布 Notes 程序包

```mermaid
sequenceDiagram
    autonumber
    participant D as dev 开发者
    participant B as 构建与打包系统
    participant K as dev 发布签名服务
    participant W as HTTPS 或 CDN 托管

    D->>B: 提交 Notes Service、Keel Guest、业务 contract 与资源
    B->>B: 构建 Service workload 和 Guest bundle
    B->>B: 生成资源 hash、capability 声明与精确版本
    B->>B: 构造 manifest，绑定包内 Service、Guest 与 contract
    B->>K: 请求对原始 manifest bytes 签名
    K->>K: 使用 P1 生成 Ed25519 签名
    K-->>B: manifest.sig
    B->>B: 生成 Notes-1.0.0.actr，计算完整包 SHA-256
    B->>W: 上传不可变包字节
    W-->>B: HTTPS 下载地址
    B-->>D: package.href、package.sha256、package.type
```

一个 Actrium Program Release 包含 Service workload、作为签名资源的 Keel Guest、业务 proto/contract 和其他资源。Front 的 Native Host 随 Actrium 客户端发布，不由 dev 放进 Notes 包。

本阶段产物是三元组：

| 字段 | 本例内容 |
| --- | --- |
| `package.href` | 示例：`https://dev.xxx.dev/releases/Notes-1.0.0.actr` |
| `package.sha256` | 最终 `.actr` 包全部字节的 SHA-256 |
| `package.type` | `dev.xxx.dev/Notes@1.0.0` |

P1 签的是 manifest，manifest 再绑定各资源的 hash；完整包 SHA-256 由后续 Realm Profile 绑定。正式第三方分发还需满足 Service workload、安全策略和目标平台约束。

包可以只由 HTTPS/CDN 分发。本链路不要求先把包上传到 askaway 才能运行；若 Publisher Registry 中已有对应发布或撤销记录，Issuer 仍须执行其一致性及撤销检查。

依据：程序包与分发（`05-program-package-and-distribution.zh.md`）、Actor Package §6.8（`actr/protocols/actor-package.zh.md`）、Issuer 包来源检查（`crates/loran-issuer/src/issuer.rs`）。

## 6. askaway 创建 Realm，交付 owner 邀请

```mermaid
sequenceDiagram
    autonumber
    participant D as dev 实例管理员
    participant O as askaway 运营者
    participant P as askaway Realm 管理
    participant K as askaway Signer
    participant W as Realm Profile 托管

    D->>O: 提交包三元组、实例名称及建域需求
    Note over D,O: 运营流程示意，v1 未定义用户自助建域接口
    O->>P: 内部创建 notes@askaway.chat，检查名称与配额
    P->>K: 为该 Realm 准备 issuer key I
    K-->>P: I 的公钥与 key id
    P->>P: 构造首个 Realm Profile，绑定包、Issuer、Provider 与端点
    P->>K: 请求用 askaway 域名 Realm 签名 key R 签 Profile
    K-->>P: 已签名 Realm Profile
    P->>W: 发布 Realm Profile，使该 Realm 可被解析
    P->>P: 激活 Realm，生成一次性 owner 邀请
    P-->>O: owner 邀请与 Realm 链接
    O-->>D: 经带外渠道交付 owner 邀请
    Note over P,W: 此时 Realm 已建立，业务 Service 尚待部署启动
```

Realm Profile 至少给出以下关系：

| 内容 | 本例含义 |
| --- | --- |
| `realm.name` | `notes@askaway.chat` |
| `realm.status` | `active` |
| `package` | 第 5 节产出的下载地址、完整包摘要和 Service 类型 |
| `issuer.url` | 此 Realm 的 credential 与 membership 入口 |
| `issuer.keys` | 验证该 Realm Actor credential 的 I 公钥 |
| `provider.id` | `askaway.chat` |
| `provider.signaling` / `provider.ice` | 该 Realm 委派的信令、STUN、TURN 入口 |
| `signature` | R 对 Realm Profile 的签名 |

R 由 askaway 持有，dev 不需要得到它。Realm Profile 由 askaway 发布，Service Host 和手机客户端都读取并验证它；它们注册 Actor 不等于重新发布 Realm Profile。

本场景不走“dev 使用自己域名的 Realm 签名 key，发送 create_realm / publish_profile”那条其他域名流程。Provider 自有域名下，owner 后续以 C_O 签名的 `update_realm` 请求发起允许的更新，由 askaway 使用 R 签署更高 sequence 的 Profile。

owner 邀请有效期为七天。运营者交付邀请并不意味着 dev 已加入；兑换成功后才会建立 owner 成员和第一个客户端。

依据：Realm Profile §7.1、§7.3（`actr/protocols/realm-profile.zh.md`）、Membership §5（`actr/protocols/realm-membership.zh.md`）。

## 7. dev 管理员兑换 owner 邀请

```mermaid
sequenceDiagram
    autonumber
    participant D as dev 管理员
    participant H as 管理员 Actr 客户端
    participant W as askaway HTTPS 托管
    participant I as Profile 指定的 Membership 入口

    D->>H: 导入 owner 邀请
    H->>H: 解码 ri_ 文本，读取 realm、secret 和可选 profile
    H->>W: GET askaway 的 authority descriptor 与 realm_signing_keys
    W-->>H: R 公钥、轮换历史与 realms link
    H->>H: 首次按用户或组织策略确认并固定域名信任
    H->>W: GET realms.href 后追加 notes
    W-->>H: R 签名的 Realm Profile
    H->>H: 验证 Realm 名、签名、sequence、status 与 Provider 绑定
    H->>H: 为该 Realm 生成并保存 C_O
    H->>I: POST issuer.url/membership，join，由 C_O 签名
    I->>I: 验证新公钥持有证明、邀请状态和 Realm 绑定
    I->>I: 原子消费邀请，建立 owner 成员并登记 C_O 公钥
    I-->>H: realm、member_id、role=owner、key_id
    H-->>D: 管理员已加入，可管理成员与邀请
```

`join` 请求携带 invite secret 和 C_O 公钥，并由 C_O 私钥签名。Provider 使用请求中的公钥验证签名，邀请提供加入授权，签名证明请求方持有这把新客户端 key。

Provider 登记的是成员及其客户端，不会再下发一张独立的 membership credential。管理员应保存同一把 C_O；邀请兑换响应丢失时，使用同一 key 和同一邀请重试，每个请求信封采用新的 nonce 与签名。

邀请内嵌的 Profile 与 HTTPS 获取的 Profile 使用同样的验证规则；客户端仍应刷新服务器上较新的版本。邀请失效或 Realm 不符时，停止加入并显示对应原因。

依据：Membership §3、§4（`actr/protocols/realm-membership.zh.md`）、Realm Profile 定位与验证（`actr/protocols/realm-profile.zh.md`）。

## 8. Service Host 加入并启动 Notes Service

管理员与 Service Host 是两个客户端。本例用“为同一 owner 添加客户端”的邀请，让 Service Host 得到独立的 C_S。

```mermaid
sequenceDiagram
    autonumber
    participant D as owner 管理客户端
    participant I as askaway Membership 与 Issuer
    participant H as dev Service Host
    participant W as Publisher 托管与 CDN
    participant S as Notes Service
    participant N as askaway 信令

    D->>I: create_invite，指定 owner 的 member_id，使用 C_O 签名
    I-->>D: 同一 owner 的一次性添加客户端邀请
    D-->>H: 带外交付邀请与部署参数
    H->>H: 解析并验证 Realm Profile，生成 C_S
    H->>I: join，提交新公钥并使用 C_S 签名
    I-->>H: 同一 owner member_id 与独立的 C_S key_id

    H->>W: 按 Profile 下载包和 Publisher Profile
    W-->>H: 包、P0 签名的 Publisher Profile 与 P1 公钥
    H->>H: 验证包 SHA-256、P1 manifest 签名、资源与运行时策略
    H->>H: 检查 manifest 类型等于 package.type，准备 Workspace
    H->>H: 创建或读取 A_S 和持久身份记录，目标设计
    H->>I: 注册 Service，提交包来源材料及 C_S 签名的 client proof
    I->>I: 检查 owner、客户端状态、类型、包来源与连接 ACL
    I->>I: 使用该 Realm 的 I 签发 Actor credential
    I-->>H: Service ActorId、credential 及有效期等结果
    H->>H: 持久化身份和续期状态，绑定 Workspace capability
    H->>S: 启动已验证的 Service workload
    H->>I: 获取目标信令的短期接入授权，目标设计
    I-->>H: 短期接入授权
    H->>N: 认证接入，登记 ActorId、类型、contract 与允许的 ACL
    N-->>H: 在线登记完成
    H-->>D: Notes Service 已就绪
```

Service 注册有两类独立材料：

1. **Realm 注册授权**：用 C_S 生成 `x-actr-client-proof`，绑定 register 请求体的 SHA-256、Realm、Provider、时间窗口与 nonce。注册该实例程序的 Service 时，C_S 必须属于 owner；程序名和 publisher 的比较不因版本变化而绕过。
2. **包来源证明**：提交包中已有的 manifest 及 P1 签名，Issuer 用可信 Publisher metadata 验证。运行时提交这些预签材料即可，不需要持有 P1 私钥。

凭证由 I 签发，带有 ActorId、Actor 类型和成员/客户端/角色等 claims。A_S 的长期身份绑定、同一 ActorId 的 reclaim 与恢复属于目标设计；当前注册 wire 尚未完整覆盖这些能力，说明见第 2.1 节。

Workspace 由 Service Host / Service 持有。手机不会得到其原始路径、云盘 token 或底层锁。宿主应在必要的包、身份、存储与 broker 能力就绪之后再对外宣称应用可用；信令在线只表示网络 presence。

依据：Membership §6（`actr/protocols/realm-membership.zh.md`）、Actor 注册与持久身份（`07-realm-network-and-identity.zh.md`）、Workspace（`08-workspace-lifecycle-and-storage.zh.md`）、RegisterRequest（`crates/actr-protocol/proto/actr.proto`）。

## 9. 邀请普通用户，手机加入 Realm

```mermaid
sequenceDiagram
    autonumber
    participant D as owner 管理客户端
    participant I as askaway Membership 入口
    participant U as 手机用户
    participant M as 手机 Actrium Host
    participant W as askaway HTTPS 托管

    D->>I: create_invite，role=editor 或 viewer，使用 C_O 签名
    I->>I: 生成随机 secret，保存其 hash、角色与到期时间
    I-->>D: invite_id、ri_ 邀请文本、expires_at
    D-->>U: 经二维码、消息或文件交付邀请，另附 Realm 链接
    U->>M: 导入邀请
    M->>M: 解码并核对 realm=notes@askaway.chat
    M->>W: 获取 authority descriptor、R 公钥与 Realm Profile
    W-->>M: 已签名的公开身份和实例配置
    M->>M: 建立或验证域名信任，验证 Profile 的签名和状态
    M->>M: 生成此安装在此 Realm 的 C_M，并安全保存
    M->>I: POST issuer.url/membership，join，由 C_M 签名
    I->>I: 验证邀请与 C_M 持有证明，检查配额
    I->>I: 原子消费邀请，建立成员并登记 C_M
    I-->>M: member_id、role、key_id 与 realm
    M-->>U: 已加入此 Notes 实例，可继续打开
```

邀请内容包含 `schema`、`realm`、`secret`、可选 `profile`。角色、添加客户端时的目标 member_id、失效和消费状态由 Provider 保存，不要求把它们都放进邀请 JSON。

邀请与 Realm 链接分别交付：

- 邀请回答“是否允许加入”；持有者可兑换一次。
- `actr://askaway.chat/notes` 回答“打开哪个实例”；链接本身不授予权限。

邀请码不放进 Realm 链接的 query 或 fragment。新成员邀请只由 owner 发起；一个已有成员给自己的另一台手机添加客户端时，应创建指向该 member_id 的客户端邀请，而不是重新建立成员。

依据：Membership 邀请与兑换（`actr/protocols/realm-membership.zh.md`）、Realm URI（`actr/protocols/uri.zh.md`）。

---

以上规范与源码路径均相对于 Actrium 仓库。本页是场景化目标设计，不表示所列代码已经覆盖全部时序。

[[首页|Home]]
