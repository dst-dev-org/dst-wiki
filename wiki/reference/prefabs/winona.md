---
title: 薇诺娜（winona）
created: 2026-12-01
updated: 2026-12-02
type: prefab
summary: 定位薇诺娜的三维、饥饿制作和黑暗抗性，区分工程设施的制作、部署、遥控与投石机执行，并查 30 项基础皮肤的简中名、生者与鬼魂外观及设施皮肤宿主。
aliases: [winona, 薇诺娜, 薇诺娜基础属性, 饥饿制作, 快速制作, 黑暗首击, 工程设施制作, 便携投石机部署, 薇诺娜技能树, 薇诺娜皮肤, 壁虎薇诺娜之颅, winona_20s, winona_ancient, winona_combatant, winona_cook, winona_factory, winona_formal, winona_formalp, winona_frankenstein, winona_gladiator, winona_grassgecko, winona_grassgecko_d, winona_grassgecko_p, winona_hazard, winona_ice, winona_lunar, winona_magma, winona_masquerade, winona_nature, winona_none, winona_pirate, winona_rose, winona_rosep, winona_shadow, winona_shadowp, winona_spring, winona_survivor, winona_survivorp, winona_victorian, winona_wrestler, winona_yule]
tags: [prefab, creature, recipe, actions, server-client]
dst_build: "steam-buildid:27075228"
sources: [prefabs/winona.lua, prefabs/player_common.lua, languages/chinese_s.po, tuning.lua, components/health.lua, components/hunger.lua, components/sanity.lua, stategraphs/SGwilson.lua, stategraphs/SGwilson_client.lua, components/builder.lua, components/builder_replica.lua, components/grue.lua, components/foodaffinity.lua, components/edible.lua, components/eater.lua, preparedfoods.lua, prefabs/preparedfoods.lua, recipes.lua, actions.lua, componentactions.lua, components/deployable.lua, components/spellbook.lua, components/aoespell.lua, prefabs/winona_catapult.lua, stategraphs/SGwinona_catapult.lua, prefabs/winona_remote.lua, prefabs/winona_spotlight.lua, prefabs/winona_battery_low.lua, prefabs/winona_battery_high.lua, prefabs/skilltree_defs.lua, prefabs/skilltree_winona.lua, prefabs/hats.lua, components/inspectaclesparticipant.lua, prefabs/winona_telebrella.lua, prefabskin.lua, prefabskins.lua, prefabs/skinprefabs.lua, skinsutils.lua, networking.lua, components/wardrobe.lua, components/skinner.lua, prefabs/player_common_extensions.lua, constants.lua, clothing.lua, misc_items.lua, prefabs/grassgekko.lua, skins_defs_data.lua, widgets/redux/craftingmenu_skinselector.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 薇诺娜（winona）

`MakePlayerCharacter("winona", …)` 经共同工厂的 `Prefab(name, fn, assets, prefabs)` 注册角色本体。同版 `STRINGS.NAMES.WINONA` 与角色选择名均为「薇诺娜」。角色工厂的依赖清单另列检查专用镜藏物箱、黑暗痕迹、玫瑰和玫瑰花瓣，分别见 [[reference/prefabs/runtime-inspectacles-boxes|藏物箱]]、[[reference/prefabs/grasspartfx|黑暗痕迹]]、[[reference/prefabs/flowers|玫瑰]] 与 [[reference/prefabs/rose_petals_fx|玫瑰花瓣]]。[角色注册](../../../raw/current/scripts/prefabs/winona.lua#L217) [工厂返回](../../../raw/current/scripts/prefabs/player_common.lua#L2971) [名称](../../../raw/current/scripts/languages/chinese_s.po#L352135-L352137) [角色选择名](../../../raw/current/scripts/languages/chinese_s.po#L330790-L330792) [依赖清单](../../../raw/current/scripts/prefabs/winona.lua#L17-L30)

## 基础属性与固有能力

### 三维与出生配置

公共回调先在 `SetPristine` 前添加 `handyperson`、`fastbuilder` 和 `hungrybuilder`。非主模拟随后从工厂返回。主模拟先装配默认玩家的三项属性组件，随后角色的 `master_postinit` 以 `TUNING.WENDY_*` 再设置本实例。薇诺娜读的是这些名称下的常量，三项数值经同一份本地默认值分别解析为 150、150、200。[公共回调](../../../raw/current/scripts/prefabs/winona.lua#L170-L187) [回调顺序](../../../raw/current/scripts/prefabs/player_common.lua#L2533-L2539) [分端](../../../raw/current/scripts/prefabs/player_common.lua#L2611-L2615) [公共组件](../../../raw/current/scripts/prefabs/player_common.lua#L2756-L2773) [角色设置](../../../raw/current/scripts/prefabs/winona.lua#L189-L200) [常量别名](../../../raw/current/scripts/tuning.lua#L2708-L2710) [数值](../../../raw/current/scripts/tuning.lua#L38-L41)

| 属性 | 常规新生、无技能时的上限与当前值 | 实际设置点 |
|---|---:|---|
| 生命 | 150 点 | `health:SetMaxHealth(TUNING.WENDY_HEALTH)` 写入上限和当前值，随后按生命惩罚刷新。[组件](../../../raw/current/scripts/components/health.lua#L503-L507) |
| 饥饿 | 150 点 | `hunger:SetMax(TUNING.WENDY_HUNGER)` 写入上限和当前值。公共工厂用独立的 `SetRate` 配置基础消耗。[组件](../../../raw/current/scripts/components/hunger.lua#L48-L55) |
| 理智 | 200 点 | `sanity:SetMax(TUNING.WENDY_SANITY)` 写入上限和当前值，再调用 `DoDelta(0)`。[组件](../../../raw/current/scripts/components/sanity.lua#L312-L316) |

常规模式下，角色起始清单有 3 个可靠的胶布 `sewing_tape`。角色回调选择当前模式的清单，缺项用 `default`，玩家的 `OnNewSpawn` 发放该清单并另算首次加入世界的补给。胶布的物品接入见 [[reference/prefabs/repair-supplies|修补用品]]。[清单与选择](../../../raw/current/scripts/prefabs/winona.lua#L25-L30) [赋值](../../../raw/current/scripts/prefabs/winona.lua#L189-L190) [默认数量](../../../raw/current/scripts/tuning.lua#L3463) [发放](../../../raw/current/scripts/prefabs/player_common.lua#L1478-L1487) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L349200-L349202)

### 饥饿制作

- **动作耗时。** 普通 `BUILD` 在配方未指定 `sg_state` 时按 `hungrybuilder` 进入 `dohungrybuild`。主模拟读取当前饥饿比例，低于 `HUNGRY_THRESH = 0.333` 时传给 `dolongaction` 的等待时间为 2 秒并加 `slowaction`，否则薇诺娜凭 `fastbuilder` 使用 0.5 秒。客户端预测也选 `dohungrybuild`，客户端这个状态转入本地 `dolongaction`；饥饿判定与时长以主模拟为准。[主模拟选态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1176-L1184) [饥饿判定](../../../raw/current/scripts/stategraphs/SGwilson.lua#L8084-L8112) [超时与慢动作标签](../../../raw/current/scripts/stategraphs/SGwilson.lua#L8359-L8369) [阈值](../../../raw/current/scripts/tuning.lua#L755) [预测选态](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L468-L476) [预测转态](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L3158-L3161)
- **饥饿扣点。** `ACTIONS.BUILD` 调用主模拟 `builder:DoBuild`。进入饥饿扣点分支要求有 `hungrybuilder`，且当时缺少 `slowaction` 和 `giving` 状态标签。有上次记录时，须同时隔了 **超过 60 秒**、离上次位置 **超过 4 个世界距离单位**，才通过 `hunger:DoDelta(-5)` 并推送 `hungrybuild`。进入该分支就更新时间和位置，即使本次没扣。扣点在拟态材料检查和产物生成之前，后续制作失败也可能已经扣点。Builder 存档保留仍相关的时间与位置，并在加载时恢复。[动作入口](../../../raw/current/scripts/actions.lua#L2622-L2626) [扣点顺序](../../../raw/current/scripts/components/builder.lua#L690-L724) [位移比较与存档](../../../raw/current/scripts/components/builder.lua#L76-L95) [读档](../../../raw/current/scripts/components/builder.lua#L115-L120) [扣点与门槛常量](../../../raw/current/scripts/tuning.lua#L758-L760) [时段常量](../../../raw/current/scripts/tuning.lua#L19-L20)

### 黑暗抗性与蔬菜鸡尾酒

- **黑暗首击。** 角色回调设置 `grue:SetResistance(1)`。组件开始一次黑暗计数时置 `level = 0`。攻击计时届满先递增 `level`，只有超过抗性才施加黑暗伤害、扣理智并触发 `attackedbygrue`，因此第一个到期点触发的是 `resistedgrue`。停止更新会清这次计数，重新开始从零算。二级寻觅暗影的免疫使用独立的技能回调。[角色设置](../../../raw/current/scripts/prefabs/winona.lua#L200) [起止和抗性字段](../../../raw/current/scripts/components/grue.lua#L110-L141) [到期分支](../../../raw/current/scripts/components/grue.lua#L190-L222) [技能回调](../../../raw/current/scripts/prefabs/skilltree_winona.lua#L399-L404)
- **蔬菜鸡尾酒。** `foodaffinity:AddPrefabAffinity("vegstinger", TUNING.AFFINITY_15_CALORIES_MED)` 配置 1.6 倍饥饿收益。菜品基础饥饿是 25 点，无新鲜度等修正时 `edible:GetHunger` 给 40 点，`eater` 还会乘吸收倍率并提交给饥饿组件。[角色亲和](../../../raw/current/scripts/prefabs/winona.lua#L196) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L351420-L351422) [菜品](../../../raw/current/scripts/preparedfoods.lua#L522-L531) [写入食物组件](../../../raw/current/scripts/prefabs/preparedfoods.lua#L113-L118) [基础值和倍率](../../../raw/current/scripts/tuning.lua#L2058-L2071) [亲和取值](../../../raw/current/scripts/components/foodaffinity.lua#L69-L84) [饥饿计算](../../../raw/current/scripts/components/edible.lua#L96-L118) [吸收](../../../raw/current/scripts/components/eater.lua#L223-L224) [提交](../../../raw/current/scripts/components/eater.lua#L245-L255)

### 工程设施的制作、使用和执行

示例为 [[reference/prefabs/winona-catapult|薇诺娜的投石机]] 和 [[reference/prefabs/winona-remote|称手遥控器]]。薇诺娜的聚光灯、发电机和宝石发电机同样各有现场建造和便携物品配方，技能切换两套配方的可用性。[现场配方](../../../raw/current/scripts/recipes.lua#L303-L307) [便携配方与遥控器](../../../raw/current/scripts/recipes.lua#L309-L316)

| 环节 | 实际宿主与门槛 |
|---|---|
| 从制作栏制造 | 原版常规制作入口在 `builder:KnowsRecipe` 检查标签和技能，客户端副本也按相同字段筛选。现场建造的 `winona_catapult` 要有 `handyperson` 且没有 `portableengineer`，使用 placer。学习便携移动后增加 `portableengineer`，启用无 placer 的 `winona_catapult_item` 和 `winona_remote`。主模拟 `DoBuild` 生成配方产物，建筑收 `onbuilt`，物品走库存交付。[制作门槛](../../../raw/current/scripts/components/builder.lua#L869-L888) [菜单和放置](../../../raw/current/scripts/components/builder.lua#L1041-L1055) [建筑放置校验](../../../raw/current/scripts/components/builder.lua#L1113-L1123) [客户端筛选](../../../raw/current/scripts/components/builder_replica.lua#L305-L319) [产物](../../../raw/current/scripts/components/builder.lua#L723-L741) [交付](../../../raw/current/scripts/components/builder.lua#L769-L775) [建筑事件](../../../raw/current/scripts/components/builder.lua#L817-L833) [技能标签](../../../raw/current/scripts/prefabs/skilltree_winona.lua#L125-L140) |
| 部署、手动唤醒、拆除 | 已存在的投石机物品在主模拟用 `deployable.restrictedtag = "handyperson"`，未点便携移动的薇诺娜也能部署。部署回调生成结构并把部署者传给设施初始化。通电后投石机装回 `activatable`，接受手动唤醒，人物的工程标签参与选择动作状态。右键对工程设施出拆除动作要求 `portableengineer`，投石机实例的回调将存活设施折叠成同皮肤的物品并移除结构。[部署门槛](../../../raw/current/scripts/prefabs/winona_catapult.lua#L1261-L1273) [消费部署标签](../../../raw/current/scripts/components/deployable.lua#L89-L106) [生成及部署者](../../../raw/current/scripts/prefabs/winona_catapult.lua#L1227-L1237) [通电后接入](../../../raw/current/scripts/prefabs/winona_catapult.lua#L848-L868) [动作选态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1082-L1106) [右键动作](../../../raw/current/scripts/componentactions.lua#L668-L685) [主模拟拆除](../../../raw/current/scripts/actions.lua#L4586-L4593) [折叠](../../../raw/current/scripts/prefabs/winona_catapult.lua#L199-L207) [设施回调](../../../raw/current/scripts/prefabs/winona_catapult.lua#L299-L304) |
| 遥控器选招与提交 | 遥控器公共端设置 `spellbook` 的 `portableengineer` 门槛，并用 `aoetargeting` 选落点。主模拟安装 `aoespell`，`CASTAOE` 经 `CanCast` 复核标签、持有者、燃料、落点等。遥控器的法术查落点附近有电投石机，只要至少一台通过本招筛选，遥控器向它推送事件后就扣一次燃料。[公共构造和分端](../../../raw/current/scripts/prefabs/winona_remote.lua#L671-L699) [标签消费](../../../raw/current/scripts/components/spellbook.lua#L80-L86) [主模拟组件](../../../raw/current/scripts/prefabs/winona_remote.lua#L713-L733) [动作和复核](../../../raw/current/scripts/actions.lua#L4535-L4543) [CanCast](../../../raw/current/scripts/components/aoespell.lua#L26-L67) [逐台发布与扣费](../../../raw/current/scripts/prefabs/winona_remote.lua#L25-L40) [普通齐射示例](../../../raw/current/scripts/prefabs/winona_remote.lua#L63-L88) |
| 投石机接单、取电和发射 | 唤醒和加速落在投石机实例回调。齐射由其状态机检查开机状态、目标点与生命，再立即进入攻击或排队。进入 `attack` 状态时重查电源、确定弹种并向合格发电机扣燃料。第 21 帧按入场时记录的弹种和大弹标记生成投射物，随后由设施发射。炮台排队或跳过本次指令时，遥控器仍可扣费。[加速](../../../raw/current/scripts/prefabs/winona_catapult.lua#L709-L717) [唤醒](../../../raw/current/scripts/prefabs/winona_catapult.lua#L887-L891) [接单](../../../raw/current/scripts/stategraphs/SGwinona_catapult.lua#L30-L59) [电源重查](../../../raw/current/scripts/stategraphs/SGwinona_catapult.lua#L320-L424) [发射](../../../raw/current/scripts/stategraphs/SGwinona_catapult.lua#L447-L465) [Launch](../../../raw/current/scripts/stategraphs/SGwinona_catapult.lua#L481-L509) |

### 角色基础皮肤

下表 30 项由 `CreatePrefabSkin` 注册为 `base_prefab = "winona"`、`type = "base"`，与 `PREFAB_SKINS.winona` 的成员逐项对应。表中给出生者模式 `normal_skin` 的 build，鬼魂模式 `ghost_skin` 对这 30 项均使用 `ghost_winona_build`。简中皮肤名取 `STRINGS.SKIN_NAMES` 精确同名键的 `msgstr`。[工厂](../../../raw/current/scripts/prefabskin.lua#L4067-L4084) [宿主表](../../../raw/current/scripts/prefabskins.lua#L2610-L2642) [名称读取](../../../raw/current/scripts/skinsutils.lua#L905-L919)

| 皮肤注册键 | 简中名 | 生者 build | 证据 |
|---|---|---|---|
| `winona_20s` | 咆哮者 | `winona_20s` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18391-L18401) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410420-L410422) |
| `winona_ancient` | 古代 | `winona_ancient` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18403-L18413) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410425-L410427) |
| `winona_combatant` | 挑战者 | `winona_combatant` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18463-L18471) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410450-L410452) |
| `winona_cook` | 厨师 | `winona_cook` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18473-L18481) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410455-L410457) |
| `winona_factory` | 工装 | `winona_factory` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18483-L18493) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410460-L410462) |
| `winona_formal` | 贵宾 | `winona_formal` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18495-L18504) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410465-L410467) |
| `winona_formalp` | 贵宾 | `winona_formal` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18506-L18517) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410470-L410472) |
| `winona_frankenstein` | 创造物 | `winona_frankenstein` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18519-L18529) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410475-L410477) |
| `winona_gladiator` | 角斗士 | `winona_gladiator` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18531-L18541) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410480-L410482) |
| `winona_grassgecko` | 草壁虎服装 | `winona_grassgecko` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18543-L18553) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410485-L410487) |
| `winona_grassgecko_d` | 壁虎薇诺娜之颅 | `winona_grassgecko_d` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18555-L18565) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410490-L410492) |
| `winona_grassgecko_p` | 壁虎薇诺娜之颅 | `winona_grassgecko_d` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18567-L18578) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410495-L410497) |
| `winona_hazard` | 防化兵 | `winona_hazard` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18580-L18590) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410500-L410502) |
| `winona_ice` | 下雪 | `winona_ice` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18592-L18602) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410505-L410507) |
| `winona_lunar` | 前往月亮 | `winona_lunar` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18604-L18614) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410510-L410512) |
| `winona_magma` | 岩浆 | `winona_magma` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18616-L18626) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410515-L410517) |
| `winona_masquerade` | 假面舞会 | `winona_masquerade` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18628-L18638) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410520-L410522) |
| `winona_nature` | 绿色系 | `winona_nature` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18640-L18650) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410525-L410527) |
| `winona_none` | 薇诺娜 | `winona` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18652-L18661) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410530-L410532) |
| `winona_pirate` | 江洋大盗 | `winona_pirate` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18663-L18673) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410535-L410537) |
| `winona_rose` | 玫瑰 | `winona_rose` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18675-L18684) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410540-L410542) |
| `winona_rosep` | 玫瑰 | `winona_rose` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18686-L18697) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410545-L410547) |
| `winona_shadow` | 凯旋 | `winona_shadow` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18699-L18708) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410550-L410552) |
| `winona_shadowp` | 凯旋 | `winona_shadow` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18710-L18721) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410555-L410557) |
| `winona_spring` | 春分 | `winona_spring` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18771-L18781) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410580-L410582) |
| `winona_survivor` | 冒险家 | `winona_survivor` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18783-L18792) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410585-L410587) |
| `winona_survivorp` | 冒险家 | `winona_survivor` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18794-L18805) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410590-L410592) |
| `winona_victorian` | 维多利亚 | `winona_victorian` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18807-L18817) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410595-L410597) |
| `winona_wrestler` | 修理工 | `winona_wrestler` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18819-L18829) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410600-L410602) |
| `winona_yule` | 欢乐 | `winona_yule` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18831-L18841) [名称](../../../raw/current/scripts/languages/chinese_s.po#L410605-L410607) |

- **默认与换装。** 出生校验为有效角色直接接受 `winona_none`，其余基础键须通过账号持有权和宿主成员检查。衣柜给自己换装时，把不属于当前角色基础选项的键改成默认键，再分别比较基础皮肤与各服装槽。传给 `SetSkinName` 的空字符串也会归一到默认键，随后按皮肤 Prefab 的 `skins` 表读 build。[出生校验](../../../raw/current/scripts/networking.lua#L214-L223) [角色基础选项](../../../raw/current/scripts/skinsutils.lua#L1460-L1471) [衣柜差量](../../../raw/current/scripts/components/wardrobe.lua#L198-L224) [皮肤赋值](../../../raw/current/scripts/components/skinner.lua#L577-L592)
- **生者与鬼魂。** 变鬼时切到 `ghost_skin`，模式变更按当前皮肤键的映射换 build，网络仍同步原皮肤键及各服装槽。切模式先清衣服符号覆盖，普通生者模式再应用服装，鬼魂模式跳过应用。有复活来源实体，或无来源实体但使用复活怀表时，分支直接调用 `ApplySkinOverrides`。告密的心进入 `reviver_rebirth` 时先用鬼魂外观，公共复活函数随后清除 `playerghost` 标签。该状态在第 88 帧恢复皮肤，退出时也调用 `ApplySkinOverrides`，覆盖提前中断的情况。薇诺娜常规生者模式为 `normal_skin`。[变鬼](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L702-L704) [模式与同步](../../../raw/current/scripts/components/skinner.lua#L459-L482) [服装应用](../../../raw/current/scripts/components/skinner.lua#L43-L57) [着装模式表](../../../raw/current/scripts/constants.lua#L2768-L2780) [复活来源](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L356-L366) [怀表与告密的心](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L392-L411) [清除标签](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L425-L430) [进状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15353-L15379) [第 88 帧](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15382-L15391) [退出恢复](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15412-L15421) [恢复模式](../../../raw/current/scripts/prefabs/player_common.lua#L1825-L1832)
- **草壁虎头部与上衣。** 两项「壁虎薇诺娜之颅」是独立基础键，共用 `winona_grassgecko_d` 的生者 build，肖像借用「草壁虎服装」`winona_grassgecko`。两件「草壁虎造型上衣」`body_winona_grassgecko`、`body_winona_grassgeckop` 是 `body` 槽物品，共用上衣 build，配置躯干和四肢符号覆盖并隐藏 `arm_upper_skin`。`pack_costume_winona` 分别列出头部 `winona_grassgecko_p` 和上衣 `body_winona_grassgeckop`。世界生物另由 [[reference/prefabs/grassgekko|草壁虎]]的 `grassgekko` 工厂注册。[头部配置](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18543-L18578) [肖像读取](../../../raw/current/scripts/skinsutils.lua#L140-L159) [上衣](../../../raw/current/scripts/clothing.lua#L4196-L4224) [上衣名](../../../raw/current/scripts/languages/chinese_s.po#L394140-L394147) [套装](../../../raw/current/scripts/misc_items.lua#L2293-L2305) [生物注册](../../../raw/current/scripts/prefabs/grassgekko.lua#L176)
- **防化兵与假面舞会。** `winona_hazard` 用自己的生者 build，肖像共享自 `wilson_hazard`。后者把它列入 `granted_items`，库存链接也指回威尔逊皮肤。`winona_masquerade` 用自己的生者 build，套装 `pack_winona_masquerade` 另列 `body` 槽的 `body_winona_masquerade`「燕尾礼服与领结」。[防化兵](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18580-L18590) [授予](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18109-L18119) [库存链接](../../../raw/current/scripts/skins_defs_data.lua#L5049) [礼服](../../../raw/current/scripts/clothing.lua#L4260-L4272) [礼服名](../../../raw/current/scripts/languages/chinese_s.po#L394165-L394167) [套装](../../../raw/current/scripts/misc_items.lua#L7141-L7153)

### 工程设施与技能装备的皮肤

- **便携移动改变可制作的皮肤宿主。** 技能通过 `portableengineer` 在现场建造和便携物品配方之间切换，制作皮肤选择器按当前配方的 `product` 查询 `PREFAB_SKINS`，并筛选拥有状态。投石机、聚光灯、发电机和宝石发电机各有两款外观，每款分结构与 `_item` 两键，部署和回收把现有的皮肤 build 与 `skin_id` 带给另一形态。键名、简中名和设施符号的实际应用见 [[reference/prefabs/winona-catapult#投石机皮肤|投石机皮肤]]、[[reference/prefabs/winona-spotlight#聚光灯皮肤|聚光灯皮肤]]与 [[reference/prefabs/winona-batteries#发电机皮肤|发电机皮肤]]。[技能标签](../../../raw/current/scripts/prefabs/skilltree_winona.lua#L125-L140) [两套配方](../../../raw/current/scripts/recipes.lua#L304-L313) [选择器](../../../raw/current/scripts/widgets/redux/craftingmenu_skinselector.lua#L166-L185) [设施宿主表](../../../raw/current/scripts/prefabskins.lua#L2643-L2682)
- **其他技能装备。** 便携移动解锁 [[reference/prefabs/winona-remote|称手遥控器]]。查理和瓦格斯塔夫节点控制 [[reference/prefabs/hats-environment#本页注册分族表|玫瑰色眼镜、检查专用镜]]、[[reference/prefabs/winona-storage-robot|薇机人]]、[[reference/prefabs/umbrella#皮肤|传送伞]]与 [[reference/prefabs/winona-teleport-pad|传送运输站]]的配方。按同版宿主表及皮肤定义中的 `base_prefab` 核对，这些装备与传送站的结构、便携物均无登记的物品皮肤。[技能配方](../../../raw/current/scripts/recipes.lua#L316-L321) [传送伞装备符号](../../../raw/current/scripts/prefabs/winona_telebrella.lua#L52-L65)

## 技能树

公共注册器加载 `prefabs/skilltree_winona.lua`，按层架与查理、瓦格斯塔夫分组。前置条件、实际数值、状态刷新及旧档边界见 [[reference/mechanisms/winona-skilltree|薇诺娜技能树]]。[加载注册](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L289-L310) [分组](../../../raw/current/scripts/prefabs/skilltree_winona.lua#L13-L18)

| 节点分支 | 改变的能力及消费者 |
|---|---|
| 基础工程与便携 | `winona_spotlight_heated`、`winona_spotlight_range` 由聚光灯应用热源和照射范围。节能由发电机跳过空闲负载。便携移动变更配方和拆除，把遥控器带入制作栏，快速充电由落地的装备读取持有者技能。[灯体](../../../raw/current/scripts/prefabs/winona_spotlight.lua#L68-L99) [发电机负载](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L111-L141) [便携节点](../../../raw/current/scripts/prefabs/skilltree_winona.lua#L125-L151) [落地判定](../../../raw/current/scripts/prefabs/winona_remote.lua#L504-L536) |
| 投石机与电源效率 | 开火周期、爆炸半径和燃料效率由设施读取最高等级。精确瞄准和齐射技能分别开放遥控器的定点攻击和加速招式。定点攻击的爆炸等级取施术者技能，平常攻击取投石机缓存级。[投石机](../../../raw/current/scripts/prefabs/winona_catapult.lua#L34-L76) [燃料效率](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L35-L45) [法术选择](../../../raw/current/scripts/prefabs/winona_remote.lua#L282-L350) [施术者等级](../../../raw/current/scripts/stategraphs/SGwinona_catapult.lua#L1-L14) [发射半径](../../../raw/current/scripts/stategraphs/SGwinona_catapult.lua#L447-L465) |
| 查理与瓦格斯塔夫 | 暗影及月亮工程分别解锁向低档、高档发电机投送的特殊燃料，并由高阶节点开放匹配供电的元素遥控。其余分支开放玫瑰色眼镜和查理免疫，或检查专用镜藏物玩法、相应蓝图和传送伞使用。仅查理、瓦格斯塔夫各自的二阶探索节点互斥。[暗影燃料](../../../raw/current/scripts/prefabs/winona_battery_low.lua#L461-L467) [月亮燃料](../../../raw/current/scripts/prefabs/winona_battery_high.lua#L1152-L1169) [元素遥控](../../../raw/current/scripts/prefabs/winona_remote.lua#L102-L146) [帽子技能](../../../raw/current/scripts/prefabs/hats.lua#L5085-L5112) [查理锁与免疫](../../../raw/current/scripts/prefabs/skilltree_winona.lua#L382-L407) [瓦格斯塔夫锁](../../../raw/current/scripts/prefabs/skilltree_winona.lua#L461-L489) [配方](../../../raw/current/scripts/recipes.lua#L317-L321) [藏物品质](../../../raw/current/scripts/components/inspectaclesparticipant.lua#L318-L343) [传送伞使用](../../../raw/current/scripts/prefabs/winona_telebrella.lua#L274-L282) |

## 验证记录

- 2026-12-01 源码审阅，Steam buildid 26797476。核对实际角色注册与简中名、常规初始属性、饥饿制作与黑暗抗性，以及制造、操作、设施执行的分端和节点入口。
- 2026-12-02 同版核对 30 项皮肤的注册、宿主、类型、简中名和生者／鬼魂 build，并核对默认及换装、草壁虎头部与上衣、共享肖像及技能配方和设施皮肤宿主。未运行游戏验证皮肤渲染、账号库存授权或设施换肤过程。
- 活动模式覆盖到角色初始化分支。未核验其活动规则、完整供电和投射物伤害公式，也未运行游戏验证联机表现。

返回 [[index/reference/prefabs/player-characters-index|玩家角色本体]]。
