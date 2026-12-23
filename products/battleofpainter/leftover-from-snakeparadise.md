# 粉刷匠大作战继承自贪吃蛇乐园的代码与贪吃蛇死逻辑

结论先行：

- **粉刷匠真正继承的是整个 Gamma 引擎，以及应用/更新/平台/UI/网络/脚本这一层框架**，
  不是贪吃蛇玩法本身；
- 以 `1.3.3` 对《贪吃蛇乐园》`200.0.0` 的 ARMv7 `.so` 做精确 mangled 符号比较：
  《贪吃蛇乐园》`10,168` 个已定义函数符号中有 `7,098` 个在 `1.3.3` 里仍存在
  （`69.8%`）；`1.1.6.6` 时是 `7,423` 个（`73.0%`）；
- **玩法层基本重写**：`CSnake`、`CSnakeClient`、`CBall`、`CBallClient`、
  `CSnakeConfig` 等在粉刷匠里全部消失；`CPlayer`、`CPlayerClient`、`CManor`、
  `CManorLine`、`CRhythmWnd` 等全是粉刷匠新增或重写；
- **残留的“贪吃蛇”主要是名字、壳和资源**：`CSnakeConstant` 类名/Lua 类型名、
  `constant.txt` 加载入口、早期包装的 `snake1..4.tex`（到 `1.1.24` 为止在包里，
  但没有配置/GUI/二进制引用）；
- **自交立即死亡、顶墙立即死亡不是粉刷匠的有效规则**：
  粉刷匠的自交走 `ClearCloserPath -> DeleteFromLastTo` 删闭环尾段，
  顶墙走 `CheckBarrier` 停在最后可通行格并夹紧目标坐标，都不调用 `Die`。
  按贪吃蛇语义实现服务端/重写版会引入错误判定。

这份文档里的“继承”指**版本间代码谱系**：原包中同名函数、同类、同路径源文件、
同 shader 文件名等可验证证据；不等于找到了原厂 C++ 源码。

## 1. 样本和统计口径

### 1.1 输入二进制

| 样本 | 包体 | `lib/armeabi-v7a/libShellClient.so` | SHA-256 |
|---|---:|---:|---|
| 《贪吃蛇乐园》200.0.0 官网包 | — | `5,325,668` B | `b531b4baf483a8bbaf1d65fea64281564a0617ba767b9be88001d166ce6641fa` |
| 粉刷匠 1.1.6.6 一测 | 本地历史版本 | `4,512,396` B | — |
| 粉刷匠 1.1.6.8 | 本地历史版本 | `4,520,588` B | — |
| 粉刷匠 1.1.6.10 一测 | 本地历史版本 | `5,549,108` B | — |
| 粉刷匠 1.1.7.1 二测初版 | 本地历史版本 | `5,169,108` B | — |
| 粉刷匠 1.3.3.4.7 | 盛大官方最终版本 | `5,615,696` B | `07e2461bb7273361415966c857da58c4d7e4774e99e62cd79961847604396aa7` |

对应解包资源：

- 粉刷匠 1.3.3：`V3-1.3.3/out/original/`
- 贪吃蛇乐园：`别的游戏/贪吃蛇乐园-200.0.0-官网包/out/original/`
- 还原源码/分析：`D:/16a_fenshuajiang-re/`

### 1.2 口径与限制

- 函数符号取 ELF `.dynsym` 中 `STT_FUNC` 且 `st_shndx != 0` 的定义符号，
  按 **ITANIUM mangled 名完全相等**比较；
- 类名按 mangled 名解析出的类前缀统计（包括 `_ZN` 与 `_ZNK`，模板/匿名命名空间可能漏计），
  只能作为近似类覆盖；
- 本地符号和未命名函数不在 `.dynsym` 中，所以绝对值不是“全部函数数”；
- **不能直接比函数字节/长度**：《贪吃蛇乐园》的 v7a 库是 ARM 指令编码，
  粉刷匠 v7a 库是 Thumb 编码，同一函数长度会不同。同名只证明能对上同一套
  API/类/符号，不证明每行实现逐字节相同；
- 玩法行为结论以粉刷匠 `1.3.3` 的恢复源码与原生伪代码为准，见 §4。

