# 教程模式 - 1.1.6.x

结论:

- `1.1.6.6` / `1.1.6.8` / `1.1.6.10` 三个一测包用的是**同一份**
  5235 字节 `config/guide.xml`,md5
  `f5cd611ff46324815e471d14ed808cec`;
- 这套旧教程代码在 `libShellClient.so` 里完整编译了
  `CGuideMgr`、`CLockWnd`、`CSkipGuideWnd`,以及 20 种 `guide.xml`
  指令,但 **1.1.6.x 发布版没有把它接进实际流程**:
  `CGuideMgr` 构造函数/`Start` 只有 vtable/relocation 引用,
  没有找到实例化或调用点;
- 旧教程的 UI 也没有在 1.1.6.x 被删:
  `fsj_lockwindow.gui` / `hand.gui` / `fsj_tiaoguozhiyin.gui` /
  `duibai_duihuakuang.gui` 都在包里,并且被 `CGuideMgr::Start` /
  `CreatePlayer1` 直接引用——但这是“死代码里的引用”;
- 1.1.6.x 实际能用的“新手指引”是更简单的:
  `CHelpWnd` + `gui/tex/xinshouzhiyin.tex`(1024×1024),
  主菜单 `B_wenhao` 打开;**设置页 `B_xinshouyindao` 也被接到了
  同一个 `CHelpWnd`,而不是 `CGuideMgr`**(见 §5.1);
- `1.1.7.1` 把旧教程代码/旧 UI/旧对话文本删除或弃用,换成真正接线的
  `CGuideWnd` + `fsj_xinshouzhiyin_duihua.gui` 和 2855 字节的新
  `guide.xml`;
- `1.1.16.1` / `1.1.19` 再把流程扩成 3 个敌人、全屏特效、
  `CreatePlayAndMove` 等,但已经不是 1.1.6.x 的旧系统。

## 1. 版本与文件

| 版本 | `guide.xml` | 旧 `CGuideMgr` 指令 | 教程 UI |
|---|---:|---|---|
| 1.1.6.6 一测 | 5235 B | Step1-4 / Dialog / Countdown / MovePlayer / Finger / Judge1-3 / GoTo ... | `CLockWnd`、`CSkipGuideWnd`、`CWindow3D` 对话、`hand.gui` |
| 1.1.6.8 | 5235 B(同 md5) | 同上 | 同上 |
| 1.1.6.10 一测 | 5235 B(同 md5) | 同上 | 同上 |
| 1.1.7.1 二测 | 2855 B | Step1-3 / Dialog / MoveTarget / JudgeDialog / DirButtonEffect / Wait | `CDialogWnd` + `fsj_xinshouzhiyin_duihua.gui` |
| 1.1.16.1 | 4669 B | 新增 `PlayWndEffect` / `CreatePlayAndMove` | 新系统 |
| 1.1.19 | 4670 B | 3 个敌人、全屏特效 | 新系统 |

1.1.6.6 资源目录里与教程/新手有关的文件:

```text
config/guide.xml                         5235
config/rhythm/xinshouyinyue.mp3.txt        117
gui/cfg/fsj_lockwindow.gui                 456
gui/cfg/hand.gui                           390
gui/cfg/fsj_tiaoguozhiyin.gui              247
gui/cfg/duibai_duihuakuang.gui             853
gui/cfg/fsj_xinshouzhiyin.gui             8038
gui/tex/xinshouzhiyin.tex              4194360   // 1024×1024 raw
music/xinshoubeijing.mp3                  906590
music/xinshouyinyue.mp3                    52574
```

`guide.xml` 根节点是 `<downment>`(引擎里的拼写,不是文档写错)。

## 2. 旧 `guide.xml` 指令集

`CGuideMgr` 构造时把标签名哈希进 `std::map`,分发到成员函数:

