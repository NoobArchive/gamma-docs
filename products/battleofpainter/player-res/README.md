# 粉刷匠大作战 `config/resource` 资源表

> 数据源：`V3-1.3.3/out/original/config/resource/*.txt`（1.3.3 现网包，版本号 1.3.3.4.7）。
> 字典：`config/dictionary/*.txt`；其它关联表：`config/music.txt`、`config/rhythm/*.txt`、`config/treasurebox/*.txt`。

本目录的 `.xlsx` 是这些 TSV 的转换结果：`data` 工作表保留原列与原始值，
带字典键的表另有 `decoded` 工作表，在末尾追加 `dName_text` / `dDescription_text` / `dAcquirename_text`。
`resource-all.xlsx` 把 11 张表合并为 11 个原始数据工作表。

## 1. 文件总览

| 文件 | 数据行 | 列数 | 编码 | xlsx | 说明 |
|---|---:|---:|---|---|---|
| `acquire.txt` | 15 | 2 | UTF-16LE BOM | `acquire.xlsx` | 获取途径枚举（decoded: 有） |
| `battleface.txt` | 12 | 15 | UTF-16LE BOM | `battleface.xlsx` | 战斗表情/快捷喊话（decoded: 有） |
| `currency.txt` | 5 | 9 | UTF-16LE BOM | `currency.xlsx` | 货币/资源类型（decoded: 有） |
| `equip.txt` | 34 | 42 | UTF-16LE BOM | `equip.xlsx` | 普通皮肤（装备）（decoded: 有） |
| `equip_skill.txt` | 1 | 8 | UTF-16LE BOM | `equip_skill.xlsx` | 装备/被动技能槽配置（decoded: 无） |
| `fragment.txt` | 59 | 22 | UTF-16LE BOM | `fragment.xlsx` | 皮肤/融合皮肤碎片（decoded: 有） |
| `fusion.txt` | 18 | 50 | UTF-8 BOM | `fusion.xlsx` | 融合皮肤（decoded: 有） |
| `jiezoutishiqi.txt` | 7 | 18 | UTF-16LE BOM | `jiezoutishiqi.xlsx` | 节奏提示器（判定条外观）（decoded: 有） |
| `musicbase.txt` | 54 | 13 | UTF-16LE BOM | `musicbase.xlsx` | 曲目商品基础信息（旧表）（decoded: 有） |
| `skill.txt` | 43 | 49 | UTF-16LE BOM | `skill.xlsx` | 技能定义（主动/被动/绑定版本）（decoded: 有） |
| `treasureboxbase.txt` | 3 | 38 | UTF-16LE BOM | `treasureboxbase.xlsx` | 宝箱基础配置（decoded: 有） |

## 2. 通用字段约定

- 文件为 Tab 分隔的 TSV；除 `fusion.txt` 为 UTF-8 BOM 外，其余均为 UTF-16LE BOM。
- `nID` 是资源 ID；`nType` 是资源大类：
  - `0` 货币、`1` 皮肤、`2` 曲目、`3` 节奏提示器、`4` 战斗表情、`5` 宝箱、`6` 碎片、`7` 技能。
- `dName` / `dDescription` / `dAcquirename` 是字典键（如 `0b040001` → 节奏粉刷匠），
  文本在 `config/dictionary/*.txt`；字典键不是最终显示文本。
- 通用展示/获取字段：`nAcquire` 引用 `acquire.txt` 的 `nAcquireID`；`nPropvalue` 是价值/点数；
  `nIconID` 引用图标配置；`nShow` 是商店/列表展示开关；`nSort` 是排序（`999` 为特殊排序）。
- 效果路径字段（`szEffect*`、`szFx*`、`sEffectFileName`）指向 `fx/cfg/*.eft`；模型/动画字段指向 `role/mod/*.ams`、`role/ani/*.ans`。
- 表中所有字典键在 1.3.3 的 `config/dictionary` 中都有对应条目（未发现缺失键）。

## 3. `acquire.txt` — 获取途径

2 列：`nAcquireID`、`dAcquirename`；被其它资源表的 `nAcquire` 引用。

| nAcquireID | 字典键 | 文本 |
|---:|---|---|
| 1 | `0b010001` | 无限制 |
| 2 | `0b010002` | 购买 |
| 3 | `0b010003` | 碎片合成 |
| 4 | `0b010004` | 限时模式解锁奖励 |
| 5 | `0b010005` | 团战模式解锁奖励 |
| 6 | `0b010006` | 限时对战 |
| 7 | `0b010007` | 团战对战 |
| 8 | `0b010008` | 兑换 |
| 9 | `0b010009` | 赛季奖励 |
| 10 | `0b010010` | 签到 |
| 11 | `0b010011` | 转盘 |
| 12 | `0b010012` | 充值 |
| 13 | `0b010013` | 分享 |
| 14 | `0b010014` | 累计登录天数 |
| 15 | `0b010015` | 开宝箱 |

