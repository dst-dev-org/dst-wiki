---
title: "猴咒令牌与薇诺娜全息件（cursed_monkey_token / winona_holoitems）"
created: "2026-11-14"
updated: "2026-12-20"
type: prefab
summary: "两个角色向注册文件合页：猴咒令牌落地后主动扑向最近玩家强制入包并叠加猴子诅咒（随身 10 枚尝试变身芜猴 Wonkey），由猴子海盗掉落、巨石枝藤蔓与玩家死亡归还生成，月亮码头女王收贡解咒；薇诺娜五个全息蓝图件经配线箱获得，只对绑定玩家可见、落地 10 秒消散，作配方材料或被扫描学习配方。"
aliases: ["cursed_monkey_token", "cursed_monkey_token_prop", "winona_machineparts_1", "winona_machineparts_2", "winona_holotelepad", "winona_holotelebrella", "winona_recipescanner", "诅咒饰品", "猴咒令牌", "全息机械零件", "全息远程传送台蓝图", "全息伞蓝图", "校准观察机", "Accursed Trinket", "Doohickey", "Gizmo", "Unstable Transmission", "Calibrated Perceiver"]
tags: [prefab, item, network-sync]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/cursed_monkey_token.lua", "prefabs/winona_holoitems.lua", "components/curseditem.lua", "components/cursable.lua", "curse_monkey_util.lua", "components/recipescanner.lua", "components/inspectaclesparticipant.lua", "components/builder.lua", "components/piratespawner.lua", "prefabs/inspectaclesbox.lua", "prefabs/powdermonkey.lua", "prefabs/primemate.lua", "prefabs/tree_rock_data.lua", "prefabs/tree_rocks.lua", "prefabs/monkeyqueen.lua", "stategraphs/SGmonkeyqueen.lua", "prefabs/skilltree_winona.lua", "recipes.lua", "componentactions.lua", "actions.lua", "entityreplica.lua", "simutil.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 猴咒令牌与薇诺娜全息件（cursed_monkey_token / winona_holoitems）

## 快速判断

