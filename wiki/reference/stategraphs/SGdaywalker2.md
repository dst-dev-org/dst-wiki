---
title: "拾荒疯猪状态图（SGdaywalker2、SGdaywalker2_buried）"
created: "2026-11-22"
updated: "2026-11-23"
type: stategraph
summary: "查看拾荒疯猪的埋伏与出土切图、翻找装备结算、横扫、炮击、冲撞及败北掉落。"
aliases: ["SGdaywalker2", "SGdaywalker2_buried", "拾荒疯猪状态图", "拾荒疯猪翻堆", "拾荒疯猪横扫", "拾荒疯猪炮击", "拾荒疯猪冲撞", "拾荒疯猪掉落帧"]
tags: [state-machine, creature, event, loot]
dst_build: "steam-buildid:26474873"
sources: ["stategraphs/SGdaywalker2.lua", "stategraphs/SGdaywalker2_buried.lua", "stategraphs/SGdaywalker_common.lua", "prefabs/daywalker2.lua", "prefabs/junk_pile_big.lua", "prefabs/daywalker2_fx.lua", "prefabs/daywalker2_items.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 拾荒疯猪状态图（SGdaywalker2、SGdaywalker2_buried）

## 快速判断

- `daywalker2` 工厂装 `SGdaywalker2`。入堆后换为 `SGdaywalker2_buried`，堆释放后切回战斗图并先进 `emerge`。触发与存档归 [[reference/prefabs/daywalker#地表翻堆与再埋|拾荒疯猪遭遇]]。[工厂](../../../raw/current/scripts/prefabs/daywalker2.lua#L1279-L1281)、[埋伏换图](../../../raw/current/scripts/prefabs/daywalker2.lua#L794-L822)、[释放换图](../../../raw/current/scripts/prefabs/daywalker2.lua#L825-L867)
- [[reference/mechanisms/ai/daywalkerbrain#拾荒疯猪的候选与重评|拾荒疯猪 Brain]] 挑翻找与冲撞机会；图接事件时检查忙碌及败北，再执行武器、范围攻击与败北时间轴。[出招事件](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L85-L89)、[请求门禁](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L112-L131)

## 关键流程

### 埋伏档位与出土

- 堆保存并设置 `sg.mem.level`。埋伏图按当前档选动作，`PlayAnimation`／`PushAnimation` 将动作应用到疯猪及垃圾分层 FX。第 2 档开始翻找时，堆的拾取循环可进入 `tryemerge`；结束循环时若仍处于此态，转 `cancelemerge`，动画结束回待机。[重建与档位](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L84-L104)、[翻找显示](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L107-L153)、[埋伏动作](../../../raw/current/scripts/stategraphs/SGdaywalker2_buried.lua#L8-L30)、[尝试和取消出土](../../../raw/current/scripts/stategraphs/SGdaywalker2_buried.lua#L92-L117)
- 实际出土由堆的有效拾取结算或传送分支发起。先在堆边定位，再调用 `MakeFreed`，换图进入 `emerge`、重算生命阶段并恢复 Brain。埋伏图还接电击，共用摆动表现通过实体追踪读取堆，按埋伏档位选择不同震堆时点。[拾取结算](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L292-L308)、[堆端放出](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L255-L287)、[传送](../../../raw/current/scripts/prefabs/daywalker2.lua#L1003-L1016)、[换图流程](../../../raw/current/scripts/prefabs/daywalker2.lua#L825-L867)、[电击动画](../../../raw/current/scripts/stategraphs/SGdaywalker2_buried.lua#L121-L172)

### 翻堆取武器与攻击执行

| 入口 | 执行门禁与结果 |
|---|---|
| `rummage` | 仅图不忙且未败时接请求。进入时保留 `data.loot`，堆仍有效才朝向并通知开始长动作。普通装备分支按保存的候选在超时结算；`ball` 请求转 `throw_pre`。可多持且可连翻时，第一件装备后向宿主重新取第二件候选；首件装备成功的分支会开始 `multiwield` 冷却。正常新翻找下，装备为 2 秒，`ball` 为 1 秒；受击续翻可走更短超时。[事件](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L122-L126)、[入态与计时](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L840-L896)、[结算](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L504-L548) |
| `doattack` | 图不忙且未败时读取当前 `combat.target`。按近距横扫、有效距离内炮击、符合 `TestTackle` 的冲撞、炮击后备、横扫后备、扎根或卡住才扑击的顺序尝试。图还单独接 `tackle`。该入口以图不忙、未败及事件目标有效为门禁，直接进入冲撞预备，装备、冷却以及 `TestTackle` 由原版发送方先行判断。[选择](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L10-L34)、[普通请求](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L85-L89)、[冲撞事件](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L127-L131) |
| `attack_swing` | 进入时面对有效目标并设置临时横扫伤害。第 12 帧重启攻击冷却并生成反向的 [[reference/prefabs/daywalker2_swipe_fx|横扫 FX]]，第 16 帧用宿主 combat 做圆弧伤害；收招或中断时复原默认伤害并清扫 FX，按命中记录结算武器次数。[生成和撤除](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L421-L438)、[横扫](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L1269-L1324)、[收招](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L1328-L1378) |
| `cannon_pre` → `cannon` | 后者在第 5 帧停止追踪目标，启动伤害区及连续激光，第 6–8 帧继续布段并共用同一命中集合。发射时就设本次 `hit`，之后用此标记结算炮的次数。[准备及发射](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L1381-L1500)、[次数及退态](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L1501-L1532) |
| `tackle_pre` → `tackle_loop` | 预备态盯住可用目标，动画结束转冲撞循环。循环先用有效目标的即时距离判定能否直接转掀起态。未转时再做范围攻击并判断阻挡；被阻挡转碰撞态，累计命中表记有指定目标也可转掀起态，超时进收招。武器使用和临时速度、伤害的清理按后继态与中断分支处理。[预备与中断](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L1698-L1762)、[即时距离入口](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L1779-L1805)、[范围攻击入口](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L1811-L1831)、[超时与退出](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L1880-L1895)、[碰撞与收招](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L1983-L2065) |

### 败北与掉落执行

- 世界填充外，`minhealth` 由宿主处理。普通回调要求拾荒疯猪已敌对、未埋伏且尚未败北，才设置 `defeated`；图接到事件且尚未在败北状态时切入 `defeat`。读档遇 `despawn` 才用 `MakeDefeated(true)` 恢复已败标记，然后按掉落记号选择进入哪一态。入态主手物走破碎分支；第 36 帧若装备尖刺走 `DropItemAsLoot`，其他冲撞装备和炮走破碎分支，并另外生成护甲与布料破碎 FX。尖刺掉落的 FX 在动画结束或自身读档时生成 `scraphat`，其护甲耐久在 6%–20% 之间。[宿主回调](../../../raw/current/scripts/prefabs/daywalker2.lua#L654-L658)、[败北门禁](../../../raw/current/scripts/prefabs/daywalker2.lua#L871-L884)、[读档强制恢复](../../../raw/current/scripts/prefabs/daywalker2.lua#L922-L934)、[状态接收](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L112-L116)、[装备分支](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L2266-L2320)、[装备动态选名](../../../raw/current/scripts/prefabs/daywalker2.lua#L365-L395)、[装备 FX 结算](../../../raw/current/scripts/prefabs/daywalker2_items.lua#L10-L23)、[读档和动画](../../../raw/current/scripts/prefabs/daywalker2_items.lua#L51-L63)、[尖刺掉落工厂](../../../raw/current/scripts/prefabs/daywalker2_items.lua#L71-L77)
- 同一第 36 帧遇已败且未掉落才标记 `looted`、恢复 `despawn` 并掉本体战利品。动画结束进 `defeat_idle_pre`，其后的暂留和移除由 [[reference/prefabs/daywalker#存读档与清场|宿主读档与退场]] 承接。[本体掉落及后续态](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L2285-L2341)、[退场计时](../../../raw/current/scripts/prefabs/daywalker2.lua#L660-L669)

## 常见陷阱与限制

- `GetNextItem` 提供候选；翻找请求被接收后，首次拾取使用缓存的 `data.loot`，双翻的第二件才在超时取新候选。推送外部请求前要以宿主真实状态筛选候选。[请求进入与入态](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L122-L126)、[候选保存](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L840-L867)、[双翻结算](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L504-L548)
- 与 [[reference/stategraphs/SGdaywalker|梦魇疯猪状态图]] 共用移动状态构造和部分震动函数。拾荒战斗图另挂睡眠、冰冻、落水上岸、坠落与电击公共状态，埋伏图单独挂电击。[公共构造](../../../raw/current/scripts/stategraphs/SGdaywalker_common.lua#L3-L109)、[拾荒移动和睡眠](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L2442-L2461)、[电击入口](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L2508-L2513)、[其他公共状态](../../../raw/current/scripts/stategraphs/SGdaywalker2.lua#L2571-L2575)、[埋伏电击](../../../raw/current/scripts/stategraphs/SGdaywalker2_buried.lua#L121-L174)

## 验证记录

- 源码核验（2026-11-22，Steam buildid 26474873）：两图加载、垃圾堆阶段、翻找装备、关键攻击时间点与败北结算。
- 未逐项覆盖激光伤害和掉落 FX 的动画资源、公共状态过渡细节。
- 未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
