---
title: "巨型作物 heavy 持握（oversized／waxed／rotten 三变体工厂）"
created: "2026-11-07"
updated: "2026-12-20"
type: prefab
size_class: standard
summary: "14 种巨型作物的普通、腐烂、打蜡三态及 42 个注册，逐种列出简中名、保鲜期和称重区间，并区分农田植株腐烂、离株腐烂、蜂蜡转换、运送和锤碎结算。"
aliases: ["oversized","waxed","rotten","veggies 巨型作物","巨型作物","超大作物","打蜡巨型作物","腐烂巨型作物","Trophy Scale 巨型作物","巨型作物腐烂后变成什么","巨型作物称重","巨型作物怎么敲碎","carrot_oversized","carrot_oversized_rotten","carrot_oversized_waxed","巨型胡萝卜","巨型腐烂胡萝卜","打过蜡的 巨型胡萝卜","corn_oversized","corn_oversized_rotten","corn_oversized_waxed","巨型玉米","巨型腐烂玉米","打过蜡的 巨型玉米","potato_oversized","potato_oversized_rotten","potato_oversized_waxed","巨型土豆","巨型腐烂土豆","打过蜡的 巨型土豆","pumpkin_oversized","pumpkin_oversized_rotten","pumpkin_oversized_waxed","巨型南瓜","巨型腐烂南瓜","打过蜡的 巨型南瓜","asparagus_oversized","asparagus_oversized_rotten","asparagus_oversized_waxed","巨型芦笋","巨型腐烂芦笋","打过蜡的 巨型芦笋","garlic_oversized","garlic_oversized_rotten","garlic_oversized_waxed","巨型大蒜","巨型腐烂大蒜","打过蜡的 巨型大蒜","onion_oversized","onion_oversized_rotten","onion_oversized_waxed","巨型洋葱","巨型腐烂洋葱","打过蜡的 巨型洋葱","pepper_oversized","pepper_oversized_rotten","pepper_oversized_waxed","巨型辣椒","巨型腐烂辣椒","打过蜡的 巨型辣椒","dragonfruit_oversized","dragonfruit_oversized_rotten","dragonfruit_oversized_waxed","巨型火龙果","巨型腐烂火龙果","打过蜡的 巨型火龙果","durian_oversized","durian_oversized_rotten","durian_oversized_waxed","巨型榴莲","巨型腐烂榴莲","打过蜡的 巨型榴莲","eggplant_oversized","eggplant_oversized_rotten","eggplant_oversized_waxed","巨型茄子","巨型腐烂茄子","打过蜡的 巨型茄子","pomegranate_oversized","pomegranate_oversized_rotten","pomegranate_oversized_waxed","巨型石榴","巨型腐烂石榴","打过蜡的 巨型石榴","tomato_oversized","tomato_oversized_rotten","tomato_oversized_waxed","巨型番茄","巨型腐烂番茄","打过蜡的 巨型番茄","watermelon_oversized","watermelon_oversized_rotten","watermelon_oversized_waxed","巨型西瓜","巨型腐烂西瓜","打过蜡的 巨型西瓜"]
tags: [prefab, item, equipment]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/veggies.lua", "prefabs/farm_plant_defs.lua", "prefabs/farm_plants.lua", "prefabs/beeswax.lua", "prefabs/trophyscale_oversizedveggies.lua", "components/equippable.lua", "components/inventory.lua", "components/inventoryitem.lua", "components/heavyobstaclephysics.lua", "components/perishable.lua", "components/waxable.lua", "components/wax.lua", "components/weighable.lua", "components/trophyscale.lua", "components/mightygym.lua", "components/symbolswapdata.lua", "components/workable.lua", "components/lootdropper.lua", "components/pickable.lua", "components/pumpkincarvable.lua", "components/inspectable.lua", "components/burnable.lua", "actions.lua", "componentactions.lua", "entityscript.lua", "widgets/hoverer.lua", "widgets/itemtile.lua", "stringutil.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 巨型作物 heavy 持握（oversized／waxed／rotten 三变体工厂）

