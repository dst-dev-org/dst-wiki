---
title: "月亮裂隙与暗影裂隙（lunarrift_portal、shadowrift_portal）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "两种门户均实显裂隙。月亮裂隙在地表按阶段改地、补晶体和放出牧者，满级后接入寄生波并随波次结束关闭。暗影裂隙在洞穴播瘴气并按阶段提高熔合暗影的放出能力，默认 15 个世界日到期。"
aliases: ["lunarrift_portal", "shadowrift_portal", "裂隙", "月亮裂隙", "暗影裂隙", "裂隙怎么开", "月亮裂隙怎么关闭", "暗影裂隙多久关闭", "裂隙晶体刷新", "暗影裂隙瘴气"]
tags: [prefab, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lunarrift_portal.lua", "prefabs/shadowrift_portal.lua", "prefabs/rift_portal_defs.lua", "components/riftspawner.lua", "prefabs/forest.lua", "prefabs/cave.lua", "prefabs/wagstaff_npc.lua", "components/charliecutscene.lua", "worldsettings_overrides.lua", "components/lunarthrall_plantspawner.lua", "components/miasmamanager.lua", "components/shadowthrallmanager.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 月亮裂隙与暗影裂隙（lunarrift_portal、shadowrift_portal）

## 快速判断

- 月亮裂隙常规生态在地表，升级时扩展改地、补晶体和安排牧者，满级接通植物寄生波。波次用尽后，管理器通知关闭并由门户移除时排地皮还原。[地表生态](../../../raw/current/scripts/prefabs/forest.lua#L708-L709) [升级](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L306-L317) [用尽波次](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L32-L61) [关闭事件](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L220-L228) [地皮还原](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L371-L424)
- 暗影裂隙常规生态在洞穴，种瘴气并放出熔合暗影。默认 15 个世界日后关门，瘴气由自己的世界组件处理后续衰减。[洞穴生态](../../../raw/current/scripts/prefabs/cave.lua#L567-L572) [播种与放出](../../../raw/current/scripts/prefabs/shadowrift_portal.lua#L424-L437) [关闭时长](../../../raw/current/scripts/tuning.lua#L7814) [衰减](../../../raw/current/scripts/components/miasmamanager.lua#L291-L303)

## 投放、池与分片

两个注册在简中基础名均为「裂隙」。「月亮裂隙」与「暗影裂隙」分别对应游戏中的两类提示词，便于区分同名实体。地表和洞穴各安装自己的 [[reference/components/riftspawner|裂隙生成器]]，分别有对应的启用与频率设置。[月亮译名](../../../raw/current/scripts/languages/chinese_s.po#L347660-L347662) [暗影译名](../../../raw/current/scripts/languages/chinese_s.po#L351965-L351967) [两类提示](../../../raw/current/scripts/languages/chinese_s.po#L445820-L445827) [地表挂载](../../../raw/current/scripts/prefabs/forest.lua#L708-L709) [洞穴挂载](../../../raw/current/scripts/prefabs/cave.lua#L567-L572) [世界设置接线](../../../raw/current/scripts/worldsettings_overrides.lua#L4248-L4259)

常规进度下，瓦格斯塔夫施工完成发月亮启用事件，查理演出完成发暗影启用事件。启用可以排投放计时，默认每分片池容量 1、延迟 5 个世界日，可由设置改变启用和频率。生成器从已启用的亲和定义选实体，常规选址通过定义筛选后对齐地皮中心。生成入池和实体移除退池是独立事件，满级另有通知，池内存续足以使普通的活跃查询为真。设置的从不启用分支关闭对应开关及计时器。[月亮启用](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L610-L618) [暗影启用](../../../raw/current/scripts/components/charliecutscene.lua#L244-L255) [开关与计时](../../../raw/current/scripts/components/riftspawner.lua#L176-L197) [默认值](../../../raw/current/scripts/tuning.lua#L7640-L7641) [地表调值](../../../raw/current/scripts/worldsettings_overrides.lua#L3354-L3389) [洞穴调值](../../../raw/current/scripts/worldsettings_overrides.lua#L3391-L3427) [候选亲和](../../../raw/current/scripts/components/riftspawner.lua#L334-L355) [常规选址](../../../raw/current/scripts/prefabs/rift_portal_defs.lua#L13-L21) [入池、退池及生成](../../../raw/current/scripts/components/riftspawner.lua#L64-L122) [设置禁用](../../../raw/current/scripts/components/riftspawner.lua#L227-L250) [活跃查询](../../../raw/current/scripts/components/riftspawner.lua#L307-L323)

## 月亮裂隙

`lunarrift_portal` 的月亮定义在常规选址时排除带 `not_mainland` 的视觉地块。工厂登记初始化与升阶计时。各次自然升阶基准 4 个世界日，另加最多 1 日随机量，计时到达后还有 3 秒切换阶段。初始改造中心地块，后续按两次升级扩大范围。每次升级震地并尝试补晶体、安排牧者。补晶体按阶段给跟踪上限 0、4、12，有足够空额才尝试一组四个落点，通过可走位置与附近无晶体检查才生成。每次补晶体检查都会排下一次，默认间隔 0.75–1.25 个世界日。牧者分三档每次安排 1、2、3 只，地块不足时另选近处。投影和改地演出见 [[reference/prefabs/impact|裂隙投影]] 与 [[reference/prefabs/lunarrift_terraformer_visual|地皮改造效果]]。[注册](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L752) [月亮定义](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L744-L750) [工厂计时](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L682-L692) [时间与分档](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L29-L41) [调值](../../../raw/current/scripts/tuning.lua#L7643-L7648) [阶段切换](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L279-L341) [改地队列](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L69-L111) [晶体候选和重排](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L122-L167) [计时消费者](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L349-L368) [牧者点位](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L191-L269) [产物译名](../../../raw/current/scripts/languages/chinese_s.po#L347650-L347652) [牧者译名](../../../raw/current/scripts/languages/chinese_s.po#L347695-L347697)

三级会发 `ms_lunarrift_maxsize`，读档恢复为满级时也会重发。[[reference/components/lunarthrall_plantspawner#关键流程一波寄生的选点约束|植物寄生生成器]] 接管波次，仅在没有剩余波次时按设置抽取。默认 4–6 波，`lunarthrall_plants` 的 `rare` 档 2–3 波，`often` 和 `always` 档均为 8–12 波。`never` 跳过选株和释放，仍可在预告 4 秒后扣波。裂隙附近有人时寄生虚影可由门户飞出，否则调用植物侧的入侵路径。波次可由定期波流程、指定尸体附身事件消耗。用尽且仍有当前裂隙时开 10 秒 `endrift`，到点发 `finish_rift`。休眠门户立即移除，清醒门户播消失动画并在动画结束移除，有 10 秒兜底。实体移除时排中心与环带还原，并为追踪中的晶体排清理，读档会重接相关引用。[达到最大与读档](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L314-L317) [读档引用及重发](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L535-L567) [波次默认值](../../../raw/current/scripts/tuning.lua#L7690-L7695) [地表设置](../../../raw/current/scripts/worldsettings_overrides.lua#L1527-L1579) [波次与定时](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L147-L177) [寄生入口](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L10-L61) [尸体附身](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L220-L235) [耗尽路径](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L493-L515) [闭合与清理](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L371-L449)

## 暗影裂隙

`shadowrift_portal` 的暗影定义按洞穴拓扑 ID 筛选，接受含 `BigBatCave`、`RockyLand`、`SpillagmiteCaverns`、`LichenLand`、`BlueForest`、`RedForest`、`GreenForest` 或 `CentipedeCaveTask` 的地点。初始会尝试在周边八格播瘴气。另有一次 1/4 世界日后的近处播种尝试，成云仍受地皮与是否已有网格数据限制。每 4 个世界日加最多 1 日随机量尝试升一级，最高三级。它会震地、扩大障碍并提高熔合暗影巢池容量（1、3、5）和补员、放出速率，实体唤醒会启动子体放出。满级也发独立事件。暗门粒子见 [[reference/prefabs/shadow_bishop_fx|暗影裂隙粒子]]。[注册](../../../raw/current/scripts/prefabs/shadowrift_portal.lua#L522) [拓扑限制](../../../raw/current/scripts/prefabs/shadowrift_portal.lua#L502-L517) [种雾](../../../raw/current/scripts/prefabs/shadowrift_portal.lua#L80-L112) [成云门禁](../../../raw/current/scripts/components/miasmamanager.lua#L192-L224) [升阶](../../../raw/current/scripts/prefabs/shadowrift_portal.lua#L120-L164) [放出配置](../../../raw/current/scripts/prefabs/shadowrift_portal.lua#L41-L56) [实体唤醒](../../../raw/current/scripts/prefabs/shadowrift_portal.lua#L238-L249) [计时及子体](../../../raw/current/scripts/prefabs/shadowrift_portal.lua#L424-L437) [档位调值](../../../raw/current/scripts/tuning.lua#L7810-L7833) [子体译名](../../../raw/current/scripts/languages/chinese_s.po#L345840-L345842)

暗影门户默认在创建后 15 个世界日进入关闭，睡着便立即移除，清醒时先播消失并等移除计时结束。关闭演出期间仍在裂隙池，退池后若再无暗影裂隙，[[reference/components/miasmamanager#排程与裂隙条件|瘴气网格]] 按轮衰减。暗影憎恶管理器另在裂隙入池时读取该门户的威胁类型，适合的类型才触发寻找裂口的流程，与门户直接放出熔合暗影分开。洞穴 `ink_blights` 设为 `never` 时，`TickFindingGoodFissures` 在检查冷却前即返回。[裂口开关](../../../raw/current/scripts/components/shadowthrallmanager.lua#L87-L94) [洞穴设置](../../../raw/current/scripts/worldsettings_overrides.lua#L1499-L1526) [到期与移除](../../../raw/current/scripts/prefabs/shadowrift_portal.lua#L166-L202) [生命周期](../../../raw/current/scripts/prefabs/shadowrift_portal.lua#L424-L441) [退池](../../../raw/current/scripts/components/riftspawner.lua#L64-L85) [瘴气衰减](../../../raw/current/scripts/components/miasmamanager.lua#L291-L303) [类型消费者](../../../raw/current/scripts/components/shadowthrallmanager.lua#L147-L172)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。满级月亮裂隙的波数可调，禁放植物仍可扣波。洞穴 ink_blights 关闭时，寻找裂口在冷却判断前返回。仅静态核对，未实机测试。
- 已按 Steam build 26474873 静态核对两注册与实显、常规世界投放、升级、典型危机消费者和关闭清理。未追查地图选点内部评分、每种威胁的完整战斗流程、全部离线推进与读档交错，未运行游戏。

返回 [[index/reference/prefabs/landmark-lunar-rifts-index|月岛与裂隙地标]]。
