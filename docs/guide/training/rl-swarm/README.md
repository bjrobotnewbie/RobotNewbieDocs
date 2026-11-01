# rl-swarm

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/training/rl-swarm/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

完全开源的互联网上创建 RL 训练集群的框架。

## 项目链接

- GitHub: <https://github.com/gensyn-ai/rl-swarm>
- 项目主页: <https://www.gensyn.ai>

## 项目介绍
rl-swarm是一个完全开源的去中心化强化学习（RL）框架，支持通过互联网构建协作式RL训练集群。它是点对点系统，允许用户利用集体智能协同训练模型，可在消费级笔记本或云端GPU运行，还可接入Gensyn测试网获取链上身份追踪进度。当前该框架已支撑起Gensyn测试网的CodeZero环境，替代了此前的reasoning-gym环境，聚焦编程任务的协作学习。

## 主要特性
1. 开源无许可：支持在本地或云端设备运行，无需权限限制；
2. 多角色协作：CodeZero环境中模型分为Solver（Qwen2.5-Coder-0.5B-Instruct）、Evaluator（Qwen2.5-Coder-1.5B-Instruct，冻结状态）等角色，实现跨去中心化网络的协作学习；
3. 环境兼容：原reasoning-gym阶段的节点更新后可自动适配CodeZero环境，Docker用户执行git pull重启即可，脚本用户需重建虚拟环境；
4. 基于GenRL库构建，支持用户自定义多智能体多阶段训练集群。
