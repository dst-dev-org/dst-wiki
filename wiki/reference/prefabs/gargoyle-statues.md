---
title: "可疑的月岩（猎犬与疯猪死亡造型）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "猎犬和疯猪的死亡与攻击造型，以及疯猪的嚎叫造型，都实显可疑的月岩，平时可挖取月岩。月兽活动按剩余工作量分流，余量大于 2 时还原，否则换表碎裂。只有死亡造型会在还原时立即击杀月兽。"
aliases: ["gargoyle_hounddeath", "gargoyle_werepigdeath", "可疑的月岩", "猎犬月岩石像", "疯猪月岩石像", "可疑的月岩怎么挖", "可疑的月岩复苏", "月亮石附近石像", "gargoyle_houndatk", "gargoyle_werepigatk", "gargoyle_werepighowl"]
tags: [prefab, worldgen, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/gargoyles.lua", "entityscript.lua", "prefabs/hound.lua", "prefabs/pigman.lua", "components/moonbeastspawner.lua", "components/lootdropper.lua", "map/static_layouts/moonbaseone.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 可疑的月岩（猎犬与疯猪死亡造型）

## 快速判断

- 两种死亡造型默认要 4 点采掘工作，正常挖尽至少掉 1 月岩。月兽活动启动时，剩余工作量大于 2 会锁住采掘并排还原，死亡造型还原出的月兽会立即被击杀。剩余量不超过 2 则换掉落表并直接碎裂。[工作量](../../../raw/current/scripts/tuning.lua#L2150-L2151) [平时掉落](../../../raw/current/scripts/prefabs/gargoyles.lua#L1-L5) [活动分流](../../../raw/current/scripts/prefabs/gargoyles.lua#L97-L147)

## 猎犬死亡造型

`gargoyle_hounddeath` 由 `hound` 加 `death` 的工厂参数注册，名称覆写 `GARGOYLE_HOUND`，实显「可疑的月岩」。森林月亮石有直接放置该造型的布景。月犬收到石化事件时，仍活着且满足「不忙或实体休眠」才会在该造型与攻击造型之间随机选择，按原位和朝向替换。[[reference/prefabs/world-rocks#可疑的岩石|可疑的岩石]] 用的是另一月岩矿注册及流程。[命名覆写](../../../raw/current/scripts/prefabs/gargoyles.lua#L168-L175) [实显取名](../../../raw/current/scripts/entityscript.lua#L687-L692) [猎犬译名](../../../raw/current/scripts/languages/chinese_s.po#L345850-L345852) [注册拼接](../../../raw/current/scripts/prefabs/gargoyles.lua#L216) [造型参数](../../../raw/current/scripts/prefabs/gargoyles.lua#L294-L303) [布景](../../../raw/current/scripts/map/static_layouts/moonbaseone.lua#L265-L269) [月犬池](../../../raw/current/scripts/prefabs/hound.lua#L42-L46) [月犬石化](../../../raw/current/scripts/prefabs/hound.lua#L716-L726)

## 疯猪死亡造型

`gargoyle_werepigdeath` 由 `werepig` 加 `death` 的工厂参数注册，名称覆写 `GARGOYLE_WEREPIG`，同样实显「可疑的月岩」。月猪石化时在攻击、死亡、嚎叫三种造型之间随机选择，先掉自身库存，并把名字、位置和朝向传给新石像。石像的实显仍优先用名称覆写，内部名字用于还原时回传。[疯猪译名](../../../raw/current/scripts/languages/chinese_s.po#L345855-L345857) [注册拼接](../../../raw/current/scripts/prefabs/gargoyles.lua#L216) [造型参数](../../../raw/current/scripts/prefabs/gargoyles.lua#L317-L327) [批量注册](../../../raw/current/scripts/prefabs/gargoyles.lua#L344-L350) [石化与名字传递](../../../raw/current/scripts/prefabs/pigman.lua#L970-L999) [还原回传](../../../raw/current/scripts/prefabs/gargoyles.lua#L97-L119) [实显取名](../../../raw/current/scripts/entityscript.lua#L687-L692)

## 石化、采掘与月兽活动

- 新石像执行石化回调时，若石像实体休眠，直接用石像外观并开放采掘。若未休眠，先关采掘，播放变回石像的两段演出，到石像动画时长结束才允许作业。采后剩余量大于 2 保持完整外观，大于 0 且不超过 2 时切裂痕，采尽即进入碎裂结算。工作量与朝向可保存。[石化演出](../../../raw/current/scripts/prefabs/gargoyles.lua#L63-L95) [损伤、碎裂与读档](../../../raw/current/scripts/prefabs/gargoyles.lua#L34-L61) [工作量与朝向组件](../../../raw/current/scripts/prefabs/gargoyles.lua#L195-L206)
- 平时挖尽走同一月岩表，必掉 1 块，额外 1 块基础 50%。[[reference/prefabs/moonbase#月兽干扰与中止|月亮石的月兽活动]] 启动会令范围内石像尝试还原。两种死亡造型若剩余工作量大于 2，先停采掘并播挣扎，随后在原位生成对应月兽、进入死亡造型对应的还原态，再调用生命组件击杀。若剩余量至多 2 则直接切碎裂表，猎犬造型固定 1 怪物肉，另掷 50% 月岩。疯猪造型固定 1 肉，另以各 50% 掷猪皮与月岩。各表列的附加概率为基础值，可受有效幸运主体影响。[活动启动](../../../raw/current/scripts/components/moonbeastspawner.lua#L194-L208) [切换、碎裂与还原](../../../raw/current/scripts/prefabs/gargoyles.lua#L34-L57) [还原调度](../../../raw/current/scripts/prefabs/gargoyles.lua#L97-L147) [三张表](../../../raw/current/scripts/prefabs/gargoyles.lua#L1-L18) [掷骰调用](../../../raw/current/scripts/components/lootdropper.lua#L163-L184) [共享表](../../../raw/current/scripts/components/lootdropper.lua#L213-L227)

## 同厂的攻击与嚎叫造型

`gargoyle_houndatk` 为月犬攻击造型，`gargoyle_werepigatk` 和 `gargoyle_werepighowl` 为月猪攻击与嚎叫造型。三者与死亡造型共用名称覆写，仍实显「可疑的月岩」，也共用采掘及月兽活动的剩余工作量分支。活动中余量大于 2 时，三者还原为对应月犬或月猪，执行所选造型的还原动画。只有死亡造型的回调会随后强制击杀月兽。石化表现见 [[reference/prefabs/archive_chandelier|石像鬼石化特效]]。[猎犬攻击造型](../../../raw/current/scripts/prefabs/gargoyles.lua#L284-L291)、[疯猪攻击造型](../../../raw/current/scripts/prefabs/gargoyles.lua#L306-L314)、[疯猪嚎叫造型](../../../raw/current/scripts/prefabs/gargoyles.lua#L330-L340)、[名称覆写](../../../raw/current/scripts/prefabs/gargoyles.lua#L168-L175)、[还原结算](../../../raw/current/scripts/prefabs/gargoyles.lua#L97-L119)、[活动余量分支](../../../raw/current/scripts/prefabs/gargoyles.lua#L133-L147)

## 验证记录

- 2026-11-21，按 Steam build 26474873 核对五种造型的注册、名称覆写、布置与石化来源、月兽活动和采掘落物。未核月兽复苏后的完整状态图，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-ruins-and-relics-index|遗迹机关、雕像与遗骨]]。
