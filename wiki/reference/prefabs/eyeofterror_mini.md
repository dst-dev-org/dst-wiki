---
title: "可疑窥视者（eyeofterror_mini）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查恐怖之蛋与落蛋弹体的生成、落地、孵化继承，以及可疑窥视者的点名追击、队伍注销与掉落。"
aliases: ["eyeofterror_mini", "eyeofterror_mini_grounded", "eyeofterror_mini_projectile", "可疑窥视者", "恐怖之蛋", "恐怖之眼随从", "恐怖之眼小眼球", "恐怖之蛋孵化", "小眼球掉落"]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/eyeofterror_mini.lua", "prefabs/eyeofterror_mini_projectile.lua", "prefablist.lua", "prefabs/eyeofterror.lua", "prefabs/terrarium.lua", "prefabs/corpses_defs.lua", "stategraphs/SGeyeofterror.lua", "stategraphs/SGeyeofterror_mini.lua", "brains/eyeofterrorbrain.lua", "components/commander.lua", "components/complexprojectile.lua", "components/combat.lua", "components/health.lua", "componentutil.lua", "entityscript.lua", "mainfunctions.lua", "simutil.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 可疑窥视者（eyeofterror_mini）

## 快速判断

`eyeofterror_mini` 是恐怖之蛋孵出的可疑窥视者。生命 200、基础伤害 20，尝试攻击／命中距离参数 3／2.25、攻击周期 3 秒、步速 4。主模拟装配[[reference/stategraphs/SGeyeofterror_mini|状态图]]与[[reference/mechanisms/ai/eyeofterror_minibrain|行为树]]，带飞行、敌对和 `eyeofterror` 标签，吃肉及恐怖食物。[[reference/prefabs/terrarium|盒中泰拉]]决定宿主召唤，[[reference/prefabs/eyeofterror_arrive_fx|降临传送门]]是宿主入场表现。 [注册](../../../raw/current/scripts/prefabs/eyeofterror_mini.lua#L178) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L345264-L345272) · [公共标签](../../../raw/current/scripts/prefabs/eyeofterror_mini.lua#L94-L111) · [主模拟装配](../../../raw/current/scripts/prefabs/eyeofterror_mini.lua#L119-L173) · [参数](../../../raw/current/scripts/tuning.lua#L6419-L6424) · [宿主召唤](../../../raw/current/scripts/prefabs/terrarium.lua#L327-L333) · [宿主入场 FX](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L810-L821)

## 落蛋、孵化与换实体

| 注册名 | 构造与职责 |
|---|---|
| `eyeofterror_mini_grounded`（恐怖之蛋） | `groundfn` 创建可漂浮的蛋，主模拟接检查、生命、战斗与孵化。生命与幼体共用 `EYEOFTERROR_MINI_HEALTH`。简中取 `STRINGS.NAMES.EYEOFTERROR_MINI_GROUNDED`。[注册](../../../raw/current/scripts/prefabs/eyeofterror_mini_projectile.lua#L188) · [构造](../../../raw/current/scripts/prefabs/eyeofterror_mini_projectile.lua#L139-L184) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L345270-L345272) |
| `eyeofterror_mini_projectile`（落蛋弹体） | `fn` 构造不可点选的联网弹体，物理碰撞掩码只含 `GROUND`。主模拟接 `complexprojectile`，竖直加速度为 −35、计算初始弹道用速度参数 15，`Launch` 有发射者时再加 4.9 的竖直起始偏移。简中精确 `STRINGS.NAMES.EYEOFTERROR_MINI_PROJECTILE` 无条目。[登记](../../../raw/current/scripts/prefablist.lua#L407) · [注册](../../../raw/current/scripts/prefabs/eyeofterror_mini_projectile.lua#L187) · [构造与参数](../../../raw/current/scripts/prefabs/eyeofterror_mini_projectile.lua#L42-L95) · [发射](../../../raw/current/scripts/components/complexprojectile.lua#L134-L159) |

- 宿主脑在无 `spawneyes_cd` 且队伍数量不足时请求产蛋。普通形态在产蛋态第 21 帧在宿主当前坐标造 `eyeofterror_mini_grounded`，发落地信号并登记。变形后每次进入吐蛋循环，先把 `eyeofterror_mini_projectile` 放在宿主当时的 `y + 1.5` 处，抛向点按随机朝向和「弹体物理半径加 5」确定。以宿主为发射者调用 `Launch` 时再加 4.9 的竖直偏移，弹体因此从宿主当时的 `y + 6.4` 起飞，发射后登记进队伍。弹道竖直速度小于 0 且世界坐标 `y ≤ 0.05` 时触发落地，在弹体当时的位置直接换成可浮的地面蛋，不再检查陆地或平台。还有宿主引用时再替新蛋登记，随后移除原弹体。吐蛋循环结束重查总在册数和剩余次数。 [候选门](../../../raw/current/scripts/brains/eyeofterrorbrain.lua#L21-L28) · [形态分流](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L42-L49) · [普通产蛋](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L496-L527) · [抛出和计数](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L603-L639) · [发射偏移](../../../raw/current/scripts/prefabs/eyeofterror_mini_projectile.lua#L88-L92) · [叠加偏移](../../../raw/current/scripts/components/complexprojectile.lua#L134-L159) · [落地触发](../../../raw/current/scripts/components/complexprojectile.lua#L191-L211) · [落地换蛋](../../../raw/current/scripts/prefabs/eyeofterror_mini_projectile.lua#L18-L39) · [地面蛋浮力](../../../raw/current/scripts/prefabs/eyeofterror_mini_projectile.lua#L147-L153)
- 地面恐怖之蛋创建时排 15 秒，死时取消任务。孵化先在原位造幼体并切 `appear`、发落地信号，再把蛋**当前的生命值**赋给它，最后移除蛋。蛋有 `_commander` 时先尝试给幼体登记，再建议宿主当前敌人，空时找严格近于 20 的最近可见活玩家。没有宿主引用时仍可孵出，跳过登记和这次目标建议。孵化建议不会写入幼体的专注字段。 [地面蛋的建立和计时](../../../raw/current/scripts/prefabs/eyeofterror_mini_projectile.lua#L139-L182) · [死亡取消](../../../raw/current/scripts/prefabs/eyeofterror_mini_projectile.lua#L109-L117) · [孵化和转交](../../../raw/current/scripts/prefabs/eyeofterror_mini_projectile.lua#L119-L137) · [生命赋值](../../../raw/current/scripts/components/health.lua#L500-L502) · [玩家选择](../../../raw/current/scripts/simutil.lua#L64-L90) · [建议条件](../../../raw/current/scripts/components/combat.lua#L232-L238)
- 蛋和弹体都设 `persists = false`。普通世界存档不会恢复这两种实体、在途弹道或孵化倒计时。[弹体](../../../raw/current/scripts/prefabs/eyeofterror_mini_projectile.lua#L75-L95) · [地面蛋](../../../raw/current/scripts/prefabs/eyeofterror_mini_projectile.lua#L159-L182) · [世界存档筛选](../../../raw/current/scripts/mainfunctions.lua#L1113-L1120)

## 司令名册、点名与普通索敌

- 司令队伍统计投射物、地面蛋和幼体的在册对象。死亡或移除立即注销；宿主醒着且有在册对象才会开启 3 秒的周期检查，宿主模拟休眠回调会停掉任务。已排的检查本身只看各成员，距宿主不小于 40 或自身已模拟休眠就注销。注销只撤名册并发 `lostcommander`。蛋和弹体缓存宿主只靠 `gotcommander` 写入、宿主 `onremove` 清除，因此只超距注销时仍可能用旧宿主给下一形态重新登记。幼体没有按自身休眠直接删除的回调。 [宿主范围](../../../raw/current/scripts/prefabs/eyeofterror.lua#L297) · [装配](../../../raw/current/scripts/prefabs/eyeofterror.lua#L408-L409) · [追踪周期](../../../raw/current/scripts/components/commander.lua#L1-L12) · [名册退场](../../../raw/current/scripts/components/commander.lua#L101-L164) · [蛋的缓存](../../../raw/current/scripts/prefabs/eyeofterror_mini_projectile.lua#L18-L39) · [距离定义](../../../raw/current/scripts/entityscript.lua#L1439-L1441) · [幼体休眠](../../../raw/current/scripts/prefabs/eyeofterror_mini.lua#L29-L33)
- 宿主点名态第 7 帧唤醒或解冻在册成员，第 10 帧有当前目标才给支持 `FocusTarget` 的成员点名。幼体保存专注对象、加 `notaunt` 并尝试 `SetTarget`。专注对象失效、已死或成玩家鬼魂才由检查清掉。重选间隔为 2 秒，有有效专注对象就优先返回它，与当前敌人不同时请求强换。当前敌人就是专注对象时，专用留敌回调可绕过普通近距和 `CanTarget` 部分，外层战斗组件的有效、在场、可受攻击检查仍适用。 [点名帧](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L716-L734) · [唤醒队伍](../../../raw/current/scripts/components/commander.lua#L84-L93) · [点名与清理](../../../raw/current/scripts/prefabs/eyeofterror_mini.lua#L22-L48) · [重选和留敌](../../../raw/current/scripts/prefabs/eyeofterror_mini.lua#L50-L75) · [重选挂接](../../../raw/current/scripts/prefabs/eyeofterror_mini.lua#L131-L139) · [战斗外层](../../../raw/current/scripts/components/combat.lua#L248-L271) · [留敌外层](../../../raw/current/scripts/components/combat.lua#L309-L343)
- 无专注对象时在 12 内找有战斗、生命标签并能成为目标的对象，排除同类标签、玩家鬼魂、墙等。被攻击时只有没专注对象且攻击者无 `eyeofterror` 标签才尝试换敌。普通留敌另要求 `CanTarget` 及距自己严格小于 30。宿主受击的分享分支走队伍的 `SuggestTarget`，与点名设置字段的路径各自执行。 [普通索留与受击](../../../raw/current/scripts/prefabs/eyeofterror_mini.lua#L50-L82) · [距离定义](../../../raw/current/scripts/entityscript.lua#L1439-L1441) · [宿主受击分享](../../../raw/current/scripts/prefabs/eyeofterror.lua#L154-L170) · [队伍分享](../../../raw/current/scripts/components/commander.lua#L59-L65)

## 死亡和战利品

- 活体工厂挂掉落组件但没配置专用战利品表。死亡态走通用掉物或存尸，符合成尸条件时可转 `eyeofterror_minicorpse`。[[reference/prefabs/milkywhites#获得途径|乳白物]]的专用掉落表挂在恐怖之眼首领一侧。 [幼体掉落组件](../../../raw/current/scripts/prefabs/eyeofterror_mini.lua#L124-L139) · [死亡入口](../../../raw/current/scripts/stategraphs/SGeyeofterror_mini.lua#L97-L117) · [通用掉物和存尸](../../../raw/current/scripts/entityscript.lua#L2189-L2200) · [成尸门](../../../raw/current/scripts/componentutil.lua#L1546-L1561) · [尸体配置](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1210-L1220) · [首领掉表](../../../raw/current/scripts/prefabs/eyeofterror.lua#L461-L474)

## 验证记录

- Steam build 26797476 静态核对落蛋与弹体注册、换体、名册及保存门禁。26474873 的幼体索留敌、点名及死亡审阅按同一 Lua 源码和相同简中引文沿用。
- 未展开整个首领战、双子战或成尸保存策略。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/boss-minions-index|首领随从与召唤部件]]。
