---
title: WX-78 影子无人机编队与游荡节点
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 查两种影子无人机何时让扫描或拾取优先、如何分配队形位置，以及到位后为何不转入游荡。
aliases: [wx78_shadowdrone_braincommon, FollowFormationNode, WanderNode, 影子无人机编队, 破绽放大机跟随, 自动抓取机跟随]
tags: [mechanism, ai, event]
dst_build: "steam-buildid:27519578"
sources: [brains/wx78_shadowdrone_braincommon.lua, brains/wx78_shadowdrone_debufferbrain.lua, brains/wx78_shadowdrone_harvesterbrain.lua, brains/braincommon.lua, prefabs/wx78_common.lua, prefabs/wx78_backupbody.lua, prefabs/wx78_shadowdrone_debuffer.lua, prefabs/wx78_shadowdrone_harvester.lua, stategraphs/SGwx78_shadowdrone_debuffer.lua, stategraphs/SGwx78_shadowdrone_harvester.lua, components/knownlocations.lua, components/petleash.lua, behaviours/leash.lua, behaviours/wander.lua, behaviourtree.lua, entityscript.lua, brain.lua]
reliability: verified
validation: source-reviewed
status: active
---

# WX-78 影子无人机编队与游荡节点

## 快速判断

- **模块职责**。`wx78_shadowdrone_braincommon` 返回含位置函数和节点工厂的表。[[reference/prefabs/wx78-scout-and-shadow-drones|破绽放大机和自动抓取机]]各装自己的 Brain，启动建树时才把公共节点放在本职动作之后。[导出](../../../../raw/current/scripts/brains/wx78_shadowdrone_braincommon.lua#L29-L59) · [放大机引用](../../../../raw/current/scripts/brains/wx78_shadowdrone_debufferbrain.lua#L1-L2) · [抓取机引用](../../../../raw/current/scripts/brains/wx78_shadowdrone_harvesterbrain.lua#L1-L2)
- **安装边界**。两者在主模拟挂 `knownlocations` 并分别安装 Brain 与 SG。休眠、待判休眠和场景外可延后创建 Brain 实例。[放大机加载](../../../../raw/current/scripts/prefabs/wx78_shadowdrone_debuffer.lua#L12) · [主模拟](../../../../raw/current/scripts/prefabs/wx78_shadowdrone_debuffer.lua#L221-L225) · [安装](../../../../raw/current/scripts/prefabs/wx78_shadowdrone_debuffer.lua#L245-L254) · [抓取机加载](../../../../raw/current/scripts/prefabs/wx78_shadowdrone_harvester.lua#L11) · [主模拟](../../../../raw/current/scripts/prefabs/wx78_shadowdrone_harvester.lua#L135-L139) · [安装](../../../../raw/current/scripts/prefabs/wx78_shadowdrone_harvester.lua#L159-L171) · [实例](../../../../raw/current/scripts/entityscript.lua#L1129-L1142) · [启动](../../../../raw/current/scripts/brain.lua#L206-L218)

## 关键流程

### wx78_shadowdrone_braincommon

机主公共逻辑为玩家或带 `wx78_backupbody` 标签的宿主接入重排函数。判断是否重排要区分三条路径。[接线](../../../../raw/current/scripts/prefabs/wx78_common.lua#L1214-L1225)

- **仍在跟踪时移除**。宿主监听宠物的 `onremove`。事件到达时若 `petleash` 仍有这只宠物的记录，先删记录、减计数，再通知 `OnRemovedPet`。该回调遇到自动抓取机或破绽放大机就请求重排。[监听](../../../../raw/current/scripts/components/petleash.lua#L160-L168) · [检查与通知](../../../../raw/current/scripts/components/petleash.lua#L15-L26) · [两型判断](../../../../raw/current/scripts/prefabs/wx78_common.lua#L1133-L1135)
- **切换底盘**。双方都有 `petleash` 时会先对两型机体调用 `DetachPet`。该调用删记录、减计数并撤掉移除监听，本身不通知 `OnRemovedPet`。双方传送后再尝试交换挂接，挂接失败的机体收到 `despawn`。[解绑](../../../../raw/current/scripts/prefabs/wx78_backupbody.lua#L323-L358) · [撤监听](../../../../raw/current/scripts/components/petleash.lua#L228-L238) · [重新挂接](../../../../raw/current/scripts/prefabs/wx78_backupbody.lua#L524-L553)
- **进入退场状态**。两种 SG 的 `despawn` 都会取领队。有领队时，若其有 `petleash` 就解绑，随后只要领队提供 `RecalculateShadowDronePattern` 就直接调用，独立于移除监听。[放大机](../../../../raw/current/scripts/stategraphs/SGwx78_shadowdrone_debuffer.lua#L255-L269) · [抓取机](../../../../raw/current/scripts/stategraphs/SGwx78_shadowdrone_harvester.lua#L214-L230)

1. 重排时从 `petleash` 取两组，均有时交错合并。从随机起始角等分圆周，对每个位置依次挑最近的剩余机体，把**偏移向量**写到它的 `formationoffset`，允许覆盖旧值。[列表](../../../../raw/current/scripts/prefabs/wx78_common.lua#L1098-L1122) · [分配](../../../../raw/current/scripts/prefabs/wx78_common.lua#L1047-L1066) · [覆盖](../../../../raw/current/scripts/components/knownlocations.lua#L61-L68)
2. `GetShadowDronePos` 取领队当前位置加偏移，缺偏移时能回退到领队位置。但 `FollowFormationNode` 外层 `ShouldHoldFormation` 同时要求有偏移和领队，缺任一就不能靠该回退维持编队。[位置](../../../../raw/current/scripts/brains/wx78_shadowdrone_braincommon.lua#L8-L26) · [门禁](../../../../raw/current/scripts/brains/wx78_shadowdrone_braincommon.lua#L36-L46)
3. 编队优先级周期参数 0.5 秒，`Leash` 内外阈值都是 0.5。初访距离小于 0.5 返回 `FAILED`，否则先停步转 `RUNNING`。运行时距离大于 0.5 请求移动，回到 0.5 以内含等号返回 `SUCCESS`。[限距](../../../../raw/current/scripts/behaviours/leash.lua#L10-L27) · [比较](../../../../raw/current/scripts/behaviours/leash.lua#L45-L60)
4. 内层 `FailIfSuccessDecorator` 把成功改为失败，外层 `NotDecorator` 再反转。因此只要编队门禁成立，限距失败和成功都使包装节点成功，运行则继续运行。这两类结果均能挡住后面的 `WanderNode`。若门禁失败且前面的工作分支也让位，游荡才有机会运行，中心为领队位置，距离参数 8。无领队时没有回点约束。[组合](../../../../raw/current/scripts/brains/wx78_shadowdrone_braincommon.lua#L42-L55) · [内层](../../../../raw/current/scripts/behaviourtree.lua#L415-L423) · [外层](../../../../raw/current/scripts/behaviourtree.lua#L382-L392) · [优先级](../../../../raw/current/scripts/behaviourtree.lua#L598-L622) · [游荡](../../../../raw/current/scripts/behaviours/wander.lua#L43-L66) · [中心判断](../../../../raw/current/scripts/behaviours/wander.lua#L86-L98)

### 哪些分支排在编队之前

两棵树都在 SG 无 `despawn` 标签时评估工作、编队和游荡。公共工厂没有替宿主决定工作目标。

| 宿主 | 本职分支与执行交界 |
|---|---|
| 破绽放大机 | 根和工作优先级参数 0.1 秒。`ShouldScan` 本身能设置或清理目标。通过后先向扫描点限距，该处只套一层 `FailIfSuccessDecorator`，限距结束让位后立即发 `ms_wx_shadowdrone_scan`。SG 仍要求没有 `busy`、`scanning` 且能取到目标才进 `scan_start`。[目标变化](../../../../raw/current/scripts/brains/wx78_shadowdrone_debufferbrain.lua#L57-L102) · [排位与派发](../../../../raw/current/scripts/brains/wx78_shadowdrone_debufferbrain.lua#L139-L158) · [进态](../../../../raw/current/scripts/stategraphs/SGwx78_shadowdrone_debuffer.lua#L105-L112) |
| 自动抓取机 | 根和工作优先级参数 0.25 秒。先走协助拾取节点，取物回调向领队的 `socket_shadow_harvester` 要候选。已传入覆盖回调时，返回空物品也不会再走普通范围搜索。协助子树另有交还和丢下分支，SG 分为 `take`、`give` 两组。[取物与顺序](../../../../raw/current/scripts/brains/wx78_shadowdrone_harvesterbrain.lua#L10-L36) · [覆盖分支](../../../../raw/current/scripts/brains/braincommon.lua#L493-L518) · [协助树](../../../../raw/current/scripts/brains/braincommon.lua#L606-L614) · [动作分配](../../../../raw/current/scripts/stategraphs/SGwx78_shadowdrone_harvester.lua#L57-L65) |

## 验证记录

- 已核对工厂导出、移除与解绑的重排条件、偏移写入、装饰器返回值及两棵消费树的工作分支。
- 未覆盖扫描增伤数值、物品分配算法或宿主休眠时的模拟搬运。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/mechanical-creatures-index|机械生物行为树]]。
