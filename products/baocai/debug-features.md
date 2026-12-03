# GM 命令与调试功能

《爆彩童话》v1.1.0.2(九游)的 GM/调试代码与粉刷匠同源,但客户端包里
多出一层 `CCmdMgrGasGac`。这一层是 Gas(服务端)与 Gac(客户端)共用的
命令实现;目前手头的样本里只有爆彩童话带这个文件,粉刷匠 1.3.3 的客户端
包里没有它。

本文按“输入 → 分发 → 三层命令表 → 批处理/快捷面板”整理,最后给出与
粉刷匠的差异。粉刷匠侧的命令细节见
[`../battleofpainter/debug-features.md`](../battleofpainter/debug-features.md)。

> 样本:`别的游戏/爆彩童话-1.1.0.2-九游/out/original/misc`。
> 包结构/格式见
> [`../../modules/android/baocaitonghua-v1-1-0-2.md`](../../modules/android/baocaitonghua-v1-1-0-2.md)。

## 1. 代码分层

| 层 | 文件 | 注册命令数 | 作用 |
|---|---|---:|---|
| 公共基类 | `misc/ShellCommonLua/debug/CCmdMgrBase.lua` | 5 | 本作所有命令管理器的基类 |
| Gas/Gac 共享层 | `misc/ShellCommonLua/debug/CCmdMgrGasGac.lua` | 45 | 场景、角色、AI、战斗数值、dump |
| 客户端层 | `misc/ShellClientLua/debug/CClientCmdMgr.lua` | 52 | UI、引导、渲染、音乐、超链接、录像 |

继承关系在 `GameClientInc.lua` / `ShellCommonInc.lua`:

```lua
-- ShellCommonLua
CCmdMgrGasGac = class( CCmdMgrBase );

-- ShellClientLua
CClientCmdMgr = class( CCmdMgrGasGac );
```

所以客户端一共注册了 `5 + 45 + 52 = 102` 条命令。命令行输入框本身是
`CCmdInput`,资源为 `gui/cfg/liaotian_debug.gui`。

`CCmdMgrBase:Ctor` 还会加载游戏自己的 `debugconfig.lua`:

```lua
LoadLuaConfig( g_App:GetGameSettingPath() .. "debugconfig.lua",
               self, nil, g_App:IsServer() );
```

解包目录里没有这个文件,实际由运行目录/更新补;它通常定义
`g_DebugConfig`。`CGameMainState:Init` 用
`g_DebugConfig.m_bShowDebugInput` 决定是否自动打开调试输入框。

## 2. 输入入口

### 2.1 调试输入框

`CClientCmdMgr:Ctor`:

```lua
self.m_wndInput = CCmdInput:new();
self.m_wndInput:CreateFromRes(
    "gui/cfg/liaotian_debug.gui",
    g_App:GetGUIMgr():GetRootWnd(), 1 );
```

`CCmdInput:OnCreated` 绑定:

- `W_text`:输入框,`GM_WM_EDIT_RETURN` 回车执行;
- `B_ok`:执行;
- `B_left` / `B_right`:上一条/下一条历史;
- ↑/↓:同样是历史。

回车后调用的是:

```lua
CChatManager:Instance():CheckSpecialCmd( sInputText );
```

也就是说调试框和游戏内聊天走同一个分发器,不是 `CClientCmdMgr` 自己的
`CheckSpecialCmd`(粉刷匠才是后者)。

### 2.2 隐藏入口

正式包没有常驻入口,能打开调试框的方式:

| 入口 | 位置 | 说明 |
|---|---|---|
| `Ctrl + 点击聊天按钮` | `CMainUIOfNormalWorld:OnTalkClick` | `BitAnd(Event.m_wParam, MK_CONTROL) ~= 0` 时 `ShowDebugInput()` |
| `/chat` | `CClientCmdMgr` | 切换显示 |
| `g_DebugConfig.m_bShowDebugInput` | `CGameMainState:Init` | 进入主界面时自动打开 |
| `gm` 窗口 | `CGameMainState:RegisterWndType("gm", "CGMCmdWnd", ...)` | `/show gm` 可创建并显示,见 §7 |

