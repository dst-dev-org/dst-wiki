---
title: "麋鹿鹅（moose）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查春季筑巢点的两条生成路径、母体与卵巢守护者的关系、战斗与死亡掉落，以及离季何时飞离或直接移除。"
aliases: ["moose", "麋鹿鹅", "Moose/Goose", "鹿角鹅", "春季巨兽刷新", "麋鹿鹅产卵", "麋鹿鹅掉落"]
tags: [prefab, creature, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/moose.lua, components/named.lua, components/named_replica.lua, standardcomponents.lua, tuning.lua, prefablist.lua, prefabs/forest.lua, components/moosespawner.lua, prefabs/mooseegg.lua, stategraphs/SGmoose.lua, stategraphs/SGmooseegg.lua, components/entitytracker.lua, components/guardian.lua, components/timer.lua, components/combat.lua, componentutil.lua, constants.lua, brains/moosebrain.lua, components/health.lua, stategraphs/commonstates.lua, entityscript.lua, stategraph.lua, components/lootdropper.lua, prefabs/corpses_defs.lua, prefabs/corpses.lua, prefabs/goose_feather.lua, mainfunctions.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 麋鹿鹅（moose）

## 快速判断

- 成年的春季巨兽由 `moosespawner` 调度。筑巢点有人靠近时先生成成年体，交给成年体产卵。等候到期时也可直接生成蛋和成年体。地图召唤点 `moose_nesting_ground` 与 [[reference/prefabs/moose-egg|麋鹿鹅蛋及空巢]] 是不同实体。[调度](../../../raw/current/scripts/components/moosespawner.lua#L51-L106)、[筑巢点入口](../../../raw/current/scripts/prefabs/mooseegg.lua#L167-L179)、[两种注册](../../../raw/current/scripts/prefabs/mooseegg.lua#L229-L230)
- 查成年体的普通攻击、缴械和产卵执行时点，见 [[reference/stategraphs/SGmoose#攻击与缴械|SGmoose]]；查追击、产卵候选和离场优先级，见 [[reference/mechanisms/ai/moosebrain#离场回拉与追击|moosebrain]]。[挂载](../../../raw/current/scripts/prefabs/moose.lua#L282-L289)
- 孵化末项才把仍可追踪的母体登记为巢的守护者。巢收到守护者死亡时会令 [[reference/prefabs/mossling#孵化发怒与目标|麋鹿鹅幼崽]] 发怒。离季退场与死亡走不同事件，是否进入留尸分支还会影响战利品的交付时点。[孵化](../../../raw/current/scripts/stategraphs/SGmooseegg.lua#L14-L39)、[守护者回调](../../../raw/current/scripts/prefabs/mooseegg.lua#L24-L37)、[死亡战利品](../../../raw/current/scripts/entityscript.lua#L2188-L2199)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `moose` 麋鹿鹅 | `fn` 在两端建网络、动画、影子和巨兽物理。两端选用 `goosemoose` bank，冬季盛宴启用时切 `goosemoose_yule_build`。客户端从 pristine 分界返回，主模拟随后装组件、监听器、状态图和 Brain。 | 主模拟由 `named` 立即抽取名称，之后每 5 秒重新抽取。名称键为 `MOOSE1`、`MOOSE2`，同版简中均显示「麋鹿鹅」。[加载列表](../../../raw/current/scripts/prefablist.lua#L820-L824)、[注册](../../../raw/current/scripts/prefabs/moose.lua#L294)、[两端构造](../../../raw/current/scripts/prefabs/moose.lua#L149-L190)、[命名接线](../../../raw/current/scripts/prefabs/moose.lua#L232-L238)、[重抽](../../../raw/current/scripts/prefabs/moose.lua#L134-L136)、[简中键](../../../raw/current/scripts/languages/chinese_s.po#L348674-L348682) |

## 春季生成与守护者

地表 `forest` 安装 [[reference/components/moosespawner|moosespawner]]。`isspring` 变真且 `TheWorld.state.cycles > TUNING.NO_BOSS_TIME` 时，从当前 `Ents` 的 `moose_nesting_ground` 里随机选 `ceil(巢点数 × MOOSE_DENSITY)` 个，给它们设置 `mooseIncoming` 并启动 `CallMoose`。默认日数门槛为 26，密度 0.5，计时随机取 8–24 个时间段（默认每段 30 秒）。[地表挂载](../../../raw/current/scripts/prefabs/forest.lua#L657-L661)、[查筑巢点](../../../raw/current/scripts/components/moosespawner.lua#L31-L41)、[抽样与季节门槛](../../../raw/current/scripts/components/moosespawner.lua#L84-L106)、[日数](../../../raw/current/scripts/tuning.lua#L3051)、[密度](../../../raw/current/scripts/tuning.lua#L6033)、[时间段](../../../raw/current/scripts/tuning.lua#L19-L20)

| 入口 | 成年体、蛋与位置 | 接下来发生什么 |
|---|---|---|
| 筑巢点进入玩家近距且 `mooseIncoming` 为真 | `DoSoftSpawn` 在筑巢点上方 30 生成成年体，进 `glide`，并取消巢点的 `CallMoose`。 | 成年体的 `WantsToLayEgg` 计时为随机 4–8 个时间段。到期只打开意愿标记，能选中 `LAYEGG` 后才由状态图生成并初始化蛋，双向登记 `egg`／`mother`。[近距入口](../../../raw/current/scripts/prefabs/mooseegg.lua#L175-L179)、[筑巢点近远阈值](../../../raw/current/scripts/prefabs/mooseegg.lua#L215-L221)、[生成](../../../raw/current/scripts/components/moosespawner.lua#L51-L62)、[到期](../../../raw/current/scripts/prefabs/moose.lua#L124-L131)、[产卵候选](../../../raw/current/scripts/brains/moosebrain.lua#L29-L34)、[产卵提交](../../../raw/current/scripts/stategraphs/SGmoose.lua#L398-L410) |
| 筑巢点的 `CallMoose` 到期 | `DoHardSpawn` 把蛋放在筑巢点，成年体放在蛋周围尝试取得的可走偏移处。找不到偏移时落在蛋位。 | 直接双向登记后 `egg:InitEgg()`。这条入口不挂成年体的产卵计时，也未将成年体送入 `glide`。[到期入口](../../../raw/current/scripts/prefabs/mooseegg.lua#L167-L173)、[直接生成](../../../raw/current/scripts/components/moosespawner.lua#L64-L82) |
| 卵巢的守护者召唤 | 孵化末项以仍可追踪的 `mother` 为守护者并加 1 点召唤值；无 `mother` 则调用守护者死亡处理。无守护者而召唤值到阈值时，另一路先查巢周围 30 范围内是否有同一 prefab，找不到才新建。 | `onsummonfn` 的高处滑翔只在新建守护者那路触发，登记原母体和借用附近成年体均不会触发这段滑翔。蛋的计时、锤击、孵化过程见 [[reference/prefabs/moose-egg#孵化锤击与空巢|卵巢]]。[孵化末项](../../../raw/current/scripts/stategraphs/SGmooseegg.lua#L21-L39)、[召唤值](../../../raw/current/scripts/components/guardian.lua#L43-L59)、[复用与新建](../../../raw/current/scripts/components/guardian.lua#L93-L116)、[滑翔回调](../../../raw/current/scripts/prefabs/mooseegg.lua#L18-L22)、[守护者接线](../../../raw/current/scripts/prefabs/mooseegg.lua#L128-L141) |

`egg`／`mother` 是实体追踪引用，被追踪实体移除时自动清空，组件在存读档中按 GUID 恢复。孵化登记的守护者另外有 `death`／`onremove` 监听。只有死亡监听走死亡回调，给当前巢群置 `mother_dead`、请求跑动，并在存在有效 `lastattacker` 时尝试给幼崽设敌。单纯移除只清守护者引用。召唤值归零的撤回也会清引用，巢的撤回回调只给成年体设 `shouldGoAway`。如果在孵化末项之前已找不到母体引用，则走前述无母体分支。[引用实现](../../../raw/current/scripts/components/entitytracker.lua#L20-L26)、[存读档](../../../raw/current/scripts/components/entitytracker.lua#L39-L64)、[末项](../../../raw/current/scripts/stategraphs/SGmooseegg.lua#L30-L38)、[监听实现](../../../raw/current/scripts/components/guardian.lua#L17-L39)、[撤回实现](../../../raw/current/scripts/components/guardian.lua#L118-L136)、[巢回调](../../../raw/current/scripts/prefabs/mooseegg.lua#L24-L37)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `health`／`combat`／`explosiveresist` | 配置 6000 最大生命、150 基础伤害、5.5 基础攻击范围和 3 秒攻击间隔。裸攻对玩家伤害倍率为 0.5，原版基础 75，随后还看目标和最终伤害结算。 | 主模拟；倍率也适用于有 `player_damagescale` 标签的目标。 | [[reference/components/combat]]、[[reference/components/explosiveresist]]。[装配](../../../raw/current/scripts/prefabs/moose.lua#L201-L219)、[数值](../../../raw/current/scripts/tuning.lua#L2427-L2432)、[倍率资格](../../../raw/current/scripts/componentutil.lua#L1607-L1609)、[计算](../../../raw/current/scripts/components/combat.lua#L876-L902)、[乘区](../../../raw/current/scripts/components/combat.lua#L938-L963) |
| `combat` 索敌与保留 | 每秒尝试重新索敌，忙碌状态跳过。先搜索可追踪蛋周围 10，找不到再搜索自身周围 10，要求 `CanTarget` 且排除 `prey`、`smallcreature`、`mossling`、`moose`。受击时另行尝试设攻击者为目标。 | 保留回调要求目标与成年体、与 `landpoint` 都不超过 20 且通过 `CanTarget`。没有 `landpoint` 时，以成年体当前位置代入第二个距离；`combat` 自身还有有效性与可受击检查。 | [搜索](../../../raw/current/scripts/prefabs/moose.lua#L47-L81)、[受击](../../../raw/current/scripts/prefabs/moose.lua#L98-L100)、[战斗接线](../../../raw/current/scripts/prefabs/moose.lua#L207-L215)、[保留检查消费](../../../raw/current/scripts/components/combat.lua#L309-L341) |
| `knownlocations`／`entitytracker`／`timer`／`locomotor` | 保存位置、追踪蛋并驱动计时。成年体的 `walkspeed`／`runspeed` 配为 8／12，状态图原版移动分支 `hop` 调 `WalkForward`。 | 主模拟；实际受移动状态和修饰影响。 | [[reference/components/knownlocations]]、[[reference/components/entitytracker]]、[[reference/components/timer]]、[[reference/stategraphs/SGmoose#产卵天气与飞行|滑翔落点]]。[装配](../../../raw/current/scripts/prefabs/moose.lua#L242-L245)、[速度接线](../../../raw/current/scripts/prefabs/moose.lua#L282-L289)、[hop](../../../raw/current/scripts/stategraphs/SGmoose.lua#L148-L176) |
| `playerprox`／`inspectable`／`named` | 成年体配置玩家近远阈值 10／15、记录检查次数并定期重抽显示名。用于软生成的近距回调挂在地图的筑巢点上。 | 命名组件在主模拟写 `named` replica，网络名由客户端 dirty 事件读取。 | [[reference/components/named]]、[[reference/components/playerprox]]。[成年阈值](../../../raw/current/scripts/prefabs/moose.lua#L196-L197)、[命名](../../../raw/current/scripts/prefabs/moose.lua#L232-L238)、[写名](../../../raw/current/scripts/components/named.lua#L9-L19)、[同步](../../../raw/current/scripts/components/named_replica.lua#L1-L28)、[筑巢点回调](../../../raw/current/scripts/prefabs/mooseegg.lua#L215-L221) |
| `inventory`／`eater`／`drownable`／`sleeper` | 工厂挂库存、饮食、落水和睡眠组件。`eater` 的可吃及偏好食物组均为 `FOODGROUP.MOOSE`（肉、蔬菜、种子），吃整堆。 | 主模拟；现有 `moosebrain` 分支没有专门觅食决策。 | [睡眠](../../../raw/current/scripts/prefabs/moose.lua#L223)、[装配](../../../raw/current/scripts/prefabs/moose.lua#L242-L255)、[食物组](../../../raw/current/scripts/constants.lua#L2086-L2095)、[决策列表](../../../raw/current/scripts/brains/moosebrain.lua#L40-L56) |
| 物理、火焰与冻结 helper | `MakeGiantCharacterPhysics` 设 `COLLISION.GIANTS`，主模拟通过 helper 装 `burnable`、`propagator` 和 `freezable`。 | 火焰挂 `swap_fire`，碎冰用 `goosemoose_body`。 | [物理](../../../raw/current/scripts/standardcomponents.lua#L453-L466)、[主模拟接线](../../../raw/current/scripts/prefabs/moose.lua#L267-L268)、[火焰](../../../raw/current/scripts/standardcomponents.lua#L277-L288)、[冻结](../../../raw/current/scripts/standardcomponents.lua#L370-L377) |
| 依赖与资源 | `goosemoose` 相关动画、冬季盛宴 build 及音效；蛋、筑巢点、幼崽、尸体和战利品列为依赖。 | 生成和结算由上、下文的消费者触发。 | [资源与依赖声明](../../../raw/current/scripts/prefabs/moose.lua#L1-L20)、[动画使用](../../../raw/current/scripts/prefabs/moose.lua#L168-L170) |

## 死亡与掉落

- 成年体的共享战利品清单由 `1.00` 项固定加入 `meat` 六份、[[reference/prefabs/drumstick|鸟腿]] 两份、[[reference/prefabs/goose-feather#来源麋鹿鹅与两条支线|麋鹿鹅羽毛]] 三根和 [[reference/prefabs/sketches#获取入口|麋鹿鹅雕塑草图]] 一张。另两条羽毛各单独判定，基础概率各为 `0.33`，`GetChance` 可按有效击杀者的幸运调整。[表](../../../raw/current/scripts/prefabs/moose.lua#L26-L42)、[接线](../../../raw/current/scripts/prefabs/moose.lua#L227-L228)、[概率修正](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)、[逐项结算](../../../raw/current/scripts/components/lootdropper.lua#L213-L226)
- 常规 `death` 进态调用 `DropDeathLoot()`。初次留尸判定未通过时交给 `DropLoot`，成年体工厂设死亡淡出延时 3 秒。通过时先暂存清单，重新判定并成功替换后才移交尸体。若替换门禁未通过，原实体走淡出，未移交的清单也没有补掉落。尸体实际放出多项清单时，肉量等级达到 2 会按剩余肉量比例折算，各类数量向上取整且至少一份。[死亡进态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1446-L1466)、[初次判定与淡出](../../../raw/current/scripts/components/health.lua#L584-L609)、[成年延时](../../../raw/current/scripts/prefabs/moose.lua#L201-L203)、[暂存](../../../raw/current/scripts/entityscript.lua#L2188-L2205)、[复判与移交](../../../raw/current/scripts/componentutil.lua#L1563-L1585)、[替换失败](../../../raw/current/scripts/stategraphs/commonstates.lua#L2532-L2550)、[尸体结算](../../../raw/current/scripts/prefabs/corpses.lua#L465-L495)
- 若生命值降至 0 时已休眠，且通过初次留尸判定，生命组件会在状态图处理队列里的 `death` 前直接进 `corpse` 并立即尝试替换。这条路径跳过 `death` 进态生成清单，所以即使成功替换也没有那份战利品可移交。替换生成的 `moosecorpse` 由共用尸体工厂注册，复用 `SGmoose` 的尸体状态。[休眠路径](../../../raw/current/scripts/components/health.lua#L561-L564)、[生命结算](../../../raw/current/scripts/components/health.lua#L584-L609)、[事件分派](../../../raw/current/scripts/entityscript.lua#L1330-L1349)、[状态图入队](../../../raw/current/scripts/stategraph.lua#L392-L399)、[取清单](../../../raw/current/scripts/entityscript.lua#L2202-L2206)、[尸体定义](../../../raw/current/scripts/prefabs/corpses_defs.lua#L779-L808)、[注册名合成](../../../raw/current/scripts/prefabs/corpses.lua#L589)、[工厂返回](../../../raw/current/scripts/prefabs/corpses.lua#L814)、[注册组装](../../../raw/current/scripts/prefabs/corpses.lua#L895-L909)
- 无 `forcecorpse` 的成年体若在燃烧中死亡，会在初次判定时失去留尸资格。若进入 `DropLoot` 时仍在普通燃烧，且按原版羽毛注册和掉落表结算，羽毛项替换为灰烬，实际落地的羽毛为 0。[燃烧留尸判定](../../../raw/current/scripts/componentutil.lua#L1546-L1561)、[成年体标签](../../../raw/current/scripts/prefabs/moose.lua#L174-L181)、[羽毛注册](../../../raw/current/scripts/prefabs/goose_feather.lua#L49)、[燃烧覆盖表](../../../raw/current/scripts/tuning.lua#L4529-L4548)、[掉落转换](../../../raw/current/scripts/components/lootdropper.lua#L414-L444)
- 成年体的 `death` 回调也请求颁发 `moosegoose_killed`，原版 helper 在主机平台分支寻找附近仍存活的玩家，使用默认 30 半径。[死亡回调](../../../raw/current/scripts/prefabs/moose.lua#L145-L147)、[监听](../../../raw/current/scripts/prefabs/moose.lua#L286)、[成就 helper](../../../raw/current/scripts/mainfunctions.lua#L362-L369)、[半径](../../../raw/current/scripts/tuning.lua#L3253)

## 离季与存档

工厂初始化及春季状态变化都会计算 `shouldGoAway`，非春季或位于洞穴时置真。已休眠时直接 `Remove()`，之后收到 `entitysleep` 也会复查。清醒时由 Brain 在 `shouldGoAway` 且无当前战斗目标时发起 `GOHOME`，进入 `flyaway` 后到第 10 秒移除。直接移除和飞离这两处调用均不经过普通死亡掉落。[标记与休眠](../../../raw/current/scripts/prefabs/moose.lua#L85-L96)、[接线](../../../raw/current/scripts/prefabs/moose.lua#L259-L274)、[候选](../../../raw/current/scripts/brains/moosebrain.lua#L8-L13)、[动作映射](../../../raw/current/scripts/stategraphs/SGmoose.lua#L3-L11)、[飞离移除](../../../raw/current/scripts/stategraphs/SGmoose.lua#L316-L344)

成年体保存产卵意愿、缴械资格与为真的离场标记，加载只应用保存的真值。预载时将高于地面的实体位置压到 `y = 0`，未恢复原滑翔进度；未完成的计时由 `timer` 组件按剩余时间恢复。[成年保存与恢复](../../../raw/current/scripts/prefabs/moose.lua#L106-L143)、[恢复接线](../../../raw/current/scripts/prefabs/moose.lua#L270-L278)、[计时存读档](../../../raw/current/scripts/components/timer.lua#L122-L142)

## 验证记录

- 2026-11-22 按 Steam build 26474873 静态核对注册、工厂、显示名、生成与守护者路径、战斗接入、死亡结算、持久化和退场。
- 未覆盖各世界生成布局的筑巢点数量、引擎物理表现或全部尸体处置路径。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/giants-and-bosses-index|巨兽与 Boss]]。
