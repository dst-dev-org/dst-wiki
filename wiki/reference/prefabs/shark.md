---
title: "岩石大白鲨（shark）"
created: "2026-11-22"
updated: "2026-12-20"
type: "prefab"
summary: "查岩石大白鲨随鱼群出现、上船与下海的门禁、受击共享仇恨、模拟休眠移除及掉落。"
aliases: ["shark", "岩石大白鲨", "Rockjaw", "岩石大白鲨跳船", "岩石大白鲨掉落"]
tags: [prefab, creature, lifecycle, ai]
dst_build: "steam-buildid:27519578"
sources: [prefabs/shark.lua, prefabs/forest.lua, components/schoolspawner.lua, components/combat.lua, components/lootdropper.lua, components/amphibiouscreature.lua, components/sharklistener.lua, components/timer.lua, stategraphs/SGshark.lua, simutil.lua, util.lua, entityscript.lua, tuning.lua, languages/chinese_s.po]
reliability: "verified"
validation: "source-reviewed"
status: "active"
---

# 岩石大白鲨（shark）

## 快速判断

`shark` 是岩石大白鲨，主模拟实装[[reference/stategraphs/SGshark|岩石大白鲨状态图]]与[[reference/mechanisms/ai/sharkbrain|岩石大白鲨行为树]]。本体常驻肉与怪物食物食性，生命 1000、基础伤害 20，战斗组件另装半径 3、基准倍率 0.5 的范围伤害。海滩和船面都可走离水的连咬分支。 [注册](../../../raw/current/scripts/prefabs/shark.lua#L354) [译名](../../../raw/current/scripts/languages/chinese_s.po#L352095-L352097) [实际挂载](../../../raw/current/scripts/prefabs/shark.lua#L344-L349) [食性与战斗](../../../raw/current/scripts/prefabs/shark.lua#L247-L263) [范围组件](../../../raw/current/scripts/components/combat.lua#L159-L163) [调值](../../../raw/current/scripts/tuning.lua#L5585-L5601)

## 出现、登船与回水

- 鱼群生成器生成计数大于 0 且鱼群点在涌浪或粗糙海域，才连带试一次鲨鱼。半径 100 内带 `shark` 少于 2，基础概率 7.5%，受[[reference/prefabs/ocean-trawler|拖网]]返回倍率和目标玩家运气修正。找到半径参数 20 的可游偏移才排 8 至不足 10 秒。届时重查落点无平台才生成，先主动把水陆组件切入海，再派 `eat_pre`，有严格 20 距离内的可见活玩家则面向最近的一位。同一轮鱼群还会按独立的标签数量和机会单独尝试[[reference/prefabs/gnarwail#生成仇恨与认主|一角鲸]]。 [鱼群入口](../../../raw/current/scripts/components/schoolspawner.lua#L243-L253) [拖网选择](../../../raw/current/scripts/components/schoolspawner.lua#L27-L36) [生成和出场](../../../raw/current/scripts/components/schoolspawner.lua#L62-L93) [抽样](../../../raw/current/scripts/util.lua#L551-L553) [玩家距离](../../../raw/current/scripts/simutil.lua#L64-L85) [调值](../../../raw/current/scripts/tuning.lua#L6106-L6113)
- 实体水陆组件在水中换游水动画库、走速 1、跑速 7，隐藏影子并用小型受击特效。出水恢复入水前保存的速度，开影子，若仍在移动态就切 `leap`。每次墙钟更新，当前站船且 `readytoswim` 时请求跳离；当前无平台时，目标有平台、相距严格小于 8、自己未在跳且无 `getdistance` 才请求跳向目标。最终仍须通过图的事件门。 [水陆装配](../../../raw/current/scripts/prefabs/shark.lua#L271-L305) [水陆切换](../../../raw/current/scripts/components/amphibiouscreature.lua#L55-L107) [距离常量](../../../raw/current/scripts/prefabs/shark.lua#L20-L24) [请求](../../../raw/current/scripts/prefabs/shark.lua#L307-L326) [状态门](../../../raw/current/scripts/stategraphs/SGshark.lua#L14-L18)
- 跑动状态的起始帧检查 `swimming`，游泳时安排[[reference/prefabs/wake_small#移动状态的调用|游水尾迹]]。 [状态图](../../../raw/current/scripts/stategraphs/SGshark.lua#L538-L565)
- 对象初建会派 `sharkspawned`，既有[[reference/components/sharklistener|鲨鱼监听组件]]通过该事件登记并在移除时注销。实体模拟休眠时若当前无战斗目标则排 3 秒移除，醒来取消。生物自身的常规睡眠回调恒假，这条模拟休眠清理仍独立存在。 [生成事件](../../../raw/current/scripts/prefabs/shark.lua#L344-L351) [森林装配](../../../raw/current/scripts/prefabs/forest.lua#L706) [接线](../../../raw/current/scripts/components/sharklistener.lua#L71-L86) [休眠清理](../../../raw/current/scripts/prefabs/shark.lua#L196-L207) [睡眠](../../../raw/current/scripts/prefabs/shark.lua#L64-L70)

## 索敌、共享与掉落

- 重选周期间隔设为 1 秒。找半径 8 内不带 `shark` 或 `sharkdisguise` 标签、位于视觉地面外并能成为战斗目标的对象，有 `calmtime` 时跳过候选。船面仍可通过视觉地面门。本体留敌回调也只查目标及视觉地面，外层另有有效性和可受击条件。新敌严格近于 10 时尝试开 3 秒 `getdistance`。受击总会结束冷静，仅当 `data` 和 `data.attacker` 存在时才尝试设敌并分享。出手时须有 `data` 和 `data.target` 才分享。两路都向基准半径 30 内活着的鲨鱼候选共享，至多计 5 次接受建议；基准范围可受春季修饰。 [重选及留敌](../../../raw/current/scripts/prefabs/shark.lua#L72-L119) [参数](../../../raw/current/scripts/tuning.lua#L5595-L5600) [外层留敌](../../../raw/current/scripts/components/combat.lua#L309-L343) [同名计时](../../../raw/current/scripts/components/timer.lua#L36-L40) [分享](../../../raw/current/scripts/components/combat.lua#L188-L217) [地表定义](../../../raw/current/scripts/entityscript.lua#L1847-L1849) [季节倍率](../../../raw/current/scripts/simutil.lua#L560-L562)
- 必得生鱼肉 3、藤壶 1、燧石 2、石头 3。额外鱼肉、藤壶各有 50% 和 25% 两次基准抽取，额外燧石一次 50%，额外石头两次各 50%，另有一次 15% 的海鱼物品 `oceanfish_medium_2_inv`。有效死亡施害者的运气可修正概率项。正常死亡在入态请求掉落，满足成尸条件时入尸体。 [掉落表](../../../raw/current/scripts/prefabs/shark.lua#L26-L50) [运气修正](../../../raw/current/scripts/components/lootdropper.lua#L163-L184) [概率表消费](../../../raw/current/scripts/components/lootdropper.lua#L213-L225) [死亡态](../../../raw/current/scripts/stategraphs/SGshark.lua#L400-L415) [存尸](../../../raw/current/scripts/entityscript.lua#L2189-L2200)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。岩石大白鲨重选时排除鲨鱼伪装。受击和出手按事件对象决定是否分享，缺少攻击者仍会结束冷静。仅静态核对，未实机测试。
- Steam build 26474873 静态核对鱼群派生、水陆组件、墙钟更新、索敌与留敌、冷静和掉落。未运行游戏，未遍历海洋布局、声音表现和尸体交互。
- 2026-11-28 局部回源（Steam build 26797476）。核对本页游水尾迹入口所指行为：`stategraphs/SGshark.lua:538-565` 跑动时间线第 0 帧判 `swimming` 后每 0.25 秒生成 `wake_small`，前偏 1 单位、保留原 Y、旋转减 90、缩放 (1.35, 1.36, 1.35)；`:574-585` 的 `runonexit` 取消任务。其余章节沿用 26474873 的核验范围，未运行游戏。

返回 [[index/reference/prefabs/marine-creatures-index|海洋生物与航海遭遇]]。
