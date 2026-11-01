# HesaiLidar_ROS_2.0

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/ros/HesaiLidar_ROS_2.0/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

## 项目链接

- GitHub: <https://github.com/HesaiTechnology/HesaiLidar_ROS_2.0>

## 项目介绍
HesaiLidar_ROS_2.0是基于HesaiLidar_SDK_2.0开发的ROS驱动，用于对接禾赛科技生产的激光雷达，可监听激光雷达的UDP数据包，解析数据并将点云帧发布到ROS话题中，支持ROS 1（Kinetic、Melodic、Noetic）与ROS 2（Dashing、Foxy、Humble、Jazzy、Lyrical）多个版本，适配Ubuntu 16.04至26.04系统。

## 主要特性
1. 支持多款禾赛激光雷达，涵盖Pandar、OT、QT、XT、AT、FT、JT系列的数十款型号；
2. 依赖Boost、yaml-cpp库，可通过rosdep或手动安装完成环境配置；
3. 提供ROS 1与ROS 2两套编译运行流程，支持catkin_make（ROS 1）与colcon build（ROS 2）编译方式。