| 指令 | 主要属性 | 行为 |
|---|---|---|
| `Step1` | 无 | 硬编码初始化教程场景/玩家/初始领地 |
| `Step2` | 无 | 硬编码第二次场景/领地设置 |
| `Step3` | 无 | 把双方角色对齐到当前领地/节点 |
| `Step4` | 无 | 硬编码创建第二个玩家(对手)和双方领地 |
| `Dialog` | `szTip` | 从 dictionary 取文本,用 `CWindow3D` 世界空间对话框显示;`CLockWnd::OnDialog` 暂停倒计时 |
| `Countdown` | `nNum` `fU` `fV` | `CLockWnd::PlayCountdown(nNum, uv)` |
| `PlayMusic` | `nMusicID` | 从 `CMusicConfig` 取曲目并播放 |
| `StopMusic` | — | 停止教程音乐 |
| `MovePlayer` | `nDir` `fDistance` `nRhythmInv` `nRhythmID` `bSync` `nPlayerID` | 移动玩家/对手;注册 `OnMoveTick`,按 `bSync` 决定是否等移动结束再执行下一条 |
| `MoveCamera` | `fPosX` `fPosY` `nTime` | 相机插值到指定位置/高度 |
| `LimitMoveDir` | `nDir` | 只允许某个方向输入,并设置角色朝向 |
| `Finger` | `WndName` `fOffsetX` `fOffsetY` | 把 `hand.gui` 手指定位到指定按钮(`B_you` / `B_xia` / `B_zuo` / `B_shang`) |
| `StartRhythm` | `nMusicID` | 启动 `CRhythmWnd` 和节奏音乐 |
| `Freedom` | `fDistance` | 自由行动,注册 `OnFreedom` 直到走够距离 |
| `EndRhythm` | — | 停止节奏窗口/音乐 |
| `Judge1` | `nSuccGo` `nErrorGo` | 统计领地格类型,按成功率判断,相对跳步 |
| `Judge2` | `nSuccGo` `nErrorGo` | 同上,针对另一方的领地/角色 |
| `Judge3` | `nSuccGo` `nErrorGo` `nPlayerID` | 等 `OnJudge` 判定指定玩家的节奏结果,再相对跳步 |
| `GoTo` | `nStep` | 相对当前步骤跳转,可以负数循环 |

`nDir` 与后续版本一致:

```text
0 = 左
1 = 右
2 = 上
3 = 下
```

旧 `Step1/2/3/4` **不读 XML 属性**,位置、领地大小、角色都由 C++ 里的
`CSnakeConstant` / `CGameScene` 固定;这也是它比 1.1.7.1 更难改的原因。

## 3. 旧教程流程(按 `guide.xml`)

1. **开场**:`Step1` + `Dialog 10000000/10000001` +
   `Countdown 3` + `PlayMusic` + `MovePlayer 右 300` +
   `StopMusic` + `Dialog 10000002` + `MoveCamera`。
2. **向右画节奏线**:`Step2` + `Dialog 10000003` +
   `LimitMoveDir 右` + `Finger B_you` + `Countdown` +
   `StartRhythm` + `Freedom 300` + `EndRhythm` + `Judge1`。
3. **向下/向左/向上**:重复三次 `Step3`,分别
   `LimitMoveDir 3/0/2`、`Finger B_xia/B_zuo/B_shang`、`Judge2`;
   失败用 `GoTo -10` 回到对应小节。
4. **攻击教学**:`Step4` + 多段 `MovePlayer`(双方各走 80/300/230 等)
   + `Dialog 10000017..10000021` + `LimitMoveDir 左` +
   `Finger B_zuo` + `Countdown` + `MovePlayer 上 230` +
   `StartRhythm` + `Judge3 nPlayerID=1` + `EndRhythm`;
   失败 `GoTo -17` 重试。
5. **防御教学**:第二个 `Step4` + 多段 `MovePlayer` +
   `Dialog 10000022..10000028` + `LimitMoveDir 右` +
   `Finger B_you` + `Countdown` + `Judge3 nPlayerID=0` +
   `EndRhythm`;失败 `GoTo -17`,最后 `Dialog 10000028` 结束。

统计一下旧脚本:

```text
Dialog 28
MovePlayer 15
Countdown 7
StartRhythm 6
EndRhythm 8
Finger 6
LimitMoveDir 6
GoTo 5
Judge1/2/3 5
Step1/2/3/4 7
```

对话文本在 `config/dictionary/1.txt` 的 `10000000..10000028`:

```text
10000000  欢迎来到粉刷匠世界,在这能操控节奏线,形成领域。
10000017  要击败一个玩家,切断他的节奏线就行,我们来试试。
10000022  当敌人过来时,要尽快返回自己领域,才能确保安全。
10000028  好了,已经学习得差不多了,进入实战体验一下吧。
```

这些文本在 1.1.6.6/6.8/6.10 都在;
1.1.7.1 起 `10000001` 被改成“节奏感不错哦,%d个节奏点你命中了%d次”,
旧教程文本只剩在 1.1.6.x 的 dictionary 里。

