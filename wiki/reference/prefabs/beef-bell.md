---
title: "皮弗娄牛铃与阴郁皮弗娄牛铃（beef_bell、shadow_beef_bell）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "查两种牛铃的绑定、跟随、解绑与迁移，普通铃的扇形皮弗娄牛铃铛皮肤，以及阴郁铃保尸复活后的 15 天冷却和牛铃诅咒结算。"
aliases: ["beef_bell", "shadow_beef_bell", "shadow_beef_bell_curse", "cowbell_round", "皮弗娄牛铃", "阴郁皮弗娄牛铃", "扇形皮弗娄牛铃铛", "阴郁牛铃诅咒", "牛铃", "暗影牛铃", "牛铃绑定", "牛铃召回"]
tags: [prefab, item, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/beef_bell.lua", "prefabs/beefalo.lua", "prefabs/babybeefalo.lua", "prefabs/shadow_beef_bell_curse.lua", "prefabs/player_common.lua", "brains/beefalobrain.lua", "components/follower.lua", "components/leader.lua", "components/useabletargeteditem.lua", "components/migrationpetowner.lua", "components/worldmigrator.lua", "components/inventory.lua", "components/rechargeable.lua", "components/health.lua", "components/debuff.lua", "components/debuffable.lua", "components/trader.lua", "entityscript.lua", "recipes.lua", "tuning.lua", "fx.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "skin_assets.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: complex
---

# 皮弗娄牛铃与阴郁皮弗娄牛铃（beef_bell、shadow_beef_bell）

两种可拾取的铃是 `beef_bell` 与 `shadow_beef_bell`，后者复活成功时尝试给执行者附加另一工厂的 `shadow_beef_bell_curse`。宿主侧的驯化、骑乘与死亡数值见 [[reference/prefabs/beefalo]]，鞍具接口见 [[reference/prefabs/saddles#骑乘与鞍具总则]]。

## 快速判断

- 职责与适用：两件可拾取物品，用「对牛使用」把一只成年皮弗娄牛变成铃的 `follower`；铃是 `leader` 宿主：有人持有时牛跟随持有者，铃在地上时回落到铃实体本身。[注册与工厂](../../../raw/current/scripts/prefabs/beef_bell.lua#L307-L430)
- 优先使用：查绑定条件、失败原因与第二只铃看[使用与拒绝](#使用与拒绝)；查跟随距离、跨屏传送看[跟随与召回](#跟随与召回)；查牛死、铃丢、存档看[关系存续](#关系存续)；查普通铃外观和物品图看[扇形皮弗娄牛铃铛](#扇形皮弗娄牛铃铛)；查暗影复活看[阴郁铃](#阴郁铃保尸复活与诅咒)。
- 重要副作用：玩家操作绑定成功会立刻开始一次命名流程，牛改由铃存档（`persists=false`），骑乘中的鞍也不随骑手存档；解绑会清空牛的名字。阴郁铃在充能时保尸、死亡不掉战利品。复活后诅咒通常约 5.4 秒结算，提前脱离和读档也可触发。[绑定副作用](../../../raw/current/scripts/prefabs/beefalo.lua#L200-L228)、[保尸条件](../../../raw/current/scripts/prefabs/beefalo.lua#L1055-L1063)、[诅咒时序](#阴郁铃保尸复活与诅咒)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `beef_bell` | `RegularFn` → `CommonFn`（默认 bank／build `cowbell`，音效 `yotb_2021/common/cow_bell`）：Transform／AnimState／Network → `MakeInventoryPhysics` → 播 `idle1` → `MakeInventoryFloatable` → tag `bell`／`donotautopick` → `SetPristine` → 端分界；主模拟挂 `inspectable`、`inventoryitem`（`SetOnPutInInventoryFn`）、`useabletargeteditem`（目标 prefab `beefalo`、`SetInventoryDisable(true)`）、`leader`（`onremovefollower`）、`migrationpetowner`（`GetAliveBeefalo`），再接 `OnSave`／`OnLoad` 与 `player_despawn` 监听。[CommonFn](../../../raw/current/scripts/prefabs/beef_bell.lua#L307-L369)、[RegularFn](../../../raw/current/scripts/prefabs/beef_bell.lua#L373-L379) | 无 `rechargeable`／`tradable`，没有复活接口；皮肤见[扇形皮弗娄牛铃铛](#扇形皮弗娄牛铃铛)。 |
| `shadow_beef_bell` | `ShadowFn` → 同一个 `CommonFn`（bank／build `cowbell_shadow`，音效 `rifts4/beefalo_revive/bell_ring`），并传 `ShadowCommonPostInit`：DynamicShadow（1.2／.8）、隐藏 `shadow` 符号、光照覆盖、pristine tag `rechargeable`／`shadowbell`、`isbonded` net_bool 与客户端 dirty 处理；主模拟额外挂 `tradable`、`rechargeable`（放电／充满回调），并设 `CanReviveTarget`／`ReviveTarget`。[ShadowFn](../../../raw/current/scripts/prefabs/beef_bell.lua#L400-L424) | 单注册；客户端监听 `isbondeddirty` 调整浮动物缩放；主模拟才有复活与冷却。 |
| 注册尾 | `Prefab("beef_bell", RegularFn, regular_assets)`、`Prefab("shadow_beef_bell", ShadowFn, shadow_assets, shadow_prefabs)` | 阴郁铃的预载表含 `shadow_beef_bell_curse`、`beefalo_reviving_lightning_fx`；声明不等于生成。[注册](../../../raw/current/scripts/prefabs/beef_bell.lua#L428-L430)、[预载表](../../../raw/current/scripts/prefabs/beef_bell.lua#L17-L18) |
| `shadow_beef_bell_curse`（阴郁牛铃诅咒） | 独立注册的 debuff。主模拟创建不可见、非网络化的 `CLASSIFIED` 实体，挂 `debuff` 并接附加、脱离与读档回调；客户端构造分支排移除。 | 简中 PO 无 `STRINGS.NAMES.SHADOW_BEEF_BELL_CURSE`，此处用描述名。工厂不装掉落组件，视觉另由 `beef_bell_shadow_cursefx` 负责。[工厂与注册](../../../raw/current/scripts/prefabs/shadow_beef_bell_curse.lua#L78-L110)、[FX 消费](../../../raw/current/scripts/prefabs/shadow_beef_bell_curse.lua#L45-L55) |

**名称核验**：`STRINGS.NAMES.BEEF_BELL` 为 **皮弗娄牛铃**、`STRINGS.NAMES.SHADOW_BEEF_BELL` 为 **阴郁皮弗娄牛铃**；键名与注册名同名，各命中一次。[BEEF_BELL](../../../raw/current/scripts/languages/chinese_s.po#L342045-L342047)、[SHADOW_BEEF_BELL](../../../raw/current/scripts/languages/chinese_s.po#L352045-L352047)

| 配方 | 材料 | 科技／站点 |
|---|---|---|
| `beef_bell` | `goldnugget`×3、`flint`×1 | `TECH.SCIENCE_ONE`。[配方](../../../raw/current/scripts/recipes.lua#L680-L680) |
| `shadow_beef_bell` | `shadowheart_infused`×1、`horrorfuel`×5、`dreadstone`×4、`voidcloth`×2 | `TECH.SHADOWFORGING_TWO`、`station_tag = "shadow_forge"`、`nounlock`；带 `oncooldown` 时 `no_deconstruction`。[配方](../../../raw/current/scripts/recipes.lua#L873-L873) |

### 扇形皮弗娄牛铃铛

- `cowbell_round` 是 `beef_bell` 的物品皮肤。注册指定 `base_prefab = "beef_bell"`，皮肤列表也从普通铃查到它。初始化把铃的动画 build 换为 `cowbell_round`，绑定仍由普通铃的 `OnUsedOnBeefalo` 处理。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L3541-L3550)、[宿主列表](../../../raw/current/scripts/prefabskins.lua#L251-L254)、[简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L398495-L398497)、[动画初始化](../../../raw/current/scripts/prefabskin.lua#L106-L111)、[铃的皮肤回调](../../../raw/current/scripts/prefabskin.lua#L379-L386)
- `cowbell_round` 未绑定时用同名物品图；绑定成功后加 `nobundling`，物品图改为 `cowbell_round_linked`，解绑后恢复同名图。皮肤初始化和清除回调也根据 `nobundling` 选图，处于绑定状态时清除外观会恢复 `cowbell` build 和 `beef_bell_linked` 物品图。[绑定](../../../raw/current/scripts/prefabs/beef_bell.lua#L167-L174)、[解绑](../../../raw/current/scripts/prefabs/beef_bell.lua#L81-L87)、[换图回调](../../../raw/current/scripts/prefabskin.lua#L371-L386)、[已绑定图资源](../../../raw/current/scripts/skin_assets.lua#L111)

## 关键流程

先绑定、再跟随；解除与存续按事件分流，阴郁铃另走保尸／复活分支。

### 绑定总则

这是本批「物品↔生物绑定」的共享主章节；[[reference/prefabs/chester-hutch]] 与 [[reference/prefabs/kitcoon-nametag]] 只写各自触发条件，不再重复这一层。

1. **两端组件**：物品侧必须挂 `leader`，生物侧必须挂 `follower`；绑定最终落在 `follower:SetLeader(item)` 与 `leader:AddFollower` 的双向登记上（牛铃是从 `leader:AddFollower` 进入，`SetLeader` 内部会再回调一次）。[SetLeader](../../../raw/current/scripts/components/follower.lua#L293-L336)、[AddFollower](../../../raw/current/scripts/components/leader.lua#L189-L216)
2. **持有者解析**：`GetLeader()` 返回 `itemowner or leader`；`itemowner` 由 `MakeComponentAnInventoryItemSource` 沿 `inventoryitem.owner`／`GetGrandOwner` 链解析，所以铃在玩家背包时跟随玩家，铃在箱子里时解析到容器实体，铃在地上时就是铃本身。[GetLeader](../../../raw/current/scripts/components/follower.lua#L59-L61)、[物品源](../../../raw/current/scripts/componentutil.lua#L1777-L1830)
3. **跟随与传送**：`follower` 对带 `inventoryitem` 的 leader 自动开始 leashing；自身实体休眠、leader 清醒且距离超过 40 时，传送到 leader 周围约 30 的可行走点，失败每 3 秒重试，落点避免船面。[TryPorting](../../../raw/current/scripts/components/follower.lua#L75-L140)
4. **解除**：leader 被移除时，follower 监听 `onremove` 回到 `SetLeader(nil)`；反向由 `leader:RemoveFollower` 调宿主的 `onremovefollower` 做清场。两条路径都可能走到，不能只接一端。[OnLeaderRemoved](../../../raw/current/scripts/components/follower.lua#L293-L314)、[RemoveFollower](../../../raw/current/scripts/components/leader.lua#L170-L187)
5. **生物死亡**：`leader:AddFollower` 默认给 follower 登记 `death` 监听，死亡即 `RemoveFollower`；移除这一监听（本页的阴郁铃）才会保留「绑定着尸体」的状态。[AddFollower 死亡监听](../../../raw/current/scripts/components/leader.lua#L202-L207)
6. **存读档**：非玩家 leader 由 `leader:OnSave` 存 follower 的 GUID，`LoadPostPass` 再补绑；生物自身若已由物品存档（`persists=false`）就不应再单独存一份，否则会复制。[leader 存读](../../../raw/current/scripts/components/leader.lua#L276-L303)
7. **跨区与跨世界**：玩家 despawn 走物品内嵌存档（铃即此类）；跨世界迁移用 `migrationpetowner` 把活着的宠物并入 `player.migrationpets`，再由玩家生成器放到目标传送门附近。[迁移宠物](../../../raw/current/scripts/components/migrationpetowner.lua#L10-L35)、[收集](../../../raw/current/scripts/components/inventory.lua#L266-L288)、[落点](../../../raw/current/scripts/components/playerspawner.lua#L240-L261)
8. **两类例外**：眼骨／星空是「物品存档 + 定时重生」，不走「生物装进物品」；小浣猫项圈只做命名，不建立 follower 关系。分别见 [[reference/prefabs/chester-hutch#召唤与重生]] 与 [[reference/prefabs/kitcoon-nametag#使用与解除]]。

### 使用与拒绝

对牛使用走通用 `USEITEMON`：`useabletargeteditem:StartUsingItem(target, doer)` → 本页的 `OnUsedOnBeefalo`。判定顺序与返回值如下（`failreason` 会拼成 `BEEF_BELL_` 前缀）：[入口](../../../raw/current/scripts/actions.lua#L3352-L3361)、[OnUsedOnBeefalo](../../../raw/current/scripts/prefabs/beef_bell.lua#L153-L189)

| 结果 | 条件 | 说明 |
|---|---|---|
| `BEEF_BELL_INVALID_TARGET` | 目标没有 `SetBeefBellOwner` | 只有成年牛工厂定义了这个方法；`babybeefalo` 没有，因此幼牛不可绑。[牛侧协议](../../../raw/current/scripts/prefabs/beefalo.lua#L1294-L1307)、[幼牛组件](../../../raw/current/scripts/prefabs/babybeefalo.lua#L162-L166) |
| 无 reason | `user ~= nil` 且目标已死 | 读档补绑时 `user` 可为 nil，这条不拦。 |
| `BEEF_BELL_HAS_BEEF_ALREADY` | 执行者的 `Inventory:FindItem` 或 `Container:FindItem` 命中另一只带牛铃 | 玩家路径查普通格、`activeitem` 和 `GetOverflowContainer()`（body 槽上 `canbeopened` 的容器，通常为背包）；容器路径只查一层 `slots`。任意更深嵌套不递归。用 `HasBeefalo`（只看 follower 表非空），阴郁铃拴着死牛时同样算「已有」。[检查](../../../raw/current/scripts/prefabs/beef_bell.lua#L69-L79)、[Inventory 检索](../../../raw/current/scripts/components/inventory.lua#L623-L635)、[Container 检索](../../../raw/current/scripts/components/container.lua#L763-L769) |
| `BEEF_BELL_ALREADY_USED` | 目标牛的 `follower:GetLeader()` 非空 | 牛已在跟别的 leader（另一只铃、雕像等）。[SetBeefBellOwner](../../../raw/current/scripts/prefabs/beefalo.lua#L200-L228) |

绑定成功的副作用（按源码顺序）：`SetBeefBellOwner` 先用 `leader:AddFollower` 登记牛，设置 `rideable:SetShouldSave(false)` 与 `persists=false`，更新驯化、忘记牛群位置，并由 `writeable:BeginWriting(user)` 打开命名界面。成功返回后铃才加 `nobundling`、切成 `<skin 或 prefab>_linked` 物品图并播 `idle2`；阴郁铃另设 `isbonded=true`、`nobounce=true`、`floater.splash=false`（客户端把浮动物缩放归零）。[牛侧](../../../raw/current/scripts/prefabs/beefalo.lua#L200-L228)、[铃侧](../../../raw/current/scripts/prefabs/beef_bell.lua#L167-L186)

**第二只铃的顶替**：把一只「已带牛」的铃放进背包或容器时，`OnPutInInventory` 先把 owner 解析成最终持有者（背包 → 装备者，或背包自身），再用 `GetOtherPlayerLinkedBell` 找另一只带牛的铃并丢出。玩家 owner 走 `Inventory:FindItem`：普通格、`activeitem`、`GetOverflowContainer()`（body 槽可开背包的容器）一层；箱子或其他被解析为持有者的容器走 `Container:FindItem`：一层 `slots`。任意更深的嵌套都不递归；源码注释称背包也能被拾起，所以不允许同时带两只。[OnPutInInventory](../../../raw/current/scripts/prefabs/beef_bell.lua#L128-L149)

**主动解除**：`useabletargeteditem` 在使用中带 `inuse_targeted`，而铃设了 `SetInventoryDisable(true)`，所以物品栏会提供 `STOPUSINGITEM`；调用 `StopUsingItem` 会走 `OnStopUsing`：有牛时对牛调用 `UnSkin`，再 `leader:RemoveAllFollowers`、`CleanUpBell`（去 `nobundling`、按铃的当前皮肤恢复未绑定物品图、`idle1`、`nobounce=false`、`splash=true`、阴郁铃 `isbonded=false`）。[库存动作](../../../raw/current/scripts/componentactions.lua#L3081-L3089)、[StopUsingItem](../../../raw/current/scripts/components/useabletargeteditem.lua#L113-L128)、[OnStopUsing](../../../raw/current/scripts/prefabs/beef_bell.lua#L191-L199)、[CleanUpBell](../../../raw/current/scripts/prefabs/beef_bell.lua#L81-L97)

### 跟随与召回

- **绑定与跟随没有冷却或召回动作**：铃的「使用」只负责建立绑定；使用完成后牛靠自己的 Brain 跟随，铃没有主动施法、传送或召唤动作；`leaderrollcall` 也只收当前无 leader 的生物，不作用于已拴铃的牛。15 天冷却属于阴郁铃的复活，不是绑定／跟随。[Brain 跟随节点](../../../raw/current/scripts/brains/beefalobrain.lua#L217-L229)、[召唤条件](../../../raw/current/scripts/components/leaderrollcall.lua#L128-L137)
- **跟随距离（开始与停止分开）**：有铃主人时优先走「buddy」节点，`MIN=0／TARGET=4／MAX=18`，并要求 leader 在有效地面、不是口袋维度容器。同平台在 READY 或目标切换时，距离**严格 >18** 才进入 `APPROACH`；在 APPROACH 中追到 **<4** 才 `SUCCESS`，追近过程不会因 18 停下；READY 评估时 0–18 其余区间直接 `FAILED`（停住），不同平台则直接 `APPROACH`。18 是开始接近的阈值，不是停止追赶的上限；离屏传送另列。[距离常量](../../../raw/current/scripts/brains/beefalobrain.lua#L20-L30)、[Follow](../../../raw/current/scripts/behaviours/follow.lua#L82-L141)
- **跨屏补位**：跟随者离屏休眠后，若 leader 清醒且距离超过 40（`distsq > 1600`），传送到 leader 周围 30 格内的可行走点；找不到落点每 3 秒重试；落点测试把船面当海洋排除，避免叠在玩家船上。[TryPorting](../../../raw/current/scripts/components/follower.lua#L86-L135)
- **绑定到物品链**：铃在玩家／背包／箱子时，`GetLeader()` 解析到最终持有者或容器，而不是铃；因此「把铃交给别人」等于换跟随目标，没有所有权校验。[物品源链路](../../../raw/current/scripts/componentutil.lua#L1805-L1833)
- **铃在地上**：`GetBeefBellOwner()` 为空，`GetLeader()` 回落到铃实体；Brain 的第一个 Follow 节点仍接受它（第二个节点明确排除带 `bell` 的 leader），所以牛会围着地上的铃，而不是消失或回家。[Brain 两节点](../../../raw/current/scripts/brains/beefalobrain.lua#L217-L229)

### 关系存续

| 事件 | 牛侧 | 铃侧 |
|---|---|---|
| 铃被拾取／转手 | 跟随最终持有者 | 物品图 `_linked`、`nobundling`；阴郁铃 `isbonded` 同步 |
| 铃丢在地上 | 跟随目标回落到铃实体；同平台 >18 才开始靠近、<4 才停（0–18 停住），不同平台直接靠近 | 仍是 leader；物品图保持已绑定 |
| 铃放进箱子／背包 | 箱子：解析到容器实体；背包：解析到背包本体（在地上）或装备者 | 仍绑定；玩家 owner 的 `Inventory:FindItem` 会查普通格、`activeitem` 与已装备背包一层，容器 owner 只查一层 `slots`；更深不递归 |
| 牛被骑乘 | 仍绑定；`rideable:SetShouldSave(false)` 让 `Rider:OnSave` 不另存整头牛（含鞍），避免与铃的 `beef_record` 重复；鞍本身仍随牛的 `domesticatable` 记录写入铃存档。[骑手存档](../../../raw/current/scripts/components/rider.lua#L255-L260)、[鞍记录](../../../raw/current/scripts/components/rideable.lua#L217-L224) | 不变 |
| 普通铃的牛死亡 | `leader` 的 death 监听移除 follower；牛走普通死亡与掉落 | `OnRemoveFollower` → `StopUsingItem` → `OnStopUsing` 解绑、物品图恢复 |
| 阴郁铃的牛死亡（充能） | 死亡监听在绑定时被移除，牛保留尸体且不掉战利品；`ShouldKeepCorpse` 要求铃的 `rechargeable:IsCharged()` | 仍绑定；可对被保尸的牛使用铃复活 |
| 阴郁铃的牛死亡（冷却中） | `ShouldKeepCorpse` 为假，走普通死亡；实体移除时铃的 `onremove` 监听再解绑 | 冷却结束后不保留尸体，无法复活 |
| 铃被移除 | 牛侧 `_BellRemoveCallback` → `ClearBellOwner`：`persists=true`、`rideable:SetShouldSave(true)`、清名字、`UpdateDomestication` | 物品消失；若牛已死且是阴郁铃，`OnStopUsing` 会把尸体 5 秒侵蚀后 `Remove` |
| 玩家 despawn／换区 | `player_despawn` 监听：活牛先 `_marked_for_despawn=true`、禁骑、无敌，甩下骑手后 `despawn`（13 帧淡出并 `Remove`）；`ClearBellOwner` 因标记而跳过，保持绑定 | 铃的 `OnSave` 用 `GetSaveRecord()` 把牛写进 `beef_record`；新区域 `OnLoad` 生成牛并 `StartUsingItem(beef)` 补绑 |
| 跨世界迁移 | 活牛经 `migrationpetowner:GetAllPets` 进入 `player.migrationpets`，由生成器传送到目标传送门附近 | 铃本身随背包迁移；若铃作为物品单独进世界传送门，`worldmigrator` 会先调 `OnStopUsing` 解绑再放行 |

存读档的关节点：牛绑定后 `persists=false`，只由铃的 `beef_record` 保存；`OnLoad` 的 `StartUsingItem(beef)` 在 `user=nil` 分支重跑 `OnUsedOnBeefalo`，因此读档不会因「已死／已有铃」检查被拦。[存档](../../../raw/current/scripts/prefabs/beef_bell.lua#L246-L269)、[补绑分支](../../../raw/current/scripts/prefabs/beef_bell.lua#L153-L167)

### 阴郁铃：保尸、复活与诅咒

- **保尸**：`ShouldKeepCorpse` 只要求「leader 是 `shadowbell`、其 `rechargeable` 已充能」；死亡时 SG 走保尸分支，先熄火、不执行 `DropDeathLoot`，并加 `deadcreature`／`give_dolongaction`。[条件](../../../raw/current/scripts/prefabs/beefalo.lua#L1055-L1063)、[SG 分支](../../../raw/current/scripts/stategraphs/SGBeefalo.lua#L642-L655)
- **复活入口**：向保尸的牛交阴郁铃。能力门要求牛已死、执行者是绑定铃持有者。通过后普通收礼测试会拒绝，拒绝回调复活并把铃留给执行者。同一持有者用另一只阴郁铃也可走此分支（源码推导）。[收礼门与回调](../../../raw/current/scripts/prefabs/beefalo.lua#L493-L521)、[trader](../../../raw/current/scripts/components/trader.lua#L103-L162)、[持有者判断](../../../raw/current/scripts/prefabs/beef_bell.lua#L273-L275)
- **复活结算**：牛回满血并进 `revive`，随后为执行者请求诅咒，再将手中铃放电 15 天。附加受 debuff 启用和非死亡／鬼魂门约束。同名已附加只调用 `Extend`，工厂未设延长回调，原任务照常。放电无须附加成功，`oncooldown` 标签会阻止拆解。[顺序](../../../raw/current/scripts/prefabs/beef_bell.lua#L277-L283)、[标签](../../../raw/current/scripts/prefabs/beef_bell.lua#L297-L303)、[配方](../../../raw/current/scripts/recipes.lua#L873)、[附加门](../../../raw/current/scripts/entityscript.lua#L2148-L2162)、[同名处理](../../../raw/current/scripts/components/debuffable.lua#L95-L108)、[延长规则](../../../raw/current/scripts/components/debuff.lua#L53-L57)
- **时间与移除**：附加后第 150 帧（5 秒）将 `beef_bell_shadow_cursefx` 挂到执行者，第 162 帧（5.4 秒）调用 `Stop`。死亡会提前 `Stop`，主动 `RemoveDebuff` 同样走 `OnDetached`，在有效目标上结算再移除。直接移除实体只清登记和任务，可以绕过结算。[附加与脱离](../../../raw/current/scripts/prefabs/shadow_beef_bell_curse.lua#L8-L55)、[Stop](../../../raw/current/scripts/components/debuff.lua#L28-L50)、[登记与删除](../../../raw/current/scripts/components/debuffable.lua#L72-L123)、[直接移除](../../../raw/current/scripts/entityscript.lua#L1738-L1754)
- **扣除与读档**：脱离时调用 `DeltaPenalty(0.5)`。生命惩罚启用时累加 50 个百分点，上限 75%。存活者再扣 100 理智，非读档时另推 `consumehealthcost` 并震屏。诅咒跳过玩家离开时常规 debuff 清除，由宿主组件嵌套保存。读档重新附加后排零延迟 `Stop`，跳过 FX。[数值与加载标记](../../../raw/current/scripts/prefabs/shadow_beef_bell_curse.lua#L57-L74)、[惩罚上限](../../../raw/current/scripts/components/health.lua#L461-L472)、[调值](../../../raw/current/scripts/tuning.lua#L8419-L8422)、[脱离清理门](../../../raw/current/scripts/components/debuffable.lua#L39-L49)、[存档](../../../raw/current/scripts/components/debuffable.lua#L126-L150)、[附加任务](../../../raw/current/scripts/prefabs/shadow_beef_bell_curse.lua#L13-L26)
- **离区边界**：阴郁铃的持有者在牛已死（保尸状态）时 despawn，`OnPlayerDespawned` 会走 `StopUsingItem`；`OnStopUsing` 对这只死牛执行 5 秒侵蚀并 `Remove`，所以复活前离区会丢尸体。[despawn](../../../raw/current/scripts/prefabs/beef_bell.lua#L31-L66)、[侵蚀](../../../raw/current/scripts/prefabs/beef_bell.lua#L201-L240)
- **阴郁铃的其它差异**：拴着的牛便便 5 秒后消失；绑定时给牛的 `burnable.nocharring=true`，尸体不被烧焦；`tradable` 可交易；`isbonded` 只影响客户端浮动表现。[便便](../../../raw/current/scripts/prefabs/beefalo.lua#L1038-L1050)、[绑定分支](../../../raw/current/scripts/prefabs/beefalo.lua#L205-L212)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：leader（铃） | 铃是宿主；`onremovefollower` 触发解绑；`CountFollowers` 判定 `HasBeefalo` | 仅主模拟；绑定后铃被移除／牛被移除都会走 `RemoveFollower` | [[reference/components/leader#关键接口]]；[接线](../../../raw/current/scripts/prefabs/beef_bell.lua#L357-L358) |
| 组件：follower（牛） | `SetLeader(铃)`；铃带 `inventoryitem` 时改跟持有者；leashing 传送 | 仅主模拟；`death`／`onremove` 监听决定是否保尸 | [[reference/components/follower#生命周期与实际跟随]]；[接线](../../../raw/current/scripts/prefabs/beefalo.lua#L1180-L1182) |
| 组件：useabletargeteditem（铃） | 目标 prefab 固定 `beefalo`，`SetInventoryDisable(true)` 提供「停止使用」 | 主模拟；客户端只负责动作可见性（`beefalo_targeter` tag） | [[reference/components/useabletargeteditem#关键接口]]；[接线](../../../raw/current/scripts/prefabs/beef_bell.lua#L351-L355) |
| 组件：inventoryitem（铃） | 拾取回调处理第二只铃；`ChangeImageName` 切 `_linked` | 两端；物品图按皮肤名替换 | [[reference/components/inventoryitem#关键接口]]；[接线](../../../raw/current/scripts/prefabs/beef_bell.lua#L128-L149) |
| 组件：migrationpetowner（铃） | `SetPetFn(GetAliveBeefalo)`，把活牛交给迁移收集 | 主模拟；死牛返回 nil | [[reference/components/migrationpetowner#典型接入]]；[接线](../../../raw/current/scripts/prefabs/beef_bell.lua#L360-L361) |
| 组件：rechargeable（阴郁铃） | 复活后 `Discharge(15 天)`；`oncooldown` tag | 主模拟；存档保存未充满的 `chargetime`／`charge` | [[reference/components/rechargeable#关键接口]]；[接线](../../../raw/current/scripts/prefabs/beef_bell.lua#L416-L418) |
| 组件：writeable（牛） | 绑定时 `BeginWriting` 让玩家起名；解绑 `RemoveName` | 主模拟；名字存档在牛的 `named`／`writeable` | [[reference/components/named#关键接口]]；[牛侧](../../../raw/current/scripts/prefabs/beefalo.lua#L1273-L1275) |
| SG／Brain：`SGBeefalo`／`beefalobrain` | 牛的跟随、保尸、复活状态与 buddy 跟随距离 | 仅主模拟副本 | [[reference/prefabs/beefalo#驯化骑乘牛铃与鞍入口]]；[brain](../../../raw/current/scripts/brains/beefalobrain.lua#L217-L229) |
| 关联 Prefab：`beefalo_reviving_lightning_fx`／`beef_bell_shadow_cursefx` | 复活雷击 FX 由 SG 生成；诅咒 FX 由 debuff 生成 | 都是 FX，无玩法组件 | [诅咒 FX 注册](../../../raw/current/scripts/fx.lua#L3177-L3183)；复活 FX 见 [[reference/prefabs/beefalo]] |

## 典型接入

### 让自定义物品复用牛铃的绑定协议

- 前提与选择：目标仍是原版 `beefalo`，可直接调用它的 `SetBeefBellOwner`；绑定会让牛 `persists=false`、`rideable:SetShouldSave(false)`，所以**必须同时**接 `OnSave`／`OnLoad` 把牛的 save record 嵌进铃、并用 `SetOnStopUseFn` 在停止使用时解绑，否则重载会丢牛、停止使用也不会解绑。`migrationpetowner` 只负责跨世界迁移查询，不替代存档；示例包装已有 `OnSave` 时会把其返回的额外实体引用列表原样回传，`OnLoad` 包装器也接收并转交 `newents`。示例未复刻原版「执行者已有另一只带牛铃」的顶替检查。
- 生效与撤销：`OnSave` 存 `beef_record`，`OnLoad` 用 `SpawnSaveRecord` 生成后 `StartUsingItem` 补绑，保证重载只由铃恢复一头牛。停止使用走 `RemoveAllFollowers`，牛的 `stopfollowing` → `ClearBellOwner` 会恢复 `persists=true`／`rideable:SetShouldSave(true)` 并清名；`leader.onremovefollower` 让牛死亡时铃退回未使用状态。铃被移除时，`SetBeefBellOwner` 已挂上的 `onremove` 监听也会调 `ClearBellOwner`。
- 原版依据：见[使用与拒绝](#使用与拒绝)与[关系存续](#关系存续)；跨世界迁移语义见 [[reference/components/migrationpetowner#典型接入]]。

```lua
-- modmain.lua：自定义牛铃：绑定 + 物品内嵌牛存档 + 主动解除（仅服务端）
local function GetBeefalo(item)
    for follower, active in pairs(item.components.leader.followers) do
        if active then
            return follower
        end
    end
    return nil
end
local function GetAliveBeefalo(item)
    local beef = GetBeefalo(item)
    return beef ~= nil
        and beef.components.health ~= nil
        and not beef.components.health:IsDead()
        and beef
        or nil
end
local function StopUsing(item)
    -- RemoveAllFollowers 会推 stopfollowing，牛侧 ClearBellOwner 恢复独立存档
    item.components.leader:RemoveAllFollowers()
end
AddPrefabPostInit("my_bell", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    if inst.components.inspectable == nil then
        inst:AddComponent("inspectable")
    end
    if inst.components.inventoryitem == nil then
        inst:AddComponent("inventoryitem")
    end
    inst:AddComponent("leader")

    inst:AddComponent("migrationpetowner")
    inst.components.migrationpetowner:SetPetFn(GetAliveBeefalo)

    inst:AddComponent("useabletargeteditem")
    inst.components.useabletargeteditem:SetTargetPrefab("beefalo")
    inst.components.useabletargeteditem:SetInventoryDisable(true)
    inst.components.useabletargeteditem:SetOnUseFn(function(item, target, doer)
        if target.SetBeefBellOwner == nil then
            return false
        end
        if doer ~= nil and target.components.health ~= nil
            and target.components.health:IsDead() then
            return false
        end
        return target:SetBeefBellOwner(item, doer)
    end)
    inst.components.useabletargeteditem:SetOnStopUseFn(StopUsing)

    inst.components.leader.onremovefollower = function(item)
        item.components.useabletargeteditem:StopUsingItem()
    end
    local prev_on_save = inst.OnSave
    inst.OnSave = function(item, data)
        local refs = nil
        if prev_on_save ~= nil then
            refs = prev_on_save(item, data)
        end
        local beef = GetBeefalo(item)
        if beef ~= nil then
            data.beef_record = beef:GetSaveRecord()
        end
        return refs
    end
    local prev_on_load = inst.OnLoad
    inst.OnLoad = function(item, data, newents)
        if prev_on_load ~= nil then
            prev_on_load(item, data, newents)
        end
        if data == nil or data.beef_record == nil then
            return
        end
        local beef = GLOBAL.SpawnSaveRecord(data.beef_record)
        if beef ~= nil then
            item.components.useabletargeteditem:StartUsingItem(beef)
        end
    end
end)
```

- 调整与验证：`SetBeefBellOwner` 内部会读取目标的 `follower`／`rideable`／`burnable`／`knownlocations`／`writeable`／`domesticatable`（原版牛全都有）；换成自定义生物时要自己实现同名协议。示例未运行游戏。

## 常见陷阱与限制

- **误区：铃是召唤器或召回按钮。** 原版只有「对牛使用」这一条绑定入口，跟随由 `beefalobrain` 的距离节点和 follower 的离屏传送完成；绑定与跟随没有冷却、没有主动召回动作（15 天冷却只在阴郁铃复活）。[Brain](../../../raw/current/scripts/brains/beefalobrain.lua#L217-L229)
- **边界：幼牛不可绑。** `SetBeefBellOwner` 只在成年牛工厂定义；幼牛没有该方法，直接报 `BEEF_BELL_INVALID_TARGET`。[成年牛](../../../raw/current/scripts/prefabs/beefalo.lua#L1294-L1307)、[幼牛](../../../raw/current/scripts/prefabs/babybeefalo.lua#L162-L166)
- **边界：阴郁铃把解绑推迟到牛实体移除。** 普通铃直接响应牛的 `death`。阴郁铃绑定时撤下这条监听，充能时留下可复活的尸体；未保尸时，仍由牛的 `onremove` 回调解除绑定。[移除死亡监听](../../../raw/current/scripts/prefabs/beefalo.lua#L200-L214)、[保尸充能门](../../../raw/current/scripts/prefabs/beefalo.lua#L1055-L1063)、[实体移除回调](../../../raw/current/scripts/components/leader.lua#L189-L214)
- **边界：阴郁铃的复活依据持有者**。另一只阴郁铃的判定见[复活入口](#阴郁铃保尸复活与诅咒)。
- **边界：`HasBeefalo` 统计的是 follower 表，不是活牛。** 阴郁铃拴着死牛时，这只铃仍会被 `GetOtherPlayerLinkedBell` 算作「已有」，拦下另一只铃的使用与拾取顶替。[IsLinkedBell](../../../raw/current/scripts/prefabs/beef_bell.lua#L69-L79)
- **边界：绑定即开始命名。** 若取消命名，绑定仍然成立；解绑时 `RemoveName` 会清空牛名，与「起过名」无关。[清名](../../../raw/current/scripts/prefabs/beefalo.lua#L168-L190)

## 验证记录

- 整页基线为 Steam build 26797476。本次在同版局部核验普通铃皮肤的注册、宿主、绑定顺序与换图。页内同时保留绑定、跟随、存档与迁移的共用流程，以及阴郁铃保尸复活到诅咒重入、脱离和重载的完整结算路径。原有绑牛和跟随证据按双版本比对复用。
- 未覆盖皮肤实际显示与换肤交互、幼牛与铃的实机交互、多人拾铃顺序、船面／洞穴离开顺序、骑乘复活和专服浮动表现。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

## 相关链接

- 宿主与驯化／骑乘数值：[[reference/prefabs/beefalo]]
- 鞍具与骑乘接口：[[reference/prefabs/saddles]]
- 绑定组件：[[reference/components/follower]]、[[reference/components/leader]]、[[reference/components/useabletargeteditem]]
- 迁移与存档：[[reference/components/migrationpetowner]]、[[reference/components/worldmigrator]]、[[reference/components/inventoryitem]]
- 返回 [[index/reference/prefabs/capture-and-companions-index|捕获、养殖与伙伴物品（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]。
