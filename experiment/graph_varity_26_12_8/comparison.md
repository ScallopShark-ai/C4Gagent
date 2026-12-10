# 逐题拓扑对比

四套 benchmark 各固定 100 道留出题，三种方法使用相同题目。每个模型分别在对应 benchmark 上训练。空间图只统计工作角色和它们之间的有向边，G-Designer 取最后一轮。执行图按 R/E 保留原方法最终输出依赖，形状按有向图同构判断。

| 方法 | Benchmark | 空间形状数 | 执行图形状数 | R/E 种数 | 平均工作节点 | 平均空间边 | 平均深度 | 平均最大层宽 | 有分叉 / 有汇合的题数 | 最常见空间形状 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---|
| gdesigner | humaneval | 77 | 100 | 100 | 5.00 | 6.22 | 4.15 | 1.71 | 97 / 97 | S5 (4/100) |
| gdesigner | hotpotqa | 80 | 80 | 99 | 5.00 | 5.24 | 3.81 | 1.99 | 92 / 85 | S100 (3/100) |
| gdesigner | math500 | 26 | 53 | 68 | 4.00 | 4.25 | 3.52 | 1.44 | 90 / 88 | S190 (12/100) |
| gdesigner | alfworld | 78 | 78 | 100 | 5.00 | 5.85 | 4.07 | 1.74 | 90 / 96 | S13 (3/100) |
| gtd | humaneval | 25 | 59 | 83 | 4.00 | 3.18 | 3.00 | 1.83 | 66 / 60 | S161 (7/100) |
| gtd | hotpotqa | 5 | 5 | 10 | 3.00 | 1.20 | 2.01 | 1.99 | 13 / 6 | S168 (52/100) |
| gtd | math500 | 25 | 25 | 77 | 4.00 | 2.38 | 2.52 | 2.29 | 34 / 46 | S151 (18/100) |
| gtd | alfworld | 6 | 6 | 11 | 3.00 | 1.59 | 2.31 | 1.69 | 25 / 6 | S169 (34/100) |
| arg_designer | humaneval | 4 | 4 | 38 | 2.31 | 1.31 | 2.18 | 1.13 | 13 / 0 | S173 (70/100) |
| arg_designer | hotpotqa | 28 | 28 | 94 | 5.37 | 4.37 | 3.65 | 2.11 | 93 / 0 | S174 (20/100) |
| arg_designer | math500 | 3 | 10 | 23 | 2.36 | 1.36 | 2.13 | 1.23 | 23 / 0 | S173 (64/100) |
| arg_designer | alfworld | 28 | 28 | 99 | 4.80 | 3.80 | 3.55 | 1.97 | 80 / 0 | S145 (13/100) |

深度按最长依赖路径的工作节点数计算。层宽为同一依赖层上的工作节点数。出度至少为 2 表示分叉，入度至少为 2 表示汇合。

## 跨 benchmark 的形状重合

形状频率重合为两组各形状频率较小值之和。跨组同形概率为从两组各抽一道题得到相同工作节点形状的概率。

| 方法 | 两个 benchmark | 共有工作节点形状 | 频率重合 | 跨组同形概率 | 共有完整图形状 | 共有 R/E 字符串 |
|---|---|---:|---:|---:|---:|---:|
| gdesigner | humaneval / hotpotqa | 15 | 17.0% | 0.3% | 0 | 0 |
| gdesigner | humaneval / math500 | 0 | 0.0% | 0.0% | 0 | 0 |
| gdesigner | humaneval / alfworld | 25 | 27.0% | 0.4% | 0 | 0 |
| gdesigner | hotpotqa / math500 | 0 | 0.0% | 0.0% | 0 | 0 |
| gdesigner | hotpotqa / alfworld | 27 | 30.0% | 0.5% | 0 | 0 |
| gdesigner | math500 / alfworld | 0 | 0.0% | 0.0% | 0 | 0 |
| gtd | humaneval / hotpotqa | 0 | 0.0% | 0.0% | 0 | 0 |
| gtd | humaneval / math500 | 22 | 60.0% | 4.1% | 0 | 0 |
| gtd | humaneval / alfworld | 0 | 0.0% | 0.0% | 0 | 0 |
| gtd | hotpotqa / math500 | 0 | 0.0% | 0.0% | 0 | 0 |
| gtd | hotpotqa / alfworld | 5 | 69.0% | 25.6% | 0 | 0 |
| gtd | math500 / alfworld | 0 | 0.0% | 0.0% | 0 | 0 |
| arg_designer | humaneval / hotpotqa | 4 | 8.0% | 1.7% | 4 | 0 |
| arg_designer | humaneval / math500 | 3 | 89.0% | 49.8% | 3 | 0 |
| arg_designer | humaneval / alfworld | 4 | 17.0% | 4.8% | 0 | 0 |
| arg_designer | hotpotqa / math500 | 3 | 7.0% | 1.6% | 3 | 0 |
| arg_designer | hotpotqa / alfworld | 26 | 59.0% | 4.3% | 0 | 0 |
| arg_designer | math500 / alfworld | 3 | 16.0% | 4.5% | 0 | 0 |

