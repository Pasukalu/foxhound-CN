# foxhound 中文版

本项目是开源项目 [readmet3xt-lab/foxhound](https://github.com/readmet3xt-lab/foxhound)（基于上游 v0.8.2 / 提交 `7281175`）的**简体中文汉化编译版**，遵循原项目 **GPL-3.0-or-later** 开源协议。

> **合规声明**：本仓库及发行版**不包含任何游戏本体文件、代码或资源，也不包含 NVIDIA Streamline SDK 文件**。运行需要你自有合法获取的游戏副本；如需 DLSS / 帧生成需自行从 NVIDIA 官方下载 Streamline SDK。

- 英文原版说明文档：[README.md](README.md)
- 预编译成品下载：[Releases](https://github.com/Pasukalu/foxhound-CN/releases/latest)

## 中文版主要改动

1. **启动器全界面简体中文化（[launcher/Launcher.cs](launcher/Launcher.cs)）**
   - 汉化主启动器窗口、路径配置行（游戏目录 / Streamline 目录 / 缓存目录）、全部图形/性能下拉选项与底部详细提示文案。
   - 汉化 **“推荐设置”** 硬件检测结果对话框、着色器转译与管线预编译进度窗口、内存/页面文件不足警告及 Windows 10 D3D12 运行时下载提示。
   - 汉化游戏内 **F1 设置菜单**（实时生效 / 重启后生效标记、重启/退出确认弹窗）以及 **键鼠控制** 改键窗口（含鼠标按键与灵敏度/反转设置）。
   - 界面字体切换为 `Microsoft YaHei UI`，在高 DPI 缩放下中文显示更清晰锐利。
2. **构建脚本 UTF-8 编码与非交互环境修复（[scripts/build-launcher.ps1](scripts/build-launcher.ps1)）**
   - 为 `csc.exe` 增加 `-utf8output -codepage:65001`，避免简体中文系统下源码被按默认代码页解析导致界面乱码。
   - 打包阶段设置 `$ProgressPreference = 'SilentlyContinue'`，修复部分终端环境中 `Compress-Archive` 调用进度条报错的问题。
3. **随包说明文档汉化（[launcher/README.txt](launcher/README.txt)）**
   - 同步提供简明中文使用说明、键鼠默认键位表与配置/日志/存档路径速查。

## 快速开始

1. 前往 [Releases](https://github.com/Pasukalu/foxhound-CN/releases/latest) 下载 `foxhound-windows-x64.zip` 并解压到任意目录（保持 `Foxhound.exe` 与 `victory.exe` 在同一文件夹内）。
2. 运行 `Foxhound.exe`（若 Windows SmartScreen 提示未知发布者，点击「更多信息」→「仍要运行」）。
3. 首次启动按提示选择**你自有合法游戏副本所在文件夹**（包含游戏 `.exe` 的目录），程序会自动在桌面创建快捷方式并弹出硬件“推荐设置”。
4. **开启 DLSS / DLSS 帧生成（可选，NVIDIA RTX 显卡推荐）**：
   - 前往 NVIDIA 官方发布页下载 `streamline-sdk-v2.14.16.zip`：https://github.com/NVIDIA-RTX/Streamline/releases
   - 解压后在启动器 **“Streamline 目录”** 行中选择解压文件夹（或其 `bin\x64` 目录），或直接放到 `Foxhound.exe` 同级的 `streamline` 文件夹中即可自动识别。
5. 点击 **“开始游戏”**：首次运行会在加载界面自动转译着色器（约 2–5 分钟，仅一次）并预编译已知管线；游玩过程中按 **F1** 可随时打开中文设置菜单。

## 自行从源码编译

需要安装 [Git](https://git-scm.com/)、[Rust](https://rustup.rs)（工具链版本见 `rust-toolchain.toml`）与 [Visual Studio Build Tools](https://visualstudio.microsoft.com/visual-cpp-build-tools/)（勾选「使用 C++ 的桌面开发」）：

```powershell
git clone https://github.com/Pasukalu/foxhound-CN.git
cd foxhound-CN
.\scripts\build-launcher.ps1 -Package
```

编译打包产物位于 `target\foxhound-windows-x64\` 与 `target\foxhound-windows-x64.zip`。

## 开源许可与致谢

- 上游项目：[readmet3xt-lab/foxhound](https://github.com/readmet3xt-lab/foxhound) 及 [VIctory](https://github.com/Marvisak/VIctory) 等社区贡献者
- 开源协议：[GPL-3.0-or-later](LICENSE)（详见 [docs/asset-policy.md](docs/asset-policy.md)）
- 本仓库及发行版**不包含任何受版权保护的游戏文件或 NVIDIA 闭源二进制文件**。
