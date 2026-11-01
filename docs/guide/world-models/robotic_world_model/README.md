# robotic_world_model

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/world-models/robotic_world_model/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

我们的论文仓库：机器人世界模型：用于机器人鲁棒策略优化的神经网络模拟器；不确定性感知机器人世界模型使基于模型的离线强化学习在真实机器人上生效

## 项目链接

- GitHub: <https://github.com/leggedrobotics/robotic_world_model>
- 项目主页: <https://sites.google.com/view/roboticworldmodel>

## 项目介绍
本项目是基于Isaac Lab的扩展仓库，为两篇论文（《Robotic World Model: A Neural Network Simulator for Robust Policy Optimization in Robotics》与《Uncertainty-Aware Robotic World Model Makes Offline Model-Based Reinforcement Learning Work on Real Robots》）提供环境与训练流水线，核心是构建机器人世界模型（RWM）及不确定性感知版本（RWM-U），支持基于模型的强化学习（RL）方法的研发与验证。

## 主要特性
1. 支持在Isaac Lab中进行策略与神经动力学模型的联合在线训练；
2. 支持无需模拟器的离线策略训练（基于学习到的神经网络动力学）；
3. 可对比评估基于模型与无模型的策略；
4. 支持学习到的动力学模型的自回归想象rollout可视化，以及训练好的策略在Isaac Lab中的可视化；
5. 适配IsaacSim 4.5.0、Isaac Lab 2.2.1，支持Python 3.10，兼容Linux与Windows平台，采用MIT许可。
