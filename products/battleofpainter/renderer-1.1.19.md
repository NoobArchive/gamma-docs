# 模型渲染在 1.1.19 前后的变化

结论:1.1.19(engine `24732`)把渲染器往“按相机启用的 deferred render +
shadow 重构”方向改了一版;1.1.16.1 / 1.1.7.1 还是旧的 deferred 路径。
1.3.3 的渲染器默认值没有继续降,但 `role/tex` 大面积从 raw BGRA
换成 ATF/ETC 压缩,部分模型贴图还从 512 降到 256,所以正式版看起来
反而更糊。客户端配置里没有对应开关,能动的只有调试命令
`/boolopt`、`/intopt`。

> 样本:
> `旧版本/[170914]粉刷匠-1.1.7.1-二测初版`、
> `旧版本/[171030]粉刷匠-二测-1.1.16.1-Full`、
> `旧版本/[171116]粉刷匠大作战1.1.19`。
> 版本号来自 `etc/version.inf`,对照
> [`../../features/engine-versioning.md`](../../features/engine-versioning.md)。

## 1. 二进制差异

用 `readelf -sW` 对比 1.1.16.1 与 1.1.19 的 armeabi-v7a
`libShellClient.so`,和渲染直接相关的增减:

### 1.1.19 新增

| 符号 | 作用 |
|---|---|
| `CCamera::EnableDeferredRender(u16,u16)` | 给相机写 deferred 的宽/高 |
| `CCamera::IsDeferredRenderEnable()` | 查询相机 deferred 是否启用 |
| `CLight::SetShadowBias(float)` | 阴影 bias |
| `CSubMesh` 的新 GLSL 采样器字符串 | `sampler2DShadow`、`sampler2DArrayShadow`、`samplerCubeShadow` |
| `CGameRenderObject::AddEffect(...)` | 给玩家/物件渲染对象挂特效 |
| `CPlayerClient::GetRenderObject()` | Lua 侧取渲染对象 |
| `CRhythmWnd::SetTextureByPlayerChoice()` | 按玩家选择换节奏纹理 |
| `CSnakeConstant::GetLimitModeOpenSkinID/GetTeamModeOpenSkinID` | 新模式皮肤 ID |

### 1.1.16.1 有、1.1.19 删除

| 符号 | 作用 |
|---|---|
| `CRenderbleCollector::SetDeferredSize(u16,u16)` | 旧的 deferred 缓冲尺寸设置 |
| 旧版 `texture2D(...)` shader 片段 | 1.1.19 改为新的 sampler/shadow 写法 |

`CSubMesh::RenderImp` 在 1.1.19 里明确用:

```c
if (CCamera::IsDeferredRenderEnable(camera))
    pass = 2;      // deferred
else
    pass = 1;      // forward
```

而 `CCamera::EnableDeferredRender` 在这份 1.1.19 客户端里**没有找到
直接调用点**,相机 +804/+806 的宽高默认是 0,所以
`IsDeferredRenderEnable()` 返回 false,模型走 forward pass。
1.1.16.1 则还有 `CRenderbleCollector::SetDeferredSize` 这套旧
deferred 初始化,路径不同,最终像素结果(光照、阴影、透明)就会不一样。

这能解释“同一套 `.ams/.anf`、同一张图,1.1.19 看起来模型渲染变了”:
格式没变(`.ams` 仍是 0x2716/0x2717,`.anf` 0x2711),变的是渲染路径。

## 2. 1.3.3 反而更糊?先看资源

1.3.3.4.7 的 `CRenderer::CRenderer` 默认值和 1.1.19 **完全一样**:

```text
bool 3/4 = 1, bool 5 = 1, bool 18 = 1, bool 1/2 = 1, bool 16 = 1
int 0 = 2, int 2 = 100, int 3 = 1600, int 4 = 1024,
int 5 = 8, int 6 = 2
```

`CGameAppClient::OnStarted` 也基本一样,只是 1.3.3 少了
`SetStringOption(0, ".tex")`,并增加 `MusicLoadPath`/`ChannelShare`/
`ShowDebugInput`。所以“正式版看起来更糊”不是渲染器默认值被调低。

差异在 `role/tex` 资源:

| 文件 | 1.1.19 | 1.3.3 |
|---|---|---|
| `p_033_t01..t04` | 256×256, `format=3` raw, 262200 B | 256×256, `format=0` ATF/ETC, 32884 B |
| `p_030_t01` | 256×256 raw, 262200 B | 256×256 ATF, 32884 B |
| `obj_003_t01` | 256×256 raw, 262200 B | 256×256 ATF, 32884 B |
| `map_006_t01` | 256×256 raw, 262200 B | 256×256 ATF, 32884 B |
| `map_005_t01` | 512×512 raw, 1048632 B | **256×256** ATF, 32884 B |
| `map_001/003/004_t01` | 512×512 raw, 1048632 B | **1024×1024** ATF, 524422 B |

