# TeleoPro

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/data/data-collection/TeleoPro/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

远程操作：像专家一样，任何输入设备，任何机械臂

## 项目链接

- GitHub: <https://github.com/sdua078/TeleoPro>

## 项目介绍
TeleoPro是一款面向机械臂的远程操作工具，核心功能是将任意输入设备的运动映射为机械臂末端的笛卡尔目标位姿，支持与ROS 2集成，可适配Universal Robots UR5e等机械臂，适用于需要远程操控机械臂的场景。

## 主要特性
- 支持多种输入设备：包括位姿类设备（XR头显、动作捕捉设备）和速度类设备（SpaceMouse、摇杆、键盘）
- 具备离合控制功能：可切换跟随/保持状态，目标位姿不会突变
- 提供灵活的参数配置：支持方向映射、运动缩放、速度限制、工作空间限制、轴锁定
- 提供双版本包：`teleopro_core`可在任意Python环境运行，`teleopro_ros`为ROS 2封装包，基于前者实现，配置简单

注意：仅支持笛卡尔控制，需搭配笛卡尔控制器或IK算法执行，使用真实机器人时需注意安全操作。
