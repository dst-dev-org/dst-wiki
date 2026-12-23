---
title: "硕大的泥坑（tentacle_pillar_hole）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "洞穴触手柱缩回生成硕大的泥坑并保留原有配对。普通通行等两端成洞，玩家可跳入，也可投递物品。触手露出的检查要求冷却达期且两端均无传送占用。"
aliases: ["tentacle_pillar_hole", "硕大的泥坑", "触手柱通道", "洞穴触手传送", "泥坑投掷物品", "触手柱再出现"]
tags: [prefab, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/tentacle_pillar_hole.lua", "prefabs/tentacle_pillar.lua", "components/teleporter.lua", "actions.lua", "map/locations.lua", "map/network.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 硕大的泥坑（tentacle_pillar_hole）

## 快速判断

- [[reference/prefabs/tentacle-creatures#大触手生臂缩回与清扫|普通触手柱]]缩回后生成泥坑并续接原有目标，对端也成为洞后才可双向使用。接入要保留两端 `teleporter` 的配对与启用时序。[缩回与配对](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L158-L209)
- 活玩家接近或一次传送收尾可触发重新露出的检查。到期而任一端仍在传送时，保留洞的形态。[检查](../../../raw/current/scripts/prefabs/tentacle_pillar_hole.lua#L14-L42) [传送收尾](../../../raw/current/scripts/prefabs/tentacle_pillar_hole.lua#L64-L76) [玩家接近](../../../raw/current/scripts/prefabs/tentacle_pillar_hole.lua#L174-L178)

## 注册与构造

`tentacle_pillar_hole` 的简中名为「硕大的泥坑」。洞穴的世界生成将 `tentacle_pillar` 配为虫洞类型。例如标记点成对实例化时，给两柱写入对方的传送目标。普通触手柱死亡时，休眠中立即替换为泥坑，醒着时等缩回动画结束或实体休眠再替换。新泥坑落于原柱位置，同时替换两端的目标引用。[泥坑注册](../../../raw/current/scripts/prefabs/tentacle_pillar_hole.lua#L217) [译名](../../../raw/current/scripts/languages/chinese_s.po#L353160-L353162) [洞穴选择](../../../raw/current/scripts/map/locations.lua#L26-L34) [标记点配对](../../../raw/current/scripts/map/network.lua#L902-L928) [死亡调度](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L224-L254) [替换](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L175-L209)

## 常规通行

- **未通状态。** 自然缩回时，若最先生成的泥坑对端仍为柱子，关闭该坑的传送与交易并让对端缩回。对端成洞后启用先前的泥坑。无配对目标时，此替换流程关闭传送与交易。[配对分支](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L175-L210)
- **玩家和物品。** 玩家进入跳入准备状态时，`JUMPIN` 检查目标的传送组件是否启用且已有目标。通常跳往配对泥坑，接收端配置位置偏移为 0。物品由交易回调先从泥坑的库存放下，再交给传送组件，目标泥坑暂时收管并在 3.5 秒后安排物品到达。[动作门禁](../../../raw/current/scripts/actions.lua#L2979-L2995) [传送启用](../../../raw/current/scripts/components/teleporter.lua#L43-L49) [位置与收件路由](../../../raw/current/scripts/components/teleporter.lua#L96-L125) [偏移读取](../../../raw/current/scripts/components/teleporter.lua#L173-L191) [泥坑配置](../../../raw/current/scripts/prefabs/tentacle_pillar_hole.lua#L188-L199) [放下后传送](../../../raw/current/scripts/prefabs/tentacle_pillar_hole.lua#L78-L81) [收件](../../../raw/current/scripts/components/teleporter.lua#L289-L300)
- **技能路径。** 薇诺娜的 `winona_charlie_2` 可让泥坑产生带虫洞地图操作的残迹。在该技能流程中，活柱可临时缩回作为到达点，仅此柱缩回，生成后关闭自身的普通传送与交易，保留接收能力。地图操作可针对指定落点另选临时传送目标。[角色译名](../../../raw/current/scripts/languages/chinese_s.po#L333435-L333437) [残迹](../../../raw/current/scripts/prefabs/tentacle_pillar_hole.lua#L110-L119) [技能跳入](../../../raw/current/scripts/actions.lua#L3003-L3039) [临时缩回](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L158-L192) [到达队列](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L216-L220)

## 重新露出

- **普通时限。** 初始期限为 360 秒（`seg_time * 12`）。到期须等接近的活玩家触发检查，或泥坑收到传送结束事件后等 1.5 秒复查。两端均未占用时才恢复触手柱，若对端也为泥坑则一并恢复，并将两端的目标更新到新柱。临时缩回的技能分支可提前复查。[初始期限](../../../raw/current/scripts/prefabs/tentacle_pillar_hole.lua#L203) [单位](../../../raw/current/scripts/tuning.lua#L19) [常量](../../../raw/current/scripts/tuning.lua#L1200) [检查与替换](../../../raw/current/scripts/prefabs/tentacle_pillar_hole.lua#L14-L42) [接近](../../../raw/current/scripts/prefabs/tentacle_pillar_hole.lua#L174-L178) [传送收尾](../../../raw/current/scripts/prefabs/tentacle_pillar_hole.lua#L64-L76) [占用](../../../raw/current/scripts/components/teleporter.lua#L47-L53)
- **存档与补齐。** 泥坑记录正数剩余期限，传送组件保存目标 GUID，载入后再找目标实体。如果载入时普通泥坑仍连回活柱，活柱读档回调可补做缩回。[计时读写](../../../raw/current/scripts/prefabs/tentacle_pillar_hole.lua#L83-L108) [目标写入](../../../raw/current/scripts/components/teleporter.lua#L373-L382) [目标恢复](../../../raw/current/scripts/components/teleporter.lua#L410-L417) [补做缩回](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L275-L289)

## 验证记录

- 源码核验覆盖注册与简中名、生成和配对、跳入与投递、技能临时缩回、恢复时限与读档补齐。
- 未展开触手柱战斗掉落、技能残迹消耗和所有地图布局。
- 未运行游戏。

相关链接：[[reference/components/teleporter|同世界传送组件]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-water-and-passage-index|水域、船具与通道]]。
