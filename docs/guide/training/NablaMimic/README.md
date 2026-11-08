# NablaMimic

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/training/NablaMimic/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

高效人形控制：可微分仿真

## 项目链接

- GitHub: <https://github.com/sailab-ai/NablaMimic>
- 项目主页: <https://sailab.ai/nablamimic/>

## 项目介绍
NablaMimic（∇Mimic）是基于可微仿真的超高效人形机器人控制项目，核心是通过对精确可微仿真器进行反向传播训练策略，实现对LAFAN1运动数据集的快速跟踪，无需学习世界模型，策略梯度直接来自仿真器本身。

## 主要特性
1. **训练速度极快**：在单张RTX PRO 6000 GPU上仅需8分钟即可完成策略训练，针对LAFAN1数据集（40个片段、2.45小时运动数据），训练2.9小时即可达到0.91的归一化回报，远超PPO等传统方法的效率。
2. **采用精确梯度机制**：利用仿真器自身的梯度，无需额外学习世界模型，解决了SHAC等一阶方法的失效问题。
3. **部署便捷**：仅需单GPU、一条命令即可运行，基于NablaEngine（Unitree G1专用可微仿真引擎）或MuJoCo Warf实现。
