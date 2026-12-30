<h1 align="center">Junhao (Alex) Liu · 刘俊豪</h1>

<p align="center"><strong>Embodied AI · Spatial Reasoning & Real2Sim · VLA · Robot Learning</strong></p>

<p align="center">
  <strong>English</strong> | <a href="README.zh-CN.md">简体中文</a> | <a href="README.zh-TW.md">繁體中文</a>
</p>

<p align="center">
  <a href="https://alexdrives.github.io/robotwin-clean2clutter/"><img src="assets/paper.svg" height="34" alt="CCC 2027 manuscript" title="CCC 2027 manuscript" /></a>
  <a href="https://portfolio-rouge-three-eznvbawdug.vercel.app/"><img src="assets/portfolio.svg" height="34" alt="Portfolio" title="Portfolio" /></a>
  <a href="https://alexdrives.github.io/"><img src="assets/projects.svg" height="34" alt="Project pages" title="Project pages" /></a>
  <a href="https://www.agensi.io/skills/hackathon-radar-scout"><img src="assets/scout.svg" height="34" alt="Hackathon Radar Scout" title="Hackathon Radar Scout" /></a>
  <a href="https://portfolio-rouge-three-eznvbawdug.vercel.app/Junhao_Liu_CV.pdf"><img src="assets/cv.svg" height="34" alt="CV (PDF)" title="CV (PDF)" /></a>
  <a href="mailto:whichAlex@sjtu.edu.cn"><img src="assets/email.svg" height="34" alt="Email" title="Email" /></a>
</p>

### [From Clean Demos to Cluttered Scenes](https://alexdrives.github.io/robotwin-clean2clutter/)

**CCC 2027 · Under review** &nbsp; · &nbsp; *Training and Benchmarking a Bimanual VLA on RoboTwin 2.0*

