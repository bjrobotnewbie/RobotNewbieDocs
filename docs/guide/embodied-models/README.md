# 具身智能基础模型层 (Foundation Models for Embodied AI)

面向具身智能模型、VLA/VLM、机器人基础模型、多模态策略、语言条件控制、世界动作模型或大模型驱动机器人能力的项目。

## 模型集合

### [视觉语言动作模型（VLA）](/guide/embodied-models/vla/README)

直接将视觉输入和自然语言指令映射到机器人动作序列，是当前具身智能机器人的主流范式。包含 48 个开源 VLA 模型与框架。

### [世界动作模型（WAM）](/guide/embodied-models/wam/README)

世界动作模型通过预测未来世界状态来学习物理动力学，具备更强的泛化能力和物理直觉。包含 22 个开源 WAM 项目。

### [视觉语言导航模型（VLN）](/guide/embodied-models/vln/README)

让机器人根据自然语言指令在环境中自主导航到目标位置，是具身导航的核心任务。包含 6 个开源 VLN 模型。

## 机器人基础模型

- [Being-H](/guide/embodied-models/Being-H/README) - 人本化具身基础模型系列，含 WAM 模型（H0.7）和 VLA 模型（H0.5）

## 世界动作模型与评估

- [WorldArena](/guide/embodied-models/WorldArena/README) - 评估具身世界模型感知能力与功能效用的统一基准平台

## VLA 工具与评估

- [EmbodiedBench](/guide/embodied-models/EmbodiedBench/README) - 评估多模态大语言模型作为视觉驱动具身智能体的基准测试平台

## 资源与认知架构

- [Awesome-Embodied-Robotics-and-Agent](/guide/embodied-models/Awesome-Embodied-Robotics-and-Agent/README) - 精选研究列表，专注具身机器人及结合 VLM/LLM 的智能体领域
- [awesome-embodied-vla-va-vln](/guide/embodied-models/awesome-embodied-vla-va-vln/README) - 精选研究综述，聚焦 VLA、VLN 及多模态学习方法
- [BotsTest](https://botstest.com/) - 具身智能资源目录，按任务查找机器人模型、数据集和评测基准，并查看带来源链接的本体规格。

## 分类说明

| 分类 | 核心思想 | 优势 |
|------|---------|------|
| **VLA** | (图像, 语言) -> 动作 直接映射 | 架构简洁，推理速度快 |
| **WAM** | 学习预测未来世界状态，泛化能力更强 | 具备物理直觉，零样本泛化能力强 |
| **VLN** | 语言导航，根据指令找到目标位置 | 长期导航任务，具身导航核心 |

- [awesome-spatial-intelligence（🌐 锻造空间智能：面向自主系统的多模态数…）](/guide/embodied-models/awesome-spatial-intelligence/README)

- [RoboCrew（🦾借助LLM智能体让你的机器人实现自主化…）](/guide/embodied-models/RoboCrew/README)

- [VLM-R1（使用强化VLM解决视觉理解问题）](/guide/embodied-models/VLM-R1/README)

- [Awesome-LLM-Robotics（一份将大语言/多模态模型用于机器人学/R…）](/guide/embodied-models/Awesome-LLM-Robotics/README)

- [rai（RAI 是一个面向物理人工智能机器人的厂…）](/guide/embodied-models/rai/README)

- [embodied-claude（为Claude赋予具身性的MCP集群）](/guide/embodied-models/embodied-claude/README)

- [Book-of-MLM（《多模态大模型：新一代人工智能技术范式》…）](/guide/embodied-models/Book-of-MLM/README)

- [minimal-embodiment（一个为大语言模型提供带有自我感知环路的闭…）](/guide/embodied-models/minimal-embodiment/README)

- [ScaleBFM（《Scaling Behavior Fo…）](/guide/embodied-models/ScaleBFM/README)

- [Vision-OPD（Vision-OPD 是一种区域到全球的…）](/guide/embodied-models/Vision-OPD/README)

- [Dispider（[CVPR 2025] Dispider…）](/guide/embodied-models/Dispider/README)

- [dive-into-embodied-ai（Build an embodied in…）](/guide/embodied-models/dive-into-embodied-ai/README)

- [llm-as-a-verifier（LLM-as-a-Verifier 是一…）](/guide/embodied-models/llm-as-a-verifier/README)

- [awesome-vla-wam（一份精选的视觉 - 语言 - 动作（VL…）](/guide/embodied-models/awesome-vla-wam/README)

- [Vision-Language-Models-Overview（最前端集合与视觉 - 语言模型论文及模型…）](/guide/embodied-models/Vision-Language-Models-Overview/README)

- [RoboClaw（RoboClaw 是一个具身人工智能助手…）](/guide/embodied-models/RoboClaw/README)

- [Awesome-Embodied-AI-Safety（具身AI中的安全性：风险、攻击与防御综述…）](/guide/embodied-models/Awesome-Embodied-AI-Safety/README)

- [VLX-Seek（VLX-Seek 是一款原生视觉语言模型…）](/guide/embodied-models/VLX-Seek/README)

- [awesome-embodied-rsi（Embodied 递归自我改进（Embo…）](/guide/embodied-models/awesome-embodied-rsi/README)

- [LocalAI（LocalAI 是开源 AI 引擎。可在…）](/guide/embodied-models/LocalAI/README)

- [Embodied-AI-Daily（📚本仓库收集arxiv上与VLN、VLA…）](/guide/embodied-models/Embodied-AI-Daily/README)

- [Omni-Interaction-Agent（开源端到端全向交互代理，支持自然全双工语…）](/guide/embodied-models/Omni-Interaction-Agent/README)

- [Foundation-Models-Framework-Lab（一个用于基于Apple Foundati…）](/guide/embodied-models/Foundation-Models-Framework-Lab/README)

- [Awesome-Robot-Use-Agent（机器人使用代理的精选论文、研究博客、开源…）](/guide/embodied-models/Awesome-Robot-Use-Agent/README)

- [Awesome-RL-for-LRMs（大推理模型的强化学习综述）](/guide/embodied-models/Awesome-RL-for-LRMs/README)

- [Embodied-AI-Guide（[Lumina 具身智能社区] 具身智能…）](/guide/embodied-models/Embodied-AI-Guide/README)

- [Awesome-Foundation-Models（用于视觉和语言任务的精选基础模型列表）](/guide/embodied-models/Awesome-Foundation-Models/README)

- [cs249r_book（机器学习系统：基础、扩展、代理式 AI …）](/guide/embodied-models/cs249r_book/README)

- [Semantic-Framework（InsightOS Semantic 是…）](/guide/embodied-models/Semantic-Framework/README)

- [awesome-coding-agents-for-robot-learning（机器人学习的编码代理研究地图）](/guide/embodied-models/awesome-coding-agents-for-robot-learning/README)

- [system1-agents（系统 1 决策模型（Jev、Laya、C…）](/guide/embodied-models/system1-agents/README)

- [Spotter（官方代码库：让具身模型引领，让视觉语言模…）](/guide/embodied-models/Spotter/README)

- [embodied-jev（EmbodiedJev：配备 MiniC…）](/guide/embodied-models/embodied-jev/README)

- [GameScaling（游戏中的缩放：具身代理在多样化虚拟世界中…）](/guide/embodied-models/GameScaling/README)

- [awesome-robots-icl（“机器人内语境学习：方法与应用”的配套仓…）](/guide/embodied-models/awesome-robots-icl/README)

- [P-BFM（感知行为基础模型用于地形自适应的人形控制…）](/guide/embodied-models/P-BFM/README)
