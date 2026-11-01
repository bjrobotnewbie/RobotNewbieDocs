# RIMKit

<div class="zh-readme-entry"><a class="zh-readme-entry__link" href="/guide/robot-forms/soma-retargeter/RIMKit/README_zh"><span class="zh-readme-entry__badge" aria-hidden="true">中</span><span class="zh-readme-entry__text"><span class="zh-readme-entry__title">阅读中文 README</span><span class="zh-readme-entry__subtitle">本项目介绍的中文完整版</span></span><span class="zh-readme-entry__arrow" aria-hidden="true">→</span></a></div>

机器人智能实验室运动套件：面向人类到人形机器人动作重映射

## 项目链接

- GitHub: <https://github.com/tmjeong1103/RIMKit>
- 项目主页: <https://tmjeong1103.github.io/CoRe/>

## 项目介绍
RIMKit（Robot Intelligence Lab Motion Kit）是一款用于人体到仿人机器人的动作重定向工具，核心功能是将SOMA人体动作转换为仿人机器人的全身动作，当前版本提供了接触感知的重定向方法CoRe，支持将人体动作适配至17款不同品牌的仿人机器人，可直接导出机器人动作的.npz文件和视频，适配Kimodo .npz与GEM-X .pt格式的人体动作源数据，基于MuJoCo模拟器完成机器人模型加载、碰撞检测与动作预览。

## 主要特性
- 具备接触感知的全身动作重定向与碰撞优化功能
- 支持17款不同品牌仿人机器人，通过单一`--robot`参数即可切换适配
- 提供浏览器、命令行、Python三种操作接口
- 内置16组可直接运行的人体动作源数据，支持跨机器人的可复现批量生成
- 采用编译后的C++ MuJoCo内核，同时提供便携Python备用方案
