---
title: "被丢弃的垃圾（wagstaff_machinery）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "地表垃圾场事件投放的机械残骸，耗尽 3 点锤击工作量后掉废料。四种蓝图按附近玩家的配方认知筛选，命中运气修正后的机会才抽一张。"
aliases: ["wagstaff_machinery", "wagstaff_machinery_marker", "被丢弃的垃圾", "瓦格斯塔夫机械残骸", "废料机械", "瓦格斯塔夫垃圾场标记", "垃圾场机械刷新", "锤垃圾掉废料", "垃圾场四种蓝图", "弹性空间制造器蓝图来源"]
tags: [prefab, building, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wagstaff_machinery.lua", "components/wagpunk_manager.lua", "prefabs/forest.lua", "components/riftspawner.lua", "map/static_layouts/junk_yard1.lua", "map/layouts.lua", "map/maptags.lua", "components/retrofitforestmap_anr.lua", "prefabs/wagstaff_npc.lua", "brains/wagstaff_npcbrain.lua", "stategraphs/SGwagstaff_npc.lua", "prefabs/wagpunk_workstation.lua", "prefabs/hammer.lua", "prefabs/scrapbook_notes.lua", "prefabs/blueprint.lua", "entityscript.lua", "standardcomponents.lua", "components/lunarhailbuildup.lua", "components/workable.lua", "components/lootdropper.lua", "components/builder.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwilson.lua", "components/tool.lua", "simutil.lua", "vector3.lua", "constants.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 被丢弃的垃圾（wagstaff_machinery）

## 快速判断

- 职责与适用。地表垃圾场事件投放的机械残骸，是可检查、可锤拆的世界结构。地表 `wagpunk_manager` 管投放与引导，末次有效工作耗尽时由残骸本体结算废料、其他材料与蓝图。[地表装配](../../../raw/current/scripts/prefabs/forest.lua#L717-L719) · [投放](../../../raw/current/scripts/components/wagpunk_manager.lua#L493-L527) · [锤拆接线](../../../raw/current/scripts/prefabs/wagstaff_machinery.lua#L153-L168)
- 优先使用。查复刷用[投放与引导](#投放与引导)，查废料和蓝图用[锤拆与蓝图](#锤拆与蓝图)。旁边出现的变异笔记由管理器独立选点生成。[[reference/prefabs/wagpunk_workstation|概念制造器]]则由竞技场脚本生成，承担原型科技和配方许可。[笔记](../../../raw/current/scripts/components/wagpunk_manager.lua#L464-L479) · [概念制造器组件](../../../raw/current/scripts/prefabs/wagpunk_workstation.lua#L97-L112)
- 重要副作用。耗尽工作量时先结算掉落并播金属小倒塌，随后移除并告知世界。管理器启用且登记集合为空时重排投放计时。单独移除同样触发退簿，拆除的掉落由锤完回调负责。[锤完回调](../../../raw/current/scripts/prefabs/wagstaff_machinery.lua#L37-L49) · [退簿通知](../../../raw/current/scripts/prefabs/wagstaff_machinery.lua#L73-L79) · [清空处理](../../../raw/current/scripts/components/wagpunk_manager.lua#L86-L98)

## 注册与构造

| 注册名／形态 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `wagstaff_machinery`，被丢弃的垃圾 | `fn` 创建联网实体、半径 0.5 的障碍碰撞、小地图图标和 `wagstaff_setpieces` 动画，预置 `structure`、`wagstaff_machine` 与雪层。主模拟再挂检查、掉落和锤击工作组件，按外观编号切换 `idle`／`hit` | 单一主体注册，`debris_id` 的 1 至 3 是同注册外观。常规初建随机选择，管理器放置时按所在尝试的下标指定外观。非填充阶段初建和读档分别经 `SetDebrisType`，缺保存编号的实例按回调分支补默认外观。[构造](../../../raw/current/scripts/prefabs/wagstaff_machinery.lua#L120-L176) · [外观与存读档](../../../raw/current/scripts/prefabs/wagstaff_machinery.lua#L47-L69) · [地图序号](../../../raw/current/scripts/components/wagpunk_manager.lua#L493-L503) · [注册](../../../raw/current/scripts/prefabs/wagstaff_machinery.lua#L203-L204) · [显示名回退](../../../raw/current/scripts/entityscript.lua#L840-L844) · [简中名称键](../../../raw/current/scripts/languages/chinese_s.po#L354305-L354307) |
| `wagstaff_machinery_marker`，垃圾场标记（作用描述） | `markerfn` 加网络和坐标组件，带 `CLASSIFIED`、`NOCLICK`。主模拟向世界发送 `ms_register_wagstaff_machinery`，管理器保留实体引用 | 静态布局可直接放标记，旧地图补放逻辑也会找缺失标记并生成。标记提供候选位置和围栏朝向参考，真正的机械由管理器择机另行生成。[标记工厂](../../../raw/current/scripts/prefabs/wagstaff_machinery.lua#L181-L204) · [登记](../../../raw/current/scripts/components/wagpunk_manager.lua#L75-L83) · [引用](../../../raw/current/scripts/components/wagpunk_manager.lua#L545-L552) · [布局](../../../raw/current/scripts/map/static_layouts/junk_yard1.lua#L195-L209) · [旧档补放](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L1051-L1067) · [生成标记](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L1136-L1145) |

## 投放与引导

1. 地表 `riftspawner` 在 `lunarrift_opened` 等启用入口调用 `wagpunk_manager:Enable`。读档若恢复为月裂隙已启用，`LoadPostPass` 会再次走 `EnableLunarRifts`。首次普通投放计时默认为 4 个游戏日再加 [0, 3) 天的随机量，有存档余量时按读档分支接续。设置切到 `never` 会停管理器计时。管理器存档保存计时、提示次数、节点索引与围栏标志，机械 GUID 集合则由实例入簿。[裂隙监听](../../../raw/current/scripts/components/riftspawner.lua#L34-L39) · [启用](../../../raw/current/scripts/components/riftspawner.lua#L183-L190) · [读档重新启用](../../../raw/current/scripts/components/riftspawner.lua#L401-L425) · [世界设置](../../../raw/current/scripts/components/riftspawner.lua#L227-L239) · [计时](../../../raw/current/scripts/components/wagpunk_manager.lua#L116-L152) · [调值](../../../raw/current/scripts/tuning.lua#L8082-L8085) · [管理器存读](../../../raw/current/scripts/components/wagpunk_manager.lua#L558-L580)
2. 普通投放只在集合为空时选址。标记存在且拾荒疯猪未按管理器条件占用布景时，优先查标记点。严格小于 40 世界单位处有引擎可见玩家时，该入口改查垃圾场提示。没有胜利记录且不存在 `junkwagpunk` 计时器时，先开该计时再尝试找 NPC 偏移。搜索可能返回 `nil`，此分支随即把偏移加到标记向量，静态上可能在选址返回前中断，未实测。标记缺失或被疯猪占用时改查拓扑节点，要求有效陆地、避开 `not_mainland`，有上一节点时中心间距必须大于 300，再找玩家范围外的空落点。选址函数正常返回且没有中心时才重排 30 秒投放计时。[中心视距](../../../raw/current/scripts/constants.lua#L26-L27) · [可见及严格距离](../../../raw/current/scripts/simutil.lua#L159-L171) · [节点初筛](../../../raw/current/scripts/components/wagpunk_manager.lua#L15-L25) · [选址与疯猪条件](../../../raw/current/scripts/components/wagpunk_manager.lua#L319-L385) · [搜索结束](../../../raw/current/scripts/simutil.lua#L315-L347) · [向量相加](../../../raw/current/scripts/vector3.lua#L9-L11) · [重试与投放](../../../raw/current/scripts/components/wagpunk_manager.lua#L506-L527)
3. 布景中心可再尝试铺围栏，布景加载另有一次性入口。世界中找不到 `mutationsnote` 标签实体时，在中心附近试放一张 [[reference/prefabs/scrapbook-notes|研究笔记]]。管理器独立找三次可走偏移，每次只有找到净空间才生成一件主体，可能少于三件。按下标设置外观后立即入簿。主体自身也在零延时发 `wagstaff_machine_added`，以同一 GUID 重复写真值。移除发 `wagstaff_machine_destroyed`，包括非锤击移除。有中心但三次尝试都未生成时，仍清投放计时并转入普通提示。随后抽到在线玩家时，空集合会终止该提示链。[围栏](../../../raw/current/scripts/components/wagpunk_manager.lua#L291-L315) · [加载围栏](../../../raw/current/scripts/components/wagpunk_manager.lua#L532-L541) · [笔记标签](../../../raw/current/scripts/prefabs/scrapbook_notes.lua#L7-L15) · [笔记与落点](../../../raw/current/scripts/components/wagpunk_manager.lua#L464-L503) · [投放收尾](../../../raw/current/scripts/components/wagpunk_manager.lua#L519-L527) · [提示空集合](../../../raw/current/scripts/components/wagpunk_manager.lua#L411-L423) · [清场计时](../../../raw/current/scripts/components/wagpunk_manager.lua#L86-L98) · [主体事件](../../../raw/current/scripts/prefabs/wagstaff_machinery.lua#L73-L79) · [移除派发](../../../raw/current/scripts/entityscript.lua#L1800-L1805) · [实例回调](../../../raw/current/scripts/prefabs/wagstaff_machinery.lua#L166-L174)
4. 普通提示先抽在线玩家。无玩家时按默认提示间隔重排。抽到玩家后，当前 `hintcount > 10` 或机械登记为空时结束这次提示链。过门禁后，玩家在竞技场内、玩家周围半径 50 世界单位查到 `wagstaff_npc` 或 `wagstaff_machine` 标签实体、所取的机械实例已失效，或半径 15 世界单位的扇形搜索无可走偏移，均会进入 30 秒重试。试放成功会生成 `wagstaff_npc_wagpunk` 并保存 `machine` 坐标，计数加 1 后再排提示。从 0 开始一轮最多成功 11 次。登记瓦器人战斗胜利后，管理器停止启动和推进提示计时。垃圾场近人时的替代提示记 `junk`，与 `machine` 一样由该 NPC 的 Brain 安排 `WALKTO`、提示台词与退场任务，NPC 的 SG 接 locomote 并提供走跑状态。[提示选点](../../../raw/current/scripts/components/wagpunk_manager.lua#L409-L462) · [开启与胜利门禁](../../../raw/current/scripts/components/wagpunk_manager.lua#L155-L167) · [计数初值](../../../raw/current/scripts/components/wagpunk_manager.lua#L523-L527) · [胜利后停止推进](../../../raw/current/scripts/components/wagpunk_manager.lua#L602-L610) · [机械线索](../../../raw/current/scripts/components/wagpunk_manager.lua#L391-L404) · [垃圾场线索](../../../raw/current/scripts/components/wagpunk_manager.lua#L170-L181) · [NPC 装配](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1136-L1160) · [Brain 消费](../../../raw/current/scripts/brains/wagstaff_npcbrain.lua#L92-L118) · [节点顺序](../../../raw/current/scripts/brains/wagstaff_npcbrain.lua#L277-L289) · [走跑状态](../../../raw/current/scripts/stategraphs/SGwagstaff_npc.lua#L693-L708) · [移动监听](../../../raw/current/scripts/stategraphs/SGwagstaff_npc.lua#L25)

## 锤拆与蓝图

### 动作与退场

右键工具候选核 `HAMMER_tool` 对应的工作动作与主体 `HAMMER_workable`。普通玩家进入 `hammer` 后第 7 帧执行缓冲动作，主模拟核工作许可，再按工具效力和工作乘数扣点。主体初值 3 点，普通锤默认效力 1。每次处理先记最后工作者并发 `worked`，再播该外观的受击动画。耗尽时追加锤完回调，调用 `DropLoot()`，在原位生成 [[reference/prefabs/collapse_big|小型倒塌特效]] `collapse_small` 并设金属材质，随后移除。默认 `workable.savestate=false`，部分敲过的残骸普通读档恢复 3 点，外观编号由本体另存。[候选](../../../raw/current/scripts/componentactions.lua#L1854-L1866) · [工作标签](../../../raw/current/scripts/components/workable.lua#L1-L23) · [右键门禁](../../../raw/current/scripts/componentactions.lua#L3134-L3137) · [执行帧](../../../raw/current/scripts/stategraphs/SGwilson.lua#L5415-L5431) · [动作和效率](../../../raw/current/scripts/actions.lua#L1694-L1738) · [工具](../../../raw/current/scripts/prefabs/hammer.lua#L95-L98) · [默认工具效力](../../../raw/current/scripts/components/tool.lua#L41-L45) · [工作时序](../../../raw/current/scripts/components/workable.lua#L130-L166) · [锤击回调](../../../raw/current/scripts/prefabs/wagstaff_machinery.lua#L37-L49) · [工作量初值](../../../raw/current/scripts/prefabs/wagstaff_machinery.lua#L160-L168) · [默认保存值](../../../raw/current/scripts/components/workable.lua#L27-L39) · [存读档实现](../../../raw/current/scripts/components/workable.lua#L106-L120)

### 废料与四种蓝图

| 掉落来源 | 结算条件与结果 |
|---|---|
| 主体共享表 | 基础机会为 `cutstone`（石砖）0.75，`wagpunk_bits`（废料）两条各为 1.00、0.75，`transistor`（电子元件）0.10，`trinket_6`（烂电线）0.15，`trinket_10`（二手假牙）0.01。低于 1 的项目逐条过运气修正，废料一条基础 1.00 直接加入掉落。[共享表](../../../raw/current/scripts/prefabs/wagstaff_machinery.lua#L21-L29) · [逐项判定](../../../raw/current/scripts/components/lootdropper.lua#L213-L225) · [废料入口](../../../raw/current/scripts/languages/chinese_s.po#L354255-L354257) |
| `lootsetfn` 蓝图池 | 掉落时重新查 `AllPlayers`，仅对距主体平方距离 ≤16 的玩家调用 `builder:KnowsRecipe`。逐配方登记至少一个返回假的条目，只让这些条目入池。半径 4 世界单位内无人，或该范围内每名玩家对四项均返回真时，回退为四项池。两支每项仅入池一次，权重均为 1。默认先过基础 0.4 的运气修正，再从池里抽一张。[构造与调值](../../../raw/current/scripts/prefabs/wagstaff_machinery.lua#L81-L118) · [概率与数量](../../../raw/current/scripts/tuning.lua#L8079-L8080) · [抽取](../../../raw/current/scripts/components/lootdropper.lua#L99-L109) · [先设池再判定](../../../raw/current/scripts/components/lootdropper.lua#L186-L200) |

四项配方为 `wagpunkhat`、`armorwagpunk`、`chestupgrade_stacksize`、`wagpunkbits_kit`，此处掉对应的 `_blueprint` 物品，复用 [[reference/prefabs/blueprints|蓝图页]]。配方认知调用也考虑所学配方以外的建造者模式与科技条件。蓝图的候选集合由附近玩家决定，机会修正按 `lootdropper` 使用最后一次工作的有效工作者计算，两者可以对应不同玩家。掉落生成后从残骸抛出。[配方定义](../../../raw/current/scripts/recipes.lua#L562) · [三项机械配方](../../../raw/current/scripts/recipes.lua#L861-L863) · [蓝图注册](../../../raw/current/scripts/prefabs/blueprint.lua#L237-L244) · [配方认知](../../../raw/current/scripts/components/builder.lua#L841-L849) · [认知后续条件](../../../raw/current/scripts/components/builder.lua#L883-L907) · [运气来源](../../../raw/current/scripts/components/lootdropper.lua#L163-L184) · [掉落物生成及抛出](../../../raw/current/scripts/components/lootdropper.lua#L382-L409)

## 关联机制导航

| 对象 | 本体接线 | 入口 |
|---|---|---|
| `inspectable`、`workable`、`lootdropper` | 主模拟挂载。检查使用主体名，工作与掉落回调在上文两节 | [挂载](../../../raw/current/scripts/prefabs/wagstaff_machinery.lua#L153-L164) · [[reference/components/workable]] · [[reference/components/lootdropper]] |
| `MakeSnowCovered`、`lunarhailbuildup` | 初始雪层在共同构造，主端雪层 helper 再挂月雹组件。结壳后，主体工作归零的 `worked` 事件可以先结该月雹层奖励，再走机械本体掉落 | [工厂雪层](../../../raw/current/scripts/prefabs/wagstaff_machinery.lua#L134-L145) · [主端调用](../../../raw/current/scripts/prefabs/wagstaff_machinery.lua#L174-L178) · [helper](../../../raw/current/scripts/standardcomponents.lua#L843-L862) · [装组件](../../../raw/current/scripts/standardcomponents.lua#L895-L898) · [结壳监听与归零](../../../raw/current/scripts/components/lunarhailbuildup.lua#L165-L191) · [[reference/components/lunarhailbuildup]] |
| 地表 `wagpunk_manager` 与垃圾场布景 | 负责标记、投放、退簿及 NPC，静态布局 `junk_yard` 及旧档补放提供标记。围栏沿 [[reference/prefabs/fences|垃圾栅栏]]的归属 | [[reference/components/wagpunk_manager#关键流程]] · [布局注册](../../../raw/current/scripts/map/layouts.lua#L1375-L1381) · [垃圾场设置](../../../raw/current/scripts/map/maptags.lua#L127-L134) · [围栏投放](../../../raw/current/scripts/components/wagpunk_manager.lua#L304-L312) |
| 产物与资源 | [[reference/prefabs/wagpunk-bits|废料]]、[[reference/prefabs/basic-refined-materials|石砖]]、[[reference/prefabs/clockwork-parts|电子元件]]、[[reference/prefabs/trinkets|杂物]]、[[reference/prefabs/chestupgrade-stacksize|弹性空间制造器]]沿既有页。残骸的动画资源为 `wagstaff_setpieces`，小地图使用 `wagstaff_machinery.png` | [工厂资源声明](../../../raw/current/scripts/prefabs/wagstaff_machinery.lua#L1-L17) · [图标与动画](../../../raw/current/scripts/prefabs/wagstaff_machinery.lua#L125-L138) |

## 验证记录

- 源码审阅：2026-11-21，Steam build `26474873`。核验主体与同厂标记的注册、简中名称、地表投放与注册通知、锤击与存读、主体掉落表、四张蓝图与相关 NPC 的坐标消费者。
- 未覆盖完整旧档布景迁移、地图可走偏移的引擎实现、提示 NPC 其余行为及动画表现资源。游戏未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-ruins-index|远古科技与遗迹设施]]。
