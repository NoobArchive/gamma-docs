# 教程模式

1.1.6.x 的旧教程系统见
[`guide-mode-116x.md`](guide-mode-116x.md);本文只记 1.1.7.1 之后。

## 1. 时间线

- `1.1.6.6 / 1.1.6.8 / 1.1.6.10`:旧 `CGuideMgr` + 5235 B `guide.xml`,
  20 种指令,`CLockWnd` / `CSkipGuideWnd` / `hand.gui` /
  `duibai_duihuakuang.gui`,但发布版**没有接线**;实际只跑
  `CHelpWnd` 四格图,见 116x 文档;
- `1.1.7.1`:重写为 2855 B `guide.xml`,11 种指令,
  `CDialogWnd` + `fsj_xinshouzhiyin_duihua.gui`;
- `1.1.16.1`:初始领地转向/拓展,加入 `PlayWndEffect` /
  `CreatePlayAndMove`,4669 B;
- `1.1.19`:4670 B,3 个敌人 + 3 个全屏特效;
- `1.1.24 / 1.2.3 / 1.3.0.1 / 1.3.3`:沿用 4670 B 的 3 敌人版流程,
  并增加 `rhythmguide.xml`、`video/guide.264` 等视频指引。

## 2. 1.1.7.1 的 `guide.xml` 指令集

`CGuideMgr` 构造时注册:

| 指令 | 主要属性 | 行为 |
|---|---|---|
| `Step1` | `nInitPosX/Y` `nInitWidth/Height` `color` | 玩家初始位置/领地 |
| `Step2` | `nOffsetX/Y` `nInitWidth/Height` `EnemyName` `equipid` | 创建敌方/敌方领地 |
| `Step3` | `szString` | 结束教程,显示最后一句 |
| `Dialog` | `szString` | `CDialogWnd` 对话 |
| `JudgeDialog` | `rate` `click` `szString1..4` `playeffect` | 按命中率/长按/点击次数选一句对话 |
| `MoveTarget` | `nDir` `nLen` `bShowEffect` | 引导玩家按方向移动指定格数 |
| `Wait` | `time` | 等待毫秒 |
| `DirButtonEffect` | `show` | 方向键高亮开关 |
| `MoveCamera` | `height` `speed` `syn` | 镜头拉高/复位 |
| `Countdown` | `nNum` `fU/fV` | 解析倒计时参数(新版流程基本不用) |
| `GoTo` | `nStep` | 相对跳步 |

1.1.7.1 的流程很短:

```text
Step1(62,62,4x44)
Dialog 1c000013
DirButtonEffect(1)
Dialog 1c000001 / 1c000008
MoveTarget 右 44 -> JudgeDialog
MoveTarget 上 43 -> JudgeDialog
MoveCamera 1000/250
MoveTarget 左 44
Step2(-9,31,5x5,EnemyName)
MoveTarget 下 12
Wait 2500
Step3 1c000006
```

## 3. 1.1.16.1 / 1.1.19 的扩展

1.1.16.1 开始增加:

```text
PlayWndEffect szEffectFile nEffectTime
CreatePlayAndMove nInitPosX/Y nInitWidth/Height EnemyName equipid color
  Move nDir nLen nSpeed
```

1.1.19 的 `guide.xml`:

- `Step1(40,40,44x4,color=1)` 初始领地改为横向;
- `MoveTarget` 先下 32、再右 42;
- `fx/cfg/xszy_1/2/3.eft` 三个全屏特效;
- 三个 `CreatePlayAndMove` 敌人,分别向右/下/左移动;
- 最后 `Step3 1c000006`。

`1.1.16.1` 与 `1.1.19` 的坐标只差 1 格(`73/40` vs `72/39`),
流程基本一致。

## 4. 教程 UI

1.1.7.1+ 的核心 UI:

```text
gui/cfg/fsj_xinshouzhiyin_duihua.gui   CDialogWnd 对话框
CGuideWnd                              教程/指引窗口类
fx/loop                                教程场景循环特效
```

`CGuideWnd::OnCreated` 取:

```text
close
guanqia
zhubo
```

`CGuideMgr::Start` 创建 `CGameSceneClient`(scene type 3),
设置 `CDialogWnd`,停止背景音乐,注册教程 tick。

`1.1.19` 还加入:

```text
video/guide.264
video/guide.mp3
config/rhythmguide.xml
misc/ShellClientLua/ui_guide/CWndGuideSelect.lua
misc/ShellClientLua/ui_guide/CWndGuideVideo.lua
misc/ShellClientLua/ui_guide/CWndVideoOrGuide.lua
```

这部分是视频/指引选择,与 `guide.xml` 的场景内教程并行存在。

## 5. 与 1.1.6.x 的关系

不是同一套系统的延续:

- 旧 `CGuideMgr` 的 `Finger` / `MovePlayer` / `Judge1/2/3` /
  `Freedom` / `StartRhythm` / `EndRhythm` 在 1.1.7.1 全部删除;
- 旧 `guide.xml` 的 28 段对话、15 次脚本移动、攻防两个 `Step4`
  也一起删除;
- 旧 UI `fsj_lockwindow.gui` / `hand.gui` / `fsj_tiaoguozhiyin.gui` /
  `duibai_duihuakuang.gui` 不再被 1.1.7.1 引用;
- 1.1.6.x 的简单四格指引图 `CHelpWnd` + `gui/tex/xinshouzhiyin.tex`
  在 1.1.7.1 也被删除。

详细旧流程、旧指令和旧 UI 文件见
[`guide-mode-116x.md`](guide-mode-116x.md)。
