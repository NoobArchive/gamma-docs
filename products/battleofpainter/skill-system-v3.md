# 技能系统 V3（1.3.3 Magic 机制）

> 适用版本：`1.3.3.4.7`（`libShellClient.so`）。
> 数据：`config/skill/skilllevel.txt`（实际 Magic 配置）、
> `config/resource/skill.txt`（技能养成/UI 元数据）、
> `config/resource/equip_skill.txt`（绑定被动槽）、`config/ai.txt`（AI 行为配置）。
> 相关文档：[`skill-system-v2.md`](skill-system-v2.md)、
> [`player-res/README.md`](player-res/README.md)、[`rhythm-system.md`](rhythm-system.md)。

## 1. 总览

V3 技能系统的核心不是“每技能一个类”，而是：

- 技能本身只是一张**表数据**：`skill/skilllevel.txt` 里每行是
  `(nID, nLevel)` 对应的一组参数（冷却、特效、最多 6 个 Magic）；
- 每个 `CPlayer` 持有一个 `CFightCalculator`（`CPlayer+344`），
  负责技能冷却、被动技能表、条件加成和当前生效的 Magic 列表；
- 每个 Magic 是 `CMagicPropertyPool` 里按 **MagicID(1..20)** 注册的
  单例对象（`CMagicPropertyBase` 派生类），执行时把 `SMagicContext`
  （MagicID、持续时间 Time、Param1..4）传给 `OnAdd/OnUpdate/OnKill/
  OnRemove` 钩子；
- 所有数值效果最终落到 `CFightCalculator` 的 **22 个
  `Simple32Property`（下标 0..21）** 上，或者直接调用 `CPlayer`
  / `CPlayerClient` 的虚方法（加额外速度、固化轨迹线、召唤 AI、隐身、
  调镜头等）。

也就是说：**技能 = 触发一组 Magic；Magic = 改属性/直接改角色状态；
Simple32Property = 角色局内数值总线**。

## 2. 数据文件

### 2.1 `config/skill/skilllevel.txt`

`CSkillConf::Load`（`0x37bcd4`）固定加载 `skill/skilllevel.txt`；
`CSkillConf::OnLoadedEnd`（`0x37c634`）解析每一行：

| 列 | 含义 |
|---|---|
| `nID` | 技能 ID |
| `nLevel` | 等级（1..；当前表实际只用到 1..6） |
| `nAIRandom` | AI 随机选技能时的权重（0 = AI 不随机选） |
| `szEffect` | 施放时挂到 RenderObject 的特效路径（`fx/cast`/`useskill`） |
| `nCD` | 冷却毫秒；**0 表示被动技能路径**，非 0 表示主动技能路径 |
| `nMagic1..6 ID/Time/Param1..4` | 最多 6 个 Magic 槽；遇到 `ID=0` 立即停止解析 |

关键实现细节：

1. **存储结构 `SSkillData`**（每个 `(nID,nLevel)` 一条，红黑树按
   `nID<<8 | nLevel` 查表）：
   - `+16` `nID` (u16)、`+18` `nLevel` (u8)；
   - `+19` 字节：`1` = 该技能不含 `GetUseType()==2` 的 Magic，可本地
     直接生效；`0` = 含 instant/type2 Magic（1.3.3 里只有 Magic 9
     `CMPConcrete` 和 Magic 11 `CMPSummonAI`），本地预测时需等服务端
     `CF2C_UseSkill` 确认（见 §4）；
   - `+20` `szEffect` 字符串、`+24` `nCD`；
   - `+28` 起 6 个 24 字节 Magic 槽：
     `MagicID(u16,+0)`、`Time(+4)`、`Param1(+8)`、`Param2(+12)`、
     `Param3(+16)`、`Param4(+20)`。
2. **被动技能的 Time 会被强制改成 -1**：
   ```c
   // CSkillConf::OnLoadedEnd
   entry.Time = (skill.nCD != 0) ? CTabFile.GetInteger("nMagicXTime") : -1;
   ```
   所以 `skilllevel.txt` 里被动技能写的 `Time=1000/3000` 实际被忽略；
   被动 Magic 一旦 `OnAdd` 就是永久的（直到技能被替换或战斗结束）。
3. **AI 随机技能池**：`nAIRandom` 大于 0 的行按 `nCD` 分成主动池
   （`+8` 字符串）和被动池（`+12` 字符串），按权重重复技能 ID；
   `CSkillConf::GetActiveSkillRandIDAndAI` / `GetPassiveSkillRandIDAndAI`
   给 `CGameScene::AddRandomAI` 随机选 AI 技能。注意同一 ID 的多个等级
   会累加权重（例如 Lv1..6 的 `nAIRandom` 相加）。
4. Magic ID 必须在 `1..20` 内注册；`0` 是槽位结束标记。

### 2.2 `config/resource/skill.txt`

技能养成/UI 元数据（`CTableConfigMgr` 的 `"skill"` 表）：

- `nSkillType`：`1` 主动、`2` 被动、`4` 绑定被动（名称带“（绑）”，
  数值等于同类普通被动 Lv4）；
- `nShow`：`0` 不在技能养成列表显示（见 §8 未启用技能）；
- `nDelockType1 / nDelockValue1`：解锁消耗货币（`currency.txt` 的
  `nID`，1=音符）与数量；
- `nDelockType2 / nDelockValue2`：额外解锁条件；`2`=`eSDDT_PreSkill`
  前置技能，`Value2` 是前置 skillID；
