---
title: "penguinspawner"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "冬季企鹅族群世界管理器：冬季在玩家附近近水陆地选址建立族群（含冰面与冰岩），非冬季清场，月岛区域生成变异企鹅。"
aliases: ["企鹅生成", "企鹅族群", "penguinspawner 组件"]
tags: [component, ai]
dst_build: "steam-buildid:27519578"
size_class: standard
sources: ["components/penguinspawner.lua", "prefabs/forest.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# penguinspawner

## 快速判断

- 职责与适用：forest 世界主机组件（:14 断言；prefabs/forest.lua:654）；仅在 `iswinter` 且冬季剩余 >3 天时尝试建群（:333）。
- 优先使用：组件自动运行。冰岩数量上限在构造时读取 `TUNING.PENGUINS_DEFAULT_NUM_BOULDERS`，默认 7（:36，tuning.lua:6046）。
- 重要副作用：每群生成 `penguin_ice` 冰面，再尝试放置 `rock_ice`。目标数从上限的一半向下取整到上限间抽取，默认 3–7 块，找点失败可少于目标数（remove_on_dryup，:286-321）；企鹅记 rookery/home 到 knownlocations（:489-490）。
- 修改边界：`seasontick` 非冬季即清空族群、移除冰面并归零计数（:436-453）；群上限 `PENGUINS_MAX_COLONIES`(5)+buffer(1)，全场企鹅上限 = 群均规模 × (5+1)（:32-34）。

## 关键接口

| 接口/字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `AddToColony` | `(colonyNum, pengu) -> nil` | 注册成员、计数、监听 death/onremove、记巢点并刷新变异状态（:475-494）。 |
| `SpawnModeNever/Light/Normal/Med/Heavy` | `() -> nil` | 全部为空的 deprecated 桩（:496-514），调用无效果。 |
| `OnSave`/`OnLoad` | 常规存取 | 只存族群 rookery 坐标、is_mutated 与 numspawned（:519-535）；载入重建 `penguin_ice`，成员表清空待回归，未直接读回 numspawned（:396-413）。 |
| 选址（局部） | `FindSpawnLocationForPlayer`/`EstablishColony` | 玩家 6 半径找非地面点再筛邻水地皮、地面与 Pathfinder 通达性（:43-104）。新群依次在 50、40 半径找位：距水、距建筑 20（`PENGUINS_MIN_DIST_FROM_STRUCTURES`）、距他群 60（:206-281）。 |
| 轮询（局部） | `TryToSpawnFlock` | 每隔 `5 / max(活跃玩家数, 1)` 秒轮到下一名玩家（:29、:385-394）；全局冷却 `PENGUINS_SPAWN_INTERVAL`=30s（:361-364）、距上次落点 `MIN_SPAWN_DIST`=相机视距（:354-359）。 |

## 关键流程：一次建群

1. 门禁：冬季剩余 >3 天、群数 ≤ 上限、鸟数未满、冷却结束、玩家不在旧落点附近（:331-364）。
2. 选址：在玩家周围半径 6 找非地面点，再以该点为中心在半径 2 找上岸点。`FindLandNextToWater` 在临时地皮中只允许 `WORLD_TILES.FARMING_SOIL` 继续，农田仍须通过地面和路径检查（:1-3、:43-104）。
3. 建群：距旧巢的平方小于 `50² + 60`、现有成员数不超过 `12 - 群规模 × 0.8` 且路径通达时复用该群（:258-271）；否则新建——月岛判定 `Map:IsInLunacyArea` + `TUNING.SPAWN_MOON_PENGULLS` 决定变异群（:285，tuning.lua:9120），生成冰面与按扇区散布的冰岩（:283-321）。
4. 生成：默认以 `PENGUINS_FLOCK_SIZE`=9 ±3 抽目标数，已生成数加本轮已安排数达到 9 时停止安排。逐只延迟 1±1s 生成（:183-203）；变异群生成 `mutated_penguin`（:167-170）。
5. 变异状态：群内 `mutated_penguin` 过半即整群标记变异并换小地图图标（:124-145）。

## 典型接入

### 理解/调整企鹅生成参数

- 前提与选择：群规模、群数和冰岩上限等在构造时从 TUNING 读取（:27-36，tuning.lua:6040-6046），需在此之前调整；组件本身无公开配置接口。
- 生效与撤销：`SpawnMode*` 系列已废弃，不要指望它们改密度；实际门禁在 `TryToSpawnFlockForPlayer`（:331-364）。
- 原版依据：prefabs/forest.lua:654。

```lua
-- 只读示例：查询企鹅压力（调试）
local function GetPenguinPressure()
    local mgr = TheWorld.components.penguinspawner
    if mgr ~= nil then
        print(mgr:GetDebugString())
    end
end
```

- 调整与验证：`GetDebugString` 输出当前鸟数/上限、群数与下次生成倒计时（:541-559）。

## 常见陷阱与限制

- 组件已移除 `ms_setpenguinnumboulders` 监听。给世界推这个事件不会更新本组件缓存的冰岩上限（:36、:293-303、:464-470）。
- 族群成员不落存档：OnSave 只存巢点坐标、变异标志与 numspawned，企鹅按自身 knownlocations 回巢，成员关系载入后靠后续 AddToColony 重建（:524、:396-413）。
- 选址强依赖 Pathfinder：`Pathfinder:IsClear` 不通即放弃（:227-233、:264-266），导航网格异常的世界可能建不出群。
- 非冬季清场是硬清空：`_colonies = {}` 且 `_totalBirds = 0`（:449-452），冬季回归后重新按新地点建群，不会复用旧冰面（已 QueueRemove）。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。上岸点剔除非农田临时地皮。旧调岩事件已停用，冰岩目标数取构造时缓存上限的一半向下取整至上限。仅静态核对，未实机测试。
- 源码审阅：2026-10-28，steam-buildid:26230496，通读组件全部 560 行；挂载 forest.lua:651、TUNING tuning.lua:6022-6028/:9084、SEASONS 全局 constants.lua:1611-1617 逐行核对。
- 游戏运行：未运行。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。

## 相关链接

- [[reference/components/seasons]]
- [[reference/components/mutatedbirdmanager]]
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-05）。