## 4. 旧教程 UI 对应

`CGuideMgr::Start` 在 1.1.6.6 里直接加载:

```text
gui/cfg/fsj_lockwindow.gui       -> CLockWnd(倒计时/锁屏)
gui/cfg/hand.gui                 -> 手指(由 Finger 指令定位)
gui/cfg/fsj_tiaoguozhiyin.gui    -> CSkipGuideWnd(跳过按钮)
guide.xml                        -> CGuideMgr::OnLoadedEnd
music/xinshoubeijing.mp3         -> 教程背景音乐
```

`CGuideMgr::CreatePlayer1` 再加载:

```text
gui/cfg/duibai_duihuakuang.gui   -> CWindow3DContainer 的世界空间对话框
```

`Dialog` 不创建 2D 窗口,而是:

```text
CWindow3D::AddUnit(..., type=4)
CWindow3DUnit::SetText(...)
CWindow3D::SetVisible(true)
```

也就是头顶气泡/3D 对话框,不是 `fsj_xinshouzhiyin_duihua.gui`。

## 5. “简单指引图”是什么

1.1.6.x 的主菜单 `CGameStart::OnCreated` 会创建:

```text
gui/cfg/fsj_xinshouzhiyin.gui
```

`CGameStart::OnMsgDispatch` 里 `B_wenhao`(问号按钮)会显示
`CHelpWnd`;`CHelpWnd::OnCreated` 直接加载:

```text
gui/tex/xinshouzhiyin.tex
```

这张 1024×1024 的图是四格说明图:

- 碰撞他人轨迹线;
- 切断轨迹线可以击败玩家;
- 轨迹线闭合形成新领地;
- 跟随音乐节奏点击方向键加速。

它是**主菜单帮助页**,和 `guide.xml` 的交互教程不是同一个东西。
1.1.6.x 里两者并存,所以“简单指引图取代教程”更准确的说法是:

- 实际玩家最容易看到的是 `B_wenhao` 的四格图;
- 旧 `CGuideMgr` 仍在包里;设置页代码仍绑定 `B_xinshouyindao`,
  但该按钮在发布版 GUI 里被放到了画布外,实际不可见/不可点(见下);
- `EnterRoom` 里还有 `+632` 的 guide flag:置位时会调用
  `CGameStart` 的显示接口,实际也是 `CHelpWnd`,不是 `CGuideMgr`;
  客户端静态代码里没有找到明确的置位点。

### 5.1 `B_xinshouyindao` 为什么看不见

设置页 GUI 是 `gui/cfg/fsj_shezhi.gui`。`CSettingWnd::OnCreated`
仍然会 `GetDlgChild("B_xinshouyindao")`, `OnMsgDispatch` 也仍然
会在该按钮被点击时调用 `CGameAppClient::StartGuide`;但按钮本身
在 `.gui` 里的矩形是:

```text
1.1.6.6     B_xinshouyindao rect=(754000, 456, 162, 62)
1.1.6.8     B_xinshouyindao rect=(754000, 456, 162, 62)
1.1.6.10    B_xinshouyindao rect=(754000, 456, 162, 62)
1.1.7.1     B_xinshouyindao rect=(754000, 456, 162, 62)
```

布局画布是 `1280×720`,`x=754000` 远在画布外。它不是被代码
`SetVisible(false)` 隐藏,而是被**放在画布外的隐藏位置**;
所以:

```text
控件存在 -> GetDlgChild 能拿到
按钮不可见 -> 玩家点不到
OnMsgDispatch 的分支仍在 -> 点下去打开的是 CHelpWnd 简单指引图
```

这就是实测现象:**把 `B_xinshouyindao` 移回画布内、点它,看到的是
四格“新手引导”图,而不是 `guide.xml` 教程。**

设置页里同类的还有音乐/音效开关(`B_yinyue` x=476000,
`B_yinxiao` x=745000)等;实际截图只剩按钮位置/账号,和这个
“画布外停放”的做法一致。

1.1.7.1 的 `fsj_shezhi.gui` 里 `B_xinshouyindao` 仍是
`(754000,456)`,但 1.1.7.1 的 `libShellClient.so` 已经不再
包含 `B_xinshouyindao` 字符串;此时它不光是隐藏,而是彻底
变成死控件。

### 5.2 `StartGuide` 实际打开的是 `CHelpWnd`