- `nInitState`：初始状态（`eSDST_Lock=0`、`CanDeblock=1`、`Unlock=2`、
  `LevelMax=3`；例如技能 3、105 初始为已解锁 2；绑定技能为满级 3）；
- `nMaxLevel`：最高等级（普通技能 6，绑定技能 1）；
- `nUpgradeType`：升级消耗货币索引（2=乐能量）；`nCurLV1..10` 是各当前
  等级升级所需数量，`nWholeLV1..10` 是其累计值；
- `nExpMatchLevel1..10`：按玩家等级/场景匹配当前生效的技能等级档位，
  由 `CPlayerClient::GetSceneSkillTopLevel` 与
  `CPlayer::NotifySimple32PropertyChanged` 使用；
- `nShow/nSort/nIconID/nAcquire/nPropvalue`：列表排序、图标、获取来源等。

### 2.3 `config/resource/equip_skill.txt`

只有 1 行：

```text
nID=1, nPassiveEnable=0, nPassiveSkillCount=3,
nPassiveSkill0..4 = 1001,1002,1003,0,0
```

这些 ID 对应 `skill.txt` 的 `nSkillType=4` 绑定技能。但
**`nPassiveEnable=0`**：`CGameButton.lua:InitEquipPassiveSkill` 和
`CPlayer::NotifySimple32PropertyChanged` 都会检查该开关，等于 0 时
直接不启用；所以 1.3.3 中 1001..1012 实际没有绑定到任何皮肤上（只存在
表数据/图标配置里）。官方默认皮肤 1 的绑定被动是“万磁王/宝石猎人/
杀手狂欢”的绑定版，但同样因 `nPassiveEnable=0` 未生效。

## 3. 运行时结构

### 3.1 `CFightCalculator`（`0x3346dc`）

`CPlayer` 构造时创建，`CPlayer+344` 指向它。字段布局（按 4 字节索引）：

| 偏移 | 内容 |
|---:|---|
| `+32` | 所属 `CPlayer*` |
| `+36` | 默认技能等级（初值 1；`UseSkill` level=0 时回退到这里） |
| `+40` | 当前最近一次 `AddSkill` 的 `SSkillData*` |
| `+44..+131` | `Simple32Property[22]`（下标 0..21） |
| `+132/+136` | 主动技能冷却表 `map<skillID, endTick>`（红黑树） |
| `+156/+160` | 被动技能表 `map<skillID, level>` |
| `+168..` | counter 等 |
| `+180/+184` | 条件加成 `vector<SScoreCondiction>`（每条 16 字节：`condProp, threshold, targetProp, bonus`） |
| `+192` | 生效中的 Magic 节点链表（每节点 0x38 字节：`SMagicContext` 40B + list 8B + startTick u64） |
| `+38` | 冷却表条目计数；为 0 且 Magic 表空时 `OnTick` 会反注册自己的 10ms tick |

关键方法：

- `AddSkill(skillID, level, a4)`（`0x334ff0`）：
  - `a4=false`：本地预测施放（UI/本地玩家）；`a4=true`：来自服务端
    `CF2C_UseSkill` 或被动添加的权威调用；
  - 查 `CSkillConf::GetSkill`，找不到返回 0；
  - `nCD==0` 走**被动路径**（§2.1）：先查 `map<skillID,level>`，如果
    已有旧等级则对旧等级的 6 个 Magic 逐个调用 `OnRemove(..., -1)`，
    否则插入/更新为当前等级，再执行 `OnAdd`；
  - `nCD!=0` 走**主动路径**：`a4==false` 时查冷却表，未到期返回 0；
    计算 `cooldown = nCD + GetSimple32Property(14)*nCD/10000`，写入
    当前 tick + cooldown；`a4==true` 不写冷却表（只负责权威广播的
    Magic 生效）；
  - Magic 生效判定：
    ```c
    if (skillData.bCanLocalCast != 0 || a4 || player->IsEnableOutput() != 0)
        for (each magic) AddMagic(magic);
    ```
    其中 `bCanLocalCast = !hasType2Magic`，`player->IsEnableOutput()`
    （CPlayer vtable+84）等于 `*(scene+456)+24 == 0`；联机客户端该值为 0，
    单机/离线场景为 1。因此：
    - 联机客户端：普通技能因 `bCanLocalCast=1` 本地立即生效（服务端广播
      给其他玩家时再执行一次）；只有含 Magic 9/11 的 type2 技能本地只记
      冷却、等 `CF2C_UseSkill`（`a4=true`）确认后才执行 Magic；
    - 单机/离线场景：`IsEnableOutput()==1`，所有技能（含 type2）本地直接
      执行 Magic。
  - 若 CFightCalculator 尚未注册 tick，则注册 10ms tick。
- `AddMagic(pMagic)`（`0x3348f8`）：
  - 通过 `CMagicPropertyPool::GetMagicProperty(magicID)` 取单例；
  - 把 24 字节槽数据展开成 40 字节 `SMagicContext`：
    `+0` MagicID、`+4` Time、`+8..+20` Param1..4、`+24..+36` 运行时
    临时值（初始未清零，但例如 Magic 3 会在 OnAdd 里写 0）；
  - 调用 `Magic->OnAdd(ownerPlayer, context, 0)`；
  - 若 `Time != -1`，分配 `SMagicNode`、记录当前 tick，插入 `+192`
    链表；若 `Time == -1`（被动永久 Magic）只执行 `OnAdd`，不挂节点。
