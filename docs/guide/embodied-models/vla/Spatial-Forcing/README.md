# Spatial-Forcing

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/embodied-models/vla/Spatial-Forcing/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

我们提出的串行空间智能机器人基础模型（SLA & Spatial Forcing，ICLR2026）的官方实现。

## 项目链接

- GitHub: <https://github.com/OpenHelix-Team/Spatial-Forcing>
- 项目主页: <https://embodiedsla.github.io/>

## 项目介绍
Spatial-Forcing是空间智能机器人基础模型系列的官方实现，包含SLA（空间-语言-动作模型）与Spatial Forcing（SF）两项核心成果，其中Spatial Forcing已被ICLR 2026接收。项目代码基于Pi_0开发，支持在真实场景中使用，相关成果已在ArXiv发布，同时提供项目主页与HuggingFace模型集合。

## 主要特性
1. **通用性**：SF是即插即用的3D微调策略，仅需30行代码修改即可无缝集成至任意VLA训练流程，附带OpenVLA、Pi0的实现及适配其他VLA模型的快速入门指南，可显著提升空间推理与操作能力。
2. **性能优异**：在LIBERO、RoboTwin基准测试中达到SOTA效果，真实复杂空间结构场景下任务成功率最高提升50%。
3. **训练高效**：在LIBERO-Long上仅需3%训练步骤或5%训练数据即可达到66%成功率，仅20个演示样本即可实现良好的真实场景性能。
