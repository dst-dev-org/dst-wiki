---
title: "弹弓弹药族（slingshotammo_rock 等 17 种弹药）"
created: "2026-11-11"
updated: "2026-12-20"
type: prefab
summary: "沃尔特弹弓的表驱动弹药族：18 条弹药定义产出 35 个注册（17 个物品＋17 个 _proj 弹体＋trinket_1_proj 弹体）；公共链（发射→OnPreHit→OnHit→命中表现→移除、AOE 与仇恨规则、蓄力/法术增幅/虚空套装加成）写主章节，各弹药伤害、位面、命中效果与技能门禁用表对照。"
aliases: ["slingshotammo_rock", "slingshotammo_gold", "slingshotammo_marble", "slingshotammo_thulecite", "slingshotammo_honey", "slingshotammo_freeze", "slingshotammo_slow", "slingshotammo_poop", "slingshotammo_moonglass", "slingshotammo_dreadstone", "slingshotammo_gunpowder", "slingshotammo_lunarplanthusk", "slingshotammo_purebrilliance", "slingshotammo_horrorfuel", "slingshotammo_gelblob", "slingshotammo_scrapfeather", "slingshotammo_stinger", "trinket_1_proj", "slingshotammo_rock_proj", "slingshotammo_gold_proj", "slingshotammo_marble_proj", "slingshotammo_thulecite_proj", "slingshotammo_honey_proj", "slingshotammo_freeze_proj", "slingshotammo_slow_proj", "slingshotammo_poop_proj", "slingshotammo_moonglass_proj", "slingshotammo_dreadstone_proj", "slingshotammo_gunpowder_proj", "slingshotammo_lunarplanthusk_proj", "slingshotammo_purebrilliance_proj", "slingshotammo_horrorfuel_proj", "slingshotammo_gelblob_proj", "slingshotammo_scrapfeather_proj", "slingshotammo_stinger_proj", "鹅卵石", "黄金弹药", "大理石弹", "诅咒弹药", "黏黏弹", "冰冻弹药", "减速弹药", "便便弹", "月亮弹", "绝望小石", "轰轰弹", "亮茄外壳弹药", "纯粹辉煌弹药", "纯粹恐惧弹药", "恶液弹", "电击废料弹", "针刺弹", "弹弓弹药", "弹弓弹丸", "弹药", "Walter 弹药", "slingshotammo"]
tags: [prefab, item]
size_class: complex
dst_build: "steam-buildid:27519578"
sources: ["prefabs/slingshotammo.lua", "prefabs/slingshotammo_debuffs.lua", "prefabs/trinkets.lua", "prefabs/slingshot.lua", "prefabs/slingshotpart_defs.lua", "componentutil.lua", "components/combat.lua", "components/projectile.lua", "containers.lua", "fx.lua", "recipes.lua", "tuning.lua", "standardcomponents.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 弹弓弹药族（slingshotammo_rock 等 17 种弹药）

## 快速判断

- 职责与适用：弹弓（[[reference/prefabs/ranged-weapons|远程手持武器族]] 的 slingshot 五变体）专用弹药。`slingshotammo.lua` 用 local 表 `ammo` 的 18 条定义表驱动出 **35 个注册**：17 条常规定义各产出 1 个物品＋1 个 `"_proj"` 弹体；`trinket_1` 标 `no_inv_item` 只产出 `trinket_1_proj` 弹体（物品本体在 trinkets.lua）。公共工厂分界与差异对照是本页主体。[表驱动循环](../../../raw/current/scripts/prefabs/slingshotammo.lua#L1567-L1585)
- 优先使用：查"某种弹药打中会怎样/多少伤害"看下文弹药定义表；想加弹药按"表条目 → AddAmmoPrefab 循环"结构抄（注意同步 slingshot.lua 的 SCRAPBOOK_DEPS）；改数值用 `AddPrefabPostInit` 改对应注册的组件。[工厂](../../../raw/current/scripts/prefabs/slingshotammo.lua#L1569-L1584)、[SCRAPBOOK_DEPS 备注](../../../raw/current/scripts/prefabs/slingshotammo.lua#L1361-L1361)
- 重要副作用：命中效果全在 `ammo_def.onhit`／`onprehit` 回调（表）；公共链含"目标正与第三者互殴就不拉仇恨"（4 秒窗）、魔法增幅 AOE、弹尾 FX、命中表现生成与弹体自删。[OnHit 链](../../../raw/current/scripts/prefabs/slingshotammo.lua#L89-L109)、[仇恨豁免](../../../raw/current/scripts/prefabs/slingshotammo.lua#L64-L70)
- 修改边界：`ammo` 表与效果回调都是 local，模组只能对成品注册做 postinit；弹体 `persists=false` 不入存档；命中表现（`slingshotammo_hitfx_*` 18 注册）归 [[reference/prefabs/slingshotammo_hitfx_rock]]，AOE 色圈归 [[reference/prefabs/slingshot_ice_aoe_fx]]，纯辉煌 mark 归 [[reference/prefabs/slingshotammo_purebrilliance_debuff_fx]]；蓄力/改装/扣弹的装备侧归 ranged-weapons。

## 注册与构造

表驱动：循环先按 `symbol` 推导命中表现名 `impactfx`，非 `no_inv_item` 注册物品（依赖 `名字.."_proj"`），再注册 `名字.."_proj"` 弹体（依赖 impactfx＋自定义 prefabs）。[循环](../../../raw/current/scripts/prefabs/slingshotammo.lua#L1573-L1585)

### 物品工厂（inv_fn）与弹体工厂（projectile_fn）分界

| 工厂 | 公共端（联网/预置） | 主模拟 | 证据 |
|---|---|---|---|
| `inv_fn` 物品 | bank/build `slingshotammo`＋自定义 idle 动画或符号覆盖＋tags `slingshotammo`/`reloaditem_ammo`＋元素系换 `molebait`（否则 small 漂浮）＋`REQUIRED_SKILL` | reloaditem＋tradable＋stackable(120, `STACK_SIZE_PELLET`)＋inspectable＋inventoryitem（元素系 `SetSinks(true)` 沉水）＋元素系 edible(`FOODTYPE.ELEMENTAL`, hunger 1)＋元素系 bait＋hauntable（只弹飞）＋fuel(便便弹 4.5)＋ammoloaded/unloaded 事件（冰弹） | [物品工厂](../../../raw/current/scripts/prefabs/slingshotammo.lua#L1266-L1359)、[标签与元素分支](../../../raw/current/scripts/prefabs/slingshotammo.lua#L1293-L1300)、[组件段](../../../raw/current/scripts/prefabs/slingshotammo.lua#L1320-L1352) |
| `projectile_fn` 弹体 | 同 bank/build＋spin_loop 动画＋tag `projectile`＋自定义 tags＋`hastail` net_bool（尾焰）＋updatelooper | weapon(`SetDamage(damage)`)＋projectile(speed 25、hitdist 1.5、range 30、`has_damage_set`)＋planardamage/damagetypebonus（定义有则挂）＋4 个 setter（骑乘高架、蓄力倍率、法术增幅、虚空加成）；`persists=false` | [弹体工厂](../../../raw/current/scripts/prefabs/slingshotammo.lua#L1173-L1262)、[武器投射配置](../../../raw/current/scripts/prefabs/slingshotammo.lua#L1243-L1255)、[setter 注册](../../../raw/current/scripts/prefabs/slingshotammo.lua#L1224-L1229) |

### 弹药定义表（18 条定义 → 差异全在此）

伤害列为源码值（wilson_attack=34）；"元素系"＝有 edible/bait/沉水/molebait。门禁列 pebblemaker 为 Walter 专属 builder_tag，其余为技能树 builder_skill（弹药配方一律 ×20/次，gelblob ×10；`walter_ammo_efficiency` 技能 ×1.5）。[配方段](../../../raw/current/scripts/recipes.lua#L214-L231)、[数量加成](../../../raw/current/scripts/recipes.lua#L199-L210)

| 注册名（物品） | 简中名（.po） | 伤害/位面 | 命中效果（onhit/onprehit） | 门禁 |
|---|---|---|---|---|
| `slingshotammo_rock` | 鹅卵石 Pebbles | 17（×0.5），元素系 | 无特殊回调 | pebblemaker，TECH.NONE |
| `slingshotammo_gold` | 黄金弹药 Gold Rounds | 34（×1），元素系 | 无特殊回调 | pebblemaker，SCIENCE_ONE |
| `slingshotammo_marble` | 大理石弹 Marbles | 51（×1.5），元素系 | 无特殊回调 | pebblemaker，SCIENCE_TWO |
| `slingshotammo_thulecite` | 诅咒弹药 Cursed Rounds | 51（×1.5），元素系 | 未增幅：0.5（＋幸运×0.2）掷运召 `shadowtentacle`（owner=攻击者）；增幅：3.5 圈次级候选（过 AOE 筛选＋可被打检查、排除原目标）为空时按 0.5（＋幸运×0.2）掷运只试原目标，有候选时先无条件试原目标，再取 floor(候选数/2) 个名额——0.25（＋幸运×0.2）掷运只执行一次、成功加 1 名额——候选不放回抽取；每次生成尝试需找到可行走落点，找不到则该次不生成 | pebblemaker，ANCIENT_TWO（遗迹站） |
| `slingshotammo_honey` | 黏黏弹 Stickies | 0 | 8 秒蜜痕：挂 `honey_ammo_afflicted`、移速×0.4、每秒落 `honey_trail` | walter_ammo_utility |
| `slingshotammo_freeze` | 冰冻弹药 Freeze Rounds | 0，元素系 | 灭火/拍闷烧＋freezable +2 冷量；装弹时给弹弓 `extinguisher` 标签；可增幅 | pebblemaker，MAGIC_TWO |
| `slingshotammo_slow` | 减速弹药 Slow-Down Rounds | 17（×0.5），元素系 | 最多 3 层、每层移速×2/3，30 秒衰减；与恶液弹互斥；可增幅 | pebblemaker，MAGIC_THREE |
| `slingshotammo_poop` | 便便弹 Poop Pellets | 0 | 分心：目标未锁定或正锁攻击者时清目标（epic 除外）；fuelvalue=4.5 | pebblemaker，SCIENCE_ONE |
| `slingshotammo_moonglass` | 月亮弹 Moonshots | 51（×1.5） | 落点 AOE 伤害 34、半径 2.75 | walter_ammo_shattershots，CELESTIAL_THREE（月亮站） |
| `slingshotammo_dreadstone` | 绝望小石 Dread Pebbles | 58（×2−10）＋位面 10，对 lunar_aligned ×1.1；元素系 | 50%（＋幸运×0.25）弹回一发可拾弹药（同款自动并堆）；虚空套装达成（手柄＋当前持有者戴 voidclothhat）时武器值 ×1.1、位面＋5 | walter_ammo_lucky |
| `slingshotammo_gunpowder` | 轰轰弹 Kablooies | 59.5（×1.75） | 5 秒尘土层每层＋5% 暴击率；暴击 ×2 伤＋半径 3 伤害 AOE＋爆炸 FX＋以命中目标为中心对 20 内玩家摇屏（越近越强；仅表现，不影响伤害半径） | walter_ammo_lucky |
| `slingshotammo_lunarplanthusk` | 亮茄外壳弹药 Brightshade Husk Rounds | 38（×2−30）＋位面 30，对 shadow_aligned ×1.1 | 6 秒窗口内计数（1–4 随机）到点召 `lunarplanttentacle` | walter_ammo_lunar，LUNARFORGING_TWO（月亮锻造站） |
| `slingshotammo_purebrilliance` | 纯粹辉煌弹药 Pure Brilliance Rounds | 34＋位面 20，对 shadow_aligned ×1.1 | 挂 30 秒"辉煌闪现" mark（受位面攻击反受位面 5 伤）；可增幅 | walter_ammo_lunar，LUNARFORGING_TWO |
| `slingshotammo_horrorfuel` | 纯粹恐惧弹药 Pure Horror Rounds | 17（×0.5）＋位面 20，对 lunar_aligned ×1.1 | 最多 4 层、每秒 1 跳的 7 跳幻影 DoT（虚空套装达成 9 跳）；虚空套装达成时武器值 ×1.1、位面＋5；可增幅 | walter_ammo_shadow，SHADOWFORGING_TWO（暗影锻造站） |
| `slingshotammo_gelblob` | 恶液弹 Ickies | 0 | 60 秒贴地恶液（`gelblob_small_fx`）黏滞减速；与减速弹互斥；配方消耗恶液罐可返空瓶 | walter_ammo_shadow，SHADOWFORGING_TWO，×10 |
| `slingshotammo_scrapfeather` | 电击废料弹 Shockscrap Shots | 39.1（×1.15） | 电伤倍率＝1.2＋0.7×GetWetMultiplier()（weapon:SetElectric）——干燥 1.2、全湿 1.9、电免疫跳过电项；再受其余战斗修正＋电火花 | walter_ammo_utility |
| `slingshotammo_stinger` | 针刺弹 Stinger Zingers | 25.5（×0.75） | 落点 AOE 伤害 17、半径 2 | walter_ammo_shattershots |
| `trinket_1_proj`（仅弹体） | 熔化的弹珠 Melty Marbles（物品为 trinket_1） | 59.5（×1.75） | 无特殊回调；`no_inv_item`，物品本体由 trinkets.lua 注册并打同一套弹弓标签 | 装填判定在 trinkets.lua（非 pebblemaker/技能，物品自带 `slingshotammo`/`reloaditem_ammo` 标签＋reloaditem 组件） |

名称经简中 .po `msgctxt` 逐键核验（[弹药键组](../../../raw/current/scripts/languages/chinese_s.po#L352270-L352362)、[trinket_1](../../../raw/current/scripts/languages/chinese_s.po#L353400-L353402)）；命中表现注册名按 `symbol` 推导（无 symbol 用 rock）。[推导](../../../raw/current/scripts/prefabs/slingshotammo.lua#L1574-L1574)

## 公共命中链（所有弹体共用）

1. **发射**：弹弓装弹把 `weapon:SetProjectile(<弹药>_proj)`，攻击时生成弹体并 `Throw`；`OnThrown` 里回调 `onlaunch`（gunpowder 专属音效），若目标带 `CLASSIFIED` 标签（假目标）改挂沿途扫描的 skillshot：hitdist 收窄为 0.7，每帧 4 单位广搜候选，再验与候选的三维距＜其物理半径＋0.7 且可选中/可被打/非盟友，首个达标者才 `Hit`——处于 4 内但接触半径外的候选不命中。[OnThrown](../../../raw/current/scripts/prefabs/slingshotammo.lua#L1124-L1136)、[扫描与命中](../../../raw/current/scripts/prefabs/slingshotammo.lua#L1095-L1122)、[装弹侧](../../../raw/current/scripts/prefabs/slingshot.lua#L397-L403)
2. **OnPreHit**：回调 `onprehit`（仅 gunpowder 用于暴击判定）→ `no_aggro` 成立时 `SetShouldAvoidAggro`（不拉仇恨）：目标当前锁定第三者（≠本弹攻击者）、对方有效存活，且"被当前目标攻击"的时间戳距今 <4 秒——即正与第三者活跃互殴的 4 秒窗。[OnPreHit](../../../raw/current/scripts/prefabs/slingshotammo.lua#L79-L87)、[时间戳语义](../../../raw/current/scripts/components/combat.lua#L733-L735)
3. **OnHit**：回调 `ammo_def.onhit` → `ImpactFx` 生成命中表现（`inst.noimpactfx` 时抑制，gunpowder 暴击置位）→ 清 aggro 豁免 → 弹体 Remove。命中伤害本身走 weapon/projectile→combat 链：弹体提供武器基础值，命中仍以持有者为攻击者进 CalcDamage——人物倍率、外部倍率、加算伤害与攻击者位面伤害照常参与；`damage=nil` 的 4 种只断言基础常规伤害为 0。[OnHit](../../../raw/current/scripts/prefabs/slingshotammo.lua#L89-L109)、[Projectile:Hit](../../../raw/current/scripts/components/projectile.lua#L236-L266)、[CalcDamage](../../../raw/current/scripts/components/combat.lua#L871-L963)
4. **AOE 结算**：效果型 `DoAOECallback`（增幅圈）/伤害型 `DoAOEDamage` 共用两步筛选——先按 radius＋3 广搜（`AOE_RADIUS_PADDING`，只扩筛不放伤），候选须 `_combat`+`_health`、排除 INLIMBO/noattack/flight/invisible/playerghost/**companion/player/wall**（PVP 世界只去掉后三个）；再逐个验非原目标、可选中、可被打、非盟友，且与圈心距离＜radius＋目标物理半径——广搜外圈不达精筛的不结算。[效果型](../../../raw/current/scripts/prefabs/slingshotammo.lua#L17-L37)、[伤害型](../../../raw/current/scripts/prefabs/slingshotammo.lua#L411-L441)
5. **弹体加成 setter**（由弹弓在发射时调用）：骑乘 `SetHighProjectile`；蓄力 `SetChargedMultiplier(k²)`（伤害至多 ×2、速度 ×1.25）；`SetMagicAmplified`（仅 5 种 `canmagicamp` 生效）；`SetVoidBonus`（dreadstone/horrorfuel）——弹弓 `voidbonusenabled` 置位才注入，该标记由虚空手柄安装时接线（监听当前持有者 equip/unequip）控制：持有者头部戴 `voidclothhat` 置位、卸下头部或换戴其他头盔清除；达成时武器值 ×1.1、位面＋5，horrorfuel 跳数上限 7→9。[setter](../../../raw/current/scripts/prefabs/slingshotammo.lua#L1138-L1171)、[发射注入](../../../raw/current/scripts/prefabs/slingshot.lua#L370-L371)、[头部监听](../../../raw/current/scripts/prefabs/slingshotpart_defs.lua#L337-L358)、[手柄接线](../../../raw/current/scripts/prefabs/slingshotpart_defs.lua#L371-L389)

**法术增幅**：增幅 AOE 半径统一 3.5（`SLINGSHOT_MAGIC_AMP_RANGE`），效果回调换成 AOE 版并生成对应颜色的 `slingshot_aoe_fx` 色圈（表现归 [[reference/prefabs/slingshot_ice_aoe_fx]]）。增幅只发生在 slingshot2ex 的 CASTAOE 副手特殊射击（槽 2 弹药），普通射击永远不增幅。[增幅圈](../../../raw/current/scripts/prefabs/slingshotammo.lua#L149-L187)、[半径键](../../../raw/current/scripts/tuning.lua#L4932)

**弹尾**：`hastail` net_bool 置位（蓄力/增幅）时客户端与服务端各挂尾焰更新，非专服从 `spin_loop` 符号位置生成随机尾迹。[尾焰](../../../raw/current/scripts/prefabs/slingshotammo.lua#L1040-L1093)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：weapon／projectile | 弹体承载伤害与飞行：damage 来自定义表（武器基础值，仍以持有者为攻击者进战斗结算）、射程 30/命中距 1.5/速度 25；`has_damage_set` 只决定命中时用弹体自身 weapon 还是投掷实体当武器，不是人物加成豁免 | 主模拟；`onprehit/onhit/onmiss/onthrown` 四回调 | [配置](../../../raw/current/scripts/prefabs/slingshotammo.lua#L1243-L1255)、[Hit 的攻击者选取](../../../raw/current/scripts/components/projectile.lua#L236-L246)、[[reference/components/weapon]]、[[reference/components/projectile]] |
| 组件：planardamage／damagetypebonus | 位面弹（dreadstone 10／lunarplanthusk 30／purebrilliance 20／horrorfuel 20）与对系加成（lunar/shadow_aligned ×1.1） | 主模拟；定义有 `planar`/`damagetypebonus` 才挂 | [挂载](../../../raw/current/scripts/prefabs/slingshotammo.lua#L1231-L1241)、[键值](../../../raw/current/scripts/tuning.lua#L4903-L4922) |
| 组件：edible／bait（元素系 7 种） | rock/gold/marble/thulecite/freeze/slow/dreadstone 可被吃（ELEMENTAL，hunger 1、health 走默认 10）且是鼹鼠饵——蛞蝓龟（食 ELEMENTAL）会捡吃弹药 | 主模拟；物品态沉水 | [edible 分支](../../../raw/current/scripts/prefabs/slingshotammo.lua#L1323-L1327)、[[reference/prefabs/slurtleslime|蛞蝓龟黏液（食性）]] |
| 组件：fuel（便便弹） | `fuelvalue = MED_FUEL/10`＝4.5 | 主模拟；作燃料时为 1/10 便便值 | [fuel 分支](../../../raw/current/scripts/prefabs/slingshotammo.lua#L1343-L1346)、[键](../../../raw/current/scripts/tuning.lua#L1685) |
| 作祟：hauntable | 物品 `MakeHauntableLaunch`——作祟弹飞（helper 无点燃段） | 主模拟；回调不抽概率 | [挂载](../../../raw/current/scripts/prefabs/slingshotammo.lua#L1341-L1341)、[[reference/components/explosive|同类 helper 对照]] |
| Debuff 载体：`slingshotammo_purebrilliance_debuff` | purebrilliance 命中 `AddDebuff("ammo_purebrilliance_mark", ...)`：30 秒 mark、受位面攻击反受位面 5（对 shadow ×1.1）、重复命中只刷新 | 主模拟非联网实体；mark/FX 分工与注册细节归 [[reference/prefabs/slingshotammo_purebrilliance_debuff_fx|辉煌闪现 FX 页]] | [挂 mark](../../../raw/current/scripts/prefabs/slingshotammo.lua#L841-L851)、[载体工厂](../../../raw/current/scripts/prefabs/slingshotammo_debuffs.lua#L227-L268) |
| 关联 Prefab：`shadowtentacle` | thulecite 命中掷运生成（owner=攻击者、`SetTarget` 目标；每次生成尝试先找可行走落点，找不到不生成） | 主模拟；基础 0.5（`SHADOW_TENTACLE_SLINGSHOTAMMO_CHANCE`）；增幅有次级候选时原目标无条件 1 次＋floor(候选数/2) 个名额（0.25 附加掷运只执行一次），候选不放回抽取 | [生成与计数](../../../raw/current/scripts/prefabs/slingshotammo.lua#L115-L187)、[键值](../../../raw/current/scripts/tuning.lua#L9367-L9368)；生物本体 Wiki 待建 |
| 关联 Prefab：`lunarplanttentacle` | lunarplanthusk 计数到点生成（owner=攻击者、quickattack 状态） | 主模拟；6 秒窗口、计数 1–4（重置 3–5） | [生成](../../../raw/current/scripts/prefabs/slingshotammo.lua#L890-L920)；[[reference/prefabs/lunarplant-tools#亮茄触手|亮茄触手]] |
| 关联 Prefab：`honey_trail`／`gelblob_small_fx`／`ocean_splash_ripple1/2`／`shatter` | honey/gelblob 的地面残留与落水涟漪、freeze 对无 freezable 目标的碎裂 FX | 主模拟生成、表现归各自 FX 页（多数 Wiki 待建） | [honey](../../../raw/current/scripts/prefabs/slingshotammo.lua#L204-L213)、[gelblob](../../../raw/current/scripts/prefabs/slingshotammo.lua#L665-L676)、[freeze 兜底](../../../raw/current/scripts/prefabs/slingshotammo.lua#L287-L289) |
| 关联 Prefab：`slingshotammo_gunpowder_explode` | gunpowder 暴击 AOE 的爆炸表现 | 主模拟；注册与动画归 [[reference/prefabs/explode_small]] | [spawn](../../../raw/current/scripts/prefabs/slingshotammo.lua#L810-L815)、[FX 注册](../../../raw/current/scripts/prefabs/explode_small.lua#L147-L164) |
| 关联 Prefab：`electrichitsparks` | scrapfeather 命中电火花 | 主模拟 | [spawn](../../../raw/current/scripts/prefabs/slingshotammo.lua#L763-L765) |
| 消费者：slingshot（装备侧） | 装弹 `SetProjectile(<名>_proj)`；发射后从弹舱拆 1 发并 `Remove`（拟态皮筋可免扣）；增幅/蓄力/虚空加成经 setter 注入 | 主模拟；装备/改装/技能全链归 [[reference/prefabs/ranged-weapons]] | [扣弹](../../../raw/current/scripts/prefabs/slingshot.lua#L361-L395)、[setter 注入](../../../raw/current/scripts/prefabs/slingshot.lua#L361-L378) |
| 消费者：trinkets.lua | `EXTRA_DATA[1]` 只有 trinket_1（熔化的弹珠）是弹弓弹药：打 `slingshotammo`/`reloaditem_ammo` 标签＋reloaditem 组件＋声明 `trinket_1_proj` 依赖 | 主模拟判定、公共端标签 | [EXTRA_DATA](../../../raw/current/scripts/prefabs/trinkets.lua#L80-L84)、[标签](../../../raw/current/scripts/prefabs/trinkets.lua#L121-L123) |
| 消费者：掷运系统 | thulecite/dreadstone/gunpowder 的概率走 `TryLuckRoll`＋LuckFormulas（幸运为正加成、否则用基础概率） | 主模拟；攻击者幸运值 | [TryLuckRoll](../../../raw/current/scripts/componentutil.lua#L2237-L2249)、[CriticalStrike](../../../raw/current/scripts/componentutil.lua#L2139-L2139)、[ShadowTentacleSpawn](../../../raw/current/scripts/componentutil.lua#L2169-L2169) |
| 资源：anim | `slingshotammo.zip`（各弹药 idle/spin）＋`slingshot_streaks.zip`（尾迹） | 原版资源静态声明 | [资源声明](../../../raw/current/scripts/prefabs/slingshotammo.lua#L3-L7) |

## 典型接入

### 调整某种弹药的伤害与命中效果

- 前提与选择：`modmain.lua` 对**弹体注册**做 postinit——伤害与位面都挂在 `_proj` 上（物品形态只是库存件）；TUNING 改动覆盖所有同类弹，组件覆盖只影响该注册。
- 生效与撤销：postinit 在实体构造时执行，weapon/planardamage 仅主模拟；改 `damage` 改的是武器基础值，命中时仍以持有者为攻击者按人物倍率/加成结算（见公共命中链第 3 步）。

```lua
-- modmain.lua：把鹅卵石弹改成 25 伤并补 5 点位面
AddPrefabPostInit("slingshotammo_rock_proj", function(inst)
    if GLOBAL.TheWorld == nil or not GLOBAL.TheWorld.ismastersim then
        return -- weapon/planardamage 仅主模拟
    end
    inst.components.weapon:SetDamage(25)
    if inst.components.planardamage == nil then
        inst:AddComponent("planardamage")
    end
    inst.components.planardamage:SetBaseDamage(5)
end)
```

- 调整与验证：伤害单位为生命值/发；蓄力倍率（×2 上限）会再乘在改后伤害上；给元素系弹加回调时注意 `impactfx`/AOE 排除表沿用公共实现，自定义排除需另写回调。

## 常见陷阱与限制

- **误区：所有弹药都能造成伤害**：honey/freeze/poop/gelblob 的 `damage=nil` 只断言基础常规伤害为 0（`(basedamage or 0)`＝0）——命中仍进持有者结算，持有者的加算伤害等加成照常叠加，并非绝对 0 伤；数值对照别按"低伤弹"处理。[CalcDamage](../../../raw/current/scripts/components/combat.lua#L871-L963)
- **边界：gunpowder 暴击需要先"上尘土"**：目标身上没有 `_slingshot_gunpowder` 状态（5 秒超时）时 OnPreHit 不掷运；每命中一层＋5% 暴击率，暴击后清层——首发永远不暴击。[尘土层](../../../raw/current/scripts/prefabs/slingshotammo.lua#L797-L833)
- **边界：AOE 的玩家/伙伴/墙排除随 PVP 开关变化**：非 PVP 排除 `player/companion/wall`，PVP 世界不排除——增幅圈和 AOE 弹在 PVP 下会打到玩家与墙体（伤害型；命中仍验距离＜radius＋目标物理半径，外扩 3 只用于广搜）；效果型 AOE 的回调自己再筛可打性。[排除表](../../../raw/current/scripts/prefabs/slingshotammo.lua#L11-L15)
- **边界：Slow 与 GelBlob 互斥**：源码注释明示不叠加；减速乘区在恶液存在时被 `CAREFUL_SPEED_MOD` 拉回 1，两套状态各自有 task/标记位清理。[注释](../../../raw/current/scripts/prefabs/slingshotammo.lua#L314-L314)、[乘区](../../../raw/current/scripts/prefabs/slingshotammo.lua#L316-L327)
- **边界：trinket_1 的"物品"不在本文件**：弹体注册在本文件（no_inv_item），熔化的弹珠物品本体在 trinkets.lua 且无 skill/pebblemaker 门禁——谁都装得进弹弓；新弹药别忘了同步 slingshot.lua 的 SCRAPBOOK_DEPS，否则图鉴缺依赖。[trinket 物品](../../../raw/current/scripts/prefabs/trinkets.lua#L80-L84)、[SCRAPBOOK_DEPS 备注](../../../raw/current/scripts/prefabs/slingshotammo.lua#L1361-L1361)
- **边界：弹体不回收、不入存档**：命中/Miss 后弹体 Remove，`persists=false`；dreadstone 的"回收弹"是命中时新生成的物品态注册，不是同一弹体飞回来。[OnMiss](../../../raw/current/scripts/prefabs/slingshotammo.lua#L986-L988)、[回收生成](../../../raw/current/scripts/prefabs/slingshotammo.lua#L967-L977)
- **边界：元素系弹药会被吃**：7 种元素弹可食用（+1 饥饿/+10 血）且 tag `molebait`；蛞蝓龟食 ELEMENTAL、鼹鼠偷拾都适用——放地上会被"回收"。[edible 默认](../../../raw/current/scripts/prefabs/slingshotammo.lua#L1323-L1327)
- **边界：配方门禁与装填门禁是两层**：配方走 pebblemaker（Walter 专属 tag）或 builder_skill；弹舱 `itemtestfn` 还按 `REQUIRED_SKILL` 校验**开启弹舱者**（containers.lua L1519-1538，slingshot 五变体共用）——主模拟取第一个开舱者、客户端仅在本地玩家打开容器时有 owner；无 owner（读档、换框替换弹弓）时跳过技能判定、仍校验弹药标签。10 种技能弹（honey/scrapfeather、moonglass/stinger、dreadstone/gunpowder、lunarplanthusk/purebrilliance、horrorfuel/gelblob）在有开舱者且技能未激活时装不进弹舱；无装填门禁的仅 pebblemaker 系 7 种（rock/gold/marble/poop/freeze/slow/thulecite）＋trinket_1。18 个 hitfx 表现（17 常规弹体＋trinket_1_proj 杂件弹体）按 symbol 推导、与两层门禁无关。[配方门禁](../../../raw/current/scripts/recipes.lua#L214-L231)、[装填校验](../../../raw/current/scripts/containers.lua#L1519-L1538)、[SHOT_TYPES 18 项](../../../raw/current/scripts/fx.lua#L3780-L3800)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。MakeHauntableLaunch 只接收 inst，直接注册抛飞回调，不再按概率决定是否调用 Launch。仅静态核对，未实机测试。
- 源码审阅：2026-11-11／2026-11-15 复核，Steam buildid 26474873。逐行实读 slingshotammo.lua 全文（1587 行：18 条定义→35 注册枚举、两工厂分界、17 条效果回调、AOE/仇恨/尾焰/蓄力/增幅接线）；slingshotammo_debuffs.lua 纯辉煌 mark 段对照 [[reference/prefabs/slingshotammo_purebrilliance_debuff_fx]] 既有核验；slingshot.lua 装弹/扣弹/增幅置位段、slingshotpart_defs voidcloth 手柄与头部装备监听、trinkets.lua trinket_1 段；combat CalcDamage 与 projectile:Hit 的伤害结算链（人物倍率仍生效）、containers 装填校验开舱者分支、fx SHOT_TYPES 18 项、weapon SetElectric 湿度加算、thulecite 增幅触手计数、gunpowder 暴击镜头距离门槛（2026-11-15 复核）；recipes 17 条弹药配方与 efficiency 数量；tuning 弹弓全键与 luck 键；componentutil TryLuckRoll/LuckFormulas/GetEntityLuckChance 兜底；standardcomponents MakeHauntableLaunch；.po 17 名称键＋trinket_1。装备侧/射击 SG 复用 [[reference/prefabs/ranged-weapons]] 既有核验不重写。未覆盖：SGwilson `slingshot` 射击状态帧级、slingshot_aoe_fx/honey_trail/gelblob_small_fx 的 FX 内部（表现页）、horrorfuel debuff deflectable 反弹细节、shadowtentacle/lunarplanttentacle 生物本体页、`SLINGSHOT_AMMO_SHADOWTENTACLE_CHANCE`(tuning L4867) 为疑似废弃键（代码实际用 L9332 键）。
- 游戏运行：未运行。全部数值为源码值（wilson_attack=34 推导值随表列出）。
- 结构检查：validate_page.py 通过（见交付回报）。

复杂档理由：35 个注册（17 物品＋18 弹体）与 17 条互异命中效果需同页对照；蓄力/增幅/虚空加成三条公共 setter 链与装备侧、debuff 载体、掷运系统交叉，拆页会破坏"选弹药"查询的一表性。

相关：[[reference/prefabs/ranged-weapons|弹弓装备侧]]、[[reference/prefabs/slingshotammo_hitfx_rock|命中表现]]、[[reference/prefabs/slingshot_ice_aoe_fx|增幅色圈]]、[[reference/prefabs/slingshotammo_purebrilliance_debuff_fx|辉煌闪现 mark]]、[[reference/prefabs/explosives|火药（轰轰弹食材）]]、[[reference/prefabs/cannonball|炮弹]]。

- 同批配件：[[reference/prefabs/slingshot-accessories|弹药袋与弹弓部件]]

返回 [[index/reference/prefabs/ammo-sailing-index|弹药、航海补给与投放]]、[[index/reference/prefabs/index|Prefab 索引]]。
