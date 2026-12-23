---
title: "蔷薇与蔷薇狼（hedgehound_bush）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "舞台或雕像放置带奖励的蔷薇。采摘或攻击闲置灌木可触发蔷薇狼及邻株连动，挂着的奖励由相应蔷薇狼死亡时实际掉落。"
aliases: ["hedgehound_bush", "蔷薇", "蔷薇灌木", "蔷薇怎么摘", "蔷薇狼唤醒", "蔷薇舞台奖励", "蔷薇狼奖励掉落"]
tags: [prefab, worldgen, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/hedgehound_bush.lua", "prefabs/charlie_stage.lua", "prefabs/statueharp_hedgespawner.lua", "prefabs/hound.lua", "components/inventory.lua", "components/combat.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 蔷薇与蔷薇狼（hedgehound_bush）

## 快速判断

- 蔷薇在灌木待机时被采摘或攻击会转成蔷薇狼，并尝试唤醒邻株。主动采摘成功触发变身时，有物品栏的采摘者可获得花瓣。采摘者有战斗组件且未装备抗荆棘物品时，触发以 1 点为输入的刺伤判定。[触发](../../../raw/current/scripts/prefabs/hedgehound_bush.lua#L72-L104)、[受击接线](../../../raw/current/scripts/prefabs/hedgehound_bush.lua#L149-L173)、[伤害参数](../../../raw/current/scripts/tuning.lua#L769)
- 植株挂的舞台或雕像奖励是预览，成功变身会把奖励键交给蔷薇狼。掉落要等持有该奖励的狼死亡。[展示物](../../../raw/current/scripts/prefabs/hedgehound_bush.lua#L106-L117)、[移交](../../../raw/current/scripts/prefabs/hedgehound_bush.lua#L54-L69)、[掉落](../../../raw/current/scripts/prefabs/hound.lua#L863-L869)

## 蔷薇的采摘与唤醒

`hedgehound_bush` 简中为蔷薇，交互动词实显为「摘花」（`ACTIONS.ACTIVATE` 的 `PICK_FLOWER`），注册和战斗实体 `hedgehound` 分开。战斗体的简中名为蔷薇狼。[注册与动词](../../../raw/current/scripts/prefabs/hedgehound_bush.lua#L119-L121)、[动作译文](../../../raw/current/scripts/languages/chinese_s.po#L100-L102)、[蔷薇注册](../../../raw/current/scripts/prefabs/hedgehound_bush.lua#L178)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L346520-L346527)

1. 蔷薇先播放生长动画，然后进入 `bush_idle`。没有设置 `holdasbush` 时，进入待机后排 1.5 秒自动变身。采摘和受击的变身分支均要求当时为 `bush_idle`。[生长](../../../raw/current/scripts/prefabs/hedgehound_bush.lua#L31-L34)、[待机与排程](../../../raw/current/scripts/prefabs/hedgehound_bush.lua#L54-L69)、[采摘和受击](../../../raw/current/scripts/prefabs/hedgehound_bush.lua#L72-L104)、[接线](../../../raw/current/scripts/prefabs/hedgehound_bush.lua#L154-L173)
2. 主动采摘成功触发变身且采摘者有物品栏时，生成一片花瓣并调用 `GiveItem`。物品栏装不下时花瓣可落地。采摘者有战斗组件且未装备 `bramble_resistant` 时，调用 `GetAttacked` 并发出 `thorns` 事件，实际扣血由战斗组件结算。受击和自发变身不发花瓣。采摘或受击成功时会向 10 单位内其他蔷薇排短延迟调用，由邻株各自检查待机状态，邻株调用没有采摘者。自动变身直接走单株流程。[联动与花瓣](../../../raw/current/scripts/prefabs/hedgehound_bush.lua#L45-L104)、[满栏落地](../../../raw/current/scripts/components/inventory.lua#L1208-L1216)、[伤害结算](../../../raw/current/scripts/components/combat.lua#L615-L652)
3. 开始转变时关掉交互并向 6 单位内的 `hedgespawner` 发再生事件。变身动画结束，灌木移除并原位生成蔷薇狼。[[reference/prefabs/world-statues#竖琴雕像|荆棘密布的雕像]]接到事件且没有已有计时才安排重生，计时结束另放一批灌木。[变身和通知](../../../raw/current/scripts/prefabs/hedgehound_bush.lua#L36-L69)、[雕像计时](../../../raw/current/scripts/prefabs/statueharp_hedgespawner.lua#L111-L115)、[计时终点](../../../raw/current/scripts/prefabs/statueharp_hedgespawner.lua#L142-L148)、[事件接线](../../../raw/current/scripts/prefabs/statueharp_hedgespawner.lua#L194-L197)

## 舞台奖励与雕像蔷薇

- 舞台上，常规剧目顺利结束且没有跳过狼奖励时，从奖池抽一套，逐件安排一株。荆棘密布的雕像会让其周围携服饰的灌木以 `holdasbush` 保持待机。剧目流程见 [[reference/prefabs/playbill]]。[置株](../../../raw/current/scripts/prefabs/charlie_stage.lua#L141-L162)、[结束门禁](../../../raw/current/scripts/prefabs/charlie_stage.lua#L172-L184)、[雕像服饰与位置](../../../raw/current/scripts/prefabs/statueharp_hedgespawner.lua#L56-L90)
- 奖品作为不持久化的 `NOCLICK` 跟随效果依附在灌木。存档记录奖励键和保持灌木的标志，读档按存值重建奖励展示。变狼继承键，死亡监听才生成真实物品并抛出。奖励可以是 [[reference/prefabs/traps|陷阱]] 等玩家可用物品。[存读档](../../../raw/current/scripts/prefabs/hedgehound_bush.lua#L13-L29)、[展示](../../../raw/current/scripts/prefabs/hedgehound_bush.lua#L106-L117)、[移交](../../../raw/current/scripts/prefabs/hedgehound_bush.lua#L60-L69)、[死亡与监听](../../../raw/current/scripts/prefabs/hound.lua#L863-L869)、[接线](../../../raw/current/scripts/prefabs/hound.lua#L915-L922)

## 验证记录

- 以 Steam build 26474873 核对注册与简中名、两种主要布点、变身与连动、奖励保存和真实掉落。
- 未覆盖每部剧单独的奖励和蔷薇狼战斗行为。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-dens-and-settlements-index|踪迹、巢穴与聚落]]。
