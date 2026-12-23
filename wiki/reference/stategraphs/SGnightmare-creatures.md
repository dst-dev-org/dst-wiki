---
title: "理智梦魇、潜伏梦魇与恐怖利爪状态图"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查三张梦魇图的实际攻击目标、陆地受击闪避、潜伏梦魇双角反击、恐怖利爪船沿换位和换体退场。"
aliases: [SGshadowcreature, SGruinsnightmare, SGoceanshadowcreature, 梦魇攻击帧, 潜伏梦魇双角反击, 恐怖利爪换位, 恐怖尖喙下海]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGshadowcreature.lua, stategraphs/SGruinsnightmare.lua, stategraphs/SGoceanshadowcreature.lua, prefabs/shadowcreature.lua, prefabs/nightmarecreature.lua, prefabs/oceanshadowcreature.lua, prefabs/ruinsnightmare_horn_attack.lua, components/combat.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 理智梦魇、潜伏梦魇与恐怖利爪状态图

## 快速判断

- [[reference/prefabs/nightmare-creatures|四种梦魇]]实际装三张图。爬行恐惧和恐怖尖喙用 `SGshadowcreature`，潜伏梦魇用 `SGruinsnightmare`，二者的图内名同为 `shadowcreature`。恐怖利爪用 `SGoceanshadowcreature`，图内名 `oceanshadowcreature`。三张图初态都为 `appear`，共有 `GOHOME → action` 缓冲入口。[陆地图装载与注册](../../../raw/current/scripts/prefabs/shadowcreature.lua#L345-L348) [通用图](../../../raw/current/scripts/stategraphs/SGshadowcreature.lua#L328) [遗迹装载](../../../raw/current/scripts/prefabs/nightmarecreature.lua#L234-L241) [潜伏梦魇指定图](../../../raw/current/scripts/prefabs/nightmarecreature.lua#L301-L315) [遗迹图](../../../raw/current/scripts/stategraphs/SGruinsnightmare.lua#L442) [海上装载](../../../raw/current/scripts/prefabs/oceanshadowcreature.lua#L431-L440) [海图](../../../raw/current/scripts/stategraphs/SGoceanshadowcreature.lua#L388) [通用动作](../../../raw/current/scripts/stategraphs/SGshadowcreature.lua#L3-L6) [遗迹动作](../../../raw/current/scripts/stategraphs/SGruinsnightmare.lua#L3-L6) [海上动作](../../../raw/current/scripts/stategraphs/SGoceanshadowcreature.lua#L3-L6)

## 近击与受击

| 装载 | 出手和反应 |
|---|---|
| `SGshadowcreature` | 非忙且活着时接 `doattack`，缓存事件目标。第 14 帧发声，第 16 帧以缓存目标请求攻击；空缓存由战斗组件回退到届时目标。仅围绕该攻击同步监听 `attacked` 标记反伤，第 17 帧读它，仍活着才进 `hit`。一般受击只有不在攻击、受击或禁攻、且仍活才进 `hit`；消失动画结束最多试四个随机可通行点，失败也进 `appear`。普攻结束约三分之一概率先试丢敌，再写 `forceretarget` 并进嘲讽，入态并未即时重选。随后三秒周期的重选回调若走到普通分支才读并清此标志；宝库守卫分支可提前返回。[事件](../../../raw/current/scripts/stategraphs/SGshadowcreature.lua#L14-L36) [攻击与反伤](../../../raw/current/scripts/stategraphs/SGshadowcreature.lua#L115-L156) [受击闪避](../../../raw/current/scripts/stategraphs/SGshadowcreature.lua#L159-L183) [定时重选](../../../raw/current/scripts/prefabs/shadowcreature.lua#L321-L328) [读取标志前的宝库分支](../../../raw/current/scripts/prefabs/shadowcreature.lua#L57-L95) [标准回退](../../../raw/current/scripts/components/combat.lua#L1120-L1154) |
| `SGruinsnightmare` | 普攻仍缓存事件目标；若从移动态进入，前摇多 4 帧。因此原地／移动分别第 14／18 帧发声、第 16／20 帧出手、有效反伤第 17／21 帧进 `hit`。入态有位面组件才开启前冲，原地从第 9、10 帧加速，随后逐步减速到第 22 帧停，移动起手整段延后 4 帧，攻击态未另设离态清覆盖速度。通常受击在非 `attack`、`hit`、`noattack` 且未死时按 `≤0.75` 的抽样门进双角反击，否则普通闪避。[受击和入态](../../../raw/current/scripts/stategraphs/SGruinsnightmare.lua#L12-L24) [前摇偏移](../../../raw/current/scripts/stategraphs/SGruinsnightmare.lua#L148-L162) [出手、冲刺与状态收尾](../../../raw/current/scripts/stategraphs/SGruinsnightmare.lua#L198-L280) [抽样常数](../../../raw/current/scripts/tuning.lua#L8414) |
| `SGoceanshadowcreature` | 非忙且活着时接 `doattack`，处理器不传事件目标；第 14 帧发声，第 17 帧的空参 `DoAttack` 由战斗组件取当时目标，经过通常命中门。受击换位由 prefab 的监听请求，状态图不接普通 `hit`。`boatteleport` 与上岸事件拒绝攻击、受击、传送、禁攻或已死的状态。[事件](../../../raw/current/scripts/stategraphs/SGoceanshadowcreature.lua#L8-L42) [攻击帧](../../../raw/current/scripts/stategraphs/SGoceanshadowcreature.lua#L125-L154) [实参回退](../../../raw/current/scripts/components/combat.lua#L1120-L1154) [受击监听](../../../raw/current/scripts/prefabs/oceanshadowcreature.lua#L239-L252) |

### 潜伏梦魇的双角

- `horn_attack` 入态记施害者，消失动画结束先尝试随机传送（最多 12 次），缓存施害者仍有效且本体存活才放两只[[reference/prefabs/ruinsnightmare_horn_attack|穿地犄角]]。随后切隐藏并加 `invisible`，即使当时找不到施害者也照样隐藏。任一角抵达布置时固定的交会点后转碎影、移除另一只，给宿主排 1 秒后的 `reappear`；这一步不要求曾对对象造成伤害。宿主在仍隐藏且活着时才显示并进 `appear`。若反击没生成角或两角先被清除，图的此状态并无自发重现计时。[试点与放角](../../../raw/current/scripts/stategraphs/SGruinsnightmare.lua#L97-L122) [隐身条件](../../../raw/current/scripts/stategraphs/SGruinsnightmare.lua#L301-L325) [抵达与调度](../../../raw/current/scripts/prefabs/ruinsnightmare_horn_attack.lua#L55-L72) [出场延迟](../../../raw/current/scripts/prefabs/ruinsnightmare_horn_attack.lua#L33) [宿主重现门](../../../raw/current/scripts/stategraphs/SGruinsnightmare.lua#L24-L32)

## 海陆换体与船沿换位

- `teleport_to_sea` 第 40 帧、`teleport_to_land` 第 42 帧出退场特效，伤害不在这两帧结算。动画队列结束后分别调用陆转海、海转陆函数，旧体再无条件移除；换体成功才发世界交换通知。尖喙入态也先出一次退场特效。[陆转海执行](../../../raw/current/scripts/stategraphs/SGshadowcreature.lua#L278-L309) [海转陆执行](../../../raw/current/scripts/stategraphs/SGoceanshadowcreature.lua#L345-L370) [通知](../../../raw/current/scripts/prefabs/shadowcreature.lua#L209-L220) [反向通知](../../../raw/current/scripts/prefabs/oceanshadowcreature.lua#L302-L313)
- `boatteleport` 播消失动画，再读当时战斗目标和它的当前平台。目标有平台就优先取该平台；没有目标或平台时，以 `<0.333` 抽到才回用原船。所选船有效则必要时重挂，再定位到船半径加 0.5 处。普通换位以目标方向为中心取总宽 π/4 的角段，随机标志置位或缺目标则全向抽角。若没可用船先卸挂，水面以距离 6 的参数试八个方向，可用就重现，否则直接删。涟漪在消失前半段缩到零，对应[[reference/prefabs/oceanhorror_ripples|挂点与涟漪]]。[换位常量](../../../raw/current/scripts/stategraphs/SGoceanshadowcreature.lua#L96-L97) [换位执行](../../../raw/current/scripts/stategraphs/SGoceanshadowcreature.lua#L156-L233) [船缘间距](../../../raw/current/scripts/tuning.lua#L5603-L5607)

## 丢敌、死亡和消散

- 理智陆体与海体在进空闲、步态第 0 帧等节点调用自身留敌函数，先查丢敌，再执行强制消散或已标消散且无敌的退场；到期丢敌但未消散则嘲讽。潜伏梦魇没有安装这套留敌回调，虽图有对应检查，通常不因敌人恢复理智丢失目标。三图 `death` 入态即掉落再等消融和音效尾段移除；`disappear` 入态没有掉落。理智陆体和海体的驱散事件可直接进 `disappear`。[陆图空闲与步进](../../../raw/current/scripts/stategraphs/SGshadowcreature.lua#L72-L112) [陆图消散和步态](../../../raw/current/scripts/stategraphs/SGshadowcreature.lua#L219-L325) [海图空闲与步进](../../../raw/current/scripts/stategraphs/SGoceanshadowcreature.lua#L81-L122) [海图步态](../../../raw/current/scripts/stategraphs/SGoceanshadowcreature.lua#L373-L385) [遗迹回调门](../../../raw/current/scripts/stategraphs/SGruinsnightmare.lua#L74-L95) [遗迹装配](../../../raw/current/scripts/prefabs/nightmarecreature.lua#L243-L264) [遗迹死亡／消散](../../../raw/current/scripts/stategraphs/SGruinsnightmare.lua#L357-L398) [海图死亡／消散](../../../raw/current/scripts/stategraphs/SGoceanshadowcreature.lua#L279-L329)

## 验证记录

- Steam build 26474873 静态核对状态装载、出手目标、双角与跨水退场。未实机测反伤、船体叠合和时间线在不同动画下的表现。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/shadow-creatures-index|梦魇与暗影生物状态图]]。
