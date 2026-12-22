# DOW-Meridian Player

## 源点子午｜多智能体实时仿真与实验平台

DOW-Meridian Player 是「源点子午」的 M1 技术预览包。它提供一个本地运行的多智能体仿真实验场景，支持观察实体状态、发送控制指令、查看实时指标和重置实验。

当前演示场景包含 6 架民用巡检无人机、2 个地面通信基站和 1 个低空警示区。

> 当前版本用于仿真、实验和软件演示。它使用简化运动学模型，不用于真实飞行决策。

![Meridian M1 B站封面](assets/cover/meridian-m1-bilibili-cover-v2.png)

![Meridian M1 B站 4比3 封面](assets/cover/meridian-m1-bilibili-cover-4x3.png)

## M1 当前能力

- Windows x64 单机 Player
- 本地 C++20 仿真内核
- Web 控制台实时态势
- 播放、暂停、单步、倍速和 Reset
- 地图航点指令与命令回执
- 实时指标曲线
- 本地运行，不要求 Node.js 或云端账号

## 快速体验

1. 下载 [`DOW-Meridian-Player-M1.zip`](releases/DOW-Meridian-Player-M1.zip)
2. 解压到本地目录
3. 双击 `run.bat`
4. 浏览器打开 `http://127.0.0.1:8080/`
5. 点击 `PLAY`，尝试 `PAUSE`、`Step +1`、`Step +10`、`5x` 和 `Reset`
6. 在地图上点击或右键选择无人机，发送新的航点指令

完整说明见 [`docs/quickstart.md`](docs/quickstart.md)。

## 运行截图

### 初始场景

![M1 初始运行场景](assets/screenshots/qa/t10.0.png)

### 命令回执和指标

![M1 命令回执与指标](assets/screenshots/qa/t117.5.png)

### M1 技术预览界面

![M1 技术预览](assets/screenshots/qa/t198.0.png)

更多 QA 截图位于 [`assets/screenshots/qa`](assets/screenshots/qa)。

## 当前边界

- 当前版本没有 Python SDK
- 当前版本没有 `.mrd` 录像回放
- 当前版本没有外部仿真器适配器
- 当前版本不包含完整离线地图数据
- 当前运动模型为简化运动学模型
- 当前版本不提供真实设备控制能力

项目状态见 [`docs/current-status.md`](docs/current-status.md)，后续路线见 [`docs/roadmap.md`](docs/roadmap.md)。

## 反馈方式

如果你正在做多智能体、机器人或低空算法，并希望把自己的算法接入这个实验台，可以提交 Issue 或参考 [`docs/feedback.md`](docs/feedback.md) 提供信息。

## 许可证说明

这个公开仓库是 M1 Player 技术预览展示仓库，当前不授予 DOW-Meridian 核心实现的开源许可。源代码不包含在本仓库中。发布和许可证说明见 [`docs/licensing.md`](docs/licensing.md)，第三方组件声明见 [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)。