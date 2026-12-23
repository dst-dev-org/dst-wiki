---
title: 韦斯（wes）
created: 2026-12-01
updated: "2026-12-20"
type: prefab
summary: 定位韦斯的三维、气球制作与成品装备、工作与战斗倍率、猎犬分配和雷击判定，以及 29 个角色主体外观键、简中名和生者／鬼魂 build。本版未注册韦斯技能树。
aliases: [wes, 韦斯, 韦斯基础属性, 韦斯气球制作, 气球制作条件, balloonomancer, 韦斯猎犬权重, 韦斯技能树, 韦斯角色外观, 韦斯皮肤, 曼德拉韦斯妆, wes_clown, wes_combatant, wes_cook, wes_dessert, wes_formal, wes_formalp, wes_gladiator, wes_harlequin, wes_hazard, wes_ice, wes_lunar, wes_magma, wes_mandrake, wes_mandrake_d, wes_mandrake_p, wes_masquerade, wes_nature, wes_none, wes_pirate, wes_rose, wes_rosep, wes_shadow, wes_shadowp, wes_survivor, wes_survivorp, wes_victorian, wes_western, wes_wrestler, wes_yule]
tags: [prefab, creature, tuning, callback]
dst_build: "steam-buildid:27519578"
sources: [prefabs/wes.lua, prefabs/player_common.lua, tuning.lua, components/health.lua, components/hunger.lua, components/sanity.lua, recipes.lua, components/builder.lua, components/inventory.lua, actions.lua, stategraphs/SGwilson.lua, stategraphs/SGwilson_client.lua, prefabs/balloons_empty.lua, prefabs/balloon.lua, prefabs/balloonspeed.lua, prefabs/balloonparty.lua, prefabs/balloonvest.lua, prefabs/hats.lua, components/equippable.lua, prefabs/balloons_common.lua, components/finiteuses.lua, components/weapon.lua, components/combat.lua, components/temperature.lua, components/grogginess.lua, components/foodaffinity.lua, components/edible.lua, components/eater.lua, preparedfoods_warly.lua, components/houndedtarget.lua, components/hounded.lua, components/playerlightningtarget.lua, components/weather.lua, componentutil.lua, prefabs/skilltree_defs.lua, skilltreedata.lua, languages/chinese_s.po, prefabskin.lua, prefabskins.lua, prefabs/skinprefabs.lua, skinsutils.lua, components/skinner.lua, prefabs/player_common_extensions.lua, constants.lua, clothing.lua, misc_items.lua, prefabs/mandrake_inactive.lua, prefabs/mandrake_active.lua, prefabs/mandrake_planted.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 韦斯（wes）

`prefabs/wes.lua` 通过 `MakePlayerCharacter("wes", …)` 注册韦斯。该文件只返回这一个角色注册，起点物品另有各自的注册文件。角色选择和检查名使用同版简中「韦斯」。[角色工厂调用](../../../raw/current/scripts/prefabs/wes.lua#L14-L19) [注册入口](../../../raw/current/scripts/prefabs/wes.lua#L82) [工厂返回值](../../../raw/current/scripts/prefabs/player_common.lua#L2972) [角色名](../../../raw/current/scripts/languages/chinese_s.po#L333415-L333417) [检查名](../../../raw/current/scripts/languages/chinese_s.po#L354795-L354797)

## 基础属性与固有能力

### 三维与初始化

公共玩家工厂先在两端调用 `common_postinit`，主模拟在 `SetPristine()` 后继续安装组件并写入公共默认值，最后调用韦斯的 `master_postinit` 覆盖三维。[共同回调](../../../raw/current/scripts/prefabs/player_common.lua#L2538-L2540) [主模拟分界](../../../raw/current/scripts/prefabs/player_common.lua#L2612-L2616) [默认上限](../../../raw/current/scripts/prefabs/player_common.lua#L2757-L2774) [角色回调时机](../../../raw/current/scripts/prefabs/player_common.lua#L2925-L2927) [韦斯覆写](../../../raw/current/scripts/prefabs/wes.lua#L49-L51)

| 属性 | 常规生存的初始当前值／上限（点） | 设置与消费 |
|---|---:|---|
| 生命 | 75／75 | `WES_HEALTH` 取公共基准 150 的一半。`health:SetMaxHealth` 写入当前值与上限，再按生命惩罚刷新。[实现](../../../raw/current/scripts/components/health.lua#L504-L508) |
| 饥饿 | 75／75 | `WES_HUNGER` 取公共基准 150 的一半。`hunger:SetMax` 重设当前值与上限，基础消耗速率仍取公共工厂的 `WILSON_HUNGER_RATE`。[接口](../../../raw/current/scripts/components/hunger.lua#L48-L55) [速率设置](../../../raw/current/scripts/prefabs/player_common.lua#L2764-L2766) |
| 理智 | 75／75 | `WES_SANITY` 取公共基准 200 的 0.375 倍。`sanity:SetMax` 重设当前值与上限，再调用 `DoDelta(0)`。[实现](../../../raw/current/scripts/components/sanity.lua#L312-L316) |

表中数值是新角色初始化时的值。模组在游玩途中调用同样的设置接口，也会连带重设当前值。[公共基准](../../../raw/current/scripts/tuning.lua#L38-L40) [韦斯常量](../../../raw/current/scripts/tuning.lua#L2725-L2731)

### 气球由谁制作、谁能装备？

韦斯在 `common_postinit` 获得 `balloonomancer`。主模拟按模式挑选 `GAMEMODE_STARTING_ITEMS` 的 `WES` 表，未命中时回退 `DEFAULT`。默认的角色物品表给一件 [[reference/prefabs/balloons-empty|一堆气球]]，公共工厂在新角色生成时发放。[角色标签与模式](../../../raw/current/scripts/prefabs/wes.lua#L14-L36) [默认物品表](../../../raw/current/scripts/tuning.lua#L3458-L3468) [新角色发放](../../../raw/current/scripts/prefabs/player_common.lua#L1478-L1483)

- **制作资格。** 六条配方均为 `TECH.NONE`。自由建造关闭时，制作菜单在已知配方分支调用 `KnowsRecipe`，尝试原型制作时查 `CanLearn`，两者都会检查建造者的 `balloonomancer` 标签。自由建造开启且成品未被皮肤选择表排除时，`KnowsRecipe` 在查标签前通过，菜单可沿已知配方分支调用 `MakeRecipe`。两端的 `BUILD` 动作选择配方指定的 `makeballoon` 状态，主模拟在超时后执行缓冲动作。模组直接接入 `DoBuild` 时需自行处理制作资格，该接口的入口检查配方、皮肤，以及已缓冲制作或通过材料检查。[配方](../../../raw/current/scripts/recipes.lua#L372-L377) [菜单流](../../../raw/current/scripts/components/builder.lua#L1041-L1055) [原型制作分支](../../../raw/current/scripts/components/builder.lua#L1079-L1080) [自由建造判定](../../../raw/current/scripts/components/builder.lua#L841-L849) [标签判断](../../../raw/current/scripts/components/builder.lua#L869-L880) [学习判定](../../../raw/current/scripts/components/builder.lua#L954-L969) [动作入口](../../../raw/current/scripts/components/builder.lua#L629-L639) [主模拟状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1181-L1189) [客户端状态](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L472-L480) [超时执行](../../../raw/current/scripts/stategraphs/SGwilson.lua#L8997-L9001) [DoBuild](../../../raw/current/scripts/components/builder.lua#L657-L661)
- **材料与消耗。** 常规的非自由、未缓冲制作中，一堆气球的配方用量是 4 个水球。制作气球、迅捷气球、派对气球、充气背心或气球帽时，建造者的可用材料中须查到至少 1 件一堆气球，纳入制作检索的已打开容器也可提供。该材料的配方用量是 0，扣料清单会跳过它。每个成品扣 5 点理智，材料检查用向上取整的当前理智与 5 比较。自由建造直接通过 `HasIngredients`，并在 `RemoveIngredients` 中跳过扣料和理智消耗。若配方已标记为缓冲制作，`DoBuild` 入口会直接通过材料门槛。原版菜单的 `BufferBuild` 只为有 `placer` 的配方生成该标记，六条气球配方均无 `placer`。普通气球和派对气球使用 `dropitem`。[配方](../../../raw/current/scripts/recipes.lua#L372-L377) [简中品名](../../../raw/current/scripts/languages/chinese_s.po#L341725-L341752) [材料检查](../../../raw/current/scripts/components/builder.lua#L922-L937) [容器范围](../../../raw/current/scripts/components/inventory.lua#L1530-L1548) [扣料清单](../../../raw/current/scripts/components/builder.lua#L500-L515) [理智门槛](../../../raw/current/scripts/components/builder.lua#L606-L610) [理智扣除](../../../raw/current/scripts/components/builder.lua#L576-L577) [自由建造扣料分支](../../../raw/current/scripts/components/builder.lua#L546-L549) [缓冲制作入口](../../../raw/current/scripts/components/builder.lua#L657-L659) [缓冲标记门槛](../../../raw/current/scripts/components/builder.lua#L1131-L1140)
- **成品装备。** 没有 `balloonomancer` 的玩家拿到这五种成品后，仍可按普通装备条件使用。装备检查读取成品自己的 `restrictedtag`，这五种成品均未设置该字段。共享手持回调在装备者身上设置外观，并接上受击掉落。气球帽自身的 `insulated` 提供绝缘。气球堆的作祟回调直接检查道具组件和随机判定，另走 [[reference/components/balloonmaker]]。成品的爆裂与装卸见 [[reference/prefabs/role-tools#气球与共享回调|气球与共享回调]]。[装备检查](../../../raw/current/scripts/components/inventory.lua#L1266-L1280) [角色标签检查](../../../raw/current/scripts/components/equippable.lua#L147-L161) [气球](../../../raw/current/scripts/prefabs/balloon.lua#L92-L94) [迅捷气球](../../../raw/current/scripts/prefabs/balloonspeed.lua#L161-L171) [派对气球](../../../raw/current/scripts/prefabs/balloonparty.lua#L111-L113) [背心](../../../raw/current/scripts/prefabs/balloonvest.lua#L78-L85) [气球帽](../../../raw/current/scripts/prefabs/hats.lua#L1394-L1420) [手持回调](../../../raw/current/scripts/prefabs/balloons_common.lua#L93-L112) [作祟回调](../../../raw/current/scripts/prefabs/balloons_empty.lua#L62-L67)

### 工作、攻击与耐久

韦斯在主模拟给砍伐、采掘、锤击分别登记 `0.75` 的 `workmultiplier` 和 `efficientuser`。`DoToolWork` 用前者折算交给 `workable` 的工作量，`finiteuses:OnUsedAsItem` 用后者折算该动作已有定义的工具损耗。调工作量和调损耗要改各自的来源。生存模式中，角色另将 `combat.damagemultiplier` 设为 `0.75`。使用武器攻击时，符合武器的普通耐久扣减条件才会读取 `efficientuser` 的 `ATTACK` 倍率 `0.75`。骑乘且无武器时，`CalcDamage` 可转用坐骑的战斗倍率。熔炉模式的角色初始化走专用回调。[角色配置](../../../raw/current/scripts/prefabs/wes.lua#L63-L79) [常量](../../../raw/current/scripts/tuning.lua#L2728-L2731) [工作量](../../../raw/current/scripts/actions.lua#L1704-L1724) [工具损耗](../../../raw/current/scripts/components/finiteuses.lua#L101-L112) [武器损耗](../../../raw/current/scripts/components/weapon.lua#L105-L119) [攻击的基础倍率](../../../raw/current/scripts/components/combat.lua#L871-L879) [骑乘分支](../../../raw/current/scripts/components/combat.lua#L901-L910) [伤害计算](../../../raw/current/scripts/components/combat.lua#L938-L946)

### 猎犬、雷击与生存修正

- **猎犬波。** `master_postinit` 以 `wes_misfortune` 在 [[reference/components/houndedtarget]] 写入 `2.0` 倍目标权重与偷犬来源。常规合并波中，玩家须先进入本波且初算数量大于 0，才参与分配。组内每只猎犬按各玩家的 `sqrt(初算数量) × 目标权重` 抽选归属。如果本波存在偷犬者且某组核定犬数超过组人数，会从该组转出等于该组人数的份额，再在全波偷犬者之间限额分配。单人的延迟波按生存年龄另算数量。`WES_LUCK` 对应的 `SetLuckSource` 在该角色工厂被注释。[角色设置](../../../raw/current/scripts/prefabs/wes.lua#L32-L47) [目标权重常量](../../../raw/current/scripts/tuning.lua#L2731) [组件读值](../../../raw/current/scripts/components/houndedtarget.lua#L12-L17) [波次候选](../../../raw/current/scripts/components/hounded.lua#L254-L266) [权重与偷犬者登记](../../../raw/current/scripts/components/hounded.lua#L281-L289) [分配与限额](../../../raw/current/scripts/components/hounded.lua#L297-L337) [延迟波](../../../raw/current/scripts/components/hounded.lua#L343-L356)
- **雷击。** `playerlightningtarget` 的基础候选概率从公共 `0.3` 变为 `0.6`。组件先乘上自身的命中修正，天气组件对合格的一般候选走幸运判定。防雷实体或避雷针可优先接管雷击。选中韦斯后，默认击中处理还查生命状态和装备绝缘。[角色设置](../../../raw/current/scripts/prefabs/wes.lua#L61) [概率定义](../../../raw/current/scripts/tuning.lua#L655-L657) [组件倍率](../../../raw/current/scripts/components/playerlightningtarget.lua#L13-L26) [候选](../../../raw/current/scripts/components/weather.lua#L649-L659) [幸运判定](../../../raw/current/scripts/componentutil.lua#L2237-L2247) [处理优先级](../../../raw/current/scripts/components/weather.lua#L676-L682) [一般候选与拦截](../../../raw/current/scripts/components/weather.lua#L701-L721) [绝缘处理](../../../raw/current/scripts/components/playerlightningtarget.lua#L3-L9)
- **保温和昏沉。** 冬季、夏季固有保温各从 `-TUNING.INSULATION_TINY`（`-30`）起算，`temperature:GetInsulation` 加上对应装备和其他贡献后，各自以 0 为下限。非免疫时，`grogginess:OnUpdate` 每次更新扣 `0.0075` 点昏沉量，公共默认扣 `0.01`，该扣减按更新次数计。[角色配置](../../../raw/current/scripts/prefabs/wes.lua#L55-L59) [基础时间](../../../raw/current/scripts/tuning.lua#L19) [保温量](../../../raw/current/scripts/tuning.lua#L2269) [保温合计](../../../raw/current/scripts/components/temperature.lua#L254-L266) [下限](../../../raw/current/scripts/components/temperature.lua#L302) [昏沉调值](../../../raw/current/scripts/tuning.lua#L2729) [默认调值](../../../raw/current/scripts/tuning.lua#L3168) [昏沉更新](../../../raw/current/scripts/components/grogginess.lua#L280-L284)

### 食物亲和与哑剧表现

- **鲜果可丽饼。** `foodaffinity` 为 `freshfruitcrepes` 登记饥饿收益倍率 `1.1`。`GetAffinity` 分别收集食物自身的 `prefab`、调味菜原型、`edible.foodtype` 和食物标签命中的倍率。类型或标签可独立命中。有命中时返回其中最大值，无命中时返回 `nil`。`edible:GetHunger` 将返回的亲和倍率乘入新鲜度计算所得的系数。原版韦斯吃一份新鲜的鲜果可丽饼时，基础饥饿值 `150` 经亲和后由 `GetHunger` 返回 `165`。实际补入量还受进食结算和饥饿上限约束。生命与理智的食用结算各走自己的接口。[角色配置](../../../raw/current/scripts/prefabs/wes.lua#L53) [菜品](../../../raw/current/scripts/preparedfoods_warly.lua#L180-L188) [简中品名](../../../raw/current/scripts/languages/chinese_s.po#L345745-L345747) [饥饿值](../../../raw/current/scripts/tuning.lua#L2075) [亲和值](../../../raw/current/scripts/tuning.lua#L2083) [原型匹配](../../../raw/current/scripts/components/foodaffinity.lua#L56-L58) [亲和查找](../../../raw/current/scripts/components/foodaffinity.lua#L69-L99) [收益计算](../../../raw/current/scripts/components/edible.lua#L96-L118) [进食倍率](../../../raw/current/scripts/components/eater.lua#L223-L224) [食用结算](../../../raw/current/scripts/components/eater.lua#L248-L255) [饥饿上限](../../../raw/current/scripts/components/hunger.lua#L104-L107)
- **哑剧状态。** `common_postinit` 设置 `mime` 并追加闲置动画资源。玩家状态机在可播放台词动作时读取 `mime`，例如舞台表演进入 `acting_mime`，普通闲置且未触发近距离检查和重物限制时进 `mime`。角色的随机闲置也可由 `customidlestate` 导向 `wes_funnyidle`。[角色配置](../../../raw/current/scripts/prefabs/wes.lua#L21-L34) [说话事件分支](../../../raw/current/scripts/stategraphs/SGwilson.lua#L2173-L2195) [自定义闲置](../../../raw/current/scripts/stategraphs/SGwilson.lua#L4450-L4472) [韦斯闲置状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L4494-L4498)

### 角色主体外观

下表 29 个键均在 `PREFAB_SKINS.wes` 中列出，并由 `CreatePrefabSkin` 登记为 `base_prefab = "wes"`、`type = "base"`。生者 build 取 `normal_skin`，鬼魂 build 均为 `ghost_wes_build`。简中列逐项对应 `STRINGS.SKIN_NAMES` 的 `msgstr`。`wes_none` 是默认主体外观键，生者 build 是 `wes`，其简中显示名为「韦斯」。[宿主清单](../../../raw/current/scripts/prefabskins.lua#L2478-L2509) [皮肤工厂](../../../raw/current/scripts/prefabskin.lua#L4074-L4092) [显示名读取](../../../raw/current/scripts/skinsutils.lua#L959-L973) [默认注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17303-L17314) [空键回退](../../../raw/current/scripts/components/skinner.lua#L577-L591)

| 主体皮肤键 | 简中名 | 生者 build | 注册 |
|---|---|---|---|
| `wes_clown` | [小丑](../../../raw/current/scripts/languages/chinese_s.po#L413155-L413157) | `wes_clown` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17078-L17090) |
| `wes_combatant` | [挑战者](../../../raw/current/scripts/languages/chinese_s.po#L413160-L413162) | `wes_combatant` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17092-L17102) |
| `wes_cook` | [厨师](../../../raw/current/scripts/languages/chinese_s.po#L413165-L413167) | `wes_cook` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17104-L17113) |
| `wes_dessert` | [甜点](../../../raw/current/scripts/languages/chinese_s.po#L413170-L413172) | `wes_dessert` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17115-L17125) |
| `wes_formal` | [贵宾](../../../raw/current/scripts/languages/chinese_s.po#L413175-L413177) | `wes_formal` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17127-L17138) |
| `wes_formalp` | [贵宾](../../../raw/current/scripts/languages/chinese_s.po#L413180-L413182) | `wes_formal` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17140-L17153) |
| `wes_gladiator` | [角斗士](../../../raw/current/scripts/languages/chinese_s.po#L413185-L413187) | `wes_gladiator` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17155-L17167) |
| `wes_harlequin` | [愚人](../../../raw/current/scripts/languages/chinese_s.po#L413190-L413192) | `wes_harlequin` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17169-L17180) |
| `wes_hazard` | [防化兵](../../../raw/current/scripts/languages/chinese_s.po#L413195-L413197) | `wes_hazard` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17182-L17192) |
| `wes_ice` | [下雪](../../../raw/current/scripts/languages/chinese_s.po#L413200-L413202) | `wes_ice` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17194-L17205) |
| `wes_lunar` | [前往月亮](../../../raw/current/scripts/languages/chinese_s.po#L413205-L413207) | `wes_lunar` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17207-L17218) |
| `wes_magma` | [岩浆](../../../raw/current/scripts/languages/chinese_s.po#L413210-L413212) | `wes_magma` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17220-L17232) |
| `wes_mandrake` | [曼德拉草的服饰](../../../raw/current/scripts/languages/chinese_s.po#L413215-L413217) | `wes_mandrake` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17234-L17245) |
| `wes_mandrake_d` | [曼德拉韦斯妆](../../../raw/current/scripts/languages/chinese_s.po#L413220-L413222) | `wes_mandrake_d` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17247-L17259) |
| `wes_mandrake_p` | [曼德拉韦斯妆](../../../raw/current/scripts/languages/chinese_s.po#L413225-L413227) | `wes_mandrake_d` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17261-L17274) |
| `wes_masquerade` | [假面舞会](../../../raw/current/scripts/languages/chinese_s.po#L413230-L413232) | `wes_masquerade` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17276-L17287) |
| `wes_nature` | [绿色系](../../../raw/current/scripts/languages/chinese_s.po#L413235-L413237) | `wes_nature` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17289-L17301) |
| `wes_none` | [韦斯](../../../raw/current/scripts/languages/chinese_s.po#L413240-L413242) | `wes` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17303-L17314) |
| `wes_pirate` | [江洋大盗](../../../raw/current/scripts/languages/chinese_s.po#L413245-L413247) | `wes_pirate` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17316-L17328) |
| `wes_rose` | [玫瑰](../../../raw/current/scripts/languages/chinese_s.po#L413250-L413252) | `wes_rose` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17330-L17341) |
| `wes_rosep` | [玫瑰](../../../raw/current/scripts/languages/chinese_s.po#L413255-L413257) | `wes_rose` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17343-L17356) |
| `wes_shadow` | [凯旋](../../../raw/current/scripts/languages/chinese_s.po#L413260-L413262) | `wes_shadow` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17358-L17369) |
| `wes_shadowp` | [凯旋](../../../raw/current/scripts/languages/chinese_s.po#L413265-L413267) | `wes_shadow` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17371-L17384) |
| `wes_survivor` | [冒险家](../../../raw/current/scripts/languages/chinese_s.po#L413270-L413272) | `wes_survivor` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17386-L17397) |
| `wes_survivorp` | [冒险家](../../../raw/current/scripts/languages/chinese_s.po#L413275-L413277) | `wes_survivor` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17399-L17412) |
| `wes_victorian` | [维多利亚](../../../raw/current/scripts/languages/chinese_s.po#L413280-L413282) | `wes_victorian` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17414-L17426) |
| `wes_western` | [狂奔者](../../../raw/current/scripts/languages/chinese_s.po#L413285-L413287) | `wes_western` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17428-L17439) |
| `wes_wrestler` | [情圣](../../../raw/current/scripts/languages/chinese_s.po#L413290-L413292) | `wes_wrestler` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17441-L17453) |
| `wes_yule` | [欢乐](../../../raw/current/scripts/languages/chinese_s.po#L413295-L413297) | `wes_yule` | [源码](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17455-L17467) |

#### 外观模式与共享 build

- **皮肤键和动画 build。** `skinner:SetSkinName` 保留所选皮肤键，从该键的 `Prefabs[skin_name].skins` 拷贝模式表。`SetSkinMode` 取当前模式的 build 应用到 `AnimState`，网络仍以原键同步。表中五对同名外观各保留两个注册，配对中的 `wes_formalp`、`wes_mandrake_p`、`wes_rosep`、`wes_shadowp`、`wes_survivorp` 各有指向同组生者 build 的 `build_name_override`。两种「曼德拉韦斯妆」还共享「曼德拉草的服饰」的肖像名，后者有自己的生者 build。[皮肤键与模式表](../../../raw/current/scripts/components/skinner.lua#L577-L591) [动画与网络](../../../raw/current/scripts/components/skinner.lua#L459-L482) [曼德拉三项注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L17234-L17274)
- **鬼魂与复活。** 常规转为鬼魂时，玩家公用流程先把动画 bank 切到 `ghost`，再用原皮肤键选 `ghost_skin`。动画会清除服装符号覆写，服装槽记录仍在。带复活来源的分支、复活怀表分支及告密的心进入的 `reviver_rebirth` 状态，均经 `ApplySkinOverrides` 恢复外观，韦斯的默认恢复模式为 `normal_skin`，可重新应用服装。[转为鬼魂](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L702-L709) [服装符号](../../../raw/current/scripts/components/skinner.lua#L43-L57) [服装模式表](../../../raw/current/scripts/constants.lua#L2767-L2779) [带复活来源](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L356-L366) [怀表与告密的心](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L392-L411) [告密的心状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15470-L15479) [恢复模式](../../../raw/current/scripts/prefabs/player_common.lua#L1825-L1832)

#### 同题材服装、曼德拉草与气球装备

- **角色服装与道具皮肤。** `body_wes_mandrake`、`body_wes_mandrakep`、`body_wes_harlequin` 是 `CLOTHING` 的 `body` 槽条目，经 `skinner:SetClothing` 应用。`body_wes_mandrakep` 复用 `body_wes_mandrake` 的服装 build，曼德拉草套装的清单分别列出主体键 `wes_mandrake_p` 和服装键 `body_wes_mandrakep`。同为愚人题材的 `tophat_harlequin` 则是 `tophat` 的 `item` 皮肤，归 [[reference/prefabs/hats-event#皮肤|帽饰皮肤]]。[曼德拉草上衣](../../../raw/current/scripts/clothing.lua#L3222-L3246) [套装清单](../../../raw/current/scripts/misc_items.lua#L2241-L2252) [愚人服装](../../../raw/current/scripts/clothing.lua#L3173-L3184) [服装入口](../../../raw/current/scripts/components/skinner.lua#L646-L659) [高礼帽皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L12939-L12949)
- **曼德拉草实体。** 韦斯的三项曼德拉题材外观归 `wes`。世界的 `mandrake_planted`、`mandrake_active` 和物品 `mandrake`、`cookedmandrake` 分别由各自工厂注册，见 [[reference/prefabs/mandrake|曼德拉草与熟曼德拉草]]。`backpack_mandrake` 与 `backpack_mandrake_resurrected` 是 [[reference/prefabs/backpack|背包]] 的 `item` 皮肤。[植物](../../../raw/current/scripts/prefabs/mandrake_planted.lua#L76) [活体](../../../raw/current/scripts/prefabs/mandrake_active.lua#L198) [物品](../../../raw/current/scripts/prefabs/mandrake_inactive.lua#L149-L150) [背包皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L1651-L1670)
- **气球物品与装备表现。** 本版的宿主表和 `CreatePrefabSkin` 注册中，`balloons_empty`、`balloon`、`balloonspeed`、`balloonparty`、`balloonvest`、`balloonhat` 均无同宿主条目。普通气球的形状和染色由道具工厂与共享函数设置，手持表现由道具生成的 `balloon_held_child` 承接，见 [[reference/prefabs/role-tools#气球与共享回调|气球与共享回调]]。气球帽 `balloonhat` 是用 `hat_balloon` build 的头部装备，默认戴上时覆写装备者的 `swap_hat`。配方用到的 [[reference/prefabs/waterballoon|水球]] 有自己的 `item` 皮肤 `waterballoon_insect`（爆虫水球）。[气球形状](../../../raw/current/scripts/prefabs/balloon.lua#L23-L28) [染色调用](../../../raw/current/scripts/prefabs/balloon.lua#L90) [染色函数](../../../raw/current/scripts/prefabs/balloons_common.lua#L13-L16) [手持子体](../../../raw/current/scripts/prefabs/balloons_common.lua#L93-L102) [帽名与 build](../../../raw/current/scripts/prefabs/hats.lua#L16-L20) [帽工厂](../../../raw/current/scripts/prefabs/hats.lua#L188-L199) [装备槽](../../../raw/current/scripts/prefabs/hats.lua#L226-L230) [气球帽穿戴](../../../raw/current/scripts/prefabs/hats.lua#L1365-L1366) [帽子符号](../../../raw/current/scripts/prefabs/hats.lua#L30-L38) [气球帽注册入口](../../../raw/current/scripts/prefabs/hats.lua#L8341) [水球皮肤](../../../raw/current/scripts/prefabs/skinprefabs.lua#L15440-L15447) [译名](../../../raw/current/scripts/languages/chinese_s.po#L412405-L412407)

## 技能树

Steam buildid 26797476 的原版注册表 `SKILLTREE_CHARACTERS` 没有 `wes`。`BuildAllData` 按该表加载 `prefabs/skilltree_<character>` 并注册节点。玩家公共工厂依然挂 `skilltreeupdater`，校验器在查不到角色定义时直接返回 `false`。韦斯的气球资格来自共同回调添加的标签，猎犬、雷击、工作和饮食修正由主模拟初始化即刻设置。[原版注册名单与装载](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L279-L315) [公共组件](../../../raw/current/scripts/prefabs/player_common.lua#L2517-L2519) [无定义时的校验](../../../raw/current/scripts/skilltreedata.lua#L386-L390) [固有资格](../../../raw/current/scripts/prefabs/wes.lua#L21-L25) [主模拟修正](../../../raw/current/scripts/prefabs/wes.lua#L38-L73)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。韦斯新增“甜点”，主体外观共 29 项，鬼魂沿用原外观。仅静态核对，未实机测试。
- 源码审阅：Steam buildid 26797476。2026-12-01 核验角色注册、简中名、三维、固有修正及消费端、气球材料和装备条件、原版技能注册。2026-12-02 增核 28 个主体外观的注册、译名、build、模式切换和相关服装、实体与装备的归属。
- 未覆盖：熔炉和暴食模式的完整玩法、气球成品各自的耐久和存档、模组追加技能树后的联网行为、皮肤资源的实际观感和账号获取条件。
- 游戏运行：未运行。动作表现、外观切换、装备效果与概率结论据源码审阅。

返回 [[index/reference/prefabs/player-characters-index|玩家角色本体]]。
