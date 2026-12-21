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

<h1 align="center" id="빠른-시작">빠른 시작</h1>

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

<h1 align="center" id="limx로-만든-것들">LimX로 만든 것들</h1>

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

<h1 align="center" id="오픈소스-프로젝트">오픈소스 프로젝트</h1>

<p align="center"><a href="https://github.com/limxdynamics/limxdynamics/blob/main/doc/wechat_qr.png"><img src="https://img.shields.io/badge/Join%20Our%20WeChat%20Community-All%20Projects%20Welcome-07C160?style=for-the-badge&logo=wechat&logoColor=white" alt="WeChat Community"></a></p>
<p align="center"><sub>제휴 및 구매 문의: <a href="mailto:opensource@limxdynamics.com">opensource@limxdynamics.com</a></sub></p>

<h2 align="center">4종 로봇</h2>

<h3 align="center" id="tron1">TRON1</h3>

이족 로봇 — TRON1A와 TRON1B 두 가지 버전이 있으며, 포인트 풋, 솔 풋, 휠 풋 이족으로 구성할 수 있습니다.

<table width="100%">
<tr><th width="25%">하고 싶은 일</th><th width="75%">여기서 시작</th></tr>
<tr><td width="25%"><b>로봇 모델 받기</b></td><td width="75%"><a href="https://github.com/limxdynamics/tron1-robot-description">tron1-robot-description</a></td></tr>
<tr><td width="25%"><b>시뮬레이션에서 실행하기</b></td><td width="75%"><a href="https://github.com/limxdynamics/tron1-mujoco-sim">tron1-mujoco-sim</a> · <a href="https://github.com/limxdynamics/tron1-gazebo-ros">tron1-gazebo-ros</a> (ROS 1) · <a href="https://github.com/limxdynamics/tron1-gazebo-ros2">tron1-gazebo-ros2</a> (ROS 2)</td></tr>
<tr><td width="25%"><b>내 정책 학습하기</b></td><td width="75%"><a href="https://github.com/limxdynamics/tron1-rl-isaaclab">tron1-rl-isaaclab</a> (Isaac Lab) · <a href="https://github.com/limxdynamics/tron1-rl-isaacgym">tron1-rl-isaacgym</a> (Isaac Gym)</td></tr>
<tr><td width="25%"><b>RL 정책 배포하기</b></td><td width="75%"><a href="https://github.com/limxdynamics/tron1-rl-deploy-python">tron1-rl-deploy-python</a> · <a href="https://github.com/limxdynamics/tron1-rl-deploy-ros">tron1-rl-deploy-ros</a> (ROS 1) · <a href="https://github.com/limxdynamics/tron1-rl-deploy-ros2">tron1-rl-deploy-ros2</a> (ROS 2) · <a href="https://github.com/limxdynamics/tron1-rl-deploy-arm">tron1-rl-deploy-arm</a> (로봇 팔 장착)</td></tr>
<tr><td width="25%"><b>지도 작성, 위치 추정, 내비게이션</b></td><td width="75%"><a href="https://github.com/limxdynamics/tron1-ss">tron1-ss</a> (LiDAR SLAM과 경로 계획)</td></tr>
<tr><td width="25%"><b>로봇과 대화하기</b></td><td width="75%"><a href="https://github.com/limxdynamics/tron1-agent">tron1-agent</a> (음성 명령, LLM 대화)</td></tr>
</table>


<h3 align="center" id="tron2">TRON2</h3>

모듈형 로봇 — TRON2A와 TRON2B 두 가지 버전이 있으며, 솔 풋 이족, 휠 풋 이족, 양팔, 상하 조합 DASF 휴머노이드로 구성할 수 있습니다.

