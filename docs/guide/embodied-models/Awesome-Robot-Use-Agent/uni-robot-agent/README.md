# uni-robot-agent

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/embodied-models/Awesome-Robot-Use-Agent/uni-robot-agent/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

跨环境统一的机器人使用代理框架

## 项目链接

- GitHub: <https://github.com/Open-RUA/uni-robot-agent>
- 项目主页: <openrua.ai/uni-robot-agent>

## 项目介绍
uni-robot-agent是一款开源的机器人使用代理统一框架，支持Codex、Claude Code等运行时，可用于控制机器人，支持代码作为策略的交互模式，适配RoboDojo等场景，遵循MIT开源协议，提供Python SDK与可视化仪表盘，支持通过PyPI安装。

## 主要特性
- 统一框架：跨环境共享工具接口与反馈，通过适配器处理原生机器人API
- 高效运行：实现代理推理与工具执行的重叠，保障共享机器人资源的操作顺序
- 真实适配：支持仅RGB感知的场景，无需模拟器深度或任务验证器反馈
- 模块化设计：可通过显式接口替换代理运行时、模型提供商、工具、环境等组件
- 多模式支持：包含直接模式、混合模式（兼容Pi0.5等动作模型），还提供OpenCode、Gemini CLI等实验性适配器选项
- 内置功能：集成提示词、技能库，支持查看实时或保存的机器人运行 episodes
