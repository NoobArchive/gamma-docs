# 未使用资产 / 旧作残留

粉刷匠大作战的包里有不少“没有接进 1.3.3.4.7 运行时”的文件。本文先给出
**v1.3.3.4.7(`gx_dump`)** 的静态可达性分析,再把“本作未使用”和
“旧作残留”分开:

- **本作未使用**:在 1.3.3.4.7 的脚本/配置/UI/EFT/AMS/ANS/MTR/native
  里没有引用链。它可能是旧资源,也可能是 1.3.x 新做但没接入的半成品。
- **旧作残留**:不仅能证明本作未使用,还能在更早的粉刷匠版本或
  《雷霆射击》《全民猎妖》等项目里找到同哈希文件,说明它是继承来的。

> 结论先行:2588 个文件中有 **640 个** 没有被
> `etc/config/Lua/GUI/EFT/AMS/ANS/MTR` 或 native 硬编码路径引用,
> 合计 **16.86 MB(约 11.8%)**。
> 其中 326 个最早能对上 1.1.16.1,288 个只在最终包,
> 26 个来自雷霆/全民/贪吃蛇。
>
> 完整清单:`_agent-sandbox/leftover_analysis/unreachable.csv`
> (路径、字节数、最早来源、同哈希匹配数)。

## 1. 方法

### 1.1 引用边

用 DeltaXUtils 的解析器建立资源图:

| 来源 | 引用内容 |
|---|---|
| `.gui` | `deps.tex`、树里的 `s25` 音效、`more` 特效、`s16/s17/s24` 等字符串 |
| `.eft` | `deps` 的 `tex/ams/ans/sound`,以及 prop/unit 里的路径字符串 |
| `.ams` | `CCommonFileHead.deps`(`tex/mtr/eft/ams/ans`) |
| `.ans` | 尾部 clip 表;ANF 实际文件名是 `<ans_stem>_<clip>.anf` |
| `.mtr` | 依赖的 shader/贴图 |
| `.lua/.txt/.xml/.inf/.json` | 路径字面量、`require "模块"` |
| `libShellClient.so` / `libAndroidBoot.so` | 硬编码的 `gui/cfg/*.gui`、`fx/cfg/*.eft`、`music/*.mp3` 等 |

### 1.2 根节点

以下视为“运行时一定会加载/已经加载”:

- `etc/**`,但 **排除 `etc/loading_*.tex`**:
  粉刷匠的加载画面走 `etc/gui/cfg/jieya1.gui` + `etc/gui/tex/bc_jieya.tex`,
  `etc/loading_*` 在 1.3.3.4.7 里没有引用(雷霆/全民才直接用这些图);
- `config/**`(引擎按目录加载的表);
- `misc/**/*.lua`(保守起见,所有脚本都算根);
- native 硬编码路径直接指向的文件。

从根节点沿引用边做传递闭包;**不可达**的文件才进入候选清单。

### 1.3 已知误差

- 只做静态字符串/结构解析。服务端下发、Lua 运行时拼接的名字
  (例如 `"gui/cfg/"..szName`)不会形成边,可能把实际在用的文件误判为不可达;
- `#c(...)` 超链接、聊天内容里的资源名不会加载文件,未计入;
- `filelist` 只说明“随包发布”,不说明“被引用”;
- `etc/submit_data_config.json` 是盛大 SDK 的埋点配置,不是遗留资源;
- `.vs/`、`obj/`、`.luaproj` 是工程文件,不是游戏资源。

因此下面的“高置信组”都另外做过文件名/近邻搜索;完整 CSV 里的长尾
需要按同样方法复核。

## 2. 总览

| 目录 | 不可达数 | 大小 |
|---|---:|---:|
| `fx/tex` | 209 | 11.95 MB |
| `role/tex` | 33 | 1.54 MB |
| `role/ani` | 132 | 1.00 MB |
| `fx/cfg` | 139 | 0.63 MB |
| `misc`(工程文件) | 5 | 0.67 MB |
| `gui/cfg` | 24 | 0.30 MB |
| `role/mod` | 17 | 0.24 MB |
| `fx/mod` | 29 | 0.08 MB |
| `fx/ani` | 32 | 0.07 MB |
| `gui/tex` | 1 | 0.06 MB |
| `etc`(仅 `loading_*.tex`) | 5 | 0.18 MB |
| `map/colour` | 1 | 0.05 MB |
| `sound` | 3 | 0.08 MB |
| `mat` | 9 | <0.01 MB |
| `role/dress` | 1 | <0.01 MB |
| **合计** | **640** | **16.86 MB** |

