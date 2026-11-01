# foothold-prediction-model

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/training/isaaclab/foothold-prediction-model/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

代码：Watch Your Step：人类行走的预测感知，训练带有足位预测模型的人形机器人。

## 项目链接

- GitHub: <https://github.com/leggedrobotics/foothold-prediction-model>
- 项目主页: <https://leggedrobotics.github.io/watch-your-step/>

## 项目介绍
本项目是论文《Watch Your Step: Anticipated Perception for Humanoid Locomotion》的配套代码，用于基于 foothold prediction model（FPM）训练人形机器人的感知式 locomotion 能力，支持在 Isaac Lab 环境中对 Unitree G1 机器人进行训练与评估。核心是通过 FPM 预测未来两步落脚点，结合 proprioception 和速度指令，让机器人仅观测落脚点周围的 7×7 高程图，实现 FPM 与策略的联合训练，训练后的策略可零迁移到真实机器人。

## 主要特性
1. 采用 PPO 算法训练人形机器人 locomotion 策略，支持 Isaac Sim 5.1、Isaac Lab 2.3.0 及 rsl-rl-lib==3.3.0 环境
2. 内置 FPM 模型，可生成落脚点标签、训练调度及 refitting 逻辑
3. 提供多样化地形配置（训练、 locomotion 验证、走廊验证地形）
4. 包含完整脚本支持训练、仿真运行、 locomotion 验证、走廊验证及落脚点预测验证
5. 附带预训练策略与 FPM 模型，可直接使用 demo 目录资源
