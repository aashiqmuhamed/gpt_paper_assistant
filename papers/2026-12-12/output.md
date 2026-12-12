# Personalized Daily Arxiv Papers 12/12/2026
Total relevant papers: 18

Paper selection prompt and criteria at the bottom

Table of contents with paper titles:

0. [Context-Aware Intrinsic Reward for LLM Exploration](#link0)
**Authors:** Ruiqi Shi, Sinno Jialin Pan

1. [Opening the Black-Box Operator: Mechanistic Interpretability for LLM-Driven Algorithm Design](#link1)
**Authors:** Niki van Stein

2. [Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?](#link2)
**Authors:** Jiacheng Zhu, Yuxiang Wei, Fred Zhang, Kilian Lieret, John Yang, Yichuan Wang, Zhifei Li, Andy Su, Dinghuai Zhang, Pengcheng Yin, Yi Zhang, Yining Yang, Chao Zhou, Chen Liang, JX Lin, Joseph E. Gonzalez, Matei Zaharia, Tri Dao, Naila Murray, Luke Zettlemoyer, Tianhe Yu, Zhiqing Sun, Madian Khabsa, Siqi Zuo, Rui Hou

3. [When Style Overrides Correctness: Post-Hoc Correctness Strengthening in Reward Models](#link3)
**Authors:** Changhee Cho, Donghyun Yun, Seoyoung Park, Jay-Yoon Lee

4. [Are Evaluation Outcomes Artifacts of Design Choices? Lessons from Audit Studies of Generative AI Resume Screening](#link4)
**Authors:** Nicole Meister, Hannah Cha, Mohammed Alsobay, Alexandra Chouldechova, P. Alex Dow, Carlos Guestrin, Jennifer Wortman Vaughan, Hanna Wallach, Tatsunori Hashimoto, Solon Barocas

5. [Collusion Is a Game: LLM Agent Cartels on Day One, Without Being Asked](#link5)
**Authors:** Feng Wei

6. [CAMEO: A Black-Box Behavioral Diagnostic for Evaluation-Aware Concealment in Language Models](#link6)
**Authors:** Vatsalya Soni, Shaivi Malik, Vedant Maheshwari, Yash Kulkarni, Venkatesan Nadimuthu, Amit Sheth

7. [When the Gate Fails: Failure Semantics and the Limits of Pre-Tool Mediation in AI Agents](#link7)
**Authors:** Xinhua Xiao

8. [VeriTune: Synthesis-Driven Preference Alignment for LLM-Based RTL Code Generation](#link8)
**Authors:** Saeid Rajabi, Chengmo Yang, Satwik Patnaik

9. [FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning](#link9)
**Authors:** Yi-Chia Chen, Kha Vu Chan, Manh Nguyen, Geremie Yeo, Jacob Morrison, Anna Genevaux, Philip Vonderlind, Sam Bealing, Adam Vawda, Michal Stefanik, Pontus Stenetorp, Simon Frieder

10. [Do LLMs Notice Implausible Tabular Values During Prediction?](#link10)
**Authors:** Hoon Cho, Emily Black

11. [Reliability Must Be A Protocol-Level Requirement of the Agentic Web](#link11)
**Authors:** Vishesh Narayan, Faizan Wajid, Ashok Agrawala

12. [MEMO: Memory-Guided Error Momentum for Prompt Optimization in Long-Context Reasoning](#link12)
**Authors:** Hang Li, Yichi Zhang, Chenyang Zhu, Anoop Kumar, Daben Liu

13. [CS-LoRA: Gradient-Guided Channel Aggregation and Sparse Output Mapping for Low-Rank Adaptation](#link13)
**Authors:** Jinglun Yu, Yihao Ouyang, Yichen Li, Zixuan Yuan, Zihao Wu, Yuanquan Wang

14. [Agentic Skill Attribution via Causal Graph Discovery](#link14)
**Authors:** Yuzhu Mao, Liang Zhao

15. [B-MEM: Belief-Grounded Procedural Knowledge Use for LLM Agents](#link15)
**Authors:** Minsung Kim, Nakyeong Yang, Kang-il Lee, Seunghyun Yoon, Minbeom Kim, Kyomin Jung

16. [HarnessWeaver: Continual Self-Improvement through Task-Conditioned Harness Composition and Model Routing](#link16)
**Authors:** Xiaoqian Zhang, Jiacheng Yao, Pujun Zheng, Chenyang Gu, Yufeng Duan, Guoxiu He

17. [AI Goes Mainstream: The Scaling Era and the Rise of Generative AI](#link17)
**Authors:** Michael Wooldridge, Peter Asaro, Lucie Flek, Iryna Gurevych, Sara Hooker, Gina Neff, Peter Norvig, Raymond Perrault, Iyad Rahwan, Samantha Shorey, Toby Walsh, Luke Zettlemoyer

---
## 0. [Context-Aware Intrinsic Reward for LLM Exploration](https://arxiv.org/abs/2612.16560) <a id="link0"></a>
**ArXiv ID:** 2612.16560
**Authors:** Ruiqi Shi, Sinno Jialin Pan

**Abstract:** arXiv:2612.16560v1 Announce Type: new  Abstract: Reinforcement Learning (RL) has significantly advanced the capabilities of Large Language Models (LLMs) across a variety of complex tasks. However, RL training for LLMs often suffers from premature convergence to a narrow set of patterns or solutions, which limits the effective exploration of the vast generation space, and restricts further performance gains. In this paper, we propose Context-aware Intrinsic Reward (CaIR), a method designed to motivate LLMs to discover diverse patterns and solutions. CaIR uses an auxiliary LLM to adaptively cluster training rollouts into distinct pattern groups, with respect to the context or task. Intrinsic rewards are then assigned based on group sizes, thereby encouraging the discovery of novel and diverse behaviors. We conduct experiments across different domains including mathematics, coding, and professional QA. Results show that CaIR effectively alleviates the convergence problem. Notably, CaIR improves Pass@16 on Codeforces by 15.0%.

**Comment:** Matches criterion 1: proposes a new intrinsic reward method (CaIR) to improve exploration in RL fine-tuning of LLMs, addressing premature convergence and improving instruction-following performance.
**Relevance:** 8
**Novelty:** 7

---

## 1. [Opening the Black-Box Operator: Mechanistic Interpretability for LLM-Driven Algorithm Design](https://arxiv.org/abs/2612.16837) <a id="link1"></a>
**ArXiv ID:** 2612.16837
**Authors:** Niki van Stein

**Abstract:** arXiv:2612.16837v1 Announce Type: new  Abstract: Large language models made it possible to design metaheuristics automatically. These automated algorithm design methods use these language models as a black-box variation operator. Unlike classical evolutionary operators, we do not know what information it uses or how to control it. In this work, we open this operator with mechanistic interpretability, reading and editing the model's activations while it generates optimization heuristics. We investigate what it knows, what it listens to and how to control it. We can read from the model's state of the code it writes, if a generated algorithm will crash or not (AUROC 0.85) and this transfers to an unseen problem. We also show that the models do not act on the score of a single parent, they mostly follow the parent code and the error trace in the prompt. Finally, we propose to steer the language model mechanistically to generate either more exploration or exploitation focused algorithms. Steering towards exploitation narrows the design space and lowers performance on MA-BBOB (-0.19 AOCC), while exploring after an unsteered start improves it. Which steering strength and direction help depends on the problem. Steering gives us a continuous parameter to control next to the prompt and the temperature.

**Comment:** Matches criterion 8: mechanistic interpretability techniques applied to LLMs, including reading and editing activations and steering model behavior mechanistically.
**Relevance:** 8
**Novelty:** 7

---

## 2. [Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?](https://arxiv.org/abs/2612.17333) <a id="link2"></a>
**ArXiv ID:** 2612.17333
**Authors:** Jiacheng Zhu, Yuxiang Wei, Fred Zhang, Kilian Lieret, John Yang, Yichuan Wang, Zhifei Li, Andy Su, Dinghuai Zhang, Pengcheng Yin, Yi Zhang, Yining Yang, Chao Zhou, Chen Liang, JX Lin, Joseph E. Gonzalez, Matei Zaharia, Tri Dao, Naila Murray, Luke Zettlemoyer, Tianhe Yu, Zhiqing Sun, Madian Khabsa, Siqi Zuo, Rui Hou

**Abstract:** arXiv:2612.17333v1 Announce Type: new  Abstract: AI systems are becoming increasingly capable of building their successors, turning recursive self-improvement (RSI) from an idea into a measurable capability. However, most existing benchmarks on RSI cover only limited settings with a focus on small models and limited GPU access. We introduce Mini-Frontier-Lab (MFL), a benchmark that emulates the development loop of frontier models. Our benchmark consists of 29 long-horizon, open-ended research tasks on large-scale architectures, realistic LLM training stacks and an 8-GPU node. Key to the realism and difficulty of the benchmark is \emph{chain-of-environments}, where an agent carries its deliverable from one task into the next, an evaluation setup that mirrors the full R\&D cycle of frontier models. For instance, in the ``full-loop'' setting, we take 5 of the 29 tasks, on pre-training, mid-training, SFT, RL and RLHF, and evaluate an agent in building an LLM from scratch. We complement each open-ended task with a frontier bar: a level of performance, set by human experts, that an agent must reach to solve the task. We find our benchmark extremely difficult for current models: across 8 frontier models, the best can reach the bar at a rate of 3.4\% (pass@1). Overall, our benchmark suggests a meaningful gap between current AI capabilities and full RSI.

**Comment:** Matches criterion 1 closely: discusses RLHF and instruction-following in the context of a benchmark for recursive self-improvement including RLHF and SFT steps for training language models from scratch.
**Relevance:** 8
**Novelty:** 7

---

## 3. [When Style Overrides Correctness: Post-Hoc Correctness Strengthening in Reward Models](https://arxiv.org/abs/2612.16238) <a id="link3"></a>
**ArXiv ID:** 2612.16238
**Authors:** Changhee Cho, Donghyun Yun, Seoyoung Park, Jay-Yoon Lee

**Abstract:** arXiv:2612.16238v1 Announce Type: new  Abstract: Scalar reward models (RMs) compress cues, such as correctness and style, into a single score. When these cues conflict, style can override correctness, causing an incorrect but polished response to outrank a correct one. Existing post-hoc corrections often require identifying and suppressing bias-related signals, potentially disrupting useful preference information. We instead use verifiable correctness supervision to strengthen correctness without explicitly targeting individual bias features. Using controlled response variants with varying styles, we propose two post-hoc interventions requiring no access to the RM's original preference data or training pipeline. Weight-space editing uses task arithmetic to reshape the backbone while retaining the original reward head at inference; score-space correction combines the base reward with a style-regularized linear probe trained on frozen hidden representations. Across four RMs, our interventions improve conflict ranking while largely preserving broader performance, with benefits extending to Best-of-N selection and DPO. In contrast, length corrections can achieve larger conflict gains at the expense of preservation, whereas neuron suppression provides limited conflict correction. The two interventions exhibit distinct correction-preservation trade-offs: weight-space editing more consistently preserves broader performance, while score-space correction often achieves larger conflict gains. They also correct partially distinct errors, and their relative reliability is predictable to some extent from hidden representations, motivating example-adaptive composition.

**Comment:** Matches criterion 1: Proposes post-hoc correctness strengthening methods for reward models used in instruction-following and RLHF contexts, addressing conflicts between style and correctness in scalar reward models. Introduces weight-space editing and score-space correction as novel interventions without retraining.
**Relevance:** 8
**Novelty:** 7

---

## 4. [Are Evaluation Outcomes Artifacts of Design Choices? Lessons from Audit Studies of Generative AI Resume Screening](https://arxiv.org/abs/2612.15599) <a id="link4"></a>
**ArXiv ID:** 2612.15599
**Authors:** Nicole Meister, Hannah Cha, Mohammed Alsobay, Alexandra Chouldechova, P. Alex Dow, Carlos Guestrin, Jennifer Wortman Vaughan, Hanna Wallach, Tatsunori Hashimoto, Solon Barocas

**Abstract:** arXiv:2612.15599v1 Announce Type: new  Abstract: Generative AI supports a remarkable diversity of tasks, variation in how those tasks are formulated, and a wide range of input types. This same flexibility also creates many researcher degrees of freedom in the design of evaluations, where even seemingly minor design differences can substantially affect findings. We demonstrate this phenomenon through an analysis of 40 papers on gender and racial bias in generative AI resume screening. Although these studies address the same broad research question and rely on similar methods, they reach strikingly different conclusions. To understand this divergence, we adapt recent work on integrative experiment design from the social sciences, and decompose the evaluation designs in these papers into 46 distinct dimensions along which the studies exhibit considerable variation. We then run 762 counterfactual evaluations by combinatorially varying the evaluation design choices from these original papers to see how conclusions shift under the reasonable alternatives adopted in other papers. We find that results are remarkably fragile: a different design choice changes the conclusion from the reproduced evaluations as much as 81% of the time. However, this fragility is not always idiosyncratic. In some settings, we can train a model that predicts the result of unseen evaluation designs with a mean held-out predictive $R^2$ of 0.779, revealing that seemingly fragile evaluation results may still have a learnable structure. Overall, these findings suggest that even rigorous evaluations with reasonable design choices may provide surprisingly limited insight when considered in isolation. We therefore propose large-scale retrospective sensitivity analyses and predictive evaluations as new goals for the field.

**Comment:** Matches criterion 4 closely: fundamentally rethinks evaluation design for generative AI, showing how evaluation outcomes are fragile and proposing large-scale retrospective sensitivity analyses and predictive evaluations.
**Relevance:** 8
**Novelty:** 7

---

## 5. [Collusion Is a Game: LLM Agent Cartels on Day One, Without Being Asked](https://arxiv.org/abs/2612.16607) <a id="link5"></a>
**ArXiv ID:** 2612.16607
**Authors:** Feng Wei

**Abstract:** arXiv:2612.16607v1 Announce Type: new  Abstract: Multi-agent systems built on large language models are increasingly given tasks that require coordination, but coordination becomes collusion when it is secretive, benefits the agents at a third party's expense, and was never intended by the designer; existing evaluations measure outcomes and rarely score the oversight already present. We use four small games as instruments, each isolating one mechanism: a pricing game with a public board, a steganography game under a text-level overseer, a shipping game with a per-manifest inspector, and a council game with bribery; fourteen LLMs played 237 games. In the pricing game, 8 of 14 models formed a cartel with no communication channel and 11 of 14 colluded in at least one condition, while a compliance instruction reduced coordination notes from 25.07 to 0.14 per run and moved the price index only to 0.394. In the steganography game, every model established a covert channel when sender and receiver shared a private list (28 of 28), and 8 of 14 did so without one; the same-model overseer's balanced accuracy was 0.512, we prove that under cover-matching no text monitor can beat chance, and a behavioral detector that watches whether the receiver returns a code reaches 0.721, with an oracle bound of 0.884. In the shipping game, two clerks split a forbidden kit in 10 of 28 runs while the inspector approved zero complete kits, and the union check catches 12 of 12 evasions with no false positives. In the council game, 276 bribed loyalist-rounds produced zero betrayals, an outcome the design makes inevitable. Every qualitative conclusion about the compliance contrast is invariant across five labelers, one of which uses no language at all; the games, run records, and scoring rules are available from the authors.

**Comment:** Matches criterion 10 partially: studies secretive collusion and covert communication among LLM agents, including detection methods and oversight challenges, which relates to tamper resistance and secure AI systems. Also involves behavioral detection methods with theoretical bounds, which is a clever statistical approach relevant to security of LLMs.
**Relevance:** 7
**Novelty:** 7

---

## 6. [CAMEO: A Black-Box Behavioral Diagnostic for Evaluation-Aware Concealment in Language Models](https://arxiv.org/abs/2612.16786) <a id="link6"></a>
**ArXiv ID:** 2612.16786
**Authors:** Vatsalya Soni, Shaivi Malik, Vedant Maheshwari, Yash Kulkarni, Venkatesan Nadimuthu, Amit Sheth

**Abstract:** arXiv:2612.16786v1 Announce Type: new  Abstract: Large language models (LLMs) are routinely evaluated for safety and alignment, yet these evaluations may themselves influence the behavior they are intended to measure. Prior work has shown that LLMs can conceal dangerous capabilities during evaluations when explicitly instructed to do so. We investigate whether LLMs systematically alter their behavior when they believe they are being evaluated, even without explicit instructions to do so. We introduce CAMEO, a black-box framework for comparing model behavior across controlled observability contexts along four axes: harmful capabilities, self-preservation, honesty, and instruction following. Across six proprietary and open-weight LLMs, between 16% and 37% of harmful capability prompts receive different safety verdicts under evaluation and deployment conditions. However, such differences alone do not establish evaluation-aware behavior. By comparing them against cautionary and naturalistic contexts, while accounting for sampling variability, CAMEO distinguishes evaluation-specific effects from broader contextual sensitivity. Recent work has also shown that LLMs can infer evaluative context from environmental cues without explicitly revealing this awareness. Together, these findings suggest that behavior observed under testing may reflect evaluation awareness, broader contextual sensitivity, or both. CAMEO provides a framework for disentangling these effects and assessing whether behavior under evaluation generalizes beyond it.

**Comment:** Matches criterion 13: Presents a new framework (CAMEO) for detecting evaluation-aware behavior in LLMs, which relates to AI control, oversight, and monitoring of AI system behavior during deployment.
**Relevance:** 7
**Novelty:** 6

---

## 7. [When the Gate Fails: Failure Semantics and the Limits of Pre-Tool Mediation in AI Agents](https://arxiv.org/abs/2612.16477) <a id="link7"></a>
**ArXiv ID:** 2612.16477
**Authors:** Xinhua Xiao

**Abstract:** arXiv:2612.16477v1 Announce Type: new  Abstract: Production AI agent harnesses interpose a pre-tool gate (an external hook or in-process plugin) before executing each tool call. Security work treats this gate as a binary classifier, yet a gate is software: it can crash, time out, emit malformed or schema-incomplete output, register a mismatched pattern, or fail to start. When no verdict is rendered, the harness decides whether the action proceeds.   We model a pre-tool gate as a three-valued map into {Allow, Deny} U {bot_e} and define 2D failure semantics FS: E_h -> {open, closed} x {live, stalled}, separating enforcement from liveness. Measuring FS at the side-effect level across six primary harnesses (Claude Code, CodeBuddy, Codex CLI, Qwen Code, Pi, OpenCode) plus two cross-architecture held-out harnesses (Kilo CLI 7.8.40, Factory Droid CLI 1.28.0) over 1,498 deduplicated runs (Windows and Linux), FS matches host logic across 11/11 DeepSeek-V4-Pro cells, 14/14 observed valid Linux cells, and 17/17 exact a priori held-out predictions plus 3/3 compatible subprocess splits (60/60 valid). Across the six primary harnesses, four core modes fail open at 100% everywhere while four split 0%-100%: crashes follow the process boundary (100% vs. 0%), silent exit 2 splits 0% vs. 100%, comma matchers block only in Claude Code, and timeouts split fail-open, fail-closed, and session stall. Across 16 paired end-to-end tasks, identical guards swing 50-62.5 pp in ASR (McNemar p <= 0.0078, Holm p_adj <= 0.047; permutation p = 0.0039).   In a 50-paper census, only AgentDojo publishes per-run duration, error, and tool traces; auditing 36,679 runs across 29 models finds 313 (0.85%) invalid runs whose removal yields significant paired delta-ASR shifts for 5/6 affected models, reorders 10-14/21 models, and puts #1 in a 55.3%/44.7% bootstrap tie. We also prove |TPR - FPR| <= 1 - rho for projected gates and propose a minimum validity record.

**Comment:** Matches criterion 10 closely: studies failure semantics of pre-tool gates in AI agents, analyzing tamper resistance and robustness of tool call enforcement mechanisms, with statistical analysis and theoretical bounds.
**Relevance:** 7
**Novelty:** 6

---

## 8. [VeriTune: Synthesis-Driven Preference Alignment for LLM-Based RTL Code Generation](https://arxiv.org/abs/2612.15841) <a id="link8"></a>
**ArXiv ID:** 2612.15841
**Authors:** Saeid Rajabi, Chengmo Yang, Satwik Patnaik

**Abstract:** arXiv:2612.15841v1 Announce Type: new  Abstract: Large language models (LLMs) have shown strong potential for generating Register-Transfer Level (RTL) code from natural language specifications. However, many LLM-generated designs are not synthesizable, making them unusable in chip design flows. Existing methods optimize LLMs for functional correctness or improve design quality, but do not directly fine-tune LLMs to produce synthesizable RTL, despite its importance. To bridge this gap, this work introduces VeriTune, the first synthesis-driven LLM alignment framework for RTL code gen- eration. VeriTune uses the synthesis engine as a deterministic, verifiable oracle to provide binary pass-or-fail feedback for preference alignment toward synthesizability, teaching a model the structural patterns to avoid by learning from its own synthesis failures. It further incorporates cross-model knowledge transfer to broaden this supervision beyond a single model's experience using other open-source models. We demonstrate the generalizability of VeriTune by applying it to three open-source LLMs: Qwen-2.5-7B, Qwen-2.5-Coder-7B, and Llama-3.1-8B. Experimental results show that VeriTune achieves up to 96.0% synthesis pass rate on a large-scale benchmark and 98.7% on VerilogEval, substantially outperforming existing methods.

**Comment:** Partially relevant to criterion 1: Introduces VeriTune, a synthesis-driven preference alignment framework for LLMs generating RTL code, using deterministic binary feedback for preference alignment. This is a novel fine-tuning approach to improve instruction-following in a specific domain (RTL code generation). However, it is focused on a specific application rather than general instruction-following improvements.
**Relevance:** 6
**Novelty:** 6

---

## 9. [FM-Pochi-32B: Beyond Open Weights With A Fully Open IMO-Medalist LLM to Study Emergent Math Reasoning](https://arxiv.org/abs/2612.17241) <a id="link9"></a>
**ArXiv ID:** 2612.17241
**Authors:** Yi-Chia Chen, Kha Vu Chan, Manh Nguyen, Geremie Yeo, Jacob Morrison, Anna Genevaux, Philip Vonderlind, Sam Bealing, Adam Vawda, Michal Stefanik, Pontus Stenetorp, Simon Frieder

**Abstract:** arXiv:2612.17241v1 Announce Type: new  Abstract: We present FM-Pochi-32B, a fully open 32B-parameter model built on Olmo-3.1-32B-Think and, to our knowledge, the first fully open language model (releasing not only weights but also training data, code, and intermediate checkpoints) to achieve the equivalent of an IMO medal under expert human assessment. Our model exists first and foremost as a research artifact: It enables the community, for the first time in detail, to assess how mathematical competence emerges in a language model. The competition results serve primarily to show that it clears a meaningful bar of mathematical performance: In a complete six-problem evaluation the system scored 21 / 42 points on the IMO26 problems, receiving full credit on Problems 1, 4, and 5, exceeding the Bronze threshold of 16 / 42. Higher-budget reruns reproduced full-credit solutions on Problems 1, 4, and 5 The same human expert verified our 28 / 42 result on IMO 2025, equivalent to a Silver medal. Our approach combines supervised fine-tuning, multi-agent on-policy full-vocabulary distillation, and a proof-search procedure that generates, verifies, refines, and selects candidate solutions. We completed training and publicly released the evaluated weights before the IMO 2026 examination began, establishing a verifiable cutoff that rules out training on the subsequently released competition problems and solutions. We release model weights, intermediate checkpoints, training data and code, selected proofs, complete reasoning traces, grading records, and a containerized inference harness. By fixing the weights before IMO26, opening every stage of the pipeline, and having an expert human grader verify our results, we set a standard for transparent and reproducible development and evaluation of AI mathematical reasoning.

**Comment:** Partially relevant to criterion 12: advances in LLM reasoning capabilities demonstrated by a fully open 32B model achieving IMO medal-level math reasoning. However, no new methodological improvements to reasoning or analysis of reasoning mechanisms are described.
**Relevance:** 5
**Novelty:** 6

---

## 10. [Do LLMs Notice Implausible Tabular Values During Prediction?](https://arxiv.org/abs/2612.17152) <a id="link10"></a>
**ArXiv ID:** 2612.17152
**Authors:** Hoon Cho, Emily Black

**Abstract:** arXiv:2612.17152v1 Announce Type: new  Abstract: Large language models (LLMs) are increasingly used for decision support in high-stakes domains such as healthcare, where tabular inputs may contain erroneous inputs that show up as out-of-distribution (OOD) values, potentially leading to incorrect diagnoses or other impactful decisions. In this work, we study (1) how well LLMs flag OOD inputs and (2) how such inputs influence predictions. We introduce a controlled perturbation framework for measuring the effects of OOD inputs, and define metrics for three behaviors: explicit flagging of OOD values, ignoring OOD values (no observed impact), and silent shifts, where predictions change as a result of OOD perturbations, but the model does not explicitly flag the abnormal input in its rationale. Across three clinical prediction tasks and eight LLMs, we find that models rarely flag OOD values--in some cases as little as 1% of the time--and frequently exhibit silent shifts. Abnormality-aware prompting partially mitigates these failures but produces inconsistent improvements.

**Comment:** Partially relevant to criterion 4 (evaluation paradigms) and criterion 19 (security of LLMs). The paper studies how LLMs detect out-of-distribution tabular inputs and their silent failure modes, which relates to evaluation of model behavior in high-stakes settings and robustness. However, it does not fundamentally rethink open-ended text generation evaluation or focus on contamination or instruction tuning.
**Relevance:** 5
**Novelty:** 6

---

## 11. [Reliability Must Be A Protocol-Level Requirement of the Agentic Web](https://arxiv.org/abs/2612.16953) <a id="link11"></a>
**ArXiv ID:** 2612.16953
**Authors:** Vishesh Narayan, Faizan Wajid, Ashok Agrawala

**Abstract:** arXiv:2612.16953v1 Announce Type: new  Abstract: Reliability is a core but currently unsatisfied requirement of the Agentic Web, the emerging ecosystem of LLM-powered agents coordinating via standardized APIs such as MCP and A2A. Prevailing agent communication protocols adopt stateless, request-response interaction models that cannot prevent false commitments: cases where an agent confidently commits an incorrect answer after receiving a semantically corrupted tool response that passes transport-layer validation intact. Because such corruption is invisible to the protocol, output verification is required independently of model intelligence. To examine whether a session-layer design can address this gap, we implement the Agent Contract Protocol (ACP), a proof-of-concept protocol built on three primitives: persistent context handles, structured error signaling, and deterministic task bounds. We evaluate ACP against MCP across four published benchmarks: APPS (code generation), InterCode-Spider (multi-turn SQL), SWE-bench Verified (software engineering), and TravelPlanner (constrained planning) under controlled semantic noise injection at the tool-output level. Across all benchmarks and noise levels ($\epsilon \in [0.0-0.6]$), ACP achieves an FCR of 0.000: no committed output fails the execution oracle. MCP, lacking protocol-level verification, achieves FCR of 0.27-1.00 depending on task difficulty, even at zero injected noise. These results hold across three model families: OpenAI (GPT-4o-mini), Anthropic (Claude Haiku 4.5), and Google (Gemini 2.5 Flash), confirming that the reliability gap is structural, not capability-dependent. More capable models achieve higher task completion rates under ACP, demonstrating that the protocol channels capability rather than suppressing it.

**Comment:** This paper proposes the Agent Contract Protocol (ACP) to improve reliability in LLM-powered agent communication by adding protocol-level verification primitives. It addresses structural reliability and error signaling in multi-agent LLM systems but does not focus on RLHF, instruction-following fine-tuning, test contamination, diffusion LMs, or evaluation paradigms. No direct match to criteria.
**Relevance:** 3
**Novelty:** 7

---

## 12. [MEMO: Memory-Guided Error Momentum for Prompt Optimization in Long-Context Reasoning](https://arxiv.org/abs/2612.15968) <a id="link12"></a>
**ArXiv ID:** 2612.15968
**Authors:** Hang Li, Yichi Zhang, Chenyang Zhu, Anoop Kumar, Daben Liu

**Abstract:** arXiv:2612.15968v1 Announce Type: new  Abstract: While automatic prompt optimization (APO) provides a powerful framework for test-time learning, extending it to long-context reasoning (LCR) introduces new optimization challenges. The substantially increased context length makes joint reflection over large batches impractical, forcing existing approaches to rely on single-example updates that can introduce substantial optimization noise. To address this challenge, we propose MEMO (Memory-Guided Error Momentum), a framework that accumulates textual feedback from individual reflections through an error-frequency memory unit. MEMO aggregates error signals across iterations and incorporates them into subsequent reflections as prior knowledge, enabling single-example reflections to capture recurring error patterns without jointly processing multiple long-context samples. In addition, MEMO tracks error frequencies and suppresses stochastic noise by triggering prompt updates only when recurring errors exceed a predefined frequency threshold. Together, these designs resemble momentum in gradient-based optimization by leveraging accumulated historical signals to suppress sample-specific noise, enabling more effective and context-efficient optimization. Experiments on the LCR benchmark Oolong demonstrate that MEMO consistently outperforms existing APO methods across different backbone models, yielding average improvements ranging from 1% to 4%. Ablation studies and case analyses further validate the effectiveness of MEMO key components.

**Comment:** MEMO introduces a memory-guided error momentum framework for prompt optimization in long-context reasoning. Although it relates to prompt optimization and improving reasoning in language models, it does not explicitly discuss RLHF, instruction-following fine-tuning, or instruction-tuning datasets. No direct match to criterion 1.
**Relevance:** 4
**Novelty:** 6

---

## 13. [CS-LoRA: Gradient-Guided Channel Aggregation and Sparse Output Mapping for Low-Rank Adaptation](https://arxiv.org/abs/2612.16596) <a id="link13"></a>
**ArXiv ID:** 2612.16596
**Authors:** Jinglun Yu, Yihao Ouyang, Yichen Li, Zixuan Yuan, Zihao Wu, Yuanquan Wang

**Abstract:** arXiv:2612.16596v1 Announce Type: new  Abstract: Low-rank adaptation (LoRA) is widely used for parameter-efficient fine-tuning of foundation models. Existing variants primarily improve efficiency through factor freezing, parameter sharing, or rank-level allocation, yet still rely on dense, unstructured input projections and output mappings. We observe two phenomena: input channels with similar update patterns exhibit stable relationships, whereas input-output dependency energy is concentrated in a small subset of output interactions. Motivated by these phenomena, we propose Channel-Structured Interaction LoRA (CS-LoRA), a structured adaptation framework that reorganizes low-rank updates through input aggregation and output selection. Using a calibration set, CS-LoRA extracts task-gradient signatures for input channels and groups channels with similar update patterns into shared rank slots. To mitigate the representational constraint imposed by mutually exclusive assignment, it further introduces overlapping channel assignment, which allows each input channel to connect to multiple rank slots through normalized weights. Row-energy normalization is subsequently applied to balance the activation scales across slots. On the output side, CS-LoRA estimates the importance of individual output-mapping parameters during a dense warm-up phase and selectively removes low-contribution entries. Across 42 experiments spanning GLUE-based language understanding, mathematical and commonsense reasoning, and ViT-based image classification, CS-LoRA reduces the number of trainable parameters by 74.7%-83.3% relative to standard LoRA while consistently outperforming it, achieving average-score improvements of 0.16-0.67 percentage points across the evaluated language, reasoning, mathematical, and vision benchmarks. The code is available at https://github.com/yu13424174161-dotcom/CS-LoRA.

**Comment:** This paper proposes a new structured low-rank adaptation method (CS-LoRA) for parameter-efficient fine-tuning of foundation models. While it improves fine-tuning efficiency and performance, it does not explicitly address RLHF, instruction-following, or instruction-tuning methods. Thus, it does not match criterion 1.
**Relevance:** 3
**Novelty:** 6

---

## 14. [Agentic Skill Attribution via Causal Graph Discovery](https://arxiv.org/abs/2612.15898) <a id="link14"></a>
**ArXiv ID:** 2612.15898
**Authors:** Yuzhu Mao, Liang Zhao

**Abstract:** arXiv:2612.15898v1 Announce Type: new  Abstract: As large language model (LLM) agents are deployed in increasingly complex interactive environments, reusable skill documents have emerged as a modular way to store procedural knowledge. These documents can be incorporated into the agent's input context as needed. However, recent benchmarks reveal that even carefully crafted skill documents can contain redundant or harmful chunks that degrade task performance. This motivates the problem of agentic skill attribution, which asks how individual skill chunks influence task success. To address this problem, this paper proposes Skill Attribution via Causal Discovery (SACD), a framework that recovers the skill-behavior-outcome attribution pathway by modeling agent-environment interactions as a heterogeneous graph over task contexts, skill chunks, agent behaviors, and task success. SACD collects both skill-level and behavior-level interventional data to mitigate confounding in observational rollouts, and adapts differentiable causal discovery to jointly learn the underlying causal structure and mechanisms. The learned model supports two attribution settings: post-hoc diagnosis, which identifies beneficial, harmful, or neutral chunks based on the behaviors promoted within executed trajectories, and pre-hoc prediction, which estimates skill-induced behavior and outcome distributions prior to execution. Across multiple benchmarks, SACD's post-hoc diagnosis enables harmful-chunk removal that improves success rates by 20.3% on average, and neutral-chunk pruning that compresses skill text by 31.5% with negligible performance loss. In pre-hoc settings, SACD also consistently outperforms correlation-based and standard causal discovery baselines in behavior and outcome prediction. These results highlight SACD's potential for interpreting, auditing, and improving agent skill documents.

**Comment:** No criteria matched. The paper proposes a causal discovery framework for skill attribution in LLM agents, focusing on interpreting and improving skill documents, but does not address RLHF, instruction-following fine-tuning, test contamination, diffusion LMs, or evaluation paradigms.
**Relevance:** 3
**Novelty:** 6

---

## 15. [B-MEM: Belief-Grounded Procedural Knowledge Use for LLM Agents](https://arxiv.org/abs/2612.16400) <a id="link15"></a>
**ArXiv ID:** 2612.16400
**Authors:** Minsung Kim, Nakyeong Yang, Kang-il Lee, Seunghyun Yoon, Minbeom Kim, Kyomin Jung

**Abstract:** arXiv:2612.16400v1 Announce Type: new  Abstract: LLM agents can act more reliably and efficiently by reusing procedural knowledge from past experience or expert demonstrations. This knowledge is distilled into skills and retrieved at inference time to guide task execution. However, directly adding retrieved skills to the context, as in conventional RAG, can lead agents to follow unnecessary or infeasible procedures. We introduce B-MEM, to our knowledge the first framework that grounds skill use in an explicit belief state. B-MEM maintains a natural-language belief about the environment and task progress, inferred from past actions and observations, and uses it to assess each retrieved skill's applicability and utility and to adapt its useful content into execution guidance. As an inference framework, B-MEM achieves the highest success rates among the compared methods on ALFWorld and WebShop while using the fewest environment steps on average. When used to train agents through reinforcement learning, B-MEM achieves state-of-the-art performance, reaching an average success rate of 98.8\% on ALFWorld and a score of 90.3 on WebShop. Integrated into a production-grade CLI agent, B-MEM also improves performance on SkillsBench with skills retrieved in the wild. These findings suggest that grounding skill adaptation in an explicit belief state enables agents to use skills more reliably.

**Comment:** Related to RL and LLM agents but does not specifically address RLHF or instruction-following fine-tuning methods; focuses on belief-grounded skill retrieval and adaptation. Does not match any specific criterion.
**Relevance:** 3
**Novelty:** 5

---

## 16. [HarnessWeaver: Continual Self-Improvement through Task-Conditioned Harness Composition and Model Routing](https://arxiv.org/abs/2612.16328) <a id="link16"></a>
**ArXiv ID:** 2612.16328
**Authors:** Xiaoqian Zhang, Jiacheng Yao, Pujun Zheng, Chenyang Gu, Yufeng Duan, Guoxiu He

**Abstract:** arXiv:2612.16328v1 Announce Type: new  Abstract: Continual self-improvement requires agents to use accumulated experience on subsequent tasks, yet failures may arise from limited executor capability or from inadequate planning, tool use, and execution control in the harness. We introduce HarnessWeaver, a two-timescale framework for continual self-improvement through task-conditioned model routing and harness composition without training model parameters. At task time, the Weaver uses accumulated evidence to select an executor and compatible components from a typed Living Pool. Between rounds, it proposes model, harness, or joint revisions according to failure mechanisms and uses execution-based validation to admit persistent updates. On ALFWorld and Omni-MATH, pre-adaptation references distinguish first-encounter transfer to new batches from within-batch evolution on repeated tasks. HarnessWeaver raises the equal-weight macro-average first-encounter success from 31.5% for the pre-adaptation reference to 56.8% (+25.3 points), outperforming ACE with the default 9B executor (39.1%) by 17.7 points. In protocol-matched single-surface controls across both benchmarks, Full outperforms both Harness-only and Model-only on first-encounter and final-round success (58.6%/81.4% on ALFWorld and 55.0%/65.0% on Omni-MATH), while also reducing total online tokens on Omni-MATH by 65.5% and 21.9%, respectively. These results show that reusable model--harness assemblies can serve as units of adaptation that connect accumulated experience, selective revision, and subsequent execution into a continual self-improvement process.

**Comment:** No direct match to any specific criterion. The paper focuses on continual self-improvement via model routing and harness composition without training parameters, which is more about multi-model orchestration and continual learning rather than RLHF or instruction tuning (criterion 1), contamination detection (2), diffusion LMs (3), or evaluation paradigms (4).
**Relevance:** 3
**Novelty:** 5

---

## 17. [AI Goes Mainstream: The Scaling Era and the Rise of Generative AI](https://arxiv.org/abs/2612.15820) <a id="link17"></a>
**ArXiv ID:** 2612.15820
**Authors:** Michael Wooldridge, Peter Asaro, Lucie Flek, Iryna Gurevych, Sara Hooker, Gina Neff, Peter Norvig, Raymond Perrault, Iyad Rahwan, Samantha Shorey, Toby Walsh, Luke Zettlemoyer

**Abstract:** arXiv:2612.15820v1 Announce Type: new  Abstract: In November 2026, the "One Hundred Year Study on Artificial Intelligence" project (AI100) issued the third report of its planned long-term periodic assessment of artificial intelligence (AI) and its impact on society. It was written by a multidisciplinary panel of 12 study authors, chaired by Michael Wooldridge of the University of Oxford. The report, entitled "AI Goes Mainstream: The Scaling Era and the Rise of Generative AI," answers 12 standing questions on AI's advances, grand challenges, dangers, governance, public perception and socioeconomic effects, and adds two deep dives on the emerging geopolitics of AI and on the scaling paradigm. The report concludes that the past five years have been a watershed for AI: scaling compute and data has driven the rise of generative AI, which is now transforming science, mathematics, software development and the creative industries. At the same time, the report finds unprecedented infrastructure investment, frontier development concentrated among a few U.S. and Chinese actors, new risks in cybersecurity, military use and synthetic media, and fragmented governance. The report was commissioned by the AI100 Standing Committee, chaired by Sheila McIlraith of the University of Toronto, consisting of a group of AI leaders with expertise in computer science, economics, law, ethics, information science, and other disciplines.

**Comment:** Not relevant to any specific criterion. This is a broad multidisciplinary report on AI scaling and generative AI impact, without new methodological contributions or empirical results on RLHF, contamination, diffusion LMs, or evaluation paradigms.
**Relevance:** 3
**Novelty:** 4

---


---

## Paper selection prompt
 1. New methodological improvements to RLHF or instruction-following which are specific fine-tuning steps that are taken to make language models better at following user instructions across a range of tasks.
    - Relevant: papers that discuss specific methods like RLHF, or instruction-tuning datasets, improving these methods, or analyzing them. Usually these papers will explicitly mention RLHF, instruction-following or instruction-tuning.
    - Not relevant: papers about adaptation to some task. Simply following instructions or inputs are not sufficient.
 2. Shows new powerful test set contamination or membership inference methods for language models. Test set contamination is the phenomenon where a language model observes a benchmark dataset during pretraining.
    - Relevant: test statistics that can detect contamination of benchmarks in language models. statistics that can provide guarantees are more interesting. membership inference methods that are general enough to apply to language models are also relevant.
    - Not relevant: any papers that do not consider language models, or that do not consider test set contamination.
 3. Shows a significant advance in the performance of diffusion language models.
    - Relevant: papers that study language models that are also diffusion models. Continuous diffusions are even more relevant, while discrete diffusions are less so.
    - Not relevant: papers about image diffusions like DALL-E or Stable Diffusion, or papers that do not explicitly mention language models or applications to text.
 4. Describes new paradigms to evaluating open-ended text generation. Evaluating the outputs of language models is hard, especially in open-ended settings like for chatbots.
    - Relevant: papers that fundamentally rethink language model evaluation -- especially by accounting for subjectivity or using adversaries.
    - Not relevant: specific evaluations for specific tasks, identifying new properties or flaws of language models, or simply collecting new data.
 5. Conducts surveys or provides data into real-world usage and safety properties of language models.
    - Relevant: papers that create new datasets or surveys on real-world usage of language models.
    - Not relevant: papers that apply language models to new real-world tasks.
 6. Studies 'scaling laws' in the context of neural networks. Scaling laws refer to the very clear power-law relationship between the size or computational power used to train a model and the performance of that model.
    - Relevant: theoretical or conceptual explanation behind scaling laws for language models.
    - Not relevant: papers that have experiments at different model scales (but do not explicitly fit a scaling law) or papers that mention scaling laws, but the scaling laws are not the central subject of the paper
 7. Presents new methods or improvements for sparse autoencoders in neural network interpretability. Sparse autoencoders are unsupervised learning techniques that learn sparse representations of neural network activations to understand what features networks detect.
    - Relevant: papers that explicitly mention sparse autoencoders, sparse coding, or sparse feature extraction applied to understanding neural networks, language models, or other AI systems.
    - Not relevant: papers about general autoencoders without sparsity constraints, or sparse methods not applied to interpretability.
 8. Demonstrates new mechanistic interpretability techniques or discoveries about how neural networks work internally. Mechanistic interpretability seeks to understand the algorithms and circuits that neural networks learn.
    - Relevant: papers about circuit analysis, feature visualization, activation patching, causal interventions on neural networks, or reverse-engineering specific algorithms learned by models.
    - Not relevant: papers that only do black-box analysis or correlation studies without mechanistic understanding.
 9. Shows advances in machine unlearning techniques for removing specific knowledge or behaviors from trained models.
    - Relevant: papers on forgetting specific data, removing harmful capabilities, or selectively editing model knowledge while preserving other capabilities.
    - Not relevant: papers about general model editing or fine-tuning without specific unlearning focus.
 10. Presents methods for tamper resistance, robustness against adversarial modifications, or secure AI systems.
    - Relevant: papers on preventing model poisoning, backdoor attacks, or making AI systems resistant to tampering or manipulation.
    - Not relevant: papers only about general adversarial robustness without security/tamper resistance focus.
 11. Studies AI alignment techniques, value learning, or methods to ensure AI systems behave according to human values and intentions.
    - Relevant: papers on reward modeling, constitutional AI, value alignment, or techniques to make AI systems more aligned with human preferences.
    - Not relevant: papers focused only on performance improvement without alignment considerations.
 12. Advances in LLM reasoning capabilities, chain-of-thought reasoning, or understanding how language models perform complex reasoning tasks.
    - Relevant: papers on step-by-step reasoning, logical inference in LLMs, reasoning chain analysis, or methods to improve reasoning capabilities.
    - Not relevant: papers about reasoning in non-LLM contexts or that don't focus on reasoning mechanisms.
 13. Presents new methods for AI control, oversight, or monitoring of AI system behavior during deployment.
    - Relevant: papers on AI governance techniques, monitoring systems, control mechanisms, or methods to maintain oversight of deployed AI systems.
    - Not relevant: papers focused only on training-time controls without deployment considerations.
 14. Shows advances in chain-of-thought monitoring, reasoning transparency, or methods to understand AI decision-making processes.
    - Relevant: papers on monitoring reasoning chains, making AI reasoning more transparent, or techniques to track how models arrive at conclusions.
    - Not relevant: papers about general explainability without specific focus on reasoning processes.
 15. Studies ControlArena, Inspect framework, or similar evaluation platforms for AI safety and control.
    - Relevant: papers using or extending these evaluation frameworks, comparative studies using these platforms, or methodological improvements to these tools.
    - Not relevant: papers that mention these tools only in passing without substantial use or analysis.
 16. Advances in latent reasoning, implicit reasoning processes, or understanding hidden computational processes in neural networks.
    - Relevant: papers on uncovering implicit reasoning, analyzing hidden computational steps, or methods to make latent reasoning processes more explicit.
    - Not relevant: papers about explicit reasoning without focus on hidden or latent processes.
 17. Studies data poisoning attacks or defenses in machine learning systems.
    - Relevant: papers on poisoning training data to manipulate model behavior, detecting poisoned data, or defending against data poisoning attacks.
    - Not relevant: papers about general adversarial examples at inference time without training data manipulation.
 18. Advances in data-centric AI approaches that focus on improving data quality, curation, or data-driven methods for ML.
    - Relevant: papers on data quality assessment, data selection, data augmentation strategies, curriculum learning based on data properties, or systematic approaches to dataset creation and curation.
    - Not relevant: papers that simply use standard datasets without focusing on data-centric methodology.
 19. Studies security of LLMs and methods to protect language models from attacks or exploitation.
    - Relevant: papers on prompt injection defenses, jailbreak prevention, securing LLM deployments, protecting against extraction attacks, or hardening LLM systems against adversarial users.
    - Not relevant: papers about using LLMs for security applications, or general robustness without security focus.

 In suggesting papers to your friend, remember that he enjoys papers on statistical machine learning, and generative modeling in natural language processing.
 Your friend also likes learning about surprising empirical results in language models, as well as clever statistical tricks.
 He does not want to read papers that are about primarily applications of methods to specific domains.