## 2. 继承规模：粉刷匠一直带着贪吃蛇的引擎骨架

### 2.1 同名已定义函数符号

| 版本 | 本库已定义函数符号 | 与贪吃蛇乐园同名 | 占贪吃蛇乐园 | 占本库 |
|---|---:|---:|---:|---:|
| 贪吃蛇乐园 200.0.0 | 10,168 | — | — | — |
| 粉刷匠 1.1.6.6 | 11,396 | 7,423 | 73.0% | 65.1% |
| 粉刷匠 1.1.6.8 | 11,424 | 7,422 | 73.0% | 65.0% |
| 粉刷匠 1.1.6.10 | 13,008 | 7,427 | 73.0% | 57.1% |
| 粉刷匠 1.1.7.1 | 12,972 | 7,256 | 71.4% | 55.9% |
| 粉刷匠 1.3.3 | 14,282 | 7,098 | 69.8% | 49.7% |

解读：

- 粉刷匠从头到尾有约 **七成因地址导出的符号直接沿用**自贪吃蛇乐园；
- 粉刷匠每个版本都在增加自己的类（游戏玩法、活动、公会、节奏等），
  所以“占本库比例”从 `65.1%` 降到 `49.7%`，但绝对继承量基本稳定在 7,000+；
- `1.1.6.8 -> 1.1.6.10` 本库函数数从 `11,424` 跳到 `13,008`，新增部分主要是粉刷匠自己的玩法/配置/引导；
- 按类统计，`1.3.3` 可识别类前缀 `409` 个，其中 `260` 个在贪吃蛇乐园也出现，
  《贪吃蛇乐园》独有 `88` 个类（含 `Core::` 和 `CSnake/CBall` 系列）。

### 2.2 引擎和框架类示例（`1.3.3`）

下表每格是“贪吃蛇乐园方法数 / 粉刷匠方法数 / 两版同名方法数”：

| 类 | 贪吃蛇 | 粉刷匠 | 同名 |
|---|---:|---:|---:|
| `Gamma::CGWnd` | 253 | 264 | 251 |
| `Gamma::CGUIMgr` | 81 | 92 | 81 |
| `Gamma::CGraphic` | 68 | 80 | 68 |
| `Gamma::CGraphicGL` | 21 | 25 | 21 |
| `Gamma::CRenderer` | 60 | 69 | 49 |
| `Gamma::CShader` | 33 | 37 | 33 |
| `Gamma::CGScrollPane` | 58 | 58 | 58 |
| `Gamma::CGTreeCtrl` | 55 | 56 | 55 |
| `Gamma::CGListCtrl` | 53 | 52 | 52 |
| `Gamma::CGEdit` | 49 | 48 | 48 |
| `Gamma::CScriptLua` | 60 | 60 | 55 |
| `Gamma::CLuaBuffer` | 43 | 43 | 41 |
| `Gamma::CAndroidApp` | 42 | 51 | 42 |
| `Gamma::CAniControler` | 46 | 46 | 46 |
| `Gamma::CLinkbleEntity` | 42 | 40 | 36 |
| `CAppUpdateMgr` | 33 | 35 | 33 |
| `CUpdateWnd` | 9 | 13 | 9 |
| `CGameAppClient` | 49 | 104 | 38 |

也就是：GUI、渲染、Shader、资源、Lua、Android App、动画、实体、
更新器、Loading UI 这些基础层几乎整套拿过来；粉刷匠的改动集中在
`CGameAppClient` 和 `CGameMain` 等游戏入口的扩展方法上。

### 2.3 原构建路径与 Shader 文件名

两个 `.so` 里保留了原构建机源码路径字符：

```text
贪吃蛇乐园：D:/15a_Snake/src/game/src/ShellClient/Android/GameClient//jni/...
粉刷匠：    D:/16a_fenshuajiang/src/game/home/version/GameClient.androidstudio/...
```

共同出现的原翻译单元路径（规范化后）：

