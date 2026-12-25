# 粉刷匠 Native 崩溃隐患

> 适用版本：`1.3.3.4.7`（`libShellClient.so`，build-id
> `4f02bab4278c9b6884d3b43259a6e6f854843caf`）。
> 异常/信号处理机制本身见
> [`../../features/native-exception-handling-android.md`](../../features/native-exception-handling-android.md)。
> 相关：[`rhythm-system.md`](rhythm-system.md)（局内冻结/焦点丢失）、
> Re0 专题 `Re0_dedicated/docs/additional-research/field-line-sync.md`、
> `field-manor-ownership-review.md`。

## 1. 先说结论

粉刷匠的崩溃不是单一“空指针没判”能解释的，而是几类问题叠加：

1. **对象生命周期/归属指针没有清理**：格子（`CManorUnit+8`）→ 旗（`CManor*`），
   玩家（`CPlayer+0x124`）→ 旗，线（`CManorLine*`）→ 玩家/领地；
   旗被删、玩家重连/重生、同 id 重建时，旧指针会留在网格、玩家、线树里。
2. **少数关键路径确实没有判空**：`CManor::AddManorUnit` 的 peer-kill 分支、
   `CManor::AddPlayer`、`CManor::RemoveLinesByPlayer`、`CManorLine::AddUnit`、
   `#1` 的线格解析循环等。
3. **协议边界/顺序敏感**：`#17` 与 `#2` 必须原子、旗 id 不能复用、同 oid 不能
   无 destroy 直接重建、`#1` 线记录 `nCells==1` + 方向字节 0 会死循环、
   大范围清格在单帧主线程做会 ANR。
4. **崩溃处理本身帮不上忙**：`CGameAppClient::GetDumpSignal` 把 `SIGSEGV` 删除了，
   现代 Android 也没有 `libcorkscrew.so`，所以绝大多数 native 空指针崩溃没有任何
   `recv signal` / backtrace 日志，只剩系统 tombstone（且真机符号化需要 root +
   `setenforce 0`；Houdini 模拟器下 PC 还常落在翻译缓存匿名段）。

Re0 的 `re0hook` 里已经能看到的补丁（`CManor::AddManorUnit` 空 owner 守卫、
`CManorClient` 工厂复用）只堵住了部分入口；即使换成语义更完整的服务端，
只要对局足够激烈（大领地、频繁死亡/重生/碰撞/重连），客户端仍会踩到下面这些路径。

---

## 2. 已观测的崩溃签名（1.3.3）

tombstone 证据来自 `Re0_dedicated/_agent-sandbox-network/_crash/tombstone_16..30`
（2026-10-10 前后）以及后续另一份更完整服务端测试留下的
`_agent-sandbox-re0-261011/tombstone_07_20261013154057_server_ea9b675_client_cdd9a17`
（2026-10-13，进程已运行 4330 秒后崩溃）。所有 tombstone 的
`libShellClient.so` build-id 都是同一个 `4f02bab4278c9b6884d3b43259a6e6f854843caf`。

| 签名 | 位置 | 机制/触发 | 对应 tombstone |
|---|---|---|---|
| `SIGSEGV fault 0x124` | `CManor::AddManorUnit` `0x33E55C`/`0x33E560` | peer-kill 分支把 `CManor+0x50` / owner 玩家指针直接当 `CPlayer*` 读 `+0x124`，两处都可能为 NULL | t23、t25、t28、t29、t30 |
| `SIGSEGV fault 0xC`（`edi=&RemoveLinesByPlayer`） | `CManor::RemoveLinesByPlayer` `0x33E8B0` | 传入的 `manor` 已释放/被清零，`[manor+0x2C]` 指向空树头 0 → `sub_43BF2C(0)` 读 `[0+0xC]` | t16–t20、t22、t26、t27 |
| `SIGSEGV fault 0x1C`（Guest 返回地址 `0x33E8C9`/`0x33E8CC`/`0x33E8CE` 在栈上） | 同一个 `CManor::RemoveLinesByPlayer` | 线树/节点指针失效（空树头、freed manor 或坏节点），比 `0xC` 更靠后一步；后续服务端测试仍复现 | tombstone_07（2026-10-13） |
| `SIGSEGV fault 0x1` / `0x5` | `CManorLine::~CManorLine` `0x33E650` / 拆场链 | 结算/换场拆除线对象时 node/owner 指针不一致；根因尚未完全定位 | t21、t24 |
| `SIGSEGV fault 0x15`（写 `manor+21`） | 写已销毁/孪生 `CManor` 颜色字节 | `CreateManor` 每次都 `new`，同 id 旧旗被替换但格子/玩家仍指向旧对象 → 野对象写 | re0hook 早期实测记录（`fault addr 0x15`） |
| ANR（无 tombstone） | `#1` 线记录解析 `0x3891A0–0x3891B4` | `nCells==1` 且方向字节为 `0` 时位循环永不退出 | 2026-10-10 线同步试作记录 |

