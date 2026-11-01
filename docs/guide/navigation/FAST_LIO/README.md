# FAST_LIO

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/navigation/FAST_LIO/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

一个计算高效且鲁棒的激光雷达 - 惯性里程计（LIO）包

## 项目链接

- GitHub: <https://github.com/hku-mars/FAST_LIO>

## 项目介绍
FAST-LIO是一款计算高效、鲁棒性强的激光雷达-惯性里程计（LIO）包，基于ROS开发，采用紧耦合迭代扩展卡尔曼滤波器融合激光雷达特征点与IMU数据，可在高速运动、噪声干扰或存在退化的杂乱环境中实现可靠导航。该项目还衍生出FAST-LIO 2.0版本，具备增量建图、直接里程计算法等特性，相关应用涵盖SLAM、机器人控制与规划等领域，可作为前端模块集成到激光雷达-惯性-视觉融合系统中，也可用于无人机、无人车的轨迹跟踪与避障等场景。

## 主要特性
1. 采用快速迭代卡尔曼滤波器进行里程计优化，计算效率高；
2. 多数稳定环境下可自动完成初始化；
3. 并行KD-Tree搜索降低计算量；
4. 2.0版本新增基于ikd-Tree的增量建图，支持超100Hz的激光雷达帧率；
5. 支持原始激光雷达点的直接里程计算法，可禁用特征提取以提升精度。
