<p align="right"><a href="README.md">English</a> | <a href="README_cn.md">中文</a> | <a href="README_ja.md">日本語</a> | <a href="README_ko.md">한국어</a></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="doc/logo-white-theme.png">
    <source media="(prefers-color-scheme: light)" srcset="doc/logo-black-theme.png">
    <img src="doc/logo-black-theme.png" width="300" alt="LimX Dynamics">
  </picture>
</p>

LimX Dynamics（逐際動力）は、フルサイズのヒューマノイドロボットを中心とする汎用ロボット企業で、二足・四足ロボットなどの革新的な製品を開発してきました。

<p align="center"><a href="https://www.limxdynamics.com/">公式サイト</a> · <a href="https://huggingface.co/limxdynamics">HuggingFace</a> · <a href="#クイックスタート">クイックスタート</a></p>

<h2 id="クイックスタート">クイックスタート</h2>

**ブラウザですぐ試せます — インストールもロボットも不要。** 下のリンクから各ロボットのオンライン体験を開けます。

<table align="center">
<tr>
<td align="center">
<img src="doc/quickstart-cards/screen-tron1.jpg" width="220" alt="TRON1 Teleop — ポイントフット、ソールフット、ホイールフットを切り替え。キーボードで歩行と旋回。"><br>
<a href="https://huggingface.co/spaces/limxdynamics/tron1-teleop"><b>TRON1 Teleop</b></a>
</td>
<td align="center">
<img src="doc/quickstart-cards/screen-tron2.jpg" width="220" alt="TRON2 Teleop — ソールフット、ホイールフット、双腕を切り替え。キーボードで移動。"><br>
<a href="https://huggingface.co/spaces/limxdynamics/tron2-teleop"><b>TRON2 Teleop</b></a>
</td>
<td align="center">
<img src="doc/quickstart-cards/screen-oli.jpg" width="220" alt="Oli Teleop — フルサイズのヒューマノイド。キーボードで歩き、ボタンひとつで手を振ります。"><br>
<a href="https://huggingface.co/spaces/limxdynamics/oli-teleop"><b>Oli Teleop</b></a>
</td>
<td align="center">
<img src="doc/quickstart-cards/screen-luna.jpg" width="220" alt="Luna Viewer — Luna を 3D で見る、ダンスを再生、各関節をドラッグして動かせます。"><br>
<a href="https://huggingface.co/spaces/limxdynamics/luna-viewer"><b>Luna Viewer</b></a>
</td>
</tr>
</table>

**ローカルで動かす：** [10 分ガイド：学習済みポリシーをシミュレーションで動かす →](doc/quickstart_ja.md)

<h2 id="limx-を使った成果">LimX を使った成果</h2>

