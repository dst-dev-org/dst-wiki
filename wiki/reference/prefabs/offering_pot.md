---
title: "食堂海带盘与高级食堂海带盘（offering_pot、offering_pot_upgraded）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "鱼人工艺屋与鱼人堡垒收到 7 世界单位内海带盘的库存事件后，按已登记的最高占用格数缩短补员周期。沃特也可在海带盘召集已有鱼人并用供品招募。"
aliases: ["offering_pot", "offering_pot_upgraded", "offering_pot_placer", "offering_pot_upgraded_placer", "食堂海带盘", "高级食堂海带盘", "召集鱼人", "海带盘招募鱼人", "海带盘加速鱼人补员"]
tags: [prefab, building, recipe, ai, event]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/offering_pot.lua", "containers.lua", "components/container.lua", "components/container_replica.lua", "entityreplica.lua", "recipes.lua", "components/builder.lua", "prefabs/skilltree_wurt.lua", "prefabs/wurt.lua", "prefabs/mermhouse.lua", "prefabs/mermwatchtower.lua", "prefabs/merm.lua", "brains/mermbrain.lua", "brains/mermguardbrain.lua", "stategraphs/SGmerm.lua", "actions.lua", "componentactions.lua", "components/activatable.lua", "components/inventory.lua", "components/eater.lua", "components/edible.lua", "components/worldsettingstimer.lua", "components/childspawner.lua", "worldsettingsutil.lua", "mathutil.lua", "tuning.lua", "standardcomponents.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 食堂海带盘与高级食堂海带盘（offering_pot、offering_pot_upgraded）

## 快速判断

