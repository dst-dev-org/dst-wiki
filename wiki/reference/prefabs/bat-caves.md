---
title: "蝙蝠洞与巨蝠洞（batcave、batbosscave）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "洞穴内两种住巢分别放出洞穴蝙蝠和猎犬蝙蝠。日相控制周期放出，近身突发放出另查巢内数量与生成许可。巨蝠洞另供腐化重定向和酸雨蝠群调用。"
aliases: ["batcave", "batbosscave", "蝙蝠洞", "巨蝠洞", "蝙蝠洞放出", "巨蝠洞怎么刷", "巨蝠洞腐化", "猎犬蝙蝠刷新"]
tags: [prefab, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/batcave.lua", "prefabs/batbosscave.lua", "components/childspawner.lua", "components/hauntable.lua", "components/acidbatwavemanager.lua", "components/corruption.lua", "map/rooms/cave/bats.lua", "map/maptags.lua", "map/layouts.lua", "map/static_layouts/batbosscave1.lua", "worldsettingsutil.lua", "worldsettings_overrides.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 蝙蝠洞与巨蝠洞（batcave、batbosscave）

## 快速判断

- 蝙蝠洞满巢时才响应靠近放出。巨蝠洞巢内有至少一只就可尝试放出，玩家已在近区时补员也会触发一次。两处都用 `iscaveday` 开关周期放出。近身回调直接调用 `SpawnChild`，仍检查库存、宿主状态和生成条件。[蝙蝠洞近身](../../../raw/current/scripts/prefabs/batcave.lua#L22-L37) [巨蝠洞近身及补员](../../../raw/current/scripts/prefabs/batbosscave.lua#L13-L38) [普通生成门禁](../../../raw/current/scripts/components/childspawner.lua#L717-L727)

## 蝙蝠洞

`batcave` 的简中名为「蝙蝠洞」。例如洞穴 `BatCave` 房间按权重布置。公共端建半径 1.3 的障碍，主模拟为 `bat`（[[reference/prefabs/bat#放出成群与归巢|洞穴蝙蝠]]）接巢居组件。默认容量 4，周期放出基准 20 秒，补员基准 120 秒，工厂末端清空初始在巢数量。世界设置可改变容量或计时。洞穴白天停止周期放出，其他时段开启。源码另定义了召回在外子体的函数，此厂的昼相回调没有调用它。[注册](../../../raw/current/scripts/prefabs/batcave.lua#L136) [巢与生物译名](../../../raw/current/scripts/languages/chinese_s.po#L341835-L341837) [蝙蝠译名](../../../raw/current/scripts/languages/chinese_s.po#L341820-L341822) [房间布点](../../../raw/current/scripts/map/rooms/cave/bats.lua#L8-L20) [构造与计时](../../../raw/current/scripts/prefabs/batcave.lua#L89-L129) [日相与召回定义](../../../raw/current/scripts/prefabs/batcave.lua#L13-L20) [实际日相回调](../../../raw/current/scripts/prefabs/batcave.lua#L68-L74) [时间单位](../../../raw/current/scripts/tuning.lua#L19-L20) [默认调值](../../../raw/current/scripts/tuning.lua#L998-L1001) [世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L679-L713)

- 近区阈值设为 6、远区为 40。进入近区时，只有在巢数达到容量才循环尝试放出，至多尝试 10 次且每次先过 `CanSpawn`。带 `hauntable` 的成功放出者会进入 4 秒惊慌。玩家无敌、缺库存或生成失败均影响结果。填满时可亮眼并播警告，成功放出会切回空闲表现。[近远配置](../../../raw/current/scripts/prefabs/batcave.lua#L124-L129) [近身与惊慌](../../../raw/current/scripts/prefabs/batcave.lua#L22-L37) [惊慌组件](../../../raw/current/scripts/components/hauntable.lua#L52-L59) [外观回调](../../../raw/current/scripts/prefabs/batcave.lua#L39-L53) [放出结果与限制](../../../raw/current/scripts/components/childspawner.lua#L615-L633)

## 巨蝠洞

`batbosscave` 的简中名为「巨蝠洞」。带 `BatBossCave_Spawner` 的房间可选巨蝠洞布局，例如 `bat_boss_cave1`。生成设置为 `never` 时跳过该布局入口。公共端障碍半径为 2.2，主模拟的巢居产物为 `bat_boss`（[[reference/prefabs/bat_boss#出巢索敌与嚎叫|猎犬蝙蝠]]）。默认容量 1，放出基准 20 秒，补员基准 10 个世界日。[注册](../../../raw/current/scripts/prefabs/batbosscave.lua#L150) [洞译名](../../../raw/current/scripts/languages/chinese_s.po#L341830-L341832) [生物译名](../../../raw/current/scripts/languages/chinese_s.po#L341930-L341932) [房间标记](../../../raw/current/scripts/map/rooms/cave/bats.lua#L56) [布局资格](../../../raw/current/scripts/map/maptags.lua#L162-L173) [布局映射](../../../raw/current/scripts/map/layouts.lua#L1387) [对象](../../../raw/current/scripts/map/static_layouts/batbosscave1.lua#L234) [构造与巢居](../../../raw/current/scripts/prefabs/batbosscave.lua#L93-L127) [默认调值](../../../raw/current/scripts/tuning.lua#L9688-L9691)

- 近、远阈值设为 6／8。在巢至少 1 只时近身分支最多尝试 10 次。补员发现玩家已在近区也会调用同一分支，此调用不带玩家目标。补员或唤醒时有子体会标成可腐化，放出时撤标并切换表现。周期补员与放出交给世界设定计时器。若通过其他途径让巨蝠洞实体存在，关闭计时的分支不会阻止工厂最后写入初始 1 只，直接放出还看通用门禁。[近身、补员与表现](../../../raw/current/scripts/prefabs/batbosscave.lua#L13-L62) [近远、昼相与存档](../../../raw/current/scripts/prefabs/batbosscave.lua#L131-L145) [计时开关与初始数量](../../../raw/current/scripts/prefabs/batbosscave.lua#L112-L127) [外部计时接线](../../../raw/current/scripts/worldsettingsutil.lua#L87-L122) [世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L580-L604) [直接生成门禁](../../../raw/current/scripts/components/childspawner.lua#L717-L727)
- 腐化可通过巢的生成接口尝试放出子体，并把腐化交给返回的子体，失败时仍使用原目标。酸雨蝠群管理器登记这些巢，优先看该巢已有的外出合格个体，之后可暂开离屏生成找候选。猎犬蝙蝠装备表现见 [[reference/prefabs/bat_bosshat_fx|巨蝠头部表现]]。[腐化接口](../../../raw/current/scripts/prefabs/batbosscave.lua#L72-L78) [腐化消费](../../../raw/current/scripts/components/corruption.lua#L124-L135) [登记事件](../../../raw/current/scripts/prefabs/batbosscave.lua#L142-L145) [管理器监听](../../../raw/current/scripts/components/acidbatwavemanager.lua#L429-L432) [管理器选取](../../../raw/current/scripts/components/acidbatwavemanager.lua#L53-L85)

## 验证记录

- Steam build 26474873 源码核对两洞注册与名称、布局实例、两种放出路径、计时门禁、腐化及蝠群登记。
- 未穷举布局样例、蝙蝠落点和受击行为、酸雨波次及运行画面。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-dens-and-settlements-index|踪迹、巢穴与聚落]]。
