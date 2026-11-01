# SAFE

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/embodied-models/vla/SAFE/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

这是 "SAFE：视觉 - 语言 - 动作模型的多任务失败检测"（NeurIPS 2025）的官方仓库。

## 项目链接

- GitHub: <https://github.com/vla-safe/SAFE>
- 项目主页: <https://vla-safe.github.io/>

## 项目介绍
本项目是NeurIPS 2025论文《SAFE: Multitask Failure Detection for Vision-Language-Action Models》的官方代码库，核心是针对视觉-语言-动作（VLA）模型的多任务故障检测问题，提供SAFE故障检测器的实现，支持对未见过的任务进行零样本故障检测，达到了当前最优性能。项目配套提供VLA模型在模拟环境及真实机器人（Franka、WidowX）上生成的rollout数据，可用于复现实验。

## 主要特性
1. 支持VLA模型的多任务故障检测，具备零样本检测未见过任务故障的能力；
2. 提供适配OpenVLA、openpi、open-pi-zero等主流VLA模型的rollout生成方案；
3. 提供预采集的模拟环境rollout数据集，可直接用于实验复现，无需手动生成；
4. 支持在LIBERO、SimplerEnv等基准及真实机器人场景下的故障检测验证。
