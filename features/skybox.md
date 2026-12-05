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

从 `SSceneEnvInfo::Ctor` / `InterpolateRegionEnv` 能确认的字段:

| 偏移 | 类型 | 含义 |
|---:|---|---|
| `+0..+8` | 3×f32 | 太阳方向(插值后归一化) |
| `+12` | u32 | 颜色 1 |
| `+16` | u32 | 颜色 2 |
| `+20` | f32 | 强度/系数 |
| `+28` | u32 | 颜色 3 |
| `+32/+36` | f32 | 两个系数 |
| `+44/+48` | u32 | 颜色 4/5 |
| `+52` | f32 | 混合系数 |
| `+56/+60/+64/+68` | 4×string | **天空盒/云层纹理资源名** |
| `+72` | u32 | 颜色 6 |
| `+76..+84` | 3×f32 | 其它环境系数 |

`+56..+68` 这四个字符串就是 `OnCameraSetupEnvironment` 里加载的 4 张
天空纹理;`SetSkyTexture` 把它们分成两组(各带一个 factor)送给
`CSkyRenderable`。

`SSkyBox` 的 56 字节则包含天空盒本身的旋转/颜色/开关等参数;
`ResetSkyBox` 会把它复制到 `CSkyRenderable+88..+140`。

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
