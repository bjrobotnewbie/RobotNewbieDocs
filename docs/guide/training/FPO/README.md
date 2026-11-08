# FPO

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/training/FPO/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

官方代码："Vision-Language-Action 模型中的流匹配策略强化微调"（ICRA 2026）：Flow Policy Optimization for pi0

## 项目链接

- GitHub: <https://github.com/tuotuoLyu/FPO>
- 项目主页: <https://arxiv.org/abs/2510.09976>

## 项目介绍
本项目是ICRA 2026论文《Reinforcement Fine-Tuning of Flow-Matching Policies for Vision-Language-Action Models》的官方代码，提出了Flow Policy Optimization（FPO）方法，用于对视觉-语言-动作模型（VLA）的流匹配策略pi0进行在线强化微调，采用PPO风格的截断更新方式，通过条件流匹配（CFM）损失的逐样本变化构建似然比，替代了难以计算的似然比。

## 主要特性
- 采用无似然比机制：针对每个存储的状态-动作对，通过标准化CFM损失差值并映射得到似然比，无需计算ODE似然或雅可比迹，简化了PPO风格的更新流程。
- 适配pi0策略：针对pi0的冻结解码机制，通过缓存rollout过程中的CFM损失，结合当前策略的损失差值与Q集成优势，实现策略的截断代理步更新。
- 技术栈：基于Python 3.11、JAX 0.5.0开发，支持在线策略优化，适用于机器人相关的VLA任务场景。
