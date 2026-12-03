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
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/limxdynamics/limxdynamics/main/stars-dark.svg?v=202612022242">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/limxdynamics/limxdynamics/main/stars.svg?v=202612022242">
    <img src="https://raw.githubusercontent.com/limxdynamics/limxdynamics/main/stars.svg?v=202612022242" alt="Total stars across all projects" width="720">
  </picture>
</p>

## 빠른 시작

**[10분 가이드: 학습된 정책을 시뮬레이션에서 실행하기(영어) →](doc/quickstart.md)**

설치 없이: [TRON1 Teleop](https://huggingface.co/spaces/limxdynamics/tron1-teleop) · [TRON2 Teleop](https://huggingface.co/spaces/limxdynamics/tron2-teleop) · [Oli Teleop](https://huggingface.co/spaces/limxdynamics/oli-teleop) · [Luna Viewer](https://huggingface.co/spaces/limxdynamics/luna-viewer)에서 Hugging Face의 공식 정책으로 브라우저에서 바로 로봇을 조종해 보세요.

LimX의 모든 스택은 같은 2-프로세스 구조입니다. **MuJoCo 시뮬레이터**와 **RL 컨트롤러**가 [LimX SDK](https://github.com/limxdynamics/limxsdk-lowlevel)를 통해 `127.0.0.1`에서 통신합니다. 접속 대상을 로봇 IP로 바꾸면 같은 코드로 실제 로봇을 구동할 수 있습니다.

## LimX로 만든 것들

**[Awesome LimX: LimX 로봇으로 만든 논문, 코드, 데이터셋, 대회 성적, 산업 도입 사례 →](https://github.com/limxdynamics/awesome-limx/blob/main/README_ko.md)**

로봇별로 찾기: [TRON1](https://github.com/limxdynamics/awesome-limx/blob/main/robots/TRON1_ko.md) · [TRON2](https://github.com/limxdynamics/awesome-limx/blob/main/robots/TRON2_ko.md) · [Oli](https://github.com/limxdynamics/awesome-limx/blob/main/robots/Oli_ko.md) · [Luna](https://github.com/limxdynamics/awesome-limx/blob/main/robots/Luna_ko.md) · [P1](https://github.com/limxdynamics/awesome-limx/blob/main/robots/P1_ko.md) · [W1](https://github.com/limxdynamics/awesome-limx/blob/main/robots/W1_ko.md)

## 오픈소스 프로젝트

<p align="center"><a href="https://github.com/limxdynamics/limxdynamics/blob/main/doc/wechat_qr.png"><img src="https://img.shields.io/badge/Join%20Our%20WeChat%20Community-All%20Projects%20Welcome-07C160?style=for-the-badge&logo=wechat&logoColor=white" alt="WeChat Community"></a></p>
<p align="center"><sub>제휴 및 구매 문의: <a href="mailto:opensource@limxdynamics.com">opensource@limxdynamics.com</a></sub></p>

<table class="table table-striped table-bordered table-vcenter"/>
    <tbody>
    <tr><th>플랫폼</th><th>유형</th><th> 저장소 </th> <th>설명</th> <th>Stars</th> </tr>
    <!-- Empty rows keep rowspan category cells on the default white stripe. -->
    <tr></tr>
    <tr>
        <td rowspan="3" class="font-weight-bold">생태계</td>
        <td align="center" >홈</td>
        <td align="center" ><a href="https://github.com/limxdynamics/limxdynamics"> limxdynamics </a></td>
        <td> LimX Dynamics 오픈소스 홈. 모든 공식 프로젝트, 10분 빠른 시작, 자동 갱신되는 Star·Fork 차트를 한곳에 모았습니다. </td>
        <td><a href="https://github.com/limxdynamics/limxdynamics"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__limxdynamics.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >Awesome 리스트</td>
        <td align="center" ><a href="https://github.com/limxdynamics/awesome-limx"> awesome-limx </a></td>
        <td> LimX 로봇과 LimX SDK로 만든 공개 성과 큐레이션 리스트: 논문, 오픈소스 코드, 데이터셋, 대회 성적, 산업 도입 사례. 로봇별 페이지 제공. </td>
        <td><a href="https://github.com/limxdynamics/awesome-limx"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__awesome-limx.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >리포트</td>
        <td align="center" ><a href="https://github.com/limxdynamics/embodied-ai-insights"> embodied-ai-insights </a></td>
        <td> 공개 GitHub 데이터를 바탕으로 한 Embodied AI 오픈소스 생태계 월간 리포트. 주요 로봇 기업의 Star 증가, 신규 저장소, 커뮤니티 활동을 추적합니다. </td>
        <td><a href="https://github.com/limxdynamics/embodied-ai-insights"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__embodied-ai-insights.json"/></a></td>
    </tr>
    <tr></tr>
    <tr>
        <td rowspan="14" class="font-weight-bold">TRON2</td>
        <td align="center" >로봇 모델</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron2-robot-description"> tron2-robot-description </a></td>
        <td> TRON2 각 변형의 로봇 모델 파일. URDF/xacro, MuJoCo XML, 메시, 선택형 USD를 포함하며 시뮬레이션, 시각화, 각종 도구에 사용할 수 있습니다. </td>
        <td><a href="https://github.com/limxdynamics/tron2-robot-description"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron2-robot-description.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >시뮬레이션</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron2_gazebo_ros"> tron2_gazebo_ros </a></td>
        <td> TRON2용 ROS Noetic + Gazebo 시뮬레이션 워크스페이스. 컨트롤러 통합, Sim-to-Real 검증, 배포를 지원합니다. </td>
        <td><a href="https://github.com/limxdynamics/tron2_gazebo_ros"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron2_gazebo_ros.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >시뮬레이션</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron2_mujoco_sim"> tron2_mujoco_sim </a></td>
        <td> TRON2용 <a href="https://mujoco.org"> MuJoCo </a> 시뮬레이션 도구. TRON2A·TRON2B의 SF, WF, DA, DACH, DASF를 지원하며 LimX SDK로 컨트롤러를 배포할 수 있습니다. </td>
        <td><a href="https://github.com/limxdynamics/tron2_mujoco_sim"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron2_mujoco_sim.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >학습</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron2_rl_lab"> tron2_rl_lab </a></td>
        <td> TRON2A용 <a href="https://isaac-sim.github.io/IsaacLab/"> Isaac Lab </a> 강화학습 스택. SF, WF, DASF(솔 풋, 휠 풋, 상하 결합 휴머노이드)를 지원합니다. </td>
        <td><a href="https://github.com/limxdynamics/tron2_rl_lab"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron2_rl_lab.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >학습</td>
        <td align="center" ><a href="https://github.com/limxdynamics/TRON2_YG_LAB"> TRON2_YG_LAB </a></td>
        <td> 6자유도 팔과 그리퍼가 달린 TRON2용 Isaac Lab 강화학습 스택. 보행 정책의 학습과 재생에 사용합니다. </td>
        <td><a href="https://github.com/limxdynamics/TRON2_YG_LAB"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__TRON2_YG_LAB.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >배포</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron2_rl_deploy_python"> tron2_rl_deploy_python </a></td>
        <td> TRON2용 Python 강화학습 배포 데모. ONNX 정책을 실행하며 MuJoCo 시뮬레이션과 실제 로봇을 지원합니다. </td>
        <td><a href="https://github.com/limxdynamics/tron2_rl_deploy_python"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron2_rl_deploy_python.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >배포</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron2_rl_deploy_ros"> tron2_rl_deploy_ros </a></td>
        <td> TRON2용 ROS Noetic 강화학습 배포 워크스페이스. 시뮬레이션과 실제 로봇을 위한 하드웨어, 컨트롤러, ONNX 런타임 패키지를 포함합니다. </td>
        <td><a href="https://github.com/limxdynamics/tron2_rl_deploy_ros"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron2_rl_deploy_ros.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >배포</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron2_env"> tron2_env </a></td>
        <td> OpenPI 배포용 TRON2 런타임 패키지. WebSocket 로봇 통신, 동작 실행, 관측 수집, 실제 로봇 매니퓰레이션용 RTC 유틸리티를 제공합니다. </td>
        <td><a href="https://github.com/limxdynamics/tron2_env"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron2_env.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >배포</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron2_openpi"> tron2_openpi </a></td>
        <td> 배포에 초점을 맞춘 OpenPI의 TRON2 파생판. TRON2 정책 변환, 배포 설정 템플릿, pi0/pi0.5 정책 서빙, 실제 로봇 클라이언트 예제를 추가했습니다. </td>
        <td><a href="https://github.com/limxdynamics/tron2_openpi"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron2_openpi.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >매니퓰레이션</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron2_manipulation_controller"> tron2_manipulation_controller </a></td>
        <td> TRON2 양팔 로봇의 로컬 시뮬레이션 및 SDK 검증 워크스페이스. <a href="https://mujoco.org"> MuJoCo </a> 모터 수준 시뮬레이터와 컨트롤러 런타임, WebSocket SDK를 결합했으며 VLA 궤적 재생과 한계 검사도 포함합니다. </td>
        <td><a href="https://github.com/limxdynamics/tron2_manipulation_controller"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron2_manipulation_controller.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >매니퓰레이션</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron2_visual_grasp"> tron2_visual_grasp </a></td>
        <td> TRON2의 비전 기반 이동 파지 데모. OpenCV만으로 테니스공을 찾아 다가가 무릎을 꿇고 손목의 RealSense D405로 집습니다. GPU나 신경망 없이 CPU만으로 동작합니다. </td>
        <td><a href="https://github.com/limxdynamics/tron2_visual_grasp"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron2_visual_grasp.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >내비게이션</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron2-navigation-ros2"> tron2-navigation-ros2 </a></td>
        <td> TRON2용 ROS 2 Humble 내비게이션 통합. 양산용 SCAN-Planner 일부, RoboSense LiDAR 드라이버, 안전·배포 도구를 포함하며 GPL 구성 요소는 관련 저장소에 있습니다. </td>
        <td><a href="https://github.com/limxdynamics/tron2-navigation-ros2"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron2-navigation-ros2.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >내비게이션</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron2-navigation-pct-gpl"> tron2-navigation-pct-gpl </a></td>
        <td> tron2-navigation-ros2용 PCT 플래너 소스(GPL-2.0-or-later). </td>
        <td><a href="https://github.com/limxdynamics/tron2-navigation-pct-gpl"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron2-navigation-pct-gpl.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >내비게이션</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron2-navigation-fastlio-gpl"> tron2-navigation-fastlio-gpl </a></td>
        <td> tron2-navigation-ros2용 FAST-LIO ROS 2 소스(GPL-2.0-only). </td>
        <td><a href="https://github.com/limxdynamics/tron2-navigation-fastlio-gpl"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron2-navigation-fastlio-gpl.json"/></a></td>
    </tr>
    <tr></tr>
    <tr>
        <td rowspan="7" class="font-weight-bold">Oli</td>
        <td align="center" >로봇 모델</td>
        <td align="center" ><a href="https://github.com/limxdynamics/humanoid-description"> humanoid-description </a></td>
        <td> URDF, USD, XML을 포함한 로봇 모델 파일. 시뮬레이션, 학습 등에 사용할 수 있습니다. </td>
        <td><a href="https://github.com/limxdynamics/humanoid-description"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__humanoid-description.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >시뮬레이션</td>
        <td align="center" ><a href="https://github.com/limxdynamics/humanoid-mujoco-sim"> humanoid-mujoco-sim </a></td>
        <td> Oli용 <a href="https://mujoco.org"> MuJoCo </a> 시뮬레이션 도구. 로봇 알고리즘의 Sim-to-Real 검증과 배포를 빠르게 할 수 있습니다. </td>
        <td><a href="https://github.com/limxdynamics/humanoid-mujoco-sim"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__humanoid-mujoco-sim.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >학습</td>
        <td align="center" ><a href="https://github.com/limxdynamics/humanoid-rl-isaaclab"> humanoid-rl-isaaclab </a></td>
        <td> Oli 휴머노이드 전용 강화학습 프레임워크. <a href="https://isaac-sim.github.io/IsaacLab/"> Isaac Lab </a> 기반으로 시뮬레이션과 학습 도구를 갖추고 Sim-to-Real 보행을 지원합니다. </td>
        <td><a href="https://github.com/limxdynamics/humanoid-rl-isaaclab"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__humanoid-rl-isaaclab.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >배포</td>
        <td align="center" ><a href="https://github.com/limxdynamics/humanoid-rl-deploy-python"> humanoid-rl-deploy-python </a></td>
        <td> 학습된 모델을 Oli에 배포하는 과정을 간소화하는 Python 강화학습 배포 알고리즘. </td>
        <td><a href="https://github.com/limxdynamics/humanoid-rl-deploy-python"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__humanoid-rl-deploy-python.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >배포</td>
        <td align="center" ><a href="https://github.com/limxdynamics/humanoid-rl-deploy-cpp"> humanoid-rl-deploy-cpp </a></td>
        <td> ROS1/ROS2가 필요 없을 때 학습된 모델을 빠르게 배포할 수 있는 경량 C++ 프레임워크. </td>
        <td><a href="https://github.com/limxdynamics/humanoid-rl-deploy-cpp"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__humanoid-rl-deploy-cpp.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >배포</td>
        <td align="center" ><a href="https://github.com/limxdynamics/humanoid-rl-deploy-ros2"> humanoid-rl-deploy-ros2 </a></td>
        <td> <a href="https://www.ros.org">ROS2</a> 기반 강화학습 배포 프레임워크. 학습된 모델을 Oli에 빠르게 배포할 수 있습니다. </td>
        <td><a href="https://github.com/limxdynamics/humanoid-rl-deploy-ros2"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__humanoid-rl-deploy-ros2.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >배포</td>
        <td align="center" ><a href="https://github.com/limxdynamics/humanoid-rl-deploy-ros"> humanoid-rl-deploy-ros </a></td>
        <td> <a href="https://www.ros.org">ROS1</a> 기반 강화학습 배포 프레임워크. 학습된 모델을 Oli에 빠르게 배포할 수 있습니다. </td>
        <td><a href="https://github.com/limxdynamics/humanoid-rl-deploy-ros"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__humanoid-rl-deploy-ros.json"/></a></td>
    </tr>
    <tr></tr>
    <tr>
        <td rowspan="3" class="font-weight-bold">Luna</td>
        <td align="center" >로봇 모델</td>
        <td align="center" ><a href="https://github.com/limxdynamics/luna-description"> luna-description </a></td>
        <td> LimX Luna 휴머노이드 로봇 모델: URDF, MuJoCo MJCF, 두 가지 NVIDIA USD(직렬판과 폐루프판). 시뮬레이션, 시각화, 각종 도구에 사용합니다. </td>
        <td><a href="https://github.com/limxdynamics/luna-description"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__luna-description.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >알고리즘</td>
        <td align="center" ><a href="https://github.com/limxdynamics/luna-beyondmimic"> luna-beyondmimic </a></td>
        <td> BeyondMimic 기반 전신 동작 학습 프레임워크. 사람의 춤 동작에서 Isaac Lab으로 배포 가능한 정책까지, LimX Luna에게 춤을 가르칩니다. </td>
        <td><a href="https://github.com/limxdynamics/luna-beyondmimic"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__luna-beyondmimic.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >알고리즘</td>
        <td align="center" ><a href="https://github.com/limxdynamics/GMR"> GMR </a></td>
        <td> GMR(General Motion Retargeting)의 LimX Dynamics 포크. 사람의 동작(SMPL-X/BVH/Xsens/OptiTrack)을 LimX 휴머노이드(OLI EDU, Luna)와 17종 이상의 다른 로봇으로 CPU에서 실시간 리타기팅합니다. </td>
        <td><a href="https://github.com/limxdynamics/GMR"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__GMR.json"/></a></td>
    </tr>
    <tr></tr>
    <tr>
        <td rowspan="12" class="font-weight-bold">TRON1</td>
        <td align="center" >로봇 모델</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron1-robot-description"> tron1-robot-description </a></td>
        <td> TRON1 각 변형의 로봇 모델 파일. 포인트 풋과 휠 레그 로봇의 URDF/xacro, MuJoCo XML, 메시를 포함합니다. </td>
        <td><a href="https://github.com/limxdynamics/tron1-robot-description"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron1-robot-description.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >시뮬레이션</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron1-gazebo-ros"> tron1-gazebo-ros </a></td>
        <td> TRON1용 <a href="https://www.ros.org"> ROS1 기반</a> 시뮬레이션 도구. 로봇 알고리즘의 Sim-to-Real 검증과 배포를 빠르게 할 수 있습니다. </td>
        <td><a href="https://github.com/limxdynamics/tron1-gazebo-ros"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron1-gazebo-ros.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >시뮬레이션</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron1-gazebo-ros2"> tron1-gazebo-ros2 </a></td>
        <td> TRON1용 <a href="https://www.ros.org"> ROS2 기반</a> 시뮬레이션 도구. 로봇 알고리즘의 Sim-to-Real 검증과 배포를 빠르게 할 수 있습니다. </td>
        <td><a href="https://github.com/limxdynamics/tron1-gazebo-ros2"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron1-gazebo-ros2.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >시뮬레이션</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron1-mujoco-sim"> tron1-mujoco-sim </a></td>
        <td> TRON1용 <a href="https://mujoco.org"> MuJoCo </a> 시뮬레이션 도구. 로봇 알고리즘의 Sim-to-Real 검증과 배포를 빠르게 할 수 있습니다. </td>
        <td><a href="https://github.com/limxdynamics/tron1-mujoco-sim"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron1-mujoco-sim.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >학습</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron1-rl-isaaclab"> tron1-rl-isaaclab </a></td>
        <td> TRON1 전용 강화학습 프레임워크. <a href="https://isaac-sim.github.io/IsaacLab/"> Isaac Lab </a> 기반으로 시뮬레이션과 학습 도구를 갖추고 다양한 환경에서의 강화학습을 지원합니다. </td>
        <td><a href="https://github.com/limxdynamics/tron1-rl-isaaclab"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron1-rl-isaaclab.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >학습</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron1-rl-isaacgym"> tron1-rl-isaacgym </a></td>
        <td> TRON1 전용 강화학습 프레임워크. <a href="https://developer.nvidia.com/isaac-gym"> Isaac Gym </a> 기반으로 시뮬레이션과 학습 도구를 갖추고 다양한 환경에서의 강화학습을 지원합니다. </td>
        <td><a href="https://github.com/limxdynamics/tron1-rl-isaacgym"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron1-rl-isaacgym.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >배포</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron1-rl-deploy-ros"> tron1-rl-deploy-ros </a></td>
        <td> <a href="https://www.ros.org"> ROS1 </a> 기반 강화학습 배포 프레임워크. 학습된 모델을 빠르게 배포할 수 있습니다. </td>
        <td><a href="https://github.com/limxdynamics/tron1-rl-deploy-ros"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron1-rl-deploy-ros.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >배포</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron1-rl-deploy-ros2"> tron1-rl-deploy-ros2 </a></td>
        <td> <a href="https://www.ros.org"> ROS2 </a> 기반 강화학습 배포 프레임워크. 학습된 모델을 빠르게 배포할 수 있습니다. </td>
        <td><a href="https://github.com/limxdynamics/tron1-rl-deploy-ros2"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron1-rl-deploy-ros2.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >배포</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron1-rl-deploy-python"> tron1-rl-deploy-python </a></td>
        <td> Python으로 학습된 모델의 배포를 간소화하는 강화학습 배포 알고리즘. </td>
        <td><a href="https://github.com/limxdynamics/tron1-rl-deploy-python"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron1-rl-deploy-python.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >배포</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron1-rl-deploy-arm"> tron1-rl-deploy-arm </a></td>
        <td> ONNX 런타임 기반의 TRON1 팔 컨트롤러용 강화학습 배포 프레임워크. </td>
        <td><a href="https://github.com/limxdynamics/tron1-rl-deploy-arm"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron1-rl-deploy-arm.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >내비게이션</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron1-ss"> tron1-ss </a></td>
        <td> TRON1용 ROS Noetic 기반 SLAM 및 자율 내비게이션 스택. LiDAR 매핑, 위치 추정, 경로 계획을 지원합니다. </td>
        <td><a href="https://github.com/limxdynamics/tron1-ss"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron1-ss.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >에이전트</td>
        <td align="center" ><a href="https://github.com/limxdynamics/tron1-agent"> tron1-agent </a></td>
        <td> Tron 로봇용 실시간 음성 대화 에이전트. LLM 기반 대화, 음성 인식(FunASR), TTS, 도구 호출, 작업 관리. </td>
        <td><a href="https://github.com/limxdynamics/tron1-agent"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__tron1-agent.json"/></a></td>
    </tr>
    <tr>
        <td rowspan="5" class="font-weight-bold">VLA</td>
        <td align="center" >데이터</td>
        <td align="center" ><a href="https://github.com/FluxVLA/FluxMimir"> FluxMimir </a></td>
        <td> 로봇의 원시 기록을 버전 관리되는 표준 데이터셋으로 바꾸는 오프라인 데이터 파이프라인. 포맷 변환, 1인칭 영상에서 로봇 시점으로의 합성, 자동 주석. </td>
        <td><a href="https://github.com/FluxVLA/FluxMimir"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2FFluxVLA__FluxMimir.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >알고리즘</td>
        <td align="center" ><a href="https://github.com/FluxVLA/FluxVLA"> FluxVLA </a></td>
        <td> 데이터 수집부터 실제 로봇 배포까지 아우르는 Embodied AI용 올인원 VLA 엔지니어링 플랫폼. </td>
        <td><a href="https://github.com/FluxVLA/FluxVLA"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2FFluxVLA__FluxVLA.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >알고리즘</td>
        <td align="center" ><a href="https://github.com/FluxVLA/FluxDAgger"> FluxDAgger </a></td>
        <td> 양팔 매니퓰레이션을 위한 모델 독립적 DAgger 파이프라인. 임의의 VLA·보상 모델과 함께 쓸 수 있는 사람 참여형 데이터 수집. </td>
        <td><a href="https://github.com/FluxVLA/FluxDAgger"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2FFluxVLA__FluxDAgger.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >시뮬레이션</td>
        <td align="center" ><a href="https://github.com/FluxVLA/FluxBisim"> FluxBisim </a></td>
        <td> FluxVLA용 IsaacSim 기반 양팔 매니퓰레이션 시뮬레이션. </td>
        <td><a href="https://github.com/FluxVLA/FluxBisim"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2FFluxVLA__FluxBisim.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >평가</td>
        <td align="center" ><a href="https://github.com/FluxVLA/FluxThemis"> FluxThemis </a></td>
        <td> 같은 버전 관리 모델 인터페이스로 VLA 정책을 시뮬레이션과 실제 로봇에서 평가하는 벤치마크 프레임워크. 에피소드 중단·재개를 지원합니다. </td>
        <td><a href="https://github.com/FluxVLA/FluxThemis"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2FFluxVLA__FluxThemis.json"/></a></td>
    </tr>
    <tr></tr>
    <tr>
        <td rowspan="7" class="font-weight-bold">SDK 및 도구</td>
        <td align="center" >SDK</td>
        <td align="center" ><a href="https://github.com/limxdynamics/limxsdk-lowlevel"> limxsdk-lowlevel </a></td>
        <td> 로봇과 직접 통신하는 저수준 SDK(모터, 센서, 실시간 제어). 위의 시뮬레이션·배포 저장소에서 사용합니다. </td>
        <td><a href="https://github.com/limxdynamics/limxsdk-lowlevel"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__limxsdk-lowlevel.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >시각화</td>
        <td align="center" ><a href="https://github.com/limxdynamics/robot-visualization"> robot-visualization </a></td>
        <td> RViz/PlotJuggler로 관절 상태, IMU, 힘 센서, 동작 궤적을 실시간으로 시각화하는 도구. </td>
        <td><a href="https://github.com/limxdynamics/robot-visualization"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__robot-visualization.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >브리지</td>
        <td align="center" ><a href="https://github.com/limxdynamics/ros1-bridger"> ros1-bridger </a></td>
        <td> 개발용 PC를 LimX 로봇 네트워크에 연결하는 ROS1 통신 브리지(x86_64·aarch64, Noetic). </td>
        <td><a href="https://github.com/limxdynamics/ros1-bridger"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__ros1-bridger.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >브리지</td>
        <td align="center" ><a href="https://github.com/limxdynamics/ros2-bridger"> ros2-bridger </a></td>
        <td> 개발용 PC를 LimX 로봇 네트워크에 연결하는 ROS2 통신 브리지(x86_64·aarch64, Foxy/Humble/Jazzy/Lyrical). </td>
        <td><a href="https://github.com/limxdynamics/ros2-bridger"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__ros2-bridger.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >도구</td>
        <td align="center" ><a href="https://github.com/limxdynamics/robot-joystick"> robot-joystick </a></td>
        <td> 시뮬레이션과 실제 로봇의 수동 조작에 쓰는 크로스플랫폼 가상 조이스틱. </td>
        <td><a href="https://github.com/limxdynamics/robot-joystick"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__robot-joystick.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >CLI</td>
        <td align="center" ><a href="https://github.com/limxdynamics/limx-cli"> limx-cli </a></td>
        <td> LimX 로봇용 CLI 도구 및 Scratch 비주얼 프로그래밍 브리지. AI 에이전트 연동을 위한 JSON 출력을 지원합니다. </td>
        <td><a href="https://github.com/limxdynamics/limx-cli"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__limx-cli.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >CLI</td>
        <td align="center" ><a href="https://github.com/limxdynamics/gradmotion-cli"> gradmotion-cli </a></td>
        <td> LimX 로봇에서 GradMotion 전신 동작 생성을 사용하는 CLI 도구. AI 에이전트 연동을 지원합니다. </td>
        <td><a href="https://github.com/limxdynamics/gradmotion-cli"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__gradmotion-cli.json"/></a></td>
    </tr>
    <tr></tr>
    <tr>
        <td rowspan="3" class="font-weight-bold">TronCamp</td>
        <td align="center" >이벤트</td>
        <td align="center" ><a href="https://github.com/limxdynamics/troncamp-mani"> troncamp-mani </a></td>
        <td> TronCamp ACT 4과제 참가자 키트. Tron2 양팔 / RoboTwin / 단일 GPU ACT를 자체 완결형 패키지로 묶었으며, 난이도가 올라가는 4가지 매니퓰레이션 과제의 설정, 스타터, 평가를 포함합니다. </td>
        <td><a href="https://github.com/limxdynamics/troncamp-mani"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__troncamp-mani.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >웹</td>
        <td align="center" ><a href="https://github.com/limxdynamics/troncamp-web-mani"> troncamp-web-mani </a></td>
        <td> TronCamp 해커톤 공개 사이트. 과제 설명, T1~T4 자유도 단계, 프로세스 내 평가, 토큰 익명 리더보드. </td>
        <td><a href="https://github.com/limxdynamics/troncamp-web-mani"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__troncamp-web-mani.json"/></a></td>
    </tr>
    <tr>
        <td align="center" >웹</td>
        <td align="center" ><a href="https://github.com/limxdynamics/troncamp-web-locomotion"> troncamp-web-locomotion </a></td>
        <td> TRON2를 사용하는 TronCamp 보행 트랙 웹사이트. </td>
        <td><a href="https://github.com/limxdynamics/troncamp-web-locomotion"><img alt="Stars" src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Frepos%2Flimxdynamics__troncamp-web-locomotion.json"/></a></td>
    </tr>
    </tbody>
</table>