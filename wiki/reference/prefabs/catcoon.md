---
title: "浣猫（catcoon）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查浣猫接受什么礼物、何时招募或清仇恨、跟随与毛球礼物的关系，以及库存满或雨天怎样回巢藏物。"
aliases: ["catcoon", "浣猫", "成年浣猫", "浣猫怎么招募", "浣猫吐礼物", "浣猫遭雨回家"]
tags: [prefab, creature, ai, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/catcoon.lua", "prefabs/catcoonden.lua", "prefabs/kitcoon.lua", "prefabs/critters.lua", "brains/catcoonbrain.lua", "stategraphs/SGcatcoon.lua", "components/trader.lua", "components/follower.lua", "components/lootdropper.lua", "components/inventory.lua", "components/childspawner.lua", "standardcomponents.lua", "entityscript.lua", "actions.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 浣猫（catcoon）

## 快速判断

- **职责与适用**。能接受玩具、跟随玩家、搜寻地面物品和自行吐礼物的生物。想找入巢后的藏物和树桩寿命，查[[reference/prefabs/catcoonden#出巢归巢与藏物|空心树桩]]。浣猫、节庆[[reference/prefabs/kitcoon|小浣猫]]和领养[[reference/prefabs/critters|浣猫崽]]分别用 `catcoon`、`kitcoon_*` 和 `critter_kitten` 独立注册。[树桩住户](../../../raw/current/scripts/prefabs/catcoonden.lua#L243) · [小浣猫注册](../../../raw/current/scripts/prefabs/kitcoon.lua#L442-L450) · [领养注册](../../../raw/current/scripts/prefabs/critters.lua#L374-L375)
- **优先入口**。送礼后仍未跟随，看[招募与忠诚](#招募与忠诚)。附近有战斗目标仍先吐礼物，查[[reference/mechanisms/ai/catcoonbrain|浣猫行为树]]。攻击帧与礼物落地时点见[[reference/stategraphs/SGcatcoon|浣猫状态图]]。

## 注册与构造

| 注册名 | 工厂与分端 | 差异与证据 |
|---|---|---|
| `catcoon` | `fn` 在共享段创建联网角色、`catcoon` bank 与 `catcoon_build`，加 `smallcreature`、`animal`、`catcoon` 等标签。`SetPristine` 后主模拟装交易、跟随、掉落、状态图和 Brain | `STRINGS.NAMES.CATCOON` 简中「浣猫」。空心树桩在 `childspawner` 配置这个活体注册。节庆小浣猫和领养版 `critter_kitten` 分属各自的工厂。[注册](../../../raw/current/scripts/prefabs/catcoon.lua#L475)、[分端](../../../raw/current/scripts/prefabs/catcoon.lua#L353-L384)、[安装](../../../raw/current/scripts/prefabs/catcoon.lua#L449-L470)、[巢体配置](../../../raw/current/scripts/prefabs/catcoonden.lua#L242-L251)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L343425-L343427) |

- 基础生命 150、攻击伤害 25、起手范围参数 4、攻击间隔 2 秒。普通死亡表含 1 肉和基础概率 0.33 的[[reference/prefabs/coontail|猫尾]]，猫尾概率可受有效击杀者的幸运修正。死亡掉落在状态图进死亡态时结算，处于留尸流程的个体先暂存掉落列表。[常量](../../../raw/current/scripts/tuning.lua#L2974-L2982)、[配置](../../../raw/current/scripts/prefabs/catcoon.lua#L390-L404)、[掉落表](../../../raw/current/scripts/prefabs/catcoon.lua#L72-L76)、[幸运](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)、[共享掉落结算](../../../raw/current/scripts/components/lootdropper.lua#L213-L225)、[尸体模式](../../../raw/current/scripts/entityscript.lua#L2189-L2200)

## 招募与忠诚

1. **礼物判定。** 浣猫愿意接收带 `cattoy`、`catfood` 或 `cattoyairborne` 的物品，配置允许没有 `tradable` 的物品。通常还需通过交易组件的通用能力检查，包括死亡、熟睡、忙碌和拟态物品。接受时，组件先拆分物品堆叠或从旧主人处取出，再尝试给浣猫库存，随后调用接收回调。[标签](../../../raw/current/scripts/prefabs/catcoon.lua#L273-L279)、[交易配置](../../../raw/current/scripts/prefabs/catcoon.lua#L409-L417)、[能力门禁与接收](../../../raw/current/scripts/components/trader.lua#L104-L157)
2. **敌对和招募分支。** 若浣猫此前锁定赠送者，这单清目标并播拾取声。否则赠送者有 `leader` 时进入招募分支，赠送者未参加小游戏才派 `makefriend` 并登记随从。领袖分支随后更新赠礼计时和忠诚，小游戏也会执行这两步。回调最后调用 `item:Remove()`，和地上主动逗玩是两条入口。[接收回调](../../../raw/current/scripts/prefabs/catcoon.lua#L281-L302)、[地上逗玩](../../../raw/current/scripts/actions.lua#L3883-L3910)
3. **忠诚和毛球计时。** 每件礼物的基础忠诚为游戏日的 0.1 倍（48 秒），随从组件按当时领袖倍率调整并受一游戏日上限约束。招募分支还把上次吐毛球时刻设成当前时间，并把下一次有领袖时检查的间隔设为 2–4 秒。到期后需要行为树选中、状态图跑到实际出礼物的时点。[参数](../../../raw/current/scripts/tuning.lua#L19-L20)、[忠诚常量](../../../raw/current/scripts/tuning.lua#L2979-L2982)、[领袖分支](../../../raw/current/scripts/prefabs/catcoon.lua#L288-L299)、[随从时限](../../../raw/current/scripts/components/follower.lua#L365-L388)、[吐球候选](../../../raw/current/scripts/brains/catcoonbrain.lua#L101-L124)、[礼物落地](../../../raw/current/scripts/stategraphs/SGcatcoon.lua#L253-L285)

## 索敌、休息与归巢

- **普通索敌。** 周期性索敌的间隔设为 3 秒，用半径参数 25 查带 `_health` 的候选，排除 `INLIMBO`、`notarget`、`invisible`。同类不同领袖才有机会被选中，两只都无领袖也不走同类主动索敌。其他生物可走怪物／小动物分支，另有带 `cattoyairborne` 的候选分支。受击事件独立尝试把攻击者设为目标，没有原目标时先进入嘶声状态。[主动与保持目标](../../../raw/current/scripts/prefabs/catcoon.lua#L191-L239)、[回调频次](../../../raw/current/scripts/prefabs/catcoon.lua#L393-L401)、[半径](../../../raw/current/scripts/tuning.lua#L2974-L2980)
- **打盹。** 有领袖、战斗目标、玩家接近，或无雨免且世界正在下雨，会挡住宿主的主动打盹测试。入睡还要求不处于 `busy`，且无上次唤醒记录，或距该次唤醒已满当前打盹间隔。通过后设置本次睡长 20–40 秒。唤醒测试看上次入睡时间、睡长与下雨，成功时安排新的打盹间隔 30–120 秒。玩家接近回调可独立唤醒。[睡醒函数](../../../raw/current/scripts/prefabs/catcoon.lua#L241-L263)、[玩家距离与测试设置](../../../raw/current/scripts/prefabs/catcoon.lua#L419-L435)、[睡长和间隔](../../../raw/current/scripts/tuning.lua#L2987-L2990)
- **先藏物，再尝试入巢。** 雨天或库存 4 个普通槽全满时，行为树可在相应优先级提出 `GOHOME`。执行时浣猫通过 `force_onwenthome_message` 先收到自己的 `onwenthome`，从当时的 `homeseeker.home` 找有 `CacheItemsAtHome` 的巢，转移可持久物品。通用动作接着把缓冲目标交给 `childspawner:GoHome`，组件须在普通或应急巢外表找到这只浣猫才接收入巢。藏物事件可能已执行，入巢仍会失败。具体状态时点见[[reference/stategraphs/SGcatcoon#归巢与藏物|归巢与藏物]]。[归巢分支](../../../raw/current/scripts/brains/catcoonbrain.lua#L154-L157)、[库存槽数](../../../raw/current/scripts/prefabs/catcoon.lua#L440-L441)、[接线](../../../raw/current/scripts/prefabs/catcoon.lua#L449-L452)、[藏物回调](../../../raw/current/scripts/prefabs/catcoon.lua#L330-L339)、[库存转移](../../../raw/current/scripts/prefabs/catcoonden.lua#L122-L124)、[转移规则](../../../raw/current/scripts/components/inventory.lua#L120-L153)、[动作次序](../../../raw/current/scripts/actions.lua#L2957-L2972)、[巢外登记](../../../raw/current/scripts/components/childspawner.lua#L668-L714)

## 关联机制导航

| 类型／对象 | 接入与证据 |
|---|---|
| `inspectable`、`health`、`combat`、`lootdropper` | 主模拟安装检查、生命、索敌与战利品组件。[[reference/components/combat]]、[[reference/components/lootdropper]]。[装配](../../../raw/current/scripts/prefabs/catcoon.lua#L388-L404) |
| `follower`、`trader`、`inventory` | 主模拟提供随从忠诚和接受玩具。库存设置 4 个普通槽。[[reference/components/follower]]、[[reference/components/trader]]、[[reference/components/inventory]]。[随从与交易](../../../raw/current/scripts/prefabs/catcoon.lua#L406-L417)、[库存](../../../raw/current/scripts/prefabs/catcoon.lua#L437-L441) |
| `playerprox`、`sleeper` | 主模拟接近玩家唤醒与周期打盹。[[reference/components/sleeper]]。[装配](../../../raw/current/scripts/prefabs/catcoon.lua#L419-L435) |
| `locomotor`、`embarker`、`drownable` | 主模拟配置走速 3 和平台跳跃。`embarker` 的速度给走速加 2。[[reference/components/locomotor]]。[装配](../../../raw/current/scripts/prefabs/catcoon.lua#L437-L447) |
| `burnable`、`propagator`、`freezable`、`hauntable` | 角色燃烧、冰冻与作祟通过 helper 装入。`MakeHauntablePanicAndIgnite` 的作祟回调先调 `sleeper:WakeUp()`，再设恐慌和计时，返回 true，不点燃。[睡眠组件](../../../raw/current/scripts/prefabs/catcoon.lua#L427-L435)、[挂载](../../../raw/current/scripts/prefabs/catcoon.lua#L451-L470)、[燃烧与传播](../../../raw/current/scripts/standardcomponents.lua#L251-L262)、[冰冻](../../../raw/current/scripts/standardcomponents.lua#L344-L350)、[作祟](../../../raw/current/scripts/standardcomponents.lua#L1237-L1260) |
| `homeseeker`、雨免事件、组件复制 | 巢认领时由 `childspawner` 配置 `homeseeker`。雨免获得事件清雨天标志并取消待执行任务，丢失则重新检查是否在下雨，雨天时让任务延后 2–6 秒重新读世界状态。主模拟运行行为与环境回调，共享部分设置联网实体、外观与标签。[认领](../../../raw/current/scripts/components/childspawner.lua#L454-L464)、[雨与任务](../../../raw/current/scripts/prefabs/catcoon.lua#L313-L351)、[接线](../../../raw/current/scripts/prefabs/catcoon.lua#L449-L470)、[共享构造](../../../raw/current/scripts/prefabs/catcoon.lua#L353-L384) |
| `SGcatcoon`、`catcoonbrain`、`cattoy` | 状态图负责吐球、攻击、逗玩及归巢时点，行为树提出动作。玩具端可挂 `cattoy` 回调，示例见[[reference/prefabs/cattoy-mouse|发条鼠玩具]]及[[reference/components/cattoy|猫玩具组件]]。[宿主接线](../../../raw/current/scripts/prefabs/catcoon.lua#L457-L462)、[Brain 入口](../../../raw/current/scripts/brains/catcoonbrain.lua#L142-L168)、[SG 路由](../../../raw/current/scripts/stategraphs/SGcatcoon.lua#L5-L11)、[玩具动作](../../../raw/current/scripts/actions.lua#L3883-L3929) |

## 常见陷阱与限制

- **赠出玩具会销毁礼物，地上逗玩按动作分流。** 玩家赠礼通过接收回调处理。若改造地面玩具，应在[[reference/components/cattoy|猫玩具组件]]中设置被逗玩后的效果。有可拾取属性的普通库存物品也可能在地面动作中进浣猫库存，发条鼠玩具则优先进组件回调。[赠礼](../../../raw/current/scripts/prefabs/catcoon.lua#L281-L302)、[地面动作](../../../raw/current/scripts/actions.lua#L3883-L3910)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。浣猫作祟回调先调 sleeper:WakeUp()，再设恐慌和计时，返回真且不点火。仅静态核对，未实机测试。
- 源码审阅覆盖工厂、简中名、巢归属、招募、索敌、掉落、环境事件和挂载的两个行为模块。
- 未覆盖所有可送礼物或掉落物的注册、地图布点和异常物理环境。
- 游戏运行未执行。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
