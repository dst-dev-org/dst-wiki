---
title: 大小沃比状态图
created: 2026-11-22
updated: 2026-12-20
type: stategraph
summary: 查两种沃比的变形动画何时更新饥饿 HUD 与替换实体，以及拾取、交还、采集、存物和扑击怎样结算。
aliases: [SGwobybig, SGwobysmall, 沃比状态图, 沃比变形动画, 沃比扑击]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/wobybig.lua, prefabs/wobysmall.lua, stategraphs/SGwobybig.lua, stategraphs/SGwobysmall.lua, actions.lua, entityscript.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 大小沃比状态图

## 快速判断

- 主模拟的小沃比挂 `SGwobysmall`，大沃比挂 `SGwobybig`。两个图都从 `idle` 初始化；各自监听 `transform`，转入同名忙碌状态。[小挂载](../../../raw/current/scripts/prefabs/wobysmall.lua#L794-L797)、[大挂载](../../../raw/current/scripts/prefabs/wobybig.lua#L1021-L1031)、[小图入口](../../../raw/current/scripts/stategraphs/SGwobysmall.lua#L586)、[大图入口](../../../raw/current/scripts/stategraphs/SGwobybig.lua#L1274)、[小图事件](../../../raw/current/scripts/stategraphs/SGwobysmall.lua#L28-L32)、[大图事件](../../../raw/current/scripts/stategraphs/SGwobybig.lua#L29-L33)
- 变形先在动画中改饥饿 HUD 的形态标志，动画结束后才调用实体替换。查触发、骑手下马和库存交接见 [[reference/prefabs/woby|沃比形态本体]]。查行动优先级见 [[reference/mechanisms/ai/wobybigbrain|大小沃比行为树]]。[小形态](../../../raw/current/scripts/stategraphs/SGwobysmall.lua#L80-L97)、[大形态](../../../raw/current/scripts/stategraphs/SGwobybig.lua#L299-L321)
- 两图都执行拾取、交还、采集和存物。大形态单独把砍树、开矿接到 `bash_jump`，由扑击窗口内的判定推进。[小动作表](../../../raw/current/scripts/stategraphs/SGwobysmall.lua#L5-L13)、[大动作表](../../../raw/current/scripts/stategraphs/SGwobybig.lua#L7-L17)、[扑击判定](../../../raw/current/scripts/stategraphs/SGwobybig.lua#L731-L777)

## 关键流程

### 变形事件与动画

| 状态图 | 入态和关键帧 | 播完和离开 |
|---|---|---|
| 小沃比 | 停止移动，应用大形态外观覆盖，播放 `transform_small_to_big` 并加 `transforming` 标签。第 40 帧若有饥饿 classified，将 BIG 位设为真。[入态与形态位](../../../raw/current/scripts/stategraphs/SGwobysmall.lua#L62-L88) | `animover` 且动画完成时调用 `FinishTransformation`。若执行离态回调，仍挂着的 classified 恢复小形态位，并移除 `transforming` 标签。[播完与离态](../../../raw/current/scripts/stategraphs/SGwobysmall.lua#L90-L105) |
| 大沃比 | 停止移动，应用小形态外观覆盖，播放 `transform_big_to_small` 并加 `transforming` 标签。第 59 帧若有 classified 就清 BIG 位，并扣除基础 5 点饥饿，耐力技能对这笔扣除应用倍率。[入态与扣除](../../../raw/current/scripts/stategraphs/SGwobybig.lua#L279-L310)、[基础消耗](../../../raw/current/scripts/tuning.lua#L4969-L4971) | 播完同样调用 `FinishTransformation`。若执行离态回调，则恢复持久化、点击、可骑状态和大形态影子，清 `transforming` 标记及标签，仍挂着的 classified 恢复大形态位。[播完与离态](../../../raw/current/scripts/stategraphs/SGwobybig.lua#L314-L334) |

大沃比在仍被骑乘时先发起甩落。骑手切换监听把 `transform` 事件延后到零延时任务；收到事件后状态图才进入动画。[甩落分支](../../../raw/current/scripts/prefabs/wobybig.lua#L284-L304)、[骑手回调](../../../raw/current/scripts/prefabs/wobybig.lua#L441-L458)、[事件消费](../../../raw/current/scripts/stategraphs/SGwobybig.lua#L29-L33)

### 拾取、采集与存物

| 动作 | 动画与结算 |
|---|---|
| `WOBY_PICKUP` | 进入 `pickup` 后面向并扑向物品。小图从动画第 6 帧起播，计时 `(21-6)*FRAMES` 后检查当前动作目标；大图从第 4 帧起播，计时 `(19-4)*FRAMES`，还核对仍是入态记录的动作。两边都要有效目标且距离不超过 0.75 才调用 `PerformBufferedAction`。动作随后检查可拾取和容器，拒绝重物等目标。[小图位移和结算](../../../raw/current/scripts/stategraphs/SGwobysmall.lua#L123-L189)、[大图位移和结算](../../../raw/current/scripts/stategraphs/SGwobybig.lua#L512-L583)、[拾取动作](../../../raw/current/scripts/actions.lua#L6272-L6310) |
| `GIVEALLTOPLAYER` | 进入 `give`，小图第 10 帧、大图第 7 帧调用缓冲动作；离态只清仍与入态记录相同的动作。[小图](../../../raw/current/scripts/stategraphs/SGwobysmall.lua#L270-L304)、[大图](../../../raw/current/scripts/stategraphs/SGwobybig.lua#L605-L639) |
| `WOBY_PICK`、`STORE` | 进 `dolongaction`，默认 1.5 秒，目标有容器时尝试打开它。超时调用缓冲动作，离态时关闭尚有效的已记录容器。收到主人的 `playernewstate` 时，若缓冲动作仍与入态一致、目标的 `pickable` 仍可采，就提前结束循环并清动作。采集动作按一次产物生成并抛出物品。[小图默认值](../../../raw/current/scripts/stategraphs/SGwobysmall.lua#L7-L13)、[大图默认值](../../../raw/current/scripts/stategraphs/SGwobybig.lua#L9-L17)、[小图长动作](../../../raw/current/scripts/stategraphs/SGwobysmall.lua#L306-L377)、[大图长动作](../../../raw/current/scripts/stategraphs/SGwobybig.lua#L641-L712)、[采集动作](../../../raw/current/scripts/actions.lua#L6312-L6344) |

### 大形态协作扑击

`bash_jump` 第 7 帧开始推进并加 `jumping`，第 9 帧打开碰撞判定，第 13 帧关闭。窗口里要求保存的目标仍有效、距离严格小于 `2 + 目标物理半径`、目标可工作且类型为砍树或开矿。若记有缓冲动作，就调用 `PerformBufferedAction`，其返回值不影响随后进入 `bash_collide`。以显式目标入态而没有记录缓冲动作时，先直接调用 `WorkedBy(inst, 1)`，再转碰撞态。[扑击与距离](../../../raw/current/scripts/stategraphs/SGwobybig.lua#L714-L777)、[严格距离判定](../../../raw/current/scripts/entityscript.lua#L1439-L1441)

若仍在扑击态且动画播完，就标记跳跃交给 `bash_miss` 后再切换。离态时若未设置这个标记，就清速度覆盖并停止物理移动。离态只会清仍与入态记录相同的缓冲动作。[扑空与离态清理](../../../raw/current/scripts/stategraphs/SGwobybig.lua#L779-L797)

## 常见陷阱与限制

- 小转大第 40 帧及大转小第 59 帧表示 HUD 改形态。定位换实体回调要看之后的 `animover`，排查背包掉到地上再查本体的交接。[小形态 HUD 和完成点](../../../raw/current/scripts/stategraphs/SGwobysmall.lua#L80-L105)、[大形态 HUD 和完成点](../../../raw/current/scripts/stategraphs/SGwobybig.lua#L299-L334)
- 小图的拾取成功过渡依据 `missed`，而拾取动作中的 `GiveItem` 返回值也没有被用来决定动作返回值。查看物品结果时核对实际容器。[小图拾取结果](../../../raw/current/scripts/stategraphs/SGwobysmall.lua#L170-L198)、[拾取动作的返回](../../../raw/current/scripts/actions.lua#L6303-L6310)

## 验证记录

- 2026-11-22，Steam build 26474873。静态核对两套挂载、变形时序、拾取及交还帧、长动作和扑击门禁。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
- 返回 [[index/reference/stategraphs/index|状态图索引]]。
