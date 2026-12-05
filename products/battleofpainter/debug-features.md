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
>
> 粉刷匠的客户端包里没有 `CCmdMgrGasGac` 这一层(爆彩童话 1.1.0.2 有);
> 粉刷匠的 `CClientCmdMgr` 直接继承 `CCmdMgrBase`。爆彩的完整命令框架见
> [`../baocai/debug-features.md`](../baocai/debug-features.md)。

## 1. 怎么打开控制台

正式包默认不显示输入框:

- `CGameClient:OnStart` 只在 Lua 全局 `SHOW_DEBUG_INPUT` 为真时调用
  `ShowDebugInput()`;
- 1.3.0.1+ 可以在 `client_config.xml` 里加
  `<ShowDebugInput>1</ShowDebugInput>`,引擎会把这个常量注册为 1;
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

### 3.1 `CCmdMgrBase`(所有项目都有,但内容不同)

| 命令 | 参数 | 功能 |
|---|---|---|
| `reload` | `<file>` | `dofile(file)`,热重载 Lua |
| `dumpmemory` | — | `DumpMemoryInfo()`,输出内存统计 |
| `dumptick` | — | `CTick.DumpTick()`,输出定时器统计 |
| `gdb` | — | 进入 Lua 调试器,见 §4 |
| `gcall` | — | `g_App:GCAll()`,强制 Lua GC |
| `ohmygod` | — | `g_App:UnRegister(nil)`,注销应用层回调/监听,危险(**实际使用该命令会导致游戏立即崩溃**) |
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

## 5. `/replay`:录像回放与 `client.record`

`/replay [file]` 是 `CClientCmdMgr` 的本地命令:

```lua
self:Register("replay", function( szFileName )
    local nMusicID = g_App:GetSelectMusicID();
    local pScene = g_App:SwitchGame( 1, eRT_RecordTest, nMusicID );
    if not pScene then return end
    pScene:ReplayFromFile( szFileName or "F:/client.record" );
end);
```

它做三件事:

1. 用当前选中的曲目 `nMusicID` 切到 `eRT_RecordTest` 场景;
2. 调用 `CGameScene::ReplayFromFile(path)`;
3. 回放文件里的逐帧玩家状态,不重新跑网络/服务端逻辑。

`/replay` 不带参数时用 `F:/client.record`;Android 上没有 `F:` 盘,
要传真实路径,例如 `/sdcard/Android/data/<pkg>/files/client.record`。
文件不存在/格式错误时没有友好的错误提示,可能只是空场景或直接崩。

### 5.1 1.2.x / 1.3.x 的 `client.record`

`CGameScene::WriteRecord` / `ReplayFromFile` 的文件格式非常简单,
**没有 magic/version 头**:

```text
u32 count
count × 28 字节 SRecordInfo
```

全部小端。28 字节布局(按 1.3.3 回放读取顺序):

| 偏移 | 类型 | 含义 |
|---:|---|---|
| `+0` | `u16` | 角色 ID(`GetCharacterByID` 用) |
| `+2` | `u16` | 未在回放路径使用 |
| `+4` | `u32` | 未在回放路径使用 |
| `+8` | `u8` | 生成角色时的参数(回放里乘 16 传给 `AddPlayer`) |
| `+9..11` | — | 未使用 |
| `+12` | `f32` | 像素 X |
| `+16` | `f32` | 像素 Y |
| `+20` | `u32` | 传给 `ReplayNextFrame` 的状态 A |
| `+24` | `u32` | 传给 `ReplayNextFrame` 的状态 B |

`CGameSceneClient::OnTick` 每 tick 取一条记录:

- 角色存在 → `CPlayer::ReplayNextFrame(player, x, y, stateA, stateB)`;
- 角色不存在 → 按角色 ID 在 `equip` 表里随机一个外观 `AddPlayer`,
  位置用记录里的 x/y。

`+8` 的低字节只用于“首次创建角色”的分支;`+4` 和 `+9..11` 在当前
1.3.3 的回放路径里没有读取。它们可能是录制端保留的字段,但**不能**
当成稳定 API。

### 5.2 1.1.6.x 的 `client.record`

一测的 `CGameSceneClient::WriteRecord` 是 **24 字节/条**,不是 28:

```text
u32 count
count × 24 字节
```

| 偏移 | 类型 | 含义 |
|---:|---|---|
| `+0` | `u16` | 角色 ID |
| `+2` | `u16` | 对齐/保留 |
| `+4` | `f32` | 像素 X |
| `+8` | `f32` | 像素 Y |
| `+12` | `u32` | 状态 A |
| `+16` | `u32` | 状态 B |
| `+20` | `u8` | bool 参数(`ReplayNextFrame` 第 6 个参数) |
| `+21..23` | — | 对齐 |

