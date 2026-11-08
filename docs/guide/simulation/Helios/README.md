# Helios

开源植物及其环境的 3D 模拟：功能 - 结构植物建模 (FSPM)、动态植物模型、光线追踪辐射、光合作用、气孔导度、能量平衡/蒸散发、合成自动标注 LiDAR 和相机影像，以及植物数字孪生。C++ 语言，配备 Python API (PyHelios)。

## 项目链接

- GitHub: <https://github.com/PlantSimulationLab/Helios>
- 项目主页: <https://plantsimulationlab.github.io/Helios/>

## 项目介绍
Helios是一款开源的3D植物及其环境仿真框架，采用C++开发并提供Python API（PyHelios），可用于构建虚拟植物、冠层及景观，模拟植物从单叶到整片田地的光拦截、光合作用、蒸腾作用、热量交换等生理过程，以及传感器成像效果，支持植物数字孪生相关研究。

## 主要特性
1. 支持功能-结构植物建模（FSPM）与动态植物模型，可通过程序式模型生成植物；
2. 集成光线追踪辐射模型，提供Vulkan（跨平台，支持NVIDIA/AMD/Intel/Apple GPU）与OptiX（NVIDIA CUDA GPU，计算更快）两种后端；
3. 可生成带自动标注的合成LiDAR与相机图像，适配植物数字孪生需求；
4. 跨平台兼容Linux、MacOS、Windows，多数插件无需NVIDIA GPU，仅部分插件（机载LiDAR、体素相交、风模拟）需CUDA；
5. 提供Python API（PyHelios），配套教程文档，便于快速上手。
