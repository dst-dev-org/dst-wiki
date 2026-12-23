---
title: "沃特的临时沼泽、投泥冷却与触手预警"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "追踪投泥带落地后改写与恢复地皮、持有者冷却的存读档，以及本地沃特如何显示和清理潜伏触手标记。"
aliases: ["wurt_swamp_terraformer", "wurt_terraform_cast_debuff", "wurt_tentacle_warning", "沃特临时沼泽", "沼泽地皮回滚", "投泥带共享冷却", "沃特触手预警"]
tags: [prefab, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wurt_swamp_terraformer.lua", "prefabs/wurt_terraform_item.lua", "prefabs/wurt_tentacle_warning.lua", "prefabs/wurt.lua", "prefabs/player_common.lua", "prefabs/tentacle.lua", "stategraphs/SGtentacle.lua", "stategraph.lua", "componentutil.lua", "simutil.lua", "prefabs/world.lua", "components/map.lua", "components/farming_manager.lua", "components/undertile.lua", "components/timer.lua", "components/debuff.lua", "components/debuffable.lua", "components/inventory.lua", "components/inventoryitem.lua", "components/inventory_replica.lua", "components/spellcaster.lua", "entityscript.lua", "mainfunctions.lua", "tiledefs.lua", "tilegroups.lua", "tilemanager.lua", "tuning.lua", "strings.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 沃特的临时沼泽、投泥冷却与触手预警

## 快速判断

- **职责与适用。** `wurt_swamp_terraformer` 在主模拟排程改地和复原。`wurt_terraform_cast_debuff` 保存持有者的投泥冷却。`wurt_tentacle_warning` 由本地沃特生成，标记附近潜伏中的触手。[地形排程](../../../raw/current/scripts/prefabs/wurt_swamp_terraformer.lua#L107-L146) [冷却来源](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L46-L85) [预警扫描](../../../raw/current/scripts/prefabs/wurt.lua#L316-L349)
- **优先使用。** 改地顺序、旧地皮和读档续跑看「临时沼泽」。限制多件投泥带轮换看「施法冷却」。增加本地标记或调整标记范围看「触手预警」。
- **重要副作用。** 改地直接写世界地图并读写世界共用的 `undertile`。覆地和还原都会触发 `onterraform`，可影响农田的数据与表现。[地皮读写](../../../raw/current/scripts/prefabs/wurt_swamp_terraformer.lua#L87-L102) [地图事件](../../../raw/current/scripts/components/map.lua#L3-L8) [农田监听](../../../raw/current/scripts/components/farming_manager.lua#L612) [农田处理](../../../raw/current/scripts/components/farming_manager.lua#L144-L180)
- **修改边界。** 绝望投泥带和光芒投泥带的装备与授权见 [[reference/prefabs/character-gear-extra|角色专属装备]]，弹体和鱼人位面增益见 [[reference/prefabs/wurt_shadow_merm_planar_fx|沃特投泥带落地与鱼人特效]]。本页核对三个派生注册自己的生效条件和清理。[物品译名](../../../raw/current/scripts/languages/chinese_s.po#L355370-L355377)

## 注册与构造

| 注册名 | 工厂与端分界 | 宿主与网络关系 |
|---|---|---|
| `wurt_swamp_terraformer` | `swamp_terraformer` 先建 Transform、SoundEmitter 和 Network，再以 `SetPristine` 分流。主模拟保存改地坐标、计数和类型，挂 `timer` 及存读档回调 | 弹体命中时在落点独立生成。工厂和生成点未设置父级、定向网络接收者或施法者所有权。[工厂](../../../raw/current/scripts/prefabs/wurt_swamp_terraformer.lua#L233-L268) [落点生成](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L317-L331) |
| `wurt_terraform_cast_debuff` | `cant_terraform_debuff_fn` 仅在主模拟构造隐藏的 `CLASSIFIED` 实体和 `debuff`、`timer`。非主模拟若直接构造，下一次零延迟任务移除空壳 | 宿主是投泥带的最外层持有者，`debuff.target` 由 `AttachTo` 写入。实体无 Network，附着通过 Lua 目标和宿主登记完成。[工厂](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L394-L418) [注册](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L468) [附着](../../../raw/current/scripts/components/debuff.lua#L35-L40) |
| `wurt_tentacle_warning` | `fn` 建本地 Transform 和 AnimState，用 `wurt_xray` 的 `idle_pre` 接循环 `idle_loop`，贴地显示在世界背景层。不可点选、不休眠且不存档 | 非专用环境下由本地激活的沃特持有索引，以触手实体为父级。工厂不加 Network，`CLASSIFIED` 是标签。[工厂](../../../raw/current/scripts/prefabs/wurt_tentacle_warning.lua#L1-L31) [生成及父级](../../../raw/current/scripts/prefabs/wurt.lua#L326-L338) |

简中表未命中三个注册的精确名称或皮肤键。本页沿用「沃特」的简中角色名，其余名称描述职责。[简中角色名](../../../raw/current/scripts/languages/chinese_s.po#L355365-L355367)

## 关联机制导航

| 对象 | 写入、读取与生效位置 |
|---|---|
| 世界地图、`undertile` 和 `timer` | 造地代理主模拟写地图并保存世界底层地皮记录。撤销和移除由代理自己的定时事件调度。[[reference/components/undertile]]、[[reference/components/timer]]。[世界组件](../../../raw/current/scripts/prefabs/world.lua#L578) [改地](../../../raw/current/scripts/prefabs/wurt_swamp_terraformer.lua#L87-L102) [计时分派](../../../raw/current/scripts/prefabs/wurt_swamp_terraformer.lua#L200-L207) |
| `wurt_terraform_projectile` 与地皮特效 | 弹体把 `_terraform_tile_type` 交给代理并在命中结束时自删。逐地块铺设或恢复生成 `wurt_swamp_terraform_fx`，周期性落点特效见 [[reference/prefabs/wurt_terraformer_fx_shadow|沃特沼泽改造特效]]。[命中](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L317-L331) [周期特效](../../../raw/current/scripts/prefabs/wurt_swamp_terraformer.lua#L53-L84) |
| 投泥带的 `spellcaster`、`rechargeable` 与宿主 `debuffable` | 施法门禁读施法者登记表，拾取读接收者登记表和剩余秒数。物品充满时恢复 `SpellFn`，放电时撤掉。[[reference/components/debuffable]]。[门禁与充能回调](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L79-L116) [拾取](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L148-L163) |
| 沃特物品栏 replica 与触手 | 本地轮询读 `inventory:IsVisible()`，主机取实体 `isvisible`，远程客户端取本地 classified 的 `visible` netvar。查找使用实体 `tentacle` 和 `invisible` 标签，普通触手的潜伏状态经状态图映射出 `invisible` 实体标签。[可见位读取](../../../raw/current/scripts/components/inventory_replica.lua#L276-L281) [触手标签](../../../raw/current/scripts/prefabs/tentacle.lua#L96) [潜伏状态](../../../raw/current/scripts/stategraphs/SGtentacle.lua#L66-L86) [状态标签映射](../../../raw/current/scripts/stategraph.lua#L501-L512) [实体标签写入](../../../raw/current/scripts/stategraph.lua#L552-L564) |

## 临时沼泽

1. **落点和范围。** 主模拟弹体命中后在自己的位置生成代理，调用 `SetType` 后 `DoTerraform()`。两种投泥带分别传 `SHADOW` 或 `LUNAR`，对应 `SHADOW_MARSH`／`LUNAR_MARSH`，缺省为 `SHADOW`。默认覆盖落点所在格与横纵偏移各 `−3…+3` 的格点，共 49 个候选。逐格跳过有造地阻挡物、非陆地、海洋、不可通行或临时地皮。[暗影类型](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L249-L256) [月亮类型](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L303-L311) [类型及图案](../../../raw/current/scripts/prefabs/wurt_swamp_terraformer.lua#L13-L50) [格点门禁](../../../raw/current/scripts/prefabs/wurt_swamp_terraformer.lua#L107-L136) [参数](../../../raw/current/scripts/tuning.lua#L8312-L8316)
2. **覆地。** 排程时记录合格坐标和当时读到的地皮，把每格回调错开 `FRAMES * (2 + 10 * i / 格点总数)`。回调先取共享底层记录，再写新地皮，最后把原底层或排程时的地皮写回 `undertile`，避免地图改写事件清掉底层记录。每格放覆盖特效并扣一个待做计数。首次排程同时开始 `undo_terraforming`，默认从这次排程起计 120 秒。[排程与计时](../../../raw/current/scripts/prefabs/wurt_swamp_terraformer.lua#L121-L153) [覆地回调](../../../raw/current/scripts/prefabs/wurt_swamp_terraformer.lua#L87-L102) [时间基值](../../../raw/current/scripts/tuning.lua#L19-L20) [参数](../../../raw/current/scripts/tuning.lua#L8312-L8316)
3. **恢复与移除。** 撤销排程只挑仍为代理目标地皮的已登记坐标。每格回调读取当前底层记录或以 `DIRT` 兜底，先清底层记录，再写恢复地皮和覆盖特效。独立 `remove` 计时按 `1.5 * (2 + 10) * FRAMES` 留出回调窗口，到点移除代理。写回调本身直接改地，门禁发生在排程时。[撤销及移除计时](../../../raw/current/scripts/prefabs/wurt_swamp_terraformer.lua#L157-L197) [定时移除](../../../raw/current/scripts/prefabs/wurt_swamp_terraformer.lua#L200-L208)
4. **读档。** 代理保存坐标表、待铺与待撤计数及类型，`timer` 保存计时剩余量。组件先于 Prefab 的 `OnLoad` 恢复。若待铺数大于零，按默认图案重新筛格和排任务；否则待撤数大于零时按原表重排撤销并重置 `remove` 窗口。暂态任务按计数决定是否重排，保存的数据粒度是整张坐标表和两个计数。[存读档](../../../raw/current/scripts/prefabs/wurt_swamp_terraformer.lua#L211-L229) [读档续跑](../../../raw/current/scripts/prefabs/wurt_swamp_terraformer.lua#L181-L196) [组件计时恢复](../../../raw/current/scripts/components/timer.lua#L122-L140) [装载顺序](../../../raw/current/scripts/entityscript.lua#L2000-L2021)

暗影和月亮沼泽地皮本身都登记为临时地皮。后来的排程会跳过已覆成这两类地皮的格点，同一格若同时有多个在途任务则应以各次回调的实际顺序分析。`undertile` 只给坐标保存一个底层值。[月亮沼泽定义](../../../raw/current/scripts/tiledefs.lua#L510-L524) [暗影沼泽定义](../../../raw/current/scripts/tiledefs.lua#L531-L545) [标志登记](../../../raw/current/scripts/tilemanager.lua#L188-L191) [临时地皮判断](../../../raw/current/scripts/tilegroups.lua#L63-L67) [坐标读写](../../../raw/current/scripts/components/undertile.lua#L41-L50)

## 施法冷却

1. **施法与拾取。** 有落点的施法先发射弹体并让该件放电。若有最外层持有者，则以 `AddDebuff` 为其登记冷却，并将 `Inventory:FindItems` 找到的其余投泥带一起放电。搜索包括主槽、装备槽、活动手持格与溢出背包。冷却和放电基值均为一整游戏日（480 秒）。后续对地施法条件回调读施法者的 `HasDebuff`，命中时返回 `TERRAFORM_TOO_SOON`。入库回调读它收到的 `owner`，仅当新件电量高于 `1 − 剩余秒数 / 480` 才压低电量；装备回调延后一帧查询持有者有无冷却，用于决定是否加充能特效。[施法／条件](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L46-L85) [搜索范围](../../../raw/current/scripts/components/inventory.lua#L638-L664) [入库 owner](../../../raw/current/scripts/components/inventoryitem.lua#L348-L360) [装备和拾取](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L120-L163) [施法组件条件](../../../raw/current/scripts/components/spellcaster.lua#L152-L172) [时间基值](../../../raw/current/scripts/tuning.lua#L19-L20) [冷却参数](../../../raw/current/scripts/tuning.lua#L8312-L8316)
2. **附着与续存。** `AddDebuff` 由宿主检查 debuff 启用状态和存活条件，然后按名称生成或延展。此工厂没有设置延展回调，重复添加同名冷却沿用已有计时。`keepondespawn = true` 使玩家退场预清理跳过这条登记；宿主 `debuffable` 把实体存档记录嵌进自己的组件存档，读档通过 `SpawnSaveRecord` 恢复 `buffover` 剩余时间并重新登记。[增益门禁](../../../raw/current/scripts/entityscript.lua#L2148-L2161) [退场调用](../../../raw/current/scripts/prefabs/player_common.lua#L1434-L1437) [过滤](../../../raw/current/scripts/components/debuffable.lua#L39-L48) [生成和延展](../../../raw/current/scripts/components/debuffable.lua#L95-L107) [延展钩子](../../../raw/current/scripts/components/debuff.lua#L53-L57) [嵌套存读档](../../../raw/current/scripts/components/debuffable.lua#L126-L150) [记录装载](../../../raw/current/scripts/mainfunctions.lua#L497-L503) [恢复计时](../../../raw/current/scripts/components/timer.lua#L122-L140)
3. **到期清除登记。** `buffover` 的 `timerdone` 调用 `debuff:Stop()`，最终由 `debuffable:RemoveDebuff` 从宿主删除名称并以 `OnDetach` 清空 `target` 与 `name`。工厂没有设 `SetDetachedFn`，这条 Lua 到期链本身没有调用冷却实体的 `Remove()`。[到期回调及构造](../../../raw/current/scripts/prefabs/wurt_terraform_item.lua#L389-L418) [计时事件](../../../raw/current/scripts/components/timer.lua#L31-L34) [停止](../../../raw/current/scripts/components/debuff.lua#L28-L31) [删除登记](../../../raw/current/scripts/components/debuffable.lua#L110-L123) [解除附着](../../../raw/current/scripts/components/debuff.lua#L44-L51)

## 触手预警

- **建立观察。** 在熔炉和暴食以外的模式，沃特 `common_postinit` 在非专用环境监听自身的 `playeractivated`。本地角色激活由玩家公共代码派发，`EnableTentacleWarning` 还要求该沃特有 `player_classified`，满足后每 0.1 秒扫描一次并监听 `playerdeactivated`。远程玩家的网络实体构造本身不会启动扫描。[角色入口](../../../raw/current/scripts/prefabs/wurt.lua#L403-L425) [本地角色调度](../../../raw/current/scripts/prefabs/player_common.lua#L1036-L1043) [激活事件](../../../raw/current/scripts/prefabs/player_common.lua#L817-L828) [启动条件](../../../raw/current/scripts/prefabs/wurt.lua#L352-L367)
- **显示与回收。** 物品栏 replica 存在且不可见时清空活动标记。其余情况以沃特位置为中心查半径 15 世界单位内同时有 `tentacle` 和 `invisible` 标签且有存活 `health` replica 的实体，每根触手保留一条活动映射。触手离开扫描结果时先删映射再用 0.5 秒 `ErodeAway` 淡出并移除。角色反激活时取消轮询并立即移除表中的有效标记；已经进入淡出的标记仍走各自的淡出线程。[扫描、差集和重置](../../../raw/current/scripts/prefabs/wurt.lua#L307-L358) [生命 replica 条件](../../../raw/current/scripts/componentutil.lua#L6-L13) [反激活事件](../../../raw/current/scripts/prefabs/player_common.lua#L762-L777) [淡出执行](../../../raw/current/scripts/simutil.lua#L575-L596)

## 验证记录

- 源码审阅（2026-11-29，Steam buildid 26797476）核对三个注册、简中键、生成与读写端、造地与还原计时、冷却存读档和本地预警清理。
- 未覆盖重叠在途改地和异常存档的运行表现、冷却脱离后的引擎级回收、触手父级移除的引擎级联，以及角色公共控制、施法预测和技能树授权前置。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/runtime-character-index|角色附属与装置代理]]。