### 固定工作节点数后的比较

只列双方均出现的节点数。样本特别少的组合应结合题数阅读。

| 方法 | 两个 benchmark | 工作节点 | 两组题数 | 共有形状 | 条件频率重合 |
|---|---|---:|---:|---:|---:|
| gdesigner | humaneval / hotpotqa | 5 | 100 / 100 | 15 | 17.0% |
| gdesigner | humaneval / alfworld | 5 | 100 / 100 | 25 | 27.0% |
| gdesigner | hotpotqa / alfworld | 5 | 100 / 100 | 27 | 30.0% |
| gtd | humaneval / math500 | 4 | 100 / 100 | 22 | 60.0% |
| gtd | hotpotqa / alfworld | 3 | 100 / 100 | 5 | 69.0% |
| arg_designer | humaneval / hotpotqa | 2 | 70 / 1 | 1 | 100.0% |
| arg_designer | humaneval / hotpotqa | 3 | 29 / 6 | 2 | 92.0% |
| arg_designer | humaneval / hotpotqa | 4 | 1 / 10 | 1 | 70.0% |
| arg_designer | humaneval / math500 | 2 | 70 / 64 | 1 | 100.0% |
| arg_designer | humaneval / math500 | 3 | 29 / 36 | 2 | 77.5% |
| arg_designer | humaneval / alfworld | 2 | 70 / 4 | 1 | 100.0% |
| arg_designer | humaneval / alfworld | 3 | 29 / 12 | 2 | 92.0% |
| arg_designer | humaneval / alfworld | 4 | 1 / 19 | 1 | 68.4% |
| arg_designer | hotpotqa / math500 | 2 | 1 / 64 | 1 | 100.0% |
| arg_designer | hotpotqa / math500 | 3 | 6 / 36 | 2 | 69.4% |
| arg_designer | hotpotqa / alfworld | 2 | 1 / 4 | 1 | 100.0% |
| arg_designer | hotpotqa / alfworld | 3 | 6 / 12 | 2 | 100.0% |
| arg_designer | hotpotqa / alfworld | 4 | 10 / 19 | 4 | 88.9% |
| arg_designer | hotpotqa / alfworld | 5 | 21 / 30 | 6 | 61.4% |
| arg_designer | hotpotqa / alfworld | 6 | 62 / 35 | 13 | 62.2% |
| arg_designer | math500 / alfworld | 2 | 64 / 4 | 1 | 100.0% |
| arg_designer | math500 / alfworld | 3 | 36 / 12 | 2 | 69.4% |

### 每组最常见的工作节点通信图

点击形状编号可打开实例图。入口和出口分别指没有上游角色和没有下游角色的工作节点。若多个形状并列，展示最先出现的一种。

| 方法 | Benchmark | 形状及频数 | 节点 | 有向边 | 入口 | 出口 |
|---|---|---|---:|---:|---:|---:|
| gdesigner | humaneval | [S5](humaneval/gdesigner/most_common_shape.svg)（4/100） | 5 | 5 | 1 | 1 |
| gdesigner | hotpotqa | [S100](hotpotqa/gdesigner/most_common_shape.svg)（3/100） | 5 | 5 | 1 | 1 |
| gdesigner | math500 | [S190](math500/gdesigner/most_common_shape.svg)（12/100） | 4 | 6 | 1 | 1 |
| gdesigner | alfworld | [S13](alfworld/gdesigner/most_common_shape.svg)（3/100） | 5 | 6 | 1 | 1 |
| gtd | humaneval | [S161](humaneval/gtd/most_common_shape.svg)（7/100） | 4 | 3 | 1 | 1 |
| gtd | hotpotqa | [S168](hotpotqa/gtd/most_common_shape.svg)（52/100） | 3 | 1 | 2 | 2 |
| gtd | math500 | [S151](math500/gtd/most_common_shape.svg)（18/100） | 4 | 1 | 3 | 3 |
| gtd | alfworld | [S169](alfworld/gtd/most_common_shape.svg)（34/100） | 3 | 2 | 1 | 1 |
| arg_designer | humaneval | [S173](humaneval/arg_designer/most_common_shape.svg)（70/100） | 2 | 1 | 1 | 1 |
| arg_designer | hotpotqa | [S174](hotpotqa/arg_designer/most_common_shape.svg)（20/100） | 6 | 5 | 1 | 2 |
| arg_designer | math500 | [S173](math500/arg_designer/most_common_shape.svg)（64/100） | 2 | 1 | 1 | 1 |
| arg_designer | alfworld | [S145](alfworld/arg_designer/most_common_shape.svg)（13/100） | 4 | 3 | 1 | 2 |

