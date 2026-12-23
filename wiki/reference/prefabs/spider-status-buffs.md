---
title: "蜘蛛安抚、召集与口哨状态（spider_buffs）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "区分装饰蛛巢周期及出巢等事件触发的安抚、口哨唤醒或出巢后推迟回巢，以及口哨让蜘蛛随从暂时放下目标的三个状态。施加范围、到期恢复、多种状态共存与宿主可见表现分别在对应行核对。"
aliases: ["bedazzle_buff", "spider_summoned_buff", "spider_whistle_buff", "蜘蛛安抚", "蜘蛛召集", "蜘蛛暂缓回巢", "口哨蜘蛛随从", "蜘蛛防御跟随", "蜘蛛笑脸"]
tags: [prefab]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/spider_buffs.lua", "prefablist.lua", "prefabs/spider_whistle.lua", "prefabs/spider.lua", "prefabs/spiderden.lua", "prefabs/moonspiderden.lua", "prefabs/spiderhole.lua", "prefabs/dropperweb.lua", "prefabs/oceanvine_cocoon.lua", "components/bedazzler.lua", "components/bedazzlement.lua", "components/followerherder.lua", "components/debuff.lua", "components/debuffable.lua", "entityscript.lua", "brains/spiderbrain.lua", "brains/spider_waterbrain.lua", "stategraphs/SGspider.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 蜘蛛安抚、召集与口哨状态（spider_buffs）

## 快速判断

