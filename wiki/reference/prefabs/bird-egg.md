---
title: "鸟蛋、熟鸟蛋与腐烂鸟蛋（bird_egg、bird_egg_cooked、rottenegg）"
created: "2026-11-09"
updated: "2026-12-20"
type: prefab
summary: "查鸟蛋烤制与生熟腐坏分流，以及腐烂鸟蛋的鸟笼和永冻企鸥来源、农地施肥、燃料与配方用途。"
aliases: ["bird_egg", "bird_egg_cooked", "rottenegg", "鸟蛋", "熟鸟蛋", "腐烂鸟蛋", "鸟蛋食材", "腐烂鸟蛋施肥"]
tags: [prefab, item, food]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/egg.lua", "prefabs/birdcage.lua", "prefabs/penguin.lua", "brains/penguinbrain.lua", "recipes.lua", "cooking.lua", "componentactions.lua", "components/lootdropper.lua", "components/klaussackloot.lua", "components/edible.lua", "components/perishable.lua", "components/tradable.lua", "components/bait.lua", "prefabs/antlion.lua", "prefabs/catcoon.lua", "prefabs/cookpot.lua", "tuning.lua", "languages/chinese_s.po", "screens/redux/scrapbookdata.lua", "prefabs/fertilizer_nutrient_defs.lua", "standardcomponents.lua", "components/fertilizer.lua", "components/farming_manager.lua", "components/fueled.lua", "actions.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 鸟蛋、熟鸟蛋与腐烂鸟蛋（bird_egg、bird_egg_cooked、rottenegg）

## 快速判断

