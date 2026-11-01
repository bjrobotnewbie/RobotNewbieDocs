# far_planner

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/planning/motion-planning/far_planner/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

快速可尝试路线规划器：已知与未知环境导航

## 项目链接

- GitHub: <https://github.com/MichaelFYang/far_planner>

## 项目介绍
far_planner是一款面向已知与未知环境导航的快速可尝试路径规划器，采用动态更新的可见性图实现快速重规划，通过多边形建模环境，在导航过程中构建全局可见性图。该项目已在Ubuntu 22.04（ROS2 Humble）、Ubuntu 24.04（ROS2 Jazzy）环境中完成测试，曾被CMU-OSU团队用于DARPA地下挑战赛事，助力团队在路易斯维尔巨型洞穴赛事中探索28个区域中的26个，获“探索最多区域奖”。

## 主要特性
1. 支持已知环境（基于先验地图规划路径）与未知环境（基于导航中观测的环境尝试多条路径引导至目标）；
2. 可处理动态障碍物，自动断开被遮挡的可见性边，恢复可见性后重新连接；
3. 采用双CPU线程架构，可见性图动态更新线程仅占用约20%资源，路径搜索耗时≤3ms（基于i7设备评估）；
4. 适配ROS2环境，可通过指定分支编译运行，集成于自主探索开发环境。
