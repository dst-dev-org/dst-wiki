---
title: "辉光象鼻虫行为树（vault_crawlerbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查辉光象鼻虫何时追击或游荡，缩壳和入槽怎样使行为树停止控制。"
aliases: ["vault_crawlerbrain", "辉光象鼻虫行为树", "辉光象鼻虫怎么追人", "辉光象鼻虫缩壳不动"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/vault_crawler.lua", "brains/vault_crawlerbrain.lua", "stategraphs/SGvault_crawler.lua", "components/knownlocations.lua", "behaviours/chaseandattack.lua", "behaviours/wander.lua", "entityscript.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 辉光象鼻虫行为树（vault_crawlerbrain）

## 快速判断

[[reference/prefabs/vault_crawler|辉光象鼻虫]]实际装配 `vault_crawlerbrain`。两个优先节点均传 0.5。在状态图存在且无 `hiding` 时，先追击再游荡；缩壳、被推动和入槽由[[reference/stategraphs/SGvault_crawler|状态图与推物回调]]接管。 [装配](../../../../raw/current/scripts/prefabs/vault_crawler.lua#L264-L271) · [行为入口](../../../../raw/current/scripts/brains/vault_crawlerbrain.lua#L12-L28) · [推动入口](../../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L73-L102)

## 追击、游荡和恢复

- `ChaseAndAttack(self.inst)` 未另设追击超时或追距，也未传主动找敌函数。通用节点验证当前战斗目标后才开始追击；同房间集的重选、留敌与受击换敌由本体回调完成。 [节点参数](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L1-L10) · [开始条件](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L53) · [本体门禁](../../../../raw/current/scripts/prefabs/vault_crawler.lua#L10-L54)
- 游荡以 `spawnpoint` 为中心，半径参数 8。初始化只在没有 `spawnpoint` 时记录当前位置；常规游荡给走动时长 `2 + random × 1.5` 秒、等候 `2.5 + random × 2` 秒，具体选点由通用游荡处理。 [游荡及初始化](../../../../raw/current/scripts/brains/vault_crawlerbrain.lua#L17-L33) · [不覆盖记录](../../../../raw/current/scripts/components/knownlocations.lua#L61-L73) · [游荡时长](../../../../raw/current/scripts/behaviours/wander.lua#L191-L199)
- `spawn` 到第 41 帧才撤 `hiding`，缩壳前摇则在第 20 帧加入，`hide_pst` 到第 10 帧撤下。入槽会清图并以 `socketed` 理由停脑；解除入槽从 `hide_idle` 开始，并清掉 `socketed` 停脑原因。还有其他停脑原因时脑仍不启动，启动后也继续受 `hiding` 门限制。 [坠地撤壳标](../../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L250-L260) · [缩壳帧](../../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L497-L513) · [出壳帧](../../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L733-L745) · [停脑和恢复](../../../../raw/current/scripts/prefabs/vault_crawler.lua#L100-L141) · [停脑原因](../../../../raw/current/scripts/entityscript.lua#L1104-L1127)

## 验证记录

- Steam build 26474873 静态核对整棵行为树、索敌归属、家点和推滚中断的状态门。未实机运行。
- 2026-12-20，Steam build 27519578（R2-CARRY）：ChaseAndAttack(self.inst) 不传 walk；新 FunctionOrValue 对 nil 等价，原句及引用同行同文。 共享依据见 [沿用记录](../../../updates/build-27519578/index.md#wiki-沿用记录)；未运行游戏。

返回 [[index/reference/mechanisms/ai/mechanical-creatures-index|机械生物行为树]]。
