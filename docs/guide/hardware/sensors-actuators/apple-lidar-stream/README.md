# apple-lidar-stream

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/hardware/sensors-actuators/apple-lidar-stream/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

使用 open3d 流式处理 Apple LiDAR（iPad/iPhone）数据

## 项目链接

- GitHub: <https://github.com/kentaroy47/apple-lidar-stream>

## 项目介绍
apple-lidar-stream是一款用于流式传输并可视化Apple设备（iPad Pro/iPhone Pro）LiDAR数据的工具，可通过open3d实现点云可视化，支持两种数据传输方案：付费的Record3D方案（USB有线连接，持续流式传输），以及免费的NeRFCapture方案（Wi-Fi连接，按需发送单帧数据）。

## 主要特性
1. 支持两种Apple LiDAR数据传输方式，适配不同使用需求；
2. 基于open3d实现点云可视化，可直接查看LiDAR数据效果；
3. NeRFCapture方案采用CycloneDDS协议，支持Wi-Fi无线传输，且为开源免费；
4. 提供连接故障排查方案，可通过指定网络接口、设备IP等方式解决连接问题。