按最早来源:

| 来源 | 数量 | 说明 |
|---|---:|---|
| `fsj_1116` | 326 | 最早能对上 1.1.16.1 全量解包 |
| `only-gx` | 288 | 1.1.16.1/1.2.3/1.3.0.1/雷霆/全民都没有同哈希 |
| `leiting` | 16 | 雷霆射击 |
| `quanying` | 9 | 全民猎妖(含 4 个 `loading_*.tex`) |
| `snake` | 1 | 贪吃蛇乐园(`etc/loading_0.tex`) |

> “only-gx”不等于“1.3.3 新增”:1.3.2 是 Lite 包,没有资源包;
> 1.3.1 没有样本。它只表示“在我们掌握的全量解包里第一次出现是 1.3.3.4.7”。

## 3. 高置信未使用组

### 3.1 旧皮肤模型(`role/mod/*_a`,14 个)

`docs/features/skins.md` 已经列出 14 个“有 `.ams` 但未登记在
`equip.txt`/`fusion.txt`”的模型:

```text
p_004_a, p_007, p_012, p_015_a, p_022_a, p_023_a, p_024_a, p_025_a,
p_034, p_035, p_036, p_037, p_039, p_046
```

它们对应的 `role/ani/*.ans`、`*_*.anf`、`role/tex/*_t0*.tex` 也大多不可达。
这是 1.1.x 皮肤改版后的旧模型;`p_004_a` 等 `_a` 变体在
`male.eqp`(本身也是遗留)里都没有登记,正式表只引用 `p_004`。

最直观的一组:

```text
role/mod/p_024_a.ams   50,964 B
role/mod/p_025_a.ams   45,680 B
role/mod/p_022_a.ams   31,446 B
role/mod/p_023_a.ams   15,048 B
role/mod/p_004_a.ams   14,140 B
role/mod/p_015_a.ams   13,566 B
```

### 3.2 旧段位特效(`dw_*` / `dws_*` / `dwj_*`)

新段位界面用 `fx/cfg/duanwei_*.eft`(`CWndNewLadderSeason.lua`),
旧的 `dw_*`、`dws_*`、`dwj_*` 是上一套段位展示:

```text
dw_baijin/dashi/chuanshuo/huangjin/qingtong/wangzhe/zuanshi...
dws_1/2/3, dws_baijin/baiyin/...
dwj_1/2/3, dwj_baijin/baiyin/...
dw_xx001, dw_xx_loop, dw_shuzi_a
```

合计 36 个 `.eft` + 对应 `dwg_*`/`dwj_*` 贴图,绝大多数最早出现在
1.1.16.1;新代码不再引用。它们不是“未加载的备用皮肤”,而是被
`duanwei_*` 替换掉的旧 UI 特效。

### 3.3 旧宝箱/连杀/节奏提示

```text
fx/cfg/baoxiang.eft / baoxiang_bao.eft / baoxiang_loop.eft
fx/cfg/baoxiang_daijiesuo.eft / baoxiang_jiesuo.eft / baoxiang_kaiqi.eft
fx/cfg/baoxiang_jyhq_zi.eft / baoxiang_wupin1.eft
fx/cfg/benpao_11.eft
fx/cfg/chaoshen.eft / shenyiban.eft / shibukedang.eft
fx/cfg/shuangsha.eft / sansha.eft / sisha.eft / wusha.eft
fx/cfg/jiezouxian*.eft
```

对应的 `fx/tex/baoxiang*.tex`、`chaoshen.tex`、`shenyiban2.tex`、
`jiezouxian1..4.tex` 也一起不可达。新的宝箱/连杀走
`baoxiang_jyhq*`、`jisha.eft`、`lianji.eft` 等仍在引用的资源。