<table width="100%">
<tr><th width="25%">하고 싶은 일</th><th width="75%">여기서 시작</th></tr>
<tr><td width="25%"><b>로봇 모델 받기</b></td><td width="75%"><a href="https://github.com/limxdynamics/tron2-robot-description">tron2-robot-description</a> (TRON2A / TRON2B 전체 구성)</td></tr>
<tr><td width="25%"><b>시뮬레이션에서 실행하기</b></td><td width="75%"><a href="https://github.com/limxdynamics/tron2_mujoco_sim">tron2_mujoco_sim</a> · <a href="https://github.com/limxdynamics/tron2_gazebo_ros">tron2_gazebo_ros</a> (ROS Noetic) · <a href="https://github.com/limxdynamics/tron2_manipulation_controller">tron2_manipulation_controller</a> (양팔 시뮬레이션)</td></tr>
<tr><td width="25%"><b>내 정책 학습하기</b></td><td width="75%"><a href="https://github.com/limxdynamics/tron2_rl_lab">tron2_rl_lab</a> (Isaac Lab) · <a href="https://github.com/limxdynamics/TRON2_YG_LAB">TRON2_YG_LAB</a> (Isaac Lab; 팔은 고정 페이로드)</td></tr>
<tr><td width="25%"><b>RL 정책 배포하기</b></td><td width="75%"><a href="https://github.com/limxdynamics/tron2_rl_deploy_python">tron2_rl_deploy_python</a> (ONNX) · <a href="https://github.com/limxdynamics/tron2_rl_deploy_ros">tron2_rl_deploy_ros</a> (ROS Noetic)</td></tr>
<tr><td width="25%"><b>매니퓰레이션 / VLA</b></td><td width="75%"><a href="https://github.com/limxdynamics/tron2_openpi">tron2_openpi</a> + <a href="https://github.com/limxdynamics/tron2_env">tron2_env</a> (실제 로봇에서 pi0/pi0.5)</td></tr>
<tr><td width="25%"><b>비전 파지 데모 실행하기</b></td><td width="75%"><a href="https://github.com/limxdynamics/tron2_visual_grasp">tron2_visual_grasp</a> (OpenCV, CPU만 사용)</td></tr>
<tr><td width="25%"><b>자율 내비게이션</b></td><td width="75%"><a href="https://github.com/limxdynamics/tron2-navigation-ros2">tron2-navigation-ros2</a> (ROS 2 Humble) · <a href="https://github.com/limxdynamics/tron2-navigation-pct-gpl">tron2-navigation-pct-gpl</a> · <a href="https://github.com/limxdynamics/tron2-navigation-fastlio-gpl">tron2-navigation-fastlio-gpl</a></td></tr>
</table>


<h3 align="center" id="oli">Oli (HU_D04)</h3>

풀사이즈 휴머노이드 — 31자유도(다리 2×6, 허리 3, 팔 2×7, 머리 2). 정밀 손 장착 시 최대 53개 관절.

<table width="100%">
<tr><th width="25%">하고 싶은 일</th><th width="75%">여기서 시작</th></tr>
<tr><td width="25%"><b>로봇 모델 받기</b></td><td width="75%"><a href="https://github.com/limxdynamics/humanoid-description">humanoid-description</a></td></tr>
<tr><td width="25%"><b>시뮬레이션에서 실행하기</b></td><td width="75%"><a href="https://github.com/limxdynamics/humanoid-mujoco-sim">humanoid-mujoco-sim</a></td></tr>
<tr><td width="25%"><b>내 정책 학습하기</b></td><td width="75%"><a href="https://github.com/limxdynamics/humanoid-rl-isaaclab">humanoid-rl-isaaclab</a> (Isaac Lab)</td></tr>
<tr><td width="25%"><b>RL 정책 배포하기</b></td><td width="75%"><a href="https://github.com/limxdynamics/humanoid-rl-deploy-python">humanoid-rl-deploy-python</a> · <a href="https://github.com/limxdynamics/humanoid-rl-deploy-cpp">humanoid-rl-deploy-cpp</a> (순수 C++) · <a href="https://github.com/limxdynamics/humanoid-rl-deploy-ros">humanoid-rl-deploy-ros</a> (ROS 1) · <a href="https://github.com/limxdynamics/humanoid-rl-deploy-ros2">humanoid-rl-deploy-ros2</a> (ROS 2)</td></tr>
<tr><td width="25%"><b>사람의 동작 리타기팅하기</b></td><td width="75%"><a href="https://github.com/limxdynamics/GMR">GMR</a></td></tr>
</table>


<h3 align="center" id="luna">Luna (HU_L04)</h3>

풀사이즈 휴머노이드 — 27자유도(다리 2×6, 허리 3, 팔 2×5, 머리 2). 춤 같은 전신 동작을 수행.

<table width="100%">
<tr><th width="25%">하고 싶은 일</th><th width="75%">여기서 시작</th></tr>
<tr><td width="25%"><b>로봇 모델 받기</b></td><td width="75%"><a href="https://github.com/limxdynamics/luna-description">luna-description</a></td></tr>
<tr><td width="25%"><b>사람의 동작 리타기팅하기</b></td><td width="75%"><a href="https://github.com/limxdynamics/GMR">GMR</a></td></tr>
<tr><td width="25%"><b>내 동작 정책 학습하기</b></td><td width="75%"><a href="https://github.com/limxdynamics/luna-beyondmimic">luna-beyondmimic</a> (Isaac Lab)</td></tr>
</table>


<h2 align="center">도구와 생태계</h2>

<h3 align="center" id="sdk-및-도구">SDK 및 도구</h3>