`CLockWnd:HoldWnd` 里也有 `not g_DebugConfig or g_DebugConfig.m_bShowDebugInput`
的判断,但那是引导锁屏窗口的显示条件,不是调试输入入口;从命名看,
`m_bShowDebugInput` 实际被当成“调试模式”开关复用。

### 2.3 聊天输入

普通聊天输入同样会先过命令分发:

```lua
-- CChatPanel -> CChatManager:HandleInputText
if self:CheckSpecialCmd( InputText ) then
    ... 当作普通聊天发送 ...
end
```

所以以 `/` 开头的聊天内容不会发出去,而是被当成命令。

## 3. 命令分发

`CChatManager:CheckSpecialCmd` 的顺序:

```lua
if 首字符 ~= "/" then return true end

if 文本包含 "/b " then
    取 "/b " 后的名字,查 g_data_batchcmd[name]
    对表中每条命令递归 CheckSpecialCmd
    return
end

if 文本包含 "/s "  then SendGmCmd(text, 1) end
if 文本包含 "/sp " then SendGmCmd(text, 2) end
if 文本包含 "/g "  then SendGmCmd(text, 3) end

if 文本仍包含 "/" then
    去掉第一个 "/",g_App.m_CmdMgr:ParseCmd( text )
end
```

`CChatManager.SpecialCmdType` 只登记了 `/s `、`/sp `、`/g ` 三种。
`CGameConnToGasLua:SendGmCmd` 把它们打包成 `CSendScriptedCmd`:

```lua
local NetMsg = CSendScriptedCmd:new();
NetMsg.m_scritp = OutputText;
NetMsg.m_nCmdType = cmdType;   -- 1 / 2 / 3
self:SendShellMsg( NetMsg );
```

`CSendScriptedCmd` 的包体是 `int8 cmdType + UTF 文本`。Gas 侧收到后
怎么解释 `cmdType`,客户端包里没有对应实现。可以确认的是 Global → Gas
的 `CScriptedCmd` 直接走 `ParseCmd`;Gac → Gas 的 `CSendScriptedCmd`
处理函数不在客户端包里,按同一套框架应当也落到 Gas 的 `m_CmdMgr`:

```lua
-- PrtShellGlobalGasImp.lua
function CScriptedCmd:OnNetReply( Global_GasCon, Buffer )
    g_App.m_CmdMgr:ParseCmd( self.m_strCode );
end
```

`ParseCmd` 的细节:

- 用空格切分,第一个 token 是命令名,其余是参数;
- 命令名转小写,但代码里写的是 `if funName ~= "setdb"`, `funName` 是
  未定义全局,所以 `setdb` 例外**从未生效**,所有命令名都会被转小写;
- 未知命令打印 `Invalid GM <原输入>`;
- `funCmd` 是字符串时按方法名调用,是函数时直接 `funCmd(unpack(params))`。

## 4. `CCmdMgrBase`:公共命令

| 命令 | 参数 | 实现 |
|---|---|---|
| `reload` | `<file>` | `dofile(file)`,热重载 Lua 源文件 |
| `gdb` | — | `gdb()`,进入引擎 `CDebugLua`,见 §8 |
| `gcall` | — | `g_App:GCAll()`,强制 Lua GC |
| `dumproom` | `[type]` | `g_App.GetRoomControl` 存在时 `GetRoomControl():Dump(type)` |
| `dumpteam` | — | `g_App:DumpTeam()` |

和粉刷匠的 `CCmdMgrBase` 相比,爆彩这一层很薄:没有
`dumpmemory`、`dumptick`、`ohmygod`、`stopai`、`setremaintime`、
`getpos`、`finditem`、`suicide`。`dumptick` 被挪到了 `CCmdMgrGasGac`。

## 5. `CCmdMgrGasGac`:Gas/Gac 共享命令

`CCmdMgrGasGac:Ctor` 只做两件事:

```lua
CCmdMgrBase.Ctor( self );
self.m_Connecter = nil;
```

客户端连上 Gas 后才在 `CGameClient:ConnectGameServer` 里赋值:

```lua
self.m_GasConnect = ClassCast( CGameConnToGasLua, self:GetGasConn() );
g_App.m_CmdMgr.m_Connecter = self.m_GasConnect;
```