## 4. `currency.txt` — 货币/资源

9 列：`nID,nType,dName,dDescription,nAcquire,nPropvalue,nIconID,nShow,nSort`；5 种资源（ID 0–4）。

| nID | 名称 | nAcquire | nPropvalue | nIconID | nShow | nSort |
|---:|---|---:|---:|---:|---:|---:|
| 0 | 金币 | 1 | 0.15 | 1001 | 1 | 1 |
| 1 | 音符 | 1 | 15 | 1002 | 1 | 2 |
| 2 | 乐能量 | 15 | 5 | 1003 | 1 | 3 |
| 3 | 钻石 | 12 | 100 | 1004 | 1 | 4 |
| 4 | 赠送钻石 | 15 | 10 | 1005 | 1 | 5 |

- 金币、音符是普通资源；乐能、钻石、赠送钻石对应运营/付费资源。
- 描述文本同样来自字典，例如音符描述指向分享获取。

## 5. `battleface.txt` — 战斗表情/快捷喊话

15 列：`nID,nType,dName,dDescription,nAcquire,nPropvalue,nIconID,nShow,nSort,szEffectFilePath,nKind,nPayType,nPayIndex,nPrice,szSceneEffect`。

- 12 条，全部 `nType=4`、`nIconID=6002`、`nAcquire=2`（购买）、`nPayType=0`、`nPayIndex=1`。
- `szEffectFilePath` 是表情/喊话特效，`szSceneEffect` 是场景内对应特效（通常 `_k` 后缀）。
- `nKind=1/2/3` 与价格档位对应：`1` ↔ `nPrice=60`、`2` ↔ `90`、`3` ↔ `30`（`nPropvalue` 分别为 1200/1500/900）。

| nID | 名称 | nKind | nPrice | nPropvalue | szEffectFilePath | szSceneEffect |
|---:|---|---:|---:|---:|---|---|
| 1 | 你开心就好 | 3 | 30 | 900 | `fx/cfg/bq_wanzitou1.eft` | `fx/cfg/bq_wanzitou1_k.eft` |
| 2 | 看见我手势没 | 2 | 90 | 1500 | `fx/cfg/bq_wanzitou2.eft` | `fx/cfg/bq_wanzitou2_k.eft` |
| 3 | 劳资又来了 | 1 | 60 | 1200 | `fx/cfg/bq_wanzitou3.eft` | `fx/cfg/bq_wanzitou3_k.eft` |
| 4 | 腰好肾好多搞搞 | 1 | 60 | 1200 | `fx/cfg/bq_wanzitou4.eft` | `fx/cfg/bq_wanzitou4_k.eft` |
| 5 | 江湖上没我的对手 | 2 | 90 | 1500 | `fx/cfg/bq_wanzitou5.eft` | `fx/cfg/bq_wanzitou5_k.eft` |
| 6 | 好牛逼，我投翔 | 3 | 30 | 900 | `fx/cfg/bq_xiongmao1.eft` | `fx/cfg/bq_xiongmao1_k.eft` |
| 7 | 劳资马上打屎你 | 3 | 30 | 900 | `fx/cfg/bq_xiongmao2.eft` | `fx/cfg/bq_xiongmao2_k.eft` |
| 8 | 就装逼，来打我啊 | 1 | 60 | 1200 | `fx/cfg/bq_xiongmao3.eft` | `fx/cfg/bq_xiongmao3_k.eft` |
| 9 | 看我关爱的眼神 | 2 | 90 | 1500 | `fx/cfg/bq_xiongmao4.eft` | `fx/cfg/bq_xiongmao4_k.eft` |
| 10 | 我去！这也行？ | 3 | 30 | 900 | `fx/cfg/bq_wanzitou6.eft` | `fx/cfg/bq_wanzitou6_k.eft` |
| 11 | 正义势力登场！ | 1 | 60 | 1200 | `fx/cfg/bq_xiongmao5.eft` | `fx/cfg/bq_xiongmao5_k.eft` |
| 12 | 来啊，快活啊~ | 2 | 90 | 1500 | `fx/cfg/bq_xiongmao6.eft` | `fx/cfg/bq_xiongmao6_k.eft` |

## 6. `equip.txt` — 普通皮肤（装备）

42 列：

```text
nID	nType	dName	dDescription	nAcquire	nPropvalue	nIconID	nShow	nSort	szModel	szAni	nPrice	nGainTime	nSeason	nTargetSeasonStar	nMonth	nPayType	nPayIndex	nFragmentID	nFragmentCount	szMark	nMatrlIndex0	nMatrlIndex1	nMatrlIndex2	nMatrlIndex3	nMatrlIndex4	nMatrlIndex5	nMatrlIndex6	nMatrlIndex7	nMatrlIndex8	nMatrlIndex9	szFx0	szFx1	szFx2	szFx3	szFx4	szFx5	szFx6	szFx7	szFx8	szFx9	nScale
```

