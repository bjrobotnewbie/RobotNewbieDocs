# SimpleMemVLA

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/embodied-models/vla/SimpleMemVLA/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

原生视频内存用于视觉 - 语言 - 动作模型，利用带时间戳的视觉历史和精确流式推理以实现长时程机器人操作。

## 项目链接

- GitHub: <https://github.com/OpenBMB/SimpleMemVLA>
- 项目主页: <https://arxiv.org/abs/2609.05533>

## 项目介绍
SimpleMemVLA是一款面向视觉-语言-动作模型（VLA）的原生视频记忆组件，核心功能是为长 horizon 机器人操纵任务提供带时间戳的视觉历史记录与精确流式推理能力，可适配真实双机械臂的操作场景，已在Cover Blocks、Put Back Block等机器人任务中完成验证，相关成果已发布于arXiv，提供Hugging Face与ModelScope的模型及数据支持，采用MIT许可协议。

## 主要特性
1. 原生视频记忆设计，支持带时间戳的视觉历史存储
2. 适配长 horizon 机器人操纵任务的精确流式推理
3. 针对真实双机械臂场景优化，已在多类机器人操作任务中验证有效
4. 提供公开的模型权重与数据集，便于复现与二次开发
