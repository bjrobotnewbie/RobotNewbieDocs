# fiducials

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/navigation/fiducials/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

SLAM  fiducial markers

## 项目链接

- GitHub: <https://github.com/UbiquityRobotics/fiducials>

## 项目介绍
本项目fiducials是基于 fiducial markers（基准标记，类似二维码）的SLAM系统，支持天花板或地面部署的标记，用于机器人定位与建图。系统通过构建天花板基准标记地图实现机器人位姿识别，也可将标记部署在地面，作为EZ-Map、Conveyorbot的额外定位数据源。

## 主要特性
1. 支持天花板基准标记方案：指定单个标记位置后，通过同帧标记对观测构建地图，机器人可基于标记相对位置确定自身位姿
2. 支持地面基准标记方案：将标记部署于地面、相机朝下使用，可作为辅助定位数据源
3. 适配ROS生态（隐含SLAM相关应用场景），为机器人提供可靠的定位建图补充方案
