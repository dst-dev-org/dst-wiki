---
title: "岩石大白鲨状态图（SGshark）"
created: "2026-11-22"
updated: "2026-12-20"
type: "stategraph"
summary: "查岩石大白鲨的水中出牙、船面三咬、跳跃和冷静，以及潜水取食如何消费目标。"
aliases: ["SGshark", "岩石大白鲨状态图", "岩石大白鲨连咬帧", "岩石大白鲨跳跃"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/shark.lua, stategraphs/SGshark.lua, components/schoolspawner.lua, components/combat.lua, components/timer.lua, tuning.lua]
reliability: "verified"
validation: "source-reviewed"
status: "active"
---

# 岩石大白鲨状态图（SGshark）

## 快速判断

[[reference/prefabs/shark|岩石大白鲨]]装 `SGshark`，内部名 `shark`，从 `init` 进 `idle`。本图返回时未传动作映射。战斗和潜食分别由图级事件推进。 [挂载](../../../raw/current/scripts/prefabs/shark.lua#L344-L349) [事件](../../../raw/current/scripts/stategraphs/SGshark.lua#L14-L54) [返回](../../../raw/current/scripts/stategraphs/SGshark.lua#L672-L680)

## 单咬、连咬与跃进

| 入口 | 执行时点及边界 |
|---|---|
| `doattack` | 活体不忙，或受击且非电击时进入攻击，入态缓存事件目标并启动攻击。第 12 帧带缓存调用战斗组件，缓存为空才回读当前战斗目标；离态尝试开 3 秒 `getdistance`，已有计时不会被同名调用覆盖。 [事件](../../../raw/current/scripts/stategraphs/SGshark.lua#L33-L37) [单咬](../../../raw/current/scripts/stategraphs/SGshark.lua#L198-L225) [目标回退](../../../raw/current/scripts/components/combat.lua#L1120-L1154) [同名计时](../../../raw/current/scripts/components/timer.lua#L36-L40) |
| `dobite` | 活着且不忙或在受击态，另排除正在攻击、跳跃和电击。第 12、18、26 帧各自先在半径 3 查可攻击对象，写有无目标标志，再调用无参 `DoAttack()`，扫描候选不会替换战斗目标。连咬到动画结束以 30% 概率再咬一轮，否则歇 1 至不足 1.2 秒后置返海标志、请求跳跃并先回空闲。 [事件门](../../../raw/current/scripts/stategraphs/SGshark.lua#L19-L23) [三帧](../../../raw/current/scripts/stategraphs/SGshark.lua#L135-L195) [扫描](../../../raw/current/scripts/stategraphs/SGshark.lua#L57-L78) [范围调值](../../../raw/current/scripts/tuning.lua#L5595-L5600) |
| `leap` | 排除死亡、攻击和电击。一般对准当前敌人；返海标志为真时改朝无视觉地面的候选，半径从 4 按 4 扩张，每圈试 16 方向，搜索代码未设圈数上限。入态临时只和地面碰撞，水中立即设速度 15，其余第 5 帧开启。有当前目标且无 `getdistance` 时，目标严格近于 4 且脚下有视觉地面或平台才置 `dropnow`。该标志写在图实例上，跳跃入态和离态都不清。后续跳跃只要仍有当前目标、无 `getdistance` 且 `minleaptime` 已过，即使这次没有再次贴近或踩到地面，也能用旧标志提前进入后段。否则等 0.65 秒超时进后段。离态还原碰撞、地面倍率和电机覆盖。 [事件](../../../raw/current/scripts/stategraphs/SGshark.lua#L14-L18) [返海搜索](../../../raw/current/scripts/stategraphs/SGshark.lua#L80-L107) [跳跃](../../../raw/current/scripts/stategraphs/SGshark.lua#L277-L347) [跳咬距离](../../../raw/current/scripts/tuning.lua#L5595) |
| `leap_pst` | 第 9 帧按水陆更新受击特效并解除跃进电击标志。后段离开时若游水且仍记无攻击候选才累计一次；计数超过 2 时清敌并尝试开 2 秒 `calmtime`。连咬扫到候选会清当时的无目标标志，累计值要到触发冷静才清掉。 [后段](../../../raw/current/scripts/stategraphs/SGshark.lua#L349-L398) [无目标标志](../../../raw/current/scripts/stategraphs/SGshark.lua#L59-L74) |

## 潜食和死亡

- 有缓存食物时，`dive_eat` 复核对象有效、没有平台且所在点无视觉地面才进 `eat_pre`。鱼群入场可直接进这态。入态清缓冲，潜水动画完后禁物理并等 2 秒，若缓存对象仍有效就用届时的位置，否则留原地，离态启物理。 `eat_pst` 第 1 帧若还有缓存就直接移除对象并清缓存。这个阶段没有再次校验海陆、持有状态或调用食者进食。 [事件门](../../../raw/current/scripts/stategraphs/SGshark.lua#L38-L45) [潜与出](../../../raw/current/scripts/stategraphs/SGshark.lua#L429-L496) [鱼群入口](../../../raw/current/scripts/components/schoolspawner.lua#L75-L88)
- 图里另留 `gobble` 定义，但本版图的事件和动作表未接该态。其第 17 帧对当时有效的缓冲目标直接移除并清动作。常规死亡入态卸碰撞并请求掉落，动画结束走共用成尸监听。 [独立定义](../../../raw/current/scripts/stategraphs/SGshark.lua#L227-L256) [图返回](../../../raw/current/scripts/stategraphs/SGshark.lua#L672-L680) [死亡](../../../raw/current/scripts/stategraphs/SGshark.lua#L400-L427)

## 验证记录

- Steam build 26474873 静态核对两种攻击、跳跃、潜食、冷静和死亡。未运行游戏，未核海岸与船间实际物理轨迹。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/marine-index|海洋生物状态图]]。
