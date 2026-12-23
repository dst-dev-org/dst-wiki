---
title: "火鸡状态图（SGperd）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查火鸡的归巢、采摘与吃食提交帧、红包动画收尾，以及攻击当时读取哪个目标。"
aliases: ["SGperd", "火鸡状态图", "火鸡采摘帧", "火鸡投红包帧"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGperd.lua", "prefabs/perd.lua", "prefabs/corpses_defs.lua", "stategraphs/commonstates.lua", "components/combat.lua", "components/eater.lua", "actions.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 火鸡状态图（SGperd）

## 快速判断

[[reference/prefabs/perd|火鸡]]挂 `SGperd`，内部名 `perd`。图从 `init` 按实体是否为尸体选择初态，`perdcorpse` 也用此图。归巢、采摘和吃食候选由[[reference/mechanisms/ai/perdbrain|行为树]]提出。 [挂载](../../../raw/current/scripts/prefabs/perd.lua#L131-L141) · [尸体驱动](../../../raw/current/scripts/prefabs/corpses_defs.lua#L992-L996) · [图入口](../../../raw/current/scripts/stategraphs/SGperd.lua#L246-L256) · [初始化](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2920)

## 缓冲动作和红包

| 动作 | 状态、帧位与后续 |
|---|---|
| `GOHOME` | `gohome` 播 `hit`，第 4 帧提交。目标若有 `spawner`、`childspawner` 或 `hideout`，委托对应组件。原生浆果丛走通用后备，事件发给浆果丛，火鸡随后移除。 [动作映射](../../../raw/current/scripts/stategraphs/SGperd.lua#L5-L7) · [通用状态装配](../../../raw/current/scripts/stategraphs/SGperd.lua#L246-L248) · [提交与回空闲](../../../raw/current/scripts/stategraphs/commonstates.lua#L488-L524) · [归巢后备](../../../raw/current/scripts/actions.lua#L2957-L2977) |
| `PICK` | `pick` 播 `take`，第 9 帧提交。实际装配来自文件末尾的简单动作 helper，前段旧手写状态被注释。动作检查目标可采和是否卡住，再走组件采摘。 [装配](../../../raw/current/scripts/stategraphs/SGperd.lua#L246-L248) · [提交](../../../raw/current/scripts/stategraphs/commonstates.lua#L488-L524) · [采摘检查](../../../raw/current/scripts/actions.lua#L1934-L1954) |
| `EAT` | `eat` 第 10 帧提交。吃食组件在食物自身的吃后处理和移除前调用 `OnEat`。火鸡只为有物品栏组件、未被持有且当时无冷却的食物设置 `dropoffering`。有标志才保留忙碌，动画结束时调用 `DropOffering`，届时再次查冷却，通过后先起冷却再生成、投出红包。无标志则第 10 帧撤忙碌、加空闲标签。有标志但先离态时，吃食状态的红包回调未执行。 [吃食](../../../raw/current/scripts/stategraphs/SGperd.lua#L129-L157) · [吃食真正调用](../../../raw/current/scripts/actions.lua#L799-L810) · [组件吃食回调](../../../raw/current/scripts/components/eater.lua#L270-L285) · [标记与投出](../../../raw/current/scripts/prefabs/perd.lua#L66-L90) |

## 攻击、受击和死亡

- `doattack` 在存活且没有电击或击退阻碍时入 `attack`，状态开了 `caninterrupt` 标签时可过这项阻碍。入态调用 `StartAttack`，第 20 帧以无参 `DoAttack` 读取当时战斗目标，仍须通过战斗命中检查。受击优先试电击处理，未拦截时可切入 `hit` 并中断当前动作。 [事件](../../../raw/current/scripts/stategraphs/SGperd.lua#L18-L32) · [攻击时序](../../../raw/current/scripts/stategraphs/SGperd.lua#L102-L126) · [命中门禁](../../../raw/current/scripts/components/combat.lua#L1120-L1154)
- 由浆果丛指定的 `appear` 播完回空闲。死亡入态停移动、移除碰撞并调用 `DropDeathLoot`，死亡动画结束时由通用处理检查是否进入成尸。 [显身](../../../raw/current/scripts/stategraphs/SGperd.lua#L84-L99) · [死亡](../../../raw/current/scripts/stategraphs/SGperd.lua#L66-L81) · [成尸条件](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2899)

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
