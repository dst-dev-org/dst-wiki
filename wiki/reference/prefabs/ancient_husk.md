---
title: "远古遗骸（ancient_husk）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "远古地窖 mask1 的固定遗骸。一个注册按角色 ID 改动画、碰撞和远古织影者 NPC 的检视台词键，三件同房面具各自生成。"
aliases: ["ancient_husk", "远古遗骸", "远古地窖三具遗骸", "远古织影者检视遗骸", "鞘翅遗骸", "远见者遗骸", "工匠遗骸"]
tags: [prefab]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/ancient_husks.lua", "prefabs/vaultroom_defs.lua", "prefabs/vault_markers.lua", "components/virtualroomset.lua", "standardcomponents.lua", "components/inspectable.lua", "components/stalkerinspectable.lua", "brains/stalkerbrain.lua", "prefabs/stalker.lua", "components/stalkermanager.lua", "components/npc_talker.lua", "stategraphs/SGstalker.lua", "simutil.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 远古遗骸（ancient_husk）

## 快速判断

- 职责与适用：远古地窖的固定障碍与观察对象。房间布局放置侍女、石匠、建筑师三具遗骸，各自使用同一注册的不同 `id`。[注册与房间布点](../../../raw/current/scripts/prefabs/ancient_husks.lua#L74) · [房间布局](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L757-L768)
- 优先使用：玩家看物件名与普通检视走 `ancient_husk`，查三个位置和同房面具看[房间布置与存读档](#房间布置与存读档)，查远古织影者的响应看[织影者如何检视](#织影者如何检视)。[简中名称与玩家检视文本](../../../raw/current/scripts/languages/chinese_s.po#L341400-L341402) · [威尔逊描述](../../../raw/current/scripts/languages/chinese_s.po#L8330-L8332)
- 重要副作用：修改 `id` 还会切换专用 NPC 检视键。三个键各有自己的对话和世界记录。[宿主键](../../../raw/current/scripts/prefabs/ancient_husks.lua#L13-L25) · [键的消费](../../../raw/current/scripts/brains/stalkerbrain.lua#L369-L389)
- 修改边界：构造保留碰撞、玩家检视与 NPC 检视。工厂的完整主模拟装配没有容器、采集、锤拆或面具掉落回调。本文覆盖三种 ID、布局和直接台词消费者，面具取得后如何使用另见[[reference/prefabs/hats-event|面具与帽子]]。[完整装配](../../../raw/current/scripts/prefabs/ancient_husks.lua#L38-L71)

## 注册与构造

| 注册名／形态 | 工厂与端分界 | 差异与证据 |
|---|---|---|
| `ancient_husk` 远古遗骸 | 唯一的 `Prefab` 返回项。Transform／AnimState／Network、静态碰撞、`structure` 与 `statue` 标签在 `SetPristine` 前。主模拟随后挂两个检视组件，公布 `SetId` 与存读档回调。 | `ancient_husk` bank/build，默认 `id="handmaid"` 并播放 `husk_handmaid`。原版三种 ID 共用简中名“远古遗骸”。[工厂](../../../raw/current/scripts/prefabs/ancient_husks.lua#L38-L71) · [注册](../../../raw/current/scripts/prefabs/ancient_husks.lua#L74) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L341400-L341402) |

### 房间布置与存读档

`vault_markers` 为远古地窖的 `virtualroomset` 注入布局定义。进入布置新房间的路径时，组件先应用地板，然后调用 `CreateRoomEntities`。下表是 `mask1` 布局实际在房间原点 `(x, z)` 周围创建的对象，面具各自是独立的地面实体。[布局装配](../../../raw/current/scripts/prefabs/vault_markers.lua#L288-L299) · [布置回调](../../../raw/current/scripts/components/virtualroomset.lua#L1143-L1160) · [三件遗骸与面具](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L757-L768)

| ID | 遗骸落点与动画 | 独立生成的附近面具 |
|---|---|---|
| `handmaid` | `(x, z + TILE_SCALE)`，`husk_handmaid`。碰撞胶囊默认半径 1、高度 2。 | `mask_ancient_handmaidhat` 鞘翅面具 |
| `mason` | `(x - 2.5 × TILE_SCALE, z)`，`husk_mason`。设置后胶囊半径 1.3、高度 2。 | `mask_ancient_masonhat` 工匠面具 |
| `architect` | `(x + 2.5 × TILE_SCALE, z)`，`husk_architect`。设置后胶囊同为 1.3 × 2。 | `mask_ancient_architecthat` 远见者面具 |

`SetId` 在 ID 变化时刷新动画，半径 1.3 只在新 ID 不是 `handmaid` 时设置。对现存大遗骸主动改回 `handmaid` 会换动画，原胶囊不会在这个回调复位。存档只写非默认 ID，载入有 ID 时调用同一个 setter。无 ID 的原版存档使用新实体工厂的默认值与默认碰撞。[更新及存读档](../../../raw/current/scripts/prefabs/ancient_husks.lua#L17-L36) · [障碍 helper](../../../raw/current/scripts/standardcomponents.lua#L658-L669)

### 织影者如何检视

1. 玩家侧 `inspectable` 提供检查入口和 `inspectable` 标签。远古织影者 NPC 另从 `stalkerinspectable:GetName` 取 `ANCIENT_HUSK_<大写 ID>` 作为自己的对话键。玩家的 `DESCRIBE.ANCIENT_HUSK` 和三组 `STALKER_NPC_INSPECT` 文本各自读取。[两组件接线](../../../raw/current/scripts/prefabs/ancient_husks.lua#L61-L69) · [标签](../../../raw/current/scripts/components/inspectable.lua#L1-L7) · [键返回](../../../raw/current/scripts/components/stalkerinspectable.lua#L10-L17) · [三组简中对话键](../../../raw/current/scripts/languages/chinese_s.po#L422864-L422952)
2. `stalker_npc` 的 Brain 在 NPC 分支从自身 16 单位范围扫描，纳入 `inspectable` 或 `shadow`，排除 `NOCLICK`。遗骸需可见且未处于 `INLIMBO`，遗骸周围严格小于 22 单位需有可见活玩家，所在兴趣区域如果要求先说地区台词还须已有记录，当前键也须尚未记为检视过。节点靠近后再次检查，合格则提交对应台词。[扫描与复查](../../../raw/current/scripts/brains/stalkerbrain.lua#L348-L399) · [活玩家查询](../../../raw/current/scripts/simutil.lua#L64-L80) · [走近与发起对话](../../../raw/current/scripts/brains/stalkerbrain.lua#L451-L466) · [检视节点](../../../raw/current/scripts/brains/stalkerbrain.lua#L497-L509)
3. NPC 把 `inspect.<键>` 转成字符串表路径，由 `npc_talker` 按顺序排入台词，谈话状态定时继续取队列。发出最后一条时，完成回调挂下一次 `newstate` 监听。届时仍有 Brain 且不同时带 `talking` 和 `idle` 时，用当时检视目标的专用键写 `inspected_<键>`，再撤监听。记录归所在世界的管理器，可跨 NPC 实例与存档保留。在同一世界再遇相同 ID 时，已有记录让检视候选检查跳过该键。[提交与存取](../../../raw/current/scripts/prefabs/stalker.lua#L1694-L1727) · [排队与末条回调](../../../raw/current/scripts/components/npc_talker.lua#L63-L87) · [播出](../../../raw/current/scripts/components/npc_talker.lua#L105-L129) · [谈话状态](../../../raw/current/scripts/stategraphs/SGstalker.lua#L1637-L1658) · [下一状态记录](../../../raw/current/scripts/brains/stalkerbrain.lua#L402-L418) · [世界保存](../../../raw/current/scripts/components/stalkermanager.lua#L50-L57) · [世界读写档](../../../raw/current/scripts/components/stalkermanager.lua#L82-L94)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 生效条件 | Wiki／源码入口 |
|---|---|---|---|
| 组件 `inspectable` | 玩家普通检视和 Brain 候选的 `inspectable` 标签。 | 主模拟装配，使用通用描述入口。 | [[reference/components/inspectable|玩家检视]] · [组件行为](../../../raw/current/scripts/components/inspectable.lua#L67-L82) |
| 组件 `stalkerinspectable` | 把 ID 转成专用观察键，组件本身不添加同名标签。 | 主模拟。 | [[reference/components/stalkerinspectable|NPC 检视名称（历史机制入口）]] · [本版组件](../../../raw/current/scripts/components/stalkerinspectable.lua#L1-L17) |
| 房间与三件面具 | 房间回调同次创建遗骸与三件可拾取面具，各自放到指定位置。 | `mask1` 新房间布置。 | [[reference/prefabs/hats-event|三件远古面具]] · [房间回调](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L757-L768) |
| 关联 Prefab `stalker_npc` | 装 `SGstalker` 与 `stalkerbrain`，从附近遗骸读台词键。 | 同版 NPC 变体，须通过上述检视门禁。 | [[reference/prefabs/stalker#地表生长与-npc-交互|远古织影者 NPC]] · [[reference/prefabs/fossil_stalker#献心与召唤|奇异的骨架的召唤入口]] · [图与 Brain 接线](../../../raw/current/scripts/prefabs/stalker.lua#L1493-L1508) · [NPC 注册](../../../raw/current/scripts/prefabs/stalker.lua#L1796-L1799) |

## 验证记录

- 2026-11-21 源码审阅，Steam build 26474873。核单注册、简中名、三种 ID、障碍半径、房间布点、同房面具与 NPC 检视链。
- 游戏未运行。未覆盖虚拟房间传送调度、碰撞在各客户端的即时表现、多玩家或打断台词时的观察结果。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-ruins-index|远古科技与遗迹设施]]。
