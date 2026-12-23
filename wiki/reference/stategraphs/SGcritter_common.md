---
title: 领养小宠物状态图
created: 2026-11-22
updated: 2026-12-20
type: stategraph
summary: 查十种领养宠物实际安装的图，以及进食、亲昵、抚摸、玩耍和避战表情的执行与中断。
aliases: [SGcritter_common, SGcritter_bulbin, SGcritter_dragonling, SGcritter_eets, SGcritter_eyeofterror, SGcritter_glomling, SGcritter_kitten, SGcritter_lamb, SGcritter_lunarmothling, SGcritter_lunarmoth, SGcritter_perdling, SGcritter_puppy, 小宠物抚摸计分, 小宠物亲昵动作]
tags: [state-machine, event, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/critters.lua, stategraphs/SGcritter_common.lua, stategraphs/SGcritter_bulbin.lua, stategraphs/SGcritter_dragonling.lua, stategraphs/SGcritter_eets.lua, stategraphs/SGcritter_eyeofterror.lua, stategraphs/SGcritter_glomling.lua, stategraphs/SGcritter_kitten.lua, stategraphs/SGcritter_lamb.lua, stategraphs/SGcritter_lunarmothling.lua, stategraphs/SGcritter_perdling.lua, stategraphs/SGcritter_puppy.lua, stategraphs/commonstates.lua, stategraph.lua, actions.lua, components/crittertraits.lua, components/eater.lua, entityscript.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 领养小宠物状态图

## 快速判断

- 职责与适用：[[reference/prefabs/critters|十种领养宠物]] 在主模拟按 `"SG"..name` 安装各自状态图，共用 `SGcritter_common` 的状态和事件工厂。临时 `_builder` 仅在建成后交宠物池，实体生成后才有图。[实体装配](../../../raw/current/scripts/prefabs/critters.lua#L262-L274)、[载体](../../../raw/current/scripts/prefabs/critters.lua#L304-L328)、[共用定义](../../../raw/current/scripts/stategraphs/SGcritter_common.lua#L2-L28)
- 优先使用：选玩伴或决定追随参阅 [[reference/mechanisms/ai/crittersbrain|小宠物行为树]]；确定事件何时引出动画或性格分数看下节。
- 重要副作用：抚摸入态与抚摸加分有间隔，后者由动画播完事件引发。亲昵的缓冲动作执行在退出时，开抚摸计分窗口的事件在动画正常播完时。[抚摸](../../../raw/current/scripts/stategraphs/SGcritter_common.lua#L281-L308)、[亲昵](../../../raw/current/scripts/stategraphs/SGcritter_common.lua#L176-L216)、[积分消费者](../../../raw/current/scripts/components/crittertraits.lua#L72-L93)

## 图的宿主

| 加载名 | 组装特点与图定义 |
|---|---|
| `SGcritter_bulbin` | 芽葱。陆行分支含跳船、沉没搁浅和虚空坠落状态，另有口哨与多段滚动表情。[特有表情](../../../raw/current/scripts/stategraphs/SGcritter_bulbin.lua#L23-L80)、[状态接入](../../../raw/current/scripts/stategraphs/SGcritter_bulbin.lua#L134-L138) |
| `SGcritter_dragonling` | 小龙蝇。飞行，抚摸和睡醒有降落、恢复飞行声及抬升的节点。[抚摸与睡醒](../../../raw/current/scripts/stategraphs/SGcritter_dragonling.lua#L134-L189)、[定义名](../../../raw/current/scripts/stategraphs/SGcritter_dragonling.lua#L191) |
| `SGcritter_eets` | 一吃。进食后按辣椒、洋葱、蘑菇类别选专有表情，仍接陆行的跳船与搁浅。[食物分支](../../../raw/current/scripts/stategraphs/SGcritter_eets.lua#L103-L118)、[跳船与搁浅](../../../raw/current/scripts/stategraphs/SGcritter_eets.lua#L147-L160)、[定义名](../../../raw/current/scripts/stategraphs/SGcritter_eets.lua#L178) |
| `SGcritter_eyeofterror` | 友好窥视者。飞行，该图提供各自的进食、饥饿与亲昵时间线。[动作接入](../../../raw/current/scripts/stategraphs/SGcritter_eyeofterror.lua#L103-L138)、[定义名](../../../raw/current/scripts/stategraphs/SGcritter_eyeofterror.lua#L161) |
| `SGcritter_glomling` | 小格罗姆。飞行，吃和亲昵配置降落、起飞及退出清理。[进食与亲昵](../../../raw/current/scripts/stategraphs/SGcritter_glomling.lua#L121-L162)、[定义名](../../../raw/current/scripts/stategraphs/SGcritter_glomling.lua#L208) |
| `SGcritter_kitten` | 领养的浣猫崽。陆行，接通共用玩乐与跳船状态。[玩乐](../../../raw/current/scripts/stategraphs/SGcritter_kitten.lua#L62-L73)、[跳船与图名](../../../raw/current/scripts/stategraphs/SGcritter_kitten.lua#L101-L105) |
| `SGcritter_lamb` | 小钢羊。陆行，进食、饥饿和亲昵接入各自音效。[动作接入](../../../raw/current/scripts/stategraphs/SGcritter_lamb.lua#L62-L77)、[跳船与图名](../../../raw/current/scripts/stategraphs/SGcritter_lamb.lua#L101-L105) |
| `SGcritter_lunarmothling` | 小蛾子。飞行。模块加载名来自宿主，返回的图定义名为 `SGcritter_lunarmoth`。两次追加同名走路状态，运行时状态表以状态名索引，不能将其视为两组独立时间线。[移动状态接入](../../../raw/current/scripts/stategraphs/SGcritter_lunarmothling.lua#L133-L143)、[定义名](../../../raw/current/scripts/stategraphs/SGcritter_lunarmothling.lua#L219)、[按名索引](../../../raw/current/scripts/stategraph.lua#L308-L317) |
| `SGcritter_perdling` | 小火鸡。陆行，进食用共用状态，饿叫可读皮肤提供的 `skin_hungry_sound`。[进食与叫声](../../../raw/current/scripts/stategraphs/SGcritter_perdling.lua#L73-L84)、[跳船与图名](../../../raw/current/scripts/stategraphs/SGcritter_perdling.lua#L108-L112) |
| `SGcritter_puppy` | 小座狼。陆行，以共用进食状态与自定义睡眠时序运行。[进食](../../../raw/current/scripts/stategraphs/SGcritter_puppy.lua#L97-L108)、[睡眠和跳船](../../../raw/current/scripts/stategraphs/SGcritter_puppy.lua#L123-L139) |

## 关键流程

| 入口／条件 | 状态与结算 |
|---|---|
| `oneat` | eater 触发实体进食事件与饱食回调，状态监听进入 `eat`，执行动画和物种时间线。动画队列播完先检查 `queuethankyou` 并消费该标记；随后才查一吃等物种配置的食物后继状态。由性格组件设置感谢标记的进食会优先播 `emote_cute`，而非食物专有表情。[实际进食](../../../raw/current/scripts/components/eater.lua#L270-L278)、[事件入口](../../../raw/current/scripts/stategraphs/SGcritter_common.lua#L8-L13)、[完成顺序](../../../raw/current/scripts/stategraphs/SGcritter_common.lua#L112-L150)、[感谢条件](../../../raw/current/scripts/components/crittertraits.lua#L34-L44)、[一吃的后续条件](../../../raw/current/scripts/stategraphs/SGcritter_eets.lua#L103-L118) |
| `ACTIONS.PET` | 目标有性格组件、行动者有宠物池时，调用 `crittertraits:OnPet` 进入 `emote_pet`。动画正常结束才发 `critter_onpet`，组件再按亲昵窗口是否还有效决定玩乐积分倍率。提前切走若没发此完成事件，就没有该次计分。[动作](../../../raw/current/scripts/actions.lua#L4238-L4248)、[组件入口](../../../raw/current/scripts/components/crittertraits.lua#L23-L32)、[动画结算](../../../raw/current/scripts/stategraphs/SGcritter_common.lua#L281-L308)、[积分](../../../raw/current/scripts/components/crittertraits.lua#L72-L93) |
| `ACTIONS.NUZZLE` | 映射到 `nuzzle`，入场时记录 `prevnuzzletime`。正常播完先发 `critter_onnuzzle` 开始抚摸窗口，然后回 idle；退出会尝试执行并清缓冲动作。若提前切换状态，退出执行仍可能发生，完成事件和计分窗口取决于是否播完。[状态](../../../raw/current/scripts/stategraphs/SGcritter_common.lua#L176-L216)、[缓冲动作提交](../../../raw/current/scripts/entityscript.lua#L1687-L1720)、[动作函数](../../../raw/current/scripts/actions.lua#L4077-L4082)、[计分窗口](../../../raw/current/scripts/components/crittertraits.lua#L83-L93) |
| `start_playwithplaymate` | 发起方仍可玩、目标有效、当前没有 `playful` 状态标签，且经过时间严格大于相应冷却，才登记玩伴和表情，并向目标发带另一表情号的 `critterplaywithme`。接收方也需可玩且目标有效，只有队列为空或已排同一目标时才接收。进入 idle 后按优先条件消费排队项，进 `playful` 发玩乐事件再选主动动画或进入被动 `playful2`。即使排队目标后来无效，状态仍可发玩乐事件；有效性在定向面对目标前复查。[双方接收](../../../raw/current/scripts/stategraphs/SGcritter_common.lua#L380-L402)、[idle 消费](../../../raw/current/scripts/stategraphs/SGcritter_common.lua#L41-L68)、[进态与动画](../../../raw/current/scripts/stategraphs/SGcritter_common.lua#L405-L464)、[计分消费](../../../raw/current/scripts/components/crittertraits.lua#L119-L125) |
| `critter_avoidcombat`、`crittertraitchanged` | 避战事件写 SG 内存；当前主导为 combat 时，idle 按冷却选择表情链，仍在避战且不想前进时可以循环，条件失去或随机不续便收尾。主导性格改变时，忙状态延后播可爱表情，非忙时立即播。[事件](../../../raw/current/scripts/stategraphs/SGcritter_common.lua#L15-L28)、[idle 优先级](../../../raw/current/scripts/stategraphs/SGcritter_common.lua#L41-L86)、[表情状态](../../../raw/current/scripts/stategraphs/SGcritter_common.lua#L311-L377) |

## 常见陷阱与限制

- 芽葱滚动表情带 `jumping` 状态标签，后续用递减计数重进同一表情状态。滚动循环使用物理速度覆盖和循环声，收尾分支清理；`onexit` 本身只在计数耗尽时负责兜底清理。给它增加打断事件前应核对正计数情况下的速度和声效退出。[滚动状态](../../../raw/current/scripts/stategraphs/SGcritter_bulbin.lua#L31-L79)
- 飞行和降落表情共享行为调度，声音和物理清理由物种配置决定。例如小龙蝇抚摸退出会恢复飞行声并抬升，睡眠退出考虑是否在持续睡眠。[小龙蝇清理](../../../raw/current/scripts/stategraphs/SGcritter_dragonling.lua#L113-L150)、[睡眠清理接入](../../../raw/current/scripts/stategraphs/SGcritter_dragonling.lua#L178-L189)

## 验证记录

- 源码审阅：2026-11-22，Steam build 26474873。核验十图安装、共用事件与执行、计分时机、选取的物种差异和清理。
- 未覆盖：全量音画事件与皮肤实显、在线时间线表现。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
