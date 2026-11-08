# VLA-Precision

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/training/llm-training/VLA-Precision/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

VLA-Precision：面向高效现实世界在线视觉语言 - 动作模型学习的非对称联合自训练

## 项目链接

- GitHub: <https://github.com/scy-v/VLA-Precision>
- 项目主页: <VLA-Precision.github.io>

## 项目介绍
VLA-Precision是针对视觉语言动作（VLA）模型的高效真实世界在线强化学习（RL）框架，核心采用非对称协同引导技术，支持从遥操作演示、监督微调到在线RL后训练的全流程，最终可部署于真实机器人。项目提供完整代码库，支持UR5e/UR7e、Franka等多种机器人的遥操作与数据采集，适配LeRobot格式，可在服务器与本地机器人端部署。

## 主要特性
- 采用非对称协同引导机制，实现VLA模型的高效真实世界在线RL
- 支持多种遥操作方式：键盘、同构主从、VR、3D鼠标等，适配不同机器人型号
- 提供完整的环境部署流程，基于uv工具完成依赖安装与项目配置
- 支持真实机器人部署，覆盖从数据采集到模型训练的全链路流程
