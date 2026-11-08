---
title: "极地熊獾桶（beargerfur_sack）"
created: "2026-11-16"
updated: "2026-11-29"
type: prefab
summary: "熊皮配方换来的 6 格随身容器：只收 preparedfood（另留模组钩子标签），桶内 preserver 把容器基础倍率设为 0.05；不在任何库存里（地面态）开桶时，动画末尾生成跟随 ground 符号的霜气 FX，关桶走两段退场。本页同时承载本批 portablestorage「在库存里打开」共用链。"
aliases: ["beargerfur_sack", "极地熊獾桶", "熊獾桶", "熊皮桶", "极地珍珠箱", "极地怒放桶", "熊獾背包", "beargerfursack_mystical", "beargerfursack_rose"]
tags: [prefab, item]
dst_build: "steam-buildid:26474873"
sources: ["prefabs/beargerfur_sack.lua", "containers.lua", "components/container.lua", "components/inventoryitem.lua", "components/inventory.lua", "components/preserver.lua", "components/perishable.lua", "components/hauntable.lua", "components/builder.lua", "actions.lua", "stategraphs/SGwilson.lua", "recipe.lua", "recipes.lua", "widgets/redux/craftingmenu_widget.lua", "tuning.lua", "standardcomponents.lua", "prefabskins.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 极地熊獾桶（beargerfur_sack）

## 快速判断

- 职责与适用：**可拾取的 6 格随身容器**（不是放置建筑）。收物只看 `preparedfood` 标签（另留一个原版未使用的 `beargerfur_sack_valid` 钩子），桶内挂 `preserver` 把腐败速率乘 0.05；放在地上开桶会在开桶动画末尾生成霜气层，关桶两段淡出。[工厂与组件](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L152-L209)、[布局与过滤](../../../raw/current/scripts/containers.lua#L1914-L1938)
- 优先使用：改保鲜 → 换 `preserver` 倍率或 `TUNING.BEARGERFUR_SACK_PRESERVER_RATE`（[调值](../../../raw/current/scripts/tuning.lua#L7968-L7968)）；改可收物 → `containers.params.beargerfur_sack.itemtestfn`；查霜气表现与退场 → [[reference/prefabs/beargerfur_sack_frost_fx]]；查"随身容器怎么在库存里打开"→ 本页[关键流程](#关键流程)。
- 重要副作用：开桶若发生在未持有状态，会延迟到开桶动画播完才生成霜气并排开桶循环声；关桶走 `Kill`（等帧＋`pst` 退场），收进库存或实体移除则直接 `Remove`（无淡出）。`droponopen = true` 还会影响自动入栏与"专用容器"判定（见[关键流程](#关键流程)）。
- 修改边界：霜气 FX 的动画与清理归既有 FX 页，本页只写宿主侧的生成点与条件；`preserver`／`perishable` 的通用语义归组件页。**本文件没有 deployable／workable／burnable／temperature 相关接线**（全文检索确认），因此不存在"放置产物、锤拆、点燃、保温"这四类行为。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `beargerfur_sack`（极地熊獾桶） | `fn`：Transform／AnimState／SoundEmitter／MiniMapEntity／Network → bank＝build `beargerfur_sack`、播 `closed`、`SetSymbolBloom("crystalbase")` 与两处符号光覆写、整体 `SetLightOverride(0.1)` → `MakeInventoryPhysics` → `MakeInventoryFloatable("small", 0.35, 1.15, nil, nil, {bank="beargerfur_sack", anim="closed"})` → **`portablestorage` 标签** → `SetPristine` → 主模拟：inspectable、container、preserver、inventoryitem、作祟 helper，`OnRemoveEntity` 清理霜气 | 6 格（2×3），`ui_icepack_2x3`、`type="chest"`；`droponopen = true`；`preserver` 倍率 `TUNING.BEARGERFUR_SACK_PRESERVER_RATE = 0.05`；无 burnable／workable／deployable。[组件段](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L190-L199)、[标签与预置](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L173-L183) |
| `beargerfur_sack_frost_fx` | `fxfn`：Transform／AnimState／Follower／Network；bank＝build `icebox_open_fx`；`pre`→`loop`；FinalOffset 3、缩放 0.7；标签 `FX`／`NOCLICK`／`NOBLOCK`；主模拟 `persists=false`，`Kill` 被替换成两段退场 | 纯表现、非网络持久实体；内部与退场细节归 [[reference/prefabs/beargerfur_sack_frost_fx]]，本页只写宿主生成点。[注册](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L251-L253)、[工厂](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L211-L248) |

`STRINGS.NAMES.BEARGERFUR_SACK` 对应“极地熊獾桶”。`beargerfur_sack_frost_fx` 无独立的 `STRINGS.NAMES` 键。[简中本体名](../../../raw/current/scripts/languages/chinese_s.po#L339305-L339307)

配方：`security_pulse_cage_full` 1＋`bearger_fur` 1＋`purebrilliance` 3＋`moonrocknugget` 5，`TECH.LUNARFORGING_TWO`、`nounlock = true`、`station_tag = "lunar_forge"`（[recipes.lua:857](../../../raw/current/scripts/recipes.lua#L857-L857)）。`nounlock` 表示这条配方**不进入"已解锁"集合**：`UnlockRecipe` 直接跳过它（不写 `builder.recipes`），制作成功后也走 `ActivateCurrentResearchMachine` 分支而不 `AddRecipe`——因此**每次制作都要重新满足 `TECH.LUNARFORGING_TWO` 的科技条件**，只能在月神熔炉旁做，并不存在"解锁一次之后就能在任何地方制作"（[UnlockRecipe](../../../raw/current/scripts/components/builder.lua#L463-L473)、[制作后分支](../../../raw/current/scripts/components/builder.lua#L1014-L1020)、[KnowsRecipe 的科技检查](../../../raw/current/scripts/components/builder.lua#L883-L895)）。`station_tag` 只用于制作菜单的站点筛选（[recipe.lua 注释](../../../raw/current/scripts/recipe.lua#L159-L159)、[菜单过滤](../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L199-L203)），既不是门禁也不是原型机归属；口径与 [[reference/prefabs/boss-materials]] 一致。

## 关键流程

### 便携容器在库存里怎么打开（本批共用链）

本批 `battlesong_container`／`elixir_container`／`tacklecontainer` 族／`slingshotammo_container` 与熊獾桶同属"带 `portablestorage` 标签的库存内可开容器"，链完全相同，其余三页只引用本节：

1. **打标签（双端）**：`portablestorage` 在 `SetPristine` 之前添加，客户端实例也带（[标签](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L177-L177)）。
2. **用物品开容器**：RUMMAGE 以物品为 `invobject`；玩家 SG 按 `invobject:HasTag("portablestorage")` 进 `start_pocket_rummage`（标签含 `keep_pocket_rummage`），已开着则转 `stop_pocket_rummage`（[状态选择](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1207-L1220)、[状态本体](../../../raw/current/scripts/stategraphs/SGwilson.lua#L24570-L24630)）。
3. **动作放行**：RUMMAGE 先查 `IsRestricted`（本桶无 `restrictedtag`，放行）、`CanOpen`（`openlimit`），再用 **`inventoryitem:GetGrandOwner()`（顶层持有者）** 决定"是否把容器从库存丢出"：`owner` 是玩家且容器带 `portablestorage` 时跳过掉落；`owner` 是坐骑且开启者正骑着它时按玩家标签判豁免；`owner` 是**非玩家的容器**时不豁免，要按容器类型分三支：①**普通容器**（`owner.components.container ~= nil` 且不是 `pocketdimension_container`，如世界箱）——只有它正被操作者本人打开（`IsOpenedBy(act.doer)`）才 `DropItem` 把桶丢到地上，否则**静默失败**；②**`pocketdimension_container`**（口袋维度类，注册如 `shadow_container`／`rabbitkinghorn_container`）——走独立分支 `DropItemAt`，**不检查 `IsOpenedBy`**，落点取 `act.doer.components.inventory:GetOpenContainerProxyFor(owner)`（没有 proxy 就用操作者位置）；③其余非玩家持有者（如没有 `container` 的实体）落到 `else` 静默失败，而 `owner` 为 nil（桶在地上）时整个丢出分支根本不会进（`if owner and …` 为假）。成功丢出会清除桶的直接 owner。动作的局部 `owner` 保留丢出前取到的顶层持有者，继续用于末尾判定：`ismount` 或 `owner == act.doer` 成立就跳过视线检查，否则必须通过 `CanEntitySeeTarget(act.doer, proxy or targ)`。普通世界箱、口袋维度容器和地面态都走这项检查；看不见时动作返回 true，容器未打开（[分支](../../../raw/current/scripts/actions.lua#L1103-L1134)、[GrandOwner](../../../raw/current/scripts/components/inventoryitem.lua#L501-L506)）。
4. **开着时不让它自己关**：容器主模拟每帧用**同一个顶层持有者**判断，分特例与非特例两支：①**特例**（`owner == opener`、`owner == opener 的坐骑`，或桶就是开启者骑着的坐骑 `ismount`）：要求 SG 带 `keep_pocket_rummage`，关闭时向玩家推 `ms_closeportablestorage`；②**非特例**（地面 nil、世界箱的箱子，或其他持有者）：开启者若骑着**别的**坐骑（`mount` 非空）就**立即关**，否则离开 `CONTAINER_AUTOCLOSE_DISTANCE` 或不可见才关——这一支只 `Close`，**不推** `ms_closeportablestorage`（[OnUpdate](../../../raw/current/scripts/components/container.lua#L1059-L1084)、[玩家侧收尾](../../../raw/current/scripts/stategraphs/SGwilson.lua#L2539-L2543)）。
5. **`droponopen` 的另两处作用**：阻止"收到物品时自动打开容器"（[inventory](../../../raw/current/scripts/components/inventory.lua#L1114-L1114)），并把该容器排除在"未打开也算专用容器"的候选之外（[筛选](../../../raw/current/scripts/components/inventory.lua#L1469-L1478)、[容器侧同名判定](../../../raw/current/scripts/components/container.lua#L789-L798)）。

**两态对照（顶层持有者 vs 直接持有者）**：`GetGrandOwner()` 逐层上溯到"不再被持有"的那一层，`IsHeld()` 只看直接 owner；两条判定在同一次开桶里各管一段。

| 判定 | 桶在玩家背包（直接 owner＝背包，顶层＝玩家） | 桶在世界箱子（直接 owner＝箱子，顶层也是箱子——箱子没有 inventoryitem，链条止于此） |
|---|---|---|
| 持有判定 | `IsHeld()` 为真 → 开桶只起音、**不生霜气** | 仍为真（直接 owner 是箱子）→ 同样不生霜气；但若动作把桶丢出箱子，丢出后 owner 变 nil，随后开桶会走延迟生霜气分支 |
| 动作豁免 | 顶层是玩家＋`portablestorage` → 跳过"丢出再开"；且 `owner == doer` 令视线检查短路，黑暗里也能开 | 顶层是箱子（非玩家）→ **不豁免**：只有箱子正被**操作者本人**打开（`IsOpenedBy(doer)`）才把桶丢到地上再开；箱子未开则静默失败。该态 `owner ≠ doer`，还须过 `CanEntitySeeTarget`，黑暗／遮挡同样静默失败 |
| 自关条件 | 顶层＝开启者（或开启者的坐骑）→ 需 `keep_pocket_rummage`；关闭时推 `ms_closeportablestorage` | 顶层＝箱子 ≠ 开启者 → 非特例分支：开启者骑着别的坐骑则**立即关**，否则按距离／视线；只 `Close`，不推事件 |

霜气只在桶**没有任何直接 owner**（被丢在地上）时生成。可达性注：桶处在别的容器槽里时实体已不在场景，RUMMAGE 目标通常选不到——"世界箱"列用于对照取值差异，不是常见可玩路径。

### 开桶：声音、库存图与霜气的生成点

| 环节 | 行为与条件 | 证据 |
|---|---|---|
| 开桶（地面态） | `OnOpen`：播 `open`；库存图改成 `(GetSkinName() or "beargerfur_sack").."_open"`；取消旧任务后，若 `not inventoryitem:IsHeld()` 则按"当前动画剩余时长"排 `ToggleFrostFX(inst, true)`，并在 5 帧后于**持有者或自身**身上起开桶循环声 | [OnOpen](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L75-L97) |
| 开桶（持有态） | `IsHeld()` 为真（**直接** owner 非 nil：背包、箱子或其他容器都算）时只立即起开桶音、**不生霜气**。玩家从背包打开走这一支：顶层持有者是玩家 → "丢出再开"被 `portablestorage` 豁免，直接 owner 仍是背包；桶在世界箱里时直接 owner 是箱子、顶层也是箱子（非玩家），同样不生霜气——但此时动作不豁免：只有箱子正被**操作者本人**打开才把桶丢到地上再开（丢出后 owner 变 nil，随即走地面态分支），箱子没打开则静默失败；该态也不享受背包的视线短路，黑暗／遮挡下同样打不开。只有桶**没有任何直接 owner**（丢在地上）时才走延迟生霜气的分支 | [动作豁免](../../../raw/current/scripts/actions.lua#L1104-L1109)、[IsHeld](../../../raw/current/scripts/components/inventoryitem.lua#L462-L464)、[分支](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L89-L96) |
| 霜气生成 | `ToggleFrostFX(start)`：`SpawnPrefab("beargerfur_sack_frost_fx")` → `SetParent(桶)` → `FollowSymbol(桶.GUID, "ground", -25, -15, 0)`；函数开头会取消未触发的延迟任务，重复开桶不叠加 | [ToggleFrostFX](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L32-L52) |
| 关桶 | `OnClose`：取消开桶音任务、停循环声、库存图回到皮肤名（无皮肤则清空）；未持有播 `close`→`closed`，持有只播 `closed`；最后 `ToggleFrostFX(inst, false)` 走 `Kill`（等当前动画播完 → 播 `pst` → 再 `Remove`） | [OnClose](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L99-L120)、[两段退场](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L136-L146) |
| 强制清理 | 被收进库存 `OnPutInInventory`、实体移除 `OnRemoveEntity`：`ToggleFrostFX(false, true)` **直接 Remove**（无 `pst` 淡出），随后关容器／停循环声 | [入库](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L122-L127)、[移除](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L129-L132) |

### 保鲜接线

- 桶挂 `preserver`，只设 `SetPerishRateMultiplier(TUNING.BEARGERFUR_SACK_PRESERVER_RATE)`＝0.05（[挂载](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L198-L199)、[倍率](../../../raw/current/scripts/tuning.lua#L7968-L7968)）。组件侧该字段就是"腐败速率乘数"，默认 1（[preserver](../../../raw/current/scripts/components/preserver.lua#L8-L14)）。
- 消费端：`perishable` 更新时若 `owner.components.preserver` 存在，先取它的倍率作为容器基础倍率；同一条 else 链里依次还有 `fridge`、`foodpreserver`、`cage` 分支，preserver 命中后不再往下评估（本桶没有 `fridge` 与 `foodpreserver` 标签，命中的是 preserver 分支；`cage` 分支同在链里，但本桶不是 `cage` 容器）（[分支](../../../raw/current/scripts/components/perishable.lua#L78-L91)）。因此 `0.05` 是**容器的基础倍率**：桶内物品（不论是否带 `frozen`，只要下面的覆盖条件没齐）都按 0.05 起算，之后才乘环境与湿润等修正（湿润 ×1.3、非冻结冬季 ×0.75、过热 ×1.25）。两条旁支要分清：①**三个条件同时成立**（环境温度 <0、物品带 `frozen`、未开 `frozenfiremult`）时，`modifier` 被**直接赋值**为 `TUNING.PERISH_COLD_FROZEN_MULT`（0），容器倍率被覆盖；带 `frozen` 但温度 ≥0（或已开 `frozenfiremult`）时仍按 0.05 乘算。②酸雨的 `additional_decay` 只在**无 owner**（物品落地）且满足暴露条件的分支里产生，桶内（有 owner）根本不走那条分支。本页不重算整条链（见 [[reference/components/perishable]]）。

### 存档与清理

- 内容物由 container 组件 `OnSave`／`OnLoad` 保存与重建；桶自身没有额外的 `OnSave`（对照：`battlesong_container` 会额外记 `burnt`，本桶不可燃所以不需要）。
- 霜气 `persists = false`，开桶任务与循环声引用都不进存档；读档后桶是关闭态、容器重新 `GiveItem` 内容，霜气不会自动恢复（按代码推断，未运行验证）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：container | `WidgetSetup("beargerfur_sack")` 取 6 格与 `itemtestfn`；`droponopen = true`；`onopenfn`／`onclosefn` 接动画与霜气 | 仅主模拟持有；客户端用 `replica.container` | [[reference/components/container]]；[装配](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L190-L196) |
| 组件：preserver | 容器**基础倍率** 0.05，由 `perishable` 按 owner 读取；**三个条件同时成立**（环境温度 <0、物品带 `frozen`、未开 `frozenfiremult`）时 `modifier` 被直接赋值覆盖（`PERISH_COLD_FROZEN_MULT`＝0） | 主模拟；任一条件不满足都仍按 0.05 起算（带 `frozen` 但温度 ≥0 也一样） | [[reference/components/preserver]]；[挂载](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L198-L199) |
| 组件：perishable（消费端） | 读 `owner.components.preserver:GetPerishRateMultiplier`；本桶没有 `foodpreserver` 标签，标签分支不会命中 | 服务端逐 tick | [[reference/components/perishable]]；[分支](../../../raw/current/scripts/components/perishable.lua#L79-L80) |
| 组件：inventoryitem | 可拾取、可入栏；`SetOnPutInInventoryFn` 在入栏时清霜气并关盖；未设 `cangoincontainer = false` | 主模拟；默认值见组件 | [[reference/components/inventoryitem]]；[入栏回调](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L201-L202) |
| 组件：hauntable | `MakeHauntableLaunchAndDropFirstItem`——作祟只弹飞，掉物分支在 helper 内被注释 | 主模拟 | [[reference/components/hauntable]]；[helper](../../../raw/current/scripts/standardcomponents.lua#L1486-L1526) |
| 组件：floater | `MakeInventoryFloatable("small", 0.35, 1.15, …, swap_data)`；换 `{bank="beargerfur_sack", anim="closed"}` | 双端公共段 | [[reference/components/floater]]（若缺页见 [helper](../../../raw/current/scripts/standardcomponents.lua#L1772-L1791)） |
| 关联 Prefab：`beargerfur_sack_frost_fx` | 本文件内生成点只有 `ToggleFrostFX` 一处（`SpawnPrefab`）；父挂桶体、跟随 `ground` 符号；退场 `Kill` 或 `Remove` | 主模拟生成，客户端按 Prefab 复制 | [[reference/prefabs/beargerfur_sack_frost_fx]]；[生成](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L38-L41) |
| 资源 | 本体 `anim/beargerfur_sack.zip`、界面 `anim/ui_icepack_2x3.zip`、库存图 `beargerfur_sack_open`、小地图 `beargerfur_sack.png`；FX 复用 `anim/icebox_open_fx.zip` | 静态声明；未验证压缩包内容 | [本体资源](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L1-L11)、[FX 资源](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L8-L11) |

### 皮肤与开关桶表现

`beargerfursack_mystical`（极地珍珠箱）与 `beargerfursack_rose`（极地怒放桶）都以带下划线的 `beargerfur_sack` 为基底。共用回调更新本体 build、库存图及漂浮动画。打开时库存图拼接 `_open` 后缀，关闭时传入皮肤名，无皮肤时传入 `nil` 恢复默认图名。[清单](../../../raw/current/scripts/prefabskins.lua#L210-L214)、[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L1750-L1769)、[回调](../../../raw/current/scripts/prefabskin.lua#L1024-L1034)、[基本回调](../../../raw/current/scripts/prefabskin.lua#L106-L142)、[开关桶](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L75-L120)、[简中键](../../../raw/current/scripts/languages/chinese_s.po#L391580-L391587)

两项登记都未提供 `skin_sound`，共用回调中的 `AddSkinSounds` 因此取不到这两项专用声音数据。开关桶由宿主回调播放 `inst._sounds`，并略过通用容器界面音效。霜气也沿用宿主的地面态延迟生成条件。[声音数据读取](../../../raw/current/scripts/prefabskin.lua#L20-L35)、[声音表注册](../../../raw/current/scripts/prefabskin.lua#L4142-L4144)、[宿主声音](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L20-L24)、[回调](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L63-L120)、[组件挂载](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L185-L196)

## 典型接入

### 调整桶内腐败速率或复制这套"6 格熟食桶"

- 前提与选择：只想改强度 → `AddPrefabPostInit` 改 `preserver` 倍率（比改全局 TUNING 影响面小）；想新造一只同规格桶 → 在 `containers.params` 注册新键并在主模拟 `WidgetSetup`，布局与过滤复制自本桶。组件通用接入见 [[reference/components/container]]。
- 生效与撤销：`preserver` 只在主模拟，postinit 在每次构造（含读档重建）执行，所以倍率对新构造实例持续生效；已经在世界里的旧实例不会就地更新。倍率是无单位乘数，1＝原速、0.05＝二十分之一。
- 原版依据：倍率字段与读取方式见 [preserver](../../../raw/current/scripts/components/preserver.lua#L8-L14)，消费分支见 [perishable](../../../raw/current/scripts/components/perishable.lua#L79-L80)。

```lua
-- modmain.lua：把熊獾桶的腐败速率再减半（0.05 -> 0.025）
AddPrefabPostInit("beargerfur_sack", function(inst)
    if GLOBAL.TheWorld == nil or not GLOBAL.TheWorld.ismastersim then
        return -- preserver 只在服务端
    end
    if inst.components.preserver ~= nil then
        inst.components.preserver:SetPerishRateMultiplier(0.025)
    end
end)
```

- 调整与验证：0.025 仍只是容器基础倍率，之后还要乘环境与湿润等修正。分三种情形看：①**在桶内设 0**——有 owner 时不产生 `additional_decay`，后续修正都是乘法，`dt * modifier` 恒为 0，确实停腐（指直接放在桶里；再套一层容器时 owner 变成内层容器，读到的是内层的 preserver）；②**取出落地且暴露于酸雨**——走无 owner 分支，`modifier` 先被置为 `PERISH_GROUND_MULT`（1.5），另有 `additional_decay` 单独扣减，容器倍率此时已无关，设 0 也拦不住；③**带 `frozen` 但覆盖条件未齐**（如温度 ≥0，或开了 `frozenfiremult`）——仍按 0.05 乘算，只有三条同时满足时才被直接赋值 0 覆盖。示例仅做语法检查，未在游戏内运行。

## 常见陷阱与限制

- **误区：熊獾桶能保温**。`beargerfur_sack.lua` 全文没有 heater／cooler／temperature 相关接线（字面检索），`preserver` 只影响 `perishable` 的腐败速率；桶内物品照样按环境温度变化。
- **误区：它是放置建筑、可锤拆、可点燃**。文件内无 deployable／workable／burnable／placer；它始终是 inventoryitem——只能丢在地上或放进别的容器。**"地面态/放置态"在本页专指 `inventoryitem.owner == nil`**（不在任何库存或容器里），不是"放下变成建筑"。
- **边界：霜气只在未持有状态的开桶动作里生成**。手拿／装在背包里时 `IsHeld()` 为真，`OnOpen` 只起开桶音；霜气的生成还额外等"当前开桶动画播完"（延迟任务），所以短促开合可能看不到完整冷气。
- **边界：`beargerfur_sack_valid` 在原版没有任何添加者**。全 `scripts/` 字面检索该标签只命中 `containers.lua` 的 `itemtestfn` 一处，没有 prefab 给它上标签；**原版可收集合实际只由 `preparedfood` 决定**，该标签是留给模组的扩展钩子（给它打标签的物品就能进桶，但仍要过 `CanTakeItemInSlot` 的其它检查）。
- **边界：`droponopen` 不是"打开就掉内容"**。它管的是"开桶时是否把桶本身从库存丢出"（玩家＋`portablestorage` 时豁免）以及"未打开是否算专用容器"；内容物只有在显式 `DropEverything` 时才散落，本文件没有这种调用。
- **边界：开桶有单独的库存图名**。自定义皮肤要提供对应的 `*_open` 库存图。无皮肤时，开桶使用 `beargerfur_sack_open`，关桶恢复默认图名。[开桶取名](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L75-L78)、[关桶取名](../../../raw/current/scripts/prefabs/beargerfur_sack.lua#L99-L106)

## 验证记录

- 整页核验基线为 Steam buildid 26474873。2026-11-29 用 26797476 定向核验两款皮肤的注册、实际基底、清单、简中名称，以及开关桶的库存图、声音与霜气接线。
- 源码审阅：2026-11-16，steam-buildid:26474873。实读 `prefabs/beargerfur_sack.lua`（253 行）全文；核验 `containers.lua` 的 6 格布局与 `itemtestfn`、`container.lua` 的 WidgetSetup／OnUpdate／专用容器判定、`actions.lua` 的 RUMMAGE 掉落／豁免分支（L1104-L1109）、`builder.lua` 的 `UnlockRecipe`／`nounlock`／`KnowsRecipe` 段、`SGwilson` 的 pocket_rummage 状态、`preserver`／`perishable` 的倍率链、`tuning.lua` 的 0.05、`recipes.lua` 的月神熔炉配方、两款皮肤的登记与 init、`chinese_s.po` 三个名称键；并对本文件做 deployable／workable／burnable／temperature／perishable 字面检索以支撑否定断言。
- 未覆盖：霜气 FX 内部（归专页）、`perishable` 环境修正的完整公式（归组件页）、皮肤贴图与声音资源内容、读档后霜气不恢复的运行验证。
- 游戏运行：未运行；`validation` 保持 `source-reviewed`。

## 相关链接

- [[reference/prefabs/beargerfur_sack_frost_fx]]（霜气 FX 本体，含 `icebox_open_fx` 独占复用与两段退场）
- [[reference/prefabs/boss-materials]]（`bearger_fur` 的获取与消耗侧）
- [[reference/components/container]]、[[reference/components/preserver]]、[[reference/components/perishable]]、[[reference/components/inventoryitem]]
- [[index/reference/prefabs/storage-heavy-index|背包收纳与重物搬运]]
- 返回 [[index/reference/prefabs/containers-documents-decor-index|容器、图纸与室内摆件（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]
