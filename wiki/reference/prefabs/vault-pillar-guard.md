---
title: "远古戍卫塔与部署套装（vault_pillar_guard 族）"
created: 2026-11-19
updated: "2026-12-20"
type: prefab
summary: "戍卫塔套装在圣殿锻台制作，部署落点须通过基址配方检查且位于圣殿虚室之外。基址由完工动画的结束事件替换成休眠塔，满料基址读档只恢复施工料和外观。说明玩家塔的唤醒、试炼守卫的掉落及分形态锤毁返料。"
aliases: ["vault_pillar_guard", "vault_pillar_guard_dormant", "vault_pillar_guard_constr", "vault_pillar_guard_constr_plans", "vault_pillar_guard_constr_plans_placer", "远古戍卫塔", "远古之塔", "戍卫塔", "戍卫塔套装", "戍卫塔基址", "戍卫塔激活"]
tags: [prefab, item, building, creature, recipe, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/vault_pillar_guard.lua", "prefabs/vault_key_trial.lua", "prefabs/vault_key_activator.lua", "prefabs/security_pulse_cage.lua", "prefabs/archive_props.lua", "prefabutil.lua", "mainfunctions.lua", "recipes.lua", "recipe.lua", "constants.lua", "tuning.lua", "components/builder.lua", "components/map.lua", "components/deployable.lua", "components/inventoryitem_replica.lua", "components/constructionsite.lua", "components/constructionsite_replica.lua", "components/entitytracker.lua", "components/lootdropper.lua", "brains/archive_securitypulsebrain.lua", "brains/vault_pillar_guardbrain.lua", "stategraphs/SGvault_pillar_guard.lua", "standardcomponents.lua", "entityscript.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: complex
---

# 远古戍卫塔与部署套装（vault_pillar_guard 族）

## 快速判断

- 职责与适用：本族覆盖库存套装、放置预览、施工基址、休眠塔、可行动的戍卫塔。玩家路线是「套装 → 基址 → 施工完成的休眠塔 → 玩家阵营戍卫塔」，圣殿试炼另有「布局生成休眠塔 → 远古戍卫塔」路线。[注册](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L955-L971)、[完工替换](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L850-L860)、[试炼激活](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L198-L210)
- 优先使用：[从套装到休眠塔](#从套装到休眠塔)定位配方、部署和施工回调。[唤醒与活动态](#唤醒与活动态)定位满火花柜、脉冲附体和试炼激活。
- 重要副作用：满料基址读档仍先恢复为基址，替换由指定完工动画的结束事件触发。锤毁基址会取回套装所用零件和实际投入的施工材料。完工后锤毁休眠塔，施工材料改从该形态的返料配方按比例结算。[读档边界](#从套装到休眠塔)、[锤毁回调](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L691-L702)、[形态对应返料表](../../../raw/current/scripts/recipes.lua#L1576-L1577)
- 修改边界：塔侧存读 `crafted` 以恢复玩家建造态，试炼控制器依跟踪的 `guardN` 在读档后重接 `inst.trial`、事件、标签和暗影倍率。[休眠存读](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L739-L751)、[活动态存读](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L468-L507)、[试炼重接](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L339-L354)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
| --- | --- | --- |
| `vault_pillar_guard_constr_plans` | `MakeDeployableKitItem` → 库存物、`med` 浮力、石质拾音 → 主模拟 `DEPLOYMODE.CUSTOM` | **戍卫塔套装**。有效部署生成 `vault_pillar_guard_constr`。[工厂参数](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L971-L996)、[默认部署](../../../raw/current/scripts/prefabutil.lua#L67-L73) |
| `vault_pillar_guard_constr_plans_placer` | `MakePlacer` → 本地预览，启用米格吸附，隐藏 `moss` | `pillar_idle` 外观与定位辅助，独立预览注册。[预览参数](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L958-L970)、[预览工厂](../../../raw/current/scripts/prefabutil.lua#L1-L33) |
| `vault_pillar_guard_constr` | `constrfn` → 联网结构、障碍物与施工标签 → 主模拟接工地、锤击、建造及动画事件 | **戍卫塔基址**。用 `vault_pillar_guard_kit` 覆盖工地罩布符号，施工后替换成休眠塔。[构造](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L895-L948) |
| `vault_pillar_guard_dormant` | `dormantfn` → 联网障碍物、地图图标与显示名分支 → 主模拟接激活、`MakeCrafted`、存读 | 试炼布局的休眠实体名称是**远古之塔**，玩家建成后显示为**戍卫塔**。`MakeCrafted` 增加 `structure`、去苔并启用锤拆。[命名与构造](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L753-L801)、[施工完成侧设置](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L713-L736) |
| `vault_pillar_guard` | `fn` → 联网活动实体、碎屑及音乐同步 → 主模拟接移动、战斗和 StateGraph／Brain | 默认名**远古戍卫塔**。`MakeCrafted` 转入玩家阵营后显示**戍卫塔**，且移除 `healthtrigger` 并开启旋转、快速跳击门槛。[玩家态设置](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L468-L480)、[显示名](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L510-L512)、[战斗构造](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L574-L639) |

简中采用 `STRINGS.NAMES.VAULT_PILLAR_GUARD`、`_CONSTR`、`_CONSTR_PLANS`、`_CRAFTED`、`_DORMANT`。两种 `MakeCrafted` 路径中 `displaynamefn` 以 `VAULT_PILLAR_GUARD_CRAFTED` 读名，`inspectable` 的覆写键单独设置。[译文](../../../raw/current/scripts/languages/chinese_s.po#L354060-L354082)、[名称入口](../../../raw/current/scripts/entityscript.lua#L687-L688)、[休眠塔显示名](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L753-L755)、[活动态显示名](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L510-L512)

## 从套装到休眠塔

1. **制作。** 套装用戍卫塔核心 `piece_1` ×1、火花插槽 `piece_2` ×1、曲柄关节器 `piece_3` ×2，`TECH.VAULT_REFINE_ONE`、`nounlock = true`。原版 [[reference/prefabs/vault_refiner_pedestal#锻台科技与制作|取钥石后出现的圣殿锻台]] 在显现后启用 `prototyper` 标签，提供 `VAULT_REFINE = 1`。零件获取归 [[reference/prefabs/vault-relics#零件族vaultpillarguardpieceslua工厂-makegolempiece|圣殿遗物与戍卫塔零件]]。[配方](../../../raw/current/scripts/recipes.lua#L1091)、[锻台树接线](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L430-L437)、[技术等级](../../../raw/current/scripts/tuning.lua#L1474-L1476)、[锻台启用](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L379-L387)、[配方学习条件](../../../raw/current/scripts/components/builder.lua#L463-L472)
2. **部署门禁。** `CUSTOM` 从 `AllRecipes["vault_pillar_guard_constr"]` 取得**基址的拆解配方**作放置参数。`Map:CanDeployRecipeAtPoint` 核对地面、配方 `testfn`、间距，`NoBoats_testfn` 排除平台。其后由套装追加 `not IsPointInVaultRoom`，该查询检查 `VIRTUALROOMSETS.VAULT`，大厅 `LOBBYVAULT` 是另一查询。客户端库存副本和主模拟部署组件均调用包上的 `_custom_candeploy_fn`。[套装自定义判定](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L988-L996)、[位置检查](../../../raw/current/scripts/components/map.lua#L624-L642)、[平台条件](../../../raw/current/scripts/recipes.lua#L88-L90)、[拆解配方关联](../../../raw/current/scripts/recipes.lua#L1576)、[房间集合](../../../raw/current/scripts/components/map.lua#L1565-L1572)、[客户端](../../../raw/current/scripts/components/inventoryitem_replica.lua#L347-L352)、[主模拟](../../../raw/current/scripts/components/deployable.lua#L123-L128)
3. **提交施工料与动画。** 基址配 `construction_container`，`CONSTRUCTION_PLANS` 另需铥矿、月岩、石砖各 8。进度按已收数量／所需总量计算，`0.3` 与 `0.6` 分配三档铺布。醒着时已收到全部材料的基址仍须进入 `construction_large_to_off` 并收到其 `animover`，回调重查 `IsComplete()` 后调用 `ReplacePrefab`，在原坐标生成休眠塔并运行 `MakeCrafted()`。[施工材料](../../../raw/current/scripts/recipes.lua#L1563)、[进度](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L808-L827)、[提交与动画](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L835-L880)、[组件完工检查](../../../raw/current/scripts/components/constructionsite.lua#L203-L209)、[替换位置](../../../raw/current/scripts/mainfunctions.lua#L439-L447)
4. **存档。** 存下的实体仍是基址时，先由 `constructionsite.OnLoad` 恢复材料槽，随后本体 `OnLoad` 更新外观。满料基址新载入时播放 `construction_large`，并以 `总帧数 - 2` 设帧，未接续 `construction_large_to_off`。已完成替换的休眠塔则按自身 `crafted` 标记恢复 `MakeCrafted` 接线。[组件先于本体读档](../../../raw/current/scripts/entityscript.lua#L2000-L2021)、[施工料存读](../../../raw/current/scripts/components/constructionsite.lua#L222-L246)、[基址读档](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L891-L893)、[满料外观](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L817-L827)、[休眠标记](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L743-L751)

## 唤醒与活动态

| 路线 | 门禁与结果 | 证据 |
| --- | --- | --- |
| 玩家建造的休眠塔遇脉冲 | `MakeCrafted` 在圣殿虚室之外接上 `security_powerpoint` 和 `possess`。脉冲 Brain 搜寻接近目标时检查塔设的 `pulse_findrange = 6`，有领队时跳过带 `health` 的候选，休眠塔未挂该组件。主模拟定时任务另在 0.2 距离内先找附体目标，找到即向其发 `possess`，此分支早于领队处理。塔收到事件后先对带 `power_point` 的脉冲调用 `Despawn`，再调用 `ActivatePillarGuard()`。 | [休眠塔接线](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L705-L728)、[休眠塔构造](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L787-L801)、[Brain 候选检查](../../../raw/current/scripts/brains/archive_securitypulsebrain.lua#L118-L138)、[附体范围](../../../raw/current/scripts/prefabs/archive_props.lua#L424-L427)、[定时任务](../../../raw/current/scripts/prefabs/archive_props.lua#L611-L629)、[附体与领队分支](../../../raw/current/scripts/prefabs/archive_props.lua#L499-L532) |
| 对休眠塔使用满火花柜 | [[reference/prefabs/security-pulse-cage#满柜定靶使用|满火花柜]] 定靶条件要求休眠塔 `IsCrafted()`。执行时另查圣殿虚室，室内返回 `PILLARGUARD_INVAULT`。室外在塔处播脉冲消散，直接激活塔并换回空柜。 | [候选](../../../raw/current/scripts/prefabs/security_pulse_cage.lua#L126-L132)、[执行及回收](../../../raw/current/scripts/prefabs/security_pulse_cage.lua#L166-L193) |
| 试炼控制器激活 | 试炼布局放 4 座休眠塔，`CheckAllPillars` 逐座带 `trial` 参数替换。控制器以 `guard1`–`guard4` 登记守卫，再调用 `TrackGuard`，为守卫接入试炼身份、事件和伤害类型倍率。非试炼的玩家建造版替换后执行 `MakeCrafted`，增加 `player_aligned`、移除 `hostile`／`noepicmusic` 标签、去苔、关闭当时的音乐并移除血量阶段组件。 | [布局](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L310-L318)、[试炼登记](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L178-L210)、[激活区分](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L669-L687)、[玩家态](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L468-L480) |

活动态用 `SGvault_pillar_guard` 与 `vault_pillar_guardbrain`。无目标、无 `trial` 时，主动搜寻可战斗、正把玩家作为战斗目标的邻近目标，并排除玩家标签。受击也有独立换目标分支。Brain 对非试炼态以 `knownlocations.spawnpoint` 为追击上限的参考点。[主动搜索与受击](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L242-L308)、[受击末支](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L333-L346)、[Brain 追击范围](../../../raw/current/scripts/brains/vault_pillar_guardbrain.lua#L160-L168)、[默认出生点](../../../raw/current/scripts/brains/vault_pillar_guardbrain.lua#L276-L277)

塔本体的 `OnSave` 写入 `crafted`。`OnLoad` 先据此恢复玩家态，再对仍带 `healthtrigger` 的个体按已存血量复算阶段。试炼另由控制器的 `entitytracker` 保存跟踪名称和 GUID。读档后处理先按有效 GUID 恢复跟踪项，控制器再取 `guard1`–`guard4` 中实际恢复的守卫重跑 `TrackGuard`，补回 `trial`、`vault_key_trial_guardian`、受击／丢目标／死亡监听和暗影伤害加成／抗性。[塔本体存读](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L487-L507)、[跟踪存读](../../../raw/current/scripts/components/entitytracker.lua#L39-L64)、[后处理顺序](../../../raw/current/scripts/entityscript.lua#L1972-L1984)、[控制器回接](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L339-L354)、[回接职责](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L178-L187)

## 拆除与战利品

| 触发 | 结算 | 证据 |
| --- | --- | --- |
| 锤毁基址，或基址收到 `onsink` | 基址设置初始锤击工作量 5，回调先 `DropLoot(pt)`，再让施工组件 `DropAllMaterials(pt)`。普通条件下，返料表中的四条 ×1 零件逐项按半价向上取整，所以核心 1、插槽 1、关节器 2 都取回。实收施工材料由第二步另行掉出，然后生成金属折毁 FX 并移除基址。 | [基址事件](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L936-L946)、[拆除回调](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L691-L702)、[返料配方](../../../raw/current/scripts/recipes.lua#L1576)、[工地清单](../../../raw/current/scripts/components/constructionsite.lua#L169-L192) |
| 锤毁玩家造休眠塔 | `MakeCrafted` 给休眠塔设置锤击工作量 5 与同一回调。此时返料表包含四条 ×1 零件以及三条 ×8 施工料，普通锤毁掉四个零件及铥矿、月岩、石砖各 4。施工组件已随基址替换，在这一形态没有第二笔施工库存退回。 | [休眠塔锤击配置](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L730-L736)、[共用回调](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L691-L702)、[休眠塔返料表](../../../raw/current/scripts/recipes.lua#L1577)、[按本体查找及折算](../../../raw/current/scripts/components/lootdropper.lua#L242-L249)、[逐项比例](../../../raw/current/scripts/components/lootdropper.lua#L134-L157)、[锤毁比例](../../../raw/current/scripts/tuning.lua#L155) |
| 活动态塔死亡 | SG `death` 第 34 帧调用 `DropDeathLoot`。`LootSetupFn` 总会设公共概率表，试炼守卫按控制器中实际跟踪的 `guardN` 分配零件。试炼死亡监听先给本次守卫置 `_vault_death_triggered`，然后检查四个跟踪槽。仍有 `pillarN` 或别的 `guardN` 缺死亡标记时终止，空槽跳过。通过检查才给本次守卫置 `_vault_death_loot`，让掉落回调追加雕像草图。结算时仍须占据对应槽位。若加载脚本时冬季盛宴已开启，末塔表还含 `winter_ornament_boss_vault_guard`。活动期间每座活动态塔的 `DropLoot` 另给 1 件随机基础挂饰。[冬季盛宴配置](../../../raw/current/scripts/tuning.lua#L3637) [节日追加](../../../raw/current/scripts/components/lootdropper.lua#L447-L456) 玩家建造的塔死亡走公共表。 | [死亡结算帧](../../../raw/current/scripts/stategraphs/SGvault_pillar_guard.lua#L521-L524)、[战利品回调](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L350-L366)、[共用表与按位零件](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L60-L93)、[末位条件](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L542-L558) |

## 关联机制导航

| 类型／对象 | 本族接线与适用条件 | 入口与证据 |
| --- | --- | --- |
| 套装：`inventoryitem`、`inspectable`、`deployable`、`hauntable`、`floater`；预览：`placer` | 套装用库存、浮力及可作祟抛飞工厂，部署模式接到 `inventoryitem` replica，预览是独立非联网实体。 | [[reference/components/deployable#关键接口]]、[[reference/components/placer]]。[套装参数](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L971-L996)、[包工厂](../../../raw/current/scripts/prefabutil.lua#L86-L118)、[主模拟组件](../../../raw/current/scripts/prefabutil.lua#L125-L163)、[作祟](../../../raw/current/scripts/standardcomponents.lua#L1064-L1096)、[模式同步](../../../raw/current/scripts/components/deployable.lua#L3-L15) |
| 基址：`constructionsite`、`inspectable`、`lootdropper`、`workable` | 主模拟挂施工组件并设提交回调。`constructionsite` replica 创建 `constructionsite_classified`，同步建造者、启用状态和材料槽。 | [[reference/components/constructionsite#关键接口]]。[基址挂载](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L931-L948)、[replica 建立](../../../raw/current/scripts/components/constructionsite_replica.lua#L1-L15)、[组件同步](../../../raw/current/scripts/components/constructionsite.lua#L3-L9)、[槽位变动](../../../raw/current/scripts/components/constructionsite.lua#L131-L146) |
| 休眠塔：`inspectable`、`workable`、`lootdropper` | `inspectable` 在休眠塔构造挂载，锤除两组件只在 `MakeCrafted` 附加。休眠塔与基址共同注册寻路占位的 `OnEntityWake`／`OnRemoveEntity`。 | [[reference/components/workable]]、[[reference/components/lootdropper]]。[构造接线](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L784-L801)、[追加](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L730-L736)、[寻路墙清理](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L646-L666)、[基址回调](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L922-L923) |
| 活动态：`inspectable`、`locomotor`、`health`、`drownable`、`combat`、`damagetypebonus`、`damagetyperesist`、`healthtrigger`、`timer` | 主模拟设移动、血量、战斗目标回调与攻击参数；试炼控制器向两种伤害类型组件接入暗影生物倍率。`MakeCrafted` 会移除血量触发器并停止 `stunned` 计时器。 | [[reference/components/combat]]、[[reference/components/healthtrigger]]、[[reference/components/drownable]]。[挂载](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L574-L606)、[试炼倍率](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L178-L187)、[玩家态组件变更](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L468-L480) |
| 活动态：`lootdropper`、`teleportedoverride`、`explosiveresist`、`knownlocations`、`hauntable` | 主模拟接死亡表、传送调整与地点记忆，`MakeHauntable` 间接加作祟组件。 | [[reference/components/teleportedoverride]]、[[reference/components/knownlocations]]。[挂载](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L608-L625)、[传送位置选择](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L218-L227)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1086-L1090) |
| 活动态：碎屑／音乐同步与 `updatelooper` | `debrisanim`、`debrisnofaced`、`music` 为网络变量，非主模拟接 dirty 事件与本地更新组件。 | [[reference/components/updatelooper]]。[动效变量与接线](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L552-L571)、[碎屑的网络与本地分支](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L187-L216)、[音乐回调](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L422-L441) |
| `SGvault_pillar_guard`、`vault_pillar_guardbrain`、攻击特效 | SG 和 Brain 由活动态主模拟安装，负责出手、追击、过程动画与死亡事件。攻击特效归 [[reference/prefabs/vault_pillar_guard_swipe_fx|戍卫塔挥击与砸地特效]]。 | [安装](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L632-L639)、[SG 唤醒状态](../../../raw/current/scripts/stategraphs/SGvault_pillar_guard.lua#L346)、[Brain 主分支](../../../raw/current/scripts/brains/vault_pillar_guardbrain.lua#L241-L273)，SG 与 Brain Wiki 待建。 |

## 常见陷阱与限制

- 基址满料时的提交、读档和唤醒各有入口。休眠中再次提交只走 `constr_InstantUpdate`，读档也走该函数。基址唤醒回调只处理寻路墙，`construction_large` 自己的结束事件不会替换实体。自动建造应检查 `construction_large_to_off` 已结束及休眠塔已出现，单独校验满料状态不足以确认替换。[提交入口](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L864-L880)、[基址读档](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L891-L893)、[寻路墙唤醒回调](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L646-L656)、[基址唤醒挂钩](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L922-L923)、[完工动画](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L850-L860)
- 施工材料的处置依赖销毁入口。锤毁或 `onsink` 进基址自己的锤毁回调，那里明确调用 `DropAllMaterials`。直接调用 `Remove()` 或替换实体的调用方，需按自己的场景决定材料处置。[基址事件](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L939-L948)、[返料调用](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L691-L702)、[组件移除逻辑](../../../raw/current/scripts/components/constructionsite.lua#L33-L42)
- 手工 `SpawnPrefab("vault_pillar_guard")` 从默认活动工厂开始。玩家建造态从休眠塔继承 `crafted` 并显式调用 `MakeCrafted`，试炼态由控制器在激活或读档后接回。新增激活入口时需照各自身份接线。[默认标签](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L514-L533)、[形态替换](../../../raw/current/scripts/prefabs/vault_pillar_guard.lua#L669-L687)、[试炼跟踪](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L178-L206)、[试炼恢复](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L339-L354)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。冬季盛宴期间活动态塔各有 1 件基础挂饰。加载时已开启活动，末塔结算仍在槽且有追加标记才给专属挂饰。仅静态核对，未实机测试。
- 2026-11-19，Steam buildid 26474873。核验五个注册及显示名、施工前后两种返料、室外部署条件、两条玩家唤醒入口、试炼归属与死亡掉落、玩家态与试炼态的主模拟和存读接线。
- 未覆盖：各 SG 攻击的逐帧伤害与特效表现、试炼完整节奏、实体休眠／唤醒边界的运行复现、模组改配方或事件后的结果。
- 定向源码审阅（2026-11-21，Steam build `26474873`）。核对圣殿锻台显现后接入的一级科技与戍卫塔套装配方。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/functional-structures-index|功能结构部署包（暂行索引）]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
