---
title: "辉光象鼻虫状态图（SGvault_crawler）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查辉光象鼻虫坠地、扑击、受击缩壳、推滚和入槽的实际帧与打断。"
aliases: ["SGvault_crawler", "辉光象鼻虫状态图", "辉光象鼻虫坠落攻击", "辉光象鼻虫什么时候能推", "辉光象鼻虫滚动入槽"]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/vault_crawler.lua", "prefabs/archive_chandelier.lua", "stategraphs/SGvault_crawler.lua", "stategraphs/commonstates.lua", "components/combat.lua", "components/pushable.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 辉光象鼻虫状态图（SGvault_crawler）

## 快速判断

[[reference/prefabs/vault_crawler|辉光象鼻虫]]装配 `SGvault_crawler`，内部图名 `vault_crawler`，初态 `idle`。常规图没有缓冲动作表，攻击由 `doattack` 等事件派发，开始推动则由 `pushable` 宿主回调换态。[[reference/mechanisms/ai/vault_crawlerbrain|行为树]]只在有状态图且无 `hiding` 时运行追击和游荡。 [装配](../../../raw/current/scripts/prefabs/vault_crawler.lua#L259-L271) · [事件](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L3-L34) · [推入事件接线](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L73-L102) · [图定义](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L795-L799)

## 坠地、扑击和受击

- 吊灯生成后直进 `spawn`。第 0 帧用同一去重表先破坏工作物、再尝试伤害，最后抛符合条件的库存物。范围伤害参考半径 1 加目标物理半径，仍过战斗门。第 41 帧撤 `hiding` 与 `nofreeze`，第 42 帧撤 `noattack` 和临时无敌，第 45 帧准许受击打断。 [吊灯入口](../../../raw/current/scripts/prefabs/archive_chandelier.lua#L485-L490) · [落地处理](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L106-L203) · [伤害命中门](../../../raw/current/scripts/components/combat.lua#L1059-L1074) · [出场时间线](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L230-L278)
- 本图的 `doattack` 要求非忙且事件目标有效。扑击先面向入态目标，缓存失效时改用当前战斗目标。第 7 帧停追踪转向，第 11 帧写前冲覆盖速度 8，第 13 帧开尝试窗口，第 15 帧关；该窗口按正 `dt` 更新尝试结算，收到同一目标的 `onattackother` 便立即收门。这样一次扑击能多次尝试未过命中门的对象，但该事件在实际扣伤前发出。第 17 帧清覆盖、去 `jumping`，提前在跳跃中离态也清运动。 [派发](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L19-L23) · [目标、尝试和清理](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L388-L486) · [命中门和发事件](../../../raw/current/scripts/components/combat.lua#L1147-L1166) · [实际伤害](../../../raw/current/scripts/components/combat.lua#L1212-L1218)
- 普通受击有共用恢复延迟，已有 `hiding` 且允许被打断则转 `hide_hit`。普通 `hit` 忙碌期间可记下请求的攻击目标。第 14 帧先检查生命下限，命中下限即缩壳，否则开放本态的缩壳响应；第 16 帧若缓存目标仍有效便还击，否则只撤 `busy`。第 14 帧前本态会消费 `minhealth`／`death` 事件并等那次生命复查。 [受击分派](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L9-L34) · [受击状态](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L282-L345)

## 缩壳、推动和解除

- `hide_pre` 第 20 帧开完全吸收、缩碰撞半径至 0.5，加 `blocker` 并将质量置 0；第 23 帧接入可推动组件。缩壳待机每次进入时给 6 秒。被打进 `hide_hit` 时暂撤推动，第 6 帧才重开；正常播完回缩壳待机。 [状态入口与等待](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L488-L562) · [碰撞及推力设置](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L57-L101) · [缩壳受击](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L671-L712)
- 开始推按“推动者到虫”的方向进 `hide_roll`，推速基础参数 2.5，通用组件按双方距离实时调速。滚动时质量 9999，关船边碰撞并隐藏点击入口；每次更新找半径 0.7 的空槽。推者失效、离开 `pushing_walk` 或超距时，通用组件先清推者并停步，再通过停止回调切 `hide_roll_pst`，随后发 `stoppushing`。停滚收尾第 6 帧允许受击打断，完成回缩壳待机。找到槽时直接切 `socketed`，滚动态恢复碰撞和质量，先去掉停止回调再卸推物组件。有推者时仍可发 `stoppushing`，这条路径不会被停止回调拉回停滚。 [推动回调](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L73-L102) · [推速与息推](../../../raw/current/scripts/components/pushable.lua#L48-L95) · [推速常量](../../../raw/current/scripts/tuning.lua#L9574) · [滚动、入槽和收尾](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L565-L668) · [本体占槽](../../../raw/current/scripts/prefabs/vault_crawler.lua#L100-L124)
- 未入槽且缩壳待机超时进入 `hide_pst`。第 10 帧出壳并把生命设为 50%，第 11 帧取消完全吸收，第 13 帧准许打断。提前离态时，若未标记继续缩壳且仍有 `hiding`，也会设为半血并恢复碰撞。溺水上岸和落虚空的共用模板使用受击动画。 [超时](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L536-L553) · [出壳与离态](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L715-L769) · [水与虚空模板](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L795-L799)

## 验证记录

- Steam build 26474873 静态核对坠地、扑击、受击、缩壳、滚动及槽位交接。未实机，未逐段展开共用虚空及水路模板。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/mechanical-creatures-index|机械生物状态图]]。
