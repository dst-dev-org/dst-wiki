---
title: "木制装置与探测杖底座"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "木制装置的交件、探测杖底座解锁、通电与读档。当前 Lua 保留激活动画和旧确认回调，切关函数为空。"
aliases: ["teleportato_base", "diviningrodbase", "木制装置", "探测杖底座", "传送机", "传送机装配", "传送机通电", "传送机关卡切换"]
tags: [prefab, worldgen, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/teleportato.lua", "prefabs/diviningrodbase.lua", "prefabs/diviningrod.lua", "prefablist.lua", "prefabs/forest.lua", "prefabs/world.lua", "entityscript.lua", "languages/chinese_s.po", "map/layouts.lua", "map/static_layouts/teleportato_base_layout.lua", "map/static_layouts/teleportato_base_layout_adv.lua", "map/static_layouts/maxwellhome.lua", "map/rooms.lua", "map/rooms/test.lua", "map/tasks/maxwell.lua", "map/graphnode.lua", "components/lock.lua", "components/key.lua", "components/activatable.lua", "components/trader.lua", "components/container.lua", "components/container_replica.lua", "containers.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwilson.lua", "standardcomponents.lua", "components/health.lua", "components/hunger.lua", "components/sanity.lua", "components/temperature.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 木制装置与探测杖底座

## 快速判断

- 木制装置收齐四件后禁收零件。它取全局首个 `rodbase`，该实体带锁且仍锁着才等待解锁事件，否则延时 0.5 秒通电。探测杖底座解锁时也只向全局首个 `teleportato` 发事件，多套装置共存时需核对实际接收者。[齐套判断](../../../raw/current/scripts/prefabs/teleportato.lua#L151-L174)、[解锁发事件](../../../raw/current/scripts/prefabs/diviningrodbase.lua#L6-L15)
- 通电允许角色触发激活动画，另存一份旧行程确认回调。旧回调可调到的切关函数体整段处于注释中。[通电](../../../raw/current/scripts/prefabs/teleportato.lua#L137-L149)、[激活表现](../../../raw/current/scripts/prefabs/teleportato.lua#L78-L105)、[确认与切关实现](../../../raw/current/scripts/prefabs/teleportato.lua#L16-L76)

## 注册与构造

| 注册名 | 工厂与端分界 | 游戏名与证据 |
|---|---|---|
| `teleportato_base` | `prefabs/teleportato.lua` 的 `fn` 建联机实体、障碍碰撞和地图图标，先隐藏四件符号。主模拟才挂查验、激活、容器、接近检测与交易组件 | 「木制装置」，名称键 `STRINGS.NAMES.TELEPORTATO_BASE`。[工厂](../../../raw/current/scripts/prefabs/teleportato.lua#L222-L283)、[注册](../../../raw/current/scripts/prefabs/teleportato.lua#L288)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L353085-L353087) |
| `diviningrodbase` | 独立 `fn` 建联机实体，使用物品物理，带 `rodbase` 标签。主模拟才挂查验和 `LOCKTYPE.MAXWELL` 锁，初始为锁住且卡住 | 「探测杖底座」，名称键 `STRINGS.NAMES.DIVININGRODBASE`。[工厂](../../../raw/current/scripts/prefabs/diviningrodbase.lua#L40-L70)、[锁初值](../../../raw/current/scripts/components/lock.lua#L31-L47)、[注册](../../../raw/current/scripts/prefabs/diviningrodbase.lua#L75)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L344895-L344897) |

两者都沿用普通 prefab 名称键选择。加载层保留 `teleportato` 与 `diviningrodbase`，地表和世界工厂分别列出装置和底座依赖。[名称键选择](../../../raw/current/scripts/entityscript.lua#L840-L844)、[装置加载](../../../raw/current/scripts/prefablist.lua#L1270-L1273)、[底座加载](../../../raw/current/scripts/prefablist.lua#L369-L371)、[地表依赖](../../../raw/current/scripts/prefabs/forest.lua#L251-L257)、[世界依赖](../../../raw/current/scripts/prefabs/world.lua#L169-L173)

## 布局定义与房间预算

- `TeleportatoBaseLayout` 登记木制装置，`TeleportatoBaseAdventureLayout` 登记装置和底座。按布局键搜当前 Lua，找到登记与布局对象，未定位到常规世界选取这两项的入口。[布局表](../../../raw/current/scripts/map/layouts.lua#L691-L695)、[普通布局](../../../raw/current/scripts/map/static_layouts/teleportato_base_layout.lua#L87-L98)、[冒险布局装置](../../../raw/current/scripts/map/static_layouts/teleportato_base_layout_adv.lua#L87-L98)、[冒险布局底座](../../../raw/current/scripts/map/static_layouts/teleportato_base_layout_adv.lua#L563-L570)
- `Exit` 是给木制装置的 `countprefabs = 1` 房间预算。旧 `MaxHome` 任务会选同名房间，房间登记一处 `MaxwellHome` 静态布局，其中有木制装置。节点布点器各自消费 `countprefabs` 和 `countstaticlayouts`，以房间被选入拓扑为前提。当前 Lua 的定向引用搜索未找到选用该 `Exit` 房间或 `MaxHome` 任务的常规世界配置。[退出房间](../../../raw/current/scripts/map/rooms.lua#L93-L107)、[旧任务](../../../raw/current/scripts/map/tasks/maxwell.lua#L35-L44)、[旧房间](../../../raw/current/scripts/map/rooms/test.lua#L85-L93)、[布局登记](../../../raw/current/scripts/map/layouts.lua#L616-L625)、[装置对象](../../../raw/current/scripts/map/static_layouts/maxwellhome.lua#L4252-L4259)、[静态布局预算](../../../raw/current/scripts/map/graphnode.lua#L259-L281)、[实体预算](../../../raw/current/scripts/map/graphnode.lua#L340-L372)

## 交件与通电

1. 持可交易物时，目标 `trader` 标签可提供 `GIVE` 候选。结算经目标 `trader` 的通用门禁及 `ItemTradeTest`，交入的原版零件已满足 `tradable` 与 `teleportato_part`；组件移除已接受的物品后才调 `ItemGet`。进度只按四个精确 prefab 名置位，带同标签的外部物品仍可能被收走而没有进度。[给物候选](../../../raw/current/scripts/componentactions.lua#L1869-L1877)、[执行](../../../raw/current/scripts/actions.lua#L2304-L2319)、[移除与回调](../../../raw/current/scripts/components/trader.lua#L125-L157)、[标签测试](../../../raw/current/scripts/prefabs/teleportato.lua#L130-L135)、[计件](../../../raw/current/scripts/prefabs/teleportato.lua#L176-L182)、[四件初值](../../../raw/current/scripts/prefabs/teleportato.lua#L275-L280)。四件工厂和译名见 [[reference/prefabs/teleportato-parts]]。
2. 计件立即重算显示，齐套时禁收。若 `FindFirstEntityWithTag("rodbase")` 找到带锁且仍上锁的实体，装置先向它发 `ready`，再监听自己收到的 `powerup`。没有这个等待条件，就排 0.5 秒通电。查验状态以计件为准，齐套已显示 `ACTIVE` 时依然可能在等待解锁。[齐套与事件](../../../raw/current/scripts/prefabs/teleportato.lua#L151-L182)、[查验](../../../raw/current/scripts/prefabs/teleportato.lua#L107-L128)
3. 底座收到 `ready` 后，锁住时解除卡住状态并播放提示。锁组件恢复 `maxwell_lock`，探测杖的 `key` 组件赋予 `maxwell_key`，匹配标签会列出 `UNLOCK`。动作调用锁组件时仍须未卡住且上锁。动作函数有锁组件时可返回 true，即使组件未实际解锁。[准备](../../../raw/current/scripts/prefabs/diviningrodbase.lua#L22-L37)、[底座锁](../../../raw/current/scripts/prefabs/diviningrodbase.lua#L65-L70)、[锁标签](../../../raw/current/scripts/components/lock.lua#L1-L29)、[杖键类型](../../../raw/current/scripts/prefabs/diviningrod.lua#L181-L186)、[键标签](../../../raw/current/scripts/components/key.lua#L1-L8)、[候选](../../../raw/current/scripts/componentactions.lua#L1468-L1477)、[动作结果](../../../raw/current/scripts/actions.lua#L3229-L3238)、[实际解锁](../../../raw/current/scripts/components/lock.lua#L80-L96)
4. 解锁先调底座回调，回调让底座重新卡住，停止脉冲声，向第一个带 `teleportato` 标签的实体发 `powerup`。随后锁从持有者取走钥匙并收为临时隐藏的子实体。收到 `powerup` 且已监听的装置才执行 `PowerUp`，启用激活、改变动画／声效，并设置 `travel_action_fn`。[底座回调](../../../raw/current/scripts/prefabs/diviningrodbase.lua#L6-L15)、[钥匙转移](../../../raw/current/scripts/components/lock.lua#L80-L96)、[隐藏钥匙](../../../raw/current/scripts/components/lock.lua#L114-L124)、[通电回调](../../../raw/current/scripts/prefabs/teleportato.lua#L137-L149)

## 激活、确认与读档

- 通电后的常规 `ACTIVATE` 先由 `inactive` 标签提供候选，实际动作经 `CanActivate`、`DoActivate` 清除激活资格，首次触发 `OnActivate` 的动画和声效。旧代码打开容器、调用确认或切关的分支处于注释中。[候选](../../../raw/current/scripts/componentactions.lua#L142-L156)、[执行](../../../raw/current/scripts/actions.lua#L3096-L3107)、[激活组件](../../../raw/current/scripts/components/activatable.lua#L48-L69)、[装置回调](../../../raw/current/scripts/prefabs/teleportato.lua#L78-L105)
- 通电另设 `travel_action_fn`，`TRAVEL.fn` 若被调用可转发到确认回调。当前玩家的场景和给物动作选择未接这条候选，角色状态图有通用短动作处理。容器初始不可打开，`RUMMAGE` 候选读其同步的可打开状态，四格界面按钮的函数体也仅留注释。[TRAVEL 转发](../../../raw/current/scripts/actions.lua#L3719-L3724)、[角色处理](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1037-L1039)、[容器配置](../../../raw/current/scripts/prefabs/teleportato.lua#L264-L273)、[开箱候选](../../../raw/current/scripts/componentactions.lua#L291-L306)、[同步](../../../raw/current/scripts/components/container.lua#L3-L5)、[客户端读值](../../../raw/current/scripts/components/container_replica.lua#L277-L283)、[按钮](../../../raw/current/scripts/containers.lua#L1109-L1140)
- 手动进入旧确认回调并成功执行选项时，选择「否」恢复可激活。选择「是」会将 `GetPlayer().is_teleporting` 置为 true，一秒后调用空实现 `TransitionToNextLevel`。定向检索本版 Lua 只找到这处写入和四个读取点，未见清除此实例字段的逻辑。标记为真时，`health:DoDelta` 在未忽略无敌的分支提前返回，`hunger:DoDelta` 在未被重定向时提前返回，`sanity:OnUpdate` 跳过普通重算并停用变化箭头，`temperature:OnUpdate` 清零当次变化量后提前返回。这些影响以旧确认「是」实际执行为前提。[确认](../../../raw/current/scripts/prefabs/teleportato.lua#L51-L76)、[空切关函数](../../../raw/current/scripts/prefabs/teleportato.lua#L16-L45)、[生命](../../../raw/current/scripts/components/health.lua#L624-L627)、[饥饿](../../../raw/current/scripts/components/hunger.lua#L128-L143)、[理智](../../../raw/current/scripts/components/sanity.lua#L437-L452)、[体温](../../../raw/current/scripts/components/temperature.lua#L311-L319)
- 装置写入 `collectedParts`，以及仍存在的旧 `action`、`maxwell`、位置字段。读档可先处理 `makecomplete == 1`，若还有 `collectedParts`，再用存档表覆盖并重新判断通电。底座的 `lock` 保存锁定、卡住与钥匙 GUID，载入恢复状态，`LoadPostPass` 用实体表找回钥匙。装置的通电资格从计件与当时找到的底座重算。[装置存读档](../../../raw/current/scripts/prefabs/teleportato.lua#L184-L219)、[底座锁存读档](../../../raw/current/scripts/components/lock.lua#L135-L173)

## 关联机制导航

| 对象 | 接线与适用范围 | 证据 |
|---|---|---|
| `inspectable`、`activatable`、`trader` | 木制装置主模拟分别接查验、激活与交件。查验顺便记录已查看，通电后动作才可激活 | [查验](../../../raw/current/scripts/prefabs/teleportato.lua#L107-L128)、[组件挂载](../../../raw/current/scripts/prefabs/teleportato.lua#L255-L280) |
| `container`、`container` Replica、`playerprox` | 木制装置注册四格界面配置，组件设置和可开状态同步给 Replica。离开 5 的阈值触发关箱；默认开箱资格关闭 | [设置与关箱](../../../raw/current/scripts/prefabs/teleportato.lua#L208-L210)、[挂载](../../../raw/current/scripts/prefabs/teleportato.lua#L264-L273)、[WidgetSetup](../../../raw/current/scripts/components/container.lua#L86-L92)、[界面](../../../raw/current/scripts/containers.lua#L1109-L1140) |
| `inspectable`、`lock` | 底座主模拟查验与解锁接线。锁初始卡住，匹配钥匙的标签出现要等 `ready` | [挂载](../../../raw/current/scripts/prefabs/diviningrodbase.lua#L62-L70)、[准备与查验](../../../raw/current/scripts/prefabs/diviningrodbase.lua#L22-L37) |
| `MakeObstaclePhysics`、`MakeInventoryPhysics` | 分别配置装置障碍碰撞和底座的物品物理。底座主模拟只追加查验与锁 | [装置调用](../../../raw/current/scripts/prefabs/teleportato.lua#L222-L235)、[底座调用](../../../raw/current/scripts/prefabs/diviningrodbase.lua#L40-L70)、[障碍物理](../../../raw/current/scripts/standardcomponents.lua#L658-L677)、[物品物理](../../../raw/current/scripts/standardcomponents.lua#L379-L397) |
| 探测杖 `diviningrod` | 可作为底座的钥匙，也会把带 `teleportato` 的装置纳入距离追踪 | [杖键类型](../../../raw/current/scripts/prefabs/diviningrod.lua#L181-L186)、[追踪](../../../raw/current/scripts/prefabs/diviningrod.lua#L24-L46) |

另见 [[reference/prefabs/adventure-portal|麦斯威尔之门]] 的隐藏清理和旧冒险确认。

## 验证记录

- 源码审阅 2026-11-28，Steam build 26797476。覆盖两个注册、布局和预算、交易计件、底座解锁与通电、旧确认及玩家标记的消费者、存读档字段。
- 未确认常规世界选中旧房间或布局的入口，也未核验前端显示、多个装置或多个底座共存时的运行表现。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/cave-ancient-shadow-index|洞穴、远古、祭坛与影界任务物（暂行索引）]]。
