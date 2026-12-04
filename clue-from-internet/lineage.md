# Gamma 系公司与运营沿革

> 调研日期:2026-12-03
> 记录范围:九艺/悦岩居/妙趣/触手/红点,以及 joyegame 账号后台在
> 《古域2》《粉刷匠大作战》之间的延续。
> 证据分三级:**【网页】** 公开可访问页面;**【客户端】** 本地样本可复现;
> **【用户】** 用户提供的截图/口述,尚未独立核实。

## 1. 一条线

```text
2007-11  广州第九艺术网络科技(九艺)
           └─ 古域(2011,PC,Gamma/微克)

         广州悦岩居(原广州九艺,2007 年口径)
           ├─ 古域2(2016,PC,Gamma)
           ├─ 全民猎妖(2015,Android,Gamma)   × 37wan
           ├─ 雷霆射击(2016,Android,Gamma)   × 范特西
           ├─ 爆彩童话(2016/2017,Android,Gamma)
           └─ 贪吃蛇乐园(2016 旧包,Gamma)

2017-06  广州妙趣软件(2017-06-13 注册)
           └─ 粉刷匠大作战(2017-2018,Android,Gamma)

2018-05  触手互娱控股妙趣,人员大改
2019-05  粉刷匠停运
2019/20  红点游戏接手《古域2》运营
2021-05  红点游戏公司注销
2024-04  古域2 客户端整包重编译
2026     古域2 新站点(guyu.host / guyu.games),主体未署名
```

关键点:**这不是“多个公司各自用了 Gamma”,而是同一批人/同一套
客户端与账号后台,换了几次公司壳和发行方。**

## 2. 九艺 → 悦岩居

### 2.1 九艺

【网页】巴哈姆特 2011-03-25:

> 广州第九艺术网络科技有限公司成立于 2007 年 11 月,总部位于广州。
> 公司现有人数 50 余人,目前仅有一款……《古域 Online》。

同文写《古域》是“第九艺术独家开发之专门优化的「Gamma(微克)」引擎”。
执行长为赵青。

### 2.2 悦岩居 = 原九艺

【网页】搜狐/游戏陀螺 2016-07-16《GAME SHOW 454 期》:

> 广州悦岩居(原广州九艺)成立于 2007 年,核心成员来自于金山西山居,
> 网易方舟工作室。公司经历过端游、页游、手游开发。
>
> 端游:剑侠情缘系列、大唐豪侠系列、古域
> 页游:封神无双、大明无双
> 手游:全民猎妖、雷霆射击、爆彩童话

<https://www.sohu.com/a/106221516_204728>

这条比任何“公开归属”都直接:

- 悦岩居自己把 **全民猎妖、雷霆射击、爆彩童话** 列为自家手游;
- 全民猎妖的 37 游戏、雷霆射击的上海范特西,是发行/合作方,
  不是“从零自研 Gamma”的第三方;
- 古域与这些手游是同一条产品线,不是授权给外部公司。

> 悦岩居这里沿用的是九艺的 2007 年成立口径。赵青同时是
> 广州悦岩居软件有限公司、广州第九艺术网络科技有限公司的
> 法定代表人/股东/高管(爱企查);所以两家更像同一团队的两个承接主体。
> 为什么在九艺之外又设悦岩居,公开资料没有解释,目前只能确认
> 人、代码和 joyegame 后台是连续的。

> 公开页面的“开发商”字段经常只写发行方或只写研发方,不能单独当
> 引擎归属证据。

## 3. 古域2 客户端:Win32 Gamma 的实物

【客户端】目录:`D:\game\guyu2\bin\release`

```text
GammaAudio.dll      GammaCommon2.dll   GammaEffect.dll
GammaGraphic.dll    GammaGUI.dll       GammaMp3.dll
GammaNetwork.dll    PatcherRes.dll

ShellClient.exe     Patcher.exe        Launch.exe
BugCommit.exe       DumpClient.dll
```

### 3.1 版本资源:两套公司名

