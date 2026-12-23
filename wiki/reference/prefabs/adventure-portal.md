---
title: "麦斯威尔之门（adventure_portal）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "麦斯威尔之门保留注册、测试房间和旧冒险确认脚本。DST 工厂创建后隐藏并安排移除，当前没有可用的冒险切关入口。"
aliases: ["adventure_portal", "麦斯威尔之门", "Maxwell's Door", "冒险模式入口", "AdventurePortalLayout"]
tags: [prefab, worldgen, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/adventure_portal.lua", "prefablist.lua", "prefabs/forest.lua", "entityscript.lua", "languages/chinese_s.po", "map/layouts.lua", "map/static_layouts/adventure_portal_layout.lua", "map/rooms/test.lua", "map/graphnode.lua", "componentactions.lua", "components/activatable.lua", "actions.lua", "stategraphs/SGwilson.lua", "gamelogic.lua", "saveindex.lua", "prefabs/diviningrod.lua", "standardcomponents.lua", "main.lua", "debugkeys.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 麦斯威尔之门（adventure_portal）

## 快速判断

- 这是留有 Lua 工厂的旧冒险门。工厂在端分界之前隐藏实体，排定零秒移除任务，构造时没有加 `Network`。直接生成该注册也会走同一清理路径。[实体初始化与移除](../../../raw/current/scripts/prefabs/adventure_portal.lua#L42-L70)
- 对 Steam build 26797476 的 `raw/current/scripts` 内 `*.lua` 按字面搜 `AdventurePortalLayout` 和 `TEST_ROOM`，两键各只有一处登记或定义。原版关卡、任务、任务集与房间布点表均没有引用这两个键，布局和测试房间预算未接入这些静态配置。[布局登记](../../../raw/current/scripts/map/layouts.lua#L691-L695)、[测试房间](../../../raw/current/scripts/map/rooms/test.lua#L68-L84)

## 注册与构造

| 注册名 | 工厂与端分界 | 游戏名与证据 |
|---|---|---|
| `adventure_portal` | `fn` 建 Transform、AnimState、SoundEmitter、地图图标与障碍碰撞，隐藏并排定移除。`SetPristine` 后只有主模拟继续挂组件 | 简中「麦斯威尔之门」取 `STRINGS.NAMES.ADVENTURE_PORTAL`。[工厂](../../../raw/current/scripts/prefabs/adventure_portal.lua#L42-L73)、[实际注册](../../../raw/current/scripts/prefabs/adventure_portal.lua#L112)、[名称键选择](../../../raw/current/scripts/entityscript.lua#L840-L844)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L341240-L341242) |

`prefablist` 保留加载条目，地表世界工厂也将其列入依赖。布局有 `adventure_portal` 对象，测试房间在房间自身的 `countprefabs` 设置数量 1。数量字段由节点布点器消费，前提是房间实际进入拓扑及后续布点。[加载](../../../raw/current/scripts/prefablist.lua#L13)、[依赖](../../../raw/current/scripts/prefabs/forest.lua#L223-L225)、[布局对象](../../../raw/current/scripts/map/static_layouts/adventure_portal_layout.lua#L75-L82)、[房间预算](../../../raw/current/scripts/map/rooms/test.lua#L68-L84)、[节点读取预算](../../../raw/current/scripts/map/graphnode.lua#L340-L372)

按实体名补查的调试键在 `CHEATS_ENABLED` 时加载。它遍历已有实体，找到名单里的实体才移动角色。探测杖也从已有实体建立追踪列表。这两个入口的处理对象都是现存的门。[调试键加载](../../../raw/current/scripts/main.lua#L540-L546)、[调试键消费](../../../raw/current/scripts/debugkeys.lua#L852-L871)、[探测杖目标](../../../raw/current/scripts/prefabs/diviningrod.lua#L24-L46)

## 动作与旧冒险确认

- 工厂把 `activatable.inactive` 与 `quickaction` 设为 true，通用场景选择器会按 `inactive` 标签给出 `ACTIVATE` 候选，动作执行时调用组件的 `CanActivate` 和 `DoActivate`。正常生成实体会先按工厂计划隐藏并移除，旧动作接线留在源码里。[工厂接线](../../../raw/current/scripts/prefabs/adventure_portal.lua#L104-L112)、[候选](../../../raw/current/scripts/componentactions.lua#L142-L156)、[执行](../../../raw/current/scripts/actions.lua#L3096-L3107)、[状态与回调](../../../raw/current/scripts/components/activatable.lua#L48-L69)
- 旧回调请求暂停并打开冒险确认框。拒绝则关闭弹窗、恢复并重新设为可激活。确认则关闭弹窗、恢复、请求进入 `teleportato_teleport` 表现状态，5 秒后尝试调用 `SaveGameIndex:StartAdventure`，其完成回调才请求重载槽位。`SaveGameIndex` 由 `SaveIndex()` 创建，本快照的 `saveindex.lua` 未定义 `StartAdventure`。角色表现状态能锁控制、隐藏 HUD 和播动画，退出时恢复控制、HUD 和受伤，状态内部没有切关动作。[旧回调](../../../raw/current/scripts/prefabs/adventure_portal.lua#L9-L39)、[索引实例](../../../raw/current/scripts/gamelogic.lua#L1260-L1263)、[存档槽方法](../../../raw/current/scripts/saveindex.lua#L400-L402)、[角色状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15272-L15303)

## 关联机制导航

| 对象 | 接线与适用范围 | 证据 |
|---|---|---|
| `inspectable`、`playerprox` | 主模拟记录查看。接近 4、离开 5 的回调配置开合动画与声效 | [组件](../../../raw/current/scripts/prefabs/adventure_portal.lua#L72-L102) |
| `activatable` | 主模拟设置旧确认回调，`quickaction` 增设快速激活标签 | [挂载](../../../raw/current/scripts/prefabs/adventure_portal.lua#L104-L107)、[标签](../../../raw/current/scripts/components/activatable.lua#L1-L11) |
| `MakeObstaclePhysics` | 实体初始化时添加障碍碰撞与 `blocker` 标签 | [调用](../../../raw/current/scripts/prefabs/adventure_portal.lua#L54-L60)、[helper](../../../raw/current/scripts/standardcomponents.lua#L658-L677) |
| 探测杖 `diviningrod` | 初建目标列表时按 prefab 名收录门，再过滤无效及 limbo 实体 | [目标查询](../../../raw/current/scripts/prefabs/diviningrod.lua#L24-L46) |

[[reference/prefabs/teleportato|木制装置与探测杖底座]] 记录另一条旧传送入口的装配、激活和确认边界。

## 验证记录

- 源码审阅 2026-11-28，Steam build 26797476。覆盖实际注册、原版 Lua 中布局与房间键的字面引用、调试与追踪消费者、隐藏清理、通用动作及旧确认调用。
- 检索限于原版 Lua 字面量。模组改图、运行期拼名和引擎内部调用不在覆盖范围。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-water-and-passage-index|水域、船具与通道]]。
