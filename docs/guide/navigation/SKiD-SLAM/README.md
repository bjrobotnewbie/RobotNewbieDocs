# SKiD-SLAM

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/navigation/SKiD-SLAM/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

SOTA 分布式激光雷达 SLAM @ IEEE T-FR'26

## 项目链接

- GitHub: <https://github.com/sparolab/SKiD-SLAM>
- 项目主页: <https://sparolab.github.io/research/skid_slam/>

## 项目介绍
SKiD-SLAM是发表于IEEE T-FR'26的SOTA分布式多机器人LiDAR SLAM方案，专为行星探测任务设计，支持现场部署。该方案基于ROS Noetic、ROS2 Humble开发，提供Docker部署支持，配套公开多机器人数据集（Majang、行星模拟数据集）。核心逻辑为各机器人独立建图，识别彼此后自动合并地图，适用于多机器人协同的未知环境建图与定位场景。

## 主要特性
1. 分布式架构：各机器人独立运行LiDAR惯性里程计，无需集中式计算
2. 轻量数据交互：通过SOLiD描述符实现机器人间的位置识别，通信开销低
3. 鲁棒配准：采用KISS-Matcher与small_gicp组成的粗到精配准流程，结合PCM异常值剔除算法保证匹配精度
4. 全局地图优化：对机器人间位姿变换进行优化，将各机器人地图统一到公共坐标系下