```text
engine/cpp/src/GammaCommon/GammaProfile.cpp
engine/cpp/src/GammaGraphic/GammaGraphic.cpp
engine/cpp/src/GammaGraphic/CGraphic.cpp
engine/cpp/src/GammaGraphic/GL/CGraphicGL.cpp
engine/cpp/src/GammaGraphic/GL/CTextureGL.cpp
engine/cpp/src/GammaKernel/CResourceManager.cpp
engine/cpp/src/GammaKernel/CTextureFile.cpp
engine/cpp/src/GammaNetwork/CGConnecter.cpp
engine/cpp/sdk/inc/GammaKernel/VertexDecompress.h
game/src/ShellShader/background.inl
```

Shader `.inl` 文件名重合更明显：

| 项 | 数量 |
|---|---:|
| 贪吃蛇 `.inl` 文件名 | 64 |
| 粉刷匠 `.inl` 文件名 | 68 |
| 两库同名 `.inl` | 59（占贪吃蛇 92.2%） |

- 贪吃蛇独有：`ball.inl`、`snake.inl`、`screen_downsample.inl`、
  `screen_hblur.inl`、`screen_vblur.inl`；
- 粉刷匠独有：`manor.inl`、`manor_fade_out.inl`、`manor_shadow.inl`、
  `player.inl`、`debug.inl`、`video.inl`、`filter_blur.inl`、
  `modelmatrl_ambilight.inl`、`wave.inl`。

也就是说，连着色器目录都是同一套源码树的分叉：
粉刷匠删掉了贪吃蛇的 `ball/snake` 专用 shader，换成领地/玩家/阴影/视频。

## 3. 玩法层：贪吃蛇类被删掉，粉刷匠自己的玩法是新增的

### 3.1 贪吃蛇乐园有、粉刷匠没有的游戏类

`1.3.3` 中只出现在贪吃蛇乐园的类包括：

```text
CSnake              CSnakeClient        CSnakeConfig        CBall
CBallClient         SSnakeInfo          CSnakeRenderable
CGameRenderScene    CGameTerrainObject  CSceneEntity
CSceneNodeAllocator CTerrainSubMesh     CSettingWnd
CLoginWnd           CRuleWnd            CRankWnd / CRankItem
CSkinWnd / CSkinItem / CBuySkin*        CResultWnd / CShareWnd
CUserInfo / CUserWnd / CReNameWnd
Core::CApp ... Core::CCoreSceneClient ...（整套 Core 命名空间）
```

贪吃蛇侧与玩法直接相关的函数例子：

```text
CGameScene::CreateSnake / DestroySnake / AddSnake / GetSnakeInfoList / FreeSnakeNode
CSnake::CheckCollision / Dead / MoveOn / UpdateHead / UpdateTail / CheckEatBall
CSnake::Start / Stop / ThinkEx / OnTick / AddScore / AddKilling
CSnakeClient::OnSetPosition / StartUp / OnLoadedEnd / SetNickName
CGameRenderObject::SetSnake / CSnakeRenderable::RenderImp
CGameScene::CreateSnake ... 以及 g_SnakeClassID
```

这些在粉刷匠 `1.3.3` 的 `.dynsym` 中都不存在。
`CGameScene`、`CGameSceneClient` 虽然仍是同名类，但只剩生命周期等少量同名符号：

| 类 | 贪吃蛇方法 | 粉刷匠方法 | 同名方法 |
|---|---:|---:|---|
| `CGameScene` | 19 | 93 | 5（如 `Close` / `OnSceneDestroy` / `OnTick`） |
| `CGameSceneClient` | 12 | 39 | 3 |
| `CGameRenderer` | 5 | 5 | 1 |
| `CGameRenderObject` | 7 | 14 | 4 |

### 3.2 粉刷匠新增/重写的玩法类

| 类 | 贪吃蛇 | 粉刷匠 | 说明 |
|---|---:|---:|---|
| `CPlayer` | 0 | 83 | 粉刷匠玩家：移动、碰撞、领地、技能 |
| `CPlayerClient` | 0 | 61 | 客户端表现/同步 |
| `CManor` | 0 | 23 | 领地矩形/格子 |
| `CManorLine` | 0 | 8 | 玩家未闭合轨迹 |
| `CManorNode` / `CManorUnit` / `CManorLineClient` | 0 | 多个 | 领地/轨迹数据结构 |
| `CItem` / `CRhythmWnd` / `CMusicConfig` | 0 | 多个 | 节奏、道具、谱面 |
| `CGWnd` 等 Gamma 类 | 大量同名 | 大量同名 | 见 §2.2 |

