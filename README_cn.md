<div align="center">

<a href="README.md"><img src="https://img.shields.io/badge/English-24292f?style=for-the-badge" alt="English"></a>&nbsp;&nbsp;<a href="README_cn.md"><img src="https://img.shields.io/badge/Chinese-24292f?style=for-the-badge" alt="中文"></a>&nbsp;&nbsp;<a href="README_ja.md"><img src="https://img.shields.io/badge/Japanese-24292f?style=for-the-badge" alt="日本語"></a>&nbsp;&nbsp;<a href="README_ko.md"><img src="https://img.shields.io/badge/Korean-24292f?style=for-the-badge" alt="한국어"></a>

</div>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="doc/logo-white-theme.png">
    <source media="(prefers-color-scheme: light)" srcset="doc/logo-black-theme.png">
    <img src="doc/logo-black-theme.png" width="300" alt="LimX Dynamics">
  </picture>
</p>

> [!IMPORTANT]
> **官方账号声明**：`limxdynamics` 是逐际动力（LimX Dynamics）唯一的官方 GitHub 账号。我们没有其他 GitHub 账号。任何其他自称 LimX Dynamics、或声称代表本公司的 GitHub 账号均为仿冒账号，与本公司无关。请通过 [limxdynamics.com](https://www.limxdynamics.com/) 核验官方渠道。

LimX Dynamics（逐际动力）是一家通用机器人公司，专注于全尺寸人形机器人，并已研发出双足、四足等系列创新产品。

LimX Dynamics 致力于以具身智能（Embodied AI）驱动颠覆式创新。我们的目标是让通用人工智能（AGI）的泛化能力在物理世界充分释放。基于革命性的核心软硬件技术，并为人形机器人构建首创的基础模型（foundation model），我们希望为创新者与集成商提供移动操作（loco-manipulation）机器人平台与具身智能工具集，推动具身智能在 B2B 与 B2C 领域（包括研发、制造、商务与家庭服务）的广泛应用。

<p align="center">
  <a href="https://www.limxdynamics.com/"><img src="https://img.shields.io/badge/Website-24292f?style=flat&logo=googlechrome&logoColor=white&logoSize=auto" alt="Website" height="24"></a>&nbsp;
  <a href="https://huggingface.co/limxdynamics"><img src="https://img.shields.io/badge/HuggingFace-24292f?style=flat&logo=huggingface&logoColor=white&logoSize=auto" alt="HuggingFace" height="24"></a>&nbsp;
  <a href="https://modelscope.cn/organization/LimXDynamics?tab=all"><img src="https://img.shields.io/badge/ModelScope-24292f?style=flat&logo=modelscope&logoColor=white&logoSize=auto" alt="ModelScope" height="24"></a>
</p>

<h2 id="快速上手">快速上手</h2>

**不用装软件，也不用买机器人。** 下面是四款机器人的在线体验，点下方的链接就能玩。

<table align="center">
<tr>
<td align="center">
<img src="doc/quickstart-cards/screen-tron1.jpg" width="220" alt="TRON1 Teleop — 点足、足底、轮足三种形态随时切换，键盘控制走路、转弯。"><br>
<a href="https://huggingface.co/spaces/limxdynamics/tron1-teleop"><b>TRON1 Teleop</b></a>
</td>
<td align="center">
<img src="doc/quickstart-cards/screen-tron2.jpg" width="220" alt="TRON2 Teleop — 足底、轮足、双臂三种形态随时切换，键盘控制移动。"><br>
<a href="https://huggingface.co/spaces/limxdynamics/tron2-teleop"><b>TRON2 Teleop</b></a>
</td>
<td align="center">
<img src="doc/quickstart-cards/screen-oli.jpg" width="220" alt="Oli Teleop — 全尺寸人形，键盘控制走路，按一下还会挥手打招呼。"><br>
<a href="https://huggingface.co/spaces/limxdynamics/oli-teleop"><b>Oli Teleop</b></a>
</td>
<td align="center">
<img src="doc/quickstart-cards/screen-luna.jpg" width="220" alt="Luna Viewer — 3D 查看 Luna，播放一段舞蹈，也能自己拖动每个关节。"><br>
<a href="https://huggingface.co/spaces/limxdynamics/luna-viewer"><b>Luna Viewer</b></a>
</td>
</tr>
</table>

**想在本地跑？** [十分钟指南：先在仿真里跑起一个训练好的策略 →](doc/quickstart_cn.md)

<h2 id="用-limx-做了什么">用 LimX 做了什么</h2>

**[Awesome LimX：基于逐际动力机器人的论文、代码、数据集、比赛成绩和行业应用 →](https://github.com/limxdynamics/awesome-limx/blob/main/README_cn.md)**

<h2 id="开源项目">机器人</h2>

<p align="center"><a href="https://github.com/limxdynamics/limxdynamics/blob/main/doc/wechat_qr.png"><img src="https://img.shields.io/badge/%E5%BE%AE%E4%BF%A1%E5%BC%80%E5%8F%91%E8%80%85%E7%BE%A4-%E6%89%AB%E7%A0%81%E5%8A%A0%E5%85%A5%20%C2%B7%20%E8%A6%86%E7%9B%96%E5%85%A8%E9%83%A8%E5%BC%80%E6%BA%90%E9%A1%B9%E7%9B%AE-07C160?style=for-the-badge&logo=wechat&logoColor=white" alt="微信开发者社区"></a></p>
<p align="center"><sub>合作采购请联系 <a href="mailto:opensource@limxdynamics.com">opensource@limxdynamics.com</a></sub></p>

<table>
<tr><th></th><th id="tron1">TRON1</th><th id="tron2">TRON2</th><th id="oli">Oli</th><th id="luna">Luna</th></tr>
<tr><td><b>模型</b></td><td><a href="https://github.com/limxdynamics/tron1-robot-description">URDF / MJCF</a></td><td><a href="https://github.com/limxdynamics/tron2-robot-description">URDF / MJCF</a></td><td><a href="https://github.com/limxdynamics/humanoid-description">URDF / MJCF</a></td><td><a href="https://github.com/limxdynamics/luna-description">URDF / MJCF</a></td></tr>
<tr><td><b>仿真</b></td><td><a href="https://github.com/limxdynamics/tron1-mujoco-sim">MuJoCo</a><br><a href="https://github.com/limxdynamics/tron1-gazebo-ros">Gazebo ROS 1</a><br><a href="https://github.com/limxdynamics/tron1-gazebo-ros2">Gazebo ROS 2</a></td><td><a href="https://github.com/limxdynamics/tron2_mujoco_sim">MuJoCo</a><br><a href="https://github.com/limxdynamics/tron2_gazebo_ros">Gazebo ROS 1</a><br><a href="https://github.com/limxdynamics/tron2_manipulation_controller">双臂</a></td><td><a href="https://github.com/limxdynamics/humanoid-mujoco-sim">MuJoCo</a></td><td>—</td></tr>
<tr><td><b>训练</b></td><td><a href="https://github.com/limxdynamics/tron1-rl-isaaclab">Isaac Lab</a><br><a href="https://github.com/limxdynamics/tron1-rl-isaacgym">Isaac Gym</a></td><td><a href="https://github.com/limxdynamics/tron2_rl_lab">Isaac Lab</a><br><a href="https://github.com/limxdynamics/TRON2_YG_LAB">Isaac Lab（机械臂锁定）</a></td><td><a href="https://github.com/limxdynamics/humanoid-rl-isaaclab">Isaac Lab</a></td><td><a href="https://github.com/limxdynamics/luna-beyondmimic">BeyondMimic</a></td></tr>
<tr><td><b>部署</b></td><td><a href="https://github.com/limxdynamics/tron1-rl-deploy-python">Python</a><br><a href="https://github.com/limxdynamics/tron1-rl-deploy-ros">ROS 1</a><br><a href="https://github.com/limxdynamics/tron1-rl-deploy-ros2">ROS 2</a><br><a href="https://github.com/limxdynamics/tron1-rl-deploy-arm">机械臂</a></td><td><a href="https://github.com/limxdynamics/tron2_rl_deploy_python">Python</a><br><a href="https://github.com/limxdynamics/tron2_rl_deploy_ros">ROS 1</a></td><td><a href="https://github.com/limxdynamics/humanoid-rl-deploy-python">Python</a><br><a href="https://github.com/limxdynamics/humanoid-rl-deploy-cpp">C++</a><br><a href="https://github.com/limxdynamics/humanoid-rl-deploy-ros">ROS 1</a><br><a href="https://github.com/limxdynamics/humanoid-rl-deploy-ros2">ROS 2</a></td><td>—</td></tr>
<tr><td><b>操作</b></td><td>—</td><td><a href="https://github.com/limxdynamics/tron2_openpi">OpenPI</a><br><a href="https://github.com/limxdynamics/tron2_env">运行时</a><br><a href="https://github.com/limxdynamics/tron2_visual_grasp">视觉抓取</a></td><td>—</td><td>—</td></tr>
<tr><td><b>导航</b></td><td><a href="https://github.com/limxdynamics/tron1-ss">SLAM</a></td><td><a href="https://github.com/limxdynamics/tron2-navigation-ros2">ROS 2</a><br><a href="https://github.com/limxdynamics/tron2-navigation-pct-gpl">PCT 规划器</a><br><a href="https://github.com/limxdynamics/tron2-navigation-fastlio-gpl">FAST-LIO</a></td><td>—</td><td>—</td></tr>
<tr><td><b>更多</b></td><td><a href="https://github.com/limxdynamics/tron1-agent">语音智能体</a></td><td>—</td><td><a href="https://github.com/limxdynamics/GMR">动作重定向</a></td><td><a href="https://github.com/limxdynamics/GMR">动作重定向</a></td></tr>
<tr><td><b>共享工具（适配因机型而异）</b></td><td colspan="4"><a href="https://github.com/limxdynamics/limxsdk-lowlevel">SDK</a> · <a href="https://github.com/limxdynamics/ros1-bridger">ROS 1 桥接</a> · <a href="https://github.com/limxdynamics/ros2-bridger">ROS 2 桥接</a> · <a href="https://github.com/limxdynamics/robot-visualization">可视化</a> · <a href="https://github.com/limxdynamics/robot-joystick">手柄</a> · <a href="https://github.com/limxdynamics/limx-cli">CLI（主要面向 Oli）</a> · <a href="https://github.com/limxdynamics/gradmotion-cli">Flux 训练 CLI</a></td></tr>
</table>

<sub>各工具支持的机型请以对应仓库为准。</sub>

<h3 id="vla-框架fluxvla">VLA 框架（FluxVLA）</h3>

<a href="https://github.com/FluxVLA/FluxMimir">FluxMimir（数据）</a> · <a href="https://github.com/FluxVLA/FluxVLA">FluxVLA（训练）</a> · <a href="https://github.com/FluxVLA/FluxDAgger">FluxDAgger（人工纠错）</a> · <a href="https://github.com/FluxVLA/FluxBisim">FluxBisim（仿真）</a> · <a href="https://github.com/FluxVLA/FluxThemis">FluxThemis（评测）</a> · <a href="https://github.com/FluxVLA/FluxHermes">FluxHermes（部署）</a>

<h3 id="生态与社区">生态与社区</h3>

<a href="https://github.com/limxdynamics/awesome-limx">Awesome LimX</a> · <a href="https://github.com/limxdynamics/embodied-ai-insights">月度报告</a> · <a href="https://github.com/limxdynamics/troncamp-mani">TronCamp manipulation</a> · <a href="https://github.com/limxdynamics/troncamp-web-mani">TronCamp web</a> · <a href="https://github.com/limxdynamics/troncamp-web-locomotion">TronCamp locomotion</a> · <a href="https://github.com/limxdynamics/limxdynamics">主页</a>

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/limxdynamics/limxdynamics/main/stars-dark.svg?v=202612240723">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/limxdynamics/limxdynamics/main/stars.svg?v=202612240723">
    <img src="https://raw.githubusercontent.com/limxdynamics/limxdynamics/main/stars.svg?v=202612240723" alt="全部项目总 Star 数" width="720">
  </picture>
</p>

<div align="center">
<p align="center">
  <a href="https://www.youtube.com/@LimXDynamics/featured"><img src="https://img.shields.io/badge/YouTube-24292f?style=flat&logo=youtube&logoColor=white&logoSize=auto" alt="YouTube" height="24"></a>&nbsp;
  <a href="https://space.bilibili.com/1172054289"><img src="https://img.shields.io/badge/Bilibili-24292f?style=flat&logo=bilibili&logoColor=white&logoSize=auto" alt="Bilibili" height="24"></a>&nbsp;
  <a href="https://www.douyin.com/user/MS4wLjABAAAAi4WtqIxdAP5iqbT4BSEgUWPu6g9h_Pl7VXaQOLfDeFK1LgZo5O4IbIknTVeL6Zq-?from_tab_name=main&relation=0&vid=7654443992867786011"><img src="https://img.shields.io/badge/Douyin-24292f?style=flat&logo=tiktok&logoColor=white&logoSize=auto" alt="Douyin" height="24"></a>&nbsp;
  <a href="https://www.xiaohongshu.com/user/profile/66e44fa8000000001d020784?xsec_token=ABnTSjc077y0Y9d7LrDkVdpR_IwBO36Dm_4eHTx1mXBE0=&xsec_source=pc_note"><img src="https://img.shields.io/badge/Xiaohongshu-24292f?style=flat&logo=xiaohongshu&logoColor=white&logoSize=auto" alt="Xiaohongshu" height="24"></a>&nbsp;
  <a href="https://www.kuaishou.com/profile/3xvskq6dkc4puq6"><img src="https://img.shields.io/badge/Kuaishou-24292f?style=flat&logo=kuaishou&logoColor=white&logoSize=auto" alt="Kuaishou" height="24"></a>&nbsp;
  <a href="https://x.com/LimX_Dynamics"><img src="https://img.shields.io/badge/X-24292f?style=flat&logo=x&logoColor=white&logoSize=auto" alt="X" height="24"></a>&nbsp;
  <a href="https://www.linkedin.com/company/limx-dynamics/home/"><img src="https://img.shields.io/badge/LinkedIn-24292f?style=flat&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2ZmZiIgZD0iTTIwLjQ0NyAyMC40NTJoLTMuNTU0di01LjU2OWMwLTEuMzI4LS4wMjctMy4wMzctMS44NTItMy4wMzctMS44NTMgMC0yLjEzNiAxLjQ0NS0yLjEzNiAyLjkzOXY1LjY2N0g5LjM1MVY5aDMuNDE0djEuNTYxaC4wNDZjLjQ3Ny0uOSAxLjYzNy0xLjg1IDMuMzctMS44NSAzLjYwMSAwIDQuMjY3IDIuMzcgNC4yNjcgNS40NTV2Ni4yODZ6TTUuMzM3IDcuNDMzYy0xLjE0NCAwLTIuMDYzLS45MjYtMi4wNjMtMi4wNjUgMC0xLjEzOC45Mi0yLjA2MyAyLjA2My0yLjA2MyAxLjE0IDAgMi4wNjQuOTI1IDIuMDY0IDIuMDYzIDAgMS4xMzktLjkyNSAyLjA2NS0yLjA2NCAyLjA2NXptMS43ODIgMTMuMDE5SDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyNSAweiIvPjwvc3ZnPg%3D%3D" alt="LinkedIn" height="24"></a>&nbsp;
  <a href="https://github.com/limxdynamics/limxdynamics/blob/main/doc/wechat_official_cn.png"><img src="https://img.shields.io/badge/WeChat-24292f?style=flat&logo=wechat&logoColor=white&logoSize=auto" alt="微信" height="24"></a>
</p>

<p align="center">
  <a href="https://github.com/limxdynamics"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Fstars.json&style=flat&logo=github&logoSize=auto" alt="Stars" height="24"></a>&nbsp;
  <a href="https://github.com/limxdynamics"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Fforks.json&style=flat&logo=github&logoSize=auto" alt="Forks" height="24"></a>&nbsp;
  <a href="https://github.com/limxdynamics"><img src="https://badges.strrl.dev/years/limxdynamics?style=flat&logo=github&logoColor=white&logoSize=auto" alt="Years" height="24"></a>
</p>
</div>
