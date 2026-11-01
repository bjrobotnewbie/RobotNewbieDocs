# kornia-slam

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/navigation/kornia-slam/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

基于 kornia-rs 构建的 Rust 实时视觉 - 惯性 SLAM

## 项目链接

- GitHub: <https://github.com/kornia/kornia-slam>
- 项目主页: <https://www.kornia.org/slam/>

## 项目介绍
kornia-slam是基于kornia-rs构建的Rust语言实现的实时视觉-惯性SLAM系统，当前为v0.1早期版本，API在小版本间可能变更。支持单目、双目及视觉-惯性SLAM模式，可处理EuRoC、Hilti、MCAP、OAK-D、UVC网络摄像头等多种数据源，具备轨迹与地图可视化、ATE/RPE评估等功能，适用于机器人定位、场景重建等需要实时SLAM的场景。

## 主要特性
- 支持单目、双目、视觉-惯性ORB SLAM，含局部光束平差（含视觉-惯性BA）
- 集成DBoW2的位置识别功能，支持带位姿图优化的回环检测
- 提供终端UI、Rerun流传输，可开展ATE/RPE评估
- 支持多种数据源输入，包括EuRoC、Hilti、MCAP、OAK-D、UVC网络摄像头
- 提供预编译二进制包（支持Linux x86_64、aarch64架构，需glibc 2.35+），也可通过Rust或Pixi从源码构建
