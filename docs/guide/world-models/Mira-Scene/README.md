# Mira-Scene

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/world-models/Mira-Scene/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

Mira-Scene：生成式 3D 场景重建的像素对齐布局

## 项目链接

- GitHub: <https://github.com/VAST-AI-Research/Mira-Scene>
- 项目主页: <https://sunyangtian.github.io/Mira-Scene-web/>

## 项目介绍
Mira-Scene是一款生成式3D场景重建工具，可基于单张图像重建出可编辑的3D场景。其核心优势在于能恢复密集的像素级对应关系，确保重建场景与输入图像的布局、几何、尺度保持一致，解决了现有生成系统（如GPT-6 Astra）生成场景时布局错位的问题。项目提供完整的推理、可视化、评估工具，以及预训练检查点和微调数据集，支持可恢复执行、多深度与网格后端、多GPU分片推理。

## 主要特性
1. 核心功能：从单张图像出发，自动完成实例分割、深度估计、规范坐标与体素预测、物体网格生成、场景组装、环境图生成，无需手动布局标注
2. 技术优势：采用像素对齐布局设计，重建精度优于SAM3D等现有方案，在CD、3D-IoU、ADD-S等关键指标上表现突出
3. 开源支持：全流程开源，包含推理、评估、可视化工具，以及Stage 1预训练和Stage 2最终检查点，配套数据集可获取
4. 灵活部署：支持可恢复执行、多后端适配、多GPU分片运行，提供中英双语使用指南