- 34 条数据，`nID` 范围 1–35，**缺 26**（对应未登记的 `p_046` 模型）；全部 `nType=1`。
- `dName` / `dDescription` 的后缀与模型编号对应：`p_001` → `0b040001` / `0b050001`。
- `szModel` / `szAni` 指定模型与骨架；`szMark` 是显示用名称（纯文本，不查字典）。
- `nFragmentID` / `nFragmentCount` 指向 `fragment.txt`；但 `nID=1`（默认皮肤）、`23`、`28` 的 `nFragmentID` 在 `fragment.txt` 中无行（1 为默认皮肤，23/28 是直接购买/特殊获取）。
- `nMatrlIndex0..9` 在 1.3.3 全为 `0`；`nScale` 全为 `0.36`；`szFx0..9` 主要是奔跑/状态特效。
- `nShow=0` 的 6 个皮肤：乱棍老法师、音波豆丁、缺爱小龙蛋、内测玩赏家、红烧狮子头、圣诞老人；`nSort=999` 还包括财神驾到（`nShow=1`）。

| nID | 名称 | szModel | nIconID | nShow | nSort | nAcquire | nPropvalue | 碎片 | 支付 |
|---:|---|---|---:|---:|---:|---:|---:|---|---|
| 1 | 节奏粉刷匠 | `role/mod/p_001.ams` | 2001 | 1 | 1 | 14 | 0 | 1×1 | - |
| 2 | 食人花 | `role/mod/p_009.ams` | 2002 | 1 | 6 | 3 | 800 | 2×40 | - |
| 3 | 黑衣忍者 | `role/mod/p_008.ams` | 2018 | 1 | 22 | 3 | 5000 | 3×40 | - |
| 4 | 章鱼保罗 | `role/mod/p_015.ams` | 2003 | 1 | 12 | 3 | 4000 | 4×80 | - |
| 5 | 呆若木鸡 | `role/mod/p_014.ams` | 2007 | 1 | 8 | 3 | 10000 | 5×80 | - |
| 6 | 小黄人灯泡 | `role/mod/p_021.ams` | 2019 | 1 | 9 | 3 | 5000 | 6×80 | - |
| 7 | 柴犬 | `role/mod/p_024.ams` | 2004 | 1 | 13 | 3 | 4000 | 7×80 | - |
| 8 | 哈士奇 | `role/mod/p_025.ams` | 2020 | 1 | 7 | 3 | 5000 | 8×40 | - |
| 9 | 街球王 | `role/mod/p_004.ams` | 2021 | 1 | 10 | 3 | 5000 | 9×40 | - |
| 10 | 冲浪小子 | `role/mod/p_002.ams` | 2022 | 1 | 15 | 3 | 5000 | 10×40 | - |
| 11 | 兔酱 | `role/mod/p_005.ams` | 2023 | 1 | 11 | 3 | 5000 | 11×40 | - |
| 12 | 节奏小粉酱 | `role/mod/p_022.ams` | 2005 | 1 | 2 | 3 | 3000 | 12×20 | - |
| 13 | 蜘蛛娃 | `role/mod/p_019.ams` | 2024 | 1 | 4 | 2 | 5000 | 13×1 | - |
| 14 | 喵星人 | `role/mod/p_013.ams` | 2006 | 1 | 16 | 3 | 3000 | 14×80 | - |
| 15 | 乱棍老法师 | `role/mod/p_010.ams` | 2025 | 0 | 999 | 17 | 5000 | 15×80 | - |
| 16 | 玩具哥斯拉 | `role/mod/p_020.ams` | 2026 | 1 | 17 | 3 | 5000 | 16×80 | - |
| 17 | 原谅全世界 | `role/mod/p_023.ams` | 2027 | 1 | 20 | 3 | 5000 | 17×80 | - |
| 18 | 音波豆丁 | `role/mod/p_011.ams` | 2028 | 0 | 999 | 17 | 5000 | 18×80 | - |
| 19 | 国宝熊猫 | `role/mod/p_026.ams` | 2029 | 1 | 21 | 3 | 5000 | 19×80 | - |
| 20 | 蹦迪僵尸 | `role/mod/p_027.ams` | 2009 | 1 | 18 | 3 | 5400 | 20×40 | - |
| 21 | 张飞砍咸鱼 | `role/mod/p_016.ams` | 2030 | 1 | 19 | 3 | 5000 | 21×40 | - |
| 22 | 齐天大圣 | `role/mod/p_018.ams` | 2031 | 1 | 25 | 3 | 5000 | 22×80 | - |
| 23 | 神兽羊驼 | `role/mod/p_017.ams` | 2010 | 1 | 3 | 2 | 2000 | 23×1 | - |
| 24 | 缺爱小龙蛋 | `role/mod/p_003.ams` | 2011 | 0 | 999 | 17 | 3000 | 24×80 | - |
| 25 | 内测玩赏家 | `role/mod/p_029.ams` | 2008 | 0 | 999 | 17 | 800 | 25×80 | - |
| 27 | 红烧狮子头 | `role/mod/p_030.ams` | 2012 | 0 | 23 | 3 | 6000 | 27×40 | - |
| 28 | 外卖大哥 | `role/mod/p_032.ams` | 2016 | 1 | 5 | 2 | 5000 | 28×1 | - |
| 29 | 青蛙王子 | `role/mod/p_033.ams` | 2017 | 1 | 14 | 3 | 5000 | 29×40 | - |
| 30 | 呆萌骷髅 | `role/mod/p_040.ams` | 2013 | 1 | 24 | 3 | 7000 | 30×80 | - |
| 31 | 财神驾到 | `role/mod/p_041.ams` | 2014 | 1 | 999 | 17 | 800 | 31×20 | - |
| 32 | 圣诞老人 | `role/mod/p_042.ams` | 2015 | 0 | 999 | 17 | 8000 | 32×20 | - |
| 33 | 叨鱼 | `role/mod/p_043.ams` | 2033 | 1 | 26 | 17 | 8000 | 33×80 | - |
| 34 | 抱抱新娘 | `role/mod/p_044.ams` | 2034 | 1 | 27 | 17 | 8000 | 34×80 | - |
| 35 | 小爆哥 | `role/mod/p_045.ams` | 2035 | 1 | 28 | 17 | 8000 | 35×80 | - |

