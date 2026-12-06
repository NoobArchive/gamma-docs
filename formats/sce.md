# `.sce` 逻辑场景数据

`.sce` 不是渲染地图(那是 `.map` + `.rgn`),而是**逻辑场景/区域/刷怪/传送点**
数据,由 `CLogicMapData` 解析。爆彩童话、全民猎妖、雷霆射击的
`config/map/<name>.sce` 都是这个格式。

> 实现:`misc/ShellCommonLua/scene/CLogicMapData.lua`、
> `CLogicSceneData.lua`、`CSceneArea.lua`、`WorldNpcSetting.lua`。
> `CLogicMapData:Init` 用 `scene_list.lua` 里的 `sShellName` 拼出
> `设计目录/map/<sShellName>.sce`。

全部小端;字符串/数组前一般是 `u16` 数量,没有文件级 magic。

## 1. 顶层

```text
u32 version
u32 gridHeight
u32 gridWidth
Context[] sections...
```

`version` 枚举(`CLogicSceneData.lua`):

```text
0 eSV_BEGIN
1 eSV_DelSafeArea
2 eSV_AreaGridIndex
3 eSV_AddInkArea
4 eSV_AddBattleNpc
5 eSV_MAX
```

之后按顺序读取 5 个必需 section,再按版本追加:

| 顺序 | 容器 | 元素类型 | 条件 |
|---:|---|---|---|
| 1 | `m_vecSceneSetting` | `CLogicSceneData` | 总是 |
| 2 | `m_vecAreaContex` | `SAreaContext` | 总是 |
| 3 | `m_vecTrapAContex` | `STrapAContext` | 总是 |
| 4 | `m_vecNpcPointContex` | `SPointContext` | 总是 |
| 5 | `m_vecScriptContext` | `SEnventContext` | 总是 |
| 6 | `m_vecInkContext` | `SInkContext` | `version >= 3` |
| 7 | `m_vecBattleNpcContext` | `SBattleNpcContext` | `version >= 4` |

每个 section 的读法:

```text
u16 count
count × Element:Load(pBuffer, version)
```

## 2. `CLogicSceneData`

```text
u16 id
u32 nameDicID          // g_Dictionary:GetValue
u8  bRaid
u32 checkFlags
u16 raidTime
u8  level1
u8  level2
u8  levelAlgorithm
u8  trusteeType
u16 trusteeTime
u32 scriptDicID
u16 areaCount
areaCount × SArea
if version >= 4:
    u16 groupNpcCount
    groupNpcCount × SWorldNpcSetting
```

`checkFlags` 位:

```text
0x01 eSBF_Flee
0x02 eSBF_AutoDo
0x04 eSBF_Client
0x08 eSBF_Suspend
```

## 3. `SArea`

```text
u16 id
u8  type
i16 chunkIndex          // 对应 SAreaContext/SInkContext... 的 key
u32 nameDicID
u16 pointCount
pointCount × SPOINT
if version >= 2:
    u16 gridCount
    gridCount × { u16 x, u16 y }
```

`SPOINT`:

```text
u16 id
u32 x
u32 y
```

`SArea` 用这些点/格子做多边形命中测试(`IsInArea`),并计算
`m_nMinx/m_nMaxx/m_nMiny/m_nMaxy`。`grid` 是格子坐标,不是像素。

## 4. 区域 context

### `SAreaContext`(区域刷怪)

```text
i16 id                  // <0 表示空槽,直接返回
SAreaNpcRule timeRule
u8 npcCount
npcCount × SAreaNpc
SBaseAreaNpcRule eventRule
```

`SAreaNpcRule`:

```text
u8  bCheckRelateTime
u16 startDay
u16 endDay
SOpenTime openTime     // 见下
u32 timeSpan
u16 perMaxNum
u16 maxLiveNum
u16 maxNum
u8  bClean
u8  ruleType
u8  calNumType
u16 calBase
u16 perMinNum
```

`SAreaNpc`:

```text
u16 npcID
u16 lifeTime
u8  campType
u16 proRelate
```

`SBaseAreaNpcRule`:

```text
u16 maxLiveNum
u8  npcCount
npcCount × SAreaNpc
```

`SOpenTime` 是时间区间/星期规则:

```text
u8 timeType             // 0=按月, 1=按周
SOptTime timeFr
SOptTime timeTo
```

`SOptTime`:

```text
u8 data1                // 月/周
u8 data2                // 日/星期
u8 hour
u8 minute
```

`data1==0 && data2==0 && hour==0 && minute==0` 或
`data2==0 && data1!=0` 表示 ignore。

### `STrapAContext`(传送)

```text
u16 id
u16 metaID
u16 trapBID
u16 level
```

### `SPointContext`(NPC 点)

```text
u16 id
u16 npcID
u8  campType
u8  direction           // 255 = 无效;否则 << 5
```

### `SEnventContext`(脚本事件)

```text
u16 id
u32 len
len × u8 scriptContent  // UTF-8 文本
```

### `SInkContext`(墨水区域,version >= 3)

```text
u16 id
u8  campType
```

### `SBattleNpcContext`(战斗 NPC 点,version >= 4)

```text
u16 id
u8  direction
```

## 5. `SWorldNpcSetting`(version >= 4 的场景级刷怪组)

```text
i32 nameID
SOpenTime timeFlush
u8  bClean
u8  bFlushAtSvrStart
u32 rebornTimeCycle
u16 randTime
u16 npcCount
npcCount × SNpcAndProp
u16 areaCount
areaCount × u16 areaID
u8  bRand
u16 npcNum
```

`SNpcAndProp`:

```text
u16 npcID
u16 proRelate
u8  campTypeMain
```

## 6. 与 `.map` 的关系

- `.sce` 是**逻辑**数据:区域、刷怪、传送、事件、墨水、战斗 NPC;
- `.map`/`.rgn` 是**渲染/地形**数据:高度、贴图、模型、天空盒、草地、水;
- 两者通过 `nMetaID`/`scene_list.lua` 关联,不是同一个文件。
- 区域名/UI 文本来自 `config/dictionary/*.txt`,见
  [`../features/startup-flow.md`](../features/startup-flow.md)。

## 7. 解析注意

- 所有 section 的 count 都是 `u16`,元素按 id 建索引,不是数组下标;
- `SAreaContext` 的 `id < 0` 是空槽,读到负 id 后**不要继续读该元素**;
- `version < 2` 的 `SArea` 没有 gridCount/grid 表;
- `version < 3` 没有 `SInkContext`;`version < 4` 没有
  `SBattleNpcContext` 和 `SWorldNpcSetting`;
- 文本是 UTF-8,但字典 id 要先用 `g_Dictionary` 转字符串才能看到区域名。
