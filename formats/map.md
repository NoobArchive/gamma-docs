# `.map` 渲染地图与 `.rgn` 区域

`.map` 是渲染/地形地图,`.rgn` 是它按网格切出的区域块。逻辑场景
(区域/刷怪/传送)是另一套 [`.sce`](sce.md),两者不要混。

> 实现:`Gamma::CMapFile`(`LoadSceneInfo` / `LoadTileSetInfo`)、
> `Gamma::CMapRegion`(`LoadOneChunk` / `Load*`)、
> `Gamma::CMapFileScene`(`OnLoadedEnd` / `OnCameraSetupEnvironment`)。

## 1. `.map` 头

`.map` 以 `CCommonFileHead` 的变体开始:

```text
u32 type          "map\0"
u32 version       0x272A / 0x272B / 0x272C ...
u32 depCount
dep[depCount]:
  u32 tag         "ams\0" / "tex\0" / ...
  u32 blockSize   该依赖块总字节数
  u32 nameLen     UTF-16 字符数
  nameLen × u16   UTF-16LE 相对资源路径
deps 之后直接是地图索引/环境/区域网格,再由 `LoadSceneInfo`
按自己的顺序读取;`.map` 变体不像标准资源头那样单独有 `extraSize`,
不要拿 `.tex` 的公共头布局硬套。
```

样本 `bc_cf1_c.map`:

```text
6d 61 70 00   "map\0"
2a 27 00 00   0x272A
06 00 00 00   depCount=6
61 6d 73 00   "ams\0"
84 00 00 00   blockSize=132
1d 00 00 00   nameLen=29
6d 00 61 00 70 00 5c 00 ...   "map\tile\bf1\mod\cf1..."
```

依赖 tag 包含模型/贴图/材质;地图本身只引用,不内嵌这些资源。

## 2. `CMapFile::LoadSceneInfo` 关键字段

`extra`/main 里的读取顺序(按 1.3.3):

```text
u8  gridWidth
u8  gridHeight
u16 gridSpan?          // +102
u16 regionCount?       // +104
u8  flag               // +107
u32 ...                // +108
u32 ...                // +112
u8[64] ...             // +116
u8  ...                // +106
u32 ...                // +180..+216
u16 ...                // +220/+236 (version > 0x272A)
...
u32 fxCount            // +252, SFxInfo
...
u8  envGroupCount      // +264
envGroupCount × SSceneEnvGroup
...
u32 ...                // +300..+316
...(version > 0x272B 追加 6 个 u32)
u16 skyBoxNameIndex    // 依赖表索引,写 +320
u32 ...                // +324/+328
regionMask[gridWidth*gridHeight/8]
regionInfo[...]
```

区域网格用位图标记哪些格子有 `.rgn`。`CMapRegion` 的路径是:

```text
<map目录>/%02d_%02d.rgn
```

例如 `bc_cf1_c.map` 对应 `bc_cf1_c/00_00.rgn`。

## 3. `SSceneEnvGroup` / `SSceneEnvInfo`

每个环境组有若干 `SSceneEnvInfo`(默认 4 个,新版本可读 count):

```text
u16 count
count × SSceneEnvInfo
```

`SSceneEnvInfo` 是 **88 字节**,字段大致:

| 偏移 | 类型 | 含义 |
|---:|---|---|
| `+0..+8` | 3×f32 | 太阳方向 |
| `+12/+16` | u32 | 颜色 |
| `+20` | f32 | 亮度/alpha 系数 |
| `+24` | u32 | 颜色/参数 |
| `+28` | u32 | 颜色 |
| `+32/+36` | f32 | 系数 |
| `+40` | string ptr | 时间相位名(`nMidnight` / `nMoning` / `nNoon` / `nDusk`) |
| `+44/+48` | u32 | 颜色 |
| `+52` | f32 | 混合系数 |
| `+56` | string ptr | 天空纹理(依赖表索引) |
| `+60` | string ptr | 空/保留 |
| `+64` | string ptr | 云层纹理(依赖表索引) |
| `+68` | string ptr | 空/保留 |
| `+72` | u32 | 颜色 |
| `+76..+84` | 4×u32/f32 | 其它环境参数 |

旧版本(`version <= 0x272C`)的相位名直接用静态
`nMidnight` / `nMoning` / `nNoon` / `nDusk`;新版本从 `+40` 读字符串。
`nMoning` 是引擎里的拼写错误,不是文档写错。

`CMapFileScene::OnLoadedEnd` 用 `mapFile + 196` 的 `SSkyBox` 初始化
`CSkyBox`;`OnCameraSetupEnvironment` 再按当前区域/时间插值
`SSceneEnvInfo`,加载天空/云层纹理并调用 `SetSkyTexture` / `SetSkyColor`.
详见 [`../features/skybox.md`](../features/skybox.md)。

## 4. `.rgn` 索引

`.rgn` 开头不是 `CCommonFileHead`,而是一个 chunk 索引:

```text
u32 chunkCount
chunk[chunkCount]:
  u8  type
  u32 offset      绝对文件偏移
  u32 size
```

`CMapRegion::OnReadMainData` 按 `type` 调 `LoadOneChunk`:

| type | Load 函数 | 内容 |
|---:|---|---|
| 0 | `LoadFlag` | 区域标志 |
| 1 | `LoadGridProp` | 格子属性 |
| 2 | `LoadTerrainHeight` | 地形高度 |
| 3 | `LoadLogicHeight` | 逻辑高度 |
| 4 | `LoadDiffuse` | 漫反射/颜色 |
| 5 | `LoadTexture` | 地表贴图索引 |
| 6 | `LoadModel` | 区域模型/装饰 |
| 7 | `LoadSceneLight` | 场景灯 |
| 8 | `LoadWater` | 水面 |
| 9 | `LoadRegionEnvInfo` | 区域环境(天空/雾) |
| 10 | `LoadStaticShadow` | 静态阴影 |
| 11 | `LoadGrass` | 草地 |

每个 chunk 的 `offset` 是绝对偏移,`size` 是数据长度;chunk 顺序不固定,
解析器按索引跳转,不要顺序读。

样本 `00_00.rgn` 开头:

```text
0c 00 00 00            chunkCount=12
00 70 00 00 00 01 00 00 00   type=0 offset=0x70 size=1
...
```

即 12 个 chunk,完整覆盖 0..11 类型(空区域只有少量 chunk)。

## 5. 解析建议

1. 先用 `CCommonFileHead` 解析 `.map` 依赖表,把所有 `ams/tex/mtr`
   路径读出来;
2. 按 `LoadSceneInfo` 读 `gridWidth/gridHeight`、区域位图、env group;
3. 对每个有区域的格子拼 `%02d_%02d.rgn`,按 chunk 表解析;
4. `.rgn` 的 `Load*` 是分段小端,空 chunk 用 `size==0` 跳过;
5. `.map` 里的 `SSceneEnvInfo` 只管环境/天空,地形/碰撞在 `.rgn`,
   逻辑区域/刷怪在 `.sce`。

## 6. 现状

本文只标到 `.map` 的头部、环境组和 `.rgn` chunk 表;`Load*` 各 chunk
的逐字段布局还需要按 `CMapRegion::Load*` 继续补。`.sce` 已经由 Lua
解析器完整给出,见 [`sce.md`](sce.md)。
