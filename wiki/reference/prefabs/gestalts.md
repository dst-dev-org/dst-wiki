---
title: "虚影、大虚影与敌意虚影"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查虚影的生成、捕获与附身，敌意虚影的播种和掉落，以及天体英雄、启迪之冠和敌意虚影的投射、命中与退场。"
aliases: [gestalt, gestalt_guard, gestalt_guard_evolved, alterguardianhat_projectile, gestalt_alterguardian_projectile, gestalt_evolved_planting_visual_projectile, largeguard_alterguardian_projectile, smallguard_alterguardian_projectile, gestalt_guard_projectile, 虚影, 大虚影, 虚影守卫, 敌意虚影, 启迪之冠怎么召敌意虚影, 敌意虚影掉什么]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/gestalt.lua, prefabs/gestalt_guard.lua, prefabs/gestalt_guard_evolved.lua, prefabs/alterguardian_phase3trap.lua, prefabs/gestalt_cage.lua, prefabs/hats.lua, components/brightmarespawner.lua, components/grottowarmanager.lua, components/gestaltcage.lua, components/petleash.lua, components/combat.lua, components/lootdropper.lua, componentutil.lua, prefabs/player_common.lua, languages/chinese_s.po, tuning.lua, prefablist.lua, prefabs/gestalt_alterguardian_projectile.lua, prefabs/alterguardian_phase1.lua, stategraphs/SGalterguardian_phase2.lua, stategraphs/SGalterguardian_phase3.lua, stategraphs/SGgestalt_guard_evolved.lua, brains/gestalt_guard_evolvedbrain.lua, components/projectile.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 虚影、大虚影与敌意虚影

## 快速判断

| 活体注册 | 简中名称 | 主入口与用途 |
|---|---|---|
| `gestalt` | 虚影 | 月狂生成，空笼捕获后变为一级满笼。 |
| `gestalt_guard` | 大虚影 | 月亮洞窟交战管理器生成，可捕获为二级满笼。 |
| `gestalt_guard_evolved` | 敌意虚影 | 启迪之冠用注能月亮碎片生成的跟随者，未装捕获组件。 |

