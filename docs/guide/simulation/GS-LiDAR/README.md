# GS-LiDAR

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/simulation/GS-LiDAR/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

[ICLR 2025] GS-LiDAR: 使用全景高斯泼溅生成逼真的 LiDAR 点云

## 项目链接

- GitHub: <https://github.com/LogosIntelligenceLab/GS-LiDAR>

## 项目介绍
GS-LiDAR是ICLR 2025收录的官方实现项目，核心功能是基于全景高斯溅射（Panoramic Gaussian Splatting）生成逼真的激光雷达（LiDAR）点云，可用于SLAM、机器人感知等相关场景。

## 主要特性
1. 基于全景高斯溅射技术，实现逼真的LiDAR点云生成；
2. 提供完整的环境搭建流程，支持通过conda配置依赖，适配CUDA环境；
3. 支持KITTI-360数据集的预处理、训练与评估流程，可处理静态和动态场景数据；
4. 提供清晰的项目目录结构说明，便于数据组织与实验管理。
