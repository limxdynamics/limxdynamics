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
> **公式GitHubアカウントについて**：`limxdynamics` は LimX Dynamics（逐際動力）唯一の公式 GitHub アカウントです。当社はその他の GitHub アカウントを運営していません。LimX Dynamics と名乗る、または当社を代表すると主張するその他の GitHub アカウントはなりすましであり、当社とは関係ありません。公式チャネルは [limxdynamics.com](https://www.limxdynamics.com/) でご確認ください。

LimX Dynamics（逐際動力）は、フルサイズのヒューマノイドロボットを中心とする汎用ロボット企業で、二足・四足ロボットなどの革新的な製品を開発してきました。

LimX Dynamics は Embodied AI による破壊的イノベーションに取り組み、汎用人工知能（AGI）の汎化能力を物理世界で発揮させることを目指しています。中核となるソフトウェアとハードウェア技術の革新、そしてヒューマノイドロボット向けの独自の基盤モデルの構築を通じて、イノベーターやインテグレーターのための移動・操作（loco-manipulation）ロボットプラットフォームと Embodied AI ツールキットを提供します。研究開発、製造、商業サービス、家庭サービスなど、B2B・B2C の幅広い分野での Embodied AI の活用を推進しています。

<p align="center">
  <a href="https://www.limxdynamics.com/"><img src="https://img.shields.io/badge/Website-24292f?style=flat&logo=googlechrome&logoColor=white&logoSize=auto" alt="Website" height="24"></a>&nbsp;
  <a href="https://huggingface.co/limxdynamics"><img src="https://img.shields.io/badge/HuggingFace-24292f?style=flat&logo=huggingface&logoColor=white&logoSize=auto" alt="HuggingFace" height="24"></a>&nbsp;
  <a href="https://modelscope.cn/organization/LimXDynamics?tab=all"><img src="https://img.shields.io/badge/ModelScope-24292f?style=flat&logo=modelscope&logoColor=white&logoSize=auto" alt="ModelScope" height="24"></a>
</p>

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

<h2 id="オープンソースプロジェクト">ロボット</h2>

<p align="center"><a href="https://github.com/limxdynamics/limxdynamics/blob/main/doc/wechat_qr.png"><img src="https://img.shields.io/badge/Join%20Our%20WeChat%20Community-All%20Projects%20Welcome-07C160?style=for-the-badge&logo=wechat&logoColor=white" alt="WeChat Community"></a></p>
<p align="center"><sub>提携・購入のお問い合わせ：<a href="mailto:opensource@limxdynamics.com">opensource@limxdynamics.com</a></sub></p>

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

<h3 id="vla-フレームワークfluxvla">VLA フレームワーク（FluxVLA）</h3>

<a href="https://github.com/FluxVLA/FluxMimir">FluxMimir（データ）</a> · <a href="https://github.com/FluxVLA/FluxVLA">FluxVLA（学習）</a> · <a href="https://github.com/FluxVLA/FluxDAgger">FluxDAgger（人の修正）</a> · <a href="https://github.com/FluxVLA/FluxBisim">FluxBisim（シミュレーション）</a> · <a href="https://github.com/FluxVLA/FluxThemis">FluxThemis（評価）</a> · <a href="https://github.com/FluxVLA/FluxHermes">FluxHermes（デプロイ）</a>

<h3 id="エコシステムとコミュニティ">エコシステムとコミュニティ</h3>

<a href="https://github.com/limxdynamics/awesome-limx">Awesome LimX</a> · <a href="https://github.com/limxdynamics/embodied-ai-insights">月次レポート</a> · <a href="https://github.com/limxdynamics/troncamp-mani">TronCamp manipulation</a> · <a href="https://github.com/limxdynamics/troncamp-web-mani">TronCamp web</a> · <a href="https://github.com/limxdynamics/troncamp-web-locomotion">TronCamp locomotion</a> · <a href="https://github.com/limxdynamics/limxdynamics">ホームページ</a>

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/limxdynamics/limxdynamics/main/stars-dark.svg?v=202612260714">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/limxdynamics/limxdynamics/main/stars.svg?v=202612260714">
    <img src="https://raw.githubusercontent.com/limxdynamics/limxdynamics/main/stars.svg?v=202612260714" alt="Total stars across all projects" width="720">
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
  <a href="https://github.com/limxdynamics/limxdynamics/blob/main/doc/wechat_official_en.png"><img src="https://img.shields.io/badge/WeChat-24292f?style=flat&logo=wechat&logoColor=white&logoSize=auto" alt="WeChat" height="24"></a>
</p>

<p align="center">
  <a href="https://github.com/limxdynamics"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Fstars.json&style=flat&logo=github&logoSize=auto" alt="Stars" height="24"></a>&nbsp;
  <a href="https://github.com/limxdynamics"><img src="https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Flimxdynamics%2Flimxdynamics%2Fmain%2Fbadges%2Fforks.json&style=flat&logo=github&logoSize=auto" alt="Forks" height="24"></a>&nbsp;
  <a href="https://github.com/limxdynamics"><img src="https://badges.strrl.dev/years/limxdynamics?style=flat&logo=github&logoColor=white&logoSize=auto" alt="Years" height="24"></a>
</p>
</div>
