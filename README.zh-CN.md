<h1 align="center">刘俊豪 · Junhao (Alex) Liu</h1>

<p align="center"><strong>具身智能 · 空间推理与 Real2Sim · VLA · 机器人学习</strong></p>

<p align="center">
  <a href="README.md">English</a> | <strong>简体中文</strong> | <a href="README.zh-TW.md">繁體中文</a>
</p>

<p align="center">
  <a href="https://alexdrives.github.io/robotwin-clean2clutter/"><img src="assets/paper.svg" height="34" alt="CCC 2027 论文" title="CCC 2027 论文" /></a>
  <a href="https://portfolio-rouge-three-eznvbawdug.vercel.app/"><img src="assets/portfolio.svg" height="34" alt="作品集" title="作品集" /></a>
  <a href="https://alexdrives.github.io/"><img src="assets/projects.svg" height="34" alt="项目目录" title="项目目录" /></a>
  <a href="https://www.agensi.io/skills/hackathon-radar-scout"><img src="assets/scout.svg" height="34" alt="黑客松雷达" title="黑客松雷达" /></a>
  <a href="https://portfolio-rouge-three-eznvbawdug.vercel.app/Junhao_Liu_CV_ZH.pdf"><img src="assets/cv.svg" height="34" alt="中文简历 (PDF)" title="中文简历 (PDF)" /></a>
  <a href="mailto:whichAlex@sjtu.edu.cn"><img src="assets/email.svg" height="34" alt="联系我" title="联系我" /></a>
</p>

### [From Clean Demos to Cluttered Scenes](https://alexdrives.github.io/robotwin-clean2clutter/)

**CCC 2027 · 审稿中** &nbsp; · &nbsp; *Training and Benchmarking a Bimanual VLA on RoboTwin 2.0*

