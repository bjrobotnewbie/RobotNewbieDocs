# HumanoidArena

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/simulation/IsaacLab/HumanoidArena/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

官方仓库：HumanoidArena：用于评估基于 egocentric 的层级全身学习的基准

## 项目链接

- GitHub: <https://github.com/William-wAng618/HumanoidArena>
- 项目主页: <https://humanoidarena.github.io/>

## 项目介绍
本项目为HumanoidArena官方仓库，提供基于TWIST2与XRobot PICO头显的遥操作指南，支持在IsaacLab仿真环境中实现机器人全身遥操作，核心是通过头显采集人体姿态数据，经解算后驱动仿真机器人完成动作。

## 主要特性
1. 采用分层架构实现全身遥操作：通过XRobotToolkit接收头显姿态数据，TWIST2完成姿态解算并通过Redis发布动作，IsaacLab仿真接收动作并驱动机器人
2. 提供清晰的三步使用流程：启动XRobotToolkit、运行TWIST2遥操作脚本、启动IsaacLab仿真
3. 支持人体高度参数自定义调整，可修正头显高度估计误差，确保遥操作精度
4. 依赖IsaacLab、TWIST2等组件，需提前完成对应安装配置

使用场景为机器人仿真遥操作测试、全身运动控制算法验证等相关研究与开发场景。