- `UpdateMagic(player_or_victim)`（`0x3349dc`）：
  - 每 10ms tick：遍历所有节点，`elapsed = now - startTick`；
    若 `elapsed < node.Time` 且 `OnUpdate(owner, ctx, elapsed)!=0`
    则保留，否则调用 `OnRemove(owner, ctx, elapsed)` 并删除节点；
  - `OnKilling`（`0x334b04`）传入 `victim` 时：对击杀者的所有 Magic
    节点调用 `OnKilling(owner, victim, ctx, elapsed)`（用于 Magic 10），
    然后重新 `UpdateMagic`；同时如果受害者所属队伍只剩 1 人
    （`manor+0x4C == 1`），给击杀者的 `Simple32Property[2]` +1。
- `OnTick`（`0x334b2a`）：先 `UpdateMagic(nullptr)`（普通 OnUpdate），
  再清理到期冷却条目并调用 `CPlayer` 虚方法 `+152`
  （`CPlayerClient::PostCooldownDone` -> Lua `PostEndCooling`），
  最后在没有冷却且没有 Magic 时反注册 tick。
- 条件属性评估：`GetSimple32Property(type)` 取基础值后，如果玩家
  仍有效（`CPlayer` vtable+84 非空），遍历 `+180` 条件表；当某条
  `cond.targetProp == type` 且 `GetSimple32Property(cond.condProp) >=
  cond.threshold` 时，把 `cond.bonus` 加到返回值（可递归评估条件属性）。

### 3.2 `CMagicPropertyPool`（`0x33d6e8`）

初始化时把 20 个 Magic 单例注册到数组下标 1..20（下标 0 为空）：

```text
1  CMPSpeedModifyer          (GetUseType=1)
2  CMPPropertyModifyer(8)    (GetUseType=0)
3  CMPCameraAdjust           (GetUseType=0)
4  CMPPropertyModifyer(19)   (GetUseType=0)
5  CMPPropertyModifyer(20)   (GetUseType=0)
6  CMPPropertyModifyer(21)   (GetUseType=0)
7  CMPPropertyModifyer(9)    (GetUseType=0)
8  CMPPropertyModifyer(10)   (GetUseType=0)
9  CMPConcrete               (GetUseType=2)
10 CMPDeathImprisonment      (GetUseType=0)
11 CMPSummonAI               (GetUseType=2)
12 CMPHide                   (GetUseType=0)
13 CMPPropertyModifyer(11)   (GetUseType=0)
14 CMPPropertyModifyer(12)   (GetUseType=0)
15 CMPMusicID                (GetUseType=0)
16 CMPScoreCondiction(1)     (GetUseType=0)
17 CMPScoreCondiction(3)     (GetUseType=0)
18 CMPScoreCondiction(2)     (GetUseType=0)
19 CMPRebirthOnFriend        (GetUseType=0)
20 CMPPropertyModifyer(14)   (GetUseType=0)
```

`GetUseType()` 只在 `CSkillConf::OnLoadedEnd` 用来判定
`SSkillData+19`（是否有 type2 Magic）；type2 只有 9 和 11。

### 3.3 `Simple32Property`（下标 0..21）

这是角色局内数值总线；Lua 只暴露了其中一部分常量
（`eSPT32_PickUpCoin=0`、`KillCount=1`、`DeathCount=4`、
`MaxComboCount=5`、`Exp=6`、`Level=7`、`MaxAreaScore=13`、
`KillScore=16`、`ComboScore=18`）。

| 下标 | 含义 | 证据 / 使用 |
|---:|---|---|
| 0 | 拾取金币数 `PickUpCoin` | Lua 常量=0；`CPlayer::CheckItem`/UI 使用 |
| 1 | 击杀数 `KillCount` | Lua=1；`CPlayer::KilledByPlayer` 给击杀者 +1；Magic16 条件；`CanAttack` 等 |
| 2 | 团灭队伍次数 | `CFightCalculator::OnKilling` 当受害者 manor 剩余人数为 1 时 +1；Magic18 条件 |
| 3 | 当前节奏连击数 | Magic17 条件（技能 119 阈值 88）；`NotifyRhythm` 维护 |
| 4 | 死亡数 `DeathCount` | Lua=4；`CPlayer::Die` 通过 vtable+204 加 1 |
| 5 | 历史最大连击 `MaxComboCount` | Lua=5；`NotifyRhythm` 超过旧值时更新 |
| 6 | 经验值 `Exp` | Lua=6；死亡按 `RebirthRatio` 扣减；通知中反算等级 |
| 7 | 等级 `Level` | Lua=7；`GetAddSpeed` 用它查 `CPlayerLevelConfig::GetAddSpeed`；`NotifySimple32PropertyChanged` 更新 |
| 8 | **速度加成（万分比，基于 HighSpeed）** | `GetAddSpeed() = LevelAddSpeed + prop8 * HighSpeed(180) / 10000`；MoveOn 再加 HighSpeed/MoveSpeed；Magic2 / Magic10 / 条件技能 119 |
| 9 | 碰撞/碾压/防御罩半径（格） | `CPlayer::OnSetPosition` 以 `[-prop9, prop9]` 检查相邻领地线；Magic7（铜墙铁壁 1/2） |
| 10 | 拾取物品范围 | `CPlayer::CheckItem` 读取；Magic8（万磁王 16..96） |
| 11 | 未在客户端发现读取点 | 由 Magic10 动态生成的 Magic13 写入（+Param1，持续 1000ms）；推测原意是复活时间相关，见 §6.10 |
| 12 | 被击杀方额外经验宝石掉落数 | `CPlayer::KilledByPlayer` 读取**击杀者** prop12（按 u8 截断）并传给 `CGameScene` 虚方法 +236 生成掉落/经验宝石；Magic14（宝石猎人 +1..6） |
| 13 | 历史最大圈地分 `MaxAreaScore` | Lua=13；`NotifySimple32PropertyChanged` case17 只增不减 |
| 14 | 技能冷却调整（万分比） | `AddSkill` 中 `cooldown = nCD + prop14*nCD/10000`；Magic20（快枪手 +5%..30%，见 §6.20 的符号问题） |
| 15 | 未在客户端发现读取点 | Magic19 `CMPRebirthOnFriend` OnAdd/OnRemove ±1；无技能使用 |
| 16 | 击杀积分 `KillScore` | Lua=16；`CalAllScore = 16+17+18`；`NotifyPlayerDie`/`KilledByPlayer` 加 `Prize + Prize*prop19/10000` |
| 17 | 当前圈地/领地积分 | `CalAllScore`/`GetScoreInfo`；`InitSPT32Data` 设置；`NotifyNewManorScore` 等 |
| 18 | 节奏积分 `ComboScore` | Lua=18；`NotifyRhythm` 累加 `value + value*prop21/10000` |
| 19 | 击杀积分加成（万分比） | Magic4（战斗怒火 4000..24000）；`NotifyPlayerDie` 显示/加算；条件加成桶 0 |
| 20 | 圈地积分加成（万分比） | Magic5（圈地丰收 5000..30000）；`CManor::OnAddUnit`/`NotifyNewManorScore`；条件加成桶 1 |
| 21 | 节奏积分加成（万分比） | Magic6（旋律抖腿 5000..30000）；`CPlayer::NotifyRhythm` 加算 `prop21/10000`；`ShowConBeat` 显示；条件加成桶 2 |

