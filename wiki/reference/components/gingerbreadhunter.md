---
title: "gingerbreadhunter"
created: "2026-10-28"
updated: "2026-12-20"
type: component
size_class: simple
summary: "冬季盛宴姜饼猎捕世界组件，每 3 天尝试在玩家远处放姜饼猪，多轮成功铺设饼干屑路线后可生成姜饼猪屋或姜饼座狼。"
aliases: ["姜饼猎捕", "gingerbreadhunter", "姜饼猪", "面包屑追踪", "饼干屑追踪"]
tags: [component]
dst_build: "steam-buildid:27519578"
sources: ["components/gingerbreadhunter.lua", "components/playerprox.lua", "prefabs/forest.lua", "prefabs/gingerbreadpig.lua", "stategraphs/SGgingerbreadpig.lua", "componentutil.lua", "simutil.lua", "mainfunctions.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# gingerbreadhunter

## 快速判断

- 职责与适用：地表世界组件（仅 `WINTERS_FEAST` 特殊事件激活时挂载，[挂载](../../../raw/current/scripts/prefabs/forest.lua#L687-L689)），按天数周期开启"猎捕"：在玩家 40+5 单位外、且距任意玩家 40 单位外生成 `gingerbreadpig`。
- 优先使用。组件自驱。猪的 `playerprox` 用默认 `AnyPlayer`，近距 15、远距 45，只感应可见的存活玩家。近距已触发后，远距内仍有其他合格玩家时，原追赶者单独离开不会调用 `OnPlayerFar`。猪离开 `scared` 时设置 `chased_by_player`，远离回调见下文。[距离与活体设置](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L128-L132)、[默认模式](../../../raw/current/scripts/components/playerprox.lua#L127-L143)、[范围门禁](../../../raw/current/scripts/components/playerprox.lua#L44-L60)、[可见性和距离判断](../../../raw/current/scripts/simutil.lua#L159-L172)、[受惊退出](../../../raw/current/scripts/stategraphs/SGgingerbreadpig.lua#L117-L119)
- 重要副作用：生成的猪带 `killtask`（限时 1.5 天自动杀）与 `leash_target` 指向被选玩家（[生成](../../../raw/current/scripts/components/gingerbreadhunter.lua#L118-L122)）。
- 修改边界：每轮猎捕从 `availableplayers` 中移除成功者，轮空后重置候选池（[轮换](../../../raw/current/scripts/components/gingerbreadhunter.lua#L133-L143)）。

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `StartNewHunt()` | → `nil` | 随机选玩家、最多 20 次尝试找合法出生点，生成带自杀任务的姜饼猪（[实现](../../../raw/current/scripts/components/gingerbreadhunter.lua#L98-L144)）。 |
| `GenerateCrumbPoints(origin_pt, amount)` | → `bool` | 从起点链式取 CRUMB_DISTANCE=15 间距的点存入 `crumb_pts`；失败返回 false；成功递增 `hunt_count`（[实现](../../../raw/current/scripts/components/gingerbreadhunter.lua#L146-L171)）。 |
| `SpawnCrumbTrail(killtime, player)` | `killtime` 为秒，`player` 可为空 | 原版五点路线的前四点各放 `crumbs`。计数不超过 3 时，第五点再放一只被追的猪，继承剩余时限。超过 3 后姜饼座狼的运气骰基础值为 20%，`player` 为空时直接用该基础值。骰未中时抽出 2～5 个姜饼猪屋尝试位置，逐点查是否在地表。无任何屋实际出现就生成 [[reference/prefabs/warg#姜饼猪追踪生成姜饼座狼|姜饼座狼]]，随后清零。[基础值](../../../raw/current/scripts/components/gingerbreadhunter.lua#L1-L11)、[铺点与终点实现](../../../raw/current/scripts/components/gingerbreadhunter.lua#L173-L218)、[运气公式](../../../raw/current/scripts/componentutil.lua#L2146)、[实际运气判定](../../../raw/current/scripts/componentutil.lua#L2237-L2251)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L346029-L346032) |
| `OnSave()` / `Load(data)` | 组件存档钩子 | 仅保存 `hunt_count` 与 `days`（[实现](../../../raw/current/scripts/components/gingerbreadhunter.lua#L220-L235)）。 |

## 典型接入

### 事件驱动与玩家轮换

- 前提与选择：需要特殊事件系统（`IsSpecialEventActive`）；`ms_playerjoined`/`ms_playerleft` 监听在 TheWorld 上，`cycles` 世界状态驱动天数（[监听](../../../raw/current/scripts/components/gingerbreadhunter.lua#L27-L29)）。
- 生效与撤销：每 3 天（`SPAWN_PERIOD`）在半天内随机时刻开猎（[周期](../../../raw/current/scripts/components/gingerbreadhunter.lua#L33-L45)）；`availableplayers` 保证玩家不被连续选中。
- 原版依据。`OnPlayerFar` 发现 `chased_by_player` 为真后先清该标记，再尝试从原猪的位置找齐五点。成功才增加计数并调用 `SpawnCrumbTrail`，随后将原猪换成另一份饼干屑。失败时原猪保留，本次调用不增加计数或铺路线。近距回调记录的 `player_chased_by` 仍有效才用于运气判定，缺失则传空，远离回调末尾一律清这个引用。下一只猪的 `killtime` 取剩余时限，缺失时取 1.5 天。进入 `StartNewHunt` 和姜饼猪屋／座狼结算后都会清零。[近距与远离回调](../../../raw/current/scripts/prefabs/gingerbreadpig.lua#L55-L71)、[开猎清零](../../../raw/current/scripts/components/gingerbreadhunter.lua#L98-L102)、[取点与末点结算](../../../raw/current/scripts/components/gingerbreadhunter.lua#L146-L218)、[原位替换](../../../raw/current/scripts/mainfunctions.lua#L439-L448)

```lua
-- 服务端 TheWorld 上（冬日盛宴期间）：
local h = TheWorld.components.gingerbreadhunter
if h ~= nil then
    local ok = h:GenerateCrumbPoints(somepos, 5)
    if ok then h:SpawnCrumbTrail(1.5 * TUNING.TOTAL_DAY_TIME, player) end
end
```

- 调整与验证：出生点距离与夹角偏差复用 `TUNING.TRACK_ANGLE_DEVIATION`（[角度](../../../raw/current/scripts/components/gingerbreadhunter.lua#L75-L84)）；`LoadPostPass` 为空实现，实体引用不存档（[空实现](../../../raw/current/scripts/components/gingerbreadhunter.lua#L237-L238)）。

## 常见陷阱与限制

- 出生点条件是"远离所有玩家"：`IsAnyPlayerInRange(spawn_pt, 40)` 不满足即重试 20 次，密集玩家群会导致 `Hunt failed`（[尝试](../../../raw/current/scripts/components/gingerbreadhunter.lua#L114-L130)）。
- 面包屑链每点以新点为原点继续，若中途 20 次尝试失败整轮 `GenerateCrumbPoints` 返回 false 且不清理已生成点（[失败分支](../../../raw/current/scripts/components/gingerbreadhunter.lua#L160-L164)）。

## 验证记录

- 源码审阅。Steam build `26474873`，覆盖世界挂载、每轮起点、猪的玩家远离回调及碎屑路线的末点结算。既有条目见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。
- 覆盖范围。示例用于说明调用顺序，本轮未复审组件的玩家候选轮换策略。
- 游戏运行。未运行游戏验证追踪与末点结果。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
