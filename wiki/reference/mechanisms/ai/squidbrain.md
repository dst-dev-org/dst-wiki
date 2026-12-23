---
title: "鱿鱼行为树（squidbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: "mechanism"
summary: "查鱿鱼被钓时怎样挣扎和选钓者、什么时候先喷墨、如何分鱼及跟随群体坐标。"
aliases: ["squidbrain", "鱿鱼行为树", "鱿鱼挣扎", "鱿鱼鱼群目标"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/squid.lua, prefabs/squidherd.lua, brains/squidbrain.lua, behaviours/follow.lua, behaviours/wander.lua, components/herd.lua, components/oceanfishable.lua, tuning.lua]
reliability: "verified"
validation: "source-reviewed"
status: "active"
---

# 鱿鱼行为树（squidbrain）

## 快速判断

[[reference/prefabs/squid|鱿鱼]]装 `squidbrain`，根重评参数 0.25 秒，有 `jumping` 时整组让位。惊慌、避电围栏和附近攻墙排在鱼竿、战斗、找鱼及游荡之前。动作的实际发射、吃食和抢钩看[[reference/stategraphs/SGsquid|鱿鱼状态图]]。 [挂载](../../../../raw/current/scripts/prefabs/squid.lua#L180-L211) [根顺序](../../../../raw/current/scripts/brains/squidbrain.lua#L173-L238)

## 钓线和战斗

- 有鱼竿时，先尝试把严格近于 8 的钓者设为战斗目标。设敌函数固定返回假，这次依旧可进入后续钓线动作。更新挣扎态后优先走挣扎游荡，否则走疲惫游荡。两者都以杆位置作锚，最大锚距参数 26，附带游荡偏移参数 6，挣扎朝远离杆的方向加随机偏角并跑，疲惫朝杆附近选角并走。 [钓线距与参数](../../../../raw/current/scripts/brains/squidbrain.lua#L27-L37) [锚和朝向](../../../../raw/current/scripts/brains/squidbrain.lua#L150-L171) [锚距](../../../../raw/current/scripts/tuning.lua#L248) [钓者与根](../../../../raw/current/scripts/brains/squidbrain.lua#L180-L216) [挣扎切换](../../../../raw/current/scripts/components/oceanfishable.lua#L167-L176) [游荡点](../../../../raw/current/scripts/behaviours/wander.lua#L110-L129)
- 钓线分支让位而仍有战斗目标时，若无 `ink_cooldown` 先请求对敌 `TOSS`，再尝试追击，追击参数 10 秒／30 距离。脑只决定请求，发射帧以图为准。 [冷却候选](../../../../raw/current/scripts/brains/squidbrain.lua#L100-L107) [追击常量](../../../../raw/current/scripts/brains/squidbrain.lua#L22-L27) [优先关系](../../../../raw/current/scripts/brains/squidbrain.lua#L218-L225)

## 选鱼、跟随和群体位置

- 没有吞鱼冷却时，先在 15 内找带 `oceanfish` 的候选，筛选回调查看**自己**所在点是否海面。选中后存入 `foodtarget`，以鱼为中心取 10 内有可钓组件、且确在海面的鱼。有群时，给未选鱼或正选到这同一条鱼的成员各随机分配鱼。自身若在群成员表中也可被重新分配，自己的 `foodtarget` 可能随之换成另一条鱼，而本次 `EAT` 仍指向最初候选，并在动作校验排除已被持有的库存物。 [范围](../../../../raw/current/scripts/brains/squidbrain.lua#L16-L27) [候选、分配与动作](../../../../raw/current/scripts/brains/squidbrain.lua#L109-L148)
- 找鱼动作让位后跟食物，最小／期望／最大参数为 2／4／6。已有缓存会在目标失效或大持有者是口袋维度容器时清掉。否则可继续使用；无缓存时再找 15 内的海鱼，仍以自己的位置判是否海面。 `Follow` 比较三维距离，鱿鱼启用跳平台，异平台也可触发接近。 [缓存和候选](../../../../raw/current/scripts/brains/squidbrain.lua#L73-L98) [距离](../../../../raw/current/scripts/brains/squidbrain.lua#L16-L27) [跟随顺序](../../../../raw/current/scripts/brains/squidbrain.lua#L225-L230) [平台接线](../../../../raw/current/scripts/prefabs/squid.lua#L185-L192) [各距离与平台](../../../../raw/current/scripts/behaviours/follow.lua#L65-L111)
- 有外部 `homeseeker.home` 时才先围该点 8 内游荡，本体工厂未创建该组件。常规群体游荡优先用 `herd_offset`，再用 `herd`，半径参数 15。群的更新根据导航点写成员偏移，且仅当所有成员都不超过群体中心 20 才推进导航点。 [家坐标](../../../../raw/current/scripts/brains/squidbrain.lua#L55-L66) [本体组件](../../../../raw/current/scripts/prefabs/squid.lua#L255-L274) [游荡](../../../../raw/current/scripts/brains/squidbrain.lua#L225-L232) [导航和群坐标](../../../../raw/current/scripts/prefabs/squidherd.lua#L22-L54) [群广播](../../../../raw/current/scripts/components/herd.lua#L230-L240)

## 验证记录

- Steam build 26474873 静态核对根优先级、钓线消费、喷墨门禁、选鱼和群落位置。未运行游戏，未验证多个钓竿同时换目标。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/marine-index|海洋生物 AI 与行为树]]。