条件技能的目标桶数组固定为：

```c
targetProps[4] = { 19, 20, 21, 8 };
// Param2: 0=击杀积分加成, 1=圈地积分加成, 2=节奏积分加成, 3=速度加成
```

## 4. 技能施放与网络流程

### 4.1 主动技能（UI 点击）

```text
CGameButton.lua:OnSkillClick()
  -> pDirector:UseSkill(skillID)          -- Lua 绑定调用 CPlayerClient::UseSkill
  -> CPlayerClient::UseSkill              -- 0x3964c4：检查 scene/IsSendMsgDisable
  -> CPlayer::UseSkill                    -- 0x3414e2
       -> CFightCalculator::AddSkill(id, level, a4=false)
            - 查 skilllevel.txt
            - 主动技能：检查/写入冷却表（base nCD + prop14 调整）
            - 非 type2：本地立即 AddMagic
            - type2（Magic9/11）：本地只记冷却，不执行 Magic
       -> 成功：CPlayer 虚 +156 OnUseSkill
            -> CPlayerClient::OnUseSkill  -- 0x394a50
                 * 非本地权威时在 RenderObject 上播放 skill.szEffect
                   （fx/cast, name=useskill）
                 * 本地玩家且 a4==0：发送 16 字节 C2S 消息（opcode 10）
                   [1B=10][2B skillID][1B level][坐标/时间等]
       -> 成功且本地玩家：CGameAppClient 虚 +216
            -> Lua CGameClient:PostStartCooling(skillID, base nCD)
                 -> GameButton 开始 500ms 轮询倒计时显示
```

冷却结束：`CFightCalculator::OnTick` 清理到期条目 -> `CPlayer` 虚 +152
`CPlayerClient::PostCooldownDone` -> `CGameAppClient` 虚 +220 ->
Lua `PostEndCooling` 解除按钮禁用。

### 4.2 服务端权威广播

- `CF2C_UseSkill`（CGameConnToField `OnMsgCommand`）：
  包体 `+1`=角色对象 ID、`+2`=level、`+3`=skillID（`CheckMsg` 要求长度>4），
  调用 `CPlayer::UseSkill(skillID, level, a4=true)`；
  - 对本地玩家：a4=true 时不再重播本地预测的特效（OnUseSkill 条件分支），
    但对非本地玩家/其他角色会播放 `szEffect`；
  - `AddSkill` 的 a4=true 分支跳过本地冷却检查/写入；
  - type2（Magic9/11）的本地玩家靠这条消息执行真正的 `AddMagic`。
- `CF2C_NotifyAddPassiveSkill`：
  `+1`=角色对象 ID、`+2` word=skillID、`+4` byte=level、`+5` byte=flag；
  `CPlayer::AddPassiveSkill` -> `CFightCalculator::AddSkill(id, level, true)`
  -> `CPlayer` 虚 +160 `OnAddPassiveSkill`。
- `CF2C_NotifyAddEquipPassiveSkill`：同上，调用
  `CPlayer::AddEquipPassiveSkill` -> 虚 +164 `OnAddEquipPassiveSkill`；
  实际是否启用还受 `equip_skill.nPassiveEnable` 控制（当前为 0）。

### 4.3 `nAIRandom` 与 AI

`CGameScene::AddRandomAI`（`0x3385f4`）在无外部 `SPlayerContext` 时：
- 随机选皮肤、`CAIConfig::GetInfo(aiID)` 取 AI 参数；
- 若场景开关 `scene+1128 != 0`，用 `GetActiveSkillRandIDAndAI` /
  `GetPassiveSkillRandIDAndAI` 随机选主动/被动技能，并把
  `nExpMatchLevel` 等填入 AI 的 SPlayerContext；
- 否则给 AI 一个默认 1 级技能（无装备被动）。
- 之后 `CPlayer::SetAI` 创建 CAIBase、`InitSPT32Data` 初始化属性。

## 5. Magic 总表（1..20）

