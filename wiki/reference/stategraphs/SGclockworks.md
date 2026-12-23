---
title: "发条骑士、主教与战车状态图"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查骑士第 14 帧出手、主教预警与落点电击、战车冲撞伤害和可收服帧。"
aliases: [SGknight, SGbishop, SGrook, 发条状态图, 发条骑士攻击帧, 发条主教电击, 发条战车冲撞, 发条可收服帧]
tags: [mechanism, state-machine, actions]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGknight.lua, stategraphs/SGbishop.lua, stategraphs/SGrook.lua, prefabs/knight.lua, prefabs/bishop.lua, prefabs/rook.lua, prefabs/clockwork_common.lua, prefabs/bishop_charge.lua, components/combat.lua, components/sleeper.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 发条骑士、主教与战车状态图

## 快速判断

- [[reference/prefabs/clockworks|发条三族活体]]按骑士、主教、战车各自挂图，普通与损坏形态共用同一图。骑士近战用当前战斗目标，主教从缓存落点生成电击体，战车用朝向扫描。战场决策见[[reference/mechanisms/ai/clockwork-brains|发条生物行为树]]。[骑士接入](../../../raw/current/scripts/prefabs/knight.lua#L157-L163) [主教接入](../../../raw/current/scripts/prefabs/bishop.lua#L277-L283) [战车接入](../../../raw/current/scripts/prefabs/rook.lua#L226-L232)

## 骑士的近战与受击接招

- `SGknight` 的全局 `doattack` 要求仍活且非忙，进入 `attack` 后停步并启动冷却。第 14 帧无参数调用 `DoAttack()`，读取该刻的战斗目标，再过通用命中检查。第 28 帧去忙，动画完成回空闲。受击态可缓存普通出手请求，第 11 帧优先处理请求，其次才试有效的 `dojoust` 缓存；这六候选中的骑士脑原版不会派长枪冲刺，`canjoust` 由活动骑士装配。[全局门](../../../raw/current/scripts/stategraphs/SGknight.lua#L24-L35) [受击缓存](../../../raw/current/scripts/stategraphs/SGknight.lua#L240-L295) [攻击时间线](../../../raw/current/scripts/stategraphs/SGknight.lua#L298-L326) [当前目标和命中](../../../raw/current/scripts/components/combat.lua#L1120-L1154) [活动门](../../../raw/current/scripts/prefabs/knight.lua#L606-L618)

## 主教的瞄准、发射与电击

- `SGbishop` 用事件目标，缺省用当前战斗目标。有效目标点限制在水平距 3–12，重合时按当前朝向取距 3 的点；没有有效目标就沿朝向取 6。蓄力约 1 秒，缓存目标仍有效才继续跟踪，跟踪权重从 0.5 按每次正 dt 更新减 0.02 直到脱钩；转向差达 90° 的插值结果会被拒绝。第 6 帧仅写标记，由更新函数新建[[reference/prefabs/bishop_targeting_fx|瞄准圈]]。超时正常收圈并把最终落点交开火态，休眠或切态打断则直接清圈。开火态第 1 帧才在该点生成 `bishop_charge2_fx`，并设置施放者与本体光束；第 12 帧可打断，第 14 帧解忙。[事件和钳位](../../../raw/current/scripts/stategraphs/SGbishop.lua#L17-L53) [插值门](../../../raw/current/scripts/stategraphs/SGbishop.lua#L56-L79) [蓄力、收圈和发射](../../../raw/current/scripts/stategraphs/SGbishop.lua#L287-L425)
- 电击体在 `SetupCaster` 当场做一次检测，继续按更新检测至 18 帧截止。用有效施法者的 combat，否则用电击体自己的 combat；检测中心始终是落点。共享候选筛有效可攻击敌人，当前战斗目标或正在攻击施法者的候选可越过盟友过滤。目标还需满足水平距严格小于 `2 + 物理半径`。对每个通过门的目标只尝试一次，电免疫者这次基础伤害减半，并仍立即推送无分叉电击事件，由接收方决定反应。电击体会关闭持续命中并自行移除，原弹体工厂 `bishop_charge` 为旧接入。[落点与目标处理](../../../raw/current/scripts/prefabs/bishop_charge.lua#L157-L203) [当场检测](../../../raw/current/scripts/prefabs/bishop_charge.lua#L215-L225) [截止和注册](../../../raw/current/scripts/prefabs/bishop_charge.lua#L268-L292) [队友筛选](../../../raw/current/scripts/prefabs/clockwork_common.lua#L129-L144) [半伤参数](../../../raw/current/scripts/tuning.lua#L602-L608)

## 战车的冲锋、命中记录与拆物

- `SGrook` 通常从 `run_start` 停步预警 1 秒后进 `run`，第 15 帧去可转向。连续打断计数达到 3 且过最近冲撞间隔时，运动事件能跳过预警；全局 `doattack` 已在 running 时进 `runningattack`，否则有有效目标就面向它并快启 `run`。进入 `run` 时上一态也有 running 才加 `running_collides` 并立即扫击，正 dt 更新继续扫。首次直进 run 若上一态未在跑，本段没有该冲撞标签。跑态临时禁跳船；非续跑的离态恢复，刹车态另临时关闭，至第 8 帧或提前离态恢复。[事件门](../../../raw/current/scripts/stategraphs/SGrook.lua#L4-L85) [预警和跑态](../../../raw/current/scripts/stategraphs/SGrook.lua#L160-L286) [刹车清理](../../../raw/current/scripts/stategraphs/SGrook.lua#L290-L343) [受击加计数](../../../raw/current/scripts/stategraphs/SGrook.lua#L460-L475)
- 区域撞击查正前半角严格小于 75°，同水平坐标另直接通过，其他需严格在命中范围加目标体型内。普通可攻击目标先登记时间，再尝试战斗伤害，同目标 3 秒内跳过；`smashable` 则尝试杀死，不计为本轮普通命中。跑态扫描命中后记录最近冲撞时间，离开非续跑状态时若最近一次有普通命中的扫描把当前目标记为命中才重启冷却。`runningattack` 入态单独启动冷却并再扫；无普通命中时再查碰撞表，任一时间戳 ≥ 当前时间减 6 帧可保留攻击收尾，否则立刻转刹车。表内也含接触时写入的‘当时 + 2 帧’拆物预留，所以保留收尾不代表已伤到目标或成功拆物。[区域筛选及记录](../../../raw/current/scripts/stategraphs/SGrook.lua#L92-L128) [跑态结算和离态](../../../raw/current/scripts/stategraphs/SGrook.lua#L233-L286) [撞击收尾](../../../raw/current/scripts/stategraphs/SGrook.lua#L384-L433) [拆物预留](../../../raw/current/scripts/prefabs/rook.lua#L77-L97)
- 拆工作物用实体物理碰撞回调。要求 `running_collides`、非玩家、目标可工作且动作非捕网、水平速度平方 ≥42。碰撞先预留 `当前时间 + 两帧`，两帧后复查目标仍有效可工作且非捕网才破坏，失败会撤预留。拆物任务执行时无需重新进入跑态。[回调与延时](../../../raw/current/scripts/prefabs/rook.lua#L59-L97)

## 复苏、受电与齿轮窗口

- 遗迹包装器在模拟醒着时调用工厂回调，使损坏活体进 `ruinsrespawn`。三图播出生动画、先预填 sleeper 已睡标志再请求睡眠，因此休眠逻辑不会另发首次入睡事件来抢占；正常动画完转 `sleeping`。[骑士回调](../../../raw/current/scripts/prefabs/knight.lua#L626-L635) [主教回调](../../../raw/current/scripts/prefabs/bishop.lua#L336-L340) [战车回调](../../../raw/current/scripts/prefabs/rook.lua#L286-L294) [骑士复苏](../../../raw/current/scripts/stategraphs/SGknight.lua#L216-L238) [主教复苏](../../../raw/current/scripts/stategraphs/SGbishop.lua#L181-L203) [战车复苏](../../../raw/current/scripts/stategraphs/SGrook.lua#L435-L458) [睡眠事件门](../../../raw/current/scripts/components/sleeper.lua#L279-L307)
- 电击后摇若前态没有 stunned 转 `shock_to_stun`，三图都在这段第 7 帧加可友好化标签；若本来就在 stunned 的电击循环或后摇，可以在入态维持该窗口。眩晕循环和起身仍可友好化，骑士、主教起身第 14 帧，战车起身第 9 帧清标签；提前退出时按 `keepbefriendable` 清理。标签只给挂 `TryBefriendChess` 的对象，齿轮与 WX-78 模块的实际门另看[[reference/prefabs/clockworks#友好化与暗影转化|活体友好化]]。[标签管理](../../../raw/current/scripts/prefabs/clockwork_common.lua#L271-L289) [骑士进窗](../../../raw/current/scripts/stategraphs/SGknight.lua#L665-L694) [骑士起身／电击](../../../raw/current/scripts/stategraphs/SGknight.lua#L770-L813) [骑士电击门](../../../raw/current/scripts/stategraphs/SGknight.lua#L932-L964) [主教进窗](../../../raw/current/scripts/stategraphs/SGbishop.lua#L482-L511) [主教起身](../../../raw/current/scripts/stategraphs/SGbishop.lua#L587-L630) [主教电击门](../../../raw/current/scripts/stategraphs/SGbishop.lua#L710-L750) [战车进窗](../../../raw/current/scripts/stategraphs/SGrook.lua#L547-L577) [战车起身](../../../raw/current/scripts/stategraphs/SGrook.lua#L653-L696) [战车电击门](../../../raw/current/scripts/stategraphs/SGrook.lua#L780-L822)

## 验证记录

- 源码审阅为 Steam build 26474873，核对复苏、近战、落点电击、冲撞、工作物回调、可友好化窗口及离态清理。未展开马年专属长枪、通用跳船/冻结全状态与动画资源时长，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/mechanical-creatures-index|机械生物状态图]]。
