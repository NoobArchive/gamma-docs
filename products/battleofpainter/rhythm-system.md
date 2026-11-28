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

## 5. 能量/恢复

`config/constant.txt`:

```text
SpeedUpDeplete  10   每秒消耗能量值
RhythmDeplete    4   节奏错误消耗
RhythmRecover    2   节奏恢复
```

配合 `CPlayerClient::SpeedUp`:

- 打中(非 Fault)→ 速度提升,持续消耗 `SpeedUpDeplete`;
- 打错 → `RhythmDeplete` 扣能量;
- 后续打中 → `RhythmRecover` 回能量。

“支持恢复”既指谱面间隔回到基准,也指这套能量回收;两者都不需要额外的
“恢复段落”标记。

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

引擎不拿 mp3 时长去裁剪谱面:

- 谱面比音乐长 → 音乐结束后仍会按时间轴继续出音符/判定;
- 谱面比音乐短 → 后面的音乐没有音符,但不会自动补;
- 第一列从 0 开始、最后一行接近 mp3 时长是最稳的。

### 6.4 `RhythmSpeed` 与间隔混淆

`RhythmSpeed` 只影响音符在屏幕上的滚动速度,不影响判定窗口;
判定窗口由 `LeftRadius/RightRadius × interval` 决定。改 `RhythmSpeed`
只会让谱面看起来更快/更慢,不会让 Perfect 更容易。

## 7. 相关文件

- `config/music.txt` — 曲目表(UTF-16LE)
- `config/rhythm/*.txt` — 谱面(UTF-8/UTF-16LE)
- `config/rhythmscoreparam.txt` — 分数系数
- `config/rhythmlevel.txt` — 判定等级
- `config/combolevel.txt` — 连击等级
- `config/evaluate.txt` — 评级阈值
- `config/constant.txt` — 速度/能量/提示参数
- `config/rhythmguide.xml` — 新手节奏指引脚本
