# 实验 3 记录：第 5 组

评分时依据本文件和 `runs/` 中的原始数据核对。本文件中的每一个数值，都须能在某个 `runs/<名字>/` 的文件中找到：表格用 `scripts/table.sh` 生成或从 `summary.md` 中复制后粘贴，其他数值注明出处（例如“`runs/b2-cpu/summary.md` 缺口表第 1 行”）。不要只贴截图。将 `<填写>` 替换为本组的内容。

标有“预测”的小节须在对应的测量之前写好，写好后不要修改。预测错误不扣分，与实测不一致之处在分析中讨论。

## 1. 基本信息

| 项                            | 内容                                                                                                                                                                                                                             |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 小组                          | 第 5 组                                                                                                                                                                                                                          |
| 仓库地址                      | https://github.com/maltuned/ops-lab3-5                                                                                                                                                                                           |
| 主机                          | 通用计算型 \| 2vCPUs \| 4GiB \| x1.2u.4g                                                                                                                                                                                         |
| CPU                           | General Purpose Processor；2 vCPU                                                                                                                                                                                                |
| 内存与 swap                   | 3729；无                                                                                                                                                                                                                         |
| 操作系统、内核、systemd       | Debian GNU/Linux 13 (trixie)；6.12.118+deb13-amd64；systemd 257 (257.13-1~deb13u1)                                                                                                                                               |
| cgroup                        | cgroup2fs；cpuset cpu io memory hugetlb pids rdma misc                                                                                                                                                                           |
| Go、Prometheus、node_exporter | go version go1.27.2 linux/amd64；prometheus, version 3.13.4 (branch: HEAD, revision: 007a9e9ba628f815ce83e1ba9f29b97981996c3c)；node_exporter, version 1.12.1 (branch: HEAD, revision: 6044da783597cc3b57aef7580ddcdcff58a4ee99) |
| 分核                          | 实例：1；loadgen、lbd、scaler、Prometheus、node_exporter：0                                                                                                                                                                      |

## 2. 任务 A：配额，节流与 OOM

### 2.1 A1 配额算术

预测（测量之前写）：配额 0.5 核、周期 100 ms 时，1 个和 2 个线程跑满，每个线程每个周期运行多久、被停多久？本机上 enrolld 的 GOMAXPROCS 会是几，为什么？

1 个线程跑满，每个线程每个周期运行 50 ms，被停 50 ms；2 个线程跑满，每个线程每个周期运行 25 ms，被停 75 ms。CPU 核数为 2，affinity 默认是 2，CPU quota 为 50%，向上取到 2，因此 `GOMAXPROCS` 为 2。

两次 `-burn` 的输出：

```text
cgroup：/sys/fs/cgroup/system.slice/run-p2401-i2701.scope
cpu.max：配额 0.50 核，周期 100ms（每个周期最多 50 ms CPU 时间）
GOMAXPROCS=2，忙线程 1 个，计数 10.0 秒
实际用核 0.50；周期 100 个，被节流 100 个（100%）；被停共 5.19 秒（按 CPU 累计）
每个线程每个周期被停：实测 51.9 ms，算术 50.0 ms
cgroup：/sys/fs/cgroup/system.slice/run-p2406-i2706.scope
cpu.max：配额 0.50 核，周期 100ms（每个周期最多 50 ms CPU 时间）
GOMAXPROCS=2，忙线程 2 个，计数 10.0 秒
实际用核 0.50；周期 100 个，被节流 100 个（100%）；被停共 14.99 秒（按 CPU 累计）
每个线程每个周期被停：实测 74.9 ms，算术 75.0 ms
```

| 线程数 | 周期数 | 被节流的周期 | 实际用核 | 每线程每周期被停（实测） | 算术    |
| ------ | ------ | ------------ | -------- | ------------------------ | ------- |
| 1      | 100    | 100          | 0.50     | 51.9 ms                  | 50.0 ms |
| 2      | 100    | 100          | 0.50     | 74.9 ms                  | 75.0 ms |

### 2.2 A2 节流与 p99

本组写的节流比例查询（与 `deploy/queries-red.txt` 一致）：

```text
throttle_ratio      sum(rate(cgroup_cpu_throttled_periods_total{job="enrolld"}[${window}])) / sum(rate(cgroup_cpu_periods_total{job="enrolld"}[${window}]))
```

