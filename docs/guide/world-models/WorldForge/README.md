# WorldForge

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/world-models/WorldForge/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

[CVPR 2026 亮点🎉] WorldForge 与 WorldForge v2

## 项目链接

- GitHub: <https://github.com/Westlake-AGI-Lab/WorldForge>
- 项目主页: <https://worldforge-agi.github.io>

## 项目介绍
WorldForge是CVPR 2026的Highlight项目，包含V1和V2两个版本，核心是基于预训练视频扩散模型的3D/4D生成框架，可实现零样本相机控制，无需额外训练即可生成可控的3D场景与动态4D重渲染效果。项目已发布论文、代码及模型权重，支持VGGT 3D变形、DepthCrafter 4D变形，兼容Wan2.1、LongCat-Video推理，提供项目页面与Hugging Face资源。

## 主要特性
- V1为训练-free框架，通过推理时的IRR、FLF、DSG三种机制，实现轨迹对齐引导与视觉保真的平衡，支持精确轨迹控制与 photorealistic 内容生成
- V2聚焦视频扩散模型中的相机轨迹对齐，新增V-Cache与轨迹LoRA技术，进一步优化生成效果
- 覆盖3D静态场景生成与4D动态场景重渲染，适配多种视频模型推理场景
