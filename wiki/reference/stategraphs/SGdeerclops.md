---
title: "独眼巨鹿状态图（SGdeerclops）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "独眼巨鹿和晶体独眼巨鹿共用同一状态图。查尖刺攻击、冬季盛宴激光、晶体冰枪的执行帧，以及烧冰失衡、狂暴重生和休眠留尸如何改变结算。"
aliases: ["SGdeerclops", "独眼巨鹿攻击帧", "巨鹿冰枪落点", "巨鹿打断", "巨鹿烧冰失衡", "巨鹿狂暴", "巨鹿留尸"]
tags: [state-machine, loot]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGdeerclops.lua", "stategraphs/commonstates.lua", "prefabs/deerclops.lua", "prefabs/corpses_defs.lua", "prefabs/deerclops_laser.lua", "prefabs/deerclops_mutated_fx.lua", "components/combat.lua", "components/health.lua", "components/freezable.lua", "components/lootdropper.lua", "components/workable.lua", "entityscript.lua", "componentutil.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 独眼巨鹿状态图（SGdeerclops）

## 快速判断

- 职责与适用：两种活体主模拟通过 `SetStateGraph("SGdeerclops")` 共用图；独立遗体 `deerclopscorpse` 也用此图。内部图名 `deerclops`，`init` 按 `is_corpse` 转 `corpse_idle` 或活体的 `idle`。[活体安装](../../../raw/current/scripts/prefabs/deerclops.lua#L404-L423)、[遗体配置](../../../raw/current/scripts/prefabs/corpses_defs.lua#L173-L184)、[图注册](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L1971-L1973)、[初始化 helper](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2919)
- 优先使用：查 [攻击请求和命中](#攻击请求和命中) 分辨 `doattack`、出手与多点伤害，查 [晶体生长、失衡与狂暴](#晶体生长失衡与狂暴) 跟踪两组冰晶的去留。决策请求由 [[reference/mechanisms/ai/deerclopsbrain#关键流程|行为树]] 发起，实体变体开关见 [[reference/prefabs/deerclops#注册与构造|注册与构造]]。[事件](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L377-L419)、[选招](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L287-L318)
- 重要副作用：普攻沿尖刺点阵调宿主 `combat`，冰枪在落地帧临时改基础伤害及命中加冷，冰圈自行更新环境中的目标，激光由触发的落点载体判伤。[尖刺 AOE](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L41-L89)、[冰枪](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L1144-L1199)、[冰圈更新](../../../raw/current/scripts/prefabs/deerclops_mutated_fx.lua#L213-L248)、[激光载体](../../../raw/current/scripts/prefabs/deerclops_laser.lua#L39-L125)
- 修改边界：下述帧均从进入该状态起算。时间线可因提前切态而跳过，尖刺与激光已调度的任务另按各自宿主／载体运行。死亡事件由 `health` 发出，休眠强制替换会绕过排队的 SG 死亡事件，见 [死亡与成尸](#死亡与成尸)。[尖刺调度](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L148-L174)、[激光触发](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L177-L224)、[休眠处理](../../../raw/current/scripts/components/health.lua#L561-L610)

## 关键流程

### 攻击请求和命中

| 环节 | 请求条件、执行时点与结果 | 依据 |
|---|---|---|
| `Combat:TryAttack` → `doattack` | 已带 `attack` 时可直接返回真；否则过有效性、距离、冷却和忙碌门禁才发事件。全局事件在活着且非 `busy` 时才选招。`walk_start`／`walk` 有身边冰圈时接管攻击事件，在可行动窗口选招，否则暂存事件目标；第 7 帧／步行第 23、47 帧先试待补冰再试暂存攻击。`hit` 也有自己第 8 帧尝试补冰、第 10 帧先处理待失衡再试暂存攻击的窗口 | [战斗请求](../../../raw/current/scripts/components/combat.lua#L780-L795)、[返回与发事件](../../../raw/current/scripts/components/combat.lua#L829-L843)、[全局门禁](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L393-L407)、[起步](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L451-L498)、[步行](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L509-L577)、[受击窗口](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L703-L761) |
| `ChooseAttack` | 优先用事件目标，参数空才回取战斗目标；之后丢弃无效目标。晶体巨鹿有 `hasicelance` 且 `noice ~= 1`，若正在燃烧，或有目标且目标未通过 `IsNear(target, 6)`，选择冰枪。冬季盛宴普通巨鹿有 `haslaserbeam`，目标已冻结就选激光；否则要同时满足目标未到差 2 点即可冻结的门槛且无 `laserbeam_cd`。余下情况进入 `attack` | [分流实现](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L287-L318)、[冰枪参数](../../../raw/current/scripts/tuning.lua#L7952-L7962)、[宿主开关](../../../raw/current/scripts/prefabs/deerclops.lua#L522-L529)、[晶体开关](../../../raw/current/scripts/prefabs/deerclops.lua#L668-L673) |
| 两形态普通攻击 `attack` | 入态启动冷却、保存事件目标用于朝向和最终未命中通知；第 16 帧停止追踪，第 31 帧按自身位置与朝向排程冰刺落点。命中由各点的 `DoIceSpikeAOE` 完成，按半径 1 加目标物理半径、有效性和 `CanTarget` 检查，整次共用目标表。晶体形态在命中前读取目标是否已冻住，满足则还发击退。所有落点结束而目标表仍空才额外发 `onmissother` | [入态和执行帧](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L855-L895)、[各点击中](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L35-L89)、[前后落点和调度](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L97-L175) |
| `ACTIONS.HAMMER` → `attack` | 第 34 帧另查是否仍缓冲锤击，先取目标并清缓冲，再对仍有效、可工作且工作动作仍为 `HAMMER` 的目标执行 `Destroy(inst)`。`ClearBufferedAction` 发缓冲失败回调，实物随后仍可拆除并由 `workable` 发工作事件 | [动作映射](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L4-L8)、[第 34 帧](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L890-L910)、[清缓冲](../../../raw/current/scripts/entityscript.lua#L1596-L1601)、[拆毁](../../../raw/current/scripts/components/workable.lua#L73-L77)、[工作事件](../../../raw/current/scripts/components/workable.lua#L148-L166) |
| 冬季盛宴 `laserbeam` | 入态启动攻击冷却并重置 `laserbeam_cd`，活动默认取 2／6／10 秒三档。第 18 帧停跟目标，第 19 帧沿此刻面向布点。第一点不可通行就退出；后续遇到不可通行则设结束标记，在该点触发后停止向前布点。普通段用宿主 caster，最后两补射点用载体自身战斗组件；全次复用 `targets`／`skiptoss` | [入态与跟踪](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L933-L966)、[执行帧](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L988-L997)、[布点分段](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L177-L224)、[载体伤害](../../../raw/current/scripts/prefabs/deerclops_laser.lua#L93-L125)、[默认周期](../../../raw/current/scripts/tuning.lua#L1075-L1079) |
| 晶体 `icelance` | 入态记目标点并在前摇更新目标点与缓转朝向。第 30 帧固定落点：目标投影按前向距离夹到 6–14，目标在侧后方取最小距离，未记录目标点取 10。同帧铺预警。第 34 帧熄火并把 `noice` 从 `nil` 改到 `0` 或从非空改到 `1`。第 60 帧移除预警、生成冲击冰圈，将本状态的命中加冷设为 99、普通基础伤害设为 200；第 60、61、62 帧扫描半径 5.5，复用目标表，命中前已冻目标仍可击退。退态清预警并还原普通基础伤害 150；`noice == 1` 时将 `combat` 距离降到 8 | [前摇及定点](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L1055-L1135)、[消耗与命中](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L1136-L1173)、[退态](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L1186-L1200)、[落点范围](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L226-L249)、[距离和伤害常量](../../../raw/current/scripts/tuning.lua#L7952-L7962)、[近距常量](../../../raw/current/scripts/tuning.lua#L1075-L1079) |

- **命中后的冷量与冰圈。** 活体监听 `onhitother`，对仍活着且有 `freezable` 的目标加冷，优先取状态 `freezepower`，其次实体的 3 或普通默认 2。同时只对当前温度大于 0 的目标减 5 温度，并对有 `freezable` 的对象请求碎冰特效。冰枪落点冰圈和身边冰圈的更新采用独立目标条件，把 `freezelimit` 设为 0.7，并给 `AddColdness` 传 `nofreeze`。攻击帧的直接判伤和随后冰圈的加冷因此有各自的门槛。[命中事件监听](../../../raw/current/scripts/prefabs/deerclops.lua#L464-L469)、[加冷处理](../../../raw/current/scripts/prefabs/deerclops.lua#L205-L221)、[晶体基础值](../../../raw/current/scripts/prefabs/deerclops.lua#L668-L673)、[冰圈目标与更新](../../../raw/current/scripts/prefabs/deerclops_mutated_fx.lua#L213-L248)、[落点配置](../../../raw/current/scripts/prefabs/deerclops_mutated_fx.lua#L285-L291)、[身边圈配置](../../../raw/current/scripts/prefabs/deerclops_mutated_fx.lua#L346-L355)、[冻结门](../../../raw/current/scripts/components/freezable.lua#L137-L160)

### 晶体生长、失衡与狂暴

| 入口 | 状态推进与条件 | 依据 |
|---|---|---|
| `doicegrow` → `TryIceGrow` | 事件拒绝带 `icegrow` 的状态和已死宿主；默认在 `busy` 时先记请求，空闲时立即执行。SG 在执行点复判：无目标须未燃烧且有缺冰；有目标时，须避开两枚攻击冰晶都缺失、眼晶仍在且正在燃烧的组合，然后检查缺身边冰圈或未燃烧且缺任一攻击冰晶。部分移动和受击状态自行决定请求窗口 | [全局接收](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L399-L419)、[实际尝试](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L251-L276)、[空闲调度](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L428-L447) |
| `icegrow` → `icegrow2` 或 `icegrow_pst` | `noice=nil` 为两枚攻击冰晶均在、`0` 缺一枚、`1` 缺两枚。`noeyeice` 单独标记眼晶缺失。进入时选本次是否补眼晶，受 `ShouldStayFrenzied` 约束。第 9 帧熄火并将燃烧时长设为 0，若有目标、尚无圈且满足未狂暴或本次补眼晶之一，则生成身边圈，第 10、13 帧逐步恢复两枚攻击冰晶。新开圈或补眼晶才进入 `icegrow2`，该状态第 3 帧清眼晶缺失并停止狂暴。退出 `icegrow` 时，若仍有至少一枚攻击冰晶（`noice ~= 1`），就恢复晶体攻击距离。直接进入 `icegrow_pst` 或第一段被打断时，第一段退态将燃烧时长恢复为 10 秒。接入 `icegrow2` 时，燃烧时长留到第二段退态才恢复 | [第一阶段](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L1204-L1315)、[第二阶段](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L1319-L1367) |
| 眼部起火 → `struggle_pre` → `struggle_loop` → `stagger_pre` | 起火且 `noice == 1`、眼晶仍在、正在燃烧、未失衡并存活时才走此入口；若状态忙碌且不可打断，登记 `dostagger` 等窗口。进入挣扎后按动画轮长复判燃烧，熄灭时进 `struggle_pst`，持续到第 2 轮结束才进 `stagger_pre`。在 `stagger_pre` 入态启动 6 秒计时，第 8 帧熄火并置眼晶缺失，第 27 帧移除身边冰圈 | [起火与复判](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L278-L285)、[起火事件](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L409-L419)、[挣扎](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L1403-L1465)、[失衡前摇](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L1517-L1572)、[计时常量](../../../raw/current/scripts/tuning.lua#L7958-L7962) |
| `stagger_idle`／`stagger_hit` → `stagger_pst` → 狂暴 | 等 `stagger` 计时结束并结合受击恢复窗口起身。`stagger_pst` 内补攻击冰晶，眼晶仍缺，第 100 帧开始狂暴，符合退态条件时也可进入。`ShouldStayFrenzied` 依据进入时生命百分比和时刻，只要过去不足 12 秒或生命净损不足生命上限的 20%，仍要求维持。狂暴有组合冷却分支，首击设置 1 秒，第二击可掷到 4 秒，第三击必设 4 秒并重置组合计数。完成 `icegrow2` 的清眼晶步骤才退出该状态链中的狂暴并恢复 3 秒攻击周期 | [失衡停留与受击窗口](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L1595-L1684)、[起身](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L1687-L1795)、[狂暴门](../../../raw/current/scripts/prefabs/deerclops.lua#L589-L610)、[组合冷却](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L320-L346)、[清眼晶帧](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L1336-L1346)、[常量](../../../raw/current/scripts/tuning.lua#L7954-L7962) |

- **身边冰圈的移动与清理。** 踏步处理以已有冰圈为前提，先停止原圈的玩法更新，再在宿主位置或沿朝向前偏 1.5 的位置生成新圈。晶体巨鹿丢失目标时开 6 秒任务，期间有新目标会取消该任务；任务到期、失衡、死亡或宿主移除均接有清理路径。[踏步刷新](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L348-L364)、[杀圈规则](../../../raw/current/scripts/prefabs/deerclops_mutated_fx.lua#L298-L319)、[脱战任务](../../../raw/current/scripts/prefabs/deerclops.lua#L266-L299)、[失衡](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L1554-L1560)、[死亡](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L823-L849)、[移除](../../../raw/current/scripts/prefabs/deerclops.lua#L223-L239)

### 死亡与成尸

1. **死亡态与战利品级别。** `health` 先判断 `CanEntityBecomeCorpse`，派发死亡事件后保存 `is_corpsing`。`death` 入态马上 `DropDeathLoot`，级别置 1 并按该标记存清单或落地；普通冬季盛宴第 32 帧另抛灯饰、置级别 2。动画结束且仍是留尸处理才转入 `corpse`。晶体的 `nocorpse` 在留尸资格第一步便排除它。[健康事件](../../../raw/current/scripts/components/health.lua#L584-L610)、[死亡态](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L765-L792)、[动画结束](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L840-L843)、[动画条件](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2898)、[结算](../../../raw/current/scripts/entityscript.lua#L2173-L2206)、[留尸限制](../../../raw/current/scripts/componentutil.lua#L1472-L1475)、[晶体标记](../../../raw/current/scripts/prefabs/deerclops.lua#L673-L677)
2. **休眠或读档的早切。** 留尸处理中的休眠会从 `health` 直接切 `corpse`，随后同步派 `forcecorpsereplace`。死亡事件仅排入 SG 时，早切可跳过 `death` 入态而没有战利品清单；已进死亡态生成清单的巨鹿也可能在第 32 帧前离开。`file_load` 死亡且有留尸状态、级别大于 0 时走 `corpse` 的加载分支，`yule` 且级别低于 2 才补灯饰。常规休眠早切传入的加载参数为空。[休眠链](../../../raw/current/scripts/components/health.lua#L561-L610)、[事件队列](../../../raw/current/scripts/entityscript.lua#L1330-L1349)、[加载分支](../../../raw/current/scripts/stategraphs/commonstates.lua#L367-L385)、[加载补灯饰](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L1895-L1915)
3. **替换时再判。** `corpse` 默认第 1 帧尝试替换，或由 `forcecorpsereplace` 提前执行。重查留尸条件成功才把 `GetDeathLoot()` 交给独立遗体。重查失败时加 `NOCLICK`、关持久化、清碰撞并按剩余销毁时间或立即侵蚀，该分支无补交掉落。月变成功则在遗体生成时按 `epiccorpse` 路径提交已有清单，附身和掉表详见 [[reference/prefabs/deerclops#死亡掉落与留尸边界|死亡、掉落与留尸边界]]。[替换与失败分支](../../../raw/current/scripts/stategraphs/commonstates.lua#L2521-L2585)、[传清单和设突变](../../../raw/current/scripts/componentutil.lua#L1563-L1602)

## 常见陷阱与限制

- **请求成功与命中回调各有时点。** `TryAttack()` 可以只认可当前 `attack` 标签或排入 `doattack`；方向、落点、当前状态窗口与受击资格由后续各步读取。普攻已调度的尖刺任务挂在宿主上，仍有执行机会；冰枪第 60–62 帧和其中的冰圈生成属于状态时间线，切态时还会清掉尚有引用的预警。[请求返回](../../../raw/current/scripts/components/combat.lua#L829-L843)、[尖刺任务](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L148-L174)、[冰枪攻击与退态](../../../raw/current/scripts/stategraphs/SGdeerclops.lua#L1144-L1200)

## 验证记录

- 源码审阅：2026-11-22，Steam buildid 26474873。核验事件与动作入口、尖刺／激光／冰枪命中链、冰圈职责、补冰与失衡时序、狂暴组合冷却、死亡与休眠重判。未逐项展开公共睡醒、冻结、溺水与掉落物各自的状态路径，也未检查动画包的实际帧数或引擎任务排序。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
