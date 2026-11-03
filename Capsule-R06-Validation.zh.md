# anhr 同等资源限额对照

Language: Simplified Chinese (zh-CN) · 2026-11-02

这次在 anhr 上对 Syd 和 gVisor 施加相同的宿主 cgroup v2 限额，测试 CPU
竞争、内存超限、进程数超限以及邻居实例的短时响应。两侧的 CPU、内存
与宿主任务上限均生效；允许 fork 的诊断配置中，gVisor 两次触及任务
上限后退出，尚未确定退出原因。

本次使用测试控制器和测试适配器，不计作 Hyper 生产集成或生产验收。

## 环境与方法

- anhr：Ubuntu 26.04.1 LTS，Linux `7.0.0-42-generic`，x86_64。
- Syd 3.59.0；gVisor `release-20261026.0`，`systrap` 平台。
- 每个实例单独放入一个宿主 cgroup：`cpu.max=50000 100000`（0.5 核）、
  `memory.max=268435456`（256 MiB）、`memory.swap.max=0`、
  `pids.max=128`、`memory.oom.group=1`。
- 两个实例固定在同一个宿主 CPU。运行时监督器、辅助进程及其宿主线程
  与负载一起计入该实例的限额；测试控制器在资源组外。
- gVisor 使用 `--ignore-cgroups=true`，由测试控制器在启动前统一设置宿主
  cgroup。这个实验验证外部 cgroup 的效果，不代表生产 OCI 配额集成已完成。

两类测试分开记录：

1. **严格契约**：使用现有静态 Capsule guest、Broker 测试对端、Syd 编译
   策略和 gVisor 的同契约 OCI seccomp 配置。当前声明禁止子进程。
2. **诊断配置**：使用两侧相同的静态 C 负载，允许标准输入输出与 fork，
   用来实际触及宿主任务上限及观察 cgroup OOM。它不是隐私契约验收。

两类测试都使用上述相同的宿主资源限额。Syd 的严格策略另外包含自身的
`mem/max` 和 `pid/max`；它们与 gVisor 的契约限制方式并不完全相同。

## CPU 与邻居

诊断负载在同一 CPU 上持续运算约 5 秒。表中数字是邻居实例 cgroup 的
CPU 使用量除以观测时间，单位为核：

| 邻居运行条件 | Syd | gVisor |
| --- | ---: | ---: |
| 压力实例空闲 | 0.500 | 0.501 |
| 压力实例同时运算 | 0.495 | 0.499 |

两侧都记录到 cgroup CPU 限速。严格契约的另一次约 2 秒忙循环中，邻居
各完成 **20 / 20** 次 Broker Echo。该结果说明本次短时负载下邻居保持
响应，不能据此保证长期公平性或生产尾延迟。

## 内存、OOM 与邻居

严格契约下，压力 guest 请求并触及 384 MiB：

| 检查 | Syd | gVisor |
| --- | --- | --- |
| 压力实例 | Syd 自身的内存限制先返回 `ENOMEM`；实例未退出 | 达到 256 MiB cgroup 上限，发生组 OOM；压力实例退出 |
| cgroup `oom_group_kill` 增量 | 0 | 1 |
| 压力期间邻居 Echo | 1 / 1 成功 | 9 / 9 成功 |

诊断配置移除了 Syd 的额外内存限制，仅比较相同宿主 cgroup 上限。两侧
压力实例均到达 256 MiB 并发生一次组 OOM；邻居分别完成 **14 / 14**、
**21 / 21** 次短时探测，没有邻居 OOM 事件。

由于测试显式设置了 `memory.oom.group=1`，组内进程被一起回收是本次
配置的行为，不能归因于某个引擎的默认 OOM 策略。

## 进程数与邻居

Linux cgroup 的 PID 控制器统计宿主任务，包括线程；它的 128 上限不等于
guest 可以创建 128 个进程。启动采样中，Syd 实例约占 5 个宿主任务，
gVisor 实例约占 25～28 个；这些数字随运行环境变化。

严格契约的 fork 探针由契约先行限制，两个 cgroup 的 `pids.events:max`
均未增加：Syd 的压力实例终止，gVisor 返回 `EPERM` 且实例存活。
本测试不据 Syd 的结果断言子进程从未执行任何指令。

在允许 fork 的诊断配置中：

| 检查 | Syd | gVisor |
| --- | --- | --- |
| 低负载对照 | 24 个子进程创建并清理 | 24 个子进程创建并清理 |
| 触及 128 宿主任务 | 创建 123 个子进程后返回 `EAGAIN`，实例存活 | 压力实例退出，退出码 2；测试程序未返回创建失败结果 |
| 复核 | 再次观察到相同结果 | 再次观察到相同退出；`pids.events:max` 增加、没有内存 OOM 事件 |
| 邻居 | 压力期间保持响应 | 压力期间保持响应 |

gVisor 的低负载对照表明，允许 fork 的测试程序能够正常创建和清理
子进程。达到上限后的具体退出原因仍需进一步调查；该现象不应直接
等同于当前禁止 fork 的 Capsule 契约已经失效。

## 证据与边界

原始结果与测试脚本见 [R06 数据与脚本](anhr-r06-evidence-20261102.zip)：

- `anhr-r06/all.json`：诊断配置的 CPU、内存和进程数对照。
- `anhr-r06/confirm/results.json`：进程数的低负载与超限复核。
- `anhr-r06/strict/results.json`：现有 Capsule 测试契约下的探针结果。
- `anhr-r06/cleanup-audit.json`：测试清理记录。

测试结束后，审计检查了 **117 个启动时记录的进程**；未发现残留进程、
测试资源组或宿主可见挂载。证据包保留源脚本和各结果，但脚本依赖 anhr
上的固定运行时与 guest 路径，并非独立的生产测试工具。

这是一台开发机上的短时实验，不能证明长期多租户公平性、完整 OCI
兼容性或生产资源治理。GPU、CVM/TEE 与远程证明未在本次覆盖。

参考：[Linux cgroup v2 控制器文档](https://docs.kernel.org/admin-guide/cgroup-v2.html)。
