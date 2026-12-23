---
title: "小浣猫状态图（SGkitcoon）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查小浣猫的发现、亲昵与首次红包时机，及玩伴互邀、空中和地面逗玩执行的差异。"
aliases: ["SGkitcoon", "小浣猫状态图", "小浣猫红包何时掉", "小浣猫逗玩执行帧"]
tags: [state-machine, event, actions]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGkitcoon.lua", "stategraphs/SGcritter_kitten.lua", "prefabs/kitcoon.lua", "components/hideandseekhider.lua", "stategraph.lua", "entityscript.lua", "stategraphs/commonstates.lua", "brains/kitcoonbrain.lua", "actions.lua", "components/cattoy.lua", "prefabs/kitcoondecor.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 小浣猫状态图（SGkitcoon）

## 快速判断

- **实际加载名。** [[reference/prefabs/kitcoon|九种小浣猫]]在主模拟装 `SGkitcoon`。其 Lua 返回的图内部名为 `SGcritter_kitten`，与岩石巢穴宠物的模块名相同，但两者来自不同 Lua 模块。按宿主 `SetStateGraph` 的加载名定位。[安装](../../../raw/current/scripts/prefabs/kitcoon.lua#L291-L306) · [本图返回](../../../raw/current/scripts/stategraphs/SGkitcoon.lua#L373) · [领养宠物图返回](../../../raw/current/scripts/stategraphs/SGcritter_kitten.lua#L105)
- **动作边界。** 本图动作表只给 `CATPLAYGROUND`、`CATPLAYAIR` 接状态。实际亲昵从抚摸回调或找到后切入；Brain 的缓冲 `NUZZLE` 仍走自己的提交与失败路径。[动作表](../../../raw/current/scripts/stategraphs/SGkitcoon.lua#L11-L18) · [抚摸](../../../raw/current/scripts/prefabs/kitcoon.lua#L129-L145) · [找到后亲昵](../../../raw/current/scripts/stategraphs/SGkitcoon.lua#L123-L148)
- **职责分工。** 藏进去的时点由藏匿组件计时，图的 `endofhiding_jump` 负责预演。选玩伴与玩具先查 [[reference/mechanisms/ai/kitcoonbrain|小浣猫行为树]]，这张图给出提交后的动作和副作用。[藏匿计时](../../../raw/current/scripts/components/hideandseekhider.lua#L37-L64) · [开始前摇](../../../raw/current/scripts/prefabs/kitcoon.lua#L99-L118) · [演出完成](../../../raw/current/scripts/stategraphs/SGkitcoon.lua#L241-L261)

## 关键流程

| 入口／状态 | 执行与副作用 |
|---|---|
| `found`／`evicted` | 合格发现者传给 `found`，保存为本次的 finder。第 3 帧播叫声，动画完后把 finder 带进 `nuzzle`。驱出用相同的 `jump_out` 表现，设置 12 帧超时或动画完成回 idle。[发现回调](../../../raw/current/scripts/prefabs/kitcoon.lua#L69-L97) · [两个状态](../../../raw/current/scripts/stategraphs/SGkitcoon.lua#L123-L178) |
| `nuzzle` | 入态先尝试执行已在缓冲槽的动作，再排入下一段玩耍冷却。查显式 finder，否则取现领袖并朝向。活动 `YOT_CATCOON` 开启且有目标才检查并清掉 `_first_nuzzle`。若原标记为真，生成四个幸运金块包进一个红包，删除临时金块并把红包抛向目标。发红包在入态，声音在第 12 帧，动画完成才回 idle。[入态结算](../../../raw/current/scripts/stategraphs/SGkitcoon.lua#L70-L104) · [声效及完成](../../../raw/current/scripts/stategraphs/SGkitcoon.lua#L106-L117) · [初始与存档的标记](../../../raw/current/scripts/prefabs/kitcoon.lua#L189-L195) · [初始配置](../../../raw/current/scripts/prefabs/kitcoon.lua#L250-L257) |
| 玩伴邀约 | 接收 `critterplaywithme` 或 `kitcoonplaywithme` 时查对方有效、自身没有实体 `busy` 标签且不在图的 `playful` 状态，再随机选四种表情之一。主动 `start_playwithplaymate` 先查目标 SG 的 `playful` 状态，自己切入成功后才回邀。玩乐状态进入时更新冷却、可朝当时仍有效目标，结束恢复动画倍率。[发起和接收](../../../raw/current/scripts/stategraphs/SGkitcoon.lua#L4-L31) · [表情生命周期](../../../raw/current/scripts/stategraphs/SGkitcoon.lua#L282-L316) |
| `CATPLAYGROUND` | 路由到地面逗玩状态，第 39 帧尝试执行缓冲动作，动画结束回 idle。[动作表](../../../raw/current/scripts/stategraphs/SGkitcoon.lua#L11-L18) · [地面状态](../../../raw/current/scripts/stategraphs/SGkitcoon.lua#L182-L202) |
| `CATPLAYAIR` | 目标为空或目标 SG 带 `landing`／`landed` 状态标签时，使用地面演出。正常空中演出第 24 帧加速度覆盖，第 28 帧尝试执行动作，第 39 帧清速度，离开时也清速度并恢复地面速度倍率。切成地面演出时仍保留原缓冲动作种类，`CATPLAYAIR` 的执行器仍把 `true` 传给玩具组件。[路由](../../../raw/current/scripts/stategraphs/SGkitcoon.lua#L11-L18) · [空中时序与清理](../../../raw/current/scripts/stategraphs/SGkitcoon.lua#L204-L238) · [缓冲动作执行](../../../raw/current/scripts/entityscript.lua#L1687-L1711) · [空中执行器](../../../raw/current/scripts/actions.lua#L3912-L3930) |

## 常见陷阱与限制

- **表情和游戏结算分开。** 玩具动作提交后，会再检查目标的玩具、戳破、战斗、拾取或激活等消费分支。小浣猫没有工厂战斗和库存接线，不能套用成年浣猫的战斗和拾取分支。通用动作成功返回也可能没有触发玩具自己的回调。[小浣猫挂载](../../../raw/current/scripts/prefabs/kitcoon.lua#L259-L306) · [地面动作结算](../../../raw/current/scripts/actions.lua#L3883-L3910) · [空中动作结算](../../../raw/current/scripts/actions.lua#L3912-L3930) · [玩具消费者](../../../raw/current/scripts/components/cattoy.lua#L22-L27)
- **按动作映射解释自发亲昵。** Brain 能选择标准的、非 instant 的 `ACTIONS.NUZZLE`，但本图动作表没有为它注册状态。按正常缓冲链到图时会失败清除。`nuzzle` 在抚摸或发现分支直接进入时仍按前述入态规则执行。[候选](../../../raw/current/scripts/brains/kitcoonbrain.lua#L51-L63) · [动作声明](../../../raw/current/scripts/actions.lua#L503) · [默认非 instant](../../../raw/current/scripts/actions.lua#L294-L309) · [动作表](../../../raw/current/scripts/stategraphs/SGkitcoon.lua#L11-L18) · [查表](../../../raw/current/scripts/stategraph.lua#L430-L458) · [失败分支](../../../raw/current/scripts/entityscript.lua#L1668-L1685)

## 验证记录

- 源码审阅：2026-11-22，Steam build 26474873。核对加载名、发现与驱出、首次红包、玩伴表情和两种逗玩执行。
- 未覆盖：客户端动画帧率、红包实际物理落点和每套音画资源。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