- 职责与适用：两个互相独立的注册文件合为一页。`cursed_monkey_token` 是可堆叠诅咒饰品，躺在地上会自己飞向玩家、强行塞进背包并按携带数叠加"猴子诅咒"；`cursed_monkey_token_prop` 是月亮码头女王收贡解咒时飞回女王的非持久飞行动画实体。`winona_holoitems.lua` 循环注册五个全息件——两枚全息机械零件、全息传送台蓝图、全息伞蓝图与校准观察机——它们只对绑定的那名玩家可见，落地限时消散，用途是当配方材料或被扫描学配方。[注册](../../../raw/current/scripts/prefabs/cursed_monkey_token.lua#L194-L195)、[注册](../../../raw/current/scripts/prefabs/winona_holoitems.lua#L259-L263)
- 优先使用：要"物品主动寻找持有者/诅咒玩家"选 `curseditem` 组件 + 令牌构造（本页"诅咒链"）；要"仅单人可见的临时物品/全息展示"选 `CLASSIFIED` 标签 + `Network:SetClassifiedTarget` + 客户端本地子实体（本页"全息件"）。
- 重要副作用：令牌堆叠按整叠数计诅咒，随身 ≥10 枚（`LEVEL_4`）会尝试把玩家变身芜猴（Wonkey）；女王解咒按礼物逐枚扣除包中 `monkey_token`，三种指定料理至多 10 枚，其余至多 4 枚，库存为零仍减诅咒计数；全息件被扫描成功后立即消耗。
- 修改边界：猴子海盗本体（powder_monkey／prime_mate）、月亮码头女王（monkeyqueen）与海盗掠夺链归后续批次，本页只写掉落与收贡的接线点；薇诺娜技能树、inspectacles 帽子与配线小游戏本体归角色页后续批次，本页只写到"配线箱掉落"为止。全息件的客户端投影细节只写本页接线，通用 FX 工厂见 [[reference/mechanisms/generic-fx-factory]]。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `cursed_monkey_token` | `fn` 单工厂：网络段（Transform／AnimState／Network；bank `cursedbeads`、build `cursed_beads`；标签 `cattoy`、`monkey_token`、`nosteal`、`cursed`；`MakeInventoryFloatable`）→ `SetPristine` → master 段（`inventoryitem` 并 `canonlygoinpocket`＋`keepondrown`、`stackable` 上限 `STACK_SIZE_LARGEITEM`＝10、`inspectable`、`curseditem` 且 `curse = "MONKEY"`、`timer` 计时 `errode`＝`CURSED_TRINKET_LIFETIME`、拾起时停表；堆叠数变化切换图标 `cursed_beads1..4` 并随 `OnSave`／`OnLoad` 持久化；`MakeHauntableLaunchAndIgnite`） | 物品。堆叠 >1 时固定显示第 4 种图标，单枚随机 1–3。[令牌](../../../raw/current/scripts/prefabs/cursed_monkey_token.lua#L55-L123)、[计时](../../../raw/current/scripts/prefabs/cursed_monkey_token.lua#L103-L109)、[图标](../../../raw/current/scripts/prefabs/cursed_monkey_token.lua#L19-L35) |
| `cursed_monkey_token_prop` | `propfn` 单工厂：网络段（bank／build 同令牌、标签 `fx`、`MakeTinyFlyingCharacterPhysics`、`MakeInventoryFloatable`）→ `SetPristine` → master 段（`persists = false` 不入存档；`updatelooper` 驱动 `OnUpdateProp` 朝 `inst.target` 飞，距离 <2 时向 target 推 `stopcursechanneling` 成功事件并自毁；`onremove` 推失败事件；`OnEntitySleep = inst.Remove`） | 表现实体（标签 `fx`），非物品、不持久。工厂本身不挂 `inventoryitem`／`curseditem`；女王 SG 生成后再 `RemoveComponent` 这两者属防御性空操作。[prop](../../../raw/current/scripts/prefabs/cursed_monkey_token.lua#L151-L192)、[女王生成](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L254-L282) |
| `winona_machineparts_1` | `MakeHoloItem` 循环工厂（见下）＋ `parts_master_postinit`：仅补 `stackable` 上限 `STACK_SIZE_LARGEITEM` | 全息机械零件，anim `idle1`／`idle2`。[工厂](../../../raw/current/scripts/prefabs/winona_holoitems.lua#L139-L206)、[零件](../../../raw/current/scripts/prefabs/winona_holoitems.lua#L210-L213) |
| `winona_machineparts_2` | 同上 | 同上 |
| `winona_holotelepad` | 同工厂，`erodeparam = -0.25`；common 段设 `SCANNABLE_RECIPENAME = "winona_teleport_pad_item"`；master 段监听 `onrecipescanned` → 持有时直接 `Remove`、落地时走 `KillItem` 消散 | 全息传送台蓝图，anim `wag_pad`。[接线](../../../raw/current/scripts/prefabs/winona_holoitems.lua#L217-L238) |
| `winona_holotelebrella` | 同上，`SCANNABLE_RECIPENAME = "winona_telebrella"` | 全息伞蓝图，anim `wag_brella` |
| `winona_recipescanner` | 同工厂但自带 bank `wagstaff_tools_all`／build `wagstaff_tools` 与背包图标 `wagstaff_tool_5`；common 段加 `recipescanner` 标签；master 段挂 `recipescanner` 组件，`SetOnScannedFn` → 推 `learnrecipe` 事件并自移除 | 校准观察机（扫描器本体），anim `radio`。[扫描](../../../raw/current/scripts/prefabs/winona_holoitems.lua#L242-L255) |

`MakeHoloItem` 主体：网络段（Transform／Network，标签 `CLASSIFIED`，`_animstate = net_tinybyte`，无 AnimState 组件）→ `SetPristine` → 客户端监听 `animstatedirty` 驱动本地投影 → master 段（`inspectable`／`inventoryitem`（`canonlygoinpocket`）、`Network:SetClassifiedTarget(inst)`、`_inittask` 一帧后自毁、调 `OnDropped` 起 10 秒消散任务）。[工厂](../../../raw/current/scripts/prefabs/winona_holoitems.lua#L139-L206)

- 文件名≠注册名：`winona_holoitems.lua` 没有同名注册，五个注册名全部来自文件末尾的 `MakeHoloItem("名",…)` 逐名循环，以 `Prefab()` 调用为准。自动生成的 `prefablist.lua` 未收录这五个名字，也不含 `cursed_monkey_token_prop` 等同文件第二注册——按字母序邻位核对：`cursed_monkey_token`（L336）后直接是 `cutgrass`，`winona_holoitems`（L1458，文件名本身被列入）与 `winona_remote`（L1459）之间无五个注册名，属导出工具按字面提取的局限，不作为注册依据。[返回值](../../../raw/current/scripts/prefabs/winona_holoitems.lua#L259-L263)、[令牌邻位](../../../raw/current/scripts/prefablist.lua#L336-L337)、[w 段邻位](../../../raw/current/scripts/prefablist.lua#L1458-L1460)
- 全息投影子实体是 `CreateAnim` 生成的**非联网**本地实体（无 `AddNetwork`、`persists=false`），不是本文件的注册对象；同文件的"主体与表现"区分即在此——五个注册全是物品主体，投影在客户端按 `_animstate` 现场搭建。[投影](../../../raw/current/scripts/prefabs/winona_holoitems.lua#L13-L48)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`curseditem` | 令牌 master 段挂载并设 `curse="MONKEY"`；组件落地时寻找 10 格内塞得进背包的玩家、飞近至 2 格后 `cursable:ForceOntoOwner` 强制入包并 `ApplyCurse` | 仅服务端；背包满时会丢一件无 `nosteal` 的物品腾位；`spawnprotectionbuff` 期间不诅咒 | [[reference/components/curseditem]]；[组件](../../../raw/current/scripts/components/curseditem.lua#L78-L103)、[追人入包](../../../raw/current/scripts/components/curseditem.lua#L120-L164)、[施咒](../../../raw/current/scripts/components/curseditem.lua#L166-L180) |
| 组件：`recipescanner` | 观察机 master 段挂载；`Scan` 按 target 的 `SCANNABLE_RECIPENAME` 或 `AllRecipes[target.prefab]` 取配方，`builder:CanLearn` 通过后解锁并推 `onrecipescanned` | 组件无 replica；动作由 `recipescanner` 标签（pristine 加）在客户端筛出 `TEACH`，服务端组件执行 | [Scan](../../../raw/current/scripts/components/recipescanner.lua#L18-L45)、[动作筛选](../../../raw/current/scripts/componentactions.lua#L1673-L1686) |
| 组件：`timer`／`stackable`／`inventoryitem` | 令牌计时侵蚀与堆叠；全息件用 inventoryitem 的 `SetOnPutInInventoryFn`／`SetOnDroppedFn` 驱动投影状态机 | 两文件同类组件行为不同，见上文注册表 | [timer](../../../raw/current/scripts/prefabs/cursed_monkey_token.lua#L103-L109)、[holo](../../../raw/current/scripts/prefabs/winona_holoitems.lua#L187-L196) |
| Replica／同步 | inventoryitem／stackable 在 [白名单](../../../raw/current/scripts/entityreplica.lua#L5-L26) 内有 replica；`recipescanner`／`curseditem`／`timer`／`projectedeffects` 均无 | 全息件的"可见性"不走组件同步：`CLASSIFIED` 标签 + `SetClassifiedTarget(绑定玩家)` 让其他客户端收不到实体；投影子实体完全本地，由 `_animstate` netvar 的 `NONE／DROPPED／KILLED` 三态驱动 | [白名单](../../../raw/current/scripts/entityreplica.lua#L5-L26)、[三态](../../../raw/current/scripts/prefabs/winona_holoitems.lua#L69-L78)、[绑定](../../../raw/current/scripts/prefabs/winona_holoitems.lua#L80-L92) |
| SG／Brain：`monkeyqueen` `removecurse*` | 除咒前摇结束生成 prop。上贡者有效且有 inventory 时刷新**女王身上**的 `right_of_passage`，上贡者有 cursable 才调用 `RemoveCurse("MONKEY", n)` | 女王状态图，n 由料理标记决定 | [状态](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L241-L300)、[扣减与宽限](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L254-L282) |
| API／数据：`TUNING.MONKEY_TOKEN_COUNTS` | 诅咒分级阈值 LEVEL_1..4＝0/2/5/10 | `curse_monkey_util.docurse` 按"大于阈值"逐级加猴爪/猴手/猴尾，≥10 变 Wonkey | [阈值](../../../raw/current/scripts/tuning.lua#L6823-L6830)、[分级](../../../raw/current/scripts/curse_monkey_util.lua#L81-L113) |
| API／数据：`TUNING.CURSED_TRINKET_LIFETIME`＝`seg_time*8`（240 秒） | 令牌落地计时到期 `ErodeAway` 消散 | 拾起即停表且无重启调用；"落地 8 段后消失"只对从未被拾起的令牌成立 | [计时](../../../raw/current/scripts/tuning.lua#L8252)、[ErodeAway](../../../raw/current/scripts/simutil.lua#L575) |
| API／数据：`SetSharedLootTable`／配线箱 | `inspectaclesbox`／`inspectaclesbox2` 战利品表与 `BiasedLoot` 偏向 | 见"获得" | [配线箱](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L12-L96) |
| API／数据：`recipes.lua` `builder_skill` | 观察机扫描与制作都受 `CanLearn` 的 `builder_skill` 检查 | `winona_wagstaff_1/2` 技能激活才可学/可作 | [配方](../../../raw/current/scripts/recipes.lua#L319-L321)、[CanLearn](../../../raw/current/scripts/components/builder.lua#L954-L968)、[技能](../../../raw/current/scripts/prefabs/skilltree_winona.lua#L461-L482) |
| 关联 Prefab：`powder_monkey`／`prime_mate` | 死亡时 `SpawnPrefab("cursed_monkey_token")` 并丢弃 1 枚 | 猴子海盗死亡掉落，本体归后续批次 | [powdermonkey](../../../raw/current/scripts/prefabs/powdermonkey.lua#L158-L160)、[primemate](../../../raw/current/scripts/prefabs/primemate.lua#L275-L277) |
| 关联 Prefab：`monkeyqueen` | 收贡解咒：带标签的贡品 + 携带猴子诅咒或芜猴（Wonkey）状态时进入解咒流程 | 女王须不忙，物品测试认 `monkeyqueenbribe` 标签，令牌本身不是贡品 | [trader](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L41-L43)、[忙碌态](../../../raw/current/scripts/prefabs/monkeyqueen.lua#L29-L39)、[getitem](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L79-L120) |
| 关联 Prefab：`inspectaclesbox`／`inspectaclesbox2` | 五个全息件的唯一生成入口（战利品抛出） | box1 出零件1＋观察机；box2 出零件2＋按"未学会配方"偏向出全息传送台/伞蓝图；box2 需 `winona_wagstaff_2` 技能且 25% 幸运判定升级 | [loot](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L12-L96)、[升级](../../../raw/current/scripts/components/inspectaclesparticipant.lua#L337-L338) |
| 关联 Prefab：`monkey_morphin_power_players_fx`／`monkey_de_morphin_fx` | 诅咒加深/解除时的跟随特效 | 仅依赖表声明＋`curse_monkey_util` 调用，特效页未建 | [声明](../../../raw/current/scripts/prefabs/cursed_monkey_token.lua#L10-L15)、[加深调用](../../../raw/current/scripts/curse_monkey_util.lua#L81-L84)、[解除调用](../../../raw/current/scripts/curse_monkey_util.lua#L33-L34) |
| 资源：`cursed_beads.zip`／`winona_holoitems.zip`／`wagstaff_tools.zip` | bank／build 与背包图标 `cursed_beads1..4`、`wagstaff_tool_5` | 原版复用 | [assets](../../../raw/current/scripts/prefabs/cursed_monkey_token.lua#L1-L8)、[assets](../../../raw/current/scripts/prefabs/winona_holoitems.lua#L1-L4) |
| 关联 Prefab：monkey_cursed_pre_fx | 诅咒施加与消退的动画层；令牌入包叠诅咒即触发 | — | [[reference/prefabs/monkey_cursed_pre_fx]] |

## 获得：生成入口

- 猴子海盗死亡掉落：`powder_monkey` 与 `prime_mate` 的 `OnDeath` 各生成 1 枚并 `inventory:DropItem`。两段代码相同。[powdermonkey](../../../raw/current/scripts/prefabs/powdermonkey.lua#L158-L160)、[primemate](../../../raw/current/scripts/prefabs/primemate.lua#L275-L277)
- 月湾岩石树藤蔓：`tree_rock` 生长时按拓扑映射取区域权重表滚 5 个藤蔓槽（`NUM_VINE_LOOT = 5`），MonkeyIsland 布局映射到 `MOONQUAY_AREA`（权重 rocks 5／poop 20／**cursed_monkey_token 3**／boneshard 5）；砍倒时 `SpawnVineLoot` 全部抛出。[映射](../../../raw/current/scripts/prefabs/tree_rock_data.lua#L483-L486)、[权重](../../../raw/current/scripts/prefabs/tree_rock_data.lua#L87-L93)、[抛出](../../../raw/current/scripts/prefabs/tree_rocks.lua#L615-L650)
- 玩家死亡归还（动态生成）：`Cursable:Died` 遍历身上带 `curseditem` 组件的物品逐件 `RemoveCurse(type, 整叠数, true)`，每轮对找到的令牌 `SpawnPrefab(item.prefab)` 在玩家原地生成**新实例**并 `ConsumeByName` 消耗包中原件——prefab 名走变量传参，字面检索注册名抓不到这一路；新实例按构造重置 `errode` 计时与随机图标，`applied_curse` 标记不随新实例延续。[死亡入口](../../../raw/current/scripts/components/cursable.lua#L124-L131)、[生成并消耗](../../../raw/current/scripts/components/cursable.lua#L26-L50)、[新实例计时](../../../raw/current/scripts/prefabs/cursed_monkey_token.lua#L100-L109)
- 检索范围声明：`rg "cursed_monkey_token"` 全 scripts，字面生成命中仅海盗两处与藤蔓权重表（其余为注册、依赖表、图鉴数据）；死亡归还走 `SpawnPrefab(item.prefab)` 变量传参，不在字面命中内，见上条。`map/` 世界生成布局与 `SetSharedLootTable`／宝箱表无命中。负面断言仅在此范围内成立。
- 全息件生成入口：`inspectaclesbox`（零件1 ×1.0+0.5 概率、观察机 ×1.0）与 `inspectaclesbox2`（零件2 ×1.0+0.5 概率；`BiasedLoot2` 按"归属玩家未学会 winona_teleport_pad_item／winona_telebrella 配方"偏向抛出对应全息蓝图，全学会则回退随机表）。箱子由佩戴 inspectacles 帽的薇诺娜经配线小游戏生成（`inspectaclesparticipant:CreateBox`），box2 为升级形态。`rg "winona_machineparts|winona_holotelepad|winona_holotelebrella|winona_recipescanner"` 全 scripts 无其他 `SpawnPrefab` 命中。[表](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L12-L33)、[偏向](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L86-L92)、[回退](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L51-L77)、[造箱](../../../raw/current/scripts/components/inspectaclesparticipant.lua#L283-L316)

## 使用与状态门禁

### 猴子诅咒链

1. 落地：令牌组件 `curseditem` 每秒只枚举 10 格内**最近的一名活玩家**（`FindClosestPlayerInRangeSq`），最近者被拒的同一轮不会再试较远玩家；对最近者依次查主格空位、（满包时优先）并入同 prefab 半堆、"可顶替物"（排除手持 activeitem、`nosteal` 与直接所有者非本人之物），完全腾不出位或被 `cursable`／出生保护拒绝则不锁定。锁定后飞向目标，途中每帧重查 `cursable` 与容量，不满足即弃锁重找；2 格内 `ForceOntoOwner` 强制入包——满包先并半堆、并不了才丢一件可顶替物品腾位。[选人](../../../raw/current/scripts/components/curseditem.lua#L84-L101)、[追逐重查](../../../raw/current/scripts/components/curseditem.lua#L120-L164)、[容量预查](../../../raw/current/scripts/components/curseditem.lua#L38-L75)、[强制入包](../../../raw/current/scripts/components/cursable.lua#L85-L120)
2. 入包：`Given` → `cursable:ApplyCurse`，`num` 按整叠堆叠数累加；已带 `applied_curse` 标签的令牌再入包只播"逃不掉诅咒"台词不再计数。[施咒](../../../raw/current/scripts/components/curseditem.lua#L166-L180)、[计数](../../../raw/current/scripts/components/cursable.lua#L8-L24)
3. 分级（`docurse`，按"大于阈值"）：携带 >0 出猴脚、>2 出猴手、>5 出猴尾（皮肤与 `MONKEY_CURSE_*` 标签）；≥10（`LEVEL_4`）进入变身流程，SG 门禁拒绝在 nomorph／busy／pinned／dead 状态和 Woodie 变身形态下变身，任务每 0.1 秒重试。[分级](../../../raw/current/scripts/curse_monkey_util.lua#L81-L113)、[变身](../../../raw/current/scripts/curse_monkey_util.lua#L3-L17)、[阈值](../../../raw/current/scripts/tuning.lua#L6823-L6830)
4. 解咒：向[[reference/prefabs/monkeyqueen|月亮码头女王]]交带 `monkeyqueenbribe` 的物品时，若上贡者 `curses.MONKEY > 0` 或已是芜猴（Wonkey，计数为零时兜底），女王进入 `removecurse`：生成 `cursed_monkey_token_prop` 飞回女王，上贡者有效且有 inventory、cursable 时调用 `RemoveCurse("MONKEY", n)`。仅 `bananapop`、`frozenbananadaiquiri`、`bananajuice` 取 n＝10，其余取 4。循环 n 轮、每轮找到一件 `monkey_token` 标签物品才 `ConsumeByName` 实扣 1 枚（包中 0 枚一无所扣、2 枚实扣 2 枚）；诅咒计数则减 n（下限 0），减到 0 且上贡者是芜猴、无挂起的变身任务时触发变回任务。对有效且有 inventory 的上贡者，`right_of_passage` 宽限计时（`TUNING.MONKEY_QUEEN_GRACE_TIME`＝半天）设在**女王身上**；检查条件 `#curses >= 0` 恒真——不要求库存里真有令牌。[解咒判定](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L109-L120)、[扣减与宽限](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L254-L282)、[RemoveCurse](../../../raw/current/scripts/components/cursable.lua#L26-L54)
5. 死亡：`Cursable:Died` 遍历身上带 `curseditem` 组件的物品，逐件 `RemoveCurse(type, 整叠数, true)`——每找到一枚即 `SpawnPrefab(item.prefab)` 在原地生成**新令牌**并 `ConsumeByName` 消耗包中原件（即"获得"节的死亡归还；SGwilson 死亡分支调用）。[死亡](../../../raw/current/scripts/components/cursable.lua#L124-L131)、[生成并消耗](../../../raw/current/scripts/components/cursable.lua#L26-L50)、[调用](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3916-L3922)
6. 侵蚀：令牌落地后 `timer` 计时 `CURSED_TRINKET_LIFETIME`（8 个时段＝240 秒），到期 `ErodeAway` 消散；`onpickup` 停表且再落地不会重启。[计时](../../../raw/current/scripts/prefabs/cursed_monkey_token.lua#L103-L109)、[到期](../../../raw/current/scripts/prefabs/cursed_monkey_token.lua#L48-L53)
7. 海盗侧：`cursed` 标签令牌不会被海盗掠走收进藏匿处，而是在 `ProcessLoot` 中直接移除。[海盗](../../../raw/current/scripts/components/piratespawner.lua#L24-L34)

### 全息件可见性与消耗

- 仅绑定者可见：物品实体带 `CLASSIFIED` 标签，master 构造即 `Network:SetClassifiedTarget(inst)`；配线箱开箱生成战利品时对观看者调 `SetItemClassifiedOwner(owner)`（取消自毁任务并把 classified 目标改成该玩家）。其他玩家客户端收不到该实体；未绑定归属的实例在 `_inittask` 一帧后自毁。[绑定](../../../raw/current/scripts/prefabs/winona_holoitems.lua#L80-L92)、[战利品绑定](../../../raw/current/scripts/prefabs/inspectaclesbox.lua#L380-L382)、[自毁](../../../raw/current/scripts/prefabs/winona_holoitems.lua#L192)
- 落地限时：`OnDropped` 设 10 秒 `KillItem` 任务——到点把 `_animstate` 置 `KILLED`，客户端投影播放衰减特效并在 0.5 秒后移除实体；入包会取消该任务并把投影置 `NONE`（背包内不显示投影）。[落地](../../../raw/current/scripts/prefabs/winona_holoitems.lua#L121-L137)、[入包](../../../raw/current/scripts/prefabs/winona_holoitems.lua#L94-L108)
- 扫描学配方：观察机对准带 `SCANNABLE_RECIPENAME` 的目标（含全息传送台/伞蓝图）触发 `TEACH` 动作 → `recipescanner:Scan`：配方有效、doer 未学会、`CanLearn`（含 `builder_skill` 技能门禁）全过才 `UnlockRecipe` 并推 `onrecipescanned`；被扫的全息蓝图收到事件后自我消耗（持有即移除，落地则消散），**扫描失败（CANTLEARN/KNOWN）不消耗任何一方**。扫描成功同时消耗观察机本体（`OnScannedFn` 里 `inst:Remove()`）。[Scan](../../../raw/current/scripts/components/recipescanner.lua#L18-L45)、[蓝图消耗](../../../raw/current/scripts/prefabs/winona_holoitems.lua#L217-L226)、[观察机消耗](../../../raw/current/scripts/prefabs/winona_holoitems.lua#L242-L245)
- 配方消耗：`winona_machineparts_1` ×3 是 `winona_storage_robot` 的材料（技能门禁 `winona_wagstaff_1`）；`winona_machineparts_2` ×1 是 `winona_telebrella` 与 `winona_teleport_pad_item` 的材料（`winona_wagstaff_2`）。零件按普通配方材料被消耗。[配方](../../../raw/current/scripts/recipes.lua#L319-L321)

## 常见陷阱与限制

- 构造期一次性赋值：令牌的侵蚀计时与 `image_num` 都在构造时定死；"落地会消失"只对从未被拾起的实例成立，拾起停表后无重启调用，不可写成动态门禁。[计时](../../../raw/current/scripts/prefabs/cursed_monkey_token.lua#L103-L109)
- `cattoy` 标签≠玩具组件：令牌只加了 `cattoy` 标签，没有 `cattoy` 组件；浣熊/小浣熊脑会把它列为玩耍目标，但 `CATPLAYGROUND` 动作里组件分支为空，落到后续"拾取概率"分支——模组复用该标签时要自己补组件或接受该回落。[标签](../../../raw/current/scripts/prefabs/cursed_monkey_token.lua#L73)、[动作](../../../raw/current/scripts/actions.lua#L3884-L3912)
- 全息件"客户端表现"不走组件白名单：`projectedeffects`／`recipescanner`／`timer` 等均不在 `REPLICATABLE_COMPONENTS` 内；全息可见性靠 classified 目标而非组件同步，投影子实体根本不联网。断言"其他玩家看不到全息件"的依据是 `CLASSIFIED` 标签 + `SetClassifiedTarget`，不是"组件没有 replica"。[白名单](../../../raw/current/scripts/entityreplica.lua#L5-L26)、[CLASSIFIED](../../../raw/current/scripts/prefabs/winona_holoitems.lua#L157-L191)
- 扫描门禁双层：客户端按 `recipescanner` 标签筛 `TEACH` 动作，服务端 `Scan` 再查 `CanLearn`（技能未激活返回 `CANTLEARN` 且不推事件）；只有事件会触发消耗，不能只看动作是否存在就断言可学。[Scan](../../../raw/current/scripts/components/recipescanner.lua#L18-L45)、[CanLearn](../../../raw/current/scripts/components/builder.lua#L954-L968)
- 女王解咒一次**实扣** = min(n, 包中 `monkey_token` 数)：`RemoveCurse` 循环逐轮找物、找不到就空过，n 取决于礼物的 prefab；诅咒计数（`curses.MONKEY`）则无论库存一律减 n（下限 0），与包中实际令牌数可以脱节——计数**不入存档**（`OnSave` 返回空表、`OnLoad` 整段注释），读档时普通物品栏的令牌可经拾取事件重新计数。即使计数为零，`wonkey` 标签也能触发解咒，见[[reference/prefabs/wonkey|芜猴]]。[RemoveCurse](../../../raw/current/scripts/components/cursable.lua#L26-L54)、[计数不持久](../../../raw/current/scripts/components/cursable.lua#L133-L154)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。仅三种指定料理按 10 层除咒，其他贡品按 4 层。实扣令牌受库存限制，计数另按设定层数扣至最低零。仅静态核对，未实机测试。
- 源码审阅：2026-11-14，Steam build 26474873。逐名核验 7 个注册（`cursed_monkey_token`、`cursed_monkey_token_prop`＋`winona_machineparts_1/2`、`winona_holotelepad`、`winona_holotelebrella`、`winona_recipescanner`）；令牌生成端（powdermonkey/primemate/tree_rock）与诅咒链（curseditem→cursable→curse_monkey_util→猴王 removecurse）；全息件获得端（inspectaclesbox 战利品）与消耗端（Scan/TEACH/配方）。名称核验：`STRINGS.NAMES.CURSED_MONKEY_TOKEN`＝诅咒饰品、`WINONA_MACHINEPARTS_1`＝小玩意、`WINONA_MACHINEPARTS_2`＝小机械、`WINONA_HOLOTELEPAD`／`WINONA_HOLOTELEBRELLA`＝不稳定传输、`WINONA_RECIPESCANNER`＝校准观察机（[令牌 po](../../../raw/current/scripts/languages/chinese_s.po#L344690-L344692)、[全息件 po](../../../raw/current/scripts/languages/chinese_s.po#L354870-L354892)）。
- 外部检视修订：2026-11-15，R15–R17 回源复核——女王解咒改"逐轮实扣至多 4 枚、计数无条件减 4（下限 0）、宽限计时挂女王"口径并统一芜猴（Wonkey）称谓（`STRINGS.NAMES.WONKEY`＝芜猴，[po](../../../raw/current/scripts/languages/chinese_s.po#L355229-L355232)）；补列玩家死亡归还生成入口（`SpawnPrefab(item.prefab)` 变量传参）；落地选人改"只枚举最近一名活玩家"口径。
- 未覆盖：猴子海盗/猴王/海盗掠夺玩法本体，inspectacles 帽子与配线小游戏完整流程，全息投影的美术细节，诅咒特效页（`monkey_morphin_power_players_fx`／`monkey_de_morphin_fx`）。游戏未运行。
- 结构检查：2026-11-15，validate_page／validate_source_links(strict)／validate_source_hashes 通过（结果见批回执）。
返回 [[index/reference/prefabs/critters-role-consumables-index|堆叠活物与角色消耗]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
