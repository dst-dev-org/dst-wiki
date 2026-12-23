---
title: 鱼人之王（mermking）
created: 2026-11-22
updated: 2026-12-20
type: prefab
summary: 查鱼人之王如何由候选替换生成、喂食与鱼类交易的区别、贡品同步及召卫的触发和回收。
aliases: [mermking, 鱼人之王, 鱼人王, 鱼人王鱼类交易, 鱼人王召卫, 鱼人王贡品]
tags: [prefab, creature, loot, event]
dst_build: "steam-buildid:27519578"
sources: [prefabs/mermking.lua, prefabs/mermthrone.lua, components/mermkingmanager.lua, components/shard_mermkingwatcher.lua, brains/mermguardbrain.lua, stategraphs/SGmermking.lua, prefabs/wurt.lua, components/trader.lua, components/eater.lua, components/hunger.lua, standardcomponents.lua, entityreplica.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 鱼人之王（mermking）

## 快速判断

- 职责与适用：鱼人之王是由到位候选替换生成的王座生物。王位和候选由世界组件管理，宿主处理实际进食、交换、贡品与召卫。选王设施与候选流程见 [[reference/prefabs/mermthrone#皇家地毯与选王|皇家地毯与选王]]。[设施建成登记](../../../raw/current/scripts/prefabs/mermthrone.lua#L26-L29)、[候选与王替换](../../../raw/current/scripts/components/mermkingmanager.lua#L123-L152)
- 优先使用：改送礼、饥饿或守卫数量看宿主的组件回调。动画、奖励与召卫的执行帧看 [[reference/stategraphs/SGmermking|鱼人之王状态图]]。[组件和回调接线](../../../raw/current/scripts/prefabs/mermking.lua#L626-L701)
- 重要副作用：蔬食在接收回调中直接进食；鱼类的交易奖励等状态第 22 帧，召卫则等第 30 帧。贡品状态的图像覆盖还有独立帧点。[送礼回调](../../../raw/current/scripts/prefabs/mermking.lua#L228-L264)、[交易帧](../../../raw/current/scripts/stategraphs/SGmermking.lua#L104-L122)、[召卫帧](../../../raw/current/scripts/stategraphs/SGmermking.lua#L125-L148)
- 修改边界：服务端组件按事件、计时和直接状态跳转驱动 `SGmermking`。工厂无 Brain 接线，王自行持有战斗目标及召卫逻辑，召出的守卫才有自己的 Brain。[主模拟接线](../../../raw/current/scripts/prefabs/mermking.lua#L619-L701)、[王的召卫](../../../raw/current/scripts/prefabs/mermking.lua#L406-L438)、[守卫 Brain 回收](../../../raw/current/scripts/brains/mermguardbrain.lua#L366-L388)

## 注册与构造

`mermking` 由文件末尾字面注册，工厂为 `fn`，简中 `STRINGS.NAMES.MERMKING` 为「鱼人之王」。工厂在 pristine 前设置网络、阻挡物物理、电场碰撞、`merm_king` 动画 bank/build、交易标签与 `talker`。主模拟设置状态图、组件及事件。选王时世界管理器先让候选丢出库存，再 `ReplacePrefab` 并给新王发 `oncreated`。王收到它后始设 25% 饥饿、4 名召卫额度并抛开脚下符合筛选的附近物品，同时由 SG 播冠冕动画并生成水花。直接构造工厂的初始化与选王事件分别接线。[注册](../../../raw/current/scripts/prefabs/mermking.lua#L706)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L348135-L348137)、[构造](../../../raw/current/scripts/prefabs/mermking.lua#L591-L631)、[选王](../../../raw/current/scripts/components/mermkingmanager.lua#L123-L152)、[新王事件](../../../raw/current/scripts/prefabs/mermking.lua#L342-L356)、[水花状态](../../../raw/current/scripts/stategraphs/SGmermking.lua#L85-L101)

## 关联机制导航

| 类型／对象 | 用途、适用边界与证据 |
|---|---|
| 组件：`eater`、`foodaffinity`、`hunger` | 主模拟按素食组设置可食及偏好。VEGGIE 与特定海带和榴莲注册配置亲和度，值为 1。饥饿组件按消耗率与饥饿伤害率执行。见 [[reference/components/eater]]、[[reference/components/foodaffinity]]、[[reference/components/hunger]]。[组件配置](../../../raw/current/scripts/prefabs/mermking.lua#L630-L645)、[饥饿扣减与伤害](../../../raw/current/scripts/components/hunger.lua#L146-L161) |
| 组件：`health`、`combat`、`lootdropper` | 1000 基础生命，起始自然回复每秒 2 点，饥饿归零后停回复。战斗接入保留目标函数，受击时给非玩家鱼人共享目标。基础死亡掉落表为 `pondfish`、`froglegs` 各 1 和 `kelp` 4，实际释放经过状态图与尸体链。见 [[reference/components/combat]]、[[reference/components/lootdropper]]。[数值](../../../raw/current/scripts/tuning.lua#L4751-L4756)、[组件](../../../raw/current/scripts/prefabs/mermking.lua#L647-L656)、[受击](../../../raw/current/scripts/prefabs/mermking.lua#L69-L79)、[掉落表](../../../raw/current/scripts/prefabs/mermking.lua#L31-L36)、[回复切换](../../../raw/current/scripts/prefabs/mermking.lua#L309-L317) |
| 组件：`inventory`、`trader`、`inspectable`、`timer`、`hauntable`、`talker` | 交易把收下的物品交库存，允许没有 `tradable` 的物品进入交易判定。饥饿讲话向 talker 发语句，由 timer 控制多类冷却。可交易时的作祟反馈走拒收状态。见 [[reference/components/trader]]、[[reference/components/timer]]、[[reference/components/hauntable]]。[安装](../../../raw/current/scripts/prefabs/mermking.lua#L658-L680)、[交易移交](../../../raw/current/scripts/components/trader.lua#L129-L155)、[讲话冷却](../../../raw/current/scripts/prefabs/mermking.lua#L280-L306)、[作祟](../../../raw/current/scripts/prefabs/mermking.lua#L266-L277) |
| 组件／同步：`burnable`、`propagator`、Replica | 主模拟大型角色燃烧 helper 装前两组件，绑定 torso 火焰效果；`combat`、`health`、`hunger`、`inventory` 命中原版 Replica 白名单。王位与贡品跨分片另走 shard watcher 的世界事件。见 [[reference/components/shard_mermkingwatcher]]。[燃烧接线](../../../raw/current/scripts/prefabs/mermking.lua#L626-L631)、[角色 helper](../../../raw/current/scripts/standardcomponents.lua#L277-L287)、[Replica 白名单](../../../raw/current/scripts/entityreplica.lua#L5-L41)、[三叉戟同步示例](../../../raw/current/scripts/components/shard_mermkingwatcher.lua#L53-L80) |
| 关系／资源：候选、王座、召卫、特效与贡品 | [[reference/prefabs/merm|鱼人与鱼人守卫]] 是候选及召卫对应的主体页。即位及召卫分别生成 [[reference/prefabs/merm_splash|水花效果]] 中的 `merm_king_splash` 和 `merm_spawn_fx`。贡品外观符号来自 `mermkingswaps`，三件物品分别见 [[reference/prefabs/trident]]、[[reference/prefabs/hats-armor]]、[[reference/prefabs/armor-classic]]。[即位替换](../../../raw/current/scripts/components/mermkingmanager.lua#L123-L132)、[召卫](../../../raw/current/scripts/prefabs/mermking.lua#L421-L434)、[资源](../../../raw/current/scripts/prefabs/mermking.lua#L3-L4)、[贡品符号](../../../raw/current/scripts/stategraphs/SGmermking.lua#L197-L214) |

## 进食、贸易与贡品

| 路径 | 候选门禁与执行 |
|---|---|
| 普通喂食 | 经 trader 的通用能力检查后，接收测试要求赠送者有 `merm`，且在非鱼类的普通喂食路径中食物可食、王的饥饿低于 100%。接收后若正在锁定赠送者则先清目标。食物分支进入 `eat`，刷新技能饥饿参数，直接调用 `eater:Eat(item)`；咀嚼次数由食物饥饿值分档。[通用门禁](../../../raw/current/scripts/components/trader.lua#L104-L126)、[收礼测试](../../../raw/current/scripts/prefabs/mermking.lua#L204-L224)、[执行](../../../raw/current/scripts/prefabs/mermking.lua#L228-L252)、[进食属性结算](../../../raw/current/scripts/components/eater.lua#L244-L255) |
| 鱼与万圣夜交易 | `fish` 标签可通过接收测试；有 edible 的鱼由接收回调送入 `trade`。万圣夜带正糖果价值的物品优先进交易，且跳过日常奖励选择。奖励从轮换表取一项，选中的项结算后移除，取空后恢复该表。只有抽中 `add_filler` 条目时才附加填充物，常态 3 件；物品的 `weighable` 重量比例达到阈值时随机加 1–2 件，即共 4–5 件。同一个加成也加在主奖数量和海鱼追加的金币数量上。带 `oceanfish` 标签才进金币分支，特定海鱼用幸运黄金。[事件门禁](../../../raw/current/scripts/prefabs/mermking.lua#L82-L84)、[收礼与分派](../../../raw/current/scripts/prefabs/mermking.lua#L204-L211)、[鱼类进交易](../../../raw/current/scripts/prefabs/mermking.lua#L233-L252)、[奖励表](../../../raw/current/scripts/prefabs/mermking.lua#L39-L67)、[普通结算](../../../raw/current/scripts/prefabs/mermking.lua#L107-L153)、[重鱼阈值](../../../raw/current/scripts/tuning.lua#L337)、[节日结算](../../../raw/current/scripts/prefabs/mermking.lua#L155-L197) |
| 三类贡品 | 供奉 `trident`、`ruinshat`、`armormarble` 需相应伍特技能，且王的库存无对应物。接收回调跳专有状态并给世界发送 added，掉落回调发送 removed 并清符号。是否持有按库存查询，跨分片查询与 Wurt 端技能门禁另行计算；例如三叉戟升级对有技能且能查到贡品的伍特及其鱼人随从施加增益。[接收条件](../../../raw/current/scripts/prefabs/mermking.lua#L213-L224)、[接收与事件](../../../raw/current/scripts/prefabs/mermking.lua#L254-L263)、[掉落和库存查询](../../../raw/current/scripts/prefabs/mermking.lua#L457-L482)、[跨分片查询](../../../raw/current/scripts/components/mermkingmanager.lua#L301-L332)、[伍特消费三叉戟信号](../../../raw/current/scripts/prefabs/wurt.lua#L189-L204)、[伍特监听](../../../raw/current/scripts/prefabs/wurt.lua#L677-L684) |

基础饥饿上限 200，配置消耗率为 200 点／8 个游戏日，饥饿为 0 后落入持续扣生命分支。拥有技能的赠送者可提高上限及设置消耗倍率，上限参数只接收不低于当前值的档位。归零时宿主停止回复并尝试恢复基础上限，只有当前上限偏离基础值才一并移除该消耗倍率修饰。饥饿从 0 恢复为正后重启生命回复。[基础配置](../../../raw/current/scripts/tuning.lua#L4751-L4756)、[技能常量](../../../raw/current/scripts/tuning.lua#L7295-L7300)、[技能消费者](../../../raw/current/scripts/prefabs/mermking.lua#L562-L588)、[饥饿回调](../../../raw/current/scripts/prefabs/mermking.lua#L309-L317)、[饥饿更新](../../../raw/current/scripts/components/hunger.lua#L146-L161)

## 召卫、回收与存档

- 受击时由宿主尝试锁定可选攻击者并给其他鱼人共享。生命下跌后低于 75% 且有战斗目标、额度大于 0、当前无在册守卫、没在召唤且仍存活时，`healthdelta` 才排队给 SG 的 `call_guards` 并启动或保留一个游戏日的额度恢复任务。第 30 帧生成当时额度数量的 `mermguard`，让它们使用王当时的目标，并将额度清零。[锁定与分享](../../../raw/current/scripts/prefabs/mermking.lua#L69-L79)、[触发与恢复](../../../raw/current/scripts/prefabs/mermking.lua#L320-L339)、[状态帧](../../../raw/current/scripts/stategraphs/SGmermking.lua#L125-L148)、[实际生成](../../../raw/current/scripts/prefabs/mermking.lua#L406-L438)
- 王丢目标时给守卫设置 `return_to_king`。守卫在有效的返王分支向王靠拢，再生成水花并移除。王在召出及读档重挂守卫时注册 `death`、`onremove`、`enterlimbo` 三条监听；仍受监听的守卫进入 limbo 会被直接移除，随后 `onremove` 补一格额度（最多 4）并解除跟踪。先收到 `death` 会清理登记和监听，之后移除时没有该返还。返王条件检查遇缺失、无效或已死的王会清返回标记；仍有王引用时先走 `OnGuardDeath` 清登记，再清王引用，这条路径不补额度。恢复任务单独把额度设回 4。王的保留目标条件还包括范围以及有在册守卫时是否仍有守卫锁同一目标。[保留目标](../../../raw/current/scripts/prefabs/mermking.lua#L359-L375)、[死亡、移除与 limbo](../../../raw/current/scripts/prefabs/mermking.lua#L377-L404)、[生成时登记](../../../raw/current/scripts/prefabs/mermking.lua#L421-L434)、[读档时登记](../../../raw/current/scripts/prefabs/mermking.lua#L541-L550)、[补满任务](../../../raw/current/scripts/prefabs/mermking.lua#L320-L323)、[撤回标记](../../../raw/current/scripts/prefabs/mermking.lua#L440-L455)、[守卫执行](../../../raw/current/scripts/brains/mermguardbrain.lua#L366-L388)
- 存档保存非基础饥饿上限、召卫额度、守卫 GUID 及恢复任务余时。读档按库存恢复贡品符号与 added 信号，挂回有实体的守卫，设置返回标记并重建恢复任务。世界管理器另负责王去世时关闭持久化，移除时清王及主座引用并重查候选。[宿主保存／恢复](../../../raw/current/scripts/prefabs/mermking.lua#L485-L558)、[管理器清理](../../../raw/current/scripts/components/mermkingmanager.lua#L41-L65)

## 验证记录

- 源码审阅：2026-11-22，Steam build 26474873。核验主注册与译名、候选替换、组件和事件驱动、喂食与交易、贡品、饥饿、召卫以及存读档接入。
- 未覆盖：独立尸体的玩家后续交互、跨分片实机传播和坏档 GUID 修复。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
