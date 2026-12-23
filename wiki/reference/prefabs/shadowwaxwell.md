---
title: 麦斯威尔的暗影傀儡与召唤载体
created: 2026-11-22
updated: 2026-12-20
type: prefab
summary: 区分暗影秘典的仆人与角斗士、舞台暗影舞者和旧版四对注册，查工作、防守、队伍、理智占用与退场。
aliases: [shadowwaxwell, shadowdancer, shadowdigger, shadowdigger_builder, shadowduelist, shadowduelist_builder, shadowlumber, shadowlumber_builder, shadowminer, shadowminer_builder, shadowprotector, shadowworker, 暗影傀儡, 暗影舞者, 暗影仆人, 暗影角斗士, 暗影挖掘者, 暗影伐木工, 暗影矿工, 怎么遣散暗影仆人]
tags: [prefab, creature, ai, recipe]
dst_build: "steam-buildid:27519578"
sources: [prefabs/shadowwaxwell.lua, prefabs/waxwelljournal.lua, prefabs/waxwell.lua, play_commonfn.lua, play_generalscripts.lua, recipes.lua, constants.lua, tuning.lua, languages/chinese_s.po, components/builder.lua, components/petleash.lua, components/combat.lua, components/combat_replica.lua, components/inventory.lua, entityreplica.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 麦斯威尔的暗影傀儡与召唤载体

## 快速判断

- 职责与适用：[[reference/prefabs/waxwelljournal#轮盘法术与扣减|暗影秘典]]的暗影仆人法术实际生成 `shadowworker`，暗影角斗士法术生成 `shadowprotector`。同名旧角斗士配方的注册是 `shadowduelist_builder`，对应 `shadowduelist`。另有舞台生成的 `shadowdancer`。[现行法术](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L149-L171)、[旧配方](../../../raw/current/scripts/recipes.lua#L297-L300)、[注册](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L665-L678)、[舞台回调](../../../raw/current/scripts/play_commonfn.lua#L220-L238)
- 优先使用：仆人按出生点自动找工作和搬运，守卫按出生点搜索敌人。找目标、回站点和空闲退场由 [[reference/mechanisms/ai/shadowwaxwellbrain|行为树]] 选择，实际动作、攻击帧和移除由 [[reference/stategraphs/SGshadowwaxwell|状态图]] 执行。
- 重要副作用：正常召唤借玩家的宠物池登记领袖，麦斯威尔的回调再按活体注册挂最大理智惩罚。在已登记主人的受击事件中，遣散走玩家池；现行仆人和守卫定时退场并移除实例时也会解除惩罚。[登记](../../../raw/current/scripts/components/petleash.lua#L160-L205)、[玩家回调](../../../raw/current/scripts/prefabs/waxwell.lua#L54-L84)、[移除清惩罚](../../../raw/current/scripts/prefabs/waxwell.lua#L310)、[被主人击中](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L62-L77)、[时间到的处理](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L79-L128)

## 注册与构造

| 注册名 | 入口与差异 | 核验证据 |
|---|---|---|
| `shadowworker` | 现行暗影仆人法术。工具符号随砍、挖、采动作换用；主模拟给单格库存、出生点追踪和定时退场，通常不会保留战斗目标。 | [注册](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L668)、[装配](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L343-L367)、[法术](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L149-L159) |
| `shadowprotector` | 现行暗影角斗士法术。主模拟给出生点、守卫索敌、定时退场和单次伤害限额。 | [注册](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L669)、[守卫装配](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L322-L340)、[法术](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L161-L171) |
| `shadowdancer` | 舞台台词按指定演员复制皮肤、按舞台偏移生成，跳过常规出场动画，发 `dance` 并安排清场。该入口不走玩家宠物池或最大理智回调。 | [注册](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L665-L666)、[台词](../../../raw/current/scripts/play_generalscripts.lua#L90-L91)、[生成与清场](../../../raw/current/scripts/play_commonfn.lua#L210-L238) |
| `shadowduelist`、`shadowduelist_builder` | 旧暗影角斗士。实体有独立跟随领袖的索敌、保留目标与生命回复配置；载体配方材料为噩梦燃料 2、长矛 1，最大理智门 35%。 | [两个注册](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L671-L672)、[配置](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L161-L198)、[配方](../../../raw/current/scripts/recipes.lua#L300)、[简中配方名](../../../raw/current/scripts/languages/chinese_s.po#L351925-L351927) |
| `shadowlumber`、`shadowlumber_builder` | 旧暗影伐木工，工具符号斧头，Brain 检查砍伐。载体配方材料为噩梦燃料 2、斧头 1，最大理智门 20%。 | [实体注册](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L673)、[载体注册](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L676)、[配方](../../../raw/current/scripts/recipes.lua#L297)、[简中配方名](../../../raw/current/scripts/languages/chinese_s.po#L351950-L351952) |
| `shadowminer`、`shadowminer_builder` | 旧暗影矿工，工具符号鹤嘴锄，Brain 检查采矿。载体配方材料为噩梦燃料 2、鹤嘴锄 1，最大理智门 20%。 | [实体注册](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L674)、[载体注册](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L677)、[配方](../../../raw/current/scripts/recipes.lua#L298)、[简中配方名](../../../raw/current/scripts/languages/chinese_s.po#L351960-L351962) |
| `shadowdigger`、`shadowdigger_builder` | 旧暗影挖掘者，工具符号铲子，Brain 查对应可挖目标。载体配方材料为噩梦燃料 2、铲子 1，最大理智门 20%。 | [实体注册](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L675)、[载体注册](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L678)、[配方](../../../raw/current/scripts/recipes.lua#L299)、[简中配方名](../../../raw/current/scripts/languages/chinese_s.po#L351920-L351922) |

共用实体工厂把显示名称覆盖为 `shadowwaxwell`，对应「暗影傀儡」。舞台注册另外有 `NAMES.SHADOWDANCER`「暗影舞者」键，现行法术分别用「暗影仆人」「暗影角斗士」菜单名。表中旧专名对应该配方的 `_BUILDER` 名称键。两端共用联网角色和幽灵物理，动画 bank/build 为 `wilson`／`waxwell`，专服跳过本地水波。pristine 后主模拟装 `skinner`、`locomotor`、`health`、`combat`、`follower`；后 3 类命中 Replica 白名单。所有实体安装同一 Brain 与图，工厂末尾再按角色做专属装配。[共享构造](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L472-L530)、[主模拟接线](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L533-L569)、[Replica](../../../raw/current/scripts/entityreplica.lua#L5-L41)、[覆盖名译文](../../../raw/current/scripts/languages/chinese_s.po#L352035-L352037)、[舞者键](../../../raw/current/scripts/languages/chinese_s.po#L351915-L351917)、[仆人法术名](../../../raw/current/scripts/languages/chinese_s.po#L419215-L419217)、[角斗士法术名](../../../raw/current/scripts/languages/chinese_s.po#L419200-L419202)

## 生成、队伍与理智

- 秘典为空时返回 `NO_FUEL`。非空时要求施法者有 `sanity`，且当前理智上限惩罚加该实体的 15% 后不超过惩罚上限 90%，否则返回 `NO_MAX_SANITY`。通过门禁且施法者有宠物池时才搜索落点。有合格落点即报告成功并扣燃料，即使池满等原因使 `SpawnPetAt` 返回 `nil`。成功生成时宠物池登记领袖，法术再记录实际出生点。麦斯威尔活着且非鬼魂时，生成回调登记理智惩罚、监听宠物移除以返还，并复制皮肤；已死或是鬼魂时，回调只在尚无死亡任务时安排 `KillPet`。出生点在地面保存世界坐标，在船上保存平台引用加局部坐标；平台引用失效时不能把原局部坐标用作世界出生点。[法术门禁与结果](../../../raw/current/scripts/prefabs/waxwelljournal.lua#L105-L171)、[登记与放置](../../../raw/current/scripts/components/petleash.lua#L160-L205)、[麦斯威尔回调](../../../raw/current/scripts/prefabs/waxwell.lua#L45-L64)、[惩罚常量](../../../raw/current/scripts/tuning.lua#L2802-L2812)、[惩罚上限](../../../raw/current/scripts/tuning.lua#L2181)、[记录与回读](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L20-L59)
- 旧配方仍声明 `TECH.LOST` 与 `shadowmagic`，走建成载体。载体非联网、无 SG 或 Brain，只有 Transform、`CLASSIFIED` 和零延迟自行删除；主模拟挂 `pettype` 和 `OnBuiltFn`。成功建成才尝试找玩家附近半径 3–6 的偏移，失败回退到玩家平面位置，之后调用 `SpawnPetAt` 并总是移除载体。最大理智材料在配方检查中作上限门禁，通用扣材料没有直接扣这一项；实际理智占用走麦斯威尔的 pet 回调。[旧配方](../../../raw/current/scripts/recipes.lua#L297-L300)、[失用科技](../../../raw/current/scripts/constants.lua#L1324)、[载体](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L579-L622)、[理智材料门](../../../raw/current/scripts/components/builder.lua#L612-L615)、[扣减边界](../../../raw/current/scripts/components/builder.lua#L567-L581)、[玩家回调](../../../raw/current/scripts/prefabs/waxwell.lua#L54-L64)
- 守卫从出生点周围搜有效可见目标，并排除参与小游戏者和 `combat:IsAlly` 命中的对象。保留目标还会检查当前是否在跳舞及玩家目标的 PvP 条件。是否同队由关系与当前仇恨共同决定，例如同领袖的对象可先通过友方关系，但如果它正锁定该守卫，`IsAlly` 仍返回假。旧角斗士从领袖附近搜正在攻击自己或领袖的对象，采用另一套距离与保留判据。[守卫索敌](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L249-L284)、[盟友谓词转发](../../../raw/current/scripts/components/combat.lua#L1346-L1348)、[队伍关系及目标](../../../raw/current/scripts/components/combat_replica.lua#L335-L384)、[旧角斗士](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L161-L198)

## 退场与清理

守卫的基础生命为 75，单次伤害上限初始 15。取得战斗目标后，首次等 5 秒，随后每 2.5 秒把上限放宽 5 点，最多到最大生命减 1。受击事件带正数伤害时将限额设回 15，并在原周期任务存在时重排。丢目标后排延时复原，重新取得目标则取消尚未执行的复原任务。[守卫参数](../../../raw/current/scripts/tuning.lua#L2817-L2821)、[周期、伤害与复原](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L285-L340)

- **主人击中。** 接收 `attacked` 且攻击者的宠物池认得此实体时，调用该池的 `DespawnPet`。旧四种在此前生成一份噩梦燃料，旗标由旧工厂设置；现行两种和舞台舞者无该旗标。麦斯威尔在非快照会话且未退出时主动掉出仆人库存，之后带图者通常进 `quickdespawn`，快照路径直接移除。其他攻击者通过 combat 建议目标，具体状态反应另见 SG。[攻击者检查](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L62-L77)、[旧版旗标](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L187-L198)、[旧工种与舞者、仆人](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L343-L367)、[玩家遣散回调](../../../raw/current/scripts/prefabs/waxwell.lua#L70-L84)
- **限时、闲置和死亡。** 现行仆人有 8 个时段的基础计时，守卫 4 个时段，各外加随机不足 1 秒，并在实体休眠时另排 10 秒直接移除，醒来撤休眠任务。收到 `seekoblivion` 或计时结束时，若已休眠则清库存后移除；醒着则停旧计时，无敌时等待 0.5 秒再试，健康组件存在且可杀时停 Brain 并杀死。库存组件监听死亡事件并处理掉落，SG 播退场后移除。领袖死亡安排宠物死亡，变鬼时另即时解除已有惩罚；改换角色或迁移的强遣散走玩家池。[到期与休眠](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L79-L128)、[守卫计时](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L331-L340)、[仆人计时](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L357-L367)、[常量](../../../raw/current/scripts/tuning.lua#L2813)、[常量](../../../raw/current/scripts/tuning.lua#L2833-L2837)、[库存死亡监听](../../../raw/current/scripts/components/inventory.lua#L4-L8)、[默认启用](../../../raw/current/scripts/components/inventory.lua#L59-L60)、[玩家生命与退出](../../../raw/current/scripts/prefabs/waxwell.lua#L115-L157)
- **退场时的仇恨。** 死亡发出转移事件；消散位移和守卫突袭也可主动转移。有效领袖还需可见、可接近且不是死亡、藏起或鬼魂。对方 combat 已在追踪傀儡时，会尝试把目标转给该领袖，无法将领袖设为新目标时立即丢失原目标。消散 FX 见 [[reference/prefabs/shadow_despawn]]。[领袖门禁](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L130-L144)、[死亡监听](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L559-L562)、[追踪订阅](../../../raw/current/scripts/components/combat.lua#L350-L356)、[转移消费者](../../../raw/current/scripts/components/combat.lua#L85-L95)

## 关联机制导航

- `inventory`、`knownlocations`、`entitytracker` 和 `timer` 按变体安装，工作范围和回收回调见 [[reference/mechanisms/ai/shadowwaxwellbrain]]。共同工作、攻击和退场状态见 [[reference/stategraphs/SGshadowwaxwell]]。舞台来源另见 [[reference/prefabs/charlie-stage-post]]。[角色组件](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L322-L367)、[位置组件](../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L55-L60)

## 验证记录

- 源码审阅：Steam build 26474873 的 11 个注册、共用工厂、法术／舞台／旧配方和宠物池回调。
- 未覆盖：舞台完整剧本、旧配方在模组恢复后的 UI、多人仇恨及宠物迁移的实机表现。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