---

## 3. 逐项分析

### 3.1 `CManor::AddManorUnit` peer-kill 空 owner（fault 0x124）

`CManor::AddManorUnit`（`0x33E424`）在把新 unit 放入旗之前，会检查相邻/重叠格的
兄弟 unit；如果是敌方 unit，走 peer-kill 分支（`0x33E54A` 起）：

```asm
33E54A  ldr   r2, [r5,#0x18]          ; scene
33E54C  mov   r0, r4                  ; unit
33E54E  bl    CManorUnit::GetPeerUnit
33E552  ldr   r0, [r0,#0x8]           ; peer unit 的 owner (CManor*)
33E554  ldr   r3, [r0]                ; vtable
33E556  ldr   r3, [r3,#0x8]
33E558  blx   r3                      ; 返回 peer 的 owner player -> r0
33E55A  ldr   r1, [r5,#0x50]          ; 本旗 +0x50 的 CPlayer* 指针
33E55C  ldr.w r3, [r1,#0x124]         ; 无判空：r1 为 NULL -> fault 0x124
33E560  ldr.w r2, [r0,#0x124]         ; 无判空：r0 为 NULL -> fault 0x124
```

- 两处都缺 null 检查：`r1 = CManor+0x50`（1.3.3 `CManor` 构造时 `0x33DE1C` 清零）
  和 `r0 = peer owner player` 都可能是 NULL。
- 典型触发：服务端在**同一批/同一帧**里先发 `#17` 建旗、再发 `#2` 绑玩家；
  客户端在两条消息之间跑了一帧本地逻辑，新旗尚无 owner 就被其他 unit 的
  peer-kill 分支扫到。重连补发 `#17`、圈全场、AI/真人重生都容易命中。
- Re0 的规避：
  - `re0hook` 在 `0x33E55C` 打 86B trampoline，`r0==0` 跳过击杀（后续又补过
    `r1==0` 守卫）；`hits`/`null-skips` 计数写到 `0x6D7000/0x6D7004`。
  - 服务端把 `#17`+`#2` 放进同一个 KCP 批；AI 顶替/重生也按该顺序。
- 但客户端本身仍是“无 owner 旗 + 批量建格 = 可能崩”，服务端应把这条当作硬约束。

### 3.2 `CManor::RemoveLinesByPlayer` 野/空旗（fault 0xC / 0x1C）

`CManor::RemoveLinesByPlayer`（`0x33E8B0`）：

```asm
33E8B4  add.w r8, r0, #0x24           ; 空树哨兵
33E8B8  ldr   r4, [r0,#0x2c]          ; 线树根/头；对象已清零/释放时为 0
33E8BE  cmp   r4, r8
33E8C0  beq   ret
...
33E8C4  bl    sub_43BF2C              ; 读 [r0+0xC] -> 若 r4=0 则 fault 0xC
33E8C8  ldr   r4, [r4,#0x10]
33E8CA  ldr   r3, [r4]                ; 若节点/值被破坏，后续按 [r4+8] 等偏移崩
33E8CC  ldr   r3, [r3,#8]
33E8CE  mov   r7, r0
33E8D0  mov   r0, r4
33E8D2  blx   r3                      ; 虚调用线对象
```

上游链条：

- `CManor::RemovePlayer`（`0x33E90E`）先调用 `RemoveLinesByPlayer`，再从玩家树摘除并
  `player+0x124 = 0`；当 `[manor+0x4C] == 0`（玩家数归零）时，尾调
  `*(*(manor)+0x18)` = **vtable[6]，删除空旗**。
