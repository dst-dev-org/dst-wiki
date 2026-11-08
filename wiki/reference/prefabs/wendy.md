---
title: 温蒂（wendy）
created: 2026-12-01
updated: 2026-12-02
type: prefab
summary: 定位温蒂的三维、理智与伤害修正，说明阿比盖尔的绑定、召回、移除与重连，并按分支定位技能的消费者。附 27 项角色基础皮肤的简中名、生者与鬼魂外观，以及阿比盖尔之花的独立换肤入口。
aliases: [wendy, 温蒂, 温蒂基础属性, 温蒂怎么召唤阿比盖尔, 阿比盖尔绑定, 阿比盖尔死后, 温蒂重连, 温蒂技能树, 温蒂皮肤, 温蒂角色外观, 食人花温蒂之颅, wendy_ancient, wendy_combatant, wendy_cook, wendy_creepy, wendy_formal, wendy_formalp, wendy_gladiator, wendy_handmedown, wendy_hazard, wendy_ice, wendy_lunar, wendy_lureplant, wendy_lureplant_d, wendy_lureplant_p, wendy_magma, wendy_masquerade, wendy_nature, wendy_none, wendy_pirate, wendy_rose, wendy_rosep, wendy_shadow, wendy_shadowp, wendy_survivor, wendy_survivorp, wendy_victorian, wendy_yule]
tags: [prefab, creature, tuning, callback, lifecycle, server-client]
dst_build: "steam-buildid:27075228"
sources: [prefabs/wendy.lua, prefablist.lua, languages/chinese_s.po, prefabs/player_common.lua, tuning.lua, components/health.lua, components/hunger.lua, components/sanity.lua, components/combat.lua, components/edible.lua, preparedfoods.lua, prefabs/abigail_flower.lua, prefabs/abigail.lua, components/ghostlybond.lua, componentactions.lua, actions.lua, recipes.lua, stategraphs/SGabigail.lua, stategraph.lua, components/playerspawner.lua, entityscript.lua, mainfunctions.lua, components/sisturnregistry.lua, prefabs/skilltree_defs.lua, prefabs/skilltree_wendy.lua, prefabs/skinprefabs.lua, prefabskins.lua, prefabskin.lua, skinsutils.lua, networking.lua, components/skinner.lua, components/wardrobe.lua, prefabs/player_common_extensions.lua, constants.lua, stategraphs/SGwilson.lua, skins_defs_data.lua, clothing.lua, misc_items.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 温蒂（wendy）

常规玩家本体由 `MakePlayerCharacter("wendy", …)` 注册。公共工厂用传入名称构造 `Prefab`，同版列表登记 `wendy`，简中名为温蒂。[角色调用](../../../raw/current/scripts/prefabs/wendy.lua#L425) [工厂返回](../../../raw/current/scripts/prefabs/player_common.lua#L2971) [Prefab 列表](../../../raw/current/scripts/prefablist.lua#L1433) [译名](../../../raw/current/scripts/languages/chinese_s.po#L352045-L352047)

## 基础属性与固有能力

### 三维与角色初始化

以下为常规生存模式、不计世界或模组修正的初始设置。`common_postinit` 在两端调用，预置 `ghostlyfriend`、`elixirbrewer` 和羁绊表现用网络字段。公共工厂在主模拟先建好属性组件，再调用温蒂的 `master_postinit` 覆盖数值。改初始上限时可在该角色的服务端初始化阶段使用表中接口，三个接口都会写当前值。读档还会回放已存的组件状态。[公共回调](../../../raw/current/scripts/prefabs/player_common.lua#L2535-L2539) [两端分界](../../../raw/current/scripts/prefabs/player_common.lua#L2611-L2615) [角色标签与网络字段](../../../raw/current/scripts/prefabs/wendy.lua#L152-L169) [公共组件](../../../raw/current/scripts/prefabs/player_common.lua#L2756-L2773) [主模拟回调](../../../raw/current/scripts/prefabs/player_common.lua#L2922-L2926) [组件读档](../../../raw/current/scripts/entityscript.lua#L1988-L2013)

| 属性 | 基础上限／新实例当前值（点） | 温蒂的设置和取值 |
|---|---:|---|
| 生命 | 150／150 | `health:SetMaxHealth(TUNING.WENDY_HEALTH)` 写 `maxhealth`、`currenthealth`，再计入生命惩罚刷新 HUD。[角色设置](../../../raw/current/scripts/prefabs/wendy.lua#L364) [组件实现](../../../raw/current/scripts/components/health.lua#L503-L507) |
| 饥饿 | 150／150 | `hunger:SetMax(TUNING.WENDY_HUNGER)` 写 `max`、`current`；基础消耗速率仍使用公共工厂的 `SetRate`。[角色设置](../../../raw/current/scripts/prefabs/wendy.lua#L365) [组件实现](../../../raw/current/scripts/components/hunger.lua#L48-L55) [公共速率](../../../raw/current/scripts/prefabs/player_common.lua#L2763-L2768) |
| 理智 | 200／200 | `sanity:SetMax(TUNING.WENDY_SANITY)` 写 `max`、`current` 并调用 `DoDelta(0)`。[角色设置](../../../raw/current/scripts/prefabs/wendy.lua#L366) [组件实现](../../../raw/current/scripts/components/sanity.lua#L312-L316) |

`WENDY_HEALTH`、`WENDY_HUNGER`、`WENDY_SANITY` 分别取同一 `tuning.lua` 的 `wilson_health`、`wilson_hunger`、`wilson_sanity` 局部数值。阿比盖尔有自己的生命配置与等级消费者。[默认数值](../../../raw/current/scripts/tuning.lua#L37-L41) [温蒂常量](../../../raw/current/scripts/tuning.lua#L2708-L2713) [伙伴属性](../../../raw/current/scripts/prefabs/abigail.lua#L76-L94)

### 理智、战斗与专属物品

- **理智。** `night_drain_mult`、`neg_aura_mult` 都设为 0.75。前者用于 `Recalc` 的非地表白天光照分支，后者参与负光环项的乘积。普通光环扫描会跳过带 `ghost` 标签的来源；`SetPlayerGhostImmunity(true, inst)` 另令玩家鬼魂计数造成的扣理智倍率为 0。直接 `sanity:DoDelta` 的召回等事件量应在相应回调改。[角色设置](../../../raw/current/scripts/prefabs/wendy.lua#L364-L374) [倍率](../../../raw/current/scripts/tuning.lua#L2712-L2713) [玩家鬼魂](../../../raw/current/scripts/components/sanity.lua#L456-L465) [光环倍率](../../../raw/current/scripts/components/sanity.lua#L484-L486) [光照与光环计算](../../../raw/current/scripts/components/sanity.lua#L528-L571)
- **战斗。** 温蒂的基础普通攻击倍率是 0.75。她的 `customdamagemultfn` 对带阿比盖尔普通或暗影易伤的目标返回 1.4，该项乘入普通伤害。未命中易伤分支时，以自己的纽带幽灵为目标且对方带 `abigail` 标记，普通伤害回调返回 0，`customspdamagemultfn` 也对该目标返回 0。普通伤害公式在乘法项之后还有 `bonus`，应用这两个回调时应保留顺序与适用目标。[角色接线](../../../raw/current/scripts/prefabs/wendy.lua#L393-L416) [目标分支](../../../raw/current/scripts/prefabs/wendy.lua#L277-L288) [倍率](../../../raw/current/scripts/tuning.lua#L2712-L2713) [易伤系数](../../../raw/current/scripts/tuning.lua#L4797-L4801) [战斗结算](../../../raw/current/scripts/components/combat.lua#L938-L959)
- **香蕉冻亲和。** `foodaffinity:AddPrefabAffinity("bananapop", TUNING.AFFINITY_15_CALORIES_SMALL)` 使 `edible:GetHunger` 把此食物的饥饿收益乘 2.2。新鲜标准香蕉冻基础值为 12.5，该接口返回 27.5，入账仍受当前饥饿上限等条件影响。[角色配置](../../../raw/current/scripts/prefabs/wendy.lua#L373-L376) [简中名称](../../../raw/current/scripts/languages/chinese_s.po#L339115-L339117) [食物数值](../../../raw/current/scripts/preparedfoods.lua#L537-L548) [饥饿常量](../../../raw/current/scripts/tuning.lua#L2059-L2069) [亲和乘积](../../../raw/current/scripts/components/edible.lua#L96-L118) [上限](../../../raw/current/scripts/components/hunger.lua#L107)
- **阿比盖尔之花与配方。** 默认模式的新生角色清单含 `abigail_flower`，由通用 `OnNewSpawn` 发放。`ghostlyfriend` 是花和姐妹骨灰罐的 `builder_tag`，`elixirbrewer` 是六种基础灵药的 `builder_tag`；额外配方另查技能。角色在熔炉和暴食走单独的初始化分支。[角色模式清单](../../../raw/current/scripts/prefabs/wendy.lua#L40-L45) [默认配置](../../../raw/current/scripts/tuning.lua#L3448-L3454) [发放](../../../raw/current/scripts/prefabs/player_common.lua#L1478-L1487) [配方](../../../raw/current/scripts/recipes.lua#L149-L166) [模式分支](../../../raw/current/scripts/prefabs/wendy.lua#L359-L386)

### 阿比盖尔的绑定与召回

常规模式下，温蒂先装 [[reference/components/ghostlybond|ghostlybond]]，把羁绊变化、召出、收回、召唤完成和行为切换回调交给它，再 `Init("abigail", …)`。组件在零延时任务里生成幽灵，记录在自己的 `ghost` 字段中并调用幽灵的 `LinkToPlayer`。阿比盖尔在自己身上保存 `_playerlink`，恢复防御模式，将自己接入温蒂的 `leader` 与 `pethealthbar`，设 `persists = false`。组件监听该幽灵的 `death` 与 `onremove`，建成后先 `RecallComplete` 挂回温蒂。[接线](../../../raw/current/scripts/prefabs/wendy.lua#L383-L396) [创建与监听](../../../raw/current/scripts/components/ghostlybond.lua#L147-L165) [回挂](../../../raw/current/scripts/components/ghostlybond.lua#L214-L225) [幽灵侧绑定](../../../raw/current/scripts/prefabs/abigail.lua#L405-L426) [监听温蒂](../../../raw/current/scripts/prefabs/abigail.lua#L454-L456)

| 责任方 | 数据与完成条件 |
|---|---|
| **阿比盖尔之花** · [[reference/prefabs/abigail-flower|物品入口]] | 花的 `summoningitem` 提供动作，库存动作按执行者标签 `ghostfriend_notsummoned` 或 `ghostfriend_summoned` 给召唤或改变行为。对场景幽灵出收回动作还检查 `abigail` 标签、跟随者领袖及 `inlimbo`；服务端动作调用执行者的纽带。花还承载轮盘、联动皮肤和灵药目标重定向，灵药目标取自施用者的 `ghostlybond.ghost`。[花装配](../../../raw/current/scripts/prefabs/abigail_flower.lua#L344-L370) [取药剂目标](../../../raw/current/scripts/prefabs/abigail_flower.lua#L212-L214) [库存候选](../../../raw/current/scripts/componentactions.lua#L2989-L2995) [场景候选](../../../raw/current/scripts/componentactions.lua#L1819-L1823) [执行](../../../raw/current/scripts/actions.lua#L3687-L3707) |
| **温蒂的 `ghostlybond`** | `Summon` 需已有 `ghost` 且 `notsummoned`，解除实体亲子关系、定位并让这只伙伴回到场景。返回场景时重启状态图，阿比盖尔的 `OnStart` 进入 `appear`。组件随后读取传入花的皮肤字段、直接调用温蒂的 `pethealthbar` 并清 `notsummoned`。`appear` 离态才 `SummonComplete`，设 `summoned` 并发完成事件。两个标志映射为温蒂的同名动作标签。温蒂切换行为的回调读取幽灵 `is_defensive`，调用幽灵自己的行为方法。[标志与标签](../../../raw/current/scripts/components/ghostlybond.lua#L1-L7) [返回场景及完成](../../../raw/current/scripts/components/ghostlybond.lua#L167-L200) [返回场景时启动](../../../raw/current/scripts/entityscript.lua#L403-L412) [状态图启动](../../../raw/current/scripts/stategraph.lua#L709-L717) [伙伴开始回调](../../../raw/current/scripts/prefabs/abigail.lua#L324-L326) [回调登记](../../../raw/current/scripts/prefabs/abigail.lua#L956) [离态](../../../raw/current/scripts/stategraphs/SGabigail.lua#L320-L347) [切换回调](../../../raw/current/scripts/prefabs/wendy.lua#L234-L244) |
| **阿比盖尔的状态图** · [[reference/prefabs/abigail#与温蒂绑定|伙伴入口]] | `Recall` 要求已有幽灵、`summoned` 为真且**温蒂**的状态图无 `dissipate`；先清 `summoned`，温蒂的回调再让**阿比盖尔**进 `dissipate`。动画结束时有玩家链接与纽带就进入 `dissipated`，调用 `RecallComplete` 移出场景并回挂温蒂，标记 `notsummoned`。缺链接或纽带则移除幽灵。两个动作标志均为假时，常规库存动作会暂时缺席。[收回门槛与完成](../../../raw/current/scripts/components/ghostlybond.lua#L202-L225) [温蒂回调](../../../raw/current/scripts/prefabs/wendy.lua#L216-L228) [幽灵状态](../../../raw/current/scripts/stategraphs/SGabigail.lua#L379-L424) |

**羁绊与表现。** 等级从 1 到 3，每档需要 480 秒等效进度。纽带把时间乘上 `externalbondtimemultipliers` 的结果累计，且计时逻辑未检查 `summoned`；当前分片的姐妹骨灰罐注册表状态切换时，温蒂回调在已有幽灵的条件下将活跃罐对应的倍率设为 4，失活移除该来源。阿比盖尔监听温蒂的 `ghostlybond_level_change`，按等级取基础生命上限和灯光，存活时按比例重设生命。温蒂的 `_bondlevel` 及 `refreshflowertooltip` 服务于 HUD 和道具表现。花在地上另按最近的合格角色读取羁绊级别，换一朵花不会换掉温蒂持有的幽灵引用。[档值](../../../raw/current/scripts/tuning.lua#L4786-L4809) [日长](../../../raw/current/scripts/tuning.lua#L19-L20) [计时与等级事件](../../../raw/current/scripts/components/ghostlybond.lua#L99-L144) [世界注册表](../../../raw/current/scripts/components/sisturnregistry.lua#L25-L49) [温蒂更新](../../../raw/current/scripts/prefabs/wendy.lua#L254-L274) [幽灵血量和光照](../../../raw/current/scripts/prefabs/abigail.lua#L59-L94) [幽灵等级监听](../../../raw/current/scripts/prefabs/abigail.lua#L352-L358) [温蒂网络通知](../../../raw/current/scripts/prefabs/wendy.lua#L201-L208) [提示刷新](../../../raw/current/scripts/prefabs/wendy.lua#L230-L244) [落地花](../../../raw/current/scripts/prefabs/abigail_flower.lua#L57-L94)

**理智与生命改动。** 角色有理智组件且没有 `migration` 时，召唤获 15 理智，普通收回扣 15，以 `Recall(true)` 收回则扣 30。温蒂安装的 `health.redirect` 只有同时存在未在 limbo 的幽灵并有 `ghostlybond_redirect` 标签才转发 `amount`，转发没有区分增血／扣血，也不转发其他参数。该角色初始化安装此回调，扩展此行为时应同时提供标签来源，健康组件在自身无敌和吸收分支前尝试重定向。[理智回调](../../../raw/current/scripts/prefabs/wendy.lua#L210-L228) [基数](../../../raw/current/scripts/tuning.lua#L2035) [重定向条件](../../../raw/current/scripts/prefabs/wendy.lua#L348-L355) [角色接线](../../../raw/current/scripts/prefabs/wendy.lua#L395-L402) [生命消费](../../../raw/current/scripts/components/health.lua#L613-L629)

### 失去伙伴、退出与载入

| 触发 | 实际后果与修改边界 |
|---|---|
| **阿比盖尔死亡** | 纽带的 `death` 监听先 `SetBondLevel(1)` 再尝试 `Recall(true)`，仍受收回门槛约束。正常完成消散后，同一实体已回挂，若仍死亡则 `SetCurrentHealth(1)`。主动收回走 `Recall(false)`，没有这次羁绊降级。[死亡监听体](../../../raw/current/scripts/components/ghostlybond.lua#L14-L17) [收回判定](../../../raw/current/scripts/components/ghostlybond.lua#L202-L225) [消散完成](../../../raw/current/scripts/stategraphs/SGabigail.lua#L410-L424) [主动收回](../../../raw/current/scripts/actions.lua#L3693-L3697) |
| **直接移除伙伴** | 温蒂还监听其 `onremove` 时，组件先清 `ghost`，再新建并绑定一只 1 级、尚未召出的幽灵。销毁旧实体无法保持旧实体的血量、药效或引用；普通 `RecallComplete` 只移出场景并回挂。[移除回调](../../../raw/current/scripts/components/ghostlybond.lua#L9-L12) [补生](../../../raw/current/scripts/components/ghostlybond.lua#L155-L165) [回挂](../../../raw/current/scripts/components/ghostlybond.lua#L214-L225) |
| **温蒂死亡或变鬼** | 两事件共用角色回调，先尝试普通 `Recall()`，再 `PauseBonding()`。角色收到 `ms_respawnedfromghost` 后重设为 1 级并 `ResumeBonding()`。[角色回调](../../../raw/current/scripts/prefabs/wendy.lua#L191-L199) [事件接线](../../../raw/current/scripts/prefabs/wendy.lua#L398-L402) [计时启停](../../../raw/current/scripts/components/ghostlybond.lua#L99-L128) |
| **退出、迁移、换角** | 通用 `OnDespawn` 调温蒂的角色清理；`ms_playerreroll` 也经 `OnReroll` 走同一函数。有状态图且还在场景的幽灵进入 `dissipate`（若已在该状态则沿用），并预约 `25 * FRAMES` 后 `Remove`。退出的 `PlayerRemove` 顺序是清理 → 序列化或删档 → 移除玩家。阿比盖尔监听玩家 `onremove` 并清 `_playerlink`，玩家移除也会撤掉所监听的事件；场景中的旧幽灵随后退场时不会再由这个已移除的玩家触发补生。[角色清理](../../../raw/current/scripts/prefabs/wendy.lua#L176-L189) [接线](../../../raw/current/scripts/prefabs/wendy.lua#L418-L421) [公共清理](../../../raw/current/scripts/prefabs/player_common.lua#L1415-L1420) [退出顺序](../../../raw/current/scripts/components/playerspawner.lua#L81-L102) [清玩家链接](../../../raw/current/scripts/prefabs/abigail.lua#L376-L378) [监听登记](../../../raw/current/scripts/prefabs/abigail.lua#L454-L456) [移除顺序](../../../raw/current/scripts/entityscript.lua#L1739-L1751) |
| **常规重连与旧档** | `ResumeExistingUserSession` 把玩家数据交给 `SetPersistData`，顺序为公共预载、组件载入、玩家载入。`ghostlybond:OnSave` 嵌入等级、累计时间、幽灵存档及 `ghostinlimbo`。有幽灵记录时，组件先取消待执行的建幽灵任务。`SpawnSaveRecord` 成功后重绑伙伴，再按 `ghostinlimbo` 直接完成收回或召唤，跳过 `Summon` 与 `Recall` 的理智回调。新构造载入无幽灵记录的旧档时，初始化任务仍可运行。若有记录但 `SpawnSaveRecord` 返回 `nil`，初始化任务已经取消。`ghostinlimbo` 为真时，`RecallComplete` 对空的 `self.ghost` 调用 `RemoveFromScene`，触发 Lua 错误。为假或缺失时，`SummonComplete` 仍设 `summoned` 并发送完成事件，但伙伴引用为空。温蒂自身的旧档 `data.abigail` 分支补给花，`data.questghost` 是另存的小幽灵任务。组件另给自动存档快照重建清理留了同刻生成例外，先卸该伙伴的移除监听再 `Remove`。[重连接口](../../../raw/current/scripts/mainfunctions.lua#L2101-L2106) [生成失败分支](../../../raw/current/scripts/mainfunctions.lua#L464-L477) [数据回放](../../../raw/current/scripts/entityscript.lua#L1988-L2013) [预载迁移容器](../../../raw/current/scripts/prefabs/player_common.lua#L1255-L1262) [保存、恢复与快照清理](../../../raw/current/scripts/components/ghostlybond.lua#L44-L92) [默认生成任务](../../../raw/current/scripts/components/ghostlybond.lua#L147-L153) [召唤完成](../../../raw/current/scripts/components/ghostlybond.lua#L192-L200) [收回完成](../../../raw/current/scripts/components/ghostlybond.lua#L214-L225) [角色兼容](../../../raw/current/scripts/prefabs/wendy.lua#L319-L341) |

### 温蒂皮肤

27 项均列在 `PREFAB_SKINS.wendy`，由 `CreatePrefabSkin` 登记为 `base_prefab = "wendy"`、`type = "base"`。皮肤注册的实体工厂为 `nil`，温蒂本体仍由 `MakePlayerCharacter` 创建。27 项的 `ghost_skin` 均为 `ghost_wendy_build`，均无 `linked_beard`。生者 build 见表，简中名逐项取 `STRINGS.SKIN_NAMES.<皮肤键>`。[宿主表](../../../raw/current/scripts/prefabskins.lua#L2431-L2460) [皮肤工厂](../../../raw/current/scripts/prefabskin.lua#L4067-L4091) [名称读取](../../../raw/current/scripts/skinsutils.lua#L905-L920)

| 主体皮肤键 | 简中名 | 生者 build | 注册 |
|---|---|---|---|
| `wendy_ancient` | [古代](../../../raw/current/scripts/languages/chinese_s.po#L409645-L409647) | `wendy_ancient` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16558-L16568) |
| `wendy_combatant` | [挑战者](../../../raw/current/scripts/languages/chinese_s.po#L409650-L409652) | `wendy_combatant` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16570-L16578) |
| `wendy_cook` | [厨师](../../../raw/current/scripts/languages/chinese_s.po#L409655-L409657) | `wendy_cook` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16580-L16588) |
| `wendy_creepy` | [超自然](../../../raw/current/scripts/languages/chinese_s.po#L409660-L409662) | `wendy_creepy` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16590-L16600) |
| `wendy_formal` | [贵宾](../../../raw/current/scripts/languages/chinese_s.po#L409665-L409667) | `wendy_formal` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16602-L16612) |
| `wendy_formalp` | [贵宾](../../../raw/current/scripts/languages/chinese_s.po#L409670-L409672) | `wendy_formal` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16614-L16626) |
| `wendy_gladiator` | [角斗士](../../../raw/current/scripts/languages/chinese_s.po#L409675-L409677) | `wendy_gladiator` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16628-L16638) |
| `wendy_handmedown` | [怀旧](../../../raw/current/scripts/languages/chinese_s.po#L409680-L409682) | `wendy_handmedown` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16640-L16651) |
| `wendy_hazard` | [防化兵](../../../raw/current/scripts/languages/chinese_s.po#L409685-L409687) | `wendy_hazard` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16653-L16663) |
| `wendy_ice` | [下雪](../../../raw/current/scripts/languages/chinese_s.po#L409690-L409692) | `wendy_ice` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16665-L16675) |
| `wendy_lunar` | [前往月亮](../../../raw/current/scripts/languages/chinese_s.po#L409695-L409697) | `wendy_lunar` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16677-L16688) |
| `wendy_lureplant` | [眼球草服饰](../../../raw/current/scripts/languages/chinese_s.po#L409700-L409702) | `wendy_lureplant` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16690-L16701) |
| `wendy_lureplant_d` | [食人花温蒂之颅](../../../raw/current/scripts/languages/chinese_s.po#L409705-L409707) | `wendy_lureplant_d` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16703-L16714) |
| `wendy_lureplant_p` | [食人花温蒂之颅](../../../raw/current/scripts/languages/chinese_s.po#L409710-L409712) | `wendy_lureplant_d` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16716-L16728) |
| `wendy_magma` | [岩浆](../../../raw/current/scripts/languages/chinese_s.po#L409715-L409717) | `wendy_magma` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16730-L16740) |
| `wendy_masquerade` | [假面舞会](../../../raw/current/scripts/languages/chinese_s.po#L409720-L409722) | `wendy_masquerade` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16742-L16752) |
| `wendy_nature` | [绿色系](../../../raw/current/scripts/languages/chinese_s.po#L409725-L409727) | `wendy_nature` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16754-L16764) |
| `wendy_none` | [温蒂](../../../raw/current/scripts/languages/chinese_s.po#L409730-L409732) | `wendy` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16766-L16777) |
| `wendy_pirate` | [江洋大盗](../../../raw/current/scripts/languages/chinese_s.po#L409735-L409737) | `wendy_pirate` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16779-L16789) |
| `wendy_rose` | [玫瑰](../../../raw/current/scripts/languages/chinese_s.po#L409740-L409742) | `wendy_rose` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16791-L16801) |
| `wendy_rosep` | [玫瑰](../../../raw/current/scripts/languages/chinese_s.po#L409745-L409747) | `wendy_rose` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16803-L16815) |
| `wendy_shadow` | [凯旋](../../../raw/current/scripts/languages/chinese_s.po#L409750-L409752) | `wendy_shadow` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16817-L16827) |
| `wendy_shadowp` | [凯旋](../../../raw/current/scripts/languages/chinese_s.po#L409755-L409757) | `wendy_shadow` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16829-L16841) |
| `wendy_survivor` | [冒险家](../../../raw/current/scripts/languages/chinese_s.po#L409760-L409762) | `wendy_survivor` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16843-L16853) |
| `wendy_survivorp` | [冒险家](../../../raw/current/scripts/languages/chinese_s.po#L409765-L409767) | `wendy_survivor` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16855-L16867) |
| `wendy_victorian` | [维多利亚](../../../raw/current/scripts/languages/chinese_s.po#L409770-L409772) | `wendy_victorian` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16869-L16880) |
| `wendy_yule` | [欢乐](../../../raw/current/scripts/languages/chinese_s.po#L409775-L409777) | `wendy_yule` | [定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L16882-L16892) |

- **默认与衣柜。** 对有效原版角色的出生请求，服务端直接接受 `wendy_none`，其他基础皮肤须由玩家持有且列在温蒂宿主表。新生回调分别设置服装和基础皮肤，再应用 `normal_skin`。衣柜自用分支按角色基础皮肤表筛选，提交无效的基础键时回退到 `_none`，服装按槽更新。`SetSkinName` 将空串转换为 `wendy_none`，从 `Prefabs[skin_name].skins` 取模式表。`SetSkinMode` 把相应 build 应用于 `AnimState`，网络同步仍使用登记的皮肤键和服装槽值。[出生校验与设置](../../../raw/current/scripts/networking.lua#L214-L259) [衣柜候选](../../../raw/current/scripts/skinsutils.lua#L1459-L1471) [衣柜差量](../../../raw/current/scripts/components/wardrobe.lua#L198-L228) [各槽应用](../../../raw/current/scripts/components/wardrobe.lua#L260-L295) [读皮肤键](../../../raw/current/scripts/components/skinner.lua#L577-L611) [应用与同步](../../../raw/current/scripts/components/skinner.lua#L459-L482)
- **变鬼与复活。** 玩家变鬼流程切换动画 bank、`ghost_skin`、`SGwilsonghost` 和鬼魂物理，沿原皮肤键取鬼魂 build。应用外观时会清理旧服装符号覆盖，仅在允许服装的模式重新应用，原服装槽数据仍用于恢复和同步。常规复活有来源实体或使用怀表时调用 `ApplySkinOverrides`，告密的心在 `reviver_rebirth` 状态中调用，温蒂恢复 `normal_skin`。挑战者和厨师的 `Event` 是外观稀有度，角色的熔炉／暴食初始化分别读取服务器游戏模式。[变鬼](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L702-L725) [服装应用](../../../raw/current/scripts/components/skinner.lua#L43-L57) [服装适用模式](../../../raw/current/scripts/constants.lua#L2768-L2780) [复活](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L358-L411) [告密的心状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15382-L15391) [恢复外观](../../../raw/current/scripts/prefabs/player_common.lua#L1825-L1832) [温蒂的模式分支](../../../raw/current/scripts/prefabs/wendy.lua#L378-L386)
- **同题材与共享 build。** 贵宾、玫瑰、凯旋、冒险家各有一对独立皮肤键，共享各自的生者 build。两款食人花温蒂之颅共用生者 build `wendy_lureplant_d`，肖像均取自 `wendy_lureplant`。`_d` 是 `HeirloomElegant`，`_p` 是 `Elegant`、`Woven`。眼球草服饰 `wendy_lureplant` 自有生者 build。`body_wendy_lureplant` 与 `body_wendy_lureplantp` 属衣柜 `body` 槽，世界实体的世纪之花归 [[reference/prefabs/plant-spawners#世纪之花皮肤|食人花皮肤]]。防化兵借用 `wilson_hazard` 肖像，库存也关联该键，生者仍用 `wendy_hazard`。[共用 build 登记](../../../raw/current/scripts/skins_defs_data.lua#L3838-L3863) [身体服饰](../../../raw/current/scripts/clothing.lua#L2902-L2925) [世纪之花的宿主](../../../raw/current/scripts/prefabs/skinprefabs.lua#L4839-L4849) [肖像读取](../../../raw/current/scripts/skinsutils.lua#L140-L159) [防化兵库存关联](../../../raw/current/scripts/skins_defs_data.lua#L5043)
- **阿比盖尔与花。** 眼球草套件的 `output_items` 分列 `wendy_lureplant_p`、`body_wendy_lureplantp`、`abigail_lureplant`，古代套件也分列温蒂和阿比盖尔。阿比盖尔的 `item` 皮肤通过 `granted_items` 指向同套花皮肤，见 [[reference/prefabs/abigail#阿比盖尔皮肤|阿比盖尔皮肤]]及[[reference/prefabs/abigail-flower#花皮肤|花皮肤]]。发放初始物品时，有物品栏槽的分支按物品 prefab 键从 `starting_item_skins` 取皮肤。已有绑定幽灵且 `notsummoned` 为真时，`Summon(花)` 用花自己的 `linked_skinname` 和 `skin_id` 请求为阿比盖尔换肤，并把 `linked_skinname` 交给宠物血条。温蒂本体的皮肤键用于玩家 `AnimState`，召唤换肤读取的是花。[眼球草套件](../../../raw/current/scripts/misc_items.lua#L2228-L2240) [古代套件](../../../raw/current/scripts/misc_items.lua#L6441-L6453) [幽灵与花登记](../../../raw/current/scripts/prefabs/skinprefabs.lua#L317-L327) [初始物品](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L863-L874) [花侧设值](../../../raw/current/scripts/prefabskin.lua#L2274-L2288) [召唤传递](../../../raw/current/scripts/components/ghostlybond.lua#L167-L178)

## 技能树

注册表列出 `wendy`，由 `prefabs/skilltree_defs.lua` 按角色名加载 `prefabs/skilltree_wendy.lua`。以下按源码分组定位效果，节点前置、配方门槛和伙伴重载见 [[reference/mechanisms/wendy-skilltree|温蒂技能树]]。[角色名单](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L282-L289) [加载与注册](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L299-L310)

| 分支 | 学习后改哪一端 |
|---|---|
| 受佑姐妹骨灰罐 | 按建造者技能设置罐的保鲜与理智光环强度，温蒂还可为附近玩家提供负光环减免。第 3 档改供花门槛与阿比盖尔的月树花效果。 |
| 灵药 | 解锁野餐盒与升级羁绊的药剂，另有施用时长及实际制作额外产量。制作、开箱、施用分别有消费者。 |
| 鬼魂复仇 | 公共玩家的 `avengingghost` 在玩家变鬼时查附近技能，临时让该玩家鬼魂启用攻击光环。 |
| 小惊吓任务 | 墓碑生成、任务布置和捡到玩具时的额外哀悼荣耀分别查询技能。 |
| 哀悼荣耀与墓碑 | 前者开放蝴蝶、花冠、复活祭坛配方。墓碑支线提供装饰和挖墓资格，后续节点开放灵魂容器与手作墓碑配方。 |
| 幽灵团队 | 花按持有者技能更新轮盘，阿比盖尔收事件或走状态图执行，基础收回和切换行为依旧由纽带控制。 |
| 暗影／月亮姐妹情 | 首级互斥且分别有击杀记录锁，亲和写入温蒂和伙伴。二级开放对应灵药，三级分别在 `murdered` 事件及月晷变形动作接入。 |

## 验证记录

- 源码审阅于 2026-12-01，Steam buildid 26797476。核对生存模式角色设置、应用属性的组件、动作与状态、伙伴死亡／移除、玩家退场及载入链。
- 2026-12-02 同版核对 27 项基础皮肤的宿主、类型、简中名和 build，以及玩家生者／鬼魂模式、服装槽和花到阿比盖尔的换肤路径。
- 未覆盖皮肤库存发放、动画资源与实际换肤表现。未实测损坏存档、跨分片断线竞态、花与玩家的 HUD 同步表现，以及熔炉／暴食的独立玩法。未运行游戏。

返回 [[index/reference/prefabs/player-characters-index|玩家角色本体]]。