[论文主页](https://alexdrives.github.io/robotwin-clean2clutter/) · [代码与数据](https://github.com/AlexDrives/robotwin-clean2clutter) · [匿名论文 PDF](https://alexdrives.github.io/robotwin-clean2clutter/paper/main_control_8p_noauthor.pdf)

### [Hackathon Radar Scout](https://www.agensi.io/skills/hackathon-radar-scout) · 免费 Agent 技能

报名黑客松之前，我想先弄清三件事。能不能报？哪天截止？差旅谁出？我做了 Scout，让智能体查主办方公告，附上来源和核查日期，标明哪些条件还需确认。

**[在 Agensi 免费使用](https://www.agensi.io/skills/hackathon-radar-scout)** · [硬件、机器人与 XR](https://alexdrives.github.io/hardware-hackathon-radar/) · [软件与 AI](https://github.com/AlexDrives/software-ai-hackathon-radar)

<details>
<summary>试试这样问</summary>

> “我在中国读大学。未来 90 天有哪些机器人或 AI 黑客松对我开放报名？请列出截止日和差旅补助，附上官方来源和核查日期。”

</details>

---

### 关于我

🎓 **上海交通大学 · 智能感知工程专业** 本科在读（自动化与感知学院，2027 届 · 大三专业核心均分 `89.5/100`，《智能感知系统设计与实践》`100/100` 全班 `1/38`）  
🔬 **ABB Robotics · 环境推理研发实习生** — 构建 **Real2Sim** 资产与场景生成流程、受 CAD 装配启发的 **Port–Mate** 空间推理表征，以及融合几何求解与 **Critic** 物理反馈的 **LLM/VLM** 智能体*（持续研发与论文冲刺中）*  
🤖 曾任 **协创数据技术（ShareTronic） · 机器人算法实习生** — 负责 `NVIDIA Isaac Lab / Sim` 中 **宇树 Go2** 四足机器人强化学习视觉导航（`NavRL`）、`ROS2` 实机部署排障与 `VGGT` 第一视角人形导航数据预研  
🧭 **核心关注**：如何将**显式三维几何/物理约束**与**可扩展机器人学习**连接起来——打通可验证的 Real2Sim 仿真数据引擎与真机 **VLA 后训练、实证评测及 System-2/1 协同执行**  
📬 正在寻找 **2027 秋季博士（PhD）/ 研究型深造与科研合作机会**（具身智能、空间推理、Real2Sim2Real、Agentic Robotics）  

---

## 代表性研究与系统实践

- 📄 **[From Clean Demos to Cluttered Scenes: Training and Benchmarking a Bimanual VLA on RoboTwin 2.0](https://alexdrives.github.io/robotwin-clean2clutter/)** *（`Team fbfyfbf` · CCC 2027 在投论文 · [论文主页](https://alexdrives.github.io/robotwin-clean2clutter/) · [开源代码](https://github.com/AlexDrives/robotwin-clean2clutter) · [匿名论文 PDF](https://alexdrives.github.io/robotwin-clean2clutter/paper/main_control_8p_noauthor.pdf)）* — 形式化完全基于 2,500 条干净演示微调的 6B `LingBot-VLA 2.0` 闭环双臂控制器，并在 **8,000 条本地评测轨迹** 上系统审计杂乱场景泛化表现（官方复测 `82.22%` C2C / `57.26%` C2R；80-ep 校准 `83.00%` / `58.68%`）。同场景配对隔离出 Stage-2 带来 **+7.21 pp** C2R 净提升（95% CI `[3.15, 11.31]`），并定量揭示 10-episode 短窗口 `+6.73 pp` 偏高偏差与 `47.2%` 种子错配问题。
- 🏆 **[蚂蚁灵波具身大模型挑战赛（`LingBot-VLA 2.0 6B`）](https://github.com/AlexDrives/lingbot-competiton-fbfyfbf)** — 发起组建五人本科生团队 `fbfyfbf`。初赛在 RoboTwin 2.0 五十项双臂仿真任务中位列 **第 6 / 1,855 队**（官方复测 Clean `82.22%` / Randomized `57.26%`；定位统计量分位数偏移缺陷，设计保相傅里叶频域增强与严格配对符号检验评测）。**48 小时松灵 Cobot Magic 双臂真机决赛获优胜奖**：主导现场遥操与 `200 Hz` 零跳变 DAgger 接管数采管线（`646` 条高质量示范），参与不停机流式训练与 16 GB 显卡上的 **Training-time / 异步实时动作分块（RTC）** 推理，以及基于 DeepSeek 的 **System-2 长程清扫子任务调度 Harness** + `20.5 万`参数腕部抓取检测 CNN（留出集准确率 `99.8%`）与第三轮数据漂移复盘。
- 🧩 **[环境推理与 Real2Sim 场景构建 @ ABB Robotics](https://portfolio-rouge-three-eznvbawdug.vercel.app/#experience/abb)** *（持续研发与论文冲刺阶段，内部技术细节暂不公开）* — 研发自动化 **Real2Sim** 资产与场景生成流程、受机械 CAD 装配启发的 **Port–Mate** 空间推理场景表征，以及结合几何求解与物理 **Critic** 迭代反馈的 **LLM/VLM** 智能体，并探索 Agent 辅助的仿真测试框架（Simulation Harness）。
- 🐕 **[四足强化学习视觉导航与 Sim2Real 排障 @ ShareTronic](https://portfolio-rouge-three-eznvbawdug.vercel.app/#experience/sharetronic)** — 将无人机 `NavRL` 框架跨本体迁移适配至 `NVIDIA Isaac Lab` 中的 12 自由度 **Unitree Go2** 四足机器狗，通过步态奖励塑形与延迟/噪声域随机化抑制侧身行走；在机载 `ROS2` 外场联调中定位移动目标局部占据栅格更新延迟根因，并预研基于 `VGGT + DINO` 的第一视角人类行走三维轨迹提取。
- 🧬 **[RNA-GCP-VQVAE](https://github.com/AlexDrives/RNA-GCP-VQVAE)** — 基于 $SE(3)$ 等变几何深度学习将蛋白质 `GCP-VQVAE` 扩展至 **RNA 三维主链离散表征与重建**：搭建 `RNAsolo / cd-hit-est (c80) → HDF5` 同源划分管线、6 二面角与局部刚体特征，以及轨迹级 **FAPE** 监督的 **AlphaFold2 风格 IPA 结构解码器**（坐标 MAE `1.08 Å` · TM-score `0.79`）。
- 🎲 **[机械臂自主骰子感知与高速堆叠系统](https://github.com/AlexDrives/Dice-detection-and-auto-stacking-with-OpenMV-and-OpenCV)** — 独立打通镜头畸变校正、单帧 27 枚高密骰子分割识别、450+ 点对单应性+二次残差误差补偿（平均误差 `0.740 mm`）与四自由度吸盘臂闭环控制（**26 秒连叠 6 枚 · 全班第 1 / 38**） · ♠️ **[Kuhn Poker：自博弈 RL vs. CFR](https://github.com/AlexDrives/kuhn_poker-exp)** — 在 PyTorch 中诊断朴素自博弈 REINFORCE 的策略振荡机理，并与 OpenSpiel `CFR / CFR+` 的可剥削度收敛行为做定量对照。

---

## 技术栈

**编程语言**

Python · C++ · C · MATLAB

**具身智能、物理仿真与机器人**

NVIDIA Isaac Sim / Lab · OmniGibson · ROS2 · VLA Post-Training & RTC · Real2Sim & OpenUSD · RoboTwin · Unitree Go2 · Cobot Magic

**三维视觉、深度学习与智能体**

PyTorch · OpenCV · LangGraph · SE(3) & Affordance Vision · VGGT & DINOv2 · OpenSpiel / CFR · NumPy · HDF5

**建模、异构算力与硬件工作流**

CUDA & ROCm · Slurm · Blender · SolidWorks / FreeCAD · STM32 / ARM · Linux · Docker · Git · LaTeX

---

## 🏀 篮球、硬件黑客松与吉他

- **硬件黑客松** — 我喜欢在 48 小时里和队友把想法做成真机，尤其是原型第一次动起来的那一刻。
- **篮球**：平时喜欢打球，**Cade Cunningham** 球迷。
- **吉他与音乐**：平时弹电吉他，常听布鲁斯和前卫摇滚，尤其喜欢 **Stevie Ray Vaughan**、**Pink Floyd** 和 **King Crimson**。

---

## 🚗 车、科幻与游戏

从小喜欢车，这也是 `AlexDrives` 这个名字的由来。闲暇时喜欢看菲利普·迪克的小说和老科幻片（《银翼杀手》《2001 太空漫游》），常玩魂系游戏、《文明》和德州扑克。

<details>
<summary>🕹️ <code>&lt;signal&gt;</code> · 隐藏彩蛋（点击展开）</summary>

```text
> SYS.UPDATING _
> free the birds!!!  [R:3/3]  [G:3/3]  [B:3/3]
> "tears in rain" — Detroit Pistons #2 · 48h real-robot bench · guitar on standby
```

欢迎来我的交互式 ASCII & Three.js 彩蛋小站 **[literally-me](https://alexdrives.github.io/literally-me/)**（[源码仓库](https://github.com/AlexDrives/literally-me)）—— 放飞小鸟、集齐页面里藏着的 RGB 锁，解锁 `<signal>`。

</details>
