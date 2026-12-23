---
title: "沃特（wurt）"
created: "2026-12-01"
updated: "2026-12-20"
type: prefab
summary: "沃特的三维和生者外观随全分片鱼人王状态切换。查 20 个主体皮肤的常态、有王和鬼魂 build，以及鱼人招募、素食、鱼类保鲜和技能树入口。"
aliases: [wurt, 沃特, 沃特基础属性, 沃特鱼人王形态, 沃特招募鱼人, 沃特素食, 沃特鱼类保鲜, 沃特沼泽加速, 沃特皮肤, 基础沃特, 毒菌蟾蜍服装, 沃特菌蟾蜍帽, wurt_ancient, wurt_cave, wurt_formal, wurt_hazard, wurt_ice, wurt_lunar, wurt_masquerade, wurt_nature, wurt_none, wurt_pirate, wurt_rose, wurt_shadow, wurt_squid, wurt_survivor, wurt_toadstool, wurt_toadstool_d, wurt_toadstool_p, wurt_victorian, wurt_western, wurt_yule]
tags: [prefab, creature, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/wurt.lua, prefabs/player_common.lua, prefablist.lua, languages/chinese_s.po, tuning.lua, constants.lua, components/health.lua, components/hunger.lua, components/sanity.lua, components/eater.lua, components/foodaffinity.lua, components/edible.lua, components/itemaffinity.lua, components/preserver.lua, components/perishable.lua, components/reader.lua, components/locomotor.lua, components/combat.lua, components/leader.lua, components/trader.lua, components/builder.lua, components/mermkingmanager.lua, components/shard_mermkingwatcher.lua, prefabs/merm.lua, prefabs/mermking.lua, prefabs/frog.lua, prefabs/pigman.lua, prefabs/skilltree_defs.lua, recipes.lua, prefabskins.lua, prefabskin.lua, prefabs/skinprefabs.lua, skinsutils.lua, components/skinner.lua, prefabs/player_common_extensions.lua, stategraphs/SGwilson.lua, stategraphs/SGwilsonghost.lua, prefabs/skilltree_wurt.lua, clothing.lua, prefabs/toadstool.lua, prefabs/toadstool_cap.lua, prefabs/wurt_terraform_item.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 沃特（wurt）

## 基础属性与固有能力

常规生存的玩家本体由 `prefabs/wurt.lua` 以 `MakePlayerCharacter("wurt", ...)` 构造，公共工厂返回相应名字的 Prefab，原版加载表列出 `wurt`。简中 `STRINGS.NAMES.WURT` 为「沃特」。角色的共同回调装标签与表现，主模拟回调装玩法。出生物品按模式选 `TUNING.GAMEMODE_STARTING_ITEMS`，`DEFAULT.WURT` 为空表，公共新生入口消费该列表。[角色注册](../../../raw/current/scripts/prefabs/wurt.lua#L878) · [公共工厂](../../../raw/current/scripts/prefabs/player_common.lua#L2972) · [加载表](../../../raw/current/scripts/prefablist.lua#L1518) · [简中](../../../raw/current/scripts/languages/chinese_s.po#L355365-L355367) · [回调与背包](../../../raw/current/scripts/prefabs/wurt.lua#L633-L665) · [默认物品表](../../../raw/current/scripts/tuning.lua#L3472-L3479) · [新生发放](../../../raw/current/scripts/prefabs/player_common.lua#L1480-L1485)

| 属性 | 未点技能时，无王 → 有王 | 实际设置点与单位 |
|---|---|---|
| 生命上限 | 150 → 250 点 | `UpdateStats` 调用 `health:SetMaxHealth` 后恢复生命比例，比例以未扣生命惩罚的上限为基准，最终仍经组件限幅。[写入](../../../raw/current/scripts/prefabs/wurt.lua#L124-L141) · [取比例](../../../raw/current/scripts/components/health.lua#L478-L484) · [写比例](../../../raw/current/scripts/components/health.lua#L551-L553) · [生命限幅](../../../raw/current/scripts/components/health.lua#L566-L582) |
| 饥饿上限 | 200 → 250 点 | `hunger:SetMax` 后恢复原饥饿比例。基础消耗沿用公共工厂的 `WILSON_HUNGER_RATE`，即每游戏日 75 点，王位回调改变容量。[工厂](../../../raw/current/scripts/prefabs/player_common.lua#L2764-L2767) · [日耗定义](../../../raw/current/scripts/tuning.lua#L118-L122) · [每日点数](../../../raw/current/scripts/tuning.lua#L38-L41) · [写入](../../../raw/current/scripts/prefabs/wurt.lua#L124-L141) · [饥饿比例](../../../raw/current/scripts/components/hunger.lua#L94-L100) |
| 理智上限 | 150 → 200 点 | `sanity:SetMax` 后恢复原理智比例，理智组件按自身模式与惩罚结算。[写入](../../../raw/current/scripts/prefabs/wurt.lua#L124-L141) · [组件](../../../raw/current/scripts/components/sanity.lua#L288-L316) |

公共工厂先设默认三维，再调用专属 `master_postinit`。沃特在初始化时安排零延迟任务，按当时 `HasKingAnywhere()` 的结果静默选择 `RoyalUpgrade` 或 `RoyalDowngrade`，两组数值取自 `WURT_*` 与 `WURT_*_KINGBONUS`。运行中的 `onmermkingcreated_anywhere`／`onmermkingdestroyed_anywhere` 可先取消这个初始任务，再更新三维及 `royal` 外观。读档的 `OnPreLoad` 暂存比例供一次 `UpdateStats` 消费，之后切换从组件取当前比例。例如无惩罚时 150 上限下的 75 点生命，变为 250 上限下的 125 点，仍为一半。[公共三维](../../../raw/current/scripts/prefabs/player_common.lua#L2757-L2774) · [公共存读档接线](../../../raw/current/scripts/prefabs/player_common.lua#L2925-L2942) · [角色存读档](../../../raw/current/scripts/prefabs/wurt.lua#L374-L392) · [王位处理](../../../raw/current/scripts/prefabs/wurt.lua#L124-L184) · [监听与初始任务](../../../raw/current/scripts/prefabs/wurt.lua#L677-L708) · [三维配置](../../../raw/current/scripts/tuning.lua#L4699-L4707)

`HasKingAnywhere()` 先查本分片仍存活的王，再查分片监听器。这个固有形态按全分片王位信号刷新，无需沃特亲自立王或靠近王座。贡品的技能授权及随从增益见 [[reference/mechanisms/wurt-skilltree#贡品如何影响沃特和随从|贡品如何影响沃特和随从]]，立王与鱼类交易见 [[reference/prefabs/mermking|鱼人之王]]。[王位查询](../../../raw/current/scripts/components/mermkingmanager.lua#L282-L295) · [主分片同步](../../../raw/current/scripts/components/shard_mermkingwatcher.lua#L13-L46) · [分片变更事件](../../../raw/current/scripts/components/shard_mermkingwatcher.lua#L207-L212)

### 鱼人阵营与收礼招募

- **关系与识别。** `merm` 让沃特通过普通鱼人的阵营收礼门槛，并进入普通猪人的主动索敌候选，普通青蛙和月亮青蛙的主动搜索则排除该标签。青蛙被攻击后仍有另设目标的反击回调。`mermfluent` 让鱼人对话在本地玩家为沃特时选用翻译文本。沃特受击且能以攻击者为目标时，还会尝试向附近鱼人共享仇恨，筛掉玩家与木乃伊，最终还经过 `combat:ShareTarget` 的仇恨与目标建议判断。[沃特标签](../../../raw/current/scripts/prefabs/wurt.lua#L403-L410) · [收礼门槛](../../../raw/current/scripts/prefabs/merm.lua#L388-L417) · [猪人搜敌](../../../raw/current/scripts/prefabs/pigman.lua#L241-L264) · [青蛙搜索与反击](../../../raw/current/scripts/prefabs/frog.lua#L60-L90) · [对话选择](../../../raw/current/scripts/prefabs/merm.lua#L569-L578) · [受击共享](../../../raw/current/scripts/prefabs/wurt.lua#L437-L448) · [目标分发](../../../raw/current/scripts/components/combat.lua#L187-L214)
- **先收礼，再判跟随。** 活体鱼人挂 `trader` 的受理、拒绝与收礼回调。常规可交易物包含可食用物、头部装备，以及对非王位候选的 `fish` 标签物。收下带 `edible` 的物品才进入这条招募回调。若受赠鱼人当时正以赠礼人为战斗目标，本次招募回调只清除该目标。成为王位候选也会挡住普通招募分支。真正招募时将鱼人加入赠礼人的 `leader`，以食物饥饿值计算忠诚时间。有王会提高忠诚上限和每点饥饿的时间收益。[接线](../../../raw/current/scripts/prefabs/merm.lua#L1133-L1138) · [交易移交](../../../raw/current/scripts/components/trader.lua#L129-L157) · [门槛与收礼](../../../raw/current/scripts/prefabs/merm.lua#L374-L452) · [忠诚结算](../../../raw/current/scripts/prefabs/merm.lua#L304-L340)
- **单次赠礼可连带招募。** 直接受赠的鱼人进入招募分支后，才查询范围内其他鱼人。受赠者已在赠礼人的随从表时，`AddFollower` 跳过登记，本次赠礼仍走忠诚时间结算并触发范围查询。赠礼人有 `playermerm` 时，候选筛选允许守卫。范围按直收者是普通鱼人还是守卫取不同配置，优先选无领队或低忠诚的候选。范围筛选明确排除暗影鱼人，月亮鱼人还需赠礼人的月亮一级亲和。直接给鱼人王的召卫送礼有独立拒绝分支。详细角色和鱼人家的过滤、住处与回收见 [[reference/prefabs/merm#招募与住处|鱼人与鱼人守卫的招募与住处]]。[范围与优先级](../../../raw/current/scripts/prefabs/merm.lua#L239-L301) · [触发与传播结算](../../../raw/current/scripts/prefabs/merm.lua#L324-L369) · [随从登记](../../../raw/current/scripts/components/leader.lua#L189-L205) · [王的直属守卫](../../../raw/current/scripts/prefabs/merm.lua#L388-L391)
- **专属制作。** `merm_builder` 由配方的 `builder_tag` 消费。鱼人工艺屋、皇家手工套装和鱼人堡垒仍有科技与沼泽地面限制，聪明的伪装和自制沼泽地皮则走各自配方。[配方](../../../raw/current/scripts/recipes.lua#L107-L111) · [沼泽地面检查](../../../raw/current/scripts/recipes.lua#L61-L63) · [制造资格](../../../raw/current/scripts/components/builder.lua#L869-L879) · [设施译名](../../../raw/current/scripts/languages/chinese_s.po#L348130-L348152) · [伪装译名](../../../raw/current/scripts/languages/chinese_s.po#L348115-L348117)

### 素食、随身鱼类和理智

- `eater:SetDiet` 将可食和偏好都设为 `FOODGROUP.VEGETARIAN`，该组包括 `VEGGIE`、`SEEDS`、`GENERIC`、`GOODIES`。`foodaffinity` 登记蔬菜 1.33 倍，海带叶、熟海带叶、海带补丁同为 1.33 倍，榴莲和超臭榴莲为 1.93 倍。多项亲和取最高，`edible:GetHunger` 把该倍率乘进饥饿收益。[角色配置](../../../raw/current/scripts/prefabs/wurt.lua#L646-L665) · [食物组](../../../raw/current/scripts/constants.lua#L2097-L2106) · [可食判定](../../../raw/current/scripts/components/eater.lua#L320-L322) · [取最高亲和](../../../raw/current/scripts/components/foodaffinity.lua#L69-L97) · [饥饿收益](../../../raw/current/scripts/components/edible.lua#L96-L118)
- 当腐烂更新的持有者使用沃特自己的 `preserver`，带 `fish` 标签的物品得到 `1/4` 腐烂速率系数。其后仍可能有潮湿、季节和全局修正，容器场景按腐烂更新实际取到的持有者判定。[鱼类回调](../../../raw/current/scripts/prefabs/wurt.lua#L370-L372) · [安装](../../../raw/current/scripts/prefabs/wurt.lua#L655-L662) · [系数](../../../raw/current/scripts/tuning.lua#L4707) · [腐烂倍率](../../../raw/current/scripts/components/perishable.lua#L60-L154)、[更新持有者](../../../raw/current/scripts/components/perishable.lua#L166-L177)
- `itemaffinity` 听库存变化并取第一项符合的最高优先级。鱼身 `fish` 标签或哈奇的鱼缸 `hutch_fishbowl` 给正理智速率，`fishmeat` 或 `spoiled_fish` 给负速率且优先级更高。合计理智速率由 `sanity` 再叠加光照、光环等项。[角色条目](../../../raw/current/scripts/prefabs/wurt.lua#L655-L659) · [刷新及优先级](../../../raw/current/scripts/components/itemaffinity.lua#L7-L18) · [选择单项](../../../raw/current/scripts/components/itemaffinity.lua#L38-L50) · [理智消费者](../../../raw/current/scripts/components/sanity.lua#L590)

### 潮湿、沼泽移动、读书和触手预警

- 基础 `no_moisture_penalty` 跳过理智的潮湿扣减，`stronggrip` 跳过公共湿滑工具掉落检查。自己的普通、暗影和月亮三种沼泽地面加速已在主模拟启用，`locomotor` 据脚下地块选用快速地面倍率。给其他玩家加速需另学探路技能。[角色标签与地面表](../../../raw/current/scripts/prefabs/wurt.lua#L38-L42) · [固有设置](../../../raw/current/scripts/prefabs/wurt.lua#L641-L670) · [理智扣减](../../../raw/current/scripts/components/sanity.lua#L526) · [手滑门槛](../../../raw/current/scripts/prefabs/player_common.lua#L368-L375) · [地面倍率](../../../raw/current/scripts/components/locomotor.lua#L645-L650)
- 沃特装 `reader` 并启用 `aspiring_bookworm`，`Reader:Read` 分派到书的 `OnPeruse`。非专用进程会在本地玩家的 `playeractivated` 启动触手预警，周期检查附近带 `tentacle` 与 `invisible` 的活体，库存不可见会清掉警示，`playerdeactivated` 取消任务。详见 [[reference/prefabs/runtime-wurt-derivatives#触手预警|触手预警实体]]。[阅读设置](../../../raw/current/scripts/prefabs/wurt.lua#L641-L642) · [阅读执行](../../../raw/current/scripts/components/reader.lua#L46-L59) · [预警启动与过滤](../../../raw/current/scripts/prefabs/wurt.lua#L307-L367) · [预警注册条件](../../../raw/current/scripts/prefabs/wurt.lua#L417-L425)

### 角色主体外观

下表 20 个键均见于 `PREFAB_SKINS.wurt`，逐项由 `CreatePrefabSkin` 登记为 `base_prefab = "wurt"`、`type = "base"`。工厂用 `nil` 作为实体构造函数，并把 `skins` 映射保存在皮肤定义上。简中名取各键的 `STRINGS.SKIN_NAMES`。[宿主清单](../../../raw/current/scripts/prefabskins.lua#L2904-L2926) · [工厂](../../../raw/current/scripts/prefabskin.lua#L4074-L4091) · [名字查询](../../../raw/current/scripts/skinsutils.lua#L959-L974) · [简中译名](../../../raw/current/scripts/languages/chinese_s.po#L414710-L414807)

| 皮肤注册名 | 简中名 | 常态 `normal_skin` | 有王 `powerup` | 鬼魂 `ghost_skin` | 注册证据 |
|---|---|---|---|---|---|
| `wurt_ancient` | 古代 | `wurt_ancient` | `wurt_ancient_powerup` | `ghost_wurt_ancient` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L20794-L20807) |
| `wurt_cave` | 深渊 | `wurt_cave` | `wurt_cave_powerup` | `ghost_wurt_cave` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L20809-L20822) |
| `wurt_formal` | 贵宾 | `wurt_formal` | `wurt_formal_powerup` | `ghost_wurt_formal` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L20824-L20837) |
| `wurt_hazard` | 防化兵 | `wurt_hazard` | `wurt_hazard_powerup` | `ghost_wurt` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L20839-L20849) |
| `wurt_ice` | 下雪 | `wurt_ice` | `wurt_ice_powerup` | `ghost_wurt_ice` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L20851-L20864) |
| `wurt_lunar` | 前往月亮 | `wurt_lunar` | `wurt_lunar_powerup` | `ghost_wurt_lunar` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L20866-L20879) |
| `wurt_masquerade` | 假面舞会 | `wurt_masquerade` | `wurt_masquerade_powerup` | `ghost_wurt_masquerade` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L20881-L20894) |
| `wurt_nature` | 绿色系 | `wurt_nature` | `wurt_nature_powerup` | `ghost_wurt_nature` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L20896-L20909) |
| `wurt_none` | 基础沃特 | `wurt` | `wurt_powerup` | `ghost_wurt` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L20911-L20926) |
| `wurt_pirate` | 江洋大盗 | `wurt_pirate` | `wurt_pirate_powerup` | `ghost_wurt_pirate` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L20928-L20941) |
| `wurt_rose` | 玫瑰 | `wurt_rose` | `wurt_rose_powerup` | `ghost_wurt_rose` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L20943-L20956) |
| `wurt_shadow` | 凯旋 | `wurt_shadow` | `wurt_shadow_powerup` | `ghost_wurt_shadow` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L20958-L20971) |
| `wurt_squid` | 深海小朋友 | `wurt_squid` | `wurt_squid_powerup` | `ghost_wurt_squid` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L20973-L20986) |
| `wurt_survivor` | 冒险家 | `wurt_survivor` | `wurt_survivor_powerup` | `ghost_wurt_survivor` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L20988-L21001) |
| `wurt_toadstool` | 毒菌蟾蜍服装 | `wurt_toadstool` | `wurt_toadstool_powerup` | `ghost_wurt_toadstool` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L21003-L21015) |
| `wurt_toadstool_d` | 沃特菌蟾蜍帽 | `wurt_toadstool_d` | `wurt_toadstool_d_powerup` | `ghost_wurt_toadstool` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L21017-L21030) |
| `wurt_toadstool_p` | 沃特菌蟾蜍帽 | `wurt_toadstool_d` | `wurt_toadstool_d_powerup` | `ghost_wurt_toadstool` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L21032-L21046) |
| `wurt_victorian` | 维多利亚 | `wurt_victorian` | `wurt_victorian_powerup` | `ghost_wurt_victorian` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L21048-L21061) |
| `wurt_western` | 狂奔者 | `wurt_western` | `wurt_western_powerup` | `ghost_wurt_western` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L21063-L21076) |
| `wurt_yule` | 欢乐 | `wurt_yule` | `wurt_yule_powerup` | `ghost_wurt_yule` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L21078-L21091) |

