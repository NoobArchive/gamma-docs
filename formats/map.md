# `.map` 渲染地图

`.map` 是渲染/地形地图,负责依赖表、环境/天空、区域网格和 `.rgn` 索引。
逻辑场景(区域/刷怪/传送/事件)是另一套 [`.sce`](sce.md);
区域块本身的 chunk 布局见 [`rgn.md`](rgn.md)。

> 实现:`Gamma::CMapFile`(`OnReadIndexData` / `LoadSceneInfo` /
> `LoadTileSetInfo`)、`Gamma::CMapFileScene`(`OnLoadedEnd` /
> `OnCameraSetupEnvironment`)、`Gamma::CMapRegion`。

## 1. 文件头

`.map` 用 `CCommonFileHead`:

```text
u32 type            "map\0"
u32 version         0x2728 / 0x2729 / 0x272A / 0x272B / 0x272C ...
u32 depCount
dep[depCount]:
  u32 tag           "ams\0" / "ans\0" / "tex\0" / "eft\0" / "gfx\0" / 0xFFFFFFFF
  u32 nameCount
  nameCount × { u32 charCount; charCount × u16 UTF-16LE }
u32 extraSize       之后整个地图数据区的字节数
```

依赖名是相对资源根的路径,反斜杠/正斜杠都有。通常的 tag 顺序是:

```text
ams  → 模型
ans  → 骨架/动画集
tex  → 贴图
eft  → 特效
gfx  → shader
```

样本 `bc_cf1_c.map`:

```text
6d 61 70 00      "map\0"
2a 27 00 00      0x272A
06 00 00 00      depCount=6
61 6d 73 00      "ams\0"
84 00 00 00      nameCount=132
1d 00 00 00      第一个名字 29 个 UTF-16 字符
6d 00 61 00 ...  "map\tile\bf1\mod\cf1_t002.ams"
```

版本低于 `0x271B`(没有草地)时 `CMapFile::OnReadIndexData` 会直接
抛 `Lower version!!`,不是兼容旧格式。

`extraSize` 在样本里等于“文件剩余全部字节”:
头之后的内容整体就是 `extra`,没有单独的 main data。

## 2. 地图 chunk 索引

`extra` 开头是地图级 chunk 表:

```text
u32 chunkCount
chunk[chunkCount]:
  u8  type
  u32 offset        绝对文件偏移
  u32 size
```

`OnReadIndexData` 只支持两种:

| type | 函数 | 内容 |
|---:|---|---|
| 0 | `LoadSceneInfo` | 网格尺寸、环境组、区域位图、`.rgn` 列表、压缩格数据 |
| 1 | `LoadTileSetInfo` | 地表/草地/水面贴图组、terrain set 参数 |

`type > 1` 被忽略。

样本 `bc_cf1_c.map` 的 `extra` 开头:

```text
03 00 00 00            chunkCount=3
00 3c 3c 00 00 97 0e 00 00    type=0 offset=0x3c3c size=0x0e97
01 d3 4a 00 00 80 06 00 00    type=1 offset=0x4ad3 size=0x0680
0c 0c c6 fd ...               第三条记录与 chunk0 数据重叠
```

这里有一个实际存在的格式怪癖:这批地图(0x2728–0x272C)都写
`chunkCount=3`,但真正有效的只有 type 0/1 两条;第三条的
`type/offset/size` 正好落在 chunk0 的头 9 字节上,`type` 等于
`gridWidth`(4–20),所以引擎读完会直接忽略它。
解析器应按“最多两条有效记录”处理,不要因为第三条是垃圾就认为文件坏了。

## 3. `LoadSceneInfo`

按 1.3.3 的读取顺序:

```text
u8  gridWidth           // 区域数 X
u8  gridHeight          // 区域数 Y
u16 a                   // 每区域像素/格尺寸一类,未命名
u16 b
u8  flag
u32 c
u32 d
u8[64] e
u8  f
u32 ×10                 // +180..+216
if version > 0x272A:
    u8[16]              // +220
    u8[16]              // +236
u32 fxCount
fxCount × {
    u32 id
    u16 depIndex
    string name         // UTF-16 → UTF-8
}
u8 envGroupCount
envGroupCount × {
    u16 envCount        // 默认 4;仅 version > 0x272C 时读
    envCount × 88 字节 SSceneEnvInfo
}
u32 ×5                  // +300/+304/+308/+312/+316
if version > 0x272B:
    u32 ×6              // +276..+296
u16 skyBoxDepIndex      // 写 +320,指向依赖表
u32 g                   // +324
u32 h                   // +328
```

两个样本可以校验字段起点:

```text
bf_emeng01_c(4×4 区域):
04 04 | 00 00 | c4 00 | 20 | ff 80 0c 0c | 25 06 c1 3e
= 4×4, a=0, b=0x00C4, flag=0x20, color=0x0C0C80FF, f32≈0.377

bc_cf1_c(12×12 区域):
0c 0c | c6 fd | dd 00 | 20 | ff 80 0c 0c | f8 53 e3 3e
= 12×12, a=-570, b=221, flag=0x20, color=0x0C0C80FF, f32≈0.444
```

`a`/`b`/颜色/浮点的具体语义(雾、环境最小/最大值等)还没命名,
但偏移顺序稳定。

然后:

```text
regionMask[ceil(gridWidth*gridHeight / 8)]   // 每区域 1 bit
for each set bit:
    16 × u32                                  // 区域边界/法线用的数据
if version > 0x2728:
    u16 compressedSize
    zlib 解压 4 * (gridWidth*gridHeight) * 256 字节
    // 每区域 256 个 u32 的格数据
```

之后才创建 `CMapRegion` 并拼 `.rgn` 路径:

```text
<map目录>/%02d_%02d.rgn
```

`gridWidth/gridHeight` 是区域数,每个区域 16×16 格;例如
`bc_cf1_c.map` 对应 `bc_cf1_c/00_00.rgn` 等。

### `SSceneEnvInfo`(88 字节)

| 偏移 | 类型 | 含义 |
|---:|---|---|
| `+0..+8` | 3×f32 | 太阳方向 |
| `+12/+16` | u32 | 颜色 |
| `+20` | f32 | 亮度/alpha 系数 |
| `+24` | u32 | 颜色/参数 |
| `+28` | u32 | 颜色 |
| `+32/+36` | f32 | 系数 |
| `+40` | string | 时间相位名(`nMidnight` / `nMoning` / `nNoon` / `nDusk`) |
| `+44/+48` | u32 | 颜色 |
| `+52` | f32 | 混合系数 |
| `+56` | string | 天空纹理(依赖表索引) |
| `+60` | string | 空/保留 |
| `+64` | string | 云层纹理(依赖表索引) |
| `+68` | string | 空/保留 |
| `+72` | u32 | 颜色 |
| `+76..+84` | 4×u32/f32 | 其它环境参数 |

旧版本(`version <= 0x272C`)的相位名来自静态表 `nMidnight` / `nMoning` /
`nNoon` / `nDusk`;新版本从 `+40` 读字符串。`nMoning` 是引擎拼写错误,
不是文档写错。详见 [`../features/skybox.md`](../features/skybox.md)。

## 4. `LoadTileSetInfo`

这个 chunk 管理“地表贴图/草地贴图/水面贴图 + terrain set 参数”:

```text
u16 terrainTexGroupCount
terrainTexGroupCount × { u16 texCount; u16 tilesPerRow }
// 贴图按组加载,每组 texCount 张,按 tilesPerRow 分组

u16 a
u16 b
u16 grassTexCount
grassTexCount × { u32 flags; u16 count }
// 之后是 count 个 tex 依赖索引

if version > 0x2727:
    u16 waterGroupCount
    waterGroupCount × {
        u16 a; u16 b; u16 c        // 6 字节组头
        u16 count
        count × 6 字节              // 水面贴图/参数
    }

if version > 0x2729:
    // 不从这里读:把依赖表里“水面/地形”那组名字复制到 +448

u32 terrainSetCount
terrainSetCount × {
    u8 layerCount
    u8 propCount
    propCount × {
        u32 key                 // "ams" / "ans" / "eft" 一类的 4CC
        u16 value
        // 按 key 再读 string / 4CC 数据
    }
}
```

`terrainSet` 是给一块地形挂模型/骨架/特效的“组合单元”;
键值对里的 `ams/ans/eft` 与依赖表对应,不是文件名内嵌。

## 5. 和 `.rgn` / `.sce` 的分工

- `.map`:依赖表、环境/天空、区域网格、`.rgn` 列表、压缩格数据;
- `.rgn`:单个 16×16 区域的高度/贴图/模型/水/草/阴影,见 [`rgn.md`](rgn.md);
- `.sce`:逻辑区域、刷怪、传送、事件、墨水,见 [`sce.md`](sce.md)。

## 6. 解析建议

1. 先用 `CCommonFileHead` 解析依赖表,保留 `ams/ans/tex/eft/gfx` 的索引;
2. 读 `extraSize`,把后续数据当成 chunk 表;
3. 先读 type 0 的 `gridWidth/gridHeight` 和区域位图,再按位图拼 `.rgn`;
4. type 0 的 `fxCount/envGroupCount` 之后有大量固定字段,按版本分支;
5. type 1 的贴图组依赖 `tex` 表,terrain set 依赖 `ams/ans/eft` 表;
6. `.rgn` 的 chunk 读取不要用 `size` 限界,按字段读到段尾。
