---
title: "熔合暗影与绝望螨状态图"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查熔合暗影的第 14 帧咬击、跳扑、受击闪现和第 12 帧死亡生螨，以及绝望螨如何从出场接到引信。"
aliases: [SGfused_shadeling, SGfused_shadeling_bomb, 熔合暗影状态图, 熔合暗影攻击帧, 熔合暗影闪现, 绝望螨状态图]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGfused_shadeling.lua, stategraphs/SGfused_shadeling_bomb.lua, stategraphs/commonstates.lua, prefabs/ruins_shadeling.lua, prefabs/fused_shadeling.lua, prefabs/fused_shadeling_bomb.lua, components/combat.lua, components/timer.lua, entityscript.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 熔合暗影与绝望螨状态图

## 快速判断

[[reference/prefabs/ruins-shadelings|熔合暗影与绝望螨]]各装一张状态图。熔合暗影从 `idle` 开始，绝望螨从 `bounce` 开始。休憩恐惧的 `wake` 动画和 25／57 帧延时在 Prefab 的 Lua 回调内。 [熔合暗影接入](../../../raw/current/scripts/prefabs/fused_shadeling.lua#L235-L243) · [熔合暗影注册](../../../raw/current/scripts/stategraphs/SGfused_shadeling.lua#L457) · [绝望螨接入](../../../raw/current/scripts/prefabs/fused_shadeling_bomb.lua#L276-L285) · [绝望螨注册](../../../raw/current/scripts/stategraphs/SGfused_shadeling_bomb.lua#L56) · [休憩恐惧死亡回调](../../../raw/current/scripts/prefabs/ruins_shadeling.lua#L35-L56)

## 熔合暗影的状态结算

| 状态 | 执行时点与条件 |
|---|---|
| 隐形等待与出现 | `spawn_delay` 入态停步、关物理、隐藏并加 `NOCLICK`，图带 `temp_invincible`。离态恢复物理和可见；正常超时进 `appear`，入态放[[reference/prefabs/dreadstone_spawn_fx|出现特效]]，第 4 帧去 `noattack`，随后播 `appear_pst`。 [延时](../../../raw/current/scripts/stategraphs/SGfused_shadeling.lua#L245-L267) · [出现](../../../raw/current/scripts/stategraphs/SGfused_shadeling.lua#L435-L447) |
| 普通咬击 | 收到 `doattack` 时须活着且非忙，进态记攻击开始并缓存事件目标。第 6 帧播声，第 14 帧调用通用 `DoAttack`。非空缓存仍须在结算时通过有效、攻击范围等门；入态目标为空时才回退到当前目标。 [事件](../../../raw/current/scripts/stategraphs/SGfused_shadeling.lua#L3-L25) · [咬击](../../../raw/current/scripts/stategraphs/SGfused_shadeling.lua#L269-L294) · [通用命中](../../../raw/current/scripts/components/combat.lua#L1059-L1092) [目标缺省](../../../raw/current/scripts/components/combat.lua#L1120-L1154) |
| 跳扑 | `try_jump` 非忙才受理，空落点立刻回空闲。入态按传入位置转向，起跳冷却为约 4–6 秒。起跳前第 12 帧切速率 24、撤人物碰撞掩码中的障碍与人物类，14 帧加 `noattack`；跳跃中沿既定朝向运动，保留与世界、巨兽的碰撞类别。落地后每更新把速度乘 0.75，第 2 帧去 `noattack`，第 3 帧停覆盖速度并还原碰撞。超时调用普通 `TryAttack`，仍带 `busy` 且无 `hit`，正常受通用门拒而回空闲。 [跳前](../../../raw/current/scripts/stategraphs/SGfused_shadeling.lua#L103-L155) · [跳中和落地](../../../raw/current/scripts/stategraphs/SGfused_shadeling.lua#L157-L242) · [掩码](../../../raw/current/scripts/prefabs/fused_shadeling.lua#L85-L102) · [普通出手门](../../../raw/current/scripts/components/combat.lua#L780-L795) [尝试出手](../../../raw/current/scripts/components/combat.lua#L829-L843) · [调值](../../../raw/current/scripts/tuning.lua#L7701-L7710) |
| 受击与闪现 | 拒绝死亡或带 `attack`、`hit`、`noattack`、`jumping`、`taunt` 的受击转态。若进 `hit`，第 13 帧在武器有 `lighter`／`rangedlighter` 或随机过半时进闪现前摇。武器标签分支先清敌。离开闪现态才尝试挪位，半径 2 至不足 9，瘴气活跃时先找有瘴气的可走点，失败再找普通可走点，两次都失败则留原位。闪现态第 7 帧加 `noattack`，第 14 帧从挪位前位置抛速爆弹，方向以当时敌人为基准，无战斗目标时随机。 [受击门](../../../raw/current/scripts/stategraphs/SGfused_shadeling.lua#L14-L19) · [第 13 帧](../../../raw/current/scripts/stategraphs/SGfused_shadeling.lua#L296-L328) · [落点、投弹和离态](../../../raw/current/scripts/stategraphs/SGfused_shadeling.lua#L379-L433) |
| 死亡与退场 | 死亡入态从死亡消息取 `afflicter`，第 12 帧关持久化、在当时位置生一只螨并掉落。只把仍有效的死因实体送给螨，死亡动画队列结束删除。门户移除请求则把持久化关掉并留 `despawning` 记号，等再进空闲才转主动消失，离开 `despawn` 时移除。主动消失不结算掉落，等待期间仍可能先进入死亡态，由上面的死亡时间线结算。 [死亡](../../../raw/current/scripts/stategraphs/SGfused_shadeling.lua#L62-L101) · [死亡事件、主动请求及空闲门](../../../raw/current/scripts/stategraphs/SGfused_shadeling.lua#L5-L58) · [主动消失](../../../raw/current/scripts/stategraphs/SGfused_shadeling.lua#L449-L455) |

## 绝望螨的出场与计时分工

- `bounce` 的第 0 帧播落地声，播完进 `idle_ground`。Prefab 的随机等待计时切到 `spawn`，入态按该动画长度再加 1/3 秒排 `finish_spawn`，动画结束按共用状态默认回 `idle`。只有 `moving` 与 `idle` 两类标签的移动意图更新会切行走或空闲。行走到动画长度后重进本态，离态停行走音。 [跳入和移动](../../../raw/current/scripts/stategraphs/SGfused_shadeling_bomb.lua#L3-L47) · [出场](../../../raw/current/scripts/stategraphs/SGfused_shadeling_bomb.lua#L48-L56) · [共用动画末态](../../../raw/current/scripts/stategraphs/commonstates.lua#L457-L485)
- `finish_spawn` 由 Prefab 计时器接收。首次正常出场时它会恢复追踪并排引信和涨大。读档可以缩短等待或沿用既有引信，详见[[reference/prefabs/ruins-shadelings#绝望螨的引信与爆炸|绝望螨的计时存读档]]。出场动画播完本身不会结算伤害，爆炸当下离场会停本状态图。 [出场接续](../../../raw/current/scripts/prefabs/fused_shadeling_bomb.lua#L74-L90) · [引爆和离场](../../../raw/current/scripts/prefabs/fused_shadeling_bomb.lua#L123-L140) · [路由](../../../raw/current/scripts/prefabs/fused_shadeling_bomb.lua#L176-L195) · [离场停止状态图](../../../raw/current/scripts/entityscript.lua#L348-L360)

## 验证记录

- Steam build 26474873 静态核对两张实装状态图与回调、帧和实际消费者。未运行游戏，未实测动画资源长度、状态中断先后、网络音画或投掷落点。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/shadow-creatures-index|梦魇与暗影生物状态图]]。