配额 100% 时测得的每请求 CPU：4.1657 ms（`runs/<名字>/red.csv` 的 `cpu_ms_per_req`）；据此选定的到达率：96 请求/秒，平均约 0.4 核。

预测（配额改为 50% 之前写）：平均用量低于配额，p99 会不会变？节流比例大约多少？

会变。节流比例小于 50%。

各次实验的数据（`scripts/table.sh runs/<名字> ok_rps p50_ms p99_ms server_p99_ms gomaxprocs cg_limit_cores cg_cpu_cores throttle_ratio throttled_s_per_s`，每次一张表）：

| step | target_rps | ok_rps | p50_ms | p99_ms | server_p99_ms | gomaxprocs | cg_limit_cores | cg_cpu_cores | throttle_ratio | throttled_s_per_s |
| ---- | ---------- | ------ | ------ | ------ | ------------- | ---------- | -------------- | ------------ | -------------- | ----------------- |
| 1    | 30         | 28.8   | 6.85   | 8.71   | 9.95          | 2          | 1              | 0.124433     | 0              | 0                 |
| 2    | 60         | 63.5   | 6.83   | 10.99  | 9.96669       | 2          | 1              | 0.265701     | 0              | 0                 |
| all  | -          | 46.1   | 6.84   | 10.56  | -             | -          | -              | -            | -              | -                 |

| step | target_rps | ok_rps | p50_ms | p99_ms | server_p99_ms | gomaxprocs | cg_limit_cores | cg_cpu_cores | throttle_ratio | throttled_s_per_s |
| ---- | ---------- | ------ | ------ | ------ | ------------- | ---------- | -------------- | ------------ | -------------- | ----------------- |
| 1    | 96         | 99.2   | 6.87   | 10.79  | 9.95351       | 2          | 1              | 0.413732     | 0              | 0                 |
| 2    | 96         | 92.7   | 6.87   | 10.64  | 9.95776       | 2          | 1              | 0.374609     | 0              | 0                 |
| all  | -          | 95.9   | 6.87   | 10.69  | -             | -          | -              | -            | -              | -                 |

| step | target_rps | ok_rps | p50_ms | p99_ms | server_p99_ms | gomaxprocs | cg_limit_cores | cg_cpu_cores | throttle_ratio | throttled_s_per_s |
| ---- | ---------- | ------ | ------ | ------ | ------------- | ---------- | -------------- | ------------ | -------------- | ----------------- |
| 1    | 96         | 99.2   | 6.94   | 40.66  | 38.92         | 2          | 0.5            | 0.41092      | 0.35           | 0.0815877         |
| 2    | 96         | 92.7   | 6.92   | 40.90  | 31.0471       | 2          | 0.5            | 0.373264     | 0.194245       | 0.0410751         |
| all  | -          | 95.9   | 6.93   | 40.66  | -             | -          | -              | -            | -              | -                 |

| step | target_rps | ok_rps | p50_ms | p99_ms | server_p99_ms | gomaxprocs | cg_limit_cores | cg_cpu_cores | throttle_ratio | throttled_s_per_s |
| ---- | ---------- | ------ | ------ | ------ | ------------- | ---------- | -------------- | ------------ | -------------- | ----------------- |
| 1    | 96         | 99.2   | 6.89   | 11.32  | 9.95705       | 2          | 0.7            | 0.413497     | 0.0142857      | 0.002021          |
| 2    | 96         | 92.7   | 6.89   | 10.70  | 9.9617        | 2          | 0.7            | 0.374352     | 0.0142857      | 0.000325857       |
| all  | -          | 95.9   | 6.89   | 11.08  | -             | -          | -              | -            | -              | -                 |

| step | target_rps | ok_rps | p50_ms | p99_ms | server_p99_ms | gomaxprocs | cg_limit_cores | cg_cpu_cores | throttle_ratio | throttled_s_per_s |
| ---- | ---------- | ------ | ------ | ------ | ------------- | ---------- | -------------- | ------------ | -------------- | ----------------- |
| 1    | 96         | 99.2   | 8.39   | 39.25  | 34.7682       | 1          | 0.5            | 0.406664     | 0.264286       | 0.0344299         |
| 2    | 96         | 92.7   | 8.35   | 35.03  | 20.425        | 1          | 0.5            | 0.3696       | 0.15           | 0.0241715         |
| all  | -          | 95.9   | 8.37   | 37.55  | -             | -          | -              | -            | -              | -                 |

