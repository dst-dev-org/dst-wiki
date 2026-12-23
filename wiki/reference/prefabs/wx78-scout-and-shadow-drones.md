---
title: "旋翼测绘机、破绽放大机与自动抓取机"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "旋翼测绘机按地图指令为机主揭图，机身与本地扫描效果共用皮肤。破绽放大机为机主提供标记目标的普通伤害加成，自动抓取机按宿主调度拾取。两种影子无人机的制作与名额取决于最高影子插座档位。"
aliases: ["wx78_drone_scout", "wx78_shadowdrone_debuffer", "wx78_shadowdrone_harvester", "旋翼测绘机", "破绽放大机", "自动抓取机", "旋翼测绘机怎么揭图", "WX-78 地图探索无人机", "破绽放大机怎么增伤", "自动抓取机怎么拾取", "影子无人机怎么退场", "wx78_shadowdrone_debuffer_gothic", "wx78_shadowdrone_debuffer_jewelbox", "wx78_shadowdrone_harvester_gothic", "wx78_shadowdrone_harvester_jewelbox", "旋翼测绘机皮肤", "恐怖测绘机", "洛可可侦察机", "wx78_dronescout_gothic", "wx78_dronescout_jewelbox"]
tags: [prefab, mechanism, creature]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wx78_drone_scout.lua", "prefabs/wx78_shadowdrone_debuffer.lua", "prefabs/wx78_shadowdrone_harvester.lua", "prefabs/wx78.lua", "prefabs/wx78_classified.lua", "prefabs/wx78_common.lua", "components/wx78_dronescouttracker.lua", "components/mapdeliverable.lua", "components/socket_shadow_harvester.lua", "components/combat.lua", "brains/wx78_shadowdrone_debufferbrain.lua", "brains/wx78_shadowdrone_harvesterbrain.lua", "stategraphs/SGwx78_shadowdrone_debuffer.lua", "stategraphs/SGwx78_shadowdrone_harvester.lua", "actions.lua", "recipes.lua", "tuning.lua", "entityscript.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "widgets/redux/craftingmenu_skinselector.lua", "components/builder.lua", "skins_defs_data.lua", "misc_items.lua", "mainfunctions.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 旋翼测绘机、破绽放大机与自动抓取机

## 快速判断