### G-Designer 的边概率随题目变化多少

使用每题保存的 logits，按作者采样代码计算 sigmoid。在同一 benchmark 内，对每条候选角色边的入选概率计算 100 道题之间的标准差，再对该组所有非自环候选边取平均。若加入该边不会成环，采样器使用这一概率。

- humaneval 的平均标准差为 0.59 个百分点，最大为 1.56 个百分点。
- hotpotqa 的平均标准差为 0.28 个百分点，最大为 0.44 个百分点。
- math500 的平均标准差为 0.01 个百分点，最大为 0.02 个百分点。
- alfworld 的平均标准差为 0.41 个百分点，最大为 0.96 个百分点。

同一方法的训练集、原生角色配置和采样噪声都可能影响这些分布。G-Designer 的 HumanEval 与问答设置使用不同交互轮数。单次逐题采样不能单独识别题目类别的因果效应。

每个 benchmark 的 encoding_by_question.csv 按相同题号并排列出三种方法的 R/E 和图形文件。heldout_index 对应 benchmark/graph_varity_data 下同名 JSON 的 heldout 数组下标，从 0 开始。每个方法目录中的 roles.json 记录角色和工具编号，topologies.jsonl 记录题目 ID、R/E、原生图和采样信息。各组使用对应的角色编号表，即使 R/E 字符相同，角色含义也可能不同。GTD 的代码图含固定 Python 步骤，另两种方法按上游文本决定是否触发内部测试。

[HumanEval 逐题编码](humaneval/encoding_by_question.csv) · [HotpotQA 逐题编码](hotpotqa/encoding_by_question.csv) · [MATH-500 逐题编码](math500/encoding_by_question.csv) · [ALFWorld 逐题编码](alfworld/encoding_by_question.csv) · [各形状频数与实例](shape_frequencies.csv) · [节点编号与复现口径](protocol.md)

### ALFWorld 相同可见输入

官方关卡 ID 区分每一道题。将目标和初始观察全文完全相同的题目配对，可检查同一输入在本次采样中产生不同图的频率。不同关卡可能有不同的隐藏环境状态，出图阶段看不到这些状态。

| 方法 | 关卡 | 不同可见输入 | 同输入题对 | 工作图不同的题对 | R/E 不同的题对 |
|---|---:|---:|---:|---:|---:|
| gdesigner | 100 | 72 | 32 | 32 | 32 |
| gtd | 100 | 72 | 32 | 22 | 25 |
| arg_designer | 100 | 72 | 32 | 31 | 32 |

### ALFWorld 训练时的图评分

每个候选图在训练关卡中依据环境胜利信号获得 0 或 1 分。下表给出用于学习拓扑的奖励分布，分母是候选图与训练关卡的组合数。留出题只生成拓扑。

| 方法 | 获胜的训练局 / 已评分训练局 | 训练环境动作 | 已离线重放核对的训练局 | 留出环境动作 |
|---|---:|---:|---:|---:|
| gdesigner | 40 / 40 | 498 | 40 | 0 |
| gtd | 300 / 300 | 4059 | 300 | 0 |
| arg_designer | 424 / 424 | 5608 | 424 | 0 |

三个方法合计 764 局均获胜。在这批训练关卡上，二值成功奖励对全部候选取同一个值。边数成本、候选图构造、剪枝和随机采样等机制仍可能使输出不同。

### 跨任务的两个对照

- GTD 在代码与数学组都固定使用 4 个工作节点，两组有 22 种共同形状，频率重合 60%。问答与交互组都固定使用 3 个工作节点，有 5 种共同形状，频率重合 69%。
- ARG-Designer 的数学组有 3 种工作节点形状，其中 3 种也出现在代码组，两组频率重合 89%。各组的工作角色与工具含义可从节点编号表核对。
