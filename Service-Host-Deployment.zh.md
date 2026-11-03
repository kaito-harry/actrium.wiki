# 1. Service Host：角色与部署

Language: Simplified Chinese (zh-CN). Last reviewed: 2026-11-03.

> 本页是 [[Service Host 专题|Service-Host.zh]] 第 1 部分，先建立角色和部署边界，不展开 key、接口或注册时序。场景与目标设计沿用 [[Publisher 到手机加入 Realm|Realm-Publisher-To-Membership.zh]]。

先区分四件事：**谁发布程序，谁治理实例，谁运行 Service，以及谁提供 Realm 基础设施。**

本例中，dev.xxx.dev 发布 Notes 程序；askaway.chat 的运营者为 notes@askaway.chat 提供 Realm 基础设施；dev 管理员成为该实例的 owner，并在自己管理的 Service Host 上运行 Notes Service。普通用户的手机 Actrium 运行 Notes 的前端 Guest，再通过 Primary Service 访问业务状态和 Workspace。

这里需要特别区分：**Realm 不是一台服务器，Service Host 不是 Notes Service，Realm Infra Provider 也不要求托管 Notes Service。**

## 1.1 部署图

```mermaid
flowchart LR
    P["Publisher<br/>dev.xxx.dev"]
    R["Notes Program Release"]

    subgraph Realm["Realm：notes@askaway.chat"]
        SH["Service Host<br/>dev 管理的 Actr Host"]
        S["Notes Service<br/>Service Actor"]
        W["Workspace capability"]
        MH["手机 Actrium Host"]
        F["Notes Front<br/>Keel Guest"]

        SH -->|"运行"| S
        S -->|"持有"| W
        MH -->|"运行"| F
        F <-->|"Front–Service 会话"| S
    end

    I["Realm Infra Provider<br/>askaway.chat"]

    P -->|"发布"| R
    R -->|"Service workload / contract"| SH
    R -->|"Keel Guest / contract"| MH
    I -->|"Issuer / Membership"| SH
    I -->|"信令 / STUN / TURN"| S
    I -->|"Realm Profile / Membership"| MH
```

读图时先看三条边界：**Publisher 在 Realm 外提供代码；Provider 在 Realm 外提供基础设施；Service Host 与手机 Host 在 Realm 内分别运行 Service 和 Front。** Workspace 只连在 Service 一侧，Front 与 Service 之间是会话，不是 Front 直接持有 Workspace。

这张图表达的是部署关系，不是网络调用顺序：

- Realm 包含 Service、Front 及其信任关系；
- Service 和 Front 可以运行在不同设备；
- Workspace 由 Service 持有，Front 不直接访问；
- Provider 与业务 Service 的托管可以分离。

## 1.2 角色边界

| 角色或对象 | 本例中的部署位置 | 主要职责 | 不应误解为 |
| --- | --- | --- | --- |
| Publisher | dev.xxx.dev | 发布 Publisher Profile 和 Notes Program Release | Realm 或 Service 的运营者 |
| Realm | notes@askaway.chat | 实例的信任、身份与治理边界 | 一台信令服务器 |
| Realm owner | dev 管理员 | 管理成员、邀请和实例配置 | askaway 运营者 |
| Realm Infra Provider | askaway.chat | 提供 Issuer、Membership、信令和 ICE | Notes Service 本身 |
| Service Host | dev 管理的 Actr Host | 运行 Service，持有宿主身份和能力 | Notes 的业务逻辑 |
| Notes Service | Service Host 中的 Actor | 处理业务、会话、实例状态与 Workspace | 一台物理服务器 |
| 手机 Actrium Host | 用户的 Actrium 应用 | 运行 Front / Guest，连接 Primary Service | Service 或 Workspace 的持有者 |

## 1.3 本例的部署选择

- askaway 运营者代建 Provider 域名下的 Realm；
- dev 管理员通过 owner 邀请取得实例管理权；
- Notes Service 由 dev 独立托管，不由 askaway 托管；
- 手机只运行 Front / Keel Guest，不持有 Service 的 Workspace 路径、Provider credential 或底层锁。

Service Host 是逻辑角色，不一定是独立物理服务器，也可以是 VM、容器或与其他服务共存的进程。本例选择由 dev 单独部署，只是为了明确运营责任。

## 下一部分

角色已经明确，接下来回答：**Service Host 和手机分别运行 Notes 包中的什么内容？**

[[下一页：Program Release 与包验证|Service-Host-Package.zh]] · [[返回专题导览|Service-Host.zh]]

---

依据：`01-product-definition.zh.md`、`02-domain-model.zh.md`，路径相对于 Actrium 仓库的 `docs/product/actrium-v1/`。
