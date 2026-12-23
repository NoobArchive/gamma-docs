# 节奏系统

>
> 小提示：所有音乐的节拍都是固定的，不会有节拍变奏！
>

类似《节奏地牢》的单线固定节奏系统……但与上述“小提示”相反，粉刷匠的节奏系统
远比节奏地牢更具微妙：它支持变奏、支持恢复，节奏文件写错（音乐长度不匹配）
会引起崩坏。

> 实现:`CRhythmWnd` / `CPlayer::NotifyRhythm` / `CPlayerClient::RhythmSpeed`
> (`libShellClient.so`);数据:`config/music.txt`、`config/rhythm/*.txt`、
> `config/rhythmscoreparam.txt`、`config/rhythmlevel.txt`、`config/combolevel.txt`、
> `config/evaluate.txt`;常量:`config/constant.txt`。

## 1. 谱面文件

`config/rhythm/*.txt` 是两列 TSV(UTF-8 或 UTF-16LE,两种都有):

```text
50	0.5
550	0.5
1050	0.5
...
```

| 列 | 含义 |
|---|---|
| 0 | 音符时间,单位 **ms**,从歌曲开头算起 |
| 1 | 与上一个音符的间隔,单位 **秒**;第一行是到歌曲开头的间隔 |

`CMusicConfig::OnLoadedEnd` 载入谱面时**只读第 0 列**到
`SMusicCon` 的时间数组;第 1 列是编辑器/人工可读的派生值,运行时不参与判定。
因此:

- 第 1 列应与第 0 列差值一致(`0.5` ↔ 500ms);
- 改第 1 列不会改变游戏判定,但会让外部编辑器/工具算错;
- 真正决定“变奏”的是第 0 列的非均匀间隔。

实现上还有两个容易忽略的边界:

- 载入时 `std::vector::resize(Height - 1)`,音符数组只装前 `Height-1`
  行的时间;最后一行第 0 列不进入判定数组,而是用来计算循环周期:
  `SMusicCon+112 = 最后一行时间 - 第一行时间`(毫秒)。
- `GetRange` / `GetRhyTime` / `GetPlayTime(false)` 都以这个周期取模/回绕;
  因此谱面本身默认按这个周期循环,而不是按 mp3 实际时长循环(见 §6.3)。

`music.txt` 把谱面挂到曲目上:

| 列 | 含义 |
|---|---|
| `nID` | 曲目 ID |
| `MusicPath` | `music/*.mp3` |
| `RhythmPath` | `rhythm/*.txt` |
| `RhythmSpeed` | 谱面滚动速度(像素/秒),不是 BPM |
| `LeftRadius` / `RightRadius` | 早/晚判定窗口,除以 10000 后是间隔的比例 |
| `RangeMin1..5` / `RangeMax1..5` | 判定带(见 §4) |
| `Tips1..5` | 判定提示文本/特效索引 |
| `Height1..5` / `IsJump1..5` | 音符高度/是否跳跃 |
| `kind` / `play` / `paytype` / `payindex` / `paycount` | 曲目分类与付费 |
| `nSize` / `bNetLoad` | 网络曲目大小/是否在线加载 |

`RhythmSpeed=140` 与谱面 `0.5` 并不矛盾:`0.5` 是音符间隔,`140` 是镜头/谱面
滚动速度;`gudian050` 就是 140 速度 + 0.5s 间隔。

## 2. 时间轴与“变奏”

`SMusicCon` 保存音符时间数组,并提供:

- `GetRange(time, &start, &interval)`:二分查找当前音符,返回该音符的
  开始时间与到下一个音符的间隔;
- `GetLeftInterval(index)` / `GetRightInterval(index)`:前后间隔;
- `GetRhyTime(index)`:第 index 个音符的绝对时间。

`CRhythmWnd::UpdateTime(now)` 里:

```c
GetRange(now, &start, &interval);
for each note widget:
    left = (index == current) ? interval - (now - start)
                              : GetLeftInterval(index);
    pixels = RhythmSpeed * left / 1000.0;
    x = wndWidth - accumulatedPixels;
```

