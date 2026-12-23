---
title: "坟墓的坟包（mound）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "墓碑附带实显为坟墓的坟包。铲开后按作业者和挖掘幽灵判定分流普通掉落，万圣夜另有装饰和蝙蝠。启用幽灵时，满月夜由独立子体池放出幽灵。"
aliases: ["mound", "坟墓", "坟包", "坟堆", "挖坟", "挖坟掉落", "挖坟出幽灵", "满月坟墓幽灵", "万圣夜坟墓装饰"]
tags: [prefab, worldgen, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/mound.lua", "prefabs/gravestone.lua", "prefabs/trinkets.lua", "components/childspawner.lua", "components/worldstate.lua", "components/specialeventsetup.lua", "componentutil.lua", "constants.lua", "tuning.lua", "languages/chinese_s.po", "worldsettings_overrides.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 坟墓的坟包（mound）

## 快速判断

- 坟包用铲挖 1 点，挖后地标保留并失去挖掘组件。启用幽灵后，挖掘出鬼时跳过普通掉落，满月夜放出的幽灵另走巢池。[工作组件](../../../raw/current/scripts/prefabs/mound.lua#L194-L214) [挖掘](../../../raw/current/scripts/prefabs/mound.lua#L70-L129) [满月子体](../../../raw/current/scripts/prefabs/mound.lua#L131-L140)

## 坟包和墓碑

`mound` 实显「坟墓」，由 [[reference/prefabs/gravestone|墓碑]] 工厂生成并按偏移布置。墓碑的自身装饰、铲除与温蒂事件归墓碑入口。坟包被铲开后进入 `dug` 并拆掉 `workable`，检视标成已挖，存档记录该状态，读档不恢复可挖。铲除墓碑本身走独立回调，也可让已跟随的坟包随之侵蚀。作祟回调返回成功，旧放幽灵调用位于注释内。[注册](../../../raw/current/scripts/prefabs/mound.lua#L224) [译名](../../../raw/current/scripts/languages/chinese_s.po#L348745-L348747) [墓碑造坟包](../../../raw/current/scripts/prefabs/gravestone.lua#L245-L256) [铲墓碑](../../../raw/current/scripts/prefabs/gravestone.lua#L67-L84) [挖包换状态](../../../raw/current/scripts/prefabs/mound.lua#L70-L77) [存读、检视与作祟](../../../raw/current/scripts/prefabs/mound.lua#L142-L165)

## 挖掘掉落与万圣夜

1. 有作业者时，若其有理智组件就尝试扣小档理智（默认 10），再判挖掘幽灵。仅在 `TUNING.GHOST_ENABLED` 为真且没有记录中的挖掘幽灵时，才按构造时读取的 `GHOST_MOUND_DIG_CHANCE` 结合运气掷骰。默认基础概率 10%，世界设置 `ghosts` 的 `rare`、`often`、`always` 分别为 2.5%、25%、50%，`never` 关闭幽灵。成功生成幽灵后保留引用至该幽灵移除。成功分支跳过普通物品，万圣夜另掉固定幽灵装饰。无作业者时仍完成已挖状态。[默认值](../../../raw/current/scripts/tuning.lua#L781-L783) [世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L745-L770) [幽灵与挖掘入口](../../../raw/current/scripts/prefabs/mound.lua#L57-L82) [挖掘默认与注册](../../../raw/current/scripts/prefabs/mound.lua#L197-L209) [节庆出鬼](../../../raw/current/scripts/prefabs/mound.lua#L118-L119) [运气公式](../../../raw/current/scripts/componentutil.lua#L2133-L2138) [理智小档](../../../raw/current/scripts/tuning.lua#L2044) [幽灵名称](../../../raw/current/scripts/languages/chinese_s.po#L345945-L345947)
2. 未出挖掘幽灵时，先掷 50% 试取一件[[reference/prefabs/trinkets|小玩意]]，否则走配重表。基础权重为噩梦燃料、护身符、齿轮各 1，红宝石、蓝宝石各 5。额外烹饪卡和图鉴页各按基础 10% 掷骰，万圣夜未出烹饪卡才进基础 15% 的南瓜雕刻工具分支。[基础掉落与追加](../../../raw/current/scripts/prefabs/mound.lua#L74-L92) [权重表](../../../raw/current/scripts/prefabs/mound.lua#L33-L40) [小玩意选择](../../../raw/current/scripts/prefabs/trinkets.lua#L2-L17) [两条默认概率](../../../raw/current/scripts/tuning.lua#L785-L786) [雕刻工具概率](../../../raw/current/scripts/tuning.lua#L8568)
3. 万圣夜未出挖掘幽灵时，另有 1/4 随机[[reference/prefabs/halloween-ornaments|万圣夜装饰]]。有活动组件才掷蝙蝠，该概率用世界共享记录。成功排三只并把记录归零，失败加 0.1 至不足 0.2。该记录随世界存档。挖掘惊吓还单独检查作业者的 `spooked` 组件，调用处无活动门禁。[万圣分支](../../../raw/current/scripts/prefabs/mound.lua#L94-L128) [装饰数量](../../../raw/current/scripts/constants.lua#L1234) [蝙蝠存读档](../../../raw/current/scripts/components/specialeventsetup.lua#L328-L342)

## 满月夜幽灵

坟包另外维护独立幽灵子体池，容量读 `GHOST_MOUND_MAXCHILDREN`，默认 1，`often` 为 2，`always` 为 3，初始放出周期 10±3 秒。满月回调中，只有满月夜且启用了幽灵时，启动放出、停止补员。否则停放出、打开补员，并清理池内登记的巢外幽灵，休眠者先解除登记再移除，清醒者调用生命组件击杀。挖包不移除子体组件。该流程和挖掘回调单独生成、单独追踪的幽灵互不共用库存。[满月条件](../../../raw/current/scripts/components/worldstate.lua#L72-L78) [相位变动](../../../raw/current/scripts/components/worldstate.lua#L89-L94) [监听和子体池](../../../raw/current/scripts/prefabs/mound.lua#L167-L214) [计时的随机量](../../../raw/current/scripts/components/childspawner.lua#L113-L115) [开始／结束](../../../raw/current/scripts/prefabs/mound.lua#L131-L140) [巢外清理](../../../raw/current/scripts/prefabs/mound.lua#L42-L55) [挖掘幽灵](../../../raw/current/scripts/prefabs/mound.lua#L57-L68)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。挖掘与满月出鬼分别检查幽灵开关。挖掘基础概率和满月子体池容量受 ghosts 档位控制。仅静态核对，未实机测试。
- 已按 Steam build 26474873 静态核对注册、名称、墓碑所属、铲开分流、万圣夜蝙蝠和满月子体。未穷举布局种子、所有运气来源或实际运行表现。

返回 [[index/reference/prefabs/landmark-ruins-and-relics-index|遗迹机关、雕像与遗骨]]。
