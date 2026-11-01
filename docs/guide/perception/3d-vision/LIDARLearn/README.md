# LIDARLearn

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/perception/3d-vision/LIDARLearn/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

LIDARLearn: 一种统一的深度学习库，用于 3D 点云分类、分割及自监督表示学习

## 项目链接

- GitHub: <https://github.com/said-ohamouddou/LIDARLearn>
- 项目主页: <https://arxiv.org/abs/2604.10780>

## 项目介绍
LIDARLearn是一个基于PyTorch的3D点云深度学习统一库，核心功能涵盖3D点云分类、分割、自监督表征学习，支持参数高效微调、小样本学习等场景，可用于各类3D点云数据的基准测试与模型开发，适配Python 3.11、PyTorch 2.4.1环境，提供一键生成学术级报告的流水线，还支持在Colab上快速试用。

## 主要特性
- 覆盖范围广：包含56种模型配置，涵盖29种监督骨干网络、7种自监督预训练方法、5种参数高效微调策略，可与4种自监督学习骨干网络组合使用
- 数据适配丰富：支持通用3D数据（ModelNet40、ShapeNet系列）、室内3D扫描（S3DIS）、地面激光扫描（STPCTLS）、航空激光雷达（HELIALS）等多类点云数据
- 工程化完善：采用基于注册表的框架、YAML驱动配置、标准化运行器，附带2200+项测试的pytest套件，支持自动生成LaTeX/CSV格式的训练报告
