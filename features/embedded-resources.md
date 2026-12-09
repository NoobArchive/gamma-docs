# 二进制内嵌资源

这里的“内嵌资源”指直接编译进 `libShellClient.so` / `ShellClient.exe` /
`Gamma*.dll` 的字节数组,不是 `assets/`、`.r`、`.pkg` 里的正常资源。

> 已提取产物在 `Gamma引擎相关/assets-embed/`。
> 本文记录扫描方法、偏移和格式,便于换版本重扫。

## 1. 扫描方法

对二进制做三类扫描:

1. 文件签名:
   - JPEG:`FF D8 FF E0/E1/DB/EE`
   - PNG:`89 50 4E 47 0D 0A 1A 0A`
   - DDS:`DDS `、BMP:`BM`、GIF、KTX/PVR、TTF/OTF
2. 代码里的内存文件路径:`memory:/`
3. zlib 流:`78 01/9C/DA`,尝试解压并看输出头

`memory:/<name>/<size>` 是 Gamma 引擎的“内存文件”虚拟路径;
`CResourceManager` 会把它当成普通文件加载。

## 2. 粉刷匠 1.3.3 `libShellClient.so`

### 2.1 图片:只有 3 个 JPEG

| 符号 | 文件偏移 | 长度 | 尺寸 | 用途 |
|---|---:|---:|---:|---|
| 默认 GAMMA logo | `0x5283A0` | 8293(8292 JPEG + `00`) | 256×128 | 启动/加载默认 logo |
| `SWaterVert::s_szWaterTex` | `0x503A6C` | 56452 | 256×256 | 水面基础法线图 |
| `SWaterVert::s_szGerstnerLookUpTable` | `0x501C24` | 7744 | 256×128 | Gerstner 波查找表 |

两个水面资源的数组前面都有长度字段:

```text
0x503A68  u32 = 56453   // JPEG 长度 + NUL
0x503A6C  JPEG ...
0x501C20  u32 = 7745    // JPEG 长度 + NUL
0x501C24  JPEG ...
```

对应代码:

- `CWaterTexture::GetBaseWaterTexture()` @ `0x31B070`
  → `memory:/<s_szWaterTex>/56453`
- `CWaterTexture::GetGerstnerLookUpTable()` @ `0x31B160`
  → `memory:/<s_szGerstnerLookUpTable>/7745`

除此之外没有 PNG / DDS / BMP / GIF / KTX / TTF / OTF / 音频签名。
`BM`、`RIFF`、`PK`、`OTTO` 的命中都是代码或压缩数据误报。

### 2.2 编译着色器:67 个 zlib 块

`.so` 里还有 67 段 zlib 数据,解压后全部以:

```text
03 00 00 00 07 00 00 00  "_OPENGL"
```

开头,是 Gamma 自己的 **编译后着色器容器**,不是 GLSL 文本。
每段前面有一个 `u32 compressedSize`,后面紧跟 `78 DA`。

命名表 `s_szShellShader` 只有 7 项:

| 偏移 | 名字 |
|---:|---|
| `0x5260F8` | `manor.inl` |
| `0x526676` | `manor_fade_out.inl` |
| `0x526E22` | `background.inl` |
| `0x5271EE` | `player.inl` |
| `0x5276DA` | `manor_shadow.inl` |
| `0x5279D0` | `video.inl` |
| `0x527F58` | `debug.inl` |

另外 60 段集中在 `0x4D7E9C`–`0x501544`,没有符号名,按偏移命名。
完整清单见:

```text
assets-embed/shaders_1_3_3/manifest.tsv
assets-embed/shaders_1_3_3/*.inl / shader_*.bin
```

### 2.3 其他

- 字体不内嵌:`CFontModule::OnLoadedEnd` 从包里的字体文件 `FT_New_Memory_Face`,
  失败时回退到 Java `GammaFontModule`;
- 二维码 `CGameAppClient::Qrcode` 的 `memory:/` 是运行时生成,不是静态资源;
- 视频/更新相关 `memory:/` 也是运行时路径。

## 3. 古域2 `ShellClient.exe` / `Gamma*.dll`

扫描对象:

```text
bin/release/ShellClient.exe
bin/release/GammaGraphic.dll
bin/release/GammaGUI.dll
bin/release/GammaEffect.dll
bin/release/GammaCommon2.dll
bin/release/GammaAudio.dll
bin/release/GammaNetwork.dll
bin/release/GammaMp3.dll
```

结果:

- **没有** JPEG / PNG / DDS / BMP / TTF / OTF 内嵌资源;
- **没有** `memory:/` 字符串,也没有 `CWaterTexture` / `SWaterVert` /
  `Gerstner` 相关的内嵌水面纹理;
- **没有**可解压的 zlib 着色器块。

也就是说,PC 版没有像手游那样把水面法线/查找表/默认 logo 编译进 native;
这些资源走 `data/*.pkg`(以及 `shader.pkg`)或外部文件。

### 3.1 PE 资源

`ShellClient.exe` 里只有常规 Windows 资源:

