---
title: "岩石巢穴（critterlab）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "岩石巢穴提供领养科技，制作时用材料换取加入玩家宠物池的小动物。核对配方、宠物槽、皮肤要求和遗弃动作。"
aliases: ["critterlab","岩石巢穴","Rock Den","宠物领养","领养小动物","遗弃小动物","宠物巢穴","critterlab_fantasy","神秘洞穴","critterlab_gothic","繁殖巢穴"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/critterlab.lua","languages/chinese_s.po","map/tasks/dst_tasks_forestworld.lua","map/rooms/forest/terrain_forest.lua","constants.lua","tuning.lua","recipes.lua","recipes_filter.lua","components/prototyper.lua","components/builder.lua","components/petleash.lua","prefabs/player_common.lua","prefabs/critters.lua","componentactions.lua","actions.lua","prefabs/skinprefabs.lua","prefabskins.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 岩石巢穴（critterlab）

## 快速判断

- 职责与适用：岩石巢穴是地表自然布置的领养站，提供 `ORPHANAGE = 1`。玩家通过制作栏交材料，产物直接成为该玩家登记的宠物。普通领养配方有八项，另外两项要求皮肤。[布点](../../../raw/current/scripts/map/rooms/forest/terrain_forest.lua#L183-L190)、[科技树](../../../raw/current/scripts/tuning.lua#L1326-L1328)、[配方](../../../raw/current/scripts/recipes.lua#L819-L829)、[领养回调](../../../raw/current/scripts/prefabs/critters.lua#L291-L328)
- 优先使用：排查不能领养时，先看原型科技和宠物池，再按解锁或皮肤条件检查配方。[依据](../../../raw/current/scripts/prefabs/critters.lua#L291-L328)
- 重要副作用：制作时，宠物池满或已登记带 `critter` 标签的宠物，都会触发 `HASPET`。在巢穴可用时可以右键自己的相应宠物，执行遗弃并从自己的宠物池移除。[制作门槛](../../../raw/current/scripts/components/builder.lua#L657-L682)、[动作收集](../../../raw/current/scripts/componentactions.lua#L331-L347)、[遗弃执行](../../../raw/current/scripts/actions.lua#L4219-L4236)
- 修改边界：巢穴提供领养科技。实际宠物登记和遗弃分别由配方与动作结算，宠物的独立行为另查主体。[入口](../../../raw/current/scripts/actions.lua#L4219-L4236)

## 注册与构造

| 注册 | 构造与落点 |
|---|---|
| `critterlab`、岩石巢穴 | 工厂唯一返回。地图任务引入 `CritterDen` 房间，房间配置给一处巢穴。客户端有障碍碰撞、地图图标和 `prototyper` 等标签，主模拟接检查、制作站和作祟组件。[简中键](../../../raw/current/scripts/languages/chinese_s.po#L344570-L344572)、[工厂](../../../raw/current/scripts/prefabs/critterlab.lua#L25-L74)、[任务](../../../raw/current/scripts/map/tasks/dst_tasks_forestworld.lua#L23-L31)、[房间](../../../raw/current/scripts/map/rooms/forest/terrain_forest.lua#L183-L190) |

普通范围扫描用 4 单位，`builder` 选择扫描结果中首个符合条件的制作站作为当前站并复制其科技树。岩石巢穴被选为玩家当前原型站时，`TurnOn` 将玩家加入使用者集合。第一名使用者加入时开启循环声和随机近距动画，最后一名退出时停止。[距离](../../../raw/current/scripts/tuning.lua#L344)、[制作站选择](../../../raw/current/scripts/components/builder.lua#L235-L274)、[使用者集合](../../../raw/current/scripts/components/prototyper.lua#L36-L64)、[设施表现](../../../raw/current/scripts/prefabs/critterlab.lua#L6-L23)

## 领养怎样结算

1. 常规制作菜单按可用科技和材料选择 `ORPHANAGE_ONE` 配方。各配方标记 `nounlock`，领养后不会永久学会。比如 `critter_lamb_builder` 需要 1 个钢丝绵与 1 份鳄梨酱。除常规八项外，另有 `critter_bulbin_builder` 与 `critter_eets_builder` 两项带 `unlocks_from_skin`。菜单会校验皮肤请求，这两项进入制作时必须带皮肤。[分类](../../../raw/current/scripts/constants.lua#L1549)、[科技门槛](../../../raw/current/scripts/constants.lua#L1271)、[配方清单](../../../raw/current/scripts/recipes.lua#L820-L829)、[界面清单](../../../raw/current/scripts/recipes_filter.lua#L603-L613)、[菜单执行](../../../raw/current/scripts/components/builder.lua#L1041-L1088)、[制作门槛](../../../raw/current/scripts/components/builder.lua#L657-L682)
2. 结算前查玩家的 `petleash`。没有组件、通用池满、池内已有带 `critter` 的宠物，任一成立都返回 `HASPET`。玩家通用上限为 1，十种领养宠物均走通用池；物种配额只对单独配置的注册生效。[制作门槛](../../../raw/current/scripts/components/builder.lua#L657-L682)、[玩家上限](../../../raw/current/scripts/prefabs/player_common.lua#L2807-L2811)、[宠物池](../../../raw/current/scripts/components/petleash.lua#L47-L84)
3. 制作消耗材料后，临时 `*_builder` 查玩家身边的步行落点，找不到就回退到玩家坐标，调用玩家的 `SpawnPetAt` 后移除自身。成功生成并登记的小动物跟随玩家，其存档由玩家的 `petleash` 保存。[消耗与建成](../../../raw/current/scripts/components/builder.lua#L799-L833)、[临时产物](../../../raw/current/scripts/prefabs/critters.lua#L291-L328)、[生成及登记](../../../raw/current/scripts/components/petleash.lua#L143-L205)、[保存与恢复](../../../raw/current/scripts/components/petleash.lua#L274-L305)

## 遗弃与设施的距离

玩家右键属于自己的跟随者，且目标没有 `noabandon` 时，动作收集先判断寄居蟹奶奶商店的移交分支；其余满足 `ORPHANAGE > 0` 的情况才提供 `ABANDON`。主模拟执行时检查玩家的领养科技，若已失去科技，则允许玩家 10 单位内仍有带 `critterlab` 标签的实体作为兜底。已登记的目标随后从该玩家池里移除，由玩家回调移除实体。[动作收集](../../../raw/current/scripts/componentactions.lua#L331-L347)、[执行距离](../../../raw/current/scripts/actions.lua#L4219-L4236)、[解除登记](../../../raw/current/scripts/components/petleash.lua#L242-L250)、[移除回调](../../../raw/current/scripts/prefabs/player_common.lua#L1514-L1527)

## 关联机制导航

| 对象 | 本设施如何使用 | 入口与证据 |
|---|---|---|
| `prototyper`、`builder`、`petleash` | 提供领养科技、结算材料、登记和移除宠物 | [[reference/components/prototyper]]、[[reference/components/builder]]、[[reference/components/petleash]]。[设施接线](../../../raw/current/scripts/prefabs/critterlab.lua#L61-L69)、[制作门槛](../../../raw/current/scripts/components/builder.lua#L657-L682) |
| `critters.lua` 的两类注册 | 十种临时制作产物各对应一种小动物。领养对象、生成失败和喂食见小宠物主体 | [[reference/prefabs/critters|可领养小宠物]]、[[reference/components/crittertraits]]、[[reference/prefabs/steelwool]]、[[reference/prefabs/houndstooth]]、[[reference/prefabs/crockpot-guacamole-and-veggie-omlet]]。[注册清单](../../../raw/current/scripts/prefabs/critters.lua#L370-L389) |
| `critterlab_fantasy`、`critterlab_gothic` | 巢穴外观，简中为神秘洞穴、繁殖巢穴，注册由皮肤工厂提供 | [工厂](../../../raw/current/scripts/prefabs/skinprefabs.lua#L3552-L3572)、[基底映射](../../../raw/current/scripts/prefabskins.lua#L608-L609)、[神秘洞穴](../../../raw/current/scripts/languages/chinese_s.po#L398495-L398497)、[繁殖巢穴](../../../raw/current/scripts/languages/chinese_s.po#L398500-L398502) |

## 验证记录

- 核验唯一注册、简中、地图布置、科技入口、皮肤限定配方、宠物池门禁、建成与遗弃的主模拟结果。
- 未覆盖每种小动物独有行为、皮肤取得方式和多人并发领养的画面。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-settlements-index|聚落与巢穴设施]]。