断线时 `OnConnectDisposed` 会把 `m_Connecter` 置回 nil。**登录前**执行
依赖 `m_Connecter` 的命令会报错。

这一层的命令大多通过:

```lua
self.m_Connecter:GetCharContext()
self.m_Connecter:GetFocus()
```

操作当前角色上下文和场景。因为 `CCharContextClient` 继承自共享的
`CCharContext`,`CGameSceneGac` 继承自 `CGameSceneLua`,所以不少命令在
客户端也能跑,只是效果通常是**本地表现**(本地加 NPC/英雄、切本地场景、
本地结算),不会自动同步到服务器。明确依赖 Gas 端的命令会在下文标出。

### 5.1 场景与副本

| 命令 | 参数 | 实现/说明 |
|---|---|---|
| `dballscene` | — | 遍历 `g_App.m_LogicSceneMgr.m_vecScene`,分 no-ready/ready 打印并 `Dump` ready 场景 |
| `dbscene` | — | `GetFocusScene():Dump()` |
| `dbchar` | — | `GetCharContext():Dump()` |
| `dbwanfa` | — | `GetFocusScene():GetWanFa():Dump()`;没有玩法时打印 `DumpWanfa error` |
| `openscene` | `<metaID> [sceneID] [camp] [heroID] [showType] [showContext]` | `CharContext:OpenScene(g_App:IsServer(), ...)`;默认 `showType=eShowType_Tuitu_PuTong`、`showContext=table.minn(g_data_Tuitu_Config)`、`camp=eCT_1` |
| `closescene` | — | 世界场景直接返回;否则 `CurScene:CloseScene()`(仅 server 或 client scene) |
| `exitscene` | — | `GetFocusScene():LeaveRaid(CharContext, "gm")` |
| `balance` | `[camp]` | 非世界场景时 `Scene:ChangeCurState(CGameSceneLua.STATE_BALANCE, camp)` |
| `setraidtime` | `<seconds>` | `Scene:SetRaidTime(seconds)` |
| `gotop` | `<gridX> <gridY>` | `Focus:SetPixelPos(CVector2f(gridX*eGridSpan, gridY*eGridSpan))`;返回一行提示 |
| `reloadconfig` | — | 见 §5.5 |

`dballscene` 的判定比较奇怪:

```lua
for k, Scene in pairs(tblAllScene) do
    if k == Scene then
        table.insert(tblNoReady, Scene);
    else
        table.insert(tblReady, Scene);
    end
end
```

这是用“表的 key 是否等于 value”来区分未就绪/已就绪,依赖场景管理器
内部的存储方式;不保证适用于其他版本。

### 5.2 NPC / 英雄

| 命令 | 参数 | 实现/说明 |
|---|---|---|
| `addnpc` | `<id> [camp] [x] [y] [life] [level] [group] [dir]` | 缺省 x/y 用焦点位置;实际调用 `Scene:AddNpc(id, group, level, camp, x, y, dir, life)` |
| `clearnpc` | `[camp] [fixDataID]` | `Scene:ClearNpc(camp, fixDataID)` |
| `addhero` | `<heroID> [camp]` | 在焦点 `+128,+128` 处 `CreateHero` |
| `clearhero` | — | `ClassCast(CGameSceneGas, Scene):DestroyHeros(self:GetConnectID(), Player)` |

注意:

- `addnpc` 的命令参数顺序是 `life` 在 `level` 前,而 `Scene:AddNpc` 的
  第 3 个参数才是 `level`,容易传反;
- `clearhero` 是明确的服务端路径:`CGameSceneGas` 是 Gas 侧场景类型,
  客户端 Lua 里没有对应实现;`self:GetConnectID()` 也不是命令管理器的方法
  (它在 `CCharContext` 上),客户端执行会报错。`Player` 同样是 Gas 侧对象;
- `AddHeroData` 方法存在(`self.m_Connecter:AddHeroData`),但**没有注册**;
  批处理里的 `/s addherodata` 是 Gas 侧命令,不在这份客户端命令表里。

### 5.3 战斗 / AI / 日志

