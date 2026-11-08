# Zooming-without-Zooming

[ICML 2026] ZwZ 模型家族：SOTA 细粒度感知性能；ZoomBench：一套全新的挑战性感知基准

## 项目链接

- GitHub: <https://github.com/inclusionAI/Zooming-without-Zooming>

## 项目介绍
本项目是ICML 2026论文《Zooming without Zooming: Region-to-Image Distillation for Fine-Grained Multimodal Perception》的开源实现，包含ZwZ模型系列与ZoomBench基准。针对现有细粒度感知方法因推理时反复调用工具、重新编码视觉信息导致延迟高的问题，提出Region-to-Image Distillation（R2I）技术，将推理时的“缩放”操作转化为训练时的基础操作，让学生模型仅需一次前向传播即可完成细粒度感知，无需工具调用。项目已发布ZwZ v2版本，提供对应模型、训练数据集及基准测试集。

## 主要特性
1. 模型性能优异：ZwZ系列模型（4/7/8B）在开源多模态感知基准中达到SOTA性能；
2. 推理效率高：仅需一次前向传播，消除推理时工具调用的开销；
3. 配套基准完善：发布ZoomBench，包含845个VQA数据，覆盖6个细粒度感知维度，配套双视图协议可量化全局-区域“缩放差距”。
