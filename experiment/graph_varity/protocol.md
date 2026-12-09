# 实验口径与节点表

HumanEval、HotpotQA、MATH-500、ALFWorld 各固定 100 道留出题。三种方法共享同一套题号。训练可以执行候选工作流获得奖励，留出阶段只向生成器提供题目文本。模型请求 ID 统一为 claude-opus-4-8-v4-flash。

## 工作角色与工具

| 方法 | Benchmark | 工作角色 | 汇总或输出 | 工具 |
|---|---|---|---|---|
| G-Designer | HumanEval | a Project Manager，b Algorithm Designer，c Programming Expert，d Test Analyst，e Bug Fixer | f FinalWriteCode | g Prompt-example Python test (conditional) |
| G-Designer | HotpotQA | a Knowlegable Expert，b Critic，c Mathematician，d Psychologist，e Historian | f FinalRefer | 无 |
| G-Designer | MATH-500 | a Math Solver，b Mathematical Analyst，c Programming Expert，d Inspector | e FinalRefer | f Python execution |
| G-Designer | ALFWorld | a Knowlegable Expert，b Critic，c Mathematician，d Psychologist，e Historian | f FinalRefer | g TextWorld step |
| GTD | HumanEval | a Algorithm Designer，b Bug Fixer，c Programming Expert，d Test Analyst | nyi FinalDirect | e Python execution |
| GTD | HotpotQA | a Knowlegable Expert，b Critic，c Mathematician | d FinalRefer | 无 |
| GTD | MATH-500 | a MathSolver，b ProblemDecomposer，c CalculationChecker，d ProgrammingExpert | e FinalRefer | 无 |
| GTD | ALFWorld | a Knowlegable Expert，b Critic，c Mathematician | d FinalRefer | e TextWorld step |
| ARG-Designer | HumanEval | a Project Manager，b Algorithm Designer，c Programming Expert，d Test Analyst，e Bug Fixer | f FinalWriteCode | g Prompt-example Python test (conditional) |
| ARG-Designer | HotpotQA | a Knowlegable Expert，b Critic，c Mathematician，d Psychologist，e Historian，f Doctor | g FinalRefer | 无 |
| ARG-Designer | MATH-500 | a Math Solver，b Mathematical Analyst，c Programming Expert，d Inspector | e FinalRefer | f Python execution |
| ARG-Designer | ALFWorld | a Knowlegable Expert，b Critic，c Mathematician，d Psychologist，e Historian，f Doctor | g FinalRefer | h TextWorld step |

节点表保留作者对 Knowlegable Expert 的拼写。HotpotQA 使用题目自带的 distractor 段落。三个角色池均没有启用独立的检索角色。

## 题目与训练

