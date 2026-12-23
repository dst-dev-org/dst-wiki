---
title: 麦斯威尔（waxwell）
created: 2026-12-01
updated: 2026-12-20
type: prefab
summary: 定位麦斯威尔的三维、理智恢复和读书倍率，追踪暗影秘典施法、仆从工作与战斗、理智上限占用及退场，以及主体皮肤的生者与鬼魂外观。此版本未注册原版技能树。
aliases: [waxwell, 麦斯威尔, 麦斯威尔基础属性, 麦斯威尔理智恢复, 麦斯威尔读书, 麦斯威尔召唤与遣散, 麦斯威尔魔术工具, 麦斯威尔技能树, 麦斯威尔皮肤, waxwell_combatant, waxwell_cook, waxwell_formal, waxwell_formalp, waxwell_gladiator, waxwell_hazard, waxwell_ice, waxwell_krampus, waxwell_krampus_d, waxwell_krampus_p, waxwell_lunar, waxwell_magma, waxwell_masquerade, waxwell_nature, waxwell_none, waxwell_pirate, waxwell_rose, waxwell_rosep, waxwell_spring, waxwell_survivor, waxwell_survivorp, waxwell_unshadow, waxwell_unshadowp, waxwell_vampire, waxwell_victorian, waxwell_western, waxwell_wizard, waxwell_yule]
tags: [prefab, creature, tuning, callback]
dst_build: "steam-buildid:27519578"
sources: [prefablist.lua, prefabs/waxwell.lua, prefabs/player_common.lua, tuning.lua, languages/chinese_s.po, components/health.lua, components/hunger.lua, components/sanity.lua, components/foodaffinity.lua, components/edible.lua, components/eater.lua, preparedfoods.lua, actions.lua, components/reader.lua, components/book.lua, components/shadowcreaturespawner.lua, recipes.lua, components/builder.lua, prefabs/waxwelljournal.lua, componentactions.lua, components/spellbook.lua, components/aoespell.lua, components/petleash.lua, mainfunctions.lua, components/leader.lua, prefabs/shadowwaxwell.lua, brains/shadowwaxwellbrain.lua, brains/braincommon.lua, stategraphs/SGshadowwaxwell.lua, entityscript.lua, prefabs/hats.lua, components/magician.lua, stategraphs/SGwilson.lua, components/stalkerinspectable.lua, brains/stalkerbrain.lua, play_commonfn.lua, prefabs/skilltree_defs.lua, skilltreedata.lua, widgets/redux/loadoutselect.lua, prefabskin.lua, prefabskins.lua, prefabs/skinprefabs.lua, skinsutils.lua, networking.lua, components/skinner.lua, components/wardrobe.lua, prefabs/player_common_extensions.lua, clothing.lua, prefabs/krampus.lua, prefabs/waxwell_shadowstriker.lua, prefabs/quagmire_shadowwaxwell.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 麦斯威尔（waxwell）

`prefablist` 加载 `prefabs/waxwell.lua`，文件以 `MakePlayerCharacter("waxwell", …)` 注册玩家本体。简中显示键 `STRINGS.NAMES.WAXWELL` 对应「麦斯威尔」。[加载清单](../../../raw/current/scripts/prefablist.lua#L1430-L1434) [角色注册](../../../raw/current/scripts/prefabs/waxwell.lua#L340) [公共工厂](../../../raw/current/scripts/prefabs/player_common.lua#L2969-L2975) [简中名称](../../../raw/current/scripts/languages/chinese_s.po#L354710-L354712)

## 基础属性与固有能力

### 三维上限与初始物品

`common_postinit` 在两端预置 `shadowmagic`、`reader`、`magician` 等标签。公共工厂在 `SetPristine()` 后返回非主模拟实例，主模拟装好三维组件并设置威尔逊默认值，再由麦斯威尔的 `master_postinit` 覆盖上限。只改麦斯威尔的出生属性，从角色覆盖点修改。表中的设置接口还会重设当前值，调用在读档或游戏运行中已有状态的角色上时，需考虑这一副作用。[角色标签](../../../raw/current/scripts/prefabs/waxwell.lua#L259-L274) [共同回调](../../../raw/current/scripts/prefabs/player_common.lua#L2536-L2540) [两端分界](../../../raw/current/scripts/prefabs/player_common.lua#L2612-L2616) [工厂默认值](../../../raw/current/scripts/prefabs/player_common.lua#L2757-L2774) [主模拟回调](../../../raw/current/scripts/prefabs/player_common.lua#L2923-L2927)

| 属性 | 常规生存模式的新角色上限 | 设置点与实际字段 |
|---|---:|---|
| 生命 | 75 点 | `WAXWELL_HEALTH = ceil(150 × 0.5)`，`health:SetMaxHealth` 写入 `maxhealth` 和 `currenthealth`，刷新时按已有生命惩罚封顶。[基础数值](../../../raw/current/scripts/tuning.lua#L38-L41) [角色常量](../../../raw/current/scripts/tuning.lua#L2733-L2735) [角色调用](../../../raw/current/scripts/prefabs/waxwell.lua#L305) [组件实现](../../../raw/current/scripts/components/health.lua#L504-L508) |
| 饥饿 | 150 点 | `hunger:SetMax(TUNING.WAXWELL_HUNGER)` 写入 `max` 和 `current`。基础饥饿消耗和饥饿伤害速率另由公共工厂设置。[角色常量](../../../raw/current/scripts/tuning.lua#L2733-L2735) [角色调用](../../../raw/current/scripts/prefabs/waxwell.lua#L301) [组件实现](../../../raw/current/scripts/components/hunger.lua#L48-L55) [工厂速率](../../../raw/current/scripts/prefabs/player_common.lua#L2764-L2769) |
| 理智 | 200 点 | `sanity:SetMax(TUNING.WAXWELL_SANITY)` 写入 `max` 和 `current`，再调 `DoDelta(0)`。仆从的理智上限惩罚由角色的生成回调按实例登记，见下文。[角色常量](../../../raw/current/scripts/tuning.lua#L2733-L2735) [角色调用](../../../raw/current/scripts/prefabs/waxwell.lua#L302-L304) [组件实现](../../../raw/current/scripts/components/sanity.lua#L312-L325) |

默认开局配一册暗影秘典和 6 份噩梦燃料。角色从 `TUNING.GAMEMODE_STARTING_ITEMS` 取各模式的 `WAXWELL` 表，主模拟按当前模式选择或回退到默认表，公共 `OnNewSpawn` 给出这些物品。读档走公共 `OnLoad`，会清掉开局物品字段和新出生回调。[按模式建表](../../../raw/current/scripts/prefabs/waxwell.lua#L25-L30) [默认配置](../../../raw/current/scripts/tuning.lua#L3458-L3470) [选择模式](../../../raw/current/scripts/prefabs/waxwell.lua#L276-L278) [给出物品](../../../raw/current/scripts/prefabs/player_common.lua#L1478-L1486) [读档](../../../raw/current/scripts/prefabs/player_common.lua#L1265-L1269)

### 理智恢复、暗影装备与食物亲和

- 角色把 `sanity.dapperness` 设为 `DAPPERNESS_LARGE`。在默认倍率下，该字段贡献 `100 / (300 × 3)` 点理智每秒，即每个 480 秒游戏日约 53.3 点。`Sanity:Recalc` 会汇总装备、光照、湿度、光环等来源，再按速率乘经过时间结算。装备有 `shadow_item` 标签且 `GetDapperness` 返回负值时，角色的 `get_equippable_dappernessfn` 将该装备贡献乘以 `WAXWELL_SHADOW_ITEM_RESISTANCE`，默认乘 0。正值照常计入，法术或读书直接调用的 `sanity:DoDelta` 也照各自的回调结算。[设置点](../../../raw/current/scripts/prefabs/waxwell.lua#L301-L305) [装备回调](../../../raw/current/scripts/prefabs/waxwell.lua#L179-L184) [时间常量](../../../raw/current/scripts/tuning.lua#L19-L29) [理智倍率](../../../raw/current/scripts/tuning.lua#L2193) [基础恢复](../../../raw/current/scripts/tuning.lua#L2227) [装备抗性](../../../raw/current/scripts/tuning.lua#L2863) [汇总与扣加](../../../raw/current/scripts/components/sanity.lua#L510-L524) [最终速率](../../../raw/current/scripts/components/sanity.lua#L587-L610)
- 穿戴有 `shadowlevel` 的装备会走角色的 `equip`／`unequip` 播报处理。装备回调以默认等级决定是否排任务，约 0.5 秒后重新检查物品仍由活着的本人穿戴、当前等级为正，并按等级和讲话状态抑制重复台词。守卫的攻击则由自己的状态图在结算前读取领袖装备的当前 `shadowlevel`，见下文。[穿脱与台词](../../../raw/current/scripts/prefabs/waxwell.lua#L186-L257) [订阅](../../../raw/current/scripts/prefabs/waxwell.lua#L316-L325) [守卫读取](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L144-L161)
- 主模拟注册龙虾正餐 `lobsterdinner` 的 `foodaffinity` 1.4 倍。`edible:GetHunger(eater)` 读取食用者的亲和并乘入饥饿收益，无其他修正时一份新鲜龙虾正餐由 37.5 变为 52.5，实际补入量受剩余饥饿容量限制。[角色登记](../../../raw/current/scripts/prefabs/waxwell.lua#L308) [简中名称](../../../raw/current/scripts/languages/chinese_s.po#L347550-L347552) [菜品定义](../../../raw/current/scripts/preparedfoods.lua#L692-L703) [数值](../../../raw/current/scripts/tuning.lua#L2072-L2081) [亲和取值](../../../raw/current/scripts/components/foodaffinity.lua#L69-L98) [食物计算](../../../raw/current/scripts/components/edible.lua#L96-L118) [进食结算](../../../raw/current/scripts/components/eater.lua#L244-L255) [饥饿封顶](../../../raw/current/scripts/components/hunger.lua#L104-L107)

### 读书与魔术工具

- **读书。** 角色安装 `reader`，将读书理智倍率设为 2.5。`ACTIONS.READ` 进入 `reader:Read`，书的 `book:OnRead` 请求结算 `read_sanity × 2.5`。该书返回成功后，`reader` 才调麦斯威尔的 `OnReadFn`。此时若角色处于疯狂状态，且其周围半径 16 内符合 `shadowcreature`、`_combat`、`locomotor` 标签且未被排除的实体少于 16，就请求世界生成一只梦魇生物。生成器仍要选到合格落点。这条路径与暗影秘典的轮盘各用自己的组件和扣减规则。[角色接线](../../../raw/current/scripts/prefabs/waxwell.lua#L283-L287) [倍率和数量](../../../raw/current/scripts/tuning.lua#L6860-L6862) [阅读动作](../../../raw/current/scripts/actions.lua#L1329-L1339) [组件转交](../../../raw/current/scripts/components/reader.lua#L33-L59) [扣理智](../../../raw/current/scripts/components/book.lua#L55-L79) [读后生成门](../../../raw/current/scripts/prefabs/waxwell.lua#L159-L171) [世界生成器](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L100-L142)
- **魔术工具。** `shadowmagic` 让角色符合暗影秘典、魔术师高礼帽和魔术师箱子的配方标签门禁。`tophat_magician` 配方产出 `tophat`，预建回调把它转换为带 `magiciantool` 的高礼帽。主模拟的 `USEMAGICTOOL` 把实际道具交给角色的 `magician:StartUsingTool`，帽子回调再打开暗影储藏的容器代理。工具停用时，角色组件恢复道具的场景和保存状态，帽子回调负责关闭并移除容器代理。读档时麦斯威尔在库存已载入后调用 `StopUsing()`，按组件规则尝试回穿、归还或掉落。见 [[reference/components/magician|magician]]、[[reference/prefabs/magician_chest#暗影共享储藏|暗影共享储藏]]。[配方](../../../raw/current/scripts/recipes.lua#L293-L295) [配方门禁](../../../raw/current/scripts/components/builder.lua#L869-L879) [高礼帽译名](../../../raw/current/scripts/languages/chinese_s.po#L353280-L353282) [箱子译名](../../../raw/current/scripts/languages/chinese_s.po#L347725-L347727) [转换](../../../raw/current/scripts/prefabs/hats.lua#L987-L1006) [预建](../../../raw/current/scripts/prefabs/hats.lua#L1031-L1035) [动作](../../../raw/current/scripts/actions.lua#L5900-L5915) [角色暂存](../../../raw/current/scripts/components/magician.lua#L44-L76) [工具代理](../../../raw/current/scripts/prefabs/hats.lua#L906-L934) [停用与恢复](../../../raw/current/scripts/components/magician.lua#L78-L138) [角色读档](../../../raw/current/scripts/prefabs/waxwell.lua#L173-L177)

### 暗影秘典的施法者与生成者

麦斯威尔提供施法者的 `shadowmagic` 标签。[[reference/prefabs/waxwelljournal#轮盘法术与扣减|暗影秘典]]在两端装 `spellbook` 与 `aoetargeting`，属于当前角色且有燃料时才满足库存开轮盘的一般门禁。选菜单项会在主模拟把该项回调设到书的 `aoespell`。主模拟 `CASTAOE` 从动作取 `doer` 和落点，`CanCast` 重新检查施法资格、书的最终库存归属、有燃料、瞄准启用和地图落点，随后物品的 `CastSpell` 调用 `spellfn(书, doer, pos)`。`reader` 仍负责上一节的普通读书流程。[库存动作](../../../raw/current/scripts/componentactions.lua#L2951-L2961) [角色标签](../../../raw/current/scripts/prefabs/waxwell.lua#L259-L273) [轮盘资格](../../../raw/current/scripts/components/spellbook.lua#L80-L86) [秘典构造](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L633-L669) [四项选单](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L244-L329) [施法动作](../../../raw/current/scripts/actions.lua#L4543-L4551) [服务端门禁和转交](../../../raw/current/scripts/components/aoespell.lua#L11-L68)

| 法术 | 主模拟生成入口与成本 |
|---|---|
| 暗影仆人、暗影角斗士 | 书的 `WorkerSpellFn`／`ProtectorSpellFn` 先查燃料，再查施法者当前理智上限惩罚加本次 15% 是否超过 90%。通过且施法者有 `petleash` 时，书会找一个有效落点，并调用该组件的 `SpawnPetAt` 尝试生成 `shadowworker`／`shadowprotector`。找到落点后，即使池满或底层 `SpawnPrefab` 返回 `nil`，`TrySpawnMinions` 仍报告成功，书仍扣 5% 基准燃料容量。这两种情况下没有新仆从，也没有新增理智占用。[落点](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L70-L103) [生成与门禁](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L105-L171) [宠物池容量与生成回调](../../../raw/current/scripts/components/petleash.lua#L175-L206) [底层生成返回值](../../../raw/current/scripts/mainfunctions.lua#L429-L437) [惩罚值](../../../raw/current/scripts/tuning.lua#L2802-L2812) [惩罚门槛](../../../raw/current/scripts/tuning.lua#L2181) [燃料成本](../../../raw/current/scripts/tuning.lua#L2853-L2859) |
| 暗影陷阱、暗影囚牢 | 书的回调直接生成 `shadow_trap`／`shadow_pillar_spell`。囚牢法术保存 `caster = doer` 和书引用，落在平台上时以平台为父并设置局部坐标。两项成功分支都扣 5% 基准燃料容量，并对 `doer` 请求扣 15 点当前理智。后续见 [[reference/prefabs/shadow_trap|暗影陷阱]] 和 [[reference/prefabs/shadow_pillar|暗影囚牢]]。[生成与扣减](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L33-L68) [理智成本](../../../raw/current/scripts/tuning.lua#L2045) [燃料成本](../../../raw/current/scripts/tuning.lua#L2853-L2859) |

法术中文名取各自的 `STRINGS.SPELLS`。召唤菜单的「暗影角斗士」对应 `shadowprotector`，旧配方 `shadowduelist_builder` 也显示为「暗影角斗士」，它走失用科技并生成旧工种 `shadowduelist`。舞台的 `shadowdancer` 由舞台回调直接生成，也有独立的退场任务。[法术译名](../../../raw/current/scripts/languages/chinese_s.po#L419205-L419227) [傀儡注册](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L665-L678) [旧配方](../../../raw/current/scripts/recipes.lua#L297-L300) [旧配方译名](../../../raw/current/scripts/languages/chinese_s.po#L351925-L351927) [舞台回调](../../../raw/current/scripts/play_commonfn.lua#L220-L238)

### 仆从归属、工作与战斗

主模拟装 `petleash`，容量为 6，已有组件则加 6，保留原非 `shadowminion` 生成／遣散回调。`SpawnPetAt` 成功生成后登记宠物池，调用 `leader:AddFollower`，再触发生成回调。麦斯威尔存活且非鬼魂时，按 `shadowminion` 的 prefab 登记理智惩罚，监听该实体移除以解除惩罚，并复制皮肤。否则仅在仆从尚无死亡任务时排 `KillPet`。现行 `shadowworker`、`shadowprotector` 每只占基础理智上限的 15%。旧伐木工、矿工与挖掘者各占 20%，旧 `shadowduelist` 占 35%。书记录已生成仆从的出生点，仆从的 Brain 和 SG 执行工作与索敌。[角色容量](../../../raw/current/scripts/prefabs/waxwell.lua#L289-L299) [角色生成回调](../../../raw/current/scripts/prefabs/waxwell.lua#L54-L68) [宠物池生成与登记](../../../raw/current/scripts/components/petleash.lua#L160-L205) [登记领袖](../../../raw/current/scripts/components/leader.lua#L189-L205) [上限惩罚登记与汇总](../../../raw/current/scripts/components/sanity.lua#L189-L211) [惩罚表](../../../raw/current/scripts/tuning.lua#L2802-L2812) [出生点](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L105-L115) [仆从接线](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L551-L569)

- **暗影仆人 `shadowworker`。** 有领袖且可工作时，Brain 先尝试沿用有效的当前工作对象。选新目标时，在自身半径 4 内先找，在自身距出生点超过 16 或没找到目标时改查出生点半径 12。工作候选为砍、采矿、挖掘，新的挖掘候选还须带 `stump`、`grave` 或 `farm_debris` 之一。选中后由仆从生成工作 `BufferedAction`，状态图实际执行。工作优先于捡拾。仆人有单格库存，`BrainCommon` 的捡拾交付节点在满足条件时把物品交给领袖，领袖处于近期战斗时暂停交付。详见 [[reference/mechanisms/ai/shadowwaxwellbrain#现行仆人施工与搬运|仆人工作与搬运]] 和 [[reference/stategraphs/SGshadowwaxwell#工作与物品动作|仆从工作状态]]。[工作标签](../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L39) [候选与工作动作](../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L125-L215) [范围](../../../raw/current/scripts/tuning.lua#L2833-L2835) [战斗判断](../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L310-L335) [任务优先级与拾取配置](../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L362-L437) [交付节点](../../../raw/current/scripts/brains/braincommon.lua#L594-L615) [单格库存](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L357-L367)
- **暗影角斗士 `shadowprotector`。** 战斗组件从出生点周围半径 12 搜索具有相应标签、可见、可攻击且未被判为盟友的目标，Brain 将目标交给 `ChaseAndAttack`。保留目标另查当前能否攻击、舞蹈、小游戏和玩家 PvP 条件。角斗士状态图按领袖近期参战情况调攻击间隔和突袭冷却。攻击结算前，状态图以 20 为基础伤害。领袖有库存时，满足任一距离条件就将领袖装备的当前 `shadowlevel` 求和，每级加 4 点伤害。距离条件为距角斗士小于 16，或距有效目标小于 `16 + 目标物理半径`。详见 [[reference/prefabs/shadowwaxwell#生成队伍与理智|傀儡队伍与索敌]] 和 [[reference/stategraphs/SGshadowwaxwell#普通攻击突袭与消散|角斗士攻击状态]]。[索敌与保留](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L249-L284) [追击分支](../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L440-L457) [数值](../../../raw/current/scripts/tuning.lua#L2813-L2831) [领袖条件与结算公式](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L73-L161) [距离判断](../../../raw/current/scripts/entityscript.lua#L1439-L1441) [普通攻击消费](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L510-L524) [突袭消费](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L1309-L1325)

### 理智占用与退场

- **仆从移除与主动遣散。** 普通退场在实体 `onremove` 上解除按该实体登记的惩罚。仆从收到 `attacked` 并确认攻击者的池认得它时，会调用该池的 `DespawnPet`。麦斯威尔的回调在非快照、玩家未退出时掉出仆从库存，并在非快照且有 SG 时令其进 `quickdespawn`，否则直接移除。`quickdespawn` 进状态即移除实体。仆人与守卫各自也有计时和休眠退场路线，详见 [[reference/prefabs/shadowwaxwell#退场与清理|傀儡退场与清理]]。[解除惩罚](../../../raw/current/scripts/prefabs/waxwell.lua#L54-L64) [移除回调](../../../raw/current/scripts/prefabs/waxwell.lua#L310) [主人攻击](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L62-L77) [主动遣散](../../../raw/current/scripts/prefabs/waxwell.lua#L70-L85) [状态移除](../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L327-L337) [仆从自身计时](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L79-L128)
- **死亡、变鬼和退出。** 麦斯威尔死亡时给池里的 `shadowminion` 排死亡任务，有无敌时每 0.5 秒重试。变鬼会立即解除这些实体的已有惩罚并拆掉对应的移除监听，再补排尚未建立的死亡任务。换角事件 `ms_playerreroll` 和带 `migrationdata` 的 `OnDespawn` 强制遣散暗影仆从。一般 `OnDespawn` 只设置退出标记，仍在池内的仆从由组件的保存记录处理，读档时重建、重新连回领袖并重跑生成回调。普通退出、跨分片与快照读取依各自路径处理。[角色死亡任务](../../../raw/current/scripts/prefabs/waxwell.lua#L45-L64) [事件接线](../../../raw/current/scripts/prefabs/waxwell.lua#L310-L314) [角色清理](../../../raw/current/scripts/prefabs/waxwell.lua#L115-L157) [公共退出调用](../../../raw/current/scripts/prefabs/player_common.lua#L1415-L1420) [池的存读档](../../../raw/current/scripts/components/petleash.lua#L274-L306)

### 角色表现与剧情接入

主模拟登记特有待机与 `refusestobowtoroyalty`，由玩家状态图选择待机动画和见礼时的拒绝分支。近处有浮起的暗影秘典时，角色待机回调可返回 `idle3_waxwell`。角色还装 `stalkerinspectable`，其名称默认取玩家 prefab，供相关 Brain 检查是否已观察过该对象。熔炉和暴食各自调用 `event_server_data` 的模式后置回调，入口分别见 [[reference/prefabs/runtime-waxwell-shadowstriker|熔炉暗影]] 和 [[reference/prefabs/quagmire-shadowwaxwell|暴食的暗影秘典与暗影傀儡]]。[待机回调](../../../raw/current/scripts/prefabs/waxwell.lua#L32-L43) [设置点](../../../raw/current/scripts/prefabs/waxwell.lua#L276-L281) [待机消费](../../../raw/current/scripts/stategraphs/SGwilson.lua#L4450-L4459) [见礼](../../../raw/current/scripts/stategraphs/SGwilson.lua#L4570-L4600) [剧情组件与模式接线](../../../raw/current/scripts/prefabs/waxwell.lua#L328-L337) [观察名](../../../raw/current/scripts/components/stalkerinspectable.lua#L14-L17) [Brain 消费](../../../raw/current/scripts/brains/stalkerbrain.lua#L369-L395)

### 角色主体外观

28 个 `base` 键绑定 `waxwell`，见 `PREFAB_SKINS.waxwell`。鬼魂共用 `ghost_waxwell_build`，译名取 `STRINGS.SKIN_NAMES`。[注册工厂](../../../raw/current/scripts/prefabskin.lua#L4074-L4092) [清单](../../../raw/current/scripts/prefabskins.lua#L2362-L2392) [显示名](../../../raw/current/scripts/skinsutils.lua#L959-L973)

| 皮肤注册名 | 简中名 | 生者 build（`normal_skin`） |
|---|---|---|
| [`waxwell_combatant`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15973-L15981) | [挑战者](../../../raw/current/scripts/languages/chinese_s.po#L412635-L412637) | `waxwell_combatant` |
| [`waxwell_cook`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15983-L15991) | [厨师](../../../raw/current/scripts/languages/chinese_s.po#L412640-L412642) | `waxwell_cook` |
| [`waxwell_formal`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15993-L16003) | [贵宾](../../../raw/current/scripts/languages/chinese_s.po#L412645-L412647) | `waxwell_formal` |
| [`waxwell_formalp`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16005-L16017) | [贵宾](../../../raw/current/scripts/languages/chinese_s.po#L412650-L412652) | `waxwell_formal` |
| [`waxwell_gladiator`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16019-L16029) | [角斗士](../../../raw/current/scripts/languages/chinese_s.po#L412655-L412657) | `waxwell_gladiator` |
| [`waxwell_hazard`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16031-L16041) | [防化兵](../../../raw/current/scripts/languages/chinese_s.po#L412660-L412662) | `waxwell_hazard` |
| [`waxwell_ice`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16043-L16053) | [下雪](../../../raw/current/scripts/languages/chinese_s.po#L412665-L412667) | `waxwell_ice` |
| [`waxwell_krampus`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16055-L16064) | [坎普斯的服饰](../../../raw/current/scripts/languages/chinese_s.po#L412670-L412672) | `waxwell_krampus` |
| [`waxwell_krampus_d`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16066-L16076) | [坎普威尔之颅](../../../raw/current/scripts/languages/chinese_s.po#L412675-L412677) | `waxwell_krampus_d` |
| [`waxwell_krampus_p`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16078-L16089) | [坎普威尔之颅](../../../raw/current/scripts/languages/chinese_s.po#L412680-L412682) | `waxwell_krampus_d` |
| [`waxwell_lunar`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16091-L16101) | [前往月亮](../../../raw/current/scripts/languages/chinese_s.po#L412685-L412687) | `waxwell_lunar` |
| [`waxwell_magma`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16103-L16113) | [岩浆](../../../raw/current/scripts/languages/chinese_s.po#L412690-L412692) | `waxwell_magma` |
| [`waxwell_masquerade`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16115-L16125) | [假面舞会](../../../raw/current/scripts/languages/chinese_s.po#L412695-L412697) | `waxwell_masquerade` |
| [`waxwell_nature`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16127-L16137) | [绿色系](../../../raw/current/scripts/languages/chinese_s.po#L412700-L412702) | `waxwell_nature` |
| [`waxwell_none`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16139-L16148) | [麦斯威尔](../../../raw/current/scripts/languages/chinese_s.po#L412705-L412707) | `waxwell` |
| [`waxwell_pirate`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16150-L16160) | [江洋大盗](../../../raw/current/scripts/languages/chinese_s.po#L412710-L412712) | `waxwell_pirate` |
| [`waxwell_rose`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16162-L16172) | [玫瑰](../../../raw/current/scripts/languages/chinese_s.po#L412715-L412717) | `waxwell_rose` |
| [`waxwell_rosep`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16174-L16186) | [玫瑰](../../../raw/current/scripts/languages/chinese_s.po#L412720-L412722) | `waxwell_rose` |
| [`waxwell_spring`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16188-L16198) | [春分](../../../raw/current/scripts/languages/chinese_s.po#L412725-L412727) | `waxwell_spring` |
| [`waxwell_survivor`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16200-L16210) | [冒险家](../../../raw/current/scripts/languages/chinese_s.po#L412730-L412732) | `waxwell_survivor` |
| [`waxwell_survivorp`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16212-L16224) | [冒险家](../../../raw/current/scripts/languages/chinese_s.po#L412735-L412737) | `waxwell_survivor` |
| [`waxwell_unshadow`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16226-L16236) | [溃败](../../../raw/current/scripts/languages/chinese_s.po#L412740-L412742) | `waxwell_unshadow` |
| [`waxwell_unshadowp`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16238-L16250) | [溃败](../../../raw/current/scripts/languages/chinese_s.po#L412745-L412747) | `waxwell_unshadow` |
| [`waxwell_vampire`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16252-L16262) | [吸血鬼](../../../raw/current/scripts/languages/chinese_s.po#L412750-L412752) | `waxwell_vampire` |
| [`waxwell_victorian`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16264-L16275) | [维多利亚](../../../raw/current/scripts/languages/chinese_s.po#L412755-L412757) | `waxwell_victorian` |
| [`waxwell_western`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16277-L16287) | [狂奔者](../../../raw/current/scripts/languages/chinese_s.po#L412760-L412762) | `waxwell_western` |
| [`waxwell_wizard`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16289-L16299) | [黑巫师](../../../raw/current/scripts/languages/chinese_s.po#L412765-L412767) | `waxwell_wizard` |
| [`waxwell_yule`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16301-L16311) | [欢乐](../../../raw/current/scripts/languages/chinese_s.po#L412770-L412772) | `waxwell_yule` |

- **应用。** 出生校验接受默认键 `waxwell_none`，其余键查所有权和宿主。出生用 `normal_skin`，衣柜以有效 `diff.base` 换主体。Skinner 把空串转为默认键，按模式应用 `Prefabs[skin_name].skins`。[出生](../../../raw/current/scripts/networking.lua#L194-L259) [衣柜](../../../raw/current/scripts/components/wardrobe.lua#L260-L293) [取值](../../../raw/current/scripts/components/skinner.lua#L577-L611) [应用](../../../raw/current/scripts/components/skinner.lua#L459-L477)
- **鬼魂。** 变鬼切至 `ghost` bank 和 `ghost_skin`。告密的心经 `reviver_rebirth` 调用 `ApplySkinOverrides` 恢复生者外观。[变鬼](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L702-L709) [复活入口](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L392-L411) [复活状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15470-L15479) [恢复模式](../../../raw/current/scripts/prefabs/player_common.lua#L1825-L1832)
- **共享 build。** 五组同名键共用生者 build。「坎普威尔之颅」用 `waxwell_krampus` 肖像，「防化兵」用威尔逊肖像。`body_waxwell_krampus`、`body_waxwell_krampusp` 走 body 槽，[[reference/prefabs/krampus|坎普斯]]另行注册。[服饰](../../../raw/current/scripts/clothing.lua#L2342-L2366) [生物](../../../raw/current/scripts/prefabs/krampus.lua#L125)
- [[reference/prefabs/waxwelljournal|暗影秘典]]用 `book_maxwell`，[[reference/prefabs/magician_chest|魔术师箱子]]有独立皮肤。[秘典](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L619-L631) [箱子](../../../raw/current/scripts/prefabskins.lua#L1206-L1210)
- **随从刷新。** 普通衣柜结束时即使没换装也发无参 `onskinschanged`。逐只取消池内 `shadowminion` 的旧任务。`data.nofx` 为真值时立即无特效刷新，否则随机延迟 0.25–<0.75 秒。执行时若玩家有效，复制其当时的主体模式与服饰。[关闭](../../../raw/current/scripts/components/wardrobe.lua#L47-L50) [事件](../../../raw/current/scripts/components/wardrobe.lua#L152-L158) [差异](../../../raw/current/scripts/components/wardrobe.lua#L198-L245) [刷新](../../../raw/current/scripts/prefabs/waxwell.lua#L87-L113) [复制](../../../raw/current/scripts/components/skinner.lua#L683-L706)
- [[reference/prefabs/runtime-waxwell-shadowstriker|熔炉暗影]]和[[reference/prefabs/quagmire-shadowwaxwell|暴食暗影傀儡]]的工厂各自设置 `waxwell_shadow_mod`。[熔炉](../../../raw/current/scripts/prefabs/waxwell_shadowstriker.lua#L27-L33) [暴食](../../../raw/current/scripts/prefabs/quagmire_shadowwaxwell.lua#L18-L28)

## 技能树

Steam build 26797476 未注册麦斯威尔的原版技能树。`BuildAllData` 只为 `SKILLTREE_CHARACTERS` 的有效条目加载定义并调用 `CreateSkillTreeFor`，其中 `waxwell` 一行处于注释中。公共玩家工厂会安装 `skilltreeupdater`，技能数据在缺少角色定义时仍返回未激活，选人装扮页的技能入口也检查角色定义。所以上述法术、装备与仆从由角色回调和物品配置取得。[角色列表与实际构建](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L277-L315) [公共组件](../../../raw/current/scripts/prefabs/player_common.lua#L2517-L2519) [技能数据检查](../../../raw/current/scripts/skilltreedata.lua#L25-L44) [选人入口](../../../raw/current/scripts/widgets/redux/loadoutselect.lua#L237-L247)

## 验证记录

- 源码审阅：2026-12-01 至 2026-12-02，Steam build 26797476，核过本体注册、三维与初始物品、固有能力的配置和消费端、秘典施法、仆从的工作／战斗选择与生命周期，原版技能树注册门禁，以及 28 个主体皮肤的注册、简中名与应用路径。
- 未覆盖：熔炉与暴食事件服务端内部、各书的逐本效果、暗影陷阱与囚牢的完整内部流程、多人仇恨与跨分片／快照的实机细节、皮肤发放与动画资源内容。
- 游戏运行：未运行；27519578 引用迁移沿用。

返回 [[index/reference/prefabs/player-characters-index|玩家角色本体]]。
