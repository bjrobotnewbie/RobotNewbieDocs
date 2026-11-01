# rbot

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/simulation/gz-sim/rbot/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

ROS 2 Jazzy 与 Gazebo Harmonic 的开源端到端自主移动机器人仿真堆栈

## 项目链接

- GitHub: <https://github.com/rlxai/rbot>
- 项目主页: <https://youtu.be/B-d64c-2Mw0>

## 项目介绍
rbot是一款面向ROS 2 Jazzy与Gazebo Harmonic的开源自主移动机器人（AMR）仿真栈，以仿真为核心设计，整合了机器人描述、Gazebo仿真、ros2_control、遥操作、传感器仿真、定位、建图及Nav2导航等功能，为ROS用户、学生及机器人团队提供可直接运行、查看与适配的实用AMR基线方案，采用Docker优先工作流，支持Ubuntu 24.04系统，当前以Gazebo Harmonic为官方支持的仿真器，预留了Isaac Sim集成的脚手架。

## 主要特性
- 仿真：提供Gazebo Harmonic演示与基准世界、URDF/Xacro机器人描述、生成网格及可配置启动参数
- 控制与遥操作：支持ros2_control、差速驱动控制器、手柄/键盘遥操作及便捷软件停止服务
- 传感器与感知：集成2D激光雷达、IMU、深度相机、立体相机、GPS及可选3D激光雷达桥接路径
- 建图与定位：搭载SLAM Toolbox、AMCL、EKF，支持保存地图工作流及示例地图
- 导航：包含Nav2启动文件、MPPI控制器、SMAC Hybrid-A*规划器、行为树及简单动作客户端
- 开发工作流：提供Docker、Docker Compose、VS Code Dev Container、原生Ubuntu 24.04部署、CI及测试支持
- 开源协议：采用Apache 2.0许可
