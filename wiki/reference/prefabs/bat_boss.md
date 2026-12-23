---
title: 猎犬蝙蝠（bat_boss）
created: 2026-11-22
updated: "2026-12-20"
type: prefab
summary: 猎犬蝙蝠从巨蝠洞放出，可召洞穴蝙蝠、扑上目标头部并持续吸血，普通与酸浸死亡均掉蝙蝠帽。
aliases: [bat_boss, Hound Batilisk, 猎犬蝙蝠, 巨型蝙蝠, 猎犬蝙蝠咬头, 猎犬蝙蝠掉落]
tags: [prefab, creature, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/bat_boss.lua, prefabs/batbosscave.lua, stategraphs/SGbat.lua, components/acidinfusible.lua, components/acidbatwavemanager.lua, components/childspawner.lua, components/inventory.lua, componentutil.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 猎犬蝙蝠（bat_boss）

## 快速判断

- `bat_boss` 的简中名是「猎犬蝙蝠」，是[[reference/prefabs/bat-caves#巨蝠洞|巨蝠洞]]的子体。扑上头时装备的是活体本身，死后掉落的是独立物品[[reference/prefabs/hats-environment|蝙蝠帽]]。扑咬、嚎叫的执行帧见[[reference/stategraphs/SGbat#猎犬蝙蝠的嚎叫扑帽与死亡|共享状态图]]，决策见[[reference/mechanisms/ai/bat_bossbrain|猎犬蝙蝠行为树]]。[注册](../../../raw/current/scripts/prefabs/bat_boss.lua#L921-L924) [简中名](../../../raw/current/scripts/languages/chinese_s.po#L341930-L341937) [巢居](../../../raw/current/scripts/prefabs/batbosscave.lua#L112-L136) [头部装备](../../../raw/current/scripts/prefabs/bat_boss.lua#L520-L536) [掉落表](../../../raw/current/scripts/prefabs/bat_boss.lua#L46-L54)

## 出巢、索敌与嚎叫

- 巨蝠洞开局内有一只。洞穴白天停止定时放出，近距触发与酸雨蝠群直接使用 `CanSpawn()`，两路在白天也可通过门禁。酸雨蝠群按计划的普通蝙蝠数量判断是否找猎犬蝙蝠，普通蝙蝠因落点失败少生成也不减少这个计数。找到猎犬蝙蝠落点后，逐巢先找已在册的外出合格个体，再尝试该巢离屏放出。存活且模拟休眠的猎犬蝙蝠可入潮。醒着时须没有战斗目标、缓冲动作及 `sleeping`、`frozen`、`flight` 标签。迁移时，休眠个体先移出场，0 至不足 2 秒后返回；醒着的先进飞离，等 51 帧加 0 至不足 0.5 秒后才传到玩家附近，进 `flyback`。[巢回调](../../../raw/current/scripts/prefabs/batbosscave.lua#L13-L38) [洞穴昼相](../../../raw/current/scripts/prefabs/batbosscave.lua#L64-L70) [巢初始状态](../../../raw/current/scripts/prefabs/batbosscave.lua#L112-L136) [直接放出门禁](../../../raw/current/scripts/components/childspawner.lua#L721-L727) [候选门禁](../../../raw/current/scripts/prefabs/bat_boss.lua#L381-L389) [调巢及放出](../../../raw/current/scripts/components/acidbatwavemanager.lua#L64-L85) [迁移](../../../raw/current/scripts/components/acidbatwavemanager.lua#L112-L129) [计划数及门槛](../../../raw/current/scripts/components/acidbatwavemanager.lua#L130-L160)
- 双端有 `bat`、`flying`、`monsterhat` 等标签，活体带 `inventoryitem` 和头槽 `equippable`，工厂禁止正常拾取和入容器。生命 1500、步速 7、基础伤害 50、周期 2 秒、攻击/命中距离参数 2.1/1.4。装备期间跳过主动找敌。受击默认尝试改敌，但旧目标在攻击距离加其物理半径内，且满足按攻击者区分的 `player` 或 `character` 标签时可保留旧目标；受击另外以范围参数 20 向 `bat` 分享，最多计 4 次接纳建议。[双端标签](../../../raw/current/scripts/prefabs/bat_boss.lua#L449-L479) [组件与主模拟](../../../raw/current/scripts/prefabs/bat_boss.lua#L491-L540) [生命和战斗](../../../raw/current/scripts/prefabs/bat_boss.lua#L567-L580) [调值](../../../raw/current/scripts/tuning.lua#L9644-L9653) [重选与受击](../../../raw/current/scripts/prefabs/bat_boss.lua#L72-L122)
- 估算嚎叫数量时，基数等于 3 加 30 内每个合格活玩家乘 2，再加半径 20 内普通蝙蝠洞的巢内数量。另算同一半径内已有的 `bat`，排除 `NOCLICK`、`monsterhat`。计算 `log(min(已有 + 基数 / 2, 基数)) / 0.4 + 1`，用 `RoundToNearest` 舍入到整数后再减已有数量。实际嚎叫先放出巢内子体，再按这个公式重算从天花板补几只[[reference/prefabs/bat|洞穴蝙蝠]]。[数量函数](../../../raw/current/scripts/prefabs/bat_boss.lua#L391-L409) [调值](../../../raw/current/scripts/tuning.lua#L9659-L9664) [执行顺序](../../../raw/current/scripts/stategraphs/SGbat.lua#L315-L352)

## 扑帽、食性与战利品

- 扑帽通过状态图门禁后先尝试丢旧帽、装备活体，再以乘数 2 尝试首咬。装备可被库存拒绝。确实戴上才生成[[reference/prefabs/bat_bosshat_fx|活体帽层]]，切为单次基础伤害 5，忽略命中距离，每 0.6 秒尝试咬佩戴者；酸浸时周期咬还会对具备 `acidlevel` 的佩戴者推进物品腐坏。报 `onhitother` 时，猎犬蝙蝠自身仍活着、目标可吸血且实际取用的 `damageresolved or damage` 为正，才回其 3 倍生命。玩家卸下或下线可使它脱落；人偶排 1 秒、其他非玩家排随机 5–8 秒尝试脱落。电击开始与死亡也查是否需从头上掉下来。[扑帽及首咬](../../../raw/current/scripts/stategraphs/SGbat.lua#L228-L251) [装备门禁](../../../raw/current/scripts/components/inventory.lua#L1266-L1281) [装备与周期咬](../../../raw/current/scripts/prefabs/bat_boss.lua#L163-L249) [吸血](../../../raw/current/scripts/prefabs/bat_boss.lua#L352-L379) [吸血门禁](../../../raw/current/scripts/componentutil.lua#L185-L188) [接线](../../../raw/current/scripts/prefabs/bat_boss.lua#L595-L606) [参数](../../../raw/current/scripts/tuning.lua#L9650-L9665)
- 卸下会删头部表现与定时器、按佩戴者位置落地、恢复普通伤害和命中距离，并排 `chompcd`。普通个体在装备不足 2.5 秒就被卸下，且已过诞生时刻、佩戴者非人偶时走完整眩晕，5 秒扑咬冷却再加 3 秒。其他卸下走快速恢复。新目标存在、旧目标为空且没有脱战任务时，可补最低半段扑咬冷却并清失败计数。若 10 秒脱战任务仍在，此次获得目标只取消该任务。[卸载与冷却](../../../raw/current/scripts/prefabs/bat_boss.lua#L251-L324) [新敌与脱战](../../../raw/current/scripts/prefabs/bat_boss.lua#L327-L350) [参数](../../../raw/current/scripts/tuning.lua#L9650-L9659)
- 平时吃肉，1.5 秒重选。酸浸换外观与物品图标、增加硝石食性、建 `thief` 并改为 0.5 秒重选；解除后恢复。活体也用生成器每 120 至不足 360 秒尝试产鸟粪。正常、酸浸的死亡表都固定给 `bat_bosscorpsehat`，由 `death_hat` 动画完成后掉落，死亡事件中还可用免疫来源解除酸浸。另注册的枯萎猎犬蝙蝠 `bat_boss_shadow` 共享图与 Brain，另用暗影分支和掉落表。[酸浸前后](../../../raw/current/scripts/prefabs/bat_boss.lua#L124-L161) [食性与产粪接线](../../../raw/current/scripts/prefabs/bat_boss.lua#L555-L606) [死亡解除酸浸](../../../raw/current/scripts/prefabs/bat_boss.lua#L371-L379) [掉落表](../../../raw/current/scripts/prefabs/bat_boss.lua#L46-L64) [死亡结算](../../../raw/current/scripts/stategraphs/SGbat.lua#L1478-L1515) [枯萎工厂](../../../raw/current/scripts/prefabs/bat_boss.lua#L721-L746)

## 酸雨蝠群与归巢

- 模拟休眠时，潮内个体若有家且严格超过 30 距离，先排 10 秒任务，届时读取当前巢并尝试 `GoHome`；恢复模拟更新会取消。距家不超过 30 时则直接调用 `acidbatwavemanager.StopTrackingAcidBatFn(inst)`，清除追踪记录并撤掉移除监听。正常模拟更新的归巢、远距飞走见行为树。[离屏分支](../../../raw/current/scripts/prefabs/bat_boss.lua#L420-L445) [管理器实际方法](../../../raw/current/scripts/components/acidbatwavemanager.lua#L33-L50) [归巢登记门禁](../../../raw/current/scripts/components/childspawner.lua#L701-L715)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。潮内猎犬蝙蝠休眠时有家且距家不超过 30，直接解除追踪。仅静态核对，未实机测试。
- 源码审阅：Steam build 26474873 的普通注册、巢与潮、受击、扑帽吸血、卸载、酸浸及战利品。
- 未覆盖：枯萎变体全链、帽子本身的装备效果、各类玩家的实机演出与超时。游戏运行未执行。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
