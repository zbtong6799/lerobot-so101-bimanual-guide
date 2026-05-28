# LeRobot SO-101 单臂与双臂协同复现经验汇总

本文整理作者基于 SO-101 和 LeRobot 完成单臂、双臂复现的实践流程。目标是让读者能从零开始完成环境安装、端口权限、校准、遥操作、数据采集、训练和推理，并能定位 LeRobot 源码中对应的实现位置。

## 1. 版本与环境

### 1.1 LeRobot 版本

本项目经验来自 [huggingface/lerobot](https://github.com/huggingface/lerobot)。2026-05-28 检索官方仓库时，`main` 分支 `pyproject.toml` 写的是 `version = "0.5.2"`；GitHub Releases 页面最新发布版仍是 `v0.5.1`。本文记录的双臂底座相机命名问题对应 LeRobot `0.5.2` 的行为。

建议在复现实验前固定版本：

```bash
git clone https://github.com/huggingface/lerobot.git
cd lerobot
git rev-parse HEAD
```

如果使用 pip 安装，先确认包版本：

```bash
python -c "import lerobot; print(getattr(lerobot, '__version__', 'unknown'))"
pip show lerobot
```

### 1.2 Ubuntu 环境

LeRobot 0.5.x 的 `pyproject.toml` 要求 Python `>=3.12`。建议为硬件控制和训练分别准备清晰的虚拟环境，例如：

```bash
conda create -n lerobot_pi python=3.12 -y
conda activate lerobot_pi

git clone https://github.com/huggingface/lerobot.git
cd lerobot
pip install -e ".[all]"
```

如果只装核心流程，可以按需安装 extras，例如硬件、训练、diffusion、pi：

```bash
pip install -e ".[core_scripts,training,diffusion,pi]"
```

pi0/pi0.5 微调和视频数据读写建议安装系统 FFmpeg：

```bash
sudo apt update
sudo apt install -y ffmpeg
```

常用检查命令：

```bash
lerobot-info
lerobot-find-port
lerobot-find-cameras opencv
```

## 2. 端口权限、端口和相机约定

### 2.1 临时端口授权

每次重新连接 SO-101 后，先确认 `/dev/ttyACM*` 设备，然后赋权：

```bash
sudo chmod 666 /dev/ttyACM0
sudo chmod 666 /dev/ttyACM1
sudo chmod 666 /dev/ttyACM2
sudo chmod 666 /dev/ttyACM3
```

这只是临时方案，重启或重新插拔后可能失效。长期使用时建议配置 udev 规则。

### 2.2 本项目最终采用的双臂端口

端口会随 USB 插拔顺序变化，以下是作者复现时的最终约定，运行前仍要用 `lerobot-find-port` 核对。

| 设备 | 端口 | 用途 |
| --- | --- | --- |
| 左主臂 leader | `/dev/ttyACM3` | 左手遥操作输入 |
| 右主臂 leader | `/dev/ttyACM1` | 右手遥操作输入 |
| 左从臂 follower | `/dev/ttyACM2` | 左机械臂执行 |
| 右从臂 follower | `/dev/ttyACM0` | 右机械臂执行 |

### 2.3 相机编号

用下面命令重新确认相机：

```bash
lerobot-find-cameras opencv
```

作者复现时采用：

| 相机 | OpenCV 编号 | 建议键名 |
| --- | --- | --- |
| 固定底座相机 | `2` | `base_0_rgb` 或双臂推理时的 `right_base_0_rgb` |
| 右腕相机 | `0` | `right_wrist_0_rgb` |
| 左腕相机 | `4` | `left_wrist_0_rgb` |

双臂场景中，`BiSOFollowerConfig` 会给左右臂相机自动加 `left_` / `right_` 前缀。底座相机没有独立的全局相机入口，训练和推理最容易在这里不一致。

## 3. 单臂流程

### 3.1 单臂校准

以右臂为例，先校准 follower，再校准 leader：

```bash
lerobot-calibrate \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=my_awesome_follower_arm
```

```bash
lerobot-calibrate \
  --teleop.type=so101_leader \
  --teleop.port=/dev/ttyACM1 \
  --teleop.id=my_awesome_leader_arm
```

校准文件通常保存在：

```text
~/.cache/huggingface/lerobot/calibration/robots/so_follower/
~/.cache/huggingface/lerobot/calibration/teleoperators/so_leader/
```

### 3.2 单臂遥操作

不带视觉：

```bash
lerobot-teleoperate \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=my_awesome_follower_arm \
  --teleop.type=so101_leader \
  --teleop.port=/dev/ttyACM1 \
  --teleop.id=my_awesome_leader_arm
```

带固定相机和腕部相机：

```bash
lerobot-teleoperate \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=my_awesome_follower_arm \
  --robot.cameras="{ fixed: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}, handeye: {type: opencv, index_or_path: 2, width: 640, height: 480, fps: 30}}" \
  --teleop.type=so101_leader \
  --teleop.port=/dev/ttyACM1 \
  --teleop.id=my_awesome_leader_arm \
  --display_data=true
```

经验：夹爪不要在采集任务里完全闭合到机械极限，否则容易出现动作范围过窄或夹爪卡死。

### 3.3 单臂数据采集

本地离线数据集建议显式设置 `--dataset.root`、`--dataset.repo_id=local/...` 和 `--dataset.push_to_hub=false`：

```bash
HF_HUB_OFFLINE=1 lerobot-record \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=my_awesome_follower_arm \
  --robot.cameras="{ fixed: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}, handeye: {type: opencv, index_or_path: 2, width: 640, height: 480, fps: 30}}" \
  --teleop.type=so101_leader \
  --teleop.port=/dev/ttyACM1 \
  --teleop.id=my_awesome_leader_arm \
  --display_data=true \
  --dataset.root=./ps \
  --dataset.repo_id=local/demo_001 \
  --dataset.num_episodes=20 \
  --dataset.single_task="Grab the screwdriver" \
  --dataset.push_to_hub=false
```

如果程序中断并且要在同一个数据集上继续录制，末尾增加：

```bash
--resume=true
```

新数据集第一次录制不要加 `--resume=true`。

### 3.4 单臂 ACT 训练和推理

训练：

```bash
HF_HUB_OFFLINE=1 lerobot-train \
  --dataset.root=./ps \
  --dataset.repo_id=local/demo_001 \
  --policy.type=act \
  --output_dir=outputs/train/act_so101_test \
  --job_name=act_so101_test \
  --policy.device=cuda \
  --wandb.enable=false \
  --policy.push_to_hub=false
```

推理/评估可以用带 `--policy.path` 的录制流程保存评估数据：

```bash
HF_HUB_OFFLINE=1 lerobot-record \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=my_awesome_follower_arm \
  --robot.cameras="{ handeye: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}, fixed: {type: opencv, index_or_path: 4, width: 640, height: 480, fps: 30}}" \
  --display_data=true \
  --dataset.root=./ps/eval_act_so101_test_002 \
  --dataset.repo_id=local/eval_act_so101_test \
  --dataset.push_to_hub=false \
  --dataset.single_task="Grab the screwdriver" \
  --policy.path=outputs/train/act_so101_test/checkpoints/last/pretrained_model
```

### 3.5 单臂 Diffusion Policy 训练

```bash
HF_HUB_OFFLINE=1 lerobot-train \
  --dataset.root=./ps \
  --dataset.repo_id=local/demo_001 \
  --policy.type=diffusion \
  --output_dir=outputs/train/diffusion_policy \
  --job_name=diffusion_so101_test \
  --policy.device=cuda \
  --wandb.enable=false \
  --seed=100000 \
  --batch_size=64 \
  --eval_freq=25000 \
  --save_freq=25000 \
  --steps=200000 \
  --policy.push_to_hub=false
```

### 3.6 单臂 pi0 和 pi0.5

pi0 在作者的搬运方块实验中会因为默认视觉特征数量和本地两相机数据不一致而报错。解决办法是通过 `--rename_map` 和 `--policy.input_features` 显式对齐视觉键名。

pi0 训练：

```bash
CUDA_VISIBLE_DEVICES=1 HF_HUB_OFFLINE=1 lerobot-train \
  --dataset.root=/data/ps/VLA/lerobot_v2/ps \
  --dataset.repo_id=local/demo_001 \
  --policy.path=/data/ps/VLA/lerobot_v2/pi0_base \
  --policy.dtype=bfloat16 \
  --output_dir=outputs/train/pi0_finetune \
  --job_name=pi0_so101_test \
  --policy.device=cuda \
  --wandb.enable=false \
  --seed=100000 \
  --batch_size=4 \
  --eval_freq=25000 \
  --save_freq=25000 \
  --steps=100000 \
  --policy.push_to_hub=false \
  --rename_map='{"observation.images.fixed": "observation.images.base_0_rgb", "observation.images.handeye": "observation.images.right_wrist_0_rgb"}' \
  --policy.input_features='{"observation.images.base_0_rgb": {"type": "VISUAL", "shape": [3, 224, 224]}, "observation.images.right_wrist_0_rgb": {"type": "VISUAL", "shape": [3, 224, 224]}, "observation.state": {"type": "STATE", "shape": [32]}}' \
  --dataset.video_backend=pyav
```

pi0.5 训练：

```bash
CUDA_VISIBLE_DEVICES=0 HF_HUB_OFFLINE=1 lerobot-train \
  --dataset.root=./ps \
  --dataset.repo_id=local/demo_001 \
  --policy.path=/data/ps/VLA/lerobot_v2/pi05_base \
  --policy.dtype=bfloat16 \
  --output_dir=outputs/train/pi05_finetune \
  --job_name=pi0_5_so101_test \
  --policy.device=cuda \
  --wandb.enable=false \
  --seed=100000 \
  --batch_size=4 \
  --eval_freq=25000 \
  --save_freq=25000 \
  --steps=100000 \
  --policy.push_to_hub=false \
  --rename_map='{"observation.images.fixed": "observation.images.base_0_rgb", "observation.images.handeye": "observation.images.right_wrist_0_rgb"}' \
  --policy.input_features='{"observation.images.base_0_rgb": {"type": "VISUAL", "shape": [3, 224, 224]}, "observation.images.right_wrist_0_rgb": {"type": "VISUAL", "shape": [3, 224, 224]}, "observation.state": {"type": "STATE", "shape": [32]}}' \
  --dataset.video_backend=pyav
```

pi0.5 异步推理时先启动 policy server：

```bash
HF_HUB_OFFLINE=1 python -m lerobot.async_inference.policy_server
```

再启动 robot client：

```bash
python -m lerobot.async_inference.robot_client \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=my_awesome_follower_arm \
  --robot.cameras='{"right_wrist_0_rgb": {"type": "opencv", "index_or_path": 0, "width": 640, "height": 480, "fps": 30}, "base_0_rgb": {"type": "opencv", "index_or_path": 2, "width": 640, "height": 480, "fps": 30}}' \
  --pretrained_name_or_path=outputs/train/pi05_finetune/checkpoints/last/pretrained_model \
  --policy_type=pi05 \
  --task="Grab the screwdriver" \
  --actions_per_chunk=10 \
  --policy_device=cuda
```

如果推理时出现重新校准提示，不要随意覆盖已有校准文件，否则数据集、模型和硬件状态可能对不齐。

## 4. 双臂流程

### 4.1 双臂校准

从臂 follower：

```bash
lerobot-calibrate \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM2 \
  --robot.id=my_bimanual_follower_left
```

```bash
lerobot-calibrate \
  --robot.type=so101_follower \
  --robot.port=/dev/ttyACM0 \
  --robot.id=my_bimanual_follower_right
```

主臂 leader：

```bash
lerobot-calibrate \
  --teleop.type=so101_leader \
  --teleop.port=/dev/ttyACM3 \
  --teleop.id=my_bimanual_leader_left
```

```bash
lerobot-calibrate \
  --teleop.type=so101_leader \
  --teleop.port=/dev/ttyACM1 \
  --teleop.id=my_bimanual_leader_right
```

校准文件同样在：

```text
~/.cache/huggingface/lerobot/calibration/
```

### 4.2 双臂遥操作

不带视觉：

```bash
lerobot-teleoperate \
  --robot.type=bi_so_follower \
  --robot.left_arm_config.port=/dev/ttyACM2 \
  --robot.right_arm_config.port=/dev/ttyACM0 \
  --robot.id=my_bimanual_follower \
  --teleop.type=bi_so_leader \
  --teleop.left_arm_config.port=/dev/ttyACM3 \
  --teleop.right_arm_config.port=/dev/ttyACM1 \
  --teleop.id=my_bimanual_leader
```

带固定相机和左右腕部相机：

```bash
lerobot-teleoperate \
  --robot.type=bi_so_follower \
  --robot.left_arm_config.port=/dev/ttyACM2 \
  --robot.right_arm_config.port=/dev/ttyACM0 \
  --robot.id=my_bimanual_follower \
  --robot.left_arm_config.cameras='{"wrist_0_rgb": {"type": "opencv", "index_or_path": 4, "width": 640, "height": 480, "fps": 30}}' \
  --robot.right_arm_config.cameras='{"base_0_rgb": {"type": "opencv", "index_or_path": 2, "width": 640, "height": 480, "fps": 30}, "wrist_0_rgb": {"type": "opencv", "index_or_path": 0, "width": 640, "height": 480, "fps": 30}}' \
  --teleop.type=bi_so_leader \
  --teleop.left_arm_config.port=/dev/ttyACM3 \
  --teleop.right_arm_config.port=/dev/ttyACM1 \
  --teleop.id=my_bimanual_leader \
  --display_compressed_images=True \
  --display_data=true
```

这里把底座相机放在右臂配置下，是为了适配当前 `BiSOFollowerConfig` 没有全局相机入口的限制。这样硬件侧最终会出现 `right_base_0_rgb`。

### 4.3 夹爪无法完全闭合时的校准文件调整

如果右从臂 6 号舵机夹爪无法完全闭合，通常是校准文件中的软件极限过于保守。打开右从臂校准文件，例如：

```text
~/.cache/huggingface/lerobot/calibration/robots/so_follower/my_bimanual_follower_right.json
```

找到 `gripper`：

```json
{
  "gripper": {
    "id": 6,
    "drive_mode": 0,
    "homing_offset": -337,
    "range_min": 1672,
    "range_max": 2795
  }
}
```

如果较小值对应闭合，逐步减小 `range_min`；如果较大值对应闭合，逐步增大 `range_max`。每次调整 50 到 100，再实际测试，直到刚好能闭合，不要一次改太大。

### 4.4 双臂数据采集

以叠毛巾任务为例：

```bash
HF_HUB_OFFLINE=1 lerobot-record \
  --robot.type=bi_so_follower \
  --robot.id=my_bimanual_follower \
  --robot.left_arm_config.port=/dev/ttyACM2 \
  --robot.right_arm_config.port=/dev/ttyACM0 \
  --robot.left_arm_config.cameras='{"wrist_0_rgb": {"type": "opencv", "index_or_path": 4, "width": 640, "height": 480, "fps": 30}}' \
  --robot.right_arm_config.cameras='{"base_0_rgb": {"type": "opencv", "index_or_path": 2, "width": 640, "height": 480, "fps": 30}, "wrist_0_rgb": {"type": "opencv", "index_or_path": 0, "width": 640, "height": 480, "fps": 30}}' \
  --teleop.type=bi_so_leader \
  --teleop.id=my_bimanual_leader \
  --teleop.left_arm_config.port=/dev/ttyACM3 \
  --teleop.right_arm_config.port=/dev/ttyACM1 \
  --display_data=true \
  --dataset.repo_id=local/fold_towel_001 \
  --dataset.root=/data/ps/VLA/lerobot_v2/my_datasets \
  --dataset.single_task="Fold a towel" \
  --dataset.num_episodes=20 \
  --dataset.push_to_hub=false
```

作者经验：叠毛巾任务建议累计到 300 条左右 episode，训练 200k steps 左右，再观察泛化和失败模式。prompt 保持稳定，例如始终使用 `"Fold a towel"`，不要同一数据集内频繁切换描述。

可视化数据时打开：

```bash
rerun
```

## 5. 双臂训练和推理

### 5.1 双臂 ACT

```bash
HF_HUB_OFFLINE=1 lerobot-train \
  --dataset.root=/data/ps/VLA/lerobot_v2/my_datasets \
  --dataset.repo_id=local/fold_towel_001 \
  --policy.type=act \
  --output_dir=outputs/train/act_bimanual_fold_towel \
  --job_name=act_bimanual_fold_towel \
  --policy.device=cuda \
  --wandb.enable=false \
  --seed=100000 \
  --eval_freq=25000 \
  --save_freq=25000 \
  --steps=200000 \
  --policy.push_to_hub=false
```

### 5.2 双臂 Diffusion Policy

```bash
HF_HUB_OFFLINE=1 lerobot-train \
  --dataset.root=/data/ps/VLA/lerobot_v2/my_datasets \
  --dataset.repo_id=local/fold_towel_001 \
  --policy.type=diffusion \
  --output_dir=outputs/train/diffusion_bimanual_fold_towel \
  --job_name=diffusion_bimanual_fold_towel \
  --policy.device=cuda \
  --wandb.enable=false \
  --seed=100000 \
  --batch_size=64 \
  --eval_freq=25000 \
  --save_freq=25000 \
  --steps=200000 \
  --policy.push_to_hub=false
```

### 5.3 双臂 pi0/pi0.5 微调

如果基础权重已经下载到本地，使用本地 `--policy.path` 并保留 `HF_HUB_OFFLINE=1`。如果还没有下载权重，需要联网运行一次或提前手动下载。

pi0.5 示例：

```bash
HF_HUB_OFFLINE=1 lerobot-train \
  --policy.path=./pi05_base \
  --policy.dtype=bfloat16 \
  --policy.device=cuda \
  --dataset.repo_id=local/fold_towel_001 \
  --dataset.root=/data/ps/VLA/lerobot_v2/my_datasets \
  --seed=100000 \
  --batch_size=2 \
  --eval_freq=25000 \
  --save_freq=25000 \
  --steps=100000 \
  --save_checkpoint=true \
  --policy.push_to_hub=false \
  --wandb.enable=false
```

pi0 可以使用同样的数据集和训练参数，将 `--policy.path` 指向 `pi0_base`。如果视觉键名不匹配，按单臂 pi0 的方式增加 `--rename_map` 和 `--policy.input_features`。

### 5.4 双臂 pi0/pi0.5 推理的相机键名问题

这是本项目最重要的双臂经验。

训练时，模型配置文件会记住数据集里的视觉键名，例如：

```text
observation.images.base_0_rgb
observation.images.left_wrist_0_rgb
observation.images.right_wrist_0_rgb
```

推理时，`lerobot-rollout` 使用 `BiSOFollowerConfig`。这个类由 `left_arm_config` 和 `right_arm_config` 拼出双臂配置，会强制给传入左右臂配置的相机名加前缀：

```text
wrist_0_rgb        -> left_wrist_0_rgb 或 right_wrist_0_rgb
base_0_rgb 放右臂 -> right_base_0_rgb
```

问题是 `BiSOFollowerConfig` 没有一个稳定的顶层 `--robot.cameras` 来放“不属于任何手臂”的底座相机。因此底座相机只能塞进某一只手臂配置里，最后键名从训练时的 `base_0_rgb` 变成推理时的 `right_base_0_rgb`，模型配置和硬件观测键名不一致，推理会报错。

作者采用的可行方案：

1. 打开训练好的模型配置：

```text
/data/ps/VLA/lerobot_v2/outputs/train/2026-05-12/09-55-24_pi05/checkpoints/last/pretrained_model/config.json
```

2. 找到视觉特征键，把：

```text
observation.images.base_0_rgb
```

改成：

```text
observation.images.right_base_0_rgb
```

3. rollout 时把底座相机放到右臂配置中，并把左右腕部相机统一命名为 `wrist_0_rgb`：

```bash
HF_HUB_OFFLINE=1 lerobot-rollout \
  --robot.type=bi_so_follower \
  --robot.id=my_bimanual_follower \
  --robot.left_arm_config.port=/dev/ttyACM2 \
  --robot.right_arm_config.port=/dev/ttyACM0 \
  --robot.left_arm_config.cameras='{"wrist_0_rgb": {"type": "opencv", "index_or_path": 4, "width": 640, "height": 480, "fps": 30}}' \
  --robot.right_arm_config.cameras='{"base_0_rgb": {"type": "opencv", "index_or_path": 2, "width": 640, "height": 480, "fps": 30}, "wrist_0_rgb": {"type": "opencv", "index_or_path": 0, "width": 640, "height": 480, "fps": 30}}' \
  --policy.path=/data/ps/VLA/lerobot_v2/outputs/train/2026-05-12/09-55-24_pi05/checkpoints/last/pretrained_model \
  --policy.dtype=bfloat16 \
  --policy.device=cuda
```

更稳的做法是从采集阶段就统一使用推理阶段会出现的键名，避免训练后再改 `config.json`。

## 6. LeRobot 源码定位地图

读者想继续理解源码时，可以按这张地图查：

| 目标 | LeRobot 源码路径 |
| --- | --- |
| 命令行入口 | `src/lerobot/scripts/` |
| 校准入口 | `src/lerobot/scripts/lerobot_calibrate.py` |
| 查端口 | `src/lerobot/scripts/lerobot_find_port.py` |
| 查相机 | `src/lerobot/scripts/lerobot_find_cameras.py` |
| 遥操作入口 | `src/lerobot/scripts/lerobot_teleoperate.py` |
| 数据采集入口 | `src/lerobot/scripts/lerobot_record.py` |
| 训练入口 | `src/lerobot/scripts/lerobot_train.py` |
| rollout 推理入口 | `src/lerobot/scripts/lerobot_rollout.py` |
| 单臂 follower | `src/lerobot/robots/so_follower/` |
| 双臂 follower | `src/lerobot/robots/bi_so_follower/` |
| 单臂 leader | `src/lerobot/teleoperators/so_leader/` |
| 双臂 leader | `src/lerobot/teleoperators/bi_so_leader/` |
| 策略工厂 | `src/lerobot/policies/factory.py` |
| ACT | `src/lerobot/policies/act/` |
| Diffusion Policy | `src/lerobot/policies/diffusion/` |
| pi0 | `src/lerobot/policies/pi0/` |
| pi0.5 | `src/lerobot/policies/pi05/` |
| 数据集 | `src/lerobot/datasets/` |

pi0.5 重点阅读顺序：

1. `src/lerobot/scripts/lerobot_train.py`：看训练入口如何读取配置并调用 `make_policy(...)`。
2. `src/lerobot/policies/factory.py`：看 `pi05` 如何映射到 `PI05Policy`。
3. `src/lerobot/policies/pi05/configuration_pi05.py`：看 pi0.5 的训练参数和结构配置。
4. `src/lerobot/policies/pi05/modeling_pi05.py`：看 `PI05Policy`、`PI05Pytorch`、`forward`、`from_pretrained`。
5. `src/lerobot/policies/pi05/processor_pi05.py`：看图像、语言、状态、动作如何预处理。

## 7. 常见问题

### 7.1 为什么要设置 `HF_HUB_OFFLINE=1`？

LeRobot 的数据集和模型默认会尝试访问 Hugging Face Hub。本地复现、离线采集或不想上传数据时，使用：

```bash
HF_HUB_OFFLINE=1
--dataset.repo_id=local/your_dataset
--dataset.push_to_hub=false
--policy.push_to_hub=false
```

### 7.2 训练效果不好时先检查什么？

先看数据，而不是立刻加训练步数：

- 相机是否稳定，视角是否能看清关键接触区域。
- 左右臂动作是否同步，夹爪是否有卡死或极限值过窄。
- `dataset.single_task` 是否一致。
- 训练和推理时视觉键名是否一致。
- 数据量是否足够。双臂叠毛巾比单臂抓取更需要多样化 episode。

### 7.3 为什么同一个 USB 设备端口会变？

`/dev/ttyACM*` 取决于 Linux 枚举顺序。每次重插后都要用 `lerobot-find-port` 确认，不要只相信历史记录。稳定方案是写 udev 规则，为每个设备绑定固定别名。

### 7.4 什么时候改校准文件？

只有在确认硬件能安全运动、但软件限制过窄时才改。夹爪范围建议小步调整，不要一次把 `range_min` 或 `range_max` 改得过大。