| 文件 | CompanyName | 说明 | FileVersion |
|---|---|---|---|
| `ShellClient.exe` | 广州悦岩居软件有限公司 | 产品名《古域》 | 0.8.5.0 |
| `Patcher.exe` | 广州悦岩居软件有限公司 | 游戏启动器 | 1.0.0.2 |
| `Launch.exe` | 广州悦岩居软件有限公司 | Launch Application | 1.0.0.1 |
| `BugCommit.exe` | 广州悦岩居软件有限公司 | 原文件名 `GuyuBugCommit.exe` | 1.0.0.1 |
| `GammaCommon2.dll` | 广州第九艺术网络科技有限公司 | GammaCom Library | 1.0.0.1 |
| `GammaGraphic.dll` | 广州第九艺术网络科技有限公司 | GammaGra Library | 1.0.0.1 |
| `GammaGUI.dll` | 广州第九艺术网络科技有限公司 | GammaGUI Library | 1.0.0.1 |
| `GammaAudio.dll` | 广州第九艺术网络科技有限公司 | GammaAud Library | 1.0.0.1 |
| `GammaNetwork.dll` | 广州第九艺术网络科技有限公司 | GammaNet Library | 1.0.0.1 |
| `GammaEffect.dll` | 广州第九艺术网络科技有限公司 | GammaEff Library | 1.0.0.1 |
| `PatcherRes.dll` | 广州第九艺术网络科技有限公司 | PatcherR | 1.0.0.1 |

两组 Copyright 都写 `Copyright (C) 2010`。外壳/启动器挂悦岩居,
Gamma 运行库挂第九艺术。这**不一定**是“九艺写引擎、悦岩居写 Shell”
的分工;更可能只是两套工程的版本资源没有统一更新。赵青同时是两家
公司的法定代表人/股东/高管,两家本来就是一套人马的两个壳。

### 3.2 2010 是版权年,不是编译年

【客户端】PE `TimeDateStamp`(UTC):

```text
GammaCommon2.dll   2024-04-24 09:25:06
GammaGraphic.dll   2024-04-24 09:25:20
GammaGUI.dll       2024-04-24 09:25:28
GammaAudio.dll     2024-04-24 09:25:42
GammaEffect.dll    2024-04-24 09:25:51
GammaNetwork.dll   2024-04-24 09:25:36
ShellClient.exe    2024-04-24 09:38:17
Patcher.exe        2024-04-24 09:38:43
Launch.exe         2024-04-24 09:38:36
BugCommit.exe      2024-04-24 09:40:04
```

对照 `msvcr80.dll`(2006)、`d3dx9_27.dll`(2005)可知这不是链接器
时间戳残留:整条 Gamma + Shell 栈的 PE 时间都落在 2024-04-24 的
十几分钟内,通常意味着这一天做过一次整包重编译/重链接。
但版本资源仍保留 2010 版权年和旧公司名。

【用户】这次重编译发生在红点游戏之后的“古域工作室”运营期。
古域2 官群里 2019 年发布“迁移到红点”公告的成员,和现在仍在发
例行活动公告的成员是同一人;也就是说,2024 年仍有能拿到这套源码的人
在维护它,不是外部随便找了个旧安装包重新打包。

`ShellClient.exe` 的 PDB 路径是:

```text
d:\guyu\src\bin\releasedll\ShellClient.pdb
```

内部工程名就是 `guyu`,不是 `guyu2`;也就是说《古域2》复用的仍是
同一套 `ShellClient`/`Patcher` 工程,而不是另起一个 `guyu2` 工程。

### 3.3 启动器与版本

【客户端】`Patcher.exe` 字符串:

```text
古域Online
Joyegame_guyu
Joyegame_guyu_select_server
```

用户看到的启动器标题“古域online”即来自这里。

【客户端】`Launch.inf`:

```ini
PAGE       = http://gy2.joyegame.com/patchs/launcher.shtml
SERVERLIST = http://gy2.joyegame.com/patchs/serverlist.txt
PATCH      = http://gy2.joyegame.com/patchs/patch.inf
```

【客户端】`version.inf` = `0.9.12.32`;本地 `patch/` 有
`gycs-0.9.12.31-0.9.12.32.gmz`(230 B)。服务端 `patch.inf` 共 162 个
补丁,最后一项也是 `0.9.12.32`。

`FR_info.cfg` 的 `MediaCode = gy`;`etc/gac_config.xml` 与手游的
`gac_config.xml`/`client_config.xml` 是同一套字段
(`ReadPackFirst`、`GUIResPath`、`SearchPathProgrammer` 等)。

### 3.4 服务器表

【客户端】`patch/serverlist.txt`:

```text
SERVER_BEGIN
一区,燃情岁月,0,11,1,1,0,古域2火爆开启
电信-测试区,上古神登,0,12,4,0,0,删档测试
SERVER_END

LOGIN_BEGIN
11,103.39.67.18:2660
12,103.236.55.124:2760
LOGIN_END

MIBAODH_BEGIN
027-83910912,wh,20.0000
MIBAODH_END
```

### 3.5 2026 年的官网/下载

【网页】2026-12-03 抓取:

- `https://gy2.joyegame.com/` 仍返回 200,标题
  “古域2-古域2官网-最新国战网游-穿越PK新游”;
