---
title: "远古哨兵蜈蚣行为树（centipedebrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查远古哨兵蜈蚣何时尝试滚动、追击或退避，以及脱战归家、跟随和面向的门禁。"
aliases: ["centipedebrain", "远古哨兵蜈蚣行为树", "档案馆蜈蚣回家", "哨兵蜈蚣怎么追击"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: ["brains/centipedebrain.lua", "prefabs/archive_centipede.lua", "stategraphs/SGcentipede.lua", "behaviours/doaction.lua", "behaviours/chaseandattack.lua", "behaviours/runaway.lua", "behaviours/follow.lua", "entityscript.lua", "simutil.lua", "stategraphs/commonstates.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 远古哨兵蜈蚣行为树（centipedebrain）

## 快速判断

[[reference/prefabs/archive_centipede|远古哨兵蜈蚣]]使用 `centipedebrain`。根与内层优先级节点都传 0.25；图带 `charge` 时整组动作让位。其余按惊慌、请求翻滚、追击、冷却退避、归家、跟随、面向、站立处理。 [装配](../../../../raw/current/scripts/prefabs/archive_centipede.lua#L278-L285) · [优先树](../../../../raw/current/scripts/brains/centipedebrain.lua#L61-L88)

## 请求翻滚、追击和退避

- 有战斗目标且水平距离严格大于 10 就派 `rollattack`，候选函数没有返回缓冲动作，因此该 `DoAction` 节点仍可本次失败，树当次仍能判后续节点。请求未查攻击冷却，实际能否开始由[[reference/stategraphs/SGcentipede#翻滚碰撞与退场|状态图标签门]]决定。 [范围参数](../../../../raw/current/scripts/brains/centipedebrain.lua#L7-L15) · [派事件](../../../../raw/current/scripts/brains/centipedebrain.lua#L49-L55) · [空候选结果](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L42) · [图端门禁](../../../../raw/current/scripts/stategraphs/SGcentipede.lua#L18-L22) · [水平距离](../../../../raw/current/scripts/entityscript.lua#L1432-L1437)
- 没有当前目标或攻击冷却结束，才让追击节点尝试，参数为 10 秒和 20 距离。该节点未传独立找敌函数，初次进攻仍靠本体索敌，通用行为达到所传距离边界或有效计时严格超过 10 才主动放弃。仍有敌且攻击未冷却时改用当前目标直接作为 `RunAway` 引导对象，目标有效且严格近于 5 才开始，真正撤开到严格远于 8 可结束。 [两组条件](../../../../raw/current/scripts/brains/centipedebrain.lua#L57-L76) · [追击初始化及收尾](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L53) · [追击限额](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L96-L115) · [退避节点](../../../../raw/current/scripts/behaviours/runaway.lua#L118-L124) · [退避完成](../../../../raw/current/scripts/behaviours/runaway.lua#L152-L182)

## 归家、跟随与面向

- 无领袖且有家坐标、离家严格大于 1 时考虑归家，实际缓冲还要求无当前战斗目标。目标为空、位置为 `home`，`DoAction` 交 `WALKTO` 时请求跑步，但本图只接步行，实际起步进 `walk_start`。到点走通用 WALKTO 成功路径，不会回收实体。 [回家候选](../../../../raw/current/scripts/brains/centipedebrain.lua#L21-L29) · [距离门](../../../../raw/current/scripts/brains/centipedebrain.lua#L40-L47) · [走向点的分派](../../../../raw/current/scripts/brains/centipedebrain.lua#L75-L85) · [图的移动事件](../../../../raw/current/scripts/stategraphs/SGcentipede.lua#L8-L16) · [图装步行](../../../../raw/current/scripts/stategraphs/SGcentipede.lua#L257-L292) · [请求实际分派](../../../../raw/current/scripts/stategraphs/commonstates.lua#L388-L407) · [到达消费](../../../../raw/current/scripts/entityscript.lua#L1663-L1667)
- 有领袖时跟随的最小／期望／最大距离参数为 5／7／12。再下一级是面向严格近于 6 的最近可见活玩家，若选中的玩家带 `notarget` 则不继续寻找次近者；保持要求无该标签且严格近于 8。 [跟随参数](../../../../raw/current/scripts/brains/centipedebrain.lua#L77-L85) · [通用跟随](../../../../raw/current/scripts/behaviours/follow.lua#L82-L106) · [面向门](../../../../raw/current/scripts/brains/centipedebrain.lua#L31-L38) · [玩家搜索](../../../../raw/current/scripts/simutil.lua#L64-L90) · [严格近距](../../../../raw/current/scripts/entityscript.lua#L1439-L1441)

## 验证记录

- Steam build 26474873 静态核对行为优先级、翻滚请求与状态图、追击和归家边界。未实机，未验证不同地面的寻路成功率。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/mechanical-creatures-index|机械生物行为树]]。
