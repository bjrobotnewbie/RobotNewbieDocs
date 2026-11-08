# ml-halo

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/robot-forms/mobile-manipulators/ml-halo/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

HALO: 从仿真中感知的人形运动

## 项目链接

- GitHub: <https://github.com/apple-aiml-research/ml-halo>
- 项目主页: <https://apple-aiml-research.github.io/ml-halo/>

## 项目介绍
ml-halo（HALO）是基于仿真的感知类人机器人运动项目，提供数据生成、模型训练与部署的全流程代码，核心针对Unitree G1机器人，支持仿真与真实场景下的运动控制，可实现爬行、行走、推箱等日常家居场景的运动任务。

## 主要特性
1. 模块化结构：包含数据生成（datagen）、运动生成（generator）、运动跟踪（tracker）、任务编排（orchestrator）、闭环系统（system）及资源（assets）六大核心模块，各模块提供独立文档；
2. 技术栈覆盖：数据生成基于Infinigen场景、Kimodo运动及Isaac/MuJoCo渲染；运动跟踪采用Isaac Lab训练，含PreRL、多教师蒸馏、PostRL三阶段RL训练，支持Python与C++实时部署；
3. 场景适配：支持仿真（MuJoCo）与真实机器人部署，闭环系统提供仿真/真实场景启动脚本及实时可视化工具。