- 职责与适用：生蛋、熟蛋共用 `commonfn`，两者都带 `catfood`、可堆叠 40、可作陷阱诱饵。腐烂鸟蛋由独立的 `rottenfn` 构造，可给农地施肥和用作燃料及配方原料。[共用工厂](../../../raw/current/scripts/prefabs/egg.lua#L25-L81)、[腐烂态](../../../raw/current/scripts/prefabs/egg.lua#L134-L199)、[火药配方](../../../raw/current/scripts/recipes.lua#L507)
- 优先使用：改三维／鲜度看[数值与获得](#数值与获得)；查腐烂鸟蛋施肥与消耗看[腐烂鸟蛋](#腐烂鸟蛋)；改烤制产物看[关联机制导航](#关联机制导航)的 `cookable` 行。
- 重要副作用：腐坏产物两个注册不同（生蛋 `rottenegg`、熟蛋 `spoiled_food`），不能统一按 `spoiled_food` 理解；烤制会把新鲜度按 `1-(1-p)*0.5` 折给产物（见 [[reference/components/cookable]]）。
- 修改边界：鸟笼和企鸥的行为与组装见 [[reference/prefabs/birdcage]]、[[reference/prefabs/penguin]]。本页对应 `egg.lua` 的三个实际注册。[注册](../../../raw/current/scripts/prefabs/egg.lua#L201-L203)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `bird_egg` | `defaultfn` → `commonfn("idle", true)`（`cookable` 为真）；`SetPristine` 后非主模拟直接返回 | 生蛋：`catfood`＋`cookable` 标签、主模拟挂 `edible`／`cookable`／`perishable`／`stackable`／`bait`／`inspectable`／`inventoryitem`／`tradable`，最后写 9.375／0／0（饥饿／生命／理智）、`PERISH_MED`、`rocktribute = 1`、`floater` 缩放 0.55／0.5／0.55。[生蛋](../../../raw/current/scripts/prefabs/egg.lua#L83-L101) |
| `bird_egg_cooked` | `cookedfn` → `commonfn("cooked")`（**不传** `cookable`） | 熟蛋：没有 `cookable` 标签也没有同名组件，因此不能再烤；`catfood`／`stackable`／`bait`／`tradable`（`goldvalue` 仍为 1）由共用工厂保留，腐坏改指 `spoiled_food`。[熟态](../../../raw/current/scripts/prefabs/egg.lua#L103-L119) |
| `rottenegg` | `rottenfn` 在两端设置漂浮、`cattoy`／`show_spoiled`／`spoiledfood` 等标签与施肥预览，主模拟在 `SetPristine` 后挂玩法组件 | 同厂独立构造，玩法见[腐烂鸟蛋](#腐烂鸟蛋)。[构造](../../../raw/current/scripts/prefabs/egg.lua#L134-L199)、[注册](../../../raw/current/scripts/prefabs/egg.lua#L201-L203) |

`commonfn` 的固定动作：写 bank `birdegg`／build `bird_eggs`／动画；`catfood` 标签与（可选）`cookable` 标签都在 `SetPristine` **之前**加；玩法组件（`edible`／`perishable`／`stackable`／`cookable` 等）只在主模拟分支里挂，两端共有的是标签与 `floater`；`perishable` 先写 `PERISH_FAST`＋`StartPerishing`＋替换 `rottenegg`，生蛋随后在 `defaultfn` 覆盖为 `PERISH_MED`，熟蛋则覆盖替换为 `spoiled_food` 并保持 `PERISH_FAST`。[共用工厂](../../../raw/current/scripts/prefabs/egg.lua#L25-L81)

### 名称核验

简中实显：`bird_egg`＝**鸟蛋**（英文 Egg）、`bird_egg_cooked`＝**熟鸟蛋**（Cooked Egg）、`rottenegg`＝**腐烂鸟蛋**（Rotten Egg），三个键各命中一次，注册名与 `STRINGS.NAMES` 键同名。[鸟蛋](../../../raw/current/scripts/languages/chinese_s.po#L342200-L342202)、[熟鸟蛋](../../../raw/current/scripts/languages/chinese_s.po#L342205-L342207)、[腐烂鸟蛋](../../../raw/current/scripts/languages/chinese_s.po#L351595-L351597)

## 数值与获得

时间基准：`seg_time`＝30 秒、`total_day_time`＝480 秒、`perish_warp`＝1，因此鲜度按 480 秒／天换算。[基准](../../../raw/current/scripts/tuning.lua#L19-L20)、[`perish_warp`](../../../raw/current/scripts/tuning.lua#L47-L47)

| 注册 | 饥饿／生命／理智 | 鲜度与腐坏产物 | 堆叠 | 其它 |
|---|---|---|---|---|
| `bird_egg` | 9.375／0／0（`CALORIES_TINY`） | `PERISH_MED`＝10 天＝4800 秒 → `rottenegg` | 40（`STACK_SIZE_SMALLITEM`） | `catfood`、`cookable`、`bait`、`tradable.goldvalue`＝1、`rocktribute`＝1 |
| `bird_egg_cooked` | 12.5／0／0（`CALORIES_SMALL`） | `PERISH_FAST`＝6 天＝2880 秒 → `spoiled_food` | 40 | `catfood`、`bait`、`tradable.goldvalue`＝1；无 `cookable` |

数值来源：[生蛋](../../../raw/current/scripts/prefabs/egg.lua#L90-L95)、[熟蛋](../../../raw/current/scripts/prefabs/egg.lua#L110-L116)、[堆叠常量](../../../raw/current/scripts/tuning.lua#L83-L83)、[鲜度档位](../../../raw/current/scripts/tuning.lua#L2056-L2058)、[热量档位](../../../raw/current/scripts/tuning.lua#L2068-L2069)。采集册同项写作 `stacksize=40`、`hungervalue=9.375／12.5`、`perishable=4800／2880`，与源码一致。[采集册](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L171-L172)

### 获得路径

| 来源 | 成立条件 | 产出与证据 |
|---|---|---|
| 鸟笼 `birdcage` | 普通鸟接受任意带 `edible` 的物品：其 `<prefab>_seeds` 存在、或 prefab 是 `seeds`、或名字含 `_seeds`、或食性为 `FOODTYPE.MEAT`；再剔除拒收表（蛋类与 `woby_treat`）。**带 `bird_mutant_rift` 的鸟整条规则被覆盖：只收 `LUNAR_SHARDS`，且 `moonglass_charged` 在 brilliance 冷却中拒收。** 投入后 60 帧（约 2 秒）结算 | 食性 MEAT → `bird_egg`（带 `bird_mutant` 的鸟改出 `rottenegg`）；非肉分支里带 `bird_mutant` 的鸟 → `spoiled_food`；否则 `<prefab>_seeds` 存在 → 该种子（如胡萝卜 → `carrot_seeds`）；都不满足才按 `FEED_BIRD_POOP_CHANCE` 判鸟粪。[结算](../../../raw/current/scripts/prefabs/birdcage.lua#L106-L153)、[拒收表](../../../raw/current/scripts/prefabs/birdcage.lua#L30-L39)、[接收条件](../../../raw/current/scripts/prefabs/birdcage.lua#L155-L181)、[投喂延迟](../../../raw/current/scripts/prefabs/birdcage.lua#L190-L216) |
| 企鹅 `penguin` | 冬季筑巢期（`nesting`）在巢区尝试下蛋，约每 `TOTAL_DAY_TIME/5` 检查一次，条件不满足就放弃本次 | `inst.eggprefab`＝`bird_egg`，生成的蛋另加 `penguin_egg` 标签。[配置](../../../raw/current/scripts/prefabs/penguin.lua#L330-L330)、[下蛋流程](../../../raw/current/scripts/brains/penguinbrain.lua#L242-L274) |

去向：① 烹饪锅食材 `egg = 1`，同一行的 `cancook` 会派生 `bird_egg_cooked` 条目（`egg = 1`＋`precook = 1`）[食材值](../../../raw/current/scripts/cooking.lua#L130-L130)、[派生规则](../../../raw/current/scripts/cooking.lua#L46-L72)；② 烤制产物见下节；③ 蚁狮祭品——`rocktribute = 1` 通过蚁狮的接收测试，并按 `ANTLION_TRIBUTE_TO_RAGE_TIME` 平息怒气[接收](../../../raw/current/scripts/prefabs/antlion.lua#L115-L119)、[结算](../../../raw/current/scripts/prefabs/antlion.lua#L141-L142)；④ 浣猫把 `catfood` 当猫粮接收[浣猫](../../../raw/current/scripts/prefabs/catcoon.lua#L273-L279)；⑤ 配方 `book_birds` 消耗 2 鸟蛋＋2 纸莎草（`TECH.NONE`、`builder_tag = "bookbuilder"`），是蛋的去向而不是来源[配方](../../../raw/current/scripts/recipes.lua#L275-L275)。

## 腐烂鸟蛋

- 来源：生蛋到期替换；鸟笼里的普通变异鸟消化收下的肉时产出腐烂鸟蛋；永冻企鸥的 `eggprefab` 直接指定腐烂鸟蛋，由共享行为树在满足筑巢条件时生成。燃烧中的企鸥改写保有的蛋另见[烤制与燃烧掉落](#烤制与燃烧掉落共享规则-s1s2-的接入)。[腐坏配置](../../../raw/current/scripts/prefabs/egg.lua#L61-L64)、[笼中鸟结算](../../../raw/current/scripts/prefabs/birdcage.lua#L106-L132)、[永冻企鸥](../../../raw/current/scripts/prefabs/penguin.lua#L465-L476)、[下蛋](../../../raw/current/scripts/brains/penguinbrain.lua#L242-L274)
- 农地施肥：预览与部署测试查农地，成功后给所指地块补 `(0, 16, 0)` 农化／堆肥／粪肥养分，各项限在 0–100；随后 `OnApplied` 从堆叠移除一枚，养分已满也会消耗。对实体施肥则由 `FERTILIZE` 调用目标的施肥能力，成功时才扣除。[部署与结算](../../../raw/current/scripts/standardcomponents.lua#L1590-L1621)、[挂载](../../../raw/current/scripts/prefabs/egg.lua#L166-L173)、[养分定义](../../../raw/current/scripts/prefabs/fertilizer_nutrient_defs.lua#L11-L14)、[养分顺序和值](../../../raw/current/scripts/tuning.lua#L5872-L5882)、[地块限制](../../../raw/current/scripts/components/farming_manager.lua#L394-L398)、[实体施肥](../../../raw/current/scripts/actions.lua#L1813-L1843)、[扣除](../../../raw/current/scripts/components/fertilizer.lua#L30-L47)
- 物品与消耗：40 上限，`GENERIC` 食性并强制标为腐坏食物，基础饥饿／生命／理智为 −10／−1／0，实际进食由食用者的 [[reference/components/eater]] 结算。作为燃料值为 15（`SMALL_FUEL`），单独点燃的配置时长为 7.5 秒；补入火源的实得燃料还走目标与潮湿等倍率。火药和万圣节易挥发实验各消耗一枚。[腐烂蛋配置](../../../raw/current/scripts/prefabs/egg.lua#L178-L196)、[食性默认](../../../raw/current/scripts/components/edible.lua#L19-L25)、[三维常量](../../../raw/current/scripts/tuning.lua#L2085-L2086)、[腐食标记](../../../raw/current/scripts/components/edible.lua#L161-L169)、[燃料配置](../../../raw/current/scripts/tuning.lua#L1684-L1692)、[燃料结算](../../../raw/current/scripts/components/fueled.lua#L197-L212)、[火药](../../../raw/current/scripts/recipes.lua#L507)、[实验](../../../raw/current/scripts/recipes.lua#L1423-L1424)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：edible | 写 `FOODTYPE.MEAT` 与三维（饥饿／生命／理智）；生蛋 9.375／0／0，熟蛋 12.5／0／0 | 仅主模拟；`foodtype` 赋值同步 `edible_MEAT` 标签 | [[reference/components/edible]]；[生蛋](../../../raw/current/scripts/prefabs/egg.lua#L53-L54)、[熟蛋](../../../raw/current/scripts/prefabs/egg.lua#L110-L111) |
| 组件：perishable | 两注册各写替换值；`SetPerishTime` 同时重置剩余时间并重启计时 | 主模拟；生蛋被 `defaultfn` 二次覆盖为 `PERISH_MED` | [[reference/components/perishable]]；[赋值](../../../raw/current/scripts/components/perishable.lua#L247-L253) |
| 组件：stackable | `maxsize = TUNING.STACK_SIZE_SMALLITEM`＝40 | 两端由 replica 同步堆叠数 | [[reference/components/stackable]]；[显式 40](../../../raw/current/scripts/prefabs/egg.lua#L68-L69) |
| 组件：cookable | `product = "bird_egg_cooked"`；标签在 pristine 前、组件在主模拟 | 仅生蛋；熟蛋无标签无组件 | [[reference/components/cookable]]；[接线](../../../raw/current/scripts/prefabs/egg.lua#L40-L43)、[产物](../../../raw/current/scripts/prefabs/egg.lua#L56-L59) |
| 组件：tradable | `goldvalue = 1`；生蛋另写 `rocktribute = 1` | 主模拟 | [[reference/components/tradable]]；[赋值](../../../raw/current/scripts/prefabs/egg.lua#L77-L78)、[祭品值](../../../raw/current/scripts/prefabs/egg.lua#L95-L95) |
| 组件：bait | 可作为陷阱诱饵；被吃／被偷时通知占用它的陷阱 | 主模拟；`trap` 字段由陷阱写入 | [[reference/components/bait]]；[挂载](../../../raw/current/scripts/prefabs/egg.lua#L71-L71)、[通知](../../../raw/current/scripts/components/bait.lua#L7-L19) |
| 标签：`catfood` | 让浣猫把物品当猫粮接收 | 两端都在 pristine 前加 | [浣猫](../../../raw/current/scripts/prefabs/catcoon.lua#L273-L279) |
| 组件：`fertilizer`／`deployable` | 腐烂鸟蛋既可以作为肥料，又有面向地块的部署回调 | 主模拟；同一堆叠按次扣一件 | [腐烂鸟蛋](#腐烂鸟蛋)、[挂载](../../../raw/current/scripts/prefabs/egg.lua#L166-L189) |
| 资源：`anim/bird_eggs.zip` | bank `birdegg`、build `bird_eggs`，生／熟／腐烂共用一套 | 原版资源，不随页分发 | [assets](../../../raw/current/scripts/prefabs/egg.lua#L1-L5) |

### 烤制与燃烧掉落（共享规则 S1／S2 的接入）

- **S1 烤制端**：`cookable` 的 COOK 门禁是目标带 `cooker` 标签且未 `fueldepleted`（危险炉具另需专家厨师、骑乘时要求目标归自己所有）[门禁](../../../raw/current/scripts/componentactions.lua#L1105-L1114)；烹饪锅只有 `stewer` 标签与组件，不是 `cooker`[烹饪锅](../../../raw/current/scripts/prefabs/cookpot.lua#L288-L310)。**在带 `cooker` 的实体（营火、火坑、龙鳞火炉等）上烤鸟蛋**得到 `bird_egg_cooked`。
- **S2 燃烧掉落**：`DropLoot` 仅在掉落者已带 `burnt`，或正在燃烧且（无 `fueled` 或 `burnable.ignorefuel`）时，按 `BURNED_LOOT_OVERRIDES` → `<name>_cooked` → `cooked<name>` 改写[门禁与改写](../../../raw/current/scripts/components/lootdropper.lua#L415-L442)。企鸥另在点燃回调改写它抱着的生蛋（约 70% `rottenegg`、30% `bird_egg_cooked`）；原本已是熟蛋则直接改成 `rottenegg`。[企鹅](../../../raw/current/scripts/prefabs/penguin.lua#L184-L195)

## 典型接入

### 延长生蛋鲜度

- 前提与选择：服务端 `modmain.lua` 的 postinit。改 `perishable` 实例时间而不是改 `TUNING.PERISH_MED`（后者会连带所有用该档的食物）。
- 生效与撤销：`SetPerishTime` 会同时把剩余时间设为新值并重启计时，所以新生成实例立刻生效；读档实例的剩余时间由 `perishable:OnLoad` 用存档值覆盖，鲜度百分比会按新总时长重新换算。卸模组后新实例回到 `PERISH_MED`。
- 原版依据：接线在 `commonfn` 的 `SetPerishTime`＋`StartPerishing`，`defaultfn` 再覆盖一次[鲜度](../../../raw/current/scripts/prefabs/egg.lua#L61-L64)、[覆盖](../../../raw/current/scripts/prefabs/egg.lua#L93-L93)。

```lua
-- modmain.lua：把生鸟蛋的鲜度从 PERISH_MED 延到 PERISH_SLOW（10 天 → 15 天）
AddPrefabPostInit("bird_egg", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    local perishable = inst.components.perishable
    if perishable ~= nil then
        perishable:SetPerishTime(GLOBAL.TUNING.PERISH_SLOW)
    end
end)
```

- 调整与验证：`PERISH_SLOW`＝15 天＝7200 秒[档位](../../../raw/current/scripts/tuning.lua#L2059)；实测看新生成鸟蛋的鲜度条与读档后的剩余比例，不要只看组件字段。

## 常见陷阱与限制

- **误区：熟鸟蛋还能回炉烤。** `cookedfn` 调 `commonfn("cooked")` 时没传 `cookable`，既无 `cookable` 标签也无组件，COOK 动作不会出现；熟蛋也没有 `dryable` 组件或标签，进不了晾肉架（生蛋同样没有）。[熟态](../../../raw/current/scripts/prefabs/egg.lua#L103-L119)
- **误区：克劳斯袋能开出鸟蛋。** `klaussackloot` 的巨人战利品池里没有 `bird_egg`，本版重新抽取时也不再包含 `tallbirdegg`；鸟蛋的可核验来源是鸟笼与企鹅；`book_birds` 消耗鸟蛋，是去向不是来源。[战利品池](../../../raw/current/scripts/components/klaussackloot.lua#L24-L34)
- **边界：鸟笼不接受蛋。** `invalid_foods` 直接列了 `bird_egg`／`bird_egg_cooked`／`rottenegg`／`woby_treat`，即使食性是 `MEAT` 也会被拒。[拒收表](../../../raw/current/scripts/prefabs/birdcage.lua#L30-L39)、[判定](../../../raw/current/scripts/prefabs/birdcage.lua#L168-L170)
- **边界：`bait` 不等于自动进陷阱。** 它只是让陷阱能把物品登记为饵；要由陷阱侧写入 `bait.trap` 后才在被吃／被偷时收到通知。[诱饵组件](../../../raw/current/scripts/components/bait.lua#L21-L36)
- **未核验**：本页未运行游戏；鸟笼出蛋率、企鹅下蛋的时间分布、以及 `book_birds` 的实际出鸟行为都只按源码推导。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。常规巨人战利品三池均无普通鸟蛋，本版新抽取也不含高脚鸟蛋。仅静态核对，未实机测试。
- 源码审阅：Steam buildid 26797476 核对三个注册、译名与腐烂鸟蛋的来源、施肥、燃料和配方；生／熟蛋的烹饪、鲜度与其它用途沿用 Steam buildid 26474873 的源码审阅范围。
- 未覆盖：所有角色的腐烂食物结算；裂隙变异鸟的辉煌冷却参数、`book_birds` 的生成行为及 `preparedfoods` 中仅作展示卡的鸟蛋条目。
- 游戏运行：未运行。

## 相关链接

- 可食与鲜度：[[reference/components/edible]]、[[reference/components/perishable]]、[[reference/components/stackable]]
- 两条转换：[[reference/components/cookable]]、[[reference/components/tradable]]、[[reference/components/bait]]
- 同批蛋类：[[reference/prefabs/tallbird-egg]]

返回 [[index/reference/prefabs/animal-food-index|蛋奶、蜂产品与野味水产]]、[[index/reference/prefabs/index|Prefab 索引]]。
