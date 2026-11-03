# Capsule 报告与证据索引

Language: Simplified Chinese (zh-CN). Last reviewed: 2026-11-03.

## 本 Wiki 保存的记录

- [[原始技术方案（2026-10-30，历史快照）|Capsule-Original-Plan.zh]]：原始目标、P0–P4、杀伤线。文中早期判断有历史语境，须结合后续报告。
- [[R04 同契约、故障与性能|Capsule-R04-Validation.zh]]：Syd / gVisor 的有限对照、控制方失效与性能口径。
- [[R05 OCI、生命周期与 Netlink|Capsule-R05-Validation.zh]]：153 条检查、失败项、策略快照与 exec 的区别。
- [[R06 同等资源限额|Capsule-R06-Validation.zh]]：CPU、内存、任务数与邻居实例短时对照。
- [[R07 软件补测及完整性|Capsule-R07-Validation.zh]]：软件 RDMA、vsock、rootless、动态程序、有限耐久、异常输入，以及 dm-verity / Force。

报告按当时版本原文归档，早期未测项可能在后续轮次已有补测；不要把不同轮次的检查计数直接相加。

## 环境快照补充

测试主体日期为 2026-11-02；系统依赖包版本于 2026-11-03 只读补录，并未据此重跑测试。Syd 实际使用独立的 libseccomp 2.6.1，系统包版本 2.6.0-2ubuntu5 不应混为一谈。完整机器、依赖和运行时哈希清单位于 Wiki Git 仓库 `evidence/validation-environment-20261103.json`。


## 原始数据与代码

R04–R07 原始证据包也随本 Wiki 的独立 Git 仓库保存于 `evidence/`，文件校验值见 `evidence/SHA256SUMS`。这些是历史测试材料，包含脚本、日志和环境相关路径；通过克隆 Wiki 仓库可取得文件：

```sh
git clone https://github.com/kaito-harry/actrium.wiki.git
```

[Site 的证据入口](https://actrium-capsule-guide-20261101.a0983765147.chatgpt.site/#sources) 提供 R04–R07 的结构化数据、测试脚本和证据包，访问受该 Site 的访问权限控制，可能与本 Wiki 不同。

实验源码已归档到私有 fork 的 [harry/capsule-syd-reference 参考分支](https://github.com/kaito-harry/actrium/tree/harry/capsule-syd-reference)。以下链接固定在提交 [`e539be7a6d64`](https://github.com/kaito-harry/actrium/commit/e539be7a6d642598bb39ae73eb07b2b9751bcfe2)，可与本次记录保持一致：

- [实验方案与已实现范围](https://github.com/kaito-harry/actrium/blob/e539be7a6d642598bb39ae73eb07b2b9751bcfe2/docs/architecture/native-capsule-syd.md)。
- [Capsule 声明与 Syd 策略编译器](https://github.com/kaito-harry/actrium/blob/e539be7a6d642598bb39ae73eb07b2b9751bcfe2/crates/actr-hyper/src/capsule/policy.rs)；[原生 Syd 与 Broker 实验实现](https://github.com/kaito-harry/actrium/blob/e539be7a6d642598bb39ae73eb07b2b9751bcfe2/crates/actr-hyper/src/capsule/runtime.rs)；[Workload 通信协议](https://github.com/kaito-harry/actrium/blob/e539be7a6d642598bb39ae73eb07b2b9751bcfe2/crates/actr-framework/src/guest/capsule.rs)。
- [OCI 验证脚本](https://github.com/kaito-harry/actrium/tree/e539be7a6d642598bb39ae73eb07b2b9751bcfe2/crates/actr-hyper/tests/oci_validation)；[gVisor 同契约测试](https://github.com/kaito-harry/actrium/blob/e539be7a6d642598bb39ae73eb07b2b9751bcfe2/crates/actr-hyper/src/capsule/comparison_tests.rs)和[扩展测试](https://github.com/kaito-harry/actrium/blob/e539be7a6d642598bb39ae73eb07b2b9751bcfe2/crates/actr-hyper/src/capsule/extended_tests.rs)。
- [R06 / R07 补测源码快照](https://github.com/kaito-harry/actrium/tree/e539be7a6d642598bb39ae73eb07b2b9751bcfe2/validation/capsule/20261102)及其 [SHA-256 来源清单](https://github.com/kaito-harry/actrium/blob/e539be7a6d642598bb39ae73eb07b2b9751bcfe2/validation/capsule/20261102/source-manifest.json)。

这是历史实验参考分支，**不是上游 main 或生产交付**。源码快照不能单独证明各测试通过；请结合对应的报告和证据。R05 的 Wiki 证据包是精简版本，不包含运行时 / 镜像二进制及被最终结果替代的前序尝试；报告保留原始完整包的摘要。

## 规范基准与当前用语

本次审阅采用上游 `Actrium/actrium` 的固定提交 `746df044c1b0eae419161d25e9e8a59c364ddf9b`：

- [02-model.zh.md](https://github.com/Actrium/actrium/blob/746df044c1b0eae419161d25e9e8a59c364ddf9b/docs/architecture/security/actrium/02-model.zh.md)：有效声明、Actor Grant、ActorStateDigest、Transfer / Retain 与评定语义。
- [03-protocol.zh.md](https://github.com/Actrium/actrium/blob/746df044c1b0eae419161d25e9e8a59c364ddf9b/docs/architecture/security/actrium/03-protocol.zh.md)：状态、授权、通道、期限与证据；成熟度为 Specified，不代表全部已实现。
- [05-assurance.zh.md](https://github.com/Actrium/actrium/blob/746df044c1b0eae419161d25e9e8a59c364ddf9b/docs/architecture/security/actrium/05-assurance.zh.md)：验证与工程落地要求。

原方案中的 FR-SEC-029 / AC-032 作为历史追溯保留，不据此宣称当前主分支已含同名生产实现。当前用语为 ActorStateDigest / Actor Grant；历史报告保留当时措辞。Wiki 的方案建议与实验小协议不修改上游规范。

审阅时私有 fork `kaito-harry/actrium` 的 main 为 `d2faf6f71a4048154452fb5bdb82d96bf217d13c`，并非上述上游提交。该次规范审阅未同步或修改任何代码分支；其后新增的实验参考分支见上方。

原始 R04–R07 页面保留历史文本与数字，其中部分附件相对链接来自旧 Site；在本 Wiki 获取附件请按上面的 `evidence/` 克隆说明，或使用 Site 的证据入口。

## 更新纪律

记录测试时间、运行时/内核版本、命令或工件、正负控制、未满足项和环境边界。不要用更宽松诊断配置的成功替代严格 Capsule 契约结果。主会话和 side chat 不会自动同步到 Wiki，应将确认过的结论及来源补充到对应主题页。
