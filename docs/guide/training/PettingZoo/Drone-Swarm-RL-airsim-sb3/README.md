# Drone-Swarm-RL-airsim-sb3

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/training/PettingZoo/Drone-Swarm-RL-airsim-sb3/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

使用 StableBaselines3、PettingZoo、AirSim 和 UE4 训练无人机集群

## 项目链接

- GitHub: <https://github.com/Lauqz/Drone-Swarm-RL-airsim-sb3>

## 项目介绍
本项目是基于UE4、AirSim、Stable-Baselines3、PettingZoo和SuperSuit的无人机集群强化学习训练代码，为日本筑波AIST的学位论文成果，包含单无人机与无人机集群两种训练实现，代码存放于`airsim`目录，需配合AirSim与UE4使用，仅在Windows系统开发测试。

## 主要特性
1. 单智能体训练：基于PPO算法，使用StableBaseline3与Gymnasium训练单无人机；
2. 多智能体训练：基于PPO算法，通过修改SuperSuit库支持多智能体的`Dict`观测（含RGB相机与位置数据）；
3. 提供完整项目结构，含单/多智能体的Conda环境配置、AirSim参数设置及相关补丁说明。
