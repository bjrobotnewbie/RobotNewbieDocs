# DRL-robot-navigation-IR-SIM

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/training/DRL-robot-navigation-IR-SIM/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

基于深度强化学习的移动机器人导航：在 IR-SIM 仿真环境中，使用 DRL（SAC、TD3、PPO、DDPG）神经网络，使机器人能够学习在随机目标点导航的同时避开障碍物。

## 项目链接

- GitHub: <https://github.com/reiniscimurs/DRL-robot-navigation-IR-SIM>
- 项目主页: <https://deepwiki.com/reiniscimurs/DRL-robot-navigation-IR-SIM>

## 项目介绍
本项目是基于深度强化学习（DRL）的移动机器人导航仿真实现，适配IR-SIM轻量级机器人仿真环境。项目利用2D激光传感器数据与目标点信息，让机器人自主学习在仿真环境中导航至随机目标点并规避障碍物，支持多种DRL算法模型。

## 主要特性
1. 支持SAC、TD3、PPO、DDPG等主流DRL算法，还提供CNNTD3（带1D CNN激光状态编码的TD3）、RCPG（添加循环层的CNNTD3）等扩展模型；
2. 基于IR-SIM仿真环境，可通过Poetry管理依赖，提供模型训练脚本（`robot_nav/rl_train.py`），支持用TensorBoard监控训练过程；
3. 集成PythonRobotics的机器人路径规划算法，可用于仿真场景的导航任务开发。