| 命令 | 参数 | 实现/说明 |
|---|---|---|
| `combat` | — | 注册到 `Combat`,但实现调用 `Director:UnCombat()` |
| `uncombat` | — | 方法存在、**未注册**;实现调用 `Director:Combat()` |
| `setcamp` | `<campType>` | `Focus:SetCampType(campType)` |
| `kill` | — | `GetFocus():ForceDie()`,自杀 |
| `playfx` | `<fxID> <time>` | `Focus:PlayCharacterFx(fxID, time)` |
| `stopfx` | `<fxID>` | `Focus:StopFx(fxID)` |
| `mount` | `[mountID]` | `Focus:Mount(id)`;空/0 走 `UnMount()` |
| `focusdummy` | `[0/1]` | 1 时 `SetFocusOnDummy(true)`;否则把焦点还给主玩家 |
| `logai` | `[charID]` | 切换 `m_bLogAI`;缺省用焦点 |
| `ai` | `<objID>` | `GammaA2I64` 后 `SwitchAI()` |
| `loghate` | `[charID]` | 切换 `m_bTraceHate` 并 `TraceHate(bool)` |
| `showhate` | `[charID]` | `Target:DumpHate()` |
| `lognpccreate` | — | 切换 `CNpcCreateMgr.s_showTrace` |

`combat`/`uncombat` 是代码层面的对调 bug:命令名和实现相反,且
`uncombat` 没有注册,所以只能通过 `/combat` 得到“脱离战斗”。

### 5.4 战斗数值

| 命令 | 参数 | 实现 |
|---|---|---|
| `setcalc` | `<type> <value>` | `FightCalculator:SetComplexCalc(type, value)` |
| `setcur` | `<type> <value>` | `FightCalculator:SetSimple32Value(type, value)` |
| `modifycalcabs` | `<type> <value>` | `FightCalculator:ModifyComplexCalcAbs(type, value)` |
| `modifycalcpercent` | `<type> <value>` | `FightCalculator:ModifyComplexCalcPercent(type, value)` |
| `modifyabs` | `<type> <value>` | `FightCalculator:ModifyComplexAbs(type, value)` |
| `modifypercent` | `<type> <value>` | `FightCalculator:ModifyComplexPercent(type, value)` |
| `setfirstevent` | `<id> <value>` | `CharContext:SetFirstEvent(id, value)` |
| `getfirstevent` | `<id>` | `CharContext:GetFirstEvent(id)`,并打印角色 ID/结果 |
| `clearcd` | — | `FightCalculator:ClearAllCoolDown()` |
| `clearink` | — | `GetFocusScene():ClearInk()` |
| `fillink` | `[camp]` | `GetFocusScene():FillInk(camp)` |

`setfirstevent` 在客户端是半本地半同步的:
`CCharContextClient:SetFirstEvent` 先改本地 `PlayerDBData`,当
`id >= eFirstEvent_ClientStart` 时再发 `CUpdateClientFirstEvent` 给 Gas。
`getfirstevent` 只读本地数据。

`setcalc` / `setcur` 等直接改 `FightCalculator`,没有下发协议;客户端改的
只是本地数值,服务端战斗判定不会跟着变。

### 5.5 调试输出与重载

| 命令 | 参数 | 实现/说明 |
|---|---|---|
| `showapp` | — | 遍历 `g_App` 的所有字段并打印,再打印 `GasID`、`TickTime` |
| `dumptick` | — | 直接注册 `CTick.DumpTick`,不带 `self` |
| `dumptask` | — | `CharContext:DumpTask()` |
| `dumpachieve` | — | `CharContext:DumpAchieve()` |
| `dumpemtask` | — | `CharContext:DumpEMTask()` |
| `dumpguild` | — | 打印自己的 guildid,再 `g_App:GetGuildMgr():Dump()` |
| `reloadskill` | — | `CSkillPool.Instance():LoadAllSkill()` |

`reloadconfig` 的流程:

1. 加载 `reload_list.lua`;
2. `reload_list.lua` 里是 `g_file_list = { "character/hero/Hero.lua", ... }`;
3. 对 `g_file_list` 里每个文件调用
   `GetGammaFileMgr():Load(设计目录 .. 文件, false, true, listener)`;
