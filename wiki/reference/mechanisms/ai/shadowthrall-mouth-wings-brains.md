---
title: "墨荒巨口与双翼行为树"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查巨口何时请求潜伏，双翼如何让手角先攻、向队形位移动及补发出手请求。"
aliases: ["shadowthrall_mouth_brain", "shadowthrall_wings_brain", "墨荒巨口行为树", "墨荒双翼行为树", "墨荒巨口何时潜伏", "墨荒双翼轮流攻击"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/shadowthrall_mouth.lua", "prefabs/shadowthrall_wings.lua", "brains/shadowthrall_mouth_brain.lua", "brains/shadowthrall_wings_brain.lua", "stategraphs/SGshadowthrall_mouth.lua", "stategraphs/SGshadowthrall_wings.lua", "components/combat.lua", "behaviours/chaseandattack.lua", "behaviours/leash.lua", "behaviours/faceentity.lua", "behaviourtree.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 墨荒巨口与双翼行为树

## 快速判断

[[reference/prefabs/shadowthrall-mouth-wings|巨口和双翼墨荒]]实际挂载 `shadowthrall_mouth_brain`、`shadowthrall_wings_brain`，各树根优先级参数 0.5 秒。常规重选和留敌归 Prefab 战斗组件；暗影憎恶召唤入口会摘掉行为树，后续由[[reference/stategraphs/SGshadowthrall-mouth-wings|专用状态段]]推进。 [巨口挂载](../../../../raw/current/scripts/prefabs/shadowthrall_mouth.lua#L317-L324) [巨口召唤](../../../../raw/current/scripts/prefabs/shadowthrall_mouth.lua#L192-L215) · [双翼挂载](../../../../raw/current/scripts/prefabs/shadowthrall_wings.lua#L338-L345) [双翼召唤](../../../../raw/current/scripts/prefabs/shadowthrall_wings.lua#L131-L152) · [两树](../../../../raw/current/scripts/brains/shadowthrall_mouth_brain.lua#L16-L33) [双翼树](../../../../raw/current/scripts/brains/shadowthrall_wings_brain.lua#L73-L99)

## 巨口的潜伏请求

- 最高优先级是显形、有战斗目标且距上次受击严格超过 20 秒时发 `enterstealth`。时间取本体上次被攻击时间；连续没打中别人不单独计时。图接到请求若忙只设 `sg.mem.enterstealth`，回空闲才消费；不忙可直进 `stealth_on`。 [条件和优先级](../../../../raw/current/scripts/brains/shadowthrall_mouth_brain.lua#L4-L25) · [读取的时间字段](../../../../raw/current/scripts/components/combat.lua#L867-L869) · [请求消费](../../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L60-L68) [空闲门](../../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L309-L323)
- 接下来是通用追打，未另传最大追击时间、距离或攻击次数。若没有敌人且显形，一边以出生点作中心参数游荡、范围 6、最短等待参数 4 秒，一边等 6 秒发潜伏请求。末位也以相同参数游荡。普通追打发的移动意图可由巨口图另择跃起；潜伏时图改走隐身移动。 [追打与游荡](../../../../raw/current/scripts/brains/shadowthrall_mouth_brain.lua#L12-L30) · [追打参数](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L1-L19) · [并行和序列](../../../../raw/current/scripts/behaviourtree.lua#L661-L689) · [移动事件](../../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L26-L50)

## 双翼的轮次和补发攻击

- 自身冷却中即不是自己的轮次。否则只有自身 `lastattack` 已设，且某手或角带图、战斗组件和更早的 `lastattack`，并与双翼当前敌人匹配，才让这个队友。队友比较优先读其战斗目标，缺时才读它的吞食缓存。双翼出场写当前时间，读档后自身没记录才给带图的成员按随机排列写入当前时间减去顺次序号。 [轮次函数](../../../../raw/current/scripts/brains/shadowthrall_wings_brain.lua#L51-L71) · [出场写时](../../../../raw/current/scripts/stategraphs/SGshadowthrall_wings.lua#L133-L144) · [读档初始化](../../../../raw/current/scripts/prefabs/shadowthrall_wings.lua#L102-L119)
- 等轮次时先向队形点牵引，起止距离参数 2／0.5，队形点相对移动参考目标偏 8；其次向参考目标牵引，距离参数 10／6；最后尝试面对。移动参考目标先读自身目标，空时才用角部的吞食缓存，面对节点可保留两类之一的有效对象。牵引成功会被装饰器翻成失败，让下一个节点得以尝试。 [移动和面对目标](../../../../raw/current/scripts/brains/shadowthrall_wings_brain.lua#L17-L49) · [等轮次分支](../../../../raw/current/scripts/brains/shadowthrall_wings_brain.lua#L73-L82) · [牵引语义](../../../../raw/current/scripts/behaviours/leash.lua#L10-L28) · [成功翻转](../../../../raw/current/scripts/behaviourtree.lua#L411-L423) · [面对有效性](../../../../raw/current/scripts/behaviours/faceentity.lua#L43-L54)
- 若上一步没接管，通用追打与延时补请求并行。并行被访问时，补请求等 1 秒，此后只要该节点继续运行、双翼没攻击标签且轮到它，就用届时战斗目标发送 `doattack`，它不直接调用 `TryAttack` 的范围门。图仍查忙碌、手或角是否有攻击标签，以及事件目标有效性。等轮次分支未接管时通用追打仍可被访问。最后才以记录的出生点为中心参数、范围 6 游荡。 [并行与后备](../../../../raw/current/scripts/brains/shadowthrall_wings_brain.lua#L73-L99) · [等待条件](../../../../raw/current/scripts/behaviourtree.lua#L242-L253) [并行规则](../../../../raw/current/scripts/behaviourtree.lua#L661-L689) · [普通尝试的范围门](../../../../raw/current/scripts/components/combat.lua#L780-L795) · [图的实际出手门](../../../../raw/current/scripts/stategraphs/SGshadowthrall_wings.lua#L3-L26)

## 验证记录

Steam 26474873 静态核对实装树、轮次时钟、动画门及宿主卸脑。未运行游戏或测多个同伴同时结束攻击时的调度。
- 2026-12-20，Steam build 27519578（R2-CARRY）：本页 sources 中 components/combat.lua、behaviours/chaseandattack.lua、behaviours/faceentity.lua 有变更；本版判断「来源虽变化，未发现需调整的结论或行号。」成立：复核 4 条指向这些文件的源码链接，均不在 diff hunk 内、新旧同行同文；正文未命中该批变更的事实符号，无结论受影响。 共享依据见 [沿用记录](../../../updates/build-27519578/index.md#wiki-沿用记录)；未运行游戏。

返回 [[index/reference/mechanisms/ai/shadow-creatures-index|梦魇与暗影生物行为树]]。
