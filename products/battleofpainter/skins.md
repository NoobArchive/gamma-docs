# 皮肤表 / ID 编排

> 数据源:`config/resource/equip.txt`、`config/resource/fusion.txt`、`role/mod/*.ams`。
> 工具:`gamma_formats.py skins`。

## 1. 三套来源

| 来源 | 数量 | 说明 |
|---|---:|---|
| `equip` | 34 | 普通皮肤/角色;`nID` 1..35,缺 26 |
| `fusion` | 18 | 融合皮肤;`nID` 1001..1053 |
| `model` | 14 | 有 `.ams` 但未登记在 equip/fusion 的 `p_*` 模型 |

`model` 目前包含:

```
p_004_a, p_007, p_012, p_015_a, p_022_a, p_023_a, p_024_a, p_025_a,
p_034, p_035, p_036, p_037, p_039, p_046
```

不包括 `box*/map01/obj*/jingyanhezi`(道具/场景),也不包括 fusion 已收录的
`p_028*` / `l_p_*`。

## 2. ID 规律

### `equip.txt`

- `nID`:商店/配置行号,1..35;**26 是空号**,对应未登记的 `p_046`;
- `dName` / `dDescription`:字典键,后缀是**模型编号**:
  `p_001` → `0b040001`,`p_046` → (应为) `0b040046`;
- `nIconID`:2001..2035;
- `nSort`:展示排序 1..28;**999 = 特殊/隐藏排序**;
- `nShow`:`0` 表示商店默认不展示(未拥有/特殊皮肤);
- `nFragmentID` / `nFragmentCount`:碎片合成信息;
- `szModel` / `szAni`:模型/骨架路径;
- `szFx0..9`:跑动/展示特效。

旧版本列名不同,`skins` 已做别名:

| 版本 | ID 列 | 名字列 | 其它 |
|---|---|---|---|
| 1.3.3 | `nID` | `dName` | 完整字段 |
| 1.1.20 | `ID` | `szName` | `nSign`/`nType`,无 `nShow/nSort` |
| 1.1.6.6 | `ID` | `szName` | 仅 `szModel/szAni/nPrice/...` |

旧版没有 `nShow` 时默认 `show=true`;没有 `nSort` 时用 `ID`。

### `fusion.txt`

- `nID`:1001..1053,按 10 分组:
  - `1001..1003` → `p_028/p_028b/p_028c`(小天使/大天使/炽天使)
  - `1011..1013` → `l_p_001a/b/c`
  - `1021..1023` → `l_p_002a/b/c`
  - `1031..1033` → `l_p_003a/b/c`
  - `1041..1043` → `l_p_004a/b/c`
  - `1051..1053` → `l_p_005a/b/c`
- `dName`:`0b06xxxx`(如 `0b061011`);
- `nIconID`:3001..3018;
- `nSort`:1..6(按融合组);
- `nFragment1..5` / `nCount1..5`:多材料合成;
- `szModel` / `szAni` / `szFx*` 同 equip。

### 模型文件名

| 形式 | 含义 |
|---|---|
| `p_001` | 标准模型编号 1 |
| `p_004_a` | `p_004` 的变体(`_a` 后缀) |
| `p_028b` / `p_028c` | fusion 的 b/c 阶段 |
| `l_p_001a` | fusion 组 1 的 a 阶段 |

因此 **`id` 用模型 stem** 最稳定;`model_id` 再给数字编号(从 `p_NNN` 提取)。

## 3. 哪些皮肤默认隐藏

`nShow=0` 的 6 个(实测):

```
乱棍老法师, 音波豆丁, 缺爱小龙蛋, 内测玩赏家, 红烧狮子头, 圣诞老人
```

`nSort=999` 还包含 `财神驾到`(但 `nShow=1`),说明 999 只是“特殊排序”,
不等于隐藏。

## 4. 新 `skins.json` schema

`skins` 输出 66 条,字段:

| 字段 | 说明 |
|---|---|
| `order` | 输出顺序(equip → fusion → model) |
| `uid` | 唯一键:`equip:<nID>` / `fusion:<nID>` / `model:<stem>` |
| `id` | **模型 stem**(如 `p_001` / `p_004_a` / `l_p_001a`) |
| `legacy_id` | 原表 `nID`;model-only 为 `null` |
| `source` | `equip` / `fusion` / `model` |
| `registered` | 是否在 equip/fusion 表里注册 |
| `fusion` | 是否 fusion |
| `model_id` | 从 `p_NNN` 提取的数字 |
| `base_model` | 去掉变体后缀的基模型 |
| `variant` | `a/b/c` 等后缀 |
| `name` | 字典名;没有则用 `szMark` / stem |
| `dictionary_name` | 纯字典名 |
| `mark` | `szMark` |
| `key` | `dName` 字典键 |
| `description_key` / `description` | 描述键/文本 |
| `icon` | 图标 ID |
| `show` | `nShow == 1` |
| `sort` | `nSort`(999=特殊) |
| `price` / `acquire` / `propvalue` / `type` | 获取信息 |
| `fragment` | `[{id,count}]`;fusion 可能 5 项 |
| `pay` | `{type,index,count}` |
| `model` / `ani` | 模型/骨架路径 |
| `scale` | `nScale` |
| `materials` | `nMatrlIndex0..9` |
| `fx` | `szFx0..9` 中非空的路径 |