### 3.4 旧节奏皮肤/音符贴图

```text
fx/tex/new_note_01.tex      524,422 B
fx/tex/new_note_01a.tex   1,048,710 B
fx/tex/new_note_05_a.tex
fx/tex/jiezouxian.tex / jiezouxian01.tex
fx/tex/jiezouxian1..4.tex   各 262,269 B
```

`new_note_01*` 是旧音符皮肤;当前音符/判定线使用
`fx/cfg/jiezouqi_g.eft`、`fx/tex/jiezouqi_g.tex` 等仍在引用的资源。
`jiezouxian1..4` 是旧判定线贴图。

### 3.5 旧检查更新/加载图

```text
fx/tex/show01.tex   1,398,192 B
fx/tex/show02.tex     349,612 B
fx/tex/show03.tex     349,612 B
```

`show01..03.eft` 与贴图互相引用,但没有任何 GUI/Lua/native 引用这组
`.eft`;它们不是 `etc/loading_*.tex` 或 `logo0.jpg`。这是 1.3.x 新增、
但最终没有接入更新画面的候选图。

### 3.6 旧好友/登录/比赛界面(24 个 `.gui`)

以下 `.gui` 在 Lua、配置和 native 字符串里都没有完整路径引用
(只做过名字子串检查,排除“`_item` 是 `_item2` 的子串”这类误报):

```text
aaa_kongjian.gui                 55,517 B   开发/测试界面
fsj_haoyou_guangchang.gui        67,477 B   旧好友广场(只在注释里出现)
fsj_leijidenglu.gui              47,767 B   旧累计登录
fsj_pifu_baoxiangkaiqi2.gui      47,163 B   旧皮肤宝箱开启
fsj_xianjinsai.gui               18,520 B   旧现金赛
fsj_duanweibang_item.gui         12,547 B   旧段位榜行
fsj_duanweibang_item3.gui         4,418 B
fsj_duanweibang_item4.gui         3,695 B
fsj_duanweijiesuan_item.gui       1,334 B
fsj_liaotian_haoyou_xitongitem.gui 10,051 B
fsj_pifu_zhanshi.gui              5,390 B
fsj_pifu_baoxiangkaiqi_item.gui   1,603 B
fsj_huodejinbi.gui                5,011 B
fsj_huodeyinfu.gui                5,011 B
fsj_huodong_item.gui              2,701 B
fsj_qiehuanzhanghao.gui           4,776 B
fsj_quanfufajiang.gui             4,550 B
fsj_quanfufajiang_item.gui        1,076 B
fsj_jiazu_paimingitem.gui         3,779 B
fsj_jinbitishi.gui                3,221 B
fsj_jiazaizhong.gui                 810 B
fsj_jiazaizhongduan.gui           2,690 B
fsj_wifitubiao.gui                2,145 B
fsj_haoyou_xingbieitem.gui        2,062 B
```

其中 `fsj_duanweibang_item.gui` 只被 `fsj_duanweibang_item2.gui` 的
名字子串命中,不是真正引用;当前段位榜用 `_item2`。
`fsj_haoyou_guangchang.gui` 只在 `CWndPropellPlayer.lua` 的注释里出现。

### 3.7 旧特效贴图目录 `fx/tex/textures/`

`fx/tex/textures/` 共 35 个文件,28 个不可达:

- 14 个来自 **雷霆射击**(`ani0059`, `object0122`, `fire_explode_sprite_000_1`,
  `keji2_1`, `rocket_fire_hard_00`, `flare_06`, `lizi_00015`, ...);
- 2 个来自 **全民猎妖**(`light0015`, `4ef99ec3`);
- 12 个从 1.1.16.1 继承。

仍有 7 个被当前 `fx/cfg/zhidingweizhi.eft` 使用:
`arrow01_1`、`glow_00175`、`guangquan1`、`light0079`、`light0082`、
`ward_decal`、`xuanzhong`。所以不能整目录删除。

### 3.8 其他

