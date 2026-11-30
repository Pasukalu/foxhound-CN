Foxhound 中文版（v0.8.2）
=========================

用于在 Windows 上原生运行自有 Xbox Series 游戏副本的兼容层（针对 NVIDIA RTX 优化）。
本程序不包含任何游戏文件，需自备合法获取的游戏副本。

系统要求
--------
- 自有合法游戏副本（包含游戏 .exe 的目录）。
- Windows 11 64 位（Windows 10 需由启动器自动下载 Microsoft D3D12 Agility SDK 放入同级 D3D12 文件夹）。
- 支持 DirectX 12（Shader Model 6.6 / Mesh Shader）的显卡及最新驱动。
- 32 GB 及以上内存（建议保持 Windows 页面文件/虚拟内存开启，总提交内存约 48 GB），SSD 固态硬盘。
- 1440p Series X 配置建议 12 GB 及以上显存；12 GB 以下显存建议选择 1080p 档位（Series S 配置）。
- 如需开启 DLSS / DLSS 帧生成：需自行从 NVIDIA 官方下载 Streamline SDK
  (https://github.com/NVIDIA-RTX/Streamline/releases，例如 streamline-sdk-v2.14.16.zip)，
  解压后在启动器“Streamline 目录”中指定，或在 Foxhound.exe 同级放置名为 streamline 的文件夹。

快速上手
--------
1. 保持 Foxhound.exe 与 victory.exe 在同一目录下。
2. 运行 Foxhound.exe。
3. 首次启动会提示选择游戏目录（包含游戏 .exe 的文件夹），并在桌面创建快捷方式。
   “缓存目录”（可选）：用于存放转译后的着色器与预编译管线（约数 GB），默认在 C 盘，可改为其他磁盘。
4. 点击右上角“推荐设置”可按本机硬件自动推荐参数，或手动调整后点击“开始游戏”：
   - 首次运行及更新版本后：加载界面会自动转译游戏着色器（约 2–5 分钟，仅一次）。
   - 每次启动前：自动预编译历史运行记录过的渲染管线（平时数秒；更新版本或显卡驱动后较久）。
   - 首次进入某个新场景时可能出现短暂卡顿或物体延迟显示，之后会自动记忆并在下次启动前预编译。
5. 游戏内按 F1 可随时呼出设置菜单（可修改控制键位、重启或退出游戏）。

键鼠控制
--------
支持手柄。键盘与鼠标可在启动器或游戏内 F1 菜单点击“键鼠控制”自由改键并实时生效。
默认键位：WASD 移动，鼠标或 IJKL 转动视角，Enter/空格 = A，Backspace = B，X = X，Y = Y，
Esc = 菜单，Tab = 视图，Q/E = 左右肩键，鼠标右键/左键或 Z/C = 左右扳机，
F/Shift = 左摇杆按下，H/鼠标中键 = 右摇杆按下，方向键 = 十字键。

文件位置
--------
启动器设置   %LOCALAPPDATA%\foxhound\launcher.ini
运行日志     %LOCALAPPDATA%\foxhound\logs
键鼠配置     %LOCALAPPDATA%\foxhound\controls.txt
着色器缓存   %LOCALAPPDATA%\victory\cache（可安全删除）
游戏存档     %LOCALAPPDATA%\victory\data
