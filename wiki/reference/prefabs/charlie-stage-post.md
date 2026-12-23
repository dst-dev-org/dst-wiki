---
title: "舞台（charlie_stage_post）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "查理舞台的帷幕主体负责布置剧场、开演和落幕后的奖励与冷却。戴特定面具靠近可补黑罩节目单，发条骑士祭坛活跃时还有公主剧与节庆奖励。"
aliases: ["charlie_stage_post", "舞台", "查理舞台", "舞台怎么演出", "舞台怎么刷黑罩", "舞台演出奖励", "舞台公主节目单"]
tags: [prefab, worldgen, loot, event]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/charlie_stage.lua", "prefabs/hedgehound_bush.lua", "prefabs/hound.lua", "components/stageactingprop.lua", "components/yoth_knightmanager.lua", "components/timer.lua", "components/retrofitforestmap_anr.lua", "map/forest_map.lua", "map/static_layouts/charlie_1.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 舞台（charlie_stage_post）

## 快速判断

- 帷幕主体挂演出组件，负责布置剧场并监听演出完成来处理奖励与冷却。查换节目单、开演和结束时的舞台效果，见[[reference/prefabs/charlie-stage-actors#装剧本开演与收尾|装剧本、开演与收尾]]。[构造与事件接线](../../../raw/current/scripts/prefabs/charlie_stage.lua#L604-L639)
- 回到舞台附近时，黑罩、公主剧与服装红包分开判定。黑罩认头部三种指定面具。公主剧和服装红包都要求发条骑士活动中的祭坛活跃。[近人判定](../../../raw/current/scripts/prefabs/charlie_stage.lua#L394-L461) [祭坛条件](../../../raw/current/scripts/components/yoth_knightmanager.lua#L32-L37)

## 注册与舞台构造

`charlie_stage_post` 实显「舞台」。地表生成映射 `stageplays` 包含此注册，`Charlie1` 布景摆放帷幕主体。旧地图的剧场补建在设置为 `never` 时跳过，进入放置分支后先试指定地皮，失败再在同批候选节点放宽地皮要求。[注册](../../../raw/current/scripts/prefabs/charlie_stage.lua#L677) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L343590-L343592) [生成组](../../../raw/current/scripts/map/forest_map.lua#L257-L258) [布景](../../../raw/current/scripts/map/static_layouts/charlie_1.lua#L64-L72) [旧图门禁](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L924-L967) [补建](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L971-L992)

主体构造时安排零延时布置。首次布置生成并跟踪讲台，装好默认的玩偶节目单，再生成两位[[reference/prefabs/stage-performers#多刺舞台之手的护演与攻击|多刺舞台之手]]和一具穿有玩偶服装的假人。帷幕保存首次布置及一次性活动的标志。读档跳过首次布置，仍建立[[reference/prefabs/charlie-stage-actors#注册与构造|两只嘲鸫]]与[[reference/prefabs/charlie-stage-and-seats#关联机制导航|地板、台沿和座位]]，地面检测见部件页。[首次与每次布置](../../../raw/current/scripts/prefabs/charlie_stage.lua#L248-L307) [主体存读档](../../../raw/current/scripts/prefabs/charlie_stage.lua#L548-L561) [布置调度](../../../raw/current/scripts/prefabs/charlie_stage.lua#L639)

## 开演、奖励与冷却

`PERFORM` 的动作与执行门禁、开演和结束时的猎犬与镜头处理，见[[reference/prefabs/charlie-stage-actors#装剧本开演与收尾|装剧本、开演与收尾]]。幕布开合与旁白见[[reference/stategraphs/SGcharlie_stage_post|舞台状态图]]。

帷幕收到 `play_performed` 时，只在无下一幕且无错误时开启冷却。进入该分支后，若剧目允许放灌木犬，则从七个奖励组抽一组，给组内每件奖品各排一次约 1–3 秒后刷灌木犬丛的任务。奖励由丛转成犬后携带，击杀才结算。允许跳过奖励的剧目仍会触发冷却。默认冷却基础 3 个世界日并额外随机不足 3 日，发条骑士活动中基础 2 日并额外随机不足 1 日。冷却关闭演出标签，走完重新开启，剩余时间可读档恢复。[奖励与冷却](../../../raw/current/scripts/prefabs/charlie_stage.lua#L141-L196) [携带和击杀](../../../raw/current/scripts/prefabs/hedgehound_bush.lua#L58-L70) [掉落](../../../raw/current/scripts/prefabs/hound.lua#L863-L869) [普通时长](../../../raw/current/scripts/tuning.lua#L6909-L6910) [活动时长](../../../raw/current/scripts/tuning.lua#L9289-L9290) [禁用](../../../raw/current/scripts/components/stageactingprop.lua#L56-L72) [恢复与保存](../../../raw/current/scripts/components/stageactingprop.lua#L419-L447)

## 靠近触发的节目单与活动奖励

近人组件对所有玩家使用近距 8、远距 10，回调又排零延时重置近人状态，可对邻近玩家反复检查。头部戴马屁精、贤者或蠢人面具时，若以舞台为中心、半径 20 的节目单查询没有发现 `playbill_the_veil`，就在台边放一张黑罩。[近人接线](../../../raw/current/scripts/prefabs/charlie_stage.lua#L614-L619) [重置与黑罩](../../../raw/current/scripts/prefabs/charlie_stage.lua#L380-L429) [蠢人面具](../../../raw/current/scripts/languages/chinese_s.po#L347905-L347907) [贤者与马屁精面具](../../../raw/current/scripts/languages/chinese_s.po#L347930-L347937) [黑罩译名](../../../raw/current/scripts/languages/chinese_s.po#L349815-L349817)

发条骑士活动里有活跃祭坛时，舞台在同一半径内查公主节目单，或已携带该节目单的 `hedgehound`。查不到且预约节流已过，才在不超过 2 秒后尝试放一丛携带奖励的灌木犬。近人回调另只安排一轮公主面具、服装与三个小红包的灌木犬丛。后五项用可存档定时器，安排标志随舞台保存，计时到期回调直接生成。[祭坛门禁](../../../raw/current/scripts/components/yoth_knightmanager.lua#L32-L37) [近人奖励](../../../raw/current/scripts/prefabs/charlie_stage.lua#L431-L462) [到期生成和舞台标志](../../../raw/current/scripts/prefabs/charlie_stage.lua#L465-L476) [舞台标志](../../../raw/current/scripts/prefabs/charlie_stage.lua#L548-L561) [定时器存读档](../../../raw/current/scripts/components/timer.lua#L122-L142) [《我的四骑士与我》](../../../raw/current/scripts/languages/chinese_s.po#L349805-L349807)

## 验证记录

- 按 Steam build 26797476 核对舞台主体、生成与重建入口、完成奖励与冷却、两条近人奖励链。
- 未核全部剧本、台词和站位、全地图分布或联机实测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-events-index|寻宝与活动地标]]。
