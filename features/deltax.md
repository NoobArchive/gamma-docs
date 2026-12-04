# DeltaX 是什么,以及它出现在哪里

> 结论:**DeltaX 不是 Gamma 引擎的名字**。它是 AS3 侧的
> 应用/UI 框架 + C++ 原生绑定层,主要活在 `DeltaxCpp.swf` 和
> `Main.swf` 的 ABC 里;Android 早期的 `libDeltaxAdapter.so` 只是
> 启动适配器,后来改名 `libAndroidBoot.so`。
>
> 样本:
> - 全民猎妖 0.0.45.1(AS3)
> - 雷霆射击 99.0.47.6(AS3)
> - 爆彩童话 1.1.0.2 / 贪吃蛇乐园 200.0.0 / 粉刷匠 1.1.6.6–1.3.3.4.7(Lua)
> - 古域2 0.9.12.32(Win32,C++)

## 1. 先分清“Gamma”和“DeltaX”

| | Gamma | DeltaX |
|---|---|---|
| 层 | C++ 引擎/运行时 | AS3 应用/UI 框架 + 原生绑定 |
| 代表文件 | `GammaCommon2.dll`、`GammaGraphic.dll`、`GammaGUI.dll`、`libShellClient.so` 的 `Gamma::*` | `DeltaxCpp_*.swf`、`Main_*.swf` 的 `deltax.*` / `deltaxcpp.*` |
| 配置段 | 无 | `version.inf` 的 `[DeltaXCode]` |
| 启动适配 | 无 | `libDeltaxAdapter.so` / `libAndroidBoot.so`(仅 Android 引导) |
| 公开文档 | 只有《古域》宣发 | 没有,纯内部命名 |

`GammaCommon2.dll` 的 248 个导出里没有 `DeltaX`;Win32
`ShellClient.exe` / `GammaGraphic.dll` 里也没有 `DeltaX` 字符串。
**C++ 引擎本身不使用 DeltaX 这个名字。**

## 2. 四种拼写,四个位置

| 写法 | 出现位置 | 说明 |
|---|---|---|
| `DeltaX` | `version.inf [DeltaXCode]`;AS3 类 `DeltaXWindow`、`DeltaXButton`、`DeltaXRenderer`、`DeltaXEvent`… | 段名/类名前缀,大写 X |
| `DeltaxCpp` | 文件名 `DeltaxCpp_<md5>_<ver>.swf`;类 `deltaxcpp.DeltaxCpp` | 实际文件/类名,小写 x |
| `deltax.*` / `deltaxcpp.*` | SWF 里的 AS3 包名 | `deltax.appframe`、`deltax.gui.component`、`deltax.common.event`、`deltaxcpp.graphic`… |
| `libDeltaxAdapter.so` / `DeltaxAdapterEntry` | 早期 Android 前置 | 后期改名 `libAndroidBoot.so` / `AndroidBoot` |

`DeltaXUtils`(`gammaray-py/src/deltaxutils/`)是我们自己的解包工具名,
不是原厂组件;**不能拿它当 DeltaX 存在的证据**。

## 3. 哪些项目真的用了 DeltaX

| 项目 | 脚本 | `[DeltaXCode]` | `bin/release` SWF | Android 前置 | `DeltaX` 字符串 |
|---|---|---|---|---|---|
| 全民猎妖 0.0.45.1 | AS3 | 有,实际 URL | `DeltaxCpp_..._0.0.45.swf` + `Main_..._0.0.45.1.swf` | `libDeltaxAdapter.so` | `libShellClient.so` 里有 `DeltaXCode` |
| 雷霆射击 99.0.47.6 | AS3 | 有,实际 URL | `DeltaxCpp_..._99.0.46.26.4.swf` + `Main_..._99.0.47.6.swf` | `libDeltaxAdapter.so` | 同上 |
| 爆彩童话 1.1.0.2 | Lua | 模板占位 `${DeltaXCodeVersion}` | 无 | `libAndroidBoot.so` | 无 |
| 贪吃蛇乐园 200.0.0 | Lua | 模板占位 `${DeltaXCodeVersion}` | 无 | `libDeltaxAdapter.so`(旧名) | 无 |
| 粉刷匠 1.1.6.6–1.3.3.4.7 | Lua | **没有这个段** | 无 | `libAndroidBoot.so` | 无 |
| 古域2 0.9.12.32 | C++ Win32 | 无 | 无 | 无 | 无 |

