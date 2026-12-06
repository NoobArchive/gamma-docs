# 天空盒与默认背景色

粉刷匠 1.3.3 看到的“纯蓝天空”不是天空盒,而是 `CScene::Init` 里写死的
默认背景/环境色。真正的天空盒来自地图 `.map` 的 region environment,
当前客户端包没有可用的 skybox 纹理时就会一直显示这个纯色。

## 1. 默认蓝色 `45B9FE` 的位置

`Gamma::CScene::Init`:

```c
env = this->CreateSceneEnvData();      // this[93]
env[7] = -12207618;                     // 0xFF45B9FE
```

- `-12207618` 的 32 位表示就是 `0xFF45B9FE`(ARGB,alpha=FF);
- 同一处还设置了 `0xFF808080`、`0xFF7FFFFF` 等默认雾/环境色;
- 这个值不是 `client_config.xml` 里的键,也不能用 `/boolopt` 改。

所以没有天空盒时,清屏/背景就是 RGB `45B9FE`。

## 2. 天空盒的数据来源

天空盒参数在地图文件里,不在 `etc/*.xml`:

- `CMapFileScene::OnLoadedEnd` 调用
  `CSkyBox::ResetSkyBox(mapFile + 196)`;`mapFile + 196` 是
  `SSkyBox`(56 字节)的参数块;
- `CMapFileScene::OnCameraSetupEnvironment` 按当前地图 region 和
  `GetTimeOfLogicDay()` 插值 `SSceneEnvInfo`,再从环境里取 4 个纹理名,
  通过 `CResourceManager::CreateResource` 加载;
- 加载完成后调用:
  - `CSkyBox::SetSkyTexture(tex0, factor0, tex1, factor1)`
  - `CSkyBox::SetSkyColor(color0, color1)`
- 真正的绘制在 `CSkyRenderable::RenderImp`;如果
  `CRenderer::GetBoolOption(13)`(`eRBO_DisableSkyBox`)为真,直接不画。

引擎里还留着源码路径字符串:

```text
D:\16a_fenshuajiang\src\engine\cpp\src\GammaKernel\Shader/skybox.inl
```

说明这是 Gamma 内核自带的 skybox shader,不是项目脚本。

## 3. `SSceneEnvInfo`(88 字节)

从 `SSceneEnvInfo::Ctor` / `InterpolateRegionEnv` / `LoadSceneInfo`
能确认的字段:

| 偏移 | 类型 | 含义 |
|---:|---|---|
| `+0..+8` | 3×f32 | 太阳方向(插值后归一化) |
| `+12` | u32 | 颜色 1 |
| `+16` | u32 | 颜色 2 |
| `+20` | f32 | 强度/系数 |
| `+24` | u32 | 颜色/参数 |
| `+28` | u32 | 颜色 3 |
| `+32/+36` | f32 | 两个系数 |
| `+40` | string | 时间相位名(新地图) |
| `+44/+48` | u32 | 颜色 4/5 |
| `+52` | f32 | 混合系数 |
| `+56` | string | **天空纹理**(依赖表索引) |
| `+60` | string | 空/保留 |
| `+64` | string | **云层纹理**(依赖表索引) |
| `+68` | string | 空/保留 |
| `+72` | u32 | 颜色 6 |
| `+76..+84` | 4×u32/f32 | 其它环境系数 |

**不是四个文件,而是“时间相位 × 两层”**:一个 `SSceneEnvGroup` 默认有
4 个 `SSceneEnvInfo`,旧地图的相位名直接来自静态表:

```text
nMidnight
nMoning      // 引擎里的拼写错误,实际是 Morning
nNoon
nDusk
```

`LoadSceneInfo` 对每个 `SSceneEnvInfo` 只填 **两个**纹理索引:
`+56` 天空、`+64` 云层;`+60/+68` 保持空。`OnCameraSetupEnvironment`
再把它们作为两组 `SetSkyTexture(pair0, factor0, pair1, factor1)` 送给
`CSkyRenderable`。所以一个完整天空组最多是 **4 相位 × 2 层 = 8 张**
纹理,不是固定 4 张;实际地图可以只配其中一两张。

`SSkyBox` 的 56 字节则包含天空盒本身的旋转/颜色/开关等参数;
`ResetSkyBox` 会把它复制到 `CSkyRenderable+88..+140`。

## 4. 球形天空,不是六面 cube

`CSkyRenderable::BuildSkyMesh` / `BuildSphere` 生成的是**球面/天空穹顶**
(`SVertexSkyBox`),不是 Minecraft 那种六面 cube。纹理是 2D 天空/云层
贴图,按球面 UV 采样;`skybox.inl` 是它的 shader。

所以布局思路和 OptiFine 的 6 面自定义天空不同:

- 不需要 `up/down/east/west/north/south` 六张图;
- 每个时间相位准备一张天空图 + 一张云层图(可留空);
- 引擎按当前 `TimeOfLogicDay` 在 4 个相位之间插值颜色/亮度;
- 云层是单独一层,可以有自己的颜色/透明度/滚动。

Minecraft 的六面 cube 若要移植,需要把六面烘焙成球面/等距柱状纹理,
或者改 shader/网格,不能直接按六个文件名塞进去。

## 4. 为什么当前包看不到天空盒

- 客户端资源包里没有带 sky 纹理的 `.map`/`.sce` region environment
  (`gx_dump` 里 `map/` 只有 `colour/peise.bmp`);
- 没有地图 region 环境时,`CScene::Init` 的默认色 `0xFF45B9FE` 就一直在;
- `eRBO_DisableSkyBox` 只是“禁用”,不会凭空创建天空盒。

## 5. 怎么配置

### 5.1 正规方式:改地图 region environment

用原版 Gamma 地图编辑器/`.map` 工具,在对应 region 的
`SSceneEnvInfo` 里填:

1. 4 个天空/云层纹理名(`+56/+60/+64/+68`),指向
   `gui/tex/*.tex` 或项目自己的天空图集;
2. 两个天空颜色(`SetSkyColor` 的两个 ARGB);
3. 需要昼夜变化时,给 `SSceneEnvGroup` 配多个时间段的
   `SSceneEnvInfo`,引擎会按 `TimeOfLogicDay` 插值。

这是地图数据,不是 `client_config.xml`/`gac_config.xml` 的字段。

### 5.2 只想换纯色背景

直接改 `CScene::Init` 里的 `0xFF45B9FE` 常量,或 patch 对应指令;
这会影响所有没有天空盒的场景。

### 5.3 调试开关

```text
/boolopt 13 1     # 禁用天空盒(有天空盒时才会看出区别)
/boolopt 13       # 恢复(注意 /boolopt 的 0 参数 bug)
```

`/boolopt 13` 只能开关已有天空盒,不能创建。

## 6. 与古域2的关系

古域2 端游的地图同样有 `SSceneEnvInfo`/`SSkyBox` 这一套;它的
`usr/GameConfig.ini` 里没有 skybox 键,天空盒也是随地图走的。
手游只是把地图资源裁掉/没下发,所以看起来像“只有默认蓝”。