所以每个音符的屏幕间距 = **它自己的间隔 × 速度**,不是固定网格:

- 间隔变大(渐慢/变奏)→ 音符在屏幕上拉得更开;
- 间隔变小(渐快)→ 挤得更近;
- 间隔回到 0.5s(恢复)→ 间距自然回到基准,不需要额外“恢复”指令。

`jiangnanpigechang.txt`、`rolloverbeethoven.txt`、`tfboys.txt` 的第 0 列
都是非均匀的;例如 `rolloverbeethoven` 从 219ms 开始,后续间隔在
340–376ms 之间浮动,就是谱面级的变奏。

## 3. 击打判定

`CRhythmWnd::ClickRhythm`(键盘 WASD / 屏幕方向键 / 全屏滑动最终都到这里):

1. 取当前播放时间 `PlayTime` 和 `GetRange` 得到的 `start/interval`;
2. 根据 `PlayTime - start` 落在前半还是后半,选择 `LeftRadius` 或
   `RightRadius`:

   ```c
   if (elapsed >= interval - elapsed)
       radius = RightRadius / 10000;
   else
       radius = LeftRadius / 10000;
   ```

3. 用上一次点击时间算“离最近节拍的距离”:

   ```c
   d = PlayTime - lastClickTime;
   d = min(d % interval, interval - d % interval);
   ```

4. `Valuation = SMusicCon::GetValuation(d / (interval * radius))`;
5. `NotifyRhythm(Valuation, isClick=1)`。

`GetValuation` 把归一化距离映射到 4 个判定带(从高到低检查):

| 归一化距离 | 判定 | 枚举 |
|---|---|---|
| `0.0000 – 0.4000` | Perfect | `eVal_Perfect=0` |
| `0.4001 – 0.7000` | Excellent | `eVal_Excellent=1` |
| `0.7001 – 1.0000` | Ordinary | `eVal_Ordinary=2` |
| 其他/超出 | Fault | `eVal_Fault=3` |

这些边界来自 `music.txt` 的 `RangeMin/Max`;第 5 组范围在
`GetValuation` 的 4 次循环里没有参与,属于预留/提示用。

遗漏判定在 `UpdateTime` 里:

```c
if (now >= start + interval * RightRadius)
    NotifyRhythm(Fault, isClick=0);
```

也就是过了“晚判定”边界还没点,自动记 Fault;每个音符只判一次
(`this+144` 标志防止点击后又被自动判 Miss)。

## 4. 连击、分数与评级

`CRhythmWnd::NotifyRhythm(valuation, isClick)`:

- `valuation == eVal_Fault` → 连击清零;
- 其他 → 连击 +1;
- 连击每满 5 的倍数 → `ShowConBeat`(连击数字/特效);
- 调用 `CPlayerClient::NotifyRhythm` → `RhythmSpeed(valuation)`:
  - 非 Fault → `SpeedUp(true)`,角色用 `HighSpeed`;
  - Fault → `SpeedUp(false)`,回到 `MoveSpeed`;
- `CPlayer::NotifyRhythm` 记录判定序列,供结算 `GetRhythmData` 使用。

### 分数公式

`config/rhythmscoreparam.txt`:

```text
FaultParam  RhythmParam  MaxOneHitScore
0.0156      0.23         10000
```

`config/rhythmlevel.txt`:

```text
index  rhythm  level
0      0       0
1      1       1
2      2       2
```

`config/combolevel.txt`:

```text
combo  level
101    0
51     1
11     2
0      3
```

`GetLevel` 是“向下取档”:`>=101` → 0,`51..100` → 1,
`11..50` → 2,`0..10` → 3。

`CPlayer::GetRhythmData` 对每个音符:

```text
comboLevel = ComboLevel(当前连击)
judgeLevel = RhythmLevel(判定)          // Perfect=0, Excellent=1, Ordinary=2
score += 10000 * (1 - 0.23*comboLevel - 0.0156*judgeLevel)
```

