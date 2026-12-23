---
title: "岩浆池与岩浆池岩石（lava_pond、lava_pond_rock）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "岩浆池是龙蝇场地的静态障碍、热源和烤制点。它对碰到的合格可燃实体调用点燃，并另走范围传播与火伤。池边岩石是随池布置的可检视外观实体。"
aliases: ["lava_pond", "lava_pond_rock", "lava_pond_rock2", "lava_pond_rock3", "lava_pond_rock4", "lava_pond_rock5", "lava_pond_rock6", "lava_pond_rock7", "岩浆池", "岩浆池岩石", "龙蝇岩浆池", "岩浆池烤制", "岩浆池火伤", "岩浆池点燃"]
tags: [prefab]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lava_pond.lua", "prefabs/dragonfly_spawner.lua", "components/burnable.lua", "components/cooker.lua", "components/propagator.lua", "standardcomponents.lua", "actions.lua", "map/rooms/forest/DLCrooms.lua", "map/layouts.lua", "map/static_layouts/dragonfly_arena.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
size_class: simple
status: active
---

# 岩浆池与岩浆池岩石（lava_pond、lava_pond_rock）

## 快速判断

- 岩浆池以静态碰撞阻挡物品、角色和巨型生物。主模拟分别处理接触点燃、范围火伤和持物烤制，判据分属 `OnCollide`、`propagator` 和 `cooker`。 [物理](../../../raw/current/scripts/standardcomponents.lua#L745-L757) · [碰撞回调](../../../raw/current/scripts/prefabs/lava_pond.lua#L89-L97) · [主模拟接线](../../../raw/current/scripts/prefabs/lava_pond.lua#L198-L210)
- 岩石是可检视的单独注册。池在零延时任务建立周边岩石并保存造型与偏移，读档按参数重建。其外观工厂没有采掘或掉落接线。 [岩石工厂](../../../raw/current/scripts/prefabs/lava_pond.lua#L13-L43) · [布置与读档](../../../raw/current/scripts/prefabs/lava_pond.lua#L45-L87) · [排程](../../../raw/current/scripts/prefabs/lava_pond.lua#L212-L222)

## 岩浆池

`lava_pond` 的简中名是「岩浆池」。原版地表 `DragonflyArena` 房间连接龙蝇布景，布局对象含该注册。公共端创建 1.95 半径的静态碰撞胶囊，设小地图图标、发光、岩浆表现和 `lava`／`antlion_sinkhole_blocker`／`cooker` 等标签。主模拟设碰撞回调与检视、供热、传播、烤制、作祟组件。 [主注册](../../../raw/current/scripts/prefabs/lava_pond.lua#L227-L235) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L347425-L347427) · [房间](../../../raw/current/scripts/map/rooms/forest/DLCrooms.lua#L60-L64) · [布局登记](../../../raw/current/scripts/map/layouts.lua#L899) · [布局对象](../../../raw/current/scripts/map/static_layouts/dragonfly_arena.lua#L113) · [公共构造](../../../raw/current/scripts/prefabs/lava_pond.lua#L145-L198) · [主模拟](../../../raw/current/scripts/prefabs/lava_pond.lua#L198-L222)

### 点燃、火伤与烤制

| 接入 | 生效条件与结果 |
|---|---|
| 接触点燃 | 碰撞双方有效、目标有 `burnable` 且无 `fueled` 时，池调用 `Ignite(true, inst)`。`burnable` 仍会排除已燃烧或带 `fireimmune` 的目标。 [碰撞入口](../../../raw/current/scripts/prefabs/lava_pond.lua#L89-L97) · [组件拒绝条件](../../../raw/current/scripts/components/burnable.lua#L352-L354) |
| 范围传播与火伤 | 池的 `propagator` 从初始化开始传播，热传播和火伤的基础半径均设为 5，春季按通用系数 0.67 缩短。传播可给接收热量的实体加热。火伤要求目标有 `propagator` 和 `health`、距离严格落在伤害范围内且未设不受热伤害，再调用 `DoFireDamage`。 [池侧设置](../../../raw/current/scripts/prefabs/lava_pond.lua#L204-L208) · [传播更新](../../../raw/current/scripts/components/propagator.lua#L183-L233) · [春季系数](../../../raw/current/scripts/tuning.lua#L2346) |
| 环境供热与烤制 | `heater.heat=500` 是热源配置。烤制走 `cooker`，要求物品可烤且通过 `CanCook`，成功结果来自物品的 `cookable:Cook`。 [两组件接线](../../../raw/current/scripts/prefabs/lava_pond.lua#L200-L210) · [动作门限](../../../raw/current/scripts/actions.lua#L2014-L2039) · [烤制消费](../../../raw/current/scripts/components/cooker.lua#L25-L50) |

### 龙蝇场地音频

池定位后发 `ms_registerlavapond`，龙蝇生成器在自身 40 距离内登记并转发交战更新。池用 `_isengaged` 同步，非专用端在交战态每秒按距池距离检查是否向本地玩家推送龙蝇音乐事件。该信号为场景表现，供热、接触点燃和范围传播各自独立接线。 [池侧登记和网络接收](../../../raw/current/scripts/prefabs/lava_pond.lua#L128-L141) · [距离与事件](../../../raw/current/scripts/prefabs/lava_pond.lua#L101-L125) · [联网字段与接收](../../../raw/current/scripts/prefabs/lava_pond.lua#L182-L198) · [生成器转发](../../../raw/current/scripts/prefabs/dragonfly_spawner.lua#L34-L59) · [登记距离](../../../raw/current/scripts/prefabs/dragonfly_spawner.lua#L118-L130)

## 岩浆池岩石

`lava_pond_rock` 的简中名是「岩石」。同厂另外注册 `lava_pond_rock2` 至 `lava_pond_rock7`，带编号的实例沿用基础键作为显示名，只更换动画序号。工厂本体仅接检视与作祟数值。池初次布置随机选 2～4 块，每块抽取外形和位置偏移，将实体父挂到池并取消子实体存档。池保存布置数据，若读档时生成任务尚未执行则取消此任务并按保存数据生成。 [岩石构造与命名](../../../raw/current/scripts/prefabs/lava_pond.lua#L13-L43) · [注册循环](../../../raw/current/scripts/prefabs/lava_pond.lua#L227-L235) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L347430-L347432) · [布置数据与保存分支](../../../raw/current/scripts/prefabs/lava_pond.lua#L45-L87)

## 验证记录

- 源码审阅（2026-11-21，Steam buildid 26474873）：岩浆池与岩石注册、场地布局、碰撞点燃、范围传播及烤制、交战转发与岩石存读档。
- 未覆盖引擎碰撞细节、地图其它布点、火伤防护的下游结算以及远端音效实测。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-natural-resources-index|野生采集物与地貌]]。
