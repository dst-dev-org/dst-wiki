---
title: "鱼群刷新抑制标记（fishschoolspawnblocker）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "游动鱼群成功安排鱼时在初始生成点留下非联网标记。一日内附近玩家的自然刷群基础机会随标记数降低，仍会经过运气判定。定时器存档保留剩余时间。"
aliases: ["fishschoolspawnblocker", "鱼群刷新抑制标记", "鱼群刷新阻挡", "鱼群刷新概率"]
tags: [prefab]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/fishschoolspawnblocker.lua", "prefabs/forest.lua", "components/schoolspawner.lua", "components/timer.lua", "componentutil.lua", "prefabs/books.lua", "prefabs/chum_aoe.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 鱼群刷新抑制标记（fishschoolspawnblocker）

返回 [[index/reference/prefabs/animal-food-index|蛋奶、蜂产品与野味水产]]

## 快速判断

- 地表的 `schoolspawner:SpawnSchool` 成功安排至少一条鱼后，在传入的初始生成点放标记。围绕玩家自然刷新时，管理器按玩家周围标记数削减第一次掷骰的基础机会。鱼种选择及鱼群本体见 [[reference/prefabs/ocean-fish#群体选型摆位与游荡|游动鱼群]]。[标记生成](../../../raw/current/scripts/components/schoolspawner.lua#L206-L246) [标记消费](../../../raw/current/scripts/components/schoolspawner.lua#L157-L175)
- 鱼书和诱鱼剂可以直接调用 `SpawnSchool`。成功时也留下标记，生成请求会经过各自路径和鱼群生成函数的门禁。[鱼书](../../../raw/current/scripts/prefabs/books.lua#L558-L585) [诱鱼剂范围实体](../../../raw/current/scripts/prefabs/chum_aoe.lua#L48-L64)

## 注册与构造

| 注册名 | 工厂与生命周期 | 证据 |
|---|---|---|
| `fishschoolspawnblocker` | 地表世界依赖的非联网标记，只有 Transform 和定时组件。工厂加 `herd`、`NOBLOCK`、`NOCLICK`、`fishschoolspawnblocker`，保留空间查询可发现性。启动 `remove`，默认一游戏日到期，`timerdone` 回调移除。组件存档保存余时，读档会替换工厂启动的同名计时。 | [地表依赖](../../../raw/current/scripts/prefabs/forest.lua#L389) [工厂与注册](../../../raw/current/scripts/prefabs/fishschoolspawnblocker.lua#L2-L26) [寿命常量](../../../raw/current/scripts/tuning.lua#L5169-L5173) [计时存读](../../../raw/current/scripts/components/timer.lua#L122-L142) |

## 何时降低刷新机会

1. 自然调度先走 `ShouldSpawnANewSchoolForPlayer`。以玩家为中心计算半径 25 世界单位内的海洋地皮占比。占比严格超过 10% 时，才在以玩家为中心的半径 30 世界单位内计数标记。每个标记减去基础机会 `1/3`，随后执行 `TryLuckRoll`。正运气按 `LuckFormulas.SchoolSpawn` 给基础机会再加 `0.25 × 运气`。三个标记让基础机会降为 0，正运气仍可能通过该关。[自然调度](../../../raw/current/scripts/components/schoolspawner.lua#L95-L110) [计数和调用](../../../raw/current/scripts/components/schoolspawner.lua#L157-L170) [常量](../../../raw/current/scripts/tuning.lua#L5169-L5173) [加法公式](../../../raw/current/scripts/componentutil.lua#L2078-L2082) [公式绑定](../../../raw/current/scripts/componentutil.lua#L2167) [取机会与比较](../../../raw/current/scripts/componentutil.lua#L2203-L2214) [掷骰](../../../raw/current/scripts/componentutil.lua#L2237-L2251)
2. 通过后再在同一 30 单位半径内数可钓海鱼，按鱼数和海洋占比做第二次判定。先通过这两关，才为玩家找鱼群落点。`SpawnSchool` 仍按传入点的地皮与季节选种并找可游位置，找到鱼的摆位才在原始 `spawnpoint` 立标记。后续游动由鱼群自己的导航决定。[第二关](../../../raw/current/scripts/components/schoolspawner.lua#L166-L175) [自然入口](../../../raw/current/scripts/components/schoolspawner.lua#L95-L101) [选型](../../../raw/current/scripts/components/schoolspawner.lua#L120-L125) [摆位与记点](../../../raw/current/scripts/components/schoolspawner.lua#L206-L246)

## 验证记录

- Steam build 26797476 核对注册、自然调度、直接生成调用、两次判定、计时和读档。简中名称表未命中 `FISHSCHOOLSPAWNBLOCKER` 精确名称键，鱼群刷新抑制标记为用途描述。
- 未运行游戏。未实测多玩家共用海域的刷新分布与读档后的计时。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。
