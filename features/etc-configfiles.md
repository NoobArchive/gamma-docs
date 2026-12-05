# 通用配置文件(`etc/`)

`etc/` 是 Gamma 引擎的**引导层**:它在 filelist/资源包之前加载,决定
“去哪里找资源、用什么版本、更新界面长什么样”。这些文件不进入
`filelist_*.r`,而是随 APK 的 `assets/etc/` 原样发布。

> 参考:
> - `_agent-sandbox/gx_dump/etc`(粉刷匠 1.3.3.4.7)
> - `旧版本/*/assets/etc`(粉刷匠 1.1.6.6–1.3.2)
> - `别的游戏/*/assets/etc`(全民猎妖/雷霆射击/爆彩童话/贪吃蛇乐园)
> - `D:\game\guyu2\etc`(古域2,Windows)

## 1. 文件清单

### 粉刷匠 1.3.3.4.7

| 文件 | 作用 | 本作状态 |
|---|---|---|
| `client_config.xml` | 客户端运行参数 | 使用 |
| `directory.xml` | Root/Data/Script/Log 路径 | 使用 |
| `appstring.txt` | 更新/加载 UI 文案 | 使用 |
| `version.inf` | `[client] ver` + `[svn]` 版本号 | 使用 |
| `media.inf` | 渠道 `Media.Code` | 使用 |
| `logo0.jpg` / `logo0.inf` | 检查更新/加载 logo | 使用 |
| `UpdateVideo.264` | 更新视频 | 使用(存在即优先) |
| `etc/gui/cfg/jieya1.gui` | 解压/加载进度 UI | 使用 |
| `etc/gui/cfg/messagebox_gengxin.gui` | 更新提示框 | 使用 |
| `etc/gui/tex/bc_jieya.tex` | 上述 UI 的底图 | 使用 |
| `loading_0..4.tex` | 旧加载图 | **本作未使用** |
| `submit_data_config.json` | 盛大 SDK 埋点配置 | 由 SDK 使用,不是游戏资源 |

> 根目录的 `assets/version.inf` 是另一份文件(`[Data] Version/URL`),
> 不在 `etc/`;两者不要混淆,详见 §5。

### 其他项目

| 项目 | 配置文件 | 备注 |
|---|---|---|
| 全民猎妖 0.0.45.1 | `gac_config.xml`、`directory.xml`、`appstring.txt`、`version.inf`、`media.inf`、`loading_*`、`logo0/1.jpg` | AS3/SWF,无 `etc/gui` |
| 雷霆射击 99.0.47.x | 同上 + `loginlogo.tex` | AS3/SWF,无 `etc/gui` |
| 爆彩童话 1.1.0.2 | `gac_config.xml`、`directory.xml`、`appstring.txt`、`version.inf`、`media.inf`、`loading_*`、`logo0/1.jpg`、`etc/gui/*`、`DroidSansFallback.ttf` | Lua |
| 贪吃蛇乐园 200.0.0 | 同上(无 ttf) | Lua |
| 古域2 0.9.12.31 | `gac_config.xml`、`directory.xml` | Windows;无更新/手机 UI |

## 2. `client_config.xml` / `gac_config.xml`

粉刷匠把 `gac_config.xml` 改名为 `client_config.xml`,内容基本同源。
字段对照:

| 字段 | 古域2 | 全民/雷霆 | 爆彩/贪吃蛇 | 粉刷匠 1.1.6.6 | 粉刷匠 1.3.3 |
|---|---|---|---|---|---|
| `UpdateAllData` | — | ✓ | ✓ | ✓ | ✓ |
| `OpenLogFile` | — | ✓ | ✓ | ✓ | ✓ |
| `DisconnectTime` | ✓ | ✓ | ✓ | ✓ | ✓ |
| `Delay` | ✓ | — | — | — | — |
| `ReadPackFirst` | ✓ | — | — | — | — |
| `GUIResPath` / `GUIResOrgSize` | ✓ | — | — | — | — |
| `Shell.UsrPath/ChatPath/...` | ✓ | — | — | — | — |
| `SearchPathProgrammer` | ✓ | — | ✓ | — | ✓ |
| `SearchPathDesigner` | ✓ | — | ✓ | — | ✓ |
| `FrameRateLimited` | — | ✓ | ✓ | ✓ | ✓ |
| `ShowConsole` | — | ✓ | ✓ | ✓ | ✓ |
| `MainWndSize` | — | ✓ | ✓ | ✓ | ✓ |
| `StandarUISize` | — | — | ✓ | ✓ | ✓ |
| `ServerList` | — | — | — | ✓ | — |
| `Script` / `SWF` | — | ✓(as3) | ✓(lua) | — | — |
| `update_ok` 文案 | — | — | ✓ | — | — |

