# PyRUA-Lean

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/embodied-models/Awesome-Robot-Use-Agent/PyRUA-Lean/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

更少 Token，更优动作：GPT-6 Astra 机器人代理，成功率高 14%，但 Token 使用量减少 65%

## 项目链接

- GitHub: <https://github.com/DAGroup-PKU/PyRUA-Lean>
- 项目主页: <https://dagroup-pku.github.io/PyRUA-Lean/docs/>

## 项目介绍
PyRUA-Lean是面向机器人使用智能体的Python工具，是计算机使用智能体的机器人 counterpart，可将机器人封装为Python对象。它让智能体通过编写代码而非逐步骤工具调用完成任务，单次大语言模型（LLM）调用即可完成寻找物体、移动、抓取、检查夹爪等多步操作，相比传统工具调用智能体，能大幅减少输入token数量，降低单任务执行成本。

## 主要特性
1. 任务执行效率高：整体任务成功率达71.7%，较传统工具调用智能体提升14%，输入token减少65%，单任务执行成本降低2.2倍；
2. 基准测试表现优异：在RoboDojo基准测试中平均成功率达51.6%，远超公开排行榜最佳成绩；
3. 模型训练效果好：PyRUA-Lean Coder v0.1-4B模型经GRPO训练后，在未见过的任务实例上表现显著提升；
4. 支持离线运行：PyRUA-RSI离线版本已开源，针对RoboDojo任务预写固定Python程序，无需模型调用即可执行，在测试集上平均成功率达82.82%。
