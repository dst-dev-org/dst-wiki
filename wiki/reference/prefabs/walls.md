---
title: "墙体（wall_stone 等九种墙）"
created: "2026-11-12"
updated: "2026-12-20"
type: prefab
summary: "九种材料墙的三注册族（本体／物品／placer）：部署即半血、按血量分四档破损动画、0 血留实体不阻塞可修复，锤拆掉落随血量折算；破损墙 rubble 是独立的遗迹布局实体，非墙体的运行时破损态。"
aliases: ["wall_stone", "wall_stone_2", "wall_wood", "wall_hay", "wall_ruins", "wall_ruins_2", "wall_moonrock", "wall_dreadstone", "wall_scrap", "wall_stone_item", "wall_stone_2_item", "wall_wood_item", "wall_hay_item", "wall_ruins_item", "wall_ruins_2_item", "wall_moonrock_item", "wall_dreadstone_item", "wall_scrap_item", "wall_stone_item_placer", "wall_stone_2_item_placer", "wall_wood_item_placer", "wall_hay_item_placer", "wall_ruins_item_placer", "wall_ruins_2_item_placer", "wall_moonrock_item_placer", "wall_dreadstone_item_placer", "wall_scrap_item_placer", "brokenwall_stone", "brokenwall_stone_2", "brokenwall_wood", "brokenwall_hay", "brokenwall_ruins", "brokenwall_ruins_2", "brokenwall_moonrock", "brokenwall_dreadstone", "brokenwall_scrap", "石墙", "档案馆石墙", "木墙", "草墙", "铥墙", "档案馆铥墙", "月岩墙", "绝望石墙", "废料墙", "墙体", "围墙", "wall_dreadstone_relic", "wall_dreadstone_relicitem", "wall_hay_corn", "wall_hay_cornitem", "wall_hay_hallowed", "wall_hay_halloweditem", "wall_moonrock_victorian", "wall_moonrock_victorianitem", "wall_ruins_thulecite", "wall_ruins_thulecite2", "wall_ruins_thulecite2_alt", "wall_ruins_thulecite2item", "wall_ruins_thulecite2item_alt", "wall_ruins_thulecite_alt", "wall_ruins_thulecite_alt_item", "wall_ruins_thuleciteitem", "wall_ruins_victorian", "wall_ruins_victorianitem", "wall_stone_an", "wall_stone_ancient", "wall_stone_ancient_alt", "wall_stone_ancient_alt_item", "wall_stone_ancientitem", "wall_stone_anitem", "wall_stone_gothic", "wall_stone_gothicitem", "wall_stone_rose", "wall_stone_roseitem", "wall_stone_shell", "wall_stone_shellitem", "wall_stone_victorian", "wall_stone_victorianitem", "wall_wood_ornate", "wall_wood_ornateitem"]
tags: [prefab, item, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/walls.lua", "prefabs/brokenwalls.lua", "components/health.lua", "components/repairable.lua", "components/map.lua", "components/deployable.lua", "components/builder.lua", "recipes.lua", "constants.lua", "tuning.lua", "standardcomponents.lua", "prefabutil.lua", "map/layouts.lua", "map/static_layouts/rooms/archive_hallway/one.lua", "map/static_layouts/barracks.lua", "map/static_layouts/maxwellhome.lua", "map/static_layouts/MAX_puzzle1.lua", "map/static_layouts/teleportato_box_layout.lua", "map/static_layouts/simple_base.lua", "map/static_layouts/beefalo_farm.lua", "map/static_layouts/pigguards.lua", "map/static_layouts/ruined_base.lua", "map/static_layouts/trap_sleepingspider.lua", "map/static_layouts/walledgarden.lua", "map/static_layouts/altar.lua", "prefabs/cave.lua", "components/burnable.lua", "mainfunctions.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "skins_defs_data.lua", "components/playercontroller.lua", "components/inventoryitem_replica.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 墙体（wall_stone 等九种墙）

## 快速判断

- 职责与适用：`walls.lua` 用一个 `MakeWallType` 工厂循环产出九种材料墙，每种 3 个注册（本体 `wall_<name>`、物品 `wall_<name>_item`、放置器 `wall_<name>_item_placer`，[L377-L379](../../../raw/current/scripts/prefabs/walls.lua#L377-L379)）；`brokenwalls.lua` 产出同九种的破损墙实体 `brokenwall_<name>`（[L89](../../../raw/current/scripts/prefabs/brokenwalls.lua#L89)）。做墙类部署建筑、血量档位表现或修复链时参照本页。
- 优先使用：部署/阻挡/受击/锤拆的通用链沿用 [[reference/prefabs/fences|栅栏与电栅栏]] 的 [[reference/prefabs/fences#部署建筑通用链主章节|部署建筑通用链]]；本页只写墙体差异。修复通道细节归 [[reference/components/repairable]]／[[reference/components/repairer]]。
- 重要副作用：部署出来的墙是**半血**（`SetCurrentHealth(maxhealth*.5)`，[L342](../../../raw/current/scripts/prefabs/walls.lua#L340-L348)）；0 血不清除实体，只关障碍并切破损动画，可修复复原（[onhealthchange](../../../raw/current/scripts/prefabs/walls.lua#L58-L72)）；锤拆掉落量随当前血量折算（[onhammered](../../../raw/current/scripts/prefabs/walls.lua#L167-L182)）。
- 修改边界：墙体不可旋转（无 `rotatableobject`，部署后无栅栏式朝向校准）；本页不覆盖文件名相近的其他阻挡实体——`atrium_fence`、`crabking_icewall`、`wagpunk_cagewall` 在各自文件独立注册，不属于本族工厂。未运行游戏，全文 source-reviewed。

## 注册与构造

`walldata` 九行驱动 [MakeWallType](../../../raw/current/scripts/prefabs/walls.lua#L135-L380) 循环注册 27 项（[L386-L437](../../../raw/current/scripts/prefabs/walls.lua#L386-L437)）；`MATERIALS` 键值为小写字符串（[constants.lua L1939-L1959](../../../raw/current/scripts/constants.lua#L1939-L1959)）。

| `name`（→注册前缀） | 中文名（[po](../../../raw/current/scripts/languages/chinese_s.po#L354425-L354502)） | 血量／锤次 | 玩家减伤 | 掉落 loot | 修复材料 | 特化 |
|---|---|---|---|---|---|---|
| `stone`（及 `stone_2`） | 石墙／档案馆石墙 | 400／3 | 无 | rocks×2 | stone | 布局放置最多的墙型（296+189 处） |
| `wood` | 木墙 | 200／3 | 无 | log×2 | wood | 可燃＋物品浮水；flashpoint 30-40 |
| `hay` | 草墙 | 100／3 | 无 | cutgrass×2 | hay | 可燃＋物品浮水 |
| `ruins`（及 `ruins_2`） | 铥墙／档案馆铥墙 | 800／3 | 无 | thulecite_pieces×2 | thulecite | `wall_ruins_item` 配方 nounlock |
| `moonrock` | 月岩墙 | 600／25 | 0.25 | moonrocknugget×2 | moonrock | 无视觉特化 |
| `dreadstone` | 绝望石墙 | 800／25 | 0.25 | dreadstone×2 | dreadstone（修复 320） | 独立 bank `wall_dreadstone`；红纹符号高亮（本体/物品 `SetSymbolLightOverride("wall_segment_red",1)`，[L295-L297](../../../raw/current/scripts/prefabs/walls.lua#L295-L297)、[L199-L201](../../../raw/current/scripts/prefabs/walls.lua#L199-L201)） |
| `scrap` | 废料墙 | 600／10 | 0.25 | wagpunk_bits×1 | gears（修复 320） | maxloots 1 |

血量常量出自 [tuning.lua L2141-L2175](../../../raw/current/scripts/tuning.lua#L2141-L2175)（`REPAIR_DREADSTONE_HEALTH`/`REPAIR_SCRAP_HEALTH`＝80，修复值 ×4）。共同构造与 [[reference/prefabs/fences|栅栏族]] 的 MakeWall 相同：EightFaced、`MakeObstaclePhysics(.5)`＋`DontRemoveOnSleep`、`SetDeploySmartRadius(0.5)`、标签 `wall`＋`noauradamage`＋`electricdamageimmune`＋`data.tags`（stone/wood/grass/ruins/moonrock/dreadstone/scrap）、寻路墙 net_bool（[L272-L310](../../../raw/current/scripts/prefabs/walls.lua#L272-L310)）。差异：墙体无 door/activatable/klaussacklock 分支，bank 用通用 `wall`（dreadstone 用 `wall_dreadstone`，[L148](../../../raw/current/scripts/prefabs/walls.lua#L148)），`scrapbook_specialinfo="WALLS"`（[L318-L319](../../../raw/current/scripts/prefabs/walls.lua#L318-L319)）。物品端三注册的工厂与栅栏族一致（`ondeploy` 吸附 **1×1 世界单位格**中心 `floor+0.5`——非地图瓦格（4 单位，[TILE_SCALE](../../../raw/current/scripts/constants.lua#L17)）、`stackable:Get():Remove()` 扣件、皮肤传递，[ondeploywall L150-L165](../../../raw/current/scripts/prefabs/walls.lua#L150-L165)）。

`brokenwalls.lua` 以同构 `walldata`（[L94-L105](../../../raw/current/scripts/prefabs/brokenwalls.lua#L94-L105)）注册 9 个 `brokenwall_<name>`（见[破损墙 rubble](#破损墙-rubble)）。

生成点：物品端七种有建造配方（见[配方与名称](#配方与名称)），`wall_stone_2_item`／`wall_ruins_2_item` 仅 DeconstructRecipe。六种墙有静态布局放置（`grep 'type = "wall_' map/` 计数，2026-11-12）：

| 墙 | 布局放置数 | 示例布局（[layouts.lua](../../../raw/current/scripts/map/layouts.lua) 注册行） |
|---|---|---|
| `wall_stone` | 296 | [maxwellhome.lua](../../../raw/current/scripts/map/static_layouts/maxwellhome.lua)（10 处）、[MAX_puzzle1.lua](../../../raw/current/scripts/map/static_layouts/MAX_puzzle1.lua)（78）、[teleportato_box_layout.lua](../../../raw/current/scripts/map/static_layouts/teleportato_box_layout.lua)（12）、[simple_base.lua](../../../raw/current/scripts/map/static_layouts/simple_base.lua) 等（MaxwellHome L616、MaxPuzzle1 L708、TeleportatoBoxLayout L667、SimpleBase L253） |
| `wall_wood` | 313 | [beefalo_farm.lua](../../../raw/current/scripts/map/static_layouts/beefalo_farm.lua)（96）、[pigguards.lua](../../../raw/current/scripts/map/static_layouts/pigguards.lua)（92）、[ruined_base.lua L260](../../../raw/current/scripts/map/static_layouts/ruined_base.lua#L260-L271)（RuinedBase L258、PigGuards L538） |
| `wall_hay` | 174 | [ruined_base.lua L106](../../../raw/current/scripts/map/static_layouts/ruined_base.lua#L106-L117)、[trap_sleepingspider.lua](../../../raw/current/scripts/map/static_layouts/trap_sleepingspider.lua)（44） |
| `wall_ruins` | 80 | [walledgarden.lua L155](../../../raw/current/scripts/map/static_layouts/walledgarden.lua#L155-L168)、[altar.lua](../../../raw/current/scripts/map/static_layouts/altar.lua)（18）、barracks（11）（WalledGarden L790、AltarRoom L811） |
| `wall_stone_2` | 189 | 档案馆布局（[archive_hallway/one.lua L246](../../../raw/current/scripts/map/static_layouts/rooms/archive_hallway/one.lua#L246-L259) 等） |
| `wall_ruins_2` | 41 | 档案馆布局；`cave.lua` 中 `wall_ruins_2` 引用已被注释（[L131](../../../raw/current/scripts/prefabs/cave.lua#L131)） |
| `wall_moonrock`／`wall_dreadstone`／`wall_scrap` | 0 | 无布局生成点（检索范围 `map/` 全目录与注册清单，2026-11-12） |

### 墙体皮肤与套件

本节核验于 Steam buildid 26797476。表内共 34 个 `CreatePrefabSkin` 注册，`type` 均为 `item`。每行部署皮肤的 `base_prefab` 是首列，套件皮肤的 `base_prefab` 是首列加 `_item`，两种形态各列在相应的 `PREFAB_SKINS` 下。简中名称在同一行内共用。[SK16 注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L13984-L14183)、[SK17 注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14185-L14364)、[宿主列表](../../../raw/current/scripts/prefabskins.lua#L2122-L2191)、[简中名称键](../../../raw/current/scripts/languages/chinese_s.po#L411795-L411962)

| 本体宿主 | 简中名 | 套件皮肤 | 同款本体皮肤 |
|---|---|---|---|
| `wall_dreadstone` | 分层绝望石墙 | `wall_dreadstone_relicitem` | `wall_dreadstone_relic` |
| `wall_hay` | 玉米墙 | `wall_hay_cornitem` | `wall_hay_corn` |
| `wall_hay` | 南瓜地围墙 | `wall_hay_halloweditem` | `wall_hay_hallowed` |
| `wall_moonrock` | 月光维多利亚墙 | `wall_moonrock_victorianitem` | `wall_moonrock_victorian` |
| `wall_ruins` | 远古装饰墙 | `wall_ruins_thuleciteitem` | `wall_ruins_thulecite` |
| `wall_ruins` | 远古装饰墙 | `wall_ruins_thulecite_alt_item` | `wall_ruins_thulecite_alt` |
| `wall_ruins` | 远古装饰墙 | `wall_ruins_thulecite2item` | `wall_ruins_thulecite2` |
| `wall_ruins` | 远古装饰墙 | `wall_ruins_thulecite2item_alt` | `wall_ruins_thulecite2_alt` |
| `wall_ruins` | 维多利亚铥墙 | `wall_ruins_victorianitem` | `wall_ruins_victorian` |
| `wall_stone` | 新石墙 | `wall_stone_anitem` | `wall_stone_an` |
| `wall_stone` | 远古石墙 | `wall_stone_ancientitem` | `wall_stone_ancient` |
| `wall_stone` | 远古石墙 | `wall_stone_ancient_alt_item` | `wall_stone_ancient_alt` |
| `wall_stone` | 哥特柱 | `wall_stone_gothicitem` | `wall_stone_gothic` |
| `wall_stone` | 玫瑰花瓣柱 | `wall_stone_roseitem` | `wall_stone_rose` |
| `wall_stone` | 贝艺墙 | `wall_stone_shellitem` | `wall_stone_shell` |
| `wall_stone` | 维多利亚石墙 | `wall_stone_victorianitem` | `wall_stone_victorian` |
| `wall_wood` | 胡桃木书架 | `wall_wood_ornateitem` | `wall_wood_ornate` |

- **套件、部署与清除。** 套件回调把 build 存入 `linked_skinname`，库存图用套件皮肤键。墙部署仍按材料生成原 `wall_<材料>`，传入 `linked_skinname` 和 `skin_id`，预览取套件的 `AnimState:GetSkinBuild()` 给原 `wall_<材料>_item_placer`。清除恢复该材料的默认 build。套件还清空 `linked_skinname` 并恢复库存图。[皮肤回调](../../../raw/current/scripts/prefabskin.lua#L2775-L2909)、[清除回调绑定](../../../raw/current/scripts/prefabskin.lua#L4157-L4162)、[部署回调](../../../raw/current/scripts/prefabs/walls.lua#L148-L165)、[实体与预览注册](../../../raw/current/scripts/prefabs/walls.lua#L377-L379)、[预览取参](../../../raw/current/scripts/components/playercontroller.lua#L2897-L2918)、[放置器命名](../../../raw/current/scripts/components/inventoryitem_replica.lua#L360-L369)
- **同名异注册。** 铥墙 `thulecite` 与 `thulecite2` 简中都叫远古装饰墙，各用自己的 build。它们各自的 `_alt` 和远古石墙的 `_alt` 是 `Loyal` 注册，与对应普通版共用 build。因此这三种 `_alt` 套件传给预览和部署的皮肤键都是对应的普通版 build 名，部署仍携带原 `skin_id`。库存链接另有定义。例如 `wall_stone_ancient_alt_item` 链到 `wall_stone_ancient_alt`，铥墙 `thulecite2` 及其套件的库存链接指向相应普通版或 `_alt` 的 `thulecite` 主款。`wall_ruins_thulecite` 的 `granted_items` 列出 `wall_ruins_thulecite2`，`wall_ruins_thulecite_alt` 则列出 `wall_ruins_thulecite2_alt` 和 `wall_ruins_thulecite2item_alt`。[铥墙普通／Loyal 注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14074-L14160)、[石墙普通／Loyal 注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14196-L14237)、[库存链接](../../../raw/current/scripts/skins_defs_data.lua#L5062-L5080)
- **血量档共用同一皮肤。** `SetSkin` 更换 build 后，预览仍播放 `half`，部署本体仍以半血开始。墙本体按血量播放 `onequarter`、`half`、`threequarter`、`fullA/B/C`，血量降为 0 时在同一实体上播放 `broken`，由原有 bank 和当前 build 提供表现。绝望石墙继续使用自己的 bank 和原构造中的红纹符号高亮设置。布局残骸 `brokenwall_*` 有独立工厂并直接设置默认墙 build。`wall_stone_2`、`wall_ruins_2` 由各自的 `walldata` 行构造。铥墙 `thulecite2` 皮肤绑定的是 `wall_ruins`。[血量档动画](../../../raw/current/scripts/prefabs/walls.lua#L30-L72)、[本体初始表现](../../../raw/current/scripts/prefabs/walls.lua#L281-L297)、[半血初始化](../../../raw/current/scripts/prefabs/walls.lua#L340-L348)、[预览动画](../../../raw/current/scripts/prefabs/walls.lua#L377-L379)、[残骸构造](../../../raw/current/scripts/prefabs/brokenwalls.lua#L46-L54)、[墙变体定义](../../../raw/current/scripts/prefabs/walls.lua#L386-L393)、[铥墙皮肤基名](../../../raw/current/scripts/prefabs/skinprefabs.lua#L14085-L14104)

## 血量、破损与修复（墙体差异）

- 生成即半血：`SetMaxHealth(maxhealth)` 后 `SetCurrentHealth(maxhealth*.5)`，初始动画 `half`（[L293](../../../raw/current/scripts/prefabs/walls.lua#L291-L297)、[L340-L348](../../../raw/current/scripts/prefabs/walls.lua#L340-L348)）。世界生成放置的墙同样半血。
- 破损分档：血量百分比 ≤0/0.4/0.5/0.99/1 对应 `broken/onequarter/half/threequarter/full` 动画；满血档在 `fullA/B/C` 中按世界坐标伪随机取一（同位置稳定，[anims 表 L30-L37](../../../raw/current/scripts/prefabs/walls.lua#L30-L37)、[resolveanimtoplay](../../../raw/current/scripts/prefabs/walls.lua#L39-L56)）。`ondelta` 驱动换档，跨 0 边界时切换障碍状态：到 0 关障碍＋寻路（可通行），从 0 回升重开（[onhealthchange](../../../raw/current/scripts/prefabs/walls.lua#L58-L72)）。
- **0 血不消失**：墙没有 death→Remove 监听，没有 `brokenwall_*` 替换——破损态就是本体 0 血的状态；读档若已死则关障碍（[onload](../../../raw/current/scripts/prefabs/walls.lua#L78-L84)）。
- 玩家伤害吸收：仅 moonrock/dreadstone/scrap 设 `playerabsorb=0.25`，即玩家攻击只结算 75%（[health.lua L629](../../../raw/current/scripts/components/health.lua#L629)、[SetAbsorptionAmountFromPlayer](../../../raw/current/scripts/components/health.lua#L445-L447)）；非玩家攻击与其他墙全额。与栅栏不同，墙体血量是**实伤池**：weapon 攻击打 health，锤击打 workable（`onhit` 只换动画与音效，[L244-L255](../../../raw/current/scripts/prefabs/walls.lua#L244-L255)）。
- 锤拆：`ACTIONS.HAMMER`，workleft=`maxwork or 3`（moonrock/dreadstone 25、scrap 10）；`onhammered` 按 `max(1, floor(maxloots×血量百分比))` 个 `loot` 逐个 `SpawnLootPrefab`（满血 2 个、破墙保底 1 个；scrap maxloots=1），随后 `collapse_small`（材质随 data.material）＋`Remove`（[L167-L182](../../../raw/current/scripts/prefabs/walls.lua#L167-L182)、[L364-L368](../../../raw/current/scripts/prefabs/walls.lua#L364-L368)）。作祟不推进拆除（`MakeHauntableWork` 注册的空回调返回 false，[standardcomponents.lua L1060-L1108](../../../raw/current/scripts/standardcomponents.lua#L1060-L1108)）。
- 修复（[[reference/components/repairable]] 四通道中的 health 通道）：材料匹配要求目标端 `repairmaterial` 与物品端 `repairer.repairmaterial` **严格相等**（[repairable.lua L153-L156](../../../raw/current/scripts/components/repairable.lua#L153-L156)）。目标端有覆写（[L324-L334](../../../raw/current/scripts/prefabs/walls.lua#L324-L334)）：ruins→`thulecite`、scrap→`gears`、`ruins_2`→`thulecite`、`stone_2`→`stone`，其余＝data.name；物品端**无** _2 覆写（[L223-L225](../../../raw/current/scripts/prefabs/walls.lua#L223-L225)），`repairmaterial` 直接取 data.name——`wall_stone_2_item`（`"stone_2"`）／`wall_ruins_2_item`（`"ruins_2"`）修不上任何墙，是**死材料**；`wall_stone_item`（`"stone"`）可修 stone_2 本体、`wall_ruins_item`（`"thulecite"`）可修 ruins_2 本体。修复量：dreadstone/scrap 320，其余 maxhealth/6（[L223-L225](../../../raw/current/scripts/prefabs/walls.lua#L223-L225)）；修复只回血不回锤击工作量，成功后 `onrepaired` 播放置音效并重开障碍（[L257-L262](../../../raw/current/scripts/prefabs/walls.lua#L257-L262)）。
- 破墙修复门禁（`ValidRepairFn` 三段顺序判定，[L108-L133](../../../raw/current/scripts/prefabs/walls.lua#L108-L133)）：①物理已激活的墙直接放行；②落点 `IsAboveGroundAtPoint` 为真（正常实地）放行，**站玩家也不拦**；③仅当①②都未过且 `IsVisualGroundAtPoint` 为真——陆地视觉外沿/overhang（[map.lua L10、L44-L66](../../../raw/current/scripts/components/map.lua#L44-L66)，visual ground 含地缘外沿，不是"水面"）——才扫半径 1 内可见、无父实体、非 placer 的玩家，同 **1×1 世界单位格**（floor 对齐）有玩家则拒绝；未命中 visual ground 的点（如开阔海面格）不查玩家、直接放行。占位检查之后仍有修理链自身门禁（材料严格相等与未满血，[repairable.lua L148-L166](../../../raw/current/scripts/components/repairable.lua#L148-L166)、[L106-L115](../../../raw/current/scripts/components/repairable.lua#L106-L115)）。
- 可燃性与两种火终态：wood/hay `MakeMediumBurnable`（无 structure 参数）＋`MakeLargePropagator`、`flammability=.5`、`nocharring=true`，wood 的 propagator `flashpoint` 压到 30-40（[L350-L362](../../../raw/current/scripts/prefabs/walls.lua#L350-L362)）；可燃墙 **fire damage 与烧毁移除并存**——火伤正常进血量（未设 `fire_damage_scale=0`），烧毁走默认回调 `DefaultBurntFn`（[standardcomponents.lua L166-L187](../../../raw/current/scripts/standardcomponents.lua#L166-L187)）经 `onburnt`（[burnable.lua L297-L299](../../../raw/current/scripts/components/burnable.lua#L297-L299)）**直接 Remove**，无破损墙替换态；灰烬只在 `not Map:IsOceanAtPoint` 落点生成、实体移除在该条件外（[DefaultBurntFn L18-L44](../../../raw/current/scripts/standardcomponents.lua#L18-L44)），水上烧毁不保证灰烬。其余七种不可燃墙 `fire_damage_scale=0` 且无 burnable。
- 物品态：堆叠 20、`wallbuilder` 标签；wood/hay 物品浮水且可燃可作燃料，其余 `SetSinks(true)` 沉水（[L184-L242](../../../raw/current/scripts/prefabs/walls.lua#L184-L242)）。

## 破损墙 rubble

- 独立主体，**不是** `wall_<name>` 的运行时破损态：`brokenwalls.lua` 自建 `MakeWallType`（与 walls.lua 的同名全局函数互覆，返回值即时消费互不影响，[L6](../../../raw/current/scripts/prefabs/brokenwalls.lua#L6)），实体固定播 `broken` 动画（[L52-L54](../../../raw/current/scripts/prefabs/brokenwalls.lua#L52-L54)）。
- 无 health/combat/repairable/hauntable：不可被攻击、不可修复，只有 workable HAMMER 3 次；`onhammered` 掉落**有条件**——掉落分支要求 `data.maxloots ~= nil and data.loot ~= nil`（[L19-L25](../../../raw/current/scripts/prefabs/brokenwalls.lua#L19-L25)），walldata 只有 stone/stone_2（rocks）、wood（log）、hay（cutgrass）四行带 `loot`，这四型恒掉 **1 个**（`num_loots=1`）；ruins/ruins_2/moonrock/dreadstone/scrap 五型无 `loot` 字段，锤拆只出 collapse FX＋Remove、**零掉落**（[L80-L84](../../../raw/current/scripts/prefabs/brokenwalls.lua#L80-L84)、[L94-L105](../../../raw/current/scripts/prefabs/brokenwalls.lua#L94-L105)）。
- 名称固定用 `STRINGS.NAMES["WALL_RUINS"]`＝"铥墙"（`named` 组件），检查名 `inspectable.nameoverride = wall_<name>`（[L72-L78](../../../raw/current/scripts/prefabs/brokenwalls.lua#L72-L78)）；标签 `wall`＋材料 tags（[L46-L50](../../../raw/current/scripts/prefabs/brokenwalls.lua#L46-L50)）。
- 生成点＝遗迹静态布局（`barracks`、`barracks_two`、`altar`、`walls_straight` 等大量 `type="brokenwall_ruins"` 条目，[barracks.lua L167](../../../raw/current/scripts/map/static_layouts/barracks.lua#L167-L178) 起）；walls.lua 的 `prefabs` 依赖声明（[L142-L146](../../../raw/current/scripts/prefabs/walls.lua#L142-L146)）只是声明，运行时无代码生成 `brokenwall_*`。

## 配方与名称

| 注册名 | 配方 | 证据 |
|---|---|---|
| `wall_hay_item` | cutgrass×4＋twigs×2，SCIENCE_ONE，产 4 | [recipes.lua L595-L604](../../../raw/current/scripts/recipes.lua#L595-L604) |
| `wall_wood_item` | boards×2＋rope×1，SCIENCE_ONE，产 8 | 同上 |
| `wall_stone_item` | cutstone×2，SCIENCE_TWO，产 6 | 同上 |
| `wall_moonrock_item` | moonrocknugget×4，SCIENCE_TWO，产 4 | 同上 |
| `wall_scrap_item` | wagpunk_bits×4，SCIENCE_TWO，产 4 | 同上 |
| `wall_dreadstone_item` | dreadstone×4，TECH.LOST，产 4 | 同上；TECH.LOST 不能经原型机/工位解锁，蓝图 prefab `wall_dreadstone_item_blueprint` 已注册（同 [[reference/prefabs/fences|栅栏页]] 蓝图链口径），生成点＝击败 Daywalker 的恒掉掉落（[daywalker.lua L41](../../../raw/current/scripts/prefabs/daywalker.lua#L41)、[L1100-L1102](../../../raw/current/scripts/prefabs/daywalker.lua#L1100-L1102)） |
| `wall_ruins_item` | thulecite×1，ANCIENT_TWO＋`nounlock`（nounlock 配方只能经制作工位解锁，[builder.lua L280-L281](../../../raw/current/scripts/components/builder.lua#L280-L281)），产 6 | [L797](../../../raw/current/scripts/recipes.lua#L797) |
| `wall_stone_2_item`／`wall_ruins_2_item` | 无建造配方，仅 DeconstructRecipe（cutstone×2／thulecite×1） | [L1618-L1619](../../../raw/current/scripts/recipes.lua#L1618-L1619) |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：health | 实伤池、`ondelta` 换档、playerabsorb | 全部本体 | [[reference/components/health]]；[L340-L348](../../../raw/current/scripts/prefabs/walls.lua#L340-L348) |
| 组件：repairable / repairer | health 通道修复，材料小写匹配；目标端有 _2 覆写、物品端无 | 本体＋物品**非对称**（两件 _2 物品是死材料） | [[reference/components/repairable]]、[[reference/components/repairer]]；[L324-L334](../../../raw/current/scripts/prefabs/walls.lua#L324-L334) |
| 组件：workable/combat | HAMMER 拆除；combat 只做受击表现 | 全部本体 | [L244-L255](../../../raw/current/scripts/prefabs/walls.lua#L244-L255)、[L364-L368](../../../raw/current/scripts/prefabs/walls.lua#L364-L368) |
| 组件：burnable/propagator/fuel | wood/hay 可燃；物品态 wood/hay 带燃料 | 见血量节 | [L227-L233](../../../raw/current/scripts/prefabs/walls.lua#L227-L233)、[L350-L362](../../../raw/current/scripts/prefabs/walls.lua#L350-L362) |
| 组件：deployable / named / inspectable | WALL 部署；本体无 named（破损墙才有） | 物品态／brokenwall | [[reference/components/deployable]]、[[reference/components/named]]；[L150-L165](../../../raw/current/scripts/prefabs/walls.lua#L150-L165)、[L77-L78](../../../raw/current/scripts/prefabs/brokenwalls.lua#L77-L78) |
| 组件：hauntable | `MakeHauntableWork`（无效果段）／物品 `MakeHauntableLaunch` | 全族 | [[reference/components/hauntable]]；[standardcomponents.lua L1060-L1108](../../../raw/current/scripts/standardcomponents.lua#L1060-L1108) |
| 关联 Prefab：collapse_small | 锤拆 FX，材质随 data.material | 全族 | [L175-L179](../../../raw/current/scripts/prefabs/walls.lua#L175-L179) |
| 关联 Prefab：fence_rotator（工具） | 不适用：墙无 `rotatableobject`，`ROTATE_FENCE` 不会命中 | 对比项 | [[reference/components/fencerotator]]；[componentactions.lua L2327-L2330](../../../raw/current/scripts/componentactions.lua#L2327-L2330) |
| 资源：wall.zip＋wall_<name>.zip | 工厂统一声明两份动画 | 9 族共享 | [L136-L139](../../../raw/current/scripts/prefabs/walls.lua#L136-L139) |

## 典型接入

### 更换墙体修复材料（两端必须同改）

- 前提与选择：`modmain.lua` 服务端；`repairable:Repair` 要求目标端与材料端 `repairmaterial` 相等（[repairable.lua L153-L156](../../../raw/current/scripts/components/repairable.lua#L153-L156)），只改一端会让原物品再也修不上。
- 生效与撤销：影响**之后创建或读档重建**的实体——载入经 `SpawnPrefab` 触发当前 PrefabPostInit 再应用存档数据（[SpawnPrefab 的 PostInit](../../../raw/current/scripts/mainfunctions.lua#L394-L407)、[SpawnSaveRecord](../../../raw/current/scripts/mainfunctions.lua#L464-L475)），已存的石墙与墙物品被重建后修理即走新材质；本会话已在内存的既有实体不受影响；`repairmaterial` 是带监听的 Class 字段，赋值即更新 `repairable_<材料>` 标签（[repairable.lua L1-L11](../../../raw/current/scripts/components/repairable.lua#L1-L11)）。
- 原版依据：两端材料出自 walls.lua 的 `data.name` 分派（[L223-L225](../../../raw/current/scripts/prefabs/walls.lua#L223-L225)、[L324-L334](../../../raw/current/scripts/prefabs/walls.lua#L324-L334)）。

```lua
-- modmain.lua：把石墙的修复材料改成木头（目标端与物品端必须同改才匹配）
AddPrefabPostInit("wall_stone", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    inst.components.repairable.repairmaterial = GLOBAL.MATERIALS.WOOD
end)

AddPrefabPostInit("wall_stone_item", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    inst.components.repairer.repairmaterial = GLOBAL.MATERIALS.WOOD
end)
```

- 调整与验证：改后 `wall_stone_item` 可修 `wall_stone`；其他可带 `repairer.repairmaterial="wood"` 的材料（如 log）同样生效。修复量沿用物品端 `healthrepairvalue`（石墙 400/6）。注意 `_2` 本体的物品端（`wall_stone_2_item`）本就因缺覆写而失配（见血量节），改 `_2` 目标端时物品端要一并处理，否则死材料更难对齐。示例为语法完整片段，未实测。

## 常见陷阱与限制

- **部署半血**：新墙只有一半血量与 `half` 外观；写"400 血石墙"时须注明部署初值 200。
- **0 血≠残骸实体**：`wall_<name>` 0 血仍是可修复本体；`brokenwall_*` 是另一族布局实体，两者不要互换归属（`prefabs` 依赖声明不构成生成证据）。
- **锤拆掉落随血量折算**：满血拆才有全额 2 个；破墙（0 血）锤拆保底 1 个。`brokenwall_*` 恒 1 个且仅限带 `loot` 字段的四型；布局中最常见的 `brokenwall_ruins` 属无 `loot` 五型，锤拆什么都不掉。
- **修复不回工作量**：修血不回复已被锤掉的 workable 进度；墙体 `SetWorkRepairable` 未开启。
- **同单位格互斥**：墙与栅栏共用 `wall` 占位校验，按 **1×1 世界单位格**（floor 对齐）匹配，同一地图瓦片（4 单位）内可有多个墙/栅栏位置；玩家占格只在视觉地面外沿分支参与检查（`check_player=is_overhang`，[map.lua L328-L343](../../../raw/current/scripts/components/map.lua#L328-L343)、[L189-L192](../../../raw/current/scripts/components/map.lua#L189-L192)），正常实地上站玩家不禁放；其他建筑经通用 `IsNearOther`（间距 1）阻挡（[[reference/prefabs/fences|栅栏页]]部署节）。
- **负面断言范围**：本页"无布局生成点"的检索范围是 `raw/current/scripts/map/` 全目录、注册清单与配方（2026-11-12）；`debugkeys.lua` 的墙生成是调试命令路径，不构成玩家可达入口。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。MakeHauntableWork 注册返回假的空回调，不消耗工作量。仅静态核对，未实机测试。
- 源码审阅：2026-11-12，Steam buildid 26474873。覆盖 walls.lua 全文（27 注册、walldata 九行、部署/血量/修复/锤拆链）、brokenwalls.lua 全文（9 注册）；消费端核验：health 的 absorb 结算与 playerabsorb 语义、repairable 的 Repair 分支与材料监听、map 的 WALL 部署校验（沿栅栏页同版核验）、recipes/tuning/constants 数值、po 名称键、六型墙的静态布局生成（`grep 'type = "wall_' map/` 全目录计数＋示例文件抽查：maxwellhome、MAX_puzzle1、teleportato_box_layout、simple_base、beefalo_farm、pigguards、ruined_base、trap_sleepingspider、walledgarden、altar、barracks、archive_hallway/one）与 layouts.lua 注册行、cave.lua 注释行、brokenwalls loot 字段逐行。未覆盖：`scrapbook_specialinfo="WALLS"` 的图鉴展示细节、皮肤变体资源、`_named` 标签优化路径的复刻行为（named 组件复制惯例）。
- 皮肤增补：2026-11-29，Steam buildid 26797476。逐名核对 34 个注册的类型、宿主列表、库存链接和简中名，核对部署、预览、血量档与 `_alt` 共用 build。尚未核验动画资源内容、实际渲染和凭据结算。
- 游戏运行：未运行。
- 结构检查：交稿前自检源码锚点首尾、注册清单与索引草案（见交付回报）。
返回 [[index/reference/prefabs/living-supplies-index|生活用品与建材]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
