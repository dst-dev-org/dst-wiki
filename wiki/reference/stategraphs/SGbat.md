---
title: 蝙蝠状态图（SGbat）
created: 2026-11-22
updated: 2026-12-20
type: stategraph
summary: 查洞穴蝙蝠与猎犬蝙蝠的攻击、进食、飞出飞回，以及猎犬蝙蝠的嚎叫、扑帽和死亡掉落时点。
aliases: [SGbat, 蝙蝠状态图, 洞穴蝙蝠攻击帧, 猎犬蝙蝠咬头帧, 猎犬蝙蝠嚎叫帧]
tags: [state-machine, actions, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/bat.lua, prefabs/bat_boss.lua, stategraphs/SGbat.lua, stategraphs/commonstates.lua, components/combat.lua, components/childspawner.lua, components/inventory.lua, components/thief.lua, actions.lua, bufferedaction.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 蝙蝠状态图（SGbat）

## 快速判断

- [[reference/prefabs/bat|洞穴蝙蝠]]和[[reference/prefabs/bat_boss|猎犬蝙蝠]]都装 `SGbat`，内部名 `bat`、初态 `init`。图用是否缺少 `inventory` 区分猎犬蝙蝠分支，再用 `shadowthrall` 区别同厂的枯萎变体。裸鼹蝠看[[reference/stategraphs/SGmolebat|自己的状态图]]。[普通挂载](../../../raw/current/scripts/prefabs/bat.lua#L256-L266) [普通库存](../../../raw/current/scripts/prefabs/bat.lua#L287-L297) [猎犬挂载](../../../raw/current/scripts/prefabs/bat_boss.lua#L520-L540) [分流](../../../raw/current/scripts/stategraphs/SGbat.lua#L3-L21) [图注册](../../../raw/current/scripts/stategraphs/SGbat.lua#L1856-L1884)

## 共享的攻击、进食与飞行

| 情况 | 执行与中断 |
|---|---|
| 普通扑击 | 全局 `doattack` 要求未死且不忙。`hit` 有自己的事件处理，即使忙也能缓存有效的请求目标，第 10 帧按待嚎叫、待分身、缓存攻击的顺序尝试转态。选择 `attack` 后入态先开始攻击冷却，缓存有效的入态目标。第 10 帧执行 `DoAttack(statemem.target)`，缓存为空才由通用 combat 读取当时目标。第 13 帧清移动覆盖并去 `jumping`，第 15 帧允许受击中断，提前离态也会清移动覆盖。入态只有目标没有 `locomotor` 时，按水平距离减双方物理半径调整扑出速度。[选择](../../../raw/current/scripts/stategraphs/SGbat.lua#L81-L130) [全局门禁](../../../raw/current/scripts/stategraphs/SGbat.lua#L181-L199) [受击态缓存](../../../raw/current/scripts/stategraphs/SGbat.lua#L835-L859) [攻击时点](../../../raw/current/scripts/stategraphs/SGbat.lua#L871-L953) [空目标回退](../../../raw/current/scripts/components/combat.lua#L1120-L1132) |
| 吃食和吞硝石 | `PICKUP`、`STEAL` 和猎犬蝙蝠非硝石的 `EAT` 进 `eat_enter`，第 8 帧尝试动作。`STEAL` 缓冲验证原持有者和仍被持有，执行时按当前持有者分派并重验距物品严格小于 4。`thief` 检查对应库存或容器未防偷；请求攻击时，库存分支会尝试攻击库存实体，容器分支只在容器可装备、带 `inventoryitem` 且有持有者时尝试攻击该持有者。随后尝试掉出物品，普通箱子也可掉出物品。锁槽可能使库存掉出失败，但这一路仍会发 `onitemstolen`、返回成功。实际拾取或吃下另走动作。普通蝙蝠的非硝石 `EAT` 在 `eat_loop` 超时才执行，时长 1 至不足 3 秒；猎犬蝙蝠的 `eat_enter` 动作成功后接快速演出。硝石的 `EAT` 优先进 `chew_ground`，等动画队列完成才执行，传入 `quick` 可改走第 8 帧。咀嚼状态挨打会在有库存时丢出库存并转 `hit`。[动作分派](../../../raw/current/scripts/stategraphs/SGbat.lua#L23-L39) [开吃和循环](../../../raw/current/scripts/stategraphs/SGbat.lua#L647-L741) [咀嚼](../../../raw/current/scripts/stategraphs/SGbat.lua#L743-L762) [咀嚼执行点](../../../raw/current/scripts/stategraphs/SGbat.lua#L786-L819) [缓冲验证](../../../raw/current/scripts/bufferedaction.lua#L39-L46) [偷取分派](../../../raw/current/scripts/actions.lua#L812-L829) [偷取结果](../../../raw/current/scripts/components/thief.lua#L15-L58) [锁槽掉落](../../../raw/current/scripts/components/inventory.lua#L721-L731) |
| 飞离、飞回与归巢 | `GOHOME` 目标有 `sinkhole` 或动作带 `do_not_locomote` 时走 `flyaway`，第 51 帧尝试缓冲动作，其他情况用 `action` 入态便执行。`fly_back` 让活体进 `flyback`，把高度设为 15；降到 0.1 以下（含边界）或模拟休眠便落回高度 0 并转收尾。普通蝙蝠标准死亡第 15 帧落地；因 `file_load` 发出死亡、且有尸体和已结算战利品标记时，直接进 `corpse`。[动作分派](../../../raw/current/scripts/stategraphs/SGbat.lua#L23-L39) [飞行和死亡事件](../../../raw/current/scripts/stategraphs/SGbat.lua#L134-L162) [飞行状态](../../../raw/current/scripts/stategraphs/SGbat.lua#L421-L545) [归巢执行](../../../raw/current/scripts/actions.lua#L2957-L2977) [死亡落地](../../../raw/current/scripts/stategraphs/SGbat.lua#L1799-L1805) [读档留尸门禁](../../../raw/current/scripts/stategraphs/commonstates.lua#L367-L370) |

## 猎犬蝙蝠的嚎叫、扑帽与死亡

| 情况 | 执行与中断 |
|---|---|
| 嚎叫召蝠 | `dohowl` 到达时不忙便进 `howl`，忙时先记，回 `idle` 或在 `hit` 第 10 帧消费待嚎叫。前摇完进 `howl_loop`，每轮第 8 帧重启 `howlcd`、先叫附近普通蝙蝠洞放子体，再按当时数量在天花板补 `bat`，给新个体 `fly_back` 并建议当时捕获的目标。首轮第 28 帧加入 `caninterrupt`。若动画完成时尚有名额，再进一轮，入态即允许中断。Brain 的 15 秒派发节流独立计算。[事件](../../../raw/current/scripts/stategraphs/SGbat.lua#L167-L175) [空闲消费](../../../raw/current/scripts/stategraphs/SGbat.lua#L361-L371) [受击消费](../../../raw/current/scripts/stategraphs/SGbat.lua#L835-L849) [放出与补蝠](../../../raw/current/scripts/stategraphs/SGbat.lua#L315-L352) [嚎叫状态](../../../raw/current/scripts/stategraphs/SGbat.lua#L958-L1030) |
| 扑帽选择和结算 | 没有 `chompcd`，且目标有库存，才检查库存是否由目标自己打开且可见，或目标是否带 `canwearhat`。两条满足其一且头槽无 `monsterhat`，才可选扑帽。通过这些门禁后，在近战距离外直接选，在近战距离内普通概率 60%。目标有 `locomotor`、水平位差与速度都非零且逃离夹角严格小于 45° 时必选。入态先 `StartAttack()` 并缓存目标，第 6 帧冲刺并暂关人物碰撞，第 10 帧开放附着尝试。随后更新中目标有效且距离严格小于 0.7 时重验头槽，尝试丢旧帽、调用装备，再以乘数 2 尝试首咬。丢帽和装备都可能失败，但首咬调用仍执行，实际装备成功才改为戴头伤害和忽略命中距离。[头槽门禁](../../../raw/current/scripts/stategraphs/SGbat.lua#L41-L53) [打开且可见](../../../raw/current/scripts/components/inventory.lua#L2015-L2017) [选择](../../../raw/current/scripts/stategraphs/SGbat.lua#L81-L130) [附着尝试](../../../raw/current/scripts/stategraphs/SGbat.lua#L228-L251) [丢帽门禁](../../../raw/current/scripts/components/inventory.lua#L721-L731) [装备门禁](../../../raw/current/scripts/components/inventory.lua#L1266-L1281) [戴头效果](../../../raw/current/scripts/prefabs/bat_boss.lua#L234-L241) [冲刺和附着窗口](../../../raw/current/scripts/stategraphs/SGbat.lua#L1056-L1161) [乘数](../../../raw/current/scripts/tuning.lua#L9650-L9658) |
| 扑帽收尾、卸帽与死亡 | 仍留在扑咬态时，动画完携目标和速度进 `chomp_fail`，仍能短暂尝试附着。第 5 帧仍有目标才计失败并清目标，第 10 帧恢复碰撞和停止位移。提前离开扑咬链也会清理，有目标时还记失败。失败计数到 3 开 `chompcd`，普通攻击使计数减一。卸帽可走 `stun_pre` 的完整或快速路径。非枯萎猎犬蝙蝠死亡进 `death_hat`，第 20 帧落地，动画确认完成时掉物并删实体。[扑咬离态](../../../raw/current/scripts/stategraphs/SGbat.lua#L1166-L1187) [收尾](../../../raw/current/scripts/stategraphs/SGbat.lua#L1189-L1298) [计数](../../../raw/current/scripts/stategraphs/SGbat.lua#L272-L313) [普通攻击](../../../raw/current/scripts/stategraphs/SGbat.lua#L874-L889) [卸帽](../../../raw/current/scripts/prefabs/bat_boss.lua#L284-L296) [死亡事件](../../../raw/current/scripts/stategraphs/SGbat.lua#L151-L162) [掉落时点](../../../raw/current/scripts/stategraphs/SGbat.lua#L1478-L1515) |

## 验证记录

- 源码审阅：Steam build 26474873 的共享动作入口、执行帧、普通猎犬蝙蝠专属状态及关键消费者。
- 未覆盖：枯萎分身完整状态链、空水域飞走的实机清理、全部异常状态的优先级和动画资源的实际时长。游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
