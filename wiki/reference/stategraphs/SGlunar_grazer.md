---
title: "牧者状态图（SGlunar_grazer）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查牧者重新成形、吞咬第 32 帧、最低生命塌散、强制消散及被捕退场的状态。"
aliases: [SGlunar_grazer, 牧者状态图, 牧者吞咬出手帧, 牧者碎块恢复, 牧者捕获门]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/lunar_grazer.lua, stategraphs/SGlunar_grazer.lua, brains/lunar_grazer_brain.lua, components/combat.lua, components/health.lua, stategraph.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 牧者状态图（SGlunar_grazer）

## 快速判断

[[reference/prefabs/lunar_grazer|牧者]]实装此图，初态 `idle`。裂隙召出的实体会先切隐形延时，再等[[reference/mechanisms/ai/lunar_grazer_brain|行为树]]的重聚请求。图处理吞咬、碎块恢复及捕获退场。 [实装及注册](../../../raw/current/scripts/prefabs/lunar_grazer.lua#L514-L519) · [图注册](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L874) · [出生入口](../../../raw/current/scripts/prefabs/lunar_grazer.lua#L355-L360)

## 隐藏、重聚与可捕获

- `spawndelay` 关闭物理、云和可捕获组件，隐形且临时无敌，到期才转 `dissipated` 显示碎块。通常碎块态仍关闭物理和云并开启回复。收到 `lunar_grazer_respawn` 且未标强制退场就进入 `spawn`。这一秒中，距中心大于 0.4 的碎块向内移至距中心 0.4，半径内或边界的碎块保持位置。随后进入 `spawn_actual`，仍显示的碎块每次更新向中心缩短剩余距离的 10%。 [延时态](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L120-L147) · [碎块态](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L151-L206) · [重聚时点](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L210-L273) · [成形时的碎块位移](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L296-L307)
- `spawn_actual` 第 24 帧去碎块标志并收起碎块，第 86 帧撤攻击保护与临时无敌、开云及捕获，第 96 帧允许打断。正常动画结束回空闲，成形态提前离开也会重新开云和捕获。被捕获工具开始瞄住时，空闲移动门会拒绝发步，走路的局部事件则记下停步意图。 [成形帧和离态](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L278-L346) · [空闲移动门](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L101-L107) · [走路捕获事件](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L696-L717) · [循环态](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L771-L792)

## 吞咬第 32 帧

- 仅有效的事件目标能让 `ChooseAttack` 开始吞咬。全局出手在 `queueattack` 时先缓存请求，否则要非忙。步行前摇第 17 帧打开排队窗口，第 35 帧消费；步行循环第 24／72 帧打开两次窗口，分别在第 42／90 帧消费。失败清旧请求及标签。 [出手门](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L4-L20) · [前摇窗口](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L678-L690) · [循环窗口](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L737-L765)
- `devour` 入态缓存有效目标，第 12 帧启动攻击冷却，第 32 帧先用缓存引用，缓存为空才取届时的战斗目标。缓存后来失效就由命中门挡掉。通过 `CanHitTarget` 才尝试战斗攻击，所称吞咬走这条伤害结算。通过时先读取目标是否已睡或带 `waking`。若是，发攻击调用之后还推击退并给 1.5 秒云保护，不以扣血成功作为额外门。第 43 帧允许打断。 [分帧及击退](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L816-L851) · [命中门](../../../raw/current/scripts/components/combat.lua#L1059-L1092) · [目标睡眠](../../../raw/current/scripts/prefabs/lunar_grazer.lua#L253-L260) · [保护存活引用检查](../../../raw/current/scripts/prefabs/lunar_grazer.lua#L183-L194)

## 受击、塌散和退场

- 受击消息无 `spdamage.planar` 字段且当前生命至少 2200 时略过受击演出。其余仍要非忙或 `caninterrupt`。入 `hit` 第 2 帧生命严格低于 2200 才融化，第 7 帧开放打断。`minhealth` 在未带碎块标志时直接切塌散。塌散后摇先抛碎块、关云及捕获，第 2 帧才加不可攻击和不可点击。融化态第 3 帧加这两标记，随后地面淡化并进入碎块态。 [全局门](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L21-L35) · [生命阈值](../../../raw/current/scripts/tuning.lua#L7653-L7655) · [受击帧](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L631-L660) · [塌散](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L350-L415) · [塌散淡化](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L419-L483) · [融化](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L488-L529) · [融化淡化](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L533-L592)
- 普通退场请求交全局处理器时，非忙可进入融化，之后仍可重聚。全局处理器对隐形态直接移除，否则收到强制请求即记下 `force_despawn`，忙时等回空闲再融化。已在 `dissipated` 时由局部处理器接管，只有请求带 `force` 且本体仍持久化，才关闭持久化、侵蚀碎块并排 1 秒移除。无论该条件是否成立，局部处理器都返回真，全局处理器不会再写 `force_despawn`。成功捕获在本体失去持久化后即时发事件，可见且非碎块者进专用态，抛出碎块后等 1 秒转强制消散，再排最终移除。 [两种请求和状态筛选](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L36-L62) · [空闲记号](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L76-L89) · [碎块的局部分支](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L151-L195) · [事件分派](../../../raw/current/scripts/stategraph.lua#L463-L470) · [失去持久化](../../../raw/current/scripts/prefabs/lunar_grazer.lua#L332-L335) · [捕获后状态](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L597-L626)

## 验证记录

- Steam build 26474873 静态核对生成保护、捕获、吞咬帧、两种塌散与强制移除。未验证动画资源长度、状态事件同时到达或客户端显示。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/lunar-creatures-index|月灵与裂隙生物状态图]]。
