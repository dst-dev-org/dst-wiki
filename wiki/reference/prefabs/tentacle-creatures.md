---
title: "触手、大触手与小触手"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查沼泽触手的索敌和掉落、洞穴大触手受击生臂与清扫，以及缩回变成泥坑的条件。"
aliases: ["tentacle", "tentacle_pillar", "tentacle_pillar_arm", "tentacle_pillar_atrium", "触手", "大触手", "小触手", "触手柱", "大触手召小触手", "触手柱清扫"]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/tentacle.lua, prefabs/tentacle_arm.lua, prefabs/tentacle_pillar.lua, prefabs/tentacle_pillar_hole.lua, prefabs/merm.lua, stategraphs/SGtentacle.lua, stategraphs/SGtentacle_arm.lua, components/combat.lua, components/playerprox.lua, components/lootdropper.lua, actions.lua, entityscript.lua, simutil.lua, standardcomponents.lua, util.lua, tuning.lua, map/rooms/forest/terrain_marsh.lua, map/rooms/cave/swamp.lua, map/locations.lua, map/network.lua, map/static_layouts/tentacle_pillar_atrium.lua, map/static_layouts/rooms/atrium_start/atrium_start.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 触手、大触手与小触手

## 快速判断

- 普通触手靠战斗组件定期索敌，再由[[reference/stategraphs/SGtentacle|触手状态图]]出土和抽打。大触手受击时由自身的战斗回调布置小触手，后者靠玩家接近回调和[[reference/stategraphs/SGtentacle_arm|小触手状态图]]出土、攻击和退场。三者都未挂 Brain，大触手也没有独立状态图。 [普通触手](../../../raw/current/scripts/prefabs/tentacle.lua#L108-L138) · [小触手](../../../raw/current/scripts/prefabs/tentacle_arm.lua#L130-L178) · [大触手](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L357-L413)
- 要打通洞穴对端，先看大触手的缩回分支。坑口通行、道具转送和再次露出见[[reference/prefabs/tentacle-passages|硕大的泥坑]]。 [缩回与替换](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L158-L209)

## 注册与驱动

| 注册／简中名 | 生成、主模拟参数与直接驱动 |
|---|---|
| `tentacle`／触手 | 地表 `BGMarsh` 与洞穴 `SinkholeSwamp` 均可在房间分布中生成。生命 500，基础伤害 34，攻击距离参数 4，周期参数 2 秒。战斗组件按工厂取定的 1.5 至不足 2.5 秒重选周期及留敌回调工作，挂 `SGtentacle`。 [注册](../../../raw/current/scripts/prefabs/tentacle.lua#L138) · [地表沼泽](../../../raw/current/scripts/map/rooms/forest/terrain_marsh.lua#L13-L23) · [洞穴沼泽](../../../raw/current/scripts/map/rooms/cave/swamp.lua#L8-L21) · [装配](../../../raw/current/scripts/prefabs/tentacle.lua#L108-L133) |
| `tentacle_pillar`／大触手 | 洞穴虫洞标记用此注册成对生成并写对端。生命 750，固定障碍物理。战斗受击、生命死亡、玩家远离、实体休眠和传送组件回调直接驱动。传送组件初始停用，地图另安排受虫洞追踪权限限制的隐藏图标。 [注册](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L541-L543) · [洞穴配置](../../../raw/current/scripts/map/locations.lua#L26-L34) · [配对](../../../raw/current/scripts/map/network.lua#L902-L928) · [图标和装配](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L316-L386) · [接线](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L391-L410) |
| `tentacle_pillar_arm`／小触手 | 大触手按落点生成并登记。主模拟不存档，生命 20，基础伤害 5，攻击距离参数 3，周期参数 3 秒。战斗组件按 0.5 至不足 1.5 秒重选周期工作，玩家接近组件送出土、缩回事件，由 `SGtentacle_arm` 执行。 [注册](../../../raw/current/scripts/prefabs/tentacle_arm.lua#L178) · [生成](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L85-L104) · [装配](../../../raw/current/scripts/prefabs/tentacle_arm.lua#L130-L175) |

生命与战斗参数来自[数值表](../../../raw/current/scripts/tuning.lua#L1186-L1199)，重选周期由工厂一次抽取再交组件。[抽取](../../../raw/current/scripts/util.lua#L547-L549) · [周期接入](../../../raw/current/scripts/components/combat.lua#L273-L290) · [触手译名](../../../raw/current/scripts/languages/chinese_s.po#L353130-L353132) · [大、小触手译名](../../../raw/current/scripts/languages/chinese_s.po#L353150-L353157)

## 普通触手的索敌和死亡

- 搜索半径 4，找可见、活着、同时有战斗和生命标记的实体，排除 `prey`、同 Prefab 或 `mummy` 字段为真的对象。鱼人木乃伊会设置 `mummy`。其余候选须正在以本触手为战斗目标，或带 `character`、`monster`、`animal` 至少一项。候选再交给 Combat 重选。专用留敌检查引用、可见、活着和严格小于 6 的水平距离。 [选敌与留敌](../../../raw/current/scripts/prefabs/tentacle.lua#L23-L43) · [鱼人木乃伊标志](../../../raw/current/scripts/prefabs/merm.lua#L1360) · [查找器](../../../raw/current/scripts/simutil.lua#L31-L42) · [距离](../../../raw/current/scripts/entityscript.lua#L1433-L1441) · [战斗重选](../../../raw/current/scripts/components/combat.lua#L248-L271)
- `attacked` 回调有攻击者且已有目标时才参与换敌。挨当前目标一击就刷新记录。若记录对象仍是当前目标且距该次记录不超过 2 秒，保留当前目标。其他情况会尝试设新攻击者，并记录它和当时的时间，即使 `SetTarget` 因目标门禁拒绝。 [受击分支](../../../raw/current/scripts/prefabs/tentacle.lua#L45-L74) · [两秒参数](../../../raw/current/scripts/tuning.lua#L3232) · [目标门禁](../../../raw/current/scripts/components/combat.lua#L471-L480)
- 普通死亡态调用 `DropDeathLoot`。共享表有两份怪物肉、基础 50% 的[[reference/prefabs/tentaclespike|触手尖刺]]和基础 20% 的[[reference/prefabs/tentaclespots#掉落来源|触手皮]]，概率条目分别抽取。有留尸时先存战利品，其余情况直接掉地。 [共享表](../../../raw/current/scripts/prefabs/tentacle.lua#L15-L21) · [死亡态](../../../raw/current/scripts/stategraphs/SGtentacle.lua#L188-L201) · [战利品去向](../../../raw/current/scripts/entityscript.lua#L2189-L2200) · [概率抽取](../../../raw/current/scripts/components/lootdropper.lua#L213-L224)

## 大触手生臂、缩回与清扫

- Combat 的未格挡受击回调在扣血后到达。大触手先对带 Combat 的非玩家攻击者作一次清仇恨的随机判定，柱仍存活才播受击并调生臂。常规围柱三圈，每圈试四个点。点须在有效地面上且远离坑边，并与本次使用的柱位置满足距离平方 `>8`。附近查到柱时改用结果首个柱的位置，此次搜索没有查到柱时保留上次参考位置。 [Combat 回调时序](../../../raw/current/scripts/components/combat.lua#L678-L687) · [受击送达](../../../raw/current/scripts/components/combat.lua#L715-L730) · [生臂触发](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L118-L133) · [落点和参考柱](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L67-L110)
- 每只生成成功的小触手都登进本柱的表。新一轮开始时若计数至少 22，就让距本柱至少 4、且严格 6 范围内没有可见活玩家的在册臂完全退场，置 `spawnLocal` 后结束该轮。下一次通过数量门且有攻击者才把三圈改围攻击者，并清标志。选点时逐只登记，到 25 就停止。小触手死亡或移除也取消登记。 [清扫与记账](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L29-L65) · [下一轮与硬上限](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L67-L105) · [减计数](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L401-L408) · [玩家与柱距离](../../../raw/current/scripts/entityscript.lua#L1439-L1455) · [可见活玩家筛选](../../../raw/current/scripts/simutil.lua#L159-L172)
- 本柱的近／远玩家阈值为 10／30。组件已经记为近时，失去严格 30 范围内的可见活玩家才通知在册小触手普通缩回，仍保持登记。柱休眠会直接移除仍在册的小触手并清 `spawnLocal`。柱死亡改发 `full_retreat`，先注销登记，再让小触手按自身休眠或状态图逻辑退场。 [玩家接近切换](../../../raw/current/scripts/components/playerprox.lua#L44-L60) · [柱端配置](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L363-L366) · [普通缩回](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L112-L116) · [清理](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L29-L47) · [死亡](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L224-L245) · [休眠](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L257-L265)
- 柱死亡时，若没有 `overtaken` 标志，从原柱水平坐标、高度 20 提交掉落，表中有石头和基础 50% 触手尖刺、25% 沼泽地皮、40% 触手皮。休眠时立即以泥坑替换，醒着则等缩回完成或休眠事件。有对端时，替换会把配对交到新坑。自然缩回会请求仍是活柱的对端缩回，作祟也可触发。传送技能调用 `Overtake` 时，只有柱仍活着才设置临时标志并让本柱缩回，跳过本柱掉落与对端缩回请求。若柱已自然死亡、还在等着换坑，调用会保留原死亡分支和已发生的结算。技能优先使用 `Overtake` 返回的新坑，没有返回时保留原出口引用。读档时活柱先清临时标志，对面仍是与本柱互指且非临时的泥坑时补做自然缩回。 [死亡掉落与对端](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L224-L255) · [掉落表](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L20-L26) · [替换和临时缩回](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L158-L220) · [传送技能](../../../raw/current/scripts/actions.lua#L3020-L3036) · [读档和作祟](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L267-L299)
- 泥坑重新生成活柱时调用 `OnEmerge`，柱加 `notarget` 并开无敌，正常播完才撤两项并回待机。露出中若对端触发连锁缩回，或收到 `Overtake`，`DoRetract` 会撤掉露出结束的监听，提前关无敌并调用 `Kill`。该路径跳过 `OnEmergeOver` 中的标签清理，已有的 `notarget` 可留到旧柱移除。通道侧的回生门禁见[[reference/prefabs/tentacle-passages#重新露出|泥坑重新露出]]。 [生成后调用](../../../raw/current/scripts/prefabs/tentacle_pillar_hole.lua#L14-L30) · [露出与中断](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L135-L173) · [对端请求](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L247-L253)

### 中庭世界生成代理

`tentacle_pillar_atrium` 调大触手工厂并把实例名改成 `tentacle_pillar`。两份中庭布局用这个注册写互指传送目标，只有带 `spawn_outer` 的入口在主模拟加载时布置额外外围地皮和实体。成功生成外围物件后，才在落点半径 2.5 内清理旧实体并放置新体。排除 `INLIMBO`、`irreplaceable`、`event_trigger` 和入口布局本身列到的 Prefab。这个布局清理与大触手按登记表清扫小触手各走自己的入口。 [注册和装配](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L512-L543) · [入口属性](../../../raw/current/scripts/map/static_layouts/tentacle_pillar_atrium.lua#L70-L85) · [中庭侧属性](../../../raw/current/scripts/map/static_layouts/rooms/atrium_start/atrium_start.lua#L78-L92) · [保护表](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L422-L441) · [布局落地](../../../raw/current/scripts/prefabs/tentacle_pillar.lua#L443-L508)

## 小触手的近身驱动

- 自己的 `playerprox` 在可见活玩家严格小于 6 时通知出土，已经接近后，范围内没有严格小于 15 的可见活玩家才通知缩回。和柱端要求在册臂缩回共用同一 `Retract` 入口。出土和缩回先改实体 `retracted`，状态图可等当前动画结束才转态。 [玩家门禁](../../../raw/current/scripts/simutil.lua#L64-L81) · [远离门禁](../../../raw/current/scripts/simutil.lua#L159-L172) · [组件](../../../raw/current/scripts/components/playerprox.lua#L44-L60) · [装配](../../../raw/current/scripts/prefabs/tentacle_arm.lua#L146-L150) · [事件和标志](../../../raw/current/scripts/prefabs/tentacle_arm.lua#L33-L65) · [动画收尾](../../../raw/current/scripts/stategraphs/SGtentacle_arm.lua#L94-L124)
- 攻击候选半径 3，要有战斗和生命标记、可见、未死，且是角色、怪物或动物，排除大触手、小触手、`prey` 和 `INLIMBO`。留敌回调检查有效、存活和严格小于 5。主模拟工厂没有给小触手装战利品组件，死亡动画也不提交怪物肉。 [选敌](../../../raw/current/scripts/prefabs/tentacle_arm.lua#L16-L31) · [留敌](../../../raw/current/scripts/prefabs/tentacle_arm.lua#L68-L74) · [数值](../../../raw/current/scripts/tuning.lua#L1195-L1199) · [组件范围](../../../raw/current/scripts/prefabs/tentacle_arm.lua#L130-L175) · [死亡态](../../../raw/current/scripts/stategraphs/SGtentacle_arm.lua#L190-L203)

| 其他直接机制 | 宿主接入 |
|---|---|
| 冻结、理智和酸灌注 | 普通、小触手都用大型可冻结生物 helper 和负的中档理智光环，均有 `inspectable`。酸灌注 FX 档位 1，倍率组分别为 `BERSERKER` 和 `WEAKER`。 [普通](../../../raw/current/scripts/prefabs/tentacle.lua#L118-L129) · [小触手](../../../raw/current/scripts/prefabs/tentacle_arm.lua#L144-L159) · [冻结 helper](../../../raw/current/scripts/standardcomponents.lua#L361-L368) |
| 小触手作祟与受击 | 作祟判中且仍活着时请求 `Kill`。受未格挡攻击后，对带 Combat 的非玩家攻击者可清它的目标。 [回调](../../../raw/current/scripts/prefabs/tentacle_arm.lua#L76-L93) · [挂载](../../../raw/current/scripts/prefabs/tentacle_arm.lua#L135-L161) |

## 验证记录

- Steam build 26474873 静态核对三种工厂及中庭代理、搜敌与受击触发、近远阈值、清扫、退场和通道替换入口。未运行游戏或采样随机落点，坑内通行及再生计时见泥坑页。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