- **默认款与 build 优先级。** `Skinner:SetSkinName("")` 为沃特选 `wurt_none`，随后从该项的 `skins` 拷贝模式映射。读档以 `wurt_none` 为默认，满足读档分支的校验条件时才恢复保存的非默认皮肤名。若组件缺少 `skin_data`，`SetSkinMode` 也会先装入默认款。应用模式时优先取所选皮肤的对应 build，调用方传入的 `default_build` 是回退项。沃特有王时传的 `wurt_stage2` 属于这个参数，基础沃特的注册映射选 `wurt_powerup`。[读皮肤名](../../../raw/current/scripts/components/skinner.lua#L577-L592) · [读档选皮肤](../../../raw/current/scripts/components/skinner.lua#L847-L862) · [回退与应用](../../../raw/current/scripts/components/skinner.lua#L459-L477) · [动画调用](../../../raw/current/scripts/components/skinner.lua#L43-L45) · [有王参数](../../../raw/current/scripts/prefabs/wurt.lua#L144-L163)
- **王位、生者与复活。** `RoyalUpgrade` 记下 `overrideskinmode = "powerup"`，`RoyalDowngrade` 清掉该覆盖。初始化的静默切换在 `royal` 状态翻转时直接应用模式。运行中的王位事件走 `powerup_wurt`／`powerdown_wurt`，在 `SGwilson` 当前状态无 `dead` 标签且进入相应状态后，时间轴在第 29 帧应用 `powerup`／`normal_skin`。公共变鬼流程应用 `ghost_skin` 并换到 `SGwilsonghost`。鬼魂状态图的全局事件表没有这两个变形入口，此时王位回调仍更新覆盖字段。恢复生者外观时，`ApplySkinOverrides` 读取当时的覆盖字段或 `normal_skin`。例如告密的心走 `reviver_rebirth`，该状态在时间轴及退出时调用恢复。[王位回调](../../../raw/current/scripts/prefabs/wurt.lua#L144-L186) · [事件与出生分派](../../../raw/current/scripts/prefabs/wurt.lua#L677-L708) · [生者事件](../../../raw/current/scripts/stategraphs/SGwilson.lua#L2212-L2224) · [变形时间轴](../../../raw/current/scripts/stategraphs/SGwilson.lua#L2745-L2805) · [变鬼](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L702-L709) · [鬼魂事件](../../../raw/current/scripts/stategraphs/SGwilsonghost.lua#L35-L90) · [复活分派](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L409-L412) · [复活恢复](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15470-L15509) · [读取覆盖](../../../raw/current/scripts/prefabs/player_common.lua#L1825-L1831)
- **月亮与暗影亲和。** `wurt_lunar` 和 `wurt_shadow` 作为表中的主体皮肤通过 `Skinner` 取 build，三种模式共用上述王位与鬼魂入口。亲和一级的激活／撤销回调切换阵营和施法者标签、伤害加成与抗性，二级切换对应投泥带的施法者标签。玩法条件见 [[reference/mechanisms/wurt-skilltree#亲和|沃特的亲和技能]]。[暗影一级](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L369-L406) · [月亮一级](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L416-L453) · [亲和二级](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L455-L469)

**其他外观的宿主**

- 两个「沃特菌蟾蜍帽」均在角色主体槽，逐模式使用同一组 build。题材配套的毒菌蟾蜍服 `body_wurt_toadstool`、`body_wurt_toadstoolp` 则登记为 `body` 服装，两项都配置 `symbol_overrides_powerup` 供有王模式取用。洞穴蘑菇帽 `toadstool_cap` 与 [[reference/prefabs/toadstool|毒菌蟾蜍]] 的 `toadstool`／`toadstool_dark` 有各自的实体注册。[主体定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L21017-L21046) · [服装定义](../../../raw/current/scripts/clothing.lua#L5594-L5622) · [服装译名](../../../raw/current/scripts/languages/chinese_s.po#L397915-L397922) · [服装模式表](../../../raw/current/scripts/constants.lua#L2767-L2779) · [套用符号](../../../raw/current/scripts/components/skinner.lua#L171-L173) · [洞穴蘑菇帽注册](../../../raw/current/scripts/prefabs/toadstool_cap.lua#L377-L379) · [首领注册](../../../raw/current/scripts/prefabs/toadstool.lua#L1044-L1045)
- 绝望投泥带 `wurt_swampitem_shadow`、光芒投泥带 `wurt_swampitem_lunar` 各有物品注册，各配方要求对应二级亲和。持握外观读取投泥带自己的 `swap_file` 和 `swap_symbol`。装备或充能完成时，回调按条件把特效挂到持有者的 `swap_object`，卸下清掉。聪明的伪装的 `mermhat_clown` 另归 `mermhat` 的 `item` 皮肤，见 [[reference/prefabs/hats-environment#物品皮肤与宿主|物品皮肤与宿主]]。[投泥带注册](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L463-L468) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L355370-L355377) · [配方](../../../raw/current/scripts/recipes.lua#L125-L126) · [暗影持握符号](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L239-L253) · [月亮持握符号](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L293-L308) · [装备与充能](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L87-L145) · [伪装皮肤定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L8338-L8346)
- `merm_lunar`、`mermguard_lunar`、`merm_shadow`、`mermguard_shadow` 是 [[reference/prefabs/merm#形态转换|鱼人与鱼人守卫的独立变体]]。`wurt_merm_planar` 按受益鱼人的 `shadowminion`／`lunarminion` 标签生成并挂接对应特效。鱼人位面附层与投泥带充能、投射体的生命周期见 [[reference/prefabs/wurt_shadow_merm_planar_fx|沃特位面增益与投泥带外围特效族]]。[变体注册](../../../raw/current/scripts/prefabs/merm.lua#L1775-L1780) · [位面附层](../../../raw/current/scripts/prefabs/wurt.lua#L721-L745) · [位面注册](../../../raw/current/scripts/prefabs/wurt.lua#L878-L881)

## 技能树

`BuildAllData` 载入 `skilltree_wurt`，将 `SKILLS` 注册给 `wurt` 并保存界面分组 `ORDERS`。按已激活节点改变哪项玩法查 [[reference/mechanisms/wurt-skilltree|沃特技能树]]。[角色树注册](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L295-L310)

| 分支 | 生效入口 |
|---|---|
| 两栖动物 | 根据湿度给理智与回血，用湿度抵扣符合条件的伤害，并调整温度和干燥参数。详见 [[reference/mechanisms/wurt-skilltree#两栖动物|两栖动物]]。 |
| 鱼人国度 | 解锁蚊子用品和鱼人设施，给附近同伴分享沼泽加速，改变鱼人守卫的低血行为，以及鱼人王的进食和贡品效果。详见 [[reference/mechanisms/wurt-skilltree#鱼人国度|鱼人国度]]。 |
| 亲和 | 一级决定阵营施法与鱼人转化条件，二级开放对应投泥带并接入落地或攻击效果。鱼人位面 buff 及同文件的两种表现注册复用 [[reference/prefabs/wurt_shadow_merm_planar_fx|沃特位面增益与投泥带外围特效族]]。详见 [[reference/mechanisms/wurt-skilltree#亲和|亲和]]。 |

## 验证记录

- 源码审阅（2026-12-01，Steam build `26797476`）覆盖本体注册与简中名、属性设置及跨分片王位事件、交易招募、摄食和库存修正、地面加速、阅读与预警接线。
- 同 build（2026-12-02）补核 20 个主体皮肤的注册与简中名、默认映射、有王与鬼魂模式的切换入口，以及相邻服装、装备和鱼人特效的宿主。
- 未覆盖活动模式的各自初始化、鱼人 AI 全行为优先级、外观资源画面与发放、有王时鬼魂读档的最终画面、全部复活入口和跨分片网络时序实测。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/player-characters-index|玩家角色本体]]。