Fault 不加分并清连击。总分上限 = `10000 × 音符数`;
`evaluate = score / 上限`,再按 `config/evaluate.txt` 的连击档位和阈值
给出 `D/C/B/A/S/SS/SSS`。`evaluate.txt` 前 4 行是普通阈值,后 3 行
(`Index 11/12/13`)是十六进制阈值,用于特殊模式。

结算结构 `SRhythmData`(`SRhythmDataSize=25`)包含:

```text
m_nTotle        总音符数
m_aryCount[4]   Perfect/Excellent/Ordinary/Fault 计数
m_nMaxCombo     最大连击
m_nEvaluate     评级
m_nRunTime      游玩时长
```

## 5. 能量/恢复(遗留设计,不是 Fever)

`config/constant.txt` 仍有这三行:

```text
SpeedUpDeplete  10   每秒消耗能量值
RhythmDeplete    4   节奏错误消耗
RhythmRecover    2   节奏恢复
```

但在 1.3.3 里它们**只是被表解析器读进来**:

- `CSnakeConstant::OnLoadedEnd` 把它们写入 `CSnakeConstant`
  的 `+0x34/+0x38/+0x3c` 字段(第 13/14/15 个 DWORD;构造函数默认值
  10/8/2);
- 没有任何 getter 或业务代码读取这 3 个字段,也没有 `MaxEnergy` /
  `InitEnergy` 常量、能量槽 UI 或 `ChangeEnergy` 函数;
- 实际生效的速度逻辑只由判定驱动:
  - `CRhythmWnd::NotifyRhythm` → `CPlayerClient::NotifyRhythm` →
    `CPlayerClient::RhythmSpeed(valuation)` → `SpeedUp(valuation != 3)`;
  - `CPlayerClient::SpeedUp(bool)` 只写 `CPlayerClient+772` 标志,
    并调用 `CPlayer::MoveOn(..., speed, 100000)`:
    - 非 Fault → `CSnakeConstant.HighSpeed`(180);
    - Fault → `CSnakeConstant.MoveSpeed`(80);
- 没有持续消耗、没有回充、没有上限、没有“打错扣能量/打中回能量”。

### 5.1 1.1.6.6 里也只到半成品

最早可测的 1.1.6.6 包还存在更多能量痕迹:

```text
constant.txt: MaxEnergy=120, InitEnergy=60,
              SpeedUpDeplete=10, RhythmDeplete=4, RhythmRecover=2
fsj_zjm.gui : jindutiao 进度条 + B_jiasu 按钮
CGameMain   : 能量字段(CGameMain+80)
              OnCreated 把 jindutiao 绑到 this+3
              Start 把进度条范围设为 MaxEnergy,初值设为 InitEnergy
              ChangeEnergy(float): clamp 到 [0, MaxEnergy] 并 CGProgress::SetPos
              IsHighSpeed(): 直接 return 0
```

但即使 1.1.6.6,`CGameMain::ChangeEnergy` 也没有任何调用者;
`CPlayer::RhythmValuation` 直接切换 `HighSpeed`/`MoveSpeed`,不经过能量;
`B_jiasu` 按钮虽然会检查当前能量并直接改速度,但同样不会调用
`ChangeEnergy` 扣能量。到 1.3.3 时
`MaxEnergy/InitEnergy/ChangeEnergy/IsHighSpeed/B_jiasu` 都已被删除,
只剩三行常量字符串仍被解析器读入。

结论:它确实像一个“加速能量/Fever 槽”的最初构思,但**至少在可考的
1.1.6.6 就已经没有真正接入玩法**;1.3.3 中完全是死数据/死常量。
实际游戏只会看到判定好坏直接改变角色速度,不会看到能量槽。这里的
“恢复”也只指谱面间隔回到基准(以及角色从 Fault 回到 MoveSpeed),
与能量回收无关。

## 6. 谱面写错的典型症状

### 6.1 第二列单位错误

样本里有两份谱面把“秒”写成了“毫秒”:

```text
lingerxiangdingdang165.txt   360
turkey120.txt                500
```

