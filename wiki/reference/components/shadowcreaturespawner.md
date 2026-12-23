---
title: "shadowcreaturespawner"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "按玩家理智管理爬行恐惧、恐怖尖喙与恐怖利爪的目标人口，处理离屏移除与海陆换体的名册接续。"
aliases: ["shadowcreaturespawner", "暗影生物生成器", "梦魇生成", "影怪人口"]
tags: [component, creature, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["components/shadowcreaturespawner.lua", "prefabs/shadowcreature.lua", "prefabs/oceanshadowcreature.lua", "prefabs/cave.lua", "prefabs/forest.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# shadowcreaturespawner

## 快速判断

- 职责与适用：洞穴和森林都安装的主模拟组件，为每名玩家维护并渐进调整目标人口。普通分支用疯狂模式下的理智比例，其他模式按 1 计。比例 `>0.5` 的目标上限为 0；`>0.1` 且不在查理竞技场为 1；其余是普通低理智上限 2 或查理竞技场上限 3。疯狂模式的 `inducedinsanity` 分支上限另为 5。本组件生成[[reference/prefabs/nightmare-creatures|爬行恐惧、恐怖尖喙和恐怖利爪]]，世界暗影之手与 Wavey Jones 由[[reference/components/shadowhandspawner|暗影之手调度器]]负责。[洞穴挂载](../../../raw/current/scripts/prefabs/cave.lua#L520) [森林挂载](../../../raw/current/scripts/prefabs/forest.lua#L663) [人口上限分支](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L189-L259) [常数](../../../raw/current/scripts/tuning.lua#L6146-L6151) [竞技场上限](../../../raw/current/scripts/tuning.lua#L9815) [爬行恐惧译名](../../../raw/current/scripts/languages/chinese_s.po#L344560-L344562) [恐怖尖喙译名](../../../raw/current/scripts/languages/chinese_s.po#L353175-L353177) [恐怖利爪译名](../../../raw/current/scripts/languages/chinese_s.po#L349350-L349352)
- 优先使用：调节奏改 `TUNING.SANITYMONSTERS_*`（人口上限、增减概率、间隔）；主动触发走 `SpawnShadowCreature(player, params?)`。[生成入口](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L100-L142) [调参](../../../raw/current/scripts/tuning.lua#L6146-L6166)
- 重要副作用：生成的怪带 `spawnedforplayer` 标记；离屏（entitysleep）下一 tick 即被移除；人口调低时随机挑怪标记 `wantstodespawn`+`persists=false` 由其自行消失；玩家移除时其所有怪同样处置。[离屏移除](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L63-L65) [人口收缩](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L153-L169)
- 修改边界：无 OnSave/OnLoad——人口与跟踪关系不持久化；任务挂玩家实体，玩家离开即取消。[玩家生命周期](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L326-L344)

## 关键接口

| 接口 | 条件、作用与证据 |
|---|---|
| `SpawnShadowCreature(player, params?)` | `params` 缺省取该玩家注册表。当前平台带 `boat` 且理智 `<0.1` 时，以船半径加 `3`～不足 `11` 抽点，海面出 `oceanhorror`；共享计数达到 4 次失败后，仅当次非海落点可通行时才出陆体。普通陆地分支以距离 15 和尝试数 8 找点，给 `crawlinghorror`，或当理智 `<0.1` 且通过基础 50% 的幸运掷点时给 `terrorbeak`。[实现](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L87-L142) [运气回合](../../../raw/current/scripts/tuning.lua#L6166) |
| `ms_exchangeshadowcreature`（世界事件） | 恐怖尖喙和恐怖利爪成功生成换体对象后发事件。组件只在原体的归属玩家名册确有原体时先把新体加入，旧体移除回调再注销旧条目。找点失败仍可移除旧体，此时没有换体事件。[登记与注销](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L40-L85) [陆转海](../../../raw/current/scripts/prefabs/shadowcreature.lua#L193-L223) [海转陆](../../../raw/current/scripts/prefabs/oceanshadowcreature.lua#L286-L316) |
| `GetDebugString()` | 输出当前管理的影怪总数。[实现](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L364-L372) |

### 人口节奏（UpdatePopulation）

每玩家 poptask 循环：疯狂状态走快速 5～6 秒档、目标上限 5；普通状态按理智分档（[分档](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L220-L261)、[上限与概率](../../../raw/current/scripts/tuning.lua#L6146-L6166)），每次至多 ±1 并经 `TryLuckRoll` 掷增减概率；查理竞技场单独 3 只上限与专属概率、7±7 秒节奏；vault 密室房间 0.2±0.1 秒快速档；非疯狂时 0.1±0.1 秒快速清理档（[节奏调度](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L283-L295)）。目标变化才启动 spawntask，按 `SANITYMONSTERS_SPAWN_INTERVAL(5)+方差(10)` 逐只补齐或收缩（[UpdateSpawn](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L144-L174)）。`inducedinsanity`/`sanitymodechanged` 事件重置计时立即重评（[重置](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L317-L324)）。

## 典型接入

### 调整影怪人口与出现阈值

- 前提与选择：服务端、世界装本组件。改 TUNING 需在世界组件读取前生效——人口逻辑每次调度都重新读 TUNING（与 birdspawner 的构造缓存不同），运行中改也生效，但已在飞的 task 不受影响。[读取时机](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L193-L195) [对比构造缓存](../../../raw/current/scripts/components/shadowhandspawner.lua#L13-L18)
- 生效与撤销：下一轮 poptask 即按新参数评估；想立即响应可对玩家推 `inducedinsanity` 类事件或等自然轮询。[轮询](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L282-L295)

```lua
-- 服务端：抬高影怪人口上限与生成概率（对照原版调参表）
TUNING.SANITYMONSTERS_MAXPOP = { 2, 4 }          -- 原 {1, 2}：中/低理智两档
TUNING.SANITYMONSTERS_CHANCES = {                -- 对应两档的增减概率
    { inc = 1, dec = 0.5 },
    { inc = 1, dec = 0.3 },
}
```

- 调整与验证：概率为每次 poptask 的单次掷骰，体感节奏还受间隔常量影响；验证用 `GetDebugString` 观察数量随理智变化（[调试串](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L364-L372)）。

## 常见陷阱与限制

- **读档后旧怪脱管：** 组件无 OnLoad，重绑不了 `spawnedforplayer` 与 entitysleep 移除监听；读档后旧怪成为“野生”个体（不会自动消失也不计入人口），组件按目标另开新怪。刷怪类模组要自处理野生清理。[无重绑](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L53-L72)
- **wantstodespawn 不是即时删除：** 收缩人口只设标记，实际移除由影怪自身逻辑完成；测试清场时别指望立刻消失。[标记语义](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L162-L166)
- **海点失败共享计数**：计数达到 4 后检查的是本次非海抽点，若该点不可通行则继续累积，下一次仍先抽船外点。海面成功、非海后备成功或进入普通陆地分支才归零。[回落逻辑](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L104-L141)
- **terrorbeak 概率只在极低理智掷：** 生成分支先判理智 <0.1 再掷 0.5 运气；0.1～0.5 区间永远 crawlinghorror。[选怪分支](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L87-L94)
- **竞技场豁免高理智清怪：** 理智 0.1～0.5 时查理竞技场不适用 1 只上限分支（走 ≤0.1 的 3 只规则）；但 >0.5 的清怪分支在竞技场同样生效。[分档注释](../../../raw/current/scripts/components/shadowcreaturespawner.lua#L228-L239)

## 验证记录

- 源码审阅：2026-10-28，Steam buildid 26230496；完整读取 shadowcreaturespawner.lua，核验人口分档、节奏调度、海陆生成分支、跟踪与交换协议、存读缺口；核对 shadowcreature/oceanshadowcreature 推送点与 TUNING 表。未运行游戏；影怪个体 AI 与进化条件归实体页面。

相关：[[reference/components/shadowhandspawner]]、[[reference/components/brightmarespawner]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。
- 2026-11-08 build 26474873：本页随版本迁移升版（锚点迁移 3 处），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-09-rest）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
