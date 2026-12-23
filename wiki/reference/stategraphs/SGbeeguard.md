---
title: "嗡嗡蜜蜂状态图（SGbeeguard）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查嗡嗡蜜蜂破土时的保护、攻击第 13 帧、挨打接攻击、离场和死亡掉落。"
aliases: [SGbeeguard, 嗡嗡蜜蜂状态图, 蜂王卫蜂攻击帧, 守卫蜂飞走]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/beeguard.lua, stategraphs/SGbeeguard.lua, components/combat.lua, components/combat_replica.lua, entityscript.lua, stategraph.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 嗡嗡蜜蜂状态图（SGbeeguard）

## 快速判断

[[reference/prefabs/beeguard|嗡嗡蜜蜂]]实装此图，初始为 `init`，正常进 `idle`。蜂王召出的蜂进 `spawnin`；普通攻击第 13 帧向战斗组件提交，普通受击可打断攻击。走失退场和正常死亡另走两态。 [实装及召出](../../../raw/current/scripts/prefabs/beeguard.lua#L339-L344) · [装配](../../../raw/current/scripts/prefabs/beeguard.lua#L552-L563) · [注册](../../../raw/current/scripts/stategraphs/SGbeeguard.lua#L375-L378) · [全局事件](../../../raw/current/scripts/stategraphs/SGbeeguard.lua#L5-L38)

## 破土与近战

- `spawnin` 入态停嗡鸣、无敌、加 `NOCLICK`。仍有有效蜂王引用且距它小于 4 时继续以速度 2 推出；引用存在但失效或距离已达 4 时清引用、改速度 1，并提早关闭无敌及移除活体的 `NOCLICK`。下一轮已无引用即停。图的 `noattack` 仍留到离态，期间通用战斗可被攻击门仍读此标签。第 3 帧若踩海洋点可溅水，第 6 帧开启嗡鸣。离态再保证无敌关闭且活体可点。 [出场时序](../../../raw/current/scripts/stategraphs/SGbeeguard.lua#L69-L120) · [实体标签同步](../../../raw/current/scripts/stategraph.lua#L553-L566) · [可被攻击门](../../../raw/current/scripts/components/combat_replica.lua#L412-L420) · [距离参数](../../../raw/current/scripts/tuning.lua#L2602-L2604)
- 全局 `doattack` 要求非忙且存活。入 `attack` 调 `StartAttack` 重启攻击冷却，并保存当时的战斗目标。第 10 帧播声，第 13 帧提交保存引用，第 21 帧撤忙，动画结束回空闲。若入态引用为空，`DoAttack(nil)` 取执行时的战斗目标；若已有保存引用，就拿它进命中检查。 [进入门](../../../raw/current/scripts/stategraphs/SGbeeguard.lua#L14-L18) · [攻击态](../../../raw/current/scripts/stategraphs/SGbeeguard.lua#L276-L304) · [启动攻击](../../../raw/current/scripts/components/combat.lua#L763-L768) · [实际结算](../../../raw/current/scripts/components/combat.lua#L1120-L1154)
- 收 `attacked` 时先尝试电击。普通反应要求活着且非忙，或在忙但有 `caninterrupt`；攻击态有此标签。`hit` 可用局部 `doattack` 暂记请求，第 10 帧有请求且仍活着就切攻击，否则撤忙；动画正常结束也按当时缓存选择攻击或空闲。 [受击门](../../../raw/current/scripts/stategraphs/SGbeeguard.lua#L19-L27) · [攻击标签](../../../raw/current/scripts/stategraphs/SGbeeguard.lua#L276-L277) · [受击态时点](../../../raw/current/scripts/stategraphs/SGbeeguard.lua#L212-L246)

## 飞走与落地

- `flee` 来时不忙且活着即飞走，其余先存意图，之后进 `idle` 时检查。飞走入态无敌并藏影，持续施加上升分量，第 3.5 秒直接移除。死亡态入场把掉落交给通用接口，成尸时先存储掉落，其他情况现场掉落。第 13 帧才移除碰撞并落地。 [逃离门](../../../raw/current/scripts/stategraphs/SGbeeguard.lua#L28-L34) · [空闲检查](../../../raw/current/scripts/stategraphs/SGbeeguard.lua#L53-L65) · [飞走](../../../raw/current/scripts/stategraphs/SGbeeguard.lua#L183-L209) · [死亡](../../../raw/current/scripts/stategraphs/SGbeeguard.lua#L250-L273) · [掉落与存尸](../../../raw/current/scripts/entityscript.lua#L2189-L2200)
- 休眠入场的第 15 帧撤可打断并落地，第 23 帧停嗡鸣；醒来第 1 帧开嗡鸣、第 20 帧升空，第 24 帧按睡眠门撤忙。冻结、击退及唤醒离态另有飞行和声音收尾。 [休眠、冻结和击退装配](../../../raw/current/scripts/stategraphs/SGbeeguard.lua#L308-L373)

## 验证记录

- Steam build 26474873 静态核对破土保护、攻击与受击、飞走和死亡帧。未运行游戏或采样逐帧并发事件。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/boss-minions-index|首领随从状态图]]。

