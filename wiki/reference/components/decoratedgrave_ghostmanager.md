---
title: "decoratedgrave_ghostmanager"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "装饰墓碑的守墓幽灵世界管理器：在已追踪且激活 wendy_gravestone_1 的玩家附近限量生成大惊吓，按最近可见存活玩家距离排队消散，并在幽灵移除后启动补生等待。"
aliases: ["decoratedgrave_ghostmanager", "装饰墓碑幽灵管理器", "守墓幽灵", "graveguard_ghost 调度"]
tags: [component, lifecycle, callback]
dst_build: "steam-buildid:27519578"
sources: ["components/decoratedgrave_ghostmanager.lua", "prefabs/forest.lua", "prefabs/cave.lua", "prefabs/gravestone.lua", "tuning.lua", "stategraphs/SGghost.lua", "simutil.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# decoratedgrave_ghostmanager

## 快速判断

- 职责与适用。挂在 forest 与 cave 世界实体的服务端组件。更新运行时每秒检查登记墓碑，为已追踪且激活 `wendy_gravestone_1` 的玩家在约 15 距离内限量生成 `graveguard_ghost`，每位符合资格玩家的附近额度为 4。最近玩家距离的退场检查单独进行。 [构造与周期](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L7-L15) · [生成判定](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L159-L198) · [距离清理](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L203-L214) · [额度](../../../raw/current/scripts/tuning.lua#L8641)
- 优先使用：墓碑侧只需在完成装饰时调 `RegisterDecoratedGrave(grave)`；距离清理或取消登记时，管理器以 `_despawn_queued` 交给幽灵行为树处理退场。[登记](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L131-L143) [标暗](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L54-L62)
- 退场与补生。离最近可见存活玩家超过 20.0001，或找不到可见存活玩家时，管理器标记待消散。死亡事件由[[reference/stategraphs/SGghost|幽灵状态图]]处理。幽灵实际移除后，按仍存活或已死分别等 5 秒或一个游戏日再尝试重置墓碑条目。 [距离标记](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L203-L214) · [死亡切态](../../../raw/current/scripts/stategraphs/SGghost.lua#L41-L43) · [移除后的等待](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L181-L193) · [玩家候选](../../../raw/current/scripts/simutil.lua#L64-L85)
- 启停与持久化。登记表不落盘，墓碑载入后重新登记。第一个追踪的幽灵友好玩家入场、或登记首墓，都能启动更新。追踪玩家离场时，匹配后删除并立即返回。即使删掉最后一名，后面的空表停更检查也不会在这次调用执行。 [玩家入场与离场](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L85-L115) · [首墓启动](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L131-L143)

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `RegisterDecoratedGrave(grave)` | 墓碑实体 | 幂等登记为 `false`（"已知但无幽灵"），首条登记时启动更新；监听墓碑 `onremove` 自动注销并清最后一条时停更。[登记](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L131-L143) · [墓碑调用](../../../raw/current/scripts/prefabs/gravestone.lua#L121) |
| `UnregisterDecoratedGrave(grave)` | 墓碑实体 | 转发到移除处理：幽灵标暗、注销监听、空表停更；未登记早退。([decoratedgrave_ghostmanager.lua:145-149](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L145-L149) |
| `OnUpdate(dt)` | 组件更新，内部每秒节流 | 对每位已追踪且技能已生效的玩家，附近未到 4 只时为遍历遇到的第一块可用墓碑生成 `graveguard_ghost`，绑定墓碑并记录实体。玩家循环之后，对登记幽灵另查最近可见存活玩家距离。 [生成循环](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L151-L198) · [距离清理](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L203-L214) |
| 幽灵生命周期 | `false → 幽灵实体 → 等待任务` | 幽灵 `onremove` 对仍有效的墓碑按幽灵是否死亡安排不同等待，并直接写入任务句柄。写入时不调用旧任务的取消方法。任务结束只检查当前值是否仍为没有 `prefab` 字段的表，无句柄身份比较，通过则改回 `false`。 [移除回调](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L181-L193) · [等待参数](../../../raw/current/scripts/tuning.lua#L8641-L8643) |
| 距离常数 | 私有常量 | `SPAWN_DISTANCE = 15.0001`（生成）、`DESPAWN_DISTANCE = 20.0001`（无合格近邻时排队）、`UPDATE_RATE = 1` 秒。([decoratedgrave_ghostmanager.lua:13-15](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L13-L15) |

## 典型接入

### 让自定义墓碑类建筑接入守墓幽灵

- 前提与选择：宿主世界为 forest 或 cave（组件仅这两处挂载，[forest.lua:732](../../../raw/current/scripts/prefabs/forest.lua#L732)、[cave.lua:575](../../../raw/current/scripts/prefabs/cave.lua#L575）；自定义实体需接受 `graveguard_ghost:LinkToHome` 的家园协议并响应 `_despawn_queued` 标记。
- 生效与撤销：登记后纳入生成与距离检查。移除墓碑时，组件通过 `onremove` 自动注销。
- 原版依据：装饰完成时机见 [gravestone.lua:121](../../../raw/current/scripts/prefabs/gravestone.lua#L121)（在 petal_decay／evilflower 计时器一并启动处）。

```lua
-- 自定义墓碑 prefab，服务端在"完成装饰"时调用一次：
if TheWorld.components.decoratedgrave_ghostmanager ~= nil then
    TheWorld.components.decoratedgrave_ghostmanager:RegisterDecoratedGrave(inst)
end
-- 幽灵侧进入待消散后，行为树先判断实际是否跟随，再处理退场。
```

- 调整与验证：数量上限与死亡冷却分别由 `WENDYSKILL_GRAVESTONE_GHOSTCOUNT`／`WENDYSKILL_GRAVEGHOST_DEADTIME` 控制；用 `GetDebugString()` 查墓碑与幽灵计数。

## 常见陷阱与限制

- 玩家资格检查在每轮更新而非入场时（([decoratedgrave_ghostmanager.lua:160-161](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L160-L161) 注释说明技能晚于入场生效）：刚入场的温蒂要等下一秒轮询。
- 幽灵上限按"距该温蒂 15 距内"统计而非组件登记总数：多名温蒂各自结算自己附近的 4 只额度（([decoratedgrave_ghostmanager.lua:162-170](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L162-L170)）。
- `_decorated_graves` 值混用 `false`／幽灵实体／定时任务句柄三种类型，外部遍历该内部表需按 `type(...) == "table" and ghost.prefab` 判别（([decoratedgrave_ghostmanager.lua:33-41](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L33-L41)）。
- 生成距离按组件登记的墓碑全集计算，不查遮挡与可行走性，封闭空间内幽灵可能落在墙另一侧（([decoratedgrave_ghostmanager.lua:43-52](../../../raw/current/scripts/components/decoratedgrave_ghostmanager.lua#L43-L52)）。

## 验证记录

- 源码审阅：2026-10-28，steam-buildid:26230496，通读组件全文；核验 forest/cave 双挂载、gravestone.lua 登记时机与两处调谐值。 以 Steam build 26474873 补核更新启停、死亡事件及补生等待。
- 游戏运行：未运行。
- 结构检查：未执行。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。
- 2026-11-08 build 26474873：本页随版本迁移升版（锚点迁移 1 处），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-08）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
