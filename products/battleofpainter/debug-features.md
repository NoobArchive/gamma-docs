# GM 命令与调试功能

粉刷匠的“GM 命令”分三层:

1. **Lua 本地命令**:`CCmdMgrBase` + `CClientCmdMgr`,不经过服务器,直接调
   Lua/C++ 接口;
2. **服务端 GM 脚本**:`/s ` / `/w ` 把剩余文本发给 field/world,由服务端
   解释,客户端只负责透传;
3. **Lua 调试器**:`/gdb`,是引擎自带的 `CDebugLua` REPL,不是游戏 GM。

> 实现:`misc/ShellCommonLua/debug/CCmdMgrBase.lua`、
> `misc/ShellClientLua/debug/CClientCmdMgr.lua`、`CCmdInput.lua`;
> native:`Gamma::CScriptLua::DebugBreak`、`Gamma::CDebugLua`。

## 1. 怎么打开控制台

正式包默认不显示输入框:

- `CGameClient:OnStart` 只在 Lua 全局 `SHOW_DEBUG_INPUT` 为真时调用
  `ShowDebugInput()`;
- 主界面在 **3 秒内连续点击 8 次 `wifi` 图标** 也会打开
  (`CGameStartLua:OnClickDebug`);
- 输入框资源是 `gui/cfg/debug_input.gui`,回车执行,↑/↓ 翻历史。

输入以 `/` 开头才会被当成命令;不以 `/` 开头时 `CheckSpecialCmd` 直接返回,
可以当普通聊天输入。

## 2. 命令分发

`CClientCmdMgr:CheckSpecialCmd(szInputText)`:

```lua
if string.sub(szInputText, 1, 1) ~= "/" then return true end
if string.find(szInputText, "/s ") then
    CSendScriptedCmd -> field
elseif string.find(szInputText, "/w ") then
    CSendWorldGMCmd -> world
end
-- 其它命令:去掉开头的 "/",交给 CCmdMgrBase:ParseCmd
```

- `/s <text>`:发给当前 field/GAS,消息类型 `CSendScriptedCmd`;
- `/w <text>`:发给 world,消息类型 `CSendWorldGMCmd`;
- `/sp `、`/wp ` 虽然在 `s_CmdType` 表里,但 `CheckSpecialCmd` 没有对应分支,
  目前不会发送;
- 本地命令**不检查权限**;服务端 GM 是否执行由服务端权限决定。

`CCmdMgrBase:ParseCmd` 用空格切分,命令名转小写(注释里给 `setdb` 留了例外),
未知命令打印:

```text
Invalid GM <原输入>
```

## 3. 本地 GM 命令

### 3.1 `CCmdMgrBase`(所有项目通用)

| 命令 | 参数 | 功能 |
|---|---|---|
| `reload` | `<file>` | `dofile(file)`,热重载 Lua |
| `dumpmemory` | — | `DumpMemoryInfo()`,输出内存统计 |
| `dumptick` | — | `CTick.DumpTick()`,输出定时器统计 |
| `gdb` | — | 进入 Lua 调试器,见 §4 |
| `gcall` | — | `g_App:GCAll()`,强制 Lua GC |
| `ohmygod` | — | `g_App:UnRegister(nil)`,注销应用层回调/监听,危险 |
| `stopai` | `[0/1]` | `Scene:StopAI(bool)`,暂停/恢复 AI |
| `setremaintime` | `<num>` | `Scene:SetTimeRemain(num)`,改剩余时间 |
| `getpos` | — | 打印玩家像素坐标与 16px 网格坐标 |
| `finditem` | `<x> <y> <type>` | `Scene:FindItemType(Pos, type)`,查该格物品 |
| `suicide` | — | `Player:Suicide()`,自杀 |

### 3.2 `CClientCmdMgr`(粉刷匠专用)

