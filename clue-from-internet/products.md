# 使用 Gamma 的游戏产品

> 调研日期:2026-12-03
> “公开归属”来自网页;“代码证据”来自 `别的游戏/`、`旧版本/` 里的
> APK/so,以及 `D:\game\guyu2` 的 Win32 客户端。
> 公司/运营沿革见 [`lineage.md`](lineage.md)。

## 1. 结论

公开网络能确认的 Gamma 产品,主线是 **九艺/第九艺术 → 悦岩居 → 妙趣**
这一条线:

```text
古域 / 古域2            广州九艺 / 第九艺术
雷霆射击                悦岩居 × 范特西
爆彩童话                广州悦岩居
贪吃蛇乐园(2016)        广州悦岩居(旧包)
粉刷匠大作战            妙趣
全民猎妖(2015)          悦岩居 × 37wan / 三七互娱
```

**没有找到九艺/悦岩居/妙趣之外“独立使用”Gamma 的产品。**
《雷霆射击》《全民猎妖》是悦岩居与范特西/37wan 合作开发,不是 37 或
范特西单独从零做的 Gamma 项目;它们的 SWF/GUI 里还留着
`webguyu.chat.ui.RichWndHandleLink` 这种 `webguyu.*` 命名空间
(古域 AS3 壳的包名),说明代码/资源同源。

## 2. 产品矩阵

| 产品 | 公开归属 | 公开 Gamma 记录 | 代码/资源证据 | 属于三家公司之外? |
|---|---|---|---|---|
| 《古域》2011 PC | 广州九艺 / 第九艺术;搜狐畅游代理 | 有,17173/巴哈姆特/百科均写 Gamma(微克) | 端游,本地无样本 | 否 |
| 《古域2》2016 PC | 广州九艺 / 第九艺术 | **没有**看到 2016 年稿件提 Gamma;只说 2.5D/2.8D | `D:\game\guyu2` 是完整 Win32 Gamma 客户端:`GammaAudio/Common2/Effect/Graphic/GUI/Mp3/Network.dll` + `ShellClient.exe`;版本资源九艺/悦岩居,PE 时间戳 2024-04-24 | 否 |
| 《雷霆射击》2016 Android | **悦岩居 × 范特西合作开发**;百度百科只写悦岩居,九游只写上海范特西 | 没有公开 Gamma 文章 | `libShellClient.so` 含 Gamma/CGameAppClient;`media.inf=ftxnew`;GUI 包内出现 `webguyu.*` | 否(悦岩居合作项目) |
| 《爆彩童话》2017 Android | 广州悦岩居 | 没有公开 Gamma 文章 | `libShellClient.so` 含 Gamma/CGameAppClient;`media.inf=uc` | 否(悦岩居) |
| 《贪吃蛇乐园》200.0.0(2016 旧包) | 旧包 `media.inf=yyjandroid`,悦岩居系 | 没有公开 Gamma 文章 | `libShellClient.so` 含 Gamma/CGameAppClient;资源与粉刷匠/爆彩同源 | 否(悦岩居) |
| 《粉刷匠大作战》2017 Android | 妙趣 | 没有公开 Gamma 文章 | `libShellClient.so` 含 Gamma/CGameAppClient;`media.inf=gw9e/snda` | 否(妙趣) |
| **《全民猎妖》2015 Android** | **悦岩居 × 37wan / 三七互娱合作开发**;公开页面常写 37 自研 | **没有**公开 Gamma 文章 | `libShellClient.so` 含 `Gamma`/`GammaKernel`/`CGameAppClient`/`DeltaXCode`;`gac_config.xml` 是 AS3/SWF 配置;`media.inf=37wan`;GUI 包内出现 `webguyu.chat.ui.RichWndHandleLink` | 否(悦岩居合作项目) |

> “代码证据”不等于“官方授权”。雷霆/全民的公开归属写法互相冲突
> (百度/九游各写一方),但包内 `webguyu.*` 与 Gamma 运行时说明它们
> 都是悦岩居系的合作项目,不是第三方独立引擎。
>
> `DeltaXCode` 是 AS3 运行时段名,不是引擎符号;详见
> [`../features/deltax.md`](../features/deltax.md)。

## 3. 逐项说明

### 3.1 《古域》(2011)

- 开发商:广州九艺 / 第九艺术网络科技;
- 代理:搜狐畅游(大陆)、游戏新干线(台湾);
- 公开记录:
  - 17173 2009-2011 多篇宣发稿;
  - 巴哈姆特 2011-03-25、2011-05-23;
  - 百度百科“游戏引擎: Gamma引擎”。
