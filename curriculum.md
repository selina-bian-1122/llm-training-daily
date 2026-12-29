# Curriculum · 学习路线

One topic per day, in order. `- [x]` = covered (see `lessons/`). Edit freely: reorder, insert or remove topics, and the next lesson follows the list.

## 全景与基础

- [x] SFT vs RL：照着学 vs 试错学
- [x] LLM 训练全流程：Pre-training → Mid-training → Post-training
- [x] Token、Tokenizer 与上下文窗口
- [x] 预训练数据：规模、配比与清洗
- [x] Scaling Laws：数据、参数、算力的关系

## SFT 与数据

- [x] SFT 数据长什么样：Prompt–Response、多轮对话、Chat Template
- [x] 指令微调（Instruction Tuning）与数据多样性
- [x] LoRA / PEFT：参数高效微调
- [x] 合成数据（Synthetic Data）与蒸馏（Distillation）
- [x] 数据配比（Data Mixture）与课程学习（Curriculum）

## RL 与偏好对齐

- [x] Reward Model：奖励模型是怎么来的
- [x] RLHF 与偏好数据（Preference Pairs）
- [x] PPO 的直觉理解
- [x] DPO：不用 RL 的偏好优化
- [x] GRPO 与 DeepSeek-R1
- [x] RLVR：可验证奖励
- [x] Rubric 打分细则与 LLM-as-a-Judge
- [x] Reward Hacking 与过度优化
- [x] 过程奖励 vs 结果奖励（PRM vs ORM）
- [x] 推理模型：Chain-of-Thought 与 Test-time Compute

## Agent、评测与安全

- [x] Agent RL 与 RL Environments
- [x] Tool Use / Function Calling 数据
- [x] Benchmark 与数据污染（Contamination）
- [x] 过程回溯与消融实验（Ablation Study）
- [x] 专家评测、Human Eval 与 Arena
- [x] 安全对齐：Constitutional AI 与 Red Teaming

## 多模态、具身与行业

- [x] 多模态模型（VLM）的训练数据
- [x] 具身智能：VLA 模型
- [x] 模仿学习：Teleops 与 Behavior Cloning
- [x] Sim-to-Real 与仿真数据

## AI4S 全景与科学数据

- [x] AI for Science 全景：从 AlphaFold 到 AI 科学家
- [x] 科学数据的特点：稀缺、昂贵、噪声与实验成本
- [ ] 科学基础模型（Scientific Foundation Models）与领域预训练

## AI4S：生物与药物

- [ ] 蛋白质结构预测：AlphaFold 与 PDB 数据
- [ ] 蛋白质语言模型（ESM）与序列数据
- [ ] 蛋白质设计与生成模型（RFdiffusion）
- [ ] AI 药物发现流程：靶点 → 苗头化合物 → 先导化合物
- [ ] 分子表示：SMILES、分子图与性质预测
- [ ] 结合亲和力（Binding Affinity）与分子对接（Docking）
- [ ] ADMET 预测与药物数据集
- [ ] 单细胞与组学数据（Single-cell / Omics）
- [ ] 临床数据：EHR、真实世界数据与去标识化
- [ ] 医学多模态：病理、影像与报告

## AI4S：化学、材料与地球科学

- [ ] 材料发现：GNoME 与晶体结构数据
- [ ] 机器学习力场与 DFT 计算数据
- [ ] AI 天气预报：GraphCast 与 ERA5 再分析数据

## AI4S：科学推理、Agent 与数据合规

- [ ] 科学推理评测：GPQA 与 Humanity's Last Exam
- [ ] 科学 RL 环境与可验证奖励
- [ ] AI 科学家与自动化实验室（Self-driving Labs）
- [ ] 科学数据的授权、合规与数据许可（Data Licensing）