- 职责与适用：食堂海带盘与高级食堂海带盘以槽内生海带叶供附近鱼人设施补员，并给沃特提供召集入口。[库存变动](../../../raw/current/scripts/prefabs/offering_pot.lua#L130-L149) · [召集与应答](../../../raw/current/scripts/prefabs/offering_pot.lua#L192-L273)
- 优先使用：先建鱼人工艺屋或鱼人堡垒，再在建筑周围 7 世界单位内的盘中放入生海带叶。设施收到合格的库存事件后，按已登记单盘中的最高格数计算补员周期。先填盘再建屋或塔，建成时的盘库存要等盘发出下一次合格事件才会登记。[盘事件](../../../raw/current/scripts/prefabs/offering_pot.lua#L130-L149) · [鱼人工艺屋](../../../raw/current/scripts/prefabs/mermhouse.lua#L410-L425) · [鱼人堡垒](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L323-L327) · [半径](../../../raw/current/scripts/tuning.lua#L8309-L8310)
- 重要副作用：沃特右键“召集鱼人”后，附近符合条件的已有鱼人会趋近盘子，尝试取一叶、接受招募并进食。取走海带叶也会更新设施的补员加成。[召集与应答](../../../raw/current/scripts/prefabs/offering_pot.lua#L192-L273) · [容器事件](../../../raw/current/scripts/prefabs/offering_pot.lua#L358-L359)
- 修改边界：盘体是联网设施，容器、召集及补员事件由主模拟端处理。放置范围圈是本地预览，召集和补员另有独立距离条件。[工厂端分界](../../../raw/current/scripts/prefabs/offering_pot.lua#L283-L359) · [本地范围圈](../../../raw/current/scripts/prefabs/offering_pot.lua#L39-L85)

## 注册与构造

两个设施共用 `MakeOfferingPot(name, build, large)`，联网动画 bank 都是 `offering_pot`。以实际注册名加载各自容器和小地图图标；高级版由独立配方直接建成。两配方都是 `TECH.NONE`，放置点由 `IsMarshLand` 检查 `WORLD_TILES.MARSH`，建造资格由对应的沃特技能节点决定。[工厂](../../../raw/current/scripts/prefabs/offering_pot.lua#L283-L355) · [返回](../../../raw/current/scripts/prefabs/offering_pot.lua#L403-L408) · [地皮判断](../../../raw/current/scripts/recipes.lua#L61-L64) · [配方](../../../raw/current/scripts/recipes.lua#L118-L119) · [技能](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L218-L232) · [建造门禁](../../../raw/current/scripts/components/builder.lua#L963-L969)

| 注册 | 配方和技能 | 容器与构造差异 |
|---|---|---|
| 食堂海带盘 `offering_pot` | `wurt_civ_1`，2 木板、2 采下的芦苇 | 4 格，碰撞半径 0.35，`offering_pot` build，中型燃烧／传播 helper。[容器](../../../raw/current/scripts/containers.lua#L838-L867) · [构造](../../../raw/current/scripts/prefabs/offering_pot.lua#L293-L302) · [燃烧](../../../raw/current/scripts/prefabs/offering_pot.lua#L367-L375) |
| 高级食堂海带盘 `offering_pot_upgraded` | `wurt_civ_1_2`，3 木板、3 采下的芦苇、1 触手皮 | 6 格，碰撞半径 0.7，`offering_pot_upgraded_build` build，大型燃烧／传播 helper。两盘共用供品筛选和召集入口。[容器](../../../raw/current/scripts/containers.lua#L873-L904) · [构造](../../../raw/current/scripts/prefabs/offering_pot.lua#L293-L302) · [燃烧](../../../raw/current/scripts/prefabs/offering_pot.lua#L367-L375) |
| `offering_pot_placer`、`offering_pot_upgraded_placer` | 各自配方引用的同厂注册 | 本地放置预览，后置初始化创建范围圈并交给 `placer:LinkEntity`。[注册](../../../raw/current/scripts/prefabs/offering_pot.lua#L388-L408) |

简中显示名依据同版 `STRINGS.NAMES.OFFERING_POT`、`STRINGS.NAMES.OFFERING_POT_UPGRADED`，激活动作显示“召集鱼人”。[设施译名](../../../raw/current/scripts/languages/chinese_s.po#L349409-L349417) · [鱼人工艺屋](../../../raw/current/scripts/languages/chinese_s.po#L348129-L348132) · [鱼人堡垒](../../../raw/current/scripts/languages/chinese_s.po#L348149-L348152) · [动作译名](../../../raw/current/scripts/languages/chinese_s.po#L69-L72)

## 投放、补员与召集

### 投放海带叶与设施补员

1. 容器只接收未烧焦时放入的 `kelp`，每格一叶，不收 `kelp_cooked` 或 `kelp_dried`。进出槽位均触发 `UpdateDecor`，按占用格数亮起模型上的叶片并向当前世界发 `ms_updateofferingpotstate`，数据是盘实例和占用格数。[配置转实际格数](../../../raw/current/scripts/containers.lua#L9-L17) · [筛选](../../../raw/current/scripts/containers.lua#L838-L904) · [单格放入](../../../raw/current/scripts/components/container.lua#L1099-L1134) · [装饰和事件](../../../raw/current/scripts/prefabs/offering_pot.lua#L130-L161) · [接线](../../../raw/current/scripts/prefabs/offering_pot.lua#L338-L359)
2. `mermhouse_crafted` 和 `mermwatchtower` 的库存表初始化为空。它们订阅世界事件，建成回调只处理放置表现和堡垒旗帜。若先填盘再在附近建屋或塔，可在建筑建好后向盘放入或取出海带叶，让盘发出当前格数。[屋初始化与订阅](../../../raw/current/scripts/prefabs/mermhouse.lua#L410-L425) · [屋建成回调](../../../raw/current/scripts/prefabs/mermhouse.lua#L364-L367) · [塔初始化与订阅](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L323-L327) · [塔建成回调](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L127-L131) · [旗帜](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L15-L21) · [盘入出槽接线](../../../raw/current/scripts/prefabs/offering_pot.lua#L358-L362)
3. 收到事件并校验盘有效、中心距离不超过 7 世界单位、补员组件在场后，设施按盘 GUID 保存正占用格数，收到同一盘的合格零值时移除该记录。取已登记单盘中的最高占用格数 `n`，将各自补员基准乘以 `1 - n/12`。由当前参数推得，普通盘登记 4 格时为基准的 2/3，高级盘登记 6 格时为 1/2。事件结算不扣供品。[鱼人工艺屋更新](../../../raw/current/scripts/prefabs/mermhouse.lua#L375-L406) · [鱼人堡垒更新](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L215-L246) · [线性映射](../../../raw/current/scripts/mathutil.lua#L19-L21) · [参数](../../../raw/current/scripts/tuning.lua#L8309-L8310)
4. 更新的是 `ChildSpawner_RegenPeriod`。启用且在用的世界定时器会按新旧上限等比缩放剩余时间，后续周期由调整后的 `childspawner` 参数计算。补员计时完成且仍允许补员时，组件只为未满的住户池补充内部名额。放出住户由另一套出巢门禁与计时决定，堡垒的常规出巢仍以存在鱼人王为门禁。[定时器](../../../raw/current/scripts/components/worldsettingstimer.lua#L153-L166) · [补员回调](../../../raw/current/scripts/worldsettingsutil.lua#L50-L60) · [组件](../../../raw/current/scripts/components/childspawner.lua#L153-L193) · [堡垒启用](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L47-L63)

### 充当召集点并由鱼人吃掉供品

1. 右键动作要求盘处于可激活展示状态，常规激活动作会阻止正在阴燃或着火的目标。服务端回调要求盘未烧焦、有非空容器、操作者有沃特携带的 `merm_builder`，且没有登记另一位召集者。成功时记录召集者；每秒检查其是否仍有效、中心距离是否在 20 世界单位内、盘是否还有东西，失效即清除并恢复可激活状态。[动作收集](../../../raw/current/scripts/componentactions.lua#L142-L155) · [执行](../../../raw/current/scripts/actions.lua#L3096-L3107) · [组件](../../../raw/current/scripts/components/activatable.lua#L48-L68) · [门禁与检查](../../../raw/current/scripts/prefabs/offering_pot.lua#L192-L214) · [召集](../../../raw/current/scripts/prefabs/offering_pot.lua#L239-L273) · [沃特标签](../../../raw/current/scripts/prefabs/wurt.lua#L405-L410)
2. 普通鱼人与卫兵的 Brain 在相应行为节点轮到时，从自身周边 30 世界单位内寻找盘。有领袖或带 `lunarminion`、`shadowminion` 的个体跳过该节点。候选盘须有仍有效的召集者和非空容器；通过后先靠近盘旁，再调用 `AnswerCall`。[普通鱼人筛选](../../../raw/current/scripts/brains/mermbrain.lua#L376-L411) · [执行顺序](../../../raw/current/scripts/brains/mermbrain.lua#L491-L495) · [卫兵筛选](../../../raw/current/scripts/brains/mermguardbrain.lua#L289-L324) · [执行顺序](../../../raw/current/scripts/brains/mermguardbrain.lua#L400-L404)
3. `AnswerCall` 从容器遍历命中的 `kelp` 取一叶，交给应答者的库存，随后以召集者为给食者立即调用 `dohiremerms`，再请求缓冲 `EAT`。正在攻击给食者的鱼人先清目标；否则在有 `leader`、`follower` 且应答者不是王位候选时，可登记跟随及忠诚时间，并按规则影响周边已有鱼人。应答会使盘中供品转出，盘空时立即清召集者。[取叶和交接](../../../raw/current/scripts/prefabs/offering_pot.lua#L216-L237) · [容器查找](../../../raw/current/scripts/components/container.lua#L763-L769) · [转移原持有人](../../../raw/current/scripts/components/inventory.lua#L1029-L1058) · [招募副作用](../../../raw/current/scripts/prefabs/merm.lua#L304-L369)
4. 普通鱼人和卫兵都装配 `SGmerm`，其 `eat` 状态在第 10 动画帧执行缓冲动作。食物仍有效且进食成立时，`eater` 执行食物效果并让 `edible` 移除吃掉的食物。盘在请求吃之前就已转交供品和调用招募，消费发生在鱼人的进食流程。[卫兵装配](../../../raw/current/scripts/prefabs/merm.lua#L1301-L1304) · [普通鱼人装配](../../../raw/current/scripts/prefabs/merm.lua#L1469-L1470) · [动作映射](../../../raw/current/scripts/stategraphs/SGmerm.lua#L41-L49) · [执行帧](../../../raw/current/scripts/stategraphs/SGmerm.lua#L475-L495) · [吃动作](../../../raw/current/scripts/actions.lua#L799-L809) · [进食](../../../raw/current/scripts/components/eater.lua#L198-L205) · [食物扣除](../../../raw/current/scripts/components/eater.lua#L270-L278) · [移除](../../../raw/current/scripts/components/edible.lua#L216-L226)

## 关联机制导航

| 对象 | 作用与边界 | 入口 |
|---|---|---|
| `container`、`inspectable` | 主模拟端按注册名装容器，检查文案按有叶或满格返回 `SOME_KELP` 或 `LOTS_OF_KELP`。 | [[reference/components/container]] · [[reference/components/inspectable]] · [装配](../../../raw/current/scripts/prefabs/offering_pot.lua#L338-L344) · [检查状态](../../../raw/current/scripts/prefabs/offering_pot.lua#L153-L161) |
| `container` Replica、`container_classified` | 服务端生成容器网络代理并把 `itemget`／`itemlose` 转为槽位更新，客户端读取同名容器配置并挂接代理。 | [[reference/components/container]] · [Replica 注册](../../../raw/current/scripts/entityreplica.lua#L5-L10) · [两端接线](../../../raw/current/scripts/components/container_replica.lua#L22-L61) |
| `activatable` | 两形态都是快速右键激活，烧焦时取消召集并移除组件。 | [[reference/components/activatable]] · [装配](../../../raw/current/scripts/prefabs/offering_pot.lua#L352-L356) · [烧焦回调](../../../raw/current/scripts/prefabs/offering_pot.lua#L183-L188) |
| `workable`、`lootdropper`、`collapse_small` | 初始锤击工作量 4。未烧焦的非最后一击也会洒出盘中物品；拆完结算掉落、清容器并生成木制坍塌 FX 后移除。 | [[reference/components/workable]] · [[reference/components/lootdropper]] · [[reference/prefabs/collapse_big]] · [装配](../../../raw/current/scripts/prefabs/offering_pot.lua#L338-L350) · [敲击与拆除](../../../raw/current/scripts/prefabs/offering_pot.lua#L95-L119) |
| `burnable`、`propagator`、`hauntable` | 主模拟端按尺寸挂燃烧／传播；共用 `MakeHauntableWork`。通用烧焦处理掉出盘中物品、关闭并移除容器，把剩余工作量置为 1。 | [[reference/components/burnable]] · [[reference/components/propagator]] · [[reference/components/hauntable]] · [装配](../../../raw/current/scripts/prefabs/offering_pot.lua#L367-L378) · [通用烧焦](../../../raw/current/scripts/standardcomponents.lua#L52-L84) |
| `deployhelper`、本地 `updatelooper`、积雪外观 | 非专用服务器侧的盘体 helper 筛 `mermhouse_crafted`、`mermwatchtower` 放置配方。本地环由 `updatelooper` 更新，停止 helper 时移除。积雪 helper 在网络初始化和主端装配各有入口。 | [[reference/components/deployhelper]] · [[reference/components/updatelooper]] · [范围圈](../../../raw/current/scripts/prefabs/offering_pot.lua#L28-L91) · [结构装配](../../../raw/current/scripts/prefabs/offering_pot.lua#L308-L325) · [主端积雪](../../../raw/current/scripts/prefabs/offering_pot.lua#L375-L378) |
| 沃特、鱼人与鱼人王 | 沃特提供激活标签和建造技能。鱼人 Brain 发起应答，领袖与王位门禁在招募函数，组件实际记跟随／忠诚。 | [[reference/components/mermkingmanager#关键接口]] · [[reference/components/leader]] · [[reference/components/follower]] · [沃特](../../../raw/current/scripts/prefabs/wurt.lua#L405-L410) · [招募](../../../raw/current/scripts/prefabs/merm.lua#L304-L369) |
| 海带叶 `kelp`、[[reference/prefabs/mermhouse|鱼人工艺屋]]与[[reference/prefabs/mermwatchtower|鱼人堡垒]] | 海带叶由玩家装盘，设施消费盘库存事件，鱼人消费转交的食物。 | [[reference/prefabs/kelp#获得与入栏]] · [[reference/components/childspawner]] · [容量更新](../../../raw/current/scripts/prefabs/offering_pot.lua#L130-L149) · [取叶](../../../raw/current/scripts/prefabs/offering_pot.lua#L216-L237) |

## 常见陷阱与限制

- 调整补员范围时对照圈的缩放和消费者的距离过滤。放置圈及补员使用同一个 7 世界单位参数，召集保留距离和鱼人搜盘半径分别写在召集校验与 Brain。[圈](../../../raw/current/scripts/prefabs/offering_pot.lua#L39-L66) · [补员过滤](../../../raw/current/scripts/prefabs/mermhouse.lua#L377-L383) · [召集校验](../../../raw/current/scripts/prefabs/offering_pot.lua#L205-L214) · [搜盘](../../../raw/current/scripts/brains/mermbrain.lua#L376-L396)
- 移除回调发零值事件，消费者仍检查事件来源 `IsValid()`、距离和组件。盘实例自身的存档回调只保存烧焦或燃烧标记，烧焦读档会重演烧焦处理。召集者是运行时引用。[存档、移除和烧焦](../../../raw/current/scripts/prefabs/offering_pot.lua#L165-L188) · [接收条件](../../../raw/current/scripts/prefabs/mermwatchtower.lua#L217-L245)

## 验证记录

- 源码审阅：核对两个设施、两个预览注册、官译与配方、入槽与掉落、召集与进食、库存事件与两类建筑的补员结算。
- 未覆盖：资源文件内容、联机 UI 表现及跨读档或多盘同时变动的时序。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-settlements-index|聚落与巢穴设施]]。
