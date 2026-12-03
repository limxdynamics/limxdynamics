<h1 align="center">빠른 시작</h1>

<p align="center"><a href="quickstart.md">English</a> · <a href="quickstart_cn.md">中文</a> · <a href="quickstart_ja.md">日本語</a> · <a href="../README_ko.md">프로필로 돌아가기</a></p>

LimX의 모든 스택은 같은 구조입니다. **MuJoCo 시뮬레이터**와 **RL 컨트롤러** 두 프로세스가 LimX SDK([limxsdk-lowlevel](https://github.com/limxdynamics/limxsdk-lowlevel))를 통해 `127.0.0.1`에서 통신합니다. 시뮬레이션에서 실제 로봇으로 옮길 때는 이 주소만 바꾸면 됩니다. 가장 빠른 시작 방법은 학습된 정책이 시뮬레이션에서 움직이는 모습을 직접 보는 것입니다. 로봇도 GPU도 필요 없습니다.

<p align="center"><a href="https://github.com/limxdynamics/limxdynamics/blob/main/doc/wechat_qr.png"><img src="https://img.shields.io/badge/Join%20Our%20WeChat%20Community-All%20Projects%20Welcome-07C160?style=for-the-badge&logo=wechat&logoColor=white" alt="WeChat Community"></a></p>

## 로봇 선택

| 로봇 | 개요 | 로봇 없이 체험 | 브라우저에서 바로 체험(설치 불필요) |
|---|---|---|---|
| [**TRON1**](#tron1) | 포인트 풋, 솔 풋, 휠 풋 형태가 있는 이족 로봇 | MuJoCo에서 걷게 하기(약 10분) | [TRON1 Teleop](https://huggingface.co/spaces/limxdynamics/tron1-teleop) |
| [**TRON2**](#tron2) | 모듈형 로봇: 솔 풋 또는 휠 풋 이족, 양팔, DASF 휴머노이드 조합. TRON2A와 TRON2B | MuJoCo에서 걷게 하기 | [TRON2 Teleop](https://huggingface.co/spaces/limxdynamics/tron2-teleop) |
| [**Oli**(HU_D04)](#oli) | 31관절 풀사이즈 휴머노이드 | MuJoCo에서 서기, 손 흔들기, 걷기 | [Oli Teleop](https://huggingface.co/spaces/limxdynamics/oli-teleop) |
| [**Luna**(HU_L04)](#luna) | 27관절 휴머노이드. 춤 같은 전신 동작 | 30초 만에 모델 보기. 동작 학습에는 NVIDIA GPU 필요 | [Luna Viewer](https://huggingface.co/spaces/limxdynamics/luna-viewer) |

<a id="tron1"></a>

## TRON1

### 시뮬레이션에서 걷게 하기(약 10분)

Linux x86_64, Python 3.10~3.12.

```bash
git clone --recurse-submodules https://github.com/limxdynamics/tron1-mujoco-sim
git clone https://github.com/limxdynamics/tron1-rl-deploy-python

python3 -m venv ~/.venvs/limx-tron1 && source ~/.venvs/limx-tron1/bin/activate
# The SDK wheel also pulls in mujoco, onnxruntime, scipy, pyyaml and pygame
pip install tron1-mujoco-sim/limxsdk-lowlevel/python3/amd64/limxsdk-*.whl
```

```bash
# Terminal 1 — simulator
source ~/.venvs/limx-tron1/bin/activate
export ROBOT_TYPE=PF_TRON1A        # PF_* point-foot, SF_* sole-foot, WF_* wheel-foot
python tron1-mujoco-sim/simulator.py

# Terminal 2 — RL controller (ships with trained ONNX policies)
source ~/.venvs/limx-tron1/bin/activate
export ROBOT_TYPE=PF_TRON1A RL_TYPE=isaaclab
python tron1-rl-deploy-python/main.py
```

> 시뮬레이터를 켜면 로봇이 바로 넘어집니다. 컨트롤러가 실행되면 MuJoCo 창에서 **Backspace**를 누르세요. 로봇이 일어나 제자리걸음을 합니다. `./tron1-mujoco-sim/robot-joystick/robot-joystick`을 실행하면 가상 게임패드로 조종할 수 있습니다.

### 다음 단계

| 하고 싶은 일 | 시작점 |
|---|---|
| 내 보행 정책 학습하기(NVIDIA GPU) | [tron1-rl-isaaclab](https://github.com/limxdynamics/tron1-rl-isaaclab), 태스크 `Isaac-Limx-{PF,SF,WF}-Blind-Flat-v0`. 이미 Isaac Gym을 쓰고 있다면 [tron1-rl-isaacgym](https://github.com/limxdynamics/tron1-rl-isaacgym) |
| 실제 로봇에서 정책 실행하기 | 같은 컨트롤러의 접속 대상을 로봇으로: `python main.py <robot-ip>` |
| ROS / ROS 2에서 배포하기 | [tron1-rl-deploy-ros](https://github.com/limxdynamics/tron1-rl-deploy-ros) · [tron1-rl-deploy-ros2](https://github.com/limxdynamics/tron1-rl-deploy-ros2) |
| 지도 작성, 위치 추정, 내비게이션 | [tron1-ss](https://github.com/limxdynamics/tron1-ss)(LiDAR SLAM과 경로 계획) |
| 로봇과 대화하기 | [tron1-agent](https://github.com/limxdynamics/tron1-agent)(음성 명령과 LLM 대화) |

### TRON1로 다른 사람들이 만든 것

[Awesome LimX의 TRON1 페이지](https://github.com/limxdynamics/awesome-limx/blob/main/robots/TRON1_ko.md)에 TRON1을 사용한 공개 논문, 코드, 데이터셋, 대회 참가, 산업 도입 사례를 모았습니다. 하고 싶은 일과 가까운 프로젝트를 찾아 그 코드에서 시작하세요. *sim* 표시가 있는 항목은 시뮬레이션에서만 보여 준 것입니다. 직접 만든 것이 있다면 [등록해 주세요](https://github.com/limxdynamics/awesome-limx/issues/new?template=add-project.yml).

### TRON1 저장소 전체

```
tron1-robot-description ──► tron1-rl-isaaclab / tron1-rl-isaacgym ──► ONNX policy ──► tron1-mujoco-sim ──► tron1-rl-deploy-{ros, ros2, python} ──► TRON1
      (robot models)                  (train)                                       (sim-to-sim check)          (run on the real robot)
```

| 단계 | 저장소 | 설명 |
|---|---|---|
| 로봇 모델 | [tron1-robot-description](https://github.com/limxdynamics/tron1-robot-description) | ROS 1/2, MuJoCo, Gazebo용 URDF / Xacro / MJCF 모델 |
| 시뮬레이션 | [tron1-mujoco-sim](https://github.com/limxdynamics/tron1-mujoco-sim) | 실제 로봇과 같은 `limxsdk` 인터페이스를 가진 MuJoCo 시뮬레이터 |
| 시뮬레이션 | [tron1-gazebo-ros](https://github.com/limxdynamics/tron1-gazebo-ros) · [tron1-gazebo-ros2](https://github.com/limxdynamics/tron1-gazebo-ros2) | ROS Noetic · ROS 2 Iron 기반 Gazebo 시뮬레이션 |
| 학습 | [tron1-rl-isaaclab](https://github.com/limxdynamics/tron1-rl-isaaclab) | Isaac Lab 강화학습. 새 프로젝트에 권장 |
| 학습 | [tron1-rl-isaacgym](https://github.com/limxdynamics/tron1-rl-isaacgym) | Isaac Gym 강화학습 |
| 배포 | [tron1-rl-deploy-python](https://github.com/limxdynamics/tron1-rl-deploy-python) | Python 배포. 학습된 정책 포함 |
| 배포 | [tron1-rl-deploy-ros](https://github.com/limxdynamics/tron1-rl-deploy-ros) · [tron1-rl-deploy-ros2](https://github.com/limxdynamics/tron1-rl-deploy-ros2) | ROS Noetic · ROS 2 Iron 배포 |
| 배포 | [tron1-rl-deploy-arm](https://github.com/limxdynamics/tron1-rl-deploy-arm) | 팔이 달린 TRON1의 강화학습 배포 |
| 응용 | [tron1-ss](https://github.com/limxdynamics/tron1-ss) | LiDAR SLAM과 내비게이션: 지도 작성, 위치 추정, 경로 계획 |
| 응용 | [tron1-agent](https://github.com/limxdynamics/tron1-agent) | 음성 대화형 AI 에이전트: 음성 명령, LLM 대화, 로봇 동작 |

<a id="tron2"></a>

## TRON2

### 시뮬레이션에서 걷게 하기

Linux x86_64, Python 3.10 이상. 시뮬레이터는 [uv](https://docs.astral.sh/uv/)를 사용합니다(없다면 `curl -LsSf https://astral.sh/uv/install.sh | sh`로 설치). 로봇 모델 다운로드는 약 1.7GB입니다.

```bash
# Terminal 1 — simulator
git clone https://github.com/limxdynamics/tron2_mujoco_sim.git
cd tron2_mujoco_sim
git submodule update --init --depth 1 robot-description limxsdk-lowlevel robot-joystick
uv sync --extra sdk
ROBOT_TYPE=SF_TRON2A uv run simulator.py
```

```bash
# Terminal 2 — RL controller (ships with trained ONNX policies)
git clone --recurse-submodules https://github.com/limxdynamics/tron2_rl_deploy_python.git
cd tron2_rl_deploy_python
python3 -m venv ~/.venvs/limx-tron2 && source ~/.venvs/limx-tron2/bin/activate
pip install numpy scipy pyyaml onnxruntime pygame
pip install limxsdk-lowlevel/python3/amd64/limxsdk-*.whl
export ROBOT_TYPE=SF_TRON2A        # SF_TRON2A sole-foot, WF_TRON2A wheel-foot, DASF_TRON2A with arms; same value in both terminals
python3 main.py
```

> 컨트롤러가 연결되기 전에 로봇이 넘어집니다. **L1 + B**(준비), **L1 + Y**(시작)를 차례로 누른 뒤 MuJoCo 창에서 **Backspace**를 누르세요. 로봇이 선 자세로 다시 시작해 균형을 유지합니다. 왼쪽 스틱으로 이동하고 오른쪽 스틱으로 회전합니다.
>
> 게임패드가 없다면 세 번째 터미널에서 `tron2_mujoco_sim/robot-joystick/robot-joystick`을 실행해 가상 게임패드를 쓰세요. 그 창에서 **Q**가 L1, **L**이 B, **I**가 Y, **방향키**가 왼쪽 스틱입니다. 실제 게임패드는 `X` 모드의 Logitech F710을 사용하세요.

### 다음 단계

| 하고 싶은 일 | 시작점 |
|---|---|
| 내 보행 정책 학습하기(NVIDIA GPU) | [tron2_rl_lab](https://github.com/limxdynamics/tron2_rl_lab), 태스크 `Isaac-Limx-{SF,WF,DASF}-TRON2A-Blind-Flat-v0`. 6자유도 팔과 그리퍼 버전은 [TRON2_YG_LAB](https://github.com/limxdynamics/TRON2_YG_LAB) |
| 실제 로봇에서 정책 실행하기 | 같은 컨트롤러의 접속 대상을 로봇으로: `python3 main.py <robot-ip>` |
| ROS에서 배포하기 | [tron2_rl_deploy_ros](https://github.com/limxdynamics/tron2_rl_deploy_ros)(ROS Noetic) · Gazebo: [tron2_gazebo_ros](https://github.com/limxdynamics/tron2_gazebo_ros) |
| 매니퓰레이션 / VLA | [tron2_manipulation_controller](https://github.com/limxdynamics/tron2_manipulation_controller)(양팔 시뮬레이션 + SDK), [tron2_openpi](https://github.com/limxdynamics/tron2_openpi) + [tron2_env](https://github.com/limxdynamics/tron2_env)(실제 로봇에서 pi0/pi0.5), [FluxVLA](https://github.com/FluxVLA/FluxVLA) |
| 비전 파지 데모 전체 실행하기 | [tron2_visual_grasp](https://github.com/limxdynamics/tron2_visual_grasp): 테니스공을 찾아 다가가 무릎을 꿇고 집는 전 과정. OpenCV만 사용, CPU만으로 실제 로봇 없이도 동작(`./run.sh demo`) |
| 자율 내비게이션 | [tron2-navigation-ros2](https://github.com/limxdynamics/tron2-navigation-ros2)(ROS 2 Humble) |
| 로봇 모델 받기 | [tron2-robot-description](https://github.com/limxdynamics/tron2-robot-description)(TRON2A와 TRON2B의 URDF/xacro, MuJoCo XML, USD) |

### TRON2로 다른 사람들이 만든 것

[Awesome LimX의 TRON2 페이지](https://github.com/limxdynamics/awesome-limx/blob/main/robots/TRON2_ko.md)에 TRON2를 사용한 공개 논문, 코드, 데이터셋, 대회 참가, 산업 도입 사례를 모았습니다. 하고 싶은 일과 가까운 프로젝트를 찾아 그 코드에서 시작하세요. *sim* 표시가 있는 항목은 시뮬레이션에서만 보여 준 것입니다. 직접 만든 것이 있다면 [등록해 주세요](https://github.com/limxdynamics/awesome-limx/issues/new?template=add-project.yml).

<a id="oli"></a>

## Oli(HU_D04)

### 시뮬레이션에서 서기, 손 흔들기, 걷기

Linux x86_64, Python 3.8 이상.

```bash
mkdir -p ~/limx_ws && cd ~/limx_ws
git clone --recurse-submodules https://github.com/limxdynamics/humanoid-mujoco-sim
git clone https://github.com/limxdynamics/humanoid-rl-deploy-python

python3 -m venv ~/.venvs/limx-oli && source ~/.venvs/limx-oli/bin/activate
pip install -r humanoid-mujoco-sim/requirements.txt
# click is needed by the controller but not installed by the SDK wheel
pip install humanoid-mujoco-sim/limxsdk-lowlevel/python3/amd64/limxsdk-*.whl click
```

```bash
# In each terminal first: cd ~/limx_ws && source ~/.venvs/limx-oli/bin/activate && export ROBOT_TYPE=HU_D04_01
python humanoid-mujoco-sim/simulator.py            # Terminal 1 — simulator
python humanoid-rl-deploy-python/main.py           # Terminal 2 — RL controller
humanoid-mujoco-sim/robot-joystick/robot-joystick  # Terminal 3 — virtual gamepad
```

> 컨트롤러가 연결되기 전에 로봇이 넘어집니다. 가상 게임패드 창에서 **Q**(L1)를 누른 채 **I**(Y)를 눌러 서기 모드로 바꾸고, 몇 초 기다린 뒤 MuJoCo 창에서 **Reset**을 클릭하세요. 로봇이 선 자세로 다시 시작합니다. 서 있는 상태에서 **Q + L**(L1 + B)은 손 흔들기, **U + J**(R1 + X)는 걷기 모드로 전환이며 **방향키**로 조종합니다.
>
> 휴머노이드 시뮬레이터는 어느 정도 빠른 멀티코어 컴퓨터가 필요합니다. 로봇이 계속 넘어진다면 시뮬레이터가 실시간보다 느리게 돌고 있을 가능성이 큽니다. 다른 프로그램을 닫고 서기 모드로 바꿔 기다린 뒤 다시 **Reset**을 클릭하세요.

### 다음 단계

| 하고 싶은 일 | 시작점 |
|---|---|
| 내 보행 정책 학습하기(NVIDIA GPU) | [humanoid-rl-isaaclab](https://github.com/limxdynamics/humanoid-rl-isaaclab) |
| 내 보행 정책 시험하기 | `policy.onnx`로 `humanoid-rl-deploy-python/controllers/HU_D04_01/walk_controller/policy/default`에 내보내고 위 시뮬레이션 실행 |
| 실제 로봇에서 정책 실행하기 | [humanoid-rl-deploy-python](https://github.com/limxdynamics/humanoid-rl-deploy-python)의 "Real Robot Debugging" |
| ROS / ROS 2 또는 순수 C++로 배포하기 | [humanoid-rl-deploy-ros](https://github.com/limxdynamics/humanoid-rl-deploy-ros) · [humanoid-rl-deploy-ros2](https://github.com/limxdynamics/humanoid-rl-deploy-ros2) · [humanoid-rl-deploy-cpp](https://github.com/limxdynamics/humanoid-rl-deploy-cpp) |
| 사람의 동작을 Oli에 리타기팅하기 | [GMR](https://github.com/limxdynamics/GMR)(로봇 키 `limx_oli_edu`) |
| 로봇 모델 받기 | [humanoid-description](https://github.com/limxdynamics/humanoid-description)(URDF, MuJoCo MJCF, USD) |

### Oli로 다른 사람들이 만든 것

[Awesome LimX의 Oli 페이지](https://github.com/limxdynamics/awesome-limx/blob/main/robots/Oli_ko.md)에 Oli를 사용한 공개 논문, 코드, 데이터셋, 대회 참가, 산업 도입 사례를 모았습니다. 하고 싶은 일과 가까운 프로젝트를 찾아 그 코드에서 시작하세요. *sim* 표시가 있는 항목은 시뮬레이션에서만 보여 준 것입니다. 직접 만든 것이 있다면 [등록해 주세요](https://github.com/limxdynamics/awesome-limx/issues/new?template=add-project.yml).

<a id="luna"></a>

## Luna(HU_L04)

### 30초 만에 로봇 보기

```bash
git clone https://github.com/limxdynamics/luna-description.git
cd luna-description
pip install mujoco
python -m mujoco.viewer --mjcf=HU_L04_description/xml/HU_L04_01.xml
```

> 로봇을 제어하는 것이 없어서 창이 열리자마자 주저앉습니다. **Space**로 일시정지한 뒤 **Backspace**로 선 자세로 되돌리세요.

### Luna에게 동작 가르치기

```
human motion (SMPL-X / BVH)  ──►  GMR  ──►  motion .npy  ──►  luna-beyondmimic  ──►  policy.onnx  ──►  Luna
                               (retarget)                     (train, Isaac Lab)       + reference + param.yaml
```

- [luna-beyondmimic](https://github.com/limxdynamics/luna-beyondmimic)은 Isaac Lab(NVIDIA GPU)에서 전신 동작 추종 정책을 학습하고 로봇에서 실행할 파일을 내보냅니다. 22.9초 분량의 춤 동작이 포함되어 있어, 직접 리타기팅하기 전에 처음부터 끝까지 학습해 볼 수 있습니다. `QuickStart.md`부터 시작하세요.
- [GMR](https://github.com/limxdynamics/GMR)(로봇 키 `limx_luna`)로 내 모션 캡처나 SMPL-X 데이터를 Luna에 리타기팅할 수 있습니다.
- [luna-description](https://github.com/limxdynamics/luna-description)에 URDF, MuJoCo MJCF, USD 모델이 있습니다.

### Luna로 다른 사람들이 만든 것

[Awesome LimX의 Luna 페이지](https://github.com/limxdynamics/awesome-limx/blob/main/robots/Luna_ko.md)에 Luna를 사용한 공개 논문, 코드, 데이터셋, 대회 참가, 산업 도입 사례를 모았습니다. 하고 싶은 일과 가까운 프로젝트를 찾아 그 코드에서 시작하세요. *sim* 표시가 있는 항목은 시뮬레이션에서만 보여 준 것입니다. 직접 만든 것이 있다면 [등록해 주세요](https://github.com/limxdynamics/awesome-limx/issues/new?template=add-project.yml).

## 모든 로봇 공통

| 하고 싶은 일 | 시작점 |
|---|---|
| 직접 컨트롤러 작성하기 | [limxsdk-lowlevel](https://github.com/limxdynamics/limxsdk-lowlevel)의 SDK 예제(C++와 Python) |
| 여러 PC 사이에서 ROS 연결하기 | [ros1-bridger](https://github.com/limxdynamics/ros1-bridger) · [ros2-bridger](https://github.com/limxdynamics/ros2-bridger) |
| LimX 로봇으로 만든 것 보기, 내 프로젝트 등록하기 | [Awesome LimX](https://github.com/limxdynamics/awesome-limx/blob/main/README_ko.md): 로봇별 페이지 제공 |
| 코드 없이 업계 동향 따라가기 | [embodied-ai-insights](https://github.com/limxdynamics/embodied-ai-insights) 월간 리포트 |

> **실제 로봇에서 실행하기 전에:** 먼저 시뮬레이션에서 정책을 확인하고, 로봇을 매달고, 배포할 저장소의 안전 안내를 읽으세요.

전체 프로젝트 목록: [프로필 README](../README_ko.md#오픈소스-프로젝트)