| 命令 | 参数 | 功能 |
|---|---|---|
| `chat` | — | 显示/隐藏调试输入框 |
| `dumpwnd` | `[wndName]` | `Wnd:Dump(0)` + 遍历字段;不传名字则 dump 主界面 |
| `setgasdelay` | `<min> <max>` | 给 field 连接设置模拟网络延迟 |
| `setworlddelay` | `<min> <max>` | 给 world 连接设置模拟延迟 |
| `debug` | `<level>` | `g_App:SetDebugFlag(level, true)`;注意 `IsDebug()` 在 release 返回 0 |
| `framelimit` | `<0/1>` | `Renderer:SetBoolOption(0, ...)`,开关帧率限制 |
| `boolopt` | `<type> <0/1>` | 设置渲染器 bool 选项 |
| `intopt` | `<type> <value>` | 设置渲染器 int 选项 |
| `gui_debug` | — | 切换 `GUIMgr:SetDebugMode` |
| `profile` | `<delay>` | `g_App:EnableProfile(delay)`;注册了两次,后一个覆盖前一个 |
| `resolv` | `<value>` | `g_App:SetMaxResolution(value)` |
| `help` | — | 关帧率限制 + `SetDebugFlag(1, true)`;不会真正打开调试键 |
| `timescale` | `<scale>` | `Renderer:SetRenderTimeScale(scale)`,改游戏时间倍率 |
| `dumpres` | — | `ResourceMgr:DumpResource()`,输出资源统计 |
| `show` | `<wndName>` | 在根窗口找子窗口;后一个注册版本是 **切换显示**,前一个 `ShowAndSetFocus` 被覆盖 |
| `reloadshader` | — | `Renderer:ReloadShader()` |
| `add_item` | `<level>` | 在玩家脚下 `Scene:DropOut(pos, level)` 生成掉落物 |
| `playvideo` | `<h264> <audio> [interval]` | 创建/复用 `CVideoWnd` 播放裸 H.264 + 音频 |
| `guide` | — | `CGuideMgr:Inst():Start()`,启动新手引导 |
| `addnotice` | `<msg> [grade]` | 往公告栏加一条内容 |
| `balance` | `<roomOverType>` | 客户端强制结算(`Wanfa:Balance`),仅客户端玩法有效 |
| `getallmusic` | — | `m_WndMusic:GetAllMusicByGM()`,拉取/列出全部曲目 |
| `replay` | `[file]` | 切到 `eRT_RecordTest`,从文件回放,默认 `F:/client.record` |
| `ForceCloseField` | — | 强制断开 field 连接 |
| `hide` | — | 隐藏调试输入框 |
| `InitSkill` | `<id>` | `GameMain:InitSkillButton(id)` |
| `setmusicvolume` | `<music> <sound>` | `Audio:SetMusicVolume/SetSoundVolume` |
| `setdirectorai` | `<id>` | `Director:SetAI(id)` |
| `recharge` | `<productID>` | 触发一次充值流程(测试用) |
| `shop` | — | 打开钻石商店 |
| `vip` | — | 打开 VIP 窗口 |
| `sdkresult` | `<type> <info>` | `g_App:OnResult(type, info)`,模拟 SDK 回调 |
| `joinroom` | `<teamType> <roomNum> <raceID>` | 加入战队/赛事房间;非赛事类型走 `CJoinTeam` |
| `show_time` | — | 切换当前时间窗口 |
| `test_prize_show` | `<type> <index> <count> ...` | 每 3 个参数组成一件奖品,调 `NotifyPrizeTip` |
| `showplayerinfo` | `<accountID>` | `g_App:ShowPlayerInfo(accountID)` |
| `playabs` | — | `SendSDKCmd(eLoginAndPayCmd_ABS, "")` |
| `listfile` | `<type>` | `g_App:TestSystemFileList(type)` |

### 3.3 服务端 GM

`/s ` / `/w ` 后面的文本不会在客户端解析,原样塞进:

```lua
CSendScriptedCmd.m_scritp = szInputText;   -- field
CSendWorldGMCmd.m_scritp = szInputText;    -- world
```

具体能执行什么取决于服务端 GM 脚本/权限;客户端没有命令表。常见用途是
发物品、改等级、踢人、切场景等,不在本文猜测具体语法。

## 4. `/gdb`:Lua 调试器

