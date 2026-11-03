# 2. Service Host：Program Release 与包验证

Language: Simplified Chinese (zh-CN). Last reviewed: 2026-11-03.

> 本页是 [[Service Host 专题|Service-Host.zh]] 第 2 部分，回答“Service Host 和手机各自运行什么代码”。包模型与验证链是目标设计，不表示所有 Host 已实现自动解析。

[[上一页：角色与部署|Service-Host-Deployment.zh]] 已经区分 Publisher、Service Host、手机和 Realm Infra Provider。接下来要理解：**同一个 Notes Program Release，为什么会产生 Service 与 Front 两种运行角色？**

## 2.1 一个 Program Release 包含什么

一个 Actrium Program Release 是不可变的程序版本，固定到精确 coordinate 和 package digest。目标包模型中：

- Primary Service workload 是可执行主体；
- Keel Guest、Front–Service contract、图标和其他资源受 manifest 签名与 hash 绑定；
- Actrium 扩展声明前台入口、能力、组件、Workspace 和兼容范围；
- Front Host 与 Keel Host 随 Actrium 客户端发布，不由 Publisher 在包中替换。

```mermaid
flowchart TB
    R["Notes Program Release<br/>coordinate + 固定 package digest"]
    SW["Primary Service workload"]
    G["Keel Guest"]
    C["Front–Service contract"]
    D["capability / Workspace / 兼容性声明"]
    SH["Service Host"]
    MH["手机 Actrium Host"]
    FH["Actrium 固定 Front / Keel Host<br/>不来自 Publisher 包"]

    R --> SW
    R --> G
    R --> C
    R --> D
    SH -->|"验证后加载并运行"| SW
    MH -->|"验证后加载"| G
    C -->|"约束服务接口"| SH
    C -->|"约束前台调用"| MH
    D -->|"声明运行需求"| SH
    D -->|"声明前台需求"| MH
    FH -->|"随 Actrium 客户端提供"| MH
```

这张图的重点是：**一个发布包有两个消费方，但没有两个可替换的 Host。** Service Host 只加载 Service workload，手机只加载 Keel Guest；Front / Keel Host 始终由 Actrium 提供。

| 使用方 | 从包中取得什么 | 不取得什么 |
| --- | --- | --- |
| Service Host | 已验证的 Service workload、contract 和运行声明 | Publisher 的 P0/P1 私钥 |
| 手机 Actrium Host | 已验证的 Keel Guest bytes、contract 和前台声明 | Service 的 Workspace credential 或替代 Front Host |

因此，“运行 Notes”不是把同一个可执行文件同时放到服务器和手机上，而是让两个受信 Host 分别加载包中面向自己的内容。

## 2.2 Service Host 的验证链

Service Host 在把代码交给运行时之前，需要完成目标验证链：

```mermaid
flowchart TD
    A["Realm Profile<br/>package.href / sha256 / type"] --> B["HTTPS 下载<br/>大小与超时限制"]
    B --> C["校验完整包 SHA-256"]
    C --> D["验证 Publisher Profile<br/>域名、有效期与 P0 签名"]
    D --> E["验证 manifest 的 P1 key 与签名"]
    E --> F["检查 ZIP 结构与资源限制"]
    F --> G["检查 manifest 身份 = package.type"]
    G --> H["检查 workload、contract、资源 hash<br/>ABI、imports 与平台策略"]
    H --> I["已验证包<br/>或 content-addressed cache"]

    C -. "任一步失败" .-> X["停止<br/>不交给 Service runtime"]
    D -. "任一步失败" .-> X
    E -. "任一步失败" .-> X
    F -. "任一步失败" .-> X
    G -. "任一步失败" .-> X
    H -. "任一步失败" .-> X
```

这张图按信任检查顺序阅读：**先确认包字节没被替换，再确认 Publisher 与签名可信，最后确认包内容和运行策略适合当前 Host。** 失败出口统一指向“停止”，不是带着部分验证结果继续启动。

任何一步失败，都不应把部分内容交给 Service runtime。

## 2.3 验证通过与实际授权不是一回事

需要分别理解：

- **完整包 digest**：确认下载的是 Realm Profile 选择的不可变包字节；
- **P0 / Publisher Profile**：确认 Publisher 身份和可信包签名 key；
- **P1 / manifest 签名**：确认 manifest 及其绑定的资源来自该 Publisher；
- **ABI / import / 平台策略**：确认本 Host 能安全运行该 workload；
- **用户或组织授权**：决定声明的能力最终能使用多少。

包验证通过只证明本机准备运行的代码满足来源、完整性和策略要求，不证明远端对端实际运行了相同代码，也不自动授予 Workspace 或网络能力。

## 下一部分

可信代码已经明确，接下来回答：**Service Host 如何加入 Realm，并用哪把 key 证明注册请求得到授权？**

[[下一页：Realm membership 与 C_S|Service-Host-Realm-Membership.zh]] · [[返回专题导览|Service-Host.zh]]

---

依据：`02-domain-model.zh.md`、`05-program-package-and-distribution.zh.md`，路径相对于 Actrium 仓库的 `docs/product/actrium-v1/`。