## 7. `equip_skill.txt` — 装备/被动技能槽

8 列：`nID,nPassiveEnable,nPassiveSkillCount,nPassiveSkill0,nPassiveSkill1,nPassiveSkill2,nPassiveSkill3,nPassiveSkill4`；仅 1 行：

```text
nID=1
nPassiveEnable=0
nPassiveSkillCount=3
nPassiveSkill0=1001
nPassiveSkill1=1002
nPassiveSkill2=1003
nPassiveSkill3=0
nPassiveSkill4=0
```

- `nPassiveEnable=0`；`nPassiveSkillCount=3`；`nPassiveSkill0..2` 为 `1001,1002,1003`，`nPassiveSkill3/4` 为 0。
- 1001/1002/1003 对应 `skill.txt` 中 `nSkillType=4` 的绑定版技能（万磁王（绑）/宝石猎人（绑）/杀手狂欢（绑））。

## 8. `fragment.txt` — 皮肤与融合皮肤碎片

22 列：

```text
nID	nType	dName	dDescription	nAcquire	nPropvalue	nIconID	nShow	nSort	bBTreasureBox	nFragmentType	nCountMax	nPreSkin	nSkin	szStartTime	szEndTime	nLevel1	nLevel2	nLevel3	nLevel4	nLevel5	nSeriesID
```

- 59 条；`nType=6` 全部。`nFragmentType=1` 有 31 条（普通皮肤碎片，nID 范围 2–35，缺 23/26/28），`nFragmentType=2` 有 28 条（融合/进阶碎片，含 1001–1008、10000、10011、10022、10033 及 10111–10433 系列）。
- `nSkin` 指向 `equip.txt` 或 `fusion.txt` 的 `nID`；`nPreSkin` 是融合进阶链的前置皮肤（如 1002→1003、1013→1012 等）。
- `nCountMax` 是该碎片合成上限；`nLevel1..5` 是 5 档宝箱/等级下的掉落权重（部分行只在特定档位有值）。
- `bBTreasureBox=0` 的 7 条：`12,25,31,32,33,34,35`；其中 `31`（财神驾到）和 `32`（圣诞老人）带限时日期 `szStartTime/szEndTime`（2017-12-29~2018-1-2、2017-12-22~2017-12-29）。
- `nSeriesID` 非 0 的行属于系列/套装（`1`、`2`）；`szStartTime/szEndTime` 除 31/32 外均为 `0`。
- `equip.txt` 的 `nFragmentID=1/23/28` 在碎片表没有对应行；`fusion.txt` 的 72 个碎片引用全部能在本表找到。

示例：

