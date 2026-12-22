<p align="right"><a href="README.md">English</a> | <a href="README_cn.md">中文</a> | <a href="README_ja.md">日本語</a> | <a href="README_ko.md">한국어</a></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="doc/logo-white-theme.png">
    <source media="(prefers-color-scheme: light)" srcset="doc/logo-black-theme.png">
    <img src="doc/logo-black-theme.png" width="300" alt="LimX Dynamics">
  </picture>
</p>

LimX Dynamics is a general-purpose robotics company, focusing on full-size humanoid robots, and has developed innovative products such as biped and quadruped robots.

<p align="center"><a href="https://www.limxdynamics.com/">Website</a> · <a href="https://huggingface.co/limxdynamics">HuggingFace</a> · <a href="#quick-start">Quick Start</a></p>

<h2 id="quick-start">Quick Start</h2>

**Try it in your browser — no install and no robot needed.** Four browser demos below; open a link to start.

<table align="center">
<tr>
<td align="center">
<img src="doc/quickstart-cards/screen-tron1.jpg" width="220" alt="TRON1 Teleop — switch between point-foot, sole-foot and wheel-foot forms; walk and turn with the keyboard."><br>
<a href="https://huggingface.co/spaces/limxdynamics/tron1-teleop"><b>TRON1 Teleop</b></a>
</td>
<td align="center">
<img src="doc/quickstart-cards/screen-tron2.jpg" width="220" alt="TRON2 Teleop — switch between sole-foot, wheel-foot and dual-arm forms; move with the keyboard."><br>
<a href="https://huggingface.co/spaces/limxdynamics/tron2-teleop"><b>TRON2 Teleop</b></a>
</td>
<td align="center">
<img src="doc/quickstart-cards/screen-oli.jpg" width="220" alt="Oli Teleop — full-size humanoid: walk with the keyboard, and wave hello at the press of a button."><br>
<a href="https://huggingface.co/spaces/limxdynamics/oli-teleop"><b>Oli Teleop</b></a>
</td>
<td align="center">
<img src="doc/quickstart-cards/screen-luna.jpg" width="220" alt="Luna Viewer — view Luna in 3D, play a dance, or drag each joint yourself."><br>
<a href="https://huggingface.co/spaces/limxdynamics/luna-viewer"><b>Luna Viewer</b></a>
</td>
</tr>
</table>

**Run it locally:** [10-minute guide: run a trained policy in simulation →](doc/quickstart.md)

<h2 id="built-with-limx">Built with LimX</h2>

