# 键盘控制

粉刷匠原生支持键盘,而且键盘事件和触控走同一套 `CGameMain::ClickDir`。
在“新手教学”等把触控方向键锁住的场景里,键盘仍能移动/打节奏,因为
`CGameMainLua` 的键盘监听不经过触控按钮的 LockFlag。

1.3.x 的 WASD 在 Lua `CGameMainLua:OnKeyDownEvent`;1.1.6.x 没有这层
Lua 监听,WASD 走 native `CGameMain::PreMsgDispatch` 的 `WM_KEYUP` 分支。

> 实现:`CGameMainLua:OnKeyDownEvent`(`misc/ShellClientLua/gamemain/CGameMainLua.lua`)、
> `CGameMain::ClickDir` / `CGameMain::PreMsgDispatch`(`libShellClient.so`)、
> `CGameStartLua:OnKeyDown`。

## 1. 游戏内按键

`CGameMainLua:OnKeyDownEvent` 监听 `WM_KEYDOWN`,用 **虚拟键码** 判断:

| 键 | 键码 | 调用 |
|---|---:|---|
| `W` | 87 | `ClickDir(eDF_Up)` |
| `S` | 83 | `ClickDir(eDF_Bottom)` |
| `A` | 65 | `ClickDir(eDF_Left)` |
| `D` | 68 | `ClickDir(eDF_Right)` |

`eDF_*` 是位标志(`eDF_Left=1`、`eDF_Right=2`、`eDF_Up=4`、`eDF_Bottom=8`、
`eDF_All=255`),由 `CRegisterShellCommon::RegisterFunction` 注册给 Lua。

`ClickDir` 同时做两件事:

1. `CRhythmWnd::EnableRhythm(true)` + `CRhythmWnd::ClickRhythm()`
   —— 判定一次节奏击打;
2. `CPlayerClient::MoveDir(x, y)`
   —— 给角色一个方向移动输入。

所以键盘不是“只移动”或“只打节奏”,而是和屏幕方向键完全等价。
`CGameButton:OnClickTop/Down/Left/Right` 也是调同一个 `ClickDir`,
只是额外加了一个箭头特效。

1.1.6.x 没有这段 Lua;WASD 由 native `CGameMain::PreMsgDispatch` 在
`WM_KEYUP`(257)里处理 65/68/83/87,再调 `ClickDir`。也就是说一测的
键盘节奏是在**抬手**时判定,1.3.x 改成了按下。

主菜单的 `CGameStartLua:OnKeyDown` 只处理 `VK_ESCAPE`:

```lua
if nChar ~= VK_ESCAPE then return end
g_App:Quit();
```

也就是主界面按 Esc 直接退出游戏;游戏内没有暂停菜单。

## 2. 调试键(为什么启用不了)

`CGameMainLua:OnKeyDownEvent` 在 WASD 之后还有一段:

```lua
if not g_App:IsDebug() then
    return;
end
```

只有 `IsDebug()` 为真时才处理:

| 键 | 功能 |
|---|---|
| `Space` | `Director:Stop()` |
| `F1`–`F6` | `Scene:AddTargetPlay(1/10/100/1000/10000/100000)`;只改内部计数,无可见 UI |
| `-` / `+` | 场景缩放 ×1.1 / ÷1.1 |
| `←` / `→` / `↑` / `↓` | 场景偏移 ±50px |

关键点:**`IsDebug()` 只是第一道门**。Android 正式包的
`CGameAppClient::IsDebug()` 是编译期常量:

```c
int CGameAppClient::IsDebug(...) {
    return 0;
}
```

`CGameAppClient::SetDebugFlag(bit, bool)` 仍然会写 `this+676` 的标志位,
但 `IsDebug()` 根本不读它。因此:

- 控制台里输入 `/debug 1` 只会改标志位,不会让 F1–F6 生效;
- `/help` 也调用同一个 `SetDebugFlag(1, true)`,同样无效;
- 这不是“没找到开关”,而是 release 包把调试入口编译掉了。

但**即使把 `IsDebug()` patch 成 `return 1`,或者直接删掉 Lua 里的
`if not g_App:IsDebug()` 判断,Android 上这些键仍然大多不会有反应**:

1. Android 的键码转换只放行一个白名单(见 §4):
   - 数字 `0-9`、字母 `A-Z`、`F1-F12`、`Space`、`Enter`、`Tab`、
     `Esc`、左右 `Shift` 等;
   - `←/→/↑/↓`、`+`、`-`(包括小键盘)不在白名单里,
     `CAndroidApp::AndroidInputHandler` 直接 `return 1` 把事件丢掉,
     根本到不了 Lua。
2. `F1-F6` 即使到了 Lua,动作也只是
   `CGameSceneClient::AddTargetPlay(n)`,实现是
   `*(this + 528) += n`;当前客户端里没有把这个值画到界面上的逻辑,
   所以看起来“毫无反应”。
3. `1.1.6.x` 的原生调试键同理:即使进入 `CGameMain::OnKeyDown`,
   F1-F6 也只是累加 target-play 计数,`+/-`/方向键在 Android 输入层
   就被丢掉。