| nID | 名称 | nFragmentType | nCountMax | nPreSkin | nSkin | nLevel1..5 | nSeriesID |
|---:|---|---:|---:|---:|---:|---|---:|
| 2 | 食人花碎片 | 1 | 40 | 0 | 2 | 25/10/6/3/1 | 0 |
| 3 | 黑衣忍者碎片 | 1 | 40 | 0 | 3 | 0/0/0/0/9 | 0 |
| 4 | 章鱼保罗碎片 | 1 | 80 | 0 | 4 | 0/15/7/5/3 | 0 |
| 5 | 呆若木鸡碎片 | 1 | 80 | 0 | 5 | 25/10/6/3/1 | 0 |
| 6 | 小黄人灯泡碎片 | 1 | 80 | 0 | 6 | 25/10/6/3/1 | 0 |
| 31 | 财神碎片 | 1 | 80 | 0 | 31 | 1/1/1/1/1 | 0 |
| 32 | 圣诞老人碎片 | 1 | 80 | 0 | 32 | 1/1/1/1/1 | 0 |
| 1002 | 幻彩（黄） | 2 | 80 | 0 | 0 | 0/7/7/7/7 | 0 |
| 1003 | 幻彩（蓝） | 2 | 80 | 0 | 0 | 0/7/7/7/7 | 0 |
| 10433 | 大勇士碎片 | 2 | 80 | 1042 | 1043 | 0/0/0/0/0 | 0 |

## 9. `fusion.txt` — 融合皮肤

50 列：

```text
nID	nType	dName	dDescription	nAcquire	nPropvalue	nIconID	nShow	nSort	nFragment1	nFragment2	nFragment3	nFragment4	nFragment5	nCount1	nCount2	nCount3	nCount4	nCount5	nPayType	nPayIndex	nPayCount	szModel	szAni	szEffectAllTime	szEffectAllAniShow	szEffectRest	szEffectRun	szEffectRunSpeed	nMatrlIndex0	nMatrlIndex1	nMatrlIndex2	nMatrlIndex3	nMatrlIndex4	nMatrlIndex5	nMatrlIndex6	nMatrlIndex7	nMatrlIndex8	nMatrlIndex9	szFx0	szFx1	szFx2	szFx3	szFx4	szFx5	szFx6	szFx7	szFx8	szFx9	nScale
```

- 18 条，`nID` 1001–1053，按 10 分组：1001–1003（小天使/天使长/六翼炽天使）、1011–1013、1021–1023、1031–1033、1041–1043、1051–1053。全部 `nType=1`、`nAcquire=3`（碎片合成）、`nPayType=0`、`nPayIndex=0`、`nPayCount=0`、`nScale=0.36`。
- `nFragment1..5` / `nCount1..5` 指向 `fragment.txt`，空槽为 0；后两阶通常比前一阶需要更多碎片（40/80/120 或 60/80/120）。
- 特效字段：`szEffectAllTime`（全程光环）、`szEffectAllAniShow`（展示动作）、`szEffectRest`、`szEffectRun`、`szEffectRunSpeed`（加速奔跑），以及 `szFx0..9`；路径分隔符在源文件中是反斜杠。
- `nMatrlIndex0..9` 在 1.3.3 全为 0。

| nID | 名称 | szModel | nIconID | nSort | 碎片需求 | nPropvalue |
|---:|---|---|---:|---:|---|---:|
| 1001 | 小天使 | `role/mod/p_028.ams` | 3001 | 1 | 1001×40, 1002×40, 1005×40, 1006×40 | 3000 |
| 1002 | 天使长 | `role/mod/p_028b.ams` | 3002 | 1 | 1001×80, 1002×80, 1005×80, 1006×80 | 6000 |
| 1003 | 六翼炽天使 | `role/mod/p_028c.ams` | 3003 | 1 | 1001×120, 1002×120, 1005×120, 1006×120 | 10560 |
| 1011 | 小恶魔 | `role/mod/l_p_001a.ams` | 3004 | 5 | 10111×60, 10122×60, 10133×60 | 3000 |
| 1012 | 恶魔王子 | `role/mod/l_p_001b.ams` | 3005 | 5 | 10111×80, 10122×80, 10133×80, 10144×60 | 6000 |
| 1013 | 德古拉伯爵 | `role/mod/l_p_001c.ams` | 3006 | 5 | 10111×120, 10122×120, 10133×120, 10144×80, 10155×60 | 10560 |
| 1021 | 机甲士兵 | `role/mod/l_p_002a.ams` | 3007 | 2 | 1005×40, 1006×40, 1003×40, 1004×40 | 3000 |
| 1022 | 机甲勇士 | `role/mod/l_p_002b.ams` | 3008 | 2 | 1005×80, 1006×80, 1003×80, 1004×80 | 6000 |
| 1023 | 机甲战神 | `role/mod/l_p_002c.ams` | 3009 | 2 | 1005×120, 1006×120, 1003×120, 1004×120 | 10560 |
| 1031 | 天府侍女 | `role/mod/l_p_003a.ams` | 3010 | 6 | 10311×60, 10322×60, 10333×60 | 3000 |
| 1032 | 星月女神 | `role/mod/l_p_003b.ams` | 3011 | 6 | 10311×80, 10322×80, 10333×80, 10344×60 | 6000 |
| 1033 | 天幽宫御使 | `role/mod/l_p_003c.ams` | 3012 | 6 | 10311×120, 10322×120, 10333×120, 10344×80, 10355×60 | 10560 |
| 1041 | 盛气战士 | `role/mod/l_p_004a.ams` | 3013 | 3 | 1003×40, 1004×40, 1007×40, 1008×40 | 3000 |
| 1042 | 神武上校 | `role/mod/l_p_004b.ams` | 3014 | 3 | 1003×80, 1004×80, 1007×80, 1008×80 | 6000 |
| 1043 | 星炎灵战神 | `role/mod/l_p_004c.ams` | 3015 | 3 | 1003×120, 1004×120, 1007×120, 1008×120 | 10560 |
| 1051 | 森之精灵 | `role/mod/l_p_005a.ams` | 3016 | 4 | 1001×40, 1002×40, 1007×40, 1008×40 | 3000 |
| 1052 | 密林使者 | `role/mod/l_p_005b.ams` | 3017 | 4 | 1001×80, 1002×80, 1007×80, 1008×80 | 6000 |
| 1053 | 神隐域女王 | `role/mod/l_p_005c.ams` | 3018 | 4 | 1001×120, 1002×120, 1007×120, 1008×120 | 10560 |