[Project page](https://alexdrives.github.io/robotwin-clean2clutter/) · [Code & audits](https://github.com/AlexDrives/robotwin-clean2clutter) · [Anonymous PDF](https://alexdrives.github.io/robotwin-clean2clutter/paper/main_control_8p_noauthor.pdf)

### [Hackathon Radar Scout](https://www.agensi.io/skills/hackathon-radar-scout) · Free agent skill

I built Scout to answer three questions before signing up for a hackathon. Can I apply? When is the deadline? Will travel be covered? Each answer links to its source or flags what still needs checking.

**[Try Scout on Agensi](https://www.agensi.io/skills/hackathon-radar-scout)** · [Hardware, robotics & XR](https://alexdrives.github.io/hardware-hackathon-radar/) · [Software & AI](https://github.com/AlexDrives/software-ai-hackathon-radar)

<details>
<summary>Example prompt</summary>

> “Find robotics or AI hackathons open to students in China in the next 90 days. Show application deadlines and travel grants with sources and dates checked.”

</details>

---

### About Me

🎓 **B.E. in Intelligent Perception Engineering** @ **Shanghai Jiao Tong University** *(Class of 2027 · Junior Major GPA `89.5/100`, Perception Systems `100/100` Rank `1/38`)*  
🔬 **Environment Reasoning R&D Intern** @ **ABB Robotics** — building **Real2Sim** asset and scene-generation pipelines, CAD-inspired **Port–Mate** spatial reasoning representations, and **LLM/VLM + geometric-solver & Critic** simulation agents *(ongoing R&D · paper in preparation)*  
🤖 Previously **Robotics Algorithm Intern** @ **ShareTronic** — quadruped RL visual navigation (`NavRL` in `NVIDIA Isaac Lab / Sim`), `ROS2` sim-to-real diagnostics on **Unitree Go2**, and `VGGT` egocentric navigation data R&D  
🧭 **Research Thesis**: Bridging **explicit 3D geometric/physical constraints** with **scalable robot learning** — from verifiable Real2Sim scene harnesses to real-robot **VLA post-training, empirical auditing & System-2/1 execution**  
📬 Seeking **2027 Fall PhD / Research Graduate Opportunities** in Embodied AI, Spatial Reasoning, Real2Sim2Real & Agentic Robotics  

---

## Research & Systems Highlights

- 📄 **[From Clean Demos to Cluttered Scenes: Training and Benchmarking a Bimanual VLA on RoboTwin 2.0](https://alexdrives.github.io/robotwin-clean2clutter/)** *(`Team fbfyfbf` · Manuscript Under Review at CCC 2027 · [Project Page](https://alexdrives.github.io/robotwin-clean2clutter/) · [Code & Audits](https://github.com/AlexDrives/robotwin-clean2clutter) · [Anonymous PDF](https://alexdrives.github.io/robotwin-clean2clutter/paper/main_control_8p_noauthor.pdf))* — Formalized the 6B `LingBot-VLA 2.0` closed-loop bimanual controller trained strictly on 2,500 clean demonstrations and evaluated transfer across **8,000 local rollouts** (`82.22%` C2C / `57.26%` C2R organizer retest; `83.00%` / `58.68%` 80-ep calibration). Scene-locked pairing isolates a **+7.21 pp** Stage-2 C2R gain (95% CI `[3.15, 11.31]`), while revealing `+6.73 pp` 10-episode C2R selection bias and `47.2%` episode-index seed mismatch.
- 🏆 **[Ant LingBot Embodied AI Challenge (`LingBot-VLA 2.0 6B`)](https://github.com/AlexDrives/lingbot-competiton-fbfyfbf)** — Initiated our 5-undergrad team (`fbfyfbf`). Ranked **6th / 1,855** in RoboTwin 2.0 50-task simulation prelims (`82.22%` clean / `57.26%` randomized; resolved action-quantile shift, built phase-preserving Fourier augmentation & paired sign-test eval). Earned the **Finals Excellence Award** in the **48-hour AgileX Cobot Magic bimanual real-robot hackathon**: led teleop & zero-jerk `200 Hz` DAgger takeover pipelines (`646` demos), co-built streaming multi-GPU training + **train-time / async Real-Time Chunking (RTC)** on a 16 GB GPU, and co-developed a DeepSeek **System-2 subtask harness** + `205k`-param wrist grasp CNN (`99.8%` held-out accuracy) with a full Round-3 data-drift post-mortem.
- 🧩 **[Environment Reasoning & Real2Sim @ ABB Robotics](https://portfolio-rouge-three-eznvbawdug.vercel.app/#experience/abb)** *(ongoing R&D · paper in preparation; technical details withheld)* — Developing automated **Real2Sim** asset and scene-generation pipelines, CAD-inspired **Port–Mate** spatial reasoning representations, and **LLM/VLM + geometric-solver** agents with iterative **Critic** verification for physical feasibility, scene consistency, and agent-assisted simulation harnesses.
- 🐕 **[Quadruped RL Navigation & Sim2Real Diagnostics @ ShareTronic](https://portfolio-rouge-three-eznvbawdug.vercel.app/#experience/sharetronic)** — Migrated and adapted UAV `NavRL` to a 12-DoF **Unitree Go2** in `NVIDIA Isaac Lab`, suppressed crab-walking via gait-aware reward shaping & domain randomization, isolated real-robot dynamic-obstacle lag to `ROS2` occupancy-map updates, and prototyped `VGGT + DINO` egocentric human walking trajectory extraction.
- 🧬 **[RNA-GCP-VQVAE](https://github.com/AlexDrives/RNA-GCP-VQVAE)** — $SE(3)$-equivariant geometric representation learning extending protein `GCP-VQVAE` to **RNA 3D backbone tokenization & reconstruction**: homology-controlled `RNAsolo / cd-hit-est (c80) → HDF5` pipeline, 6-torsion dihedral frames, and an **AlphaFold2-style IPA decoder** under trajectory-level **FAPE** supervision (`1.08 Å` MAE · `0.79` TM-score).
- 🎲 **[Autonomous Robotic Dice Stacking](https://github.com/AlexDrives/Dice-detection-and-auto-stacking-with-OpenMV-and-OpenCV)** — End-to-end lens undistortion, dense 27-dice single-view perception, homography + quadratic-residual calibration (`450+` pairs, `0.740 mm` mean error), and 4-DOF suction-arm execution (**6 dice in 26s · Rank 1 / 38** at SJTU) · ♠️ **[Kuhn Poker: Self-Play RL vs. CFR](https://github.com/AlexDrives/kuhn_poker-exp)** — Diagnosed policy oscillation in PyTorch self-play REINFORCE against OpenSpiel `CFR / CFR+` exploitability convergence.

---

## Tech Stack

**Languages**

Python · C++ · C · MATLAB

**Embodied AI, Simulation & Robotics**

NVIDIA Isaac Sim / Lab · OmniGibson · ROS2 · VLA Post-Training & RTC · Real2Sim & OpenUSD · RoboTwin · Unitree Go2 · Cobot Magic

**3D Vision, Learning & Agents**

PyTorch · OpenCV · LangGraph · SE(3) & Affordance Vision · VGGT & DINOv2 · OpenSpiel / CFR · NumPy · HDF5

**CAD, Compute & Embedded Systems**

CUDA & ROCm · Slurm · Blender · SolidWorks / FreeCAD · STM32 / ARM · Linux · Docker · Git · LaTeX

---

## 🏀 Basketball, Hardware Hackathons & Music

- **Hardware Hackathons** — I love the moment a prototype finally moves under its own power, especially with a few hours left on a 48-hour clock.
- **Basketball**: Hoop in my free time and big **Cade Cunningham** fan.
- **Guitar**: Play electric guitar and listen to a lot of blues and progressive rock — especially **Stevie Ray Vaughan**, **Pink Floyd**, and **King Crimson**.

---

## 🚗 Cars, Sci-Fi & Games

Into cars since childhood (where the handle `AlexDrives` comes from). Outside work, I enjoy sci-fi books and films (*Do Androids Dream of Electric Sheep?*, *Blade Runner*, *2001: A Space Odyssey*) and games like *Dark Souls*, *Civilization*, and Texas Hold'em.

<details>
<summary>🕹️ <code>&lt;signal&gt;</code> · hidden easter egg (click to unlock)</summary>

```text
> SYS.UPDATING _
> free the birds!!!  [R:3/3]  [G:3/3]  [B:3/3]
> "tears in rain" — Detroit Pistons #2 · 48h real-robot bench · stratocaster on standby
```

Drop by my interactive ASCII & Three.js easter-egg playground: **[literally-me](https://alexdrives.github.io/literally-me/)** ([source repo](https://github.com/AlexDrives/literally-me)) — catch the birds, find the hidden RGB locks, and unlock `<signal>`.

</details>