**[Awesome LimX: papers, code, datasets, competition results and industry deployments built on LimX robots →](https://github.com/limxdynamics/awesome-limx)**

<a id="open-source-projects"></a>

<p align="center"><a href="https://github.com/limxdynamics/limxdynamics/blob/main/doc/wechat_qr.png"><img src="https://img.shields.io/badge/Join%20Our%20WeChat%20Community-All%20Projects%20Welcome-07C160?style=for-the-badge&logo=wechat&logoColor=white" alt="WeChat Community"></a></p>
<p align="center"><sub>For partnership and procurement inquiries, contact <a href="mailto:opensource@limxdynamics.com">opensource@limxdynamics.com</a></sub></p>

<h2 id="robots">Robots</h2>

<table>
<tr><th></th><th id="tron1">TRON1</th><th id="tron2">TRON2</th><th id="oli">Oli</th><th id="luna">Luna</th></tr>
<tr><td><b>Models</b></td><td><a href="https://github.com/limxdynamics/tron1-robot-description">URDF / MJCF</a></td><td><a href="https://github.com/limxdynamics/tron2-robot-description">URDF / MJCF</a></td><td><a href="https://github.com/limxdynamics/humanoid-description">URDF / MJCF</a></td><td><a href="https://github.com/limxdynamics/luna-description">URDF / MJCF</a></td></tr>
<tr><td><b>Simulate</b></td><td><a href="https://github.com/limxdynamics/tron1-mujoco-sim">MuJoCo</a><br><a href="https://github.com/limxdynamics/tron1-gazebo-ros">Gazebo ROS 1</a><br><a href="https://github.com/limxdynamics/tron1-gazebo-ros2">Gazebo ROS 2</a></td><td><a href="https://github.com/limxdynamics/tron2_mujoco_sim">MuJoCo</a><br><a href="https://github.com/limxdynamics/tron2_gazebo_ros">Gazebo ROS 1</a><br><a href="https://github.com/limxdynamics/tron2_manipulation_controller">Dual-arm</a></td><td><a href="https://github.com/limxdynamics/humanoid-mujoco-sim">MuJoCo</a></td><td>—</td></tr>
<tr><td><b>Train</b></td><td><a href="https://github.com/limxdynamics/tron1-rl-isaaclab">Isaac Lab</a><br><a href="https://github.com/limxdynamics/tron1-rl-isaacgym">Isaac Gym</a></td><td><a href="https://github.com/limxdynamics/tron2_rl_lab">Isaac Lab</a><br><a href="https://github.com/limxdynamics/TRON2_YG_LAB">Isaac Lab (arm locked)</a></td><td><a href="https://github.com/limxdynamics/humanoid-rl-isaaclab">Isaac Lab</a></td><td><a href="https://github.com/limxdynamics/luna-beyondmimic">BeyondMimic</a></td></tr>
<tr><td><b>Deploy</b></td><td><a href="https://github.com/limxdynamics/tron1-rl-deploy-python">Python</a><br><a href="https://github.com/limxdynamics/tron1-rl-deploy-ros">ROS 1</a><br><a href="https://github.com/limxdynamics/tron1-rl-deploy-ros2">ROS 2</a><br><a href="https://github.com/limxdynamics/tron1-rl-deploy-arm">Arm</a></td><td><a href="https://github.com/limxdynamics/tron2_rl_deploy_python">Python</a><br><a href="https://github.com/limxdynamics/tron2_rl_deploy_ros">ROS 1</a></td><td><a href="https://github.com/limxdynamics/humanoid-rl-deploy-python">Python</a><br><a href="https://github.com/limxdynamics/humanoid-rl-deploy-cpp">C++</a><br><a href="https://github.com/limxdynamics/humanoid-rl-deploy-ros">ROS 1</a><br><a href="https://github.com/limxdynamics/humanoid-rl-deploy-ros2">ROS 2</a></td><td>—</td></tr>
<tr><td><b>Manipulate</b></td><td>—</td><td><a href="https://github.com/limxdynamics/tron2_openpi">OpenPI</a><br><a href="https://github.com/limxdynamics/tron2_env">Runtime</a><br><a href="https://github.com/limxdynamics/tron2_visual_grasp">Visual grasp</a></td><td>—</td><td>—</td></tr>
<tr><td><b>Navigate</b></td><td><a href="https://github.com/limxdynamics/tron1-ss">SLAM</a></td><td><a href="https://github.com/limxdynamics/tron2-navigation-ros2">ROS 2</a><br><a href="https://github.com/limxdynamics/tron2-navigation-pct-gpl">PCT planner</a><br><a href="https://github.com/limxdynamics/tron2-navigation-fastlio-gpl">FAST-LIO</a></td><td>—</td><td>—</td></tr>
<tr><td><b>More</b></td><td><a href="https://github.com/limxdynamics/tron1-agent">Voice agent</a></td><td>—</td><td><a href="https://github.com/limxdynamics/GMR">Motion retargeting</a></td><td><a href="https://github.com/limxdynamics/GMR">Motion retargeting</a></td></tr>
<tr><td><b>Tools (compatibility varies)</b></td><td colspan="4"><a href="https://github.com/limxdynamics/limxsdk-lowlevel">SDK</a> · <a href="https://github.com/limxdynamics/ros1-bridger">ROS 1 bridge</a> · <a href="https://github.com/limxdynamics/ros2-bridger">ROS 2 bridge</a> · <a href="https://github.com/limxdynamics/robot-visualization">Visualization</a> · <a href="https://github.com/limxdynamics/robot-joystick">Joystick</a> · <a href="https://github.com/limxdynamics/limx-cli">CLI (mainly Oli)</a> · <a href="https://github.com/limxdynamics/gradmotion-cli">Flux training CLI</a></td></tr>
</table>

<sub>Check each repository for robot support.</sub>

<details>
<summary><b id="vla-framework-fluxvla">VLA framework (FluxVLA)</b></summary>
<br>
<a href="https://github.com/FluxVLA/FluxMimir">FluxMimir (data)</a> · <a href="https://github.com/FluxVLA/FluxVLA">FluxVLA (training)</a> · <a href="https://github.com/FluxVLA/FluxDAgger">FluxDAgger (corrections)</a> · <a href="https://github.com/FluxVLA/FluxBisim">FluxBisim (simulation)</a> · <a href="https://github.com/FluxVLA/FluxThemis">FluxThemis (evaluation)</a>
</details>

<details>
<summary><b id="ecosystem--community">Ecosystem &amp; community</b></summary>
<br>
<a href="https://github.com/limxdynamics/awesome-limx">Awesome LimX</a> · <a href="https://github.com/limxdynamics/embodied-ai-insights">Monthly reports</a> · <a href="https://github.com/limxdynamics/troncamp-mani">TronCamp manipulation</a> · <a href="https://github.com/limxdynamics/troncamp-web-mani">TronCamp web</a> · <a href="https://github.com/limxdynamics/troncamp-web-locomotion">TronCamp locomotion</a> · <a href="https://github.com/limxdynamics/limxdynamics">Homepage</a>
</details>

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/limxdynamics/limxdynamics/main/stars-dark.svg?v=202612200615">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/limxdynamics/limxdynamics/main/stars.svg?v=202612200615">
    <img src="https://raw.githubusercontent.com/limxdynamics/limxdynamics/main/stars.svg?v=202612200615" alt="Total stars across all projects" width="720">
  </picture>
</p>

<p align="center"><a href="https://www.youtube.com/@LimXDynamics/featured">YouTube</a> · <a href="https://space.bilibili.com/1172054289">Bilibili</a> · <a href="https://www.douyin.com/user/MS4wLjABAAAAi4WtqIxdAP5iqbT4BSEgUWPu6g9h_Pl7VXaQOLfDeFK1LgZo5O4IbIknTVeL6Zq-?from_tab_name=main&relation=0&vid=7654443992867786011">Douyin</a> · <a href="https://www.xiaohongshu.com/user/profile/66e44fa8000000001d020784?xsec_token=ABnTSjc077y0Y9d7LrDkVdpR_IwBO36Dm_4eHTx1mXBE0=&xsec_source=pc_note">Xiaohongshu</a> · <a href="https://www.kuaishou.com/profile/3xvskq6dkc4puq6">Kuaishou</a> · <a href="https://x.com/LimX_Dynamics">X</a> · <a href="https://www.linkedin.com/company/limx-dynamics/home/">LinkedIn</a> · <a href="https://github.com/limxdynamics/limxdynamics/blob/main/doc/wechat_official_en.png">WeChat</a> · <a href="https://modelscope.cn/organization/LimXDynamics?tab=all">ModelScope</a> · <a href="https://career.limxdynamics.com/">Careers</a></p>
