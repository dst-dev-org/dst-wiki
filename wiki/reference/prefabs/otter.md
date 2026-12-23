---
title: "水獭掠夺者（otter）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查水獭掠夺者从海岸草筏的窝点出场、回巢藏货、入海索敌和捕捞海鱼，以及原版死亡掉落。"
aliases: ["otter", "Marotter", "水獭掠夺者", "海獭", "水獭捕鱼", "水獭回窝", "水獭掉落"]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/otter.lua", "prefabs/otterden.lua", "prefabs/boat.lua", "map/rooms/forest/terrain_ocean.lua", "components/childspawner.lua", "components/inventory.lua", "components/combat.lua", "components/lootdropper.lua", "components/amphibiouscreature.lua", "components/timer.lua", "physics.lua", "stategraphs/SGotter.lua", "stategraphs/commonstates.lua", "entityscript.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 水獭掠夺者（otter）

## 快速判断

`otter` 实显「水獭掠夺者」，主模拟实装[[reference/stategraphs/SGotter|水獭状态图]]和[[reference/mechanisms/ai/otterbrain|水獭行为树]]。生命 350，基础伤害 35，距离参数 3、周期 4 秒，步速 3、跑速 6。它可走海洋路径和跳平台，食性接受肉类与恐怖食物，库存 3 格。 [注册](../../../raw/current/scripts/prefabs/otter.lua#L273) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L349485-L349487) · [实装](../../../raw/current/scripts/prefabs/otter.lua#L263-L264) · [组件](../../../raw/current/scripts/prefabs/otter.lua#L145-L146) · [主模拟装配](../../../raw/current/scripts/prefabs/otter.lua#L180-L227) · [参数](../../../raw/current/scripts/tuning.lua#L8254-L8264)

## 草筏、放出与回巢

- 海岸房间可放草筏 `boat_otterden`。草筏初始化在自身位置建[[reference/prefabs/otterden|水獭掠夺者窝点]]，有已经生成的标志时不会重建。窝的普通池容量为 2，放出可找水面和船上的落点。受击或翻找将攻击者或翻找者传给 `SpawnChild`，临时设置 `_force_spawn` 只绕过洞穴夜晚或冬季门禁。放出先拒绝带生命组件且无敌的传入对象，再查窝有效、未死、池内有住客，且清醒或准许离屏生成。找到偏移才生成，成功对象尝试设敌并登记。 [海岸房间](../../../raw/current/scripts/map/rooms/forest/terrain_ocean.lua#L16-L31) · [宿主初始化](../../../raw/current/scripts/prefabs/boat.lua#L1102-L1112) · [巢池](../../../raw/current/scripts/prefabs/otterden.lua#L343-L361) · [时段门](../../../raw/current/scripts/prefabs/otterden.lua#L122-L137) · [临时放行与传参](../../../raw/current/scripts/prefabs/otterden.lua#L45-L51) · [翻找](../../../raw/current/scripts/prefabs/otterden.lua#L146-L152) · [通用门](../../../raw/current/scripts/components/childspawner.lua#L615-L632) · [住客门](../../../raw/current/scripts/components/childspawner.lua#L717-L727) · [落点与设敌](../../../raw/current/scripts/components/childspawner.lua#L547-L568)
- 出巢时登记窝点位置为家坐标以及指向窝实体的 `homeseeker.home`。离开生成器独立创建时，零延时只给缺失的家坐标填当前位置。真正回窝由巢外在册表接纳，窝库未满时尝试转交可持久保存的主槽物品，满则用水獭自己的库存组件尝试落物。随后移除原水獭并给巢内加名额。 [成家登记](../../../raw/current/scripts/components/childspawner.lua#L457-L475) · [生成后备](../../../raw/current/scripts/prefabs/otter.lua#L137-L142) · [回窝转货](../../../raw/current/scripts/prefabs/otterden.lua#L81-L95) · [转移范围](../../../raw/current/scripts/components/inventory.lua#L120-L133) · [在册回收](../../../raw/current/scripts/components/childspawner.lua#L668-L715)

## 游泳、索敌、海鱼与掉落

- 两栖组件切入海水时启用水面动画、加 `swimming`、关影子并把跃距设为 4，切出时还原进入前的跃距或通用默认值，恢复影子。每 3 秒重选时查 15 内可索敌的鸟、饼干切割机或鱿鱼标签对象，留敌回调要求距离严格小于 20，另受战斗组件外层检查。受击直接尝试设攻击者为目标；受击与自身出手事件会按基准 20 分享给附近活水獭，最多计一次成功建议。 [入出水](../../../raw/current/scripts/components/amphibiouscreature.lua#L83-L107) · [跃距和信号](../../../raw/current/scripts/prefabs/otter.lua#L49-L79) · [计时装配](../../../raw/current/scripts/prefabs/otter.lua#L180-L192) · [参数](../../../raw/current/scripts/tuning.lua#L8254-L8264) · [严格距离](../../../raw/current/scripts/entityscript.lua#L1439-L1441) · [外层](../../../raw/current/scripts/components/combat.lua#L309-L343) · [同步事件](../../../raw/current/scripts/prefabs/otter.lua#L101-L122) · [分享计数](../../../raw/current/scripts/components/combat.lua#L188-L217)
- 捕捞走专门演出。本体 `TossFish` 要求目标有 `oceanfishable_creature` 且带鱼种的产物表。逐项生成物品后先放在鱼的位置，供 `Launch2` 计算抛掷方向。有活动物理的物品会尝试从水獭的水平坐标、高度 2 发射，若发射点不准传送，就保留物品当时的水平坐标、将高度至少抬到 2。随后移除原鱼并尝试开 5 秒 `fished_recently`，已有同名计时便保留原剩余时间。主模拟初生也开 5 秒该计时。 [鱼转物](../../../raw/current/scripts/prefabs/otter.lua#L24-L46) · [传送门](../../../raw/current/scripts/physics.lua#L55-L62) · [抛掷方向和起点](../../../raw/current/scripts/physics.lua#L83-L109) · [同名计时门](../../../raw/current/scripts/components/timer.lua#L36-L49) · [出生计时](../../../raw/current/scripts/prefabs/otter.lua#L241-L242) · [状态图执行](../../../raw/current/scripts/stategraphs/SGotter.lua#L74-L96)
- 本体掉表固定 1 大肉、1 小肉，另以 5% 基础概率掷漂流瓶，有效死亡施害者的运气可修正。通用死亡态尝试结算，成尸时结果存入尸体，有水面死亡循环。 [原版掉表](../../../raw/current/scripts/prefabs/otter.lua#L16-L21) · [运气与掷骰](../../../raw/current/scripts/components/lootdropper.lua#L163-L184) · [概率表](../../../raw/current/scripts/components/lootdropper.lua#L213-L227) · [死亡动画](../../../raw/current/scripts/stategraphs/SGotter.lua#L189-L199) · [通用死亡](../../../raw/current/scripts/stategraphs/commonstates.lua#L1446-L1466) · [掉落或存尸](../../../raw/current/scripts/entityscript.lua#L2189-L2200)

## 验证记录

- Steam build 26474873 静态核对本体、巢端生成与归巢、两栖、索敌、捕捞和掉落。窝的休眠补货完整规则和草筏船体维修由既有主题承接，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/marine-creatures-index|海洋生物与航海遭遇]]。