- 职责与适用：三项都是蜘蛛身上的服务端状态。装饰巢按周期和出巢等事件施加 `bedazzle_buff`，限制主动选敌；召集状态让蜘蛛跳过特定洞穴白天／地震回巢节点；口哨给已有蜘蛛随从加 `spider_whistle_buff`，使其暂时放弃选敌并走防御跟随分支。[状态效果](../../../raw/current/scripts/prefabs/spider_buffs.lua#L49-L145)、[选敌](../../../raw/current/scripts/prefabs/spider.lua#L210-L234)、[回巢与跟随](../../../raw/current/scripts/brains/spiderbrain.lua#L142-L184)
- 优先使用：蜘蛛个体状态查下表。韦伯口哨、蛛巢装饰套装等物品的动作与消耗见 [[reference/prefabs/spider-items|蜘蛛调度与蛛巢装饰用品]]。
- 重要副作用：口哨状态到期只恢复有效活体的 `no_targeting`，`defensive` 仍由宿主逻辑维护。装饰状态开始和结束时，无带领者的蜘蛛可播放受击反应并切换笑脸。[口哨](../../../raw/current/scripts/prefabs/spider_buffs.lua#L49-L63)、[装饰](../../../raw/current/scripts/prefabs/spider_buffs.lua#L92-L111)
- 修改边界：三载体均无独立客户端动画或音效。简中名称键核对到「韦伯口哨」「蛛巢装饰套装」两件物品，三个状态的独立 `STRINGS.NAMES` 键未命中，标题用效果描述。[口哨译名](../../../raw/current/scripts/languages/chinese_s.po#L352710-L352712)、[套装译名](../../../raw/current/scripts/languages/chinese_s.po#L352635-L352637)

## 注册与构造

`prefablist.lua` 加载 `spider_buffs`。三工厂创建实体后分端，客户端安排零秒任务自删，主模拟加 Transform、隐藏、`CLASSIFIED`、`persists=false` 与 `debuff`。附着直接走共用延长流程，先取消原任务、执行该变体回调，再开始新的到期任务。脱离时取消任务、执行清理并删除载体。[加载](../../../raw/current/scripts/prefablist.lua#L1204)、[任务与清理](../../../raw/current/scripts/prefabs/spider_buffs.lua#L1-L28)、[注册顺序](../../../raw/current/scripts/prefabs/spider_buffs.lua#L156-L158)

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `spider_whistle_buff` | `whistle_fn`。10 秒 | 附着或刷新将 `defensive`、`no_targeting` 置真，并放弃已有 combat 目标；脱离只把有效活体的 `no_targeting` 置假。[工厂](../../../raw/current/scripts/prefabs/spider_buffs.lua#L30-L71)、[时长](../../../raw/current/scripts/tuning.lua#L6287-L6288) |
| `bedazzle_buff` | `bedazzle_fn`。2 秒 | 写蜘蛛的 `bedazzled` 字段。首次变为安抚且当前无带领者时，进入 `hit` 并显示笑脸；脱离对有效活体撤字段，无带领者才进 `hit` 并撤笑脸。[工厂](../../../raw/current/scripts/prefabs/spider_buffs.lua#L73-L119)、[时长](../../../raw/current/scripts/tuning.lua#L6300-L6302) |
| `spider_summoned_buff` | `summon_fn`。构造时决定 `12 + math.random()*2` 秒 | 附着与刷新置 `summoned=true`，脱离置假。延长复用该实例先前抽取的时长。[工厂](../../../raw/current/scripts/prefabs/spider_buffs.lua#L121-L154)、[基准时长](../../../raw/current/scripts/tuning.lua#L6270) |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`debuff`／`debuffable` | 原版三调用均使用注册名作为状态键，同键施加复用实体并续时；不同键各维护自身字段和时钟 | 施加通过可用 debuff 与活体门禁。蜘蛛载体各自只注册附着、延长、脱离回调与到期任务 | [[reference/components/debuff]]、[[reference/components/debuffable]]；[调用门禁](../../../raw/current/scripts/entityscript.lua#L2148-L2162)、[同键分支](../../../raw/current/scripts/components/debuffable.lua#L95-L123) |
| 组件：`bedazzlement` | 巢装饰后每秒扫描安抚。装饰仍在时，巢内子体生成回调、`creepactivate` 调查分支与 `SummonChildren` 召集分支也会即时扫描附近蜘蛛 | 半径按巢 1～3 阶取 12／16／20，候选有 `spider`，排除 `spiderqueen`、`creaturecorpse`、`NOCLICK`。扫描一律按相同门禁。巢停止装饰或蜘蛛离开扫描范围后，已挂状态依最后一次续时到期 | [[reference/components/bedazzlement]]；[启动](../../../raw/current/scripts/components/bedazzlement.lua#L30-L36)、[停止后处理](../../../raw/current/scripts/components/bedazzlement.lua#L59-L63)、[扫描](../../../raw/current/scripts/components/bedazzlement.lua#L65-L80)、[生成回调](../../../raw/current/scripts/prefabs/spiderden.lua#L318-L325)、[调查分支](../../../raw/current/scripts/prefabs/spiderden.lua#L413-L422)、[召集分支](../../../raw/current/scripts/prefabs/spiderden.lua#L427-L446)、[宿主接线](../../../raw/current/scripts/prefabs/spiderden.lua#L754-L756)、[调参](../../../raw/current/scripts/tuning.lua#L6300-L6302) |
| Prefab：`spider_whistle` | 对口哨范围内正在睡觉的合格蜘蛛，先唤醒再挂召集状态。最后遍历使用者的随从表，给带 `spider` 的随从施加口哨状态 | 使用者要有 `spiderwhisperer`。扫描半径为 16，随从表遍历本身无距离检查 | [口哨回调与门禁](../../../raw/current/scripts/prefabs/spider_whistle.lua#L12-L47)、[半径](../../../raw/current/scripts/tuning.lua#L6288)、[[reference/components/followerherder]] |
| Prefab：蛛巢与海茧的 `SummonChildren` | 口哨先向范围内带 `spidercocoon` 或 `spiderden`、巢内有子体且有此方法的对象发召集。五条宿主分支给吐出的子体挂召集状态 | 普通巢和海茧要求存活且未冻结，月石巢检查 `childspawner`，垂丝网及爬穴检查 `health` 且存活。普通巢仍带装饰标签时，召集分支还会对附近蜘蛛扫描安抚。海茧、垂丝网另有宿主推动的 `dropper_enter` 入场表现 | [口哨分派](../../../raw/current/scripts/prefabs/spider_whistle.lua#L23-L32)、[蛛巢](../../../raw/current/scripts/prefabs/spiderden.lua#L427-L447)、[月石巢](../../../raw/current/scripts/prefabs/moonspiderden.lua#L179-L189)、[海茧](../../../raw/current/scripts/prefabs/oceanvine_cocoon.lua#L269-L288)、[垂丝网](../../../raw/current/scripts/prefabs/dropperweb.lua#L71-L82)、[爬穴](../../../raw/current/scripts/prefabs/spiderhole.lua#L109-L119) |
| AI／动画：蜘蛛本体与 Brain | `bedazzled` 限制主动寻找战斗目标及咬墙，`no_targeting` 还门控受击时的寻敌反应，`defensive` 决定跟随配置。`summoned` 参与 `BasicWakeCheck` 并令两个 Brain 跳过对应回巢节点 | 标记影响具体分支，其他已有目标或宿主自带的回巢路径要按各自门禁判断。笑脸通过宿主 AnimState 换符号，水蜘蛛另换眼部与牙 | [选敌](../../../raw/current/scripts/prefabs/spider.lua#L210-L234)、[唤醒与回巢](../../../raw/current/scripts/prefabs/spider.lua#L245-L288)、[受击](../../../raw/current/scripts/prefabs/spider.lua#L308-L332)、[陆地 Brain](../../../raw/current/scripts/brains/spiderbrain.lua#L142-L184)、[水蜘蛛 Brain](../../../raw/current/scripts/brains/spider_waterbrain.lua#L127-L169)、[笑脸](../../../raw/current/scripts/prefabs/spider.lua#L334-L340)、[水蜘蛛笑脸](../../../raw/current/scripts/prefabs/spider.lua#L1086-L1094) |

## 常见陷阱与限制

- 巢的装饰标签与蜘蛛个体的安抚字段分别由各自宿主维护。后者置真时，已有仇恨仍可在保留目标门禁通过时继续，受击反击入口也另受 `no_targeting` 门控。口哨状态的主动丢失目标来自口哨变体回调。[安抚回调](../../../raw/current/scripts/prefabs/spider_buffs.lua#L92-L111)、[目标保留与受击](../../../raw/current/scripts/prefabs/spider.lua#L236-L243)、[受击](../../../raw/current/scripts/prefabs/spider.lua#L308-L332)、[口哨丢目标](../../../raw/current/scripts/prefabs/spider_buffs.lua#L49-L63)
- 已进入防御跟随的蜘蛛在口哨状态结束后仍可保留 `defensive`。随从解除跟随或允许的受击反应能清该字段。[口哨脱离](../../../raw/current/scripts/prefabs/spider_buffs.lua#L59-L63)、[受击反应](../../../raw/current/scripts/prefabs/spider.lua#L308-L314)、[解除跟随](../../../raw/current/scripts/prefabs/spider.lua#L354-L361)
- 状态时长由 Lua 任务持有。宿主的 `debuffable` 可嵌套存取这些实体，若该状态由宿主档案恢复，重新构造并挂接会用初始时长开新任务，召集变体会重抽时长。巢自己的 `bedazzlement` 则保存装饰标签，恢复时重新启动周期扫描。[状态任务](../../../raw/current/scripts/prefabs/spider_buffs.lua#L1-L28)、[召集工厂](../../../raw/current/scripts/prefabs/spider_buffs.lua#L121-L154)、[宿主存取](../../../raw/current/scripts/components/debuffable.lua#L72-L93)、[读写](../../../raw/current/scripts/components/debuffable.lua#L126-L150)、[巢存取](../../../raw/current/scripts/components/bedazzlement.lua#L82-L95)

## 验证记录

- 源码审阅：2026-11-29，Steam build `26797476`。覆盖三项注册、续时与脱离、两种物品及各巢的施加路径、蜘蛛行为读取与可见表现，以及精确简中名称键。
- 未覆盖：特殊变体逐只验证、蜘蛛状态跨存档的完整实机流程和动画资源内容。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/effects-and-markers-index|效果与标记]]。
