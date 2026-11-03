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

```text
Notes Program Release
├── Primary Service workload → Service Host 加载
├── Keel Guest               → 手机 Actrium Host 加载
├── Front–Service contract   → 双方进行兼容性协商
├── capability / Workspace 声明
└── 图标、资源与兼容范围声明
```

| 使用方 | 从包中取得什么 | 不取得什么 |
| --- | --- | --- |
| Service Host | 已验证的 Service workload、contract 和运行声明 | Publisher 的 P0/P1 私钥 |
| 手机 Actrium Host | 已验证的 Keel Guest bytes、contract 和前台声明 | Service 的 Workspace credential 或替代 Front Host |

因此，“运行 Notes”不是把同一个可执行文件同时放到服务器和手机上，而是让两个受信 Host 分别加载包中面向自己的内容。

## 2.2 Service Host 的验证链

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
