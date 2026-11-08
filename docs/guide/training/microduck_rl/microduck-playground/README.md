# microduck-playground

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/training/microduck_rl/microduck-playground/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

可复现的 Microduck RL 实验、策略、仿真资产及硬件附加包

## 项目链接

- GitHub: <https://github.com/Vottivott/microduck-playground>

## 项目介绍
microduck-playground是针对Pollen Robotics的Microduck机器人的可复现强化学习（RL）实验平台，包含策略、仿真资源、可打印硬件配件，是`pollen-robotics/microduck_rl`的独立实验延续项目，非官方发布。项目提供自泵秋千、盲篮球平衡、快速奔跑等RL实验，支持仿真与硬件适配，相关策略以ONNX格式托管于Hugging Face。

## 主要特性
1. 提供多类RL实验：自泵秋千（可达到173.20°摆幅）、盲篮球平衡（LSTM策略，60秒存活达97.01%）、快速奔跑等；
2. 包含仿真资源、运行时适配器及可打印硬件配件；
3. 策略以ONNX格式存储，支持Hugging Face托管与LSTM运行时集成；
4. 实验可复现，保留原始项目历史与属性，支持上游项目作为Git远程添加以贡献代码。
