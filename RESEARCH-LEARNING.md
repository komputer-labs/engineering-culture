# 模型研究与后训练 · 学习导读与资料目录

配合 [`RESEARCH.md`](RESEARCH.md) 使用。前两部分是入职第一周的核心导读（约 4–5 小时浏览预算，消化与讨论另留余量，按自身基础跳读即可；首周目标是能参与讨论、遇事知道去哪查，不必一次记牢所有细节）；第三部分按研究方向归类，进入具体项目遇到瓶颈时再按需翻阅。

---

## 一、基础直觉（约 1–2 小时，已熟悉可跳过）

1. **后训练在整套流程里的位置**：Andrej Karpathy — [*Deep Dive into LLMs like ChatGPT*](https://www.youtube.com/watch?v=7xTGNNLPyMI&t=3563s)
   重点先看 **`59:23–1:20:32`**（约 21 分钟，从预训练切入 SFT 与对话构造），时间充裕接着看后半段幻觉与强化学习；视频不便打开时改看 [*InstructGPT* 图 2](https://arxiv.org/pdf/2203.02155#page=3)。看对话样本构造时顺手想一个问题：标注者手里的事后信息，若混进了训练输入，线上实时推理还用得上吗？
2. **模型内部矩阵在算什么**：3Blue1Brown — [*Attention in transformers, step-by-step*](https://www.youtube.com/watch?v=eMlx5fFNoYc)（26 分钟）、[*How might LLMs store facts*](https://www.youtube.com/watch?v=9-Jl0dxWQs8)（22 分钟），配合交互网页 [*Transformer Explainer*](https://poloclub.github.io/transformer-explainer/)（15 分钟）。
   不到 1 小时走清 Embedding、Q/K/V 路由、MLP 存储到词表采样的前向流转，补齐“会调 PyTorch 接口但不懂内部矩阵在干嘛”的直觉。
3. **【按基础选看】手写最小 GPT**：Karpathy — [*Let's build GPT*](https://www.youtube.com/watch?v=kCc8FmEb1nY)（源码：[ng-video-lecture](https://github.com/karpathy/ng-video-lecture)）
   若对因果掩码、输入标签错位或反向传播还不熟，直接对照 `gpt.py` 的 `get_batch`、`Head.forward` 和 `GPTLanguageModel.forward` 过一遍即可。

---

## 二、首周核心精读：五个研究判断（约 2.5–3 小时）

这一部分严格对应 [`RESEARCH.md`](RESEARCH.md) 主线。读外部材料时别只看结论，重点看它怎么转译到我们的后训练场景、在什么条件下会失效。

### 1. 这个需求值不值得训模型？怎么选问题？（约 30 分钟）

读 Google [*机器学习规则*](https://developers.google.com/machine-learning/guides/rules-of-ml?hl=zh-cn#before_machine_learning)（第 1–3 条）与 John Schulman [*An Opinionated Guide to ML Research*](http://joschu.net/blog/opinionated-guide-ml-research.html#idea-driven-vs-goal-driven-research)（*Choosing Problems* 节）。

Google 原文讲工程与推荐，搬到后训练同样成立：动卡前先跑通四组低成本基线——**现有系统、原基座直出、线上真实输入、人工挑好的理想输入**。如果人工挑对输入就能解决、线上真实输入不行，瓶颈在检索或前端链路，不该直接训模型；只有理想输入下基座仍然稳不住，才值得立训练项目。Schulman 则帮你区分“目标驱动”与“点子驱动”，学会从真实卡点倒推问题，而不是拿着新算法四处找场景。

### 2. 怎么搭靠谱评测，分清“真懂”还是“钻空子”？（约 40 分钟）

读 Anthropic [*Demystifying evals for AI agents*](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents#the-structure-of-an-evaluation)（*The structure of an evaluation*、*Types of graders* 与 *Capability vs. regression evals* 三节）与 [*CheckList*](https://aclanthology.org/2020.acl-main.442.pdf#page=2)（图 1 与 §2.2）。

*CheckList* 虽然测的是情感分类器（换地名褒贬不变、加批评分数不升），但核心方法跨任务通用：**测之前先写清“改这个输入，输出该变还是不该变”**。Anthropic 一文则把评判器拆成三类（代码规则、模型评判、人工评审），并强调交互任务里**模型嘴上说“已修改”不算通过，必须用代码或状态检查直接验收可重置环境的最终状态**，且追上限的**能力评测**与守底线的**回归评测**必须分账。

### 3. 怎么从实验表倒推下一批数据该补什么？（约 30 分钟）

读 [*HearInContext*](https://arxiv.org/pdf/2609.18680#page=3)（§3.2 与 [表 3](https://arxiv.org/pdf/2609.18680#page=4)）及[中文评分协议](https://github.com/OPPO-Mente-Lab/HearInContext/blob/e04e8a1cf50b0c1dd57c8d534a50f9934ba9450b/docs/evaluation_zh.md#评测指标)。

这是一个语音同音词转写实验，但它展示的正负样本权衡逻辑适用于所有带上下文或检索提示的后训练。同一基座（Qwen3-ASR-1.7B）、固定 14,400 条样本，八成带有效语义线索，只改余下两成负样本的配比：

| 训练时余下两成的配比 | 有效线索目标词召回 | 无关背景目标词召回 | 无背景基线（No context R） |
| :--- | :---: | :---: | :---: |
| 原模型（未微调） | 71.80% | 43.17% | 45.41% |
| 全部留空背景 | **87.03%** | 38.08% | 45.56% |
| 一半留空 + 一半无关背景 | 83.15% | 43.02% | 45.58% |
| 全部无关背景 | 80.29% | **44.20%** | 45.39% |

一张表能看出三件事：**空背景代替不了无关干扰**（全留空虽让正向涨到 87.03%，却把无关背景拉跌约 5 个百分点，说明缺了显式干扰负样本，模型抗无关干扰能力明显下降）；**用无背景切片排除死记词**（半空半无关组无背景几乎不动，有效线索却涨了 11.35 个百分点，削弱了“只是背熟目标词”的解释）；**盯住指标漏洞**（协议明确指出 Target Recall 是存在性指标，转写同时包含目标词与竞争词仍算命中，额外输出只体现在整句 CER/WER 里）。注意该表基于合成同音词，三组均训练 900 步并按开发集分别选用了第 700、800、400 步的权重，用来学分析方法，不能照抄 8:1:1 当固定配方。

### 4. LoRA 怎么配？RL 怎么防“指标涨了行为却歪了”？（约 35 分钟）

对读 Thinking Machines [*LoRA Without Regret*](https://thinkingmachines.ai/blog/lora/#what-matters-for-lora)（*What matters for LoRA* 与 *Layers* 两节）和 [*LoRA Learns Less and Forgets Less*](https://arxiv.org/pdf/2405.09673#page=5)（图 1–2），再扫一遍 Lilian Weng [*Reward Hacking in Reinforcement Learning*](https://lilianweng.github.io/posts/2024-11-28-reward-hacking/)（*Hacking RLHF of LLMs* 与 *Hacking the Evaluator* 两节）。

前两篇要合看：前者 SFT 实验主要看 loss，给出两条实用配置——**LoRA 应挂全线性层（不只挂 Q/V），且最优学习率通常比全参大一个量级**；后者同时测了任务得分与原有通用能力保留，提醒“先试 LoRA”仍须单测原能力回归，顶到容量上限再扩 rank 或考虑全参。Lilian Weng 的综述则列清模型钻评分器漏洞与虚假相关的常见手法——上 RL 或自动打分前，先手写几条投机坏样本检验评分器是否误给高分。

### 5. Loss 降了但评测不动，按什么顺序查？（约 30 分钟）

读 Andrej Karpathy [*A Recipe for Training Neural Networks*](https://karpathy.github.io/2019/04/25/recipe/#1-become-one-with-the-data)（第 1、2 节）、Google [*机器学习规则*](https://developers.google.com/machine-learning/guides/rules-of-ml?hl=zh-cn#rule_24_measure_the_delta_between_models)（第 24、25 条）与 Google [*Deep Learning Tuning Playbook*](https://github.com/google-research/tuning_playbook#identifying-scientific-nuisance-and-fixed-hyperparameters)（区分 `scientific / nuisance / fixed` 三类超参一节）。

三条排错铁律串在一起用：进网前**解码打印真实 batch** 并用小 batch 过拟合验通路；别只盯总分（十条改对、十条改错总分不变），**逐条拉齐两版模型的原始输出**看错例集中在哪些切片；对比两种方案（如 LoRA vs 全参）时，学习率属于需各自调优的辅助超参，强行共用同一个学习率会误杀其中一方。

---

## 三、按研究方向深入（进入项目后按需查阅）

### 1. 数据与评测

- **[*LIMA: Less Is More for Alignment*](https://arxiv.org/abs/2305.11206)** — 直观理解高质量多样性小数据为何往往胜过粗糙堆砌（注：不能据此机械规定固定样本数）。
- **[*When More is Less: Understanding Chain-of-Thought Length in LLMs*](https://arxiv.org/abs/2502.07266)** — 准确率随推理链长度呈倒 U 型曲线的实证，用于按难度配比长短思维链、防简单题过度思考。
- **Eugene Yan — [*Evaluating the Effectiveness of LLM-Evaluators*](https://eugeneyan.com/writing/llm-evaluators/)** — 需要用强模型给开放任务打分时，查位置偏好防治、标准对齐与人工一致率校准。
- **Hugging Face — [*The Smol Training Playbook*](https://huggingface.co/spaces/HuggingFaceTB/smol-training-playbook)** — 全书较长，按需只翻 **Post-Training、Data 与 Debugging** 章节，看中小团队实战细节。

### 2. 后训练方法与源码

- **标签掩码与主流框架代码**：先看 HearInContext 实际构造 `-100` 掩码的 [`qwen3_asr_sft.py#L92-L156`](https://github.com/OPPO-Mente-Lab/HearInContext/blob/e04e8a1cf50b0c1dd57c8d534a50f9934ba9450b/qwen/vendor/Qwen3-ASR/finetuning/qwen3_asr_sft.py#L92-L156)，再对照 [*Hugging Face TRL*](https://github.com/huggingface/trl) `trl/trainer/` 下的 `sft / dpo / grpo / distillation_trainer.py`；查数学公式翻 Nathan Lambert [*RLHF Book*](https://rlhfbook.com/)。
- **Thinking Machines — [*On-Policy Distillation*](https://thinkingmachines.ai/blog/on-policy-distillation/#illustration)** — 看 *Illustration* 与 *Pseudocode*；当模型在标准前文下能答对、自己生成却越写越偏时优先查阅。
- **[*DeepSeek-R1*](https://arxiv.org/abs/2501.12948)（§2–§3）与 [*GSPO*](https://arxiv.org/abs/2507.18071)** — 前者看无 Critic 的 GRPO 范式，后者看序列级重要性采样如何稳住长序列 RL（典型的 `.1` 改进）。
- **[*Flow Matching for Generative Modeling*](https://arxiv.org/abs/2210.02747)** — 连续预测头存在多解、MSE 塌缩成无效均值时，理解条件速度场回归与推理期积分代价。

### 3. 模型结构、多模态与训练系统

- **[*Qwen3-ASR Technical Report*](https://arxiv.org/pdf/2601.21337#page=3)（图 2 与 §2.2）** — 看清声学编码器、投影桥与语言主干的多阶段训练；源码核对 [`_build_messages`](https://github.com/QwenLM/Qwen3-ASR/blob/7c6daf77a2421100f5fb066495372c00129d39ff/qwen_asr/inference/qwen3_asr.py#L448-L466)（理解模型为何忽略闲聊指令）与 [`modeling_qwen3_asr.py#L1191-L1239`](https://github.com/QwenLM/Qwen3-ASR/blob/7c6daf77a2421100f5fb066495372c00129d39ff/qwen_asr/core/transformers_backend/modeling_qwen3_asr.py#L1191-L1239)（`masked_scatter` 写入音频特征）。
- **PyTorch 官方 [*Autograd Mechanics*](https://pytorch.org/docs/stable/notes/autograd.html)** — 分阶段只训投影桥时，核清其中 *Setting requires_grad*（`requires_grad=False` 仍允许梯度回传上游）与 *Locally disabling gradient computation*（`no_grad()` 会切断计算图）的区别。
- **[*Gated Delta Networks (Gated DeltaNet)*](https://arxiv.org/abs/2412.06464)（§2–§3）** — 遇到长序列 KV Cache 显存受限时，理解固定状态矩阵的门控衰减、Delta 擦写及与 Full Attention 混用的取舍。
- **[*Stanford CS336*](https://stanford-cs336.github.io/spring2025/)（参考源码 [`build-nanogpt`](https://github.com/karpathy/build-nanogpt)）** — 需要算清 KV Cache、Prefill / Decode 瓶颈、梯度累积或混合精度时按主题查。

### 4. 可解释性与前沿探索（非首周任务）

- **[*A Mathematical Framework for Transformer Circuits*](https://transformer-circuits.pub/2021/framework/index.html)** — 从残差流与读写头视角理解 Transformer 内部信息传递。
- **[*The Platonic Representation Hypothesis*](https://arxiv.org/pdf/2405.07987#page=4)（图 3）与 [*I-JEPA*](https://arxiv.org/abs/2301.08243)** — 理解多模态深层流形趋同假说（实证以视觉-语言为主）与表征空间预测范式。
- **[*Huginn*](https://arxiv.org/pdf/2502.05171#page=3)（图 2）与 [*There Is No Free Loop*](https://arxiv.org/abs/2610.42030)（摘要与图 1，较新预印本）** — 前者看显式三段循环原型，后者提醒评估循环必须做“同参数”与“同推理算力”双对照。
- **[*COCONUT*](https://arxiv.org/abs/2412.06769)（源码 [`coconut.py#L119-L162`](https://github.com/facebookresearch/coconut/blob/27273cb8cca4bb763c041a63b036d0c3b7cbbb48/coconut.py#L119-L162)）与 [*Self Forcing*](https://arxiv.org/abs/2506.08009)** — 前者是最易读的隐状态回填基线代码；后者虽出自视频扩散，但把连续状态多步滚动的暴露偏差与训练期纠偏剖析得极透彻。

---

## 四、按问题快速回看

- **不确定需求该不该训模型** → 第二部分第 1 节
- **怀疑模型在照抄上下文或钻评分器空子** → 第二部分第 2、3、4 节
- **训练 loss 下降但评测不动，或不知如何排错** → 第二部分第 5 节 + [`RESEARCH.md`](RESEARCH.md) 第五节
- **数据配比、过度思考、LoRA 遗忘、在线蒸馏或 RL 不稳** → 第二部分第 3、4 节 + 第三部分第 1、2 节
- **多模态拼接、梯度被切断、显存受限或前沿机制验证** → 第三部分第 3、4 节
