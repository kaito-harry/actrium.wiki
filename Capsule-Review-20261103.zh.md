# Capsule 文档审阅与验收依据

Language: Simplified Chinese (zh-CN). Review date: 2026-11-03.

## 判断与范围

**总体方向合理，但旧文案不足以直接指导最终安全验收。** OCI 作为内部运行入口、声明编译、外部运行时、受控 Broker 及正负测试都可以继续验证；需要纠正的是术语、Actor 边界、状态协议和证据外推。该判断不是对 Syd 或 gVisor 的安全认证，也不是默认后端批准。

本次审阅起点为 Wiki `731b9170fd3d0601b838beab486702968c448968`。规范依据是上游 Actrium/actrium `746df044c1b0eae419161d25e9e8a59c364ddf9b` 的安全文档，具体链接在 [[证据索引|Capsule-Evidence.zh]]。私有 fork main 与上游不同；本次只改 Wiki，不修改、同步或发布代码分支。

本次读取了现有说明和 R04–R07 报告，并抽查证据包中 R05 的 153 条结果（147 符合预期、6 未满足）及其失败类别。**没有重新执行 anhr 测试，也没有补做 TEE、GPU 或生产验收。** 原始方案、历史报告和证据包保持原样，旧表述由本次现行说明加以限定。

## 已校正的主要问题

| 问题 | 为什么不合理或容易误读 | 校正位置 |
| --- | --- | --- |
| 把实验 Capsule 声明近似当作完整安全能力清单 | Manifest 只是输入；Host 和环境未排除的 Transfer / Retain 也要纳入有效声明。路由许可不能删除实际存在的能力。 | [[概览|Capsule-Overview.zh]]、[[Broker 授权|Capsule-Policy-Broker.zh]] |
| 混用旧 Capability、Linux capabilities 和实验 allowlist | 当前规范称 Actor Grant，绑定 ActorId + ActorStateDigest；内核能力位和路由列表不能代替签名授权。 | [[概览|Capsule-Overview.zh]]、[[Broker 授权|Capsule-Policy-Broker.zh]] |
| 本地 Unix socket / nonce 被误解为完整 Actor 通道 | 本地对端识别没有证明跨 Actor 端到端加密、双向状态绑定和抗重放。必须先明确 Actor 边界。 | [[架构|Capsule-Architecture.zh]] |
| 只说每次 exec 重新验配置，遗漏状态变化 | 改变软件、实际能力或安全环境时，还要切换 ActorStateDigest、废除旧 Grant / 通道并进入保障挂起；旧数据不自动获得新出口。 | [[架构|Capsule-Architecture.zh]]、[[TEE / TCB|Capsule-TEE-TCB.zh]] |
| 把独立 cgroup 回收近似当作独立期限成立 | cgroup.kill 终止进程，不等于受保护操作及时失效、密钥不可恢复或文件挂载已清理；共享 Broker 不能被单实例回收误杀。 | [[独立收口|Capsule-Independent-Closure.zh]] |
| 不同测试配置的成功容易合并外推 | R05 PTY、R06 fork/OOM、R07 动态程序等包含诊断策略；Syd 终止 fork 实例不证明子进程从未执行指令。 | [[实验结论|Capsule-Assessment.zh]] |
| TEE / TCB 条件过于笼统 | 普通可信 OS 机制测试无需 TEE；防恶意宿主的候选 CVM 路线需具体证明、可信时间和后续装载绑定，不能只信任“启用 TEE”。 | [[TEE / TCB|Capsule-TEE-TCB.zh]]、[[FAQ|Capsule-FAQ.zh]] |
| 将路线建议当成已批准产品选择 | 有限性能、环境阻断和“未发现逃逸”不能量化抗逃逸强度或完成路线裁决。 | [[路线重评|Capsule-Decision-Gates.zh]] |

## 把方案落到最终验收时必须回答

下面是依据规范形成的审阅要求，不是已通过的测试清单：

| 约束 | 执行点 / 设计责任 | 所需负面验证 |
| --- | --- | --- |
| 实际效果与有效声明一致 | Profile 的 Host/Engine/环境映射 | 有可用但漏报的网络、FD、日志、设备或恢复出口时不能产生绿色结论 |
| Actor Grant 与状态匹配 | 产生受保护效果之前的可信执行点 | 错 Actor、错状态、过期、已撤销、范围越界的授权均不可使用 |
| 状态变化与权限同步 | 单调 revision 的状态权威及数据面 | 回滚配置不会恢复旧 Grant；挂起期间不得处理应用数据；重新取得证据后恢复 |
| 旧数据不获得新出口 | 取得世代与当前声明的交集检查 | 能力扩大后不能用旧数据访问新目标；能力缩小立即关闭被删除出口 |
| 独立期限与恢复边界 | 本地可信时间与独立执行点 | 控制方 / 监督器崩溃、重启、时钟回拨、快照恢复不得延长已确定的权力 |
| 结论适用于当前状态 | 可信验证者、状态核对和结论使用方 | 错绑定、过期、挂起、过强或不适用的结论不能被继续使用；多份可接受结论取最弱项 |

规范中的 `Retain` 是边界后能否恢复的事实，不按“一分钟或永久”划分安全等级。缺证据应保留 UNKNOWN；若已确认存在不受控效果，则按该事实评定 UNCONTROLLED，而不是等待真的发生泄漏。

## 后续更新

旧报告是时间截面的实验记录；现行说明应链接具体证据并区分“已测 / 设计方向 / 未验收”。新增实际功能时需补相应实现与验证结果，不能仅修改本页文字宣称验收完成。
