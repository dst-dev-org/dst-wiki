---
title: "麋鹿鹅状态图（SGmoose）"
created: "2026-11-22"
updated: "2026-12-20"
type: stategraph
summary: "查麋鹿鹅普通攻击、鸣叫缴械和产卵的实际执行帧，以及滑翔、飞离、死亡与尸体状态的入口。"
aliases: ["SGmoose", "麋鹿鹅状态图", "麋鹿鹅攻击帧", "麋鹿鹅缴械", "layegg2", "麋鹿鹅飞走"]
tags: [state-machine, actions, event]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGmoose.lua, stategraphs/commonstates.lua, prefabs/moose.lua, prefabs/mooseegg.lua, prefabs/corpses_defs.lua, prefabs/corpses.lua, components/moosespawner.lua, components/guardian.lua, components/combat.lua, components/inventory.lua, components/weather.lua, constants.lua, components/health.lua, entityscript.lua, stategraph.lua, componentutil.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 麋鹿鹅状态图（SGmoose）

## 快速判断

- 主模拟的成年体挂载名是 `SGmoose`，图内名为 `moose`，`init` 将活体送入 `idle`。`moosecorpse` 的共用工厂也挂这张图，`init` 按 `is_corpse` 把它送入 `corpse_idle`。成年体接入与战利品见 [[reference/prefabs/moose|麋鹿鹅]]。[成年体挂载](../../../raw/current/scripts/prefabs/moose.lua#L282-L289)、[尸体定义](../../../raw/current/scripts/prefabs/corpses_defs.lua#L779-L785)、[尸体标记](../../../raw/current/scripts/prefabs/corpses.lua#L685-L688)、[尸体挂载](../../../raw/current/scripts/prefabs/corpses.lua#L768-L770)、[图入口](../../../raw/current/scripts/stategraphs/SGmoose.lua#L551-L554)、[初始化](../../../raw/current/scripts/stategraphs/commonstates.lua#L2911-L2920)
- `doattack` 在普通攻击和鸣叫缴械间分流。普通攻击第 20 帧尝试命中并可启动缴械计时，鸣叫第 15 帧读取当前战斗目标尝试丢手持物。帧数从各状态进入时起算，`FRAMES = 1/30` 秒。[分流](../../../raw/current/scripts/stategraphs/SGmoose.lua#L13-L23)、[普攻](../../../raw/current/scripts/stategraphs/SGmoose.lua#L505-L520)、[缴械](../../../raw/current/scripts/stategraphs/SGmoose.lua#L346-L380)、[时间单位](../../../raw/current/scripts/constants.lua#L16)、[状态时间重置](../../../raw/current/scripts/stategraph.lua#L579-L598)
- Brain 发起 `LAYEGG`、`GOHOME` 的条件见 [[reference/mechanisms/ai/moosebrain|麋鹿鹅行为树]]。这里查产卵提交、天气事件、飞离和死亡收尾。[动作映射](../../../raw/current/scripts/stategraphs/SGmoose.lua#L3-L11)

## 攻击与缴械

| 入口／条件 | 状态、目标与时点 | 结果与证据 |
|---|---|---|
| `combat:TryAttack()` | 已在 `attack` 标签时直接返回真，否则攻击资格、冷却、忙碌例外和起手距离通过后，推 `doattack`。图的事件处理还要求存活且非 `busy`，或在带 `hit` 且无 `electrocute` 标签的状态。 | `CanDisarm` 为真选 `disarm`，否则选 `attack`。这次事件处理没有把事件的目标参数传给状态。[攻击门禁](../../../raw/current/scripts/components/combat.lua#L780-L795)、[请求](../../../raw/current/scripts/components/combat.lua#L829-L843)、[分流](../../../raw/current/scripts/stategraphs/SGmoose.lua#L13-L23) |
| `attack`，公共战斗状态 | `attack`／`busy`。进态停脚、`StartAttack()` 重置攻击冷却。helper 缓存进态参数，此图正常入口未传目标，故第 20 帧 `DoAttack(nil)` 使用结算当时的 `combat.target`。 | 第 20 帧先在无活跃 `DisarmCooldown` 时启动 10 秒计时，之后尝试击中目标。射程或目标失效导致打空也不会撤销已启动的计时。第 25 帧移除 `attack` 标签，动画完毕回闲置。[公共进态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1420-L1444)、[普通冷却](../../../raw/current/scripts/components/combat.lua#L763-L768)、[帧事件](../../../raw/current/scripts/stategraphs/SGmoose.lua#L505-L520)、[目标回退至当前值](../../../raw/current/scripts/components/combat.lua#L1120-L1132)、[命中门禁](../../../raw/current/scripts/components/combat.lua#L1059-L1098)、[打空路径](../../../raw/current/scripts/components/combat.lua#L1147-L1154) |
| `disarm`，耗用缴械资格 | `busy`。进态停脚鸣叫动画，第 12 帧可令当前战斗目标震屏。第 15 帧再次读取当前战斗目标，要求其有库存且没有 `stronggrip`，手槽物品有物理、无 `nosteal`。 | 通过检查后调用 `DropItem(item)`，并对原手槽物品设置抛出位置和速度。掉落还受库存的锁槽、可掉落实体等分支影响；此帧函数不检查 `DropItem` 返回值，也没有普攻的命中距离复核。只要执行了第 15 帧，即使已没有战斗目标或没有可缴械物，函数执行到末尾时仍会清 `CanDisarm`。动画队列完毕回闲置。[第 12／15 帧](../../../raw/current/scripts/stategraphs/SGmoose.lua#L363-L378)、[缴械条件与清标记](../../../raw/current/scripts/stategraphs/SGmoose.lua#L61-L79)、[库存掉落](../../../raw/current/scripts/components/inventory.lua#L721-L752) |

`DisarmCooldown` 到期只把 `CanDisarm` 置真，下一次成功处理的攻击事件才选鸣叫。缴械态本身没有普通 `StartAttack()` 或伤害调用，也不会自行重启缴械计时。若在第 15 帧前离开缴械态，这一帧的清标记未发生。[到期回调](../../../raw/current/scripts/prefabs/moose.lua#L124-L131)、[初值与监听](../../../raw/current/scripts/prefabs/moose.lua#L270-L274)、[分流和缴械全态](../../../raw/current/scripts/stategraphs/SGmoose.lua#L346-L380)、[时间线在切态时重置](../../../raw/current/scripts/stategraph.lua#L579-L588)

## 产卵、天气与飞行

| 入口／状态 | 执行时点 | 结果与证据 |
|---|---|---|
| `LAYEGG` → `layegg2` | `busy`，播放鸣叫，队列结束回 `idle`。第 15 帧向世界发 `ms_forceprecipitation(true)`，主模拟天气组件把湿度推至上限。 | 第 50 帧创建 `mooseegg`，以成年体当前位置找半径 4 的可走偏移（尝试 12 次，失败回自身位置），放蛋、向世界发 `ms_sendlightningstrike`，然后双向追踪并 `InitEgg()`。闪电请求还经过天气的重定向、拦截和月暴分支。卵巢的开裂与孵出幼崽见 [[reference/prefabs/moose-egg#孵化锤击与空巢|卵巢]]。[映射](../../../raw/current/scripts/stategraphs/SGmoose.lua#L3-L11)、[完整产卵态](../../../raw/current/scripts/stategraphs/SGmoose.lua#L382-L420)、[天气湿度](../../../raw/current/scripts/components/weather.lua#L586-L588)、[雷击分流](../../../raw/current/scripts/components/weather.lua#L627-L699)、[落点生成](../../../raw/current/scripts/components/weather.lua#L725-L730)、[卵初始化](../../../raw/current/scripts/prefabs/mooseegg.lua#L13-L16) |
| `glide` | 玩家靠近的软生成、守护者组件真正新建成年体时显式切入。`flight`、`busy`、`noelectrocute`。持续向下，在 `y < 2` 或休眠时清马达覆盖、落至 `y = 0`，播落地并切回 `idle`。 | `onexit` 清拍翅声音任务，必要时把高度压回地表，同时记录 `landpoint`。[软生成](../../../raw/current/scripts/components/moosespawner.lua#L51-L62)、[巢召唤回调](../../../raw/current/scripts/prefabs/mooseegg.lua#L18-L22)、[仅新建触发回调](../../../raw/current/scripts/components/guardian.lua#L101-L116)、[滑翔状态](../../../raw/current/scripts/stategraphs/SGmoose.lua#L274-L314) |
| `GOHOME` 或实体 `flyaway` 事件 → `flyaway` | 动作映射直接选 `flyaway`。独立的 `flyaway` 事件入口只在活着且非 `busy` 时切入。进态带 `flight`、`busy`、`noelectrocute`，第 9 帧开始向上移动。 | 留在该状态到第 10 秒执行 `Remove()`。成年体休眠的直接离场另见 [[reference/prefabs/moose#离季与存档|离季与存档]]。[动作映射](../../../raw/current/scripts/stategraphs/SGmoose.lua#L3-L11)、[独立事件](../../../raw/current/scripts/stategraphs/SGmoose.lua#L51-L55)、[飞离状态](../../../raw/current/scripts/stategraphs/SGmoose.lua#L316-L344) |

其他动作入口中，`PICKUP`、`HARVEST`、`PICK` 共用 `action`，第 10 帧调用 `PerformBufferedAction()`，随后解 `busy`、要求 Brain 更新并加 `wantstoeat`。`EAT` 进入 `eat_loop`，随机等 1–3 秒后才提交缓冲动作，转 `eat_pst` 收尾。移动 `locomote` 在闲置或移动态分流停步／跳步，`hop` 里有第 9 帧停下的时点。[动作表](../../../raw/current/scripts/stategraphs/SGmoose.lua#L3-L11)、[动作与吃食状态](../../../raw/current/scripts/stategraphs/SGmoose.lua#L180-L243)、[移动入口](../../../raw/current/scripts/stategraphs/SGmoose.lua#L25-L40)、[跳步](../../../raw/current/scripts/stategraphs/SGmoose.lua#L148-L178)

## 死亡与尸体状态

常规 `death` 事件由公共 `OnDeath` 处理。进死亡态时调用 `DropDeathLoot()`，第 20 帧播放死亡震屏。初次留尸判定通过的实体在死亡态暂存清单，并在死亡动画完成时进入 `corpse`。若当前状态没有 `dead` 标签，读档死亡原因为 `file_load`，且 `EntityHasCorpse(inst)` 为真、`GetDeathLootLevel() > 0`，则直接进入 `corpse`。`EntityHasCorpse` 要求图内存在 `corpse` 且 `inst.sg.mem.nocorpse` 未置真。[事件接线](../../../raw/current/scripts/stategraphs/SGmoose.lua#L42-L59)、[死亡分流](../../../raw/current/scripts/stategraphs/commonstates.lua#L367-L385)、[尸体状态门禁](../../../raw/current/scripts/componentutil.lua#L1472-L1475)、[进态结算](../../../raw/current/scripts/stategraphs/commonstates.lua#L1446-L1468)、[震屏](../../../raw/current/scripts/stategraphs/SGmoose.lua#L522-L535)、[暂存](../../../raw/current/scripts/entityscript.lua#L2189-L2200)、[动画完成](../../../raw/current/scripts/stategraphs/commonstates.lua#L2883-L2899)

生命值降至 0 时已经休眠，且通过初次留尸判定的实体，会由 `Health` 先切入 `corpse`，并立即处理 `forcecorpsereplace`。此时 `death` 的状态图处理仍在队列中，死亡态的抽取和暂存步骤没有执行。即使立即替换成功，也没有那份清单可带入尸体。[生命结算](../../../raw/current/scripts/components/health.lua#L584-L609)、[休眠快进](../../../raw/current/scripts/components/health.lua#L561-L564)、[普通与即时事件](../../../raw/current/scripts/entityscript.lua#L1330-L1349)、[入队](../../../raw/current/scripts/stategraph.lua#L392-L399)、[原实体取清单](../../../raw/current/scripts/entityscript.lua#L2202-L2206)

`corpse` 带 `dead`，通常在进态第 1 帧尝试替换，即时事件也会调用同一个替换函数。替换名默认为图内名加 `corpse`，即 `moosecorpse`。实际替换时再次检查留尸条件，成功才移交已有清单。例如死亡时尚未着火的实体，若在替换前燃烧且没有 `forcecorpse`，复判会失败，原实体淡出且未移交的清单不会补掉落。新尸体的 `chomped` 可从尸体状态进入 `corpse_hit`。[替换与失败回退](../../../raw/current/scripts/stategraphs/commonstates.lua#L2532-L2585)、[复判条件](../../../raw/current/scripts/componentutil.lua#L1546-L1561)、[移交](../../../raw/current/scripts/componentutil.lua#L1563-L1585)、[啃咬](../../../raw/current/scripts/stategraphs/commonstates.lua#L2901-L2909)

## 验证记录

- 2026-11-22 按 Steam build 26474873 静态核对实际挂载、普通攻击与缴械各帧、产卵、天气事件、飞行、死亡与留尸。未覆盖动画资源长度、引擎位移和完整的共享状态变异分支。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
