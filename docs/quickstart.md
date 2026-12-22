# M1 Player 快速开始

## 系统要求

- Windows x64
- 可以运行现代浏览器
- 本地端口 `8080` 未被其他程序占用

M1 Player 不要求安装 Node.js、CMake、Visual Studio 或 Python。

## 启动

1. 下载并解压 `releases/DOW-Meridian-Player-M1.zip`
2. 双击 `run.bat`
3. 等待浏览器打开 `http://127.0.0.1:8080/`
4. 如果浏览器没有自动打开，手动访问该地址

## 推荐体验顺序

1. 点击 `PLAY`
2. 点击 `PAUSE`
3. 点击 `Step +1`
4. 点击 `Step +10`
5. 点击 `5x` 或 `20x`
6. 在地图上点击或右键一个无人机
7. 发送新的航点指令
8. 查看右侧指标和底部回执终端
9. 点击 `Reset` 重新开始

## 退出

关闭浏览器后，在启动窗口按 `Ctrl+C`。也可以在任务管理器中结束 `meridian.exe`。

## 常见问题

### 页面打不开

确认 `meridian.exe` 仍在运行，并检查 `8080` 端口是否被其他程序占用。

### 页面显示不完整

确认解压后保留了 `www/`、`assets/` 和 `meridian.exe` 的相对目录关系。

### 如何报告问题

请提供 Windows 版本、复现步骤、截图和启动窗口中的错误信息。反馈模板见 [`feedback.md`](feedback.md)。