因此不能把《贪吃蛇乐园》的 `CSnake` 规则或服务端判定直接套到粉刷匠；
两作的玩法数据结构和核心类已经分家。

## 4. 粉刷匠里残留的“贪吃蛇”痕迹

### 4.1 `CSnakeConstant`：名字和加载器留下，内容是粉刷匠自己的常量表

粉刷匠 `1.3.3` 中，名字含 `Snake` 的类只剩 `CSnakeConstant` 一个：

```text
CSnakeConstant::Inst @ ...           （两版都有）
CSnakeConstant::Load @ ...           （两版都有）
CSnakeConstant::OnLoadedEnd @ ...    （两版都有）
```

- 贪吃蛇乐园：`CSnakeConstant` 仅 3 个方法；
- 粉刷匠：`CSnakeConstant` 有 **54 个方法**（上述 3 个核心方法 + 约 51 个
  `Get*` 常量 getter），并注册为 Lua 类型 `14CSnakeConstant`；
- 相关入口：`CGameAppClient::GetSnakeConstant()`、Lua 注册表里的
  `CSnakeConstant`、`CRegisterShellCommon` 中的 `config_registrations.cpp`；
- 构造/加载仍然读 `config/constant.txt`，但内容是粉刷匠自己的 121 行配置。

两版 `config/constant.txt` 对比（UTF-16LE TSV）：

| 项 | 贪吃蛇乐园 200.0.0 | 粉刷匠 1.3.3 |
|---|---:|---:|
| 数据行数 | 17 | 121 |
| 同名 key | — | 仅 `MoveSpeed`（120 → 80） |
| 典型 key | `NodeLen`、`InitNode`、`NodeRaduis`、`BallMoveSpeed`、`BigBallRadius`、`BigBallScore`、`SmallBallRadius`、`SmallBallScore`、`RadiusScaleFromScore`、`MapScaleFromScore`、`BaseMapScale`、`MaxMapScale`、`MaxRadiudScale`、`LimitTime`、`TimeForSubScore` | `InitWidth`、`InitRhythmID`、`InitLineRhythmID`、`SafeDistance`、`Rebirth`、`LineTooLongTip`、`CountDownMax`、`RhythmDeplete`、`ExpManorSpace`、`CoinRatio`、`ClanMemberCountMax` ... |

贪吃蛇的球/节点半径/吃球加分常量全部不在粉刷匠 `constant.txt` 里。
所以 `CSnakeConstant` 在粉刷匠中是“全局常量单例”的历史类名，
其字段和 getter 是粉刷匠业务常量，不是贪吃蛇规则表。
`CSnakeConstant::GetInitWidth` 的配置注释就是“初始领地边长”，
`GetSafeDistance`、`GetLineTooLongTip` 等也都对应粉刷匠的领地/轨迹/倒计时逻辑。

### 4.2 `snake1..4.tex`：前 8 个粉刷匠版本都在包里的死资源

- 四个文件与贪吃蛇乐园 `out/original/snake1..4.tex` 逐字节同 MD5：
  - `snake1.tex`：`168b2317ff6b194799af797660b8229e`
  - `snake2.tex`：`da95cb18808bfe076a8dedd9c795cae2`
  - `snake3.tex`：`1f044e552fae49101f6ae763bd2a012d`
  - `snake4.tex`：`6cad5cb620127a9b1edb866a3680ff31`
- 出现范围：粉刷匠 `1.1.6.6`、`1.1.6.8`、`1.1.6.10`、`1.1.7.1`、
  `1.1.16.1`、`1.1.19`、`1.1.20`、`1.1.24` 的包体和 `filelist` 里都有；
- 从 `1.2.3`、`1.3.0.1`、`1.3.3.4.7` 的 `filelist` 搜 `snake` 为 0；
- 在 `1.1.6.6/1.1.6.10/1.1.24` 的 `config/`、`gui/` 文本资源里搜
  `snake1.tex` 为 0，在 `1.1.6.6`、`1.3.3` 的 `libShellClient.so` 里也搜不到
  该字符串。