- 旋翼测绘机要先从地图选中，再发送到目的地。最远点以操作者当前位置计算，飞到禁飞坐标会暂停扫描，飞行仍继续。[地图操作](../../../raw/current/scripts/actions.lua#L6755-L6845)、[飞行更新](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L150-L203)
- 最高影子插座为低档或中档时开放自动抓取机，高档或完美档时开放破绽放大机。切换档位重新核定存量，超额的同类无人机进入退场。[档位应用](../../../raw/current/scripts/prefabs/wx78_common.lua#L613-L620)、[档位选择](../../../raw/current/scripts/prefabs/wx78_common.lua#L624-L744)

## 旋翼测绘机

`wx78_drone_scout` 实显「旋翼测绘机」。配方用电子元件与指南针。可制作名额要求已点技能 `wx78_scoutdrone_1`，默认上限 2，并要求建造者当前位置允许飞行。建成后升到高度 1.5、进入部署状态，由有追踪组件的建造者接管。[注册](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L371-L373)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L355520-L355522)、[配方](../../../raw/current/scripts/recipes.lua#L785)、[可用名额](../../../raw/current/scripts/prefabs/wx78_classified.lua#L129-L135)、[上限](../../../raw/current/scripts/tuning.lua#L7544-L7551)、[部署](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L217-L225)

有该技能、鼠标未持物时，地图右键先按图标选中自己的测绘机，再点击地图发送。基础距离为 200，`wx78_extradronerange` 加 300，`wx78_circuitry_betabuffs_1` 让每个雷达模块再加 100。点击超出范围时，目的地压到从操作者位置出发的范围边界。飞行中另发指令会先停止已有飞程，再从当时位置起飞。[地图候选](../../../raw/current/scripts/prefabs/wx78.lua#L623-L645)、[选中及发送](../../../raw/current/scripts/actions.lua#L6755-L6845)、[距离叠加](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L336-L350)、[基础与技能](../../../raw/current/scripts/tuning.lua#L7546-L7551)、[雷达数值](../../../raw/current/scripts/tuning.lua#L7514)、[重新起点](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L117-L126)

沿途先更新位置，再检查该点是否可飞。进入禁飞点会停扫描、隐藏并停飞行音，后续点可飞时恢复。在机主客户端完成地图就绪握手后，距上次揭图位置至少 4 单位时，主模拟为该机主发出一次揭图。到达后停水平移动和扫描，等下一道指令。[沿途检查与揭图](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L150-L203)、[停飞](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L205-L215)

接管时关闭机体独立存档，追踪组件按分片保存快照并在所在分片重建。存下的飞行进度可恢复。失去技能时走释放流程，先解除追踪和图标归属，再让已在场的机体淡出移除，同时清掉其他分片的记录。追踪组件还在宿主移除时向在场机体发淡出请求。快递投递另见 [[reference/prefabs/wx78-delivery-drone|便携储存单元]]。[接管与淡出](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L227-L251)、[追踪与分片记录](../../../raw/current/scripts/components/wx78_dronescouttracker.lua#L9-L91)、[失去技能](../../../raw/current/scripts/prefabs/wx78.lua#L572-L585)、[飞行进度](../../../raw/current/scripts/components/mapdeliverable.lua#L168-L206)、[便携储存单元简中名](../../../raw/current/scripts/languages/chinese_s.po#L355515-L355517)

起飞与悬停见 [[reference/stategraphs/SGwx78_drone_scout|旋翼测绘机状态图]]。

### 旋翼测绘机皮肤

| 简中 `SKIN_NAMES` | 皮肤键 | 宿主 |
|---|---|---|
| 恐怖测绘机 | `wx78_dronescout_gothic` | `wx78_drone_scout` |
| 洛可可侦察机 | `wx78_dronescout_jewelbox` | `wx78_drone_scout` |

- **取得与制作。** 两项均注册为可制作的 `item` 皮肤，各自登记同名受限 build。WX-78 的两份 Gothic／Jewelbox 套包直接列出这两个键作为产出。配方的皮肤列表按 `wx78_drone_scout` 读取已拥有的键，建造直接生成机体，再走同一 `onbuilt` 部署和追踪挂接。[宿主表](../../../raw/current/scripts/prefabskins.lua#L2979-L2983) [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L21237-L21257) [精确译名](../../../raw/current/scripts/languages/chinese_s.po#L414870-L414877) [受限 build](../../../raw/current/scripts/skins_defs_data.lua#L4432-L4433) [套包产出](../../../raw/current/scripts/misc_items.lua#L8120-L8146) [配方](../../../raw/current/scripts/recipes.lua#L785) [选皮肤](../../../raw/current/scripts/widgets/redux/craftingmenu_skinselector.lua#L166-L185) [生成](../../../raw/current/scripts/components/builder.lua#L723) [部署挂接](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L217-L225)
- **扫描表现。** 皮肤回调应用或还原机身 build，并通过 `OnDroneScoutSkinChanged` 写入扫描表现使用的 `build` 网络字段。扫描开启时，本地光束的 `scan_projection` 和地面图案的 `scan_decal` 共用这一 build，换肤时更新已在场的两者，清除皮肤时回到默认 build。它们由扫描状态创建和移除，属于本地动画实体，共用机身皮肤键。[皮肤回调](../../../raw/current/scripts/prefabskin.lua#L1148-L1159) [光束和图案工厂](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L17-L83) [扫描开关](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L86-L103) [更新 build](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L258-L273) [网络字段与监听](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L294-L305)
- **接管和读档。** 追踪组件保存机体的完整记录，其中包含 `skinname` 与 `skin_id`，本分片恢复时将它们传回生成入口。释放追踪按机体的淡出流程移除。[存取](../../../raw/current/scripts/components/wx78_dronescouttracker.lua#L45-L91) [记录字段](../../../raw/current/scripts/entityscript.lua#L308-L310) [读档生成](../../../raw/current/scripts/mainfunctions.lua#L465-L470) [淡出移除](../../../raw/current/scripts/prefabs/wx78_drone_scout.lua#L243-L246)

## 影子无人机的部署与退场

两种配方各用 1 电子元件与 1 噩梦燃料，要求暗影阵营技能、可装模块的建造者和对应空名额。宿主按最高影子插座档位刷新可制作种类与名额。低档开 2 台自动抓取机，基础搜索半径 6。中档开 4 台，基础半径 10。高档开 3 台破绽放大机，完美档开 4 台。制作尝试把无人机挂入宿主宠物牵引组件。挂接失败会隐藏机体、停止存档并排移除。槽位变更令某种无人机超额时，宿主对多出的机体发 `despawn`。模块体系另见 [[reference/prefabs/wx78-modules|WX-78 模块]]。[配方](../../../raw/current/scripts/recipes.lua#L790-L791)、[名额检查与超额](../../../raw/current/scripts/prefabs/wx78_common.lua#L603-L620)、[档位和配置](../../../raw/current/scripts/prefabs/wx78_common.lua#L624-L744)、[名额与半径](../../../raw/current/scripts/tuning.lua#L7593-L7617)、[放大机建成](../../../raw/current/scripts/prefabs/wx78_shadowdrone_debuffer.lua#L35-L48)、[抓取机建成](../../../raw/current/scripts/prefabs/wx78_shadowdrone_harvester.lua#L34-L47)、[噩梦燃料简中名](../../../raw/current/scripts/languages/chinese_s.po#L348940-L348942)、[电子元件简中名](../../../raw/current/scripts/languages/chinese_s.po#L353330-L353332)

退场先解除宠物挂接。进入退场时已休眠则立即结算。清醒时破绽放大机到第 8 帧、自动抓取机到第 9 帧才结算，期间若先转为休眠可直接移除。抓取机结算时也会落出暂存货物。执行返料时，从未计使用返原配方材料。已有使用则跳过噩梦燃料，其余正数量材料折半向上取整，当前配方返 1 电子元件。[放大机退场](../../../raw/current/scripts/stategraphs/SGwx78_shadowdrone_debuffer.lua#L254-L306)、[抓取机退场](../../../raw/current/scripts/stategraphs/SGwx78_shadowdrone_harvester.lua#L214-L264)、[放大机返料](../../../raw/current/scripts/prefabs/wx78_shadowdrone_debuffer.lua#L115-L142)、[抓取机返料](../../../raw/current/scripts/prefabs/wx78_shadowdrone_harvester.lua#L49-L76)

## 破绽放大机

`wx78_shadowdrone_debuffer` 实显「破绽放大机」。按机主的攻击动作或战斗目标选敌。机主提供当前目标时，机体先尝试采用它，随后检查它有效、距机主不足 16，带生命组件的目标还须未死亡。检查失败便清掉扫描目标。仅当机主未提供当前目标时，才可保留原来合格且仍在范围内的目标，条件是距最近一次确认不足 3 秒，或目标仍与机主一方交战。机主骑乘时停止提供新目标，失去机主时清掉扫描目标。[注册](../../../raw/current/scripts/prefabs/wx78_shadowdrone_debuffer.lua#L276)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L355585-L355587)、[选敌与保留](../../../raw/current/scripts/brains/wx78_shadowdrone_debufferbrain.lua#L4-L103)、[设定目标](../../../raw/current/scripts/prefabs/wx78_shadowdrone_debuffer.lua#L67-L90)、[距离比较](../../../raw/current/scripts/entityscript.lua#L1439-L1441)

机体接近后进入扫描，扫描循环以基础最大距离 4.5 检查继续标记，技能和雷达可扩大距离。停扫或换目标时，此机对原目标的已有标记会延后 2 秒移除。常规模式下，伤害回调收到坐骑参数 `mount` 时倍率为 1。`mount` 为空时，每有一台自有机体仍标记攻击目标，普通伤害计算中的自定义倍率加 0.06，并把这台机体记为已用过。骑乘者仍可使用符合条件的远程武器。武器分支保留空 `mount`，所以此时仍可结算已有标记。固定伤害加成在乘算后加入，特殊伤害独立计算。[扫描距离](../../../raw/current/scripts/prefabs/wx78_shadowdrone_debuffer.lua#L50-L113)、[技能与雷达](../../../raw/current/scripts/prefabs/wx78_shadowdrone_debuffer.lua#L150-L164)、[扫描状态](../../../raw/current/scripts/stategraphs/SGwx78_shadowdrone_debuffer.lua#L505-L562)、[基础距离及倍率](../../../raw/current/scripts/tuning.lua#L7608-L7617)、[伤害倍率](../../../raw/current/scripts/prefabs/wx78.lua#L526-L549)、[倍率安装](../../../raw/current/scripts/prefabs/wx78.lua#L834-L840)、[骑乘武器选择](../../../raw/current/scripts/components/combat.lua#L853-L865)、[攻击取武器](../../../raw/current/scripts/components/combat.lua#L1127-L1132)、[坐骑参数](../../../raw/current/scripts/components/combat.lua#L883-L914)、[伤害计算](../../../raw/current/scripts/components/combat.lua#L938-L963)

## 自动抓取机

`wx78_shadowdrone_harvester` 实显「自动抓取机」。玩家宿主在拾取、采摘或范围采摘事件后触发调度，非玩家宿主每 1.5 秒被动检查。组件把符合条件的地面物品或可采植物分给空闲机体，避免同一对象重复派单。对象移除、被收进物品栏，或机体回报取货成功、失败时解除这次分配。[注册](../../../raw/current/scripts/prefabs/wx78_shadowdrone_harvester.lua#L183)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L355590-L355592)、[宿主触发](../../../raw/current/scripts/components/socket_shadow_harvester.lua#L17-L67)、[取货筛选](../../../raw/current/scripts/components/socket_shadow_harvester.lua#L120-L132)、[分派与清理](../../../raw/current/scripts/components/socket_shadow_harvester.lua#L242-L271)、[被动间隔](../../../raw/current/scripts/tuning.lua#L7593)

机体暂存一格。清醒状态下，拿取在动作第 13 帧执行，交还在第 18 帧执行。该状态图的交还动作成功才记为已使用。宿主和负责的机体都休眠时，组件可直接模拟拿取及交货，尝试给宿主或存入其容器，失败可落地。模拟交还成功时沿用机体已有的使用记录，所以只经历过这种模拟交还的机体在结算返料时仍按未使用处理。[一格暂存](../../../raw/current/scripts/prefabs/wx78_shadowdrone_harvester.lua#L163-L176)、[行为树](../../../raw/current/scripts/brains/wx78_shadowdrone_harvesterbrain.lua#L8-L39)、[拿取与交还](../../../raw/current/scripts/stategraphs/SGwx78_shadowdrone_harvester.lua#L446-L499)、[休眠交货](../../../raw/current/scripts/components/socket_shadow_harvester.lua#L166-L245)、[使用记录与返料](../../../raw/current/scripts/prefabs/wx78_shadowdrone_harvester.lua#L63-L76)

## 影子无人机皮肤

| 简中名 | 皮肤键 | 宿主 |
|---|---|---|
| 不祥破绽放大机 | `wx78_shadowdrone_debuffer_gothic` | `wx78_shadowdrone_debuffer` |
| 优雅破绽放大机 | `wx78_shadowdrone_debuffer_jewelbox` | `wx78_shadowdrone_debuffer` |
| 忧郁自动抓取机 | `wx78_shadowdrone_harvester_gothic` | `wx78_shadowdrone_harvester` |
| 黄金自动抓取机 | `wx78_shadowdrone_harvester_jewelbox` | `wx78_shadowdrone_harvester` |

四项各属于对应无人机的 `PREFAB_SKINS`，通过 `basic_init_fn` 和 `basic_clear_fn` 应用或还原本体 build。制作列表按产物筛皮肤并检查拥有状态，成功制作时 `SpawnPrefab` 收到该次皮肤。成品在主模拟仍须由 `onbuilt` 挂接建造者的 `petleash`。两机只在 `TheNet:IsDedicated()` 为假时创建不联网的本地影子子实体，以固定 `wx78_shadowdrone_harvester` build 跟随本体的 `FOLLOW_SHADOW`。[逐项注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L21775-L21817) · [宿主表](../../../raw/current/scripts/prefabskins.lua#L3025-L3034) · [简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L415085-L415102) · [两机回调](../../../raw/current/scripts/prefabskin.lua#L1237-L1248) · [通用函数](../../../raw/current/scripts/prefabskin.lua#L106-L142) · [制作皮肤选择](../../../raw/current/scripts/widgets/redux/craftingmenu_skinselector.lua#L166-L185) · [生成入参](../../../raw/current/scripts/components/builder.lua#L723) · [放大机影子工厂与建成回调](../../../raw/current/scripts/prefabs/wx78_shadowdrone_debuffer.lua#L16-L48) · [放大机接线](../../../raw/current/scripts/prefabs/wx78_shadowdrone_debuffer.lua#L256) · [放大机影子跟随](../../../raw/current/scripts/prefabs/wx78_shadowdrone_debuffer.lua#L209-L215) · [抓取机影子工厂与建成回调](../../../raw/current/scripts/prefabs/wx78_shadowdrone_harvester.lua#L15-L47) · [抓取机接线](../../../raw/current/scripts/prefabs/wx78_shadowdrone_harvester.lua#L173) · [抓取机影子跟随](../../../raw/current/scripts/prefabs/wx78_shadowdrone_harvester.lua#L125-L129)

## 验证记录

- 整页核验基线为 Steam build `26474873`，覆盖工厂、配方、控制组件、行为树、状态图和简中译名。用 `26797476` 定向核验四项影子无人机皮肤与固定影子表现，以及两项测绘机皮肤的库存入口、制作、扫描表现和存读档传递。
- 未进行实机联机、跨分片、延迟或皮肤渲染测试。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-machines-and-trials-index|机械机关、试炼与战斗派生物]]。
