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

LimX Dynamics(逐际动力)는 풀사이즈 휴머노이드 로봇에 집중하는 범용 로봇 기업으로, 이족·사족 로봇 등 혁신적인 제품을 개발해 왔습니다.

LimX Dynamics는 Embodied AI를 통한 파괴적 혁신에 힘쓰며, 범용 인공지능(AGI)의 일반화 능력을 물리 세계에서 발휘하는 것을 목표로 합니다. 핵심 소프트웨어·하드웨어 기술의 혁신과 휴머노이드 로봇을 위한 독자적인 파운데이션 모델 구축을 바탕으로, 혁신가와 통합 사업자를 위한 이동·조작(loco-manipulation) 로봇 플랫폼과 Embodied AI 툴킷을 제공합니다. 연구개발, 제조, 상업 서비스, 가정 서비스 등 B2B·B2C 전반에서 Embodied AI의 폭넓은 활용을 추진하고 있습니다.

<div align="center">
<p align="center">
  <a href="https://www.youtube.com/@LimXDynamics/featured"><img src="https://img.shields.io/badge/YouTube-24292f?style=flat&logo=youtube&logoColor=white&logoSize=auto" alt="YouTube" height="24"></a>&nbsp;
  <a href="https://space.bilibili.com/1172054289"><img src="https://img.shields.io/badge/Bilibili-24292f?style=flat&logo=bilibili&logoColor=white&logoSize=auto" alt="Bilibili" height="24"></a>&nbsp;
  <a href="https://www.douyin.com/user/MS4wLjABAAAAi4WtqIxdAP5iqbT4BSEgUWPu6g9h_Pl7VXaQOLfDeFK1LgZo5O4IbIknTVeL6Zq-?from_tab_name=main&relation=0&vid=7654443992867786011"><img src="https://img.shields.io/badge/Douyin-24292f?style=flat&logo=tiktok&logoColor=white&logoSize=auto" alt="Douyin" height="24"></a>&nbsp;
  <a href="https://www.xiaohongshu.com/user/profile/66e44fa8000000001d020784?xsec_token=ABnTSjc077y0Y9d7LrDkVdpR_IwBO36Dm_4eHTx1mXBE0=&xsec_source=pc_note"><img src="https://img.shields.io/badge/Xiaohongshu-24292f?style=flat&logo=xiaohongshu&logoColor=white&logoSize=auto" alt="Xiaohongshu" height="24"></a>&nbsp;
  <a href="https://www.kuaishou.com/profile/3xvskq6dkc4puq6"><img src="https://img.shields.io/badge/Kuaishou-24292f?style=flat&logo=kuaishou&logoColor=white&logoSize=auto" alt="Kuaishou" height="24"></a>&nbsp;
  <a href="https://x.com/LimX_Dynamics"><img src="https://img.shields.io/badge/X-24292f?style=flat&logo=x&logoColor=white&logoSize=auto" alt="X" height="24"></a>&nbsp;
  <a href="https://www.linkedin.com/company/limx-dynamics/home/"><img src="https://img.shields.io/badge/LinkedIn-24292f?style=flat&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iI2ZmZiIgZD0iTTIwLjQ0NyAyMC40NTJoLTMuNTU0di01LjU2OWMwLTEuMzI4LS4wMjctMy4wMzctMS44NTItMy4wMzctMS44NTMgMC0yLjEzNiAxLjQ0NS0yLjEzNiAyLjkzOXY1LjY2N0g5LjM1MVY5aDMuNDE0djEuNTYxaC4wNDZjLjQ3Ny0uOSAxLjYzNy0xLjg1IDMuMzctMS44NSAzLjYwMSAwIDQuMjY3IDIuMzcgNC4yNjcgNS40NTV2Ni4yODZ6TTUuMzM3IDcuNDMzYy0xLjE0NCAwLTIuMDYzLS45MjYtMi4wNjMtMi4wNjUgMC0xLjEzOC45Mi0yLjA2MyAyLjA2My0yLjA2MyAxLjE0IDAgMi4wNjQuOTI1IDIuMDY0IDIuMDYzIDAgMS4xMzktLjkyNSAyLjA2NS0yLjA2NCAyLjA2NXptMS43ODIgMTMuMDE5SDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyNSAweiIvPjwvc3ZnPg%3D%3D" alt="LinkedIn" height="24"></a>&nbsp;
  <a href="https://github.com/limxdynamics/limxdynamics/blob/main/doc/wechat_official_en.png"><img src="https://img.shields.io/badge/WeChat-24292f?style=flat&logo=wechat&logoColor=white&logoSize=auto" alt="WeChat" height="24"></a>
