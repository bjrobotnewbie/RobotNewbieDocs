# P-BFM

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/embodied-models/P-BFM/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

感知行为基础模型用于地形自适应的人形控制：运动跟踪、目标抓取、奖励推断与远程操作。

## 项目链接

- GitHub: <https://github.com/Roboparty/P-BFM>
- 项目主页: <https://roboparty.github.io/P-BFM/>

## 项目介绍
P-BFM是基于无监督强化学习（RL）的感知行为基础模型，核心用于人形机器人地形自适应控制，可实现运动跟踪、目标到达、奖励推理及遥操作功能。它将运动参考、目标身体状态与奖励函数映射至共享行为意图空间，结合深度感知与航向、速度指令，实现全身体行为对地形的自适应调整。项目支持Unitree G1、RoboParty RP1两种人形机器人，采用统一算法框架，仅通过不同配置、数据集与策略适配不同机器人。

## 主要特性
1. 基于无监督RL的通用人形控制算法，无需地形特定运动演示即可实现地形自适应；
2. 支持多类人形机器人，通过独立配置适配不同机器人的关节数量、深度感知参数等特性；
3. 集成训练、推理部署相关文档，支持ONNX格式部署，具备多进程训练、多推理入口等功能。
