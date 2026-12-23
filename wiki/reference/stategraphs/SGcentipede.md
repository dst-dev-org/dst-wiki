---
title: "远古哨兵蜈蚣状态图（SGcentipede）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查远古哨兵蜈蚣出场、普攻第 9 帧、普攻离态后接范围攻击、翻滚去重和死后留壳。"
aliases: ["SGcentipede", "远古哨兵蜈蚣状态图", "档案馆蜈蚣滚动攻击", "档案馆蜈蚣范围攻击", "哨兵蜈蚣攻击帧"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/archive_centipede.lua", "stategraphs/SGcentipede.lua", "stategraphs/commonstates.lua", "components/combat.lua", "tuning.lua", "entityscript.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 远古哨兵蜈蚣状态图（SGcentipede）

## 快速判断

[[reference/prefabs/archive_centipede|远古哨兵蜈蚣]]实装 `SGcentipede`，内部图名 `centipede`，初态 `idle`，动作处理表为空。[[reference/mechanisms/ai/centipedebrain|行为树]]通过事件请求翻滚，普攻另走共用 `doattack` 入口。 [装配](../../../raw/current/scripts/prefabs/archive_centipede.lua#L275-L285) · [动作表和事件](../../../raw/current/scripts/stategraphs/SGcentipede.lua#L3-L22) · [初态](../../../raw/current/scripts/stategraphs/SGcentipede.lua#L347) · [普通攻击事件](../../../raw/current/scripts/stategraphs/commonstates.lua#L351-L363)

## 出场、普攻与范围追击

- 活体工厂让 `_endlight` 初始指向共享的 `light_params.off`。安装图立即进初始空闲，但此刻本体尚未赋 `light_params` 字段，空闲不会把终点改指亮灯表。附身回调当场切 `spawn`，若第 1 帧仍沿用该引用，就把亮灯值原地拷进共享的 `off`。`beginfade` 实际从当时 `_currentlight` 取渐变起点。播完进空闲时，图可改指亮灯表并直接应用参数。 [初始引用和本体赋值顺序](../../../raw/current/scripts/prefabs/archive_centipede.lua#L244-L250) · [装图](../../../raw/current/scripts/prefabs/archive_centipede.lua#L278-L285) · [安装即进初态](../../../raw/current/scripts/entityscript.lua#L1174-L1187) · [灯光字段装配](../../../raw/current/scripts/prefabs/archive_centipede.lua#L334-L337) · [壳端切态](../../../raw/current/scripts/prefabs/archive_centipede.lua#L408-L414) · [空闲亮灯](../../../raw/current/scripts/stategraphs/SGcentipede.lua#L60-L69) · [出场帧](../../../raw/current/scripts/stategraphs/SGcentipede.lua#L117-L139) · [原地拷贝和起点](../../../raw/current/scripts/prefabs/archive_centipede.lua#L56-L65) · [渐变开端](../../../raw/current/scripts/prefabs/archive_centipede.lua#L90-L97)
- 共用攻击事件进态时不传事件目标，第 9 帧无参 `DoAttack()` 读**当时的战斗目标**。攻击离态立刻写 `doAOE`，与第 9 帧是否执行、是否命中分开。下一次进空闲时先清标记，再扫描候选；须有活的角色、怪物或暗影仆从通过排标签和严格小于 `4 + 目标物理半径` 的距离检查，才进 `atk_aoe`。 [共用入态](../../../raw/current/scripts/stategraphs/commonstates.lua#L351-L363) · [普攻及离态接线](../../../raw/current/scripts/stategraphs/SGcentipede.lua#L315-L341) · [离态置位](../../../raw/current/scripts/stategraphs/SGcentipede.lua#L52-L54) · [复查](../../../raw/current/scripts/stategraphs/SGcentipede.lua#L26-L31) · [清标记与进态](../../../raw/current/scripts/stategraphs/SGcentipede.lua#L71-L84) · [通用命中](../../../raw/current/scripts/components/combat.lua#L1120-L1154)
- `atk_aoe` 第 25 帧重新找对象，此次候选标签额外包括动物和小型生物，排远古发条与同族蜈蚣。若搜索列表非空，暂把战斗参数改为伤害 20、范围 4，过活体和严格距离检查的对象逐一尝试命中，然后恢复普通参数。候选、尝试和通用命中各是独立门。 [范围执行](../../../raw/current/scripts/stategraphs/SGcentipede.lua#L26-L50) · [第 25 帧](../../../raw/current/scripts/stategraphs/SGcentipede.lua#L233-L253) · [参数](../../../raw/current/scripts/tuning.lua#L5722-L5733) · [通用命中门](../../../raw/current/scripts/components/combat.lua#L1059-L1098)

## 翻滚、碰撞与退场

- `rollattack` 只在有效活体且带 `canroll` 或 `moving` 时接入。前摇用当时的战斗目标定向，播完派 `attackstart` 并开始滚。滚动态关地面速度倍率、写前向电机速度 15，超时参数是当前动画长度的两倍。每次更新在基础半径 2 加目标物理半径内尝试攻击，排墙、结构等标签，候选这里没有范围招式的同族排除；一次滚动每对象只尝试一次，即使实际未命中也记已尝试。这份 `ignores` 只用于本次滚动态。墙或结构另有本体碰撞处理，能通过滚动筛选的非墙、非结构对象也可能同时符合本体的破坏或强杀分支，两路各自尝试。离态清运动覆盖及循环音，再经收尾回空闲。 [事件门](../../../raw/current/scripts/stategraphs/SGcentipede.lua#L18-L22) · [候选标签](../../../raw/current/scripts/stategraphs/SGcentipede.lua#L26-L31) · [前摇、循环和收尾](../../../raw/current/scripts/stategraphs/SGcentipede.lua#L141-L231) · [物理碰撞入口](../../../raw/current/scripts/prefabs/archive_centipede.lua#L192-L225)
- 常规死亡使用共用状态，入态撤碰撞并尝试掉落；时间线第 0 帧拷 `light_params.off` 作为渐变终点。若共享表已被出场帧写成亮灯值，这次渐变可能依然朝亮灯参数走，第 17 帧停常驻声。实际换成壳在本体监听 `animover` 且当时动画仍为 `death` 时发生。 [死亡通用状态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1446-L1471) · [渐变更新](../../../raw/current/scripts/prefabs/archive_centipede.lua#L77-L97) · [死亡时间线](../../../raw/current/scripts/stategraphs/SGcentipede.lua#L326-L341) · [留壳监听](../../../raw/current/scripts/prefabs/archive_centipede.lua#L320-L328)

## 验证记录

- Steam build 26474873 静态核对入场、普通和追加攻击、翻滚及死亡关键帧与门禁，未运行游戏核验动画资源时长和溺水场景。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/mechanical-creatures-index|机械生物状态图]]。
