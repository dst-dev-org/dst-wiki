---
title: "帝王蟹的加农炮塔、巨钳与蟹兵"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查帝王蟹如何布置炮塔、召出巨钳与投放蟹兵，以及船体受损、炮击、普通破碎掉落和清场的分支。"
aliases: [crabking_cannontower, crabking_claw, crabking_mob, crabking_mob_knight, 加农炮塔, 巨钳, 蟹卫, 蟹骑士, 帝王蟹召唤物, 帝王蟹炮塔掉落]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/crabking.lua, prefabs/crabking_cannontower.lua, prefabs/crabking_claw.lua, prefabs/crabking_mob.lua, prefabs/mortarball.lua, prefabs/boat.lua, stategraphs/SGcrabking.lua, stategraphs/SGcrabking_cannontower.lua, stategraphs/SGcrabkingclaw.lua, stategraphs/SGcrabking_mob.lua, components/combat.lua, components/lootdropper.lua, components/boatphysics.lua, simutil.lua, entityscript.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 帝王蟹的加农炮塔、巨钳与蟹兵

## 快速判断

- 四个注册均在主模拟端装配战斗逻辑。炮塔由帝王蟹生成，之后靠自身任务与状态标签装弹及发射。巨钳能在水上寻敌，蟹卫和蟹骑士能跳平台。找出手帧见[[reference/stategraphs/SGcrabking-combat-parts|三个状态图]]，找追击和弃船门禁见[[reference/mechanisms/ai/crabking-combat-parts-brains|两棵行为树]]。[[reference/components/crabkingspawner|帝王蟹生成器]]负责首领本身。[炮塔装配](../../../raw/current/scripts/prefabs/crabking_cannontower.lua#L274-L329) [巨钳与蟹兵装配](../../../raw/current/scripts/prefabs/crabking_claw.lua#L134-L205) [蟹兵工厂](../../../raw/current/scripts/prefabs/crabking_mob.lua#L126-L171)

## 注册与构造

| 注册 | 主模拟与归属 |
|---|---|
| `crabking_cannontower` 加农炮塔 | 有水面障碍碰撞、生命、遭攻击回调与 `SGcrabking_cannontower`；选敌和开炮由 Prefab 方法调度，无 Brain。[装配和注册](../../../raw/current/scripts/prefabs/crabking_cannontower.lua#L244-L329) |
| `crabking_claw` 巨钳 | `SGcrabkingclaw`、`crabkingclawbrain`，带生命、战斗、位置记忆、计时和传送目的地覆盖。水下阴影 `crabking_claw_shadow` 与挥击表现 `crabking_claw_swipe_fx` 是同厂额外注册，归[[reference/prefabs/crabking_claw_shadow|地面贴片与投影阴影 FX]]。[行为树入口](../../../raw/current/scripts/prefabs/crabking_claw.lua#L1) [装配](../../../raw/current/scripts/prefabs/crabking_claw.lua#L139-L205) [三注册](../../../raw/current/scripts/prefabs/crabking_claw.lua#L280-L282) |
| `crabking_mob` 蟹卫、`crabking_mob_knight` 蟹骑士 | 共用 `SGcrabking_mob`、`crabking_mobbrain`、跨平台跳跃、溺水和睡眠组件。蟹卫基础生命 200／伤害 30／攻击范围 3；蟹骑士 1000／80／4.5，两者命中范围均为 3。骑士放大至 1.7 倍，并带 `largecreature` 和 `crab_mob_knight`。两者攻击周期 4 至不足 6 秒。[通用装配](../../../raw/current/scripts/prefabs/crabking_mob.lua#L138-L169) [两工厂与注册](../../../raw/current/scripts/prefabs/crabking_mob.lua#L176-L247) [常量](../../../raw/current/scripts/tuning.lua#L5412-L5427) |

## 加农炮塔的布置、船体与弹道

- 首领本次新激活时立即调用布塔，冰场退去后再排 11 秒补塔。按 `4 + 黄宝石计数` 开槽，只填没有现存炮塔的槽，默认以半径 20 分扇区取点。首领设置红黄宝石计数；黄宝石 >4、>7、≥11 逐次各加 300 最大生命，回满至 300／600／900／1200。[激活](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L141-L148) [冰场结束](../../../raw/current/scripts/prefabs/crabking.lua#L377-L394) [半径和生命](../../../raw/current/scripts/prefabs/crabking.lua#L981-L1019) [补槽](../../../raw/current/scripts/prefabs/crabking.lua#L1105-L1131) [常量](../../../raw/current/scripts/tuning.lua#L5361-L5363) [破船常量](../../../raw/current/scripts/tuning.lua#L5430-L5435)
- 布塔先按实体物理半径检查与船相交，太靠船边会向船心搬一次后复查。没找到有生命组件的船则发 `ck_spawn`；防漏船直接走 `InstantlyBreakBoat` 后发 `ck_spawn`；普通船移除炮塔周围漏点、扣 40 船血、按塔 GUID 登记紧急制动后发 `ck_breach`，塔移除时若原船有效则撤登记。船上冲撞的状态和帧见[[reference/stategraphs/SGcrabking-combat-parts#炮塔破船退场与掉落|炮塔破船、退场与掉落]]。塔自身收到带船物理的碰撞时也会按碰撞速度取整计算伤害，黄宝石分档降低这笔伤害。[碰撞船查询](../../../raw/current/scripts/entityscript.lua#L1359-L1379) [布塔分支](../../../raw/current/scripts/prefabs/crabking.lua#L1021-L1068) [制动登记](../../../raw/current/scripts/components/boatphysics.lua#L641-L650) [撞塔公式](../../../raw/current/scripts/prefabs/crabking_cannontower.lua#L42-L60)
- 空膛会发 `ck_loadcannon` 并排 6 至不足 10 秒后的尝试。开炮当时须有 `loaded`，优先取 18 内可见的带 `boat` 标签实体；找不到船才在 12 内按标签筛玩家或跟随玩家的生物，均无则 2 秒后再试。若已登记的射击任务到期时仍无 `loaded`，本次直接返回，过期的 `reloadtask` 引用仍挡住 1 秒重试以及 `TestForReload`。先发射 `mortarball`，再发 `ck_shootcannon` 播射击动画并衔接下一次装填；瞄准点相对当时目标位置随机偏离不足 6，弹体从炮口出发，重力 −25。派发塔时红宝石计数为 `r`，伤害为 `20 + 5r`，`r ≥ 11` 再加 25。[候选和弹道](../../../raw/current/scripts/prefabs/crabking_cannontower.lua#L65-L123) [任务与射击](../../../raw/current/scripts/prefabs/crabking_cannontower.lua#L128-L199) [任务完结](../../../raw/current/scripts/entityscript.lua#L1511-L1518) [一次性任务](../../../raw/current/scripts/entityscript.lua#L1555-L1563) [可见性筛选](../../../raw/current/scripts/simutil.lua#L31-L42) [数值](../../../raw/current/scripts/tuning.lua#L5431-L5435)
- 迫击炮弹接的是落点 `OnHit`。先以弹体为中心请求溅射，若没有传入目标则查落点平台；命中船时，红宝石 >4 先派小漏事件，>7 改派中漏。[[reference/prefabs/boat|船端]]同步处理，有动态漏点的船生成漏点，草筏按规格直接扣船血。随后弹体再对船请求扣去弹体基础伤害的一半。落点还能扫鱼获、海带和可拾物，进入海水或陆面表现后移除弹体；飞行逐帧命中回调在该工厂未启用。发射物 `mortarball` 是依赖，炮塔掉的船炮弹药是[[reference/prefabs/cannonball|cannonball_rock_item]]。[命中](../../../raw/current/scripts/prefabs/mortarball.lua#L56-L164) [同步监听](../../../raw/current/scripts/entityscript.lua#L1312-L1335) [船端处理](../../../raw/current/scripts/prefabs/boat.lua#L188-L233) [草筏接线](../../../raw/current/scripts/prefabs/boat.lua#L836-L845) [弹体配置与注册](../../../raw/current/scripts/prefabs/mortarball.lua#L284-L304)
- 普通 `death` 才掷 `ck_cannontower` 共享掉落池：石头两份必出、另两份各 0.5，[[reference/prefabs/kelp|海带]]、[[reference/prefabs/barnacle|藤壶]]、船炮弹药各 0.75，概率是基础值，有效施害者的运气可修正随机项。还会放出一只进入 `break` 的蟹卫；破船中的死亡会走 `breach_pst`，其退场只负责请求漏点及移除。[掉落池](../../../raw/current/scripts/prefabs/crabking_cannontower.lua#L29-L38) [绑定](../../../raw/current/scripts/prefabs/crabking_cannontower.lua#L294-L300) [运气](../../../raw/current/scripts/components/lootdropper.lua#L163-L183) [投表](../../../raw/current/scripts/components/lootdropper.lua#L213-L225) [死亡分流](../../../raw/current/scripts/stategraphs/SGcrabking_cannontower.lua#L36-L51) [两退场态](../../../raw/current/scripts/stategraphs/SGcrabking_cannontower.lua#L234-L316)

## 巨钳召唤、寻敌与清理

- 首领召钳态第 65 帧开 `5 + floor(绿宝石计数/2)` 个槽，空槽排队后每 0.3 秒按扇区在距首领 4 至不足 12 处重采样。视觉地面及与船安全半径相距 ≤0.7 的点会被拒绝；生成成功才停采样、登记首领和槽号并送 `emerge`。绿宝石按 >4、>7、≥11 三档给基础 200 生命依次增加 200、200、400，基础伤害 40 每两颗绿宝石加 10。[宿主状态帧](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L599-L614) [采点、调度及属性](../../../raw/current/scripts/prefabs/crabking.lua#L1221-L1318) [常量](../../../raw/current/scripts/tuning.lua#L5351-L5363)
- 巨钳每 3 秒查 25 内可见、可攻击、处于 `IsOceanAtPoint(..., true)` 的角色或怪物，排除首领阵营等标签。留敌只查可攻击且距离 <30。传送目的地优先从出生点试半径 3、再试 8 的可游泳落点，两次均无则使用基点。[[reference/components/boatdrag|船体拖拽]]组件虽有减速参数，当前源码没有把巨钳注册到船的 `AddBoatDrag` 入口。[选敌、传送](../../../raw/current/scripts/prefabs/crabking_claw.lua#L27-L85) [水点筛查](../../../raw/current/scripts/simutil.lua#L351-L366) [装配](../../../raw/current/scripts/prefabs/crabking_claw.lua#L139-L166) [常量](../../../raw/current/scripts/tuning.lua#L5397-L5402)
- 巨钳移除时若首领仍有在册槽，先留一个 15 秒的任务并写 30 秒 `claw_regen_delay` 计时；回调 `DoSpawnArm` 仍会拒绝已有 `task` 的槽，该一次性任务结束只从实体任务集合注销，所以这条路径不能据此保证自动补钳。首领施法开始向已有钳请求下潜、取消候选任务并清槽；巨钳进入普通死亡态落一块肉，其阴影在死亡或移除事件中清理。[移除与补生门](../../../raw/current/scripts/prefabs/crabking.lua#L1188-L1219) [排队护栏](../../../raw/current/scripts/prefabs/crabking.lua#L1288-L1318) [任务结束处理](../../../raw/current/scripts/entityscript.lua#L1511-L1518) [实体任务](../../../raw/current/scripts/entityscript.lua#L1545-L1563) [施法清槽](../../../raw/current/scripts/prefabs/crabking.lua#L717-L732) [肉和阴影](../../../raw/current/scripts/prefabs/crabking_claw.lua#L38-L48) [巨钳池](../../../raw/current/scripts/prefabs/crabking_claw.lua#L101-L104) [死亡落物](../../../raw/current/scripts/stategraphs/SGcrabkingclaw.lua#L288-L300)

## 蟹兵投放、战利品与场地所有权

- 首领结束施法后 0.8 秒计划投出 `3 + floor(紫宝石计数/2)` 只蟹卫，执行时首领生命低于 35% 再投一只蟹骑士。每只独立最多试 30 次，在首领物理半径外 1 至不足 3 的环内找视觉地面，全部失败则这只不生成；找到后按紫宝石改生命和睡眠抵抗，用复杂投射从首领抛出。落地回调先拆投射组件再发 `hit_ground`，状态图以落点是否可通行决定收尾，两种检测发生在不同时间。[召兵](../../../raw/current/scripts/prefabs/crabking.lua#L129) [召唤计划](../../../raw/current/scripts/prefabs/crabking.lua#L956-L974) [投放和属性](../../../raw/current/scripts/prefabs/crabking.lua#L734-L781) [抛物线组件](../../../raw/current/scripts/prefabs/crabking.lua#L1531-L1557) [实际着陆](../../../raw/current/scripts/stategraphs/SGcrabking_mob.lua#L565-L606)
- 蟹兵主动重选筛可战的 `character`；受击尝试用攻击者作目标，并向同类活体分享建议，最多计 10 个接受建议的同类。搜索半径 10 经春季修正，分享传入 30 经调用方与组件各修正一次；留敌查存活、组件及可攻击性。蟹卫掉落池是肉、石头各 1+0.25，燧石 0.5+0.15；蟹骑士是肉 1+0.5+0.25、石头 1+0.5+0.5、燧石 1+0.25（每项独立基础概率，掉落使用前述运气规则）。[索敌与掉落](../../../raw/current/scripts/prefabs/crabking_mob.lua#L21-L88) [组件分享](../../../raw/current/scripts/components/combat.lua#L187-L238) [春季倍率](../../../raw/current/scripts/simutil.lua#L560-L562) [死亡落物](../../../raw/current/scripts/stategraphs/SGcrabking_mob.lua#L124-L139)
- 首领的场地清理在册巨钳和炮塔。非惰性首领进入实体休眠时直接移除在册对象；首领死亡时对它们请求 `Health:Kill`。投放蟹兵和塔破碎放出的蟹卫均无该槽位，自行走死亡或落水退出。存档按 GUID 回连在册巨钳、炮塔及巨钳所属首领；炮塔工厂存红黄宝石计数。读档恢复炮塔破船态使用当时的当前平台，先加制动，若船有 `leak_build_override`，同段却把表中的保存 GUID 当作实体调用 `AnimState`，会在装回移除回调之前出错。[清场和休眠](../../../raw/current/scripts/prefabs/crabking.lua#L444-L520) [死亡入口](../../../raw/current/scripts/prefabs/crabking.lua#L1560-L1562) [存档](../../../raw/current/scripts/prefabs/crabking.lua#L553-L573) [读档恢复](../../../raw/current/scripts/prefabs/crabking.lua#L619-L661) [巨钳回连](../../../raw/current/scripts/prefabs/crabking_claw.lua#L87-L99) [炮塔存读](../../../raw/current/scripts/prefabs/crabking_cannontower.lua#L209-L219)

## 验证记录

- 源码审阅：2026-11-22，Steam build 26474873。核三工厂四个主注册、首领生成与在册清理、炮塔发射及弹体消费、船体事件、巨钳采样、蟹兵投放与各掉落池；简中译名据[加农炮塔、巨钳、蟹卫、蟹骑士](../../../raw/current/scripts/languages/chinese_s.po#L344535-L344557)。首领全战及动画资源时长未展开。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/boss-minions-index|首领随从与召唤部件]]。
