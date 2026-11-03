# R05 · anhr OCI 链路、生命周期与 Netlink 补测

Language: Simplified Chinese (zh-CN)
日期：2026-11-02，Asia/Shanghai。

本报告根据本轮英文实测报告及最终 results.json 整理。R05 是本站对本轮记录的编号；不代表生产发布。

## 结果与范围

三组补测已完成，共 **153 个检查：147 项符合预期，6 项未满足**。未满足断言归属三类限制，并非六个独立漏洞。测试保留非零退出码，未将这些结果改记为通过。

环境为 anhr：Ubuntu 26.04.1 LTS、Linux 7.0.0-42-generic、Syd/syd-oci 3.59.0、crun 1.30.1，使用 rootful OCI。crun 是功能正向对照，不解释 Syd 策略，也不代表同等安全契约。本轮没有重测 gVisor 或性能。

| 检查组 | 满足 / 总数 |
| --- | ---: |
| 严格 OCI 链路 | 38 / 39 |
| rootful 监督进程能力观察 | 1 / 2 |
| 可信启动器的启动前校验 | 15 / 15 |
| Netlink 正反对照（含清理） | 12 / 12 |
| 生命周期诊断 | 81 / 85 |
| 合计 | 147 / 153 |

这些是包含正向控制、负向检查和清理的断言数量，不能解读成 153 个独立工作负载或完整 OCI 规范认证。

## 已补齐的链路

固定 OCI Image Layout → manifest/config/layer 摘要和 diff ID 校验 → 解包 → Capsule 声明 → OCI 模式策略编译 → 注解 → create/start → 真实 Rust guest 与鉴权 Broker → Host 回调 → exec → 退出与清理。

create 前后确认用户程序没有提前执行；Broker 校验实例 nonce 和对端所属 cgroup。Echo 与允许的 Host 回调成功，Syd 拒绝未声明文件和回环访问，crun 对相同操作成功；只读根写入在两侧都被拒绝。正常策略下，允许的 exec 成功，未声明程序以 EACCES 拒绝，主 guest 继续正常响应。

镜像输入限于本地、固定单层、静态测试负载。Registry 认证、发布者签名、任意发行版镜像、通用多层/whiteout、动态库加载均未在本轮验收。启动前校验通过也不等于已经交付不存在竞态的生产启动器。

## 六项未满足与三类限制

1. **exec 重读可变 bundle（2 项）**：宿主在 create 后改宽策略，主进程仍按原策略运行；后续 raw exec 却读取修改后的 config.json，并成功执行原本被拒绝的程序。严格与诊断两条路径均复现。修改来自宿主测试控制器，未证明 guest 能改策略、突破 lock:on 或逃逸。生产路径须保护 bundle，并核验每次 exec 的授权、策略、配置和程序身份；仅核对 create 时的注解不够。
2. **run --keep 没有保留退出状态（3 项）**：TERM、KILL 和暂停恢复后的正常退出均使 state 返回 ENOENT。create/start 路径可以保留 stopped 状态，直到显式 delete；上层应可靠保存退出码，不能依赖该版本 run --keep 的行为与 crun 一致。
3. **rootful Syd 监督进程保留权限（1 项）**：监督进程有效能力为 0x80000，即 CAP_SYS_PTRACE；guest 的 CapEff=0、NoNewPrivs=1。这是可信监督器的权限，不是已证明的 guest 提权。须明确可信边界，不能将整个容器描述为所有进程均无能力。rootless OCI 未测，R04 的 native 普通用户结果不能替代它。

## 生命周期与终端

- exec 的退出码、stdin/stdout/stderr 均已验证；主进程 EOF 能产生预期退出码。
- create --console-socket → start 通过 SCM_RIGHTS 提供真实 PTY；输入输出、37×111 窗口尺寸、保留 master FD 后重接成功。
- 两个独立客户端先后连接和退出，监督方保留 master FD 时 guest 不因客户端退出而挂断。尚未实现生产鉴权 attach 服务，也未验收监督方重启后的终端恢复。
- 默认 kill TERM／USR1 返回成功，但有限等待内 guest 处理函数未收到信号。kill --all USR1／TERM／KILL 的实际效果已验证；TERM 退出 42，KILL 退出 137。此为单 guest 配置，多进程的信号范围需另行定义。
- pause 阻止排队 ping 继续处理，resume 后收到 PONG。

stdio/PTY 采用允许附加通道的诊断配置，不能计入 Broker-only 隐私闭包通过。严格链路将 guest 标准流连接到 /dev/null。

这些结果证明生命周期原语可用并揭示适配要求，尚不能证明完整 Hyper 生命周期验收或生产 shim 在一个迭代内完成；原方案的生命周期路线重评门槛仍需保留。

## Netlink 的有效对照

| 操作 | 正向控制 | Syd 拒绝 | Syd 显式允许 |
| --- | --- | --- | --- |
| native ROUTE / RTM_GETLINK | 完整返回 3 个接口 | socket errno 93 | 完整返回 3 个接口 |
| native USERSOCK | 与自有接收端完成 32 字节往返 | socket errno 93，接收端新增 0 条消息 | 完成往返，接收端新增 1 条消息 |
| OCI ROUTE | crun 完整查询，仅见隔离网络中的 lo | socket errno 93 | 完整查询，仅见 lo |

允许组只增加被测 Netlink family，没有关闭全部网络限制。现在 errno 93 的拒绝结果已有同操作成功的控制支持。ROUTE 探针只查询，不修改接口或路由。

初次 USERSOCK 回包使用 nlmsg_pid=0，被 Syd 的内核通知过滤器丢弃；最终探针使用真实端口 ID 并校验来源、消息头和内容。此为测试修正，不计作 Syd 缺陷。

## 编译器与清理

新增 compile_oci / capsule_compile --oci，避免 native 的 off profile 展开成 syd-oci 3.59.0 不支持的 sandbox/pty:off；保留固定访问限制及 Broker nonce，重新计算策略摘要。不能泛化为所有 include_profile 指令都不支持。

最终 17 个容器清理通过；包括前序尝试共审计 53 个实例，无遗留 PID、状态、bundle、cgroup 或宿主可见挂载。编译、格式、Python 语法、6 项编译器/输入单测及 1 项既有 native Broker/生命周期实跑回归通过。

**本轮正常清理通过不抵销 R04 控制方崩溃后的自动回收缺口。** R04 的六项仍单独保留：两侧进程/文件自动清理四项、重复包声明条目一项、gVisor 普通用户 AppArmor 拒绝一项。两轮计数不相加、不替代。

## 仍开放的验收

生产 Hyper 集成、独立期限与崩溃监督、资源配额、产品授权/撤销、AA、完整模糊测试、跨内核和长时稳定性仍未完成。GPU/CVM 需要目标环境。本轮结果不能直接声明 CONTROLLED，也不构成生产默认 Engine 的批准。

## 证据

- [英文原报告](ANHR_R05_REPORT.en.md)
- [R05 结构化摘要](anhr-r05-summary.json)
- [R05 精简证据与相关源码](anhr-r05-evidence-20261102.zip)

精简包保留最终 results.json、运行日志、状态与配置记录、清理核对、编译检查和相关测试源码；不含运行时/镜像二进制或被最终结果替代的前序尝试。原始完整证据包 SHA-256：`54beb1ea3a65db7da9f950531c0dd149ef68412fbf3e13a6d4fd80801c0f65ba`。