### 字段语义

- `UpdateAllData = 1`:全部更新完成后再登录;
- `OpenLogFile = 1`:写日志文件;
- `DisconnectTime = 120`:无响应/断线判定 120 秒;
- `FrameRateLimited = 1`:限制帧率;
- `ShowConsole = 1`:显示/启用引擎 console(Android 下落 `NDK_LOG`);
- `SearchPathProgrammer`:Lua `package.path`,粉刷匠是
  `ShellClientLua/?.lua`、`ShellCommonLua/?.lua`;
- `SearchPathDesigner`:`script/common/?.lua`、`script/server/?.lua`;
- `MainWndSize` / `StandarUISize`:初始窗口/UI 基准分辨率,粉刷匠均为
  1280×720;
- `ServerList File=...`:早期版本把服务器列表 URL 写在客户端;1.1.19 以后
  改由更新 INI 的 `ServerList.URL` 下发;
- `Script` / `SWF`:AS3 项目专用;爆彩/贪吃蛇写 `lua`,粉刷匠干脆删掉。

1.1.6.6 → 1.1.6.10 的主要变化是补上 `SearchPathProgrammer/Designer`;
1.1.19 以后删掉 `ServerList`。1.3.3 与 1.1.19 的 `client_config.xml`
完全相同(822 字节,MD5 `adb34fcd...`)。

## 2.5 引擎会读、但模板里没有的键

这些键不出现在 `client_config.xml` 里,但 `CBaseApp::Init` /
`CGameAppClient::OnStarted` 会主动查找。想调引擎行为时可以直接加:

| 键 | 读取点 | 作用 | 出现版本 |
|---|---|---|---|
| `StartTime` | `CBaseApp::Init` | 读 `Year/Month/Day/Hour/Minute`,调用 `SetNatureTime` 改引擎时间;可用于活动/跨天测试 | 1.1.6.x+ |
| `SingleFrameLog` | `CBaseApp::Init` | 写入 `this+247`;`UpdateOneFrame` 每帧 flush 日志文件 | 1.1.6.x+ |
| `EnableDump` | `CBaseApp::Init` | 写入 `this+232` 的 dump 开关 | 1.1.6.x+ |
| `OperationMode` | `CGameAppClient::OnStarted` | 写入 `this+671` 的 bool,运营/操作模式标志;后续用途未完全定位 | 1.1.6.x+ |
| `MusicLoadPath` | `CGameAppClient::OnStarted` | 读 `Path` 属性,作为 `netmusic_path` 的本地回退 | 1.1.19+ |
| `ChannelShare` | `CGameAppClient::OnStarted` | 读 `File` 属性,作为 `channel_share` 的本地回退 | 1.2.3+ |
| `ShowDebugInput` | `CGameAppClient::OnStarted` | 非 0 时注册 Lua 常量 `SHOW_DEBUG_INPUT=1`,启动即显示调试输入框 | 1.3.0.1+ |
| `ServerList` | `CGameAppClient::OnStarted` | 读 `File` 属性到 `this+620`;`GetServerListPath` 在 `server_list` 命令行未设置时回退到它 | 1.1.6.x+(1.3.3 仍能读,正式 XML 已删) |
| `Delay` | `ConnectToFieldServer` / `CGameConnToField::OnTick` | 读 `Min`/`Max`,调用 `SetNetDelay`;断线重连也用它 | 1.1.6.x+ |

`StartTime` 的 XML 片段:

```xml
<StartTime Year="2017" Month="6" Day="1" Hour="0" Minute="0"/>
```

`SingleFrameLog` / `EnableDump` / `ShowDebugInput` 都是**开关型**:

```xml
<SingleFrameLog>1</SingleFrameLog>
<EnableDump>1</EnableDump>
<ShowDebugInput>1</ShowDebugInput>
```

`ShowDebugInput` 是 1.3.0.1 才加入的;1.1.6.x / 1.2.x 没有这个字符串。
它比“点 8 次 wifi”更直接,适合开发包。