两个容易误判的点:

1. **`[DeltaXCode]` 存在 ≠ 这个包在用 DeltaX。**
   爆彩/贪吃蛇的 `version.inf` 里是 `${DeltaXCodeVersion}` 这类模板占位,
   包里没有 `DeltaxCpp.swf`,运行时也没有 AS3 VM。它只是更新器模板的
   残留/占位。
2. **`libDeltaxAdapter.so` 存在 ≠ 这个包在用 AS3。**
   贪吃蛇是 Lua 包,但仍带着旧名的 `libDeltaxAdapter.so`;它只是
   Android 启动前置,和 AS3 运行时不是一回事。

## 4. DeltaX 在 AS3 里到底管什么

### 4.1 `DeltaxCpp.swf`:运行时 + 原生绑定

`DeltaxCpp_ca04..._0.0.45.swf`(113,378 B)和
`DeltaxCpp_62bc..._99.0.46.26.4.swf`(113,473 B)都是 `CWS`
(zlib 压缩)的 SWF。解压后能直接看到:

```text
deltaxcpp.DeltaxCpp
deltax.appframe:BaseApplication
deltax.gui.manager:IGUIManager
deltax.common.resource:IResourceManager
deltax.graphic.render:IDeltaXRenderer
deltax.graphic.texture:IDeltaXTexture
deltax.common.event:DeltaXEvent
deltax.gui.component:DeltaXWindow
...
```

类数量(已有分析):

- `DeltaxCpp` 247 个脚本;
- 149 个 `deltax.*` 接口/框架;
- 13 个 `deltaxcpp.*` 具体实现;
- 85 个根级 `C*`/`I*`/枚举,是 `native` 声明,绑定 `.so` 里的同名
  C++ 类。

文档类是 `deltaxcpp.DeltaxCpp`,基类是 `deltaxcpp.appframe.Application`
(再上接 `deltax.appframe.BaseApplication`)。`DeltaxCpp` 构造函数把
`TableFile.s_TableFileImpCreate` 指向原生 `flash.utils.TabFile`,
AS3 读表走 C++ 的 `CTabFile`。这就是“绑定层”的具体含义。

### 4.2 `Main.swf`:游戏壳也带 DeltaX

`Main.swf` 不是纯游戏逻辑,它同样编译进了 DeltaX 框架:

- `deltax.appframe:BaseApplication`;
- `DeltaXWindow`、`DeltaXRenderer`、`DeltaXButton`、`DeltaXTable`…;
- `webguyu.Game`;
- `webguyu.ui.task:DeltaXTableForTask`。

文档类的关系是:

```text
webguyu.Game extends deltax.appframe.BaseApplication
```

所以 DeltaX 不只服务“C++ 绑定”,它也是游戏壳的 **AS3 应用/UI 基类**。
`Main.swf` 里能看到 1,968 处 `webguyu` 字符串、58 个 `DeltaX*` 标识符;
`DeltaxCpp.swf` 里是 67 个 `DeltaX*` 标识符。

### 4.3 类名前缀

`DeltaxCpp.swf` 里的 `DeltaX*` 族:

```text
DeltaXWindow / IDeltaXWindow
DeltaXButton / IDeltaXButton
DeltaXCheckBox / IDeltaXCheckBox
DeltaXComboBox / IDeltaXComboBox
DeltaXEdit / IDeltaXEdit
DeltaXFrame
DeltaXProgressBar / IDeltaXProgressBar
DeltaXRichButton / IDeltaXRichButton
DeltaXRichWnd / IDeltaXRichWnd
DeltaXScrollBar / IDeltaXScrollBar
DeltaXScrollPane / IDeltaXScrollPane
DeltaXTable / IDeltaXTable
DeltaXTree / IDeltaXTree
DeltaXEvent / DeltaXEventDispatcher
DeltaXRenderer / IDeltaXRenderer
IDeltaXFont / IDeltaXTexture
```

