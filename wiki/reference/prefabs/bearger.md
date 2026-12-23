---
title: "熊獾与装甲熊獾（bearger、mutatedbearger）"
created: 2026-11-22
updated: 2026-12-20
type: prefab
summary: "查秋季熊獾刷新、普通熊獾的冬眠与掉落、尸体如何变成装甲熊獾，以及装甲熊獾的砸地、硬直与核化液条件。"
aliases: ["bearger", "mutatedbearger", "bearger_sinkhole", "熊獾", "装甲熊獾", "变异熊獾", "熊獾怎么刷新", "熊獾冬眠", "熊獾掉落", "熊獾尸体复苏", "装甲熊獾硬直", "装甲熊獾砸地地陷", "装甲熊獾核化液"]
tags: [prefab, creature, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/bearger.lua", "stategraphs/SGbearger.lua", "brains/beargerbrain.lua", "components/beargerspawner.lua", "prefabs/forest.lua", "tuning.lua", "entityscript.lua", "entityreplica.lua", "components/combat.lua", "standardcomponents.lua", "components/health.lua", "componentutil.lua", "stategraphs/commonstates.lua", "prefabs/corpses.lua", "prefabs/corpses_defs.lua", "prefabs/corpse_gestalt.lua", "brains/corpse_gestalt_brain.lua", "stategraphs/SGlunarthrall_plant_gestalt.lua", "components/corpsepersistmanager.lua", "components/mutatedbuzzardmanager.lua", "components/riftspawner.lua", "components/groundpounder.lua", "components/lootdropper.lua", "components/lunarriftmutationsmanager.lua", "components/wagboss_tracker.lua", "prefabs/bearger_fx.lua", "prefabs/eyeofterror_sinkhole.lua", "prefabs/bearger_fur.lua", "recipes.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 熊獾与装甲熊獾（bearger、mutatedbearger）

## 快速判断

- 熊獾是森林世界秋季刷新器生成的巨兽。装甲熊獾由符合月裂隙变异条件的熊獾尸体复苏，两形态共用状态图和行为树。生成门禁见[刷新与复苏](#刷新与复苏)。[森林安装](../../../raw/current/scripts/prefabs/forest.lua#L659) [共同装配](../../../raw/current/scripts/prefabs/bearger.lua#L544-L550)
- 查觅食、冲锋和岸边追击，见 [[reference/mechanisms/ai/beargerbrain#关键流程|行为树决策]]。查挥击、震地、后跳砸地的实际命中及平面伤害触发硬直的窗口，见 [[reference/stategraphs/SGbearger#装甲熊獾连击砸地和硬直|状态图]]。[决策树](../../../raw/current/scripts/brains/beargerbrain.lua#L251-L305) [砸地后受击](../../../raw/current/scripts/stategraphs/SGbearger.lua#L1455-L1535)
- 两形态都会掉[[reference/prefabs/furtuft#来源熊獾掉毛|毛丛]]。普通熊獾的击杀清单含熊皮，装甲熊獾的清单另行读取旺普战斗进度。普通熊獾发生留尸且过早休眠时，可能越过写入清单的死亡帧。[掉毛接线](../../../raw/current/scripts/prefabs/bearger.lua#L487-L494) [击杀与休眠分支](../../../raw/current/scripts/components/health.lua#L584-L610) [死亡结算](#死亡掉落与留尸)

## 注册与构造

| 主注册 | 工厂与端分界 | 主模拟专属配置 |
|---|---|---|
| `bearger`（熊獾） | `normalfn` → `commonfn`，冬季盛宴用 `bearger_yule`，否则 `bearger_build`。共同实现先设置网络、巨兽物理和 `bearger` bank，再在 `SetPristine` 后按主模拟分支挂组件。 | 生命 6000，基础普通伤害 175，起手距离 5，攻击间隔 3 秒。安装饮食、偷取、冬眠与秋季刷新器相关事件。[注册](../../../raw/current/scripts/prefabs/bearger.lua#L844-L846) [共同构造](../../../raw/current/scripts/prefabs/bearger.lua#L423-L460) [普通配置](../../../raw/current/scripts/prefabs/bearger.lua#L555-L605) [常量](../../../raw/current/scripts/tuning.lua#L2659-L2668) |
| `mutatedbearger`（装甲熊獾） | `mutatedfn` → `commonfn("bearger_mutated", mutatedcommonfn)`。共享构造在 `SetPristine` 前调用变异回调，增加月亮阵营与 `bearger_blocker` 等标签及转向同步。 | 生命 8000，基础普通伤害 175、位面伤害 30，起手距离 6，攻击间隔 3 秒。启用连击、后跳和恢复状态，挂 `planarentity`／`planardamage`，并设置 `sg.mem.nocorpse`。[变异公用回调](../../../raw/current/scripts/prefabs/bearger.lua#L759-L793) [变异配置](../../../raw/current/scripts/prefabs/bearger.lua#L796-L839) [常量](../../../raw/current/scripts/tuning.lua#L7964-L7972) |

主名称取简中名称键 `STRINGS.NAMES.BEARGER` 和 `STRINGS.NAMES.MUTATEDBEARGER`。尸体工厂按原生物键取显示名，注册名 `beargercorpse` 用于区分独立尸体实体。[熊獾](../../../raw/current/scripts/languages/chinese_s.po#L341950-L341952) [装甲熊獾](../../../raw/current/scripts/languages/chinese_s.po#L348850-L348852) [尸体名](../../../raw/current/scripts/prefabs/corpses.lua#L60-L63)

## 刷新与复苏

### 秋季熊獾的生成和冬眠

1. 森林的 `beargerspawner` 用 `SPAWN_BEARGER` 初始化世界计时器开关。自然排程要求秋季、世界日 `cycles > NO_BOSS_TIME`（26）、本轮还有配额，而且曾击杀时距上次击杀也须超过 26 天。符合重掷时点才按 `BEARGER_CHANCES` 掷配额，活跃熊獾记入已生成数。[实例与季节门禁](../../../raw/current/scripts/components/beargerspawner.lua#L54-L67) [秋季掷骰](../../../raw/current/scripts/components/beargerspawner.lua#L159-L182) [开关](../../../raw/current/scripts/components/beargerspawner.lua#L259-L271) [天数](../../../raw/current/scripts/tuning.lua#L3051)
2. 到点有目标玩家才调用 `ReleaseHassler`。该函数再次检查配额，若世界有 `bearger_blocker` 实体就退回。装甲熊獾和独立普通熊獾尸体都有此标签。找得到目标周围可走的偏移点时，才创建 `bearger`、传送并记账。调试的 `SummonMonster` 可将计时器置为 10 秒，最终仍进计时器回调和 `ReleaseHassler`。[到点](../../../raw/current/scripts/components/beargerspawner.lua#L234-L244) [放出](../../../raw/current/scripts/components/beargerspawner.lua#L91-L152) [标签](../../../raw/current/scripts/prefabs/bearger.lua#L759-L764) [尸体标签](../../../raw/current/scripts/prefabs/corpses_defs.lua#L216-L232) [调试入口](../../../raw/current/scripts/components/beargerspawner.lua#L421-L429)
3. 普通熊獾的 `sleeper` 在冬、春且没有战斗目标、未在承受火伤时允许自然冬眠。通过睡眠测试时停掉毛、设置睡眠表现；离开冬春后的唤醒测试重启掉毛。睡醒事件还会重记游荡所用的 `spawnpoint`。[季节与睡醒测试](../../../raw/current/scripts/prefabs/bearger.lua#L181-L191) [测试副作用](../../../raw/current/scripts/prefabs/bearger.lua#L282-L306) [醒来与安装](../../../raw/current/scripts/prefabs/bearger.lua#L391-L393) [挂载](../../../raw/current/scripts/prefabs/bearger.lua#L581-L603)

### 普通尸体到装甲熊獾

1. 普通熊獾通过 `SPAWN_MUTATED_BEARGER` 接通月裂隙变异。留尸门禁可由世界尸体保留策略或裂隙变异门禁通过。裂隙分支要求有相应 SG 状态、`nolunarmutate` 未禁用、设置允许、有 `riftspawner` 时存在活跃月裂隙，并排除海上和燃烧中的原实体。通过前置门禁后，按宿主概率或默认基准 1 走 `TryLuckRoll`，抽签结果缓存。尸体保留策略与裂隙变异资格各自判定，例如变异秃鹫迁徙或在附近也可能让普通熊獾留尸。[宿主开关](../../../raw/current/scripts/prefabs/bearger.lua#L599-L605) [资格](../../../raw/current/scripts/componentutil.lua#L1472-L1487) [门禁与抽签](../../../raw/current/scripts/componentutil.lua#L1495-L1560) [活跃裂隙](../../../raw/current/scripts/components/riftspawner.lua#L307-L313) [保留外层](../../../raw/current/scripts/components/corpsepersistmanager.lua#L80-L96) [秃鹫保留策略](../../../raw/current/scripts/components/mutatedbuzzardmanager.lua#L377-L408)
2. `TryEntityToCorpse` 实际换成 `beargercorpse` 后，再判断裂隙变异；通过则调用 `SetGestaltCorpse`。它尝试生成并追踪 `corpse_gestalt`，让其锁定尸体。已生成的尸体若被点燃，会解除来附身的 gestalt 的目标。裂隙变异目标从尸体定义解析为 `mutatedbearger`。[替换与复判](../../../raw/current/scripts/componentutil.lua#L1563-L1601) [尸体定义](../../../raw/current/scripts/prefabs/corpses_defs.lua#L216-L232) [生成并追踪](../../../raw/current/scripts/prefabs/corpses.lua#L325-L338) [点燃](../../../raw/current/scripts/prefabs/corpses.lua#L29-L35) [开始安排](../../../raw/current/scripts/prefabs/corpses.lua#L371-L376)
3. gestalt 靠近尸体进 `infest_corpse`，到该状态第 19 帧才请求复苏；尸体休眠时也可能由估时任务请求复苏。`StartLunarRiftMutation` 检查尸体仍可持久化，休眠时直接 `ReplacePrefab`，醒着时走变异动画，动画末生成装甲熊獾并启动其出场后段。读档恢复已在变异的尸体可跳过抽搐前段。[靠近](../../../raw/current/scripts/brains/corpse_gestalt_brain.lua#L22-L33) [附身帧](../../../raw/current/scripts/stategraphs/SGlunarthrall_plant_gestalt.lua#L122-L158) [休眠估时](../../../raw/current/scripts/prefabs/corpses.lua#L302-L345) [读档入口](../../../raw/current/scripts/prefabs/corpses.lua#L138-L140) [实际复苏入口](../../../raw/current/scripts/prefabs/corpses.lua#L243-L265) [动画结点](../../../raw/current/scripts/stategraphs/commonstates.lua#L2788-L2821)

## 死亡掉落与留尸

| 情形 | 结算 |
|---|---|
| 熊獾基础清单 | 8 份 `meat`、1 张 `bearger_fur`（熊皮）、1 件 `chesspiece_bearger_sketch`。普通形态的死亡监听停掉毛、登记击杀成就并推送 `beargerkilled`，刷新器借此记击杀日、清活跃记录并停计时。仅移除另推送 `beargerremoved`。[清单](../../../raw/current/scripts/prefabs/bearger.lua#L76-L88) [死亡与移除](../../../raw/current/scripts/prefabs/bearger.lua#L335-L343) [刷新器处理](../../../raw/current/scripts/components/beargerspawner.lua#L218-L231) |
| 熊獾死亡第 48 帧 | `health` 在生命过零时先计算留尸资格。实际进入 `death` 动画后第 48 帧，`DropDeathLoot` 记掉落等级 1，留尸路径生成并暂存清单，普通淡出路径调用 `DropLoot` 当场落地。四足入场可先经过站立过渡，帧号从死亡动画所属状态起算。[过零](../../../raw/current/scripts/components/health.lua#L584-L610) [死亡态](../../../raw/current/scripts/stategraphs/SGbearger.lua#L1546-L1571) [暂存或落地](../../../raw/current/scripts/entityscript.lua#L2173-L2204) |
| 熊獾进入尸体态 | 死亡动画结束时，符合留尸才进入 `corpse` 等候第 1 帧替换。留尸中实体休眠可直接进入 `corpse` 并立即要求替换，早于第 48 帧时，独立尸体接不到该帧才生成的清单。替换会复判此刻的留尸资格。失败路径清存档标记、去碰撞并淡出，无补发地面掉落的调用。[休眠直切](../../../raw/current/scripts/components/health.lua#L556-L563) [动画结束](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2898) [替换或淡出](../../../raw/current/scripts/stategraphs/commonstates.lua#L2521-L2585) [复制清单](../../../raw/current/scripts/componentutil.lua#L1563-L1584) |
| 独立尸体的已有清单 | 普通熊獾尸体带 `epiccorpse`，裂隙分支在 `SetGestaltCorpse` 尝试生成 gestalt 时便调用 `DropCorpseLoot`。该函数只处理已有 `corpse_loot`，落地后清空，醒着复苏动画尾也调用同一函数。若清单留到尸体降至 `meat_level >= 2` 且仍为多件，熊皮会先按每张 30 撮替换为毛丛，再以当前肉量比例结算。[标签](../../../raw/current/scripts/prefabs/corpses_defs.lua#L216-L232) [即时结算](../../../raw/current/scripts/prefabs/corpses.lua#L371-L376) [结算与清空](../../../raw/current/scripts/prefabs/corpses.lua#L465-L495) [换算](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1467-L1472) [动画尾](../../../raw/current/scripts/stategraphs/commonstates.lua#L2804-L2820) |
| 装甲熊獾 | `nocorpse` 使通用留尸门禁直接失败。第 48 帧基础清单是 3 份腐烂食物、1 份纯粹辉煌、1 件装甲熊獾雕塑草图。表中还有独立判定的第 4 份腐烂食物（基础概率 0.5）与第 2 份纯粹辉煌（0.75）。世界上的 `wagboss_tracker` 在生成清单当时返回已击败才另加 1 份核化液。死亡监听停掉毛，并在有 `lunarriftmutationsmanager` 时登记变异击杀。每种在当前表内只登记一次。新生成的瓦格斯塔夫移位后，管理器仍持有引用才会调用转向与对话，见 [[reference/components/lunarriftmutationsmanager#关键接口|出场与休眠]]。[装甲清单](../../../raw/current/scripts/prefabs/bearger.lua#L90-L99) [核化液门禁](../../../raw/current/scripts/prefabs/bearger.lua#L753-L756) [宿主接线](../../../raw/current/scripts/prefabs/bearger.lua#L814-L830) [击杀登记](../../../raw/current/scripts/prefabs/bearger.lua#L402-L407) [世界进度](../../../raw/current/scripts/components/wagboss_tracker.lua#L12-L14) [登记规则](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L75-L92) [生成清单](../../../raw/current/scripts/components/lootdropper.lua#L186-L226) [留尸判定](../../../raw/current/scripts/componentutil.lua#L1472-L1475) |

基础清单之外，实际 `DropLoot` 执行烧焦替换及冬季盛宴饰品逻辑。普通与装甲各有 1 件基础饰品及自己的 Boss 饰品配置，普通尸体的掉落器按原生物名取活动配置。有旧档 `looted` 标记时，宿主读档先恢复掉落等级，若已死亡就直接进 `corpse`。[活动配置](../../../raw/current/scripts/tuning.lua#L3611-L3627) [落地处理](../../../raw/current/scripts/components/lootdropper.lua#L415-L465) [尸体活动键](../../../raw/current/scripts/prefabs/corpses.lua#L744-L745) [兼容读档](../../../raw/current/scripts/prefabs/bearger.lua#L160-L178)

## 关联机制导航

### 主体组件与实际同步

| 对象 | 本族用途和条件 | 入口及组装证据 |
|---|---|---|
| `sanityaura`、`inspectable` | 主模拟共用。无战斗目标为大负理智光环，有目标切到更大的负光环。检查组件启用 `RecordViews`。 | [[reference/components/sanityaura]] · [[reference/components/inspectable]] · [光环函数](../../../raw/current/scripts/prefabs/bearger.lua#L103-L105) [组件](../../../raw/current/scripts/prefabs/bearger.lua#L467-L472) [记录检查](../../../raw/current/scripts/prefabs/bearger.lua#L494-L499) |
| `health`、`combat`、`explosiveresist` | 主模拟共用。两形态各设重选目标，保留目标共用 `CanTarget`。无武器出手对玩家类目标的普通伤害乘 0.5，位面伤害有独立计算。 | [[reference/components/health]] · [[reference/components/combat]] · [[reference/components/explosiveresist]] · [共同组装](../../../raw/current/scripts/prefabs/bearger.lua#L472-L483) [伤害计算](../../../raw/current/scripts/components/combat.lua#L880-L902) [乘数](../../../raw/current/scripts/components/combat.lua#L938-L952) |
| `lootdropper`、`deathloothandler`、`shedder` | 主模拟共用掉落器。结算时动态挂 `deathloothandler`。活体掉毛用 `furtuft`，高度 6.5，间隔 45 秒，震地回调另有 0.2 基础概率触发 `DoMultiShed(3, false)`。 | [[reference/components/deathloothandler#entityscript-辅助方法|掉落暂存]] · [[reference/components/shedder]] · [挂载](../../../raw/current/scripts/prefabs/bearger.lua#L487-L494) [震地回调](../../../raw/current/scripts/prefabs/bearger.lua#L261-L265) [间隔](../../../raw/current/scripts/tuning.lua#L2672) [概率](../../../raw/current/scripts/tuning.lua#L9384) [动态挂载](../../../raw/current/scripts/entityscript.lua#L2173-L2197) |
| `groundpounder`、`timer`、`knownlocations` | 主模拟共用。震地用环模式，三环均允许判伤、破坏和推船，环步距 2、半宽 1.5。计时器由 SG 执行冷却与硬直，已知位置供 Brain 查出生点。 | [[reference/components/groundpounder#典型接入|环状震地]] · [[reference/components/timer]] · [[reference/components/knownlocations]] · [组装](../../../raw/current/scripts/prefabs/bearger.lua#L503-L514) [出生点](../../../raw/current/scripts/brains/beargerbrain.lua#L308-L310) |
| `drownable`、`locomotor` | 主模拟共用。组装可淹没组件与移动器，SG 配沉没上岸和虚空坠落状态。 | [[reference/components/drownable]] · [[reference/components/locomotor]] · [安装](../../../raw/current/scripts/prefabs/bearger.lua#L518-L523) [移动器](../../../raw/current/scripts/prefabs/bearger.lua#L544-L550) [状态](../../../raw/current/scripts/stategraphs/SGbearger.lua#L2273-L2274) |
| `burnable`、`propagator`、`freezable` | 主模拟共用 helper，分别以 `swap_fire` 和 `bearger_body` 挂效果。燃烧 helper 同时安装传播器，冻结 helper 设抵抗 4。 | [[reference/components/burnable]] · [[reference/components/propagator]] · [[reference/components/freezable]] · [宿主](../../../raw/current/scripts/prefabs/bearger.lua#L527-L528) [燃烧 helper](../../../raw/current/scripts/standardcomponents.lua#L277-L287) [冻结 helper](../../../raw/current/scripts/standardcomponents.lua#L370-L376) |
| `inventory`、`eater`、`thief`、`sleeper` | 普通主模拟专属。用 `FOODGROUP.BEARGER`，整组进食，Brain 用有无相应组件过滤觅食。`sleeper` 抵抗 4。 | [[reference/components/eater]] · [[reference/components/thief]] · [[reference/components/sleeper]] · [普通专属](../../../raw/current/scripts/prefabs/bearger.lua#L567-L587) |
| `planarentity`、`planardamage` | 装甲主模拟专属。前者参与普通伤害消减，后者供命中时读取位面伤害。 | [[reference/components/planarentity]] · [[reference/components/planardamage]] · [安装](../../../raw/current/scripts/prefabs/bearger.lua#L824-L828) [伤害接入](../../../raw/current/scripts/components/combat.lua#L653-L666) |
| `combat`／`health`／普通 `inventory` Replica，`temp8faced` | 这些组件走 Replica 白名单与标签。装甲形态另用 `net_bool` 同步三件本地火焰的朝向，非主模拟监听 dirty，非专服主模拟在切向时也直接更新。非专服用本地周期任务推送 `gestaltmutant` 音乐事件。 | [Replica 白名单及构造](../../../raw/current/scripts/entityreplica.lua#L5-L53) [客户端构造](../../../raw/current/scripts/entityreplica.lua#L71-L80) [转向同步](../../../raw/current/scripts/prefabs/bearger.lua#L626-L655) [音乐](../../../raw/current/scripts/prefabs/bearger.lua#L730-L740) [现场接线](../../../raw/current/scripts/prefabs/bearger.lua#L759-L802) |
| `SGbearger`、`beargerbrain` | 活体两形态在主模拟安装同一状态图与 Brain。变异回调预先设置 `lunar_aligned`，Brain 构树时读取。独立尸体工厂设 `SGbearger`，走尸体状态。 | [[reference/stategraphs/SGbearger]] · [[reference/mechanisms/ai/beargerbrain]] · [活体安装](../../../raw/current/scripts/prefabs/bearger.lua#L544-L550) [Brain 分流](../../../raw/current/scripts/brains/beargerbrain.lua#L251-L277) [尸体安装](../../../raw/current/scripts/prefabs/corpses.lua#L768-L777) |

### 关联实体与资源

| 对象 | 实际关系及入口 |
|---|---|
| `beargercorpse`、`corpse_gestalt` | 尸体由 `MakeCreatureCorpse` 根据 `creature .. "corpse"` 独立注册，附身者也是独立实体，详见上文复苏流程。[动态名](../../../raw/current/scripts/prefabs/corpses.lua#L589-L593) [注册](../../../raw/current/scripts/prefabs/corpses.lua#L808-L814) [生成循环](../../../raw/current/scripts/prefabs/corpses.lua#L897-L901) [gestalt 工厂](../../../raw/current/scripts/prefabs/corpse_gestalt.lua#L128-L133) |
| `bearger_sinkhole` | 装甲熊獾后跳砸地第 8 帧新建目标表，交给 `groundpounder` 排程三轮震地。每轮实际执行且通过判定时才写表。第 9 帧的范围攻击读取当时的表，在范围内对已记录目标补击退，对尚未记录的合格目标尝试判伤；同帧在宿主当前位置向后偏 1 个单位的点生成地陷并推送 `docollapse`。后续震地环与 `butt_pst` 继续共用这张表。简中 `.po` 的精确 `STRINGS.NAMES.BEARGER_SINKHOLE` 无条目。塌陷与存读见 [[reference/prefabs/eyeofterror#地陷与修复|三种地陷的共用机制]]。[第 8、9 帧](../../../raw/current/scripts/stategraphs/SGbearger.lua#L1381-L1420) · [三轮设置](../../../raw/current/scripts/prefabs/bearger.lua#L504-L513) · [排程](../../../raw/current/scripts/components/groundpounder.lua#L324-L357) · [震地写表](../../../raw/current/scripts/components/groundpounder.lua#L221-L234) · [范围攻击判定](../../../raw/current/scripts/stategraphs/SGbearger.lua#L206-L241) · [后续状态](../../../raw/current/scripts/stategraphs/SGbearger.lua#L1438-L1447) · [注册](../../../raw/current/scripts/prefabs/eyeofterror_sinkhole.lua#L227) |
| 两种挥击 FX、震地 FX | `bearger_swipe_fx`／`mutatedbearger_swipe_fx` 由挥击状态调用并在退出时清理。震地中心环和环点尘土由 `groundpounder` 生成，环点会检查陆地、排除码头。见 [[reference/prefabs/bearger_swipe_fx]]、[[reference/prefabs/groundpoundring_fx]]、[[reference/prefabs/groundpound_fx]]。[挥击与移除](../../../raw/current/scripts/stategraphs/SGbearger.lua#L350-L369) [环点](../../../raw/current/scripts/components/groundpounder.lua#L284-L289) [中心环](../../../raw/current/scripts/components/groundpounder.lua#L307-L321) |
| 熊皮、掉毛及击杀产物 | [[reference/prefabs/boss-materials|熊皮]] `bearger_fur` 是独立物品，与掉出的 [[reference/prefabs/furtuft|毛丛]]用途有别。熊皮是 [[reference/prefabs/beargerfur-sack|极地熊獾桶]]原料。装甲清单见 [[reference/prefabs/purebrilliance|纯粹辉煌]]、[[reference/prefabs/coolant|核化液]]，两种草图的用途见 [[reference/prefabs/chesspiece-boss-sculptures#草图获取与配方解锁|巨兽雕塑配方]]，通用机制见 [[reference/prefabs/sketches|草图]]。[熊皮注册](../../../raw/current/scripts/prefabs/bearger_fur.lua#L39) [桶配方](../../../raw/current/scripts/recipes.lua#L857) [掉落表](../../../raw/current/scripts/prefabs/bearger.lua#L76-L99) |
| `bearger` bank 与 `lunar_flame` | 普通和装甲资源清单独立，装甲多一套变异外观与动作。装甲的 gestalt 火焰和双眼火焰由非专服直接 `CreateEntity` 并按符号跟随，构造不加网络、标记不持久化。[资源](../../../raw/current/scripts/prefabs/bearger.lua#L1-L18) [本地火焰构造](../../../raw/current/scripts/prefabs/bearger.lua#L658-L705) [跟随点](../../../raw/current/scripts/prefabs/bearger.lua#L768-L792) |

## 常见陷阱与限制

- 追查装甲熊獾的刷新应从普通熊獾的留尸、变异门禁及 gestalt 附身入手。秋季倒计时实际创建 `bearger`，装甲或普通尸体在场会拦下该次创建。[秋季创建](../../../raw/current/scripts/components/beargerspawner.lua#L121-L149) [尸体变异目标](../../../raw/current/scripts/prefabs/corpses_defs.lua#L216-L232)
- 两形态都安装物理碰撞回调。速度的平方达到 1 且碰到可工作的非捕虫物件时，回调延迟 2 帧后复查并尝试摧毁。若有掉落器且目标是树或巨石，会先清空其固定清单。挥击与震地各走自身的工作物判定。 [共同安装](../../../raw/current/scripts/prefabs/bearger.lua#L462-L463) [碰撞与复查](../../../raw/current/scripts/prefabs/bearger.lua#L201-L229)
- `bearger_fur` 在普通击杀清单，活体震地掉的是毛丛。做掉落兼容时同时核对死亡帧、休眠、尸体清单和实际 `DropLoot` 的执行者。[普通清单](../../../raw/current/scripts/prefabs/bearger.lua#L76-L88) [活体回调](../../../raw/current/scripts/prefabs/bearger.lua#L261-L265) [休眠直切](../../../raw/current/scripts/components/health.lua#L556-L563) [尸体结算](../../../raw/current/scripts/prefabs/corpses.lua#L489-L495)

## 验证记录

- 整页基线为 Steam build `26474873`。在 `27075228` 定向核对两形态与地陷名称键、击杀登记及出场回调。移位后的引用检查沿用 `26797476`。
- 源码审阅于 2026-11-22，Steam buildid 26474873。核对两个主注册、工厂分支、世界生成与尸体接力、战利品结算、相关组件和表现入口。
- Steam build 26797476 局部核对装甲熊獾地陷。首杀登记分支与旧版相同，新版生成 `wagstaff_npc_mutations` 并移位后会再次检查管理器仍持有该引用，下游对话与清理留待复核。[旧版登记](../../../raw/archive/build-26474873/scripts/components/lunarriftmutationsmanager.lua#L75-L92) · [新版出场](../../../raw/current/scripts/components/lunarriftmutationsmanager.lua#L94-L113)
- 未覆盖所有世界设置组合、尸体保存来源的完整生命周期、动画资源的实装与本地火焰的引擎回收。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/giants-and-bosses-index|巨兽与 Boss]]。