> 通用槽布局：`MagicID`(u16)、`Time`(ms；被动 nCD=0 时强制 -1)、
> `Param1..4`(int)。对大多数属性类 Magic，只使用 Param1 和 Time。

| ID | 类 | Param 语义 | 已验证行为 | 使用技能 |
|---:|---|---|---|---|
| 1 | `CMPSpeedModifyer` | Param1：额外速度 = `HighSpeed(180)*Param1/10000`；Time：持续时间；Param2 未用 | 调用 `CPlayer::AddExtraSpeed(speed, Time)`（虚 +168）：写入单槽 `CPlayer+332/+336/+340`；`GetExtraSpeed()`（虚 +64）在持续时间内返回该值，否则 0；新施放会覆盖旧槽 | 1 冲刺、3 加速、4 圈地丰收、5 铜墙铁壁、6 战斗怒火、7 隐身、8 旋律抖腿、9 鹰眼 |
| 2 | `CMPPropertyModifyer(8)` | Param1：速度加成（万分比，乘 HighSpeed） | `OnAdd`: `AddSimple32Property(8,+Param1)`；`OnRemove`: `-Param1`；property8 在 `GetAddSpeed()` 中作为 `prop8*180/10000` 加到移动速度；也是条件加成桶 3 | 没有技能表直接配置；由 Magic10 在击杀时动态施加；Magic15/16/17/18 通过桶 3 使用 |
| 3 | `CMPCameraAdjust` | Param1：目标额外镜头 Y（视野）；Param2：淡入/淡出时长（数据均 500ms）；Param3：保持时长 | OnAdd 清临时值 0；每次 OnUpdate 计算三角包络：先 Param2 ms 从 0 升到 Param1，保持 Param3，再用 Param2 ms 降回 0；通过 `CPlayer::AddExtraCameraY(float)`（虚 +132）叠加/撤销 | 3 加速、4 圈地丰收、6 战斗怒火、8 旋律抖腿、9 鹰眼 |
| 4 | `CMPPropertyModifyer(19)` | Param1：击杀积分加成（万分比） | 修改 property19；`NotifyPlayerDie`/`KilledByPlayer` 用 `Prize + Prize*prop19/10000` | 6 战斗怒火、104 杀手狂欢、1003 杀手狂欢（绑） |
| 5 | `CMPPropertyModifyer(20)` | Param1：圈地积分加成（万分比） | 修改 property20；`CManor::OnAddUnit`/`NotifyNewManorScore` 按 `1+prop20/10000` 加成 | 4 圈地丰收 |
| 6 | `CMPPropertyModifyer(21)` | Param1：节奏积分加成（万分比） | 修改 property21；`CPlayer::NotifyRhythm` 将本次节奏分加成 `value*prop21/10000`；`ShowConBeat` 显示 | 8 旋律抖腿 |
| 7 | `CMPPropertyModifyer(9)` | Param1：碰撞/压制半径（格） | 修改 property9；`CPlayer::OnSetPosition` 以 ±prop9 扫描相邻领地线/单位，铜墙铁壁用它作为防御罩碰撞半径 | 5 铜墙铁壁（Param1=1/2） |
| 8 | `CMPPropertyModifyer(10)` | Param1：拾取范围增量 | 修改 property10；`CPlayer::CheckItem` 读取扩大拾取判定 | 101 万磁王、1001 万磁王（绑） |
| 9 | `CMPConcrete` | 无参数使用（配置 Time=1000 仅作清理） | `OnAdd` 调用 `CPlayer::ConcreteLine()`（虚 +172 -> `CManorLine::Concrete`）把当前轨迹线立刻固化为领地；GetUseType=2 -> 本地预测需服务端确认 | 2 轨迹固化 |
| 10 | `CMPDeathImprisonment` | Param1：给受害者的 property11 增量；Param2：给受害者的 property8 减益（万分比绝对值）；Param3：额外持续 ms | 击杀者持有该 Magic 时，`OnKilling` 给**受害者**的 CFightCalculator 添加：(a) Magic13 / prop11 `+Param1`，持续 1000ms；(b) Magic2 / prop8 `-Param2`，持续 `Rebirth(3000) + Param3 + Param1` ms；详见 §6.10 | 10 死亡禁锢 |
| 11 | `CMPSummonAI` | Param1：数量；Param2：AI 配置 ID（数据=24）；Param3：寿命 ms（数据=10000）；Param4 未用 | 详见 §6.11：在当前格创建 Param1 个复制施法者 SPlayerContext 的 AI 影分身，AI 配置 24（AIType=2 进攻型），寿命 10s，owner 指针禁止分身再分身；GetUseType=2 需服务端确认 | 11 影分身 |
| 12 | `CMPHide` | 无参数使用（技能 7 的 Param1=320 未读取） | `OnAdd` 调 `CPlayerClient::Hide(true)`（虚 +180），`OnRemove` 调 `Hide(false)`；维护 `CPlayerClient+774` 计数并切换角色/轨迹线隐藏；技能 7 的隐身由它标记 | 7 隐身 |
| 13 | `CMPPropertyModifyer(11)` | Param1：property11 增量 | 只由 Magic10 在击杀时动态生成（Time=1000）；客户端未发现 property11 读取点，推测为复活延时/遗留字段，见 §6.10 | 无直接配置（仅 Magic10 动态生成） |
| 14 | `CMPPropertyModifyer(12)` | Param1：额外经验宝石数 | 修改 property12；`CPlayer::KilledByPlayer` 读取击杀者的 property12（按 u8 截断）交给 `CGameScene` 虚方法 +236 生成掉落/经验宝石 | 105 宝石猎人、1002 宝石猎人（绑） |
| 15 | `CMPMusicID` | Param1：音乐 kind（1 电子/2 摇滚/3 古典）；Param2：目标桶 0..3；Param3：加成（万分比）；Param4 未用 | OnAdd 检查 `CMusicConfig::IsTheKind(当前曲目, Param1)`；为真则给 `targetProps[Param2]` 加 `+Param3`，OnRemove 减回 | 102 摇滚达人、103 古典家园、106 电音杀手、108 电音达人、111 古典达人、113 摇滚家园、115 古典杀手、118 电子家园、120 摇滚杀手、1004–1012 等绑定版 |
| 16 | `CMPScoreCondiction(1)` | 条件=property1（击杀数）；Param1：阈值；Param2：目标桶；Param3：加成 | OnAdd/OnRemove 增删 `SScoreCondiction{condProp=1, threshold=Param1, targetProp=targetProps[Param2], bonus=Param3}`；满足时 `GetSimple32Property(target)` 自动加成 | 109 狂徒家园（kill≥16→圈地）、112 狂徒节奏（→节奏）、117 狂徒杀手（→击杀） |
| 17 | `CMPScoreCondiction(3)` | 条件=property3（当前连击）；Param1：阈值；Param2：目标桶；Param3：加成 | 同上，condProp=3；当前数据只在 119 节奏快跑使用：连击≥88，目标桶 3（速度），+1000..6000（万分比） | 119 节奏快跑 |
| 18 | `CMPScoreCondiction(2)` | 条件=property2（团灭队伍次数）；Param1：阈值；Param2：目标桶；Param3：加成 | 同上，condProp=2；冷血系技能要求团灭次数≥Param1（1），分别加圈地/击杀/节奏积分 | 107 冷血家园、110 冷血杀手、116 冷血节奏 |
| 19 | `CMPRebirthOnFriend` | 无参数使用 | OnAdd：`AddSimple32Property(15,+1)`；OnRemove：`-1`；名称暗示“友方/队友复活”机制，但 1.3.3 无技能配置它，客户端也没有找到 property15 的读取点，属于未启用/未完成 Magic | 无 |
| 20 | `CMPPropertyModifyer(14)` | Param1：冷却调整（万分比） | 修改 property14；`AddSkill` 计算 `cooldown = baseCD + prop14*baseCD/10000`；注意正 Param1 实际会**延长**冷却，与 114 快枪手描述“减少冷却”相反（且技能 114 本身 `nShow=0` 未启用） | 114 快枪手 |