- `CManor::~CManor`（`0x33E9C8`）只清两棵红黑树、置 `+0x14 = CheckDestroy=1`、
  自身解链；**从不遍历场景网格清理 `unit+8` 等外部引用**。
- 服务端若复用已删除旗的 id（或重复 `#2` / `#17` / 重连流程里同一 id 重建），
  玩家/单元重新指向这块已释放内存；下一次 `#3` destroy、重生、`/ForceCloseField`
  重连或结算拆场时就会在 `RemoveLinesByPlayer` 里触发 `fault 0xC`。
- t07 的 `fault 0x1C` 也是同一函数：栈上能看到 Guest 返回地址
  `0x0533e8c9`/`0x0533e8cc`/`0x0533e8ce`（模块偏移 `0x33E8C9/C/E`），但崩溃 PC
  落在 Houdini 翻译缓存（匿名段），无法直接还原到具体指令。可以确认的是
  `manor+0x2C` 侧拿到的不是简单空树头 0，而是**已坏/已释放的线树节点**，在后续
  解引用时崩在偏移 `0x1C`。后续服务端（2026-10-13）已经跑了几千秒，最终仍因
  这类历史脏引用在激烈对局中崩溃。

### 3.3 `CPlayer::OnInsertToScene` → `CManor::AddPlayer` 空旗（fault 0x40）

`CPlayer::OnInsertToScene`（`0x3432A4`）：

```asm
3432CA  ldr   r1, [r4,#0x50]          ; m_nManorID（来自 ctx SPC_TEAM_ID）
3432D8  ldr   r0, [r4,#0x14]          ; scene
3432DA  bl    CGameScene::GetManor    ; 找不到返回 NULL，未判空
3432E0  str.w r0, [r4,#0x124]         ; player+292 = manor (可为 NULL)
3432E4  bl    CManor::AddPlayer       ; this=r0=manor，r1=player
```

`CManor::AddPlayer`（`0x33DF4A`）第一条实质指令就是：

```asm
33DF52  ldr   r2, [r0,#0x40]          ; r0=NULL -> fault 0x40
```

- 触发条件：`#2 CF2C_NotifyPlayerCreate` 的 `SPlayerContex.SPC_TEAM_ID`
  （服务端 `team_id` / `m_nManorID`）指向的旗**尚未在客户端旗树中创建**，
  或指向已被删除的 id。
- 服务端必须保证：`#2` 之前该玩家 `SPC_TEAM_ID` 对应的旗已经通过 `#1`/`#17`
  存在且是活对象；不能只保证“队伍号”一致而 manor id 不一致。
- Re0 踩坑记录里也出现过“旗不存在 → 玩家 `+292=null` → 画不出线”的现象；
  如果 `OnInsertToScene` 被调用，同样会向 `AddPlayer(NULL)` 走，属于残留地雷。

### 3.4 `CManorLine::AddUnit` 空线 + peer=NULL（fault 0xC/0xE）

`CManorLine::AddUnit`（`0x33E38A`）的 `peer` 参数可以是 NULL；此时它按
“从线尾获取上一格”处理：

```asm
33E3AC  bl    CManorNode::GetLast     ; 空链返回 NULL (0x33DC42)
33E3B0  mov   r1, r5
33E3B2  mov   r4, r0                  ; r4 = last，可为 NULL
33E3B4  mov   r0, r6
33E3B6  bl    CManorNode::PushBack    ; 先压入新 unit
...
33E3D0  ldrh  r3, [r5,#0xC]           ; 新 unit 坐标
33E3D2  ldrh  r2, [r4,#0xC]           ; r4==NULL -> fault 0xC
33E3D4  ldrh  r3, [r4,#0xE]           ; (部分路径会表现为 fault 0xE)
```

- 空线上加入第一格时**必须**传非空 `peer`（客户端原版传的是“上一格/离旗端外推格”）。
- 服务端 `#1` 线记录或自定义 `#24 LineSync` 若给出一条线 `nCells==0/1`、首尾相同
  （`u0==u1`，早年 `x | (y<<8)` 打包错误造成过）或 peer 取不到，就会让线变成
  空链/自环，随后玩家一移动就崩。