### 2.3 A3 OOM

预测（测量之前写）：`/api/report?mb=8&ms=500` 在到达率 10、20、30 时平均和最多各有几个在途请求？RSS 大约多少？在 `MemoryMax=200M` 下会在哪一个阶段被杀？

平均有 5、10、15 个在途请求；RSS 大约为 40 MB、80 MB、120 MB。30 RPS 时堆增长到约 240 MB 才触发 GC，这个阶段会被杀。

| step | target_rps | ok_rps | error_rate | p99_ms | inflight_avg | report_inflight_max | rss_max_mb | heap_max_mb | mem_current_max_mb | mem_limit_mb |
| ---- | ---------- | ------ | ---------- | ------ | ------------ | ------------------- | ---------- | ----------- | ------------------ | ------------ |
| 1    | 10         | 9.1    | 0.0000     | 504.48 | 4.26667      | 7                   | 157.664    | 105.363     | 155.617            | 200          |
| 2    | 20         | 1.8    | 0.9091     | 504.53 | -            | -                   | -          | -           | -                  | -            |
| all  | -          | 5.5    | 0.6228     | 504.51 | -            | -                   | -          | -           | -                  | -            |

| step | target_rps | ok_rps | error_rate | p99_ms | inflight_avg | report_inflight_max | rss_max_mb | heap_max_mb | mem_current_max_mb | mem_limit_mb |
| ---- | ---------- | ------ | ---------- | ------ | ------------ | ------------------- | ---------- | ----------- | ------------------ | ------------ |
| 1    | 10         | 9.1    | 0.0000     | 504.01 | 4.33333      | 7                   | 140.344    | 121.373     | 141.02             | 264          |
| 2    | 20         | 6.1    | 0.6919     | 503.92 | 13.5         | 16                  | 223.828    | 153.501     | 223.004            | 264          |
| all  | -          | 7.6    | 0.4740     | 503.96 | -            | -                   | -          | -           | -                  | -            |

| step | target_rps | ok_rps | error_rate | p99_ms | inflight_avg | report_inflight_max | rss_max_mb | heap_max_mb | mem_current_max_mb | mem_limit_mb |
| ---- | ---------- | ------ | ---------- | ------ | ------------ | ------------------- | ---------- | ----------- | ------------------ | ------------ |
| 1    | 10         | 9.1    | 0.0000     | 504.03 | 4            | 9                   | 155.012    | 113.365     | 150.711            | 200          |
| 2    | 20         | 17.1   | 0.1338     | 503.87 | 7.93333      | 12                  | 202.219    | 169.414     | 197.043            | 200          |
| 3    | 30         | 21.1   | 0.3242     | 504.04 | 10.5333      | 12                  | 202.559    | 177.443     | 197.348            | 200          |
| all  | -          | 15.8   | 0.2123     | 503.96 | -            | -                   | -          | -           | -                  | -            |

被杀的证据（`systemctl show -p ActiveState,Result,ExecMainStatus lab3-a` 和 `journalctl -u lab3-a` 的相关行，`dmesg` 或 `/var/log/kern.log` 中的 oom-kill 行）：

