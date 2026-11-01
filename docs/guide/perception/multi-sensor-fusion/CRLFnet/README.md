# CRLFnet

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/perception/multi-sensor-fusion/CRLFnet/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

ROS 仿真中的实时相机 - 雷达 - 激光雷达融合检测

## 项目链接

- GitHub: <https://github.com/OrangeSodahub/CRLFnet>

## 项目介绍
CRLFnet是一款基于ROS的实时相机-雷达-激光雷达融合检测项目，适用于仿真场景，当前处于实验阶段。项目可在Ubuntu20.04 + ROS Noetic + Python3.x环境下运行，也支持通过Docker部署，依赖OpenPCDet、ros_numpy等工具包，需配置相机标定参数与相关模型权重。

## 主要特性
1. 实现雷达与相机的实时融合检测，集成卡尔曼滤波器处理雷达数据；
2. 支持三种运行模式（normal、off-yolo、from-save），其中off-yolo与from-save模式可单独运行YOLO以提升帧率；
3. 提供车辆轨迹图像保存功能；
4. 支持GPU加速，可通过配置文件开启CUDA使用。
