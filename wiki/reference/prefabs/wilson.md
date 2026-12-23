---
title: 威尔逊（wilson）
created: 2026-12-01
updated: 2026-12-20
type: prefab
summary: 定位威尔逊三维、基础移速与徒手攻击的设置，固有胡须阶段与剃取、食物亲和，以及四组技能的生效入口。收录 27 个主体皮肤及简中名、生者与鬼魂 build、衣柜联动和扫把换胡须。
aliases: [wilson, 威尔逊, 威尔逊基础属性, 威尔逊胡须, 胡须保温, 分级剃须, 培根煎蛋亲和, 威尔逊技能树, 威尔逊皮肤, 威尔逊角色外观, 威尔逊胡须皮肤, 威尔逊防化兵, 大白猪威尔逊, 猪威尔逊面罩, 猪守卫的服饰, wilson_barber, wilson_combatant, wilson_cook, wilson_formal, wilson_formalp, wilson_gladiator, wilson_hazard, wilson_ice, wilson_lunar, wilson_madscience, wilson_magma, wilson_masquerade, wilson_nature, wilson_none, wilson_pigguard, wilson_pigguard_d, wilson_pigguard_p, wilson_pirate, wilson_rose, wilson_rosep, wilson_shadow, wilson_shadowp, wilson_spring, wilson_survivor, wilson_survivorp, wilson_victorian, wilson_yule]
tags: [prefab, creature, tuning, callback]
dst_build: "steam-buildid:27519578"
sources: [prefabs/wilson.lua, prefabs/player_common.lua, prefabs/player_common_extensions.lua, tuning.lua, components/health.lua, components/hunger.lua, components/sanity.lua, components/locomotor.lua, components/combat.lua, components/beard.lua, components/temperature.lua, actions.lua, components/foodaffinity.lua, components/edible.lua, components/eater.lua, preparedfoods.lua, prefabs/preparedfoods.lua, stategraphs/SGwilson.lua, stategraphs/SGwilson_client.lua, prefabs/skilltree_defs.lua, prefabs/skilltree_wilson.lua, widgets/redux/skilltreebuilder.lua, prefabs/torch.lua, recipes.lua, components/builder.lua, languages/chinese_s.po, prefabskins.lua, prefabskin.lua, prefabs/skinprefabs.lua, skins_defs_data.lua, skinsutils.lua, components/skinner.lua, constants.lua, networking.lua, prefabs/wardrobe.lua, components/wardrobe.lua, componentactions.lua, screens/redux/wardrobepopupgridloadout.lua, popupmanager.lua, prefabs/reskin_tool.lua, components/spellcaster.lua, misc_items.lua, clothing.lua, prefabs/pigman.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 威尔逊（wilson）

威尔逊由 `MakePlayerCharacter("wilson", …)` 注册。基础属性沿用玩家工厂和组件的公用设置，胡须和食物亲和由威尔逊的角色回调配置。[注册调用](../../../raw/current/scripts/prefabs/wilson.lua#L170) [角色回调](../../../raw/current/scripts/prefabs/wilson.lua#L145-L168) [简中名称](../../../raw/current/scripts/languages/chinese_s.po#L354835-L354837)

## 基础属性与固有能力

### 基础属性与角色初始化

常规生存模式下，未学习任何技能的威尔逊沿用下列初始设置。公共工厂先执行共同回调 `common_postinit`，非主模拟在 `SetPristine()` 后返回。主模拟装配属性组件后调用威尔逊的 `master_postinit`。调整单个角色的三维或主模拟战斗参数，可在该角色的 `master_postinit` 调用表中接口。直接改 `TUNING.WILSON_*` 会影响共用相应常量的角色。[共同回调](../../../raw/current/scripts/prefabs/player_common.lua#L2538-L2540) [两端分界](../../../raw/current/scripts/prefabs/player_common.lua#L2612-L2616) [角色回调位置](../../../raw/current/scripts/prefabs/player_common.lua#L2925-L2927)

| 属性 | 未学技能的初始值／上限 | 默认常量 | 设置位置与实际字段 |
|---|---|---|---|
| 生命 | 150／150 点 | `TUNING.WILSON_HEALTH` | 工厂调用 `health:SetMaxHealth`，写入 `maxhealth` 和 `currenthealth`，随后按生命惩罚刷新。[工厂](../../../raw/current/scripts/prefabs/player_common.lua#L2757-L2759) [实现](../../../raw/current/scripts/components/health.lua#L504-L508) |
| 饥饿 | 150／150 点 | `TUNING.WILSON_HUNGER` | 工厂调用 `hunger:SetMax`，写入 `max` 和 `current`。另调用 `SetRate(TUNING.WILSON_HUNGER_RATE)` 写入 `hungerrate`，基础消耗为 `calories_per_day / total_day_time = 75 / 480` 饥饿点／秒。饥饿未暂停且当前值大于 0 时，组件按经过秒数及消耗倍率计算本次尝试扣减的量。[工厂](../../../raw/current/scripts/prefabs/player_common.lua#L2764-L2769) [设置](../../../raw/current/scripts/components/hunger.lua#L48-L55) [日长](../../../raw/current/scripts/tuning.lua#L19-L20) [扣减](../../../raw/current/scripts/components/hunger.lua#L146-L154) |
| 理智 | 200／200 点 | `TUNING.WILSON_SANITY` | 工厂调用 `sanity:SetMax`，写入 `max` 和 `current`，再调用 `DoDelta(0)`。[工厂](../../../raw/current/scripts/prefabs/player_common.lua#L2772-L2774) [实现](../../../raw/current/scripts/components/sanity.lua#L312-L316) |
| 基础移速 | 步行 4、奔跑 6 世界单位／秒 | `TUNING.WILSON_WALK_SPEED`、`TUNING.WILSON_RUN_SPEED` | `locomotor` 构造时设置 `walkspeed`、`runspeed`，`ConfigurePlayerLocomotor` 再写入同一组公用值。要让单个角色的基础移速覆盖同时用于主模拟和客户端移动预测，可在 `common_postinit` 设置 `ExtraConfigurePlayerLocomotor`，它在公用值写入后执行。[数值](../../../raw/current/scripts/tuning.lua#L503-L504) [构造](../../../raw/current/scripts/components/locomotor.lua#L301-L302) [玩家配置](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L22-L37) [主模拟](../../../raw/current/scripts/prefabs/player_common.lua#L2682-L2683) [移动预测](../../../raw/current/scripts/prefabs/player_common.lua#L877-L896) |
| 徒手基础伤害 | 10 点 | `TUNING.UNARMED_DAMAGE` | 工厂调用 `combat:SetDefaultDamage`，写入 `defaultdamage`。无武器且没有坐骑提供战斗伤害时以此为基数，再应用战斗修正。[数值](../../../raw/current/scripts/tuning.lua#L346) [工厂](../../../raw/current/scripts/prefabs/player_common.lua#L2687-L2688) [设置](../../../raw/current/scripts/components/combat.lua#L220-L222) [取基础伤害](../../../raw/current/scripts/components/combat.lua#L889-L910) [乘区](../../../raw/current/scripts/components/combat.lua#L938-L946) |
| 攻击最小间隔与基础距离 | 最小间隔 0.4 秒，攻击与命中距离各 2 世界单位 | `TUNING.WILSON_ATTACK_PERIOD`、`TUNING.DEFAULT_ATTACK_RANGE` | 工厂调用 `SetAttackPeriod` 设置 `min_attack_period`，供冷却检查使用。`SetRange` 只传一个距离，同时写入 `attackrange`、`hitrange`。实际距离判定还会加目标物理半径。[间隔数值](../../../raw/current/scripts/tuning.lua#L43) [距离数值](../../../raw/current/scripts/tuning.lua#L108) [工厂](../../../raw/current/scripts/prefabs/player_common.lua#L2693-L2694) [间隔与冷却](../../../raw/current/scripts/components/combat.lua#L118-L127) [距离设置](../../../raw/current/scripts/components/combat.lua#L146-L149) [距离计算](../../../raw/current/scripts/components/combat.lua#L1022-L1035) |

三维常量分别取自 `wilson_health`、`wilson_hunger`、`wilson_sanity`。三维上限接口也会重设当前值，给已经受伤或饥饿的角色动态调上限时要考虑这一副作用。`wilson_attack` 在本版为 `34 × 1 = 34`，导出为公用常量 `TUNING.BASE_SURVIVOR_ATTACK`。威尔逊的徒手基础伤害由表中的 `TUNING.UNARMED_DAMAGE` 设置。[三维定义](../../../raw/current/scripts/tuning.lua#L38-L41) [常量导出](../../../raw/current/scripts/tuning.lua#L118-L122) [攻击基准定义](../../../raw/current/scripts/tuning.lua#L31-L37) [攻击基准导出](../../../raw/current/scripts/tuning.lua#L116)

### 胡须生长、保温与剃取

`common_postinit` 预置 `bearded` 标签。主模拟的 `master_postinit` 添加 `beard`，把 `prize` 设为 `beardhair`，通过 `AddCallback(day, fn)` 登记三个生长阶段。组件初始 `daysgrowth = 0`、`bits = 0`，开始监听世界 `cycles`；未暂停且无生长技能时，每次世界日更新推进一格，在命中登记值时调用对应函数。因此表中的 4、8、16 是从零起算的**累计生长进度**。阶段回调同时设置胡须符号与毛量；同一进度只保存一个回调，扩展时应保留需要的原有赋值。[角色标签](../../../raw/current/scripts/prefabs/wilson.lua#L75-L78) [组件与阶段登记](../../../raw/current/scripts/prefabs/wilson.lua#L152-L158) [初始化与开始生长](../../../raw/current/scripts/components/beard.lua#L48-L60) [日更新](../../../raw/current/scripts/components/beard.lua#L7-L34) [监听](../../../raw/current/scripts/components/beard.lua#L69-L78) [登记实现](../../../raw/current/scripts/components/beard.lua#L168-L170)

| 胡须阶段 | 累计进度 | 角色回调 | 当前毛量 `bits` | 胡须基础保温值 | 成功剃一次 |
|---|---:|---|---:|---:|---|
| 无胡须 | 0–3 | 初始或重置 | 0 | 0 | 返回 `false, "NOBITS"` |
| 短胡须 | 4–7 | `OnGrowShortBeard` | 1 | 15 | 变为无胡须，掉 1 份 |
| 中胡须 | 8–15 | `OnGrowMediumBeard` | 3 | 45 | 退到短胡须，掉 2 份 |
| 长胡须 | 16 及以上 | `OnGrowLongBeard` | 9 | 135 | 退到中胡须，掉 6 份 |

**保温。** 表中数值是 `beard:GetInsulation()` 在原版角色、无技能时的返回值。计算式为 `bits × INSULATION_PER_BEARD_BIT × insulation_factor × 技能倍率`，后两项此时均为 1。每点毛量的基础保温值为 `INSULATION_PER_BEARD_BIT = seg_time × 0.5 = 30 × 0.5 = 15`，其中 `seg_time` 是一天中的一段时长，单位为秒。只调整威尔逊胡须的隔温强度可改此实例的 `insulation_factor`，保留阶段、外观和剃取产量。温度组件将同一数值**加到冬季保温、从夏季保温扣除**，与其他来源合计后两项最低均为 0。[阶段阈值与回调](../../../raw/current/scripts/prefabs/wilson.lua#L95-L130) [毛量常量](../../../raw/current/scripts/tuning.lua#L7632-L7636) [时间分段](../../../raw/current/scripts/tuning.lua#L19-L20) [每点保温](../../../raw/current/scripts/tuning.lua#L2274) [计算](../../../raw/current/scripts/components/beard.lua#L81-L93) [温度消费](../../../raw/current/scripts/components/temperature.lua#L274-L278) [下限](../../../raw/current/scripts/components/temperature.lua#L302)

**剃须。** `ACTIONS.SHAVE` 将带 `shaver` 的工具、执行者交给目标的 `beard:Shave`。实现回退到前一阶段，按剃前和剃后的 `bits` 差值逐份生成胡须，抛到角色身边。满胡须连续剃三次依次掉 6、2、1 份。成功自剃且有 `sanity` 时每次调用 `DoDelta(10)`；由他人剃须时跳过这次理智恢复。最后刷新胡须库存并发出 `shaved`，威尔逊监听此事件，将待机动画设为 `idle_wilson`。[动作入口](../../../raw/current/scripts/actions.lua#L2834-L2843) [无毛拒绝](../../../raw/current/scripts/components/beard.lua#L107-L115) [回退阶段](../../../raw/current/scripts/components/beard.lua#L118-L144) [掉落与自剃恢复](../../../raw/current/scripts/components/beard.lua#L146-L165) [理智常量](../../../raw/current/scripts/tuning.lua#L2044) [待机回调](../../../raw/current/scripts/prefabs/wilson.lua#L141-L143) [事件登记](../../../raw/current/scripts/prefabs/wilson.lua#L160-L163)

**清理与恢复。** 死亡事件调用威尔逊的 `EmptyBeard`。若胡须装备槽中有袋子，先调用袋子的 `container:DropEverything()` 将袋内物品掉到地上，再调用 `beard_sack:Remove()` 移除袋子本身。鬼魂复活事件 `ms_respawnedfromghost` 才调用 `beard:Reset()`，清空生长进度、加速累加量和毛量，执行角色的 `onreset` 清除胡须符号并刷新库存。单独调用 `Reset()` 会跳过剃须奖励。读档以已存进度回放阶段回调，换肤也会回放；新增阶段回调里的副作用应能安全重复执行。组件的扩展示例见 [[reference/components/beard#典型接入|胡须保温倍率]]。[死亡清袋](../../../raw/current/scripts/prefabs/wilson.lua#L133-L139) [复活监听](../../../raw/current/scripts/components/beard.lua#L38-L57) [重置实现](../../../raw/current/scripts/components/beard.lua#L172-L180) [清除符号](../../../raw/current/scripts/prefabs/wilson.lua#L90-L92) [读档回放](../../../raw/current/scripts/components/beard.lua#L192-L213) [换肤回放](../../../raw/current/scripts/components/beard.lua#L220-L227)

### 食物亲和与其他角色配置

- **培根煎蛋。** 主模拟回调用 `foodaffinity:AddPrefabAffinity("baconeggs", TUNING.AFFINITY_15_CALORIES_HUGE)` 注册 1.2 倍饥饿收益。食物先算新鲜度等倍率，再把角色亲和乘入 `edible:GetHunger(eater)`。新鲜培根煎蛋的基础饥饿值为 75，因此无其他修正时该接口返回 90；最终入账还要经 `eater` 的吸收与 `hunger` 的当前上限。[角色配置](../../../raw/current/scripts/prefabs/wilson.lua#L145-L152) [简中名称](../../../raw/current/scripts/languages/chinese_s.po#L341715-L341717) [菜品配置](../../../raw/current/scripts/preparedfoods.lua#L172-L181) [赋给食物组件](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L118) [基础值与亲和倍率](../../../raw/current/scripts/tuning.lua#L2073-L2082) [亲和取值](../../../raw/current/scripts/components/foodaffinity.lua#L69-L79) [倍率结算](../../../raw/current/scripts/components/edible.lua#L96-L118) [实际吸收](../../../raw/current/scripts/components/eater.lua#L223-L224) [提交饥饿变化](../../../raw/current/scripts/components/eater.lua#L245-L255) [饥饿值上限](../../../raw/current/scripts/components/hunger.lua#L107)
- **工程设备动作。** 共同回调给威尔逊加 `scientist`。对带 `engineering` 标签的目标执行 `ACTIVATE` 时，服务端在目标有 `activatable` 的条件下为他选择 `dolongaction`；客户端预测也按这个标签选相同状态。同时缺少 `scientist` 和 `handyperson` 的角色在此分支使用 `dolongestaction`。[人物标签](../../../raw/current/scripts/prefabs/wilson.lua#L75) [服务端动作分支](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1087-L1100) [预测端分支](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L398-L406)
- **初始物品。** `start_inv` 从各模式的 `TUNING.GAMEMODE_STARTING_ITEMS` 提取 `WILSON` 子表；主模拟按当前模式选择，缺项回退到 `default`。威尔逊的默认角色清单为空。排查新生角色身上的物品时还要看 `OnNewSpawn`，首次加入较晚的世界可能另领季节补给。[角色收集配置](../../../raw/current/scripts/prefabs/wilson.lua#L22-L27) [选择模式](../../../raw/current/scripts/prefabs/wilson.lua#L145-L148) [默认清单](../../../raw/current/scripts/tuning.lua#L3458-L3463) [发放入口](../../../raw/current/scripts/prefabs/player_common.lua#L1478-L1487)

### 角色主体外观

以下 27 个皮肤键均属于 `PREFAB_SKINS.wilson`，由 `CreatePrefabSkin` 登记为 `base_prefab = "wilson"`、`type = "base"`。皮肤 prefab 的实体构造函数为 `nil`，威尔逊本体由角色工厂注册。各款的 `ghost_skin` 均为 `ghost_wilson_build`。表中简中名取各键的 `STRINGS.SKIN_NAMES`。[宿主表](../../../raw/current/scripts/prefabskins.lua#L2574-L2603) [皮肤工厂](../../../raw/current/scripts/prefabskin.lua#L4074-L4098) [名称入口](../../../raw/current/scripts/skinsutils.lua#L968-L974) [理发师译名](../../../raw/current/scripts/languages/chinese_s.po#L413575-L413577) [挑战者至欢乐译名](../../../raw/current/scripts/languages/chinese_s.po#L413665-L413792) [注册一](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18233-L18393) [注册二](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18395-L18457) [注册三](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18459-L18574)

| 主体皮肤键 | 简中名 | 生者 build（`normal_skin`） | 联动胡须键（`linked_beard`） |
|---|---|---|---|
| `wilson_barber` | 理发师 | `wilson_barber` | `wilson_beard_barber` |
| `wilson_combatant` | 挑战者 | `wilson_combatant` | — |
| `wilson_cook` | 厨师 | `wilson_cook` | — |
| `wilson_formal` | 贵宾 | `wilson_formal` | `wilson_beard_formal` |
| `wilson_formalp` | 贵宾 | `wilson_formal` | `wilson_beard_formal` |
| `wilson_gladiator` | 角斗士 | `wilson_gladiator` | `wilson_beard_gladiator` |
| `wilson_hazard` | 防化兵 | `wilson_hazard` | — |
| `wilson_ice` | 下雪 | `wilson_ice` | `wilson_beard_ice` |
| `wilson_lunar` | 前往月亮 | `wilson_lunar` | `wilson_beard_lunar` |
| `wilson_madscience` | 疯狂科学家 | `wilson_madscience` | `wilson_beard_madscience` |
| `wilson_magma` | 岩浆 | `wilson_magma` | `wilson_beard_magma` |
| `wilson_masquerade` | 假面舞会 | `wilson_masquerade` | `wilson_beard_masquerade` |
| `wilson_nature` | 绿色系 | `wilson_nature` | `wilson_beard_nature` |
| `wilson_none` | 威尔逊 | `wilson` | — |
| `wilson_pigguard` | 猪守卫的服饰 | `wilson_pigguard` | `wilson_beard_pigguard` |
| `wilson_pigguard_d` | 猪威尔逊面罩 | `wilson_pigguard_d` | `wilson_beard_pigguard` |
| `wilson_pigguard_p` | 猪威尔逊面罩 | `wilson_pigguard_d` | `wilson_beard_pigguard` |
| `wilson_pirate` | 江洋大盗 | `wilson_pirate` | `wilson_beard_pirate` |
| `wilson_rose` | 玫瑰 | `wilson_rose` | `wilson_beard_rose` |
| `wilson_rosep` | 玫瑰 | `wilson_rose` | `wilson_beard_rose` |
| `wilson_shadow` | 凯旋 | `wilson_shadow` | `wilson_beard_shadow` |
| `wilson_shadowp` | 凯旋 | `wilson_shadow` | `wilson_beard_shadow` |
| `wilson_spring` | 春分 | `wilson_spring` | `wilson_beard_spring` |
| `wilson_survivor` | 冒险家 | `wilson_survivor` | `wilson_beard_survivor` |
| `wilson_survivorp` | 冒险家 | `wilson_survivor` | `wilson_beard_survivor` |
| `wilson_victorian` | 维多利亚 | `wilson_victorian` | `wilson_beard_victorian` |
| `wilson_yule` | 欢乐 | `wilson_yule` | `wilson_beard_yule` |

- **默认与模式。** 服务端校验有效原版角色的出生请求时直接接受 `wilson_none`。其他主体皮肤须归该玩家所有且列入 `PREFAB_SKINS.wilson`。`skinner:SetSkinName` 把空串归为 `wilson_none`，再从登记读模式表。生者使用 `normal_skin`，变鬼时切换 `ghost_skin`，通常的复活入口调用 `ApplySkinOverrides` 恢复生者模式。`SetSkinMode` 按模式选 build 交给 `AnimState:SetSkin`，网络仍记录皮肤键和服装槽。服装符号在允许服装的模式重新应用，`ghost_skin` 不在该表中。[出生校验](../../../raw/current/scripts/networking.lua#L214-L223) [生者初设](../../../raw/current/scripts/networking.lua#L249-L259) [取皮肤表](../../../raw/current/scripts/components/skinner.lua#L577-L592) [模式与网络](../../../raw/current/scripts/components/skinner.lua#L459-L482) [动画分支](../../../raw/current/scripts/components/skinner.lua#L43-L57) [服装模式](../../../raw/current/scripts/constants.lua#L2767-L2779) [变鬼](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L702-L706) [复活来源](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L356-L366) [怀表与告密的心分支](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L392-L411) [告密的心恢复](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15472-L15479) [恢复模式](../../../raw/current/scripts/prefabs/player_common.lua#L1825-L1832)
- **同名与共用 build。** 贵宾、玫瑰、凯旋、冒险家各有两个独立库存键。每对共用生者 build 与联动胡须，原款为 `HeirloomElegant`，`p` 款为 `Elegant`、`Woven`。两个猪威尔逊面罩同样各有键，共用 `wilson_pigguard_d` 生者 build。按原键查所有权，按 build 查动画资源。[同 build 分别登记](../../../raw/current/scripts/skins_defs_data.lua#L4005-L4027)
- **大白猪题材。** `wilson_pigguard` 是自有生者 build 的 `Event` 主体外观。两款面罩同为 `COSTUME` 主体外观，肖像指向 `wilson_pigguard`，`_d` 为 `HeirloomElegant`，`_p` 为 `Elegant`、`Woven`。三款都联动「猪威尔逊胡须」`wilson_beard_pigguard`。两件同名「猪守卫造型上衣」`body_wilson_pigguard`、`body_wilson_pigguardp` 属 `CLOTHING` 的 `body` 槽并共用前者的 build。`pack_costume_wilson` 的产出分列 `_p` 面罩、胡须、`p` 款上衣。世界中的 `pigguard`（猪人守卫）由自己的生物工厂注册，见 [[reference/prefabs/pigman#注册与构造|猪人守卫]]。[三款登记](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18406-L18444) [胡须译名](../../../raw/current/scripts/languages/chinese_s.po#L413625-L413627) [上衣登记](../../../raw/current/scripts/clothing.lua#L4017-L4045) [上衣译名](../../../raw/current/scripts/languages/chinese_s.po#L397265-L397272) [套件内容](../../../raw/current/scripts/misc_items.lua#L2280-L2292) [猪人守卫](../../../raw/current/scripts/prefabs/pigman.lua#L1047-L1049)
- **防化兵肖像与库存关联。** `wilson_hazard` 的宿主是 `wilson`。`granted_items` 列出 17 个其他角色的防化兵键，库存逐项向 `wilson_hazard` 登记 `AddSkinLinkInput`。它们借用 `wilson_hazard` 的肖像，各自的 `base_prefab` 和 `normal_skin` 仍取各自登记。例如薇洛是 `willow`／`willow_hazard`，旺达另有自身的年轻和年老 build。顺着 `share_bigportrait_name` 取肖像时才跟到威尔逊的肖像配置。[威尔逊登记](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18305-L18315) [库存关联](../../../raw/current/scripts/skins_defs_data.lua#L5084-L5129) [薇洛登记](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18017-L18027) [旺达登记](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14914-L14925) [肖像解析](../../../raw/current/scripts/skinsutils.lua#L140-L159)

#### 衣柜与胡须换肤

- **衣柜自用。** 普通 [[reference/prefabs/wardrobe#打开衣柜与提交|衣柜]] 默认独占。开柜受视线、燃烧、占用及角色状态限制，离开范围或失去视线时退出。衣柜皮肤由设施自身的外观初始化处理，`wardrobe_armoire` 也沿用同一会话配置。玩家界面提交前检查在线或离线皮肤支持，以及皮肤归属和服装有效性。主模拟要求玩家正使用该柜、处在 `openwardrobe` 且有 `skinner`。不属于角色主体清单的 `base` 回退到 `wilson_none`，再按与当前装扮的差异写入主体与四个服装槽。弹窗校验检查五个可选字符串。[动作与视线](../../../raw/current/scripts/actions.lua#L2801-L2825) [默认与门禁](../../../raw/current/scripts/components/wardrobe.lua#L18-L33) [开柜](../../../raw/current/scripts/components/wardrobe.lua#L109-L148) [距离与视线](../../../raw/current/scripts/components/wardrobe.lua#L302-L317) [设施装配](../../../raw/current/scripts/prefabs/wardrobe.lua#L113-L118) [衣柜自身换肤](../../../raw/current/scripts/prefabskin.lua#L1587-L1588) [界面提交](../../../raw/current/scripts/screens/redux/wardrobepopupgridloadout.lua#L202-L216) [参数格式](../../../raw/current/scripts/popupmanager.lua#L105-L107) [会话监听](../../../raw/current/scripts/components/wardrobe.lua#L35-L51) [候选](../../../raw/current/scripts/skinsutils.lua#L1514-L1525) [差量与写入](../../../raw/current/scripts/components/wardrobe.lua#L198-L296)
- **主体联动与阶段符号。** 威尔逊启用 `beard.is_skinnable`。衣柜变更主体时，`SetSkinName` 默认尝试表中的 `linked_beard`。玩家持有该胡须键才联动，否则改回基础胡须。17 个独立胡须键由 `MISC_ITEMS` 定义为 `beard` 类型，并列入 `PREFAB_SKINS.wilson_beard`。`Beard:SetSkin` 记录皮肤名，按现有生长进度回放阶段回调。短、中、长阶段分别用 `beard_short`、`beard_medium`、`beard_long` 覆盖 `beard` 符号，有皮肤用 `OverrideSkinSymbol`，否则用基础 build `beard`。无胡须时没有阶段回调，重置则清符号。加载主体皮肤时传 `skip_beard_setup = true`，胡须皮肤名另由 `beard` 存读。[角色标记与阶段](../../../raw/current/scripts/prefabs/wilson.lua#L152-L158) [联动所有权](../../../raw/current/scripts/components/skinner.lua#L598-L611) [胡须目录](../../../raw/current/scripts/prefabskins.lua#L2604-L2623) [胡须类型](../../../raw/current/scripts/misc_items.lua#L11748-L11882) [三阶段替换](../../../raw/current/scripts/prefabs/wilson.lua#L95-L130) [清符号](../../../raw/current/scripts/prefabs/wilson.lua#L90-L92) [胡须存读及回放](../../../raw/current/scripts/components/beard.lua#L182-L227) [主体读档](../../../raw/current/scripts/components/skinner.lua#L847-L861)
- **清洁扫把单独选胡须。** [[reference/prefabs/role-tools#清洁扫把皮肤与换肤特效|清洁扫把]] 显式对原版玩家施法时，经 `CASTSPELL` 与 `CanCast`，只接受同 `userid` 且有可换肤 `beard` 的玩家目标，还检查目标重定向、归属、禁选等。直接从物品栏无目标使用时，通用 `CanCast` 允许 `canusefrominventory`，再由施法回调把目标设为操作者本人。实际候选按 `wilson_beard` 键取缓存或遍历清单，扫描检查禁选项、活动锁、目标过滤及候选所有权。施法延迟到 0 秒任务，目标、扫把和持有者仍有效时调用 `beard:SetSkin`，`nil` 可用于回到基础胡须。扫把自身的皮肤键则用于选择施法特效。[库存动作](../../../raw/current/scripts/componentactions.lua#L2963-L2980) [动作到施法](../../../raw/current/scripts/actions.lua#L3466-L3472) [通用预检](../../../raw/current/scripts/components/spellcaster.lua#L152-L199) [扫把组件配置](../../../raw/current/scripts/prefabs/reskin_tool.lua#L392-L398) [自身目标与候选预检](../../../raw/current/scripts/prefabs/reskin_tool.lua#L284-L327) [无目标与实际选取](../../../raw/current/scripts/prefabs/reskin_tool.lua#L207-L236) [胡须候选](../../../raw/current/scripts/prefabs/reskin_tool.lua#L115-L204) [延迟应用](../../../raw/current/scripts/prefabs/reskin_tool.lua#L252-L261)
- **待机与玩法。** 长须剃成中须后，`shaved` 将 `customidleanim` 设为 `idle_wilson`。随后换肤回放中须回调，可将其改为 `idle_wilson_beard`。回放仍按当前档写入毛量。剃须按毛量差掉 `beardhair`，保温按毛量和技能倍率计算，生长加速与胡须袋仍按相应技能和阶段条件判定。[阶段与剃后待机](../../../raw/current/scripts/prefabs/wilson.lua#L103-L163) [剃取](../../../raw/current/scripts/components/beard.lua#L107-L165) [换肤与选袋](../../../raw/current/scripts/components/beard.lua#L220-L266) [生长加速](../../../raw/current/scripts/components/beard.lua#L7-L34) [保温](../../../raw/current/scripts/components/beard.lua#L81-L93) [待机状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L4450-L4470)

## 技能树

`prefabs/skilltree_defs.lua` 按角色名加载 `prefabs/skilltree_wilson.lua` 并注册节点。调整前置关系看该树的节点、连线和锁；调整获得技能后的行为，按下表定位读取技能的组件或物品。界面按面板名的大写键从 `STRINGS.SKILLTREE.PANELS` 取标题。[注册入口](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L299-L310) [面板顺序](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L3-L9) [标题读取](../../../raw/current/scripts/widgets/redux/skilltreebuilder.lua#L522-L526) [火炬](../../../raw/current/scripts/languages/chinese_s.po#L369390-L369392) [炼金术](../../../raw/current/scripts/languages/chinese_s.po#L369270-L369272) [胡须](../../../raw/current/scripts/languages/chinese_s.po#L369290-L369292) [亲和](../../../raw/current/scripts/languages/chinese_s.po#L369275-L369277)

| 面板 | 激活后改变什么 | 模组开发入口 |
|---|---|---|
| 火炬 | `wilson_torch_1…3` 降低燃料消耗，`4…6` 增大火光范围，`7` 开放右键投掷。 | 火炬装备时读取持有者技能并刷新燃料倍率和光效范围，卸下时清监听及倍率。威尔逊自己的 `GetPointSpecialActions` 在右键且物品同时带 `torch`、`special_action_toss` 时向已学第七节点的角色提供 `TOSS`。[物品名称](../../../raw/current/scripts/languages/chinese_s.po#L353285-L353287) [效果实现](../../../raw/current/scripts/prefabs/torch.lua#L77-L111) [装备刷新](../../../raw/current/scripts/prefabs/torch.lua#L162-L164) [卸下刷新](../../../raw/current/scripts/prefabs/torch.lua#L180-L186) [技能常量](../../../raw/current/scripts/tuning.lua#L7078-L7085) [角色动作](../../../raw/current/scripts/prefabs/wilson.lua#L29-L44) |
| 炼金术 | 普通制作模式下，`wilson_alchemy_1` 开放木头与树枝转化，后续节点开放宝石、矿材和生物材料等配方。 | 配方的 `builder_skill` 指定所需节点，`builder` 在普通制作模式下查询技能。`product`、`numtogive` 与原料表决定转化结果。例如 3 树枝可换 1 木头，反向 1 木头给 2 树枝。[根节点](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L16-L29) [木材与宝石配方](../../../raw/current/scripts/recipes.lua#L1472-L1483) [矿材与生物材料](../../../raw/current/scripts/recipes.lua#L1485-L1503) [技能门禁](../../../raw/current/scripts/components/builder.lua#L869-L880) [读取产量](../../../raw/current/scripts/components/builder.lua#L747) [单件与堆叠交付](../../../raw/current/scripts/components/builder.lua#L769-L775) |
| 胡须 | `wilson_beard_1…3` 改保温倍率；`4…6` 增加每次日更新的生长进度，两条支线分别取自身已激活的最高档。胡须贮藏术 `wilson_beard_7` 另行开放收纳。 | 改倍率或加速看 `beard:GetInsulation`、`OnDayComplete` 和 `TUNING.SKILLS`。贮藏术激活时调用 `UpdateBeardInventory`，当技能已激活且毛量达到 1／3／9 时，按最高达到的阈值在 `EQUIPSLOTS.BEARD` 装备对应袋子。已满胡须但未激活该节点，或已激活但尚无毛量，均无袋。袋体配置见 [[reference/prefabs/pouch-bags#注册与构造|胡须袋]]。[读取保温档](../../../raw/current/scripts/components/beard.lua#L81-L92) [推进进度](../../../raw/current/scripts/components/beard.lua#L12-L31) [技能常量](../../../raw/current/scripts/tuning.lua#L7088-L7095) [节点回调](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L311-L324) [选袋与装备](../../../raw/current/scripts/components/beard.lua#L253-L281) |
| 亲和 | `wilson_allegiance_shadow` 与 `wilson_allegiance_lunar` 互斥；所选阵营提供同阵营来源的伤害抗性、对另一阵营目标的伤害加成和相应转化配方。 | 节点的 `onactivate` 写角色标签并向 `damagetyperesist`、`damagetypebonus` 登记修正，`ondeactivate` 按同一来源撤销。相关配方另由 `builder_skill` 筛选。[暗影互斥锁](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L360-L375) [暗影回调](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L388-L408) [月亮互斥锁](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L431-L446) [月亮回调](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L459-L479) [专属配方](../../../raw/current/scripts/recipes.lua#L1505-L1510) |

各节点、前置条件与具体生效位置见 [[reference/mechanisms/wilson-skilltree|威尔逊技能树]]。

## 验证记录

- 源码审阅于 2026-12-01 至 2026-12-02，Steam buildid 26797476。已核对常规威尔逊的三维、饥饿消耗、基础移速与徒手攻击设置，胡须阶段与剃取差值、季节保温的正负方向、食物亲和与工程动作、四组技能的主要消费者，以及 27 个主体皮肤、关联胡须与服装、动画模式和换肤入口。
- 皮肤资源的画面表现、发放与库存后端规则、工具皮肤完整目录及其他防化兵角色的专属模式应用未展开。
- 未运行游戏。属性、掉落量、倍率与外观应用依源码推导，未实测多人同步、活动模式、离线库存或模组叠加效果。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/player-characters-index|玩家角色本体]]。