```text
Result=oom-kill
ExecMainStatus=9
ActiveState=failed
Nov 28 00:37:27 ecs-119a enrolld[5360]: 2026/11/28 00:37:27 enrolld v1 监听 127.0.0.1:8081；GOMAXPROCS=2；cgroup /sys/fs/cgroup/system.slice/lab3-a.service；预热 0s；读：work=200000、pool=32、db-ms=2；写：sync=each
Nov 28 00:38:05 ecs-119a systemd[1]: lab3-a.service: A process of this unit has been killed by the OOM killer.
Nov 28 00:38:05 ecs-119a systemd[1]: lab3-a.service: Main process exited, code=killed, status=9/KILL
Nov 28 00:38:05 ecs-119a systemd[1]: lab3-a.service: Failed with result 'oom-kill'.
Nov 28 00:38:05 ecs-119a systemd[1]: lab3-a.service: Consumed 438ms CPU time, 200M memory peak.
[ 5053.347334] enrolld invoked oom-killer: gfp_mask=0xcc0(GFP_KERNEL), order=0, oom_score_adj=0
[ 5053.374308] oom-kill:constraint=CONSTRAINT_MEMCG,nodemask=(null),cpuset=/,mems_allowed=0,oom_memcg=/system.slice/lab3-a.service,task_memcg=/system.slice/lab3-a.service,task=enrolld,pid=5360,uid=0Result=oom-kill
ExecMainStatus=9
ActiveState=failed
Nov 28 00:37:27 ecs-119a enrolld[5360]: 2026/11/28 00:37:27 enrolld v1 监听 127.0.0.1:8081；GOMAXPROCS=2；cgroup /sys/fs/cgroup/system.slice/lab3-a.service；预热 0s；读：work=200000、pool=32、db-ms=2；写：sync=each
Nov 28 00:38:05 ecs-119a systemd[1]: lab3-a.service: A process of this unit has been killed by the OOM killer.
Nov 28 00:38:05 ecs-119a systemd[1]: lab3-a.service: Main process exited, code=killed, status=9/KILL
Nov 28 00:38:05 ecs-119a systemd[1]: lab3-a.service: Failed with result 'oom-kill'.
Nov 28 00:38:05 ecs-119a systemd[1]: lab3-a.service: Consumed 438ms CPU time, 200M memory peak.
[ 5053.347334] enrolld invoked oom-killer: gfp_mask=0xcc0(GFP_KERNEL), order=0, oom_score_adj=0
[ 5053.374308] oom-kill:constraint=CONSTRAINT_MEMCG,nodemask=(null),cpuset=/,mems_allowed=0,oom_memcg=/system.slice/lab3-a.service,task_memcg=/system.slice/lab3-a.service,task=enrolld,pid=5360,uid=0
```

两种改法：按最坏情况定的 limit 是 264（算式：$15 \times 8 \times 2 \times 1.1$）；限制并发时 `-report-max` 取 12（依据：$200 / 8 / 2$）。

## 3. 任务 B：伸缩控制环

### 3.1 B0 单个实例的能力

| step | target_rps | ok_rps | error_rate | p99_ms  |
| ---- | ---------- | ------ | ---------- | ------- |
| 1    | 20         | 18.6   | 0.0000     | 7.18    |
| 2    | 40         | 41.5   | 0.0000     | 7.36    |
| 3    | 60         | 63.3   | 0.0000     | 8.60    |
| 4    | 80         | 76.3   | 0.0000     | 10.96   |
| 5    | 100        | 99.8   | 0.0000     | 51.15   |
| 6    | 120        | 119.9  | 0.0000     | 292.82  |
| 7    | 140        | 118.3  | 0.1449     | 1468.87 |
| 8    | 160        | 106.8  | 0.3372     | 1802.67 |
| 9    | 180        | 105.0  | 0.4325     | 1941.28 |
| 10   | 200        | 90.8   | 0.5548     | 1927.91 |
| all  | -          | 84.1   | 0.2415     | 1824.66 |

单个实例（CPU 配额 25%）的上限约 120 请求/秒，按 0.7 的容量线可承担 84 请求/秒；依据：140 RPS 时开始出现 error。

本组的到达曲线：平时 34、峰值 340 请求/秒（`scripts/plan.sh` 的输出：`34@120s,34~340@30s,340@300s,340~34@60s,34@120s`）。

预测（B1～B3 之前写）：峰值需要几个实例？反应式从爬升开始到新实例就绪大约要多久，缺口大约多长？定时预热最晚何时开始？

需要 4 个实例；大约要 2 min，缺口大约 100 s；最晚 25 s 时开始预热。

### 3.2 三种方案的对照

| 方案                | `runs/` 目录 | 参数                                                                     | 缺口（秒） | 错误数 | 峰值阶段的 p99（ms） | 实例·分钟 |
| ------------------- | ------------ | ------------------------------------------------------------------------ | ---------- | ------ | -------------------- | --------- |
| B1 常驻             | `b1-fixed`   | `-mode fixed -replicas 4`                                                | 0          | 0      | 31.35                | 42.0      |
| B2 反应式（信号一） | `b2-cpu`     | `-mode reactive -min 2 -max 4 -signal "$CPU"`                            | 108        | 21451  | 1694.94              | 36.9      |
| B2 反应式（信号二） | `b2-qps`     | `-mode reactive -min 2 -max 4 -target 84 -signal "$QPS"`                 | 101        | 18686  | 1676.68              | 37.0      |
| B3 定时加反应式     | `b3-sched`   | `-mode reactive -min 2 -max 4 -schedule "+25s=4,+485s=2" -signal "$CPU"` | 0          | 0      | 31.61                | 40.7      |