## 10. `jiezoutishiqi.txt` — 节奏提示器

18 列：`nID,nType,dName,dDescription,nAcquire,nPropvalue,nIconID,nShow,nSort,nPayType,nPayIndex,nPrice,sTextureFileName,nLeft,nTop,nRight,nBottom,sEffectFileName`。

- 7 条（ID 1–7），`nType=3`、`nAcquire=2`（购买）、`nPayType=0`、`nPayIndex=0`。
- `sTextureFileName` + `nLeft/nTop/nRight/nBottom` 指定图集贴图与裁切矩形；`sEffectFileName` 是对应的提醒条特效。
- 运行时由 `CRhythmWnd::UpdateNoticeBar` 读取 `sTextureFileName`、位置矩形，以及 `UpdateTime` 读取 `sEffectFileName` 生成节奏判定条。

| nID | 名称 | nSort | nPrice | nPropvalue | 贴图 | 矩形 (l,t,r,b) | 特效 |
|---:|---|---:|---:|---:|---|---|---|
| 1 | 默认 | 1 | 0 | 0 | `gui/tex/fs_jm002.tex` | (536,177,556,197) | `fx/cfg/jiezoupengzhuang.eft` |
| 2 | 桃心 | 3 | 10000 | 900 | `gui/tex/fs_jm001.tex` | (779,693,809,723) | `fx/cfg/jiezoupengzhuang2.eft` |
| 3 | 粉刷匠 | 4 | 20000 | 1500 | `gui/tex/fs_jm002.tex` | (608,738,633,763) | `fx/cfg/jiezoupengzhuang3.eft` |
| 4 | 草莓 | 5 | 20000 | 2400 | `gui/tex/fs_jm002.tex` | (928,328,958,358) | `fx/cfg/jiezoupengzhuang5.eft` |
| 5 | 八分音符 | 2 | 10000 | 0 | `gui/tex/fs_jm007.tex` | (768,640,896,768) | `fx/cfg/jiezoupengzhuang6.eft` |
| 6 | 果冻 | 7 | 40000 | 1200 | `gui/tex/fs_jm002.tex` | (897,326,927,356) | `fx/cfg/jiezoupengzhuang7.eft` |
| 7 | 潮叔 | 6 | 20000 | 2400 | `gui/tex/fs_jm002.tex` | (894,295,924,325) | `fx/cfg/jiezoupengzhuang4.eft` |

## 11. `musicbase.txt` — 曲目商品基础信息

13 列：`nID,nType,dName,dDescription,nAcquire,nPropvalue,nIconID,nShow,nSort,,,,`（后 4 列在表头和所有数据行中均为空，属于合并/遗留列）。

- 54 条，`nType=2`；`nID` 集合与 `config/music.txt` 的 54 个 `nID` **完全一致**（范围 11–373）。
- 只含商品基础字段（名字、描述、获取、图标、展示、排序）；实际 `MusicPath`/`RhythmPath`/`RhythmSpeed`/判定范围等都在 `config/music.txt`。
- `nIconID` 为 `0` 或 `4001`；`nShow` 为 0/1；`nSort` 按曲目组排序。
- xlsx 的 `data` 保留 13 列（后 4 列空）；`decoded` 工作表带字典文本。

## 12. `skill.txt` — 技能

49 列：

