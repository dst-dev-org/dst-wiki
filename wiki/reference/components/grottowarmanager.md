---
title: "grottowarmanager"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "洞穴地底战争管理器在档案馆开战时布置战线并请求切到野性梦魇相位。开战后按致月区玩家附近的双方数量，尝试生成 gestalt_guard 与 nightmarebeak。"
aliases: ["grottowarmanager", "地底战争", "grotto war", "月魇战场"]
tags: [component, creature, ai, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["components/grottowarmanager.lua", "prefabs/archive_props.lua", "components/nightmareclock.lua", "prefabs/cave.lua", "tuning.lua", "simutil.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# grottowarmanager

## 快速判断

- 洞穴主模拟在尚未开战时收到 `ms_archivesbreached`，会布置战线并请求切换到 `wild`。战线优先使用旧档标记，也可按入口拓扑选点。开战后按致月区玩家周围的数量平衡生成 [[reference/prefabs/gestalts|大虚影]]（`gestalt_guard`）与 `nightmarebeak`。[安装](../../../raw/current/scripts/prefabs/cave.lua#L524) [布防路径](../../../raw/current/scripts/components/grottowarmanager.lua#L133-L194) [开战](../../../raw/current/scripts/components/grottowarmanager.lua#L279-L292) [触发源](../../../raw/current/scripts/prefabs/archive_props.lua#L692-L699)
- 优先使用：查询战争状态用 `IsWarStarted()`；复刻布防用公开方法 `SpawnFrontLines()`（源码注释“only public to allow modders access”）；刷怪节奏改 `TUNING.GROTTOWAR_*`。[查询与布防](../../../raw/current/scripts/components/grottowarmanager.lua#L133-L270) [调参](../../../raw/current/scripts/tuning.lua#L4054-L4058)
- 两种布防路径在生成战线对象后都会清场，带 `knownlocations` 的产物还会记录 `war_home`。常规拓扑路径给产物加 `grotto_war_wall`。战场人口补出的生物采用 `persists=false`，休眠时排入移除任务。[旧档布防](../../../raw/current/scripts/components/grottowarmanager.lua#L133-L156) [拓扑布防](../../../raw/current/scripts/components/grottowarmanager.lua#L208-L231) [生物生命周期](../../../raw/current/scripts/components/grottowarmanager.lua#L44-L59)
- 修改边界：战争状态经 OnSave/OnLoad（键 `_enabled2`，源码注明 beta bug 后重命名重置）；玩家跟踪与周期任务不持久化；`nightmarephasechanged` 处理是空 TODO。[存读](../../../raw/current/scripts/components/grottowarmanager.lua#L360-L371) [TODO](../../../raw/current/scripts/components/grottowarmanager.lua#L330-L332)

## 关键接口

| 接口 | 条件、作用与证据 |
|---|---|
| `IsWarStarted()` | 战争是否已开始（存档恢复）。[实现](../../../raw/current/scripts/components/grottowarmanager.lua#L352-L354) [消费](../../../raw/current/scripts/prefabs/archive_props.lua#L693) |
| `SpawnFrontLines()` | 优先尝试[[reference/prefabs/nightmare-landmarks#旧档战线标记|旧档战线标记]]，条件不满足时找带 `GrottoWarEntrance` 的拓扑节点，沿 `story_depth` 不同的相邻边布点。步数为边长除以 7 后向下取整。步数 ≤1 时以中点为基准尝试放 `fissure_grottowar`，恰为 2 时分别以 1/3 和 2/3 处为基准尝试放裂缝和 `nightmaregrowth_spawner`。步数 >2 时遍历第 1 步到总步数减一，偶数步选裂缝，奇数步以 66% 概率选生成器，其余选裂缝。各候选点须找到可走且远离地洞的偏移才落地。每条符合深度条件的边仍在中点生成 `grotto_war_sfx`。找不到节点时打印警告并返回。[入口](../../../raw/current/scripts/components/grottowarmanager.lua#L174-L196) [落点](../../../raw/current/scripts/components/grottowarmanager.lua#L204-L231) [选型与音效](../../../raw/current/scripts/components/grottowarmanager.lua#L233-L266) |
| `RetrofittedSpawnFrontLines()` | 已有前线点登记表且中心有效时，消费有效的前线点并原位换新。产物带 `knownlocations` 时才将中心记为 `war_home`。随后移除中心并清空两类登记。[实现](../../../raw/current/scripts/components/grottowarmanager.lua#L133-L172) [注册](../../../raw/current/scripts/components/grottowarmanager.lua#L349-L350) |
| `ms_archivesbreached`（世界事件） | 档案馆破封时推送。首次开战调用 `SpawnFrontLines()` 并请求梦魇时钟切到 `wild`。5 秒后，只有当时仍在 `_players` 跟踪表内的在线玩家会收到震屏调用。离开 `lunacyarea` 时会移出跟踪表。[开战与定时](../../../raw/current/scripts/components/grottowarmanager.lua#L276-L292) [梦魇时钟](../../../raw/current/scripts/components/nightmareclock.lua#L212) [区域跟踪](../../../raw/current/scripts/components/grottowarmanager.lua#L294-L304) [在线玩家过滤](../../../raw/current/scripts/simutil.lua#L274-L280) |
| `changearea`（玩家事件） | 玩家进入/离开 `lunacyarea` 标签区域切换跟踪表；有人且已开战才启动 1.57 秒周期刷怪。[处理](../../../raw/current/scripts/components/grottowarmanager.lua#L294-L304) [周期](../../../raw/current/scripts/components/grottowarmanager.lua#L117-L121) |

### 战场人口平衡（UpdatePopulation）

对每个受跟踪的玩家，管理器分别统计半径 35 内带 `brightmare_guard` 的卫兵实体和带 `shadow` 的梦魇实体。默认梦魇分支概率为 `(1 - 梦魇数量 / 5) × 0.15`，概率 ≤0 时跳过。未进入梦魇分支时才判定卫兵。卫兵少于梦魇数量的 1.5 倍时必尝试补充，否则卫兵少于 2 只时以 80% 概率尝试。进入梦魇分支后即使找不到落点，这一轮也不会补卫兵。[分支与阈值](../../../raw/current/scripts/components/grottowarmanager.lua#L92-L115) [默认调参](../../../raw/current/scripts/tuning.lua#L4054-L4058)

两类生成按顺序尝试三组半径。梦魇以 28、23、15 为基数各减去 `5 × 随机值`。卫兵以 15、10、10 为基数，依次减去 `8 × 随机值`、`5 × 随机值`、`5 × 随机值`。候选点半径 3 内须没有带 `brightmare`、`player`、`playerghost` 或 `shadow` 的实体，并远离地洞。`nightmarebeak` 在找到点并生成时默认有 25% 的概率直接把该玩家设为攻击目标。[落点与目标](../../../raw/current/scripts/components/grottowarmanager.lua#L61-L90) [默认概率](../../../raw/current/scripts/tuning.lua#L4054)

## 典型接入

### 查询战争状态或复刻布防

- 在洞穴主模拟中可用 `IsWarStarted()` 查开战状态，原版华丽基座用它判断是否安排开战事件。自定义地图可以在世界装好组件后调用 `SpawnFrontLines()`。使用拓扑布置时需提供 `GrottoWarEntrance` 标签，找不到入口会打印警告并返回。[基座判定](../../../raw/current/scripts/prefabs/archive_props.lua#L692-L699) [路径选择](../../../raw/current/scripts/components/grottowarmanager.lua#L174-L194)
- 生效与撤销：战争只有开始没有结束接口；重置需清 `_enabled2` 存档数据（该键重命名本身就是重置手段）。[存读](../../../raw/current/scripts/components/grottowarmanager.lua#L360-L371)

```lua
-- 服务端：查询地底战争状态（对照原版 archive_props 的用法）
if TheWorld.components.grottowarmanager ~= nil
    and TheWorld.components.grottowarmanager:IsWarStarted() then
    -- 战场已激活，放自己的战场内容
end
```

- 洞穴主模拟可向世界发 `ms_archivesbreached` 请求开战。重复事件会保持开启状态并尝试启动人口平衡定时器，首场布防与震屏任务只在未开战时安排。[世界监听](../../../raw/current/scripts/components/grottowarmanager.lua#L343-L350) [开战门禁](../../../raw/current/scripts/components/grottowarmanager.lua#L279-L292) [定时器门禁](../../../raw/current/scripts/components/grottowarmanager.lua#L117-L121)

## 常见陷阱与限制

- ** mare 不是持久实体：** 生成的 gestalt_guard/nightmarebeak 一律 `persists=false` 且 entitysleep 即删；想让它们留场需要换用其他生成途径。[生命周期](../../../raw/current/scripts/components/grottowarmanager.lua#L49-L53)
- **刷怪只在致月区玩家附近：** 玩家在 lunacyarea 外（哪怕在战场中）不参与平衡，`_players` 表按区域动态进出；战场表现不要依赖“全员可刷”。[区域门禁](../../../raw/current/scripts/components/grottowarmanager.lua#L294-L304)
- **布防依赖拓扑标签：** `SpawnFrontLines` 找不到 `GrottoWarEntrance` 节点时静默失败（仅 print）；改造世界优先消费注册点，两条路径互斥（retrofit 成功即返回）。[失败路径](../../../raw/current/scripts/components/grottowarmanager.lua#L191-L194) [互斥](../../../raw/current/scripts/components/grottowarmanager.lua#L174-L177)
- 首次开战请求时钟切到 `wild`，时钟在锁相时会忽略请求。战争管理器的 `nightmarephasechanged` 回调当前为空。[开战请求](../../../raw/current/scripts/components/grottowarmanager.lua#L279-L285) [时钟的锁相门禁](../../../raw/current/scripts/components/nightmareclock.lua#L152-L164) [战争管理器换相回调](../../../raw/current/scripts/components/grottowarmanager.lua#L330-L332)
- 补出的卫兵用本轮搜索结果中的 `nightmares[1]` 作为初始目标。搜索结果为空时，生成函数不在此处设定目标。[目标传递](../../../raw/current/scripts/components/grottowarmanager.lua#L92-L113) [初始目标设置](../../../raw/current/scripts/components/grottowarmanager.lua#L49-L59)

## 验证记录

- 2026-11-28，Steam build 26797476。整页静态复核覆盖洞穴安装、旧档优先与拓扑三档选点、开战与锁相、5 秒后按实时跟踪表过滤震屏、人口平衡与目标设置、存读和原有查询示例；此前 2026-10-28 已按 Steam build 26230496 完整读取同文件，核验开战链路、人口平衡式、选点回落、改造路径与存读，并核对 archive_props 触发、nightmareclock 消费与 TUNING。
- 未运行游戏。未覆盖具体地图选点成功率、多人震屏表现、生物后续 AI、裂缝子体行为及存档回归实测。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-05）。

相关：[[reference/components/archivemanager]]、[[reference/components/nightmareclock]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
