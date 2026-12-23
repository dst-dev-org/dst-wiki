---
title: "秃鹫状态图（SGbuzzard）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查秃鹫滑降扑杀、啄食和飞离的执行点，以及水晶冠秃鹫喷火、啃尸和变异退场。"
aliases: ["SGbuzzard", "秃鹫状态图", "水晶冠秃鹫喷火", "秃鹫啃尸帧"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGbuzzard.lua", "stategraphs/commonstates.lua", "prefabs/buzzard.lua", "prefabs/buzzardspawner.lua", "prefabs/corpses.lua", "prefabs/corpses_defs.lua", "tuning.lua", "entityscript.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 秃鹫状态图（SGbuzzard）

## 快速判断

[[reference/prefabs/buzzard|秃鹫与水晶冠秃鹫]]共用 `SGbuzzard`，图内部名 `buzzard`。初始 `init` 按是否尸体进入 `corpse_idle` 或 `idle`。`buzzardcorpse` 也挂同图。 [普通挂载](../../../raw/current/scripts/prefabs/buzzard.lua#L148-L156) · [变异挂载](../../../raw/current/scripts/prefabs/buzzard.lua#L507-L509) · [尸体定义](../../../raw/current/scripts/prefabs/corpses_defs.lua#L289-L298) · [初始化](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2920) · [图返回](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L1231-L1236)

## 滑降、啄食、近战与飞离

| 入口 | 执行时点 |
|---|---|
| 滑降 `glide` | 降到高度不超过 0.1 或实体已休眠时压回地面。带保存目标会转 `kill`，但该态只缓存带 `prey` 的目标。第 15 帧检查目标有效再朝向，第 27 帧还需目标有效、近于攻击距离且可攻击，才调用 `health:Kill()`。普通生成点追食选中猎物时可写入滑降目标。 [追食写入](../../../raw/current/scripts/prefabs/buzzardspawner.lua#L96-L117) · [滑降](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L325-L367) · [扑杀](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L371-L403) |
| `EAT` | `eat` 播放啄食，每次 `animover` 仅在随机值小于 0.3 时尝试提交当前缓冲动作，随后回空闲、请求行为树更新。 [映射](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L5-L10) · [啄食](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L407-L426) |
| `doattack` | 存活且不忙，或虽忙但处于允许的受击状态时分派。普通攻击选定有效且位于命中范围内的目标才入态，入态保存目标并开启战斗攻击，第 13 帧以保存目标调用 `DoAttack`，第 20 帧撤攻击标签。 [事件](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L146-L154) · [选择攻击](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L29-L41) · [近战](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L504-L531) |
| `GOHOME` 或 `flyaway` 事件 | `GOHOME` 的动作映射检查存活，`flyaway` 事件还要求不忙。起飞若卡住先转挣扎。顺利飞行到 2 秒时，变异体有迁徙管理器就迁徙，有家园组件的走家园生成器，否则移除。 [动作](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L5-L10) · [事件](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L156-L160) · [飞离节点](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L430-L470) · [两秒分派](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L90-L102) |

## 水晶冠秃鹫喷火与吃尸

- 喷火要求工厂开启 `canflamethrower`、喷火计时已过。半径 10 内有带 `buzzard` 与 `gestaltmutant`、不带 `NOCLICK` 的秃鹫，若其当前战斗目标等于本次分派目标且正处在 `flamethrower_pre`，就挡下本次喷火。两边目标引用均为空时也可相等。喷火前摇允许空目标。入态若目标有效才记录，且当它也是当前战斗目标时才调用 `StartAttack`。前摇跟随有效目标朝向，提前离态会恢复地面物理和基础伤害。 [喷火门禁](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L13-L41) · [前摇与离态](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L574-L637)
- 入 `flamethrower_loop` 才重置 7 至不足 9 秒冷却。循环第 4 至 28 帧每隔 3 帧生成或延展火焰，第 30 帧进入收尾，共用已命中表，收尾第 2 帧再处理一次火焰。火焰单独配置普通和位面伤害，查[[reference/prefabs/warg_mutated_breath_fx|地面火焰与灼烬]]。循环提前退出还原地面物理与基础伤害，收尾离态清速度覆盖与声音。 [冷却回调](../../../raw/current/scripts/prefabs/buzzard.lua#L252-L255) · [调参](../../../raw/current/scripts/tuning.lua#L8902-L8903) · [喷火循环](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L641-L677) · [打断清理](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L704-L714) · [收尾](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L718-L760) · [火焰调用](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L49-L80)
- `corpse_eat` 仅在存活、不忙且未在吃尸时进前摇。前摇后每次进入 `corpse_eat_loop` 时，都重查尸体有效，且距离严格小于命中范围加该尸体的物理半径。没有正在变异或复苏计时的 `WillMutate` 时，熄灭燃烧、发送一次 `chomped` 并给量 1.5。支持非月灵变异且肉损耗等级达到 2 时，另安排 0.5 至不足 0.6 秒的复苏变异计时。循环动画播完，仍占有且尸体继续合格才再入循环。 [进态门禁](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L187-L193) · [前摇与啃咬](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L764-L825) · [变异判定](../../../raw/current/scripts/prefabs/corpses.lua#L388-L394) · [继续与清声音](../../../raw/current/scripts/stategraphs/SGbuzzard.lua#L830-L849) · [严格距离](../../../raw/current/scripts/entityscript.lua#L1439-L1441)

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
