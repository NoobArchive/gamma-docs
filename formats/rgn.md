# `.rgn` 地图区域块

`.rgn` 是 [`.map`](map.md) 按 **16×16 格**切出来的渲染/地形块,
一个 `.map` 对应 `gridWidth × gridHeight` 个 `.rgn` 文件:

```text
<map目录>/%02d_%02d.rgn
```

它**不是** `CCommonFileHead` 资源:没有 `tex/ams` 那种 type/version/依赖表,
`CMapRegion::OnReadHead` 直接返回 1,`OnReadIndexData` 是空函数,
真正读索引的是 `CMapRegion::OnReadMainData`。

> 实现:`Gamma::CMapRegion::OnReadMainData` / `LoadOneChunk` / `Load*`。
> 样本:`别的游戏/爆彩童话-1.1.0.2-九游/out/original/map/terrain/*/**.rgn`。

## 1. 容器

文件开头就是 chunk 索引(小端):

```text
u32 chunkCount
chunk[chunkCount]:
  u8  type
  u32 offset        绝对文件偏移
  u32 size
```

读取逻辑:

```text
count = u32
for i in 0..count-1:
    type   = u8
    offset = u32
    size   = u32          // 只记录,不用于限界
    if offset != 0:
        seek(offset)
        LoadOneChunk(type)
```

- `offset == 0` 表示该 chunk 不存在,直接跳过;
- `size` 不参与 `Load*` 的读取边界,`Load*` 按字段一直读到该段结束;
- `type > 11` 直接忽略;
- chunk 顺序不固定,必须按 `offset` 跳转,不能顺序读。

样本 `00_00.rgn`:

```text
0c 00 00 00                     chunkCount=12
00 70 00 00 00 01 00 00 00      type=0 offset=0x70 size=1
01 71 00 00 00 ...              type=1 ...
```

`LoadFlag` 的 chunk 只有 1 字节,`LoadGridProp` 等按上面的格式继续。

## 2. 区域尺寸

地图层的 `gridWidth/gridHeight` 是**区域数**,不是格子数;
每个 `.rgn` 固定 16×16 = 256 格。所有格数组都是 256 项。

## 3. 各 chunk 布局

> 字段语义只到“这是什么数据”的层级;结构按 1.3.3 的读取顺序给出。
> 所有数据小端。

### type 0 `LoadFlag`

```text
u8 flags        // 写到 CMapRegion+55
```

区域级标志位,具体 bit 含义还没完全确认。

### type 1 `LoadGridProp`

```text
u8 n
if n > 0xAA:            // 170
    256 × u8            // 原始密集数组
else:
    256 × u8 = 0x80      // 默认值 128
    n × { u8 cell; u16 value }
```

稀疏增量表:只写有变化的格子,其余保持 128。

### type 2 `LoadTerrainHeight`

```text
256 × i16       // 0x200 字节,无 count
```

地形高度。加载时顺便统计最小/最大值。

### type 3 `LoadLogicHeight`

```text
u16 header
count   = header & 0x1FF
byteW   = (header & 0x8000) ? 1 : 2
```

- `header & 0x8000` 为 1:高度是 **1 字节有符号**;
- 否则高度是 **2 字节有符号**;
- 数组先分配 256 个 `i16` 并清零;
- 若 `count > (byteW==1 ? 128 : 170)` 视为密集表,`count` 强制成 256;
- 密集:循环 256 次,每次读一个高度到 `[i]`;
- 稀疏:循环 `count` 次,每次 `{u8 cell; height}`。

1 字节高度会按 `int8` 符号扩展。

### type 4 `LoadDiffuse`

```text
if mapVersion > 0x271B:
    256 × { u32 color; u16 x }
else:
    256 × { u8 gray;  u16 x }
```

`color` 是 4 字节颜色(实际按 BGRA 存);旧版本只有 1 字节灰度,
加载时展开成 `{0, gray, 0, 0}`。`u16` 是每格的另一个参数
(和 diffuse/混合有关,语义未完全确认)。

### type 5 `LoadTexture`

```text
if mapVersion > 0x271B:
    256 × u8[4]         // 最多 4 层地表贴图索引,0xFF = 空
else:
    256 × u16           // 只有两层
    // 然后每格补 0xFF / 0x00
```

加载后有一次归一化:把中间的 `0xFF` 空洞向前压缩,让有效索引连续,
空槽统一落到后面。索引指向 `.map` 依赖表里的 `tex` 项。

### type 6 `LoadModel`

```text
u16 count
count × 20 字节:
  +0  u16 modelID
  +2  u8  a
  +3  u8  b          // mapVersion <= 0x2729 时直接写 0xFF,不读
  +4  u8  c
  +6  u16 d
  +8  u8  e
  +9  u8[3] f
  +12 u8  flags      // bit5 (0x20) 时后面还有 u16
  +13 u8  g
  +14 u8  h
  +15 u8  i
  +16 u8  j
  +18 u16 extra      // 仅 flags & 0x20
```

