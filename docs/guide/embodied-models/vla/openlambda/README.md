# openlambda

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/embodied-models/vla/openlambda/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

λ_0: 用于人形机器人局部操作的人体自举数据的大规模开放世界缩放

## 项目链接

- GitHub: <https://github.com/LambdaHumanoid/openlambda>
- 项目主页: <https://lambdahumanoid.github.io/>

## 项目介绍
openlambda是面向通用人形机器人学习的开源项目，核心是λ₀模型，旨在通过扩展开放世界的人类自我中心数据，实现人形机器人的全身移动操作（loco-manipulation）能力，从日常人类经验中学习人形机器人的智能行为。项目已开源λ₀训练代码、人类数据采集、运动对齐及相关示例，支持Unitree G1的真实机器人演示数据采集，相关论文已发布于arXiv并被Hugging Face收录。

## 主要特性
1. 聚焦人形机器人的loco-manipulation任务，依托开放世界人类自我中心数据构建模型；
2. 提供完整工具链，涵盖数据采集、运动对齐及训练流程；
3. 包含预训练模型检查点（Stage II）及HumanVerse数据查看工具；
4. 支持Python 3.11/3.12，采用Apache 2.0开源协议，可复现实机演示场景。
