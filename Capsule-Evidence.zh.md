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

本机原实验工作树：`/Users/kaito/Project/Actrium/actrium-capsule-syd`；例如 `docs/architecture/native-capsule-syd.md` 和 `crates/actr-hyper/tests/oci_validation/`。这些是特定机器上的路径，不是本 Wiki 的持久依赖，也不是 actrium main 已含这些实现的证明。此前更完整的 OCI 证据包保存在工作机器下载目录；具体路径以该机器为准。

## 规范基准与当前用语

本次审阅采用上游 `Actrium/actrium` 的固定提交 `746df044c1b0eae419161d25e9e8a59c364ddf9b`：

- [02-model.zh.md](https://github.com/Actrium/actrium/blob/746df044c1b0eae419161d25e9e8a59c364ddf9b/docs/architecture/security/actrium/02-model.zh.md)：有效声明、Actor Grant、ActorStateDigest、Transfer / Retain 与评定语义。
- [03-protocol.zh.md](https://github.com/Actrium/actrium/blob/746df044c1b0eae419161d25e9e8a59c364ddf9b/docs/architecture/security/actrium/03-protocol.zh.md)：状态、授权、通道、期限与证据；成熟度为 Specified，不代表全部已实现。
- [05-assurance.zh.md](https://github.com/Actrium/actrium/blob/746df044c1b0eae419161d25e9e8a59c364ddf9b/docs/architecture/security/actrium/05-assurance.zh.md)：验证与工程落地要求。

原方案中的 FR-SEC-029 / AC-032 作为历史追溯保留，不据此宣称当前主分支已含同名生产实现。当前用语为 ActorStateDigest / Actor Grant；历史报告保留当时措辞。Wiki 的方案建议与实验小协议不修改上游规范。

审阅时私有 fork `kaito-harry/actrium` 的 main 为 `d2faf6f71a4048154452fb5bdb82d96bf217d13c`，并非上述上游提交。Wiki 更新没有同步或修改任一代码分支。

原始 R04–R07 页面保留历史文本与数字，其中部分附件相对链接来自旧 Site；在本 Wiki 获取附件请按上面的 `evidence/` 克隆说明，或使用 Site 的证据入口。

## 更新纪律

记录测试时间、运行时/内核版本、命令或工件、正负控制、未满足项和环境边界。不要用更宽松诊断配置的成功替代严格 Capsule 契约结果。主会话和 side chat 不会自动同步到 Wiki，应将确认过的结论及来源补充到对应主题页。
