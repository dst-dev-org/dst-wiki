---
title: "嗡嗡蜜蜂（beeguard）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查蜂王与养蜂笔记召来的嗡嗡蜜蜂、阵营转移、疾驰变化、失主退场和针刺掉落。"
aliases: [beeguard, 嗡嗡蜜蜂, 守卫蜂, 蜂王卫蜂, 蜂书召蜂, 蜂王号令强化, 嗡嗡蜜蜂蜂刺]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/beeguard.lua, prefabs/beequeen.lua, prefabs/books.lua, stategraphs/SGbeequeen.lua, stategraphs/SGbeeguard.lua, brains/beequeenbrain.lua, brains/beeguardbrain.lua, components/commander.lua, components/entitytracker.lua, components/combat.lua, components/lootdropper.lua, components/health.lua, prefabs/corpses_defs.lua, componentutil.lua, entityscript.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 嗡嗡蜜蜂（beeguard）

## 快速判断

`beeguard` 简中名为「嗡嗡蜜蜂」。[[reference/prefabs/beequeen|蜂王]]战与[[reference/prefabs/books-creature-and-web|养蜂笔记]]共用这一个注册，外观膨大和玩家阵营都是同一活体的状态变化。它装有[[reference/stategraphs/SGbeeguard|嗡嗡蜜蜂状态图]]和[[reference/mechanisms/ai/beeguardbrain|嗡嗡蜜蜂行为树]]，基本生命 180、移速 3、基础伤害 30、攻击周期 2 秒，战斗组件对玩家用 0.5 倍倍率。蜂王巢设施另见[[reference/prefabs/bee-queen-hive|巨大蜂窝与蜂王巢底座]]。 [注册](../../../raw/current/scripts/prefabs/beeguard.lua#L587) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L342049-L342052) · [实装](../../../raw/current/scripts/prefabs/beeguard.lua#L521-L553) · [属性](../../../raw/current/scripts/tuning.lua#L2598-L2609)

## 召出与入队

- 蜂王脑检查召卫冷却及在册数：无战斗目标时要求少于 1，有目标时第一阶段仍为 1，后续为 8。召卫图第 16 帧推进连召计数或开冷却，并从 4～5 随机抽新兵数。若加上旧兵会超出 8，新数取 `max(4, 8-旧数)`，因此 8 是脑的阈值，单次实际结算可超过它。每只走 `OnSpawnedGuard`，进破土图并由蜂王登记；已有旧兵时再重排站位。 [脑门禁](../../../raw/current/scripts/brains/beequeenbrain.lua#L55-L68) · [阶段阈值](../../../raw/current/scripts/prefabs/beequeen.lua#L261-L269) · [召出帧](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L495-L558) · [参数](../../../raw/current/scripts/tuning.lua#L2572-L2574) · [入队](../../../raw/current/scripts/prefabs/beeguard.lua#L339-L344)
- 养蜂笔记每次排两只。初次检查只统计读者已在册的嗡嗡蜜蜂，计入本次两只若超 16 就拒绝；各次延时生成以读书时的坐标找 16 内查询返回的首个蜂王。找到就入蜂王队，找不到才入读者队。入玩家队可装 `follower`，以玩家用户 ID 标友方，去掉 `hostile` 并加 `NOBLOCK`、`companion`；入非玩家队去跟随组件、用跟踪器记录指挥者并转敌对。 [书侧检查和任务](../../../raw/current/scripts/prefabs/books.lua#L884-L922) · [书参数](../../../raw/current/scripts/tuning.lua#L6844-L6847) · [入队与跟随](../../../raw/current/scripts/prefabs/beeguard.lua#L271-L287) · [阵营标记](../../../raw/current/scripts/prefabs/beeguard.lua#L75-L95) · [登记事件](../../../raw/current/scripts/prefabs/beeguard.lua#L384-L409)
- 读者队的蜜蜂若新目标是蜂王，会排零延时检查。届时仍由玩家指挥且事件目标是蜂王，就转敌对、退出玩家队并加入蜂王队。随后尝试取蜂王当前战斗目标，否则尝试选原指挥玩家。 [转队门与设敌](../../../raw/current/scripts/prefabs/beeguard.lua#L439-L457)

## 号令、还原和清理

- 蜂王号令图第 18 帧开始冷却，并按在册兵数分配目标。一个目标时全体收到同一指令，多目标时按相对于各蜂到各目标总平方距离的分数分队。`FocusTarget` 收到非空目标便保存引用并尝试设战斗目标。只有当前移速不等于 8 时才换膨大外观和声音，同时写移速 8、基础伤害 40、攻击周期 1.5 秒。号令后摇第 23 帧清焦，若提早离态且还没标记 `ended`，离态也清。蜂王飞走第 0.3 秒和死亡第 3 秒的焦点清理都要求 `focuscount` 仍非空，飞走时的退兵事件不受此条件限制。 [蜂王分队](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L587-L658) · [形态赋值](../../../raw/current/scripts/prefabs/beeguard.lua#L348-L378) · [疾驰属性](../../../raw/current/scripts/tuning.lua#L2606-L2609) · [后摇帧与离态](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L759-L808) · [飞走第 0.3 秒](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L299-L311) · [死后第 3 秒](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L405-L414)
- 记住的焦点失效、死亡或成为玩家鬼魂时，`CheckFocusTarget` 只清焦点引用和 `notaunt`。真正调用 `FocusTarget(nil)` 才走外观还原分支。当前移速异于普通值时，它还原外观、声音和移速，但伤害和周期仍写膨大档 40／1.5 秒；调用本身也会先加 `notaunt`。这条路径不主动把战斗目标设为空。 [焦点失效](../../../raw/current/scripts/prefabs/beeguard.lua#L123-L133) · [明确清焦](../../../raw/current/scripts/prefabs/beeguard.lua#L348-L378)
- 名册监听兵蜂的死亡及移除事件，蜂王的距离更新也会注销过远或离屏睡眠的兵。失去仍匹配的指挥者时，蜂清队形和焦点；若有友方用户 ID，读档无指挥者或玩家引用失去时会每隔 1 至不足 2 秒找回玩家，最长等 5 分钟后发 `flee`。实体跟踪器能在读档后恢复同一存档的指挥实体。非友方活蜂离屏时另排 10 秒直接移除，唤醒可取消。蜂王飞走在第 0.3 秒给队伍发 `flee`；死亡图该清焦段无同样的退兵事件。 [在册和距离](../../../raw/current/scripts/components/commander.lua#L95-L153) · [失去指挥](../../../raw/current/scripts/prefabs/beeguard.lua#L428-L437) · [玩家移除监听](../../../raw/current/scripts/prefabs/beeguard.lua#L57-L64) · [存档与重找](../../../raw/current/scripts/prefabs/beeguard.lua#L261-L337) · [实体恢复](../../../raw/current/scripts/components/entitytracker.lua#L39-L63) · [等待值](../../../raw/current/scripts/tuning.lua#L6844-L6847) · [离屏移除](../../../raw/current/scripts/prefabs/beeguard.lua#L97-L119) · [蜂王去向](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L299-L314) · [蜂王死亡](../../../raw/current/scripts/stategraphs/SGbeequeen.lua#L405-L417)
- 死亡入态处理掉落表，只有一项基准 1% 的[[reference/prefabs/stinger|针刺]]（俗称蜂刺），可受施害者运气调整。若允许成尸，阵亡时先生成掉落并由处理器存起，后续交给尸体，其他情况在死亡处掉落。直接飞走移除和离屏任务本身没有死亡掉落。 [掉落接线](../../../raw/current/scripts/prefabs/beeguard.lua#L512-L513) · [飞走与死亡](../../../raw/current/scripts/stategraphs/SGbeeguard.lua#L183-L208) · [死亡入态](../../../raw/current/scripts/stategraphs/SGbeeguard.lua#L250-L273) · [成尸装配](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1196-L1207) · [成尸条件](../../../raw/current/scripts/componentutil.lua#L1546-L1561) · [生命组件置位](../../../raw/current/scripts/components/health.lua#L589) · [针刺译名](../../../raw/current/scripts/languages/chinese_s.po#L352865-L352867) · [通用死亡接口](../../../raw/current/scripts/entityscript.lua#L2189-L2200) · [掉落判定](../../../raw/current/scripts/components/lootdropper.lua#L163-L227)

## 验证记录

- Steam build 26474873 静态核对两条召出链、队伍转移、焦点、读档重联及掉落。未实测跨分片转移、掉落概率或同时读书和召卫的竞争顺序。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/boss-minions-index|首领随从与召唤部件]]。

