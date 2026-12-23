---
title: "帝王蟹状态图（SGcrabking）"
created: 2026-11-22
updated: "2026-12-20"
type: stategraph
summary: "查帝王蟹满槽唤醒、召钳第 65 帧、施法离船计时、冰场修复打断，以及死亡入态、第 26 帧和后续表现的结算顺序。"
aliases: [SGcrabking, 帝王蟹状态图, 蟹王唤醒动画, 蟹王召钳帧, 蟹王施法结束, 蟹王修复打断, 蟹王死亡帧]
tags: [state-machine, loot]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGcrabking.lua, stategraphs/commonstates.lua, prefabs/crabking.lua, stategraph.lua, entityscript.lua, components/timer.lua, components/health.lua, ocean_util.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 帝王蟹状态图（SGcrabking）

## 快速判断

- 职责与适用。[[reference/prefabs/crabking|帝王蟹本体]]在主模拟安装 `SGcrabking`，初始态为 `inert`。本图消费激活和受击等事件，并把 Brain 写入的请求落实为召钳、施法与修复态。[装配](../../../raw/current/scripts/prefabs/crabking.lua#L1624-L1626) [安装](../../../raw/current/scripts/prefabs/crabking.lua#L1690-L1697) [请求选择](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L102-L112) [状态图返回](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L902)
- 优先使用。查[镶嵌与唤醒](#镶嵌与唤醒)、[施法与退场](#施法前摇循环与退场)、[修复窗口](#修复与打断)或[死亡时间轴](#受击与死亡)。附近对象、累积伤害等候选门禁见[[reference/mechanisms/ai/crabkingbrain|帝王蟹行为树]]。
- 重要副作用。召钳帧派发的是场地采样任务。施法退场会通过宿主安排冰面、冰墙和蟹兵。死亡入态结算普通战利品，走到第 26 帧先抛出漩涡地图，最后返还入槽物。有完好珍珠时同帧另生成贡品，并把入槽的完好珍珠合计换成一颗开裂珍珠后返还。[召钳帧](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L599-L614) [施法退场](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L574-L592) [场地排程](../../../raw/current/scripts/prefabs/crabking.lua#L927-L978) [死亡处理](../../../raw/current/scripts/stategraphs/commonstates.lua#L1446-L1468) [卷轴、槽和贡品](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L840-L876) [替换与返还](../../../raw/current/scripts/prefabs/crabking.lua#L1320-L1346)
- 修改边界。以下帧数按本图 `FRAMES` 时间事件或动画帧读取位置注明。单独生成的炮塔、巨钳、蟹兵执行[[reference/stategraphs/SGcrabking-combat-parts|各自的状态图]]。[召钳时间事件](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L609-L614) [修复读动画帧](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L665-L677)

## 关键流程

### 镶嵌与唤醒

1. 本体正常入槽发 `socket`，图进 `socket` 播 `gem_insert`。该态带 `inert`、`noattack`，动画结束回 `inert`。同一次入槽达到九件时，Prefab 紧接着再推 `activate`，激活进 `inert_pst` 并立即开 30 秒 `freeze_cooldown` 与调用布塔。常规实体事件先执行已登记回调，再排队给 SG，SG 按队列分派。[入槽事件](../../../raw/current/scripts/prefabs/crabking.lua#L217-L235) [满槽派发](../../../raw/current/scripts/prefabs/crabking.lua#L259-L278) [图级事件](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L141-L154) [插入态](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L420-L432) [事件分派](../../../raw/current/scripts/entityscript.lua#L1312-L1345) [队列与消费](../../../raw/current/scripts/stategraph.lua#L392-L403) [处理顺序](../../../raw/current/scripts/stategraph.lua#L463-L488)
2. `inert_pst` 播起身并点亮红色相关槽位，带 `noelectrocute` 且消费受击事件以挡受击反应，动画队列结束进 `idle`。满槽读档传入 `isload`，直接进 `idle`，跳过这条激活回调中的开计时与布塔代码。[起身状态](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L352-L375) [读档入槽](../../../raw/current/scripts/prefabs/crabking.lua#L603-L617) [激活分流](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L141-L148)

### 待机调度与召钳

- `idle` 入态和每次更新都按同一顺序查 `taunt` 计时、召钳请求、冰场内修复请求、施法请求。冰场收尾可由 `ck_taunt` 直接切嘲讽。嘲讽循环在计时到期或未触发触电切态的受击时进后摇，离开循环时除自循环外会停止 `taunt`。[待机分流](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L102-L112) [图级嘲讽事件](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L149-L151) [待机进态和更新](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L165-L207) [嘲讽循环](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L214-L296)
- `spawnclaws` 进态清除请求，带 `spawning`。第 65 帧调用 `SpawnClawArms` 和绿色槽闪光，动画队列结束回待机。宿主挑空槽排任务，在有效海面点才会生成巨钳。[时间轴](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L599-L623) [巨钳采点](../../../raw/current/scripts/prefabs/crabking.lua#L1221-L1286) [槽位调度](../../../raw/current/scripts/prefabs/crabking.lua#L1288-L1318)

### 施法前摇、循环与退场

1. `cast_pre` 播 `cast_blue_pre`，动画结束在半径 8 的六个位置放[[reference/prefabs/crabking#喷泉发生器|喷泉发生器]]并登记，再进 `cast_loop`。循环入态调用宿主 `StartCastSpell` 让已生成巨钳下潜、撤掉待生任务，再对附近合格船施加向外推力。[前摇](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L438-L475) [循环入态](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L479-L493) [船只范围及推力](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L63-L95) [宿主收钳](../../../raw/current/scripts/prefabs/crabking.lua#L717-L732)
2. 循环更新每轮尝试八道放射波，约 1 秒后可再出一轮，动画重进时保留波间等待参数。共用波浪函数按候选落点是否不可通行决定是否真正生成。循环的原版结束计时在本体半径 14 内查不到 `boat` 时启动，2 秒到期发 `timerdone`，处于循环态才由其处理并进 `cast_pst`。已启动的计时在循环内没有见船后取消的分支。5 秒常量在这里用于循环音的强度，发生器的 8 秒用于其首轮喷发。[波浪与启动结束计时](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L495-L520) [波浪落点筛选](../../../raw/current/scripts/ocean_util.lua#L29-L68) [循环切换及计时消费](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L549-L570) [通用计时完成](../../../raw/current/scripts/components/timer.lua#L27-L49) [发生器启动](../../../raw/current/scripts/prefabs/crabking.lua#L1906-L1908) [时间配置](../../../raw/current/scripts/tuning.lua#L5372-L5373) [喷发时间](../../../raw/current/scripts/tuning.lua#L5437)
3. `cast_pst` 入态即调用 `EndCastSpell`。该函数清发生器、加冰场相关标签并派发 `ck_taunt`，随后安排建冰、布墙、投蟹兵。进入后摇的正常计时路径未传参数，因此选择 `cast_purple_pst`。外观命名和实际建冰由不同入口控制。[后摇](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L558-L592) [宿主收尾](../../../raw/current/scripts/prefabs/crabking.lua#L927-L978)

### 修复与打断

- `fix_pre` 以当前动画第 14 帧开启 `loserock_window`，检测到达到第 27 帧且窗口仍在时回复一次。动画结束进 `fix_loop`，此态从进态带窗口，达到第 16 帧且窗口仍在时再回一次。单次请求回血量为 `50 + floor(橙色计数 / 2) × 75`，由生命组件结算。循环或丢石态的动画结束时才根据当前是否满血、是否仍有 `icewall` 决定退后摇或换手继续。[回血公式](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L6-L8) [数值](../../../raw/current/scripts/tuning.lua#L5382-L5383) [前摇和循环](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L657-L736) [丢石与退场](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L739-L789) [生命结算](../../../raw/current/scripts/components/health.lua#L614-L649)
- 修复前摇及循环受击时先尝试触电反应，未触发才进丢石测试。有窗口且没有 `regen_stun_cooldown` 时按橙色计数回退当前动画位置，默认 20 帧，>4 改 13 帧，>7 改 8 帧。回退至下限（前摇 14、循环 1）时，橙 <5 转 `fix_lostrock`，否则钳在下限并设 8 帧冷却。此处回退的是动画帧，走的是修复动画自己的检查。[回退门、分档与下限](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L10-L40) [受击顺序](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L680-L691) [循环受击和续态](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L724-L736)

### 受击与死亡

- 待机受击优先走触电判定，未触发才切 `hit_light`。图级 `freeze` 走公共 `frozen`，Prefab 的同名事件监听另行清附近发生器。图中为 `HAMMER` 配置了公共 `attack` 状态，入态开始攻击计时，但本宿主未传 `attacktimeline`、也未接通用 `doattack` 事件处理。因此调本体战斗范围或伤害字段不能补出普通攻击的命中帧。[待机受击](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L191-L206) [动作及事件表](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L130-L160) [宿主监听](../../../raw/current/scripts/prefabs/crabking.lua#L1726-L1730) [公共冻结入口](../../../raw/current/scripts/stategraphs/commonstates.lua#L51-L59) [公共攻击态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1420-L1444) [宿主公共态配置](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L840-L900)
- `death` 事件进入公共死亡态，动画参数为 `death2`，入态撤物理碰撞并调用 `DropDeathLoot`。本体场地清理在 Prefab 的同事件监听中同步开始。状态图实际走到第 26 帧时，先生成 `mapscroll_crabking`，调 `MakeWhirlpoolScroll()` 转为[[reference/prefabs/mapscroll|漩涡地图]]，再用 `FlingItem` 抛出。此步不要求珍珠，只改入态掉落表无法拦截。随后槽内有完好珍珠才生成贡品，再把所有完好珍珠换成一颗开裂珍珠。无论有没有珍珠，该帧都会调用 `DropSocketedGems`，按处理后的记录重生并抛出入槽物。第 28 帧抛三型碎岩，第 75 帧尝试八道环形波。[死亡转场](../../../raw/current/scripts/stategraphs/commonstates.lua#L367-L385) [公共入态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1446-L1471) [同步回调与 SG 队列](../../../raw/current/scripts/entityscript.lua#L1312-L1345) [Prefab 清场回调](../../../raw/current/scripts/prefabs/crabking.lua#L1560-L1562) [卷轴依赖](../../../raw/current/scripts/prefabs/crabking.lua#L63) [第 26 帧分支](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L845-L876) [逐槽返还和替换](../../../raw/current/scripts/prefabs/crabking.lua#L1320-L1346) [碎岩和波浪](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L877-L893)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。第 26 帧先生成、转换并抛出漩涡地图，再判珍珠、返还入槽物。入态掉落表不控制这张图。仅静态核对，未实机测试。
- 源码审阅。核对本体注册装配、事件缓冲顺序、待机分派、召钳与施法的状态和任务交接，以及修复与死亡的执行帧。
- 未覆盖动画资源的逐帧观感、所有冰冻／触电恢复交错和波浪实际碰撞表现，未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