```text
nID	nType	dName	dDescription	nAcquire	nPropvalue	nIconID	nShow	nSort	nPayType	nPayIndex	nDelockType1	nDelockValue1	nDelockType2	nDelockValue2	nSkillType	nMaxLevel	nInitState	nUpgradeType	nCurLV1	nCurLV2	nCurLV3	nCurLV4	nCurLV5	nCurLV6	nCurLV7	nCurLV8	nCurLV9	nCurLV10	nWholeLV1	nWholeLV2	nWholeLV3	nWholeLV4	nWholeLV5	nWholeLV6	nWholeLV7	nWholeLV8	nWholeLV9	nWholeLV10	nExpMatchLevel1	nExpMatchLevel2	nExpMatchLevel3	nExpMatchLevel4	nExpMatchLevel5	nExpMatchLevel6	nExpMatchLevel7	nExpMatchLevel8	nExpMatchLevel9	nExpMatchLevel10
```

- 43 条，`nType=7`；`nSkillType` 分布：1（主动技能，ID 1–11）=11 条、2（被动技能，ID 101–120）=20 条、4（绑定版的被动技能，ID 1001–1012，名称带“（绑）”）=12 条。
- `nMaxLevel=6` 的 31 条是可升级技能；`nMaxLevel=1` 的 12 条是绑定版（`nUpgradeType=0`、`nInitState=3`）。
- `nDelockType1/nDelockValue1`、`nDelockType2/nDelockValue2` 是解锁条件类型/数值（0 表示无第二条件）。
- `nCurLV1..10`（10 列，但可升级技能只用前 6 项）、`nWholeLV1..10`、`nExpMatchLevel1..10` 是等级成长/经验匹配表。
- `equip_skill.txt` 引用的 1001–1003 即本表的绑定版技能。

| nID | 名称 | nSkillType | nMaxLevel | nInitState | nUpgradeType | Delock1 | Delock2 |
|---:|---|---:|---:|---:|---:|---|---|
| 1 | 冲刺 | 1 | 6 | 0 | 2 | 1:60 | 2:2 |
| 2 | 轨迹固化 | 1 | 6 | 0 | 2 | 1:30 | - |
| 3 | 加速 | 1 | 6 | 2 | 2 | - | - |
| 4 | 圈地丰收 | 1 | 6 | 0 | 2 | 1:120 | 2:1 |
| 5 | 铜墙铁壁 | 1 | 6 | 0 | 2 | 1:180 | 2:4 |
| 6 | 战斗怒火 | 1 | 6 | 0 | 2 | 1:240 | 2:5 |
| 7 | 隐身 | 1 | 6 | 0 | 2 | 1:300 | 2:6 |
| 8 | 旋律抖腿 | 1 | 6 | 0 | 2 | 1:300 | 2:7 |
| 9 | 鹰眼 | 1 | 6 | 0 | 2 | 1:300 | 2:8 |
| 10 | 死亡禁锢 | 1 | 6 | 0 | 2 | 1:300 | 2:9 |
| 11 | 影分身 | 1 | 6 | 0 | 2 | 1:300 | 2:10 |
| 101 | 万磁王 | 2 | 6 | 0 | 2 | 1:60 | 2:102 |
| 102 | 摇滚达人 | 2 | 6 | 0 | 2 | 1:30 | 2:106 |
| 103 | 古典家园 | 2 | 6 | 0 | 2 | 1:90 | 2:101 |
| 104 | 杀手狂欢 | 2 | 6 | 0 | 2 | 1:120 | 2:103 |
| 105 | 宝石猎人 | 2 | 6 | 2 | 2 | - | - |
| 106 | 电音杀手 | 2 | 6 | 0 | 2 | 1:15 | - |
| 107 | 冷血家园 | 2 | 6 | 0 | 2 | 1:180 | 2:109 |
| 108 | 电音达人 | 2 | 6 | 0 | 2 | 1:150 | 2:104 |
| 109 | 狂徒家园 | 2 | 6 | 0 | 2 | 1:180 | 2:108 |
| 110 | 冷血杀手 | 2 | 6 | 0 | 2 | 1:180 | 2:107 |
| 111 | 古典达人 | 2 | 6 | 0 | 2 | 1:180 | 2:110 |
| 112 | 狂徒节奏 | 2 | 6 | 0 | 2 | 1:180 | 2:111 |
| 113 | 摇滚家园 | 2 | 6 | 0 | 2 | 1:180 | 2:112 |
| 114 | 快枪手 | 2 | 6 | 0 | 2 | 1:180 | 2:113 |
| 115 | 古典杀手 | 2 | 6 | 0 | 2 | 1:180 | 2:114 |
| 116 | 冷血节奏 | 2 | 6 | 0 | 2 | 1:180 | 2:115 |
| 117 | 狂徒杀手 | 2 | 6 | 0 | 2 | 1:180 | 2:116 |
| 118 | 电子家园 | 2 | 6 | 0 | 2 | 1:180 | 2:117 |
| 119 | 节奏快跑 | 2 | 6 | 0 | 2 | 1:180 | 2:118 |
| 120 | 摇滚杀手 | 2 | 6 | 0 | 2 | 1:180 | 2:119 |
| 1001 | 万磁王（绑） | 4 | 1 | 3 | 0 | - | - |
| 1002 | 宝石猎人（绑） | 4 | 1 | 3 | 0 | - | - |
| 1003 | 杀手狂欢（绑） | 4 | 1 | 3 | 0 | - | - |
| 1004 | 古典家园（绑） | 4 | 1 | 3 | 0 | - | - |
| 1005 | 古典达人（绑） | 4 | 1 | 3 | 0 | - | - |
| 1006 | 古典杀手（绑） | 4 | 1 | 3 | 0 | - | - |
| 1007 | 电子家园（绑） | 4 | 1 | 3 | 0 | - | - |
| 1008 | 电音达人（绑） | 4 | 1 | 3 | 0 | - | - |
| 1009 | 电音杀手（绑） | 4 | 1 | 3 | 0 | - | - |
| 1010 | 摇滚家园（绑） | 4 | 1 | 3 | 0 | - | - |
| 1011 | 摇滚达人（绑） | 4 | 1 | 3 | 0 | - | - |
| 1012 | 摇滚杀手（绑） | 4 | 1 | 3 | 0 | - | - |

