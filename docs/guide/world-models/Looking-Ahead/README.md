# Looking-Ahead

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/world-models/Looking-Ahead/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

展望：构建自回归视频生成模型的未来演化

## 项目链接

- GitHub: <https://github.com/TencentARC/Looking-Ahead>
- 项目主页: <https://hellorpg.github.io/looking-ahead/>

## 项目介绍
本项目Looking-Ahead是针对自回归视频生成领域的研究，旨在解决自回归视频生成中因时间冗余导致的局部时间捷径问题，该问题会削弱模型学习底层动态的动力。项目提出了**Future Chunk Prediction（FCP）**方法，通过辅助分支训练自回归视频模型，使其能从当前块的中间特征预测时间上更远的视频块，仅利用视频像素监督即可提升生成视频的物理一致性，学习更具语义结构的表示。项目提供了训练与推理代码，以及1.3B和5B规模的自回归文本-图像转视频（TI2V）模型权重。

## 主要特性
1. 核心技术：提出Future Chunk Prediction（FCP）方法，解决自回归视频生成的时间冗余问题；
2. 模型支持：提供1.3B、5B两种规模的自回归TI2V模型权重；
3. 配套资源：包含训练与推理代码，支持Conda + pip安装。
