# agentic-wam

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/embodied-models/wam/agentic-wam/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

官方仓库：代理世界动作模型

## 项目链接

- GitHub: <https://github.com/ZhuoyangLiu2005/agentic-wam>

## 项目介绍
agentic-wam（AW-0）是一个智能体世界动作模型框架，由UC Berkeley、NVIDIA等机构联合开发，核心是将基于代码的规划与视频、动作预测相结合，构建统一的混合Transformer架构，用于机器人操作任务。

## 主要特性
1. 采用混合Transformer架构，将代码、未来视频、机器人动作作为耦合的生成流建模，代码专家生成参数化技能例程与控制逻辑，视频和动作专家生成未来视觉状态与低级电机指令；
2. 代码兼具双重作用：为世界模型中的多步预测与控制提供结构化支撑，同时将技能表示为可复用程序，供后续智能体执行；
3. 配套自动化整理流水线，可对机器人与人类视频轨迹标注对齐的代码，并将重复例程整合为可复用技能库；
4. 在RoboTwin 2.0及物理双臂操作任务中，相比VLA、WAM基线模型，任务性能、语言遵循度、语义推理能力与鲁棒性均有提升，实现了规划、预测与执行的有效衔接。