所以 1.1.6.x 的录像不能直接被 1.3.x 的 `/replay` 读取,
反之亦然;拿到 `.record` 先看文件大小能否被
`(size - 4) % 24/28` 整除,只能作为粗略判断。一测的详细情况见
[`debug-features-116x.md`](debug-features-116x.md)。

### 5.3 录制端

写文件的是 `CGameScene::WriteRecord(path)`(1.1.6.x 是
`CGameSceneClient::WriteRecord`),默认 `F:/a.record`。它不是 Lua 命令:
shipped `CClientCmdMgr` 里只有 `/replay`,没有 `/record`;录制通常来自
开发版/调试器或外部调用。格式本身只是“逐帧快照”,不含输入事件、
碰撞或随机种子,所以回放是**重放位置/状态**,不是完整确定性模拟。

## 6. `/boolopt` / `/intopt`:渲染器选项

`/boolopt <type> <0/1>` 和 `/intopt <type> <value>` 直接调用:

```lua
g_App:GetRenderer():SetBoolOption(type, value and value ~= 0)
g_App:GetRenderer():SetIntOption(type, value)
```

`CRenderer::SetBoolOption` 把值存进 3 字节位图,`SetIntOption` 存进
`int[?]` 数组并置 `OnOptionChanged` 的脏位;索引越界没有保护,
不要随便传大数。

**`/boolopt` 的 0 参数实际关不掉**:

`CCmdMgrBase:ParseCmd` 传进来的参数都是字符串,所以
`value and value ~= 0` 在 `value == "0"` 时仍然是真(`"0" ~= 0` 为真)。
结果是:

```text
/boolopt 3 0    -> SetBoolOption(3, true)
/boolopt 3 1    -> SetBoolOption(3, true)
/boolopt 3      -> SetBoolOption(3, nil/false)
```

要关闭某个 bool 选项,**不要带第二个参数**,直接写 `/boolopt <type>`。
`/framelimit 0` 有同样的 bug,`/framelimit` 才是关闭。

`SetBoolOption` 本身只写位图,不会立刻调用音频/资源子系统;音频音量是在
`CRenderer::OnOptionChanged` 里读 bool 3/4 后设置的。`/boolopt` 不会触发
`OnOptionChanged`,所以 3/4 在 1.3.3 的调试命令路径下不会改变当前音频;
17(`ForceSilence`)没有任何读取点。游戏自己的设置界面/古域2 的
`GameConfig.ini` 走的是另一套 `CBaseAppClient::EnableMusic/EnableSound/
ForceSilence` 包装,不能拿 `/boolopt` 代替。

### 6.1 Bool 选项(0–23)

注册给 Lua 的常量(缺 7):

| 值 | 常量 | 作用 |
|---:|---|---|
| 0 | `eRBO_EnableFrameRatioLimited` | 帧率限制;`/framelimit` 就是它 |
| 1 | `eRBO_EnableWaterReflect` | 水面反射 |
| 2 | `eRBO_EnableWaterRefract` | 水面折射 |
| 3 | `eRBO_EnableMusic` | 音乐开关 |
| 4 | `eRBO_EnableSound` | 音效开关 |
| 5 | `eRBO_EnableCameraShake` | 镜头震动 |
| 6 | `eRBO_EnableDeferred` | 延迟渲染 |
| 7 | *(未注册)* | `CShareShadowMap::Reset` 会读,推断为阴影过滤/质量位 |
| 8 | `eRBO_EnableGrassShadow` | 草地阴影 |
| 9 | `eRBO_DisableEffect` | 禁用特效 |
| 10 | `eRBO_DisableGrassLawn` | 禁用草地 |
| 11 | `eRBO_DisableLight` | 禁用灯光 |
| 12 | `eRBO_DisableMesh` | 禁用网格 |
| 13 | `eRBO_DisableSkyBox` | 禁用天空盒 |
| 14 | `eRBO_DisableTerrainMesh` | 禁用地形网格 |
| 15 | `eRBO_DisableWater` | 禁用水面 |
| 16 | `eRBO_EnableNormalMap` | 法线贴图 |
| 17 | `eRBO_ForceSilence` | 强制静音 |
| 18 | `eRBO_EnableScreenBlur` | 屏幕模糊 |
| 19 | `eRBO_EnableDisturbScreen` | 屏幕扰动 |
| 20 | `eRBO_EnableBufferAniFrames` | 动画帧缓冲 |
| 21 | `eRBO_EnableResourceAsynLoad` | 资源异步加载 |
| 22 | `eRBO_ShowLightMesh` | 显示灯光网格 |
| 23 | `eRBO_ForceOnDefaultFont` | 强制默认字体;`OnStarted` 固定置 1 |

常用:

```text
/boolopt 0        # 关帧率限制(注意不是 /boolopt 0 0)
/boolopt 1 1      # 开水面反射
/boolopt 9 1      # 关特效(排查性能)
/boolopt 16       # 关法线贴图(不带参数 = false)
```

这些 bool/int 名字来自引擎的 `ERendererBoolOption` / `ERendererIntOption`,
和古域2 端游的 `usr/GameConfig.ini` 是同一套图形设置词汇
(`FrameRatioLimied`、`WaterReflect`、`WaterRefract`、`ShadowMapLevel`、
`MipmapLodBias`、`ModelLimited`、`EnableBlur`、`ForceFixPipe`、`VSync` 等)。
古域2 有专门的 `CBaseAppClient` 方法读写这些值;手游只暴露了底层的
`SetBoolOption`/`SetIntOption`,并不是每个枚举项都在 1.3.3 里有读取点。

### 6.2 Int 选项

`ERendererIntOption` 没有暴露成 Lua 常量,`/intopt` 传的是原始索引。
目前能追到的读取点:

| 值 | 读取点 | 作用 |
|---:|---|---|
| 0 | `CShareShadowMap::Reset` | 阴影等级;0 关闭,1/2/3 逐级提高 |
| 1 | `CShareShadowMap::Reset` | 阴影等级的特例:值为 1 时改用选项 4 的尺寸 |
| 2 | `CRenderer::Render` | 帧间隔/帧率除数,与 bool 0 配合 |
| 3 | `CShareShadowMap::Reset` | 阴影贴图尺寸(高等级) |
| 4 | `CShareShadowMap::Reset` | 阴影贴图尺寸(等级 1 的特例) |
| 5 | `CGrassLawn::Create` | 草地密度/分级 |
| 6 | `CEffect::OnUpdate` | 特效分级上限 |

示例:

```text
/intopt 0 0       # 关阴影
/intopt 0 3       # 最高阴影等级
/intopt 2 2       # 帧间隔除数 2
/intopt 5 1       # 降低草地密度
/intopt 6 1       # 降低特效等级
```

`/intopt 7` 及以上没有找到 `GetIntOption` 读取点,可能只是存储但未使用;
不要依赖。`/boolopt` 的 7 也不是 Lua 常量,但阴影代码会读,属于“半隐藏”
选项。

和古域2 `usr/GameConfig.ini` 的对应关系(同一套图形设置词汇,但不是
每个都有手游读取点):

| 古域2 `[Graphic]` | 手游对应 | 说明 |
|---|---|---|
| `FrameRatioLimied` | bool 0 | 帧率限制 |
| `WaterReflect` | bool 1 | 水面反射 |
| `WaterRefract` | bool 2 | 水面折射 |
| `EnableBlur` | bool 18 | 屏幕模糊 |
| `ShadowMapLevel` | int 0 | 阴影等级 |
| `MipmapLodBias` | `SetGlobalMipmapLodBias` | 不是 `intopt` |
| `AntiAliasLevel` | 未找到 | 古域2 的 `SetAntiAliasLevel` 包装 |
| `ModelLimited` | 未找到 | 古域2 的模型数量限制 |
| `ForceFixPipe` | 未找到 | 古域2 的固定管线开关 |
| `VSync` | 窗口/渲染器 | 不是 bool/int option |
| `Music` / `Sound` / `Silence` | `CBaseAppClient::EnableMusic/EnableSound/ForceSilence` | 直接走音频对象,不是 bool 3/4/17 |

`/boolopt 3`、`/boolopt 4`、`/boolopt 17` 在 1.3.3 里没有接到音频对象:
3/4 只在 `CRenderer::OnOptionChanged` 里被读,17 没有读取点。真要测试
音频,用游戏内设置或直接调 `g_App` 的音频接口。

## 7. 调试快捷键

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
不读它。

即使把 `IsDebug()` patch 成 1 或删掉 Lua 判断,Android 上也只有 `Space`
和 F1–F6 有对应分支;F1–F6 只是累加 `CGameSceneClient+528` 的
target-play 计数,`+/-`/方向键在 `CAndroidApp::AndroidInputHandler` 就被
丢弃。详见 [`keyboard-control.md`](keyboard-control.md) §2/§4。

## 8. 使用建议

- 本地命令没有权限检查,但多数会直接改客户端状态;`/ohmygod`、`/suicide`、
  `/gdb` 的 `quit` 都可能让进程退出或卡死。
- `/recharge`、`/sdkresult`、`/playabs` 只是模拟 SDK 回调,不会真的产生订单;
  测试支付时不要把它们当成服务端到账。
- `/s` / `/w` 的文本会进服务端日志,别在里面放密码/token。
- 正式包没有 `SHOW_DEBUG_INPUT`;8 次 wifi 点击是唯一的“隐藏入口”,
  但需要主界面 `wifi` 控件存在。