- 同理 `#1` 的线记录还要求玩家对象已存在；若 `GetCharacterByID(objectID)` 返回 NULL，
  `CreateLineFromCrossPos(manor, NULL, ...)` / `SetCurLine(NULL, ...)` 一路都可能
  把 NULL 传进线逻辑。Re0 因此放弃在 `#1` 里带线，改用 `#24` 在 `#2`/`#11` 之后
  同步；并且首格外推一个合法 peer。

### 3.5 `CManorLine::~CManorLine` 拆线崩溃（fault 0x1/0x5）

`CManorLine::~CManorLine`（`0x33E650`）流程：

```asm
33E660  bl    DeleteFromLastTo(NULL)  ; 循环 GetLast + 虚调 RemoveUnit
33E666  bl    GetPlayer               ; CManorLine+0x1C
33E66A  cbz   r0, skip
33E674  ldr   r3, [r0]                ; player vtable
33E676  ldr   r3, [r3,#0xBC]          ; 通知 player 清 curLine / waypoint
33E67A  blx   r3
```

`t21`/`t24` 在结算/拆场时出现 `fault 0x1`/`0x5`：`CManorLine+0x1C` 是保存的玩家
指针（`GetPlayer` 直接 `ldr r0,[r0,#0x1C]`），此时它已经变成 `0x1`/`0x5` 这类
非法值（或节点链已损坏），后续 `ldr r3,[r0]` / 拆节点时就在地址 1/5 处 SIGSEGV。
这类崩溃与死亡、重生、换场、结算的线对象销毁顺序强相关，属于客户端对象
生命周期 bug；服务端能做的是避免在同一时刻制造大量死亡/重建/重连。

### 3.6 同 id 重建 / 孪生旗 / 野指针（fault 0x15 与幽灵领地）

- `CGameScene::AddManor`（`0x338FEC`）在 id 已存在时仍会调用工厂
  `CGameScene::CreateManor`；客户端实现 `CGameSceneClient::CreateManor`
  （`0x38EBE4`）**每次都 `operator new(0x6C)` + 构造**，不会复用旧对象。
- 结果：树里指向新对象，旧对象仍被网格 `unit+8`、`player+0x124`、线树引用 →
  出现“同一 id 两面旗”的幽灵领地/颜色错乱；旧对象一旦被释放，再写
  `manor+21`（颜色）就是 `fault 0x15` 这类野指针写。
- Re0 在 `re0hook` 里钩了 `CreateManor`：id 已存在则复用旧对象并只改颜色；
  服务端则用 manorID-per-life（死亡后不复用旧 id）配合。
- 同 oid 重复 `#2` 也会触发删除旧对象：`CF2C_NotifyPlayerCreate` handler
  （`0x389434`）发现旧玩家存在就 `CManor::RemovePlayer(oldManor, oldPlayer)` +
  `scene->DestroyPlayer(oldPlayer)`，随后重新 `CreatePlayer`。若旧旗因此被删空，
  旧玩家/旧 manor 指针残留或新玩家沿用同 manor id，就会在后续 `RemoveLinesByPlayer`
  中变成 fault 0xC（t27 就是 AI 顶替沿用旧 manor id 的案例）。
- 服务端约束：同 oid 必须先 `#3(oid,0)` 销毁并让客户端处理完，再重建 `#2`；
  重连时对仍然活着的对象不要广播重建 `#2`；已删除的 manor id 永不复用。

### 3.7 `#1 AnswerJoinRoomSucceed` 的死循环（ANR）

`CGameConnToField::OnMsgCommand<CF2C_AnswerJoinRoomSucceed>`（`0x388C4C`）里
解析线记录时，`0x3891A0–0x3891B4` 有一段位扫描循环：

```asm
3891A0  ldrh  r3, [r9]                ; nCells
3891A4  cmp   r3, #1
3891A6  bne   other
3891A8  ldrb  r2, [r7]                ; 方向字节
3891AA  ands.w r1, r3, r2
3891AE  bne   done
3891B0  lsls  r3, r3, #1
3891B2  uxtb  r3, r3
3891B4  b     0x3891AA
```

- 当 `nCells == 1` 且方向字节 `r2 == 0` 时，`r3` 从 1 左移到 0 后一直为 0，
  `ands r3, r2` 永远为 0 → **主线程死循环**，系统判定 ANR（没有 tombstone）。
