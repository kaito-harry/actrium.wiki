# anhr 软件补测：RDMA、vsock、资源、OCI 与稳定性

Language: Simplified Chinese (zh-CN)

日期：2026-11-02，Asia/Shanghai。

本轮在 anhr 上开展用户选定的七组验证，并整理此前的 dm-verity＋Force
专项结果。Syd 3.59.0、gVisor release-20261026.0 / systrap、crun 1.30.1；
Ubuntu 26.04.1、Linux 7.0.0-42-generic。测试程序和适配器均为实验支架，
不计作 Hyper 生产后端交付，也不签发 ActorAssurance。

## 结果总览

| 项目 | 结果 | 证据边界 |
| --- | --- | --- |
| 软件 RDMA | Soft-RoCE 在私有网络命名空间的 loopback 上完成 20 次 RC 往返；同一设备的 uverbs 节点直接打开成功，Capsule 策略下打开返回 EACCES | 是软件设备和节点拒绝对照，未覆盖真实 RDMA 网卡及全部 verbs／ioctl 路径 |
| vsock | 本机 loopback 直接与宽松 Syd 对照均完成 ping/pong；Capsule 策略下 socket 返回 EAFNOSUPPORT，服务端未收到连接 | 本机回环，不代表真实 CVM/vsock 已验证 |
| 同等资源限额 | 两侧均触发 0.5 核 CPU 限流、256 MiB 组内 OOM；独立邻居进程存活 | 诊断负载与先前严格 Capsule 测试分开，未额外设置 swap 或组 OOM |
| 进程数上限 | 64 个宿主任务上限下 Syd guest 在 59 次 fork 后收到 EAGAIN；gVisor 达到 cgroup 上限后退出码 2，未输出完成标志。512 上限下同一 gVisor 负载完成 96 次 fork | 放行 fork 的诊断策略，不是严格 Capsule 策略；不能把退出原因直接归结为某一内部组件 |
| Syd rootless OCI | 受阻：root 用户 userns 对照成功；nobody 写入 uid_map 返回 EPERM。实际 syd-oci create 还报告当前构建未启用所需的 systemd cgroup 功能 | 未修改 AppArmor 或系统级用户命名空间配置；生命周期及设备拒绝未验收 |
| 多层 OCI 和动态库 | umoci 解包两个 gzip 层；覆盖、whiteout 删除和符号链接符合预期。动态链接测试程序在 crun 和 syd-oci 下均成功 | 宽松诊断策略，不是 Broker-only 合同；原实验解包器按边界拒绝压缩层 |
| 真实无 GPU 服务 | Ubuntu busybox-static 的 httpd 在 crun 私有网络内正常响应。它是非 PIE，Syd 默认拒绝；显式放宽非 PIE 后在 Syd 内响应成功 | 放宽后的案例只证明兼容性，不作为隐私闭包或生产安全策略通过 |
| 持续运行 | Syd 599 次、gVisor 600 次 Echo，无调用错误；两侧各 4 个生命周期，约 10 分钟；每 30 次还验证一次授权 Host 回调 | 每侧每秒约一次、每 150 秒重启，两个实例同时运行；不是过夜耐久或生产容量测试 |
| 有界模糊与竞态 | 210 个实验解包器异常条目均按该夹具规则拒绝；真实 guest 的 140 个错误帧均关闭连接，无观察到崩溃或挂起 | 样本有限，不能证明所有 ELF、镜像或协议输入安全 |

## 本轮保留的问题

1. **实验 OCI 解包器接受规范化后重复路径。** `work/a` 与 `work/./a`
   两个条目被视作不同名称，但最终落在同一路径，后者覆盖前者。该测试
   针对实验解包器，未证明 umoci 或 OCI 运行时存在相同问题，也未证明
   未认证内容绕过镜像摘要。
2. **实验启动前检查与路径执行之间存在可控替换窗口。** 在测试控制器
   对暂存目录有写权限的前提下，调用已有 `verify_tree` 后替换可执行文件，
   25 次受控编排均执行了替换后的文件；再次核验能发现变化。这不是 guest
   逃逸，也不代表已实现的生产密封机制存在漏洞。生产路径需要不可变材料
   和与执行绑定的原子校验。
3. **rootless 与低进程上限仍有环境／运行时差异。** 不能把用户命名空间
   被拒、systemd cgroup 功能未启用、或 gVisor 低上限退出记作通过。
4. **自动清理尚不能按本轮全局宣称通过。** 资源试验的初版脚本只检查进程和
   cgroup，事后发现 11 个 gVisor 测试网络命名空间挂载残留；另外，未显式
   指定 cgroupsPath 的 Syd OCI 服务试验有两个监督进程残留，`kill --all`／
   delete 查找的 cgroup 名与实际名字不一致。均按本轮唯一标识人工清理。
   测试脚本增加显式挂载清理和 cgroupsPath 后，各运行一项独立对照通过；
   这不替代生产级崩溃恢复验收。

最终独立审计检查 39 个持续运行相关 PID，并检查本轮进程、cgroup、挂载、
临时目录及软件 RDMA 设备；没有发现剩余项。初始审计、人工清理和最终审计
均保留在证据中。

## 持续运行的测量边界

两套测试均使用相同静态 Capsule guest 和 Broker 帧协议；gVisor 显式启用
OCI seccomp。约每 30 秒采样进程族 RSS 和 FD：Syd 的 RSS 合计约
18,460–18,760 KiB，FD 合计为 8；gVisor 的 RSS 合计约 64,272–66,416 KiB，
FD 合计为 161。实例按计划重启，RSS 是进程族合计而非独占内存，不能据此
证明长期没有泄漏。测试期间还执行了其他隔离实验，延迟样本不作为新的
生产性能基准。

## 前序完整性专项

dm-verity＋Force 主验证 51/51、缓存读取补测 3/3 符合预期：修改镜像数据、
程序、链接库、动态加载库或哈希树均在对应的校验条件下被拒绝。Force 不
覆盖普通数据读取；如果重新生成并信任新的根哈希，dm-verity 会接受对应
数据，这是信任根边界而非绕过。测试使用普通 anhr VM 和原生 Syd，不构成
TEE/CVM 远程证明。专项样本为 64 MiB ext4、16 MiB 读取；缓存读取约 3 ms，
O_DIRECT 读取约从 15 ms 增至 84 ms，不能泛化为生产存储性能。

## 证据与复现

结构化摘要见 `anhr-r07-summary.json`；证据包包含 `results/`、`source/`、
原先 dm-verity 专项摘要，以及失败尝试和清理记录。各脚本硬编码本轮独立
目录；复现前须改为新的专用目录和唯一资源前缀。RDMA/vsock 使用的软件
模块和设备须由具备相应权限的测试环境提供；不要改变共享主机的全局安全
策略来强行取得通过结果。

主要来源：`network.json`、`resources.json`、`resources-512.json`、
`rootless.json`、`image-fuzz.json`、`image-race-control.json`、
`protocol-fuzz.json`、`busybox-nopie.json`、`endurance-*.json`、
`cleanup-audit.json`、`cleanup-remediation.json`、`cleanup-audit-final.json`。
R04、R05、站内已有 R06 与本轮检查的测试条件不同，计数不能相加。
