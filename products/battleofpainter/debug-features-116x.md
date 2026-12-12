# GM 命令与调试功能 - 一测时期(1.1.6.x)

一测 1.1.6.x 的 Lua 层没有 `CClientCmdMgr` / `CCmdMgrBase` 这套 GM 命令,
所以没有 1.3.x 的 `/replay`、`/boolopt`、`/intopt`、`/gdb` 命令入口。
但 native 层仍有调试功能:调试键没有 `IsDebug()` 开关,设置界面里还藏着
一个测试登录输入框。注意“没有门禁”不等于“按了有反应”,实际还受 Android
输入层的键码白名单限制,见 §1。

> 样本:`旧版本/粉刷匠-1.1.6.6-一测`、`[170729]fsjdzz_v1.1.6.8`、
> `[170804]粉刷匠-1.1.6.10-一测`。
> 反编译:`libShellClient.so`(1.1.6.6 armeabi-v7a)。

## 1. 原生调试键(无需 IsDebug)

`CGameMain::OnKeyDown` 在 1.1.6.6 里直接处理:

| 键 | 键码 | 功能 |
|---|---:|---|
| `+`(VK_ADD) | 107 | `Scene:SetScale(GetScale()/1.1)` |
| `-`(VK_SUBTRACT) | 109 | `Scene:SetScale(GetScale()*1.1)` |
| `F1` | 112 | `AddTargetPlay(1)` |
| `F2` | 113 | `AddTargetPlay(10)` |
| `F3` | 114 | `AddTargetPlay(100)` |
| `F4` | 115 | `AddTargetPlay(1000)` |
| `F5` | 116 | `AddTargetPlay(10000)` |
| `F6` | 117 | `AddTargetPlay(100000)` |
| `←` | 37 | `Scene:AddOffset(-50, 0)` |
| `↑` | 38 | `Scene:AddOffset(0, 50)` |
| `→` | 39 | `Scene:AddOffset(50, 0)` |
| `↓` | 40 | `Scene:AddOffset(0, -50)` |

与 1.3.x 的关键区别:

- 1.1.6.x 的这段代码**没有** `if not g_App:IsDebug() then return end`;
- 1.3.x 把同样的功能移到 Lua,并用 `IsDebug()`(release 返回 0)锁住;
- 但“没有门禁”不等于“按了有用”:Android 输入层只放行数字/字母/
  F1–F12 等少数键,方向键和 `+/-` 在 `CAndroidApp::AndroidInputHandler`
  就被丢掉;
- F1–F6 即使进入 `CGameMain::OnKeyDown`,动作也只是累加
  `CGameSceneClient` 的 target-play 计数(`v5+172`),没有可见 UI;
- 所以模拟器/正式包上实测仍是“只有 WASD 有反应”,不能用画面判断
  调试键有没有被门禁。

WASD 不走 `OnKeyDown`,而是 `CGameMain::PreMsgDispatch` 在 **WM_KEYUP**
时处理:65/68/83/87 分别 `ClickDir(1/2/8/4)`。调试键和移动键是两条
不同的 native 路径;调试键的动作又没有可见 UI,所以更容易被误判成
“完全没有触发”。

## 2. `fsj_shezhi.gui` 左下角的隐藏输入框

`gui/cfg/fsj_shezhi.gui` 里有一个 `CGEdit`:

```text
W_test_denglu   rect=(226, 576, 210, 32)   字号 32，无背景贴图
```

它在 720p 画布里位于左下偏中(不是 1.3.x 的 debug_input)。`CSettingWnd`
的 `OnCreated` 只把它取出来(`this+10`),真正使用在 `OnMsgDispatch`:

```c
if (target == B_denglu) {
    if (CSDKAdapter::IsWithSDK() == 1)
        g_App:SendSDKCmd(1, "");
    else
        g_App:Login(false, W_test_denglu:GetWndText(), "", "");
}
```

也就是说:

- **带渠道 SDK 的正式包**:点“登录”走 SDK,`W_test_denglu` 没有用,
  并且按 `IsWithSDK ^ 1` 被隐藏;
- **不带 SDK 的包/开发包**:输入框显示,点“登录”会用它作为账号直接
  `Login(false, account, "", "")`。这是一个测试登录入口,不是 GM 命令台。

同一个设置页里还有:

```text
W_lipinma      rect=(542, 243, 300, 27)   礼包码输入
E_id           rect=(572, 274, 236, 34)   账号 ID/文本显示
B_xinshouyindao 打开新手引导(实际是 StartGuide -> CHelpWnd 四格图,不是 guide.xml;GUI x=754000 隐藏)
B_yaogan / B_huadong  摇杆/滑动开关
B_yinyue / B_yinxiao  音乐/音效开关
```

`W_test_denglu` 是最容易被误认为“GM 输入框”的那个;它只影响登录。

## 3. 1.1.6.x 仍会读的隐藏配置键

1.1.6.6 的 `CBaseApp::Init` / `CGameAppClient::OnStarted` 与 1.3.x 基本同源,
以下键即使 `client_config.xml` 没写也会被读取:

