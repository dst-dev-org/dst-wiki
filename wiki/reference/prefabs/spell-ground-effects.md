---
title: "投石机藤蔓陷阱与书本地面蛛网"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "两种联网地面效果的创建、目标与退场：投石机藤蔓对合格目标施加短时减速，对移动目标尝试攻击；书本蛛网持续刷新临时地面速度倍率。"
aliases: ["trap_vines", "book_web_ground", "藤蔓陷阱", "投石机暗影弹藤蔓", "书本地面蛛网", "克服蛛形纲恐惧症蛛网", "地面法术减速"]
tags: [prefab, tuning, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/trap_vines.lua", "prefabs/winona_catapult_projectile.lua", "stategraphs/SGwinona_catapult.lua", "prefabs/book_web_ground.lua", "prefabs/books.lua", "components/combat.lua", "components/combat_replica.lua", "components/damagetypebonus.lua", "components/locomotor.lua", "components/timer.lua", "entityscript.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 投石机藤蔓陷阱与书本地面蛛网

## 快速判断

- 职责与适用：`trap_vines` 是薇诺娜投石机巨型暗影／混合弹落点生成的玩法陷阱；`book_web_ground` 是阅读克服蛛形纲恐惧症后生成的临时减速区域。[投石机落点](../../../raw/current/scripts/prefabs/winona_catapult_projectile.lua#L395-L409) [蛛网书](../../../raw/current/scripts/prefabs/books.lua#L691-L701) [书名](../../../raw/current/scripts/languages/chinese_s.po#L342680-L342682)
- 优先使用：查落点、敌我与伤害冷却见[藤蔓陷阱](#藤蔓陷阱)，查蛛网的目标与速度倍率见[书本地面蛛网](#书本地面蛛网)。
- 重要副作用：藤蔓对静止合格目标也加减速，移动才触发伤害尝试。蛛网按固定圆心刷新临时地表速度 multiplier，沿用 locomotor 的地速门禁。[藤蔓结算](../../../raw/current/scripts/prefabs/trap_vines.lua#L93-L119) [蛛网结算](../../../raw/current/scripts/prefabs/book_web_ground.lua#L7-L26) [地速门禁](../../../raw/current/scripts/components/locomotor.lua#L654-L680)
- 修改边界：两种地面实体都同步表现，目标扫描和修改在主模拟。藤蔓的底座贴片 `trap_vines_base_fx` 已由 [[reference/prefabs/trap_fumarole_burn_fx#注册与构造]] 承载。[藤蔓边界](../../../raw/current/scripts/prefabs/trap_vines.lua#L215-L266) [底座注册](../../../raw/current/scripts/prefabs/trap_vines.lua#L308-L309) [蛛网边界](../../../raw/current/scripts/prefabs/book_web_ground.lua#L36-L67)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `trap_vines` | `fn` 建 Transform、AnimState、SoundEmitter、Network，bank／build 为 `trap_vines`，先隐藏，带 `trap`、`trap_vines`、`NOCLICK` | 主模拟挂 `combat`、`planardamage`、`damagetypebonus`、`timer`，选三种动画变体之一并安排初始化和衰减任务。[工厂](../../../raw/current/scripts/prefabs/trap_vines.lua#L215-L266) [注册](../../../raw/current/scripts/prefabs/trap_vines.lua#L308-L309) |
| `book_web_ground` | `fn` 建 Transform、AnimState、SoundEmitter、Network，1.25 倍缩放，`NOCLICK`；`fx_book_web` bank／build 播 `spawn`，贴地、背景层、排序 3 | 仅主模拟设置随机旋转（1–360 度），再以零延时开始扫描与声音，安排到期退场并关闭存档。[工厂与注册](../../../raw/current/scripts/prefabs/book_web_ground.lua#L19-L70) |

两种效果的称呼按职责描述。构造没有设置显示名覆盖，精确核查简中 PO 的 `STRINGS.NAMES.TRAP_VINES`、`STRINGS.NAMES.BOOK_WEB_GROUND` 未命中。来源物品译名为薇诺娜的投石机和克服蛛形纲恐惧症。[投石机名称](../../../raw/current/scripts/languages/chinese_s.po#L354865-L354867) [书名](../../../raw/current/scripts/languages/chinese_s.po#L342680-L342682)

## 藤蔓陷阱

1. **生成。** 投石机状态图给弹体设置元素、是否为巨型及范围等级。巨型暗影／混合弹落地后才尝试铺藤。等级 1 尝试中心及两圈，其他等级走两圈起步，等级 2、3 各多一圈。每点都经可通行和带忽略标签的部署检查，通过后先让半径 1 内旧陷阱退场，再建新陷阱并设 `attacker`（投石机）、`caster`（可能为空的玩家）。每个弹体由首个成功放下的陷阱启用循环声音。[弹体设置](../../../raw/current/scripts/stategraphs/SGwinona_catapult.lua#L447-L476) [落地门禁](../../../raw/current/scripts/prefabs/winona_catapult_projectile.lua#L395-L409) [逐点与环形布点](../../../raw/current/scripts/prefabs/winona_catapult_projectile.lua#L262-L308)
2. **筛选。** 创建后随机延迟至多 0.3 秒才建底座、播出场并显现；显现后再等约 0.7～0.8 秒开始每 0.1 秒扫描。候选须带 `_combat` 与 `locomotor`，候选半径为 4；还须有效、可见、通过 `CanTarget`，距离严格小于 `1 + 目标物理半径`。禁 PvP 时搜索剔除玩家，`companion`、`shadowminion` 等标签两套过滤都剔除。有有效施法者的 combat 时，从该组件查 `IsAlly`；缺施法者 combat 且禁 PvP 时，跟随玩家又未以玩家为战斗目标的候选走后备同盟判断。[初始与周期任务](../../../raw/current/scripts/prefabs/trap_vines.lua#L178-L187) [初始化延迟](../../../raw/current/scripts/prefabs/trap_vines.lua#L250-L255) [过滤与同盟分支](../../../raw/current/scripts/prefabs/trap_vines.lua#L16-L24) [扫描](../../../raw/current/scripts/prefabs/trap_vines.lua#L72-L119) [命中半径](../../../raw/current/scripts/components/combat.lua#L146-L149) [距离计算](../../../raw/current/scripts/components/combat.lua#L1029-L1035) [目标与同盟接口](../../../raw/current/scripts/components/combat_replica.lua#L311-L324) [同盟结果](../../../raw/current/scripts/components/combat_replica.lua#L378-L384)
3. **效果。** 非同盟合格目标会收到 `trap_vines_debuff` 外部速度倍率 2/3，扫描持续刷新 0.2 秒的删除任务。同一 Lua 实例的所有藤蔓按目标共享减速登记与 1.5 秒伤害冷却。目标物理速度任一分量非零时才尝试攻击，先占冷却，再由藤蔓的 combat 发起攻击。基础普通伤害为 14、平面伤害为 20，`lunar_aligned` 标签命中额外走 1.1 类型倍率，最终伤害交战斗结算；减速与伤害尝试各自判定。[登记与删除](../../../raw/current/scripts/prefabs/trap_vines.lua#L26-L70) [移动门禁](../../../raw/current/scripts/prefabs/trap_vines.lua#L112-L119) [伤害配置](../../../raw/current/scripts/prefabs/trap_vines.lua#L238-L248) [基础数值](../../../raw/current/scripts/tuning.lua#L3710-L3714) [类型倍率](../../../raw/current/scripts/tuning.lua#L3694) [按标签取值](../../../raw/current/scripts/components/damagetypebonus.lua#L42-L49) [伤害使用倍率](../../../raw/current/scripts/components/combat.lua#L928-L960)
4. **退场和读档。** `decay` 计时从构造起算为 300 秒加 0～0.3 秒随机偏移；同环重铺也可提前调用 `DespawnTrap`。先取消扫描，有底座时解父挂，挪回陷阱世界坐标再调用 `KillFX`，主实体播退场并在 `animover` 删除；尚未建底座的隐藏实体直接删除。计时组件存储剩余时间，读档重建 idle 底座并恢复扫描与已记循环声。Lua 保存写 `varation`，读档读 `variation`，通常以变体 1 恢复。[启动和监听](../../../raw/current/scripts/prefabs/trap_vines.lua#L250-L259) [删除、读档](../../../raw/current/scripts/prefabs/trap_vines.lua#L143-L213) [计时存读](../../../raw/current/scripts/components/timer.lua#L122-L141)

## 书本地面蛛网

- `book_web` 的阅读回调在读者当时的位置建一个蛛网并立即返回成功，未按地面或目标筛选生成。蛛网零延时初始化，读取自身坐标作为后续扫描圆心，立即首扫并登记周期参数为 0 的任务，同时播放铺网音效。[阅读生成](../../../raw/current/scripts/prefabs/books.lua#L691-L701) [初始化](../../../raw/current/scripts/prefabs/book_web_ground.lua#L19-L29)
- 主模拟扫描半径 6，要求 `locomotor` 标签及组件，剔除 `player`、`flying`、`playerghost`、`INLIMBO`，也剔除当前领队带 `player` 标签的随从。合格目标每次收到 `PushTempGroundSpeedMultiplier(0.25, WORLD_TILES.MUD)`；组件须启用地速倍率，可经目标自身修正，重叠推送按同一时刻的更小倍率选择。一次推送到读取相隔 0.034 秒或以上便失效。Lua 写入的是临时地速和地表类型字段。[筛选](../../../raw/current/scripts/prefabs/book_web_ground.lua#L7-L17) [数值](../../../raw/current/scripts/tuning.lua#L6853-L6855) [临时倍率消费与失效](../../../raw/current/scripts/components/locomotor.lua#L654-L690)
- 生存计时是 1/4 个游戏日。到期先播 `despawn`，扫描任务未在这一步取消，仍可更新目标，直到 `animover` 调用 `Remove` 并取消剩余任务。离开扫描范围后的目标由地速临时值过期处理。[退场动画](../../../raw/current/scripts/prefabs/book_web_ground.lua#L31-L34) [寿命任务](../../../raw/current/scripts/prefabs/book_web_ground.lua#L63-L65) [移除取消任务](../../../raw/current/scripts/entityscript.lua#L1747-L1754) [地速过期](../../../raw/current/scripts/components/locomotor.lua#L671-L690)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | Wiki／源码入口及证据 |
|---|---|---|
| 投石机弹体、藤蔓底座 | 弹体按元素和落点铺陷阱，底座跟随本体并独立做退场动画 | [[reference/prefabs/winona-catapult#目标选择与发射]] [藤蔓生成](../../../raw/current/scripts/prefabs/winona_catapult_projectile.lua#L265-L308)；[[reference/prefabs/trap_fumarole_burn_fx#注册与构造]] [底座构造与退场](../../../raw/current/scripts/prefabs/trap_vines.lua#L270-L309) |
| `combat`、`planardamage`、`damagetypebonus`、`timer` | 主模拟挂在藤蔓上，承接伤害、标签倍率与期限 | [[reference/components/combat]]；[[reference/components/timer]] [挂载和配置](../../../raw/current/scripts/prefabs/trap_vines.lua#L238-L252) |
| `book_web`、`locomotor` | 书生蛛网；藤蔓写外部速度倍率，蛛网写临时地速 | [[reference/prefabs/books-creature-and-web#注册与构造]] [生成](../../../raw/current/scripts/prefabs/books.lua#L691-L701)；[[reference/components/locomotor]] [藤蔓减速](../../../raw/current/scripts/prefabs/trap_vines.lua#L51-L69) [蛛网减速](../../../raw/current/scripts/prefabs/book_web_ground.lua#L7-L17) |

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。书本蛛网的缩放仍在公共构造，随机旋转仅由主模拟设置。仅静态核对，未实机测试。
- 源码审阅：2026-11-29，Steam build 26797476。核验两注册、生成调用、目标与伤害门禁、地速消费、存读与退场清理。未覆盖不同敌人的伤害减免组合、宿主直接删除时引擎父挂的清理、动画资源实际帧数和客户端观感。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/effects-and-markers-index]]。