其余谱面是 `0.36` / `0.5` 这种秒值。运行时只读第一列,所以引擎本身
仍能判定;但如果用第二列重新生成时间轴/计算 BPM,会得到 1000 倍的间隔,
表现为“音乐长度不匹配/谱面崩坏”。这是最常见的编辑错误。

### 6.2 第一列不是单调递增

`GetRange` 假定时间数组有序。重复时间、倒序、漏行都会让二分查找落到
错误区间,音符会突然跳位或提前/延后判定。修复时先按第一列排序并去重。

### 6.3 谱面长度与 mp3 不一致

引擎不拿 mp3 时长去裁剪/校验谱面,而且循环补偿有一个关键假设:
**把谱面周期 `T` 当成音乐循环长度**。

- `CMusicConfig::OnLoadedEnd` 读谱面时:
  - 前 `Height-1` 行时间进入 `SMusicCon` 音符数组;
  - 最后一行时间减第一行时间得到 `SMusicCon+112`(周期 `T`,毫秒);
- `SMusicCon::GetRange` / `GetRhyTime` / `GetLeftInterval` 等都用 `T`
  取模/回绕;`CGameSceneClient::GetPlayTime(false)` 也会
  `fmod(逻辑时间, T)`;
- `CMusic::LoadData2Buf` 在 `Play(loop=1)` 下播到 mp3 末尾会把解码器重置到
  开头;`CMusic::GetPlayTime()` 在循环点从累计位置跳回当前音频块里剩余的
  字节(最多约一个 16384 字节块 = 92.9ms),即约 `0`;
- `CGameSceneClient::Update` 把音乐位置换算成逻辑时间时:

```c
delta = nowSample - lastSample;
if (delta < 0) delta += T;          // 加的是谱面周期 T,不是 mp3 实际时长
musicTotal += delta;
gap = musicTotal - playTime;         // playTime 才是喂给 CRhythmWnd 的时间
span = max(100.0, 2.0 * gap);
scale = span / (span - gap);
playTime += frameDelta * scale;      // 带 100ms 地平线截断
```

这套 `scale` 是防抖/追赶:正常情况下约等于 1,音乐时间滞后时最多 2 倍追赶。

- 若 `T == mp3 时长 L`:循环时 `delta ≈ 0`,逻辑时间正常继续;
- 若 `T < L`(下面两个例子):循环时 `delta ≈ -(L - T)`,
  `musicTotal` 被拉低约 `L-T`,但逻辑时间 `playTime` 仍在循环前的
  `L` 附近。`gap` 变成很大的负数,`scale ≈ 100 / (100 + L - T)`,
  趋近 0:
  - 逻辑时间几乎不动,`CRhythmWnd::UpdateTime` 收到的时间也几乎不动;
  - 表现:曲目重新播放后,音符/判定/自动 Miss 卡在谱面末尾附近
    (`playTime mod T ≈ L mod T`),角色速度也保持最后一次判定;
  - 直到音乐重播到约 `L - T` 秒,`musicTotal` 才追上逻辑时间,
    `scale` 恢复为 1;最后还有约 0.6–1s 的指数恢复尾巴。
- 若 `T > L`:循环时 `delta = +(T-L)` 为正,逻辑时间最多以 2 倍速追赶
  (`span=2*gap`),约 `T-L` 秒后恢复;差值小于 50ms 时只是轻微加速。

因此恢复时间量级约为 **`|mp3 时长 L - 谱面周期 T|`**。两个实测文件:

| 曲目 | mp3 时长 L | 谱面行数 / 音符数 | 首行 / 末行 | 周期 T | L - T | 循环后卡住 |
|---|---:|---|---:|---:|---:|---:|
| `zhongguofeng1zhongsu` | ≈164.8s(128kbps,6309 帧) | 209 行 / 208 音符 | 0 / 89898ms | 89.898s | ≈74.9s | 约 74.9s,判定恢复正常约 75.7–75.8s |
| `sugelan1jisu` | ≈124.0s(VBR,4747 帧) | 129 行 / 128 音符 | 50 / 46879ms | 46.829s | ≈77.2s | 约 77.2s,判定恢复正常约 78.0–78.1s |