| 文件 | 说明 |
|---|---|
| `role/dress/male.eqp` | 爆彩时代遗留,运行时未使用;29 个名字与正式 `equip.txt` 不一致,详见 `formats/eqp.md` |
| `etc/loading_0..4.tex` | **本作未使用**;粉刷匠加载画面走 `etc/gui/cfg/jieya1.gui` + `etc/gui/tex/bc_jieya.tex`。雷霆/全民/爆彩/贪吃蛇仍直接使用各自的 `loading_*.tex` |
| `gui/tex/shadow_t01.tex` | 旧阴影贴图,1.1.16.1 起存在 |
| `gui/tex/bc_jieya.tex` / `etc/gui/tex/bc_jieya.tex` | 两份同图,分别服务 `gui/cfg/jieya1.gui` 与 `etc/gui/cfg/jieya1.gui` 两个加载阶段,**不是**遗留 |
| `map/colour/peise.bmp` | `gui/tex/peise.tex` 的源图;运行时只读 `.tex` |
| `sound/boxunlock.mp3` | 旧开箱音效;当前开箱用 `sound/...` 其他文件 |
| `sound/jiji0.mp3` | 旧“激励”音效 |
| `sound/shengduan.mp3` | 旧“升段”音效;新段位用 `duanwei_*` 特效 |
| `mat/alphablend_ccw.mtr` 等 9 个 | 旧材质;当前模型不再引用 |
| `misc/ShellClientLua/.vs/**`、`obj/**`、`*.suo` | Visual Studio/BabeLua 工程缓存,不是游戏资源 |

## 4. 溯源结论

1. **雷霆射击/全民猎妖直系残留**:
   `fx/tex/textures/` 的 16 个旧贴图、`mat/specular.mtr`、
   `mat/lighttrans*.mtr`、`mat/alphablend_ccw*.mtr`、`mat/shui_cp.mtr`。
   这些文件在 1.1.6.6 之前的项目里就有,粉刷匠只是没有删。
   `etc/loading_1..4.tex` 来自全民猎妖、`etc/loading_0.tex` 来自贪吃蛇/爆彩,
   在那些项目里是直接加载的,粉刷匠改用 `etc/gui` 后才失效。
2. **粉刷匠 1.1.x 自身旧内容**:
   326 个文件最早能对上 1.1.16.1 全量解包,包括旧皮肤 `_a` 模型、
   旧段位 `dw_*`、旧宝箱 `baoxiang_*`、旧音符 `new_note_01*`、
   旧好友/登录 GUI。它们在 1.1.19–1.3.0 的迭代中被新资源替换,
   但一直留在包里。
3. **1.3.x 新增但未接入**:
   288 个 `only-gx` 文件,典型是 `show01..03`、`aaa_kongjian.gui`、
   `fsj_xianjinsai.gui`、`p_046` 等。它们不是“上古老图”,而是最终包
   里没有引用链的新/半成品资源。
4. **`male.eqp` 是孤立特例**:
   它连自己的 29 个 `p_*.ams` 引用都不完整(`p_001_02.ams` 已不存在),
   进一步说明它只用于旧版 `CDressingRoom`,不是当前皮肤表。

## 5. 怎么复核/清理

```powershell
# 重新生成引用图(需要 gammaray-py 的 deltaxutils)
python _agent-sandbox\leftover_analysis\scan_refs.py `
  _agent-sandbox\gx_dump `
  _agent-sandbox\leftover_analysis\refs.json `
  V3-1.3.3\native_Gamma\libShellClient.so `
  V3-1.3.3\native_Gamma\libAndroidBoot.so

# 生成不可达清单(含最早来源)
python _agent-sandbox\leftover_analysis\make_report.py
```

清理建议:

- 先删“确定不是运行时”的:`.vs/`、`obj/`、`*.suo`、`map/colour/peise.bmp`;
- 再按组删旧皮肤/旧段位/旧宝箱/旧 GUI,每次用 `filelist` 重建 + 真机
  启动验证;
- 不要只按目录删:`fx/tex/textures/` 仍有 7 个当前特效在用,
  `role/ani` 里也有被 `fx` 引用的共享骨架。

> 动态路径(服务端下发 GUI 名、Lua 拼接)是目前最大的误判来源。
> 如果要做“可安全删除”的最终结论,还需要在真机上跑一轮资源加载日志,
> 把运行时实际打开的路径和本清单取交集。
