---
title: 薇洛（willow）
created: 2026-12-01
updated: 2026-12-20
type: prefab
summary: 定位薇洛三维、温度与近火理智、添燃料和角色道具的生效条件，以及打火机、伯尼与亲和技能的消费入口，并按注册键查基础皮肤的简中名、生者与鬼魂 build。
aliases: [willow, 薇洛, 薇洛基础属性, 薇洛打火机烹饪, 薇洛近火理智, 薇洛添燃料, 薇洛技能树, 薇洛皮肤, willow_ancient, willow_combatant, willow_cook, willow_dowdy, willow_dragonfly, willow_dragonfly_d, willow_dragonfly_p, willow_formal, willow_formalp, willow_gladiator, willow_haunteddoll, willow_hazard, willow_ice, willow_lunar, willow_magma, willow_masquerade, willow_nature, willow_none, willow_pirate, willow_rose, willow_rosep, willow_shadow, willow_shadowp, willow_spring, willow_survivor, willow_survivorp, willow_victorian, willow_yule]
tags: [prefab, creature, tuning, aura, recipe]
dst_build: "steam-buildid:27519578"
sources: [prefabs/willow.lua, prefabs/player_common.lua, prefabs/player_common_extensions.lua, languages/chinese_s.po, tuning.lua, components/health.lua, components/hunger.lua, components/sanity.lua, components/temperature.lua, components/freezable.lua, components/burnable.lua, components/builder.lua, components/fueled.lua, components/cooker.lua, components/lighter.lua, components/equippable.lua, components/edible.lua, components/foodaffinity.lua, preparedfoods.lua, prefabs/lighter.lua, prefabs/bernie_inactive.lua, prefabs/bernie_common.lua, brains/berniebrain.lua, brains/berniebigbrain.lua, actions.lua, componentactions.lua, recipes.lua, stategraphs/SGwilson.lua, prefabs/skilltree_defs.lua, prefabs/skilltree_willow.lua, prefabs/willow_ember.lua, prefabs/bernie_big.lua, components/combat.lua, prefabskin.lua, prefabskins.lua, prefabs/skinprefabs.lua, skinsutils.lua, networking.lua, components/wardrobe.lua, components/skinner.lua, constants.lua, skins_defs_data.lua, clothing.lua, misc_items.lua, prefabs/dragonfly.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 薇洛（willow）

常规生存模式的角色本体由 `MakePlayerCharacter("willow", …)` 注册。角色选择与实体名称的简中键均译为“薇洛”。[注册调用](../../../raw/current/scripts/prefabs/willow.lua#L198) [角色名称](../../../raw/current/scripts/languages/chinese_s.po#L333425-L333427) [实体名称](../../../raw/current/scripts/languages/chinese_s.po#L354825-L354827)

## 基础属性与固有能力

### 三维上限与起始物品

公共工厂在主模拟先设置组件默认值，再执行薇洛的 `master_postinit`。薇洛在该回调里重设三项上限。其中生命和饥饿常量沿用与威尔逊相同的基础数，理智用独立常量。三种 setter 都会重写当前值，运行中调用时应留意已有数值。[公共端与主模拟分界](../../../raw/current/scripts/prefabs/player_common.lua#L2612-L2616) [工厂设置](../../../raw/current/scripts/prefabs/player_common.lua#L2757-L2774) [回调顺序](../../../raw/current/scripts/prefabs/player_common.lua#L2919-L2927) [覆盖](../../../raw/current/scripts/prefabs/willow.lua#L158-L171) [常量](../../../raw/current/scripts/tuning.lua#L3785-L3792)

| 属性 | 常规生存的出生上限 | 主模拟写入 |
|---|---:|---|
| 生命 | 150 点 | `health:SetMaxHealth(TUNING.WILLOW_HEALTH)` 写入 `maxhealth`、`currenthealth`，随后按生命惩罚刷新。[基础值](../../../raw/current/scripts/tuning.lua#L38-L39) [设置接口](../../../raw/current/scripts/components/health.lua#L504-L508) |
| 饥饿 | 150 点 | `hunger:SetMax(TUNING.WILLOW_HUNGER)` 写入 `max`、`current`，饥饿消耗率由工厂另设。[基础值](../../../raw/current/scripts/tuning.lua#L38-L39) [设置接口](../../../raw/current/scripts/components/hunger.lua#L48-L55) |
| 理智 | 120 点 | `sanity:SetMax(TUNING.WILLOW_SANITY)` 写入 `max`、`current` 后调用 `DoDelta(0)`。[设置接口](../../../raw/current/scripts/components/sanity.lua#L312-L316) |

`master_postinit` 按当前游戏模式取 `TUNING.GAMEMODE_STARTING_ITEMS` 的薇洛清单，缺项时回退到 `default`。`default` 含 `lighter`、`bernie_inactive`。公共工厂在 `OnNewSpawn` 交给 `GivePlayerStartingItems` 发放，有物品栏槽位时生成并放入物品栏。复活回调负责恢复抗冻结及监听。火山竞技场和暴食模式另调用各自的事件初始化。[模式取值](../../../raw/current/scripts/prefabs/willow.lua#L25-L30) [默认清单](../../../raw/current/scripts/tuning.lua#L3463) [模式回调](../../../raw/current/scripts/prefabs/willow.lua#L158-L160) [事件初始化](../../../raw/current/scripts/prefabs/willow.lua#L182-L195) [发放入口](../../../raw/current/scripts/prefabs/player_common.lua#L1480-L1481) [发放实现](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L863-L887)

### 火焰伤害、温度与冻结抗性

- `health.fire_damage_scale` 在角色初始化设为 0。`health:DoFireDamage` 乘上此倍率，因而走这条入口的火焰伤害不扣血。持续火伤仍可进入低强度受火状态。环境低温和过热则从 `temperature` 直接调用 `health:DoDelta`。调整火焰免伤和环境温度伤害时分别改对应入口。[角色设置](../../../raw/current/scripts/prefabs/willow.lua#L164-L176) [火伤倍率及状态](../../../raw/current/scripts/components/health.lua#L191-L216) [扣血分支](../../../raw/current/scripts/components/health.lua#L220-L236) [温度扣血](../../../raw/current/scripts/components/temperature.lua#L514-L522)
- 冬季固有保温为 −30，夏季固有保温为 +30。`GetInsulation()` 将两项分别叠加装备和环境修正，再各自以 0 为下限。体温低于 0 时的基础扣血率为 `150/60 = 2.5` 点/秒，体温超过 `overheattemp` 时为 `150/180` 点/秒。分子取 `TUNING.WILSON_HEALTH`，修改薇洛的专用生命常量时应单独换算温度伤害。[角色设置](../../../raw/current/scripts/prefabs/willow.lua#L173-L176) [保温常量](../../../raw/current/scripts/tuning.lua#L2269-L2270) [伤害常量](../../../raw/current/scripts/tuning.lua#L3785-L3792) [保温合计](../../../raw/current/scripts/components/temperature.lua#L254-L302) [实际温度伤害](../../../raw/current/scripts/components/temperature.lua#L514-L522)
- 活着且无 `playerghost` 标签时，初始化延迟任务会走与复活相同的处理，把 `freezable.resistance` 设为 3，并注册世界掉落与死亡监听。变鬼移除这两条监听。抗冻结作用于 `freezable` 累积的冷量，低温伤害仍由体温独立判定。[初始化、复活与变鬼](../../../raw/current/scripts/prefabs/willow.lua#L103-L131) [延迟任务](../../../raw/current/scripts/prefabs/willow.lua#L182-L185) [抗冻结字段](../../../raw/current/scripts/components/freezable.lua#L73-L75) [冷量接受阈值](../../../raw/current/scripts/components/freezable.lua#L137-L161)

### 近火理智与辣椒炖肉亲和

`sanity.custom_rate_fn` 查半径 10 内带 `fire` 标签且 `burnable:IsBurning()` 的实体。每项贡献为 `堆叠数量 × SANITYAURA_TINY × min(10, 火光半径) / 10 ÷ max(1, 距离平方 − 9)`。查不到 `burnable` 子 FX 的启用光照时，火光半径回退为 1。体温低于 0 时，同一回调先从 `−SANITYAURA_LARGE` 起算，再累加火源，并将回调的正向结果封顶在 `SANITYAURA_LARGE`。组件将该结果加进其他理智速率后，整体乘 `1.1`，最后按 `dt` 结算。单独改变近火项可调整角色的 `custom_rate_fn`。[回调](../../../raw/current/scripts/prefabs/willow.lua#L37-L60) [半径来源](../../../raw/current/scripts/components/burnable.lua#L186-L197) [倍率设置](../../../raw/current/scripts/prefabs/willow.lua#L169-L171) [温度判据](../../../raw/current/scripts/components/temperature.lua#L190-L192) [速率结算](../../../raw/current/scripts/components/sanity.lua#L592-L609) [常量](../../../raw/current/scripts/tuning.lua#L2215-L2219)

打火机装备时由 `burnable:Ignite()` 加入 `fire` 候选，卸下时熄灭。其手持光 FX 另挂在装备者上，而 `sanityfn` 读取的是 `burnable.fxchildren`。提高打火机的技能光圈只改手持照明 FX。[装备和卸下](../../../raw/current/scripts/prefabs/lighter.lua#L160-L213) [打火机构造](../../../raw/current/scripts/prefabs/lighter.lua#L374-L376) [标签写入](../../../raw/current/scripts/components/burnable.lua#L12-L15) [光圈刷新](../../../raw/current/scripts/prefabs/lighter.lua#L97-L130)

辣椒炖肉 `hotchili` 的饥饿基础值为 37.5。角色将它登记到自己的 `foodaffinity`，倍率为 1.4。`edible:GetHunger(eater)` 读取食用者的组件，标准新鲜食物在无其他修正时返回 52.5 饥饿点。这个接入点只改食用者的饥饿收益。[角色登记](../../../raw/current/scripts/prefabs/willow.lua#L178) [食物数值](../../../raw/current/scripts/preparedfoods.lua#L425-L435) [常量](../../../raw/current/scripts/tuning.lua#L2072-L2081) [食用者计算](../../../raw/current/scripts/components/edible.lua#L96-L118) [亲和查找](../../../raw/current/scripts/components/foodaffinity.lua#L69-L97) [简中名称](../../../raw/current/scripts/languages/chinese_s.po#L346735-L346737)

### 打火机、伯尼和燃料分别检查谁？

薇洛在公共回调加上 `pyromaniac`、`expertchef`、`bernieowner`。它们分别在不同入口使用，修改道具或赋予类似能力时可针对实际消费者接线。[角色标签](../../../raw/current/scripts/prefabs/willow.lua#L133-L141)

| 能力 | 入口与使用者条件 |
|---|---|
| 制作打火机或伯尼 | 两个配方用 `builder_tag="pyromaniac"`，检查制作者。同一标签还被 `SGwilson` 的 `SMOTHER` 和 `MANUALEXTINGUISH` 动作读取，用来选择 `domediumaction`。[配方](../../../raw/current/scripts/recipes.lua#L93-L94) [制作资格](../../../raw/current/scripts/components/builder.lua#L869-L874) [动作状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1029-L1036) |
| 用打火机点火 | `ACTIONS.LIGHT` 传入动作发起者，`lighter:Light` 用物品作 `source`、发起者作 `doer` 调用 `burnable:Ignite`。`onlighterlight` 是组件另发给目标的事件，可供大伯尼等自身处理。[动作](../../../raw/current/scripts/actions.lua#L2690-L2697) [点火组件](../../../raw/current/scripts/components/lighter.lua#L18-L26) |
| 用打火机烹饪 | `dangerouscooker` 让动作候选与 `cooker:CanCook` 都检查烹饪者的 `expertchef`。通过后，打火机的 `oncook` 从燃料扣除最大容量的 1%。回调里处理烧伤和扣 5% 的分支需要先放开常规烹饪门禁。[候选](../../../raw/current/scripts/componentactions.lua#L1106-L1129) [执行门禁](../../../raw/current/scripts/components/cooker.lua#L12-L27) [烹饪回调](../../../raw/current/scripts/prefabs/lighter.lua#L286-L299) |
| 给火源添燃料 | 常规模式的薇洛装有 `fuelmaster`。`ADDFUEL` 将操作人传给 `fueled:TakeFuelItem`，该组件从操作人取倍率。目标带 `firefuellight` 或 `campfire`，或注册名为 `nightlight` 时取 1.5，其他目标取 1。余烬能给打火机添燃料走的是 `FUELTYPE.LIGHTER` 配对。[角色回调](../../../raw/current/scripts/prefabs/willow.lua#L62-L66) [装配](../../../raw/current/scripts/prefabs/willow.lua#L188-L195) [添燃料动作](../../../raw/current/scripts/actions.lua#L2189-L2214) [燃料结算](../../../raw/current/scripts/components/fueled.lua#L202-L212) [余烬燃料类型](../../../raw/current/scripts/prefabs/willow_ember.lua#L973-L977) [打火机燃料类型](../../../raw/current/scripts/prefabs/lighter.lua#L378-L385) |
| 装备或唤起伯尼 | `bernie_inactive` 的装备限制查装备者的 `bernieowner`。有燃料时，物品提供理智恢复和保温，耗尽时两项清零。落地后，物品的唤醒检查在附近可见玩家中找满足理智或技能条件的人。变成大伯尼时，小伯尼的 AI 再检查候选领队的 `bernieowner` 等条件。[装备门禁](../../../raw/current/scripts/prefabs/bernie_inactive.lua#L272-L287) [门禁实现](../../../raw/current/scripts/components/equippable.lua#L159-L161) [耗尽与修复](../../../raw/current/scripts/prefabs/bernie_inactive.lua#L125-L151) [落地唤醒检查](../../../raw/current/scripts/prefabs/bernie_inactive.lua#L69-L105) [变大时选择领队](../../../raw/current/scripts/brains/berniebrain.lua#L98-L114) |

薇洛手持 `bernie_inactive` 时，`customidleanim` 返回 `idle_willow` 供状态图择机播放。玩家状态图的 `bow` 也读取薇洛的 `refusestobowtoroyalty`，目标未装备 `regaljoker` 时选择拒绝鞠躬的动画。[角色设置](../../../raw/current/scripts/prefabs/willow.lua#L158-L162) [伯尼待机回调](../../../raw/current/scripts/prefabs/willow.lua#L32-L35) [待机选择](../../../raw/current/scripts/stategraphs/SGwilson.lua#L4450-L4466) [鞠躬选择](../../../raw/current/scripts/stategraphs/SGwilson.lua#L4567-L4579)

打火机的光照、雨中燃料与物品回调见 [[reference/prefabs/lighter|薇洛的打火机]]。伯尼的物品态与活动态见 [[reference/prefabs/character-gear-extra|角色专属装备补遗]]。

### 角色基础皮肤

下表 28 个键都由 `CreatePrefabSkin` 注册为 `base_prefab = "willow"`、`type = "base"`，并列在 `PREFAB_SKINS.willow` 下。生者用表中的 `normal_skin`，鬼魂共用 `ghost_willow_build`。简中名逐项取 `STRINGS.SKIN_NAMES` 的同名键。[皮肤工厂](../../../raw/current/scripts/prefabskin.lua#L4074-L4091) [宿主表](../../../raw/current/scripts/prefabskins.lua#L2543-L2573) [名称读取](../../../raw/current/scripts/skinsutils.lua#L959-L973)

| 皮肤注册名 | 简中名 | 生者 build（`normal_skin`） |
|---|---|---|
| [`willow_ancient`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17881-L17891) | [古代](../../../raw/current/scripts/languages/chinese_s.po#L413435-L413437) | `willow_ancient` |
| [`willow_combatant`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17893-L17902) | [挑战者](../../../raw/current/scripts/languages/chinese_s.po#L413440-L413442) | `willow_combatant` |
| [`willow_cook`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17904-L17912) | [厨师](../../../raw/current/scripts/languages/chinese_s.po#L413445-L413447) | `willow_cook` |
| [`willow_dowdy`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17914-L17925) | [可悲的](../../../raw/current/scripts/languages/chinese_s.po#L413450-L413452) | `willow_dowdy` |
| [`willow_dragonfly`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17927-L17936) | [龙蝇服饰](../../../raw/current/scripts/languages/chinese_s.po#L413455-L413457) | `willow_dragonfly` |
| [`willow_dragonfly_d`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17938-L17949) | [龙蝇薇洛之颅](../../../raw/current/scripts/languages/chinese_s.po#L413460-L413462) | `willow_dragonfly_d` |
| [`willow_dragonfly_p`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17951-L17963) | [龙蝇薇洛之颅](../../../raw/current/scripts/languages/chinese_s.po#L413465-L413467) | `willow_dragonfly_d` |
| [`willow_formal`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17965-L17975) | [贵宾](../../../raw/current/scripts/languages/chinese_s.po#L413470-L413472) | `willow_formal` |
| [`willow_formalp`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17977-L17989) | [贵宾](../../../raw/current/scripts/languages/chinese_s.po#L413475-L413477) | `willow_formal` |
| [`willow_gladiator`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17991-L18002) | [角斗士](../../../raw/current/scripts/languages/chinese_s.po#L413480-L413482) | `willow_gladiator` |
| [`willow_haunteddoll`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18004-L18015) | [悲凉玩偶](../../../raw/current/scripts/languages/chinese_s.po#L413485-L413487) | `willow_haunteddoll` |
| [`willow_hazard`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18017-L18027) | [防化兵](../../../raw/current/scripts/languages/chinese_s.po#L413490-L413492) | `willow_hazard` |
| [`willow_ice`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18029-L18040) | [下雪](../../../raw/current/scripts/languages/chinese_s.po#L413495-L413497) | `willow_ice` |
| [`willow_lunar`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18042-L18052) | [前往月亮](../../../raw/current/scripts/languages/chinese_s.po#L413500-L413502) | `willow_lunar` |
| [`willow_magma`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18054-L18065) | [岩浆](../../../raw/current/scripts/languages/chinese_s.po#L413505-L413507) | `willow_magma` |
| [`willow_masquerade`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18067-L18078) | [假面舞会](../../../raw/current/scripts/languages/chinese_s.po#L413510-L413512) | `willow_masquerade` |
| [`willow_nature`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18080-L18091) | [绿色系](../../../raw/current/scripts/languages/chinese_s.po#L413515-L413517) | `willow_nature` |
| [`willow_none`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18093-L18102) | [薇洛](../../../raw/current/scripts/languages/chinese_s.po#L413520-L413522) | `willow` |
| [`willow_pirate`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18104-L18115) | [江洋大盗](../../../raw/current/scripts/languages/chinese_s.po#L413525-L413527) | `willow_pirate` |
| [`willow_rose`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18117-L18127) | [玫瑰](../../../raw/current/scripts/languages/chinese_s.po#L413530-L413532) | `willow_rose` |
| [`willow_rosep`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18129-L18141) | [玫瑰](../../../raw/current/scripts/languages/chinese_s.po#L413535-L413537) | `willow_rose` |
| [`willow_shadow`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18143-L18153) | [凯旋](../../../raw/current/scripts/languages/chinese_s.po#L413540-L413542) | `willow_shadow` |
| [`willow_shadowp`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18155-L18167) | [凯旋](../../../raw/current/scripts/languages/chinese_s.po#L413545-L413547) | `willow_shadow` |
| [`willow_spring`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18169-L18179) | [春分](../../../raw/current/scripts/languages/chinese_s.po#L413550-L413552) | `willow_spring` |
| [`willow_survivor`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18181-L18191) | [冒险家](../../../raw/current/scripts/languages/chinese_s.po#L413555-L413557) | `willow_survivor` |
| [`willow_survivorp`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18193-L18205) | [冒险家](../../../raw/current/scripts/languages/chinese_s.po#L413560-L413562) | `willow_survivor` |
| [`willow_victorian`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18207-L18218) | [维多利亚](../../../raw/current/scripts/languages/chinese_s.po#L413565-L413567) | `willow_victorian` |
| [`willow_yule`](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18220-L18231) | [欢乐](../../../raw/current/scripts/languages/chinese_s.po#L413570-L413572) | `willow_yule` |

- **默认与衣柜。** `willow_none` 是默认皮肤，生者 build 为 `willow`。出生校验直接接受默认键，其他基础皮肤键须通过持有权检查并列在角色的宿主表中。衣柜给玩家本人换装时按角色筛基础皮肤，将无效基础键改为 `willow_none`，再分别应用 `base` 和各服装槽的变化。`SetSkinName` 将空字符串转为默认键，从 `Prefabs[skin_name].skins` 读取各模式的 build。[出生校验](../../../raw/current/scripts/networking.lua#L214-L223) [出生应用](../../../raw/current/scripts/networking.lua#L249-L259) [衣柜筛选](../../../raw/current/scripts/skinsutils.lua#L1514-L1525) [衣柜差量](../../../raw/current/scripts/components/wardrobe.lua#L198-L228) [槽位应用](../../../raw/current/scripts/components/wardrobe.lua#L260-L296) [皮肤数据](../../../raw/current/scripts/components/skinner.lua#L577-L612)
- **生者与鬼魂。** 变鬼切到 `ghost_skin`，`SetSkinMode` 按当前皮肤键载入该模式的 build，同步仍传原皮肤键和服装名单。切换时清理衣服的符号覆盖，`normal_skin` 会重新应用服装。复活来源实体和怀表路径调用 `ApplySkinOverrides` 恢复默认生者模式，告密的心在 `reviver_rebirth` 的时间线恢复。[变鬼](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L702-L724) [切换与同步](../../../raw/current/scripts/components/skinner.lua#L459-L482) [衣服符号](../../../raw/current/scripts/components/skinner.lua#L43-L57) [着装模式表](../../../raw/current/scripts/constants.lua#L2767-L2779) [复活来源](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L356-L366) [怀表与告密的心](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L392-L411) [时间线](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15470-L15479) [恢复模式](../../../raw/current/scripts/prefabs/player_common.lua#L1825-L1832)
- **共享 build 与肖像。** 贵宾、玫瑰、凯旋、冒险家各有两个独立皮肤键，共用表中所列的生者 build。两项「龙蝇薇洛之颅」也各有皮肤键，生者共用 `willow_dragonfly_d`，肖像都借用「龙蝇服饰」的 `willow_dragonfly`。防化兵 `willow_hazard` 借用 `wilson_hazard` 的肖像，生者用自己的 build。[头部与贵宾映射](../../../raw/current/scripts/skins_defs_data.lua#L3962-L3966) [玫瑰与凯旋映射](../../../raw/current/scripts/skins_defs_data.lua#L3976-L3979) [冒险家映射](../../../raw/current/scripts/skins_defs_data.lua#L3981-L3982) [龙蝇题材登记](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17927-L17963) [防化兵登记](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18017-L18027) [肖像读取](../../../raw/current/scripts/skinsutils.lua#L140-L159)
- **龙蝇服饰与身体槽。** 同题材的 `body_willow_dragonfly`、`body_willow_dragonflyp` 是衣柜 `body` 槽项目，共用 `body_willow_dragonfly` build。套件 `pack_costume_willow` 分别列出皮肤 `willow_dragonfly_p` 和身体服装 `body_willow_dragonflyp`。世界首领 [[reference/prefabs/dragonfly|龙蝇]] 另由 `dragonfly` 工厂注册，普通与火形态由首领自身的转换回调切换。[身体服装](../../../raw/current/scripts/clothing.lua#L3672-L3694) [服装槽取值](../../../raw/current/scripts/components/skinner.lua#L646-L649) [套件](../../../raw/current/scripts/misc_items.lua#L2267-L2279) [首领注册](../../../raw/current/scripts/prefabs/dragonfly.lua#L624) [首领切形](../../../raw/current/scripts/prefabs/dragonfly.lua#L139-L172)
- **装备、伙伴与阵营。** 悲凉玩偶 `willow_haunteddoll` 是角色主体皮肤。同题材的 `lighter_haunteddoll` 绑定道具 `lighter`，手持外观和火焰映射见 [[reference/prefabs/lighter#打火机皮肤与火焰映射|打火机皮肤与火焰映射]]。伯尼的皮肤分别绑定装备态、行走态和大形态，阵营 build 由大伯尼读取领队的伯尼亲和技能后应用，详见 [[reference/prefabs/character-gear-extra#伯尼皮肤与阵营外观|伯尼皮肤与阵营外观]]。`willow_lunar`、`willow_shadow` 和 `willow_shadowp` 在皮肤表中提供生者与鬼魂外观。角色的月亮、暗影阵营标签与伤害修正由亲和节点的激活回调设置。[打火机登记](../../../raw/current/scripts/prefabs/skinprefabs.lua#L7773-L7784) [打火机装备应用](../../../raw/current/scripts/prefabs/lighter.lua#L160-L188) [伯尼宿主](../../../raw/current/scripts/prefabskins.lua#L276-L294) [大伯尼阵营检查](../../../raw/current/scripts/prefabs/bernie_big.lua#L384-L435) [暗影节点](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L445-L489) [月亮节点](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L563-L608)

## 技能树

`BuildAllData()` 为 `willow` 载入 `skilltree_willow.lua`，登记 `SKILLS` 和 `ORDERS`。按消费端定位修改入口，节点前置、余烬法术及领队刷新链见 [[reference/mechanisms/willow-skilltree|薇洛技能树]]。[公共注册器](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L288-L315) [三组定义](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L1-L6) [返回数据](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L619-L622)

| 分组 | 节点生效后由谁读取 |
|---|---|
| 打火机 | 可控燃烧由点火目标的 `burnable` 读取来源或操作者。打火机的装备回调查装备者技能，配置引导吸火和光圈。余烬掉落由薇洛的世界事件回调发起，法术列表由 `willow_ember` 按持有者技能重建。[燃烧的技能读取](../../../raw/current/scripts/components/burnable.lua#L352-L367) [装备技能](../../../raw/current/scripts/prefabs/lighter.lua#L113-L131) [掉落回调](../../../raw/current/scripts/prefabs/willow.lua#L68-L101) [法术列表](../../../raw/current/scripts/prefabs/willow_ember.lua#L853-L873) |
| 伯尼 | 伯尼的共同逻辑读取玩家的理智阈值与主动迎敌节点。大伯尼接到新领队时刷新速度、自愈和生命。某任领队激活燃烧伯尼时可为大伯尼开放点火入口，换到未学该技能的领队后原入口仍可保留。[节点读取](../../../raw/current/scripts/prefabs/bernie_common.lua#L2-L24) [接到领队](../../../raw/current/scripts/brains/berniebigbrain.lua#L26-L45) [大伯尼刷新](../../../raw/current/scripts/prefabs/bernie_big.lua#L268-L303) [点火入口](../../../raw/current/scripts/prefabs/bernie_big.lua#L344-L347) |
| 亲和 | 首个同阵营节点给薇洛登记同阵营伤害抗性及对异阵营的伤害加成。火焰类节点追加对应的余烬法术，伯尼类节点可让大伯尼取得阵营标签和伤害修正。更换领队时，新旧阵营效果可能并存，详见技能树的[[reference/mechanisms/willow-skilltree#伯尼锁和亲和锁]]。[暗影节点](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L445-L495) [月亮节点](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L563-L614) [阵营标签和伤害修正](../../../raw/current/scripts/prefabs/bernie_big.lua#L306-L341) [阵营净变量更新条件](../../../raw/current/scripts/prefabs/bernie_big.lua#L384-L451) |

狂热焚烧施法成功后挂 `buff_firefrenzy`。薇洛的 `combat.customdamagemultfn` 只有在自己带 `firefrenzy`，且计算伤害时目标的 `burnable` 正在燃烧，才返回 1.25。打火机攻击结束调用的点火回调可为后续伤害创造该条件。[施法](../../../raw/current/scripts/prefabs/willow_ember.lua#L390-L397) [状态标签](../../../raw/current/scripts/prefabs/willow_ember.lua#L1016-L1039) [角色伤害函数](../../../raw/current/scripts/prefabs/willow.lua#L152-L156) [倍率结算](../../../raw/current/scripts/components/combat.lua#L938-L948) [攻击结算顺序](../../../raw/current/scripts/components/combat.lua#L1212-L1225) [武器点火回调](../../../raw/current/scripts/prefabs/lighter.lua#L231-L238) [伤害常量](../../../raw/current/scripts/tuning.lua#L8141-L8142)

## 验证记录

- 源码审阅：Steam build 26797476。2026-12-01 核对角色注册、简中名、角色初始化及固有能力的消费入口，技能细节见角色技能树页。2026-12-02 核对 28 个基础皮肤的宿主、类型、简中名、build 及换装和形态边界。
- 未覆盖：活动专用回调内部、凑齐所有装备和世界条件后的温度与理智实测、皮肤资源渲染和账号库存实测。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/player-characters-index|玩家角色索引]]。