- 这是 Gamma 唯一有连续公开宣发的产品。

### 3.2 《古域2》(2016) — 已确认的 Win32 Gamma 客户端

- 仍是广州九艺/第九艺术,新浪写“由《古域》原班人马打造”;
- 17173 `newgame` 资料页只写“广州九艺潜心研发的 3D 固定视角 MMORPG”;
- 2016 年 17173 专题的 20 多篇《古域2》新闻没有一篇提 Gamma;
- **本地样本 `D:\game\guyu2` 直接确认引擎**:
  - `bin/release` 是完整的 Gamma 栈:`GammaAudio.dll`、
    `GammaCommon2.dll`、`GammaEffect.dll`、`GammaGraphic.dll`、
    `GammaGUI.dll`、`GammaMp3.dll`、`GammaNetwork.dll`;
  - 外壳/启动器 `ShellClient.exe`、`Patcher.exe`、`Launch.exe`、
    `BugCommit.exe` 的 CompanyName 是“广州悦岩居软件有限公司”;
  - Gamma DLL 与 `PatcherRes.dll` 的 CompanyName 是
    “广州第九艺术网络科技有限公司”;
  - 两组版本资源都写 `Copyright (C) 2010`,但 PE 编译时间戳(UTC)
    全部是 **2024-04-24 09:25–09:40**,通常意味着 2024 年做过一次
    整包重编译;2010 只是版权年;
  - `ShellClient.exe` 的 PDB 是 `d:\guyu\src\bin\releasedll\ShellClient.pdb`,
    内部工程名就是 `guyu`;
  - 启动器字符串 `古域Online`、`Joyegame_guyu`、
    `Joyegame_guyu_select_server`;
  - `version.inf` = `0.9.12.32`,本地 `patch/` 有
    `gycs-0.9.12.31-0.9.12.32.gmz`,服务端 `patch.inf` 也到 `.32`。
- 结论:**《古域2》不是“大概率同引擎”,而是有完整 Win32 实物**;
  公开网络只是没把 Gamma 写进 2016 年的宣传稿。

### 3.3 《雷霆射击》(2016)

- **悦岩居 × 范特西合作开发**;
- 百度百科只写“广州悦岩居自主研发”,九游只写“上海范特西网络科技
  有限公司”,两边的公开归属各写一半;
- `assets/etc/gac_config.xml` 是 AS3/SWF 项目;
- `libShellClient.so` 含 Gamma 符号;
- GUI 资源里能看到 `webguyu.*` 命名空间(古域 AS3 壳,例如
  `gonggao.gui` 里的 `webguyu.chat.ui.RichWndHandleLink`);
- 没有公开文章提 Gamma。

### 3.4 《爆彩童话》(2017)

- 百度百科/17173 新游:**广州悦岩居**;
- `libShellClient.so` 含 Gamma 符号;
- `assets/etc/gui`、`loading_0.tex`、`bc_jieya.tex` 与粉刷匠同源;
- 没有公开文章提 Gamma。

### 3.5 《贪吃蛇乐园》(2016 旧包)

- 本地样本 `贪吃蛇乐园-200.0.0-官网包`:
  - `media.inf` = `yyjandroid`(悦岩居渠道);
  - `libShellClient.so` 含 Gamma 符号;
  - `etc/loading_0.tex` 与爆彩/粉刷匠相同。
- **注意**:现在应用商店里 2024+ 的《贪吃蛇乐园/贪吃蛇进化论》是
  武汉卧友/武汉微派的产品,和 2016 这个 Gamma 包不是同一款;不能把
  新版的资料当成旧包证据。

### 3.6 《粉刷匠大作战》(2017)

- 开发商:广州妙趣软件(2017-06-13 注册);
- `libShellClient.so` 含 Gamma 符号;
- 第一批包 `1.1.6.6` 直接复用九艺/悦岩居的账号后台:
  - `client_config.xml` 里注释掉
    `Host="game.fsj.joyegame.com" Port="13962"`;
  - `ServerList` 指向 `res.fsj.mqgamer.com/fsj_serverlist.txt`;
  - `AndroidManifest.xml` 含 `com.joyegame.sdk.SDKActivity`、
    `com.joyegame.shellclient.NotificationService`;
- 2017-12 的 `1.1.24` 起改用盛大 GHome/GamePlus
  (`com.snda.ghome.sdk.GHomeApplication`、
  `com.shandagames.gameplus.*`),但 joyegame 通知服务一直保留到
  `1.3.0.1`;