所以 `+/-`/方向键在 Android 上**无论怎么 patch `IsDebug` 都不会工作**;
F1-F6 即使触发也只是改内部计数,不会有可见效果。`Space`(`Director:Stop()`)
是这一段里唯一理论上可见的键,而且 `Space` 在白名单里;如果去掉判断后
`Space` 也没反应,说明运行的 Lua 并没有被改到(包内 Lua 未重新打包,
或 patch 打在了错误的 ABI/文件偏移),不是输入层的问题。

要真正恢复这些键,需要同时:

- patch `CAndroidApp::AndroidInputHandler`,把方向键/`+/-` 的 Android
  keycode 映射成对应的 `VK_*`;
- 或者在 `CGameMainLua`/`CGameMain` 里给调试动作接一个可见的 UI/日志。

只在 Win32 控制台或带完整键盘映射的构建上,`IsDebug` 的 patch 才有意义。

> 1.3.3 armeabi-v7a 的 `CGameAppClient::IsDebug` 在 IDB 里是
> `0x386EF4`。直接改 APK 时要按 ELF program header 把虚拟地址换成
> 文件偏移,并确认设备加载的是同一 ABI;只改 `armeabi` 而设备跑
> `armeabi-v7a` 不会生效。

## 3. 调试控制台

虽然调试键被关掉,控制台本身还在:

- `CClientCmdMgr` 在 `CGameClient:OnStart` 创建;
- 如果 Lua 全局 `SHOW_DEBUG_INPUT` 为真,启动时直接显示输入框;
  正式包没有定义这个全局,所以默认隐藏;
- 主界面在 3 秒内连续点击 **8 次 `wifi` 图标** 会调用
  `ShowDebugInput()`(见 `CGameStartLua:OnClickDebug`);
- 输入框是 `gui/cfg/debug_input.gui`,回车执行,↑/↓ 翻历史。

`CClientCmdMgr:RegisterAll` 注册的命令大致分:

| 类别 | 命令 |
|---|---|
| 聊天/窗口 | `/chat`、`/dumpwnd`、`/show`、`/hide`、`/gui_debug` |
| 网络 | `/setgasdelay`、`/setworlddelay`、`/ForceCloseField` |
| 渲染/性能 | `/framelimit`、`/boolopt`、`/intopt`、`/resolv`、`/profile`、`/timescale`、`/reloadshader`、`/dumpres` |
| 战斗/场景 | `/add_item`、`/balance`、`/setdirectorai`、`/InitSkill`、`/replay`、`/joinroom` |
| 音频/视频 | `/setmusicvolume`、`/playvideo`、`/getallmusic` |
| 运营/商店 | `/shop`、`/vip`、`/recharge`、`/sdkresult`、`/test_prize_show` |
| 其他 | `/debug`、`/help`、`/guide`、`/addnotice`、`/listfile`、`/showplayerinfo` |

命令里的 `/s `、`/sp `、`/w `、`/wp ` 会走服务器 GM 通道
(`CSendScriptedCmd` / `CSendWorldGMCmd`),本地命令则直接调 Lua/C++。

## 4. Android 输入

Android 侧由 `CAndroidApp::AndroidInputHandler` 处理 `AInputEvent`。
它**不是**把所有按键都转成 `WM_KEYDOWN`:只映射下面这些,其余直接
`return 1` 丢弃。

| Android keycode | 引擎 wParam | 键 |
|---:|---:|---|
| 7–16 | 48–57 | `0`–`9` |
| 29–54 | 65–90 | `A`–`Z` |
| 131–142 | 112–123 | `F1`–`F12` |
| 61 | 9 | `Tab` |
| 62 | 32 | `Space` |
| 66 | 13 | `Enter` |
| 67 | 8 | `Backspace` |
| 4 | 27 | `Esc` |
| 59 / 60 | 160 / 161 | 左 / 右 `Shift` |
| 57 / 58 | 164 / 165 | 左 / 右 `Alt` |
| 82 / 83 | 162 / 163 | `Menu` / `Notification` |
| 24 / 25 | 5 / 6 | 音量键 |

`←/→/↑/↓`(keycode 19–22)、`-`(69)、`=`(70)、`+`(81)、
小键盘加减(156/157)都不在表里,会被 `AndroidInputHandler` 直接吃掉。
实体键盘、模拟器“键盘输入”、蓝牙键盘走的都是这条路径,所以结果一致;
MuMu 的“按键映射”则是模拟器层把键映射成触控,和这里不是同一条路径。

`VK_*` 常量本身仍由引擎注册给 Lua,和 Windows 虚拟键码一致
(`VK_ESCAPE=27`、`VK_SPACE=32`、`VK_F1=112` 等);问题不在常量值,
而在 Android 输入层有没有把对应 keycode 送进来。

要绕过模拟器的按键映射,可以直接用 ADB 发 Android keycode:

```text
adb shell input keyevent 131   # F1
adb shell input keyevent 19    # DPAD_UP(会被 AndroidInputHandler 丢掉)
adb shell input keyevent 69    # MINUS(会被丢掉)
```

如果 `131` 仍无反应,问题就在应用的 `OnKeyDown` 或可见性逻辑,
不在输入映射;如果 `19`/`69` 无反应,则是输入层按预期丢弃。