三者的攻击与退场查[[reference/stategraphs/SGgestalts|虚影状态图]]，行为优先级查[[reference/mechanisms/ai/gestalt-brains|虚影行为树]]。虚影与大虚影共用状态图，攻击后消散的 `mutate` 仅演动画，敌意虚影由冠的另一条生成链创建。[简中键](../../../raw/current/scripts/languages/chinese_s.po#L345920-L345942) [虚影装载](../../../raw/current/scripts/prefabs/gestalt.lua#L196-L212) [大虚影装载](../../../raw/current/scripts/prefabs/gestalt_guard.lua#L240-L279) [敌意虚影装载](../../../raw/current/scripts/prefabs/gestalt_guard_evolved.lua#L414-L478)

要查召唤攻势、冠的追加攻击、敌意虚影的弹片或播种飞影，见[虚影投射物](#虚影投射物)。遗体放出的可捕获个体见[[reference/prefabs/corpses#遗体附身虚影|遗体附身虚影]]。[投射工厂](../../../raw/current/scripts/prefabs/gestalt_alterguardian_projectile.lua#L473-L477) · [弹片注册](../../../raw/current/scripts/prefabs/gestalt_guard_evolved.lua#L561-L562)

## 虚影和大虚影

- **虚影**：月狂生成器排除查理的战斗场地，轮询处于月狂模式且月狂量至少为 25% 的可见活玩家。月狂按 `≤50%`、`≤80%`、更高三档选数据；在玩家周围 30 内，`brightmare` 计数少于各档上限 2、3、4 时才有基础刷出概率，抽签计入玩家运气，战争瓦器人被击败后基础概率翻倍。在目标周围约 14 距离找落点，位点附近 6 范围排除已有虚影、玩家和玩家鬼魂。天体英雄激光触发的陷阱另可直接生虚影，先赋无目标的第 3 档并禁止迁移，15 秒后走死亡；虚影原有目标更新仍会运行。[月狂生成器](../../../raw/current/scripts/components/brightmarespawner.lua#L33-L129) [瓦器人译名](../../../raw/current/scripts/languages/chinese_s.po#L354190-L354192) [翻倍常数](../../../raw/current/scripts/tuning.lua#L8788) [生成档位](../../../raw/current/scripts/tuning.lua#L3962-L4000) [陷阱创建](../../../raw/current/scripts/prefabs/alterguardian_phase3trap.lua#L236-L247) [激光事件](../../../raw/current/scripts/prefabs/alterguardian_phase3trap.lua#L315-L325) [刷新目标](../../../raw/current/scripts/prefabs/gestalt.lua#L171-L184)
- 虚影约每 0.1 秒重取跟踪玩家和档位；战斗重选则只考虑当前跟踪玩家，要求距离严格小于 6、无对应睡眠标签、攻击未冷却且无虚影保护。保护来自装备的 `gestaltprotection` 或相应月树花效果；高速扑击打开命中窗后，会另扫附近玩家。虚影天生不存档，出生后 30 秒只获得迁移时可退场的资格。[0.1 秒任务](../../../raw/current/scripts/prefabs/gestalt.lua#L184) [跟踪与选敌](../../../raw/current/scripts/prefabs/gestalt.lua#L41-L105) [攻击配置](../../../raw/current/scripts/prefabs/gestalt.lua#L178-L212) [保护检测](../../../raw/current/scripts/componentutil.lua#L1996-L2000)
- **大虚影**：洞窟交战开始且 `lunacyarea` 名册非空时，管理器每 1.57 秒按名册玩家周围的 `shadow` 与 `brightmare_guard` 计数计算概率。先抽梦魇，未走梦魇分支时再抽大虚影；落点须可走、不近洞，周围 3 内无 `brightmare`、`player`、`playerghost` 或 `shadow`。大虚影可将列表首个梦魇设成初始目标；此路生成者不存档，模拟休眠即排移除。大虚影有 200 点生命、基础伤害 180。重选先在 18 范围找第 3 档敌人，再在 6 范围找第 2 档玩家，过滤虚影保护；靠近可见织影者的目标优先被归入第 2 档，随后才判可附身标签、暗影装备、玩家月狂和暗影标签。击中燃烧的暗影火会熄灭它；击杀带 `gestaltnoloot` 的目标会清其固定掉落和共享机率表。[点位与选边](../../../raw/current/scripts/components/grottowarmanager.lua#L41-L119) [洞窟区域登记](../../../raw/current/scripts/components/grottowarmanager.lua#L279-L320) [分类与索敌](../../../raw/current/scripts/prefabs/gestalt_guard.lua#L44-L126) [命中与置表](../../../raw/current/scripts/prefabs/gestalt_guard.lua#L144-L160) [战斗组件](../../../raw/current/scripts/prefabs/gestalt_guard.lua#L243-L272)

## 捕获、释放与附身

- 虚影与大虚影的捕获回调直接移除活体。[[reference/prefabs/gestalt-cage|幻灵捕获机]]要求目标有效、启用捕获且水平距离严格小于 1，读取捕获等级和位面标志后才调用回调并换出满笼。一级和二级满笼可交给带标签与接收方法的机体，回调返回值不影响耗笼。若世界有 `wagboss_tracker`，且战争瓦器人已被击败或满笼随后收到击败事件，可在专用标记处部署。一级生成滚动无人机 `wagdrone_rolling`，二级生成飞行无人机 `wagdrone_flying`。三级满笼有禁止释放到机体的标签，捕获归[[reference/prefabs/alterguardian-rift-gestalt|纯粹虚影]]。[正式名](../../../raw/current/scripts/languages/chinese_s.po#L345930-L345932) [捕获动作](../../../raw/current/scripts/components/gestaltcage.lua#L10-L37) [捕获回调](../../../raw/current/scripts/prefabs/gestalt.lua#L99-L101) [大虚影回调](../../../raw/current/scripts/prefabs/gestalt_guard.lua#L163-L165) [机体接收与部署点](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L321-L363) [一级产物](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L391) [一级部署](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L421-L435) [二级产物](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L512) [二级部署](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L542-L556) [三级限制](../../../raw/current/scripts/prefabs/gestalt_cage.lua#L601-L604)
- 两个自然行为树会找带 `possessable_chassis` 的机体，接近后发附身事件。大虚影取敌对档位时看的 `gestalt_possessable` 是另一标签，仍须通过各自的消费者。[[reference/prefabs/lunarthrall-plant|致命亮茄的植物附身]]也有专门注册和生成器；[[reference/prefabs/rift-portals|裂隙]]门户放出的[[reference/prefabs/lunar_grazer|牧者]]也有独立生成入口。[大虚影档位](../../../raw/current/scripts/prefabs/gestalt_guard.lua#L44-L83)

## 敌意虚影怎么生成和退场

1. **启迪之冠播种**。戴上的冠以天体珠宝（`lunar_seed`）填满槽后每秒尝试。以冠主人周围 8 范围内可用的注能月亮碎片为起点，在碎片周围 4 范围收集至少 3 个，按物件位置求中心，并先预约材料与宠物名额。播种表现抵达时释放原材料预约，再找附近碎片并拉近。表现退场时释放剩余材料预约；若仍有主人的牵绳组件则释放宠物名额。播种未标失败时会再次取材，先扣 3 个，再由 `SpawnPetAt` 检查名额，所以达到上限而拒绝生成时也可能已经扣料。每名主人最多 3 只，预约计入名额；成品跟随主人。[材料与回调](../../../raw/current/scripts/prefabs/hats.lua#L3178-L3347) [开停与装备](../../../raw/current/scripts/prefabs/hats.lua#L3350-L3388) [天体珠宝译名](../../../raw/current/scripts/languages/chinese_s.po#L347700-L347702) [满槽启动](../../../raw/current/scripts/prefabs/hats.lua#L3591-L3612) [主人的上限](../../../raw/current/scripts/prefabs/player_common.lua#L2807-L2811) [预约、重验和跟随](../../../raw/current/scripts/components/petleash.lua#L118-L205) [播种常数](../../../raw/current/scripts/tuning.lua#L8830-L8834)
2. **被命中和留敌**。敌意虚影有 600 点生命。无目标时重选会提议主人；每次受击通知累加闪现计数，有施害者引用且其并非主人时尝试设敌，将目标分享给附近最多一只合格的 `brightmare_guard`。主人通过本体的留敌回调；非主人若处于本体最近被当前目标击中的 10 秒时间界内，或其战斗组件仍把本体记为近期目标且发起攻击也处于该时间界内，回调返回假。常规战斗组件仍按通用门禁校验。[实际留敌和受击](../../../raw/current/scripts/prefabs/gestalt_guard_evolved.lua#L150-L192) [战斗目标校验](../../../raw/current/scripts/components/combat.lua#L309-L343) [分享上限](../../../raw/current/scripts/components/combat.lua#L188-L238) [生命和时间](../../../raw/current/scripts/tuning.lua#L8805-L8816) [留敌常数](../../../raw/current/scripts/tuning.lua#L8836)
3. **常规死亡与主动清理**。常规死亡基础给 1 份[[reference/prefabs/purebrilliance|纯粹辉煌]]，历史最高同伴数在 1、2、至少 3 时，另有独立的 20%；50% 与 20%；80%、50% 与 20% 掉落判定。有效施害者的运气可修正概率。停止冠的播种会令在途表现失败；主人不处于快照或迁移过程时，已生成的宠物改为按生命比例向下取整（满血 3）掉注能月亮碎片，再进入死亡。模拟休眠持续 10 秒也走碎片表，直接退队、掉落和移除，提前唤醒会取消。[战利品与休眠](../../../raw/current/scripts/prefabs/gestalt_guard_evolved.lua#L32-L103) [最高数存读档](../../../raw/current/scripts/prefabs/gestalt_guard_evolved.lua#L335-L345) [冠停工](../../../raw/current/scripts/prefabs/hats.lua#L3350-L3371) [运气与掉落](../../../raw/current/scripts/components/lootdropper.lua#L163-L225)

## 虚影投射物

### 天体英雄、启迪之冠与敌意虚影的近身飞掠

`prefablist.lua` 加载 `gestalt_alterguardian_projectile` 工厂，下列五项从同一文件注册。带简中名称键的注册给出实际译名，其余用用途描述。[加载](../../../raw/current/scripts/prefablist.lua#L492-L495) · [五项注册](../../../raw/current/scripts/prefabs/gestalt_alterguardian_projectile.lua#L473-L477)

| 注册 | 简中名或用途 | 原版生成与结果 |
|---|---|---|
| `gestalt_alterguardian_projectile` | [虚影](../../../raw/current/scripts/languages/chinese_s.po#L345925-L345927) | [[reference/prefabs/alterguardian_phase1|天体英雄]]一阶段在周围分批放出，生成时可取附近目标的位置；三阶段召唤也可选它。无 `combat`，选中可受击目标后按其组件调整理智、昏沉或睡意，并按分支发零伤受击事件。[一阶段派发](../../../raw/current/scripts/prefabs/alterguardian_phase1.lua#L258-L279) · [三阶段抽取](../../../raw/current/scripts/stategraphs/SGalterguardian_phase3.lua#L253-L280) · [命中分支](../../../raw/current/scripts/prefabs/gestalt_alterguardian_projectile.lua#L61-L88) |
| `smallguard_alterguardian_projectile` | [小虚影](../../../raw/current/scripts/languages/chinese_s.po#L352480-L352482) | 二阶段 `atk_summon` 的第 28 帧派发，在目标方向布点，向沿该方向设置的坐标飞掠。缩放 0.75，基础伤害为大虚影配置的 75%（135）。[状态帧](../../../raw/current/scripts/stategraphs/SGalterguardian_phase2.lua#L582-L625) · [布点](../../../raw/current/scripts/stategraphs/SGalterguardian_phase2.lua#L59-L95) · [装配](../../../raw/current/scripts/prefabs/gestalt_alterguardian_projectile.lua#L317-L346) · [大虚影伤害](../../../raw/current/scripts/tuning.lua#L4048) |
| `largeguard_alterguardian_projectile` | [大虚影](../../../raw/current/scripts/languages/chinese_s.po#L347225-L347227) | 三阶段 `atk_summon_loop` 在第 8、16 帧按范围遍历玩家，要求玩家有昏沉组件、未昏倒且无鬼魂标签。每个通过者按运气抽取大虚影，否则放普通虚影；从玩家周围相距 3–5 的位置朝记录点飞掠。大虚影装 `combat`，基础伤害 180。[状态帧](../../../raw/current/scripts/stategraphs/SGalterguardian_phase3.lua#L508-L510) · [筛选与抽取](../../../raw/current/scripts/stategraphs/SGalterguardian_phase3.lua#L253-L280) · [装配](../../../raw/current/scripts/prefabs/gestalt_alterguardian_projectile.lua#L453-L470) · [伤害](../../../raw/current/scripts/tuning.lua#L4048) |
| `alterguardianhat_projectile` | [小虚影](../../../raw/current/scripts/languages/chinese_s.po#L341255-L341257) | [[reference/prefabs/hats-armor|启迪之冠]]激活后，由符合条件的 `onhitother` 派发；弹体跟随关系归佩戴者，装珠宝会加成并按比例转为位面伤害。敌意虚影的 `attack_mid` 第 8 帧复用此注册，指定 `_focustarget`、跟随关系归敌意虚影，覆盖为基础伤害 40 加位面 15。[冠派发](../../../raw/current/scripts/prefabs/hats.lua#L3524-L3568) · [中程状态帧](../../../raw/current/scripts/stategraphs/SGgestalt_guard_evolved.lua#L235-L255) · [中程覆写](../../../raw/current/scripts/prefabs/gestalt_guard_evolved.lua#L257-L275) · [基础调值](../../../raw/current/scripts/tuning.lua#L8818-L8820) |
| `gestalt_evolved_planting_visual_projectile` | 播种飞影 | 满槽冠的播种任务预约材料与宠物名额后放出。生成时指定中心和飞行距离，停步时将位置定到中心，回调重找并拉拢碎片；移除回调释放预约，未失败时再找料、扣料并尝试生成敌意虚影。构造设置 `_no_combat_gestalt`，飞行期间跳过命中任务。[取消与释放](../../../raw/current/scripts/prefabs/hats.lua#L3223-L3284) · [派发](../../../raw/current/scripts/prefabs/hats.lua#L3317-L3340) · [飞行控制](../../../raw/current/scripts/prefabs/gestalt_alterguardian_projectile.lua#L41-L57) · [视觉分支](../../../raw/current/scripts/prefabs/gestalt_alterguardian_projectile.lua#L114-L119) · [装配](../../../raw/current/scripts/prefabs/gestalt_alterguardian_projectile.lua#L412-L439) |

- **瞄准和命中分开判。** `SetTargetPosition` 记的是出场后用于定朝向的坐标。天体英雄三种弹体飞掠时从附近选最近的可见、存活且状态合格的实体，排除 `brightmare`、`epic` 等；选中目标后，有 `combat` 的弹体再用 `CanTarget` 判断是否尝试 `DoAttack`。帽弹通常在 0.75 范围扫带战斗和生命组件的目标，按跟随者的首领排除友军并过战斗门禁。敌意虚影中程指定了 `_focustarget`，只尝试已指定的目标，目标离开命中距离时不回退到邻近实体。[定朝向和飞掠](../../../raw/current/scripts/prefabs/gestalt_alterguardian_projectile.lua#L125-L135) · [默认选敌](../../../raw/current/scripts/prefabs/gestalt_alterguardian_projectile.lua#L142-L183) · [攻击分流](../../../raw/current/scripts/prefabs/gestalt_alterguardian_projectile.lua#L61-L74) · [帽弹选敌](../../../raw/current/scripts/prefabs/gestalt_alterguardian_projectile.lua#L349-L371)
- **退场。** 共厂主模拟在 `emerge` 结束后播 `attack`，到第 15 帧开始加速，战斗型每 2 帧试攻击；攻击回调返回成功或到第 25 帧就切 `mutate`，动画结束移除。走 `combat` 的弹体通过 `CanTarget` 后，调用 `DoAttack` 即返回成功并收招。`DoAttack` 仍可能因 `CanHitTarget` 失败而走脱靶，实际扣血还受伤害减免和无敌影响。五者不存档。休眠且世界未在初始填充时排 3 秒移除，提前唤醒取消；播种飞影的材料与名额通过上表的移除回调处理。[命中与时序](../../../raw/current/scripts/prefabs/gestalt_alterguardian_projectile.lua#L95-L138) · [受击距离与门禁](../../../raw/current/scripts/components/combat.lua#L1059-L1096) · [战斗脱靶分支](../../../raw/current/scripts/components/combat.lua#L1147-L1153) · [实际伤害门禁](../../../raw/current/scripts/components/combat.lua#L644-L652) · [休眠与唤醒](../../../raw/current/scripts/prefabs/gestalt_alterguardian_projectile.lua#L186-L195) · [主模拟接线](../../../raw/current/scripts/prefabs/gestalt_alterguardian_projectile.lua#L260-L281)

### 敌意虚影远程弹片

`gestalt_guard_projectile`（远程弹片）随敌意虚影工厂加载。行为树优先试近、中程，两者未进入攻击态时再按距离与冷却试远程；`attack_far` 第 24 帧朝本体的当前朝向及左右各偏 15° 各抛一枚，三枚均接收同一个目标。弹片走非追踪 `projectile`，更新时检查该目标、按双方三维距离和「目标物理半径 + 0.1」碰判。射程 20，速度 12，碰判通过时，若敌意虚影仍有 `combat`，就持弹片作武器调用 `DoAttack`（基础伤害 50、位面 5），这一步跳过战斗距离限制，仍受其他受击与伤害门禁约束。命中回调执行时仅在目标仍有 `combat` 时挂 `impact`，随后移除弹片。弹体走脱靶回调时在原位放月亮碎片采掘效果再移除；生成时留有零延时自删任务，实际抛出立即取消，弹片不存档。[行为档位](../../../raw/current/scripts/brains/gestalt_guard_evolvedbrain.lua#L49-L66) · [状态帧](../../../raw/current/scripts/stategraphs/SGgestalt_guard_evolved.lua#L264-L284) · [三枚抛射](../../../raw/current/scripts/prefabs/gestalt_guard_evolved.lua#L292-L320) · [判距](../../../raw/current/scripts/components/projectile.lua#L367-L395) · [碰判后的攻击与回调](../../../raw/current/scripts/components/projectile.lua#L236-L266) · [受击门禁](../../../raw/current/scripts/components/combat.lua#L1059-L1074) · [装配与回调](../../../raw/current/scripts/prefabs/gestalt_guard_evolved.lua#L485-L562) · [调值](../../../raw/current/scripts/tuning.lua#L8823-L8828)

## 验证记录

- Steam build 26797476 核对六项投射注册、生产者、命中和退场，并对照 26474873 确认既有活体分支的 Lua 与引用译名沿用。[[reference/prefabs/gestalt_trail|拖尾表现]]另有独立注册。[普通虚影注册](../../../raw/current/scripts/prefabs/gestalt.lua#L263-L264) · [大虚影注册](../../../raw/current/scripts/prefabs/gestalt_guard.lua#L284) · [敌意虚影和弹体注册](../../../raw/current/scripts/prefabs/gestalt_guard_evolved.lua#L561-L562)
- 未运行游戏，未实测位移碰判和客户端显示。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/lunar-creatures-index|月灵与裂隙生物]]。