4. 回调里 `assert(loadstring(pBuffer:ReadUTFBytes(nSize)))()`。

也就是“先读清单,再逐个重新执行 Lua 源文件”。任何语法错误都会触发
`assert`,直接把进程带走。`reload_list.lua` 里包含 `GMBatCmds.lua`,所以
改完批处理表后执行 `/reloadconfig` 可以同时刷新它(客户端那条)。

## 6. `CClientCmdMgr`:客户端命令

这一层注册的是客户端实现,分发时不经过 Gas;命令内部仍可能主动发网络
消息(如 `/image`、`/useacitvitykey`)。按用途分组如下。

### 6.1 界面 / 调试

| 命令 | 参数 | 实现/说明 |
|---|---|---|
| `chat` | — | 显示/隐藏调试输入框 |
| `dumpwnd` | `[wndName]` | `Wnd:Dump(0)` 并遍历打印字段;无名字时 dump 主界面 |
| `show` | `<wndName>` | `g_App:GetWnd(name):ShowAndSetFocus()` |
| `wnd` | `<wndName>` | `GetWnd(name):Toggle()` |
| `develop` | `[name]` | 只把窗口缓存到 `self.m_wnd`,没有 `ShowWnd` |
| `prop` | — | 打开 `beibao` 背包 |
| `showprise` | `<prizeID>` | `CAwardClient:ShowPrises(prizeID)` |
| `showheroprop` | — | 切换 `CShowHeroProp` |
| `menupop` | `[n]` | 在 `(250,250)` 弹出 `caidan` 菜单 |
| `checkin` | — | 打开 `yueqiandao` 月签到 |
| `gui_debug` | — | 切换 `GUIMgr:SetDebugMode` |
| `debug` | `<level>` | `SetDebugFlag(level, true)`,并 dump 当前场景 + NPC 创建管理器信息 |
| `help` | — | 关帧率限制 + `SetDebugFlag(1, true)` |
| `dumpres` | — | `ResourceMgr:DumpResource()` |

### 6.2 引导

| 命令 | 参数 | 实现 |
|---|---|---|
| `guide` | `[0/1]` | `CGuideControl:GMSwitchGuide(bOpen)`,只有 `1` 为真 |
| `guidenext` | — | `NextStep()` |
| `guidetest` | `<group> <step>` | `Test(group, step)` |
| `guidereset` | `<normal> <compulsory>` | `ResetGuide(normal, compulsory)` |
| `guidedump` | — | `CGuideControl:Dump()` |

### 6.3 场景 / 角色 / 网络

| 命令 | 参数 | 实现/说明 |
|---|---|---|
| `login` | — | `g_App:SwitchToLogin()` |
| `guaji` | — | 切换主角色 `m_bGuaji`,并 `SetGuaji(not ...)` |
| `scale` | `[scale]` | `g_App:BeginTimeScale(scale or 0)` |
| `setnetdelay` | `<min> <max>` | 给 Gas 连接设置模拟延迟 |
| `image` | `<id> [camp]` | `Scene:GetData(id, callback)` → `CDataImageClient:GetData` 发 `CQueryDataImage`,回调里 `SetContext` + `CreateImageHero` |
| `herored` | — | 给所有英雄标红点(`GetHaveRedTip(id, true)`) |
| `heroshow` | `<id> <star> <isExist> <ms> ...` | `ShowHeroByID`;后面参数当前实现未用 |
| `offline` | `<charID> <name>` | 用 `jingji` 窗口的 `OnRevenge` 打开复仇 |
| `waiteffecthelp` | — | `CWaitingEffectWnd:Inst():WaitEffectHelp()` |
| `waiteffect` | `<delay> <timeout>` | `CWaitingEffectWnd:Inst():Start(nil, delay, timeout)` |
| `singlefire` | `[0/1]` | 设置主 UI 的 `m_bForceSingleFire` |

### 6.4 场景演出 / 录像

