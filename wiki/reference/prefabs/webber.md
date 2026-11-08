---
title: 韦伯（webber）
created: 2026-12-01
updated: 2026-12-02
type: prefab
summary: 定位韦伯三维、丝质胡须、饮食和蛛网移动的设置点，区分喂食时消除敌意与建立跟随，以及口哨对已有随从的作用。列出 28 个角色皮肤键及其简中名、生者和鬼魂外观，以及胡须皮肤的选用条件。
aliases: [webber, 韦伯, 韦伯基础属性, 韦伯胡须, 蜘蛛招募, 蜘蛛喂食, 韦伯技能树, 韦伯角色外观, 韦伯皮肤, 韦伯胡须皮肤, 蝙蝠服饰, 蝙蝠韦伯之颅, 农场蜘蛛, webber_bat, webber_bat_d, webber_bat_p, webber_boy, webber_combatant, webber_cook, webber_formal, webber_formalp, webber_gladiator, webber_hazard, webber_ice, webber_lunar, webber_magma, webber_masquerade, webber_nature, webber_none, webber_pirate, webber_punk, webber_rose, webber_rosep, webber_shadow, webber_shadowp, webber_spring, webber_survivor, webber_survivorp, webber_victorian, webber_wrestler, webber_yule]
tags: [prefab, creature, tuning, callback]
dst_build: "steam-buildid:27075228"
sources: [prefabs/webber.lua, prefablist.lua, prefabs/player_common.lua, tuning.lua, components/health.lua, components/hunger.lua, components/sanity.lua, prefabs/spider.lua, prefabs/spiderqueen.lua, actions.lua, components/trader.lua, components/leader.lua, components/follower.lua, brains/spiderbrain.lua, prefabs/spider_whistle.lua, prefabs/spider_buffs.lua, components/combat.lua, componentutil.lua, components/playeractionpicker.lua, prefabs/player_common_extensions.lua, components/locomotor.lua, prefabs/pigman.lua, prefabs/gnarwail.lua, prefabs/wortox_soul_common.lua, prefabs/spiderden.lua, prefabs/silk.lua, components/upgrader.lua, recipes.lua, components/builder.lua, components/beard.lua, components/temperature.lua, components/eater.lua, components/edible.lua, prefabs/skilltree_defs.lua, languages/chinese_s.po, prefabskins.lua, prefabs/skinprefabs.lua, prefabskin.lua, networking.lua, components/skinner.lua, prefabs/reskin_tool.lua, clothing.lua, prefabs/hats.lua, components/spellcaster.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 韦伯（webber）

`prefablist.lua` 加载 `webber`，角色文件通过 `MakePlayerCharacter("webber", …)` 注册本体。同版简中 `STRINGS.NAMES.WEBBER` 为「韦伯」。熔炉蜘蛛宝宝 `webber_spider_minion` 是角色声明的依赖，有独立加载文件和[[reference/prefabs/runtime-webber-spider-minion|注册页]]。[加载表](../../../raw/current/scripts/prefablist.lua#L1430-L1431) [本体注册调用](../../../raw/current/scripts/prefabs/webber.lua#L156) [工厂注册](../../../raw/current/scripts/prefabs/player_common.lua#L2971) [依赖声明](../../../raw/current/scripts/prefabs/webber.lua#L15-L19) [简中名称](../../../raw/current/scripts/languages/chinese_s.po#L352010-L352012)

## 基础属性与固有能力

公共工厂在两端运行 `common_postinit`，写入 `spiderwhisperer` 等角色标签。非主模拟在 `SetPristine()` 后提前返回，主模拟在组件装配完成后调用韦伯的 `master_postinit`，用下表的数值覆盖公共三维。表内当前值是常规生存的新建角色在此设置点的值。[共同回调](../../../raw/current/scripts/prefabs/player_common.lua#L2537-L2539) [角色标签](../../../raw/current/scripts/prefabs/webber.lua#L37-L42) [两端分界](../../../raw/current/scripts/prefabs/player_common.lua#L2611-L2615) [主模拟回调](../../../raw/current/scripts/prefabs/player_common.lua#L2924-L2926) [常量](../../../raw/current/scripts/tuning.lua#L2704-L2706)

| 属性 | 初始当前值／上限（点） | 实际设置点与副作用 |
|---|---:|---|
| 生命 | 175／175 | `master_postinit` 以 `TUNING.WEBBER_HEALTH` 调 `health:SetMaxHealth`，写 `maxhealth` 与 `currenthealth`，再按生命惩罚刷新。[角色设置](../../../raw/current/scripts/prefabs/webber.lua#L128) [组件](../../../raw/current/scripts/components/health.lua#L503-L507) |
| 饥饿 | 175／175 | `master_postinit` 以 `TUNING.WEBBER_HUNGER` 调 `hunger:SetMax`，写 `max` 与 `current`。[角色设置](../../../raw/current/scripts/prefabs/webber.lua#L129) [组件](../../../raw/current/scripts/components/hunger.lua#L48-L51) |
| 理智 | 100／100 | `master_postinit` 以 `TUNING.WEBBER_SANITY` 调 `sanity:SetMax`，写 `max` 与 `current` 后调 `DoDelta(0)`。[角色设置](../../../raw/current/scripts/prefabs/webber.lua#L130) [组件](../../../raw/current/scripts/components/sanity.lua#L312-L316) |

### 喂食招募与消除敌意

[[reference/prefabs/spider-creatures|蜘蛛家族]]的可喂食变体共用 `spider.lua` 的主模拟工厂。给地面蜘蛛食物走 `GIVE`，喂手持蜘蛛可走 `FEED`，两条动作最终进入 `trader`。蜘蛛把 `ShouldAcceptItem` 同时接到物理与意愿检查。食物分支要求蜘蛛活着、给者有 `spiderwhisperer`，且蜘蛛的 `eater:CanEat(item)` 通过。其食谱接受 `MEAT` 和 `HORRIBLE` 类。戴帽另有接收分支，持有中的蜘蛛会拒绝非食物。[给予](../../../raw/current/scripts/actions.lua#L2316-L2328) [喂食](../../../raw/current/scripts/actions.lua#L3781-L3788) [交易检查](../../../raw/current/scripts/components/trader.lua#L104-L126) [接线](../../../raw/current/scripts/prefabs/spider.lua#L692-L698) [食物与帽子门禁](../../../raw/current/scripts/prefabs/spider.lua#L88-L100) [食谱](../../../raw/current/scripts/prefabs/spider.lua#L570) [组件设置](../../../raw/current/scripts/prefabs/spider.lua#L681-L684) [食物类型判定](../../../raw/current/scripts/components/eater.lua#L288-L302)

| 处理对象 | 食物被接收后的结果 |
|---|---|
| 直接吃到食物的蜘蛛 | 先调用 `eater:Eat`。若其当前战斗目标是给者，只清目标。否则，给者有 `leader`、蜘蛛有 `follower` 且给者无 `minigame_participator` 时调用 `AddFollower`。本分支允许已有其他领袖的蜘蛛换主。若接受的是不可食用的头部装备，回调改走换帽分支。[喂食与直接招募](../../../raw/current/scripts/prefabs/spider.lua#L120-L142) [换主](../../../raw/current/scripts/components/follower.lua#L293-L328) [戴帽](../../../raw/current/scripts/prefabs/spider.lua#L180-L188) |
| 周围的蜘蛛 | 给者有 `leader` 时，以直接受喂蜘蛛为心搜半径 **15** 世界单位内带 `spider` 的实体，过滤死亡、鬼魂、尸体和 `INLIMBO` 等候选，排除直接受喂者。候选当前以给者为战斗目标时清掉目标，否则要有 `follower` 且 `follower:GetLeader() == nil` 才能加入。每次喂食最多让 **2** 只周围蜘蛛清目标或加入跟随，计入名额的熟睡蜘蛛会被唤醒。循环会跳过未触发这两种效果的候选并继续检查，名额用尽即停止。给者现有随从总数不参与计数。小活动的 `minigame_participator` 检查在直接招募分支。[范围与候选](../../../raw/current/scripts/prefabs/spider.lua#L102-L118) [处理与名额](../../../raw/current/scripts/prefabs/spider.lua#L137-L179) [名额常量](../../../raw/current/scripts/tuning.lua#L6293) [领袖读取](../../../raw/current/scripts/components/follower.lua#L59-L61) |

`leader:AddFollower` 登记实体并调用 `follower:SetLeader`，陆地蜘蛛的行为树跟随这个领袖。该喂食回调未按饥饿值追加忠诚时间。玩家领袖触发 `startleashing`，蜘蛛变为可拾取；带 `inst.recipe` 的变体还会在领袖可学且尚未知配方时解锁突变体配方。解锁详情见 [[reference/prefabs/spider-mutators#获得配方与解锁|蜘蛛突变体配方]]。[登记](../../../raw/current/scripts/components/leader.lua#L189-L205) [玩家系绳入口](../../../raw/current/scripts/components/follower.lua#L330-L335) [行为树](../../../raw/current/scripts/brains/spiderbrain.lua#L168-L183) [拾取与解锁](../../../raw/current/scripts/prefabs/spider.lua#L340-L350) [事件接线](../../../raw/current/scripts/prefabs/spider.lua#L728-L729) [喂食回调](../../../raw/current/scripts/prefabs/spider.lua#L120-L179)

### 口哨与防御跟随

口哨的 `CanHerd` 读取使用者的 `spiderwhisperer`。使用时可召出条件允许的巢内蜘蛛、唤醒附近熟睡蜘蛛，并给已有的蜘蛛随从加 `spider_whistle_buff`。路过的野生蜘蛛即使被唤醒，领袖也不会因此改变。Buff 开始或续期会让随从丢下目标，并同时设置 `defensive` 和 `no_targeting`；前者供行为树切换跟随方式，后者门控主动索敌和受击反击。到期只为有效活体清 `no_targeting`。[口哨门禁及行为](../../../raw/current/scripts/prefabs/spider_whistle.lua#L12-L47) [Buff](../../../raw/current/scripts/prefabs/spider_buffs.lua#L49-L63) [使用与耐久](../../../raw/current/scripts/prefabs/spider_whistle.lua#L76-L82) [主动索敌](../../../raw/current/scripts/prefabs/spider.lua#L208-L224) [受击](../../../raw/current/scripts/prefabs/spider.lua#L306-L312) [跟随分支](../../../raw/current/scripts/brains/spiderbrain.lua#L174-L184) [[reference/prefabs/spider-items|口哨、驱赶盒子与装饰套装]]

韦伯收到 `onattackother`、死亡或移除事件时，主模拟回调遍历仍在 `leader.followers` 中且处于 `defensive` 的蜘蛛，把两个字段一起清掉并保留跟随关系。战斗组件可在弹体发射前发出 `onattackother`。韦伯收到 `attacked` 时也走这条回调，但攻击者是其持有、且有 `nodangermusic` 标签的物品时跳过。蜘蛛的 `stopleashing` 回调也会清除两个字段并关闭可拾取标记。[角色事件](../../../raw/current/scripts/prefabs/webber.lua#L145-L148) [攻击事件时点](../../../raw/current/scripts/components/combat.lua#L1166-L1189) [字段与受击门禁](../../../raw/current/scripts/prefabs/webber.lua#L100-L113) [装备事件判定](../../../raw/current/scripts/componentutil.lua#L124-L132) [停止系绳回调](../../../raw/current/scripts/prefabs/spider.lua#L352-L359) [[reference/prefabs/spider-status-buffs|蜘蛛状态增益]]

### 蜘网友好和角色标签的消费端

- **蜘蛛选敌与理智。** 公共蜘蛛主动索敌和蜘蛛女王的重新选敌都排除 `spiderwhisperer`。计算对韦伯的理智光环时，两者都返回 0。普通蜘蛛受其带领时，对其他观察者的光环也返回 0。韦伯打蜘蛛后仍可能成为反击目标。玩家动作选择器调用韦伯的 `HostileTest`，优先返回目标自定义 `HostileToPlayerTest` 的结果。默认判定要求目标至少有 `hostile`、`pig`、`catcoon` 之一，排除带 `spiderden` 的目标。带 `spider` 的目标还须带 `spiderqueen` 才判为敌对。在左键攻击候选分支，按下强制攻击键可以绕过敌对判断，目标仍须有 `combat` 副本并通过 `CanTarget`。[蜘蛛选敌](../../../raw/current/scripts/prefabs/spider.lua#L208-L224) [蜘蛛理智光环](../../../raw/current/scripts/prefabs/spider.lua#L390-L397) [女王选敌与光环](../../../raw/current/scripts/prefabs/spiderqueen.lua#L38-L60) [受击反击](../../../raw/current/scripts/prefabs/spider.lua#L306-L328) [女王反击](../../../raw/current/scripts/prefabs/spiderqueen.lua#L66-L71) [角色测试](../../../raw/current/scripts/prefabs/webber.lua#L28-L35) [玩家动作侧](../../../raw/current/scripts/components/playeractionpicker.lua#L291-L299) [左键攻击候选](../../../raw/current/scripts/components/playeractionpicker.lua#L353-L356)
- **行走、巢与配方。** 玩家移动配置读 `spiderwhisperer`，韦伯还在 `master_postinit` 明确关闭触网并开启加速。踏上蛛网时由 `locomotor` 跳过 `creepactivate` 和蛛网减速，步行可用默认 **1.3** 倍地面速度，骑乘分支关闭蛛网加速。剃普通蜘蛛巢的主模拟门禁还要求巢存活、未燃烧且未冻结。用蛛丝升级巢时，`upgrader` 核对双方升级类型和角色的 `spider_upgradeuser`，随后再经过巢自身门禁。蜘蛛工具配方另通过 `builder_tag = "spiderwhisperer"` 检查制作角色。[移动配置](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L24-L30) [韦伯覆写](../../../raw/current/scripts/prefabs/webber.lua#L141-L143) [地面分支](../../../raw/current/scripts/components/locomotor.lua#L604-L635) [倍率](../../../raw/current/scripts/components/locomotor.lua#L304-L305) [骑乘](../../../raw/current/scripts/components/locomotor.lua#L135-L152) [剃巢](../../../raw/current/scripts/prefabs/spiderden.lua#L632-L635) [蛛丝接线](../../../raw/current/scripts/prefabs/silk.lua#L43-L45) [升级执行](../../../raw/current/scripts/actions.lua#L4056-L4068) [使用者检查](../../../raw/current/scripts/components/upgrader.lua#L21-L29) [巢门禁](../../../raw/current/scripts/prefabs/spiderden.lua#L560-L566) [配方](../../../raw/current/scripts/recipes.lua#L324-L335) [制造标签](../../../raw/current/scripts/components/builder.lua#L869-L874)
- **其他身份。** 普通猪人主动索敌把 `monster` 当作候选标签之一，且收到食物时跳过怪物给者的招募分支。一角鲸的怪物选敌排除 `playermonster`。沃拓克斯的灵魂数量函数对已另行通过灵魂资格检查的 `dualsoul` 目标返回 2。[猪人选敌](../../../raw/current/scripts/prefabs/pigman.lua#L236-L263) [猪人喂食](../../../raw/current/scripts/prefabs/pigman.lua#L98-L105) [一角鲸选敌](../../../raw/current/scripts/prefabs/gnarwail.lua#L188-L204) [灵魂数](../../../raw/current/scripts/prefabs/wortox_soul_common.lua#L100-L105)

### 丝质胡须、饮食与初始物品

- **丝质胡须。** 主模拟装配 `beard`，奖励设为 `silk`。未暂停时世界日更新累计进度，在第 **3／6／9** 格切换短／中／长胡须并把 `bits` 设为 **1／3／6**。成功剃须回退一档，按毛量差一份份掉蛛丝，因此从长胡须连剃三次是 **3／2／1** 份，自剃还走公共理智恢复。韦伯把保温系数设为 **0.75**，即每点毛量提供 `INSULATION_PER_BEARD_BIT × 0.75`，温度组件将其加到冬季保温、从夏季保温扣除。鬼魂复活重置进度和外观，读档按保存的进度回放回调。[阶段与外观](../../../raw/current/scripts/prefabs/webber.lua#L65-L98) [装配](../../../raw/current/scripts/prefabs/webber.lua#L132-L139) [日更新](../../../raw/current/scripts/components/beard.lua#L1-L12) [监听](../../../raw/current/scripts/components/beard.lua#L69-L78) [剃取与自剃](../../../raw/current/scripts/components/beard.lua#L107-L165) [保温](../../../raw/current/scripts/components/beard.lua#L81-L93) [倍率常量](../../../raw/current/scripts/tuning.lua#L2264-L2265) [温度消费](../../../raw/current/scripts/components/temperature.lua#L274-L278) [复活监听](../../../raw/current/scripts/components/beard.lua#L38-L60) [重置](../../../raw/current/scripts/components/beard.lua#L172-L180) [读档](../../../raw/current/scripts/components/beard.lua#L192-L214)
- **生肉、怪物肉和冰淇淋。** 主模拟开启 `SetCanEatRawMeat(true)` 与 `SetStrongStomach(true)`。`eater` 按 `rawmeat` 和 `monstermeat` 标签分别跳过对应食物原始负生命、负理智项，饥饿仍走原有结算，新鲜度等修正照常计算。给 `icecream` 登记的 **1.6** 倍亲和由 `edible:GetHunger` 乘入饥饿收益。[角色设置](../../../raw/current/scripts/prefabs/webber.lua#L121-L126) [标签与惩罚判断](../../../raw/current/scripts/components/eater.lua#L166-L170) [进入结算](../../../raw/current/scripts/components/eater.lua#L198-L242) [亲和倍率](../../../raw/current/scripts/tuning.lua#L2070) [饥饿计算](../../../raw/current/scripts/components/edible.lua#L96-L118)
- **初始物品。** 模式表的 `WEBBER` 子表由角色主模拟选取，缺对应模式时用 `default`。常规清单是蜘蛛卵一份、怪物肉两份和口哨一个，由公共 `OnNewSpawn` 发放。[按模式收集](../../../raw/current/scripts/prefabs/webber.lua#L21-L26) [选择](../../../raw/current/scripts/prefabs/webber.lua#L115-L116) [默认清单](../../../raw/current/scripts/tuning.lua#L3462) [发放](../../../raw/current/scripts/prefabs/player_common.lua#L1478-L1487)

### 角色外观与胡须皮肤

`PREFAB_SKINS.webber` 收录下表 **28** 个登记键，含默认 `webber_none`。各键均由 `CreatePrefabSkin` 登记为 `base_prefab = "webber"`、`type = "base"`，工厂产物标记 `is_skin`。译名取各登记键对应的 `STRINGS.SKIN_NAMES.<键>`。所有款的 `ghost_skin` 均为 `ghost_webber_build`。[宿主表](../../../raw/current/scripts/prefabskins.lua#L2379-L2409) [载入皮肤定义](../../../raw/current/scripts/prefablist.lua#L1158) [注册工厂](../../../raw/current/scripts/prefabskin.lua#L4067-L4091)

| 主体皮肤键 | 简中名 | 生者 build | 登记的 `linked_beard` | 注册 |
|---|---|---|---|---|
| `webber_bat` | [蝙蝠服饰](../../../raw/current/scripts/languages/chinese_s.po#L409415-L409417) | `webber_bat` | `webber_beard_bat` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16154-L16166) |
| `webber_bat_d` | [蝙蝠韦伯之颅](../../../raw/current/scripts/languages/chinese_s.po#L409420-L409422) | `webber_bat_d` | `webber_beard_bat` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16168-L16181) |
| `webber_bat_p` | [蝙蝠韦伯之颅](../../../raw/current/scripts/languages/chinese_s.po#L409425-L409427) | `webber_bat_d` | `webber_beard_bat` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16183-L16197) |
| `webber_boy` | [农场蜘蛛](../../../raw/current/scripts/languages/chinese_s.po#L409520-L409522) | `webber_boy` | `webber_beard_boy` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16199-L16212) |
| `webber_combatant` | [挑战者](../../../raw/current/scripts/languages/chinese_s.po#L409525-L409527) | `webber_combatant` | — | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16214-L16224) |
| `webber_cook` | [厨师](../../../raw/current/scripts/languages/chinese_s.po#L409530-L409532) | `webber_cook` | — | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16226-L16234) |
| `webber_formal` | [贵宾](../../../raw/current/scripts/languages/chinese_s.po#L409535-L409537) | `webber_formal` | `webber_beard_formal` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16236-L16248) |
| `webber_formalp` | [贵宾](../../../raw/current/scripts/languages/chinese_s.po#L409540-L409542) | `webber_formal` | `webber_beard_formal` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16250-L16264) |
| `webber_gladiator` | [角斗士](../../../raw/current/scripts/languages/chinese_s.po#L409545-L409547) | `webber_gladiator` | `webber_beard_gladiator` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16266-L16279) |
| `webber_hazard` | [防化兵](../../../raw/current/scripts/languages/chinese_s.po#L409550-L409552) | `webber_hazard` | — | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16281-L16291) |
| `webber_ice` | [下雪](../../../raw/current/scripts/languages/chinese_s.po#L409555-L409557) | `webber_ice` | `webber_beard_ice` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16293-L16306) |
| `webber_lunar` | [前往月亮](../../../raw/current/scripts/languages/chinese_s.po#L409560-L409562) | `webber_lunar` | `webber_beard_lunar` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16308-L16321) |
| `webber_magma` | [岩浆](../../../raw/current/scripts/languages/chinese_s.po#L409565-L409567) | `webber_magma` | `webber_beard_magma` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16323-L16336) |
| `webber_masquerade` | [假面舞会](../../../raw/current/scripts/languages/chinese_s.po#L409570-L409572) | `webber_masquerade` | `webber_beard_masquerade` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16338-L16349) |
| `webber_nature` | [绿色系](../../../raw/current/scripts/languages/chinese_s.po#L409575-L409577) | `webber_nature` | `webber_beard_nature` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16351-L16364) |
| `webber_none` | [韦伯](../../../raw/current/scripts/languages/chinese_s.po#L409580-L409582) | `webber`（默认） | — | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16366-L16377) |
| `webber_pirate` | [江洋大盗](../../../raw/current/scripts/languages/chinese_s.po#L409585-L409587) | `webber_pirate` | `webber_beard_pirate` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16379-L16391) |
| `webber_punk` | [叛逆](../../../raw/current/scripts/languages/chinese_s.po#L409590-L409592) | `webber_punk` | `webber_beard_punk` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16393-L16406) |
| `webber_rose` | [玫瑰](../../../raw/current/scripts/languages/chinese_s.po#L409595-L409597) | `webber_rose` | `webber_beard_rose` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16408-L16420) |
| `webber_rosep` | [玫瑰](../../../raw/current/scripts/languages/chinese_s.po#L409600-L409602) | `webber_rose` | `webber_beard_rose` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16422-L16436) |
| `webber_shadow` | [凯旋](../../../raw/current/scripts/languages/chinese_s.po#L409605-L409607) | `webber_shadow` | `webber_beard_shadow` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16438-L16450) |
| `webber_shadowp` | [凯旋](../../../raw/current/scripts/languages/chinese_s.po#L409610-L409612) | `webber_shadow` | `webber_beard_shadow` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16452-L16466) |
| `webber_spring` | [春分](../../../raw/current/scripts/languages/chinese_s.po#L409615-L409617) | `webber_spring` | `webber_beard_spring` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16468-L16481) |
| `webber_survivor` | [冒险家](../../../raw/current/scripts/languages/chinese_s.po#L409620-L409622) | `webber_survivor` | `webber_beard_survivor` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16483-L16495) |
| `webber_survivorp` | [冒险家](../../../raw/current/scripts/languages/chinese_s.po#L409625-L409627) | `webber_survivor` | `webber_beard_survivor` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16497-L16511) |
| `webber_victorian` | [维多利亚](../../../raw/current/scripts/languages/chinese_s.po#L409630-L409632) | `webber_victorian` | `webber_beard_victorian` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16513-L16526) |
| `webber_wrestler` | [小老虎](../../../raw/current/scripts/languages/chinese_s.po#L409635-L409637) | `webber_wrestler` | `webber_beard_wrestler` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16528-L16541) |
| `webber_yule` | [欢乐](../../../raw/current/scripts/languages/chinese_s.po#L409640-L409642) | `webber_yule` | `webber_beard_yule` | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16543-L16556) |

- **默认与形态。** 原版有效角色的出生请求可以直接用本角色的 `_none`。其余基础皮肤要同时通过持有权检查及宿主表检查。服务器新建玩家时分别设置服装槽与基础皮肤，使用 `normal_skin`。进入鬼魂形态调用 `SetSkinMode("ghost_skin")`，复活恢复外观时默认回到 `normal_skin`。`SetSkinName` 把空字符串转成 `<角色>_none`，再从登记读取 `skins`。切换模式向动画传入相应 build，网络同步仍携带皮肤登记键与各服装槽键。[出生校验](../../../raw/current/scripts/networking.lua#L214-L223) [新角色外观](../../../raw/current/scripts/networking.lua#L249-L259) [读取登记](../../../raw/current/scripts/components/skinner.lua#L577-L592) [按模式应用与同步](../../../raw/current/scripts/components/skinner.lua#L459-L482) [设置动画](../../../raw/current/scripts/components/skinner.lua#L43-L48) [变鬼](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L702-L709) [复活恢复](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L358-L364) [默认生者模式](../../../raw/current/scripts/prefabs/player_common.lua#L1825-L1832)
- **同题材与共用资源。** 三个蝙蝠款都带 `COSTUME`，`webber_bat` 有自己的生者 build，另两款同译「蝙蝠韦伯之颅」并共用 `webber_bat_d`，大头像均指向蝙蝠服饰资源。贵宾、玫瑰、凯旋、冒险家各有一对独立登记且每对同译、共用生者 build。检查持有权或查询登记时按原键区分。防化兵 `webber_hazard` 的大头像复用 `wilson_hazard`，它的宿主和生者 build 仍见上表。[蝙蝠三款](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16154-L16197) [防化兵头像](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16281-L16291)
- **胡须外观与生长。** 韦伯装配可换肤的 `beard`。`SetSkinName` 的 `skip_beard_setup` 为假或省略时，只有玩家持有该基础皮肤登记的 `linked_beard` 才自动应用对应胡须，否则把胡须皮肤清为 `nil`。读档恢复基础皮肤时传 `true` 跳过这一步，胡须组件另从存档恢复已保存的胡须皮肤。韦伯的短／中／长阶段覆盖 `beard` 符号，有胡须皮肤时用该皮肤，没有时用 `beard_silk`。两条外观分支汇合后写入同一阶段的 `bits`，剃须掉落和保温取值见上文的丝质胡须。[组件装配](../../../raw/current/scripts/prefabs/webber.lua#L132-L139) [关联与持有权](../../../raw/current/scripts/components/skinner.lua#L598-L607) [读档恢复基础皮肤](../../../raw/current/scripts/components/skinner.lua#L847-L861) [胡须存读档](../../../raw/current/scripts/components/beard.lua#L182-L214) [阶段符号与毛量](../../../raw/current/scripts/prefabs/webber.lua#L65-L98)
- **用清洁扫把换自己的胡须。** 施法动作先走 `CanCast`。显式以原版角色为目标时，扫把要求双方 `userid` 相同且目标的胡须可换肤。从物品栏使用且无目标、无坐标时，通过 `canusefrominventory` 分支，回调以施法者自身为目标。`PREFAB_SKINS.webber_beard` 列出 **18** 个候选键。扫把检查候选的持有权，通过 `Beard:SetSkin` 应用选中的外观并按当前进度回放胡须回调。[施法动作](../../../raw/current/scripts/actions.lua#L3465-L3470) [显式角色目标](../../../raw/current/scripts/prefabs/reskin_tool.lua#L284-L309) [物品栏门禁](../../../raw/current/scripts/components/spellcaster.lua#L152-L159) [扫把接线](../../../raw/current/scripts/prefabs/reskin_tool.lua#L392-L398) [默认自身](../../../raw/current/scripts/prefabs/reskin_tool.lua#L207-L209) [胡须候选表](../../../raw/current/scripts/prefabskins.lua#L2410-L2430) [扫把选表](../../../raw/current/scripts/prefabs/reskin_tool.lua#L115-L142) [扫描候选](../../../raw/current/scripts/prefabs/reskin_tool.lua#L155-L190) [扫把应用](../../../raw/current/scripts/prefabs/reskin_tool.lua#L252-L261) [按进度换肤](../../../raw/current/scripts/components/beard.lua#L220-L228)
- **时装、装备与蛛群。** 蝙蝠题材的 `body_webber_bat`、`body_webber_batp` 属于 `CLOTHING` 的 `body` 槽，后者复用前者的服装 build。实际头部装备如[[reference/prefabs/hats-environment|蜘蛛帽]]由装备回调处理。蜘蛛戴帽则由蜘蛛自身的 `inventory:Equip` 处理。[[reference/prefabs/spider-creatures|蜘蛛变体]]、[[reference/prefabs/spider-items|蛛巢装饰与口哨]]及[[reference/prefabs/spider-status-buffs|蜘蛛状态增益]]各有自己的实体或状态入口。[蝙蝠服装](../../../raw/current/scripts/clothing.lua#L2536-L2560) [蜘蛛帽装备组件](../../../raw/current/scripts/prefabs/hats.lua#L872-L900) [蜘蛛戴帽](../../../raw/current/scripts/prefabs/spider.lua#L180-L188)

## 技能树

Steam build `26797476` 的原版韦伯没有技能树。`webber` 在 `SKILLTREE_CHARACTERS` 中是注释项。初次加载与调试重建都由该表枚举角色，读取角色技能数据后将其 `data.SKILLS` 交给 `CreateSkillTreeFor`。`skilltreeupdater` 由公共玩家工厂安装。韦伯的蜘蛛招募、口哨和突变体配方走上文的固有能力入口。[活动角色清单与加载](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L279-L315) [重建入口](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L324-L331) [公共组件](../../../raw/current/scripts/prefabs/player_common.lua#L2516-L2518)

## 验证记录

- 依据 Steam build `26797476` 静态核对本体注册和简中名、三维设置、蜘蛛交易与周边招募的门禁和名额、口哨、左键敌对判断及其他标签消费端、胡须与饮食、原版技能树加载表。
- 同版逐项核对 28 个角色皮肤的归属、类型、简中名与 build，并核对新生与转鬼魂、胡须皮肤选用与读档、扫把目标门禁和服装／装备边界。
- 未覆盖熔炉和暴食活动服务端规则、全量标签消费者、蜘蛛跨分片或存档恢复、模组注册、皮肤获取条件及动画资源实物。
- 游戏运行未执行。

返回 [[index/reference/prefabs/player-characters-index|玩家角色本体]]。
