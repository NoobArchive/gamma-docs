# 键盘控制

粉刷匠原生支持键盘,而且键盘事件和触控走同一套 `CGameMain::ClickDir`。
在“新手教学”等把触控方向键锁住的场景里,键盘仍能移动/打节奏,因为
`CGameMainLua` 的键盘监听不经过触控按钮的 LockFlag。

> 实现:`CGameMainLua:OnKeyDownEvent`(`misc/ShellClientLua/gamemain/CGameMainLua.lua`)、
> `CGameMain::ClickDir`(`libShellClient.so`)、`CGameStartLua:OnKeyDown`。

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
| `F1`–`F6` | `Scene:AddTargetPlay(1/10/100/1000/10000/100000)` |
| `-` / `+` | 场景缩放 ×1.1 / ÷1.1 |
| `←` / `→` / `↑` / `↓` | 场景偏移 ±50px |

关键点:**Android 正式包的 `CGameAppClient::IsDebug()` 是编译期常量**:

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

要恢复这些键,需要 patch `IsDebug()` 的返回值,或把 `OnKeyDownEvent` 里的
`if not g_App:IsDebug()` 去掉。前者影响所有依赖 `IsDebug` 的逻辑,后者只影响
键盘这一处。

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

Android 侧由 `CAndroidApp::AndroidInputHandler` 处理 `AInputEvent`,
把 `AINPUT_EVENT_TYPE_KEY` 转成引擎的 `WM_KEYDOWN` / `WM_KEYUP`。
因此:

- 实体键盘、模拟器键盘映射、蓝牙键盘都能用;
- 纯触屏设备没有硬件键盘时,只能走屏幕方向键/全屏滑动;
- `VK_*` 常量由引擎注册给 Lua,和 Windows 虚拟键码一致
  (`VK_ESCAPE=27`、`VK_SPACE=32`、`VK_F1=112` 等)。

MuMu 等模拟器可以把 WASD 映射到屏幕点击,但那是模拟器层的触控映射,
和本节的 `WM_KEYDOWN` 是两条路径;要测试原生键盘逻辑,应直接用模拟器的
“键盘输入”而不是“按键映射”。