### 3.3 控制环各段的实测

以 B2（信号一）为例，从 `summary.md` 的“伸缩决策”和“实例”两张表读出：

| 段                                              | 起止          | 实测（秒） | L-11 第 10 页的设定       |
| ----------------------------------------------- | ------------- | ---------- | ------------------------- |
| 指标延迟与等待决策（爬升开始 → 第一次扩容决策） | 120 - 145.6   | 25.6       | 指标约 20 s + 决策 ≤ 15 s |
| 拉镜像（创建 → 启动）                           | 145.6 - 166.7 | 21.1       | 约 20 s                   |
| 启动、预热与健康检查（启动 → 就绪）             | 166.7 - 229.6 | 62.9       | 约 60 s                   |
| 合计（爬升开始 → 新实例就绪）                   | 120 - 229.6   | 109.6      | 约 2 min                  |

B2 缺口中的错误：客户端超时 10746 个，lbd 返回的状态码 502:2480 503:8225（`steps.csv` 的 `timeout`、`codes`）；这段时间 `lbd-events.csv` 中有 23 次 `down`。

## 4. 任务 C：故障注入

| 注入                        | `runs/` 目录   | lbd 的参数                                           | 判定用时（秒） | 恢复用时（秒） | 注入到判定之间的错误 | 全程错误 | 其他                                                               |
| --------------------------- | -------------- | ---------------------------------------------------- | -------------- | -------------- | -------------------- | -------- | ------------------------------------------------------------------ |
| C1 停止（kill）             | `c1-stop`      | -                                                    | 0.4            | 83.4           | 22                   | 177      | 判定是 `removed` 还是 `down`：`removed`；补建的实例何时就绪：144.8 |
| C1 卡住（pause 一台 20 秒） | 同上           | 同上                                                 | 2.8            | 21.2           | 155                  | 同上     | 判定是 `removed` 还是 `down`：`down`                               |
| C2 暂停 2 秒（灵敏）        | `c2-sensitive` | `-check-interval 500ms -check-timeout 200ms -fall 1` | 0.3            | 2.6            | 184                  | 431      | -                                                                  |
| C2 暂停 2 秒（宽松）        | `c2-default`   | -                                                    | 2.5            | 5.0            | 86                   | 134      | -                                                                  |
| C3 变慢（不摘除）           | `c3-slow`      | -                                                    | -              | -              | 0                    | 0        | 全站 p99：15.51 ms                                                 |
| C3 变慢（离群摘除）         | `c3-outlier`   | `-outlier`                                           | 45.5           | 76.5           | 0                    | 0        | 全站 p99：14.67 ms                                                 |

预测（C1 之前写）：按 lbd 的参数，一个实例停止或卡住以后多久被判定？其间大约有多少请求出错？

最长 3.5 s 后被判定；大约有 588 个请求出错。

C1 中停止与卡住的判定用时各是多少，分别是谁发现的？与“间隔 × 失败阈值”相比如何？

分别是 0.4 s 和 2.8 s，由 `scaler` 和 `lbd` 发现；`scaler` 的判定用时很短，`lbd` 的判定用时符合这样计算的结果。

C3 中把配额调到了多少，依据的用量 U 是多少：U = 0.12，配额调到 14%。

C3 中健康检查为什么全部通过？用 `runs/<名字>/lbd-metrics-end.txt` 或 Prometheus 中按实例的数据，找出是哪一台变慢，并说明依据：

实例只是变慢，仍然会响应，因此能通过健康检查；`lbd-metrics-end.txt` 中有：

```txt
lb_request_duration_seconds_sum{backend="127.0.0.1:8101"} 73.37893781900014
lb_request_duration_seconds_sum{backend="127.0.0.1:8102"} 80.91345407599987
lb_request_duration_seconds_sum{backend="127.0.0.1:8103"} 73.56072332699972
```