| 键 | 作用 |
|---|---|
| `StartTime` | `Year/Month/Day/Hour/Minute` 设置引擎时间 |
| `SingleFrameLog` | 每帧 flush 日志 |
| `EnableDump` | dump 开关 |
| `ShowConsole` | 重定向 console |
| `OpenLogFile` | 写日志文件 |
| `MainWndSize` | 初始窗口尺寸 |
| `StandarUISize` | UI 基准尺寸 |
| `SearchPathProgrammer` | Lua `package.path` |
| `OperationMode` | 运营/操作模式 bool |
| `ServerList` | 本地服务器列表 URL(1.1.6.x 仍在使用) |
| `Delay` | field 连接模拟延迟 |
| `DisconnectTime` | 断线超时 |

1.1.6.x **没有**这些后续键:

- `ShowDebugInput`(1.3.0.1 才加入,用于直接显示 debug_input);
- `MusicLoadPath`(1.1.19+);
- `ChannelShare`(1.2.3+);
- `UpdateAllData` / `FrameRateLimited` / `SearchPathDesigner`(这些在
  1.1.6.x 也不被 native 读取;详见 `features/etc-configfiles.md`)。

1.1.6.x 的 `ServerList` 是本地配置:

```xml
<ServerList File="http://res.fsj.mqgamer.com/fsj_serverlist.txt" />
```

1.1.19 起该节点删除,改由更新 INI 的 `ServerList.URL` 下发。

## 4. Lua 调试器 `gdb()`

1.1.6.6 的 `CScriptLua` 仍把全局 `gdb` 绑到 `CScriptLua::DebugBreak`:

```lua
gdb()   -- 进入 CDebugLua
```

`CDebugLua` 的命令与 1.3.x 相同(continue/next/step/out/list/bt/frame/
print/load/break/del/info/enable/disable/ldb/help/quit)。

但一测**没有** `/gdb` 命令解析器,也没有 `CClientCmdMgr` 的输入框;
只能在 Lua 脚本或已有的 Lua 执行入口里直接调用 `gdb()`。在 Android 上
同样会因为没有可交互 console 而卡住/刷 `(gdb) ` 日志,只适合 Win32
控制台。

## 5. 1.1.6.x 的录像格式(24 字节)

一测没有 `/replay` 命令,但 native 仍有:

```text
CGameSceneClient::WriteRecord(path)     // 默认 F:/a.record
CGameSceneClient::ReplayFromFile(path)
```

格式与 1.3.x 不同:

```text
u32 count
count × 24 字节
```

| 偏移 | 类型 | 含义 |
|---:|---|---|
| `+0` | `u16` | 角色 ID |
| `+2` | `u16` | 对齐 |
| `+4` | `f32` | 像素 X |
| `+8` | `f32` | 像素 Y |
| `+12` | `u32` | 状态 A |
| `+16` | `u32` | 状态 B |
| `+20` | `u8` | bool 参数 |
| `+21..23` | — | 对齐 |

`ReplayFromFile` 按 24 字节 `resize` 向量,每 tick 取一条:

```c
CPlayer::ReplayNextFrame(player, x, y, stateA, stateB, flag != 0);
```

所以 1.1.6.x 的 `.record` 不能被 1.3.x 的 `/replay` 直接读取,
反之亦然。1.2.x 起改为 28 字节,字段布局也变了(见
[`debug-features.md`](debug-features.md) §5)。

## 6. 与 1.3.x 的差异总结

| 项 | 1.1.6.x | 1.3.3.4.7 |
|---|---|---|
| Lua GM 命令 | 无 `CClientCmdMgr` | 40+ 条 |
| 调试输入框 | `fsj_shezhi.W_test_denglu`(测试登录) | `gui/cfg/debug_input.gui`(GM 命令) |
| 调试键开关 | 无,`CGameMain::OnKeyDown` 直接处理;但 Android 输入层只放行 F1–F12,方向/`+/-` 被丢弃 | Lua 层 `IsDebug()=0` 锁住 |
| `/gdb` 命令 | 无命令入口,只有 Lua `gdb()` | `/gdb` 可用 |
| 录像 | 24 字节/条,无 `/replay` | 28 字节/条,`/replay` |
| 隐藏配置 | `StartTime/SingleFrameLog/EnableDump/...` | 增加 `ShowDebugInput/MusicLoadPath/ChannelShare` |

## 7. 怎么复现

1. 用 1.1.6.6 非 SDK 包启动,进入设置页;
2. 左下角会出现无背景的 `W_test_denglu` 输入框;
3. 输入测试账号,点“登录”;
4. 进入游戏后按 F1–F6 只会改内部 target-play 计数;`+/-`/方向键在
   Android 输入层被丢弃,不会缩放/偏移。要验证键值应在原生日志/调试版里看,
   不要以画面为准;
5. 需要看 `StartTime/SingleFrameLog` 时,把它们写进
   `assets/etc/client_config.xml` 再启动。

> 带渠道 SDK 的正式包会把 `W_test_denglu` 隐藏,并把登录交给 SDK;
> 这时只能改包/换非 SDK 构建,不能靠输入框绕过登录。
