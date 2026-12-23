---
title: "舞台之手、多刺舞台之手与恐怖猎手"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查舞台之手出没及茶几蓝图、多刺舞台之手护演与影手伤害，以及恐怖猎手的竞技场刷出、避光、扑击退场和掉落。"
aliases: ["stagehand", "stageusher", "charlie_boss_runner", "舞台之手", "多刺舞台之手", "恐怖猎手", "舞台之手蓝图", "舞台护演", "恐怖猎手怎么刷", "stagehand_advent", "节日潘趣舞台之手", "stagehand_carpet", "stagehand_cawnival", "stagehand_cawnival_alt", "stagehand_chess", "stagehand_dragonfly", "stagehand_vintage", "朴实舞台", "鸦年华舞台", "骑士边桌", "龙蝇舞台", "古董舞台"]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/stagehand.lua", "prefabs/stageusher.lua", "prefabs/charlie_boss_runner.lua", "prefabs/charlie_stage.lua", "prefabs/charlie_boss.lua", "prefabs/charlie_boss_trial.lua", "prefabs/queen_torch.lua", "components/retrofitforestmap_anr.lua", "components/workable.lua", "components/health.lua", "components/combat.lua", "components/lootdropper.lua", "stategraphs/SGstagehand.lua", "stategraphs/SGstageusher.lua", "stategraphs/SGcharlie_boss_runner.lua", "map/maptags.lua", "map/layouts.lua", "map/static_layouts/stagehandgarden.lua", "mathutil.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "skins_defs_data.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 舞台之手、多刺舞台之手与恐怖猎手

## 快速判断

舞台之手藏作茶几，靠连续锤击取得蓝图。多刺舞台之手由[[reference/prefabs/charlie-stage-post|舞台]]布置，可受演出成员被攻击的事件调动。恐怖猎手由查理竞技场的试炼控制器投放。三个实体各有自己的[[reference/stategraphs/SGstage-performers|状态图]]和[[reference/mechanisms/ai/stage-performers-brains|行为树]]。可建造的[[reference/prefabs/endtable|茶几]]、影手载体与[[reference/prefabs/charlie_boss_aoe_flame_fx|首领火焰及弹体]]各有独立入口。

## 注册与构造

