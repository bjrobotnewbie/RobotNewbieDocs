# Pi3MOS-SLAM

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/navigation/Pi3MOS-SLAM/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

基于通用 3D 先验的动态视觉 SLAM（CVPR 2026）

## 项目链接

- GitHub: <https://github.com/PRBonn/Pi3MOS-SLAM>

## 项目介绍
Pi3MOS-SLAM是CVPR 2026收录的动态视觉SLAM系统，基于通用3D先验实现，可在动态场景中完成视觉SLAM任务。项目适配Ubuntu 22.04（CUDA 12.1）环境，依赖Python与PyTorch，支持通过Anaconda配置运行，需安装Eigen库及DPVO网络权重。

## 主要特性
- 针对动态视觉SLAM场景设计，依托通用3D先验提升动态环境下的建图与定位精度；
- 适配ROS相关视觉SLAM技术栈，兼容DPVO等现有视觉里程计方案；
- 提供完整的安装流程，支持通过Anaconda快速配置运行环境；
- 配套论文与补充材料，可参考获取技术细节与演示效果。
