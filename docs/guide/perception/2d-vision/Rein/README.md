# Rein

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/perception/2d-vision/Rein/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

[CVPR 2024] 官方实现：<Stronger, Fewer, & Superior: 利用视觉基础模型实现域泛化语义分割>

## 项目链接

- GitHub: <https://github.com/w1oves/Rein>
- 项目主页: <https://zxwei.site/rein>

## 项目介绍
Rein是CVPR 2024论文《Stronger, Fewer, & Superior: Harnessing Vision Foundation Models for Domain Generalized Semantic Segmentation》的官方实现，是一种高效鲁棒的微调方法，旨在利用视觉基础模型（Vision Foundation Models, VFMs）解决域泛化语义分割（Domain Generalized Semantic Segmentation, DGSS）问题。

## 主要特性
1. 性能优异：在Cityscapes→ACDC、GTAV→Cityscapes+Mapillary+BDD100K等任务上达到SOTA水平，仅用合成数据在Cityscapes验证集取得78.4% mIoU，仅用Cityscapes训练集在ACDC测试集取得77.6%平均mIoU；
2. 泛化能力强：经Cityscapes训练后可泛化至夜间、雾天、雨天等未见驾驶场景；
3. 配套升级：Rein++（TPAMI 2026）已开放首批6个检查点与推理评估代码，剩余检查点及训练代码将逐步发布。
