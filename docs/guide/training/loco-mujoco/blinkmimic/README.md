# blinkmimic

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/training/loco-mujoco/blinkmimic/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

在单张 GPU 上完成 Unitree G1 全身运动跟踪，耗时约 3 分钟。

## 项目链接

- GitHub: <https://github.com/fuyichen0725/blinkmimic>

## 项目介绍
BlinkMimic是针对Unitree G1机器人的全身运动跟踪项目，可在单张RTX 4090 GPU上仅用约3分钟完成训练，基于mjlab/MuJoCo Warc平台开发，通过可微分世界模型与想象rollout的反向传播训练策略，优化了策略优化方式与模拟器重置位置，核心目标是实现高效的机器人运动跟踪。

## 主要特性
1. 训练效率高：在RTX 4090上，针对40个LAFAN1运动片段（共2.45小时运动数据），平均2.9分钟即可达到归一化回报0.82，3.4分钟可实现连续3个检查点无失败片段；相比SuperMimic、InstantTrack v1.2等同类项目，所需迭代次数约为其一半，单迭代成本低6%。
2. 性能优异：在相同训练时间下，可实现对参考运动的精准跟踪，解决了同类项目在特定运动片段（如fallAndGetUp1_subject1）中易失败的问题。
