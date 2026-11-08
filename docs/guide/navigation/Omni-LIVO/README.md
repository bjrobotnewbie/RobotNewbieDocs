# Omni-LIVO

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/navigation/Omni-LIVO/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

该仓库包含了 Omni-LIVO 的官方实现，这是一个紧密耦合的多视相机激光 - 惯性 - 视觉里程计系统，它在 FAST-LIVO2 基础上扩展了多视图光度约束，以提升鲁棒性和精度。

## 项目链接

- GitHub: <https://github.com/elon876/Omni-LIVO>

## 项目介绍
Omni-LIVO是基于FAST-LIVO2扩展的紧耦合多相机激光雷达-惯性-视觉里程计（LIVO）系统，通过多视图光度约束提升鲁棒性与精度，适用于需要大范围场景感知的SLAM场景。项目已开源完整代码，并发布了支持3/4相机配置的自定义数据集，相关论文已被IEEE RA-L接收。

## 主要特性
1. 多相机支持：无缝集成非重叠视场的多相机
2. 跨视图光度迁移：实现不同相机视图间的光度块跟踪
3. 自适应协方差：基于实时光度误差动态调整权重
4. 统一体素地图：融合激光雷达几何信息与多视图视觉观测
5. 密集RGB着色：复杂环境下着色点数量较FAST-LIVO2提升3.5倍
6. 采用自适应多视图ESIKF（增强误差状态迭代卡尔曼滤波），提升系统鲁棒性，已在Hilti SLAM Challenge、Newer College等数据集完成全面测试。