**[Awesome LimX：LimX のロボットを使った論文、コード、データセット、競技成績、産業導入事例 →](https://github.com/limxdynamics/awesome-limx/blob/main/README_ja.md)**

<a id="オープンソースプロジェクト"></a>

<p align="center"><a href="https://github.com/limxdynamics/limxdynamics/blob/main/doc/wechat_qr.png"><img src="https://img.shields.io/badge/Join%20Our%20WeChat%20Community-All%20Projects%20Welcome-07C160?style=for-the-badge&logo=wechat&logoColor=white" alt="WeChat Community"></a></p>
<p align="center"><sub>提携・購入のお問い合わせ：<a href="mailto:opensource@limxdynamics.com">opensource@limxdynamics.com</a></sub></p>

<h2 id="robots">ロボット</h2>

<table>
<tr><th></th><th id="tron1">TRON1</th><th id="tron2">TRON2</th><th id="oli">Oli</th><th id="luna">Luna</th></tr>
<tr><td><b>モデル</b></td><td><a href="https://github.com/limxdynamics/tron1-robot-description">URDF / MJCF</a></td><td><a href="https://github.com/limxdynamics/tron2-robot-description">URDF / MJCF</a></td><td><a href="https://github.com/limxdynamics/humanoid-description">URDF / MJCF</a></td><td><a href="https://github.com/limxdynamics/luna-description">URDF / MJCF</a></td></tr>
<tr><td><b>シミュレーション</b></td><td><a href="https://github.com/limxdynamics/tron1-mujoco-sim">MuJoCo</a><br><a href="https://github.com/limxdynamics/tron1-gazebo-ros">Gazebo ROS 1</a><br><a href="https://github.com/limxdynamics/tron1-gazebo-ros2">Gazebo ROS 2</a></td><td><a href="https://github.com/limxdynamics/tron2_mujoco_sim">MuJoCo</a><br><a href="https://github.com/limxdynamics/tron2_gazebo_ros">Gazebo ROS 1</a><br><a href="https://github.com/limxdynamics/tron2_manipulation_controller">双腕</a></td><td><a href="https://github.com/limxdynamics/humanoid-mujoco-sim">MuJoCo</a></td><td>—</td></tr>
<tr><td><b>学習</b></td><td><a href="https://github.com/limxdynamics/tron1-rl-isaaclab">Isaac Lab</a><br><a href="https://github.com/limxdynamics/tron1-rl-isaacgym">Isaac Gym</a></td><td><a href="https://github.com/limxdynamics/tron2_rl_lab">Isaac Lab</a><br><a href="https://github.com/limxdynamics/TRON2_YG_LAB">Isaac Lab（アーム固定）</a></td><td><a href="https://github.com/limxdynamics/humanoid-rl-isaaclab">Isaac Lab</a></td><td><a href="https://github.com/limxdynamics/luna-beyondmimic">BeyondMimic</a></td></tr>
<tr><td><b>デプロイ</b></td><td><a href="https://github.com/limxdynamics/tron1-rl-deploy-python">Python</a><br><a href="https://github.com/limxdynamics/tron1-rl-deploy-ros">ROS 1</a><br><a href="https://github.com/limxdynamics/tron1-rl-deploy-ros2">ROS 2</a><br><a href="https://github.com/limxdynamics/tron1-rl-deploy-arm">アーム</a></td><td><a href="https://github.com/limxdynamics/tron2_rl_deploy_python">Python</a><br><a href="https://github.com/limxdynamics/tron2_rl_deploy_ros">ROS 1</a></td><td><a href="https://github.com/limxdynamics/humanoid-rl-deploy-python">Python</a><br><a href="https://github.com/limxdynamics/humanoid-rl-deploy-cpp">C++</a><br><a href="https://github.com/limxdynamics/humanoid-rl-deploy-ros">ROS 1</a><br><a href="https://github.com/limxdynamics/humanoid-rl-deploy-ros2">ROS 2</a></td><td>—</td></tr>
<tr><td><b>マニピュレーション</b></td><td>—</td><td><a href="https://github.com/limxdynamics/tron2_openpi">OpenPI</a><br><a href="https://github.com/limxdynamics/tron2_env">ランタイム</a><br><a href="https://github.com/limxdynamics/tron2_visual_grasp">視覚把持</a></td><td>—</td><td>—</td></tr>
<tr><td><b>ナビゲーション</b></td><td><a href="https://github.com/limxdynamics/tron1-ss">SLAM</a></td><td><a href="https://github.com/limxdynamics/tron2-navigation-ros2">ROS 2</a><br><a href="https://github.com/limxdynamics/tron2-navigation-pct-gpl">PCT プランナー</a><br><a href="https://github.com/limxdynamics/tron2-navigation-fastlio-gpl">FAST-LIO</a></td><td>—</td><td>—</td></tr>
<tr><td><b>その他</b></td><td><a href="https://github.com/limxdynamics/tron1-agent">音声エージェント</a></td><td>—</td><td><a href="https://github.com/limxdynamics/GMR">モーションリターゲティング</a></td><td><a href="https://github.com/limxdynamics/GMR">モーションリターゲティング</a></td></tr>
<tr><td><b>共有ツール（対応機種は異なります）</b></td><td colspan="4"><a href="https://github.com/limxdynamics/limxsdk-lowlevel">SDK</a> · <a href="https://github.com/limxdynamics/ros1-bridger">ROS 1 ブリッジ</a> · <a href="https://github.com/limxdynamics/ros2-bridger">ROS 2 ブリッジ</a> · <a href="https://github.com/limxdynamics/robot-visualization">可視化</a> · <a href="https://github.com/limxdynamics/robot-joystick">ジョイスティック</a> · <a href="https://github.com/limxdynamics/limx-cli">CLI（主に Oli）</a> · <a href="https://github.com/limxdynamics/gradmotion-cli">Flux 学習 CLI</a></td></tr>
</table>

<sub>対応機種は各リポジトリでご確認ください。</sub>

<details>
<summary><b id="vla-フレームワークfluxvla">VLA フレームワーク（FluxVLA）</b></summary>
<br>
<a href="https://github.com/FluxVLA/FluxMimir">FluxMimir（データ）</a> · <a href="https://github.com/FluxVLA/FluxVLA">FluxVLA（学習）</a> · <a href="https://github.com/FluxVLA/FluxDAgger">FluxDAgger（人の修正）</a> · <a href="https://github.com/FluxVLA/FluxBisim">FluxBisim（シミュレーション）</a> · <a href="https://github.com/FluxVLA/FluxThemis">FluxThemis（評価）</a>
</details>

<details>
<summary><b id="エコシステムとコミュニティ">エコシステムとコミュニティ</b></summary>
<br>
<a href="https://github.com/limxdynamics/awesome-limx">Awesome LimX</a> · <a href="https://github.com/limxdynamics/embodied-ai-insights">月次レポート</a> · <a href="https://github.com/limxdynamics/troncamp-mani">TronCamp manipulation</a> · <a href="https://github.com/limxdynamics/troncamp-web-mani">TronCamp web</a> · <a href="https://github.com/limxdynamics/troncamp-web-locomotion">TronCamp locomotion</a> · <a href="https://github.com/limxdynamics/limxdynamics">ホームページ</a>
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
