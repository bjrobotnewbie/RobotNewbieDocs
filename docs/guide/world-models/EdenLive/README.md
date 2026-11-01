# EdenLive

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/world-models/EdenLive/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

实时生成式渲染，支持任意视觉参考的交互式世界。

## 项目链接

- GitHub: <https://github.com/VAST-AI-Research/EdenLive>
- 项目主页: <https://vast-eden.ai/?p=edenlive>

## 项目介绍
EdenLive是一款实时生成渲染工具，可基于任意视觉参考生成交互式世界的渲染内容，将参考视频作为交互式程序与神经视觉合成的接口，上游程序负责维护世界状态，EdenLive根据目标首帧和文本提示渲染出细节丰富的帧。

## 主要特性
1. 实时渲染性能：在消费级GPU（如RTX 5090）上可实现24fps及以上的实时生成，支持分钟级生成，输出分辨率可达480P/720P，5B模型支持单GPU部署720P分辨率；
2. 模型与推理：开源5B和14B模型权重，支持双向推理和少步（chunk-AR）推理，提供实时流式推理代码；
3. 配套工具：包含将文本提示转为可玩粗粒度游戏的EdenGolem（v0.1）技能，以及用于体验完整提示到游戏流程的前端。
