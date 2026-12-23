---
title: 高脚鸟、小鸟与小高脚鸟
created: 2026-11-22
updated: 2026-12-20
type: prefab
summary: 查小鸟如何认领袖和长大、小高脚鸟何时啄主人或离队，以及高脚鸟怎样护巢、建巢和补蛋。
aliases: [smallbird, teenbird, tallbird, 小鸟, 小高脚鸟, 高脚鸟, 高脚鸟幼鸟, 高脚鸟成长, 高脚鸟喂养, 高脚鸟偷蛋, 高脚鸟建巢]
tags: [prefab, creature]
dst_build: "steam-buildid:27519578"
sources: [prefabs/smallbird.lua, prefabs/tallbird.lua, prefabs/tallbirdnest.lua, prefabs/tallbirdegg.lua, brains/tallbirdbrain.lua, stategraphs/SGsmallbird.lua, stategraphs/SGtallbird.lua, components/growable.lua, components/trader.lua, components/eater.lua, components/hunger.lua, components/follower.lua, components/childspawner.lua, components/pickable.lua, components/homeseeker.lua, components/combat.lua, simutil.lua, actions.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 高脚鸟、小鸟与小高脚鸟

## 快速判断

- 三种地面生物分两厂注册。蛋破壳后是小鸟；原版成长阶段分别配置 10 与 18 天，到点进成长动画，播完才换实体。[出雏](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L24-L47)、[成长阶段](../../../raw/current/scripts/prefabs/smallbird.lua#L374-L378)、[青年阶段](../../../raw/current/scripts/prefabs/smallbird.lua#L435-L439)、[时长](../../../raw/current/scripts/tuning.lua#L1223-L1248)
- 喂养用小鸟与小高脚鸟的交易、饥饿和领袖回调。小鸟升为小高脚鸟会接原领袖，成年后改用巢的归属，当前成鸟工厂装有 `leader`。[共同装配](../../../raw/current/scripts/prefabs/smallbird.lua#L326-L357)、[实体替换](../../../raw/current/scripts/prefabs/smallbird.lua#L205-L240)、[成鸟装配](../../../raw/current/scripts/prefabs/tallbird.lua#L222-L247)
- 蛋的保温、烹饪以及巢自身生成下一只成鸟见[[reference/prefabs/tallbird-egg|高脚鸟蛋与巢]]。选动作看[[reference/mechanisms/ai/tallbirdbrain|行为树]]，成长、攻击和补蛋的执行点看[[reference/stategraphs/SGtallbird|状态图]]。

## 注册与构造

| 注册 | 主模拟接线 | 基础生命、食性与常规掉落 |
|---|---|---|
| `smallbird` 小鸟 | `SGsmallbird`、`smallbirdbrain`；有饥饿、跟随与交易。常规孵化的小鸟带 `companion`，春季巢生小鸟的同一实体会去掉该标签。 [通用构造](../../../raw/current/scripts/prefabs/smallbird.lua#L277-L359)、[小鸟构造](../../../raw/current/scripts/prefabs/smallbird.lua#L380-L429)、[春季变体](../../../raw/current/scripts/prefabs/smallbird.lua#L26-L45) | 50 生命、20 饥饿；食性 `BERRIES_AND_SEEDS`，掉 1 小肉。 [数值](../../../raw/current/scripts/tuning.lua#L1241-L1248)、[掉落、食性](../../../raw/current/scripts/prefabs/smallbird.lua#L407-L422)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L352470-L352472) |
| `teenbird` 小高脚鸟 | `SGtallbird`、`smallbirdbrain`；同样安装饥饿、跟随与交易，另加索敌、新目标换啄击参数及饥饿掉血离队回调。 [通用动作](../../../raw/current/scripts/prefabs/smallbird.lua#L314-L357)、[青年构造](../../../raw/current/scripts/prefabs/smallbird.lua#L441-L495) | 600 生命、60 饥饿，食性 `OMNI`，掉 1 肉。 [数值](../../../raw/current/scripts/tuning.lua#L1223-L1232)、[掉落、食性](../../../raw/current/scripts/prefabs/smallbird.lua#L473-L490)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L353075-L353077) |
| `tallbird` 高脚鸟 | `SGtallbird`、`tallbirdbrain`；有已知位置、领袖、食性及睡眠组件。巢接管鸟时补挂 `homeseeker` 与归属引用。 [成鸟构造](../../../raw/current/scripts/prefabs/tallbird.lua#L185-L252)、[归属接线](../../../raw/current/scripts/components/childspawner.lua#L450-L475) | 800 生命，食性 `OMNI`；掉 2 肉。 [数值](../../../raw/current/scripts/tuning.lua#L1215-L1221)、[掉落定义](../../../raw/current/scripts/prefabs/tallbird.lua#L9-L17)、[构造消费](../../../raw/current/scripts/prefabs/tallbird.lua#L195-L229)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L353035-L353037) |

两厂先配联网实体、外观和标签，到 `SetPristine` 后分端。小鸟厂同时返回 `smallbird` 与 `teenbird`，成鸟厂返回 `tallbird`。[共同分端](../../../raw/current/scripts/prefabs/smallbird.lua#L282-L314)、[小鸟厂注册](../../../raw/current/scripts/prefabs/smallbird.lua#L501-L502)、[成鸟分端](../../../raw/current/scripts/prefabs/tallbird.lua#L159-L198)、[成鸟厂注册](../../../raw/current/scripts/prefabs/tallbird.lua#L257)

## 跟随、喂养与长大

1. **接近小鸟。** 蛋孵出小鸟时切到 `hatch`，`idle` 才开始周期检测领袖。有有效的预置领袖就尝试加入其 `leader`。普通伴侣无预置领袖时选严格小于 10 单位内最近的可见活玩家，候选有 `leader` 才登记；这条路径无需喂食。春季巢在成鸟已实体休眠时生成小鸟，否则标记成鸟下一次 `entitysleep` 生成；新鸟移到该成鸟位置、预置其为领袖、关饥饿伤害并撤 `companion`。春季幼鸟在预置领袖缺失时保持孤儿，存读保留春季标记并恢复这两项变化。 [孵化](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L24-L34)、[轮询](../../../raw/current/scripts/stategraphs/SGsmallbird.lua#L36-L89)、[认领袖](../../../raw/current/scripts/prefabs/smallbird.lua#L110-L132)、[玩家距离与可见](../../../raw/current/scripts/simutil.lua#L64-L81)、[巢的请求](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L111-L137)、[成鸟休眠](../../../raw/current/scripts/prefabs/tallbird.lua#L146-L157)、[春季设置与存读](../../../raw/current/scripts/prefabs/smallbird.lua#L26-L46)
2. **喂食与离队。** 两种小鸟愿意接受 `CanEat` 的食物须当前饥饿比例严格小于 90%，提交还经交易组件的存活、睡眠及忙态门禁。接食成功路径会唤醒，先清指向给食者的战斗目标，再调用 `eater:Eat`。真正吃下后，普通食物效果外，小鸟加一个生命上限的回血量，小高脚鸟另加 33% 生命上限并清当前战斗目标。后者在 `hunger` 原因的掉血使当前生命百分比低于 50% 且有领袖时先清针对领袖的战斗目标，再解除跟随。 [喂食与回血](../../../raw/current/scripts/prefabs/smallbird.lua#L69-L103)、[交易提交](../../../raw/current/scripts/components/trader.lua#L104-L153)、[吃下与回调](../../../raw/current/scripts/components/eater.lua#L244-L275)、[饥饿伤害](../../../raw/current/scripts/components/hunger.lua#L146-L162)、[离队](../../../raw/current/scripts/prefabs/smallbird.lua#L265-L275)
3. **成长。** 两段 `growable` 到点调用 `growup`，分别在动画完成时生成下一段，移到旧实体现址后移除旧实体。小鸟换小高脚鸟只显式交接当前领袖，春季标记、血量和饥饿值没有随替换函数转移。小高脚鸟换成鸟连领袖也不交接，成鸟暂禁攻击 6 到不足 10 秒。离屏会撤生长任务并在唤醒时回算；若存档已有新阶段，`Load` 的 `SetStage` 会再走该阶段回调。 [换实体](../../../raw/current/scripts/prefabs/smallbird.lua#L205-L240)、[领袖登记](../../../raw/current/scripts/components/follower.lua#L316-L349)、[幼鸟播完](../../../raw/current/scripts/stategraphs/SGsmallbird.lua#L188-L208)、[青年播完](../../../raw/current/scripts/stategraphs/SGtallbird.lua#L367-L385)、[成鸟禁攻击](../../../raw/current/scripts/components/combat.lua#L174-L184)、[阶段回调与存读](../../../raw/current/scripts/components/growable.lua#L207-L269)、[离屏任务](../../../raw/current/scripts/components/growable.lua#L313-L338)

## 守巢、建巢与补蛋

- **追击边界。** 成鸟优先查巢周威胁，再查身边猪人，最后查身边角色或怪物。巢的摘蛋回调记 `thief`，并向已出巢的高脚鸟建议目标。保留目标时，从鸟到巢量距离，默认 32；当前目标为所记贼且巢不可采时改用 256，春季乘 1.33。另一处受击换目标检查用相反的 `CanBePicked()` 条件保护当前所记贼；同一目标最近 2 秒打过成鸟同样可挡换目标。补蛋回调会清贼引用。 [主动索敌](../../../raw/current/scripts/prefabs/tallbird.lua#L19-L58)、[追击半径](../../../raw/current/scripts/prefabs/tallbird.lua#L60-L72)、[受击与换目标](../../../raw/current/scripts/prefabs/tallbird.lua#L82-L122)、[摘取与补蛋回调](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L51-L76)、[春季倍率](../../../raw/current/scripts/simutil.lua#L560-L562)、[倍率数值](../../../raw/current/scripts/tuning.lua#L433)、[换仇恨时长](../../../raw/current/scripts/tuning.lua#L3231)
- **建巢。** 没有 `homeseeker`、无作战目标，站岩地或泥地，且以脚下为中心半径 2 内按排除 `tallbird` 标签的过滤器计数为零，才允许建巢。鸟在原地生成空巢，巢接管成鸟为外出子代、设置上限 1，再排补蛋。组件的通常配置会在巢被移除时卸掉 `homeseeker`，因而可能再次满足门禁。 [建巢门禁及结果](../../../raw/current/scripts/prefabs/tallbird.lua#L124-L144)、[半径](../../../raw/current/scripts/tuning.lua#L2112)、[外出子代归属](../../../raw/current/scripts/components/childspawner.lua#L450-L475)、[巢移除](../../../raw/current/scripts/components/homeseeker.lua#L1-L16)
- **补蛋。** 空巢到计时时标 `readytolay`。清醒成鸟的行为树有有效家巢且标志就绪时提议 `LAYEGG`，第 65 帧经缓冲动作使空巢恢复可采。若巢实体本身已休眠或随后休眠，`ForceLay` 也会在严格小于 16 单位内有自家外出子代时补蛋。两路都会走 `onregrow`，清就绪、定时和贼记录。 [计时与离屏补蛋](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L13-L49)、[再生回调](../../../raw/current/scripts/prefabs/tallbirdnest.lua#L70-L89)、[选动作](../../../raw/current/scripts/brains/tallbirdbrain.lua#L28-L34)、[执行帧](../../../raw/current/scripts/stategraphs/SGtallbird.lua#L172-L190)、[动作与再生](../../../raw/current/scripts/actions.lua#L2904-L2908)、[更新可采](../../../raw/current/scripts/components/pickable.lua#L382-L396)

## 验证记录

- 源码审阅：Steam build 26474873 的两厂三注册、两段成长与替换、喂食和跟随、成鸟索敌和巢协作。
- 未覆盖：全部食物及料理适配、迁移后新领袖的实机选择、地形和离屏成长的实机时序。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