> `dName` 仍是本地化字典的权威名字来源;`id` 只是稳定标识,不替代 `key`。

## 5. 动画

> 数据源：`role/mod/*.ams` → `role/ani/*.ans` → `<model>_<clip>.anf`；
> 调研产物：`_agent-sandbox/anim_all/` 下的 GLB（均已内嵌 `.ans` 声明的动画）
> 与 `p_001/p_002/p_018.anims.json`。

### 5.1 资源与加载方式

- `.ams` 通过依赖引用 `.ans`，例如 `p_001.ams` → `p_001.ans`；
- `.ans` 的依赖表登记该骨架可用的 `.anf` 动画文件（写成
  `./stand.anf` 这种相对名）；解包到磁盘后实际文件名为
  `<model>_<clip>.anf`；
- 运行时按 **clip 名字** 切换动画：
  - C++：`CPlayerClient::PlayAni(name, ...)`、`CItemClient::OnSetState`；
  - Lua：`RenderObject:SetNodeAni("stand", nil, pair, eAPT_Loop/Once, ...)`；
- `.ans` 里**没有登记**的同模型 `<model>_*.anf` 是 orphan（例如
  `p_001_attack_1.anf`、`p_018_bing.anf`）；正常游戏不会按 `.ans`
  加载它们。`gammaray convert --clips` / `unpack -c` 只写声明的 clip，
  `--orphan-clips` 才会把 orphan 也塞进 GLB（并标在 `.anims.json` 的
  `orphans` 里）。
- `_agent-sandbox/anim_all/` 中的 GLB 已按声明集合内嵌动画；其中
  `p_001.glb` 有 10 个 animation、`p_002.glb` 8 个、`p_018.glb` 8 个，
  其余 66 条皮肤/道具/场景模型的 animation 数量与各自 `.ans` 一致
  （`map01`/`obj_01`..`obj_04` 无骨架/动画）。

### 5.2 官方动画集合

Lua 只把一部分动画用于 UI 展示，C++ 则按玩法状态调用：

| clip | 用途 / 触发点 |
|---|---|
| `bind` | `CItemClient::OnSetState(2)` 播放；所有官方人物 `.ans` 都声明，但 1.3.3 的 C++/Lua 中没有按名字对玩家调用（疑似早期出生/绑定姿态遗留） |
| `stand` | 循环待机：皮肤/融合展示列表与预览界面（`CSkinWnd.lua`、`CWndFusion.lua`、`CWndFusionSkinItem.lua`、`CWndCollectPro.lua`、`CActivityWnd.lua` 等 `SetNodeAni("stand", ..., eAPT_Loop)`） |
| `stand1` | 游戏内停止/一段动画结束后的待机：`CPlayerClient::OnStop`、`OnAniPlayEnd`（`+372 != 0` 分支）；宝箱开启界面也借用同名 clip（`CWndTreasureBoxOpen.lua`） |
| `stand_rest1` | 皮肤/融合展示动作：点击皮肤时 `eAPT_Once` 播一次，`AnimationListener::OnAniPlayEnd` 后切回 `stand` 循环（`CSkinWnd.lua:785/790/912/919`、`CWndFusion.lua:115/111`） |
| `run_w` | 普通移动：`CPlayerClient::OnMoveTo` 中当传入速度 `<= SnakeConstant.MoveSpeed`(80) 时播放 |
| `sprint` | 加速移动：`OnMoveTo` 中当速度 `> MoveSpeed`(80) 时播放；对应节奏判定成功后的 `HighSpeed`(180) 状态 |
| `fly_die` | 死亡：`CPlayerClient::OnDie` 播放 `"fly_die"` 并通知 `CRhythmWnd::NotifyRhythm(Fault)`；`CItemClient::OnSetState(3)` 也用它 |
| `rb1` | 复活/重生：`CPlayerClient::StartUp` 播放 `"rb1"`(一次性)，`CItemClient::OnSetState(1)` 也用它；`CWndNewTreasureBox.lua` 用它做开箱起始动作 |
| `chat` / `stand2` | 仅 `p_001`（默认皮肤）多出；1.3.3 的 C++/Lua 没有按名字调用，属于旧版大厅/聊天展示残留（1.1.6.x 的 `.so` 字符串里还能找到 `chat` / `stand_rest1`，1.3.3 已移到 Lua 调用） |
| `shouchongzhanshi` | 仅 `p_041`（财神驾到）额外声明的 3.37s clip；`fx/ani/p_041` 也有对应骨架。1.3.3 代码/Lua 中没有按名字调用，推测是首充展示用的预留/废弃动作 |
| `attack_1` | 旧攻击动画：`p_001`/`p_002` 里有 orphan 文件但未登记；`p_001a`/`bind.ans` 等未注册变体模型仍声明它。1.3.3 的玩家逻辑/Lua 不播放它（部分旧 `.eft` 配置仍引用名字） |
| `bing` | 仅 `p_018` 的 orphan 文件，未登记也未使用 |

