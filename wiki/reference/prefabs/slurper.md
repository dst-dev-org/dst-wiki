---
title: "啜食者（slurper）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查啜食者的遗迹生成器和存档实例、扑上头部的条件、饥饿扣减、卸下和材料掉落。"
aliases: ["slurper", "slurper_spawner", "slurper_ruinsrespawner_inst", "啜食者", "啜食者摘除", "啜食者头部装备", "啜食者扣饥饿"]
tags: [prefab, creature, lifecycle, ai]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/slurper.lua", "prefabs/ruinsrespawner.lua", "map/rooms/cave/ruins.lua", "fx.lua", "stategraphs/SGslurper.lua", "components/combat.lua", "components/lootdropper.lua", "components/inventory.lua", "components/inventoryitem.lua", "components/hunger.lua", "components/health.lua", "components/health_replica.lua", "componentactions.lua", "actions.lua", "prefabs/armor_slurper.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 啜食者（slurper）

## 快速判断

- 啜食者会滚向目标，再尝试扑上头部。装备成功时占用目标的头部槽，佩戴者每 2 秒尝试失去 3 饥饿。没有饥饿组件但有生命组件时，改为尝试失去 5 生命。滚击与装备相隔一次跳扑和目标复查，具体帧见[[reference/stategraphs/SGslurper|啜食者状态图]]。 [滚击与跳扑](../../../raw/current/scripts/stategraphs/SGslurper.lua#L97-L146) · [扣减与调度](../../../raw/current/scripts/prefabs/slurper.lua#L124-L173)
- [[reference/prefabs/cave-drops|啜食者皮]]是死亡材料。它可制成[[reference/prefabs/armor-classic|饥饿腰带]]，腰带的系数只作用于饥饿组件的自然消耗。趴在头上的则是啜食者活体，使用直接扣减调用。 [死亡表](../../../raw/current/scripts/prefabs/slurper.lua#L20-L25) · [腰带效果](../../../raw/current/scripts/prefabs/armor_slurper.lua#L6-L22) · [饥饿机制](../../../raw/current/scripts/components/hunger.lua#L128-L161)

## 注册、生成与掉落

- `slurper` 的简中名是“啜食者”。默认生命 200、走速 9、普通攻击伤害 30、攻击距离参数 8、周期 5 秒。工厂有库存物品与头部装备组件，关闭常规拾取和进容器。`canmurder=false` 使库存交互不列出 `MURDER`，其通用动作函数不读取该标志。主模拟实际挂 `SGslurper` 与 `slurperbrain`。 [注册](../../../raw/current/scripts/prefabs/slurper.lua#L419-L421) · [官方译名](../../../raw/current/scripts/languages/chinese_s.po#L352435-L352437) · [构造](../../../raw/current/scripts/prefabs/slurper.lua#L269-L321) · [禁止宰杀候选的标志](../../../raw/current/scripts/components/health.lua#L44-L46) · [库存筛选](../../../raw/current/scripts/components/health_replica.lua#L204-L214) · [收集动作](../../../raw/current/scripts/componentactions.lua#L2752-L2756) · [执行函数](../../../raw/current/scripts/actions.lua#L3167-L3207) · [驱动](../../../raw/current/scripts/prefabs/slurper.lua#L326-L352) · [数值](../../../raw/current/scripts/tuning.lua#L647-L651)
- 遗迹房间配置 `slurper_spawner`，包装器以 `slurper_ruinsrespawner_inst` 存档，登记的是啜食者活体 `slurper`。首生、清场与重置见[[reference/prefabs/clockworks#遗迹刷新包装器|遗迹刷新包装器]]。包装器醒着时，新体附带 `slurper_respawn` 特效并进入 `ruinsrespawn`，休眠时仍能生成活体。附着照明另由[[reference/prefabs/wormlight|附属光]] `slurperlight` 承担，随主体移除。 [地图入口](../../../raw/current/scripts/map/rooms/cave/ruins.lua#L22-L29) · [包装注册](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L84-L101) · [宿主回调和接线](../../../raw/current/scripts/prefabs/slurper.lua#L412-L421) · [特效定义](../../../raw/current/scripts/fx.lua#L528-L535) · [清灯](../../../raw/current/scripts/prefabs/slurper.lua#L250-L252)
- 普通死亡动画第 60 帧尝试放出两份荧光果，并以 50% 基础概率抽啜食者皮。该概率可受有效死因实体的幸运修正。掉落在死亡时间线上提交。 [掉落表](../../../raw/current/scripts/prefabs/slurper.lua#L20-L25) · [抽取](../../../raw/current/scripts/components/lootdropper.lua#L163-L184) · [共享概率表](../../../raw/current/scripts/components/lootdropper.lua#L213-L227) · [落物帧](../../../raw/current/scripts/stategraphs/SGslurper.lua#L247-L265)

## 追击和头部装备

- 本体每 3 秒重选一次。距已知 `home` 超过 30 时不发起搜索，在搜索范围 15 内找可见、可攻击的角色或怪物，排除 `INLIMBO` 和啜食者。保留已有目标时看自己距该点严格小于 30 或没有该点，外层还会验目标。受击则另尝试直接设攻击者。重选不以饥饿组件或能戴帽为前提。 [重选和保留](../../../raw/current/scripts/prefabs/slurper.lua#L78-L122) · [时钟](../../../raw/current/scripts/prefabs/slurper.lua#L308-L314) · [外层留敌](../../../raw/current/scripts/components/combat.lua#L309-L343)
- `HatTest` 先要求目标存在且有库存。目标的库存已开启、目标带 `canwearhat`、或本体在加载窗口且目标是玩家，满足其中任一项才继续检查头槽。头上已有 `monsterhat` 的目标会被拒绝。跳扑的执行帧尝试先丢原帽，再装入活体。通用装备有自身条件，成功才会把啜食者移出场景并调用佩戴回调。 [目标门禁](../../../raw/current/scripts/prefabs/slurper.lua#L82-L94) · [原帽和新装备](../../../raw/current/scripts/stategraphs/SGslurper.lua#L117-L132) · [锁槽及装备门禁](../../../raw/current/scripts/components/inventory.lua#L721-L731) · [通用装备](../../../raw/current/scripts/components/inventory.lua#L1266-L1281) · [持有与装备](../../../raw/current/scripts/components/inventory.lua#L1364-L1366) · [移出场景](../../../raw/current/scripts/components/inventoryitem.lua#L348-L360)
- 佩戴成功后会换头部外观、把灯附到佩戴者并趋向较亮的一档，同时开每 2 秒的扣减。佩戴者有饥饿组件但饥饿已为 0 时，这条回调不会改扣生命。手动卸下或被其他装备换掉时走卸下回调，停止扣减、恢复头部外观、把灯移回啜食者并调回低亮度，同时记录新 `home`、排 10 秒后准许入睡。模特穿戴另排 7.5 秒后尝试把仍装备着的啜食者丢下来。 [佩戴与卸下](../../../raw/current/scripts/prefabs/slurper.lua#L124-L211) · [渐变规则](../../../raw/current/scripts/prefabs/slurper.lua#L28-L75) · [换装备](../../../raw/current/scripts/components/inventory.lua#L1349-L1366) · [挂灯与模特任务](../../../raw/current/scripts/prefabs/slurper.lua#L354-L373) · [模特时间](../../../raw/current/scripts/tuning.lua#L6915)

## 验证记录

- Steam build 26797476 静态核对两项包装器注册、生成与重生回调、啜食者译名。原审阅的宰杀候选门、扑头装备、饥饿与生命扣减、卸下和死亡掉落所引 Lua 与此版一致。
- 未覆盖：遗迹重置在不同存档中的实机补生次数、模特穿戴及多人装备竞态。
- 游戏运行：未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
