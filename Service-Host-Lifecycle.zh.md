# 6. Service Host：Service 创建事务与生命周期

Language: Simplified Chinese (zh-CN). Last reviewed: 2026-11-03.

> 本页是 [[Service Host 专题|Service-Host.zh]] 第 6 部分，把包、Realm、Actor 身份、Workspace 和存储组合成可恢复的 Service 生命周期。

[[上一页：Workspace 与 Service Host Broker|Service-Host-Workspace.zh]] 说明 Service 运行需要哪些资源。本页说明这些资源如何按事务提交，以及 Service 创建后怎样变化。

## 6.1 创建是一个可恢复事务

product v1 的 CreationIntent 可以按本专题的概念顺序理解为：

```text
PackageVerified
→ UserApproved / Realm 准备完成
→ IdentityAllocated
→ StorageCommitted / WorkspaceBinding
→ ServiceStarted
→ 网络接入
→ FrontAttached / Completed
```

每个阶段都应可重入：

- `result_actor_id` 一旦写入不得换 ID；
- 身份已经签发后，失败不能靠“假装完全回滚”来复用同一身份；
- 应保留恢复记录或 tombstone；
- `StorageCommitted` 后即使 UI 崩溃，实例也应出现在 Service Inventory；
- URI 改写或 Front Attach 失败，不应重复创建另一个 Service。

这也是为什么不建议把 Service Host 简化成“下载包后直接启动一个进程”：进程启动只是创建事务中的一个阶段。

## 6.2 生命周期独立于 Tab / Front

```text
Creating → Stopped → Starting → Running ↔ Suspended
Stopped / Running → Migrating
Running → Stopping → Stopped
Stopped → Trashed → Deleting → Deleted
```

需要保持以下语义：

- 关闭 Tab 不删除 Service；
- Front 崩溃后可以重建并重新 Attach；
- Service 停止后，Actor 身份、WorkspaceBinding 和 store 仍保留；
- Trashed 提供恢复窗口，恢复必须回到同一 ActorId；
- Deleted 是不可恢复终态，ActorId tombstone 永久保留；
- 删除 Service 默认不删除 Workspace。

## 6.3 不要用一个状态字段表达所有事实

Service Inventory 还需要分别记录：

| 维度 | 示例 | 回答的问题 |
| --- | --- | --- |
| desired state | running、stopped、archived | 用户或管理者希望它怎样 |
| reachability | online、offline、unreachable、unknown | 当前能否到达 |
| health | healthy、degraded、failed、unknown | 运行是否健康 |
| attachment | idle、leased、occupied | 是否有 Front 会话 |
| placement | local、remote | 在哪里运行 |

因此：

- stopped 不等于 failed；
- offline 不等于 stopped；
- running 不等于 Ready；
- 没有 Front 不等于 Service 不存在；
- suspended 不等于已删除。

## 6.4 升级不是原地换包

Service 实例固定到精确 Program Release digest。升级通过显式迁移创建新 Actor，而不是在同一个 ActorId 下原地替换 workload。

这样可以分别验证：

- 旧实例的状态与 Workspace 是否仍可恢复；
- 新版本的包、能力和协议是否兼容；
- 数据迁移是否完成；
- 新旧 ActorId 和 URI 如何交接；
- 升级失败后应回到哪个明确状态。

## 下一部分

Service 已能够创建和恢复，最后讨论：**别人怎样找到它，以及 presence、健康和应用 Ready 为什么不能混为一谈？**

[[下一页：信令、连接恢复与应用 Ready|Service-Host-Network-Readiness.zh]] · [[返回专题导览|Service-Host.zh]]

---

依据：`03-user-experience.zh.md`、`08-workspace-lifecycle-and-storage.zh.md`，路径相对于 Actrium 仓库的 `docs/product/actrium-v1/`。