Magic 0：无对象，表示 Magic 槽结束，解析器遇到即 `break`。

## 6. 重点 Magic 细节

### 6.10 Magic 10 死亡禁锢

`CMPDeathImprisonment::OnKilling`（`0x33d228`）是唯一的
`OnKilling` 实现（其他 Magic 继承基类空操作/return 1）：

1. 击杀者的 CFightCalculator 在击杀时调用 `UpdateMagic(victim)`
   （`CFightCalculator::OnKilling`），遍历击杀者活跃 Magic 并调用
   `OnKilling(owner=killer, victim, ctx)`；
2. 若击杀者有 Magic10（技能 10，持续 6–8s，允许期间多次击杀触发），
   向**受害者**的 CFightCalculator 动态添加两条 Magic：
   ```text
   Magic 13 (property11 += Param1)  Time=1000ms
   Magic 2  (property8  += -Param2) Time=3000 + Param3 + Param1 ms
   ```
   （3000 来自 `CSnakeConstant+156 = Rebirth`；技能 10 各级参数：
   Param1=1000..3500、Param2=800..3100、Param3=5000..7500）
3. 第二条是明确的速度减益：property8 在 `GetAddSpeed` 中按
   `prop8 * HighSpeed / 10000` 计入移动速度，所以 Lv6 -3100 即
   复活后约 -31% 的 HighSpeed 加成，持续 14s（`3000+7500+3500`）。
   持续时间包含死亡等待 + 复活后 Param3 时长（设计意图）。
4. 第一条 property11 在客户端 1.3.3 没有找到 `GetSimple32Property(11)`
   调用点，无法确认“复活时间延长”由谁读取；可能由服务端/旧逻辑读取，
   或字段已废弃。数据上 Lv1..6 的 Param1 为 1000..3500，配合
   `Time=1000ms` 很可能是早期设计遗留（例如死亡结算瞬间读取的延迟值），
   需要结合服务端或后续验证。

技能 10 本身在 `skill.txt` 中 `nShow=0`，属于未启用主动技能。

### 6.11 Magic 11 影分身：实际效果

`CMPSummonAI::OnAdd`（`0x33d0b0`）的实际流程：

```c
// 前置条件：
// - 施法者所属 manor != 0（有领地）
// - 施法者 scene != 0
// - 施法者 CPlayer+328 == 0（自身不是别人的影分身；防套娃）
// 如果当前所在格不归属自己的 manor，先 BreakOn 当前轨迹线
count   = ctx.Param1;   // 1..6
aiID    = ctx.Param2;   // 24（ai.txt 的行 24）
life    = ctx.Param3;   // 10000 ms
for (i = 0; i < count; ++i)
    player->SummonAI(aiID, equipID, life, pos);
```

`CPlayer::SummonAI`（`0x34169b`）：