| 注册 | 简中名与工厂 | 主模拟要点 |
|---|---|---|
| `stagehand` | 舞台之手，直接返回。[译名](../../../raw/current/scripts/languages/chinese_s.po#L352780-L352782) [注册](../../../raw/current/scripts/prefabs/stagehand.lua#L133) | 网络实体先以静态障碍构造。主模拟接可燃、锤击、步行、掉落，并挂 `SGstagehand`、`stagehandbrain`；光照检查和姿态切换在本体。[物理与端](../../../raw/current/scripts/prefabs/stagehand.lua#L41-L92) [主模拟](../../../raw/current/scripts/prefabs/stagehand.lua#L94-L128) |
| `stageusher` | 多刺舞台之手，直接返回。[译名](../../../raw/current/scripts/languages/chinese_s.po#L352785-L352787) [注册](../../../raw/current/scripts/prefabs/stageusher.lua#L550-L552) | 初始坐着、带 `notarget`。主模拟接锤击、生命、战斗、位置与可燃，挂 `SGstageusher`、`stageusherbrain`。同厂影手和影臂的工厂归[[reference/prefabs/shadow_despawn|舞台影手与影臂]]。[标签与端](../../../raw/current/scripts/prefabs/stageusher.lua#L199-L211) [主模拟](../../../raw/current/scripts/prefabs/stageusher.lua#L220-L280) |
| `charlie_boss_runner` | 恐怖猎手，直接返回。[译名](../../../raw/current/scripts/languages/chinese_s.po#L343560-L343562) [注册](../../../raw/current/scripts/prefabs/charlie_boss_runner.lua#L170) | 网络实体带红光及 `SANITY`／世界碰撞组配合。主模拟接 1 点生命、50 基准伤害、理智光环与掉落，挂 `SGcharlie_boss_runner`、`charlie_boss_runnerbrain`，`persists=false`。[物理](../../../raw/current/scripts/prefabs/charlie_boss_runner.lua#L73-L105) [主模拟](../../../raw/current/scripts/prefabs/charlie_boss_runner.lua#L120-L165) [常量](../../../raw/current/scripts/tuning.lua#L9746-L9751) |

### 舞台之手的皮肤与茶几配对

| `stagehand` 皮肤注册 | 简中名 | 使用的 build |
|---|---|---|
| `stagehand_advent` | 节日潘趣舞台之手 | `endtable_advent` |
| `stagehand_carpet` | 朴实舞台 | `endtable_carpet` |
| `stagehand_cawnival` | 鸦年华舞台 | `endtable_cawnival` |
| `stagehand_cawnival_alt` | 鸦年华舞台 | `endtable_cawnival` |
| `stagehand_chess` | 骑士边桌 | `endtable_chess` |
| `stagehand_dragonfly` | 龙蝇舞台 | `endtable_dragonfly` |
| `stagehand_vintage` | 古董舞台 | `endtable_vintage` |

七项均为 `type = "item"`，宿主都是 `stagehand`。皮肤初始化用茶几的 build，同时从默认 `stagehand` 覆写手指 `stagehand_fingers`、`fx` 和 `dark_spew` 三个符号，清除皮肤时撤掉这些覆写。[舞台之手声明](../../../raw/current/scripts/prefabs/skinprefabs.lua#L12142-L12218) [宿主名单](../../../raw/current/scripts/prefabskins.lua#L1857-L1866) [精确简中键](../../../raw/current/scripts/languages/chinese_s.po#L410975-L411007) [换皮回调](../../../raw/current/scripts/prefabskin.lua#L1821-L1832)

[[reference/prefabs/endtable|茶几]]的七项 `endtable_*` 各在 `granted_items` 中列出同后缀的舞台之手皮肤。`AddSkinLinkInput` 以舞台之手皮肤为输入，关联回对应的茶几皮肤。这两处声明能确认皮肤配对，无法据此判定玩家已获得相应皮肤。舞台之手的两项鸦年华皮肤共用 `endtable_cawnival` build，各自关联同后缀的茶几皮肤键。[茶几皮肤声明](../../../raw/current/scripts/prefabs/skinprefabs.lua#L4737-L4816) [库存链接](../../../raw/current/scripts/skins_defs_data.lua#L5026-L5032)

## 舞台之手出没与蓝图

- 新世界有 `StagehandGarden` 地图标签，映射到静态花园摆放一个舞台之手；旧存档补建另有 `RetrofitNewContentPrefab` 调用。实体可在未受光时起身；就算受光，当夜晚、非满月且 30 内无符合可见检查的玩家时仍可起身。火源移动的夜晚门由行为树另查。[地图标签](../../../raw/current/scripts/map/maptags.lua#L90-L96) [布局映射](../../../raw/current/scripts/map/layouts.lua#L944) [花园实体](../../../raw/current/scripts/map/static_layouts/stagehandgarden.lua#L55-L65) [旧图补建](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L1307-L1311) [起身](../../../raw/current/scripts/prefabs/stagehand.lua#L29-L32)
- `workable` 按次发 `worked`，随后本体工作回调将组件工作量复位。状态图独立累计 86 次事件。首个事件或相邻间隔严格超过半时段（15 秒）时，先把计数重设为 86，再扣本次。让步按伪装与否在第 14 或 45 帧生成[[reference/prefabs/endtable|茶几蓝图]]，离开让步状态时无条件把计数恢复为 86 并重新允许锤击。图另有可由 `death` 事件进入的掉落并移除路径，工厂未装生命组件。锤击事件计数在图内存，由新图重新初始化。[组件时序](../../../raw/current/scripts/components/workable.lua#L130-L165) [计数复位](../../../raw/current/scripts/prefabs/stagehand.lua#L15-L23) [装配](../../../raw/current/scripts/prefabs/stagehand.lua#L101-L128) [图计数](../../../raw/current/scripts/stategraphs/SGstagehand.lua#L3-L24) [初态与死亡](../../../raw/current/scripts/stategraphs/SGstagehand.lua#L52-L76) [蓝图帧](../../../raw/current/scripts/stategraphs/SGstagehand.lua#L268-L317) [次数与时间](../../../raw/current/scripts/tuning.lua#L340) [时段](../../../raw/current/scripts/tuning.lua#L19-L20)

## 多刺舞台之手的护演与攻击

- 舞台零延时布置在未标记读档时造两只，先找可走偏移，再用原径向位置兜底。每次布置均收集半径 22 内符合标签的引座者并监听移除。开演后给在册演员挂 `attacked` 监听，向遇到的首个无目标引座者建议施害者后即停，是否成功设敌由战斗组件决定；演出结束解绑演员监听。[布置排程](../../../raw/current/scripts/prefabs/charlie_stage.lua#L631-L639) [放置](../../../raw/current/scripts/prefabs/charlie_stage.lua#L236-L245) [首次布置](../../../raw/current/scripts/prefabs/charlie_stage.lua#L272-L293) [名册](../../../raw/current/scripts/prefabs/charlie_stage.lua#L315-L326) [演出接线](../../../raw/current/scripts/prefabs/charlie_stage.lua#L198-L227) [建议目标](../../../raw/current/scripts/components/combat.lua#L232-L237)
- 被锤时建议锤击者，工作量耗尽回调另令其放弃。燃烧时的 `ShouldAggro` 拒绝设敌，常规留敌查可索敌且水平距严格小于 24。取得新目标发起身并重排 10 秒放弃任务，受击后生命仍高于下限也重排；失去目标清任务。坐回时重设工作量并补满生命，生命最低为 1。Prefab 自有存档字段只记站坐，读档的站姿直接恢复物理和出手开关，回位与坐下由行为树推进。[锤击与索敌](../../../raw/current/scripts/prefabs/stageusher.lua#L24-L43) [姿态和存档](../../../raw/current/scripts/prefabs/stageusher.lua#L95-L167) [最小生命与战斗配置](../../../raw/current/scripts/prefabs/stageusher.lua#L239-L272) [范围与计时](../../../raw/current/scripts/tuning.lua#L6899-L6907)
- 攻击第 15 帧在本体朝缓存目标的 0.5 偏移放影手。影手每 25 帧取目标实时位置改向，正常最多 6 段；按更新累积每 4 帧门槛查手边半径 2，只在原目标带玩家标签时允许波及玩家。同一对象须距离上次登记严格超过 25 帧才可再试，先登记，再有宿主引用时由宿主尝试 `DoAttack`，无宿主引用时才用影手直接结算基础 80。目标移除会立即撤伤害更新并等下一步收尾；宿主移除直接删影手，带走影臂。实体的 `handfinished` 来自影手实际移除。[出手帧](../../../raw/current/scripts/stategraphs/SGstageusher.lua#L147-L157) [生成和完成事件](../../../raw/current/scripts/prefabs/stageusher.lua#L72-L92) [步进和收尾](../../../raw/current/scripts/prefabs/stageusher.lua#L313-L384) [伤害检测与启动](../../../raw/current/scripts/prefabs/stageusher.lua#L393-L458) [移除钩子](../../../raw/current/scripts/prefabs/stageusher.lua#L492-L512) [影臂解绑](../../../raw/current/scripts/prefabs/stageusher.lua#L287-L307) [参数](../../../raw/current/scripts/tuning.lua#L6899-L6905)

## 恐怖猎手的投放、索敌与退场

- 首领按队伍目标数裁到 1–4，从血量 20%／25%／30%／35% 中取门槛。该阶段在竞技场内且有战斗目标时开投放，脱战或阶段门不再满足时可关，试炼监听首领开关及移除。首次 0.3 至不足 0.5 秒，之后每 4 秒一轮。场内可见且非死非鬼的玩家数为 `n`，一轮配额是 `2 + floor(n/2)`，每只生成前复查名册上限 12。四条方形场边随机选一条取点并朝内淡入，必要时补一个前进点；实际 `onremove` 才腾名额。[阶段门槛](../../../raw/current/scripts/prefabs/charlie_boss.lua#L602-L633) [场地与开关](../../../raw/current/scripts/prefabs/charlie_boss.lua#L427-L436) [接敌与脱战](../../../raw/current/scripts/prefabs/charlie_boss.lua#L477-L510) [试炼监听](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L76-L86) [取点及配额](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L386-L456) [定时](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L469-L482) [移除记账](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L1088-L1103) [向下取半](../../../raw/current/scripts/mathutil.lua#L29-L33) [上限](../../../raw/current/scripts/tuning.lua#L9743-L9751)
- 每 0.5 秒在半径 8 查具备战斗和生命标签且有理智或疯狂标签的候选，排除不可点、离场、玩家鬼魂及受[[reference/prefabs/queen-torch|女王火炬]]保护者。留敌也查目标处的火炬，通用战斗门继续适用；受击尝试直接设施害者，未在回调重复火炬筛选。猎手对已被固定的实际攻击对象发击退。[目标与命中回调](../../../raw/current/scripts/prefabs/charlie_boss_runner.lua#L17-L40) [筛选配置](../../../raw/current/scripts/prefabs/charlie_boss_runner.lua#L129-L160) [灯表](../../../raw/current/scripts/prefabs/queen_torch.lua#L17-L41) [通用换敌与保敌](../../../raw/current/scripts/components/combat.lua#L248-L271) [保敌外门](../../../raw/current/scripts/components/combat.lua#L309-L343)
- 普通击杀的死亡态入态结算基准 50% 的噩梦燃料，概率走通用施害者运气。正常扑击完成和越界淡出直接移除；首领 `resetboss` 也直接移除。试炼关闭投放或监听首领实际移除时，对仍在册的实例排不足 0.5 秒的任务，回调先清固定与概率掉落表，再尝试 `Kill`。只有本次调用使生命由正降至零，才由它触发死亡流程。已掉落的物品保留。[掉落表](../../../raw/current/scripts/prefabs/charlie_boss_runner.lua#L11-L15) [概率修正](../../../raw/current/scripts/components/lootdropper.lua#L163-L183) [掉落执行](../../../raw/current/scripts/components/lootdropper.lua#L213-L225) [淡出](../../../raw/current/scripts/stategraphs/SGcharlie_boss_runner.lua#L241-L267) [扑击完成](../../../raw/current/scripts/stategraphs/SGcharlie_boss_runner.lua#L366-L380) [死亡](../../../raw/current/scripts/stategraphs/SGcharlie_boss_runner.lua#L403-L428) [复位事件](../../../raw/current/scripts/prefabs/charlie_boss.lua#L470-L474) [试炼清退](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L441-L482) [移除监听与名册](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L1088-L1104) [Kill 条件](../../../raw/current/scripts/components/health.lua#L529-L536) [死亡事件](../../../raw/current/scripts/components/health.lua#L584-L591)

## 验证记录

- 整页基线 26474873。Steam build 27075228 定向核对七项舞台之手皮肤、译名、配对及符号覆写。
- 整页基线为 Steam build 26474873。Steam build 26797476 定向核对六项舞台之手皮肤、简中键、三处符号和茶几皮肤配对。

- 源码审阅：2026-11-22，Steam buildid 26474873。核三注册及实装驱动、生成消费者、伤害和持久化入口。
- 未覆盖：剧目全流程、首领全战、皮肤和动画资源实长。游戏未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/special-encounters-index|拟态与特殊遭遇]]。