</p>

<p align="center">
  <a href="https://huggingface.co/limxdynamics"><img src="https://img.shields.io/badge/HuggingFace-24292f?style=flat&logo=huggingface&logoColor=white&logoSize=auto" alt="HuggingFace" height="24"></a>&nbsp;
  <a href="https://modelscope.cn/organization/LimXDynamics?tab=all"><img src="https://img.shields.io/badge/ModelScope-24292f?style=flat&logo=modelscope&logoColor=white&logoSize=auto" alt="ModelScope" height="24"></a>&nbsp;
  <a href="https://www.limxdynamics.com/"><img src="https://img.shields.io/badge/Website-24292f?style=flat&logo=googlechrome&logoColor=white&logoSize=auto" alt="Website" height="24"></a>&nbsp;
  <a href="https://career.limxdynamics.com/"><img src="https://img.shields.io/badge/Careers-24292f?style=flat&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgc3Ryb2tlPSIjZmZmIiBzdHJva2Utd2lkdGg9IjIiIHN0cm9rZS1saW5lY2FwPSJyb3VuZCIgc3Ryb2tlLWxpbmVqb2luPSJyb3VuZCI%2BPHJlY3QgeD0iMyIgeT0iNy41IiB3aWR0aD0iMTgiIGhlaWdodD0iMTIuNSIgcng9IjIiLz48cGF0aCBkPSJNOC41IDcuNVY2YTIgMiAwIDAgMSAyLTJoM2EyIDIgMCAwIDEgMiAydjEuNSIvPjwvc3ZnPg%3D%3D" alt="Careers" height="24"></a>
</p>

<p align="center">
  <a href="https://github.com/limxdynamics"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Fstars.json&style=flat&logo=github&logoSize=auto" alt="Stars" height="24"></a>&nbsp;
  <a href="https://github.com/limxdynamics"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Fforks.json&style=flat&logo=github&logoSize=auto" alt="Forks" height="24"></a>&nbsp;
  <a href="https://github.com/limxdynamics"><img src="https://badges.strrl.dev/years/limxdynamics?style=flat&logo=github&logoColor=white&logoSize=auto" alt="Years" height="24"></a>
</p>
</div>


<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/limxdynamics/limxdynamics/main/stars-dark.svg?v=202612200615">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/limxdynamics/limxdynamics/main/stars.svg?v=202612200615">
    <img src="https://raw.githubusercontent.com/limxdynamics/limxdynamics/main/stars.svg?v=202612200615" alt="Total stars across all projects" width="720">
  </picture>
</p>

<h2 align="center" id="빠른-시작">빠른 시작</h2>

**브라우저에서 바로 체험하세요 — 설치도, 로봇도 필요 없습니다.** 아래 링크에서 각 로봇의 온라인 체험을 열어 보세요.

<table align="center">
<tr>
<td align="center">
<img src="doc/quickstart-cards/screen-tron1.jpg" width="220" alt="TRON1 Teleop — 포인트 풋, 솔 풋, 휠 풋 형태를 수시로 전환하고 키보드로 걷기·회전."><br>
<a href="https://huggingface.co/spaces/limxdynamics/tron1-teleop"><b>TRON1 Teleop</b></a>
</td>
<td align="center">
<img src="doc/quickstart-cards/screen-tron2.jpg" width="220" alt="TRON2 Teleop — 솔 풋, 휠 풋, 양팔 형태를 수시로 전환하고 키보드로 이동."><br>
<a href="https://huggingface.co/spaces/limxdynamics/tron2-teleop"><b>TRON2 Teleop</b></a>
</td>
<td align="center">
<img src="doc/quickstart-cards/screen-oli.jpg" width="220" alt="Oli Teleop — 풀사이즈 휴머노이드. 키보드로 걷고, 버튼 하나로 손을 흔듭니다."><br>
<a href="https://huggingface.co/spaces/limxdynamics/oli-teleop"><b>Oli Teleop</b></a>
</td>
<td align="center">
<img src="doc/quickstart-cards/screen-luna.jpg" width="220" alt="Luna Viewer — Luna를 3D로 보기, 춤 재생, 각 관절을 직접 드래그해 움직이기."><br>
<a href="https://huggingface.co/spaces/limxdynamics/luna-viewer"><b>Luna Viewer</b></a>
</td>
</tr>
</table>

