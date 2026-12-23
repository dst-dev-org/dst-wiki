---
title: "海象状态图（SGwalrus）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查海象的近身攻击、吹箭与小海象嘲讽如何分流，以及受击、归家、进食和死亡的结算。"
aliases: [SGwalrus, 海象状态图, 海象吹箭帧, 小海象为什么嘲讽]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGwalrus.lua, stategraphs/commonstates.lua, prefabs/walrus.lua, prefabs/corpses_defs.lua, components/combat.lua, actions.lua, entityscript.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 海象状态图（SGwalrus）

## 快速判断

- [[reference/prefabs/walrus|海象和小海象]]共用 `SGwalrus`，内部名 `walrus`。初态 `init` 按活体或尸体分流，成年 `walruscorpse` 同样加载这张图。候选与靠近、撤离走 [[reference/mechanisms/ai/walrusbrain|海象行为树]]。[挂载](../../../raw/current/scripts/prefabs/walrus.lua#L152-L175)、[成年尸体](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1300-L1307)、[图入口](../../../raw/current/scripts/stategraphs/SGwalrus.lua#L268-L271)、[初态分流](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2920)

## 攻击与受击

| 入口 | 判定与结算 |
|---|---|
| `doattack` | 要求存活且无 `electrocute`、`knockback` 状态标签。当前战斗目标距离严格小于 5 就进 `attack`。其余情况先看 `taunt_attack` 标签，小海象走该态，成年走 `blowdart`。[事件分支](../../../raw/current/scripts/stategraphs/SGwalrus.lua#L39-L51)、[距离常量](../../../raw/current/scripts/tuning.lua#L558)、[`IsNear`](../../../raw/current/scripts/entityscript.lua#L1439-L1441) |
| `attack`、`blowdart` | 两者入态先调用 `StartAttack`。吹箭入态面向当时有效目标，在第 17 帧发吹箭声。两态第 20 帧调用无参 `DoAttack`，由战斗组件读取当时的目标和手部武器。装备能发射时走武器投射物分支，近身动画也使用这条武器选择逻辑。[两个状态](../../../raw/current/scripts/stategraphs/SGwalrus.lua#L147-L193)、[实际取目标和装备](../../../raw/current/scripts/components/combat.lua#L1120-L1132)、[武器选择](../../../raw/current/scripts/components/combat.lua#L853-L864)、[武器发射](../../../raw/current/scripts/components/combat.lua#L1185-L1188) |
| `taunt_attack` 和新目标 | 小海象的远距嘲讽态调用 `StartAttack` 重启攻击冷却，播嘲讽后回空闲。新目标事件在非忙且未攻击时可进另一嘲讽态 `taunt_newtarget`，该态播放表现后回空闲。[新目标事件](../../../raw/current/scripts/stategraphs/SGwalrus.lua#L23-L27)、[嘲讽两态](../../../raw/current/scripts/stategraphs/SGwalrus.lua#L78-L109)、[攻击冷却](../../../raw/current/scripts/components/combat.lua#L763-L770) |
| `attacked` | 活体先查受击电击处理。正常受击要通过攻击、电击和击退状态限制及受击恢复限制，`caninterrupt` 可放宽前一组限制。进 `hit` 后停止物理移动并更新恢复计时。[事件](../../../raw/current/scripts/stategraphs/SGwalrus.lua#L28-L38)、[受击态](../../../raw/current/scripts/stategraphs/SGwalrus.lua#L219-L234) |

## 归家、进食和死亡

- `GOHOME` 进 `gohome`，播 `pig_take` 并在第 15 帧尝试提交缓冲动作。营地走通用目标后备，收到 `onwenthome`，海象再移除。休眠中的海象另有宿主直接归家入口。[动作挂载](../../../raw/current/scripts/stategraphs/SGwalrus.lua#L5-L7)、[归家帧](../../../raw/current/scripts/stategraphs/SGwalrus.lua#L260-L266)、[共享动作态](../../../raw/current/scripts/stategraphs/commonstates.lua#L488-L524)、[归家执行](../../../raw/current/scripts/actions.lua#L2957-L2977)、[宿主入口](../../../raw/current/scripts/prefabs/walrus.lua#L62-L81)
- `EAT` 的第 10 帧提交，同时撤 `busy` 并加 `idle`，这些标签更新不检查返回值。死亡入态调用掉落并移除碰撞，死亡动画结束时由共用处理查是否需切到尸体状态。[进食](../../../raw/current/scripts/stategraphs/SGwalrus.lua#L195-L217)、[死亡](../../../raw/current/scripts/stategraphs/SGwalrus.lua#L60-L76)、[留尸门禁](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2899)

## 验证记录

- Steam build 26474873 静态核对攻击选择与动作帧、武器读取、归家和留尸入口。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