`CGameAppClient::StartGuide` 不是 `CGuideMgr::Start` 的包装,
而是:

```text
CGameAppClient + 178  -> CGameStart*
CGameStart + 116      -> CHelpWnd*
CHelpWnd->vtable+196  -> 显示接口
```

`CGameStart` 构造函数里 `+116` 正好就是 `CHelpWnd*`:

```cpp
v9 = new CHelpWnd();
*((_DWORD *)this + 29) = v9;   // +116
```

所以 `B_xinshouyindao -> StartGuide -> CHelpWnd` 是完全接通的;
真正没接线的是旧教程:

- `CGuideMgr::CGuideMgr` 只有 vtable/relocation 引用,
  没有代码 `new CGuideMgr` / 构造调用;
- `CGuideMgr::Start` 同样只有 relocation 引用;
- `guide.xml` 仅在 `CGuideMgr::Start` 里被加载,所以它不会被读;
- `CHelpWnd` 才是 1.1.6.x 实际的新手指引。

也就是说,1.1.6.x 的 `guide.xml` 复杂教程是**完整编译但未接线**的
开发期遗留;发布版把 `StartGuide` 这个入口改成了打开 `CHelpWnd`。
这正好对应“发布前被简单指引图取代”。

## 6. 1.1.7.1 的重写

1.1.7.1 不是给旧 `guide.xml` 打补丁,而是换了系统:

| 项目 | 1.1.6.x | 1.1.7.1 |
|---|---|---|
| `guide.xml` | 5235 B,20 种指令 | 2855 B,11 种指令 |
| 场景 | `CEndlessScene` + `CGameScene` | `CGameSceneClient`(type 3) |
| 对话 | `CWindow3D` + `duibai_duihuakuang.gui` | `CDialogWnd` + `fsj_xinshouzhiyin_duihua.gui` |
| 手指 | `hand.gui` + `Finger` | `DirButtonEffect`(方向键高亮) |
| 跳过 | `fsj_tiaoguozhiyin.gui` + `CSkipGuideWnd` | 无旧跳过窗口 |
| 倒计时 | `CLockWnd` | `Countdown` 仅解析属性 |
| 判定 | `Judge1/2/3` 看领地格 | `JudgeDialog` 看命中率/长按/点击次数 |
| 新手图 | `CHelpWnd` + `xinshouzhiyin.tex` | 删除 |
| 手动入口 | 设置页 `B_xinshouyindao`(GUI 中在画布外,实际不可见) | 字符串已不存在 |

1.1.7.1 的 `CGuideMgr::Start` 日志是
`------------ Start Guide ------------`,
创建 `CDialogWnd` 后播放 `fx/loop`,不再加载 `fsj_lockwindow.gui`、
`hand.gui`、`fsj_tiaoguozhiyin.gui`、`duibai_duihuakuang.gui`。
1.1.7.1 的 `CGuideMgr` 只注册:

```text
Step1 Step2 Step3
Dialog JudgeDialog MoveTarget Wait
DirButtonEffect MoveCamera Countdown GoTo
```

`1.1.16.1` / `1.1.19` 在这个新系统上继续加:

```text
PlayWndEffect      全屏特效
CreatePlayAndMove  创建敌人 + 脚本移动
Move               敌人移动子节点
```

1.1.19 的 `guide.xml` 有 3 个敌人、3 个全屏特效、8 段 `MoveTarget`,
比 1.1.7.1 复杂,但已经不再是 1.1.6.x 的“多方向 + 自由节奏 + 攻防
Judge1/2/3”旧流程。

## 7. 结论

- 1.1.6.x 的旧教程**代码完整**,但发布版**没有接线**:
  `CGuideMgr` 没有实例化,`guide.xml` 不会被加载;
- 它比 1.1.7.1 的正式教程更复杂:28 段对话、15 次脚本移动、
  4 方向节奏线、攻防两段 `Step4`、5 个判定跳转;
- 旧 UI 在 1.1.6.x 包内**没有被删**,但只被死代码 `CGuideMgr` 引用;
- 1.1.6.x 实际的新手指引是 `CHelpWnd` 四格图;
  `B_xinshouyindao` 按钮虽然被放到画布外,但即使移回来,
  它调用的 `StartGuide` 也只是再打开 `CHelpWnd`,不会进入旧教程;
- 旧教程唯一可行的启动方式是 native 侧手动构造 `CGuideMgr` 并调
  `Start`,仅改 `.gui` 无法触发。