统计上:

- 1.1.19 `role/tex` 126 个,其中 15 个 raw `format=3`;
- 1.3.3 `role/tex` 233 个,只剩 2 个 raw;其余是 ATF/ETC;
- 同名角色贴图从“无压缩 BGRA”换成“块压缩 ETC/DXT”,体积从
  262 KB 降到 32 KB,视觉上就是色块/渐变/透明边缘更容易糊。

模型几何也有选择性变化:

| 文件 | 1.1.19 | 1.3.3 |
|---|---:|---:|
| `map01.ams` | 111432 | 251712 |
| `obj_03.ams` | 279816 | 45184 |
| 大多数 `p_*.ams` | 基本不变 | 基本不变 |

所以 1.3.3 的“画质降低”更像是**资源侧压缩/部分降分辨率**,
不是 `client_config.xml` 或 `SetBoolOption` 的全局质量档位。
要恢复只能换回 1.1.19 的 `role/tex`/`.ams`,或者在打包时保留
raw/更高分辨率贴图。

## 3. 配置在哪里

`client_config.xml` 没有渲染质量键;1.1.16.1 → 1.1.19 的
`client_config.xml` 唯一实质变化是删掉了 `<ServerList>`。

1.1.19 起客户端有 `CClientCmdMgr`,可以用:

```text
/boolopt 6 1      # 置 eRBO_EnableDeferred 位
/boolopt 6        # 清掉该位(注意 0 参数 bug)
/intopt 0 0       # 关阴影
/intopt 0 3       # 最高阴影等级
/intopt 1 1       # 阴影等级特例
/intopt 3 1600    # 高等级阴影贴图尺寸(默认)
/intopt 4 1024    # 等级 1 的贴图尺寸(默认)
/boolopt 7        # 阴影过滤/质量位(未注册常量,但阴影代码会读)
/boolopt 16       # 关法线贴图
```

注意 `/boolopt <type> 0` 因为 Lua 字符串比较 bug 仍然会设成 true;
关闭要写 `/boolopt <type>`(不带第二个参数)。`/framelimit` 同理。

1.1.16.1 的 Lua 层没有 `CClientCmdMgr`,没有这些命令;要对照只能在
1.1.19 里改,或者分别截同一场景/同一模型。

## 4. 古域2 的图形设置

`D:\game\guyu2\usr\GameConfig.ini` 是端游的设置文件:

```ini
[Graphic]
AntiAliasLevel = 0
ColorBit = 32
EnableBlur = 1
ForceFixPipe = 0
FrameRatioLimied = 1
Freq = -1
Height = 800
MipmapLodBias = 1.00
ModelLimited = 200
ShadowMapLevel = 2
VSync = 1
WaterReflect = 1
WaterRefract = 1
Width = 1280
[Sound]
Music = 1
MusicVolume = 50
Silence = 0
Sound = 1
SoundVolume = 100
```

这些值由 `CBaseAppClient` 的 `GetShadowMapLevel`/`SetShadowMapLevel`、
`GetModelLimited`、`SetGlobalMipmapLodBias`、`EnableMusic`/`EnableSound`/
`ForceSilence`、`ForceFixPipe` 等方法读写;渲染器底层再落到
`SetBoolOption`/`SetIntOption`。手游没有 `GameConfig.ini`,所以
`/boolopt`/`/intopt` 是同一套枚举的“裸接口”:

- 能对上的是 bool 0/1/2/6/16/18、int 0/1/3/4 等;
- 音频 3/4/17 不是古域2 的 `Music/Sound/Silence` 包装,见
  [`debug-features.md`](debug-features.md) §6;
- `AntiAliasLevel`、`ModelLimited` 在粉刷匠里没有找到对应读取点。

## 5. 建议的验证顺序

1. 用 1.1.19 同一场景/同一模型截图;
2. `/intopt 0 0` 关阴影,看差异是否消失;
3. `/boolopt 6 1` 再 `/boolopt 6`,看 deferred 位是否改变;
4. `/boolopt 16` 关法线贴图;
5. `/boolopt 7` 切换阴影过滤位;
6. 如果都不变,差异就来自 1.1.19 的 shader/deferred 重构本身,不是
   运行期配置能切回去的;只能在代码层恢复旧路径或改 shader。
