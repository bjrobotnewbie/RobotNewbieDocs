# 2DGS-SLAM

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/navigation/2DGS-SLAM/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

2DGS-SLAM：基于 2D 高斯渲染的具有全局一致性的 RGB-D SLAM（TRO 2026）

## 项目链接

- GitHub: <https://github.com/PRBonn/2DGS-SLAM>

## 项目介绍
2DGS-SLAM是发表于TRO 2026的RGB-D SLAM系统，核心是基于2D Gaussian Splatting实现全局一致性的SLAM功能，支持Linux平台，基于Python开发，采用MIT开源协议，可用于机器人定位与建图场景。

## 主要特性
- 基于2D Gaussian Splatting技术构建RGB-D SLAM系统，实现全局一致性的建图与定位
- 适配Linux系统，支持Python环境部署
- 提供论文参考，可复现相关研究成果
- 支持Tracking与Map State Update两大核心SLAM流程，具备实际应用的演示效果
