---
title: "蛞蝓龟黏液（slurtleslime）"
created: "2026-11-11"
updated: "2026-12-20"
type: prefab
summary: "蛞蝓龟产出的洞穴燃料兼爆炸物：fuel(CAVE, 45) 直补矿工帽与矿灯，burnable 3–6 秒燃尽经 explosive 组件炸 50 点（半径 3、建筑工作量 1、不点燃周围）；获取走蛞蝓龟食性转化、龟类死亡掉落与龟窝常规击破，黏糊糊的药膏（酸膏）配方借其食材安抚蛞蝓龟。"
aliases: ["slurtleslime", "蛞蝓龟黏液", "蛞蝓黏浆", "Slurtle Slime", "洞穴燃料", "爆炸黏液"]
tags: [prefab, item]
size_class: simple
dst_build: "steam-buildid:27519578"
sources: ["prefabs/slurtleslime.lua", "prefabs/slurtle.lua", "prefabs/slurtlehole.lua", "brains/slurtlebrain.lua", "brains/slurtlesnailbrain.lua", "components/explosive.lua", "components/burnable.lua", "components/periodicspawner.lua", "entityscript.lua", "recipes.lua", "tuning.lua", "standardcomponents.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 蛞蝓龟黏液（slurtleslime）

## 快速判断

- 职责与适用：洞穴生物蛞蝓龟（slurtle）产出的可堆叠物品，双重玩法身份——**CAVE 燃料**（fuelvalue 45，可直补矿工帽等装备）与**爆炸物**（燃烧 3–6 秒后经 explosive 组件范围炸 50 点）；也是黏糊糊的药膏（`healingsalve_acid`，下称酸膏）的指定食材。[燃料](../../../raw/current/scripts/prefabs/slurtleslime.lua#L63-L65)、[爆炸配置](../../../raw/current/scripts/prefabs/slurtleslime.lua#L77-L81)
- 优先使用：需要洞穴系燃料或"低建筑破坏的引爆物"时参照本页；想改爆炸数值走 `AddPrefabPostInit("slurtleslime")` 改 explosive 字段（与 [[reference/prefabs/explosives|火药]] 的同链改法一致，见 [[reference/components/explosive]]）。
- 重要副作用：爆炸 **不点燃** 周围可燃物（`lightonexplode=false`）但保留 1 点/件建筑工作量；燃尽链、整堆倍率与码头伤害见 [[reference/components/explosive]]；作祟**只弹飞不点燃**（见陷阱）。[不点燃](../../../raw/current/scripts/prefabs/slurtleslime.lua#L80-L81)、[燃尽入口](../../../raw/current/scripts/components/burnable.lua#L301-L305)
- 修改边界：全部玩法组件仅主模拟（`ismastersim` 后挂载）；爆炸表现 FX 归 [[reference/prefabs/explode_small|explode_small 族]]，本页只写机制侧。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `slurtleslime`（蛞蝓龟黏液，Slurtle Slime） | 单工厂 `fn`：公共端 Transform/AnimState/SoundEmitter/Network＋inventory 物理＋bank/build `slurtle_slime`＋tag `explosive`＋med 漂浮 → 主模拟组件 | 物品类别 `item`；无 edible、无 tradable、无 placer。[工厂](../../../raw/current/scripts/prefabs/slurtleslime.lua#L26-L53)、[名称键](../../../raw/current/scripts/languages/chinese_s.po#L352460-L352462) |

名称经简中 .po `msgctxt` 核验：`STRINGS.NAMES.SLURTLESLIME`＝蛞蝓龟黏液（Slurtle Slime）；派发单原拟名「蜗牛黏液」与实显不符，按实显建页。宿主名称同批核验：slurtle＝蛞蝓龟、snurtle＝蜗牛龟、slurtlehole＝蛞蝓龟窝。[po](../../../raw/current/scripts/languages/chinese_s.po#L352445-L352462)、[snurtle 键](../../../raw/current/scripts/languages/chinese_s.po#L352514-L352516)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：fuel | `fuelvalue = MED_FUEL`(45)、`fueltype = FUELTYPE.CAVE` | 主模拟；45＝`seg_time×1.5`（[[reference/prefabs/lantern|矿灯]] 页同口径） | [配置](../../../raw/current/scripts/prefabs/slurtleslime.lua#L63-L65)、[MED_FUEL](../../../raw/current/scripts/tuning.lua#L1685)、[[reference/components/fuel]] |
| 组件：burnable＋propagator | `MakeSmallBurnable(inst, 3+random()*3)` 随机 3–6 秒引信；`SetOnBurntFn(nil)` 让位 explosive；点燃播黑火药嘶声 | 主模拟；点燃/灭火回调含 hiss 声控制 | [引信](../../../raw/current/scripts/prefabs/slurtleslime.lua#L69-L75)、[回调](../../../raw/current/scripts/prefabs/slurtleslime.lua#L11-L19) |
| 组件：explosive | `explosivedamage = 50`（`SLURTLESLIME_EXPLODE_DAMAGE`）、`buildingdamage = 1`、`lightonexplode = false`；OnExplodeFn 停嘶声并生成 `explode_small` | 主模拟；范围仍用组件默认 3，伤害×堆数、燃尽触发链与结算顺序见组件页 | [配置](../../../raw/current/scripts/prefabs/slurtleslime.lua#L77-L81)、[伤害键](../../../raw/current/scripts/tuning.lua#L638-L638)、[[reference/components/explosive]]；FX：[[reference/prefabs/explode_small]] |
| 组件：stackable／inventoryitem／floater | 堆叠上限 `STACK_SIZE_SMALLITEM`(40)；med 档漂浮（浮于水面） | 主模拟；漂浮为公共端 `MakeInventoryFloatable` | [堆叠](../../../raw/current/scripts/prefabs/slurtleslime.lua#L59-L60)、[漂浮](../../../raw/current/scripts/prefabs/slurtleslime.lua#L51-L51) |
| 作祟：hauntable | `MakeHauntableLaunchAndIgnite(inst)` | 主模拟；回调直接弹飞，不抽概率，返回 true，不点燃 | [挂载](../../../raw/current/scripts/prefabs/slurtleslime.lua#L83-L83)、[抛飞回调](../../../raw/current/scripts/standardcomponents.lua#L1064-L1131) |
| 生成宿主：[[reference/prefabs/slurtle-creatures|slurtle（蛞蝓龟）]] | 吃 `FOODTYPE.ELEMENTAL` 食物（石类/元素弹药等），每累计 6 点饥饿值产 1 件黏液并按件数成堆。另每隔 40 至不足 100 秒尝试自产 | 主模拟；密度限制 `SetDensityInRange(20, 2)`、间距 8 | [食性转化](../../../raw/current/scripts/prefabs/slurtle.lua#L81-L93)、[周期配置](../../../raw/current/scripts/prefabs/slurtle.lua#L161-L166)、[等待计算](../../../raw/current/scripts/components/periodicspawner.lua#L91-L102) |
| 生成宿主：slurtlehole（蛞蝓龟窝）／死亡掉落 | slurtle 死亡 2×黏液(各 1.0)＋10% 蛞蝓壳帽，外壳碎片由 `AddIfNotChanceLoot` 兜底（L212）；snurtle 2×黏液＋75% 蜗牛龟壳甲，兜底同为外壳碎片（L252）；[[reference/prefabs/slurtlehole|蛞蝓龟窝]]常规击破约 0.66 秒后掉 3×黏液和 1×外壳碎片，均为概率表的 1.0 条目。烧尽爆炸会先触发死亡回调再立即移除窝体，随之取消同一窝体的延时掉落。外壳碎片兜底机制见 [[reference/prefabs/shell-materials]] | 主模拟；B09-#2：死亡掉落走宿主回调，不套通用表 | [slurtle 表](../../../raw/current/scripts/prefabs/slurtle.lua#L16-L27)、[外壳碎片简中键](../../../raw/current/scripts/languages/chinese_s.po#L352465-L352467)、[slurtle 兜底](../../../raw/current/scripts/prefabs/slurtle.lua#L213)、[snurtle 兜底](../../../raw/current/scripts/prefabs/slurtle.lua#L253)、[窝表](../../../raw/current/scripts/prefabs/slurtlehole.lua#L18-L24)、[延时掉落](../../../raw/current/scripts/prefabs/slurtlehole.lua#L44-L55)、[烧尽派发](../../../raw/current/scripts/components/burnable.lua#L301-L305)、[爆炸死亡与移除](../../../raw/current/scripts/components/explosive.lua#L151-L157)、[移除取消任务](../../../raw/current/scripts/entityscript.lua#L1738-L1754) |
| 消费者：healingsalve_acid（黏糊糊的药膏，酸膏） | 配方固定食材之一，配方注释说明用来安抚两种龟。蛞蝓龟和蜗牛龟在挑选偷食候选时都排除有酸膏增益的实体。蜗牛龟选逃离对象时也查这个增益，蛞蝓龟追击时不查。 | 主模拟脑；酸膏本体归 [[reference/prefabs/healing-salves]]，条件见[[reference/mechanisms/ai/slurtlebrain|两种龟的行为树]] | [配方注释](../../../raw/current/scripts/recipes.lua#L415-L417)、[蛞蝓龟偷食](../../../raw/current/scripts/brains/slurtlebrain.lua#L58-L71)、[蜗牛龟偷食](../../../raw/current/scripts/brains/slurtlesnailbrain.lua#L78-L91)、[蜗牛龟逃离门禁](../../../raw/current/scripts/brains/slurtlesnailbrain.lua#L43-L50)、[蛞蝓龟追击](../../../raw/current/scripts/brains/slurtlebrain.lua#L133-L142) |
| 消费者：CAVE 燃料装备 | 矿工帽（[[reference/prefabs/hats-environment]]）与矿灯（[[reference/prefabs/lantern]]）直接吃黏液补燃料 | `cave_fueled` 标签装备 | [矿灯补给](../../../raw/current/scripts/prefabs/slurtleslime.lua#L63-L65)、[[reference/prefabs/lantern]] |

## 常见陷阱与限制

- **边界：黏液自身不可食用**：没有 edible 组件；蛞蝓龟吃的 `FOODTYPE.ELEMENTAL` 是石类等（以及元素系弹弓弹药），不是黏液——转化方向是"蛞蝓龟吃石头产黏液"。[食性](../../../raw/current/scripts/prefabs/slurtle.lua#L151-L152)
- **边界：作祟不点燃**：helper 名含 Ignite，注册的却是抛飞回调；不要按 `MakeHauntableLaunchAndIgnite` 名义推断可作祟点燃。[抛飞回调](../../../raw/current/scripts/standardcomponents.lua#L1064-L1131)
- **边界：50 点是单件基础量**：整堆引爆按堆数放大（10 件＝500 进入修正），建筑工作量 1 点/件；范围 3 无专属键，改大需 postinit 设 `explosiverange`。[整堆倍率](../../../raw/current/scripts/components/explosive.lua#L48-L49)、[默认范围](../../../raw/current/scripts/components/explosive.lua#L5-L5)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。MakeHauntableLaunchAndIgnite 只抛飞、不点燃，抛飞回调的返回值由假改为真。仅静态核对，未实机测试。
- 源码审阅：2026-11-11／2026-11-15 复核，Steam buildid 26474873。逐行实读 slurtleslime.lua 全文（88 行）；slurtle.lua 食性/产液/掉落、slurtlehole.lua 掉落表（2026-11-21 补核常规击破延时掉落与烧尽移除取消任务）、两个脑的 acidbuff 排除、burnable DoneBurning→explosive 入口、explosive 组件默认值与 OnBurnt 链（对照 [[reference/components/explosive]] 现有核验）、standardcomponents `MakeHauntableLaunchAndIgnite` 注释段、recipes 酸膏配方与注释、tuning 各键、.po 名称键（2026-11-15 复核 healingsalve_acid 键与 [[reference/prefabs/healing-salves]] 同口径）。未覆盖：slurtle/snurtle 完整行为链（详见[[reference/prefabs/slurtle-creatures|蛞蝓龟与蜗牛龟]]）、爆炸的运行时表现与多人 PVP 细节。
- 游戏运行：未运行。45/50/40 等数值均为源码值。
- 结构检查：validate_page.py 通过（见交付回报）。

相关：[[reference/prefabs/explosives|火药与红鞭炮]]、[[reference/prefabs/explode_small|explode_small 族]]、[[reference/components/explosive]]、[[reference/prefabs/healing-salves|治疗药膏]]。

返回 [[index/reference/prefabs/ammo-sailing-index|弹药、航海补给与投放]]、[[index/reference/prefabs/index|Prefab 索引]]。