`/gdb` 走 `CCmdMgrBase` 的 `gdb`:

```lua
self:Register("gdb", function() gdb(); end)
```

`gdb` 是 `CScriptLua` 注册给 Lua 的全局函数,指向
`Gamma::CScriptLua::DebugBreak`:

1. 如果当前 `CScriptLua` 没有 `CDebugLua`,创建一个;
2. 给 Lua 状态装 hook(`SetStepOut`);
3. 下一次 Lua 行事件进入 `CDebugLua::Debug`,打印 `(gdb) ` 并读一行命令。

### 4.1 调试器命令

| 命令 | 别名 | 功能 |
|---|---|---|
| `continue` | `c` | 继续运行,直到下一个断点 |
| `next` | `n` | 单步,不进入函数 |
| `step` | `s` | 单步,进入函数 |
| `out` | `o` | 运行到当前函数返回 |
| `list` | `l` | 列出当前源文件附近的行 |
| `backtrace` | `bt` | 打印调用栈 |
| `frame` | `f n` | 切到第 n 层栈帧 |
| `print` | `p v` | 打印表达式/局部变量 |
| `load` | `lo file` | 加载并执行 Lua 文件 |
| `break` | `b file:line` | 设断点;`b line` 用当前文件;`b` 用当前行 |
| `del` | `del n` | 删除第 n 个断点 |
| `info` | — | 列出断点 |
| `enable` | — | 启用所有断点 |
| `disable` | — | 禁用所有断点 |
| `ldb` | — | 执行 `debug.debug()`,进入标准 Lua 调试 REPL |
| `help` | — | 打印帮助 |
| `quit` / `exit` / `q` | — | 直接 `exit(0)`,会杀掉进程 |

### 4.2 为什么 Android 上会卡住/刷日志

`CDebugLua::Debug` 的输出走引擎 console:

- Android:`CConsole::Write2Console` 调 `_android_log_write(prio=4,
  tag="NDK_LOG")`,同时可写一个 TCP console fd;
- 输入走 `CScriptBase::Input` → `CConsole::Read`:
  - Win32 下是 `fgets(stdin)`,有真正的控制台;
  - Android 没有可交互 stdin,console 可能只有 logcat/TCP,`ReadWord`
    取不到有效行,调试器会反复打印 `(gdb) ` / `Invalid command!`,
    表现为“卡住 + 暴刷 GDB 未知命令日志”。

所以 `/gdb` **只建议在 Win32 目标 + 控制台** 下使用。Android 上如果误触,
不要连续输入;直接重启进程,或避免在正式包暴露调试输入。`/gdb` 不是
GM 作弊命令,也不会给你物品/等级。

## 5. 调试快捷键

`CGameMainLua:OnKeyDownEvent` 里 WASD 之后的调试段:

```lua
if not g_App:IsDebug() then return end
```

| 键 | 功能 |
|---|---|
| `Space` | `Director:Stop()` |
| `F1`–`F6` | `Scene:AddTargetPlay(1/10/100/1000/10000/100000)` |
| `-` / `+` | 场景缩放 ×1.1 / ÷1.1 |
| `←/→/↑/↓` | 场景偏移 ±50px |

但 1.3.3 的 `CGameAppClient::IsDebug()` 是 `return 0`,所以这一段在正式包
永远不会执行;`/debug 1` 和 `/help` 只改 `SetDebugFlag` 的位,`IsDebug()`
不读它。详见 [`keyboard-control.md`](keyboard-control.md)。

## 6. 使用建议

- 本地命令没有权限检查,但多数会直接改客户端状态;`/ohmygod`、`/suicide`、
  `/gdb` 的 `quit` 都可能让进程退出或卡死。
- `/recharge`、`/sdkresult`、`/playabs` 只是模拟 SDK 回调,不会真的产生订单;
  测试支付时不要把它们当成服务端到账。
- `/s` / `/w` 的文本会进服务端日志,别在里面放密码/token。
- 正式包没有 `SHOW_DEBUG_INPUT`;8 次 wifi 点击是唯一的“隐藏入口”,
  但需要主界面 `wifi` 控件存在。
