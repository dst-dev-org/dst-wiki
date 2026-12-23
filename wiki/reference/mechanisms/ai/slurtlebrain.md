---
title: "蛞蝓龟与蜗牛龟行为树（slurtlebrain、slurtlesnailbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查两种洞穴龟的缩壳阈值、护巢追击与逃离差异、找食偷物和回巢顺序。"
aliases: ["slurtlebrain", "slurtlesnailbrain", "蛞蝓龟行为树", "蜗牛龟行为树", "洞穴龟缩壳条件", "蛞蝓龟偷矿"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/slurtle.lua", "brains/slurtlebrain.lua", "brains/slurtlesnailbrain.lua", "behaviours/useshield.lua", "behaviours/chaseandattack.lua", "behaviours/runaway.lua", "behaviours/wander.lua", "stategraphs/SGslurtle.lua", "actions.lua", "bufferedaction.lua", "components/thief.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 蛞蝓龟与蜗牛龟行为树（slurtlebrain、slurtlesnailbrain）

## 快速判断

[[reference/prefabs/slurtle-creatures|蛞蝓龟]]用 `slurtlebrain`，蜗牛龟用 `slurtlesnailbrain`，两棵树根重评参数为 0.25 秒。两者都先试缩壳，再试通用惊慌与电围栏避险。蛞蝓龟随后在有目标时尝试追击，参数为 60 秒和追距 40；蜗牛龟在该位置尝试逃离半径 12 内可见、带 `character` 且无 `notarget` 的对象，还排除涂黏糊糊的药膏者，距当前威胁严格大于 14 才停止。 [实际装配](../../../../raw/current/scripts/prefabs/slurtle.lua#L203-L220) · [蜗牛龟装配](../../../../raw/current/scripts/prefabs/slurtle.lua#L243-L259) · [蛞蝓龟树](../../../../raw/current/scripts/brains/slurtlebrain.lua#L133-L148) · [蜗牛龟树](../../../../raw/current/scripts/brains/slurtlesnailbrain.lua#L141-L156) · [常量与威胁](../../../../raw/current/scripts/brains/slurtlesnailbrain.lua#L12-L22) · [蜗牛龟威胁过滤](../../../../raw/current/scripts/brains/slurtlesnailbrain.lua#L43-L50) · [追击时限](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L104-L115) · [撤离](../../../../raw/current/scripts/behaviours/runaway.lua#L142-L179)

## 何时缩壳

- 共用 `UseShield` 对两者的累计受击量分别用严格超过 150 或 10 的门槛，也会因受火伤、收到敌对投射物或仍在史诗惊吓计时内触发。受击事件还要通过装备相关筛选，处于冻结时不累计。对非投射物的已缩壳受击可刷新最后受击时间，并只重播壳内受击表现。 [参数](../../../../raw/current/scripts/brains/slurtlebrain.lua#L9-L16) · [另一型参数](../../../../raw/current/scripts/brains/slurtlesnailbrain.lua#L15-L22) · [伤害阈值](../../../../raw/current/scripts/tuning.lua#L627-L645) · [监听](../../../../raw/current/scripts/behaviours/useshield.lua#L22-L40) · [判定与受击](../../../../raw/current/scripts/behaviours/useshield.lua#L79-L124)
- 节点满足条件或本就带壳态时可以发 `entershield`，电击会挡启动或让运行中的节点失败。出壳需距最后一次记录的受击严格超过 2 秒、史诗惊吓已过且不再持续受火伤。实际吸收与标签由[[reference/stategraphs/SGslurtle|状态图]]提交。 [等待](../../../../raw/current/scripts/behaviours/useshield.lua#L54-L77) · [事件分派](../../../../raw/current/scripts/behaviours/useshield.lua#L126-L169)

## 找食、偷取和回巢

- 饲料行为先吃自己库存里的元素食物，否则在半径 30 内找已在场至少 8 秒、可见且在有效地面上的食物，试图拾取。蛞蝓龟拾取动作把距离参数设为 1.5，蜗牛龟沿用默认。 [蛞蝓龟觅食](../../../../raw/current/scripts/brains/slurtlebrain.lua#L36-L56) · [蜗牛龟觅食](../../../../raw/current/scripts/brains/slurtlesnailbrain.lua#L51-L76)
- 偷取节点在半径 13 内找目标，两型都在这一阶段排除有酸膏增益的候选实体。蛞蝓龟扫描库存、容器、`slurtlepickable`，并排除两种龟。蜗牛龟扫描玩家或容器。两者会从选中实体的背部装备容器和普通库存，或该实体自己的容器，收集并随机挑可吃物。蛞蝓龟另有可互动采摘物的后备。 [蛞蝓龟筛选](../../../../raw/current/scripts/brains/slurtlebrain.lua#L58-L131) · [蜗牛龟筛选](../../../../raw/current/scripts/brains/slurtlesnailbrain.lua#L78-L139)
- 偷取动作到执行时要求物品仍被持有且持有者与初次登记一致，距物品严格小于 4。两棵树已经指定了物品，因此盗取组件只在自行挑物时才用的 `nosteal` 筛选不会用于这一项。执行仍检查持有者的库存或容器是否防偷，也不会再检查酸膏。动作带攻击标志时，组件可先尝试攻击库存持有人，或可装备容器的持有人，再尝试掉物。 [缓冲条件](../../../../raw/current/scripts/bufferedaction.lua#L39-L46) · [距离与持有者](../../../../raw/current/scripts/actions.lua#L812-L829) · [攻击和偷取](../../../../raw/current/scripts/components/thief.lua#L11-L55)
- 更高节点让位后，距 `lastmeal` 严格超过 70 秒且巢实体有效、未燃烧时，才排回巢动作。`lastmeal` 从 0 开始，以状态图尝试进食时写入。最后的游荡读 `knownlocations.home`，有点且距离严格超过 40 才走回该点，缺坐标时从当前位置选方向。 [出厂时间](../../../../raw/current/scripts/prefabs/slurtle.lua#L185-L191) · [进食写时钟](../../../../raw/current/scripts/stategraphs/SGslurtle.lua#L207-L211) · [两型回巢门禁](../../../../raw/current/scripts/brains/slurtlebrain.lua#L22-L34) · [蜗牛龟回巢](../../../../raw/current/scripts/brains/slurtlesnailbrain.lua#L29-L41) · [游荡回点](../../../../raw/current/scripts/behaviours/wander.lua#L86-L129)

## 验证记录

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
