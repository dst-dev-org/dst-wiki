---
title: "daywalkerspawner"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "洞穴梦魇疯猪生成器。分片组件存在时按 cavejail 位置门控，计时到期后择地清场并布置囚禁柱。"
aliases: ["洞穴挖掘者生成", "daywalkerspawner"]
tags: [component, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["components/daywalkerspawner.lua", "prefabs/cave.lua", "components/shard_daywalkerspawner.lua", "stategraphs/SGdaywalker_imprisoned.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# daywalkerspawner

## 快速判断

- 职责与适用：挂在洞穴世界实体（[安装](../../../raw/current/scripts/prefabs/cave.lua#L552)，[断言](../../../raw/current/scripts/components/daywalkerspawner.lua#L7)），生成 `daywalker` 及其三根石柱竞技场；与 [[reference/components/shard_daywalkerspawner]]、地表 [[reference/components/forestdaywalkerspawner]] 构成三点协作。
- 优先使用：模组一般不直接调；生成点登记用 `ms_registerdaywalkerspawningground` 世界事件（[监听](../../../raw/current/scripts/components/daywalkerspawner.lua#L16)，[推事件](../../../raw/current/scripts/prefabs/daywalkerspawningground.lua#L17)）。
- 重要副作用：选定竞技场清场——2.5 瓦片半径内 structure／植物／可工作目标被销毁或移除（[L83-L112](../../../raw/current/scripts/components/daywalkerspawner.lua#L83-L112)）。
- 修改边界：整链受 `TUNING.SPAWN_DAYWALKER` 门控（[L231-L239](../../../raw/current/scripts/components/daywalkerspawner.lua#L231-L239)）；`daywalker` 在场时不重复生成（[L194-L197](../../../raw/current/scripts/components/daywalkerspawner.lua#L194-L197)）。

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `TryToRegisterSpawningPoint(spawnpoint)` | → `bool` | 去重登记生成点；`RegisterDayWalkerSpawningPoint` 注释说明存在供模组直接调（[L24-L37](../../../raw/current/scripts/components/daywalkerspawner.lua#L24-L37)）。 |
| `TryToSpawnDayWalkerArena()` | → daywalker 或 nil | 打乱候选→`FindBestSpawningPoint`→瓦片中心造场；失败返回 nil 且不清空计数（[L125-L192](../../../raw/current/scripts/components/daywalkerspawner.lua#L125-L192)）。 |
| `IncrementPowerLevel()` / `GetPowerLevel()` | 初始 1，上限 2 | 在册梦魇疯猪已败且被移除时升一档。囚禁图的 `idle` 入态先查柱子共振。若继续待机且带 `chatter`，会选台词。近处判定 `IsNearPlayer(12, true)` 成立时，组件存在且强度大于 1 才用 `DAYWALKER_RE_IMPRISONED_NEAR`，其余近处场景用普通台词。远处台词先行匹配。[初值](../../../raw/current/scripts/components/daywalkerspawner.lua#L6-L17)、[读写](../../../raw/current/scripts/components/daywalkerspawner.lua#L60-L66)、[升档时点](../../../raw/current/scripts/components/daywalkerspawner.lua#L220-L229)、[入态和台词](../../../raw/current/scripts/stategraphs/SGdaywalker_imprisoned.lua#L29-L53) |
| `OnPostInit()` | 无参 | world 通用分发调用；`SPAWN_DAYWALKER` 开启时监听 cycles 并对"剩余天数为 0"立即尝试一次（[L231-L239](../../../raw/current/scripts/components/daywalkerspawner.lua#L231-L239)）。 |
| `OnSave` / `OnLoad` / `LoadPostPass` | days_to_spawn／power_level／daywalker_GUID 引用 | 剩余天数按 `DAYWALKER_RESPAWN_DAYS_COUNT` 封顶（此版为 10），强度档优先取存值，旧档缺字段时保留初值。能解析疯猪引用时重挂移除监听。[存读档](../../../raw/current/scripts/components/daywalkerspawner.lua#L241-L276) |

## 生成条件与流程（关键流程）

1. `OnDayChange` 在已有在册疯猪时返回。若挂有 [[reference/components/shard_daywalkerspawner|分片位置组件]]，其位置必须是 `cavejail` 才能继续。该组件不存在时直接进入后续的计时判断。[在册与位置门控](../../../raw/current/scripts/components/daywalkerspawner.lua#L194-L209)
2. 天数倒计时：`days_to_spawn > 0` 先扣减返回；归 0 才尝试生成，成功后重置为 10 天（[L205-L218](../../../raw/current/scripts/components/daywalkerspawner.lua#L205-L218)；[常量](../../../raw/current/scripts/tuning.lua#L6932-L6934)）。
3. 择点：3×3 瓦片全在地面＋35 半径无玩家＋无蚁狮陷坑＋优先无建筑者；全不理想退化为建筑最少者，再退化为 5/10/15 环找可走偏移（[L125-L180](../../../raw/current/scripts/components/daywalkerspawner.lua#L125-L180)）。
4. 造场：过滤后，带 `workable` 的结构走 `Destroy(daywalker)`，无此组件的结构与落入植物或树分支的目标直接移除。剩余候选若有 `workable`，工作动作为空且带 `NPC_workable`，或可工作且动作是 CHOP／DIG／HAMMER／MINE，也走 `Destroy(daywalker)`。摧毁后尚存的树桩直接移除。最后生成三根柱子绑定 [[reference/prefabs/daywalker#洞穴选址与震柱|梦魇疯猪]]。[过滤及工作列表](../../../raw/current/scripts/components/daywalkerspawner.lua#L39-L58)、[造场实现](../../../raw/current/scripts/components/daywalkerspawner.lua#L79-L123)
5. 战败记录：监听 daywalker onremove，`defeated` 则 `IncrementPowerLevel` 并 `Shard_SyncBossDefeated("daywalker")` 广播跨分片（[L220-L229](../../../raw/current/scripts/components/daywalkerspawner.lua#L220-L229)）。

## 常见陷阱与限制

- **生成点候选来自世界生成**：`daywalkerspawningground` 是地图生成摆件；全无候选时 `FindBestSpawningPoint` 返回 nil，本周期直接放弃且不重试直到下次昼夜（[L130-L131](../../../raw/current/scripts/components/daywalkerspawner.lua#L130-L131)）。
- **读档先 OnLoad 后 LoadPostPass**：`LoadPostPass` 直接取 `data.daywalker_GUID`，依赖存档引用解析；daywalker 未随档恢复时监听丢失（[L268-L276](../../../raw/current/scripts/components/daywalkerspawner.lua#L268-L276)）。

## 验证记录

- 源码核验（2026-11-22 至 2026-11-23，Steam buildid 26474873）：洞穴组件挂载、分片门控、计时择点、清场围柱、强度档消费及存读档。
- 未展开疯猪战斗和柱体内部行为。
- 未运行游戏。

相关：[[reference/components/shard_daywalkerspawner]]、[[reference/components/forestdaywalkerspawner]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。
- 2026-11-08 build 26474873：本页随版本迁移升版（锚点迁移 1 处），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-08）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