结论：这是资源层的贪吃蛇残留，游戏逻辑和界面都没有引用，
到 `1.2.3` 后被清理出 `filelist`。

### 4.3 其他前作痕迹

- `tcs_*` 命名（如 `tcs_jm002.tex`）属于更早的 UI/资源命名残留，
  见 [`unused-assets.md`](unused-assets.md)；
- 贪吃蛇乐园独有的 `Core::` 整套类在粉刷匠中不存在，说明分叉后
  粉刷匠还做过一次较大的基础层整理；
- `snake.txt`（贪吃蛇的皮肤/球配置，9 行）只存在于贪吃蛇乐园
  `config/`，粉刷匠 `1.3.3` 没有该文件。

## 5. 在粉刷匠中不再有效的贪吃蛇判定

`D:/16a_fenshuajiang-re/docs/native-analysis.md` 的“状态表”已经指出：

```text
自交立即死亡 | 已排除当前线分支 | ClearCloserPath -> DeleteFromLastTo 删除尾段，无 Die 调用
顶墙立即死亡 | 未见该分支支持 | CheckBarrier 将目标夹到最后通行格
```

这两条在粉刷匠 `1.3.3` 恢复源码中的具体证据如下。

### 5.1 自交：删掉闭环尾段，不是死亡

`src/shellclient/player/CPlayer/CPlayer.cpp`：

1. `CPlayer::OnSetPosition` 遍历玩家当前格周围 `radius` 范围；
2. 若撞到的是**自己当前线** `line_`：
   `if (line == line_) ClearCloserPath(unit);`
3. `CPlayer::ClearCloserPath`（原函数 `0x341562`）：

   ```cpp
   line_->DeleteFromLastTo(target);
   if (line_->IsEmpty()) {
       if (manor_) manor_->unregister_line(*line_);
       line_ = nullptr;
   }
   ```

4. `CManorLine::DeleteFromLastTo` 从末尾逐个删节点直到交点，**交点保留**，
   闭环尾段被移除，不调用 `CPlayer::Die`；
5. 撞到同领地非当前线走 `BreakOn`/分裂重连分支（粉刷匠另有实现），
   也不是“所有 BreakOn 都等于死亡”；
6. `CPlayer::Die` 的调用来自击杀/碰撞结算路径（`KilledByPlayer`）与
   `Suicide`，不从“自己撞自己线”这条分支进入。

因此：**自交立即死亡是错误规则**。粉刷匠的自交结果是截断闭环尾段。

### 5.2 顶墙：停在最后可通行格，不是死亡

`CGameScene::CheckBarrier`（`0x337d78`，恢复伪代码
`recovered/native/armeabi-v7a/libShellClient.so/game/CGameScene/00337d78.c`）：

- 沿目标方向逐格调用 `CheckUnitFlag(..., 1)` 检查障碍；
- 遇到障碍就 `break`，不再继续；
- 最后把输出目标设为最后可通行格（中心/逻辑格坐标）后返回；
- 函数内没有 `Die` 调用，也没有把玩家标记死亡的分支。

因此：**顶墙立即死亡是错误规则**。粉刷匠移动被墙阻挡时会停在墙前。

### 5.3 其他不能从贪吃蛇带入的规则

| 贪吃蛇乐园概念 | 粉刷匠 `1.3.3` 对应 | 不能沿用的理由 |
|---|---|---|
| `CSnake` 节点链、`NodeLen/NodeRaduis`、头尾移动 | `CManor`/`CManorLine`/`CManorUnit` 领地格子和轨迹 | 数据结构不同，`CSnake` 相关类全部不在 `.so` |
| `CBall`/`CBallClient` 吃球加分/成长 | 领地扩张、击杀结算、`CItem`、节奏玩法 | `CBall` 类、球常量、`snake.txt` 均不存在 |
| `CSnake::CheckCollision`/`Dead` 的碰撞死亡 | `CPlayer::OnSetPosition` 的碰撞列表、`KilledByPlayer`/`Die` | 粉刷匠的碰撞对象是玩家/轨迹/领地，不是蛇节点 |
| `CSnake::MoveOn`/`UpdateHead`/`UpdateTail` | `CPlayer` 移动 + `CheckBarrier` + `ClearCloserPath` | 移动与截断语义已重写 |
| `config/snake.txt` 皮肤球表 | 无 | 粉刷匠 `1.3.3` 无该配置 |

