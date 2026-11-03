# 5. Service Host：Workspace 与 Service Host Broker

Language: Simplified Chinese (zh-CN). Last reviewed: 2026-11-03.

> 本页是 [[Service Host 专题|Service-Host.zh]] 第 5 部分，说明 Service 持有哪些数据与 capability，以及 Host 如何限制第三方 workload。

[[上一页：持久 Actor 身份与 A_S|Service-Host-Actor-Identity.zh]] 解决“Service 是谁”。本页解决“它能访问什么”。

## 5.1 Workspace 归 Service

核心规则是：

> **Workspace 归 Service，Front 只通过 Service ActorId 连接；Front 不需要知道 Workspace 的原始路径、Provider credential 或锁。**

Workspace 不是简单的文件目录，而是由 Host 托管的 capability。WorkspaceBinding 可以包含：

- workspace id 与 display name；
- provider 类型与 Host 管理的 opaque locator；
- read-only / read-write access mode；
- 指向系统安全存储的 credential reference；
- lease policy；
- backup / migration metadata。

Guest 最多看到业务需要的 display name 和 access mode，不应获得原始绝对路径、云盘 token、加密 key 或安全作用域凭据。

```mermaid
flowchart LR
    F["Front / Keel Guest"]
    S["Notes Service Actor"]
    B["Service Host Broker"]
    W["Workspace capability<br/>WorkspaceBinding + lease"]
    D["按 ActorId 隔离的实例存储"]
    N["声明的 Actor / HTTPS 能力"]
    R["secret reference / resource limit<br/>snapshot / restore"]

    F -->|"PrimaryService.call / tell"| S
    S -->|"受控 capability 调用"| B
    B --> W
    B --> D
    B --> N
    B --> R
```

这张图刻意**没有 Front 直接连接 Broker 或 Workspace 的边**。Front 只能通过 Primary Service 表达业务意图；Service 再经 Broker 使用被授权的 Workspace、存储和网络能力。路径、token 与锁留在 Host / Service 边界内。

## 5.2 Service Host Broker 提供什么

第三方 Service workload 不能直接获得宿主全部能力。Service Host Broker 只提供受控子集，例如：

- Workspace capability 与 lease；
- 按 Actor 实例隔离的存储；
- Actor call / tell / discover 的声明子集；
- outbound HTTPS allowlist；
- secret reference；
- clock、random、logging；
- resource limit；
- lifecycle snapshot / restore。

这使得“Service 有业务需要”与“Host 允许它使用某项系统能力”成为两个独立判断。

## 5.3 包声明不等于实际授权

包中的 capability 声明只是申请，不是实际授权。有效能力应理解为：

```text
package requested
∩ Host supported
∩ user/admin granted
∩ platform allowed
∩ current session scope
```

Workspace 还需要分别描述四个正交维度：

| 维度 | 回答的问题 |
| --- | --- |
| requirement | 是否必须有用户 Workspace |
| provisioning | 由 Actrium 创建，还是由用户选择 |
| access | Service 获得只读还是读写能力 |
| providers | 允许哪些 Workspace Provider 实现 |

不能把这些维度合并成一个模糊的 `workspace=true` 开关。

## 5.4 与创建事务的关系

必要的 WorkspaceBinding、按 ActorId 隔离的实例目录和权限授予，需要进入可恢复的创建事务：

- 在声明必需 Workspace 时，未绑定成功不能把 Service 当作 Ready；
- 存储提交后即使 UI 崩溃，实例也应能出现在 Service Inventory；
- Workspace lease 的有效性与 lifecycle、reachability、health 分开记录；
- 删除 Service 默认不删除 Workspace，后者是独立、明确确认的动作。

## 下一部分

代码、身份、Workspace 和存储已经齐备，接下来把它们组合起来，理解：**Service 如何创建、启动、停止、恢复和升级？**

[[下一页：Service 创建事务与生命周期|Service-Host-Lifecycle.zh]] · [[返回专题导览|Service-Host.zh]]

---

依据：`05-program-package-and-distribution.zh.md`、`06-runtime-and-protocol.zh.md`、`08-workspace-lifecycle-and-storage.zh.md`，路径相对于 Actrium 仓库的 `docs/product/actrium-v1/`。