## 快速判断

- 14 种有种子蔬菜各有普通巨型、巨型腐烂、打过蜡的巨型三件可搬运重物。查精确注册、简中名、基础重量和保鲜期见[逐作物登记](#逐作物登记)。
- 成熟巨型植株收获时给普通巨型产物。植株若留在地里腐烂，收获取得腐烂掉落清单。采收后的普通巨型重物若届满，按地面、持有者或健身架分支结算。[农田收获](#从植株到巨型产物)、[腐烂三分支](#腐烂三分支)
- 三态都占 BODY 槽，基础步速倍率 0.15。普通巨型可以称重或涂蜂蜡，蜡制重物可长期摆放，腐烂重物可采取腐烂战利品。[搬运](#装备与-heavy-物理)、[打蜡和称重](#打蜡换手与称重)、[锤击和采摘](#工作与战利品)
- 本页负责离株的巨型重物及其获得。普通作物的生熟物品、农田植株与专用种子见各自入口。[[reference/prefabs/farm-crops-staple]]、[[reference/prefabs/farm-crops-spice]]、[[reference/prefabs/farm-crops-fruit]]、[[reference/prefabs/farm-plants]]、[[reference/prefabs/farm-crop-seeds]]

## 注册与构造

`MakeVeggie` 遍历 `VEGGIES`，仅当对应键未列在 `SEEDLESS` 时导出三态。无种子的浆果、香蕉、仙人掌肉、多汁浆果、无花果、海带叶跳过这三件。三态的公共构造使用 `PLANT_DEFS[name]` 的 bank／build、`heavy` 标签、重型障碍物理和网络，主模拟装配物品及交互组件。[蔬菜数据](../../../raw/current/scripts/prefabs/veggies.lua#L39-L154)、[无种子表](../../../raw/current/scripts/prefabs/veggies.lua#L160-L168)、[选择并导出](../../../raw/current/scripts/prefabs/veggies.lua#L1086-L1110)

| 形态 | 主模拟差异 | 证据 |
|---|---|---|
| 普通 `<作物>_oversized` | 挂 `perishable`、`waxable`、`weighable`。健身架配重 4。 | [普通工厂](../../../raw/current/scripts/prefabs/veggies.lua#L835-L926) |
| 腐烂 `<作物>_oversized_rotten` | 腐烂动画与搬运符号，增加采摘入口，读取 `loot_oversized_rot`。健身架配重 3。 | [腐烂工厂](../../../raw/current/scripts/prefabs/veggies.lua#L1008-L1082) |
| 打蜡 `<作物>_oversized_waxed` | 可锤碎，省去腐烂、打蜡、称重组件。健身架配重 4。 | [打蜡工厂](../../../raw/current/scripts/prefabs/veggies.lua#L928-L1006) |

## 逐作物登记

打蜡工厂把基础名称覆写到本作物的 `_oversized`，界面在基础名之前加 `STRINGS.UI.HUD.WAXED` 的「打过蜡的」。地面与物品格悬停都调用 `GetDisplayName`，腐烂态的基础名取各自 `_oversized_rotten` 的名称键。腐烂工厂还把 `inspectable.nameoverride` 设为 `VEGGIE_OVERSIZED_ROTTEN`，让角色检视时使用同一类台词。三态保有独立注册。表中保鲜时间只用于普通巨型物品，是 `VEGGIES` 对应生件基准乘 4。重量的双抽概率是构造时选取两次均匀抽样求平均的概率，其余情况抽一次。[打蜡名称](../../../raw/current/scripts/prefabs/veggies.lua#L949-L952)、[基础名解析](../../../raw/current/scripts/entityscript.lua#L687-L692)、[附加词](../../../raw/current/scripts/prefabs/veggies.lua#L286-L288)、[简中前缀](../../../raw/current/scripts/languages/chinese_s.po#L435670-L435672)、[地面悬停](../../../raw/current/scripts/widgets/hoverer.lua#L89-L93)、[物品格悬停](../../../raw/current/scripts/widgets/itemtile.lua#L454-L462)、[腐烂态检视设置](../../../raw/current/scripts/prefabs/veggies.lua#L1041-L1042)、[检视组件](../../../raw/current/scripts/components/inspectable.lua#L69-L79)、[检视选键](../../../raw/current/scripts/stringutil.lua#L364-L376)、[保鲜乘数](../../../raw/current/scripts/prefabs/veggies.lua#L29-L31)、[读取基准](../../../raw/current/scripts/prefabs/veggies.lua#L875-L879)、[基础时长](../../../raw/current/scripts/tuning.lua#L2054-L2061)、[称重抽样](../../../raw/current/scripts/prefabs/veggies.lua#L204-L210)

### 基础粮菜

| 精确注册（普通／腐烂／打蜡） | 对应简中名 | 普通巨型基准保鲜（世界日） | 重量范围／双抽概率 | 依据 |
|---|---|---|---|---|
| `carrot_oversized`、`carrot_oversized_rotten`、`carrot_oversized_waxed` | 巨型胡萝卜／巨型腐烂胡萝卜／打过蜡的 巨型胡萝卜 | 40 | 361.51–506.04／0.28 | [名称](../../../raw/current/scripts/languages/chinese_s.po#L343400-L343407)、[作物](../../../raw/current/scripts/prefabs/veggies.lua#L45)、[重量](../../../raw/current/scripts/prefabs/farm_plant_defs.lua#L158) |
| `corn_oversized`、`corn_oversized_rotten`、`corn_oversized_waxed` | 巨型玉米／巨型腐烂玉米／打过蜡的 巨型玉米 | 40 | 384.90–444.47／0.34 | [名称](../../../raw/current/scripts/languages/chinese_s.po#L344450-L344457)、[作物](../../../raw/current/scripts/prefabs/veggies.lua#L53)、[重量](../../../raw/current/scripts/prefabs/farm_plant_defs.lua#L159) |
| `potato_oversized`、`potato_oversized_rotten`、`potato_oversized_waxed` | 巨型土豆／巨型腐烂土豆／打过蜡的 巨型土豆 | 40 | 340.20–582.64／0.48 | [名称](../../../raw/current/scripts/languages/chinese_s.po#L350040-L350047)、[作物](../../../raw/current/scripts/prefabs/veggies.lua#L128)、[重量](../../../raw/current/scripts/prefabs/farm_plant_defs.lua#L160) |
| `pumpkin_oversized`、`pumpkin_oversized_rotten`、`pumpkin_oversized_waxed` | 巨型南瓜／巨型腐烂南瓜／打过蜡的 巨型南瓜 | 40，万圣夜 80，普通与打蜡态可雕刻 | 424.55–659.01／0.39 | [名称](../../../raw/current/scripts/languages/chinese_s.po#L350145-L350152)、[作物](../../../raw/current/scripts/prefabs/veggies.lua#L56)、[重量](../../../raw/current/scripts/prefabs/farm_plant_defs.lua#L165) |

### 辛香作物

| 精确注册（普通／腐烂／打蜡） | 对应简中名 | 普通巨型基准保鲜（世界日） | 重量范围／双抽概率 | 依据 |
|---|---|---|---|---|
| `asparagus_oversized`、`asparagus_oversized_rotten`、`asparagus_oversized_waxed` | 巨型芦笋／巨型腐烂芦笋／打过蜡的 巨型芦笋 | 24 | 323.11–398.46／0.06 | [名称](../../../raw/current/scripts/languages/chinese_s.po#L341640-L341647)、[作物](../../../raw/current/scripts/prefabs/veggies.lua#L132)、[重量](../../../raw/current/scripts/prefabs/farm_plant_defs.lua#L163) |
| `garlic_oversized`、`garlic_oversized_rotten`、`garlic_oversized_waxed` | 巨型大蒜／巨型腐烂大蒜／打过蜡的 巨型大蒜 | 60 | 421.89–510.10／0.15 | [名称](../../../raw/current/scripts/languages/chinese_s.po#L345870-L345877)、[作物](../../../raw/current/scripts/prefabs/veggies.lua#L144)、[重量](../../../raw/current/scripts/prefabs/farm_plant_defs.lua#L170) |
| `onion_oversized`、`onion_oversized_rotten`、`onion_oversized_waxed` | 巨型洋葱／巨型腐烂洋葱／打过蜡的 巨型洋葱 | 60 | 463.85–518.73／0.32 | [名称](../../../raw/current/scripts/languages/chinese_s.po#L349440-L349447)、[作物](../../../raw/current/scripts/prefabs/veggies.lua#L140)、[重量](../../../raw/current/scripts/prefabs/farm_plant_defs.lua#L171) |
| `pepper_oversized`、`pepper_oversized_rotten`、`pepper_oversized_waxed` | 巨型辣椒／巨型腐烂辣椒／打过蜡的 巨型辣椒 | 60 | 368.55–486.32／0.11 | [名称](../../../raw/current/scripts/languages/chinese_s.po#L349575-L349582)、[作物](../../../raw/current/scripts/prefabs/veggies.lua#L148)、[重量](../../../raw/current/scripts/prefabs/farm_plant_defs.lua#L172) |

### 蔬果作物

| 精确注册（普通／腐烂／打蜡） | 对应简中名 | 普通巨型基准保鲜（世界日） | 重量范围／双抽概率 | 依据 |
|---|---|---|---|---|
| `dragonfruit_oversized`、`dragonfruit_oversized_rotten`、`dragonfruit_oversized_waxed` | 巨型火龙果／巨型腐烂火龙果／打过蜡的 巨型火龙果 | 24 | 384.59–662.77／0.18 | [名称](../../../raw/current/scripts/languages/chinese_s.po#L344975-L344982)、[作物](../../../raw/current/scripts/prefabs/veggies.lua#L76)、[重量](../../../raw/current/scripts/prefabs/farm_plant_defs.lua#L168) |
| `durian_oversized`、`durian_oversized_rotten`、`durian_oversized_waxed` | 巨型榴莲／巨型腐烂榴莲／打过蜡的 巨型榴莲 | 40 | 525.14–592.92／0.21 | [名称](../../../raw/current/scripts/languages/chinese_s.po#L345155-L345162)、[作物](../../../raw/current/scripts/prefabs/veggies.lua#L68)、[重量](../../../raw/current/scripts/prefabs/farm_plant_defs.lua#L169) |
| `eggplant_oversized`、`eggplant_oversized_rotten`、`eggplant_oversized_waxed` | 巨型茄子／巨型腐烂茄子／打过蜡的 巨型茄子 | 40 | 372.82–465.65／0.26 | [名称](../../../raw/current/scripts/languages/chinese_s.po#L345210-L345217)、[作物](../../../raw/current/scripts/prefabs/veggies.lua#L60)、[重量](../../../raw/current/scripts/prefabs/farm_plant_defs.lua#L164) |
| `pomegranate_oversized`、`pomegranate_oversized_rotten`、`pomegranate_oversized_waxed` | 巨型石榴／巨型腐烂石榴／打过蜡的 巨型石榴 | 24 | 404.38–547.80／0.48 | [名称](../../../raw/current/scripts/languages/chinese_s.po#L349920-L349927)、[作物](../../../raw/current/scripts/prefabs/veggies.lua#L72)、[重量](../../../raw/current/scripts/prefabs/farm_plant_defs.lua#L173) |
| `tomato_oversized`、`tomato_oversized_rotten`、`tomato_oversized_waxed` | 巨型番茄／巨型腐烂番茄／打过蜡的 巨型番茄 | 24 | 328.14–455.31／0.22 | [名称](../../../raw/current/scripts/languages/chinese_s.po#L353260-L353267)、[作物](../../../raw/current/scripts/prefabs/veggies.lua#L124)、[重量](../../../raw/current/scripts/prefabs/farm_plant_defs.lua#L161) |
| `watermelon_oversized`、`watermelon_oversized_rotten`、`watermelon_oversized_waxed` | 巨型西瓜／巨型腐烂西瓜／打过蜡的 巨型西瓜 | 24 | 462.37–688.45／0.93 | [名称](../../../raw/current/scripts/languages/chinese_s.po#L354625-L354632)、[作物](../../../raw/current/scripts/prefabs/veggies.lua#L114)、[重量](../../../raw/current/scripts/prefabs/farm_plant_defs.lua#L166) |

## 机制

### 从植株到巨型产物

- 进入成熟阶段前，`force_oversized` 可直接置巨型，普通路径需要 `no_oversized` 未置位且最终压力为 `NONE`。成熟巨型植株的收获表只有一件 `product_oversized`，掉落事件为物品设置 `from_plant`。创建产物时，`LootDropper` 先切换重物物理，再抛出物品。[成熟判定](../../../raw/current/scripts/prefabs/farm_plants.lua#L514-L530)、[收获表和采收入口](../../../raw/current/scripts/prefabs/farm_plants.lua#L303-L322)、[选择产物](../../../raw/current/scripts/prefabs/farm_plants.lua#L344-L362)、[植株字段](../../../raw/current/scripts/prefabs/farm_plant_defs.lua#L265-L270)、[来源标记](../../../raw/current/scripts/prefabs/farm_plants.lua#L686-L691)、[标记监听](../../../raw/current/scripts/prefabs/farm_plants.lua#L917)、[生成掉落](../../../raw/current/scripts/components/lootdropper.lua#L382-L409)
- 采摘随后调用 `GiveItem`。普通巨型的 `cangoincontainer=false`，常规玩家物品栏及指针手持位都拒收，产物通常落地。玩家另行执行 PICKUP 后，满足拾取与装备条件的巨型产物才走 BODY 搬运入口。允许绕过标记的特殊库存或自定义剩余物处理可改变收获去向。[采摘交付](../../../raw/current/scripts/components/pickable.lua#L472-L490)、[重物限制](../../../raw/current/scripts/prefabs/veggies.lua#L882-L890)、[槽位检查](../../../raw/current/scripts/components/inventory.lua#L231-L252)、[交付失败处理](../../../raw/current/scripts/components/inventory.lua#L1166-L1210)、[指针手持位](../../../raw/current/scripts/components/inventory.lua#L1250-L1264)、[拾取条件](../../../raw/current/scripts/actions.lua#L894-L918)、[穿戴分支](../../../raw/current/scripts/actions.lua#L934-L961)
- 巨型植株成熟后默认可收 6 个世界日，`long_life` 时乘 1.5。未及时收获进入腐烂态，巨型株停生长，保持可采。此时直接按 `loot_oversized_rot` 结算 3 腐烂食物、1 对应作物种子、2 果蝇。已经采下的巨型物品另走下面的腐烂计时。[成熟时长](../../../raw/current/scripts/prefabs/farm_plant_defs.lua#L32-L35)、[计时选择](../../../raw/current/scripts/prefabs/farm_plants.lua#L386-L388)、[长寿倍率](../../../raw/current/scripts/tuning.lua#L5814)、[腐烂阶段](../../../raw/current/scripts/prefabs/farm_plants.lua#L537-L566)、[腐烂收获表](../../../raw/current/scripts/prefabs/farm_plants.lua#L344-L354)、[清单](../../../raw/current/scripts/prefabs/farm_plant_defs.lua#L270)

### 装备与 heavy 物理

三态都设 BODY、基础步速倍率 0.15、禁止入容器，允许落水时沉没。装备时由 `symbolswapdata` 覆写搬运者的 `swap_body`，卸下清除。主模拟 `heavyobstaclephysics` 监听入库存和丢地，切为物品状态或在 0.5 秒后切回障碍状态。未被持有且满足唤醒回落条件的浮空重物也会恢复物理并由重力下落。最终角色移速、落水位置和浮空回落条件见通用页。[[reference/prefabs/heavy-items]]、[[reference/components/heavyobstaclephysics]]、[三态装备](../../../raw/current/scripts/prefabs/veggies.lua#L882-L890)、[蜡制](../../../raw/current/scripts/prefabs/veggies.lua#L968-L977)、[腐烂](../../../raw/current/scripts/prefabs/veggies.lua#L1055-L1068)、[物品外观](../../../raw/current/scripts/prefabs/veggies.lua#L212-L219)、[持握符号数据](../../../raw/current/scripts/components/symbolswapdata.lua#L5-L9)、[基础速度](../../../raw/current/scripts/tuning.lua#L417)、[装备速度结算](../../../raw/current/scripts/components/equippable.lua#L126-L144)、[延迟障碍化](../../../raw/current/scripts/components/heavyobstaclephysics.lua#L113-L125)、[唤醒与监听](../../../raw/current/scripts/components/heavyobstaclephysics.lua#L214-L231)

### 腐烂三分支

普通巨型产物拿到前文的基准保鲜时间。无持有者的地面结算以 ×1.5 腐烂速率起算，温湿、酸雨、持有者等可进一步改变实耗时间。到期执行 `oversized_onperish`，取 `inventoryitem:GetGrandOwner()` 后检查其 `gym` 标签。[基准](../../../raw/current/scripts/prefabs/veggies.lua#L875-L879)、[倍率结算](../../../raw/current/scripts/components/perishable.lua#L60-L154)、[酸雨附加](../../../raw/current/scripts/components/perishable.lua#L178-L188)、[扣时](../../../raw/current/scripts/components/perishable.lua#L190-L196)、[地面倍率](../../../raw/current/scripts/tuning.lua#L2093)、[最外层持有者](../../../raw/current/scripts/components/inventoryitem.lua#L501-L506)

| 到期时 | 回调结算 |
|---|---|
| 有最外层持有者且它无 `gym` 标签 | 把普通巨型掉落表的五项逐个改成 `spoiled_food`，走 `DropLoot()` 后移除原物。 |
| 无最外层持有者 | 原地生成同作物的 `_oversized_rotten`，移除原物。 |
| 最外层持有者有 `gym` 标签 | 先生成同作物的腐烂态并读取原槽，移除原物后调用 `LoadWeight(rot, slot)`。有槽号就按该槽装回，配重值从 4 变为 3。 |

[普通表五项](../../../raw/current/scripts/prefabs/veggies.lua#L231-L235)、[腐烂回调](../../../raw/current/scripts/prefabs/veggies.lua#L237-L264)、[健身架装载](../../../raw/current/scripts/components/mightygym.lua#L159-L177)、[腐烂配重](../../../raw/current/scripts/prefabs/veggies.lua#L1024-L1025)

### 打蜡换手与称重

- WAX 发现要求目标有 `waxable`，并且目标 `needswaxspray` 与工具 `waxspray` 的有无一致。普通巨型保留 `needs_spray=false`，因此普通蜂蜡匹配。服务器动作取目标的 `waxable` 并检查拟态道具，然后调用 `Wax`。组件在目标需要喷雾且工具挂了普通 `wax` 时拒绝，随后按回调结果决定是否消耗工具。裸蜂蜡带 `stackable`，成功时扣栈一件。[[reference/prefabs/wrapping-supplies]]、[发现](../../../raw/current/scripts/componentactions.lua#L1941-L1945)、[手持工具发现](../../../raw/current/scripts/componentactions.lua#L2573-L2577)、[动作执行](../../../raw/current/scripts/actions.lua#L5555-L5562)、[目标默认字段](../../../raw/current/scripts/components/waxable.lua#L17-L24)、[工具默认与喷雾标签](../../../raw/current/scripts/components/wax.lua#L1-L17)、[回调与扣件](../../../raw/current/scripts/components/waxable.lua#L38-L59)、[蜂蜡组件](../../../raw/current/scripts/prefabs/beeswax.lua#L59-L67)
- 蜡封回调先生成 `_oversized_waxed`。操作者正在搬重物且 BODY 正装备原物时，依次调用 `Unequip` 和 `Equip`。若旧装备阻止卸下，或新重物命中装备限制，调用可能失败。回调继续迁移南瓜雕刻、删除原物并返回成功。地面放置和立即播放打蜡动画只在未进入 BODY 分支时执行。[[reference/prefabs/pumpkin-carvers]]、[换形](../../../raw/current/scripts/prefabs/veggies.lua#L290-L309)、[卸下门槛](../../../raw/current/scripts/components/inventory.lua#L1219-L1227)、[装备门槛](../../../raw/current/scripts/components/inventory.lua#L1266-L1281)、[南瓜字段](../../../raw/current/scripts/prefabs/farm_plant_defs.lua#L6-L9)、[迁移实现](../../../raw/current/scripts/components/pumpkincarvable.lua#L463-L477)
- 蜡制版没有 `perishable` 与 `waxable`。构造、落地或醒来时，`not inst.inlimbo` 且 `_waxtask` 为空才排一次 20–40 秒延时动画。到点只播放，仍保留任务句柄。入包或睡眠取消并清句柄，之后的落地或唤醒可以重新调度。[延时动画](../../../raw/current/scripts/prefabs/veggies.lua#L313-L329)、[蜡制组件](../../../raw/current/scripts/prefabs/veggies.lua#L961-L1006)
- 三态里只有普通巨型挂 `weighable`。出厂把抽样系数在线性重量区间插值，组件向下截到两位小数并保存重量。右键发现要求操作者正在搬重物、未骑乘、BODY 槽物品的最外层持有者是操作者，且物品和农产品秤的类型标签匹配。执行优先用 `act.invobject`，为空才取标有 `heavy` 的 BODY 装备。服务器回调核对物品有 `weighable`、目标有 `trophyscale` 且接受新件、秤未起火或烧毁，并再次匹配两侧类型标签。打蜡和腐烂物品依然有健身架配重值。[[reference/prefabs/trophyscale_fish]]、[重量赋值](../../../raw/current/scripts/prefabs/veggies.lua#L904-L909)、[精度与保存](../../../raw/current/scripts/components/weighable.lua#L53-L89)、[右键发现](../../../raw/current/scripts/componentactions.lua#L905-L918)、[执行门槛](../../../raw/current/scripts/actions.lua#L4655-L4685)
- 空秤或旧展品无正重时可收通过门禁的新件，已有正重时仅接受严格更重的新件。成功后保存展品数据，移除提交实体，通用堆叠分支只取一件，随后发送 `onnewtrophy`。返还按记录另建实体并恢复重量，农产品秤还回填保存的鲜度和南瓜切割数据。替换旧件时将恢复的展品放到秤外 1.5 世界单位。原物的采收日和图鉴合照门槛见秤页。[[reference/prefabs/trophyscale_fish]]、[比较与提交](../../../raw/current/scripts/components/trophyscale.lua#L57-L90)、[通用恢复](../../../raw/current/scripts/components/trophyscale.lua#L96-L117)、[采样](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L205-L235)、[回填](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L82-L94)、[落点](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L34-L59)、[替换](../../../raw/current/scripts/prefabs/trophyscale_oversizedveggies.lua#L128-L137)

### 工作与战利品

- 三态都用 1 工作点的 HAMMER，有效完成调用 `DropLoot()` 再删除本体。以烧毁转换前的基表计，普通巨型固定 2 作物加 2 种子，第五件在构造时以 75% 概率抽作物，其余抽种子。打蜡态基表是 1 腐烂食物。腐烂态使用 `loot_oversized_rot` 的 3 腐烂食物、1 本作物种子、2 果蝇。[工作门槛](../../../raw/current/scripts/actions.lua#L1694-L1738)、[锤击配置](../../../raw/current/scripts/prefabs/veggies.lua#L892-L895)、[工作量与完成回调](../../../raw/current/scripts/components/workable.lua#L130-L166)、[结算与抽样](../../../raw/current/scripts/prefabs/veggies.lua#L221-L235)、[普通表附着](../../../raw/current/scripts/prefabs/veggies.lua#L911-L915)、[打蜡基表](../../../raw/current/scripts/prefabs/veggies.lua#L988-L992)、[腐烂基表](../../../raw/current/scripts/prefabs/veggies.lua#L1070-L1076)、[共享内容](../../../raw/current/scripts/prefabs/farm_plant_defs.lua#L270)
- 锤击沿通用工作门槛，目标着火时仍可完成。锤完和烧尽都调用 `DropLoot()`。烧毁转换适用于带 `burnt` 标签的实体，也适用于正在燃烧且满足燃料判断的实体（无 `fueled` 组件或 `burnable.ignorefuel` 为真）。先查覆盖表，14 种专用种子在此变成烤种子，再尝试匹配熟品。常规燃烧下，巨型重物的其余掉落变灰。受控燃烧保留未命中转换的掉落，带可燃组件的产物生成后还会尝试进入阴燃。[HAMMER 接线](../../../raw/current/scripts/actions.lua#L1781-L1792)、[工作有效性](../../../raw/current/scripts/actions.lua#L1741-L1747)、[烧毁回调](../../../raw/current/scripts/prefabs/veggies.lua#L226-L229)、[转换门槛与顺序](../../../raw/current/scripts/components/lootdropper.lua#L414-L445)、[种子覆盖表](../../../raw/current/scripts/tuning.lua#L4529-L4544)、[受控燃烧生成](../../../raw/current/scripts/components/lootdropper.lua#L399-L407)、[阴燃条件](../../../raw/current/scripts/components/burnable.lua#L251-L256)
- 腐烂态重物可采摘。它与田间的腐烂巨型株都让 `pickable` 直接从基表 `GenerateLoot` 并逐件 `SpawnLootPrefab`，成功采完移除本体。上文的烧毁改写在 `DropLoot()` 中执行。[腐烂采摘设置](../../../raw/current/scripts/prefabs/veggies.lua#L1049-L1053)、[农田采摘设置](../../../raw/current/scripts/prefabs/farm_plants.lua#L303-L322)、[默认采摘字段](../../../raw/current/scripts/components/pickable.lua#L51-L54)、[采摘的掉落](../../../raw/current/scripts/components/pickable.lua#L450-L490)、[采完清理](../../../raw/current/scripts/components/pickable.lua#L575-L581)

## 验证记录

- 源码审阅于 2026-11-21 按 Steam build `26474873` 核对 14 种作物的 42 个注册、简中名称、保鲜和重量参数、成熟与腐烂植株的产出、三态工厂、装备、打蜡、称重及掉落处理。
- 未覆盖极端环境下的实际保鲜计时、特殊角色搬运与溺水表现、多人操作争用及秤的完整展示流程。
- 游戏运行未执行。

返回 [[index/reference/prefabs/storage-heavy-index|背包收纳与重物搬运]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-07）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