可以判断是监听 8102 端口的实例变慢。

## 5. 任务 D：发布与自愈

### 5.1 D1 滚动发布

预测：按 L-05 第 24 页的公式，3 个实例逐个替换要多久？直接替换时大约多少请求出错？<填写>

| 做法                   | `runs/` 目录 | 发布总时长（秒） | 错误数 | 出错的时段 | 说明   |
| ---------------------- | ------------ | ---------------- | ------ | ---------- | ------ |
| 直接替换（naive）      | <填写>       | <填写>           | <填写> | <填写>     | <填写> |
| 排空加就绪（graceful） | <填写>       | <填写>           | <填写> | <填写>     | <填写> |

### 5.2 D2 自愈

| 项                                                                                   | 数值与出处 |
| ------------------------------------------------------------------------------------ | ---------- |
| 参数（`-restart`、`-args`、`-memory`）                                               | <填写>     |
| 每个实例的泄漏速度、预计多久 OOM 一次                                                | <填写>     |
| 实测的重启次数（`systemctl show -p NRestarts lab3-inst-…`、`summary.md` 的“实例”表） | <填写>     |
| 各实例重启的时刻（`instances.csv` 的 restarted 行）与缺口的时刻                      | <填写>     |
| 全程的成功率、错误数                                                                 | <填写>     |

本组写的告警查询，以及它在这次实验中的值：

```text
<填写>
```

## 6. 分析问题

每题先列出所用数据（引用上面的表或 `runs/` 中的文件），再写结论，并说明结论的成立条件。每题 300～600 字。

**问题 1：配额。** A1 实测的每线程每周期被停时间与 L-09 第 12 页的算术相差多少，差异来自何处？A2 中平均用量低于配额时，p99 为什么变大？两种改法各改变了什么，各有什么代价？A3 中 RSS 的推算与实测是否一致？Go 的垃圾回收对“基线 + 在途数 × 每请求内存”这个估计有什么影响？`MemoryMax` 为什么要和 `MemorySwapMax=0` 一起设？按最坏情况定 limit 与限制并发，各适合什么条件？

<填写>

**问题 2：控制环。** 各段延迟的实测值是多少，哪一段最长，能压缩多少？三种方案的缺口与实例·分钟各是多少？两种信号的差别在哪里，为什么？B2 的缺口中除了超时，还有 lbd 返回的 503：过载为什么会让健康检查也失败，这使缺口变得更严重还是更轻？你们会为“开放日”选哪个方案，结论在什么条件下成立？（可选：思考题 3 第四幕中你们的判断，与这里测到的现象是否一致？）

<填写>

**问题 3：健康检查。** 停止、卡住、暂停、变慢四次注入中，各是谁、用多久发现的，健康检查看到了什么？检出快与误判少之间怎样取舍？离群摘除解决了什么问题，又带来什么风险？为什么要限制同时摘除的比例？

<填写>

**问题 4：发布与自愈。** 直接替换时，失败的请求来自哪几步？排空加就绪消除了哪几类失败，代价是什么？D2 中三个实例的重启时刻有什么关系，为什么？这对“有冗余，一台重启不影响服务”的假设意味着什么？自愈解决了什么、掩盖了什么？应当在哪一层、用什么指标告警？

<填写>

## 7. 选做记录

| 选做                 | 完成情况与证据                        |
| -------------------- | ------------------------------------- |
| O1 GOMEMLIMIT        | <未做 / 预测、`runs/` 目录、结论>     |
| O2 两层伸缩          | <未做 / 参数、`runs/` 目录、结论>     |
| O3 扩错层            | <未做 / 预测、`runs/` 目录、结论>     |
| O4 Kubernetes 的 HPA | <未做 / 环境、配置文件、数据与结论>   |
| O5 换负载均衡器      | <未做 / 配置文件、`runs/` 目录、结论> |
| O6 两台主机          | <未做 / 拓扑、`runs/` 目录、结论>     |
| O7 迁移到小组项目    | <未做 / 仓库链接、做了什么、结论>     |

## 8. 成员分工

每位成员一行，只填写 GitHub 用户名，无需填写姓名；行数应与小组人数一致。

| GitHub 用户名 | 负责的部分 |
| ------------- | ---------- |
| <用户名>      | <填写>     |