卡住期间逻辑时间总共只前进约 0.4–0.7s(`scale` 约 0.0013 起缓慢上升),
所以主观上就是“判定停住”,等音乐播到对应位置后才慢慢追上。
修复方向:让谱面周期 `T` 与 mp3 实际时长一致(补齐/截正谱面最后一行或
换用对应时长的音频),或者修改 `CGameSceneClient::Update` 的回绕补偿,
改用实际音乐长度而不是谱面周期。

### 6.4 `RhythmSpeed` 与间隔混淆

`RhythmSpeed` 只影响音符在屏幕上的滚动速度,不影响判定窗口;
判定窗口由 `LeftRadius/RightRadius × interval` 决定。改 `RhythmSpeed`
只会让谱面看起来更快/更慢,不会让 Perfect 更容易。

### 6.5 窗口失焦:节奏判定冻结并保持上次速度

“窗口不在焦点时节奏判定停住并维持上次判定角色速度”的完整链路:

1. `CAudio::Update` 每帧取 `CAudio::IsActive()`:`CAudio+20` 是
   `IgnoreLostFocus`(`SetIgnoreLostFocus` 在 1.3.3 没有调用者),
   为 0 时退回 `CGammaWindow::IsFocus(window)`;Android 焦点回调
   `CAndroidApp::OnWindowFocusChanged` 写命令 6/7,经
   `AndroidCmdHandler` 转成消息 7/8 改变窗口焦点状态。
2. `CMusic::Update(this, active)` 检测 `active` 变化(存 `CMusic+71`);
   失焦时 `active=0`,若 `IsPlaying()` 为真就调用 `Pause(1)`;
   重新聚焦时调用 `Pause(0)`。
3. `CMusic::Pause(true)` 暂停音频并通知监听者
   `CGameSceneClient::OnPause(true)`;后者把 `CGameSceneClient+1272` 置 1。
4. `CGameSceneClient::Update` 只在 `MusicIsPlaying()` 为真时进入节奏更新;
   `MusicIsPlaying()` 在 `CMusic::IsPause()` 为真时返回 0,所以失焦期间:
   - 不调用 `CRhythmWnd::UpdateTime`:音符不滚动、自动 Miss 检查停止、
     `NotifyRhythm` 不会触发;
   - 不调用 `CPlayerClient::RhythmSpeed` / `SpeedUp`:
     `CPlayerClient+772` 和上一次 `MoveOn` 设置的速度保持最后一次判定的值
     (非 Fault 仍是 `HighSpeed=180`,Fault 为 `MoveSpeed=80`);
   - 场景/角色 tick 仍在跑时,角色带着这个“上一次速度”继续移动;
   - 失焦通常也没有输入,`ClickRhythm` 不会被触发。
5. 重获焦点后 `CMusic::Pause(0)` 恢复音乐(`OnPause(false)` 不清 `+1272`);
   下一帧进入 `Update` 时看到 `+1272` 非 0,先把该帧 `frameDelta` 置 0
   并清标志,避免把暂停期间的时间当成跳跃;之后从暂停时的音乐位置继续
   判定,不会补算失焦期间的 Miss。

`PauseGammaTime` / Android `OnPause` 是另一套应用级暂停路径;上面的冻结
在仅失去窗口焦点时就会触发,不需要 Activity 真正 onPause。

## 7. 相关文件

- `config/music.txt` — 曲目表(UTF-16LE)
- `config/rhythm/*.txt` — 谱面(UTF-8/UTF-16LE)
- `config/rhythmscoreparam.txt` — 分数系数
- `config/rhythmlevel.txt` — 判定等级
- `config/combolevel.txt` — 连击等级
- `config/evaluate.txt` — 评级阈值
- `config/constant.txt` — 速度/能量/提示参数
- `config/rhythmguide.xml` — 新手节奏指引脚本