按 `_agent-sandbox/anim_all/*.glb` 读取到的时长分布，几个通用动作非常固定：
`sprint` 全部 1.033s、`stand1` 全部 1.033s、`rb1` 多为 0.467s
（0.433–0.5s）、`run_w` 多数 1.567s（变体模型 0.767s）；
`bind`（0.433–3.267s）、`fly_die`（0.433–2.1s）、`stand`
（0.567–2.967s）、`stand_rest1`（0.767–9.4s）则随时装差异较大。

### 5.3 各模型差异

- **已注册的 equip/fusion 皮肤（52 个）全部都有标准 8 个 clip：**
  `bind, fly_die, rb1, run_w, sprint, stand, stand1, stand_rest1`。
  例外只有额外增加 clip 的：
  - `p_001`（节奏粉刷匠）：标准 8 + `chat` + `stand2`（10 个），
    另有 orphan `attack_1`；
  - `p_041`（财神驾到）：标准 8 + `shouchongzhanshi`（9 个）；
  - `p_002`/`p_018` 声明仍是标准 8，但分别有 orphan `attack_1`/`bing`。
- **未注册的 model-only 模型（skins.json 的 `source=model`）**：
  - `p_007`、`p_012`：各 7 个，缺 `stand1`；
  - `p_004_a`、`p_015_a`、`p_023_a`、`p_024_a`：共用 `bind.ans`
    （6 个：`attack_1, bind, fly_die, run_w, sprint, stand_rest1`，
    没有 `rb1`/`stand`/`stand1`）；
  - 其余 `p_022_a`、`p_025_a`、`p_034`..`p_046`：标准 8 个。
- **场景/道具/宝箱** 不使用人物动画集：`jingyanhezi` 为
  `bind/fly_die/rb1`；`obj_001` 为 `bind/fly_die/fly_die1/rb1/stand`；
  `box01`（`fx/ani/box01.ans`）另有 `opean/stand1/stand2/stand3`，
  用于开箱界面（注意拼写就是 `opean`）；`map01` 与 `obj_01`..`obj_04`
  没有 `.ans` 动画。

### 5.4 第三方新增 `kill_celebration` / `skill_cast`

在所有可查的官方数据中都没有这两个名字：

- 74 个 `role/ani/*.ans`、全部 `.anf` 文件名与 `fx/ani` 中没有；
- 1.3.3 `libShellClient.so` 字符串、`misc/ShellClientLua/*.lua`、
  `config/*`、`fx/cfg/*.eft` 中没有；
- 其它已收集版本的 `libShellClient.so` 里也没有。

因此它们**不是官方预留的动画名**，引擎/UI 不会因为 `.anf` 或 `.ans`
里存在同名 clip 就自动播放；第三方皮肤脚本/作者可能只是按自己的命名
习惯加入了它们。对实际游戏来说，额外 clip 最多被工具导出进 GLB，
不会触发额外逻辑（除非自己改 `.ans` 并修改 Lua/C++ 调用）。

同样，缺少 `bind` 在当前 1.3.3 玩家侧也未必立刻报错（1.3.3 玩家逻辑
没有直接按名调用 `bind`），但官方标准皮肤都保留它；做兼容皮肤时最稳妥
的做法仍是补齐标准 8 个 clip（尤其是 `stand`、`stand_rest1`、`stand1`、
`run_w`、`sprint`、`fly_die`、`rb1`、`bind`）。

## 6. 用法

```powershell
python gamma_formats.py skins config/resource/equip.txt `
    --config config --json skins.json

# 只要已注册的 equip/fusion
python gamma_formats.py skins config/resource/equip.txt --registered-only

# 自定义 fusion / 模型目录
python gamma_formats.py skins config/resource/equip.txt `
    --fusion config/resource/fusion.txt --models-root role/mod
```

导出的 `skins.json` 可直接喂给皮肤页/商店模拟器;`source=model` 的条目
默认 `show=false`,需要时自行打开。
