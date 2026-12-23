---
title: 钢羊（spat）
created: 2026-11-22
updated: "2026-12-20"
type: prefab
summary: 查钢羊的足迹、假尸伏击、受击保留目标、喷吐弹体 spat_bomb 的落地与碰撞结算，以及战利品。
aliases: [spat, spat_bomb, 钢羊, 钢羊怎么找, 钢羊假尸, 钢羊吐鼻涕, 钢羊喷吐弹体, 钢羊掉落, Ewecus]
tags: [prefab, creature]
dst_build: "steam-buildid:27519578"
sources: [prefabs/spat.lua, prefabs/koalefant.lua, prefabs/corpses_defs.lua, components/hunter.lua, components/prophider.lua, components/sleeper.lua, components/complexprojectile.lua, components/combat.lua, components/pinnable.lua, components/inventory.lua, components/inventoryitem.lua, components/weapon.lua, components/lootdropper.lua, stategraphs/SGspat.lua, entityscript.lua, tuning.lua, languages/chinese_s.po, brains/spatbrain.lua, prefablist.lua, fx.lua, prefabs/fx.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 钢羊（spat）

## 快速判断

- 钢羊是[[reference/prefabs/animal-tracking|动物足迹]]怪物分支的备选。生成后在落点先撒模拟考拉象掉落，再按分数对应事件选择假尸伏击或施加睡意。 [猎物选择与事件](../../../raw/current/scripts/components/hunter.lua#L368-L437)、[钢羊回调](../../../raw/current/scripts/prefabs/spat.lua#L170-L201)
- 钢羊可攻击可黏住的目标，并在目标已被黏住时拒绝因新的受击换目标。换武器见[[reference/mechanisms/ai/spatbrain|钢羊行为树]]，真出手见[[reference/stategraphs/SGspat|钢羊状态图]]。 [受击与内部武器](../../../raw/current/scripts/prefabs/spat.lua#L80-L127)
- 喷吐弹体 `spat_bomb` 在落地或物理碰撞时尝试造成伤害、黏住目标，并生成[[reference/prefabs/spat_splat_fx|唾沫溅斑]]。[[reference/prefabs/phlegm|脓鼻涕]]和[[reference/prefabs/steelwool|钢丝绵]]来自钢羊的掉落表。 [结算](../../../raw/current/scripts/prefabs/spat.lua#L295-L348)、[掉落表](../../../raw/current/scripts/prefabs/spat.lua#L35-L46)

## 注册与构造

`spat` 官方简中名为钢羊。联网构造先设六向外观和 `spat`、`animal`、`largecreature` 标签，`SetPristine` 后由主模拟附加生命、战斗、库存、蔬菜食性、睡眠、伪装及 `SGspat`、`spatbrain`。钢羊有 800 生命，平时走速 1.5、跑速 7，攻击间隔字段设为 3 秒。 [译名](../../../raw/current/scripts/languages/chinese_s.po#L352545-L352547)、[分端](../../../raw/current/scripts/prefabs/spat.lua#L203-L231)、[主模拟](../../../raw/current/scripts/prefabs/spat.lua#L233-L292)、[生命](../../../raw/current/scripts/tuning.lua#L959)、[注册](../../../raw/current/scripts/prefabs/spat.lua#L398-L399)

加载清单中的 `spat` 对应 `prefabs/spat.lua`，同文件用 `projectilefn` 注册联网弹体 `spat_bomb`。弹体在分端前配置碰撞体、循环动画和 `projectile`、`complexprojectile` 标签，主模拟挂载 `locomotor`、`complexprojectile` 和物理碰撞回调，并设置 `persists = false`。简中 .po 未收录 `STRINGS.NAMES.SPAT_BOMB`，这里用“钢羊喷吐弹体”描述其用途。 [加载](../../../raw/current/scripts/prefablist.lua#L1191)、[分端与注册](../../../raw/current/scripts/prefabs/spat.lua#L350-L399)

## 足迹落点与假尸伏击

1. **选与生成。** 通常怪物足迹在钢羊、座狼中选。有效神龛、春季雨天沙暴点或开裂隙且未击败相应变异座狼的特定条件可改选别的猎物。末堆调查有可用落点时先生成并搬到落点，再发 `spawnedforhunt`。钢羊收到有效事件数据首先撒 2 块肉，另有 50% 概率撒当季象鼻。 [候选、计分与落点](../../../raw/current/scripts/components/hunter.lua#L368-L437)、[月裂隙条件](../../../raw/current/scripts/components/hunter.lua#L46-L50)、[钢羊接收](../../../raw/current/scripts/prefabs/spat.lua#L180-L201)、[模拟掉落](../../../raw/current/scripts/prefabs/koalefant.lua#L27-L39)
2. **三档。** 怪物踪迹的归一化分数低于 0.25 时是 `PROP`，钢羊移出场景并在原处生成假考拉象尸体，冬季给假尸冬装，再停排粪任务。0.25 至不足 0.4 时为 `SLEEP`，至少 0.4 为 `SUCCESS`，两者都安排零延时增加 `10 + 3 × 随机数` 的睡意，传 20 秒为睡眠参数。是否入睡、多久唤醒还由睡眠组件处理。 [分数到动作](../../../raw/current/scripts/components/hunter.lua#L400-L435)、[阈值](../../../raw/current/scripts/tuning.lua#L974-L977)、[隐藏与睡意](../../../raw/current/scripts/prefabs/spat.lua#L134-L201)、[隐藏流程](../../../raw/current/scripts/components/prophider.lua#L78-L112)、[睡眠数值](../../../raw/current/scripts/tuning.lua#L1931)、[睡意消费](../../../raw/current/scripts/components/sleeper.lua#L248-L257)
3. **揭幕。** `prophider` 每次按 5 至不足 7 秒重新安排一轮检查，初始有 10 次机会。严格小于 15 单位内有最近可见活玩家时回场，进 `spawn_shake`，再恢复排粪、丢旧仇恨并尝试向所选玩家设目标。轮数耗尽也回场并进相同动画，但该分支不跑恢复排粪与定目标的回调。回场后的 `propreveal` 让假尸不可点并在假尸动画结束后移除它。组件保存隐藏标记和计数，读档重建假尸；实体休眠时撤检测任务，醒来后再排。 [玩家门禁及目标](../../../raw/current/scripts/prefabs/spat.lua#L140-L168)、[最近玩家](../../../raw/current/scripts/entityscript.lua#L1457-L1460)、[时间及分支](../../../raw/current/scripts/components/prophider.lua#L37-L92)、[回场／存读](../../../raw/current/scripts/components/prophider.lua#L114-L155)、[假尸揭幕](../../../raw/current/scripts/prefabs/corpses_defs.lua#L1456-L1461)

## 反击、喷吐与掉落

- **战斗目标。** 周期为 1 秒的索敌搜索半径 10 内可被打的玩家或怪物，钢羊在 limbo 时跳过。保持目标要求仍在场且对象离钢羊严格小于 30；受击时当前目标有 `pinnable` 且已黏住就保留，否则尝试设攻击者。重选通常走建议目标，已有非结构目标时新候选不会因该建议自动取代。 [可选与保留](../../../raw/current/scripts/prefabs/spat.lua#L62-L88)、[周期接线](../../../raw/current/scripts/prefabs/spat.lua#L235-L255)、[通用重选](../../../raw/current/scripts/components/combat.lua#L232-L271)、[数值](../../../raw/current/scripts/tuning.lua#L965-L966)
- **两件临时武器。** 主模拟手位空时创建非联网、不会保存的 `Snotbomb` 和 `Snaut Bash`，先放库存，由行为树换装。两者带 `nosteal`、丢下即移除。伤害参数分别 5 与 60，武器范围参数分别 12 与 0.5；combat 会把武器范围加到自身基础范围上。 [构造与退出](../../../raw/current/scripts/prefabs/spat.lua#L90-L127)、[伤害与范围参数](../../../raw/current/scripts/tuning.lua#L959-L964)、[安装并给武器](../../../raw/current/scripts/prefabs/spat.lua#L277-L288)、[攻击与命中范围](../../../raw/current/scripts/components/combat.lua#L1014-L1035)
- **掉落。** 未经火焰改写的共享表给 4 肉、2 钢丝绵、1 脓鼻涕，钢丝绵和脓鼻涕各自另掷一次 0.5 基础概率。生成掉落时可按击杀者幸运修正；直接落物的普通火会改写可烧物名。进入成尸路径时先存生成表。 [共享表](../../../raw/current/scripts/prefabs/spat.lua#L35-L46)、[掷骰](../../../raw/current/scripts/components/lootdropper.lua#L213-L227)、[烧毁换名](../../../raw/current/scripts/components/lootdropper.lua#L415-L442)、[直接掉落／留尸](../../../raw/current/scripts/entityscript.lua#L2189-L2200)

### 喷吐弹体

1. **生成。** [[reference/mechanisms/ai/spatbrain#关键流程|行为树]]按 `IsValidPinTarget()` 和攻击冷却选择装备 `Snotbomb`。[[reference/stategraphs/SGspat#关键流程|状态图]]识别武器的 `snotbomb` 标签进入 `launchprojectile`，在第 27 帧调用 `DoAttack`。通过 combat 命中门禁后，weapon 在攻击者位置生成 `spat_bomb` 并传入目标当时的位置、攻击者和武器。弹体朝目标位置发射，起点向前偏移 3、向上偏移 2，轨迹使用速度参数 30，有两条可行弹道时取低弧。 [换装](../../../raw/current/scripts/brains/spatbrain.lua#L57-L86)、[武器配置](../../../raw/current/scripts/prefabs/spat.lua#L90-L108)、[状态入口](../../../raw/current/scripts/stategraphs/SGspat.lua#L12-L23)、[攻击帧](../../../raw/current/scripts/stategraphs/SGspat.lua#L205-L232)、[战斗门禁至发射](../../../raw/current/scripts/components/combat.lua#L1147-L1189)、[生成与发射](../../../raw/current/scripts/components/weapon.lua#L123-L149)、[轨迹](../../../raw/current/scripts/components/complexprojectile.lua#L106-L159)、[弹体参数](../../../raw/current/scripts/prefabs/spat.lua#L384-L393)
2. **落地。** `complexprojectile` 更新垂直速度后，若下降且 `y ≤ 0.05`，调用无显式目标的 `Hit()`，先停止更新和物理运动，再回调 `OnProjectileHit`。钢羊的回调在弹体当前 x、z 和固定 `y=0` 生成落斑；攻击者仍有效时，只选其此刻有效且距弹体严格小于 4 的 combat 目标尝试结算。目标超出半径或缺失时仍落斑，由同一回调移除弹体。 [组件落地判定](../../../raw/current/scripts/components/complexprojectile.lua#L183-L211)、[回调](../../../raw/current/scripts/prefabs/spat.lua#L295-L328)、[距离比较](../../../raw/current/scripts/entityscript.lua#L1433-L1441)、[半径](../../../raw/current/scripts/tuning.lua#L962)
3. **物理碰撞。** `oncollide` 先执行同一落斑与当前目标结算；碰撞对象与该次返回目标不同、仍有效且有 combat 时，再对碰撞对象尝试结算。回调最后直接移除弹体。伤害走攻击者的 `DoAttack`，传发射武器和弹体，仍受 combat 门禁约束。`Stick()` 独立尝试，由对象的 `pinnable` 检查能否被黏、是否可见及是否存活。 [碰撞与回收](../../../raw/current/scripts/prefabs/spat.lua#L300-L348)、[combat 结算](../../../raw/current/scripts/components/combat.lua#L1147-L1189)、[黏住门禁](../../../raw/current/scripts/components/pinnable.lua#L110-L135)
4. **落斑表现。** `spat_splat_fx` 的通用 FX 条目只配置动画，伤害和黏住都在上述弹体回调结算。动画由通用工厂播放并在 `animover` 时将本地表现回池。碎裂量级见[[reference/prefabs/spat_splat_fx|唾沫溅斑]]。 [FX 条目](../../../raw/current/scripts/fx.lua#L145-L149)、[播放](../../../raw/current/scripts/prefabs/fx.lua#L140-L141)、[回收分支](../../../raw/current/scripts/prefabs/fx.lua#L3-L9)、[动画清理](../../../raw/current/scripts/prefabs/fx.lua#L159-L170)

## 常见陷阱与限制

- 攻击者失效时没有伤害调用；对仍可用对象的 `Stick` 独立尝试。[结算与碰撞](../../../raw/current/scripts/prefabs/spat.lua#L300-L348)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。钢羊唾沫溅斑在动画结束时回池，伤害和黏住仍由弹体结算。仅静态核对，未实机测试。
- 源码审阅：Steam build 26797476 的喷吐弹体注册、生成、落地、碰撞与清理；钢羊原有足迹、假尸、仇恨、武器和掉落结论沿用 build 26474873，旧引 Lua 文件跨版一致，旧引简中名称键与译文均一致。
- 未覆盖：模组刷怪、引擎碰撞回调相对落地更新的顺序、尸体后续采肉及 FX 客户端实际表现。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