- 这不是正常协议数据；但说明客户端对 `#1` 的线记录没有健壮的边界检查。
  服务端/自定义同步消息必须保证：`nCells >= 2`、方向字节非 0、单包不超过
  shell 帧上限（1023B），且不要在 `#1` 里带依赖尚未创建玩家的线记录。
- 历史上还有较长的 `#4` 轨迹回放/大量 `Position Not Line` 日志导致主线程卡死
  被系统杀掉（无 tombstone）的记录；同样属于“服务端可以避免诱导的 ANR”。

### 3.8 大范围清格/重建的 ANR 风险

`CManor::RemoveUnit` + `CGameSceneClient::InvalideManorEntity` 的单格成本不低
（更新网格、计分、重绘失效、触发客户端回调）。Re0 早期用自定义 `#13 ClearManor`
一次性清 4050 格时，客户端主线程长时间占用直接 ANR；后来改成 outbox 摊发、
每次 24 格、每 tick 限量才稳定。

同理，激烈对局里一口气发大量 `#17`（整张地图）、大量 `#2`/`#3` 同时重建、
或整屏结算拆线，都会把客户端单帧工作量放大到卡顿/ANR。服务端应把大块状态变更
切片、限速，并避免在同一帧给客户端造成“大量格子换主 + 大量对象销毁/创建”。

### 3.9 局内冻结（非 native 崩溃，但玩家会感知为“卡死/未响应”）

`rhythm-system.md` 记录了两个与 native 崩溃无关的冻结：

- 谱面周期 `T = lastRowTime - firstRowTime`，`CGameSceneClient::Update` 在音乐循环
  delta 为负时加 `T`，与实际 mp3 长度 `L` 不一致会造成约 `|L-T|` 的冻结
  （例如 `zhongguofeng1zhongsu` ≈ 74.9s、`sugelan1jisu` ≈ 77.2s 后才恢复）。
- 失焦时 `CAudio::IsActive()` 变 false → `CMusic::Update` 暂停 →
  `CGameSceneClient::OnPause` 置 `+1272` → `MusicIsPlaying()` 为 false →
  `CRhythmWnd::UpdateTime` 跳过；节奏速度停在最后一次的 `HighSpeed/MoveSpeed`，
  期间不处理 Miss，回到前台要等恢复。玩家视角也像“卡住/没响应”。

这类问题不会产生 signal 11 或 tombstone；排查“未响应”时需要把 APK 的节奏/音乐
状态与系统 ANR trace 分开看。

---

## 4. 为什么“没有判空”集中在这些地方

可以观察到，不少协议 handler 其实做了防护：

- `CF2C_NotifyPlayerDestroy`（`0x388330`）：scene 为空、`GetCharacterByID` 为空
  都直接返回；
- `CF2C_NotifyPlayerMoveTo`（`0x3895D8`）、`#8`、`#9` 等也检查 scene/character；
- `CPlayer::KilledByPlayer`（`0x342054`）对 `killer == NULL` 有整套 `if (a2 != nullptr)` 保护；
- `CGameSceneClient::OnTick` 对 `GetCharacterByID` 返回 NULL 做了回退处理。

问题集中在**对象模型内部和生命周期回调**：

| 位置 | 缺失的检查 | 正常假设 |
|---|---|---|
| `CManor::AddManorUnit` `0x33E55C/E560` | `CManor+0x50` / peer owner player 非空 | 旗一定绑定 owner 玩家 |
| `CManor::AddPlayer` `0x33DF52` | `this != NULL` | `SPC_TEAM_ID` 对应的旗一定存在 |
| `CManor::RemoveLinesByPlayer` `0x33E8B8` | `manor` 未被释放/清零、线树头有效 | `manor+0x2C` 指向合法树头 |
| `CManorLine::AddUnit` `0x33E3D2/D4` | `GetLast()!=NULL` | 空线第一格必须给非空 peer |
| `CManorLine::~CManorLine` `0x33E662` 起 | player/node 指针仍有效 | 拆场前对象关系完整 |
| `CManor::RemovePlayer` `0x33E9B4` 尾调 `vtable[6]` | 删除空旗后外部引用清空 | 删除后不得再引用该旗/复用 id |
| `CGameSceneClient::CreateManor` `0x38EBE4` | 同 id 复用 | `AddManor` 每次只建新对象 |
| `#1` 线解析 `0x3891AA` | 方向字节/循环终止条件 | 客户端收到的线记录合法 |