- 下载页标注客户端 `guyu-0.9.10.15.exe`、452 MB、
  补丁版本 `0.9.12.31`、更新日期 2025-06-25;
- 下载直链在 `d.guyu.games`,页面图标/资源在 `res.guyu.host`;
  `guyu.games` 根域本身不提供站点(用户确认),不能拿根域打不开
  判断服务不存在;实际用的是 `d.guyu.games` 和 `guyu.host`;
- 联系邮箱 `admin@guyu.host`,客服 `027-83910912`;
- 页脚只写“© 2026 古域2……本站内容仅用于游戏资料展示”,
  **没有公司名**;
- `https://gy2.joyegame.com/patchs/serverlist.txt` 与本地一致,
  `patch.inf` 仍到 `0.9.12.32`。

所以域名仍是 `joyegame.com`,但实际资源/下载已经转到
`guyu.games` / `guyu.host`;公开页面无法确认运营主体。

## 4. joyegame 账号后台:从古域到粉刷匠

### 4.1 粉刷匠的第一批包

【客户端】`旧版本/粉刷匠-1.1.6.6-一测`(APK 名 `[170727]`,2017-07-27):

`assets/etc/client_config.xml`:

```xml
<!--GameServer Name="粉刷匠测服" Host="game.fsj.joyegame.com" Port="13962" /-->
<ServerList File="http://res.fsj.mqgamer.com/fsj_serverlist.txt" />
```

即:测试服直连 `game.fsj.joyegame.com:13962` 的硬编码被注释掉,
改用 `res.fsj.mqgamer.com` 的服务器列表。`joyegame` 是九艺/悦岩居的
账号/登录后台,`mqgamer.com` 是妙趣的 CDN。

> 【用户】`mqgamer.com` 在 2019-08 左右过期,之后被无关机构抢注、
> 几经易手,2026-07 起在用户手里。所以现在不要把
> `res.fsj.mqgamer.com` 当成妙趣仍在运营的证据;它只能证明
> 2017 年妙趣用的是这个域名。

同包 `AndroidManifest.xml`(二进制里的 UTF-16 字符串):

```text
com.mqgamer.fenshuajiang.gw9e
com.mqgamer.fenshuajiang.gw9e.GameClientActivity
com.joyegame.sdk.SDKActivity
com.joyegame.shellclient.NotificationService
com.joyegame.shellclient.NotificationBootReceiver
```

`1.1.6.8`、`1.1.6.10` 的 `client_config.xml` 仍然保留同一行注释。

### 4.2 2017-12 换盛大 SDK

> 这里只记录包内 SDK/支付证据,不再展开盛大侧的公司关系。

【客户端】`1.1.24`(目录名 `[171208]`,2017-12-08)开始:

```text
res/drawable-hdpi-v4/gl_logo_snda.png
res/drawable-hdpi-v4/gl_loading_icon_snda.png
```

`AndroidManifest.xml` 新增:

```text
com.snda.gsk.TouchMatrixActivity
com.snda.ghome.sdk.GHomeApplication
com.shandagames.gameplus.impl.PayActivity
com.shandagames.gameplus.impl.ThirdTicketLoginActivity
com.mqgamer.fenshuajiang.ghome.GameClientActivity
```

但 `com.joyegame.shellclient.NotificationService` /
`NotificationBootReceiver` 仍在。

【客户端】`1.3.0.1`(2018-02-01 公测官网包)继续叠加:

```text
com.snda.gsk.TouchMatrixActivity
com.snda.ghome.sdk.GHomeApplication
com.shandagames.gameplus.pay.PayActivity
com.shandagames.bop.wxapi.WXEntryActivity
com.shandagames.bop.wxapi.WXPayEntryActivity
```

同时仍保留 `com.joyegame.shellclient.NotificationService`,以及
`res/xml/joyegame_cache_paths.xml`(FileProvider 路径,指向
`GameClient.apk`)。APK 里仍有 `MQGAMER.RSA` 签名块,包名仍是
`com.mqgamer.*`。

结论:**2017-07 是 joyegame 账号 SDK,2017-12 起叠加盛大 GHome/
GamePlus 支付与登录,但 joyegame 的通知/壳代码一直没有删除。**

### 4.3 2025 年的 joyegame 反馈页

【用户】2025 年 `joyegame.com` 问题反馈区的“游戏”下拉框仍列出:

```text
古域2
QMLY
MengXiangSanGuo
YinnLTSJ
LTSJ
TanChiShe
BaoCai
FenShuaJiang
```

