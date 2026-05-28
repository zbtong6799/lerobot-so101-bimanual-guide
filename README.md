# LeRobot SO-101 单臂与双臂协同复现教程

这个项目整理了基于 [huggingface/lerobot](https://github.com/huggingface/lerobot) 和 SO-101 机械臂完成单臂、双臂协同复现的实践经验。重点不是重复官方单臂教程，而是补齐双臂环境中容易缺失的端口、校准、相机命名、数据采集、训练和推理细节。

## 适用范围

- Ubuntu 下 SO-101 follower/leader 端口权限配置。
- 单臂校准、遥操作、带相机遥操作和数据采集。
- 双臂 `bi_so_follower` / `bi_so_leader` 校准、遥操作、带相机遥操作和数据采集。
- 单臂 ACT、Diffusion Policy、pi0、pi0.5 的训练与推理。
- 双臂 ACT、Diffusion Policy、pi0、pi0.5 在叠毛巾任务上的训练与推理经验。
- LeRobot 0.5.x 中双臂底座相机键名和推理部署不一致的问题定位。

## 版本说明

本教程按作者复现时使用的 LeRobot 版本整理。2026-05-28 检索官方仓库时，`main` 分支 `pyproject.toml` 中的包版本为 `0.5.2`，而 GitHub Releases 页面最新发布版仍显示 `v0.5.1`。双臂底座相机命名问题来自 `0.5.2` 行为。

为了保证可复现，不建议直接跟随浮动的 `main` 分支。读者应在自己的环境中记录：

```bash
python -c "import lerobot; print(getattr(lerobot, '__version__', 'unknown'))"
pip show lerobot
git -C /path/to/lerobot rev-parse HEAD
```

## 文档入口

- [系统教程与经验汇总](docs/lerobot-so101-bimanual-guide.md)：从安装环境到双臂推理的完整流程。

## 建议仓库结构

```text
.
├── README.md
└── docs/
    └── lerobot-so101-bimanual-guide.md
```

后续如果继续沉淀代码，建议新增：

```text
commands/       # 可直接复制运行的单臂/双臂命令脚本
configs/        # 相机、端口、任务名、训练参数示例
notes/          # 实验日志、错误记录、硬件布置照片说明
assets/         # 接线图、相机视角图、任务示意图
```

## 快速阅读路线

1. 先读教程中的“版本与环境”以及“端口和相机约定”。
2. 单臂读者按“单臂流程”完成校准、遥操作、采集和训练。
3. 双臂读者重点读“双臂流程”和“双臂 pi0/pi0.5 推理的相机键名问题”。
4. 想读源码的读者直接跳到“LeRobot 源码定位地图”。

## 关键经验

- 每次重新插拔 USB 后，先用 `lerobot-find-port` 和 `lerobot-find-cameras opencv` 重新确认端口与相机编号。
- 临时端口授权可以用 `sudo chmod 666 /dev/ttyACM*`，长期使用建议写 udev 规则。
- 校准文件保存在 `~/.cache/huggingface/lerobot/calibration/`，双臂调试时要确认 leader/follower 和 left/right 的 ID 没有混淆。
- 双臂相机命名必须训练、数据集、推理三处一致。`BiSOFollowerConfig` 会给左右臂相机强制加 `left_` / `right_` 前缀，底座相机尤其容易出错。
- 如果数据采集中断，可以在同一个数据集上使用 `--resume=true` 续录；新建数据集第一次录制不要加。