- 调 `CGameScene::AddRandomAI(scene, aiID=24, playerContext=player+72,
  pos=当前格中心, a5=1)`；
  - 传入 `SPlayerContext*` 非空 -> `AddRandomAI` **复制施法者的
    217 字节 SPlayerContext**（皮肤/装备/等级/技能等上下文），不走
    随机皮肤/随机技能；
  - 使用 `CAIConfig::GetInfo(24)`：`ai.txt` 中 ID 24 为 `AIType=2`，
    `ThinkInterval=420; ChangeDirInterval=420; EncloseDistance=80..160;
    ExpandDistance=320; AttackDistance=320; DefenceDistance=80;
    OperationDistance=80; InitWidth=80; RhythmGaussian=1..1`；
  - `a5=1` 表示这不算作普通场景 AI 数量；
- 设置 `CAIBase::SetLifeTime(clone, 10000ms)`；
- 设置 `clone+328 = 施法者`（owner/召唤者指针；因此影分身本身
  `+328 != 0`，不能再次施放 Magic11）；
- 把 clone 插入施法者 `+77` 索引的 `std::map<CPlayer*,...>` 召唤物
  列表，并在 `CPlayer::SetAI` 里启动 CAIBase；
- `AddRandomAI` 末尾调用 `CPlayer::InitSPT32Data(clone, 1)` 初始化属性，
  所以分身拥有独立 CFightCalculator 和属性（不是共享施法者属性）。

技能数据（`skilllevel.txt` 的 ID 11，全部 6 级）：
`CD=3000ms, AIRandom=0, szEffect=0`，`M11 Time=3000` 只是 Magic 节点
清理时间（OnRemove 为空，`Time` 不控制分身寿命；寿命由 Param3=10000ms
决定），Param1=1..6（等级=分身数量）、Param2=24、Param3=10000。
`Time=3000` 与 `nCD=3000` 一样使技能可连续施放，最多堆出 6 个持续
10s 的同款进攻 AI。技能 11 的 `nShow=0`，且 Magic11 GetUseType=2，
本地技能需服务端 `CF2C_UseSkill` 确认后才真正创建分身。

### 6.12 条件积分/速度 Magic（15/16/17/18）

- 共同结构：`targetProps = {19(击杀分), 20(圈地分), 21(节奏分), 8(速度)}`，
  由 `Param2` 选择。
- Magic15（音乐类型）：`Param1` 是 `music.txt` 的 `kind` 值
  （数据使用 1 电子、2 摇滚、3 古典）；`IsTheKind` 在
  `SMusicCon+136/+156` 的 kind 列表中匹配当前曲目 ID；
- Magic16/17/18：把一条 `SScoreCondiction` 压入 `+180` 向量；
  - 16 条件属性 1 = 击杀数；
  - 17 条件属性 3 = 当前连击数（技能 119 连击≥88 → 目标速度桶 3）；
  - 18 条件属性 2 = 团灭队伍次数（技能 107/110/116 团灭≥1 → 圈地/击杀/节奏）；
- 条件判定在每次 `GetSimple32Property(target)` 时动态计算，不修改
  基础属性；条件 Magic 自身按技能持续时间（主动技能）或永久（被动）存在；
- 所有加成值是万分比：例如 +50000 = +500%（技能 111 等未启用被动）。

### 6.13 其他容易误读的 Magic

- **Magic 2** 不是独立技能，1.3.3 没有直接配置 Magic2 的技能行；
  它是 property8 的通用属性修改器，被 Magic10 动态用来施加
  “复活后减速”，也可由条件技能桶 3 作为目标（技能 119 用条件触发
  速度加成）。
- **Magic 13** 同样没有直接配置，只由 Magic10 动态生成，改 property11。
- **Magic 19** 已注册但没有技能使用，只有 property15 ±1，客户端无读取点。
- **Magic 20** 的冷却公式是加法；114 快枪手描述是“减少主动技能冷却”，
  但代码 `nCD + prop14*nCD/10000` 对正 Param1 会延长冷却。该技能
  `nShow=0` 未启用，可能是未完成/写反符号的遗留；另外 UI 的
  `PostStartCooling` 传的是未调整的基础 `nCD`，即使启用也不会在按钮
  倒计时上体现 property14。
- **Magic 12** 的 320 参数、**Magic 1** 在技能 7 中的 Param2=320 都没有
  被对应实现读取，属于参数遗留。

## 7. 技能与 Magic 对应（按状态）

### 7.1 主动技能

| ID | 名称 | nShow | nCD | Magic 组合 |
|---:|---|---:|---:|---|
| 1 | 冲刺 | 1 | 10s | M1（100ms，速度 +550%..+1000% HighSpeed） |
| 2 | 轨迹固化 | 1 | 15..7s | M9（type2，需服务端确认） |
| 3 | 加速 | 1 | 14s | M1（4s，+33%..+88% HighSpeed）+ M3（视野 +100..350） |
| 4 | 圈地丰收 | 1 | 15s | M5（+50%..+300% 圈地分）+ M1 + M3（7s） |
| 5 | 铜墙铁壁 | 1 | 18..16s | M7（半径 1/2）+ M1（-45% HighSpeed） |
| 6 | 战斗怒火 | 1 | 15s | M1 + M3 + M4（+40%..+240% 击杀分，7s） |
| 7 | 隐身 | 1 | 12s | M1（-8%..-17% HighSpeed）+ M12（Hide，5..8s） |
| 8 | 旋律抖腿 | **0** | 15s | M1（+16.5%..+44% HighSpeed）+ M3（视野+100..350）+ M6（节奏分 +50%..+300%，8s） |
| 9 | 鹰眼 | **0** | 15s | M1（-40% HighSpeed）+ M3（视野 +2000，4..6.5s） |
| 10 | 死亡禁锢 | **0** | 12s | M10（6..8s 内击杀触发对受害者强化减益） |
| 11 | 影分身 | **0** | 3s | M11（1..6 个进攻 AI 分身，10s，type2） |

