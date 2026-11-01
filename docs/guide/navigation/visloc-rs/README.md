# visloc-rs

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/navigation/visloc-rs/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

结构光 (SfM)、多视图立体视觉 (MVS)、视觉惯性 SLAM、3D 高斯泼溅以及基于地图的定位，均在 Rust 中实现

## 项目链接

- GitHub: <https://github.com/rsasaki0109/visloc-rs>
- 项目主页: <https://rsasaki0109.github.io/visloc-rs/>

## 项目介绍
visloc-rs是一个用纯Rust实现的计算机视觉与空间定位工具集，支持SfM（运动恢复结构）、视觉惯性SLAM、3D Gaussian Splatting以及基于地图的定位功能，无需强制依赖机器学习运行时，兼容Rust 1.88+版本，采用MIT/Apache-2.0双许可证。

## 主要特性
1. 视觉惯性SLAM性能优异：在LaMAria数据集测试中，其视觉惯性里程计的LaMAria评分达50.0，优于OpenVINS和Basalt等同类工具
2. 支持多场景定位：可在单目+IMU配置下实现KITTI数据集的目标测距、速度估算与轨迹跟踪，视觉惯性方案能稳定贴合真实轨迹
3. 核心功能全栈覆盖：整合SfM、MVS、视觉惯性SLAM、3D高斯溅射、地图定位等核心视觉定位能力，且实现为纯Rust代码，无强制ML runtime依赖