**로컬에서 실행하기:** [10분 가이드: 학습된 정책을 시뮬레이션에서 실행하기 →](doc/quickstart_ko.md)

<h2 align="center" id="limx로-만든-것들">LimX로 만든 것들</h2>

<p align="center">
  <a href="https://github.com/limxdynamics/awesome-limx/blob/main/README_ko.md">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="doc/awesome-limx-banner-ko-dark-transparent.png">
      <source media="(prefers-color-scheme: light)" srcset="doc/awesome-limx-banner-ko.png">
      <img src="doc/awesome-limx-banner-ko.png" width="720" alt="Awesome LimX — LimX로 만든 것들">
    </picture>
  </a>
</p>

**[Awesome LimX: LimX 로봇으로 만든 논문, 코드, 데이터셋, 대회 성적, 산업 도입 사례 →](https://github.com/limxdynamics/awesome-limx/blob/main/README_ko.md)**

로봇별로 찾기: [TRON1](https://github.com/limxdynamics/awesome-limx/blob/main/robots/TRON1_ko.md) · [TRON2](https://github.com/limxdynamics/awesome-limx/blob/main/robots/TRON2_ko.md) · [Oli](https://github.com/limxdynamics/awesome-limx/blob/main/robots/Oli_ko.md) · [Luna](https://github.com/limxdynamics/awesome-limx/blob/main/robots/Luna_ko.md)

<h2 align="center" id="오픈소스-프로젝트">오픈소스 프로젝트</h2>

<p align="center"><a href="https://github.com/limxdynamics/limxdynamics/blob/main/doc/wechat_qr.png"><img src="https://img.shields.io/badge/Join%20Our%20WeChat%20Community-All%20Projects%20Welcome-07C160?style=for-the-badge&logo=wechat&logoColor=white" alt="WeChat Community"></a></p>
<p align="center"><sub>제휴 및 구매 문의: <a href="mailto:opensource@limxdynamics.com">opensource@limxdynamics.com</a></sub></p>

<h3 align="center" id="tron2">TRON2</h3>

모듈형 로봇 — TRON2A와 TRON2B 두 가지 버전이 있으며, 솔 풋 이족, 휠 풋 이족, 양팔, 상하 조합 DASF 휴머노이드로 구성할 수 있습니다.

| 하고 싶은 일 | SF / WF 이족 · DASF 휴머노이드 | 6자유도 팔 + 그리퍼 (YG) | 양팔 (DA / DACH) |
|---|---|---|---|
| **로봇 모델 받기** | [tron2-robot-description](https://github.com/limxdynamics/tron2-robot-description) | 같은 저장소 (모든 버전) | 같은 저장소 (모든 버전) |
| **시뮬레이션에서 실행하기** | [tron2_mujoco_sim](https://github.com/limxdynamics/tron2_mujoco_sim) (SF / WF / DASF) · [tron2_gazebo_ros](https://github.com/limxdynamics/tron2_gazebo_ros) (ROS Noetic; SF / WF만) | — | [tron2_mujoco_sim](https://github.com/limxdynamics/tron2_mujoco_sim) (DA / DACH) · [tron2_manipulation_controller](https://github.com/limxdynamics/tron2_manipulation_controller) (DACH_TRON2A; MuJoCo) |
| **내 정책 학습하기** | [tron2_rl_lab](https://github.com/limxdynamics/tron2_rl_lab) (Isaac Lab; TRON2A SF / WF / DASF) | [TRON2_YG_LAB](https://github.com/limxdynamics/TRON2_YG_LAB) (Isaac Lab; TRON2A, 팔과 그리퍼는 고정 페이로드이며 보행 정책만 학습) | — |
| **RL 정책 배포하기** | [tron2_rl_deploy_python](https://github.com/limxdynamics/tron2_rl_deploy_python) (ONNX; TRON2A SF / WF / DASF) · [tron2_rl_deploy_ros](https://github.com/limxdynamics/tron2_rl_deploy_ros) (ROS Noetic; TRON2A SF / WF만) | — | — |
| **매니퓰레이션 / VLA** | — | — | [tron2_openpi](https://github.com/limxdynamics/tron2_openpi) + [tron2_env](https://github.com/limxdynamics/tron2_env) (실제 로봇에서 pi0/pi0.5) · [tron2_manipulation_controller](https://github.com/limxdynamics/tron2_manipulation_controller) (시뮬레이션 + SDK, VLA 재생) |
| **비전 파지 데모 실행하기** | — | [tron2_visual_grasp](https://github.com/limxdynamics/tron2_visual_grasp) (WFYG_TRON2A; OpenCV, CPU만 사용) | — |
| **자율 내비게이션** | [tron2-navigation-ros2](https://github.com/limxdynamics/tron2-navigation-ros2) (ROS 2 Humble; TRON2 휠 풋) · [tron2-navigation-pct-gpl](https://github.com/limxdynamics/tron2-navigation-pct-gpl) · [tron2-navigation-fastlio-gpl](https://github.com/limxdynamics/tron2-navigation-fastlio-gpl) | — | — |

<h3 align="center" id="tron1">TRON1</h3>

이족 로봇 — TRON1A와 TRON1B 두 가지 버전이 있으며, 포인트 풋, 솔 풋, 휠 풋 이족으로 구성할 수 있습니다.

| 하고 싶은 일 | TRON1 |
|---|---|
| **로봇 모델 받기** | [tron1-robot-description](https://github.com/limxdynamics/tron1-robot-description) |
| **시뮬레이션에서 실행하기** | [tron1-mujoco-sim](https://github.com/limxdynamics/tron1-mujoco-sim) · [tron1-gazebo-ros](https://github.com/limxdynamics/tron1-gazebo-ros) (ROS 1) · [tron1-gazebo-ros2](https://github.com/limxdynamics/tron1-gazebo-ros2) (ROS 2) |
| **내 정책 학습하기** | [tron1-rl-isaaclab](https://github.com/limxdynamics/tron1-rl-isaaclab) (Isaac Lab) · [tron1-rl-isaacgym](https://github.com/limxdynamics/tron1-rl-isaacgym) (Isaac Gym) |
| **RL 정책 배포하기** | [tron1-rl-deploy-python](https://github.com/limxdynamics/tron1-rl-deploy-python) · [tron1-rl-deploy-ros](https://github.com/limxdynamics/tron1-rl-deploy-ros) (ROS 1) · [tron1-rl-deploy-ros2](https://github.com/limxdynamics/tron1-rl-deploy-ros2) (ROS 2) · [tron1-rl-deploy-arm](https://github.com/limxdynamics/tron1-rl-deploy-arm) (팔 컨트롤러) |
| **지도 작성, 위치 추정, 내비게이션** | [tron1-ss](https://github.com/limxdynamics/tron1-ss) (LiDAR SLAM, ROS Noetic) |
| **로봇과 대화하기** | [tron1-agent](https://github.com/limxdynamics/tron1-agent) (음성 명령, LLM 대화, TTS) |

<h3 align="center" id="oli">Oli</h3>

풀사이즈 휴머노이드 — 31자유도(다리 2×6, 허리 3, 팔 2×7, 머리 2). 정밀 손 장착 시 최대 53개 관절.

| 하고 싶은 일 | Oli |
|---|---|
| **로봇 모델 받기** | [humanoid-description](https://github.com/limxdynamics/humanoid-description) (URDF, MuJoCo MJCF, USD) |
| **시뮬레이션에서 실행하기** | [humanoid-mujoco-sim](https://github.com/limxdynamics/humanoid-mujoco-sim) |
| **내 정책 학습하기** | [humanoid-rl-isaaclab](https://github.com/limxdynamics/humanoid-rl-isaaclab) (Isaac Lab) |
| **RL 정책 배포하기** | [humanoid-rl-deploy-python](https://github.com/limxdynamics/humanoid-rl-deploy-python) · [humanoid-rl-deploy-cpp](https://github.com/limxdynamics/humanoid-rl-deploy-cpp) (순수 C++) · [humanoid-rl-deploy-ros](https://github.com/limxdynamics/humanoid-rl-deploy-ros) (ROS 1) · [humanoid-rl-deploy-ros2](https://github.com/limxdynamics/humanoid-rl-deploy-ros2) (ROS 2) |
| **사람의 동작 리타기팅하기** | [GMR](https://github.com/limxdynamics/GMR) |

<h3 align="center" id="luna">Luna</h3>

풀사이즈 휴머노이드 — 27자유도(다리 2×6, 허리 3, 팔 2×5, 머리 2). 춤 같은 전신 동작을 수행.

| 하고 싶은 일 | Luna |
|---|---|
| **로봇 모델 받기** | [luna-description](https://github.com/limxdynamics/luna-description) (URDF, MuJoCo MJCF, NVIDIA USD) |
| **사람의 동작 리타기팅하기** | [GMR](https://github.com/limxdynamics/GMR) |
| **동작 정책 학습하기(춤)** | [luna-beyondmimic](https://github.com/limxdynamics/luna-beyondmimic) (BeyondMimic, Isaac Lab) |

<h3 align="center" id="sdk-및-도구">SDK 및 도구</h3>

공용 도구와 인프라.

| 하고 싶은 일 | 도구 |
|---|---|
| **직접 컨트롤러 작성하기** | [limxsdk-lowlevel](https://github.com/limxdynamics/limxsdk-lowlevel) (C++와 Python) |
| **여러 머신 간 ROS 브리지** | [ros1-bridger](https://github.com/limxdynamics/ros1-bridger) (Noetic) · [ros2-bridger](https://github.com/limxdynamics/ros2-bridger) (Foxy / Humble / Jazzy / Lyrical) |
| **로봇 시각화하기** | [robot-visualization](https://github.com/limxdynamics/robot-visualization) (RViz, PlotJuggler) |
| **수동 조종하기** | [robot-joystick](https://github.com/limxdynamics/robot-joystick) (가상 게임패드) |
| **터미널 / AI 에이전트에서 명령하기** | [limx-cli](https://github.com/limxdynamics/limx-cli) (CLI + Scratch, JSON 출력) |
| **Flux 학습 프로젝트 / 작업 관리하기** | [gradmotion-cli](https://github.com/limxdynamics/gradmotion-cli) (Flux CLI `gm`: 프로젝트·학습 작업 생성, 실행, 로그, 체크포인트) |

<h3 align="center" id="vla-프레임워크fluxvla">VLA 프레임워크(FluxVLA)</h3>

구현지능을 위한 올인원 VLA 엔지니어링 플랫폼 — 데이터, 학습, 평가부터 실제 로봇 배포까지 전 과정을 아우릅니다. 다양한 VLA / WAM 모델, LIBERO·RoboCasa GR1·RoboTwin 같은 벤치마크, Franka(단팔/양팔)와 Oli 전신 같은 실제 로봇을 지원합니다.

| 하고 싶은 일 | 저장소 |
|---|---|
| **데이터 변환·주석·버전 관리하기** | [FluxMimir](https://github.com/FluxVLA/FluxMimir) (오프라인 파이프라인, 자동 주석) |
| **VLA 정책 학습하기** | [FluxVLA](https://github.com/FluxVLA/FluxVLA) (올인원 플랫폼) |
| **사람의 수정에서 학습하기** | [FluxDAgger](https://github.com/FluxVLA/FluxDAgger) (인간 참여형, 양팔) |
| **양팔 협동 매니퓰레이션 시뮬레이션·데이터 수집·평가** | [FluxBisim](https://github.com/FluxVLA/FluxBisim) (Isaac Sim 4.5.0: 스킬 조합, 자동 데이터 수집, 벤치마크 평가) |
| **정책 벤치마크** | [FluxThemis](https://github.com/FluxVLA/FluxThemis) (시뮬레이션 + 실제 로봇, 단일 모델 인터페이스) |

<h3 align="center" id="생태계와-커뮤니티">생태계와 커뮤니티</h3>

| | 프로젝트 |
|---|---|
| **홈페이지** | [limxdynamics](https://github.com/limxdynamics/limxdynamics) |
| **다른 사람들의 결과 보기** | [awesome-limx](https://github.com/limxdynamics/awesome-limx) (로봇별 페이지 1개) |
| **업계 동향 따라가기** | [embodied-ai-insights](https://github.com/limxdynamics/embodied-ai-insights) (월간 리포트) |
| **해커톤 / 대회** | [troncamp-mani](https://github.com/limxdynamics/troncamp-mani) · [troncamp-web-mani](https://github.com/limxdynamics/troncamp-web-mani) · [troncamp-web-locomotion](https://github.com/limxdynamics/troncamp-web-locomotion) |
