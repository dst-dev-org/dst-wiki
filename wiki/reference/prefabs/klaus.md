---
title: "克劳斯（klaus）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查鹿角召出克劳斯与宝石鹿、带链半血求援、尚未狂暴且在册随从少于两只时请求狂暴，以及带链复活、死亡第 27 帧掉钥（须脱链且仍可存档）与休眠留尸。"
aliases: [klaus, klauscorpse, 克劳斯, 克劳斯尸体, 鹿角召唤克劳斯, 克劳斯半血求援, 克劳斯失鹿狂暴, 克劳斯脱链复活, 克劳斯掉麋鹿茸]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/klaus.lua, prefabs/klaus_sack.lua, prefabs/corpses.lua, prefabs/corpses_defs.lua, stategraphs/SGklaus.lua, stategraphs/commonstates.lua, brains/klausbrain.lua, components/commander.lua, components/knownlocations.lua, components/healthtrigger.lua, components/health.lua, components/combat.lua, components/kramped.lua, components/entitytracker.lua, components/corpsepersistmanager.lua, prefabs/forest.lua, componentutil.lua, entityscript.lua, entityreplica.lua, standardcomponents.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 克劳斯（klaus）

## 快速判断

- [[reference/prefabs/klaus_sack#用鹿角与真钥匙|赃物袋]]接受普通鹿角时，袋内既无克劳斯登记也无真钥匙登记才召出克劳斯。袋随后让克劳斯生成一红一蓝两只宝石鹿，并将袋的位置设为回归点。 [召唤门禁与接线](../../../raw/current/scripts/prefabs/klaus_sack.lua#L78-L125) · [造鹿](../../../raw/current/scripts/prefabs/klaus.lua#L293-L319)
- 带链、未狂暴且活着时，跨过半血阈值会请求求援。尚未狂暴且在册随从少于两只时，Brain 请求狂暴。带链死亡到第 3 秒可转复活。已脱链且 `persists` 仍为真时，死亡态第 27 帧才执行掉钥和普通战利品结算。留尸休眠直切可跳过各自的执行点。 [阈值门禁](../../../raw/current/scripts/prefabs/klaus.lua#L237-L241) · [随从数量门禁](../../../raw/current/scripts/brains/klausbrain.lua#L14-L17) · [死亡时间轴](../../../raw/current/scripts/stategraphs/SGklaus.lua#L308-L328) · [休眠直切](../../../raw/current/scripts/components/health.lua#L561-L564)
- 需要调整命中、号令或结算帧，查[[reference/stategraphs/SGklaus|克劳斯状态图]]。需要调整求援之外的行动优先级、追击或恢复时机，查[[reference/mechanisms/ai/klausbrain|克劳斯行为树]]。两者挂在活体主模拟，尸体工厂复用状态图。 [活体挂载](../../../raw/current/scripts/prefabs/klaus.lua#L608-L629) · [尸体装图](../../../raw/current/scripts/prefabs/corpses.lua#L768-L770)

## 注册与构造

| 注册名／对象 | 工厂与端分界 | 工厂差异 |
|---|---|---|
| `klaus`／克劳斯 | `prefabs/klaus.lua` 的 `fn` 建立网络实体、六向巨兽物理、`klaus` 动画 bank 和 `klaus_build`。冬季盛宴覆盖链条和角的符号。客户端在设置音乐监听后返回。 | 主模拟装配战斗、血量阈值、随从和离场回调，挂 `SGklaus` 与 `brains/klausbrain`。实显由 `KLAUS` 名称键取「克劳斯」。 [公共构造](../../../raw/current/scripts/prefabs/klaus.lua#L487-L533) · [主模拟挂载](../../../raw/current/scripts/prefabs/klaus.lua#L547-L629) · [注册](../../../raw/current/scripts/prefabs/klaus.lua#L634) · [实体默认名称](../../../raw/current/scripts/entityscript.lua#L840-L844) · [简中名称](../../../raw/current/scripts/languages/chinese_s.po#L347065-L347067) |
| `klauscorpse`／克劳斯留下的尸体 | `corpses_defs.lua` 的 `creature = "klaus"` 传给 `corpses.lua` 的 `MakeCreatureCorpse`，按 `creature.."corpse"` 注册。各端隐藏锁链与锁，保留原对象作为显示名来源。 | 主模拟标记 `is_corpse`，装 `SGklaus` 并经公共 `init` 走 `corpse_idle`。 [尸体数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1121-L1136) · [命名](../../../raw/current/scripts/prefabs/corpses.lua#L589) · [显示名](../../../raw/current/scripts/prefabs/corpses.lua#L60-L62) · [端分界](../../../raw/current/scripts/prefabs/corpses.lua#L668-L685) · [注册](../../../raw/current/scripts/prefabs/corpses.lua#L814) · [数据循环](../../../raw/current/scripts/prefabs/corpses.lua#L895-L901) · [初始状态](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2920) |

## 关联机制导航

| 对象 | 本 Prefab 的接法 | 入口与证据 |
|---|---|---|
| `health`、`healthtrigger`、`combat`、`explosiveresist` | 主模拟装生命与半血触发，战斗设置基础伤害、双距离、重选与留敌。 | [[reference/components/healthtrigger|血量触发]] · [[reference/components/combat|战斗]] · [[reference/components/explosiveresist|爆炸抗性]] · [初始化](../../../raw/current/scripts/prefabs/klaus.lua#L567-L583) · [数值应用](../../../raw/current/scripts/prefabs/klaus.lua#L46-L65) |
| `commander`、`grouptargeter`、`knownlocations`、`timer`、`locomotor` | 在册鹿接收战斗目标和施法号令。克劳斯以 `spawnpoint` 为战斗与游荡参考点，两种技能各有计时。步行寻路的 `pathcaps` 配置为忽略墙。 | [[reference/components/commander#登记事件与距离脱队|随从登记与脱队]] · [[reference/components/grouptargeter|多人目标]] · [[reference/components/knownlocations|地点]] · [[reference/components/timer|计时器]] · [[reference/components/locomotor|移动]] · [挂载](../../../raw/current/scripts/prefabs/klaus.lua#L563-L596) |
| `sleeper`、`burnable`、`propagator`、`freezable`、`drownable` | 睡眠与冻结抗性均设为 4 并启用递减效果设置。燃烧辅助函数还装 `propagator`，带链时设置 `nocharring`，脱链清掉。 | [[reference/components/sleeper|睡眠]] · [[reference/components/burnable|燃烧]] · [[reference/components/propagator|火势传播]] · [[reference/components/freezable|冻结]] · [[reference/components/drownable|落水]] · [睡眠设置](../../../raw/current/scripts/prefabs/klaus.lua#L557-L561) · [冰火装配](../../../raw/current/scripts/prefabs/klaus.lua#L598-L604) · [燃烧辅助函数](../../../raw/current/scripts/standardcomponents.lua#L277-L288) · [脱链](../../../raw/current/scripts/prefabs/klaus.lua#L364-L375) |
| `inspectable`、`lootdropper`、`sanityaura`、`epicscare`、`spawnfader` | 主模拟设置检视、死亡清单、理智光环和吼叫惊吓范围。`spawnfader` 在端分界前装，袋端召出后调用 `FadeIn`。 | [[reference/components/lootdropper|掉落]] · [[reference/components/sanityaura|理智光环]] · [[reference/components/epicscare|惊吓]] · [[reference/components/spawnfader|淡入]] · [构造](../../../raw/current/scripts/prefabs/klaus.lua#L525-L527) · [检视和清单](../../../raw/current/scripts/prefabs/klaus.lua#L547-L554) · [光环与惊吓](../../../raw/current/scripts/prefabs/klaus.lua#L589-L596) · [淡入调用](../../../raw/current/scripts/prefabs/klaus_sack.lua#L115-L123) |
| 同步与资源 | `health`、`combat` 走通用 Replica。另有 `_unchained`、`_pausemusic` 两个网络布尔量发 `musicdirty`，非专用服务器端据此更新附近本地玩家的音乐层级。 | [通用 Replica](../../../raw/current/scripts/entityreplica.lua#L5-L26) · [网络字段](../../../raw/current/scripts/prefabs/klaus.lua#L519-L530) · [音乐更新](../../../raw/current/scripts/prefabs/klaus.lua#L330-L358) · [动画资源声明](../../../raw/current/scripts/prefabs/klaus.lua#L1-L6) |
| 关联 Prefab | 袋端召出主体，主体再登记[[reference/prefabs/deer#宝石鹿的主人和法阵|宝石鹿]]。半血求援由世界组件尝试生成[[reference/prefabs/krampus|坎普斯]]。复活动画生成[[reference/prefabs/staff_castinglight|施法光效]]。 | [袋端接线](../../../raw/current/scripts/prefabs/klaus_sack.lua#L115-L123) · [造鹿](../../../raw/current/scripts/prefabs/klaus.lua#L293-L319) · [世界求援消费](../../../raw/current/scripts/components/kramped.lua#L139-L155) · [复活光效](../../../raw/current/scripts/stategraphs/SGklaus.lua#L367-L374) |

## 召出、失鹿与脱战

1. 袋端先在距袋 33 的可行走候选里找附近玩家更少的位置，失败再试距袋 3，最后以袋位置兜底。`klaus:SpawnDeer()` 在两侧按完整站距、半站距、自身位置的顺序为一红一蓝两只鹿找落点，将它们登记进 `commander`。袋覆盖 `spawnpoint` 并开始跟踪主体。 [落点、覆盖与登记](../../../raw/current/scripts/prefabs/klaus_sack.lua#L84-L123) · [生成与入册](../../../raw/current/scripts/prefabs/klaus.lua#L293-L319)
2. 受击时记录玩家攻击者 30 秒并把攻击者建议给随从。常规重选每 3 秒，候选玩家先按距 `spawnpoint` 的 30 范围收集，再按距克劳斯的近战条件或默认 15 范围筛选。留敌还要求 `combat:CanTarget` 且目标到 `spawnpoint` 严格小于 30。 [受击与留敌](../../../raw/current/scripts/prefabs/klaus.lua#L70-L142) · [接线](../../../raw/current/scripts/prefabs/klaus.lua#L574-L587) · [距离](../../../raw/current/scripts/tuning.lua#L732-L734)
3. `commander` 在随从死亡或移除时让其退册。克劳斯醒着时周期复查在册随从，水平距离达到 30 或随从实体休眠也会退册，克劳斯实体休眠会停掉复查。Brain 按在册总数判断，尚未狂暴且在册随从少于两只才请求狂暴。克劳斯自己的休眠退场另排 10 秒，已脱链且死亡时跳过。任务到点会删除届时仍在册且休眠的随从，再删除主体。唤醒会取消退场。 [死亡与移除回调](../../../raw/current/scripts/components/commander.lua#L101-L125) · [周期复查与休眠](../../../raw/current/scripts/components/commander.lua#L138-L164) · [水平距离严格小于](../../../raw/current/scripts/entityscript.lua#L1433-L1441) · [跟踪距离](../../../raw/current/scripts/prefabs/klaus.lua#L585-L587) · [读取在册总数](../../../raw/current/scripts/components/commander.lua#L22-L33) · [狂暴请求](../../../raw/current/scripts/brains/klausbrain.lua#L14-L17) · [主体休眠回调](../../../raw/current/scripts/prefabs/klaus.lua#L428-L449)

## 半血求援、狂暴与复活

- `healthtrigger` 在旧血量比例严格位于阈值一侧且新比例到达或越过 50% 时调用回调，升降都可触发。克劳斯回调要求仍带链、活着且未狂暴。状态图进入求援过渡后才调用 `SummonHelpers`。首次尝试在筛人前设置 `nohelpers`，没有合格玩家也会用掉这次机会。近期攻击过克劳斯的玩家及当前玩家目标须有效、存活、非鬼魂且距克劳斯严格小于 30。满血重进战斗或进入狂暴会清 `nohelpers`，但狂暴标志本身会挡住半血请求。 [阈值判定](../../../raw/current/scripts/components/healthtrigger.lua#L25-L37) · [阈值与调用](../../../raw/current/scripts/prefabs/klaus.lua#L186-L264) · [状态图调用](../../../raw/current/scripts/stategraphs/SGklaus.lua#L887-L901) · [狂暴清标志](../../../raw/current/scripts/prefabs/klaus.lua#L379-L394)
- 求援按玩家由近到远派 `ms_forcenaughtiness`。初始预算 6，每人得到 `min(2, ceil(剩余预算 / 入选总人数))`，分母在本次求援中固定。三名玩家依次收到的请求数为 2、2、1。预算为 0 时也会给剩余玩家派事件。`SummonHelpers` 返回真表示已派事件。地表的 `kramped` 先重置已登记玩家的淘气值，再逐只尝试选点和生成坎普斯。所有选点都可能失败，成功生成的才会尝试锁定对应玩家。 [预算与派发](../../../raw/current/scripts/prefabs/klaus.lua#L198-L234) · [默认预算](../../../raw/current/scripts/tuning.lua#L721-L722) · [地表挂载](../../../raw/current/scripts/prefabs/forest.lua#L652) · [事件处理](../../../raw/current/scripts/components/kramped.lua#L139-L155) · [选点到生成](../../../raw/current/scripts/components/kramped.lua#L29-L55)
- 狂暴时，物理与攻击距离按 1.4 缩放，攻速间隔与扑咬冷却按 1.4 除，扑咬选敌半径仍受 9 的上限。最大生命和基础伤害按 `1.4³` 缩放，保留原生命比例，额外设置 `1 − 1/1.4³` 的吸收率。基准为 10000 生命、75 基础伤害，空手攻击玩家使用 0.5 的伤害倍率。 [缩放](../../../raw/current/scripts/prefabs/klaus.lua#L36-L65) · [狂暴入口](../../../raw/current/scripts/prefabs/klaus.lua#L379-L394) · [玩家倍率](../../../raw/current/scripts/prefabs/klaus.lua#L574-L581) · [伤害消费](../../../raw/current/scripts/components/combat.lua#L886-L902) · [吸收消费](../../../raw/current/scripts/components/health.lua#L624-L631) · [常量](../../../raw/current/scripts/tuning.lua#L709-L730)
- 常规死亡状态中，带链到第 3 秒进入复活演出，在尾段恢复为最大生命的 50% 并脱链。狂暴与脱链各有独立标志。存档写入 `nohelpers`、`unchained`、`enraged`，`OnPreLoad` 先恢复前者，再按各标志调用脱链或狂暴，以便先应用形态再加载组件保存值。 [复活起点](../../../raw/current/scripts/stategraphs/SGklaus.lua#L323-L328) · [恢复与脱链](../../../raw/current/scripts/stategraphs/SGklaus.lua#L383-L442) · [数值](../../../raw/current/scripts/tuning.lua#L711) · [存档](../../../raw/current/scripts/prefabs/klaus.lua#L396-L414) · [加载顺序](../../../raw/current/scripts/entityscript.lua#L1996-L2015)

## 死亡与结算

- **真钥匙**。脱链、死亡态执行第 27 帧且 `persists` 仍为真时，先置 `persists = false`，清在册鹿的战斗目标，再生成[[reference/prefabs/deer-antler#赃物袋交互|麋鹿茸]] `klaussackkey`、发 `dropkey` 让袋子登记并抛出。袋在原克劳斯实体移除时清其登记，随后使用真钥匙才可[[reference/prefabs/klaus_sack#开袋战利品|领取袋内包裹]]。 [第 27 帧](../../../raw/current/scripts/stategraphs/SGklaus.lua#L308-L321) · [袋监听及登记](../../../raw/current/scripts/prefabs/klaus_sack.lua#L115-L123) · [袋处理钥匙](../../../raw/current/scripts/prefabs/klaus_sack.lua#L139-L155) · [跟踪清除](../../../raw/current/scripts/components/entitytracker.lua#L20-L37) · [开袋门禁](../../../raw/current/scripts/prefabs/klaus_sack.lua#L52-L76)
- **本体战利品**。同一帧调 `DropDeathLoot`，本体清单为怪物肉、木炭与[[reference/prefabs/sketches|克劳斯雕塑草图]]，冬季盛宴另加两条概率为 1 的 `winter_food3`。`health.is_corpsing` 为真时暂存清单，否则就地走 `lootdropper`。终死动画结束切 `corpse`，公共状态重新判断留尸条件，替换成功生成 `klauscorpse`、接过已存清单并移除原实体。替换失败由原实体退场。普通留尸条件包括世界保留器接受，燃烧会拦普通留尸。 [默认清单](../../../raw/current/scripts/prefabs/klaus.lua#L23-L28) · [活动加成](../../../raw/current/scripts/prefabs/klaus.lua#L550-L555) · [暂存与直掉](../../../raw/current/scripts/entityscript.lua#L2188-L2200) · [动画终点](../../../raw/current/scripts/stategraphs/SGklaus.lua#L329-L344) · [替换或退场](../../../raw/current/scripts/stategraphs/commonstates.lua#L2521-L2585) · [留尸与移交](../../../raw/current/scripts/componentutil.lua#L1546-L1603) · [世界保留门禁](../../../raw/current/scripts/components/corpsepersistmanager.lua#L80-L97)

## 常见陷阱与限制

- 原版袋召唤替换了 `spawnpoint`，且另调 `SpawnDeer()`、登记主体并监听掉钥。复用工厂时应把这些调用视作遇敌场景的独立接线。 [工厂安装方法](../../../raw/current/scripts/prefabs/klaus.lua#L613-L629) · [袋端接线](../../../raw/current/scripts/prefabs/klaus_sack.lua#L115-L123)
- `health` 在死亡时判定留尸后，实体已休眠或随后休眠会直进公共 `corpse` 并立即尝试替换。若在死亡态第 27 帧前直切，会跳过该帧的掉键和 `DropDeathLoot`。带链时若在第 3 秒前直切，也会跳过常规复活入口。第 27 帧本身仍要求已脱链且 `persists` 为真。 [留尸门禁](../../../raw/current/scripts/componentutil.lua#L1546-L1561) · [注册条件](../../../raw/current/scripts/components/health.lua#L584-L610) · [休眠直切](../../../raw/current/scripts/components/health.lua#L561-L564) · [强制替换](../../../raw/current/scripts/stategraphs/commonstates.lua#L2574-L2582) · [掉键和复活时点](../../../raw/current/scripts/stategraphs/SGklaus.lua#L308-L328)

## 验证记录

- 2026-11-22，Steam build `26474873`。审阅活体和尸体注册、袋召唤、鹿登记、目标、阶段门禁、死亡及留尸结算。
- 未覆盖全部生成点、海上路径、尸体长期腐化与各分支在引擎休眠中的实机时序。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/giants-and-bosses-index|巨兽与 Boss]]。