| 命令 | 参数 | 实现/说明 |
|---|---|---|
| `scenario` | `<id>` | `CScenarioMgr:StartScenario(id)` |
| `reload_scenario` | — | `CScenarioMgr:Reload()` |
| `setscenariostate` | — | 函数没有形参,却读全局 `id`/`state`;按现状不可用 |
| `resetscenariostate` | — | `ReSetSllScenarioState()` |
| `record` | — | 切换 `CCameraController` 的相机录制 |
| `link` | `<linkID>` | `CHyperLinkManagerClient:TriggerHyperLink(linkID)` |
| `addhyperlink` | — | 把自己作为玩家超链接加进聊天输入框 |

### 6.5 渲染 / 音乐 / 其它

| 命令 | 参数 | 实现/说明 |
|---|---|---|
| `reloadshader` | — | `Renderer:ReloadShader()` |
| `framelimit` | `[0/1]` | `SetBoolOption(0, ...)` |
| `boolopt` | `<type> [0/1]` | `SetBoolOption(type, value ~= 0)` |
| `intopt` | `<type> <value>` | `SetIntOption(type, value)` |
| `profile` | `<delay>` | `g_App:EnableProfile(delay)` |
| `resolv` | `<value>` | `g_App:SetMaxResolution(value)` |
| `timescale` | `[scale]` | `Renderer:SetRenderTimeScale(scale or 1)` |
| `drawedge` | `[0/1]` | `g_App:EnableDrawEdge(...)` |
| `playmusic` | `<name> [fade] [min] [max] [volume]` | `CMusicManager:PlayMusic(...)` |
| `stopmusic` | `[name]` | `CMusicManager:StopMusic(name)` |
| `play3s` | `<a> <b> <c>` | 用推图胜利窗显示三颗星;`m_nTuituID` 硬编码 1011 |
| `playpowerup` | `<a> <b>` | 战力提升窗 `UpdatePower(a, b)` |
| `fly` | `[routeID]` | `CFlyMgr:StartFly(routeID or 1)` |
| `useacitvitykey` | `<key>` | 名字拼写就是 `acitvity`;发 `CQueryActivateCode` 网络消息 |

渲染器 bool/int 选项走同一套 `CRenderer` 接口,编号含义可对照粉刷匠
文档里的 [`/boolopt` / `/intopt` 表](../battleofpainter/debug-features.md);
爆彩没有单独暴露新的常量。

## 7. 批处理与快捷面板

### 7.1 `/b`:GMBatCmds

`config/GMBatCmds.lua`(12 KB)定义全局 `g_data_batchcmd`,
`CGameClient.lua` 在登录配置阶段加载:

```lua
LoadLuaConfig( szDesignerPath .. "GMBatCmds.lua", self, nil, false );
```

`CChatManager:CheckSpecialCmd` 里的 `/b ` 分支:

```lua
local CmdBat = g_data_batchcmd[InputText];
if not CmdBat then return end;
for k, v in pairs( CmdBat ) do
    self:CheckSpecialCmd( v );
end
```

要点:

- 名字是**大小写敏感的精确 key**,`/b Hero` 不会命中 `hero`;
- 表里每一条都还会递归走 `CheckSpecialCmd`,所以可以混用 `/s` 和本地命令;
- 绝大多数条目是 `/s ...`,即发给 Gas 的服务端命令;这些命令的实现
  不在客户端包里,客户端只负责转发;
- `g_data_batchcmd` 是异步加载的,刚进游戏时如果还没加载完,`/b` 会静默
  返回。

现成条目:

| 名称 | 内容摘要 |
|---|---|
| `test` | 连续 4 次 `/s setaccess 2`(像占位/测试) |
| `em` | `setlv 30`;`addherodata 1/2/5/28`;`jphero 30 30 1`;`setherostar 1 2`;`jpequip 30 26 1` |
| `hero` | `setlv 50`;金币 100 万、体力 1000;`allhero 30`;`jphero 30 50 5`;`allink 30` |
| `hero50` | `setlv 50`;金币 900 万、体力 1000;`allhero 30`;`jphero 30 50 3`;`allskill 30 40` |
| `hero100` | `setlv 100`;`allhero 30`;`jphero 30 100 5` |
| `hero200` | `setlv 200`;`allhero 30`;`jphero 30 200 5` |
| `test1` | `addnpc 1`;`addnpc 2` |
| `reloadconfig` | `/s reloadconfig` + 客户端 `/reloadconfig` |
| `os50` | `openscene 5 0` |
| `gtlcz` | `gotoplayer lcz 2` |
| `an42` | `addnpc 4 2` |
| `sethero1` | 英雄 1 的等级/进阶/星级/技能/墨水/装备全满(50 级、5 星等) |
| `sethero2` | 英雄 2 的同一套 |
| `sethero5` | 英雄 5 的同一套 |
| `prop` | 批量 `addprop`,见下 |

