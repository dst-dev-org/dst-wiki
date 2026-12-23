---
title: 薇洛技能树
created: 2026-12-01
updated: 2026-12-20
type: mechanism
summary: 按打火机、伯尼和亲和三组查薇洛的节点门槛、受控燃烧来源、以太余烬施法，以及大伯尼按领队刷新的效果。
aliases: [薇洛技能树, skilltree_willow, 可控燃烧, 饥饿打火机, 余烬照料者, 以太余烬, 燃烧伯尼, 头脑发热, willow_burnignbernie]
tags: [mechanism, data, callback, tuning, loot]
dst_build: "steam-buildid:27519578"
sources: [prefabs/skilltree_willow.lua, prefabs/skilltree_defs.lua, widgets/redux/skilltreebuilder.lua, languages/chinese_s.po, components/skilltreeupdater.lua, prefabs/willow.lua, prefabs/lighter.lua, prefabs/lighterfire_common.lua, prefabs/torch.lua, components/lighter.lua, components/burnable.lua, components/propagator.lua, components/health.lua, components/channelcastable.lua, components/channelcaster.lua, components/equippable.lua, components/fueled.lua, prefabs/willow_ember.lua, prefabs/willow_ember_common.lua, components/lootdropper.lua, components/explosive.lua, components/spellbook.lua, prefabs/stafflight.lua, prefabs/willow_flame_fx.lua, prefabs/flamethrower_fx.lua, prefabs/bernie_common.lua, prefabs/bernie_inactive.lua, brains/berniebrain.lua, brains/berniebigbrain.lua, prefabs/bernie_big.lua, components/combat.lua, tuning.lua, actions.lua, componentactions.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 薇洛技能树

## 快速判断

- `skilltree_defs.BuildAllData` 按角色名加载 `skilltree_willow.lua` 的构建函数，登记 `SKILLS` 和 `ORDERS`。面板用组名的大写键取译名，`lighter`、`bernie`、`allegiance` 分别显示“打火机”“伯尼”“亲和”。角色固有能力见 [[reference/prefabs/willow|薇洛]]。[注册](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L288-L315) [分组](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L1-L6) [构建函数](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L619-L627) [面板取名](../../../raw/current/scripts/widgets/redux/skilltreebuilder.lua#L522-L526) [打火机](../../../raw/current/scripts/languages/chinese_s.po#L369335-L369337) [伯尼](../../../raw/current/scripts/languages/chinese_s.po#L369300-L369302) [亲和](../../../raw/current/scripts/languages/chinese_s.po#L369275-L369277)
- 查行为时按实际消费者定位。`burnable` 用点火的来源或操作者，打火机用装备者，以太余烬用持有者，大伯尼用当前领队。学习技能更新激活状态后，主模拟从相应节点执行 `onactivate`，随后发 `onactivateskill_server`。装备可以监听这个事件刷新。[燃烧来源](../../../raw/current/scripts/components/burnable.lua#L352-L367) [装备刷新](../../../raw/current/scripts/prefabs/lighter.lua#L113-L131) [余烬列表](../../../raw/current/scripts/prefabs/willow_ember.lua#L853-L873) [领队刷新](../../../raw/current/scripts/prefabs/bernie_big.lua#L268-L303) [激活分派](../../../raw/current/scripts/components/skilltreeupdater.lua#L73-L108)

## 关键接口

### 打火机和可控燃烧

| 节点 | 改动与消费者 |
|---|---|
| `willow_controlled_burn_1` | 启用 `controlled_burner` 标签。打火机和火炬的武器回调读取攻击者的节点，绕过概率要求。目标在伤害结算后仍须有效且有 `burnable`，并由 `Ignite` 排除已经燃烧或带 `fireimmune` 的目标。[节点](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L53-L68) [打火机](../../../raw/current/scripts/prefabs/lighter.lua#L231-L239) [火炬](../../../raw/current/scripts/prefabs/torch.lua#L205-L210) [点火条件](../../../raw/current/scripts/components/burnable.lua#L352-L369) |
| `willow_controlled_burn_2`、`willow_controlled_burn_3` | 二档在成功设成可控燃烧时登记 3 倍时长，`ExtendBurning` 对具有 `health` 且设置了 `burntime` 的目标使用该倍率。三档登记 1.5 倍，目标的 `Health:GetFireDamageScale()` 从自己的 `burnable` 读取并乘入火伤倍率。[前置](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L65-L95) [倍率](../../../raw/current/scripts/tuning.lua#L8151-L8152) [赋值与时长](../../../raw/current/scripts/components/burnable.lua#L352-L367) [计时](../../../raw/current/scripts/components/burnable.lua#L392-L404) [火伤消费](../../../raw/current/scripts/components/health.lua#L191-L198) |
| `willow_attuned_lighter`（饥饿打火机） | 装备者学会后，`RefreshAttunedSkills` 给打火机加 `channelcastable`。引导中每 0.3 秒以操作者为中心查半径 2.5 内的火、闷烧和余烬，分别熄灭、扑除或尝试拾进操作者物品栏。拾取在 10 帧后检查操作者仍活着，停止引导取消周期扫描。[节点](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L97-L108) [技能译名](../../../raw/current/scripts/languages/chinese_s.po#L370340-L370342) [加组件](../../../raw/current/scripts/prefabs/lighter.lua#L113-L125) [扫描与收取](../../../raw/current/scripts/prefabs/lighter.lua#L19-L62) [启停](../../../raw/current/scripts/prefabs/lighter.lua#L65-L93) |
| `willow_lightradius_1`、`willow_lightradius_2` | 打火机对已生成的手持火 FX 调用 `SetLightRange`，优先取已学二档，其次一档，未学用 1。改光圈时同时查 `WILLOW_BRIGHTNESS_*`、`net_tinybyte` 存储及按档索引的 `TORCH_RADIUS`、`TORCH_FALLOFF`。常量 `2.5`、`4` 是传入值，源码把存储值用作表索引。[节点](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L154-L175) [调用](../../../raw/current/scripts/prefabs/lighter.lua#L97-L103) [优先级](../../../raw/current/scripts/prefabs/lighter.lua#L127-L131) [传入值](../../../raw/current/scripts/tuning.lua#L7205-L7206) [存储及光照应用](../../../raw/current/scripts/prefabs/lighterfire_common.lua#L36-L45) [净变量类型](../../../raw/current/scripts/prefabs/lighterfire_common.lua#L77-L83) |

普通打火机点火把物品和角色分别传作 `source` 和 `doer`，攻击回调把攻击者传作 `source`。`Ignite` 优先选带 `controlled_burner` 的 `doer`，再试同标签的 `source`，因此两条路径都能接上角色技能。带可控燃烧状态的火仍执行热量传播，接收方的 `propagator:AddHeat` 在越过燃点时跳过 `onflashpoint`。无 `health` 的可控火可用 `STOKEFIRE` 清掉可控状态，供后续传播按普通火处理。[主动点火参数](../../../raw/current/scripts/components/lighter.lua#L18-L26) [攻击参数](../../../raw/current/scripts/prefabs/lighter.lua#L231-L239) [来源选择与可拨火标记](../../../raw/current/scripts/components/burnable.lua#L352-L367) [传播](../../../raw/current/scripts/components/propagator.lua#L137-L164) [拨火候选](../../../raw/current/scripts/componentactions.lua#L234-L240) [拨火执行](../../../raw/current/scripts/actions.lua#L2893-L2902) [清状态](../../../raw/current/scripts/components/burnable.lua#L346-L350)

### 伯尼

| 节点 | 读取位置及作用 |
|---|---|
| `willow_berniesanity_1`、`willow_berniesanity_2` | `bernie_common.isleadercrazy` 保留 `sanity:IsCrazy()` 的原有入口。对应节点已激活时，才额外接受理智比例低于 30% 或 50% 的玩家。未学习的档位不启用自己的阈值，`sanity:IsCrazy()` 和其他已激活档位仍可各自触发。`bernie_inactive` 的唤起扫描和小伯尼的变大判断都复用它。一档与二档按理智比例比较，薇洛 120 上限时相当于低于 36、60 点。[节点](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L215-L238) [阈值](../../../raw/current/scripts/tuning.lua#L7192-L7193) [公共判断](../../../raw/current/scripts/prefabs/bernie_common.lua#L2-L8) [唤起](../../../raw/current/scripts/prefabs/bernie_inactive.lua#L69-L87) [变大门禁](../../../raw/current/scripts/brains/berniebrain.lua#L98-L114) |
| `willow_bernieai`（头脑发热） | `hotheaded` 新增附近敌人触发，落地的伯尼物品可借此唤起小伯尼，小伯尼也可依此变大。检查以伯尼为中心的半径 20，目标需带 `_combat`、`hostile`，另命中 `brightmare`、`lunar_aligned`、`shadow_aligned`、`shadow` 之一，排除玩家和同伴等。大伯尼还用当前领队的此技能扩展自己的嘲讽与选敌条件。[节点](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L228-L250) [技能译名](../../../raw/current/scripts/languages/chinese_s.po#L370350-L370352) [触发范围及标签](../../../raw/current/scripts/prefabs/bernie_common.lua#L12-L24) [大伯尼判断](../../../raw/current/scripts/prefabs/bernie_big.lua#L101-L158) |
| `willow_bernieregen_1/2`、`willow_berniespeed_1/2`、`willow_berniehealth_1/2` | 大伯尼的 `onLeaderChanged` 先查二档，再查一档。自愈每秒 1／2 点，走跑速度和生命上限分别乘 1.15／1.30。刷新时先停旧自愈，重设生命上限后恢复原生命比例。领队加点时，节点回调对其 `bigbernies` 逐个重调此入口。[自愈回调](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L178-L213) [速度回调](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L252-L286) [生命回调](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L306-L338) [数值](../../../raw/current/scripts/tuning.lua#L7186-L7197) [刷新](../../../raw/current/scripts/prefabs/bernie_big.lua#L268-L303) |
| `willow_burnignbernie`（燃烧伯尼） | 沿用注册键中的 `burnign`。大伯尼按领队的已激活节点取得 `canlight` 和 `onlighterlight` 监听。换成未学该节点的领队时，刷新函数会保留先前登记的点火入口。实际收到点火事件时才装上反伤组件，默认反伤 50。20 秒结束时移除反伤组件和 `onreflectdamage` 监听，恢复 `canlight`，点火监听仍在。[节点](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L360-L375) [技能译名](../../../raw/current/scripts/languages/chinese_s.po#L370450-L370452) [开放点火](../../../raw/current/scripts/prefabs/bernie_big.lua#L344-L347) [点火后效果](../../../raw/current/scripts/prefabs/bernie_big.lua#L235-L265) [清理](../../../raw/current/scripts/prefabs/bernie_big.lua#L61-L76) [反伤常量](../../../raw/current/scripts/tuning.lua#L8159) |

### 伯尼锁和亲和锁

`connects` 对应可走的任意前置路径，`locks` 中列出的锁都须打开。`CountTags` 按 `activatedskills` 表中的技能键查找定义，遍历其 `tags` 数组，每个与 `targettag` 相同的条目计 1。同时带 `bernie4` 和 `bernie8` 的节点在两种统计中各计 1。模组在同一节点重复填写同名标签时，每处匹配都会累加。[技能定义转换](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L45-L82) [计数](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L101-L117) [界面门禁](../../../raw/current/scripts/widgets/redux/skilltreebuilder.lua#L679-L701)

| 要开放的节点 | 开锁条件 |
|---|---|
| `willow_berniehealth_1`、`willow_burnignbernie` | 生命一档的锁要求 4 个 `bernie4` 节点，燃烧伯尼的锁要求 8 个 `bernie8` 节点。生命两档计入 `bernie8`。燃烧伯尼节点的标签含 `bernie4`。[四点锁与生命](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L288-L339) [八点锁与燃烧伯尼](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L341-L375) |
| `willow_allegiance_shadow_fire`、`willow_allegiance_shadow_bernie` | 暗影共同锁要求没有已激活的 `lunar_favor` 节点，常规选择时本地 `TheGenericKV` 的 `fuelweaver_killed` 值为字符串 `"1"`。各节点还需通过自己的计数锁，火焰类数 7 个 `lighter`，伯尼类数 6 个 `bernie`。[资格及计数锁](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L379-L443) [双锁关联](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L445-L478) |
| `willow_allegiance_lunar_fire`、`willow_allegiance_lunar_bernie` | 月亮共同锁镜像检查 `shadow_favor` 和 `celestialchampion_killed`。火焰类仍数 7 个 `lighter`，伯尼类仍数 6 个 `bernie`。共同锁在对侧已有技能时先返回 `false`，其余情况下只读界面得到 `"question"`。[资格及计数锁](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L498-L560) [双锁关联](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L563-L596) |

同阵营的第一项亲和激活时给薇洛加 `player_shadow_aligned` 或 `player_lunar_aligned`，按相应标签登记 0.9 倍承伤、对异阵营 1.1 倍伤害。同阵营的另一项已激活时跳过玩家阵营修正的登记。伯尼节点激活时还会给已有大伯尼写入 `should_shrink`，供其 AI 判断缩小。火焰类亲和另接余烬法术，相关攻击由法术实体配置。[暗影回调](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L445-L495) [月亮回调](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L563-L614) [倍率](../../../raw/current/scripts/tuning.lua#L7208-L7211) [缩小判据](../../../raw/current/scripts/brains/berniebigbrain.lua#L106-L109) [缩小状态](../../../raw/current/scripts/brains/berniebigbrain.lua#L155-L158)

大伯尼的 AI 可丢失旧领队，再从附近符合条件的玩家中选择新领队。`SetLeader(nil)` 解除 AI 的领队关联并从旧领队的 `bigbernies` 移除本体。接到新领队时才调用 `onLeaderChanged(leader)`，由它刷新常规属性并调用 `CheckForAllegiances`。[领队候选](../../../raw/current/scripts/brains/berniebigbrain.lua#L69-L104) [更换领队](../../../raw/current/scripts/brains/berniebigbrain.lua#L26-L45) [领队刷新](../../../raw/current/scripts/prefabs/bernie_big.lua#L268-L303)

`CheckForAllegiances` 在当前阵营净变量为 0 且领队已激活伯尼亲和时设置外观与净变量，并配置平面伤害 5、平面防御 15。只有当新领队两项伯尼亲和都未激活时，已有阵营才进入净变量归零、移除平面组件并标记缩小的分支，`onLeaderChanged` 随后清除两组阵营标签和伤害修正。例如暗影大伯尼直接接到已激活月亮伯尼亲和的领队时，刷新会添加月亮标签和修正，保留旧的暗影标签和修正，净变量仍为暗影。[净变量与平面组件](../../../raw/current/scripts/prefabs/bernie_big.lua#L384-L452) [平面数值](../../../raw/current/scripts/tuning.lua#L8156-L8157) [伤害修正增删](../../../raw/current/scripts/prefabs/bernie_big.lua#L306-L342)

## 关键流程

### 以太余烬何时掉落？

1. 薇洛进入活人体后监听世界的 `entity_death` 和 `entity_droploot`。`OnEntityDeath` 记录 `data.afflicter`，目标无 `lootdropper` 或事件带 `explosive` 时直接转交掉落处理。其余目标走 `lootdropper` 发出的 `entity_droploot`。两类事件由游戏分别发送。[挂接及路由](../../../raw/current/scripts/prefabs/willow.lua#L94-L131) [生命事件](../../../raw/current/scripts/components/health.lua#L585-L590) [爆炸事件](../../../raw/current/scripts/components/explosive.lua#L151-L155) [掉落事件](../../../raw/current/scripts/components/lootdropper.lua#L462-L468)
2. `OnEntityDropLoot` 先查本角色的 `willow_embers`、受害者有效且无 `noembertask`。受害者为薇洛自己时走独立分支。其他目标要求薇洛活着、距离在 `WILLOW_EMBERDROP_RANGE`（40）内，且目标已死、正在燃烧、没有 `noember` 并命中生物标签。判断不比较 `afflicter` 和薇洛。爆炸事件能直接进入检查，但调用 `IsValidVictim(victim)` 没有把 `explosive` 传下去，爆炸者仍受其他目标条件约束。[实际门禁](../../../raw/current/scripts/prefabs/willow.lua#L68-L101) [目标标签](../../../raw/current/scripts/prefabs/willow_ember_common.lua#L3-L11) [距离](../../../raw/current/scripts/tuning.lua#L8148)
3. 通过检查后先把 `noembertask` 挂在受害者上，5 秒后移除。另一名附近薇洛处理同一事件时会看到这个标记。掉落量优先查 `epic`（随机 7 或 8），再查 `largecreature`（3），其余 1。生成函数只把记录的伤害来源带到其中一枚余烬；简中实体名为“以太余烬”。[防重入与掉落调用](../../../raw/current/scripts/prefabs/willow.lua#L72-L91) [数量与来源](../../../raw/current/scripts/prefabs/willow_ember_common.lua#L13-L57) [物品译名](../../../raw/current/scripts/languages/chinese_s.po#L354830-L354832)

### 余烬法术从哪里接入？

`willow_embers` 增加角色标签 `ember_master`，供余烬的 `spellbook:CanBeUsedBy` 使用。进物品栏和持有者技能变化后，`willow_ember` 按当前持有者的已激活节点从 `SKILLTREE_SPELL_DEFS` 重建列表。施法各自用 `CheckStackSize` 查库存，执行成功才扣余烬，可从多个库存栈扣除。排查法术未出现时先查持有者技能和标签，已出现却施放失败时再查资源、冷却、目标和施法状态。[节点标签](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L110-L125) [法术书配置](../../../raw/current/scripts/prefabs/willow_ember.lua#L937-L946) [法术书门禁](../../../raw/current/scripts/components/spellbook.lua#L76-L86) [刷新监听](../../../raw/current/scripts/prefabs/willow_ember.lua#L39-L61) [入栏与重建](../../../raw/current/scripts/prefabs/willow_ember.lua#L853-L913) [资源检查及扣除](../../../raw/current/scripts/prefabs/willow_ember.lua#L109-L111) [跨栈消费](../../../raw/current/scripts/prefabs/willow_ember.lua#L131-L193)

| 节点 | 法术成本及生效路径 |
|---|---|
| `willow_embers` | 火焰投掷用 1 枚余烬，在指定位置附近按目标分支解冻、点火、扑除瘴气或添燃料。需添燃料的分支直接给目标调用 `TakeFuelItem(fuel)`，没有传入施法者的身份参数，因此薇洛平时添燃料的 `fuelmaster` 倍率在这里不会套入。[投掷及分支](../../../raw/current/scripts/prefabs/willow_ember.lua#L196-L257) [添燃料倍率](../../../raw/current/scripts/components/fueled.lua#L197-L212) [扣除](../../../raw/current/scripts/prefabs/willow_ember.lua#L411-L419) |
| `willow_fire_burst` | 燃烧术用 4 枚，从施法者周围筛可用目标。筛选保留带 `bigbernie` 与 `canlight` 的盟友。按施法时与目标的距离平方给后续任务排时，任务执行时再检查目标有效性。找不到可安排的目标则返回 `NO_TARGETS`，本次不扣资源。[筛选](../../../raw/current/scripts/prefabs/willow_ember_common.lua#L70-L112) [安排任务](../../../raw/current/scripts/prefabs/willow_ember.lua#L276-L310) [扣除条件](../../../raw/current/scripts/prefabs/willow_ember.lua#L400-L409) |
| `willow_fire_ball` | 火球术用 2 枚，在目标点生成 `emberlight`，由法杖光源工厂按 `EMBER_STAR_DURATION` 管定时熄灭。[生成](../../../raw/current/scripts/prefabs/willow_ember.lua#L312-L319) [扣除](../../../raw/current/scripts/prefabs/willow_ember.lua#L421-L429) 详细的光照和热量行为见 [[reference/prefabs/emberlight|火球]]。[工厂](../../../raw/current/scripts/prefabs/stafflight.lua#L185-L205) |
| `willow_fire_frenzy` | 狂热焚烧用 2 枚，对自己添加 `buff_firefrenzy`，持续 60 秒并可续时。死亡或到期移除状态标签。薇洛的伤害回调在目标已燃烧时才用 1.25 倍。[施法和扣除](../../../raw/current/scripts/prefabs/willow_ember.lua#L390-L398) [扣除条件](../../../raw/current/scripts/prefabs/willow_ember.lua#L457-L465) [状态与续时](../../../raw/current/scripts/prefabs/willow_ember.lua#L1012-L1053) [倍率条件](../../../raw/current/scripts/prefabs/willow.lua#L152-L156) [持续时间和倍率](../../../raw/current/scripts/tuning.lua#L19-L20) [调节项](../../../raw/current/scripts/tuning.lua#L8141-L8142) |
| `willow_allegiance_lunar_fire`、`willow_allegiance_shadow_fire` | 月焰和暗焰分别用 5 枚。月焰要求能开始引导且不能骑乘，生成 `flamethrower_fx`，5 秒或提前停引导结束，冷却 13 秒。暗焰在施法者周围排程生成五团 `willow_shadow_flame`，冷却 8 秒。法术攻击分别由对应 FX 的武器和平面伤害组件实现。[月焰与暗焰回调](../../../raw/current/scripts/prefabs/willow_ember.lua#L321-L387) [施法拒绝与扣除](../../../raw/current/scripts/prefabs/willow_ember.lua#L431-L455) [冷却](../../../raw/current/scripts/tuning.lua#L8162-L8163) [月焰时长](../../../raw/current/scripts/tuning.lua#L8144) [月焰攻击](../../../raw/current/scripts/prefabs/flamethrower_fx.lua#L111-L118) [暗焰攻击](../../../raw/current/scripts/prefabs/willow_flame_fx.lua#L221-L228) 追踪与清理见 [[reference/prefabs/willow_shadow_flame|薇洛暗焰]]。 |

表中消耗取自 `SPELLCOSTS` 所用常量，技能键与法术条目在同一词表绑定，简中菜单文案见 `STRINGS.PYROMANCY`。[消耗键](../../../raw/current/scripts/prefabs/willow_ember.lua#L30-L37) [常量](../../../raw/current/scripts/tuning.lua#L8131-L8136) [条目绑定](../../../raw/current/scripts/prefabs/willow_ember.lua#L629-L641) [简中文案](../../../raw/current/scripts/languages/chinese_s.po#L357775-L357802)

## 常见陷阱与限制

- **卸下打火机时检查引导状态。** 常规卸下回调移除旧装备者的技能监听，`RefreshAttunedSkills(inst, nil)` 保留已有的 `channelcastable`。如果卸下时仍在引导，`equippable:Unequip` 随后发出 `unequipped`，已登记的监听立即停止引导并移除组件。普通卸下后保留的组件会在未学技能者装备并刷新时移除。停止引导取消周期扫描，已经挂在余烬上的拾取任务仍在延迟回调里检查操作者存活，然后尝试交给物品栏。[卸下刷新](../../../raw/current/scripts/prefabs/lighter.lua#L194-L214) [按装备者增删](../../../raw/current/scripts/prefabs/lighter.lua#L113-L158) [卸下事件顺序](../../../raw/current/scripts/components/equippable.lua#L115-L123) [卸下监听](../../../raw/current/scripts/components/channelcastable.lua#L29-L49) [停止与清理](../../../raw/current/scripts/components/channelcastable.lua#L52-L71) [操作者停止路径](../../../raw/current/scripts/components/channelcaster.lua#L75-L99) [打火机停止回调](../../../raw/current/scripts/prefabs/lighter.lua#L80-L93) [拾取计时](../../../raw/current/scripts/prefabs/lighter.lua#L43-L58)
- **区分运行时刷新与可逆的节点回调。** 打火机和余烬监听激活与取消事件可以重算各自数据。`controlled_burner`、`ember_master` 和玩家亲和效果在薇洛树上由 `onactivate` 写入，直接调用 `DeactivateSkill` 时应核对标签和伤害修正是否另有清理。通用节点取消分派只在定义了 `ondeactivate` 时调用该清理回调。[角色标签回调](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L53-L68) [余烬标签回调](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L110-L125) [亲和回调](../../../raw/current/scripts/prefabs/skilltree_willow.lua#L445-L495) [取消分派](../../../raw/current/scripts/components/skilltreeupdater.lua#L121-L129)

## 验证记录

- 源码审阅：2026-12-01，Steam build 26797476，核对三组节点、打火机装备刷新、受控燃烧、余烬掉落与法术入口、伯尼和亲和的主要消费分支。
- 未覆盖：光圈一档传给原生 `net_tinybyte` 后的取值实测、全部法术目标组合，以及强制撤销技能后的完整运行状态。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/index|机制索引]]。