## 13. `treasureboxbase.txt` — 宝箱基础配置

38 列：

```text
nID	nType	dName	dDescription	nAcquire	nPropvalue	nExperience	nIconID	nShow	nSort	nLevel	nTime	nPrizeID	nConsumeType	nConsumeIndex	nSkillProb	nSkillCountMin	nSkillCountMax	nGoldProb	nGoldCountMin	nGoldCountMax	nRainbowProb	nRainbowCountMin	nRainbowCountMax	nCommonTypeMin	nCommonTypeMax	nCommonSingleCountMin	nCommonSingleCountMax	nCommonTotalCountMin	nCommonTotalCountMax	nFusionTypeMin	nFusionTypeMax	nFusionSingleCountMin	nFusionSingleCountMax	nFusionTotalCountMin	nFusionTotalCountMax	nPrizeCountMin	nPrizeCountMax
```

- 3 条（ID 1–3），`nType=5`、`nAcquire=7`（团战对战）、`nIconID=0`、`nPrizeID=0`、`nConsumeType=0`、`nConsumeIndex=4`。
- `nTime` 是时间参数（单位秒）：大型 28800、中型 10800、小型 3600；`nExperience` 40/20/10；`nPropvalue` 80/60/40。
- 宝箱掉落参数分为技能/金币/彩虹（`*Prob` + `*CountMin/Max`）、普通/融合类型区间（`*TypeMin/Max`、`*SingleCountMin/Max`、`*TotalCountMin/Max`）以及 `nPrizeCountMin/Max`。
- 需要与 `config/treasurebox/*`（`gettreasurebox.txt`、`treasureboxopenconsume.txt`）一起看；本表是宝箱外形/产出参数主表。

| nID | 名称 | nLevel | nTime | nExperience | nPropvalue | 技能概率/数量 | 金币概率/数量 | 彩虹概率/数量 |
|---:|---|---:|---:|---:|---:|---|---|---|
| 1 | #cfff697ff#e9c7011c8大型魔音宝箱 | 1 | 28800 | 40 | 80 | 100% / 4–18 | 40% / 40–400 | 60% / 0–2 |
| 2 | #cfff4d96f#e9c9e5600中型律动宝箱 | 2 | 10800 | 20 | 60 | 100% / 1–7 | 40% / 20–120 | 60% / 2–5 |
| 3 | #cffafd5ff#e9c014caa小型心动宝箱 | 3 | 3600 | 10 | 40 | 100% / 1–2 | 40% / 0–40 | 60% / 4–18 |

## 14. 已知边界与注意事项

- 本目录是 `config/resource` 的只读整理；`ultra_say_filter.txt` 等过滤词库不在 resource 下，本文不涉及。
- `equip.txt` 缺 `nID=26`，但相关模型/动画资源保留在包中（`p_046.ams` / `p_046.ans`），说明是未启用的资源而非文件缺失。
- `equip.txt` 的 `nAcquire` 与 `fragment.txt` 并非严格一一对应：部分直接购买/活动皮肤有碎片信息或没有碎片行，详情见上表。
- `musicbase.txt` 的表头有 4 个空列；转换到 xlsx 时保留 13 列结构。
- xlsx 的 `decoded` 只增加字典文本列，不改变原始列位置；若程序读取请使用 `data` 工作表。
- 所有中文文本来自 `config/dictionary`，字典键本身（如 `0b040001`）仍保留在 `data` 中，避免丢失关联键。

