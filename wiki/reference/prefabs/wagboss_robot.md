---
title: "战争瓦器人（wagboss_robot）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查竞技场初次生成与底座重造、三级幻灵捕获机入槽、失控与生命阶段，以及瓦器人死亡第 159 帧结算掉落并向天体后裔移交场地。"
aliases: ["wagboss_robot", "战争瓦器人", "未公开构造体", "启迪战争瓦器人", "W.A.R.B.O.T.", "战争瓦器人怎么启动", "战争瓦器人血量阶段", "战争瓦器人掉落", "战争瓦器人天体后裔交接"]
tags: [prefab, creature, state-machine, loot, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wagboss_robot.lua", "prefabs/wagboss_robot_constructionsite.lua", "prefabs/wagboss_missile.lua", "prefabs/wagboss_beam.lua", "prefabs/wagboss_robot_leg.lua", "prefabs/wagdrone_common.lua", "brains/wagstaff_npcbrain.lua", "stategraphs/SGwagboss_robot.lua", "stategraphs/SGalterguardian_phase4_lunarrift.lua", "components/wagpunk_arena_manager.lua", "components/wagboss_tracker.lua", "components/health.lua", "components/healthtrigger.lua", "components/dpstracker.lua", "components/lootdropper.lua", "components/combat.lua", "entityreplica.lua", "entityscript.lua", "prefablist.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 战争瓦器人（wagboss_robot）

## 快速判断

- 瓦器人是竞技场机械首领，同一实体可休眠待启动、友好行走或进入敌对战斗。初次路线由场地管理器直接放置，永久击败后的回合由[[reference/prefabs/wagboss-constructionsite|底座]]建出。[场地分流](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1133-L1146) [配置切换](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1212-L1254)
- 查怎么启动，先看[生成、充能与开战](#生成充能与开战)。查血量解锁及火力随 DPS 的变化，见[生命阶段与威胁等级](#生命阶段与威胁等级)。具体出招和判定帧见 [[reference/stategraphs/SGwagboss_robot|状态图]]，远距试攻与复位决策见 [[reference/mechanisms/ai/wagboss_robotbrain|行为树]]。
- 死亡进态即生成[[reference/prefabs/alterguardian_phase1#天体后裔的交接战斗档位与结算|天体后裔]]，到瓦器人自己的第 159 帧才处理本体掉落、抛腿和场地接管。永久进度另由后裔剧情事件更新。[生成](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1984-L2001) [接管](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L2025-L2057) [永久记录](../../../raw/current/scripts/components/wagboss_tracker.lua#L5-L29)
- 场地接入及玩法组件在主模拟组装。造型、音乐和镜头接收各自的同步状态，切换战斗要走阶段配置，玩家交付笼子的入口是停机阶段的收件逻辑。[构造分界](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1622-L1682) [收件门禁](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L764-L772)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 形态与证据 |
|---|---|---|
| `wagboss_robot` | 字面 `Prefab("wagboss_robot", fn, assets, prefabs)`。`fn` 先建 Transform、AnimState、DynamicShadow、SoundEmitter、Network，以 `wagboss_robot` 为 bank／build、播 `concealed_idle`、设障碍物理；主模拟装 [[reference/stategraphs/SGwagboss_robot|SGwagboss_robot]]，初态 `off`。 | 「战争瓦器人」是基础名称。显示回调先查 `concealed_idle`，命中显示「未公开构造体」；否则有 `hostile` 标签时显示「启迪战争瓦器人」。检查语句另在 `inspectable` 设置对应覆盖键。三种显示共用该注册。[加载名单](../../../raw/current/scripts/prefablist.lua#L1373) [注册](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1728-L1739) [外壳](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1589-L1620) [初态](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L2279) [名称路径](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1537-L1548) [默认取名](../../../raw/current/scripts/entityscript.lua#L687-L692) [基础译名](../../../raw/current/scripts/languages/chinese_s.po#L354190-L354192) [条件译名](../../../raw/current/scripts/languages/chinese_s.po#L354215-L354222) |

### 生成、充能与开战

1. **首次放置。** 管理器进 `CONSTRUCT` 后，若世界未记永久击败，经 `TryToSpawnArenaEntities` 在竞技场中心的配置点生成并跟踪瓦器人。该方法先查在册同名实体，生成后才过落点检查，失败会移除。若世界已记永久击败，场地改放底座部署指示点。玩家按[[reference/prefabs/wagboss-constructionsite|底座流程]]部署、投料，合体动画队列结束后由 `ReplacePrefab` 换成瓦器人，通知管理器跟踪新实体并按需摆幻灵捕获机指示点。[中心配置](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L153-L158) [选点与生成](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L514-L537) [分流](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1133-L1146) [底座替换](../../../raw/current/scripts/prefabs/wagboss_robot_constructionsite.lua#L13-L42) [接手跟踪](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1862-L1867)
2. **三级装载态入槽。** `SocketCage()` 置 `socketed`、更新玻璃并即时发 `reveal`。首次路线中，前置指示点都清空后，未入槽的机体使管理器尝试召唤天体仇灵；瓦格斯塔夫可将捕获所得的[[reference/prefabs/gestalt-cage#捕获使用与部署|三级装载幻灵捕获机]]送入，机体仍隐藏时先请求揭示。永久击败后，未入槽的机体在 `off` 显形并挂 `trader`，只接受 `gestalt_cage_filled3`，成功后填槽、撤掉收件组件、删除物品，再通知施工检查。施工完成仍要求前置指示点清空及在册机体已入槽。[入槽](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1256-L1282) [施工检查](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L810-L835) [NPC 交付](../../../raw/current/scripts/brains/wagstaff_npcbrain.lua#L145-L158) [停机关联](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L764-L792) [玩家交付](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1551-L1582)
3. **拉杆开战。** 管理器从 `LEVER` 进 `BOSS`，布置屏障后向在册机体发 `activate`。玻璃完好先进入友好配置，行为树随后在等待条件满足时请求失控。玻璃已破的重启走直接敌对配置；具体激活和失控帧见[[reference/stategraphs/SGwagboss_robot#启动失控与复位|状态图]]。[状态转换](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1153-L1159) [布场激活](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1211-L1236) [激活分支](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L814-L835)

### 生命阶段与威胁等级

敌对配置挂 `health`（22500）、`combat`（攻击距离 3、无武器基础伤害 200、玩家普通伤害倍率 0.75）和 `planardamage`（基础位面伤害 30）。下表表示从满血向下跨线时由 `healthtrigger` 应用的技能组合。一次下降跨过多条线会从高到低执行。治疗向上跨线同样会执行触及阈值的回调，按从低到高处理。应用阶段只设置后续出招资格，实际选择见[[reference/stategraphs/SGwagboss_robot#选招与判定帧|状态图]]。[战斗配置](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1126-L1164) [基础调值](../../../raw/current/scripts/tuning.lua#L8713-L8722) [普通与位面伤害](../../../raw/current/scripts/components/combat.lua#L938-L963) [组件双向跨线](../../../raw/current/scripts/components/healthtrigger.lua#L25-L38)

| 向下跨过的生命门槛 | 开放的额外招式 |
|---|---|
| 满血初始 | 额外招式关闭。[初始档](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L949-L961) |
| 95% | 踢击连段、跃击。[95%](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L963-L971) |
| 75% | 导弹、可连续发射。[75%](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L974-L983) |
| 65% | 接管无人机。[65%](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L986-L994) |
| 60% | 踢击连段、跃击、接管无人机。[60%](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L997-L1005) |
| 40% | 导弹、可连续发射、接管无人机、轨道打击。[40%](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1008-L1017) |
| 30% | 踢击连段、跃击、接管无人机、轨道打击。[30%](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1020-L1028) |
| 25% | 踢击连段、跃击、单波导弹、接管无人机、轨道打击。[25%](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1031-L1039) |

- **齐射可提前结束。** 一波发射找不到合格热目标，仍按备用落点发射。重锁任务若找到候选可清除当前无目标标记。到续射时点仍可齐射且保留该标记时，导弹间歇调用 `SkipBarragePhase` 并进入收尾。该函数只在当前生命比例小于或等于某个齐射档的阈值时应用下一档，由低阈值往高阈值找，生命比例本身不变。例如从 74% 回到 80% 时，向上跨过 75% 会设置齐射资格，但 80% 高于两个齐射档的阈值，因此满足无目标门时只收尾。[置失败标记](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1638-L1664) [重锁清标记](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L200-L211) [间歇判定](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1712-L1745) [跳档](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1077-L1088) [向上跨线](../../../raw/current/scripts/components/healthtrigger.lua#L25-L38)
- **威胁等级另算。** `dpstracker` 从生命变化时采样，取最多两秒窗口内首末样本的生命差除以时间差。瓦器人把 DPS 的 150–375 线性映到 1–4 后向下取整，带 `missiles_target_fail` 再加一，并限在 1–4。等于当前档的更新也刷新计时；升档直接应用，降档每 30 秒退一级。四档普通攻击间隔为 3.5／3／2.5／2 秒，连续导弹的等候参数为 1.5／0.75／0／0 秒，后者仍要经过发射和接续动画。[DPS 计算](../../../raw/current/scripts/components/dpstracker.lua#L72-L92) [威胁算法](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1043-L1075) [间隔常量](../../../raw/current/scripts/tuning.lua#L8716-L8736)

### 脱战、复位与读档

- 新目标触发接战，重排跃击计时，导弹／轨道打击的计时不存在时才补各自的一半最短冷却。丢目标后排 3 秒脱战；真正脱战时清踢击连段、跃击和无人机计时。场内且屏障升起时从场内可见活玩家维护目标组，场外分支用 24 单位搜玩家；保留目标先过 `CanTarget`，再查屏障内外或 24 单位门限。[目标组](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L300-L342) [保留目标](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L398-L409) [计时](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L428-L479) [距离值](../../../raw/current/scripts/tuning.lua#L8738-L8740)
- 场地最后一名存活玩家从在场计数扣除时可发 `doreset`，若玩家都断线且当前无人则排 300 秒宽限。已启动且仍在场内时，清醒机体标记复位，加 `notarget` 并暂改碰撞／寻路，由敌对行为树回中；休眠机体可直接回中进 `off`。等待复位时进入休眠会排 6 秒离屏复位。停机会撤掉战斗组件，重新进入敌对配置时重新挂 `health` 并设满血。[场地回调](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1285-L1309) [宽限调值](../../../raw/current/scripts/tuning.lua#L8765) [复位与休眠](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L488-L570) [满血初始化](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1126-L1134) [停机配置](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1177-L1228)
- 读档先应用形态再读组件数据。`hostile` 档由 `off → idle` 的退出回调装回战斗组件；友好档即时补发 `activate`。Prefab `OnLoad` 按读回的生命比例选择档位并清部分战斗计时，齐射临时跳档和动画进度没有独立存档字段。死亡演出第 159 帧前，机体仍可存档，后裔尚不可存档。读档时战斗组件初始为满血，生命值从正数载到零会重新触发死亡。[机体存读](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1300-L1352) [off 退出](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L802-L810) [先后顺序](../../../raw/current/scripts/entityscript.lua#L1996-L2021) [生命存读](../../../raw/current/scripts/components/health.lua#L164-L187) [死亡触发](../../../raw/current/scripts/components/health.lua#L577-L592) [死亡交接](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1984-L2001)

## 关联机制导航

| 对象 | 接入与边界 | Wiki／源码入口 |
|---|---|---|
| `inspectable`、`lootdropper`、`teleportedoverride` | 主模拟常驻。检查语句按形态覆盖，掉落由死亡帧调用。传送覆盖在机体当前位于竞技场内时返回原坐标。 | [[reference/components/inspectable]]、[[reference/components/lootdropper]]、[[reference/components/teleportedoverride]] [常驻挂载](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1681-L1695) [传送覆盖回调](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L574-L579) |
| `trader`、`locomotor`、SG／Brain | 收件组件在合格停机时挂载，收件成功或退出 `off` 时移除。友好和敌对配置均挂移动组件，步速 2；切换时重设 Brain，主模拟共用同一 SG。 | [[reference/components/trader]]、[[reference/components/locomotor]]、[[reference/stategraphs/SGwagboss_robot]]、[[reference/mechanisms/ai/wagboss_robotbrain]] [收件挂撤](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1559-L1583) [状态撤收件](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L802-L810) [移动及配置](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1114-L1124) [Brain 安装](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1212-L1254) [步速](../../../raw/current/scripts/tuning.lua#L8714) |
| `health`、`combat`、`healthtrigger`、`dpstracker`、`planarentity`、`planardamage`、`explosiveresist` | 主模拟敌对时挂载，停机关战斗时撤掉。血量跨线和 DPS 采样分别提供选招档与冷却档。 | [[reference/components/health]]、[[reference/components/combat]]、[[reference/components/healthtrigger]]、[[reference/components/dpstracker]]、[[reference/components/explosiveresist]] [挂载](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1126-L1157) [拆除](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1199-L1208) |
| `timer`、`grouptargeter`、`commander`、`epicscare` | 敌对时挂载，分别用于招式冷却、玩家目标组、控制站内外无人机和导弹发射时驱散。前三个随关战斗撤掉，拆除清单未移除 `epicscare`。 | [[reference/components/timer]]、[[reference/components/grouptargeter]]、[[reference/components/commander]]、[[reference/components/epicscare]] [挂载](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1159-L1169) [关闭](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1177-L1209) [导弹驱散](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1670-L1677) |
| Replica、同步和资源 | 主模拟预复制 `health` 与 `combat`。pristine 前挂 `colouraddersync`、`updatelooper`，非专服建本地跟随齿轮。非主模拟监听障碍、踩踏、后背、冠焰、音乐及镜头的 dirty 事件。停机障碍半径 3.5，展开站立物理半径 0.25。战斗主体用 `wagboss_robot`，后裔交接动画使用 `wagboss_lunar`。 | [[reference/components/colouraddersync]]、[[reference/components/updatelooper]] [实际 Replica 表](../../../raw/current/scripts/entityreplica.lua#L5-L18) [构造与同步](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1618-L1679) [物理半径](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1365-L1366) [切换与寻路墙](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1406-L1443) [演出资源消费](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1984-L1993) |
| `wagdrone_flying`、`wagdrone_rolling` | `HackDrones` 在 40 单位内收合格无人机，场内以场心搜索并筛回场内。入队后用已有耐久比例设相应生命，再统一发 `activate`。在册数量控制环绕更新。普通停机关战斗时向在册无人机发 `deactivate`。死亡释放另会转成一锤可拆的残骸，已有 `workable` 的实体保留其状态。 | [[reference/prefabs/wagdrone]] [在册更新](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L236-L241) [搜索接管](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L243-L265) [释放](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L267-L296) [关战斗](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L1190-L1197) [残骸落地状态门](../../../raw/current/scripts/prefabs/wagdrone_common.lua#L152-L169) |
| `wagboss_missile`、`wagboss_beam_fx`、`wagboss_robot_leg` | 导弹自行结算爆炸（基础 75 普通、10 位面），光束自行处理首击（基础 50 位面）、后续月灼及辉煌生物回复。腿正常落地后挂超新星遮挡组件并跟踪后裔的移除。导弹回收自己的落点标记，光束自管结束。 | [[reference/prefabs/wagboss-combat-parts]]、[[reference/prefabs/wagboss_beam_fx]] [导弹数值接入](../../../raw/current/scripts/prefabs/wagboss_missile.lua#L671-L676) [导弹退场](../../../raw/current/scripts/prefabs/wagboss_missile.lua#L688-L696) [移除落点标记](../../../raw/current/scripts/prefabs/wagboss_missile.lua#L482-L486) [光束数值接入](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L472-L477) [光束结算](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L205-L260) [光束退场](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L393-L406) [调值](../../../raw/current/scripts/tuning.lua#L8724-L8729) [机械腿落地](../../../raw/current/scripts/prefabs/wagboss_robot_leg.lua#L43-L68) |
| `alterguardian_phase4_lunarrift` | 瓦器人死亡触发的竞技场后继首领，后裔的超新星与结算条件见其既有页面。天体仇灵是开战前的捕获对象，按施工链唤出。 | [[reference/prefabs/alterguardian_phase1#天体后裔的交接战斗档位与结算|天体后裔]] [后裔生成](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1984-L2001) [前置召唤分支](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L810-L835) |

## 死亡掉落与后续首领

- `death` 先生成后裔，第 15 帧撤下已入队无人机，第 159 帧再处理附近仍符合条件的未入队无人机。第 159 帧调用本体 `DropLoot`，并另生成三条机械腿追踪后裔。场地管理器此时才换追踪目标，后裔在该帧开放存档、点击和物理。瓦器人于第 220 帧开始消蚀退场。[无人机第一遍](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L2008-L2016) [掉落、抛腿与开放后裔](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L2026-L2059) [退出与清理](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L2079-L2097)
- 本体掉落表固定一份[[reference/prefabs/wagpunk-bits|废料]]和一张 `chesspiece_wagboss_robot_sketch`。另有齿轮、电子元件及一份额外废料，各为独立基础 0.5 条目，实际由 `lootdropper:GetChance` 考虑有效击杀来源的幸运修正。冬季盛宴启用时另有两个基础树饰及 `winter_ornament_boss_warbot`。[本体表](../../../raw/current/scripts/prefabs/wagboss_robot.lua#L25-L32) [概率修正](../../../raw/current/scripts/components/lootdropper.lua#L163-L184) [按条抽取](../../../raw/current/scripts/components/lootdropper.lua#L213-L227) [节日追加](../../../raw/current/scripts/components/lootdropper.lua#L447-L456) [节日表](../../../raw/current/scripts/tuning.lua#L3634)
- 机器人死亡仅推进宿主交接。后裔自爆第 23 帧按地点发场地结束事件，按状态里的瓦格斯塔夫引用发永久击败事件。管理器与世界记录组件各消费一条；剧情和回合结算的例外见[[reference/prefabs/alterguardian_phase1#天体后裔的交接战斗档位与结算|后裔结算]]。[后裔帧事件](../../../raw/current/scripts/stategraphs/SGalterguardian_phase4_lunarrift.lua#L1654-L1683) [场地消费](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1856-L1867) [永久记录](../../../raw/current/scripts/components/wagboss_tracker.lua#L5-L29)

## 常见陷阱与限制

- **改攻击先找消费者。** 机体的 `WAGBOSS_ROBOT_DAMAGE` 与 `WAGBOSS_ROBOT_PLANAR_DAMAGE` 在近身招式恢复为基础值。导弹和光束各有独立 `combat` 与位面组件；光束的死亡公告名字会改写为瓦器人。改机体伤害无法调这两个派生物的数值。[恢复配置](../../../raw/current/scripts/stategraphs/SGwagboss_robot.lua#L1115-L1130) [导弹工厂](../../../raw/current/scripts/prefabs/wagboss_missile.lua#L671-L676) [光束公告](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L449) [光束工厂](../../../raw/current/scripts/prefabs/wagboss_beam.lua#L472-L477)

## 验证记录

- 2026-11-22 源码审阅（Steam build 26474873）。核对注册、三种实显、场地与底座生成、启停与读档、生命／威胁档位、部件关系和死亡移交。
- 未覆盖本地特效资源文件、全部掉落的幸运公式、无人机各自的完整状态图及管理器前置任务全流程。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/giants-and-bosses-index|巨兽与 Boss]]。