## 2.6 写在 XML 里、但引擎不读的键

| 键 | 结论 |
|---|---|
| `UpdateAllData` | 1.3.3 的 `libShellClient.so` 没有该字符串;更新器不读 |
| `FrameRateLimited` | 1.3.3 没有该字符串;`OnStarted` 直接 `SetBoolOption(0, 0)`,帧率限制由 `/framelimit` 控制 |
| `SearchPathDesigner` | 1.3.3 没有该字符串;只读 `SearchPathProgrammer` |
| `Script` / `SWF` | AS3 项目(全民/雷霆)专用;Lua 客户端不读 |
| `ReadPackFirst` / `GUIResPath` / `GUIResOrgSize` / `Shell.*` | 古域2 端游字段;手游不读 |
| `ServerList` | 不是死键:1.3.3 仍能读,但只作为 `server_list` 的本地回退;正式 XML 已删 |

### `ServerList` 的前后变化

1.1.6.6 / 1.1.6.10 的 `client_config.xml`:

```xml
<ServerList File="http://res.fsj.mqgamer.com/fsj_serverlist.txt" />
```

- `CGameAppClient::OnStarted` 把它读进 `this+620`;
- `GetServerListPath()`:

  ```c
  p = GetCmdLineByType("server_list");
  return p ? p : this->localServerList;   // this+620
  ```

- 所以 1.1.6.x 是“本地配置优先/回退”;服务器列表地址可以直接改 XML。

1.1.19 起删除该节点,改由更新 INI 下发:

```ini
[ServerList]
URL = http://.../serverlist.txt
```

`CAppUpdateMgr::OnNewCodeVersionRetrieved` 读到后调用
`SetCmdLine("server_list", URL)`,命令行值优先于本地字段。
1.3.3 的代码仍保留 `this+620` 的读取逻辑,但正式 XML 没有
`ServerList`,所以最终实际来源是服务端 INI;本地回退为空。

### `serverlist.txt` 的格式与 `Desc`

`CGameLogin:OnLoadedEnd` 用 `CTabFile` 解析,不是古域2那种逗号
`SERVER_BEGIN/LOGIN_BEGIN` 分块格式。

```text
ID	IP	Port	Open	Desc
1	127.0.0.1	15062	0	服务器维护中,请稍后再试
```

要求:

- **Tab 分隔**,UTF-8(可带 BOM)或 UTF-16LE BOM;`CTabFile` 不接受
  非 UTF-8 的 ASC 文件;
- 第一行是表头;`CGameLogin` 从第 1 行读到 `GetHeight()-1`,第 0 行
  只当列名;
- 列名必须精确匹配 `IP`、`Port`、`Open`、`Desc`(区分大小写,
  **不能带尾随空格**);`ID` 列可有可无,只影响显示,不参与读取;
- `Open` 用 `GetInteger` 读;`Open ~= 0` 视为可连接服务器;
- `Desc` 用 `GetString` 读,只在**没有任何 Open 服务器**时显示:
  `CGameLogin:ConnectWorld` 会把第一个 `Open == 0` 的 `Desc` 塞进
  `MessageBox`;只要有至少一个 Open 服务器,客户端会随机选一个直接连,
  `Desc` 完全不会被显示。1.3.3 没有“服务器列表选择框”这种 UI。

这就是“官方文件里明明有 Desc,文本框却空”的两个常见原因:

1. 表头写成了 `Desc ` / `desc` / 少列,`GetCloumn("Desc")` 找不到列;
2. 服务器 `Open=1`,客户端直接连接,根本不会走显示 Desc 的分支。

`Desc` 可以带 `#R`/`#n` 等富文本,`MessageBox` 会按 `CGRichWnd` 解析。

## 3. `directory.xml`

路径语义:

| 元素 | 含义 |
|---|---|
| `RootPath` | 可写工作目录;`external:/cache/` 是 Android 外部缓存 |
| `DataPath` | 版本检查/资源 CDN 根,通常指向 `versioninfs/` |
| `DesignerPath` | 策划配置相对路径,`config/` |
| `ScriptPath` | Lua 脚本相对路径,`misc/` |
| `LogPath` | 日志目录,`external:/log/` |
| `Language` / `LanguageDir` | 语言/语言包目录 |

各项目 `DataPath`:

| 项目 | `DataPath` |
|---|---|
| 全民猎妖 | `http://dl.qmly.m.37.com/lieyao/qmly/versioninfs/` |
| 雷霆射击 | `http://dl.kos.ftxgame.com/kos/versioninfs/` |
| 爆彩童话 | `http://res.baocai.joyegame.com/baocai/versioninfs/` |
| 贪吃蛇乐园 | `http://snakeres.joyegame.com/snake/versioninfs/` |
| 粉刷匠 1.1.6.6 | `http://res.fsj.mqgamer.com/fenshuajiang/versioninfs/` |
| 粉刷匠 1.3.3 | `http://bop.webpatch.sdg-china.com/fenshuajiang/versioninfs/` |

粉刷匠在 1.3.0.1 从 `res.fsj.mqgamer.com` 切到盛大
`bop.webpatch.sdg-china.com`;1.3.3.4.7 仍使用后者。

`RootPath` 在古域2 是 `../../data/`,在手游里改为 `external:/cache/`
(全民猎妖是 `external:/`),这是“端游目录结构 → Android 外部存储”的迁移。

## 4. `appstring.txt`

UTF-16LE(带 BOM)两列 TSV,`key<TAB>value`。`CAppUpdateMgr::Init` 读入
`std::map<string,string>`,更新/加载 UI 通过 `GetString(key)` 取。

粉刷匠 1.3.3 的 23 个 key:

```text
title reconnect nospace invalidsignature officalurl
versionfailed filelistfailed programfailed
extractfailed createappfailed saveappfailed installfailed rebootfailed
needupdate needupdatewifi
checkversion updateapp extractres updateres loadingres
update_ver update_size update_wifitip
```

跨项目差异:

| key | 全民/雷霆/贪吃蛇 | 爆彩 | 粉刷匠 |
|---|---|---|---|
| `update` | ✓ | ✓ | — |
| `quit` | ✓ | ✓ | — |
| `update_ok` | — | ✓ | — |
| `invalidsignature` / `officalurl` | — | — | 1.1.7.1+ |
| `update_ver/size/wifitip` | — | ✓ | 1.1.6.8+ |

`update` / `quit` / `update_ok` 是旧更新 UI 的按钮文案;粉刷匠改版后不再引用。
`title` 是应用/加载框标题,粉刷匠仍是“节奏粉刷匠”,不是 Android launcher
名称。`officalurl` 只用于签名失败时打开官网。

## 5. 两份 `version.inf`

### 5.1 `assets/version.inf`(根)

```ini
[Data]
Version = 1.3.3.4.7
URL = pkgroot:/
```

- `Data.Version` 决定 `filelist_<Version>.r` 的名字;
- `Data.URL` 是资源根,`pkgroot:/` 表示包内;
- 粉刷匠最终包只有 `[Data]`,因为完整更新清单由服务端下发。

### 5.2 `assets/etc/version.inf`

```ini
[client]
ver = 1.3.2.4
[svn]
src = 5654
res = 4754
cfg = 3614
engine = 27479
implib = 27479
```

- `[client] ver` 是给用户看的客户端版本;
- `[svn] src/res/cfg/engine` 是各模块的 SVN revision,更新器用它和
  服务端 `AndroidCode` / `AndroidCoreCode` 比较,决定是否下载;
- 最终包的 `ver=1.3.2.4` 与根 `Version=1.3.3.4.7` 不一致是正常的:
  前者是安装包版本,后者是资源/filelist 版本。

其他项目的根 `version.inf` 同时是**完整更新清单**,包含 `[Media]`、
`[Silent]`、`[WinCoreCode]`、`[AndroidCode]`、`[AndroidCoreCode]`、
`[DeltaXCode]`、`[ShellCode]`、`[ServerList]`、`[Stat]`、`[UpdateInfo]`;
粉刷匠把这些移到服务端 INI,只保留 `[Data]`。

- `[DeltaXCode]` 是 AS3 运行时/绑定层 `DeltaxCpp.swf` 的版本段,
  不是 Gamma 引擎版本;见 [`deltax.md`](deltax.md);
- `[ShellCode]` 是游戏壳 `Main.swf` 的版本段。

## 6. `media.inf`

```ini
[Media]
Code = snda
```

`CAppUpdateMgr::OnNewCodeVersionRetrieved` 把它写入命令行 `media_code`,
并配合服务端 `Media.SDKType` 选择渠道 SDK。各包:

| 项目 | `Media.Code` |
|---|---|
| 全民猎妖 | `37wan` |
| 雷霆射击 | `ftxnew` |
| 爆彩童话 | `uc` |
| 贪吃蛇乐园 | `yyjandroid` |
| 粉刷匠 1.1.6.6 | `gw9e` |
| 粉刷匠 1.3.3 | `snda` |

改这个字段不会改包名,但会影响登录/支付/统计走哪套 SDK。

## 7. 更新/加载 UI:`etc/gui` vs `loading_*`

这是最容易混淆的一组:

- **粉刷匠 1.3.3**:`CLoadingUI` 打开 `gui/cfg/jieya1.gui`(实际落在
  `etc/gui/cfg/jieya1.gui`),底图是 `etc/gui/tex/bc_jieya.tex`;
  `etc/loading_0..4.tex` 虽然随包发布,但**没有任何引用**,是本作未使用资产。
- **爆彩童话/贪吃蛇乐园**:同样带 `etc/gui`(爆彩是 `logo1.tex`,
  贪吃蛇是 `tcs_jm002.tex`),更新 UI 结构与粉刷匠同源。
- **全民猎妖/雷霆射击**:没有 `etc/gui`,直接使用 `etc/loading_*.tex` /
  `logo*.jpg`;雷霆另有 `loginlogo.tex`。

所以“`loading_x.tex` 是通用加载图”只在全民/雷霆成立;在粉刷匠里它是
历史遗留。最终包仍保留这些文件,是因为 APK 打包沿用了旧 `etc` 目录。

`etc/logo0.inf` 只有粉刷匠有(1.2.3 的 `Time=-1` 等待点击,1.3.3 改成
`Time=2000` 自动继续);其他项目没有 `.inf`,走 `CUpdateWnd::OnPlayEnd`
的默认值(Width=0, Height=0.3, Time=1000)。

## 8. `submit_data_config.json`

盛大 SDK 的埋点/上报配置,不是 Gamma 引擎配置:

- `current_app_proj_id = 791000351`;
- `dest_urls` 指向 `bu-upd-report.sdo.com` / `bu-cra-report.sdo.com`;
- 记录 `projectid`、设备字段、超时、本地日志 `/sdcard/SDGDataSubmit.dat`。

它和 `etc/gui`、`appstring` 无关;不要把它当“未使用资源”删除。盛大渠道包
没有它会影响 SDK 统计,但不影响游戏启动。

## 9. 古域2 的 `etc`(端游对照)

`D:\game\guyu2\etc` 只有两个文件:

```text
directory.xml   232 B
gac_config.xml  1757 B
```

`directory.xml`:

```xml
<RootPath>../../data/</RootPath>
<ScriptPath>misc/</ScriptPath>
<GameSettingPath>config/</GameSettingPath>
<LogPath>../log/</LogPath>
```

`gac_config.xml` 比手游多:

- `Delay Min/Max`:模拟网络延迟;
- `ReadPackFirst = 1`:优先读包内资源;
- `GUIResPath = gui/cfg/`、`GUIResOrgSize 1024×768`:UI 资源根/原始分辨率;
- `Shell.UsrPath` / `ChatPath` / `ScreenshotPath`:玩家数据/聊天/截图目录;
- `Shell.WaitLoginCyc` / `WaitGasCyc` / `StateMainToSelCharCyc` 等:
  登录、切角色、创角、删角的超时时间(80 秒)。

这些字段在手游里大部分被移除,只留下 `DisconnectTime` 等通用项。
`GameSettingPath` 在手游对应 `DesignerPath` + `config/`。

## 10. 常见坑

1. **改 `etc/version.inf` 的 `ver` 不会改 filelist 名字**;
   要改根 `assets/version.inf` 的 `[Data] Version`。
2. **`etc` 不参与 filelist 校验**:替换 `etc` 文件不需要重打 `.r`,
   但可能被 APK 签名/渠道校验影响。
3. **`directory.xml` 的 `DataPath` 只给版本检查用**,不是资源 CDN;
   资源包地址由服务端 INI 的 `UpdateInfo.URL`/`Data.URL` 决定。
4. **`ShowConsole=1` 不代表 Android 有可交互控制台**;
   `/gdb` 仍会卡住,见 [`debug-features.md`](../products/battleofpainter/debug-features.md)。
5. **`loading_*` 不要按“通用资源”处理**:粉刷匠不用,雷霆/全民用;
   删之前先确认目标项目。
