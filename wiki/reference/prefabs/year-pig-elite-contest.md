---
title: "猪王摔跤赛精英猪与猪鼻铸币斗士"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "韦德、伊格内修斯、德米特里和索耶各有猪王摔跤赛选手与猪鼻铸币斗士两个注册。金腰带通过猪王开赛检查后，演出召出四名比赛选手。猪鼻铸币施放则随机召出一名随从斗士，其 10 秒计时置退场标记，真正离场由行为树和状态图执行。"
aliases: ["pigelite1", "pigelite2", "pigelite3", "pigelite4", "pigelitefighter1", "pigelitefighter2", "pigelitefighter3", "pigelitefighter4", "韦德", "伊格内修斯", "德米特里", "索耶", "猪王摔跤赛精英猪", "精英猪斗士"]
tags: [prefab, creature, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/pigelite.lua", "prefabs/pigelitefighter.lua", "prefabs/pigking.lua", "prefabs/pig_coin.lua", "prefabs/propsign.lua", "components/combat.lua", "brains/pigelitebrain.lua", "brains/pigelitefighterbrain.lua", "brains/pigbrain.lua", "stategraphs/SGpigking.lua", "stategraphs/SGpigelite.lua", "stategraphs/SGpigelitefighter.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 猪王摔跤赛精英猪与猪鼻铸币斗士

## 快速判断

- **职责与适用**。`pigelite1`～`pigelite4` 是猪王摔跤赛的四名场内对手，`pigelitefighter1`～`pigelitefighter4` 是猪鼻铸币随机召出的实际战斗随从。从显示名区分不了这两套工厂，应看注册名与生成入口。[开场生成](../../../raw/current/scripts/stategraphs/SGpigking.lua#L215-L225) · [铸币生成](../../../raw/current/scripts/prefabs/pig_coin.lua#L24-L45) · [四组译名](../../../raw/current/scripts/languages/chinese_s.po#L349655-L349692)
- **优先使用**。查金腰带条件到[金腰带开赛与选手清场](#金腰带开赛与选手清场)，查斗士持续时间到[铸币召唤、战斗与退场](#铸币召唤战斗与退场)。两件物品的携带和施放入口见 [[reference/prefabs/pig-currency|金腰带与猪鼻铸币]]。两条生成链均在主模拟。[选手工厂分界](../../../raw/current/scripts/prefabs/pigelite.lua#L188-L205) · [斗士工厂分界](../../../raw/current/scripts/prefabs/pigelitefighter.lua#L130-L152)
- **重要副作用**。猪王之年 `YOTP` 改变摔跤赛投掷物与奖品。符合场地和时间条件时，活动外也可用金腰带开赛；铸币的召唤回调也没有读取 `YOTP`。[开赛条件](../../../raw/current/scripts/prefabs/pigking.lua#L538-L606) · [发奖分支](../../../raw/current/scripts/prefabs/pigking.lua#L401-L435) · [施放回调](../../../raw/current/scripts/prefabs/pig_coin.lua#L24-L45)
- **修改边界**。赛事选手的装备、计分和退场由猪王与选手的 Brain／SG 协作。斗士由施法者领头，打起来会脱离跟随。活动配置见 [[reference/prefabs/event-dependencies#世界活动启用|世界活动启用]]。[选手配置](../../../raw/current/scripts/stategraphs/SGpigking.lua#L6-L27) · [斗士目标事件](../../../raw/current/scripts/prefabs/pigelitefighter.lua#L34-L51)

## 注册与构造

| 简中显示名 | 赛事选手 | 铸币斗士 |
|---|---|---|
| 韦德 | `pigelite1` | `pigelitefighter1` |
| 伊格内修斯 | `pigelite2` | `pigelitefighter2` |
| 德米特里 | `pigelite3` | `pigelitefighter3` |
| 索耶 | `pigelite4` | `pigelitefighter4` |

两份文件分别通过 `MakePigElite`／`MakePigEliteFighter` 拼前缀和字符串 `1`～`4` 注册，按编号使用对应的 `pig_elite_build` 符号组合及 SG 演出编号。官方名称键逐一对应上表。[选手注册](../../../raw/current/scripts/prefabs/pigelite.lua#L268-L275) · [斗士注册](../../../raw/current/scripts/prefabs/pigelitefighter.lua#L199-L206) · [选手符号](../../../raw/current/scripts/prefabs/pigelite.lua#L143-L186) · [斗士符号](../../../raw/current/scripts/prefabs/pigelitefighter.lua#L85-L128) · [简中](../../../raw/current/scripts/languages/chinese_s.po#L349655-L349692)

| 形态 | 直接装配及作用 |
|---|---|
| 赛事选手 | 双端有联网、动画、物理和 `talker`。主端 `locomotor`、`health`（借用猪人守卫生命常量 `TUNING.PIG_GUARD_HEALTH`，基础生命 600，吸收系数 1）、`combat`（基础伤害 0）、`minigame_participator`（`notimeout`）、`squadmember`（`pigkingelite4`）、`inspectable`、`inventory`、`knownlocations`、`entitytracker`、`sleeper`，另用可燃、可冻和作祟恐慌 helper。`pigelitebrain` 安排道具、追击与退场，`SGpigelite` 演出和执行动作。[主模拟装配](../../../raw/current/scripts/prefabs/pigelite.lua#L188-L263) · [猪人守卫生命常量](../../../raw/current/scripts/tuning.lua#L471) · [Brain](../../../raw/current/scripts/brains/pigelitebrain.lua#L193-L239) |
| 铸币斗士 | 双端有联网、动画、物理和 `talker`，非专用服每隔 0.5 秒检查附近本地玩家并可推音乐事件。主端 `locomotor` 开跳船，另装 `embarker`、`health`、`combat`、`follower`、`inspectable`、`entitytracker`、`timer`、`sleeper`，以及可燃、可冻和作祟恐慌 helper，由 `pigelitefighterbrain`／`SGpigelitefighter` 执行。生命同样使用 `TUNING.PIG_GUARD_HEALTH`，基础生命 600。基础伤害 45、攻击周期 0.5 秒、跑速 9。[音乐](../../../raw/current/scripts/prefabs/pigelitefighter.lua#L79-L83) · [双端和主端装配](../../../raw/current/scripts/prefabs/pigelitefighter.lua#L130-L195) · [常量](../../../raw/current/scripts/tuning.lua#L471-L489) |

## 金腰带开赛与选手清场

1. **开赛与出场**。猪王 `trader` 验收 `pig_token` 时要求未睡、离夜晚超过四时段（有世界时钟时）、场地清空且安全、上局选手表为空。接收成功再激活 `minigame`，切入开场。`SGpigking` 的 `intro3` 首帧检查赛事仍活跃，才逐个生成四名选手，登记猪王与场内落位、写 `SetMinigame`、设 `persists=false` 并监听 `onremove`。[交易检查及接收](../../../raw/current/scripts/prefabs/pigking.lua#L559-L606) · [场地检查](../../../raw/current/scripts/prefabs/pigking.lua#L271-L310) · [启动](../../../raw/current/scripts/prefabs/pigking.lua#L538-L550) · [生成及登记](../../../raw/current/scripts/stategraphs/SGpigking.lua#L6-L27) · [生成帧](../../../raw/current/scripts/stategraphs/SGpigking.lua#L206-L225) · [四时段门槛](../../../raw/current/scripts/tuning.lua#L449-L455)
2. **选手争夺目标**。选手拿了手部物品才找目标，并按选手、猪王的相对距离与同队目标分配过滤。在比赛里，猪王会扔出金币和可用作道具武器的 `propsign`，选手 Brain 有寻道具和扑向金币的分支。观赛普通猪读选手的 `WasCheated()` 判断作弊反应；选手被点火、传送或缠根会设 5 秒标志，睡眠、冻结、受燃烧伤或作祟恐慌也可被识别。[目标选择](../../../raw/current/scripts/prefabs/pigelite.lua#L49-L108) · [标志与监听](../../../raw/current/scripts/prefabs/pigelite.lua#L124-L141) · [事件接线](../../../raw/current/scripts/prefabs/pigelite.lua#L249-L263) · [抢夺顺序](../../../raw/current/scripts/brains/pigelitebrain.lua#L207-L239) · [投掷](../../../raw/current/scripts/prefabs/pigking.lua#L341-L373) · [道具武器](../../../raw/current/scripts/prefabs/propsign.lua#L168-L170) · [观赛读取](../../../raw/current/scripts/brains/pigbrain.lua#L227-L236)
3. **分数、发奖与清场**。猪王按选手库存的金币总数与本局扔出的金币数计算四档分数。`YOTP` 在开局决定比赛用幸运金块还是普通金块，发奖时另读当时活动状态，决定走红包或金币／铸币分支。比赛结束后设置 `flagmatchover`。选手按 Brain 的结束判断返回场内落位，并在状态图结束动作的动画播完后移除。猪王等在册选手都进入 `endpose` 再排正式结算，也在最后一名选手删除时清镜头、恢复方尖碑。尚未清空的选手会阻止下一轮开场。[计分](../../../raw/current/scripts/prefabs/pigking.lua#L380-L398) · [活动发奖](../../../raw/current/scripts/prefabs/pigking.lua#L401-L435) · [结束检查](../../../raw/current/scripts/prefabs/pigking.lua#L482-L520) · [退场决策](../../../raw/current/scripts/brains/pigelitebrain.lua#L161-L191) · [退场删除](../../../raw/current/scripts/stategraphs/SGpigelite.lua#L639-L667) · [猪王清理](../../../raw/current/scripts/prefabs/pigking.lua#L699-L706)

## 铸币召唤、战斗与退场

- **召出与跟随**。`pig_coin` 的 `spellcaster` 回调有施法者才会生成 `pigelitefighter` 加随机 1～4 的一名，设置施法者为领袖，找到附近落点后进入 `spawnin`。生成和跟随接线在扣除铸币前执行，随后删一枚。[绑定施法回调](../../../raw/current/scripts/prefabs/pig_coin.lua#L77-L84) · [生成及扣币](../../../raw/current/scripts/prefabs/pig_coin.lua#L24-L45) · [状态入口](../../../raw/current/scripts/stategraphs/SGpigelitefighter.lua#L126-L156)
- **战斗目标事件**。取得新目标时，`newcombattarget` 触发 `StopFollowing()`。斗士回调中 `oldtarget ~= nil` 且 `target == nil` 的分支也可写 `_should_despawn=true` 和 `persists=false`，但原版 `combat:EngageTarget` 只对非空目标发 `newcombattarget`。普通 `DropTarget()`、目标失效或 `SetTarget(nil)` 发的是 `droppedtarget`，斗士没有监听该事件。[斗士回调](../../../raw/current/scripts/prefabs/pigelitefighter.lua#L34-L45) · [监听注册](../../../raw/current/scripts/prefabs/pigelitefighter.lua#L190-L195) · [事件发出](../../../raw/current/scripts/components/combat.lua#L366-L389) · [清目标入口](../../../raw/current/scripts/components/combat.lua#L471-L494)
- **计时与满月**。斗士生成后立刻启动 10 秒 `despawn_timer`，到期设置 `_should_despawn=true` 与 `persists=false`。满月回调也设置这两项，并解除跟随、清掉目标。除监听世界满月变化外，构造时还排零延迟任务主动检查当时的满月状态。[计时回调](../../../raw/current/scripts/prefabs/pigelitefighter.lua#L47-L52) · [计时接线](../../../raw/current/scripts/prefabs/pigelitefighter.lua#L169-L171) · [满月回调](../../../raw/current/scripts/prefabs/pigelitefighter.lua#L66-L77) · [世界状态与初次检查](../../../raw/current/scripts/prefabs/pigelitefighter.lua#L190-L195) · [时长](../../../raw/current/scripts/tuning.lua#L487-L489)
- **实际离场**。行为树到达退场标记分支时请求 `despawn`，跳跃、惊慌、受火伤和避电的节点优先。无领袖分支位于追击与跟随之后，到达该分支时直接请求退场，无须先置 `_should_despawn`。状态图在收到 `despawn` 时要求空闲且未死，`onsink` 路径只查存活；真正移除在退场动画队列播完。死亡事件另走死亡状态。[Brain 优先级](../../../raw/current/scripts/brains/pigelitefighterbrain.lua#L20-L48) · [状态入口](../../../raw/current/scripts/stategraphs/SGpigelitefighter.lua#L15-L31) · [死亡状态](../../../raw/current/scripts/stategraphs/SGpigelitefighter.lua#L109-L124) · [退场状态](../../../raw/current/scripts/stategraphs/SGpigelitefighter.lua#L189-L220)

## 验证记录

- 源码审阅：2026-11-28，Steam buildid 26797476。核对两工厂的八注册、四组译名、金腰带交易与猪王开场、活动奖励分支，以及铸币召出后的跟随和退场状态。
- 未覆盖：完整战斗连招的受击帧、联机竞赛故障处理、斗士在退出标记置位前的存读档表现。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/year-events-index|新年活动设施]]。
