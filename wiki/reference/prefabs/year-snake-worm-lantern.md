---
title: "蛇年假灯笼与生成器（yots_worm_lantern）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
size_class: simple
summary: "蛇年猎踪结算在蛇年神龛来源有效时可生成虫灯生成器。生成器尝试放置三盏借用红灯笼名称的假灯笼。假灯笼被操作、点燃或由附近生成器／同伴唤醒后替换成镀金洞穴蠕虫。"
aliases: ["yots_worm_lantern", "yots_worm_lantern_spawner", "蛇年假灯笼", "蛇年虫灯生成器", "猎踪虫灯"]
tags: [prefab, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/yots_worm_lantern.lua", "prefabs/yots_snakeshrine.lua", "prefabs/forest.lua", "prefabs/worm.lua", "components/hunter.lua", "components/activatable.lua", "componentactions.lua", "actions.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 蛇年假灯笼与生成器（yots_worm_lantern）

## 快速判断

- **职责与适用**。`yots_worm_lantern_spawner` 是地面猎踪的蛇年终点生成器。`yots_worm_lantern` 是可激活的诱饵，向玩家借用普通[[reference/prefabs/redlantern|红灯笼]]的名字与检视条目。[猎物生成](../../../raw/current/scripts/components/hunter.lua#L418-L437) · [灯笼构造](../../../raw/current/scripts/prefabs/yots_worm_lantern.lua#L63-L118)
- **优先使用**。查自然来源、单灯触发和群体唤醒见[生成与唤醒](#生成与唤醒)。活动配置的公共入口见 [[reference/prefabs/event-dependencies#世界活动启用|世界活动启用]]。[蛇年选择](../../../raw/current/scripts/components/hunter.lua#L369-L378)
- **重要副作用**。直接操作会立即把诱饵替换成[[reference/prefabs/worm#镀金洞穴蠕虫|镀金洞穴蠕虫]]。点燃会延迟触发换身。若换身时假灯仍燃烧，回调会尝试给新虫点火，此时新虫在带 `fireimmune` 的 `lure_exit` 状态中，点火被拦下。[替换与点燃](../../../raw/current/scripts/prefabs/yots_worm_lantern.lua#L23-L60) · [蠕虫译名](../../../raw/current/scripts/languages/chinese_s.po#L355975-L355977)
- **修改边界**。生成器、诱饵的激活和换身都在主模拟。附属光的闪烁和参数归 [[reference/prefabs/wormlight|灯具与生物光源附属光]]。[诱饵主端](../../../raw/current/scripts/prefabs/yots_worm_lantern.lua#L88-L118) · [生成器主端](../../../raw/current/scripts/prefabs/yots_worm_lantern.lua#L203-L236) · [光构造](../../../raw/current/scripts/prefabs/yots_worm_lantern.lua#L254-L284)

## 注册与构造

| 注册名 | 工厂与组件 | 表现与证据 |
|---|---|---|
| `yots_worm_lantern` | `worm_lantern_fn` 在双端建立联网实体、物品型碰撞和 `yots_worm` 标签。主端添加 `activatable`、`hauntable`、`inspectable` 和小型 `burnable`，生成并父挂 `yots_worm_lantern_light`。 | `GetActivateVerb` 返回 `FAKE_PICKUP`，工厂没有挂 `inventoryitem`。`SetPrefabNameOverride` 与 `inspectable:SetNameOverride` 均指向 `redlantern`，简中显示为红灯笼。[工厂](../../../raw/current/scripts/prefabs/yots_worm_lantern.lua#L63-L118) · [注册](../../../raw/current/scripts/prefabs/yots_worm_lantern.lua#L282-L284) · [借用译名](../../../raw/current/scripts/languages/chinese_s.po#L351325-L351327) |
| `yots_worm_lantern_spawner` | `worm_lantern_spawner_fn` 双端有 Transform 和 Network。主端调度生成、监听每盏灯的移除、以 `playerprox` 检测接近并存读有效子灯 GUID。 | 内部生成实体。“蛇年虫灯生成器”是用途描述。[工厂](../../../raw/current/scripts/prefabs/yots_worm_lantern.lua#L203-L235) · [注册](../../../raw/current/scripts/prefabs/yots_worm_lantern.lua#L282-L284) |

## 生成与唤醒

1. **猎踪结算**。地面世界挂 `hunter`。最终猎物落点有效后，`GetHuntedBeast` 在 `YOTS` 生效且登记了蛇年神龛来源时可返回生成器，供 `SpawnHuntedBeast` 实际生成。座狼活动和其神龛来源也有效时，两种活动候选各走一半概率。神龛供品的登记和撤销见 [[reference/prefabs/year-shrines-offerings#各族的消费者|各族的消费者]]。[世界装配](../../../raw/current/scripts/prefabs/forest.lua#L654-L663) · [神龛事件](../../../raw/current/scripts/prefabs/yots_snakeshrine.lua#L27-L74) · [有效条件](../../../raw/current/scripts/components/hunter.lua#L569-L575) · [猎物落点与生成](../../../raw/current/scripts/components/hunter.lua#L368-L438)
2. **放置诱饵**。生成器等待一帧，按 `YOTS_WORM_COUNT=3` 尝试在距中心 1～7.5 单位的取样半径内找可走偏移。每次只有找到偏移才实生成一盏，并登记移除监听。因此实际有 0～3 盏，取样半径也由 `FindWalkableOffset` 处理。[调度](../../../raw/current/scripts/prefabs/yots_worm_lantern.lua#L214-L228) · [次数](../../../raw/current/scripts/tuning.lua#L8615-L8616) · [尝试和登记](../../../raw/current/scripts/prefabs/yots_worm_lantern.lua#L124-L144)
3. **伪拾取与火**。`ACTIVATE` 要求灯可激活且没有闷燃／燃烧；直接触发会先给 15.01 单位内其他带 `yots_worm` 标签的灯调用 `PushActivate`，再立刻替换自身并令虫进入 `lure_exit`。点燃立即关闭激活，再等 2～3 秒走同一广播与替换路径。被广播的灯若仍可激活，会关闭激活并等 2～5 秒直接替换，自身这条定时回调不广播。[动作候选](../../../raw/current/scripts/componentactions.lua#L142-L155) · [执行门槛](../../../raw/current/scripts/actions.lua#L3096-L3108) · [激活和延时](../../../raw/current/scripts/prefabs/yots_worm_lantern.lua#L21-L60)
4. **玩家接近**。近阈值 7.5，远阈值 9.5。首次近身时排 8～12 秒任务，执行时若生成器休眠则中止。否则扫描生成器周围 10.0001 单位内带 `yots_worm` 标签的灯，使用同一 `PushActivate` 延时路径。扫描按标签和距离，跨生成器范围重叠时也能命中其他生成器的诱饵。[距离设定](../../../raw/current/scripts/prefabs/yots_worm_lantern.lua#L222-L228) · [玩家接近回调](../../../raw/current/scripts/prefabs/yots_worm_lantern.lua#L146-L163) · [标签](../../../raw/current/scripts/prefabs/yots_worm_lantern.lua#L78-L86)

## 常见陷阱与限制

- **动作结果与换身时机**。`on_activated` 换身后返回 `false`，所以 `ACTIVATE` 的返回值是失败，`activatable` 也不会补发成功用的 `onactivated` 事件。应沿换身路径判断产物。[动作执行](../../../raw/current/scripts/actions.lua#L3096-L3108) · [激活结果处理](../../../raw/current/scripts/components/activatable.lua#L58-L69) · [替换后返回值](../../../raw/current/scripts/prefabs/yots_worm_lantern.lua#L23-L45)
- **接近任务只登记一次**。`_player_nearby_task` 在该 Prefab 的近身回调里赋值，任务结束和休眠中止路径均未清空，所以本次实体上的后续近身不会另排任务。[任务分支](../../../raw/current/scripts/prefabs/yots_worm_lantern.lua#L146-L163)
- **生成器靠旧灯移除事件清退**。登记的最后一盏灯移除时，生成器才会在该回调内自删。读档有 `lanterns` 时先初始化空表抑制首帧重造，再用可解析的 GUID 接回监听。首轮零盏或读档所有 GUID 未解析时都不会触发这条自删路径。光实体的移除监听只清灯笼的 `_light` 引用。[存读档](../../../raw/current/scripts/prefabs/yots_worm_lantern.lua#L165-L233) · [光回调](../../../raw/current/scripts/prefabs/yots_worm_lantern.lua#L54-L56)

## 验证记录

- 源码审阅：2026-11-28，Steam buildid 26797476。核对两个主注册、借用的简中名、猎踪终点生成、落点失败、三种唤醒入口和 GUID 恢复。
- 未覆盖：按钮实显、宿主替换后父挂光的引擎回收，以及地图阻挡和存读档的实机表现。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/year-events-index|新年活动设施]]。
