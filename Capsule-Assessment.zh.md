# Capsule 测试结论与选型

Language: Simplified Chinese (zh-CN). Evidence dates: 2026-11-02; environment supplement: 2026-11-03.

**结论：** Syd 在已覆盖的静态、单任务、Broker-only 场景下可继续工程化；尚不能宣布完整 Capsule 目标达到 CONTROLLED，也没有批准生产默认后端。gVisor 保留为标准备选，crun 是功能对照。有限测试不构成不存在逃逸或侧信道的证明。

## 测试环境

anhr：Ubuntu 26.04.1 LTS、Linux 7.0.0-42-generic、x86_64 KVM VM；Syd/syd-oci 3.59.0、gVisor release-20261026.0（systrap）、crun 1.30.1。Landlock ABI 8，mseal 可用。不同轮次与诊断配置的计数不能直接相加。

## 通过、部分通过与限制

| 方向 | 结果与边界 |
| --- | --- |
| 出口与文件 | 授权 Broker 调用通过；受测的其他网络、文件与跨实例访问被拒。Netlink 有明确正向、拒绝和显式允许对照。 |
| OCI 主路径 | 本地单层 OCI 测试经过摘要校验、解包、声明编译、注解、create/start、Broker 与清理。R05 共 153 项检查，147 项符合预期、6 项未满足；这些是断言，不是独立漏洞数量。 |
| 镜像完整性 | dm-verity + Force 主验证 51/51，缓存补测 3/3；依赖可信内核和根哈希，并非 TEE 远程证明。 |
| 软件 RDMA / vsock | Soft-RoCE 完成 20 次 RC 往返，测试设备节点在 Capsule 策略下被拒；vsock 本机回环正反对照完成。未覆盖真实 RDMA 设备、全部 verbs/ioctl 或真实 CVM。 |
| 资源限额 | CPU、内存与任务数有短时控制和邻居实例对照；部分使用允许 fork 的诊断配置。长期公平性未证明。 |
| OCI 兼容 | 限定两层 gzip、whiteout 和动态程序对照通过；非 PIE BusyBox 要显式放宽策略，不能算严格 Capsule 契约通过。 |
| 稳定性与模糊 | 约 10 分钟每侧约每秒一次 Echo，各 4 个生命周期无调用错误；140 个错误协议帧未观察到崩溃或挂起。不是过夜耐久或全面模糊测试。 |
| rootless OCI | Syd 的普通用户 uid_map 和当前构建的 systemd cgroup 受阻，未完成验收。原生 Syd 普通用户通过不能代替 OCI 测试。 |

## 不同实验配置不能合并成一个“全部通过”

- **R04 / R05 严格路径：** 单任务、静态 PIE、Broker-only。R05 的 PTY / stdio 生命周期另用诊断策略，不是额外隐私出口已被准许的证明。
- **R06 相同宿主 cgroup 限额：** 计入运行时辅助进程和宿主线程，不等于相同 guest 可用容量。Syd 严格配置先返回 ENOMEM，gVisor 触及组 OOM；两侧相同 OOM 行为仅在移除 Syd 额外限制的诊断配置中比较。R07 的资源参数与 R06 不完全相同，须看原报告。
- **fork：** Syd 的严格探针终止实例，gVisor 返回 EPERM。Syd 的结果不能证明子进程从未执行任何指令；拒绝创建子进程的强语义尚不能由结果等同推出。
- **R07 兼容性：** 动态程序和非 PIE 服务运行依赖不同或放宽后的策略；不能把它们与静态严格路径的能力结论拼接。
- **生命周期缺口：** 正常退出清理成功不抵销控制方死亡后的残留；实验控制器的故障不能直接归为 Syd 自身逃逸。

CONTROLLED 是对当前 Actor 状态、全部不可排除效果和信任策略的评定，不是对某个引擎的认证标签。仅 Broker 出口、验签或所有当前探针通过，都不足以确认不存在 Retain 或全部 Transfer 受控。正式要求与本次已测范围的映射见 [[审阅记录|Capsule-Review-20261103.zh]]。

## 有限性能对照

同一静态工作负载，含准备的启动中位数 Syd 851.44 ms、gVisor 1202.89 ms；1 KiB Echo 0.082 / 0.157 ms；进程树 PSS 16.21 / 51.39 MiB。元数据和 64 KiB Echo 的中位数则偏向 gVisor。样本小，未对齐这组性能测试的资源限额，不代表生产容量或 SLA。

完整方法、失败项、时间和证据见 [[R04|Capsule-R04-Validation.zh]]、[[R05|Capsule-R05-Validation.zh]]、[[R06|Capsule-R06-Validation.zh]]、[[R07|Capsule-R07-Validation.zh]]。
