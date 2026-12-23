---
title: "暗影憎恶状态图（SGshrouden）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查暗影憎恶的攻击选择、门户随从和光束时序，以及两批掉落、踩踏水洼与试炼胜利事件。"
aliases: ["SGshrouden", "暗影憎恶状态图", "暗影憎恶出招优先级", "暗影憎恶召唤随从", "暗影憎恶光束变宽", "暗影憎恶踩踏次数", "暗影憎恶掉落帧"]
tags: [state-machine, creature, event, loot]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGshrouden.lua", "stategraphs/commonstates.lua", "stategraph.lua", "entityscript.lua", "components/health.lua", "simutil.lua", "prefabs/shrouden.lua", "stategraphs/SGcharlie_boss.lua", "prefabs/charlie_boss_trial.lua", "prefabs/shrouden_optic_blast.lua", "stategraphs/SGshadowthrall_mouth.lua", "tuning.lua", "components/lootdropper.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 暗影憎恶状态图（SGshrouden）

## 快速判断

- [[reference/prefabs/shrouden|暗影憎恶]] 的主模拟工厂安装 `SGshrouden`，图名为 `shrouden`，默认状态 `init` 立即转 `idle`，并使用公共行走状态。原版竞技场交接由藏影女王创建本体后显式进入 `spawn`。[端与安装](../../../raw/current/scripts/prefabs/shrouden.lua#L1369-L1380)、[设置图](../../../raw/current/scripts/prefabs/shrouden.lua#L1442-L1446)、[默认态](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L395-L413)、[行走接入与返回](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L2410-L2412)、[公共状态](../../../raw/current/scripts/stategraphs/commonstates.lua#L678-L704)、[场景切入](../../../raw/current/scripts/stategraphs/SGcharlie_boss.lua#L1203-L1210)
- [[reference/mechanisms/ai/shroudenbrain|行为树]]提出普攻、远攻或吞入目标事件。状态图检查当前状态、阶段能力和各招冷却后执行。掉落和竞技场胜利分属死亡链不同节点，跨文件归属见 [[reference/prefabs/shrouden#掉落与试炼结算|掉落与试炼结算]]。[事件门禁](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L87-L120)、[出招选择](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L11-L85)、[最终结算事件](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1257-L1261)

## 关键流程

### 入场和攻击请求

1. `spawn` 以 `noattack`、`invisible`、`temp_invincible`、`nointerrupt` 等状态标记进入水洼；第 1 帧在场内请求扩场，第 30 帧启用凝胶。动画结束进入 `spawn_loop`。循环第 5 秒开放最近可见活玩家检查，距离严格小于 6 时设战斗目标、延迟 1～不足 1.25 秒再出地；第 20 秒亦可直接推进 `teleport_pst`。出场分支在 `teleport_pst` 暂时将普通与位面伤害设为 0，第 38 帧进 `taunt2`；退态恢复本体配置伤害。[出场帧](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L449-L489)、[循环门禁](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L520-L565)、[最近玩家调用](../../../raw/current/scripts/entityscript.lua#L1457-L1460)、[最近活玩家筛选](../../../raw/current/scripts/simutil.lua#L64-L85)、[出地伤害](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1860-L1884)、[挑衅与退态](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1978-L2010)
2. 全局 `doattack`／`dofarattack` 在存活且不忙碌时进入 `ChooseAttack`。首先要求有效目标。若已解锁传送、位于场内且正前 10 处不是有效瓦片，优先试可用光束，否则有不同位置的 `spawnpoint` 时走返场传送；这个返场入口未查 `teleportcd`。普通请求随后先查强制挑衅，再查加强召唤。已有 `exsummon_stocked` 且 `canexsummon` 时直接进 `attack`，早于普通门户的 `portalcd` 判定。未解锁时清掉库存标记。用于备货的随机挑衅还要 `canexsummon`、当前时间已过下次战吼时间、随机数严格小于 0.667。未进前三分支才依次试光束、非冷却传送、普通门户。普通门户要求无 `portalcd`，或调用时当前忙碌且无 `hit` 标签。远攻跳过近身挑衅和门户入口。[公共事件](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L101-L120)、[完整选招顺序](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L11-L85)
3. `attacked` 会记施害者与时间。存活且空闲或可打断、并过受击恢复门禁时进 `hit`。该状态第 8 帧若已死则进 `death`，否则可登记同侧、严格小于 `20 + 目标物理半径` 且最近 6 秒内打过本体的当前目标为反击对象。第 10 帧依次尝试强制挑衅、收到的攻击请求、反击以及当前目标回退。全局死亡事件避开 `nointerrupt`；通常先到 `hit`，`file_load` 路径直接进入 `death` 并跳过部分声音。[全局事件](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L8-L9)、[受击与死亡](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L87-L109)、[第 8／10 帧与状态事件](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L783-L868)、[反击距离](../../../raw/current/scripts/tuning.lua#L9753-L9762)、[死亡入态](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L880-L902)

### 门户和随从

- `attack` 第 4 帧停止追踪目标并开门户；随后 `attack_loop` 入态按威胁档重计 `portalcd`，并持续尝试范围伤害，同一目标以 0.35 秒间隔记录。常规名册从双翼、双手起步，按威胁档、玩家组大小及阶段可加入裂口。加强名册由非快速的 `taunt` 第 27 帧在允许加强召唤时备货，消费名册抽取犄角或裂口。[停止追踪](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1285-L1346)、[备货](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L619-L626)、[范围攻击](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1362-L1414)、[名册](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1418-L1490)
- 同一轮选定一个随从注册名。双翼安排在第 0、14 帧；犄角第 0、5、8 帧；双手与裂口再加第 19、22 帧。随从在门户方向距 Boss 5.7 生成，经 `OnShroudenSummon(inst, target)` 接入。活玩家循环每遇一名合格玩家便扫描同一近期非玩家施害者池。循环后仍无目标时再扫描一次该池。划入候选的施害者须未分配、场地同侧、距 Boss 严格小于 17.7，并且相对门户方向的角差严格小于初始门槛，裂口 120°，其余 45°。在合格者中保留角差最小者，等角保留先遇到的对象。空候选时照常生成。每次非双翼随从生成后都按当前威胁档重计 `portalcd`。[生成与实际候选](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L338-L390)、[近期施害者](../../../raw/current/scripts/prefabs/shrouden.lua#L475-L494)、[分批召唤帧](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1491-L1549)
- `targetdevoured` 和召唤裂口的 `shadowthrall_mouth_shroudenbite` 在门户循环可记 `taunt2`，比双翼的光束连段标记优先。`attack_pst` 第 5 帧仅在双翼连段标记、阶段允许、光束冷却剩余严格小于完整冷却的三分之一且已有目标时转光束。第 10 帧采用已记录的 `taunt2`，可打断时收到吞入或命中事件也可立即转入。[连段状态交接](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1551-L1567)、[门槛与事件](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1596-L1640)、[裂口发事件的命中分支](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L845-L850)

### 潜行出地和光束

| 攻击 | 阶段与动作边界 |
|---|---|
| `teleport_pre` → `teleport_loop` → `teleport_pst` | 前摇第 4 帧进入 `nointerrupt`、第 13 帧切到地下配置、第 16 帧进入潜行，循环入态才启动 19 秒 `teleportcd`。移动可追有效实体，也可驶向固定点。出地第 6 帧打开点击并清附近地刺、开始范围判定；第 28 帧关范围与凝胶，阶段允许且目标表为空时记录续招，第 33 帧先处理死亡，再尝试续招。初次出场分支暂时清零普通与位面伤害，范围更新期间发现已死也会清零，退态恢复。[前摇](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1650-L1706)、[潜行目标和计时](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1710-L1759)、[出地判定](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1860-L1970)、[退态](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L2007-L2031)、[冷却调值](../../../raw/current/scripts/tuning.lua#L9769-L9772) |
| `optic_blast_pre` → `optic_blast_appear` → `optic_blast_loop` → `optic_blast_pst` | 现身时只在有效目标仍在时传至其位置并复制朝向，然后生成光束；现身结束时已死则移除光束并转收尾，否则带目标与光束进循环。循环会复用有效光束、兜底重建，并启动 29 秒 `opticblastcd`。第 75 帧读 `canwideblast`。能力关闭时立即 `KillFx` 收尾。开启时调用 `MakeWide`，SG 同时记自己的 `wide` 并继续到第 120 帧 `KillFx`。光束当下处于 `beam_basic_loop` 才接受请求，播宽化前摇并暂停 AOE。`StartWideBeam` 收到 `animover` 且当前为 `beam_wide_loop` 时才设网络 `wide`、恢复 AOE。提前离开现身或循环会走 `onexit` 移除。收尾第 17／18 帧扫地，死亡路径临时清零两种伤害并在第 20 帧进 `death`。[现身与交接](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L2098-L2167)、[循环启动](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L2170-L2199)、[宽化请求与退场](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L2259-L2306)、[光束宽化门禁](../../../raw/current/scripts/prefabs/shrouden_optic_blast.lua#L373-L407)、[落地、死亡与恢复](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L2332-L2405)、[冷却调值](../../../raw/current/scripts/tuning.lua#L9769-L9772) |

光束自身挂接、伤害和表现见 [[reference/prefabs/shadow_despawn#挂接伤害归属与清理|光束 Prefab]]。活跃的光束看到施法者失效或已死时撤下 AOE 更新，`KillFx` 对休眠光束直接移除，对清醒光束撤下 AOE 并播收尾，动画完成或转入休眠时移除。[光束停止伤害](../../../raw/current/scripts/prefabs/shrouden_optic_blast.lua#L200-L213)、[光束自身收尾](../../../raw/current/scripts/prefabs/shrouden_optic_blast.lua#L303-L322)

### 死亡踩踏与结算

读档先加载组件再进 Prefab 的 `OnLoad`，`health` 走来源为 `file_load` 的死亡事件。普通 `PushEvent` 将状态图消费排入队列，故这条恢复路径中，图进入死亡态时可读取本体 `OnLoad` 恢复的 `looted`。水洼踩踏次数只在状态图记忆里累计。[组件与本体读档顺序](../../../raw/current/scripts/entityscript.lua#L1987-L2022)、[生命读档](../../../raw/current/scripts/components/health.lua#L164-L187)、[生命死亡事件](../../../raw/current/scripts/components/health.lua#L584-L592)、[实体转交状态图](../../../raw/current/scripts/entityscript.lua#L1330-L1345)、[状态图排队](../../../raw/current/scripts/stategraph.lua#L392-L399)、[本体恢复标记](../../../raw/current/scripts/prefabs/shrouden.lua#L739-L761)、[踩踏计数](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1135-L1145)

1. `death` 第 71 帧掉燃料并记 `looted=1`，第 94 帧转 `death_fr94`，入态掉材料与草图，记 `looted=true`。冬季盛宴期间，原版第 71 帧的 `DropDeathLoot` 按 `SHROUDEN` 表项另出 2 件随机基础挂饰与 1 件 `winter_ornament_boss_shrouden`。第二批 `DropLoot` 前设 `overridewinterlootprefabname = ""`，空字符串在 Lua 为真，不再查本体键；空键未被排除，`monster` 仍可能触发通用随机挂饰或食物。自定义 `GetWintersFeastOrnaments` 返回有效配置时优先。连续演出复用已有眼睛。读档恢复 `looted=1` 时，`death` 跳 `death_fr94`，这里从空槽新建眼睛。`looted=true` 时再跳 `death_loop`，到循环进态才从空槽新建。投落布置和物品份数见 [[reference/prefabs/shrouden#掉落与试炼结算|两批掉落]]。[死亡掉落](../../../raw/current/scripts/entityscript.lua#L2189-L2200)、[冬宴分流](../../../raw/current/scripts/components/lootdropper.lua#L447-L465)、[挂饰与排除表](../../../raw/current/scripts/tuning.lua#L3642-L3654)、[怪物标签](../../../raw/current/scripts/prefabs/shrouden.lua#L1324)、[已掉落入口](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L880-L889)、[第一批与切态](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L918-L934)、[第二批与跳过](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L952-L999)、[水洼循环建眼](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1023-L1028)
2. 水洼更新要求 `dt > 0` 且当前状态未置 `nostomp`。从 `AllPlayers` 依序选首个活着、状态带 `moving` 的合格踩踏玩家。水平距离严格小于 0.75 即命中，否则需严格小于 1.3 且朝向水洼的偏差严格小于 45°。踩踏无需场地同侧。眼睛选最近的同侧活 `moving` 玩家，场外还要求距离严格小于 12。眼睛存在且距上次转向严格超过 0.2 秒才转向。命中切 `death_hit`、累加 `numstomps` 并向踩踏玩家推 `ms_stompshrouden`；第 7 帧检查达到 12 次进入最终演出，未到门槛则第 12 帧重新允许踩踏。[踩踏与眼睛朝向](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L259-L303)、[踩踏计数和解锁帧](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1132-L1170)
3. `death_loop` 与 `death_blink` 各以当前动画时长的 1 或 2 倍设超时，超时在两态之间切换。`death_blink` 播放 `death_puddle_loop2`，并同步给槽中的眼睛。两态都继续更新踩踏，超时切换前置 `statemem.death=true`，保留眼睛和 `sg.mem.numstomps`。[普通循环](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1044-L1066)、[眨眼循环](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1083-L1117)、[清理计数的入口](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L250-L256)
4. `death_final` 抛小黏块，第 7 帧关闭凝胶。该态以动画长度再加 1 秒为超时；超时若在场内发 `ms_charlie_boss_defeated`，然后移除。试炼只监听在册首领发出的事件，在回调内结算。水洼眼睛由单槽缓存。Boss `onremove` 触发眼实体清理。`HidePuddleEye` 移除眼睛、置空单槽，并清踩踏计数和转向节流。[眼睛生成与清理](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L237-L257)、[最终演出与清凝胶](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1205-L1254)、[最终事件](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L1257-L1261)、[试炼监听](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L76-L87)、[试炼结算](../../../raw/current/scripts/prefabs/charlie_boss_trial.lua#L1076-L1085)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。冬宴第一批按 SHROUDEN 表出两件基础挂饰和一件专属挂饰，第二批查空键，仍可能走通用随机分支。仅静态核对，未实机测试。
- 源码审阅于 2026-11-22 至 23 日使用 Steam buildid 26474873，核验主模拟装配、入场与门禁、攻击分支和退出、召唤目标、掉落、水洼循环和踩踏结算。
- 未覆盖：非原版强制换态、动画资产的实际帧长、联机碰撞和视觉表现。
- 游戏运行：未运行。本文为原版流程说明，未提供接入示例。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
