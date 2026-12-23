---
title: 石虾与岩石大师状态图（SGrocky）
created: 2026-11-22
updated: 2026-12-20
type: stategraph
summary: 查石虾进食、攻击和破壳帧，以及岩石大师的剪击命中、冲刺冷却和离态清理。
aliases: [SGrocky, 石虾状态图, 岩石大师状态图, 石虾破壳帧, 岩石大师冲刺帧, 岩石大师剪击帧]
tags: [state-machine, actions, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/rocky.lua, prefabs/rocky_boss.lua, stategraphs/SGrocky.lua, stategraphs/commonstates.lua, components/combat.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 石虾与岩石大师状态图（SGrocky）

## 快速判断

- [[reference/prefabs/rocky|石虾与岩石大师]]都装 `SGrocky`，内部名 `rocky`，初态 `init`。按是否缺少 `inventory` 选大师的进食与攻击动作；枯萎分支另看 `shadowthrall`。[[reference/mechanisms/ai/rockybrain|行为树]]决定跟随、拿食与护壳提议。[石虾挂载](../../../raw/current/scripts/prefabs/rocky.lua#L567-L579) [大师挂载](../../../raw/current/scripts/prefabs/rocky_boss.lua#L573-L583) [分流](../../../raw/current/scripts/stategraphs/SGrocky.lua#L6-L12) [图注册](../../../raw/current/scripts/stategraphs/SGrocky.lua#L1538-L1540)

## 石虾动作与共同的护壳

| 状况 | 执行时点与中断 |
|---|---|
| 拾取与吃食 | `PICKUP`、`TAKEITEM` 进 `rocklick`，第 25 帧提交动作。石虾 `EAT` 先播前摇，再到 `eat_pst` 第 1 帧尝试吃下。大师直接走 `eat2`，第 9 帧先尝试动作；动画结束也可转 `eat_pst`，其中第 1 帧仍调用缓冲执行，已消费的同一动作不会再吃一次。正常或提前离态按当前缓冲是否还等于记录的动作清理。[分派](../../../raw/current/scripts/stategraphs/SGrocky.lua#L157-L165) [石虾进食](../../../raw/current/scripts/stategraphs/SGrocky.lua#L351-L425) [舔石](../../../raw/current/scripts/stategraphs/SGrocky.lua#L461-L502) [大师直接吃食](../../../raw/current/scripts/stategraphs/SGrocky.lua#L945-L980) |
| 单体攻击与受击 | 全局 `doattack` 要求活着且不忙。石虾普攻入态开攻击冷却并缓存事件目标或当时战斗目标，第 25 帧用缓存尝试命中；缓存为空才由 `DoAttack` 回退。第 38 帧加入 `caninterrupt`。两者 `hit` 可另缓存 `doattack`，第 8 帧缓存目标仍有效才试切攻击，否则回空闲。[事件](../../../raw/current/scripts/stategraphs/SGrocky.lua#L232-L246) [普通攻击](../../../raw/current/scripts/stategraphs/SGrocky.lua#L666-L705) [受击态](../../../raw/current/scripts/stategraphs/SGrocky.lua#L708-L739) [战斗回退](../../../raw/current/scripts/components/combat.lua#L1120-L1132) |
| 缩壳与破壳 | `entershield` 使未死者进 `shield_start`，通常第 14 帧启岩石和护壳。若第 14 帧前已收到 `exitshield`，该帧直接转 `shield_end`，由出壳态入场启岩石，跳过正壳态的再生。`shield` 正壳态保持护壳、每 1 秒回 10 并每 3 秒重入一次。挖完都会派 `breakshield`，只有正壳监听并转眩晕，离态时停再生、撤壳、置冷却。其余出壳路径进 `shield_end`，若从正壳退出则先停再生，岩石保持到出壳第 16 帧撤除并置冷却，提前离态也撤壳并补冷却。第 21 帧才加可打断标签。[进壳事件](../../../raw/current/scripts/stategraphs/SGrocky.lua#L248-L252) [前摇](../../../raw/current/scripts/stategraphs/SGrocky.lua#L506-L559) [正壳](../../../raw/current/scripts/stategraphs/SGrocky.lua#L563-L617) [出壳](../../../raw/current/scripts/stategraphs/SGrocky.lua#L620-L663) [石虾挖完](../../../raw/current/scripts/prefabs/rocky.lua#L327-L333) [大师挖完](../../../raw/current/scripts/prefabs/rocky_boss.lua#L195-L203) [回复常量](../../../raw/current/scripts/tuning.lua#L2411-L2414) |
| 冷却与眩晕 | `DoBoulderCD` 遇已有计时，至少抬至这次抽的 10 至不足 20 秒；否则新开 60 至不足 180 秒。仍有敌就暂停。眩晕从首次入态计时，持续态每到动画时长再查，低于 `ROCKY_STAGGER_TIME - 1` 时重入，之后转收尾。收尾第 5 帧去 `stunned` 与 `ignoredamageforshield`。[冷却](../../../raw/current/scripts/stategraphs/SGrocky.lua#L104-L116) [冷却与眩晕常量](../../../raw/current/scripts/tuning.lua#L9636-L9640) [眩晕](../../../raw/current/scripts/stategraphs/SGrocky.lua#L783-L852) [恢复](../../../raw/current/scripts/stategraphs/SGrocky.lua#L901-L938) |
| 死亡与尸体 | 共用 `death` 入态去碰撞并结算战利品，动画结束后转 `corpse`。石虾若经寄生宿主死亡且世界有寄生管理器，跳过这次掉落和去碰撞，动画结束另尝试复生宿主。普通石虾可按通用留尸门禁存放战利品，岩石大师禁用实体成尸。[死亡态](../../../raw/current/scripts/stategraphs/SGrocky.lua#L743-L780) [大师禁尸](../../../raw/current/scripts/prefabs/rocky_boss.lua#L573-L578) |

## 岩石大师的剪击与冲刺

- 选择攻击时，有 `dashcd` 则近战距离内走剪击。无冲刺冷却时，目标在近战距离外直接冲；近战距离内普通大师有 20% 概率冲刺，目标有 `locomotor`、水平位差和速度均非零且逃离夹角严格小于 45° 时改为 80%。最终近距且没选冲才剪。两态入场都先 `StartAttack()`，剪击第 10 帧吸附到 45° 方向、第 15 帧按当时位置和朝向结算区域攻击，并生成剪击表现；第 28 帧可被打断。[选择](../../../raw/current/scripts/stategraphs/SGrocky.lua#L167-L215) [剪击](../../../raw/current/scripts/stategraphs/SGrocky.lua#L983-L998) [剪击时间线](../../../raw/current/scripts/stategraphs/SGrocky.lua#L1029-L1098)
- 冲刺分两段请求位移。第 12 帧记录起点和方向，首段请求为当时冲刺基准的三分之二乘 1.4，沿途受阻会缩短请求。首段已传送的距离减去两个命中圆半径后若不大于 0，即使移了位也跳过该段区域攻击。第 13 帧第二段按首段留存的请求距离减半，包含受阻缩短的结果，第 14 帧清位移请求。存在正的命中段时，先登记通过命中形状和战斗门禁的目标，再尝试攻击。第 17 帧剪击用同一张表，既有登记者本次跳过。第 12 帧同时关人物碰撞、启动 `dashcd`，第 38 帧可打断。离态恢复人物碰撞、速度和朝向，清残影、剪击声和闪色。[冲刺段处理](../../../raw/current/scripts/stategraphs/SGrocky.lua#L1155-L1224) [起步和冷却](../../../raw/current/scripts/stategraphs/SGrocky.lua#L1251-L1309) [后续剪击](../../../raw/current/scripts/stategraphs/SGrocky.lua#L1318-L1355) [离态](../../../raw/current/scripts/stategraphs/SGrocky.lua#L1388-L1429)
- 两种区域攻击先按标签、存活和场景筛选，再按命中图形与 `CanTarget` 判定。当前没有战斗目标时，带 `rocky` 的对象都视为友军；有目标时，只允许从带该标签的对象中保留当前目标、正在打自己者，或与自己当前目标结盟者。扫描时将 `ignorehitrange` 设为 `true`，结束置 `false`。枯萎变体额外排除暗影一方，并可连冲和淡入淡出，其表现另见[[reference/prefabs/rocky_snip_fx|冲刺与剪击特效]]。[友军与命中](../../../raw/current/scripts/stategraphs/SGrocky.lua#L118-L155) [连冲门禁](../../../raw/current/scripts/stategraphs/SGrocky.lua#L1287-L1303) [淡出和重入](../../../raw/current/scripts/stategraphs/SGrocky.lua#L1359-L1386) [复位](../../../raw/current/scripts/stategraphs/SGrocky.lua#L1418-L1430)

## 验证记录

- 源码审阅：Steam build 26474873 的两种宿主、进食和护壳执行帧、攻击选择、剪击与冲刺及退场。
- 未覆盖：枯萎连冲完整生命周期、动画资源时长、实际障碍与物理表现。游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/index|生物状态图]]。