- HumanEval 使用 OpenAI 发布的 164 道题。前 50 道预留给训练，从编号 50–163 的题中以固定种子 20261208 抽 100 道作为留出集。实际训练使用各方法自己的题数。[官方题集](https://github.com/openai/human-eval/tree/b9453e8f1865df0a0057a1383767caa400acfbcf)
- HotpotQA 使用官方 distractor 的 train 和 validation 两个 split，分别按等宽区间抽取 50 和 100 题。原始行、区间起点、题号和文件校验和保存在 benchmark/graph_varity_data 及 benchmark/hotpotqa-data。评分使用 HotpotQA 官方答案 exact match。[公开数据](https://huggingface.co/datasets/hotpotqa/hotpot_qa) · [官方评分](https://github.com/hotpotqa/hotpot/blob/3635853403a8735609ee997664e1528f4480762a/hotpot_evaluate_v1.py)
- G-Designer 使用发布版按题拼接角色和 MiniLM 问题向量，由 GCN 和 MLP 生成边分数。沿用 FullConnected 候选边、逐边采样及环检测，训练只更新 GCN。每组 40 题，4 题一批，10 次更新。HumanEval 展开 2 轮，HotpotQA 沿用公开问答设置的 1 轮。论文描述的变分图模型与这个公开实现存在差异。发布版的 min-max 分母等于零时使用零 logit，避免 NaN。[训练代码](https://github.com/yanweiyue/GDesigner/tree/a6efcfa3b40bb4d9cbf46f883a95d62020bd8251)
- GTD 先执行完全图、链、星及三张随机图，再训练效用/边数代理和图扩散模型。HumanEval 依发布脚本使用 10 道训练题，50 个反向步，每步 5 个候选。HotpotQA 移植问答入口，使用 50 题及该入口实际传入框架的默认值，1000 个反向步，每步 10 个候选。两组均训练 10 个代理 epoch 和 10 个扩散 epoch。源码对这两个任务入口采用 utility ≥ 0 的保留条件。文件同时记录原始邻接矩阵和根据该版本 mask 枚举顺序及环检测得到的实际边。工作节点用稳定编号按已选边调度，指定角色直接绑定其原生提示，以消除上游后备构造器中节点 ID 与角色绑定的歧义。[作者代码](https://github.com/ericjiang18/diffusion_agent/tree/22738c3739fd14189193fc8f9e412b2bfe627137)
- ARG-Designer 在 40 道训练题中按 16/24 划分冷启动和效率阶段。HumanEval 复用作者提交的题号划分。HumanEval 和问答设置的两个阶段分别训练 100 个 epoch，保留正确候选，用剪枝和 30% 冷启动样本回放训练第二阶段。模型、训练循环及逐节点逐边采样来自作者仓库。[作者代码](https://github.com/Shiy-Li/ARG-Designer/tree/c4de09317ab31f7f5438a93d954e089ecf302dd6)

三个仓库都没有发布 HotpotQA 实验。这里将各自原生问答角色接到 HotpotQA 的问题、段落和短答案评分上。MiniLM 使用 sentence-transformers/all-MiniLM-L6-v2，固定 revision 1110a243fdf4706b3f48f1d95db1a4f5529b4d41。代码训练在隔离的 CPython/WASI 运行时执行 HumanEval 测试。请求适配本地网关，初始输出上限为 2048 token。若网关报告长度截断且只返回思考块，重试时提高上限至 4096、8192、16384。达到上限或收到正常终止后的空文本按空输出计入工作流。

本机图模型与 MiniLM 在 Intel Core i7-8700 CPU 上运行。本次环境使用 PyTorch 2.9.1、PyG 2.7.0 和 sentence-transformers 5.7.0。各组 audit.json 汇总已保存的训练节点回复及其网关用量。早期截断重试没有完整用量记录，因此这些数字只覆盖已入账的回复。

## 如何读每道题的图

- 每条记录包含题号、原生角色与边、工作节点编号、R/E 串和生成器元数据。0oi 表示题目，nyi 表示输出。每段写成 目标R前驱列表E。层号为最长前驱路径深度，同层同角色以小写罗马数字编号，对等价编号取字典序最小串。
- 每个直接读取题目的 LLM 节点有来自 0oi 的边。GTD 的 HumanEval 中，Python 执行接收 c 的文本，其结果随 c 的原文传向后继。FinalDirect 接收各角色结果，返回最后一个分配角色的输出，其编号为 nyi。其他原生汇总器有独立 LLM 角色编号。
- G-Designer 和 ARG-Designer 的 Python 内部测试取决于上游是否给出带标记的代码块。CodeWriting 收到通过题面示例的代码时，可以直接转发，跳过该节点的 LLM 请求。tool_sites 标出潜在测试位置，留出题保存计划拓扑。G-Designer 展开多轮后，与最终答案无依赖的工作节点保留在原生图，用 pruned_from_R_E 标出。
- 跨类别统计同时比较最终一轮的工作角色通信图、输出依赖 DAG 与带角色 R/E。原生配置、训练分布和随机采样都可能产生差别。

## MATH-500 与 ALFWorld 的适配

MATH-500 从 OpenAI PRM800K 的 500 道测试题中以固定种子抽 100 题。训练池只取原始 MATH train/ 下的题，并核对与 500 道题的文本不重合。训练奖励使用 OpenAI 的数学答案等价判分器，先抽取最终答案，对符号解析限制可接受数学记号。GTD 按作者 run_math.sh 用 10 题、4 个角色和 6 个候选图，代理与扩散各 10 轮，按该入口的框架默认值用 1000 步、每步 10 个候选。GTD 的四个节点特征均用 MathSolver 类描述，输出时绑定各自原生角色。G-Designer 沿用 GSM8K 的 4 个角色、1 轮通信和 40 道训练题。ARG-Designer 按 README 数学入口使用 40 题、16/24 划分、批量 4、冷启动 100 轮和效率阶段 200 轮。[数据与评分](https://github.com/openai/prm800k/tree/7ecc794703b2877f63226f2477a49b34f9b25163/prm800k)

ALFWorld 采用作者 0.4.2 游戏包。按官方任务类型与 solvable 标志筛选，从 train 固定抽 50 个训练关卡，从 valid_unseen 独立抽 100 个留出关卡。三个项目均无原生 ALFWorld 入口，沿用各自已有问答角色与训练流程，G-Designer、ARG-Designer 各用 40 个训练关卡，GTD 用 50 个。训练中每个候选图从头玩独立的一局，角色可见目标、初始房间描述、已执行动作的反馈与当前允许的命令。FinalRefer 每次可给出 1 至 8 条基本动作，由 TextWorld 逐条执行。下一动作暂不可执行时重新用同一候选图决策。胜利得 1 分，最多执行 50 个动作。环境的真值、专家轨迹与未来观测均不进入角色提示。留出时的图表示第一轮决策及环境动作工具，后续决策次数未知。读取初始观察仅调用 reset，留出环境 step 次数为 0。[作者关卡](https://github.com/alfworld/alfworld/releases/tag/0.4.2) · [TextWorld 引擎](https://github.com/microsoft/TextWorld/tree/2e28905245d3ece9a891b5a23b893ed1634b5b33)

Windows 下使用作者的 PDDL 翻译器和 Fast Downward 20.6.4 C++ 源码编译动态库，替换 Unix 动态库载入与释放接口，沿用 TextWorld 的命令、状态转移、反馈和胜利判定。六种任务类型各抽取一关训练题，重新 reset 得到的观察与冻结题面逐字一致，无效动作均得 0，官方示范均在原生引擎取得终局奖励 1。早期 ALFWorld 请求从 2048 token 起，随后针对大量思考块截断改为从 8192 起，最终上限同为 16384。各节点的起始上限记录在 request_limits。角色表列出了各方法的环境动作工具编号。训练轨迹和动作数保存在各自 training_calls.sqlite 的 episodes 表。
TextWorld 使用进程共享的语法解析器。训练时对同一进程的 reset 和 step 逐次加锁，LLM 请求仍可并行。核验脚本重新打开每个已评分的训练关卡，按原轨迹重放全部动作，核对逐步反馈及终局奖励。各组 verified.json 记录通过重放的局数。
ARG-Designer 的 ALFWorld 效率阶段共享至多 24 个并行训练环境。模型先生成逐题剪枝候选，随后评估预设配置，按配置与题目的原始顺序组装训练集。每份候选清单的图、题号和胜利奖励均与独立训练轨迹核对。

## 实际训练用量

按训练节点的已保存回复统计，早期截断重试的实际花费可能更高。

| 方法 | Benchmark | 回复数 | 输入 token | 输出 token |
|---|---|---:|---:|---:|
| gdesigner | humaneval | 246 | 95,582 | 83,232 |
| gdesigner | hotpotqa | 240 | 261,738 | 121,649 |
| gdesigner | math500 | 200 | 84,306 | 207,314 |
| gdesigner | alfworld | 1,890 | 1,303,561 | 5,396,919 |
| gtd | humaneval | 240 | 70,904 | 108,687 |
| gtd | hotpotqa | 1,200 | 670,303 | 795,594 |
| gtd | math500 | 300 | 152,760 | 399,754 |
| gtd | alfworld | 9,600 | 6,023,392 | 28,810,296 |
| arg_designer | humaneval | 1,264 | 407,224 | 416,925 |
| arg_designer | hotpotqa | 2,355 | 928,676 | 1,387,812 |
| arg_designer | math500 | 953 | 261,524 | 973,494 |
| arg_designer | alfworld | 18,076 | 10,181,139 | 49,557,719 |
| 合计 | 四套题 | 36,564 | 20,441,109 | 88,259,395 |

### 额外截断重试

下表单列网关报告已用尽输出额度、没有文本且随后提高额度重试的请求。它们的用量需加到上表。最终一次达到 16,384 的请求已计入上表。早期未记录的重试和中断时未返回的调用无法从本地账本补计。

| 方法 | Benchmark | 有记录的额外请求 | 额外输入 token | 额外输出 token |
|---|---|---:|---:|---:|
| gdesigner | humaneval | 6 | 6,117 | 20,480 |
| gdesigner | hotpotqa | 11 | 6,405 | 24,576 |
| gdesigner | math500 | 36 | 17,060 | 104,448 |
| gdesigner | alfworld | 273 | 138,143 | 1,681,408 |
| gtd | humaneval | 未记录 | — | — |
| gtd | hotpotqa | 51 | 17,829 | 110,592 |
| gtd | math500 | 75 | 32,349 | 174,080 |
| gtd | alfworld | 1,367 | 496,825 | 7,602,176 |
| arg_designer | humaneval | 30 | 15,690 | 79,872 |
| arg_designer | hotpotqa | 178 | 63,465 | 413,696 |
| arg_designer | math500 | 153 | 30,060 | 485,376 |
| arg_designer | alfworld | 1,973 | 994,983 | 12,601,344 |
| 已记录重试合计 | 四套题 | 4,153 | 1,818,926 | 23,298,048 |

合并已保存回复及可核查的截断重试，共记录输入 22,260,035 token、输出 111,557,443 token。

## 复跑命令

在 PowerShell 执行下列命令。每组从已完成的训练批次、候选评分或训练权重续跑，finalize.py 逐题验证并生成对照表。训练请求从本机 ANTHROPIC_BASE_URL 与 ANTHROPIC_AUTH_TOKEN 环境变量读取配置。

```powershell
$root = 'E:\zdhs_workbench\LLM-agent'
$py = "$root\baseline\.training-env\Scripts\python.exe"
$runner = "$root\baseline\graph_varity_runner"
foreach ($bench in 'humaneval','hotpotqa','math500','alfworld') {
    foreach ($method in 'gdesigner','gtd','arg_designer') {
        & $py "$runner\run.py" $method $bench
        if ($LASTEXITCODE) { throw "$method $bench failed" }
    }
}
& $py "$runner\finalize.py"
```

baseline/graph_varity_runner/requirements-win-py313.txt 记录实际训练解释器的包版本。新增两套题由 benchmark/graph_varity_eval/prepare_extended.py 冻结，math500_manifest.json 和 alfworld_manifest.json 保存固定题集与原始文件的 SHA-256。ALFWorld 的 Windows 动态库可用实验解释器运行 benchmark/graph_varity_eval/alf_windows.py --build 重新构建，使用已下载的 llvm-mingw 20240619 和 fast-downward-textworld 20.6.4。benchmark/graph_varity_eval/prepare.py 保存前两套题的划分逻辑，scoring.py 调用 benchmark 目录中的官方评分代码与隔离运行时。
