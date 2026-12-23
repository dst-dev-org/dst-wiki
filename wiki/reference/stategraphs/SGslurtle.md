---
title: "蛞蝓龟与蜗牛龟状态图（SGslurtle）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查两种洞穴龟的共用缩壳、进食、偷物与攻击时点，以及死亡分支。"
aliases: ["SGslurtle", "蛞蝓龟状态图", "蜗牛龟状态图", "蛞蝓龟缩壳", "洞穴龟偷食时点"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/slurtle.lua", "stategraphs/SGslurtle.lua", "stategraphs/commonstates.lua", "components/combat.lua", "components/childspawner.lua", "components/thief.lua", "actions.lua", "bufferedaction.lua", "entityscript.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 蛞蝓龟与蜗牛龟状态图（SGslurtle）

## 快速判断

[[reference/prefabs/slurtle-creatures|蛞蝓龟与蜗牛龟]]共用 `SGslurtle`，内名 `slurtle`，活体通常经 `init` 进入 `idle`。何时发缩壳与觅食请求见[[reference/mechanisms/ai/slurtlebrain|两种行为树]]。 [挂载](../../../raw/current/scripts/prefabs/slurtle.lua#L145-L152) · [初态](../../../raw/current/scripts/stategraphs/SGslurtle.lua#L429-L432) · [初始化](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2920)

## 缩壳、战斗和动作

| 入口 | 门禁与执行 |
|---|---|
| `entershield` / `exitshield` | 事件处理查生命组件与存活。进壳停移动、加 `shell`，图给两型都设置 `SLURTLE_SHELL_ABSORB=0.95`，未按蜗牛龟专属常量分叉。离开 `shield` 时立即撤标签、吸收归零；`shield_end` 是另一个忙碌态，动画队列结束才回空闲。 [事件](../../../raw/current/scripts/stategraphs/SGslurtle.lua#L23-L32) · [缩壳与出壳](../../../raw/current/scripts/stategraphs/SGslurtle.lua#L121-L163) · [常量](../../../raw/current/scripts/tuning.lua#L633-L645) |
| 普通攻击 | 共用 `doattack` 对存活且非忙碌者切攻击；非电击的受击态可例外。入态开攻击，第 9 帧无参 `DoAttack()` 读届时战斗目标并尝试命中。 [入口](../../../raw/current/scripts/stategraphs/commonstates.lua#L351-L363) · [入态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1420-L1444) · [第 9 帧](../../../raw/current/scripts/stategraphs/SGslurtle.lua#L353-L360) · [取目标](../../../raw/current/scripts/components/combat.lua#L1120-L1154) |
| `PICKUP` / `EAT` | 拾取进 `eat_pre`，第 9 帧尝试取物，播完回空闲。已有食物进 `eat_loop`，2 至不足 5 秒后先记 `lastmeal` 再尝试执行吃，动作失败也已记时。受击走本态自己的丢物回空闲回调，直接读取缓冲目标，缓冲消失时没有空值保护。 [映射](../../../raw/current/scripts/stategraphs/SGslurtle.lua#L3-L10) · [拾取](../../../raw/current/scripts/stategraphs/SGslurtle.lua#L166-L185) · [吃与中断](../../../raw/current/scripts/stategraphs/SGslurtle.lua#L188-L212) · [取动作缓冲](../../../raw/current/scripts/entityscript.lua#L1722-L1724) |
| `STEAL` / `PICK` | 共用偷取动画，第 11 帧尝试动作。偷物的缓冲验证要求物品仍被持有且持有者未变。执行另查距物品严格小于 4，并交盗取组件检查库存或容器防偷、尝试攻击和掉物。酸膏在[[reference/mechanisms/ai/slurtlebrain|行为树]]挑选候选时检查，执行不复查。传入已选物品时跳过盗取组件的默认 `nosteal` 筛选。采摘复用动画，执行自己的动作。 [映射](../../../raw/current/scripts/stategraphs/SGslurtle.lua#L3-L10) · [结算帧](../../../raw/current/scripts/stategraphs/SGslurtle.lua#L215-L234) · [缓冲条件](../../../raw/current/scripts/bufferedaction.lua#L39-L46) · [偷物门禁](../../../raw/current/scripts/actions.lua#L812-L829) · [指定物品与防偷](../../../raw/current/scripts/components/thief.lua#L11-L55) · [采摘实现](../../../raw/current/scripts/actions.lua#L1934-L1954) |
| `GOHOME` | 进 `action` 后立即提交。巢有 `childspawner` 时只收登记在外的子代，不匹配则不收，消费走普通的入巢流程。 [动作态](../../../raw/current/scripts/stategraphs/SGslurtle.lua#L104-L118) · [分派](../../../raw/current/scripts/actions.lua#L2957-L2972) · [巢登记门禁](../../../raw/current/scripts/components/childspawner.lua#L701-L715) |

## 死亡与溶解状态

- 普通死亡入态停步、卸碰撞、处理掉落。能留尸时死亡动画用 `death_2`，通用处理在动画完成且仍有留尸标志时继续；符合留尸门禁的读档死亡可以直接进 `corpse`。 [死亡分派](../../../raw/current/scripts/stategraphs/SGslurtle.lua#L34-L45) · [死亡动画选取](../../../raw/current/scripts/stategraphs/SGslurtle.lua#L362-L383) · [普通死亡](../../../raw/current/scripts/stategraphs/commonstates.lua#L1446-L1468) · [留尸时的战利品](../../../raw/current/scripts/entityscript.lua#L2189-L2200) · [留尸出口](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2898)
- 图内另有根据 `sg.mem.dissolving` 处理的溶解分支。前摇入态设置标志并清动作，动画完进循环；循环按每秒 200 的量请求扣血。死亡处理若走溶解分支，第 10 帧才处理掉落，第 3 秒排侵蚀。两种工厂的常规战斗和采食接线未见设置该标志的入口。 [空闲分派](../../../raw/current/scripts/stategraphs/SGslurtle.lua#L54-L69) · [溶解前摇、扣血与死亡](../../../raw/current/scripts/stategraphs/SGslurtle.lua#L238-L312) · [实体装配](../../../raw/current/scripts/prefabs/slurtle.lua#L145-L189)

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