`+0` 的 modelID 指向 `.map` 依赖表的 `ams` 项;其余是位置/旋转/缩放/可见性
一类参数,逐字段语义还没命名。

### type 7 `LoadSceneLight`

```text
u8 count
count × 40 字节 SLightData:
  +0  u8  type
  +2  u16 a
  +4  u32 color1
  +8  u32 color2
  +12 u32 color3
  +16 u16 b
  +18 u8  c          // mapVersion > 0x271C
  +20 u16 d          // mapVersion > 0x271C
  ...  u16 colorCount // mapVersion > 0x272C,默认 4
  colorCount × 6 字节 SColorInfo
  +36..+39 u8 ×4
```

区域级点光/环境光。

### type 8 `LoadWater`

水面是 **17×17 顶点**网格(289 个顶点),每顶点:

```text
+i16 height
+u32 color
```

即 `2*289 + 4*289 = 1734` 字节,另外还有两张 16×16 位图(各 32 字节)
和若干标志。

外层:

```text
u8 passCount
passCount × {
    u16 id
    u8  flag
    mask0:  u8 n; n<=32 ? n × u8(nibble 编码) : 32 字节原始位图
    mask1:  同上
    u8 mode
    if mode == 0xFF:            // 统一值
        u16 height; u32 color   // 填满 289 个顶点
    elif mode <= 0xEF:          // 调色板 + 位置/索引
        u8 posCount
        mode × { u16 height; u32 color }     // 调色板
        if posCount == 0xFF:
            289 个 cell 依次取索引(位流,每 cell m 位)
        else:
            posCount × u16 cell 位置
            posCount 个索引(位流,每 cell m 位)
    else:                       // 0xF0..0xFE 原始
        289 × { u16 height; u32 color }
}
```

`m = ceil(log2(mode))`,是索引位宽。mask 的每字节是
`highNibble = 16×16 中的字索引(0..15)`,`lowNibble = bit`,
用于标记这一层水面覆盖哪些格子。加载完后再把 16×16 的 mask 展开成
17×17 顶点。

### type 9 `LoadRegionEnvInfo`

```text
u8 envGroupIndex
```

指向 `.map` 的 `SSceneEnvGroup` 下标。

### type 10 `LoadStaticShadow`

```text
u8 n
if n == 0:          // 没有静态阴影
    无数据
elif n <= 0xEF:
    (256 + 16*n) 字节
else:               // 0xF0..0xFF
    4096 字节
```

原始阴影数据,暂未按位解释。

### type 11 `LoadGrass`

```text
u8 typeCount
if typeCount == 0: return

u8 mask[256]                 // 先分配,后填充

typeCount × {                // 每种类型一条
    u16 textureIndex         // 指向 tex 依赖
    u8[7] params             // 默认 [5] = 10;模型/密度/高度等
}

u8 packed
if packed < 某个位宽阈值:
    // 压缩形式:位流 + cell 索引列表
    // 每个列出的 cell 读 1 bit
else:
    typeCount × 32 字节         // 256 个 cell 的位图
```

草地按“类型”组织:每种类型一个 16×16 覆盖位图,外加 7 字节参数
(模型/密度/高度等)和一个贴图索引。压缩形式是“列 cell 索引 + 1 bit
是否存在”的稀疏写法。

## 4. 和 `.map` 的关系

- `.map` 的 `LoadSceneInfo` 决定 `gridWidth × gridHeight` 个区域;
- 区域位图里为 1 的格子才创建 `CMapRegion` 并加载
  `<map目录>/%02d_%02d.rgn`;
- `.rgn` 只负责渲染/地形/碰撞;逻辑区域、刷怪、传送在
  [`.sce`](sce.md);天空/雾在 `.map` 的 `SSceneEnvInfo`。

## 5. 解析建议

1. 先读 `u32 chunkCount`,再按 `{type,offset,size}` 建表;
2. 对每个 chunk `seek(offset)` 后调用对应 `Load*`,不要依赖 `size`;
3. `type 2` 是无 count 的固定 256×i16,最容易用来校验区域尺寸;
4. `type 3/4/5/10/11` 有版本分支,必须把 `.map` 的 version 传进来;
5. `type 6/7` 是变长结构,先读 count,再按 flags/version 决定后续字段;
6. `type 8/11` 含位流/调色板,建议先实现“原始/密集”分支,再补压缩分支。

## 6. 现状

本文已覆盖 0–11 全部 chunk 的读取顺序和变长条件;`SLightData`、
`STerrainGrass`、水面 mask 的**字段命名**还需要结合编辑器/实际渲染继续确认,
但按上面的偏移已经可以完整跳过/导出。
