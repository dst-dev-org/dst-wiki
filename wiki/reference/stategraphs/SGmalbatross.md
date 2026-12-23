---
title: "邪天翁状态图（SGmalbatross）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "邪天翁的扫击和拍浪在第 29 帧尝试命中，目标读取时点各异。俯冲按沿途候选延时结算。海上与地表死亡分别在不同时间结算清单，羽毛生成使用两态各自的时间线。"
aliases: ["SGmalbatross", "邪天翁状态图", "邪天翁攻击帧", "邪天翁俯冲撞桅", "邪天翁死亡掉落帧"]
tags: [state-machine, event, loot]
dst_build: "steam-buildid:27519578"
sources: ["stategraphs/SGmalbatross.lua", "stategraphs/commonstates.lua", "stategraph.lua", "prefabs/malbatross.lua", "prefabs/corpses.lua", "prefabs/corpses_defs.lua", "prefabs/boat.lua", "brains/malbatrossbrain.lua", "behaviours/faceentity.lua", "components/combat.lua", "components/health.lua", "components/boatphysics.lua", "components/deathloothandler.lua", "componentutil.lua", "entityscript.lua", "ocean_util.lua", "actions.lua", "bufferedaction.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 邪天翁状态图（SGmalbatross）

## 快速判断

- 职责与适用：`SGmalbatross` 是 [[reference/prefabs/malbatross|邪天翁]] 主模拟活体与尸体共同加载的状态图，内部图名 `malbatross`。活体处理战斗、捕鱼、入场与退场，尸体使用通用尸体状态。[活体接入](../../../raw/current/scripts/prefabs/malbatross.lua#L452-L472) [尸体配置](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1154-L1164) [尸体接入](../../../raw/current/scripts/prefabs/corpses.lua#L768-L770) [图名](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L903-L918)
- 优先使用：选动作看 [[reference/mechanisms/ai/malbatrossbrain]]，查实际命中区分[普通扫击与拍浪](#普通扫击与拍浪)和[俯冲碰撞](#俯冲碰撞)，查击杀看[死亡帧与留尸替换](#死亡帧与留尸替换)。
- 重要副作用：两类扫击即使打空，也会执行采样点处的推船／布浪分支。撞桅时，活体的碰撞回调负责拆毁和掉毛。[扫击](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L640-L644) [采样点分支](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L47-L75) [撞桅回调](../../../raw/current/scripts/prefabs/malbatross.lua#L252-L290)
- 修改边界：本文帧号相对各自状态进入起算。切态会重置状态计时与时间线索引。已登记的实体延时回调有自己的触发时钟。[切态](../../../raw/current/scripts/stategraph.lua#L579-L591) [碰撞延时](../../../raw/current/scripts/prefabs/malbatross.lua#L298-L301)

## 关键流程

| 入口 | 执行状态与结果 | 后续及证据 |
|---|---|---|
| 世界刷新器直接 `arrive` | 入场带 `swoop`、`flight`、`noattack`、`nosleep`、`noelectrocute` 等状态标签。第 14 帧解除后三个保护标签，动画结束转 `idle` | Brain 在 `swoop` 状态让位。[入场](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L185-L210) [Brain 门禁](../../../raw/current/scripts/brains/malbatrossbrain.lua#L256-L273) |
| `depart` 或吃完鱼后的 `idle` 分支 | 请求事件须存活，且空闲或处在非触电 `hit`。鱼群标志命中时由 `idle` 动画结束直接离场。进入 `depart` 后停止移动、丢目标，第 32 帧加 `noattack` | 退场动画结束才调主体 `Relocate()`。引擎实体休眠另有换区计时。[事件](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L91-L95) [待机分支](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L172-L181) [离场](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L212-L237) [休眠计时](../../../raw/current/scripts/prefabs/malbatross.lua#L209-L226) |
| `ACTIONS.EAT` | `eat_dive` 入态缓存缓冲动作中的鱼。第 19 帧布置环形浪并加 `noattack`、`noelectrocute`。动画结束以默认 50% 概率掷签，掷中且缓存鱼有效才进 `eatfish` | `eatfish` 入态跳到鱼的位置并移除鱼，饱食 15–25 秒。`nofish` 在失败时使再次觅食等 10 秒。两者都清缓冲动作，动画结束有被追踪鱼群就朝它俯冲，否则转 `idle`。[接线](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L6-L11) [捕食](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L239-L287) [成功](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L356-L410) [失败](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L317-L354) [调谐](../../../raw/current/scripts/tuning.lua#L5073-L5084) [对鱼群俯冲](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L136-L143) |
| `ACTIONS.HAMMER` | `hammer` 第 28 帧仍有同类型缓冲动作才提交 | 结算还检查动作有效性，包括装满的原条件与可锤状态，普通路径做 1 点锤工。动画结束回 `idle`。[执行帧](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L290-L315) [有效性](../../../raw/current/scripts/bufferedaction.lua#L39-L50) [锤工](../../../raw/current/scripts/actions.lua#L1694-L1747) [锤击接线](../../../raw/current/scripts/actions.lua#L1781-L1792) |
| `dosplash` | 活体、未冻、未睡、未处在触电状态，还须处于无视觉地面、无当前平台的海面。通过后清 `readytodive`，进 `combatdive` | 入水第 19 帧与出水第 1 帧布环形浪。入水动画结束再等 2 秒出水，按出水时的战斗目标向反方向试 12／8／4 单位可游泳偏移，无目标或无偏移就留原处。退出 `combatdive_pst` 设置 `staredown`。[事件门禁](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L97-L104) [潜水](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L653-L691) [出水](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L693-L734) [造浪参数](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L40-L42) |

### 普通扫击与拍浪

1. `doattack` 要求活体且非 `busy`，或处在非触电 `hit`。它调用 `GoToState("attack")` 时省略目标。公共 `attack` 入态停止移动、播 `atk`、启动冷却并保存入态目标，此处存下的是 `nil`，第 29 帧的 `DoAttack` 随后读取执行时的当前目标。普通受击的公共状态处理还受 `busy` 等门禁约束，触电有独立条件。[事件](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L120-L126) [入态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1420-L1444) [执行帧](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L795-L809) [目标回取](../../../raw/current/scripts/components/combat.lua#L1120-L1132) [受击门禁](../../../raw/current/scripts/stategraphs/commonstates.lua#L282-L310)
2. 对峙会由 `FaceEntity` 在待机时进入 `alert`。每次 `alert` 动画结束先掷 20% 嘲讽，其余情况下有战斗目标且没有 `splashdelay` 才开启 8–10 秒间隔并携带该目标进入 `wavesplash`。`wavesplash` 入态面朝并缓存目标，第 29 帧仍把这份目标交给 `DoAttack`。非空旧目标即使在前摇中失效，也不会自动换成新目标。[朝向节点](../../../raw/current/scripts/behaviours/faceentity.lua#L33-L51) [警戒后分支](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L736-L767) [目标缓存](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L615-L649) [目标回取](../../../raw/current/scripts/components/combat.lua#L1120-L1132)
3. 两条路线第 29 帧都先尝试战斗组件命中，再执行海面作用。打击重查有效性、可受击性和范围。主目标打空仍可能执行启用中的 AOE。海面作用在朝向左右随机 10° 内取方向，向前 3.5 单位查平台。命中平台按本体朝向施加 0.75 强度，平台有 `hullhealth` 时对其 `health` 提交 −5。检查点无平台且不在视觉地面时，尝试布置三道 `wave_med`，生成函数还逐个排除可通行的实际浪点。三道浪的初始马达速度前向分量都是 4，中间一道的横向分量为 0，两侧分别为 −1 和 +1。[第 29 帧](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L640-L644) [命中](../../../raw/current/scripts/components/combat.lua#L1059-L1098) [打空分支](../../../raw/current/scripts/components/combat.lua#L1147-L1154) [推船与造浪](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L44-L76) [船体装配](../../../raw/current/scripts/prefabs/boat.lua#L577-L583) [波浪执行](../../../raw/current/scripts/ocean_util.lua#L29-L76) [数值](../../../raw/current/scripts/tuning.lua#L5068-L5072)

### 俯冲碰撞

1. `doswoop` 要求活体、未冻、未睡、未触电。接受后登记 10–16 秒恢复 `readytoswoop` 的任务，以 `data.target` 或当前战斗目标进入 `swoop_pre`。入态缓存目标，第 11 帧锁定方向。此前缓存目标仍有效就追踪其位置。吃鱼结束朝鱼群俯冲则直接进 `swoop_pre`。[事件](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L105-L110) [鱼群直入](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L136-L143) [锁向](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L512-L542)
2. `swoop_loop` 以马达速度 15 前冲 1 秒。它周期性在半径 2 内找带 `tree`、`mast`、`_health` 任一的实体，过滤 `INLIMBO`、`fx`、`malbatross`、`boat`、`boatbumper`，调用本体 `oncollide`。扫描间隔为 3/30 秒，碰撞回调等 2 帧再执行并重查目标有效性与去重，未要求二次测距。冲刺入态禁用 AOE，退出恢复，随后 `swoop_pst` 动画完转 `taunt`。[候选标签](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L3-L4) [冲刺](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L544-L612) [延时重查](../../../raw/current/scripts/prefabs/malbatross.lua#L252-L263) [延时登记](../../../raw/current/scripts/prefabs/malbatross.lua#L298-L301)
3. 同时带 `smashable` 与 `health` 的有效对象先走 `Kill()`。其余若可做工且动作不是 `NET`，则调用 `Destroy`，并记录该对象 3 秒。该分支的桅杆额外掉 3 个羽毛落体，另有两次独立 30% 机会，所在船还按冲撞时读到的速度方向受力。剩余有生命组件且存活的对象也记 3 秒，并交战斗组件用内部武器尝试命中，武器标称伤害 75。离开 `swoop_loop` 会恢复 AOE，尚未执行的延时碰撞仍按执行时的战斗设置结算。[碰撞分支](../../../raw/current/scripts/prefabs/malbatross.lua#L248-L301) [武器](../../../raw/current/scripts/prefabs/malbatross.lua#L328-L342) [位移力](../../../raw/current/scripts/components/boatphysics.lua#L340-L342) [攻击和 AOE 门禁](../../../raw/current/scripts/components/combat.lua#L1120-L1154) [恢复](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L580-L587)

### 死亡帧与留尸替换

| 条件 | 结算顺序 | 未完成步骤与清理 |
|---|---|---|
| 视觉地面、当前有平台，或 `IsOnOcean()` 为假 | 进公共 `death` 立即调 `DropDeathLoot()`，第 33／35／38 帧各生成一个羽毛落体，第 34／36 帧另各掷 30%，第 39 帧把累计落体数补到至少 24 | `DropDeathLoot` 根据 `health.is_corpsing` 当场生成清单或先存起。羽毛始终由时间线直接放出，进尸体态后未走到的帧停止执行。[选态](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L78-L80) [公用死亡入态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1446-L1468) [地表帧](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L810-L842) [清单分支](../../../raw/current/scripts/entityscript.lua#L2172-L2205) |
| 开放海面 `death_ocean` | 入态移除物理碰撞，排入海上死亡和待机动画。第 33–39 帧的羽毛结算与地表相同，第 42 帧尝试生成水花和一圈浪，然后调 `DropDeathLoot()` | 默认开放海面不留尸。若改动留尸规则而在第 42 帧前因休眠早切，则还没有这份清单可以交接。环形造浪最多尝试 12 个位置，并逐点过滤可通行点。[[reference/prefabs/malbatross#死亡羽毛与留尸|默认规则]] [海上死亡](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L460-L510) [环形浪](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L40-L42) [点位过滤](../../../raw/current/scripts/ocean_util.lua#L29-L67) [早切](../../../raw/current/scripts/components/health.lua#L556-L610) |
| 死亡时已标记 `is_corpsing` | `animover` 且 `AnimDone()` 时入 `corpse`，一般下一帧尝试替换。引擎实体休眠可立即切入 `corpse` 并派发 `forcecorpsereplace`，跳过死亡时间线。读档死亡 `file_load` 时，若支持尸体且已见死亡掉落等级大于 0，也可以直接进 `corpse` | 替换会复判留尸门禁，成功时把已有 `GetDeathLoot()` 传给尸体，并移除原本体。复判失败走隐藏／侵蚀路径。落体与尸体清单分开，替换流程不重放羽毛帧。[休眠早切](../../../raw/current/scripts/components/health.lua#L556-L610) [动画结束](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2899) [读档分支](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L111-L118) [载入死亡](../../../raw/current/scripts/components/health.lua#L164-L186) [读档判据](../../../raw/current/scripts/stategraphs/commonstates.lua#L367-L370) [等级持久化](../../../raw/current/scripts/components/deathloothandler.lua#L21-L37) [替换与回退](../../../raw/current/scripts/stategraphs/commonstates.lua#L2532-L2585) [复判与交接](../../../raw/current/scripts/componentutil.lua#L1563-L1602) |

## 常见陷阱与限制

- 觅食 Brain 的鱼需要未被持有且在不可通行点。`eat_dive` 保存鱼后在动画结束自行随机并检查实体是否仍有效，成功时由 `eatfish` 直接移除。对照锤网路径，后者经 `PerformBufferedAction()` 再检查动作有效性。[觅食](../../../raw/current/scripts/brains/malbatrossbrain.lua#L172-L200) [缓存与检查](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L246-L285) [移除](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L360-L375) [锤击](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L290-L307)
- 传入 `"med"` 时 `spawnsplash` 虽为局部变量选了小一档注册，执行行仍固定生成 `splash_green_large`，仅在无视觉地面且无平台的点生成。[喷水实现](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L22-L38) [[reference/prefabs/splash_green#常见陷阱与限制|水花差异]]

## 验证记录

- 源码审阅：2026-11-22，Steam buildid 26474873。核对实际 SG 宿主、两类扫击对象与船浪分支、俯冲候选与延时结算、消费执行、死亡分流和留尸复判。
- 未覆盖：动画资源中的帧长度与引擎碰撞体细节、所有睡眠与电击组合、波浪落点的实机表现。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
