---
title: "forestdaywalkerspawner"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "地表拾荒疯猪生成器。周期调度可标记待摇动的大垃圾堆，实际生成由合格的翻找触发，已败实体移除时记录击败。"
aliases: ["地表挖掘者生成", "forestdaywalkerspawner", "垃圾堆 daywalker"]
tags: [component, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["components/forestdaywalkerspawner.lua", "prefabs/forest.lua", "components/wagpunk_manager.lua", "prefabs/junk_pile_big.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# forestdaywalkerspawner

## 快速判断

- 职责与适用：挂在地表 TheWorld（[安装](../../../raw/current/scripts/prefabs/forest.lua#L721)，[断言](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L2)），与 [[reference/components/shard_daywalkerspawner]] 配合安排地表轮次，负责倒计时与标记垃圾堆。[[reference/prefabs/daywalker#地表翻堆与再埋|拾荒疯猪的埋伏]] 在合格的翻找中生成。
- 优先使用：查询状态用 `HasDaywalker`/`CanSpawnFromJunk`；埋入与摇动由垃圾堆 prefab 驱动（[消费](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L313-L314)）。
- 重要副作用：daywalker 被移除时若已击败则强度 +1 并广播跨分片击败（[移除](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L84-L90)）。
- 修改边界：`TUNING.SPAWN_DAYWALKER` 控制初始化补跑和世界周期监听。[开关使用](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L97-L105)

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `IncrementPowerLevel()` / `GetPowerLevel()` | 上限 2 | 击败次数驱动的强度档（[实现](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L9-L15)）。 |
| `TryToSetDayWalkerJunkPile()` | → `bool` | 从 wagpunk_manager 取一个大垃圾堆作为埋入点（[实现](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L17-L32)）。 |
| `CanSpawnFromJunk()` | → `bool` | 已标记待摇动堆时直接放行。否则需无在册疯猪、有分片组件且位置为 `forestjunkpile`、倒计时已归零。[实现](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L38-L54) |
| `OnDayChange()` | 昼夜钩子 | 正数天数减一即返回。调用开始时已归零且取得候选堆，才调用 `bigjunk:StartDaywalkerBuried()` 排摇动并重置天数。[调度](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L56-L79)、[堆的摇动](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L448-L475) |
| `WatchDaywalker(daywalker)` | 实体 | 登记存活 daywalker 并监听移除结算（[实现](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L81-L91)）。 |
| `HasDaywalker()` / `ShouldShakeJunk()` | → `bool` | 状态查询，垃圾堆摇晃依赖后者（[消费](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L466-L467)）。 |
| `OnSave` / `OnLoad` / `LoadPostPass` | 存读钩子 | 存天数、强度与 daywalker/垃圾堆 GUID 引用（[存读](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L107-L156)）。 |

## 典型接入

### 与地表 daywalker 状态联动

- 前提与选择：服务器侧直接查询在册实体。实际生成还需大垃圾堆完成合格翻找。[翻找调用](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L312-L333)
- 生效与撤销：`OnPostInit` 按开关注册昼夜监听并对存量倒计时立即补一次尝试（[补跑](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L97-L105)）。
- 原版依据：wagpunk_manager 查询 HasDaywalker 决定演出（[查询](../../../raw/current/scripts/components/wagpunk_manager.lua#L329-L330)）；垃圾堆侧在生成时回填 WatchDaywalker（[回填](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L330)）。

```lua
-- 服务器：地表 daywalker 相关逻辑门控
local sp = TheWorld.components.forestdaywalkerspawner
if sp ~= nil then
    local active = sp:HasDaywalker()
    local level = sp:GetPowerLevel()
end
```

- 调整与验证：重生间隔与开关在 tuning（[调参](../../../raw/current/scripts/tuning.lua#L6932-L6934)），读档天数按当前 tuning 上限截断（[截断](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L135-L137)）。

## 常见陷阱与限制

- 周期调度标记的大堆供摇动流程查询。翻找端调用的是无参 `CanSpawnFromJunk()`，已有标记时直接放行，当前被翻找的堆无须与标记堆比对身份。堆端仍要求无疯猪侧位、翻找者有效和找到对应侧位。[放行函数](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L34-L54)、[翻找入口](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L292-L333)
- `OnDayChange` 在已有 daywalker 或已锁定垃圾堆时直接返回（[守卫](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L57-L59)），自定义重复生成逻辑要绕开这些状态。
- 存档时仍埋伏的疯猪由垃圾堆重建，世界组件按原 GUID 恢复的 `daywalker` 引用仍为空。此时 `HasDaywalker()` 为假，`CanSpawnFromJunk()` 的在册门也不拦截。详见 [[reference/prefabs/daywalker#存读档与清场|主体的读档与查询后果]]。[组件重联](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L141-L148)、[在册查询](../../../raw/current/scripts/components/forestdaywalkerspawner.lua#L93-L95)

## 验证记录

- 源码核验（2026-11-22 至 2026-11-23，Steam buildid 26474873）：地表组件挂载、周期锁堆、翻找放行、在册查询与埋伏读档。
- 未展开垃圾堆其余掉落或装置演出细节。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- [[reference/components/daywalkerspawner]]：洞穴侧挖掘者生成与竞技场清场。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。
- 2026-11-08 build 26474873：本页随版本迁移升版（锚点迁移 1 处），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-08）。