`sethero1/2/5` 用的是这些服务端命令:

```text
setherolv / setheroad / setherostar
setheroskilllv / setheroinklv
setheroequlv / setheroequad / setheroequstar
```

`prop` 的 item 分组(第一参数是类型,第二是子 ID):

| 内容 | 命令 |
|---|---|
| 主角经验 | `addprop 0 0 230000` |
| 金币 | `addprop 0 1 100000000` |
| 钻石 | `addprop 0 2 1000000` |
| 墨水之心 | `addprop 1 214 999` |
| 英雄灵魂石 | `addprop 1 28..37 999` |
| 英雄经验(可乐/奶茶/汉堡) | `addprop 1 2..4 999` |
| 装备经验(小/中/大溶剂) | `addprop 1 5..7 999` |
| 装备升星印记 | `addprop 1 23..27 999` |
| 升阶卷轴(守护/玲珑/时空) | `addprop 1 8..22 999` |
| 装备碎片 | `addprop 1 68..211 999`,每套 6 个品质 |

注意 `prop` 的数值很大(金币 1 亿、钻石 100 万),只在测试服使用。

### 7.2 `CGMCmdWnd` 快捷面板

`CGameMainState` 把 `gm` 注册成:

```lua
self:RegisterWndType( "gm", "CGMCmdWnd", nil, "gm", 2, false );
```

资源是 `gui/cfg/gm.gui`。`CGMCmdWnd:OnCreated` 给四个按钮绑定命令串:

| 控件 | 命令串 |
|---|---|
| `shengji` | `/guide 0`;`/s setfirstevent 20000 100`;`/s setlv 100` |
| `huodeyingxiong` | `/s allhero 100` |
| `yangchengyingxiong` | `/s jphero 100 100 5` |
| `jiesuoguanqia` | `/s settuitustar 0 0 0 3` |

`OnClicked` 对每条命令调用 `CChatManager:Instance():CheckSpecialCmd(v)`,
然后隐藏窗口。因此 `shengji` 里的 `/guide 0` 是客户端命令,其余 `/s` 走
Gas。这个面板没有权限检查,是否生效完全取决于服务端是否接受对应 GM。

## 8. `/gdb` 与原生调试

爆彩同样使用引擎的 `Gamma::CDebugLua`(`libShellClient.so` 里有
`CDebugLua::Debug`、`CScriptLua::DebugBreak`)。`CCmdMgrBase` 的 `gdb`
命令就是调用 Lua 全局 `gdb()`,行为与粉刷匠一致:

- Win32 控制台下是正常的 `(gdb) ` REPL;
- Android 上没有可交互 stdin,输出走 `NDK_LOG`,容易出现“卡住 + 连续
  打印 `(gdb) ` / `Invalid command!`”。

具体调试器命令、退出风险见
[`../battleofpainter/debug-features.md`](../battleofpainter/debug-features.md)
的 `/gdb` 一节。
爆彩的 Lua 层没有 1.3.x 那种 `IsDebug()` 门禁的 WASD/F1–F6 调试键;
原生调试键是否存在取决于这个包的 `libShellClient.so`,不在本文猜测。

## 9. 与粉刷匠 1.3.3 的差异

