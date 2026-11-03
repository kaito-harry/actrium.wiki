# actr 容器型应用：技术方案与可行性

Language: Simplified Chinese (zh-CN). Historical snapshot: 2026-10-30.

> 此为历史原文；后续实测和验收状态以 R04–R07 报告及本 Wiki 的最新结论为准。

> 在 WASM / 动态库旁新增容器型 Profile；引擎候选聚焦 Syd（OCI 入、Capsule 出）。预研结论：有条件可行；P0 做 Syd spike，gVisor 作标准备选，crun 仅开发态。
>
> 来源 Page：[actr 容器型应用技术方案](https://cursor.com/canvas/store-e85fe773-8ca1-46a0-bf1e-af4946ccf814/8555b4c6-b40f-4412-a952-5f8900547c2f) · 导出时间 2026-10-30 Asia/Singapore

## 目录

- [结论](#结论)
- [目标与非目标](#目标与非目标)
- [Profile 设计](#profile-设计)
- [Runtime 架构](#runtime-架构)
- [Syd 预研](#syd-预研)
- [可行性裁决](#可行性裁决)
- [引擎对比](#引擎对比)
- [推荐架构](#推荐架构)
- [评绿路径](#评绿路径)
- [分阶段计划](#分阶段计划)
- [开放问题与杀伤线](#开放问题与杀伤线)
- [P0 Spike 结果](#p0-spike-结果)

## 结论

**总判（修订）**：方案仍可行。容器是 Capsule 的 Engine，不是第三种隐私原语。引擎推荐修订为：P0 用 Syd（对内 OCI / 对外 Capsule 面）做 spike；标准生产备选保留 gVisor；crun 仅开发/对照。瓶颈仍在强制与证据，外加 GPL-3.0-only 集成方式与 GPU ioctl 白名单工程量。

假设（本文自定，未再问 Leo）：Capsule 面与 WASM/Keel 对齐——声明 Network / Fs / Devices，另加 EgressClosure；出口仅经 Host broker；评色复用 FR-SEC-029；Marketplace v1 仍不以容器默认可绿。

## 目标与非目标

**Goal**：在 `actr.component/1`（WASM）、`actr.native/1`（dylib）、`actr.linked/1` 旁，增加可装载的通用二进制/镜像 workload，作为 Actor 跑起来，并可选走 privacy-closed + Host broker，使出口可度量（对齐 Capsule / FR-SEC-029）。

**v1 非目标**：Marketplace 默认可绿容器；任意 Compose/K8s Pod = Actor；用容器替代 Front/Keel Guest；仅靠 TEE/镜像签名评 CONTROLLED；iOS 第三方容器；把 Syd 以库形式静态链进闭源 Hyper（见许可）。

## Profile 设计

**推荐**：新 Profile `actr.container/1` + assurance 类复用 NativeCapsule；强制 `privacy-closed-v1`。容器是 Capsule 的 Engine，不是第三种隐私原语。

| 方案 | 利 | 弊 |
| --- | --- | --- |
| A. 新 Profile actr.container/1 | 契约清晰；不污染 native ABI | 多一条规范与 Hyper 扩展 |
| B. 扩展 actr.native + Capsule | 少一个名字 | native 易被当成仅 .so；OCI 难塞 |
| C. A + 隐私复用 Capsule（荐） | 身份清楚；评色不另起炉灶 | 需写清 container = Engine |

Manifest 要点：`profile = "actr.container/1"`，`entry = oci://…@sha256:…`；`[actrium.native_capsule]` 设 network/workspace = broker-only，声明 bind、设备、资源上限。Engine 名示例：`actr-hyper-container-syd`（主推 spike）/ `…-gvisor`（备选）/ `…-crun`（开发）。

## Runtime 架构

Host → Hyper Core → Container Engine：验 digest → 启动前施加 privacy-closed → Engine（Syd/syd-oci | gVisor | crun）→ 唯一出管 unix/vsock 到 Service Host broker。

- network = none；根 FS 只读；仅声明 bind
- 禁 privileged / Docker socket；cap 掉光
- Syd：seccomp-notify + Landlock + 可选 namespaces；策略由 Capsule 声明编译
- Lifecycle：instantiate → start → Attach/RPC → stop；沙箱装不上则拒启
- Broker 复用现有：Actor call、Workspace、HTTPS allowlist、limits

## Syd 预研

Syd（crates.io `syd` 3.59.0，2026-09-01）自称 rock-solid application kernel：在 Linux 上用 seccomp-BPF/Notify、Landlock、Namespaces、可选 ptrace，于用户态拦截并代执行部分系统调用，提供强隔离且无完整虚拟化开销。上游 <https://gitlab.exherbo.org/sydbox/sydbox.git>；主维护 Ali Polatel；crates 共维护人含 Morgane Glidic。许可 GPL-3.0-only。主页/手册 <https://man.exherbo.org>；FOSDEM 2025 有专题演讲。

### 内核与发布

| 项 | 值 |
| --- | --- |
| 生产内核 | Linux ≥5.19（WAIT_KILLABLE_RECV）；教程列 5.0–5.9 能力阶梯 |
| Landlock | 文档称支持至 ABI 7；网络端口从 ABI 4（约 Linux 6.7）起 |
| 发布节奏 | 约每月一版（3.4x→3.59，2025–2026 活跃） |
| 历史 | Exherbo 包构建沙箱演进约 16 年；近期 Rust 重写 |
| 生产用户 | 公开证据偏 Exherbo/个人与发行集成；未见大云厂商标杆 |

### 拦截模型与非虚拟化范围

- 主路径：seccomp-notify；对路径/网络等指针参数在用户态解析后，由 Syd 代执行允许的调用，规避经典 TOCTOU（相对 CONTINUE-in-sandbox）
- ptrace：最小且可选；SegvGuard 等依赖 ptrace 时可关
- 威胁模型对齐 seccomp：内核可信；沙箱内应用不可信；网络侧信道/物理攻击 out of scope（syd(7)）
- 已知缺口：chdir 路径仍有与 Landlock 共享的 TOCTOU 类议题（维护者承认）
- 非 gVisor 式完整内核 ABI 仿真：未虚拟化的接口依赖主机内核；io_uring 默认严控（≥3.58 / Linux 7.0 任务级限制，更旧内核则整类拒绝）

### Network / Fs / Devices 映射能力

- **Network**：sandbox/net 覆盖 UNIX、IPv4、IPv6、Netlink、KCAPI；可 default-deny，仅 allow/net/connect+unix!/path/to/broker.sock；Landlock lock/bind|connect 作第二层
- **EgressClosure**：组合 sandbox/net:on + 无外网规则 + unshare/net 可选 + lock:on 封印；broker 进程必须在沙箱外，仅被允许的 peer
- **Fs**：read/write/exec/stat/walk、path hiding、mask、immutable 只读根、bind+/root:tmpfs；Force（校验和）类 Veriexec，非 dm-verity 卷层
- **Devices**：sandbox/ioctl + allow/ioctl+名称/号；文档明确用于 GPU/PTY/DRM/KVM；公开示例偏 AMDGPU（hashcat.syd-3），NVIDIA 需自建 ioctl 白名单
- **RDMA**：未见专用产品级拒绝文档；可通过禁未支持 socket 族 / 禁设备节点+ioctl 间接收紧——证据偏薄，spike 需实测

### OCI 与嵌入

- syd-oci：youki 薄包装；create/start/state/kill/delete/exec/run 等齐全；可作 docker/podman --runtime；`--features oci` 构建
- 策略：/etc/syd/oci 或 XDG 下 hostname/domain/default.syd-3，否则内置 oci profile；create 时写入注解 org.exherbo.syd.config
- 无现成「Capsule 声明 → .syd-3」编译器；无 containerd CRI 插件，需 Hyper 侧走 OCI runtime 路径
- 嵌入：crates.io 为 GPL-3.0-only 多呼叫二进制 crate；Capsule launcher 应进程 exec syd/syd-oci，避免链库传染；Rust API 非友好「库嵌入」路径

### 性能、兼容、证明、CVM

- 相对 gVisor：无完整 Sentry；兼容面更贴近真内核，GPU/ioctl 更易「放行」但也更依赖白名单正确性
- 相对 crun：多一层用户态裁决，热路径有 notify 开销；换隔离深度
- 证明友好：Sandbox ID（128 hex）、策略原文进 OCI 注解、Force 校验和、syd-cat 可规范化配置——可 hash(final .syd-3 ∪ OCI config.json ∪ rootfs digest) 进 RTMR/vTPM；缺现成 AA 插件
- CVM（TDX/SEV）嵌套：无公开「不可用」报告；作为 guest 内用户态进程原则上可行。证据缺口：无生产 CVM 案例、无 vsock/TDX 专项文档——列为 spike 验证项
- CVE：维护者称对 CVE-2023-38408、CVE-2024-42318 等默认策略不受影响；未发现大规模已编号 Syd 自身 RCE 史——成熟度仍弱于 gVisor/Kata 生态审阅量

## 可行性裁决

| 维度 | 裁决 | 依据（摘要） |
| --- | --- | --- |
| OCI 对内 | Go | syd-oci + youki；docker/podman 可插 |
| Capsule 对外（Network/Fs/Devices） | Conditional go | 机制齐；需自建声明→.syd-3 编译器 |
| EgressClosure | Go | net default-deny + 仅 broker unix + lock:on |
| GPU Devices | Conditional go | ioctl 白名单可行；NVIDIA/CDI 映射自制；示例偏 AMD |
| CVM 嵌套 | Conditional go | 理论可行；无公开生产证据，须实测 |

**许可约束**：GPL-3.0-only：禁止把 Syd 以库形式链进闭源 Hyper。允许：发行/调用独立 syd、syd-oci 二进制；策略与启动器自有代码保持许可隔离。若未来必须 in-process API，需法务评估或换引擎。

## 引擎对比

| 维度 | crun | gVisor | Syd | Kata |
| --- | --- | --- | --- | --- |
| 隔离深度 | 命名空间+seccomp | 用户态内核 | seccomp-notify+Landlock+ns | 轻量 VM |
| OCI 插件 | 原生 | runsc | syd-oci(youki) | kata-runtime |
| Rust | 否(C) | 部分/Go 为主 | 是 | 否 |
| CVM 友好 | 弱（共享内核） | 中（仍共享宿主内核语义） | 中（guest 内可用，证据少） | 高（可进 TDX/SEV） |
| GPU | 易（设备直通） | 难/有限 | 条件（ioctl 白名单） | 直通/vGPU 成熟路线 |
| 成熟度 | 高（默认 runtime） | 高（云生产） | 中（活跃、用户面窄） | 高（机密容器） |
| 与 Capsule 面契合 | 弱（需大量外包策略） | 中（网络/FS 模型不同） | 高（声明式 path/net/ioctl） | 中（边界在 VM） |

**Pros**

- 已有 syd-oci，OCI 入门成本低于自研 shim
- Network/Fs/ioctl 颗粒度贴近 Capsule 声明
- default-deny + lock 封印适合 EgressClosure 证据
- Rust 实现、无 setuid、无 eBPF 特权依赖

**Cons**

- GPL-3.0-only 限制库嵌入
- 非完整内核仿真；漏洞面仍含宿主内核
- GPU/NVIDIA 策略需自研；公开样例不足
- 生产标杆与安全审计量不及 gVisor/Kata

## 推荐架构

Capsule launcher（Hyper Engine）→ 解包/校验 OCI 镜像（rootfs + config.json）→ Syd policy compiler（输入：Network / Fs / Devices / EgressClosure + CDI 设备集）→ 写出密封 `.syd-3`（lock:on）→ 调用 `syd-oci`（或 `syd` + 已挂根）exec；Host broker 在沙箱外，仅 unix/vsock 对等体出现在 allow/net。

须自建的胶水（高概率）：

- OCI/Capsule 启动编排（digest、只读根、lifecycle）——可复用 syd-oci，仍要 Hyper 适配层
- Capsule 声明 → .syd-3 编译器（含 EgressClosure 模板）
- CDI → 设备节点 + ioctl allowlist（尤其 NVIDIA）
- broker FD/路径注入与 peer 校验（unix 路径或 SCM_RIGHTS 策略）
- 证明钩子：hash(policy ∪ OCI config ∪ rootfs) → AA / RTMR

## 评绿路径

与 WASM（FR-SEC-028）对照，容器走 Capsule（FR-SEC-029）：有效声明 = manifest ∪ Host ∪ env − proven-impossible；observed ⊆ 有效声明且被强制。证据含 profile digest、挂载表、空网、Syd 策略 hash（及 org.exherbo.syd.config）、已发放 capability。

| 阶段 | 结论 |
| --- | --- |
| 能起但有网/宽挂载 | 可 Run；UNKNOWN / UNCONTROLLED |
| Capsule 全约束 + Syd 封印 + 证据齐 | 可按 policy 评 CONTROLLED（只证出口闭包） |
| 同进程 dylib 对照 | 仍不得绿（AC-032） |

OCI 注解与 Syd 配置是输入不是结论；Host 必须对照实测（启动对照器）。

## 分阶段计划

1. **P0 Syd spike**：无 GPU headless：OCI 镜像 → syd-oci；Capsule→.syd-3 最小编译器；network=none + 仅 broker unix；lock:on；证明策略 hash。对照同负载 crun。不接 AA。
2. **P1 Hyper Runtime**：actr.container/1 草案 + Engine actr-hyper-container-syd；Actor lifecycle/RPC 经现有 broker。可 Run，第三方非绿。并行保留 gVisor Engine 骨架作备选。
3. **P2 证据**：启动对照器 → sandbox digest 进 AA；AC-032 容器变体。满足则桌面/企业可 CONTROLLED。
4. **P3 加固与 GPU**：CDI→ioctl 白名单；可选 gVisor 标准档；CVM guest 内嵌套实测；必要时 Kata 作强隔离档。
5. **P4 产品**：企业分发 / 开发模式；不默认 Marketplace；绿仅限证据路径。crun 保留为开发对照。

首个目标 app：无 GPU 或单设备节点的 headless 服务；Front 仍 Keel Guest。

## 开放问题与杀伤线

Spike 杀伤线（任一触发则降级 gVisor 为主路径或收窄场景）：

1. 无法在 default-deny 下稳定只放行 broker unix，或出现可复现的旁路出网
2. 目标负载（含必要 GPU）在合理 ioctl 白名单下无法运行，且白名单被迫膨胀到不可审计
3. CVM guest 内 seccomp-notify/Landlock 不可用或与厂商内核选项冲突且无工单级修复
4. 法务认定即使 exec 子进程模型仍不可接受 GPL-3.0-only 运行时依赖
5. syd-oci/youki 路径无法满足 Hyper lifecycle（exec/attach/信号）且自研 shim 超过一迭代

仍开放（非立刻杀伤）：NVIDIA 完整 ioctl 集维护成本；RDMA 拒绝的一等公民策略；dm-verity 根与 Force 校验并存模型；上游单维护人风险与审计外包。

---

修订说明：本文为活设计稿；未对 nahwa/actrium 做任何 git commit/push。备份草稿可存于工作区 `syd-capsule-preresearch.md`。

## P0 Spike 结果

**2026-10-30 Asia/Singapore · Syd 3.59.0 +oci**

总体：继续 Syd。杀伤线 #1/#3/#5 未触发；#2 已在阿里云 H20 实测 ioctl 号：29 个、可审计（未触发），但 Syd 在该机 5.10 内核拒启，沙箱内执行仍待补；#4 法务未在本 spike 裁决。产物：`/workspace/syd-spike-p0/`。

| 杀伤线 | 结果 | 证据摘要 |
| --- | --- | --- |
| #1 default-deny 只放行 broker / 旁路出网 | PASS（未触发） | E2 沙箱→外 broker unix 通；E1/E3 TCP·UDP·其它 unix 拒；E4 abstract 拒；passfd 默认仅 stdio，继承已连 TCP FD 进不了子进程 |
| #2 NVIDIA ioctl 白名单膨胀不可审计 | 未触发（号层面）/ Syd 内 BLOCKED | 2026-10-29 阿里云 gn8v-tee（H20，驱动 570.211.01，CC on）strace：nvidia-smi 14 个、最小 CUDA 26 个、合计 29 个不同 ioctl 号；设备仅 nvidiactl/nvidia0/nvidia-uvm（nvidia-smi 另需 nvidia-caps）。注意 RM_CONTROL(0xc020462a) 复用：命令号在参数里，按号白名单粒度粗。Syd 3.59 因内核 5.10 缺 WAIT_KILLABLE_RECV 拒启（ENOSYS） |
| #3 CVM 缺 notify/Landlock 或被迫链库 | PASS（未触发） | 无 CVM 主机（文献项）；box Landlock ABI6 + user_notif；s7 ABI8 + user_notif；L1=GPL-3.0-only → Hyper 须 exec 二进制 |
| #4 法务拒 GPL-3.0-only | 未触发 | syd --version 明示 License: GPL-3.0-only；未做法务结论 |
| #5 syd-oci lifecycle 不够 | PASS（未触发） | syd-oci run tiny bundle → O1_OK（rootless uidmap + cgroupsPath） |

| ID | 结果 |
| --- | --- |
| E1 拒 TCP/UDP 1.1.1.1:443 | PASS |
| E2 仅 broker unix | PASS（PONG:from-sandbox） |
| E3 其它 unix/TCP 仍拒 | PASS |
| E4 abstract / 继承 FD / netlink | PASS/记（abstract deny；FD 默认 scrub；netlink errno 93） |
| F1 仅 /tmp 可写 | PASS |
| D1 无 nvidia 节点 | PASS*（主机亦无节点；deny 规则已写） |
| D2 最小 GPU ioctl | PARTIAL（CUDA 直跑 PASS；29 个 ioctl 号；Syd 内运行/网络与设备 deny 待 ≥5.19 内核 GPU 主机） |
| L1 GPL-3.0-only exec | PASS |
| K1 内核+Landlock+notify | PASS |
| O1 syd-oci tiny OCI | PASS |

下一步：① 在内核 ≥5.19（建议 6.x）的 NVIDIA 主机上让 Syd 实跑 D2 白名单（29 个号）并验证网络/设备 deny（阿里云 gn8v-tee 为 5.10，不可用）；② Hyper 只 `exec syd`/`syd-oci`，自建 Capsule→`.syd-3` 编译器；③ CVM guest 实测仍开放；gVisor 保留为标准备选。复现：`/workspace/syd-spike-p0/scripts/run-e1-e3.sh`。

## 参考来源

- <https://docs.rs/crate/syd/latest>
- <https://crates.io/crates/syd>
- <https://gitlab.exherbo.org/sydbox/sydbox.git>
- <https://man.exherbo.org/syd-oci.1.html>
- <https://man.exherbo.org/sydtutorial.7.html>
- <https://man.exherbo.org/syd.7.html>
- <https://archive.fosdem.org/2025/schedule/event/fosdem-2025-4176-syd-an-introduction-to-secure-application-sandboxing-for-linux/>
- docs/architecture/workload-runtimes.zh.md
- FR-SEC-029 / AC-032