### 7.2 被动技能

- 已显示（`nShow=1`）：101 万磁王（M8，拾取范围 16–96）、
  102 摇滚达人（M15 摇滚→节奏分）、103 古典家园（M15 古典→圈地分）、
  104 杀手狂欢（M4，击杀分 +10%–60%）、105 宝石猎人（M14，额外宝石 1–6）、
  106 电音杀手（M15 电子→击杀分）、108 电音达人（M15 电子→节奏分）、
  109 狂徒家园（M16 击杀≥16→圈地分）。
- 隐藏（`nShow=0`）：107 冷血家园、110 冷血杀手、111 古典达人、
  112 狂徒节奏、113 摇滚家园、114 快枪手、115 古典杀手、116 冷血节奏、
  117 狂徒杀手、118 电子家园、119 节奏快跑、120 摇滚杀手。
- 绑定被动（`nSkillType=4`，`nShow=1`，但 `equip_skill.nPassiveEnable=0`
  使其实际不生效）：1001–1012；每个绑定技能对应同类普通被动的
  **Lv4 数值**（例如 1001 万磁王绑=64，与 101 Lv4=64 相同；
  1002=4 与 105 Lv4=4；1003=4000 与 104 Lv4=4000；
  1005/1008/1011 的 80000 对应 111/112 等的 Lv4 80000）。

## 8. 未启用技能与“旋律抖腿”

`skill.txt` 中 `nShow=0` 共 18 个技能：主动 8/9/10/11，被动
107/110–120。技能养成界面 `CSkillDevelopWnd.lua` 只把
`nShow==1` 且 `nSkillType` 为 1/2 的条目放进列表；服务端数据
`m_DBSkillData` 也按此过滤，所以这些技能不会出现在界面上（即使
`skilllevel.txt` 与 Magic 全部完整）。

技能 8 **旋律抖腿** 数据（6 级）：

| 等级 | M1 速度（HighSpeed*Param1/10000，8s） | M3 视野（Param1，保持 7000ms，淡入淡出 500ms） | M6 节奏积分加成（8s） |
|---:|---:|---:|---:|
| 1 | 1650 → +16.5%（+29.7） | +100，总时长 8000ms | +5000（+50%） |
| 2 | 2200 → +22%（+39.6） | +180 | +10000（+100%） |
| 3 | 2750 → +27.5%（+49.5） | +240 | +15000（+150%） |
| 4 | 3300 → +33%（+59.4） | +280 | +20000（+200%） |
| 5 | 3850 → +38.5%（+69.3） | +320 | +25000（+250%） |
| 6 | 4400 → +44%（+79.2） | +350 | +30000（+300%） |

- `CD=15000ms`、`AIRandom=0`、`fx/feng...` 实为
  `fx/cfg/jineng_doutui.eft`；
- 解锁条件 `nDelockType1=1/Value1=300`（音符 300）、
  `nDelockType2=2/Value2=7`（前置技能 7 隐身）；
- 未启用原因没有代码注释；但从效果看它正好组合了速度（M1）、
  视野（M3）、节奏积分（M6），与 `constant.txt` 里遗留的
  SpeedUpDeplete / RhythmDeplete / RhythmRecover 能量条概念很契合，
  可以作为“Fever/能量条”玩法的参考设计；不过 1.3.3 中需要先把
  `nShow` 改回 1 并确保服务端允许，且它只是直接给属性，不会自动
  消耗能量。

## 9. 与博客文章的核对结论

- 博客“主动/被动本质一样只是是否随时开启”：**基本正确但需补充**：
  实际按 `nCD==0/!=0` 分两条路径；被动使用 `map<skillID,level>`
  并会在重加时先 `OnRemove` 旧等级，Magic `Time` 被强制为 -1；
  主动使用冷却表，且 `GetUseType()==2`（Magic9/11）本地需服务端确认。
- 博客 Magic 只列到 20，遗漏 2/13/19：已确认 **20 个 Magic 全部注册**；
  2=property8 速度、13=property11、19=CMPRebirthOnFriend/property15。
- Magic 7 “范围击杀（铁头）”：实现是 property9，被
  `CPlayer::OnSetPosition` 作为碰撞扫描半径；与描述一致。
- Magic 12 “透明度（？）”：实际是 `CPlayerClient::Hide(bool)` 开关，
  320 参数未被读取；是否透明由渲染/特效侧完成。
- Magic 15 的“速度（？）”：确认目标桶 3 = property8 速度（万分比）。
- Magic 18 “是否团灭出局一队伍”：确认条件属性 2（团灭次数），
  不是布尔值而是计数（阈值 Param1=1）。
- 博客“绑定被动效果对应 4 级普通被动”：**确认**（12 个绑定版全部是
  对应普通被动 Lv4 的数值）；“参数均为 80000”不准确，只有节奏积分类
  绑定版是 80000；此外 `equip_skill.nPassiveEnable=0` 使当前版本未启用。
- 博客“死亡禁锢、影分身位于隐身之前”：技能 ID 8–11 均隐藏；
  Magic ID 与其不是顺序对应（8 用 M1/M3/M6，11 用 M11）。
- 博客“技能理论最高 10 级”：`skill.txt` 有 `nCurLV1..10`/`nExpMatchLevel1..10`
  共 10 档，`(nID,nLevel)` 键的 level 是 u8；当前 `skilllevel.txt`
  实际只配置了 1 或 6 级。