这说明 joyegame 后台长期把古域2、粉刷匠(FenShuaJiang)、爆彩(BaoCai)、
贪吃蛇(TanChiShe)、雷霆(LTSJ)、全民猎妖(QMLY)等项目挂在同一个账号/客服体系下。
`MengXiangSanGuo`、`YinnLTSJ` 的具体项目名待确认。

【用户】2026 年古域2 站点翻新后,粉刷匠、爆彩童话等遗留 joyegame
账号 SDK 已无法连接 joyegame 服务器。

## 5. 妙趣与粉刷匠

### 5.1 时间线

| 时间 | 事件 | 来源 |
|---|---|---|
| 2017-06-06 | 已知最早的粉刷匠视频元数据 | 【用户】 |
| 2017-06-13 | 广州妙趣软件有限公司注册,法定代表人曹建根 | 【网页】百度百科/企查查 |
| 2017-06 起 | 认缴出资额的大头是赵青 | 【用户/爱企查】 |
| 2017-07-27 | `1.1.6.6` 一测包 | 【客户端】APK 文件名 |
| 2017-12-08 | `1.1.24` 加盛大 SDK/Logo | 【客户端】 |
| 2017-12-25 | 圣诞欢乐首测 | 【网页】游民星空 |
| 2018-02-07 | 全平台不删档/公测 | 【网页】4399/17173 |
| 2018-05-18 | 触手系取得妙趣 100%(赵青的认缴份额被替换),人员重大变动 | 【用户/爱企查】 |
| 2019-05-28 | 粉刷匠停运 | 【网页】B 站停服回顾 |

妙趣注册(2017-06-13)与最早视频(2017-06-06)只差几天,项目很可能在
公司注册前就已启动;第一批包直接复用九艺/悦岩居的 joyegame
登录与 `mqgamer.com` CDN,不是从零搭的独立后端。

赵青在妙趣 2017 年认缴出资额里占大头,2018-05-18 触手系拿到 100%;
这比“妙趣是独立创业公司”更符合包内的 joyegame 账号/服务器复用。
妙趣的法定代表人仍是曹建根,赵青是出资/实控层面的人。

### 5.2 “绝不氪金”

【用户】2017 年粉刷匠策划朱柳:

> 做这款游戏的核心人员是从氪金游大厂(脑补)叛逃出来的几个老男孩。
> ……“不氪金,纯好玩,用户第一位”,这是我们的理念……

17173 2018-02-25 的评测也复述了同一句:

> “玩法开脑洞,娱乐全大众,有钱捧个人场,没钱也捧个人场……”

【用户】提供的《古域2》官群公告截图里,公告栏是
“7 月消费榜 / 6 月消费榜 / 5 月消费榜 / 4 月消费榜”,活动也以充值
返利为主。这里只是交代粉刷匠/`mqgamer.com` 的背景:同一批人、
同一套后台在不同项目上的运营方式,不做“打脸”判断。

【网页】知乎回答转述朱柳 2019-07 的说法:“游戏做得不好,没人肯充值。”

> 用户提出的问题:难道“第九艺术”等等就是粉刷匠策划提到的
> “氪金游大厂”吗?

这个读法有道理,但要分两层:

1. **资金/引擎/后台层面**:妙趣确实是九艺/悦岩居圈子的延续——赵青是
   妙趣 2017 年认缴大头,粉刷匠直接用 `joyegame` 账号与 `mqgamer.com`
   CDN,引擎也是 Gamma。说“核心人员从九艺/悦岩居的氪金 MMO 业务出来”
   完全说得通。
2. **“大厂”字面层面**:九艺 2011 年只有 50 余人,悦岩居也不是腾讯/
   网易那种大厂。朱柳原话是“氪金游大厂(脑补)”,更像一个不点名的
   调侃;也可能指核心成员此前待过的金山/网易/搜狐畅游(2016 年
   悦岩居介绍里提到金山西山居、网易方舟)。

目前能确认的是第 1 层的资金/代码/后台关系;朱柳个人的履历没有公开
资料,不能把“大厂”直接坐实成第九艺术。更稳妥的写法是:
**“氪金游”指的是九艺/悦岩居这条 MMO/手游产品线,“大厂”是修辞。**

### 5.3 2023 年的复盘

【用户】朱柳(知乎 @踏月偷心)在相关回答评论:

> 是在下做的了,哈哈哈,当年从氪金网游开发转向轻度游戏开发,
> 三四年做下来,越做越穷,最后还是可耻的回到了氪金网游的开发道路上了。
> 理想很丰满,现实里还是要供房买车家用养娃吖
>
> 其实也是当时太年轻,只有做好玩游戏的想法,后来才发现自己对游戏的
> 理解还是太浅薄了。一个真的能做出来的游戏,不考虑商业模式,
> 最后肯定是暴毙的。