此外，引擎层只能在 `GammaException` 的 37 个静态调用点（图形/资源/顶点/网络底层）
报错；玩法层没有 C++ 异常保护，大多数信号又被忽略或绕过，因此这些隐患一旦踩中
就是直接 SIGSEGV/ANR。

---

## 5. 服务端可落地的硬约束

1. **旗先于玩家**：任何 `#2` 之前，其 `SPlayerContex.SPC_TEAM_ID` 指向的 manor
   必须已经通过 `#1`/`#17` 在客户端建立且未被销毁。
2. **`#17` + `#2` 原子下发**：真人重生、AI 上场/重生、入局补旗必须把建旗与绑玩家
   放进同一个 KCP 批/同一个 shell 帧批次，避免中间插帧跑到 peer-kill 分支。
3. **manor id 永不复用**：玩家数归零的旗会被客户端 `vtable[6]` 删除；下次重生/顶替
   必须分配新 id（Re0 的 `alloc_manor_id` / manorID-per-life）。
4. **同 oid 不原地重建**：先 `#3(oid, 0)` 让客户端完成 `DestroyPlayer + RemovePlayer`，
   再发新 `#2`；重连时客户端对象还活着就不要广播重建 `#2`。
5. **不要产生孤儿/重复旗对象**：同一 manor id 不要并发/重叠发送多个 `#17`
   创建流程；避免与删除/重连流程竞争。
6. **线同步协议边界**：线记录/自定义同步必须保证 `nCells >= 2`、首格 peer 非空且
   不重复/不越界、`x | (y<<16)` 打包、整包 ≤1023B；依赖的玩家对象必须已创建。
7. **所有批量操作限速/切片**：大范围清格、整地图 `#17`、大量重生/销毁不要在同一帧
   灌给客户端；单批大小与频率都要有上限（Re0 用 24 格/批、outbox、64 格/帧预算）。
8. **消息长度与字段校验**：不要让 `#1` 等变长消息超出 shell 1023B 或产生
   `nCells==1`/方向 0 的非法条目；避免重复 `#3` 销毁同一个对象。

## 6. 客户端 hook / 现代化壳可以补的守卫

`re0hook` 的路线（`DT_NEEDED` 注入 + 运行时 `mprotect`/写 trampoline）已验证可行；
目前已做：

- `CManor::AddManorUnit` `0x33E55C` 空 owner 跳过（re0hook `patch_guard`）；
- `CManorClient` 工厂 `0x38EBE4` id 已存在则复用（`patch_factory`）；
- 自定义 `#24 LineSync` / `#13 ClearManor` handler（`install_handlers`）。

还可扩展的诊断/防护点（按需二选一：临时诊断或长期兼容）：

- 在注入库里自行 `sigaction(SIGSEGV, SA_SIGINFO|SA_ONSTACK)`，只做最小
  async-signal-safe 记录（寄存器、`/proc/self/maps`、崩溃地址）后 `_exit(139)`，
  用来补上 Gamma 删除 SIGSEGV 的盲区；
- `CManor::AddPlayer` `0x33DF4A` 入口 `r0==0` 直接返回；
- `CManor::RemoveLinesByPlayer` `0x33E8B0` 入口检查 `manor==NULL` 或
  `[manor+0x2C]==0` 直接返回；
- `CManorLine::AddUnit` `0x33E3AA` 若 `GetLast()==NULL` 且 `peer==NULL`，给一个
  安全的空/跳过路径；
- `#1` 线解析循环 `0x3891AA` 加计数器/方向 0 退出；
- 对 `#2` 同 oid 重建路径加 `oldManor` 活体/引用检查（或直接丢弃异常消息）。

> 注意：hook 只能减少崩溃，不能修复客户端对象归属模型；要彻底稳定，
> 现代客户端（gamma-next 方向）需要重新实现/替换 `CManor`/`CManorLine`/玩家对象的
> 生命周期管理，而不是继续在旧 32 位二进制上叠 trampoline。
