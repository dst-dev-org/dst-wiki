---
title: "圣殿路标（vault_teleporter）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "圣殿（Vault）虚室的传送设施：房间间路标按票数门槛切换房间（投票数≥房内登记玩家且所有已登记票同一路标），出入口路标单人蓄力即可进出圣殿，两条路径共用玩家身上的 vault_teleport 事件但载荷与分工不同；断链路标收未精炼传送宝珠修复，断链处掉落宝珠；供电分档案馆电源、断链状态与房间序号三档门禁，幽灵可作祟代为蓄力/投票。"
aliases: ["vault_teleporter", "圣殿路标", "Sanctum Waymark", "宝库传送门", "宝库路标"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/vault_teleporter.lua", "components/virtualroomteleporter.lua", "components/virtualroomset.lua", "components/virtualroommanager.lua", "components/channelable.lua", "components/archivemanager.lua", "prefabs/vaultroom_defs.lua", "prefabs/vault_markers.lua", "prefabs/vault_compass.lua", "prefabs/vault_orb_refined.lua", "prefabs/atrium_markers.lua", "stategraphs/SGwilson.lua", "actions.lua", "entityscript.lua", "simutil.lua", "componentutil.lua", "savefileupgrades.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 圣殿路标（vault_teleporter）

## 快速判断

- 职责与适用：`prefabs/vault_teleporter.lua` 注册 `vault_teleporter`（路标本体，本页主注册）与 `vault_orb`（未精炼传送宝珠，另有专页 [[reference/prefabs/vault-orb]]）。`vault_teleporter` 是圣殿虚室的世界设施（障碍物理＋小地图图标），负责三类事：房间间换房（票数门槛＋同票，见[蓄力与投票](#蓄力与投票)）、进出圣殿（单人蓄力）、断链修复（收宝珠）。[注册](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L649-L650)
- 优先使用：查"怎么换房间/为什么点了没反应"→[蓄力与投票](#蓄力与投票)；查"路标为什么是灰的"→[供电门禁](#供电门禁)；查"断链路标怎么修、宝珠掉哪"→[断链与修复](#断链与修复)；查"幽灵站在路标旁在干嘛"→[幽灵两档](#幽灵作祟两档)。
- 重要副作用：IN/OUT 蓄力成功取到目的地即对 doer 推 `vault_teleport`（载荷只有 `onplayerready`），ready 回调把该 doer 与其随从（含背包内物品的随从，排除 `noleashing`/被持有者）整体搬进目标房；事件推完即 `OnDepart` 播传送音效，不等搬运完成；换房序列也向房内每个登记玩家推同一事件，载荷换为 pending/ready 注销对，全部注销后才真正换房（[事件双路径](#蓄力与投票)）。传送音效挂本体而非特效。[搬运集合](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L143-L170)、[事件与 OnDepart](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L182-L207)
- 修改边界：虚室房间装配、房间轮转与链接数据归 vaultroom_defs／virtualroomset 的机制域，本页只记路标侧接线；`vault_orb` 的使用链归 vault-orb 页；试炼房、守卫不在本页。客户端监听 dircode 重建地纹代码，其余玩法组件只在主模拟（[端分界](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L558-L564)）。
- 名称：简中 `STRINGS.NAMES.VAULT_TELEPORTER`＝"Sanctum Waymark"／"圣殿路标"（[po](../../../raw/current/scripts/languages/chinese_s.po#L354115-L354117)），破损态显示 `VAULT_TELEPORTER_BROKEN`＝"破损圣殿路标"（[po](../../../raw/current/scripts/languages/chinese_s.po#L354120-L354122)）。工作名"宝库传送门"不是显示名，进 aliases 作检索。

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `vault_teleporter` | `fn`：Transform/AnimState/SoundEmitter/MiniMapEntity/Light/Network → 图标 `vault_teleporter.png` → `MakeObstaclePhysics(0.1)`＋对巨兽免碰撞 → bank/build `vault_portal` 播 `idle_off` → 标签 `virtualroomteleporter` → `dircode` net_tinybyte（dirty 事件 `dircodedirty`）→ `displaynamefn`（带 `trader` 标签即显示破损名）→ 非专服生成非联网地纹基座（`vault_portal_ground`，`persists=false`，随本体）→ `SetPristine` → 客户端监听 `dircodedirty` 早退 → 主模拟：`powered=true` 起始、`virtualroomteleporter` 组件（roomset VAULT＋四个回调）、`channelable`（多通道者）、`inspectable`（getstatus）、hauntable 三方法、断/修/建设/掉珠等 API、三个世界事件监听、`inittask` 延迟登记 | Light 实体已挂但全文件无参数配置与启用调用，表现本页不展开；地纹基座按朝向显示 M/L/R 三组箭头代码（[ConfigureBaseCode](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L38-L60)、[基座工厂](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L62-L85)） |

同文件第二注册 `vault_orb`（[orbfn](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L615-L647)）：未精炼传送宝珠，物品形态（`irreplaceable`/`forcedtosavethroughvirtualrooms`/`donotautopick`，无 `stackable`）；其使用链、精炼与地图目的地见 [[reference/prefabs/vault-orb|未精炼传送宝珠]]，本页只在断链修复里消费它。

## 生成与登记

| 环节 | 机制 | 证据 |
|---|---|---|
| 布置 | `CreateTeleporter` 在房间链接方向外沿生成路标，设 `SetDirection`／`SetShuffledDirection` 后 `OnForceRegisterEntity`＋`OnPlaced`＋`UpdateTeleporterPoweredState`；紧邻 impassable 地块时内移 0.4 防嵌墙 | [CreateTeleporter](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L140-L162) |
| 每房一套 | `CreateTeleportersForRoomSet` 按当前房间全部链接方向各放一个；**断链方向的路标当场 `MakeBroken` 并 `SpawnOrb` 掉宝珠** | [ForRoomSet](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L164-L184) |
| 虚室登记 | 实体创建后 1 tick `OnAdd`：`ms_register_virtualroom_entity`（roomset `VIRTUALROOMSETS.VAULT`、context `TELEPORTER`）；移除时反登记 | [OnAdd](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L500-L504)、[OnRemove](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L524-L526) |
| 存读 | `OnSave` 只记 `broken`；`OnLoad` 依断链标记 `MakeBroken` 并强制重登记；朝向/洗牌方向由组件自己的 OnSave/OnLoad 恢复 | [实体存读](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L513-L522)、[组件存读](../../../raw/current/scripts/components/virtualroomteleporter.lua#L155-L176) |

## 供电门禁

`UpdateTeleporterPoweredState`（[L428-L447](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L428-L447)）按方向分档：

| 方向 | 供电条件 | 证据 |
|---|---|---|
| IN（进圣殿） | 房间序号 ≠1 时强制断电；序号 1 时随 `archivemanager:GetPowerSetting()`（档案馆通电） | [组件取值](../../../raw/current/scripts/components/archivemanager.lua#L46-L48)、[事件源](../../../raw/current/scripts/components/archivemanager.lua#L34-L44) |
| OUT／N/E/S/W（换房） | 本方向链接未断即供电（`IsOtherRoomLinkBroken` 取反） | [L444-L446](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L444-L446) |

`SetPowered`（[L459-L489](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L459-L489)）切换动画（`unpowered`↔`idle_off`，经 `*_pre` 过渡）、启停 `channelable`、增删 hauntable。监听 `arhivepoweron`／`arhivepoweroff`（**源码原样拼写 "arhive"，archivemanager 推送同名事件**）与 `ms_virtualroomset_originset` 后重算（[L599-L605](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L599-L605)）。朝向旋转与 dircode 在 `OnPlaced` 刷新（[L409-L426](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L409-L426)）。

## 蓄力与投票

交互是 `channelable` 蓄力：`STARTCHANNELING` 动作（[priority 2、距离 2.1](../../../raw/current/scripts/actions.lua#L485)）进 `prechanneling` 状态后 `StartChanneling`（[组件](../../../raw/current/scripts/components/channelable.lua#L119-L147)）；路标允许**多通道者**（[SetMultipleChannelersAllowed](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L575-L577)）。`OnStartChanneling`（[L172-L208](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L172-L208)）分两路：

- **IN/OUT（进出圣殿）**：取传送目的地（`TeleportDestinationPositionOverride` 按 marker 映射，[L89-L130](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L89-L130)、[映射表](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L60-L67)）；取不到则对玩家推 `vault_teleporter_does_nothing`（吐槽事件）并中止；取得到则对 doer `PushEventImmediate("vault_teleport", { onplayerready = ... })`，推完随即 `OnDepart` 播传送音效（[L182-L207](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L182-L207)、[OnDepart 只播音](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L492-L494)）；`onplayerready` 由玩家 SG 在 `vault_teleport` 状态的 1.3 秒节点调用，该状态提前退出（`channeling` 状态标签仍在）时由这个状态自己的 `onexit` 补调（[timeline](../../../raw/current/scripts/stategraphs/SGwilson.lua#L20305-L20323)、[onexit](../../../raw/current/scripts/stategraphs/SGwilson.lua#L20341-L20365)），执行时才收集该 doer 的搬运集合（本体＋随从，[L143-L170](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L143-L170)）、非玩家实体落点放 `vault_portal_fx`，交 `virtualroomset:TeleportEntities` 整体搬运并触发对侧路标的到达逻辑。**单人即可完成，不走投票。**
- **N/E/S/W（房间间换房）**：`StartRoomVote(doer)`（[组件 L145-L153](../../../raw/current/scripts/components/virtualroomteleporter.lua#L145-L153)）→ `virtualroomset:StartRoomVoteBy`（[L348-L356](../../../raw/current/scripts/components/virtualroomset.lua#L348-L356)）→ `CheckRoomVotes` 的门槛是**投票计数 ≥ 房内登记玩家数**（`numbervoters >= numberplayers`；登记按位置轮询、不滤生死，[CheckForPlayers](../../../raw/current/scripts/components/virtualroomset.lua#L855-L884)、[位置喂入](../../../raw/current/scripts/components/virtualroommanager.lua#L271-L284)）**且所有已登记票同一路标**并确认方向、落点有效——代码不做投票者与房间成员的逐人对号，过了门槛才 `TryStartTeleportSequence`（[CheckRoomVotes](../../../raw/current/scripts/components/virtualroomset.lua#L218-L253)）；中断蓄力 `StopRoomVote` 撤票（[L210-L226](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L210-L226)）。目标房间由路标方向的链接决定（[GetTargetRoomName](../../../raw/current/scripts/components/virtualroomteleporter.lua#L101-L123)）。

两条路径共用玩家身上的 `vault_teleport` 事件，但发出方、时机与载荷分工不同（监听器都在 SG 消费事件之前被调，[PushEvent_Internal](../../../raw/current/scripts/entityscript.lua#L1312-L1336)）：

| 路径 | 事件发出方与时机 | 载荷 | ready 的分工 |
|---|---|---|---|
| IN/OUT | 路标本体蓄力成功取到目的地时，对 doer 单发 `PushEventImmediate`（[L191-L203](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L191-L203)） | 只有 `onplayerready`＝该玩家的搬运回调 | 单人搬运：收随从集合、放特效、`TeleportEntities`、触发对侧到达 |
| 换房 | roomset 序列对**房内每个登记玩家**各推一次（[TryStartTeleportSequence](../../../raw/current/scripts/components/virtualroomset.lua#L277-L334)） | `onplayerpending`＋`onplayerready`（＝注销自己的待处置项）＋可选 `state`/`fxprefab` | pending 在 SG 进 `vault_teleport` 状态时登记，ready 只注销该玩家；待处置项全部清空才 `SetRoom` 换房（[checkpending](../../../raw/current/scripts/components/virtualroomset.lua#L290-L302)） |

没进对应 SG 状态的玩家不会执行 pending/ready 回调，也不登记待处置项——没人登记时序列在收尾检查里直接换房（[TryStartTeleportSequence 尾部](../../../raw/current/scripts/components/virtualroomset.lua#L332-L333)）。

`vault_teleport` 还有本页两条路径之外的发出方：精炼传送宝珠激活对使用者推"只有 `onplayerready`"的同形载荷（[OnActivate](../../../raw/current/scripts/prefabs/vault_orb_refined.lua#L40-L46)），查理竞技场的搬运推 `state`＝`charliearena_teleport`＋可选 `fastforward`（[triage 传送](../../../raw/current/scripts/prefabs/atrium_markers.lua#L92-L98)、[越界搬运](../../../raw/current/scripts/prefabs/atrium_markers.lua#L115-L123)）——玩家侧拿到 ready-only 载荷时分不出是路标蓄力还是宝珠激活。

路标导航仪（vault_compass）在圣殿内按"通向钥石房的方向"选中对应路标并指向它（[vault_compass.lua](../../../raw/current/scripts/prefabs/vault_compass.lua#L33-L44)）——指针行为归 [[reference/prefabs/vault_compass_visual]]。

## 幽灵作祟两档

`UpdateHauntable`（[L281-L296](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L281-L296)）按方向换策略：IN/OUT 路标冷却 0.01、作祟即由幽灵代为 `OnStartChanneling`（[OnHaunt_ToOrFromVault](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L268-L279)）；换房路标冷却超大（`HAUNT_COOLDOWN_HUGE`）、作祟起 0.25 秒周期任务：取 12 单位内**可见的死亡或幽灵玩家**（`FindPlayersInRange(x, y, z, 12, false)` 的 isalive=false 过滤＋`entity:IsVisible()`，[FindPlayersInRange](../../../raw/current/scripts/simutil.lua#L143-L157)、[死亡/幽灵判定](../../../raw/current/scripts/componentutil.lua#L15-L20)）逐个登记与撤销，对每个进入/离开者代为调 `OnStartChanneling`/`OnStopChanneling` 参与投票计数（[OnHaunt](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L228-L252)）——被"代言"的是范围内全部这类玩家，与实际作祟触发者不是同一集合（触发者只是启动周期任务的那位）。只在供电（hauntable 已加）时可用。

## 断链与修复

| 环节 | 机制 | 证据 |
|---|---|---|
| 断链态 | `MakeBroken`：播 `idle_broken`、停 channelable、移除 hauntable、加 `trader`（只收 `vault_orb`，[ItemTradeTest](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L318-L320)）与 `trader_repair` 标签；显示名切"破损圣殿路标" | [MakeBroken](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L364-L380) |
| 修复 | `OnRepair`：撤 trader、清断链标记，把 `repairedlinks[当前房][方向] = true` 记进 roomset 的 `customdata`。`OnSave` 保存该表，`OnLoad` 在 `DoInit()` 前恢复存档中已有的表。`InitializeLayout`／`DeleteLayout` 仍会清空修复记录 | [OnRepair](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L329-L355)、[清空点](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1232-L1235)、[InitializeLayout 调用](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1238-L1241)、[删除布局](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1366-L1368)、[存读档](../../../raw/current/scripts/components/virtualroomset.lua#L1209-L1250) |
| 宝珠来源 | 房间装配时对断链方向 `SpawnOrb`：极坐标半径 1–1.5 随机落点掉未精炼宝珠；宝珠的另一条去路（1 换 3 精炼）见 vault-orb 页 | [SpawnOrb](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L396-L403)、[装配触发](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L181-L184) |
| 建设态 | `MakeUnderConstruction`：播 `unpowered_construction`、清 trader、停蓄力、检视名覆写 `vault_teleporter_underconstruction`（无 NAMES 键，检视文本"此路标是未来更新的内容，目前正在开发中。"）——是占位内容，非玩家可建造物 | [MakeUnderConstruction](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L382-L394)、[检视文本](../../../raw/current/scripts/languages/chinese_s.po#L21904-L21907) |

## 典型接入

### 统计/响应玩家圣殿传送

- 前提与选择：`vault_teleport` 事件推在**玩家**身上，服务端 `AddPlayerPostInit` 监听即可，不必改路标工厂。本页两条路径都推这个事件，但玩家侧还有别的发出方：换房序列带 `onplayerpending`、查理竞技场带 `state`，而路标 IN/OUT 与精炼宝珠激活都是"只有 `onplayerready`"的同形载荷——ready-only 分不出这两者，示例只按可辨认的载荷形状归类，不归因到具体入口（[事件双路径](#蓄力与投票)）。
- 生效与撤销：IN/OUT 每次蓄力成功取到目的地即对 doer 推一次；换房在过投票门槛后对房内每个登记玩家各推一次。监听器先于 SG 消费事件被调（[PushEvent_Internal](../../../raw/current/scripts/entityscript.lua#L1312-L1336)）。

```lua
-- modmain.lua（服务端）
AddPlayerPostInit(function(inst)
    inst:ListenForEvent("vault_teleport", function(doer, data)
        if data == nil then
            return
        end
        if data.onplayerpending ~= nil then
            print(("[vault-teleporter] %s 收到换房序列形状（含 onplayerpending）"):format(doer.name))
        elseif data.state ~= nil then
            print(("[vault-teleporter] %s 收到带 state 的传送（%s）"):format(doer.name, tostring(data.state)))
        else
            print(("[vault-teleporter] %s 收到 ready 型传送（IN/OUT 或精炼宝珠）"):format(doer.name))
        end
    end)
end)
```

- 调整与验证：IN/OUT 的事件参数只有 `onplayerready`（目的地坐标不外带），玩家 SG 在 `vault_teleport` 状态的 1.3 秒节点调用它执行搬运，该状态提前退出时由其 `onexit` 补调（[timeline](../../../raw/current/scripts/stategraphs/SGwilson.lua#L20305-L20323)、[onexit](../../../raw/current/scripts/stategraphs/SGwilson.lua#L20341-L20365)）；换房序列的 `onplayerready` 只是注销该玩家的待处置项，包装它**不**等于全房换房完成——真正换房在待处置项全部清空后的 `SetRoom`（[TryStartTeleportSequence](../../../raw/current/scripts/components/virtualroomset.lua#L277-L334)）。ready 型日志不区分路标 IN/OUT 与精炼宝珠激活（两者同形，[OnActivate](../../../raw/current/scripts/prefabs/vault_orb_refined.lua#L40-L46)），要精确归因需在路标侧另设入口。示例只做语法检查，未在游戏内运行。

## 常见陷阱与限制

- **误区：路标叫"宝库传送门"。** 官方简中"圣殿路标"；`vault_portal_fx` 是传送特效（vault-orb 页记载），路标本体的动画资产是 `vault_portal`/`vault_portal_ground` 两个包。
- **边界：换房不是单人交互。** N/E/S/W 路标的门槛是**登记票数** ≥ 房内登记玩家数且所有已登记票同一路标（不做投票者与成员的逐人对号，房内登记不滤生死）；票在**开始蓄力**时登记（`StartChanneling` 即调 `onchannelingfn`，[channelable](../../../raw/current/scripts/components/channelable.lua#L119-L147)、[转投票](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L206)），停止/中断蓄力即撤（[OnStopChanneling](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L210-L226)），作祟的幽灵也能代登记（[OnHaunt](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L228-L252)）——单人也要先把自己那一票登记上，其他票没来就换不了房。IN/OUT 无此约束。
- **边界：修路标只认未精炼宝珠。** `ItemTradeTest` 是精确 `prefab == "vault_orb"`；精炼碎片 `vault_orb_refined` 修不了，也别指望对断链路标用图钉地图动作（那是宝珠自身的用法）。
- **边界：IN 路标的断电有两层。** 房间序号 ≠1 直接强制断电（房间轮转换房后入口路标失能），序号 1 时还要求档案馆供电（洞穴 `archivemanager`）；`ARCHIVES_ENERGIZED` 是同源世界状态标签（[L36/L41](../../../raw/current/scripts/components/archivemanager.lua#L34-L44)）。
- **边界：幽灵能替你蓄力/投票，但只限"可见的死亡或幽灵玩家"。** `CheckForNearbyGhosts` 用 `FindPlayersInRange(x, y, z, 12, false)`：isalive=false 取死亡或幽灵玩家（`playerghost` 标签或已死亡，[IsEntityDeadOrGhost](../../../raw/current/scripts/componentutil.lua#L15-L20)），还要求 `entity:IsVisible()`；活人不会因站得近被计入。被逐个"代言"的是 12 内全部这类玩家，与实际作祟触发者不是同一集合。
- **边界：`arhivepoweron` 不是拼写错误可改。** 事件名全库一致（archivemanager 推送、多设施监听），hook 时必须用原字符串。
- **边界：读档与布局重置分开。** 正常存读可保留 `customdata.repairedlinks`，供[断链判定](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L84-L90)查询。旧档缺少 `customdata` 时，`OnLoad` 不会自动补回历史修复记录。另有[旧档迁移](../../../raw/current/scripts/savefileupgrades.lua#L1527-L1535)会复制修复表并置 `resetting`，[重置回调](../../../raw/current/scripts/prefabs/vault_markers.lua#L144-L148)仍会清空记录。路标本体另存[自身的 broken 标记](../../../raw/current/scripts/prefabs/vault_teleporter.lua#L513-L522)，与房间修复表分开读取。
- **未核验**：`TryStartTeleportSequence` 的落点结算细节与房间轮转规则（roomset 机制域）、`vault_portal_fx` 内部、游戏运行。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。圣殿路标修复记录随 customdata 存读，重置布局仍会清空，缺字段旧档不自动补回。仅静态核对，未实机测试。
- 源码审阅：2026-11-17，Steam buildid 26474873；2026-11-19 复检补验事件双路径（`vault_teleporter.lua` OnStartChanneling 的 IN/OUT 分支与 OnDepart 时序、`virtualroomset.lua` TryStartTeleportSequence 的载荷与 SetRoom 时机、`entityscript.lua` 监听先于 SG 消费、`SGwilson.lua` vault_teleport 状态的 ready 节点与 onexit 分支）、投票计数门槛（`virtualroomset.lua` CheckRoomVotes／CheckForPlayers、`virtualroommanager.lua` 位置喂入）与作祟代理集合（`simutil.lua` FindPlayersInRange、`componentutil.lua` IsEntityDeadOrGhost）；二轮复检补验同事件其他发出方（`vault_orb_refined.lua` 激活只带 onplayerready、`atrium_markers.lua` 带 state／可选 fastforward）与投票登记时点（`channelable.lua` StartChanneling 即调 onchannelingfn、`virtualroomteleporter.lua` StartRoomVote/StopRoomVote）。`vault_teleporter.lua` 651 行全文（两注册、供电/蓄力/投票/作祟/断修/存读全链）；`virtualroomteleporter.lua` 183 行全文；`virtualroomset.lua`（投票判定、投票登记、GetPlayersInfo、customdata 存读）、`channelable.lua`（StartChanneling 与多通道者）、`archivemanager.lua`（电源事件与取值）、`vaultroom_defs.lua`（布置/断链触发/marker 映射/repairedlinks 清空）、`vault_markers.lua`（resetvault 路径）、`savefileupgrades.lua`（旧档 customdata 回填）、`vault_compass.lua`（导航选中段）、`actions.lua`（动作定义）、简中译名精确检索已核验；`SpawnPrefab("vault_teleporter")` 全域反查仅 vaultroom_defs 装配一处。
- 游戏运行：未运行。

## 相关链接

- 未精炼宝珠：[[reference/prefabs/vault-orb]]（修复材料与精炼链，同文件第二注册）
- 圣殿任务物：[[reference/prefabs/vault-key]]（钥石——换房投票的最终方向）、[[reference/prefabs/vault-relics]]（圣殿遗物与戍卫塔零件）
- 导航表现：[[reference/prefabs/vault_compass_visual]]（路标导航仪指针按本页路标定向）

返回 [[index/reference/prefabs/vault-celestial-hermit-index|宝库、天体、隐士与解锁道具（暂行索引）]]。
