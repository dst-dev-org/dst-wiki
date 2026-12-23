---
title: "浣猫状态图（SGcatcoon）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "区分浣猫近身抓挠、远扑和空中目标的出手目标与帧点，查吐礼物、玩具消费及归巢藏物何时发生。"
aliases: ["SGcatcoon", "浣猫攻击帧", "浣猫吐毛球帧", "浣猫逗玩时点", "浣猫回家藏物"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGcatcoon.lua", "stategraphs/commonstates.lua", "prefabs/catcoon.lua", "prefabs/catcoonden.lua", "prefabs/corpses.lua", "prefabs/corpses_defs.lua", "components/cattoy.lua", "components/combat.lua", "components/childspawner.lua", "bufferedaction.lua", "entityscript.lua", "actions.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 浣猫状态图（SGcatcoon）

## 快速判断

- **职责与适用**。主模拟的[[reference/prefabs/catcoon|浣猫]]装 `SGcatcoon`，图内名 `catcoon`，从 `init` 起步。`catcooncorpse` 的数据也为尸体工厂选择同图。活体的威胁、玩具、吐毛球和归巢候选见[[reference/mechanisms/ai/catcoonbrain|浣猫行为树]]。[活体挂载](../../../raw/current/scripts/prefabs/catcoon.lua#L449-L462)、[图定义](../../../raw/current/scripts/stategraphs/SGcatcoon.lua#L581-L584)、[尸体数据](../../../raw/current/scripts/prefabs/corpses_defs.lua#L608-L611)、[尸体挂载](../../../raw/current/scripts/prefabs/corpses.lua#L768-L770)
- **优先入口**。抓挠记事件目标，远扑与战斗空扑在真正尝试出手时读取当前战斗目标。退场前能否吐出礼物、拾取或进巢，分别看下方的状态帧和动作消费者。[分流](../../../raw/current/scripts/stategraphs/SGcatcoon.lua#L25-L39)、[攻击结算目标](../../../raw/current/scripts/components/combat.lua#L1120-L1154)

## 关键流程

### 三条攻击路径

`combat:TryAttack` 能攻击才排入附目标的 `doattack`，已经带 `attack` 标签时也可直接返回真。图接收事件要求存活且非 `busy`。事件目标带 `cattoyairborne` 时优先查它的落地状态，`landing` 或 `landed` 会清战斗目标。其余目标按是否有效且距浣猫严格大于近身阈值 3，选择远扑或普通抓挠。[组件入口](../../../raw/current/scripts/components/combat.lua#L829-L843)、[状态分流](../../../raw/current/scripts/stategraphs/SGcatcoon.lua#L25-L39)、[距离参数](../../../raw/current/scripts/tuning.lua#L2974-L2976)

| 状态 | 执行与目标 | 后续与证据 |
|---|---|---|
| `attack` | 通用攻击态开始冷却并把传入目标记进 `statemem.target`。入态第 16 帧用该目标调用 `DoAttack`。 | 前摇切换当前战斗目标时，已有的非空事件目标仍是本次尝试对象。动作还要过有效性、在场和距离等命中检查。[通用攻击态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1421-L1443)、[帧点](../../../raw/current/scripts/stategraphs/SGcatcoon.lua#L538-L544)、[命中检查](../../../raw/current/scripts/components/combat.lua#L1059-L1098) |
| `pounceattack` | 入态启动冷却。第 6 帧开始前向扑击，若当时的战斗目标是鸟，可掷点派 `threatnear`。第 19 帧调用无参 `DoAttack()`，用当时的战斗目标。 | 第 20 帧清物理速度覆盖。到动作结束按入态设置的嘶声标志分流。鸟受惊是单独的事件，实际受击还取决于出手时能否命中。[入态与帧点](../../../raw/current/scripts/stategraphs/SGcatcoon.lua#L432-L477)、[当前目标与落空](../../../raw/current/scripts/components/combat.lua#L1120-L1154) |
| `pounceplay` | 战斗事件的空中候选进此状态，启动冷却并存入态目标。第 31 帧先查入态目标非空且带 `balloon` 或 `bird`，随机值严格小于 0.5 时直接尝试出手，并置 `hiss`。首支以引用和标签为入态对象门禁。未进首支才检查入态目标有效、另掷随机值不大于 0.375、到该目标的平方距离不大于 3。满足才尝试出手。 | 随机与距离判断使用入态的 `inst.target`，两支都用无参 `DoAttack()` 对执行时的当前战斗目标尝试命中。第 39 帧清物理速度覆盖，动画完成清 `inst.target`，按嘶声标志退场。[战斗空扑](../../../raw/current/scripts/stategraphs/SGcatcoon.lua#L483-L529)、[掷值基数](../../../raw/current/scripts/tuning.lua#L2996)、[攻击结算](../../../raw/current/scripts/components/combat.lua#L1120-L1154) |

### 玩具动作与毛球产物

| 动作 | 状态与执行点 | 结果与证据 |
|---|---|---|
| `CATPLAYGROUND` | 进入 `pawgroundaction`，第 22 帧执行缓冲动作。赠礼回调直接进的 `pawground` 只是做动作反馈。 | 地面动作按顺序处理 `cattoy:Play(doer, false)`、戳破、符合门禁的攻击、拾取／偷饵、或激活。`cattoy` 回调返回假时仍占该分支，拾取等后续分支不会运行。进入动作函数后，只要有行动者，函数就返回成功。[映射](../../../raw/current/scripts/stategraphs/SGcatcoon.lua#L5-L11)、[赠礼回调](../../../raw/current/scripts/prefabs/catcoon.lua#L288-L302)、[普通反馈与动作](../../../raw/current/scripts/stategraphs/SGcatcoon.lua#L313-L369)、[分派](../../../raw/current/scripts/actions.lua#L3883-L3910)、[玩具回调](../../../raw/current/scripts/components/cattoy.lua#L22-L27) |
| `CATPLAYAIR` | 进入 `pounceplayaction`。第 26 帧前扑，第 31 帧执行缓冲动作。 | 动作没有地面拾取分支，玩具回调的第二参数为真。进入动作函数且有行动者与目标时，即使玩具回调返回假，动作仍更新 `last_play_air_time` 并返回成功。候选摘标签先于动作执行，见[[reference/mechanisms/ai/catcoonbrain#逗玩候选会先改目标标签|玩具候选规则]]。战斗事件的 `pounceplay` 另走战斗组件。[空中玩具状态](../../../raw/current/scripts/stategraphs/SGcatcoon.lua#L373-L405)、[动作分派](../../../raw/current/scripts/actions.lua#L3912-L3929) |
| `HAIRBALL` | 先进入 `hairball_hack`，首次干呕结束时 25% 直接进吐球。否则循环时增加次数，当时有领袖的上限为 7、无领袖为 9，或每圈按 `0.8 / 次数` 提前结束。 | `hairball` 第 46 帧按此时有无领袖与干呕次数选表后生成，超出当前表的层数取表尾。产物成功生成才重置 `last_hairball_time`，活动开启还额外放出装一个幸运黄金的红包。随后才尝试缓冲动作，`HAIRBALL` 动作函数本身只按 `catcoon` 注册返回成功。[干呕循环](../../../raw/current/scripts/stategraphs/SGcatcoon.lua#L166-L229)、[两个表](../../../raw/current/scripts/prefabs/catcoon.lua#L78-L188)、[选表](../../../raw/current/scripts/prefabs/catcoon.lua#L265-L271)、[第 46 帧](../../../raw/current/scripts/stategraphs/SGcatcoon.lua#L253-L286)、[动作函数](../../../raw/current/scripts/actions.lua#L3877-L3881) |

吐球的后续动画在进 `hairball` 时掷 75%。若该后续启用且执行到第 140 帧，产物仍有效、平方距离不大于 3 且没有进入 `INLIMBO` 时，会掷 `CATCOON_PICKUP_ITEM_CHANCE / 3`。通过则调用 `Remove()`，直接移除产物。拾取声音可能在第 118 帧响起，实际移除门禁在之后。[后续标记](../../../raw/current/scripts/stategraphs/SGcatcoon.lua#L234-L245)、[声音与检查](../../../raw/current/scripts/stategraphs/SGcatcoon.lua#L287-L307)、[概率常量](../../../raw/current/scripts/tuning.lua#L2995-L2997)

### 归巢与藏物

- `GOHOME` 路由按当时 `inst.raining`。普通 `gohome` 第 37 帧尝试缓冲动作，雨天 `gohome_raining` 等 `animqueueover` 再执行。缓冲动作无效会先在 `Do` 返回，实际动作代码尚未运行。[路由](../../../raw/current/scripts/stategraphs/SGcatcoon.lua#L5-L11)、[雨天与普通回巢](../../../raw/current/scripts/stategraphs/SGcatcoon.lua#L118-L163)、[缓冲有效性](../../../raw/current/scripts/bufferedaction.lua#L22-L46)
- `GOHOME` 执行先给浣猫发自己的 `onwenthome`，由当前住处的缓存函数转移物品，再调用动作目标所属的巢穴组件。普通空心树桩用 `childspawner`，只有匹配巢外登记才将个体移除并记回巢内数量。若房屋目标仍有效且三个接收组件都缺失，通用后备会给目标发事件、移除行动者并报成功。[标志与监听](../../../raw/current/scripts/prefabs/catcoon.lua#L449-L452)、[宿主缓存回调](../../../raw/current/scripts/prefabs/catcoon.lua#L330-L335)、[巢库存转移](../../../raw/current/scripts/prefabs/catcoonden.lua#L122-L124)、[动作分派](../../../raw/current/scripts/actions.lua#L2957-L2972)、[收纳](../../../raw/current/scripts/components/childspawner.lua#L668-L714)

### 死亡与留尸

通用死亡态停移动、播死亡动画、移除碰撞后调用 `DropDeathLoot`。健康处于留尸模式时暂存掉落，否则在当前位置结算。浣猫为通用死亡态提供死亡动画声和尸体处理选项。[接线](../../../raw/current/scripts/stategraphs/SGcatcoon.lua#L546-L555)、[死亡态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1446-L1468)、[掉落保存与释放](../../../raw/current/scripts/entityscript.lua#L2189-L2200)

## 常见陷阱与限制

- **定制的攻击事件需要目标。** `doattack` 的第一个分流先对 `data.target` 调用 `HasTag`。只推空事件进入通常的攻击门禁时会在此触发错误，原版 `TryAttack` 送入附目标的数据。[事件分流](../../../raw/current/scripts/stategraphs/SGcatcoon.lua#L25-L39)、[原版调用](../../../raw/current/scripts/components/combat.lua#L829-L843)

## 验证记录

- 源码审阅覆盖实际挂载、三类攻击取目标、地空动作、毛球产物、归巢及死亡链。
- 未核异常动画打断中的物理表现、专用服务器上的镜头方向实现及尸体后续交互。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
