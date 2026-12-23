---
title: "acidbatwavemanager"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "酸雨蝙蝠潮世界管理器：酸雨期间跟踪玩家背包硝石数量按几率预警并生成蝙蝠潮，数量达标时额外召回蝙蝠 boss。"
aliases: ["蝙蝠潮", "酸雨蝙蝠", "acidbatwavemanager 组件"]
tags: [component, ai]
dst_build: "steam-buildid:27519578"
size_class: standard
sources: ["components/acidbatwavemanager.lua", "prefabs/cave.lua", "prefabs/bat_boss.lua", "brains/bat_bossbrain.lua", "components/childspawner.lua", "entityscript.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# acidbatwavemanager

## 快速判断

- 职责与适用：洞穴世界的 master 端组件（cave.lua:525 在 master_postinit；:10 断言不许客户端存在）；`isacidraining` 为真期间按玩家背包内 `nitre` 数量滚动概率，预警后在其周围生成蝙蝠（`bat`）潮。
- 优先使用：暂停/恢复蝙蝠潮 → 复用 hounded 的 `pausehounded`/`unpausehounded` 事件（:410-427）；`IsTrackedAcidBat` 查询某蝙蝠当前是否在潮的追踪表，已有的猎犬蝙蝠也可登记。[查询](../../../raw/current/scripts/components/acidbatwavemanager.lua#L48-L50) [登记猎犬蝙蝠](../../../raw/current/scripts/components/acidbatwavemanager.lua#L153-L157)
- 管理器通过 `onremove` 自动解除蝙蝠跟踪。迁移暂时把个体移出场时只发 `enterlimbo`。巨蝠洞用 `ms_registerbatbosscave` 登记，可为蝙蝠潮提供猎犬蝙蝠。[跟踪与解除](../../../raw/current/scripts/components/acidbatwavemanager.lua#L28-L50) [出场事件](../../../raw/current/scripts/entityscript.lua#L348-L376) [登记接线](../../../raw/current/scripts/components/acidbatwavemanager.lua#L429-L432)
- 修改边界：目标 `nitre` 在组件内指定，距离、数量上限和冷却取自 TUNING（:15-20）；组件只对在线玩家建元数据，玩家离场时暂存数据待回（:215、:259-266）。

## 关键接口

| 接口/字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `TrackAcidBat`／`IsTrackedAcidBat` | `(bat) -> nil`／`(bat) -> boolean` | 注册/查询跟踪表；外部消费见 bat_boss.lua:435、bat_bossbrain.lua:16-17。:33-50 |
| `StartWatchingPlayer`／`StopWatchingPlayer` | `(player) -> nil` | 监听玩家 itemget/itemlose/newactiveitem/stacksizechange 维护硝石计数（:252-255）；离场且仍在酸雨时把元数据存入 `savedplayermetadata[userid]`（:264-266）。 |
| `UpdateOddsForPlayer` | `(player, meta) -> nil` | 死亡/鬼魂、点位不可酸雨（`Map:CanPointHaveAcidRain`，map.lua:925）、带 `batdisguise` 标签时几率归零；否则 `easing.inQuad(数量, 0, 1, 20)`（:311-329）。 |
| `TryToSpawnWaveForPlayer` | `(player, meta, t) -> nil` | 状态机：冷却中→掷骰（`TryLuckRoll` + `LuckFormulas.AcidBatWave`，componentutil.lua:2129-2131/:2237）→预警→到点生成；`pausesources` 只挡新预警不挡已排的潮（:330-367）。 |
| `OnSave`/`OnLoad`/`LoadPostPass` | 常规存取 | 剩余时间换相对值存 `data.userids`（按 userid），蝙蝠按 GUID 续跟踪（:435-507）。 |
| `OnPostInit` | `() -> nil` | 按当前 `isacidraining` 恢复监听（:305-307）。 |

## 关键流程：一次蝙蝠潮

1. 酸雨开始：`WatchWorldState("isacidraining")`（:304）触发 `StartWatchingPlayers`；首个玩家被监听时 `StartUpdatingComponent`（:247-249）。
2. 每 10s（`update_time_seconds`=10，:21，实际带随机抖动 :393-398）刷新几率；掷骰成功后设 `spawn_wave_time = t + time_for_warning` 并开始警告音效 `acidbatwavewarning_lvl1`（:364-366、:375-382）与台词 `ANNOUNCE_ACIDBATS`（:372-374）。
3. 到点生成：数量 = 按硝石比例在 `ACIDBATWAVE_SPAWN_COUNT_MIN`(2)~MAX(6) 间取整（:130-143），落点用 `FindWalkableOffset` 在 `ACIDBATWAVE_SPAWN_DISTANCE`(12) 半径找无洞点（:88-100）；≥`ACIDBATWAVE_BATBOSS_BATCOUNT`(5) 只时尝试抽调/生成蝙蝠 boss（:145-160）。
4. 生成后立即重算硝石计数并进入冷却 `ACIDBATWAVE_COOLDOWN_BETWEEN_WAVES`（=half day，:343-345）。
5. 蝙蝠追踪：所有潮内蝙蝠注册 onremove；boss 洞穴经 `GetNextAvailableBatBoss` 可离屏强制 `SpawnChild`（:72-79）。

## 典型接入

### 复用暂停事件挡住蝙蝠潮（与 hounded 同一套约定）

- 前提与选择：事件数据须带 `source`，可用 `reason` 区分同一来源的多次暂停（:412-425），挂在 TheWorld 上推；与 hounded 互相独立（组件注释 :410-411 明确两者并行）。
- 生效与撤销：`pausehounded` 置 `pausesources` 修饰器，`unpausehounded` 按 `data.source` 和 `data.reason` 移除；未撤销的有效暂停来源会阻止新预警。
- 原版依据：components/acidbatwavemanager.lua:426-427。

```lua
TheWorld:PushEvent("pausehounded", { source = inst, reason = "myevent" })
-- 事件结束后：
TheWorld:PushEvent("unpausehounded", { source = inst, reason = "myevent" })
```

- 调整与验证：reason 可重复用于区分来源；仅对"未进入预警"的玩家生效（:332-334）。

## 常见陷阱与限制

- **近巢解除追踪与远处返巢分开处理**：普通猎犬蝙蝠在主模拟休眠时，若仍被追踪且有巢，距巢不超过 30 就用点调用 `acidbatwavemanager.StopTrackingAcidBatFn(inst)`，传入蝙蝠本身，清表并解绑 `onremove`。超过 30 则安排 10 秒后尝试返巢，提前唤醒会取消任务。阴影变体未挂此休眠回调。[解除追踪](../../../raw/current/scripts/components/acidbatwavemanager.lua#L40-L46) [休眠与唤醒](../../../raw/current/scripts/prefabs/bat_boss.lua#L420-L445) [普通形态](../../../raw/current/scripts/prefabs/bat_boss.lua#L605-L609) [阴影形态](../../../raw/current/scripts/prefabs/bat_boss.lua#L721-L746)
- 计数只看 `nitre`：`target_prefab = "nitre"`（:20）写死；`inventory:GetItemByName` 一次性取至多 20 个（`max_target_prefab`，tuning.lua:7795），改目标物需同步调 TUNING。
- 潮内的[[reference/prefabs/bat|洞穴蝙蝠]]在玩家附近直接生成。[[reference/prefabs/bat_boss|猎犬蝙蝠]]来自巢的外出名册或当场放出，迁移时仍归该巢。管理器安排移出场、迁移和飞行动作，实际返巢由猎犬蝙蝠工厂和行为树处理，子体生成器只接收已登记的外出个体。[取巢成员](../../../raw/current/scripts/components/acidbatwavemanager.lua#L64-L85) [直接生成和迁移](../../../raw/current/scripts/components/acidbatwavemanager.lua#L101-L129) [出场与移除监听](../../../raw/current/scripts/components/childspawner.lua#L38-L50) [接管](../../../raw/current/scripts/components/childspawner.lua#L457-L475) [返巢登记](../../../raw/current/scripts/components/childspawner.lua#L701-L715) [离屏返巢](../../../raw/current/scripts/prefabs/bat_boss.lua#L420-L445) [行为树](../../../raw/current/scripts/brains/bat_bossbrain.lua#L202-L216)
- 玩家离开仅暂存：`savedplayermetadata` 只在世界仍酸雨时保留（:264-266），酸雨结束统一清空（:287-291）；重进世界经 OnLoad 恢复相对时间。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。普通猎犬蝙蝠休眠时，受追踪且距巢不超过 30 用点调用解除跟踪，更远时排 10 秒返巢任务。仅静态核对，未实机测试。
- 源码审阅：2026-10-28，steam-buildid:26230496，通读组件全部 510 行；挂载 cave.lua:525、TUNING tuning.lua:7760-7766/:9660、消费方 bat_boss.lua:382/:436/:442、bat_bossbrain.lua:16、运气公式 componentutil.lua:2129/:2237 逐行核对。
- 游戏运行：未运行。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-04）。
