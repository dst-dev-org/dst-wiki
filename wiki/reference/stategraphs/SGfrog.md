---
title: "青蛙状态图（SGfrog）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查青蛙和明眼青蛙的舌击结算帧、雨蛙落地、落网和归塘。"
aliases: [SGfrog, 青蛙状态图, 舌击结算, 青蛙落地, 青蛙回池塘]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/frog.lua, stategraphs/SGfrog.lua, stategraphs/commonstates.lua, components/combat.lua, components/frograin.lua, actions.lua, components/childspawner.lua, entityscript.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 青蛙状态图（SGfrog）

## 快速判断

[[reference/prefabs/frog|青蛙和明眼青蛙]]都用 `SGfrog`，图内名称为 `frog`，通常由 `init` 进 `idle`。第 25 帧的舌击读取此刻的战斗目标，掉物和明眼蛙的致昏由实体命中回调处理。[挂载](../../../raw/current/scripts/prefabs/frog.lua#L156-L175)、[初始化和注册](../../../raw/current/scripts/stategraphs/SGfrog.lua#L288-L291)、[舌击时间线](../../../raw/current/scripts/stategraphs/SGfrog.lua#L169-L189)、[当前目标](../../../raw/current/scripts/components/combat.lua#L1120-L1132)

## 舌击、跳跃与落地

| 环节 | 门禁与时点 |
|---|---|
| 舌击 | `doattack` 要求存活且无 `busy`，事件目标未传入攻击态。入态停步并 `StartAttack`，第 20 帧播舌声与叫声，第 25 帧无参 `DoAttack()`，以当时的战斗目标走命中门禁。攻击态只有 `attack` 标签。活体受击先判电击，未转入电击且无 `busy`、`attack`，并且 `HitRecoveryDelay` 返回假，才进 `hit`。`hit` 入态刷新受击恢复的计时起点。[事件](../../../raw/current/scripts/stategraphs/SGfrog.lua#L9-L19)、[受击门禁](../../../raw/current/scripts/stategraphs/SGfrog.lua#L39-L47)、[攻击时序](../../../raw/current/scripts/stategraphs/SGfrog.lua#L169-L189)、[命中检查](../../../raw/current/scripts/components/combat.lua#L1120-L1154)、[恢复判定](../../../raw/current/scripts/stategraphs/commonstates.lua#L93-L139)、[入态刷新](../../../raw/current/scripts/stategraphs/SGfrog.lua#L223-L231)、[刷新接口](../../../raw/current/scripts/stategraphs/commonstates.lua#L160-L162) |
| 跳跃 | `locomote` 只在空闲或移动时接管，已带 `hopping` 不切换。普通 `hop` 和快跑的 `aggressivehop` 都在第 5 帧开始向前，第 20 帧停物理，再在动画队列结束时回空闲。[移动调度](../../../raw/current/scripts/stategraphs/SGfrog.lua#L21-L38)、[快跳](../../../raw/current/scripts/stategraphs/SGfrog.lua#L113-L137)、[普通跳](../../../raw/current/scripts/stategraphs/SGfrog.lua#L141-L165) |
| 蛙雨落地 | 蛙雨直接推 `fall` 并传送至高 35。落下时低于高 2 便停马达；高度至 0.1 或以下时定到地面、复阻尼和阴影、播落地声，再进带收尾动画的 `idle`。[蛙雨入口](../../../raw/current/scripts/components/frograin.lua#L55-L63)、[下落](../../../raw/current/scripts/stategraphs/SGfrog.lua#L193-L220) |
| 落网 | 非忙碌时 `trapped` 进态，停物理、清缓冲动作、播攻击起手，1 秒超时回空闲。[落网门禁](../../../raw/current/scripts/stategraphs/SGfrog.lua#L48-L52)、[落网状态](../../../raw/current/scripts/stategraphs/SGfrog.lua#L258-L271) |

## 归塘与死亡

- `GOHOME` 映射到 `action`，入态停物理、播空闲并立即提交缓冲动作。池塘端进 `childspawner:GoHome`，该池已登记在外的子代才能被收回。收回发 `goinghome`，蛙在移除前于自身位置造水花。[动作映射](../../../raw/current/scripts/stategraphs/SGfrog.lua#L4-L7)、[提交](../../../raw/current/scripts/stategraphs/SGfrog.lua#L97-L109)、[动作实现](../../../raw/current/scripts/actions.lua#L2957-L2972)、[归入登记](../../../raw/current/scripts/components/childspawner.lua#L701-L715)、[收回通知与移除](../../../raw/current/scripts/components/childspawner.lua#L668-L684)、[水花](../../../raw/current/scripts/prefabs/frog.lua#L93-L95)
- 普通 `death` 入态停物理、卸碰撞并调用 `DropDeathLoot`。可留尸时掉落先储进尸体，死亡动画完成且生命组件仍标为正在留尸才转 `corpse`。读档重放死亡符合公共留尸条件时可以直接进 `corpse`。[入态与动画](../../../raw/current/scripts/stategraphs/SGfrog.lua#L240-L255)、[掉落或储存](../../../raw/current/scripts/entityscript.lua#L2189-L2199)、[留尸动画出口](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2898)、[读档死亡分流](../../../raw/current/scripts/stategraphs/commonstates.lua#L367-L384)

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