## 6. 给服务端重写/行为还原的注意事项

1. **不要实现“自交即死”“顶墙即死”**：这两条在粉刷匠没有代码依据，
   是开发/重写者受贪吃蛇玩法先验误导时最容易引入的错误；
2. **死亡只看粉刷匠的 `CPlayer::Die`/`KilledByPlayer` 链路**，
   不要从 `ClearCloserPath`、`CheckBarrier` 或 `BreakOn` 推断死亡；
3. **`CSnakeConstant` 不是贪吃蛇配置**：它只是沿用类名的粉刷匠常量单例，
   加载 `config/constant.txt`（121 行）；Lua 注册名仍是 `14CSnakeConstant`，
   是接口兼容残留；
4. **不要把 `snake1..4.tex` 当成 `1.2.3+` 的资源**：
   只有 `1.1.6.6`–`1.1.24` 带这四个文件，且无任何逻辑引用；
5. **需要原版判定时，回查粉刷匠 1.3.3 的恢复源码/原始 ARM**：
   `CPlayer::OnSetPosition`、`CPlayer::ClearCloserPath`、
   `CManorLine::DeleteFromLastTo`、`CGameScene::CheckBarrier`、
   `CManor::EnterHome`（`FindPath` + `RectangleDecomposition`）；
6. **不要把《贪吃蛇乐园》的类拼进粉刷匠的调用链**：
   `CSnake`/`CBall`/`CSnakeClient`/`CSnakeConfig`/`CSnakeRenderable`
   以及 `Core::` 命名空间在粉刷匠 `.so` 中都不存在。

## 7. 版本时间线小结

```text
贪吃蛇乐园 200.0.0
  └─ Gamma 引擎 + CGameAppClient/CGameMain/CGameScene/CSnake/CBall
        │
        ├─ 1.1.6.6  一测：引擎/更新/UI/Lua 框架≈73% 同名符号；玩法换成 CPlayer/CManor；
        │                  snake1..4.tex 仍在包内但无引用
        ├─ 1.1.6.8 / 1.1.6.10：继续增加粉刷匠玩法、引导、配置
        ├─ 1.1.7.1 二测：引擎骨架保持；snake1..4.tex 仍在
        ├─ 1.1.16.1 / 1.1.19 / 1.1.20 / 1.1.24：玩法/活动/节奏扩展，snake1..4.tex 仍在
        ├─ 1.2.3 / 1.3.0.1：filelist 不再含 snake1..4.tex
        └─ 1.3.3 最终：同名符号 7,098（69.8% of Snake / 49.7% of FSJ）；
                       唯一以 Snake 命名的类只剩 CSnakeConstant（已变为通用常量单例）
```

## 8. 证据边界

- 本文的继承比例来自 `.dynsym` 精确 mangled 名比较，不是对每个函数做二进制差分；
  贪吃蛇乐园 v7a 为 ARM 编码、粉刷匠 v7a 为 Thumb 编码，因此不比较函数字节长度，
  也不宣称所有同名函数实现逐字节相同；
- 贪吃蛇乐园 `CSnake::CheckCollision/Dead` 的具体分支本轮没有逐函数重新反编译，
  它们在此只作为“贪吃蛇玩法对应符号”的证据，不把其内部死亡条件写成定论；
  粉刷匠侧的自交/顶墙结论来自粉刷匠 `1.3.3` 自身恢复源码和原生伪代码；
- 粉刷匠恢复源码来自 `D:/16a_fenshuajiang-re/`（仓库主 pin 为粉刷匠 1.3.3
  `libShellClient.so` `07e2461b...96aa7`），用于解释规则，不代表原厂源码全文；
- 相关前作资料见：
  - `Gamma引擎相关/docs/modules/android/snakeparadise-v200-0-0.md`
  - `Gamma引擎相关/docs/modules/android/battleofpainter-v1-1-6-6.md`
  - `Gamma引擎相关/docs/products/battleofpainter/unused-assets.md`
  - `D:/16a_fenshuajiang-re/docs/native-analysis.md` §7
