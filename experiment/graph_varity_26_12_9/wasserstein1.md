# 混合训练后的跨 benchmark 工作图 W₁

每种方法使用一份冻结权重。每组 100 张留出工作图，忽略节点角色、汇总和工具。每增删一个节点或一条有向边各计一次，节点可免费重编号。严格最小编辑代价构成地面距离，样本分布用最小总成本的一一匹配求 W₁。

每对 benchmark 合并后打乱标签 999 次，保持组大小各 100。区间是零分布的 2.5%–97.5% 分位数。p 为右尾置换检验，Holm 列校正全部 18 次比较。

| 方法 | Benchmark A | Benchmark B | W₁ | 随机均值 | 随机 95% 区间 | p | Holm p |
|---|---|---|---:|---:|---:|---:|---:|
| G-Designer | humaneval | hotpotqa | 19.16 | 19.207 | 19.08–19.32 | 0.788 | 1.000 |
| G-Designer | humaneval | math500 | 19.23 | 19.236 | 19.09–19.37 | 0.592 | 1.000 |
| G-Designer | humaneval | alfworld | 19.31 | 19.342 | 19.21–19.47 | 0.729 | 1.000 |
| G-Designer | hotpotqa | math500 | 19.19 | 19.213 | 19.09–19.35 | 0.682 | 1.000 |
| G-Designer | hotpotqa | alfworld | 19.41 | 19.336 | 19.21–19.47 | 0.171 | 1.000 |
| G-Designer | math500 | alfworld | 19.38 | 19.326 | 19.18–19.46 | 0.258 | 1.000 |
| GTD | humaneval | hotpotqa | 11.25 | 11.265 | 11.17–11.37 | 0.668 | 1.000 |
| GTD | humaneval | math500 | 11.35 | 11.342 | 11.23–11.45 | 0.507 | 1.000 |
| GTD | humaneval | alfworld | 11.24 | 11.180 | 11.06–11.30 | 0.190 | 1.000 |
| GTD | hotpotqa | math500 | 11.28 | 11.281 | 11.16–11.40 | 0.564 | 1.000 |
| GTD | hotpotqa | alfworld | 11.05 | 11.081 | 10.97–11.21 | 0.745 | 1.000 |
| GTD | math500 | alfworld | 11.17 | 11.231 | 11.13–11.35 | 0.892 | 1.000 |
| ARG-Designer | humaneval | hotpotqa | 0.96 | 0.650 | 0.48–0.90 | 0.011 | 0.198 |
| ARG-Designer | humaneval | math500 | 0.77 | 0.649 | 0.47–0.93 | 0.154 | 1.000 |
| ARG-Designer | humaneval | alfworld | 0.77 | 0.654 | 0.45–0.95 | 0.169 | 1.000 |
| ARG-Designer | hotpotqa | math500 | 0.47 | 0.636 | 0.47–0.85 | 0.979 | 1.000 |
| ARG-Designer | hotpotqa | alfworld | 0.77 | 0.638 | 0.47–0.89 | 0.133 | 1.000 |
| ARG-Designer | math500 | alfworld | 0.72 | 0.641 | 0.46–0.90 | 0.238 | 1.000 |