| 类型 | 内容 |
|---|---|
| `RT_ICON` (3) | 5 个图标:1128 / 4264 / 9640 / 16936 字节 |
| `RT_GROUP_ICON` (14) | 2 个图标组 |
| `RT_VERSION` (16) | 版本信息 |
| `RT_MANIFEST` (24) | manifest |

`Gamma*.dll` 只有 `RT_VERSION` + `RT_MANIFEST`。

图标已导出到:

```text
assets-embed/guyu2_pe_icons/
  group_104.ico        // 16/32/48/64
  group_108.ico        // 16
  icon_*.dib           // 原始 RT_ICON 数据
```

## 4. `CCommonFileHead` 内嵌资源扫描结果

结论:**没有找到**。

扫描范围:

- `旧版本/` 里 1.1.6.6 / 1.1.6.8 / 1.1.6.10 / 1.1.7.1 / 1.1.16.1 /
  1.1.19 / 1.1.20 / 1.1.24 / 1.2.3 / 1.3.0.1 / 1.3.2 的
  `libShellClient.so`(armeabi + armeabi-v7a);
- 1.3.3、爆彩童话、全民猎妖、雷霆射击、贪吃蛇乐园、snake、
  `areallycursedaarch64remake` 的 `libShellClient.so`;
- 古域2 的 `ShellClient.exe` 和 `Gamma*.dll`。

判定条件:

```text
type in tex\0 / ams\0 / ans\0 / anf\0 / mtr\0 / gui\0 /
        eft\0 / map\0 / gfx\0 / font\0 / sce\0 / rgn\0 / eqp\0
0x2400 <= version <= 0x2900
depCount <= 64
每个 dep: tag + nameCount + UTF-16 名字表
dep 之后 u32 extraSize 且 extraSize <= 剩余文件
```

全部未命中。也就是说:

- 这些 native 二进制里没有完整的 `.gui` / `.tex` / `.ams` 资源;
- 游戏资源仍然来自 `assets/*.r`、`assets/config/...`、`data/*.pkg`;
- 前面提到的 3 个 JPEG 和 shader 块是**裸数组**,不是 `CCommonFileHead`。

## 5. 全民猎妖的更新界面:硬编码,不是 `.gui`

全民猎妖 0.0.45.1 的 `libShellClient.so` 没有使用外部 `.gui` 做更新界面;
它是 `CLoadingUI` 手写的 2D 渲染。

关键符号:

| 符号 | 地址 | 作用 |
|---|---:|---|
| `CLoadingUI::CLoadingUI` | `0x1CD9C8` | 加载纹理/字体/字符串 |
| `CLoadingUI::Render` | `0x1CC218` | 手动画全屏、进度条、百分比、状态文字 |
| `CLoadingUI::SetProgress` | `0x1CD814` | 更新进度与状态文本 |
| `CLoadingUI::OnLoadingMsg` | `0x1CBFBC` | 切换 loading 状态 |
| `CGameAppClient::CreateLoadinUI` | `0x1C815C` | `new CLoadingUI` |
| `CGameAppClient::GetLogoImageInfo` | `0x1C83C8` | 读 `logo%d.jpg` / `logo%d.inf` |

`CLoadingUI` 构造函数从 `EtcPath` 拼出 5 张纹理:

```text
loading_0.tex
loading_2.tex
loading_3.tex
loading_4.tex
loading_1.tex
```

这些文件在 APK 的 `assets/etc/` 下,是外部资源;不是内嵌字节数组。
更新文字来自 `CGameAppClient::GetString("update"/"quit"/"checkversion"/
"updateapp"/"extractres"/"updateres"/"loadingres" ...)`,进度文字是
`Render` 里直接 `sprintf("%.2f%%")`。

`Render` 里可以看到:

- `RenderNormalRect` 画黑色全屏背景;
- `RenderNormalRect` 画进度条底/进度条;
- `CSmthFont::DrawText` 画状态文字、百分比、按钮文字;
- `RenderNormalRect` 画按钮。

没有 `CGWnd::CreateFromRes`、没有 `.gui` 文件名、没有 GUI 资源加载。
所以“更新界面没有外部 `.gui`”不是资源丢失,而是这个项目把更新 UI
写成了 native `CLoadingUI`。

> 注意:`assets/etc` 里的 `loading_*.tex` 仍然是普通 `.tex`,
> 和 `gui/cfg/loading.gui`(游戏内 loading)不是同一个东西。
> `GUIResPath gui/cfg/` 那串配置是正常的游戏 UI 路径,不参与更新界面。

## 6. 复核脚本思路

```python
# JPEG
for off in find_all(b"\xff\xd8\xff"):
    end = b.find(b"\xff\xd9", off) + 2
    save(b[off:end])

# zlib shader
for off in find_all(b"\x78\xda"):
    out = zlib.decompressobj().decompress(b[off:])
    if out.startswith(b"\x03\x00\x00\x00\x07\x00\x00\x00_OPENGL"):
        save(out)
```

注意:

- JPEG 需要用 `FF D9` 找结尾,不要按固定长度截;
- zlib 块前的 `u32` 是压缩长度,不是解压长度;
- 水面 JPEG 和 shader 块都可能有 4 字节对齐填充,不要把它们算进资源。