- `media.inf` 从 `gw9e` 到 `snda`;
- 没有公开 Gamma 文章;所有引擎信息来自本地逆向。

### 3.7 《全民猎妖》(2015) — 悦岩居 × 37wan 合作项目

- 公开资料:
  - 百度百科写“37 游戏(广州三七网络科技有限公司)自主研发”;
  - 2015 年上线,3D 玄幻无锁定动作手游。
- 本地包:
  - `assets/etc/gac_config.xml`:`<Script>as3</Script>`、`<SWF Path="bin/release/">`;
  - `assets/etc/media.inf`:`Code = 37wan`;
  - `libShellClient.so` 6,892,924 B,含 `Gamma`、`GammaKernel`、
    `CGameAppClient`、`DeltaXCode` 字符串;
  - `gui/cfg/*.gui` 内出现 `webguyu.chat.ui.RichWndHandleLink`,即古域
    AS3 壳的 `webguyu.*` 命名空间;
  - 资源结构与雷霆/粉刷匠同源(`fx/tex/textures`、`etc/loading_*` 等)。
- 结论:
  - **代码层面是 Gamma 运行时**;
  - 按合作开发关系,它是悦岩居系项目,而不是 37 独立自研;
  - 公开宣传没有 Gamma,公开归属只写 37,容易误判成“第三方独立使用”。

## 4. 没有证据的产品

以下常被搜索带到,但没有 Gamma 证据,不应列入:

| 产品 | 原因 |
|---|---|
| 《剑仙》 | 搜狐畅游 2D 仙侠,公开资料未提 Gamma;与《古域》只是同发行商 |
| 《命运歌姬》 | 犀牛互动研发、盛趣/咸鱼发行;只是盛大(盛趣)指定的运营“继承”,和粉刷匠开发者、Gamma 引擎**没有任何关系** |
| 《鹿鼎记》《天龙八部》 | 畅游自研/其他引擎;与 Gamma 无关 |
| 《Dragon Shooter: MonkeyKing》 | 北京九艺圆明(与广州九艺不是同一实体) |
| 各类“Gamma 引擎”汽车/向量库/AI 产品 | 同名噪声 |

## 5. 公司关系图(仅公开信息)

```text
广州第九艺术 / 九艺(2007-11)
  ├─ 古域(2011, PC)
  └─ 古域2(2016, PC)

广州悦岩居(原广州九艺,2007 年口径)
  ├─ 全民猎妖(2015)      × 37wan / 三七互娱
  ├─ 雷霆射击(2016)      × 范特西
  ├─ 爆彩童话(2016/2017)
  └─ 贪吃蛇乐园(2016 旧包)

广州妙趣(2017-06-13;2017 认缴大头赵青)
  └─ 粉刷匠大作战(2017-2018)
        ↓ 2018-05-18 触手系 100%
     触手-广州游戏工作室

红点游戏(2020-01 接手古域2;2021-05 注销)
  └─ 古域2 运营

盛大 / 盛趣
  └─ 命运歌姬(2019)      ← 仅运营“继承”,与 Gamma 无关
```

> “原广州九艺”来自搜狐/游戏陀螺 2016 年对悦岩居的介绍
> (<https://www.sohu.com/a/106221516_204728>);同文把
> 全民猎妖、雷霆射击、爆彩童话都列为悦岩居自家手游。
> 这条比“开发商”字段更能解释为什么这些项目的引擎/资源/账号后台
> 高度同源。
>
> 赵青同时是九艺/悦岩居的法定代表人/股东/高管,妙趣 2017 年认缴
> 大头也是赵青(2018-05-18 才换成触手系);所以“公司”边界不能按
> 工商名硬切。详细时间线见 [`lineage.md`](lineage.md)。

## 6. 待确认

1. 雷霆/全民的“悦岩居 × 范特西/37wan”合作中,引擎/客户端/服务端
   各由哪一方负责,公开资料没有写清;
2. 古域工作室在 2024-04-24 重编译《古域2》时,源码来自九艺/悦岩居
   原始仓库、个人留存还是反编译重建(客户端本身已确认是 Gamma);
3. 九艺/悦岩居是否曾把 Gamma 授权给第四方(公开网络无记录);
4. `GammaKernel` 是否为引擎内部模块名/代码布局名,而非产品名
   (按你的说明,目前不应作为正式名称使用)。
