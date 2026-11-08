# Manual-Loop-Closure-Tools

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/navigation/Manual-Loop-Closure-Tools/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

离线手动闭环编辑与优化工具，用于激光雷达建图位姿图。

## 项目链接

- GitHub: <https://github.com/JokerJohn/Manual-Loop-Closure-Tools>

## 项目介绍
Manual-Loop-Closure-Tools是一款用于激光雷达建图位姿图的离线手动闭环编辑与优化工具，无需ROS环境即可运行。其核心解决激光雷达建图中错误闭环导致地图折叠、遗漏闭环导致漂移未修正的问题，通过分析闭环生成的地图而非噪声模型来判断闭环有效性，适用于建图完成后在线系统停止运行后的闭环修正场景。

## 主要特性
1. **闭环审计**：对每个有效闭环进行漂移边界检查，通过地图一致性和重复配准评分，给出保留、待检查、移除或冗余的建议。
2. **无ROS优化与导出**：基于Python GTSAM后端重新求解编辑后的位姿图，可导出g2o、TUM格式数据及全局地图、轨迹，支持可恢复的编辑项目。