### 5.4 触手与“杭州触手-广州游戏工作室”

【用户】猿急送兼职页:

```text
公司信息:杭州触手-广州游戏工作室
所在区域:广州 天河
技术能力:C++、Lua、独立 C++ 游戏引擎、H5 引擎、Android/iOS 支付登录 SDK
项目经验:爆彩童话(SDK/后台)、粉刷匠大作战(游戏逻辑主程序、SDK 和后续支持)
```

这与“2018-05 触手控股妙趣、人员重大变动”对得上:妙趣团队在
2018 年后成为触手体系下的广州工作室,同时接触爆彩童话与粉刷匠。

## 6. 古域2 的运营线

| 时间 | 事件 | 来源 |
|---|---|---|
| 2016-05-31 | 《古域2》新马版停运 | 【网页】Facebook |
| 2016-08-12 | 国服留档内测 | 【网页】网游排行榜 |
| 2019-07 | 朱柳称在红点游戏 | 【用户】 |
| 2019 年底 | 官群公告:2020-01-01 切换红点游戏,开微信支付、临时关支付宝 | 【用户】截图 |
| 2021-05-12 | 红点游戏公司注销 | 【用户】 |
| 2019 年底至今 | 发布“迁移红点”公告的群成员仍在发例行活动公告 | 【用户】 |
| 2024-04-24 | 客户端整包重编译(古域工作室运营期) | 【客户端】PE 时间戳 +【用户】 |
| 2025-06-25 | 当前安装包 `guyu-0.9.10.15.exe` 更新日期 | 【网页】下载页 |
| 2026 | 站点翻新,`guyu.host`/`guyu.games` | 【网页】 |

“古域”商标和软著转到红点游戏名下是【用户】提供的信息;公开网络
目前只能确认 2026 站点没有公司署名。2026 年的官网翻新基本是
AI 辅助完成,其中几段介绍文本是 AI 生成的模板,不能当作官方技术描述。

【用户/爱企查】广州红点游戏有限公司的法人/股东里没有赵青;所以
“红点”更像是 2020 年接手的运营主体,而不是九艺/悦岩居原班研发主体。
古域工作室延续的是运营/客服/公告,不等于原研发团队;2024 年能重编译
客户端,说明至少有人拿到了源码或可构建的工程,但组织归属仍未确认。

## 7. 结论

1. **古域2 是已知唯一的 Win32 Gamma 成品客户端**;它的 `bin/release`
   就是一套完整的 Gamma 运行库 + ShellClient + Patcher。
2. **Gamma 的代码/工程至少活到 2024-04-24**:红点之后的古域工作室
   运营期重编译了整条栈,版本资源仍写 2010/九艺/悦岩居。源码来源
   仍未确认,但维护者与 2019 年“迁移红点”公告是同一批人。
3. **妙趣不是“另一个引擎用户”**:粉刷匠第一批包直接用
   `game.fsj.joyegame.com:13962`、`res.fsj.mqgamer.com`、
   `com.joyegame.sdk.SDKActivity`;2017-12 才叠加盛大 SDK。
4. **悦岩居自己把全民猎妖/雷霆射击/爆彩童话列为自家产品**,
   37wan/范特西是发行/合作方;“37 自研 Gamma”是公开页面的误读。
5. **红点/古域工作室的当前主体不明**;2026 站点、`guyu.games`、
   `guyu.host` 与 `027-83910912` 是现有可追踪的运营痕迹。
6. **公司边界不能按工商名理解**:赵青同时是九艺/悦岩居的
   法定代表人/股东/高管;妙趣 2017 年认缴大头也是赵青,2018-05-18
   才被触手系替换。`mqgamer.com` 是妙趣自己的域名,2019-08 后已
   不属于妙趣。

## 8. 待核实

1. 古域工作室手里的源码来自哪里(九艺/悦岩居原始仓库、个人留存,
   还是反编译重建);
2. 红点游戏的公司全称、注销记录,以及“古域”商标/软著的转让链;
3. 触手系 2018-05-18 取得 100% 的具体主体、对价与后续安排;
4. 九艺为什么在原有主体之外又设“悦岩居”,两者的工商/资产关系;
5. `MengXiangSanGuo`、`YinnLTSJ` 分别对应哪些项目;
6. 2024 重编译相对 2016 年客户端改了什么(目前只看到版本号到
   `0.9.12.32`,核心逻辑未见大改)。