<table width="100%">
<tr><th width="25%">하고 싶은 일</th><th width="75%">여기서 시작</th></tr>
<tr><td width="25%"><b>직접 컨트롤러 작성하기</b></td><td width="75%"><a href="https://github.com/limxdynamics/limxsdk-lowlevel">limxsdk-lowlevel</a> (C++와 Python 예제)</td></tr>
<tr><td width="25%"><b>여러 머신 간 ROS 브리지</b></td><td width="75%"><a href="https://github.com/limxdynamics/ros1-bridger">ros1-bridger</a> (Noetic) · <a href="https://github.com/limxdynamics/ros2-bridger">ros2-bridger</a> (Foxy / Humble / Jazzy / Lyrical)</td></tr>
<tr><td width="25%"><b>로봇 시각화하기</b></td><td width="75%"><a href="https://github.com/limxdynamics/robot-visualization">robot-visualization</a> (RViz, PlotJuggler)</td></tr>
<tr><td width="25%"><b>수동 조종하기</b></td><td width="75%"><a href="https://github.com/limxdynamics/robot-joystick">robot-joystick</a> (가상 게임패드)</td></tr>
<tr><td width="25%"><b>터미널 / AI 에이전트에서 명령하기</b></td><td width="75%"><a href="https://github.com/limxdynamics/limx-cli">limx-cli</a> (CLI + Scratch, JSON 출력)</td></tr>
<tr><td width="25%"><b>Flux 학습 프로젝트 / 작업 관리하기</b></td><td width="75%"><a href="https://github.com/limxdynamics/gradmotion-cli">gradmotion-cli</a> (Flux CLI <code>gm</code>: 학습 작업과 체크포인트)</td></tr>
</table>


<h3 align="center" id="vla-프레임워크fluxvla">VLA 프레임워크(FluxVLA)</h3>

구현지능을 위한 올인원 VLA 엔지니어링 플랫폼 — 데이터, 학습, 평가부터 실제 로봇 배포까지.

<table width="100%">
<tr><th width="25%">하고 싶은 일</th><th width="75%">여기서 시작</th></tr>
<tr><td width="25%"><b>데이터 변환·주석·버전 관리하기</b></td><td width="75%"><a href="https://github.com/FluxVLA/FluxMimir">FluxMimir</a> (오프라인 파이프라인, 자동 주석)</td></tr>
<tr><td width="25%"><b>VLA 정책 학습하기</b></td><td width="75%"><a href="https://github.com/FluxVLA/FluxVLA">FluxVLA</a> (올인원 플랫폼)</td></tr>
<tr><td width="25%"><b>사람의 수정에서 학습하기</b></td><td width="75%"><a href="https://github.com/FluxVLA/FluxDAgger">FluxDAgger</a> (인간 참여형, 양팔)</td></tr>
<tr><td width="25%"><b>양팔 매니퓰레이션 시뮬레이션과 평가</b></td><td width="75%"><a href="https://github.com/FluxVLA/FluxBisim">FluxBisim</a> (Isaac Sim 4.5; 자동 데이터 수집, 평가)</td></tr>
<tr><td width="25%"><b>VLA 정책 평가하기</b></td><td width="75%"><a href="https://github.com/FluxVLA/FluxThemis">FluxThemis</a> (시뮬레이션 + 실제 로봇)</td></tr>
</table>


<h3 align="center" id="생태계와-커뮤니티">생태계와 커뮤니티</h3>

<table width="100%">
<tr><th width="25%">하고 싶은 일</th><th width="75%">여기서 시작</th></tr>
<tr><td width="25%"><b>오픈소스 홈페이지 보기</b></td><td width="75%"><a href="https://github.com/limxdynamics/limxdynamics">limxdynamics</a></td></tr>
<tr><td width="25%"><b>다른 사람들이 LimX로 만든 것 보기</b></td><td width="75%"><a href="https://github.com/limxdynamics/awesome-limx">awesome-limx</a> (로봇별 페이지 1개)</td></tr>
<tr><td width="25%"><b>업계 동향 따라가기</b></td><td width="75%"><a href="https://github.com/limxdynamics/embodied-ai-insights">embodied-ai-insights</a> (월간 리포트)</td></tr>
<tr><td width="25%"><b>해커톤 / 대회 참가하기</b></td><td width="75%"><a href="https://github.com/limxdynamics/troncamp-mani">troncamp-mani</a> · <a href="https://github.com/limxdynamics/troncamp-web-mani">troncamp-web-mani</a> · <a href="https://github.com/limxdynamics/troncamp-web-locomotion">troncamp-web-locomotion</a></td></tr>
</table>
