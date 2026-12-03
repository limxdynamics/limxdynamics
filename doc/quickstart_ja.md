<h1 align="center">クイックスタート</h1>

<p align="center"><a href="quickstart.md">English</a> · <a href="quickstart_cn.md">中文</a> · <a href="quickstart_ko.md">한국어</a> · <a href="../README_ja.md">プロフィールに戻る</a></p>

LimX のスタックはすべて同じ構成です。**MuJoCo シミュレーター**と **RL コントローラー**の 2 つのプロセスが、LimX SDK（[limxsdk-lowlevel](https://github.com/limxdynamics/limxsdk-lowlevel)）を介して `127.0.0.1` で通信します。シミュレーションから実機に移るときは、このアドレスを変えるだけです。いちばん早い入り方は、学習済みのポリシーがシミュレーションで動くところを見ることです。ロボットも GPU も要りません。

<p align="center"><a href="https://github.com/limxdynamics/limxdynamics/blob/main/doc/wechat_qr.png"><img src="https://img.shields.io/badge/Join%20Our%20WeChat%20Community-All%20Projects%20Welcome-07C160?style=for-the-badge&logo=wechat&logoColor=white" alt="WeChat Community"></a></p>

## ロボットを選ぶ

| ロボット | 概要 | ロボットなしで試す | ブラウザで試す（インストール不要） |
|---|---|---|---|
| [**TRON1**](#tron1) | ポイントフット、ソールフット、ホイールフットの各形態がある二足ロボット | MuJoCo で歩かせる（約 10 分） | [TRON1 Teleop](https://huggingface.co/spaces/limxdynamics/tron1-teleop) |
| [**TRON2**](#tron2) | モジュール式ロボット：ソールフットまたはホイールフットの二足、双腕、DASF ヒューマノイド構成。TRON2A と TRON2B | MuJoCo で歩かせる | [TRON2 Teleop](https://huggingface.co/spaces/limxdynamics/tron2-teleop) |
| [**Oli**（HU_D04）](#oli) | 31 関節のフルサイズヒューマノイド | MuJoCo で立たせる、手を振らせる、歩かせる | [Oli Teleop](https://huggingface.co/spaces/limxdynamics/oli-teleop) |
| [**Luna**（HU_L04）](#luna) | 27 関節のヒューマノイド。ダンスなどの全身動作 | 30 秒でモデルを見る。動作の学習には NVIDIA GPU が必要 | [Luna Viewer](https://huggingface.co/spaces/limxdynamics/luna-viewer) |

<a id="tron1"></a>

## TRON1

### シミュレーションで歩かせる（約 10 分）

Linux x86_64、Python 3.10〜3.12。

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

> シミュレーターを起動するとロボットはすぐに倒れます。コントローラーが動き出したら、MuJoCo のウィンドウで **Backspace** を押してください。ロボットが立ち上がり、その場で足踏みします。`./tron1-mujoco-sim/robot-joystick/robot-joystick` を実行すると、仮想ゲームパッドで操作できます。

### 次のステップ

| やりたいこと | ここから |
|---|---|
| 自分の歩行ポリシーを学習する（NVIDIA GPU） | [tron1-rl-isaaclab](https://github.com/limxdynamics/tron1-rl-isaaclab)、タスク `Isaac-Limx-{PF,SF,WF}-Blind-Flat-v0`。すでに Isaac Gym を使っているなら [tron1-rl-isaacgym](https://github.com/limxdynamics/tron1-rl-isaacgym) |
| 実機でポリシーを動かす | 同じコントローラーの接続先をロボットにする：`python main.py <robot-ip>` |
| ROS / ROS 2 でデプロイする | [tron1-rl-deploy-ros](https://github.com/limxdynamics/tron1-rl-deploy-ros) · [tron1-rl-deploy-ros2](https://github.com/limxdynamics/tron1-rl-deploy-ros2) |
| 地図作成、自己位置推定、ナビゲーション | [tron1-ss](https://github.com/limxdynamics/tron1-ss)（LiDAR SLAM と経路計画） |
| ロボットと会話する | [tron1-agent](https://github.com/limxdynamics/tron1-agent)（音声コマンドと LLM 対話） |

### TRON1 を使ったほかの人の成果

[Awesome LimX の TRON1 ページ](https://github.com/limxdynamics/awesome-limx/blob/main/robots/TRON1_ja.md)には、TRON1 を使った公開済みの論文、コード、データセット、競技参加、産業導入事例をまとめています。やりたいことに近いプロジェクトを見つけて、そのコードから始めてください。*sim* と書かれた行はシミュレーションでのみ示されたものです。自分で何か作ったら、ぜひ[登録してください](https://github.com/limxdynamics/awesome-limx/issues/new?template=add-project.yml)。

### TRON1 のリポジトリ一覧

```
tron1-robot-description ──► tron1-rl-isaaclab / tron1-rl-isaacgym ──► ONNX policy ──► tron1-mujoco-sim ──► tron1-rl-deploy-{ros, ros2, python} ──► TRON1
      (robot models)                  (train)                                       (sim-to-sim check)          (run on the real robot)
```

| 段階 | リポジトリ | 内容 |
|---|---|---|
| ロボットモデル | [tron1-robot-description](https://github.com/limxdynamics/tron1-robot-description) | ROS 1/2、MuJoCo、Gazebo 用の URDF / Xacro / MJCF モデル |
| シミュレーション | [tron1-mujoco-sim](https://github.com/limxdynamics/tron1-mujoco-sim) | 実機と同じ `limxsdk` インターフェースを持つ MuJoCo シミュレーター |
| シミュレーション | [tron1-gazebo-ros](https://github.com/limxdynamics/tron1-gazebo-ros) · [tron1-gazebo-ros2](https://github.com/limxdynamics/tron1-gazebo-ros2) | ROS Noetic · ROS 2 Iron 上の Gazebo シミュレーション |
| 学習 | [tron1-rl-isaaclab](https://github.com/limxdynamics/tron1-rl-isaaclab) | Isaac Lab での強化学習。新規プロジェクトにおすすめ |
| 学習 | [tron1-rl-isaacgym](https://github.com/limxdynamics/tron1-rl-isaacgym) | Isaac Gym での強化学習 |
| デプロイ | [tron1-rl-deploy-python](https://github.com/limxdynamics/tron1-rl-deploy-python) | Python でのデプロイ。学習済みポリシー付き |
| デプロイ | [tron1-rl-deploy-ros](https://github.com/limxdynamics/tron1-rl-deploy-ros) · [tron1-rl-deploy-ros2](https://github.com/limxdynamics/tron1-rl-deploy-ros2) | ROS Noetic · ROS 2 Iron でのデプロイ |
| デプロイ | [tron1-rl-deploy-arm](https://github.com/limxdynamics/tron1-rl-deploy-arm) | アーム付き TRON1 の強化学習デプロイ |
| アプリケーション | [tron1-ss](https://github.com/limxdynamics/tron1-ss) | LiDAR SLAM とナビゲーション：地図作成、自己位置推定、経路計画 |
| アプリケーション | [tron1-agent](https://github.com/limxdynamics/tron1-agent) | 音声対話 AI エージェント：音声コマンド、LLM 対話、ロボット動作 |

<a id="tron2"></a>

## TRON2

### シミュレーションで歩かせる

Linux x86_64、Python 3.10 以上。シミュレーターは [uv](https://docs.astral.sh/uv/) を使います（まだなければ `curl -LsSf https://astral.sh/uv/install.sh | sh` でインストール）。ロボットモデルのダウンロードは約 1.7 GB です。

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

> コントローラーが接続する前にロボットは倒れます。**L1 + B**（準備）、**L1 + Y**（開始）の順に押してから、MuJoCo のウィンドウで **Backspace** を押してください。ロボットが立った状態から再スタートし、バランスを保ちます。左スティックで移動、右スティックで旋回します。
>
> ゲームパッドがない場合は、3 つ目のターミナルで `tron2_mujoco_sim/robot-joystick/robot-joystick` を実行すると仮想ゲームパッドが使えます。そのウィンドウで **Q** が L1、**L** が B、**I** が Y、**矢印キー**が左スティックです。実物のゲームパッドなら、`X` モードの Logitech F710 を使ってください。

### 次のステップ

| やりたいこと | ここから |
|---|---|
| 自分の歩行ポリシーを学習する（NVIDIA GPU） | [tron2_rl_lab](https://github.com/limxdynamics/tron2_rl_lab)、タスク `Isaac-Limx-{SF,WF,DASF}-TRON2A-Blind-Flat-v0`。6 自由度アームとグリッパー付きなら [TRON2_YG_LAB](https://github.com/limxdynamics/TRON2_YG_LAB) |
| 実機でポリシーを動かす | 同じコントローラーの接続先をロボットにする：`python3 main.py <robot-ip>` |
| ROS でデプロイする | [tron2_rl_deploy_ros](https://github.com/limxdynamics/tron2_rl_deploy_ros)（ROS Noetic）· Gazebo：[tron2_gazebo_ros](https://github.com/limxdynamics/tron2_gazebo_ros) |
| マニピュレーション / VLA | [tron2_manipulation_controller](https://github.com/limxdynamics/tron2_manipulation_controller)（双腕シミュレーション + SDK）、[tron2_openpi](https://github.com/limxdynamics/tron2_openpi) + [tron2_env](https://github.com/limxdynamics/tron2_env)（実機で pi0/pi0.5）、[FluxVLA](https://github.com/FluxVLA/FluxVLA) |
| 視覚による把持デモを一通り動かす | [tron2_visual_grasp](https://github.com/limxdynamics/tron2_visual_grasp)：テニスボールを見つけて近づき、しゃがんで把持する一連の動作。OpenCV のみ、CPU だけで、実機なしでも動きます（`./run.sh demo`） |
| 自律ナビゲーション | [tron2-navigation-ros2](https://github.com/limxdynamics/tron2-navigation-ros2)（ROS 2 Humble） |
| ロボットモデルを入手する | [tron2-robot-description](https://github.com/limxdynamics/tron2-robot-description)（TRON2A と TRON2B の URDF/xacro、MuJoCo XML、USD） |

### TRON2 を使ったほかの人の成果

[Awesome LimX の TRON2 ページ](https://github.com/limxdynamics/awesome-limx/blob/main/robots/TRON2_ja.md)には、TRON2 を使った公開済みの論文、コード、データセット、競技参加、産業導入事例をまとめています。やりたいことに近いプロジェクトを見つけて、そのコードから始めてください。*sim* と書かれた行はシミュレーションでのみ示されたものです。自分で何か作ったら、ぜひ[登録してください](https://github.com/limxdynamics/awesome-limx/issues/new?template=add-project.yml)。

<a id="oli"></a>

## Oli（HU_D04）

### シミュレーションで立たせる、手を振らせる、歩かせる

Linux x86_64、Python 3.8 以上。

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

> コントローラーが接続する前にロボットは倒れます。仮想ゲームパッドのウィンドウで **Q**（L1）を押したまま **I**（Y）を押して立位に切り替え、数秒待ってから MuJoCo のウィンドウで **Reset** をクリックしてください。ロボットが立った状態から再スタートします。立位から **Q + L**（L1 + B）で手を振り、**U + J**（R1 + X）で歩行に切り替わります。**矢印キー**で操作します。
>
> ヒューマノイドのシミュレーターには、ある程度速いマルチコアのコンピューターが必要です。ロボットが何度も倒れる場合は、シミュレーターが実時間より遅く動いている可能性があります。ほかのプログラムを閉じ、立位に切り替えて待ってから、もう一度 **Reset** をクリックしてください。

### 次のステップ

| やりたいこと | ここから |
|---|---|
| 自分の歩行ポリシーを学習する（NVIDIA GPU） | [humanoid-rl-isaaclab](https://github.com/limxdynamics/humanoid-rl-isaaclab) |
| 自分の歩行ポリシーを試す | `policy.onnx` として `humanoid-rl-deploy-python/controllers/HU_D04_01/walk_controller/policy/default` に書き出し、上のシミュレーションを実行 |
| 実機でポリシーを動かす | [humanoid-rl-deploy-python](https://github.com/limxdynamics/humanoid-rl-deploy-python) の「Real Robot Debugging」 |
| ROS / ROS 2、または素の C++ でデプロイする | [humanoid-rl-deploy-ros](https://github.com/limxdynamics/humanoid-rl-deploy-ros) · [humanoid-rl-deploy-ros2](https://github.com/limxdynamics/humanoid-rl-deploy-ros2) · [humanoid-rl-deploy-cpp](https://github.com/limxdynamics/humanoid-rl-deploy-cpp) |
| 人の動作を Oli にリターゲットする | [GMR](https://github.com/limxdynamics/GMR)（ロボットキー `limx_oli_edu`） |
| ロボットモデルを入手する | [humanoid-description](https://github.com/limxdynamics/humanoid-description)（URDF、MuJoCo MJCF、USD） |

### Oli を使ったほかの人の成果

[Awesome LimX の Oli ページ](https://github.com/limxdynamics/awesome-limx/blob/main/robots/Oli_ja.md)には、Oli を使った公開済みの論文、コード、データセット、競技参加、産業導入事例をまとめています。やりたいことに近いプロジェクトを見つけて、そのコードから始めてください。*sim* と書かれた行はシミュレーションでのみ示されたものです。自分で何か作ったら、ぜひ[登録してください](https://github.com/limxdynamics/awesome-limx/issues/new?template=add-project.yml)。

<a id="luna"></a>

## Luna（HU_L04）

### 30 秒でロボットを見る

```bash
git clone https://github.com/limxdynamics/luna-description.git
cd luna-description
pip install mujoco
python -m mujoco.viewer --mjcf=HU_L04_description/xml/HU_L04_01.xml
```

> ロボットを制御するものが何もないので、ウィンドウが開くとすぐに崩れ落ちます。**Space** で一時停止し、**Backspace** で立った姿勢に戻してください。

### Luna に動作を教える

```
human motion (SMPL-X / BVH)  ──►  GMR  ──►  motion .npy  ──►  luna-beyondmimic  ──►  policy.onnx  ──►  Luna
                               (retarget)                     (train, Isaac Lab)       + reference + param.yaml
```

- [luna-beyondmimic](https://github.com/limxdynamics/luna-beyondmimic) は Isaac Lab（NVIDIA GPU）で全身の動作追従ポリシーを学習し、ロボットで動かすファイルを書き出します。22.9 秒のダンス動作が付属しているので、自分でリターゲットする前にエンドツーエンドで学習を試せます。まずは `QuickStart.md` から。
- [GMR](https://github.com/limxdynamics/GMR)（ロボットキー `limx_luna`）で、自分のモーションキャプチャや SMPL-X データを Luna にリターゲットできます。
- [luna-description](https://github.com/limxdynamics/luna-description) に URDF、MuJoCo MJCF、USD のモデルがあります。

### Luna を使ったほかの人の成果

[Awesome LimX の Luna ページ](https://github.com/limxdynamics/awesome-limx/blob/main/robots/Luna_ja.md)には、Luna を使った公開済みの論文、コード、データセット、競技参加、産業導入事例をまとめています。やりたいことに近いプロジェクトを見つけて、そのコードから始めてください。*sim* と書かれた行はシミュレーションでのみ示されたものです。自分で何か作ったら、ぜひ[登録してください](https://github.com/limxdynamics/awesome-limx/issues/new?template=add-project.yml)。

## すべてのロボット共通

| やりたいこと | ここから |
|---|---|
| 自分でコントローラーを書く | [limxsdk-lowlevel](https://github.com/limxdynamics/limxsdk-lowlevel) の SDK サンプル（C++ と Python） |
| 複数のマシン間で ROS をつなぐ | [ros1-bridger](https://github.com/limxdynamics/ros1-bridger) · [ros2-bridger](https://github.com/limxdynamics/ros2-bridger) |
| LimX のロボットで作られたものを見る、自分のプロジェクトを登録する | [Awesome LimX](https://github.com/limxdynamics/awesome-limx/blob/main/README_ja.md)：ロボットごとのページあり |
| コードを書かずに業界の動向を追う | [embodied-ai-insights](https://github.com/limxdynamics/embodied-ai-insights) の月次レポート |

> **実機で動かす前に：** まずシミュレーションでポリシーを確認し、ロボットを吊り下げ、デプロイ元リポジトリの安全上の注意を読んでください。

プロジェクトの全一覧：[プロフィール README](../README_ja.md#オープンソースプロジェクト)