| 项 | 粉刷匠 1.3.3 | 爆彩童话 1.1.0.2 |
|---|---|---|
| 公共基类 | `CCmdMgrBase`,11 条 | `CCmdMgrBase`,5 条 |
| Gas/Gac 共享层 | 客户端包里没有 | `CCmdMgrGasGac`,45 条 |
| 客户端层 | `CClientCmdMgr`,40 条(有重复注册) | `CClientCmdMgr`,52 条 |
| 分发函数 | `CClientCmdMgr:CheckSpecialCmd` | `CChatManager:CheckSpecialCmd` |
| 转发前缀 | `/s`、`/w`、`/sp`、`/wp`(后两者未实现) | `/s`、`/sp`、`/g` |
| 批处理 | 无 | `/b` + `config/GMBatCmds.lua` |
| 调试输入 | `gui/cfg/debug_input.gui`;3 秒 8 次 wifi | `gui/cfg/liaotian_debug.gui`;Ctrl+点击聊天 |
| 自动打开 | `SHOW_DEBUG_INPUT` / `ShowDebugInput` 配置 | `g_DebugConfig.m_bShowDebugInput` |
| 快捷面板 | 无 | `CGMCmdWnd`(`gm` 窗口,4 个按钮) |
| 服务端命令线索 | 只有透传,无命令表 | 批处理表暴露了 `setlv/addprop/...` 等 Gas 命令名 |

爆彩的 `CClientCmdMgr` 直接继承 `CCmdMgrGasGac`,所以客户端也能看到
45 条共享命令;粉刷匠没有这一层,它的 `CClientCmdMgr` 只继承
`CCmdMgrBase`,客户端命令全部写在自己文件里。两作的 `CCmdMgrBase` 内容
也不同,不能假设命令名互通。

### 9.1 对服务端重实现的意义

`CCmdMgrGasGac` 比粉刷匠的客户端命令表更接近 Gas 侧接口:它展示了命令
如何通过 `m_Connecter:GetCharContext()` / `GetFocus()` 去操作角色、场景、
`FightCalculator` 和任务/成就数据。`GMBatCmds.lua` 又给出了 1.1.0.2
服务端实际接受的一批命令名和参数示例(`setlv`、`addprop`、`jphero`、
`allhero`、`setfirstevent` 等)。

这两份文件都不是完整的服务端实现,但可以作为“Gas GM 接口清单”参考。
注意它们是**爆彩童话**的接口,不能直接当成粉刷匠的 `/s` 命令;粉刷匠的
服务端命令名要看它自己的服务端脚本/日志。

## 10. 已知问题与注意事项

- `combat` / `uncombat` 实现与命令名相反,且 `uncombat` 未注册;
- `clearhero` 在客户端会因 `CGameSceneGas`、`GetConnectID` 缺失而报错,
  它是 Gas 侧命令;
- `setscenariostate` 没有形参,读的是未定义全局 `id`/`state`,按现状不可用;
- `ParseCmd` 的 `setdb` 例外因 `funName` 未定义而永远不生效;
- `m_Connecter` 在登录前为 nil,`/dballscene`、`/dbscene`、`/addnpc` 等
  依赖它的命令会报错;
- 本地命令没有权限检查;`/s` 命令是否执行由服务端 GM 权限决定,客户端
  命令表不代表服务端一定接受;
- `reloadconfig` 用 `assert(loadstring(...))`,任一 Lua 语法错误会直接
  终止进程;
- `/g` 的 `cmdType=3` 在客户端包里没有进一步解释,不要把它当成
  “全局公告”之类的固定语义;
- `gdb` 在 Android 上的风险和粉刷匠相同,优先在 Win32 控制台使用。

## 11. 参考

- `misc/ShellCommonLua/debug/CCmdMgrBase.lua`
- `misc/ShellCommonLua/debug/CCmdMgrGasGac.lua`
- `misc/ShellClientLua/debug/CClientCmdMgr.lua`
- `misc/ShellClientLua/debug/CCmdInput.lua`
- `misc/ShellClientLua/debug/CGMCmdWnd.lua`
- `misc/ShellClientLua/chat/CChatManager.lua`
- `misc/ShellClientLua/connect/CGameConnToGasLua.lua`
- `misc/ShellCommonLua/protocal/PrtLoginGacGas.lua`(`CSendScriptedCmd`)
- `misc/ShellCommonLua/protocal/PrtShellGlobalGasImp.lua`(`CScriptedCmd`)
- `config/GMBatCmds.lua`
- `misc/ShellClientLua/gamemain/CGameMainState.lua`(`gm` 窗口注册)
- `misc/ShellClientLua/ui_mainui/CMainUIOfNormalWorld.lua`(Ctrl+点击入口)