这些就是 AS3 侧的窗口/控件/渲染/事件封装,下面再接 `deltaxcpp.*`
的具体实现和原生 `CGWnd` 等 C++ 类。

## 5. Android 前置:libDeltaxAdapter → libAndroidBoot

早期包:

```text
lib/armeabi/libDeltaxAdapter.so
  文件名: libDeltaxAdapter.so
  入口:   DeltaxAdapterEntry
  全局:   g_ShellClientStartUpFunction
```

后期包:

```text
lib/armeabi/libAndroidBoot.so
  文件名: libAndroidBoot.so
  入口:   AndroidBoot
  全局:   g_StartUpFunction
  源文件: CAndroidBoot.cpp
```

`libAndroidBoot.so` 里没有 `DeltaX` / `Deltax` 字符串,只有
`AndroidBoot`。所以:

- 改名发生在“早期 AS3 包 → 后期 Lua 包”之间,但**不是脚本类型的
  判断依据**:贪吃蛇是 Lua,仍用旧名 `libDeltaxAdapter.so`;
- 爆彩/粉刷匠用 `libAndroidBoot.so`;
- 两者都只是 Android 启动前置,负责把 `libShellClient.so` 拉起来。

## 6. “DeltaX”这个词是怎么来的

能确认的:

- 它不是 Gamma 的引擎名;Gamma 的 C++ 命名空间里没有它;
- 它是 AS3 侧的应用/UI 框架名,类前缀 `DeltaX*`,包名 `deltax.*`,
  原生绑定实现是 `deltaxcpp.*`,入口类 `DeltaxCpp`;
- 更新器把它单独列为 `[DeltaXCode]`,和 `[ShellCode]`(Main.swf)分开
  版本化;
- 公开网络没有 `DeltaxCpp` / `libDeltaxAdapter` / `DeltaXCode` 的
  技术资料,搜索只会命中无关的 Delta 航空/模拟器/编码库;
- 所以“DeltaX”最可能是内部项目代号/框架名,来源没有官方解释。

不要把它写成“DeltaX 引擎”。准确写法是:

> **Gamma 引擎的 AS3 运行时/绑定层(DeltaX)**
>
> 或
>
> **DeltaX(AS3 应用框架 + C++ 绑定层)**

## 7. 证据路径

```text
别的游戏/全民猎妖-百度-0.0.45.1/
  assets/bin/release/DeltaxCpp_ca04..._0.0.45.swf
  assets/bin/release/Main_506e..._0.0.45.1.swf
  assets/version.inf                  [DeltaXCode]
  lib/armeabi/libDeltaxAdapter.so     DeltaxAdapterEntry

别的游戏/雷霆射击--百度/
  assets/bin/release/DeltaxCpp_62bc..._99.0.46.26.4.swf
  assets/bin/release/Main_6412..._99.0.47.6.swf
  assets/version.inf                  [DeltaXCode]

别的游戏/爆彩童话-1.1.0.2-九游/
  assets/version.inf                  [DeltaXCode] 模板占位
  lib/armeabi/libAndroidBoot.so       AndroidBoot

别的游戏/贪吃蛇乐园-200.0.0-官网包/
  assets/version.inf                  [DeltaXCode] 模板占位
  lib/armeabi/libDeltaxAdapter.so     DeltaxAdapterEntry(旧名)

旧版本/粉刷匠-1.1.6.6-一测/
  assets/version.inf                  没有 [DeltaXCode]
  lib/armeabi/libAndroidBoot.so       AndroidBoot

V3-1.3.3/粉刷匠大作战_1.3.3/
  assets/version.inf                  没有 [DeltaXCode]
  lib/armeabi/libAndroidBoot.so       AndroidBoot
```
