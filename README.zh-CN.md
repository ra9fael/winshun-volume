# TaskbarVolume — Win顺任务栏应用音量插件

[English](README.md)

在任务栏应用图标上按住 Ctrl 滚动鼠标滚轮，可调整**该应用**的音量；在托盘音量图标上操作，可调整**系统主音量**。按住 Ctrl 左键单击可切换静音。也可以使用 `vol` 关键字完成同样的操作。

## 演示与控件预览

<details>
<summary>显示演示视频</summary>

<video controls preload="metadata" width="720">
  <source src="https://github.com/user-attachments/assets/10d7b2a6-c770-4979-b027-ff39f0828e60">
  <a href="https://github.com/user-attachments/assets/10d7b2a6-c770-4979-b027-ff39f0828e60">打开演示视频</a>
</video>

</details>

![TaskbarVolume 控件预览](https://github.com/user-attachments/assets/192f1fd5-0043-47d1-8975-4e54ef12fb17)

## 使用方法

### 鼠标操作

插件只识别单独按下的 Ctrl 键。带有 Alt、Win 或 Shift 的组合键、模拟输入以及任务栏之外的操作都会原样传递给系统：

| 指针所在位置 | Ctrl+滚轮 | Ctrl+左键单击 |
| --- | --- | --- |
| 任务栏应用图标 | 调整该应用的音频会话音量 ±N% | 切换该应用的静音状态 |
| 托盘音量图标 | 调整系统主音量 ±N% | 切换系统主音量的静音状态 |
| 已识别但没有目标 | 吞掉事件，并通过浮层说明原因 | 同左 |
| 其他位置 | 原样传递 | 原样传递 |

### 键盘操作

输入 `vol`（或 `音量`）。空查询会列出系统主音量和所有应用音频会话；输入文字可以按名称筛选会话。查询本身只读，执行动作前不会修改任何内容。

- Enter：切换静音
- Ctrl+Enter：增大音量
- Shift+Enter：减小音量

调整音量时会显示一个不会激活其他窗口的小型浮层。滚轮调整会显示应用名称、大号百分比和进度条，例如 `Chrome 35%`。调整主音量时，浮层显示对应的**输出设备**，与任务栏自身提示中的设备名称一致，例如 `Headphones (SHEYIN X5)`。

静音和被阻止的结果会在灰色第一行显示应用或设备名称，并在加粗第二行显示状态；没有目标的错误只显示一行居中的文字。浮层位置由 `overlayAnchor` 设置（默认居中），以指针所在显示器为准，并可通过 `overlayOffsetX/Y` 微调；可选的 `mouse` 位置会跟随指针。

右下角面板会贴合工作区的底边和右边，完全覆盖任务栏在此处显示的提示和悬停预览。面板显示期间保持置顶，并可通过 `overlayOffsetX/Y` 移到其他位置。面板会自动消失。

### 托盘音量图标的识别方式

托盘按钮通过 Explorer 的 XAML 类名 `SystemTray.OmniButtonRight` 和 AutomationId `SystemTrayIcon` 识别，不依赖 Windows 显示语言；本地化的 `音量`/`Volume` 可访问名称仅作为后备方式。

在 100% 缩放的任务栏上，该按钮报告的矩形为 24×48 像素，与网络按钮之间相隔 4 像素。因此，命中区域会向短边方向扩大四分之一，但不会越过相邻的托盘按钮。这样可以容忍远程桌面指针、高清缩放任务栏或触摸板造成的几像素偏差，同时保留相邻网络和时钟按钮的正常操作。

## 系统要求

- Windows 10/11（任务栏 UIA：`Shell_TrayWnd`、Windows 11 XAML 按钮以及经典的 `MSTaskListWClass`）。
- Win顺 0.22.0 或更高版本：这是一个社区原生插件包（`exe`），插件库将其标记为 `unreviewed-native`。
- 正在运行此常驻插件的 Win顺，且 `volume.exe` 必须放在 `plugin.json` 旁边。
- 使用 CMake 和 C++17 编译器（MinGW-w64 或 MSVC）从源码构建：

  ```powershell
  cmake -S . -B build
  cmake --build build --config Release
  ```

构建后，`volume.exe` 会放在仓库根目录的 `plugin.json` 旁边；`tvb_tests.exe` 和 `VolumeTestTarget.exe` 会放在构建目录中。使用 Visual Studio 等多配置生成器时，它们位于 `build/<config>/`。

## 发布与构建来源

`v0.1.1` 是本仓库发布包对应的源码标签。该版本使用 CMake 3.29、Ninja 和 MinGW-w64 GCC 13.2（UCRT）从此仓库构建：

```powershell
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

程序使用静态链接（见 [CMakeLists.txt](CMakeLists.txt) 中的 `-static` 链接选项），目标机器不需要 `libstdc++`、`libgcc` 或 `winpthread` DLL。发布归档 `ra9fael.volume-0.1.3.wsplugin` 包含 `plugin.json`、`volume.exe`、本文档和 LICENSE；其 SHA-256 写在发布说明中。

目前发布的版本仅使用 MinGW 的 `-static` 构建。不要发布 MSVC 构建版本：MSVC 默认的动态 CRT 会依赖 `VCRUNTIME140.dll` 和 `MSVCP140.dll`，而插件宿主不会附带这些 DLL，因此目标机器没有 Visual C++ 运行库时插件无法加载。如果使用 MSVC 构建，请保留 [CMakeLists.txt](CMakeLists.txt) 中的 `MSVC_RUNTIME_LIBRARY` 设置，并使用下面的命令确认没有列出 `VCRUNTIME`：

```powershell
objdump -p volume.exe | findstr VCRUNTIME
```

这是一个社区原生插件：需要 Win顺 0.22.0 或更高版本，插件库将其标记为 `unreviewed-native`。安装和每次更新都需要用户确认；公开源码、构建命令和 SHA-256 用于记录来源，不代表代码审查结论。

## 权限

插件只请求并只获得 `permissions: ["ui"]`：

- 使用 UI Automation 读取任务栏按钮和托盘音量图标。
- 使用窗口命中测试和 `EnumWindows` 将窗口标题映射到进程。
- 使用全局低级鼠标钩子和浮层窗口。

插件不会请求 `elevated`、`processes`、`network`、`system:settings` 或剪贴板权限，也不会注入输入。

## 数据位置

插件不持久化任何数据，不写入文件，未使用 `WS_DATA_DIR`。插件不保存密钥、不访问网络，也不包含遥测。

## 故障处理

- 音频服务不可用时，查询会返回灰色的“音频服务不可用”行；执行动作会提示失败，不会伪装成成功。
- 远程桌面连接期间，默认输出设备是 `Remote Audio`，所有功能正常。会话断开后，该端点会消失（`GetDefaultAudioEndpoint` 返回 `E_NOTFOUND`，活动渲染端点为零），此时手势仍会被识别，但会报告无法读取系统音量或静音状态。插件不会缓存该失败；每次操作都会重新枚举端点，重新连接后无需重启插件即可恢复。
- 应用按钮会依次通过 UIA AutomationId（`Appid: <AppUserModelID>`）、隐含的 `{GUID}\\…\\app.exe` 标识和可执行文件名映射到进程，窗口标题只作为最后的后备方式。
- UWP 应用的按钮位于 `ApplicationFrameHost` 的 `ApplicationFrameWindow` 中，而该框架进程本身没有音频会话。插件会继续追踪它承载的应用进程：Windows 10 和早期 Windows 11 使用子窗口，较新的 Windows 11 使用框架保持 cloaked 时组合出的独立顶层窗口。这样手势会发送到真正播放声音的进程（Media Player、照片、时钟、设置等）。框架窗口的 AppUserModelID 对应该应用，任务栏按钮和音频会话也使用相同标识。
- 音频会话通过进程 ID 和可执行文件路径匹配。Chromium 应用（Edge/Chrome）可能在与窗口进程不同的 renderer/utility 进程中播放声音；两者都不匹配时，插件最多沿父进程链向上查找三层。WebView2 宿主的音频可能位于 `msedgewebview2.exe`，它是任务栏按钮进程的孙进程。插件不会将系统宿主（explorer、svchost、SearchHost、RuntimeBroker、ShellExperienceHost）的后代匹配到任务栏按钮，因为这种父子链无法确定音频属于哪个应用。
- 插件会收集所有活动输出设备上的会话，而不是只收集默认设备上的会话。通过设置或应用自身选择其他输出设备的应用仍然可以控制。浮层显示并调整实际正在播放的会话：活动会话优先于同一应用的空闲会话，默认设备用于打破平局，因此残留的静音会话不会再导致数值变化而听不到声音。`vol` 列表会在会话不属于默认设备时显示设备名称。
- 插件会跟随输出设备变化。Core Audio 不会因为设备刚刚不再是默认设备而报告错误；该设备仍然有效并接受 `SetMasterVolumeLevelScalar`，读回值也一致。因此每次操作前都会将绑定端点与当前默认端点比较，发现变化后重新绑定。切换输出设备、插入耳机或在设置中更改默认设备后，下一格滚轮操作即可生效；`plugins.log` 每个设备记录一行 `following output device …`。默认使用 `eConsole` 端点；如果该角色没有默认端点，则依次回退到 `eMultimedia` 和 `eCommunications`。
- 一个任务栏按钮对应多个不同进程时，插件会吞掉鼠标事件，并通过浮层说明无法确定目标，绝不会猜测。
- 已解析的应用没有音频会话时，插件会吞掉事件并显示“没有音频会话”，不会让点击的另一半以幽灵点击形式传给任务栏。Windows 只有在应用打开音频流后才会创建应用会话，并会在最后一个流结束后删除它；从未播放过声音的应用会显示该提示。已经播放过声音并保留空闲会话的应用仍可控制，在播放前设置音量也会生效。
- 任务栏布局变化等待下一次快照重建时（最多约 0.6 秒，通常更短），应用按钮手势会直接传递，不会作用于旧布局；托盘音量按钮仍可使用。只有可能移动或移除按钮的事件才会使快照失效，例如新窗口、窗口关闭或任务栏自身几何变化。窗口标题变化（VPN 客户端状态、浏览器标签页标题、通知提示等）只会安排静默重建，不再使快照失效。工具提示、通知和悬停预览等工具窗口不会触发重建，因为它们不能拥有任务栏按钮。
- 设备失效时，后端会重新绑定并重试一次；重新绑定失败会直接报告，不会继续使用已释放的设备重试。
- 设置值超出范围时会回退到默认值。
- UI Automation 初始化失败或 `SetWinEventHook` 丢失时，插件会记录一次日志，并在解析线程上每 5 秒重试，因此即使插件早于任务栏启动，也能自动恢复。
- `WH_MOUSE_LL` 安装失败时会使用逐渐增长的退避间隔重试（300 毫秒、1 秒、5 秒，之后每 30 秒一次），不会悄悄保持无手势状态。
- Windows 10/11 任务栏、多显示器和副任务栏会在后台线程中每秒刷新，并在窗口或任务栏变化后很快刷新；关闭手势后，鼠标钩子和刷新器都会停止。

## 测试

```powershell
ctest --test-dir build          # 73 个单元测试 + 3 个依赖音频的集成测试
```

测试分层如下：

- **单元测试（73 项，可在任意环境运行）**：鼠标决策、命中区域扩展、滚轮累积、音量计算、设置、会话排序（`session_pick.h`）、应用匹配（进程 ID、可执行文件路径、限制深度的父进程链），以及使用假后端测试 worker 的排队操作（步进、范围限制、静音切换、失败和“没有会话”提示的双语文本）。
- **`tools/e2e_protocol.py`（需要音频端点）**：按照宿主的方式通过 JSON 行驱动真实的 `volume.exe`，执行初始化、查询、动作和关闭。它检查列表结构，将一个会话准确减少并恢复 `percentPerStep`，切换主音量静音并恢复，然后确认进程正常退出且日志没有异常。
- **`tools/e2e_target.py`（需要音频端点）**：与 `tools/VolumeTestTarget` 构成闭环。该工具让受控进程播放静音，插件的写入必须反映在目标进程自己的 `ISimpleAudioVolume` 读数中，且目标会话必须出现在插件列表中；插件的判断会与实际拥有音频流的进程比较。
- **`tools/e2e_device_switch.py`（需要音频端点和你的同意）**：切换系统默认输出设备并恢复，是针对旧绑定问题的回归测试。只有设置 `TVB_E2E_DEVICE_SWITCH=1` 时才运行；它会在真实的 `volume.exe` 运行期间切换默认设备，检查插件记录重新绑定，读取新设备的主音量，并恢复原始值。测试使用与设置应用相同的未公开 `IPolicyConfig` 接口，并声明正确的 IUnknown 布局；错误的 IDispatch 布局会让每个方法落在错误的虚函数表位置并导致调用方崩溃。
- **手动测试**：在 Windows 11 上手动检查任务栏按钮映射、应用和托盘图标上的 Ctrl+滚轮/左键、浮层以及事件驱动的快照刷新。注入真实鼠标事件会干扰用户桌面，因此这些项目保留为手动测试；`wsbench` 为可选工具。

如果机器没有音频端点，两个集成测试都会以代码 77 退出，ctest 会将其报告为 *Not Run*，而不是失败；无头 CI 环境无需降低断言即可保持通过。

## 许可证

MIT，详见 [LICENSE](LICENSE)。
