---
title: "海鱼：小型与中型鱼群及物品态（oceanfish_small_1～9、oceanfish_medium_1～9）"
created: "2026-11-09"
updated: "2026-12-20"
type: prefab
summary: "18 种海鱼的世界态、物品态与游动鱼群共用 oceanfishdef。查按季节和地皮选种、固定浅滩放鱼、钓获与回水、鲜度及重鱼掉落。"
aliases: ["oceanfish_small_1", "oceanfish_medium_1", "oceanfish_small_2", "oceanfish_medium_2", "oceanfish_small_3", "oceanfish_medium_3", "oceanfish_small_4", "oceanfish_medium_4", "oceanfish_small_5", "oceanfish_medium_5", "oceanfish_small_6", "oceanfish_medium_6", "oceanfish_small_7", "oceanfish_medium_7", "oceanfish_small_8", "oceanfish_medium_8", "oceanfish_small_9", "oceanfish_medium_9", "oceanfish_small_1_inv", "oceanfish_medium_1_inv", "oceanfish_small_2_inv", "oceanfish_medium_2_inv", "oceanfish_small_3_inv", "oceanfish_medium_3_inv", "oceanfish_small_4_inv", "oceanfish_medium_4_inv", "oceanfish_small_5_inv", "oceanfish_medium_5_inv", "oceanfish_small_6_inv", "oceanfish_medium_6_inv", "oceanfish_small_7_inv", "oceanfish_medium_7_inv", "oceanfish_small_8_inv", "oceanfish_medium_8_inv", "oceanfish_small_9_inv", "oceanfish_medium_9_inv", "小孔雀鱼", "针鼻喷墨鱼", "小饵鱼", "三文鱼苗", "爆米花鱼", "落叶比目鱼", "花朵金枪鱼", "炽热太阳鱼", "口水鱼", "泥鱼", "斑鱼", "浮夸狮子鱼", "黑鲶鱼", "玉米鳕鱼", "花锦鲤", "金锦鲤", "冰鲷鱼", "甜味鱼", "海鱼", "海洋鱼", "海钓鱼", "鱼群", "oceanfish_shoalspawner", "斑鱼浅滩", "鱼群生成器", "ocean_shoal", "schoolherd_oceanfish_small_1", "schoolherd_oceanfish_small_2", "schoolherd_oceanfish_small_3", "schoolherd_oceanfish_small_4", "schoolherd_oceanfish_small_5", "schoolherd_oceanfish_small_6", "schoolherd_oceanfish_small_7", "schoolherd_oceanfish_small_8", "schoolherd_oceanfish_small_9", "schoolherd_oceanfish_medium_1", "schoolherd_oceanfish_medium_2", "schoolherd_oceanfish_medium_3", "schoolherd_oceanfish_medium_4", "schoolherd_oceanfish_medium_5", "schoolherd_oceanfish_medium_6", "schoolherd_oceanfish_medium_7", "schoolherd_oceanfish_medium_8", "schoolherd_oceanfish_medium_9"]
tags: [prefab, creature, item, food]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/oceanfish.lua", "prefabs/oceanfishdef.lua", "prefabs/oceanfish_shoalspawner.lua", "prefabs/schoolherd.lua", "components/schoolspawner.lua", "brains/oceanfishbrain.lua", "stategraphs/SGoceanfish.lua", "components/oceanfishable.lua", "components/oceanfishingrod.lua", "components/oceanfishinghook.lua", "prefabs/oceanfishingbobber.lua", "prefabs/oceanfishingrod.lua", "prefabs/oceanfishinglure.lua", "components/weighable.lua", "components/lootdropper.lua", "components/perishable.lua", "components/preserver.lua", "components/cookable.lua", "components/edible.lua", "components/eater.lua", "components/tradable.lua", "components/heater.lua", "components/firedetector.lua", "components/wateryprotection.lua", "components/propagator.lua", "components/luckitem.lua", "components/murderable.lua", "components/childspawner.lua", "components/complexprojectile.lua", "components/malbatrossspawner.lua", "standardcomponents.lua", "actions.lua", "componentactions.lua", "containers.lua", "prefabs/fish_box.lua", "prefabs/waterplant.lua", "prefabs/chum.lua", "prefabs/books.lua", "prefabs/waterprojectiles.lua", "prefabs/forest.lua", "map/rooms/forest/terrain_ocean.lua", "map/forest_map.lua", "tiledefs.lua", "tilemanager.lua", "constants.lua", "tuning.lua", "languages/chinese_s.po", "screens/redux/scrapbookdata.lua", "map/customize.lua", "widgets/redux/worldcustomizationlist.lua", "map/ocean_gen.lua", "components/retrofitforestmap_anr.lua", "simutil.lua", "components/map.lua", "components/homeseeker.lua", "entityscript.lua", "mainfunctions.lua", "gamelogic.lua", "components/herd.lua", "components/knownlocations.lua", "components/timer.lua", "prefabs/fishschoolspawnblocker.lua", "components/oceantrawler.lua", "components/herdmember.lua", "prefablist.lua", "components/specialeventsetup.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: complex
---

# 海鱼：小型与中型鱼群及物品态（oceanfish_small_1～9、oceanfish_medium_1～9）

## 快速判断

- 18 种海鱼共用鱼种定义，每种有可被海钓的世界态、可入背包的 `_inv` 物品态及游动鱼群实体。查工厂与注册名见[注册与构造](#注册与构造)，查产出见[谱系与产出](#18-种谱系与产出)。
- 游动鱼群按玩家附近海域选种，见[群体选型、摆位与游荡](#群体选型摆位与游荡)。固定鱼点的斑鱼释放与回收见[斑鱼浅滩生成器](#斑鱼浅滩生成器)。
- 钓起的鱼在陆地落点换成 `_inv` 并继承重量，掉回水面则留下原世界鱼并标记 `leaving`。见[世界态生命周期](#世界态生命周期)、[出水与投射](#出水与投射)、[物品态](#物品态)及[关联机制导航](#关联机制导航)。[落点分流](../../../raw/current/scripts/prefabs/oceanfish.lua#L81-L118)

## 注册与构造

`MakeFish(data)` 成对注册 `Prefab(data.prefab, water_common(data))` 与 `Prefab(data.prefab.."_inv", inv_common(data))`；`_inv` 不传 assets／prefabs，资源由世界态声明（bank、build、`extra_anim_assets`）。[成对注册](../../../raw/current/scripts/prefabs/oceanfish.lua#L589-L613)

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `oceanfish_small_1`～`9`、`oceanfish_medium_1`～`9`（18 个） | `water_common(data)`：实体→可选 Light→Physics→标签与动画→`SetPristine`→非主模拟返回→主模拟挂组件→SG／Brain | 六面朝向、`COLLISION.CHARACTERS`＋游泳碰撞掩码、水下排序层；主模拟挂 `locomotor`／`oceanfishable`／`eater`／`knownlocations`／`timer`／`herdmember`／`weighable`，`firesuppressant` 的鱼再加 `firedetector`＋`wateryprotection`。[water_common](../../../raw/current/scripts/prefabs/oceanfish.lua#L275-L410) |
| `oceanfish_small_1_inv`～`9_inv`、`oceanfish_medium_1_inv`～`9_inv`（18 个） | `inv_common(fish_def)`：实体→可选 Light／DynamicShadow→`MakeInventoryPhysics`→动画（`flop_pst`）→改名→标签→`SetPristine`→非主模拟返回→主模拟挂物品组件 | 两面朝向、播 `flop_pst`；`SetPrefabNameOverride(fish_def.prefab)` 继承鱼名，另可带鲜度前缀。[inv_common](../../../raw/current/scripts/prefabs/oceanfish.lua#L418-L585)、[改名](../../../raw/current/scripts/prefabs/oceanfish.lua#L456) |
| `oceanfish_shoalspawner`（固定宿主） | 独立注册 `fn`，两端有 Transform／MiniMapEntity／Network、小地图图标 `oceanfish_shoalspawner.png` 与 `oceanshoalspawner` 标签。主模拟加 `childspawner` | 原版子代固定为 `oceanfish_medium_2`（斑鱼）。见[斑鱼浅滩生成器](#斑鱼浅滩生成器)。[工厂与注册](../../../raw/current/scripts/prefabs/oceanfish_shoalspawner.lua#L35-L75) |
| `schoolherd_oceanfish_small_1`～`9`、`schoolherd_oceanfish_medium_1`～`9`（18 个游动鱼群） | 非联网世界实体，挂 `herd`、`knownlocations` 与 `timer`，成员标签为 `herd_` 加世界态 Prefab 名 | 群体维护导航点和 `lifetime`，成员由世界组件摆位、生成并加入。见[群体选型、摆位与游荡](#群体选型摆位与游荡)。[群体工厂](../../../raw/current/scripts/prefabs/schoolherd.lua#L126-L180) |

`schoolherd.lua` 对 `FISH_DATA.fish` 的每条定义调用 `makeschool`，用 `Prefab("schoolherd_"..data.prefab, ...)` 生成注册定义，依赖表只填对应世界态鱼。文件返回全部条目，`PREFABFILES` 列出 `schoolherd`，启动时由 `LoadPrefabFile` 逐项接收并交给 `RegisterPrefabsImpl` 登记。[鱼种定义](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L184-L1021)、[返回 fish 表](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L1109-L1109)、[注册定义](../../../raw/current/scripts/prefabs/schoolherd.lua#L168-L180)、[加载清单](../../../raw/current/scripts/prefablist.lua#L1091-L1097)、[加载调用](../../../raw/current/scripts/gamelogic.lua#L234-L239)、[注册分支](../../../raw/current/scripts/mainfunctions.lua#L165-L202)、[登记](../../../raw/current/scripts/mainfunctions.lua#L129-L143)

两条工厂的共用点与分界（按执行顺序）：

- **标签分层（S3）**。世界态在 `SetPristine` 前打 `ignorewalkableplatforms`／`notarget`／`NOCLICK`／`NOBLOCK`／`oceanfishable`／`oceanfishable_creature`／`oceanfishinghookable`／`oceanfish`／`swimming`／`herd_<prefab>`，有 `fishtype` 时再加 `ediblefish_<fishtype>`；物品态打 `weighable_fish`／`fish`／`oceanfish`／`catfood`／`smallcreature`／`smalloceancreature`，有 `heater` 时补 `HASHEATER`、有 `luckitem` 时按正负补 `luckyitem`／`unluckyitem`。[世界态标签](../../../raw/current/scripts/prefabs/oceanfish.lua#L303-L320)、[物品态标签](../../../raw/current/scripts/prefabs/oceanfish.lua#L459-L479)
- **物理与渲染**。世界态质量 1、摩擦 0、阻尼 5、胶囊 0.5×1，`SetSixFaced`，排序层 `LAYER_WIP_BELOW_OCEAN`／`UNDERWATER`；物品态走 `MakeInventoryPhysics`、`SetTwoFaced`，不设水下层。[物理](../../../raw/current/scripts/prefabs/oceanfish.lua#L292-L301)、[层](../../../raw/current/scripts/prefabs/oceanfish.lua#L326-L327)
- **世界态组件接线**。`locomotor` 设 `allowocean`／`ignoreLand` 并读鱼种速度。`herdmember` 默认禁用并指向同种鱼群，`weighable` 只初始化待搬到物品的重量。钓鱼钩子和食性见[关联机制导航](#关联机制导航)。[世界态主模拟](../../../raw/current/scripts/prefabs/oceanfish.lua#L339-L379)
- **世界态没有战斗与掉落**。两条工厂里世界态都不加 `health`／`combat`／`lootdropper`：鱼不会被杀死，`fish_def.loot`／`heavy_loot` 只在物品态被消费。[世界态组件](../../../raw/current/scripts/prefabs/oceanfish.lua#L343-L401)、[物品态掉落](../../../raw/current/scripts/prefabs/oceanfish.lua#L510-L515)
- **`_inv` 没有 `stackable`**。`inv_common` 全文没有 `AddComponent("stackable")`，所以一格一条、无法叠堆；它也没有 `health`，被宰杀走 `murderable`＋`lootdropper`。[物品态组件](../../../raw/current/scripts/prefabs/oceanfish.lua#L497-L548)
- **共享数据**。两个工厂都把传入的鱼种定义存成 `inst.fish_def`，掉落、烤制、腐坏和食用三维由物品态读取。[世界态](../../../raw/current/scripts/prefabs/oceanfish.lua#L339)、[物品态](../../../raw/current/scripts/prefabs/oceanfish.lua#L495-L532)

### 名称核验

（S7）18 种简中名见[谱系与捕获参数](#谱系与捕获参数)。`STRINGS.NAMES` 的基础名与 `_INV` 名文本相同，物品态通过 `SetPrefabNameOverride` 显示基础名。[小型名](../../../raw/current/scripts/languages/chinese_s.po#L349259-L349347)、[中型名](../../../raw/current/scripts/languages/chinese_s.po#L349169-L349257)、[显示名解析](../../../raw/current/scripts/entityscript.lua#L687-L692)

18 个游动鱼群及 `oceanfish_shoalspawner` 在简中 `STRINGS.NAMES` 均无各自的对应键。本文以成员鱼名指代游动鱼群，以“斑鱼浅滩”描述固定宿主。“鱼群”也是世界生成选项 `ocean_shoal` 的简中标签，界面取 `STRINGS.UI.CUSTOMIZATIONSCREEN.OCEAN_SHOAL`。[游动鱼群工厂](../../../raw/current/scripts/prefabs/schoolherd.lua#L126-L180)、[宿主表现](../../../raw/current/scripts/prefabs/oceanfish_shoalspawner.lua#L35-L53)、[选项定义](../../../raw/current/scripts/map/customize.lua#L343-L349)、[显示路径](../../../raw/current/scripts/widgets/redux/worldcustomizationlist.lua#L249-L254)、[设置译名](../../../raw/current/scripts/languages/chinese_s.po#L433200-L433202)

## 18 种谱系与产出

oceanfishdef.lua 先把档位换算成常量再由每条鱼引用。读表前先记这几组：群规模 `TINY` 1–3／`SMALL` 2–5／`MEDIUM` 4–6／`LARGE` 6–10；散布半径 `TINY` 2／`SMALL` 3／`MEDIUM` 6／`LARGE` 10；群体寿命 `SHORT` 240–480 秒（8–16 个 `seg_time`）／`MEDIUM` 480–960 秒（1–2 天，本文件的 `DAY` 硬写为 16×30 秒）。[档位表](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L65-L104)

### 出现地皮与季节权重

四张季节表同构：先建秋季基础表，再 `deepcopy` 给冬／春／夏，最后按季节往个别地皮追加一条。[季节表构造](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L1030-L1084) 权重档为 `VERY_COMMON` 4／`COMMON` 2／`UNCOMMON` 1／`RARE` 0.25。

| 地皮 | 秋季基础（鱼→权重） | 其它季节追加 |
|---|---|---|
| `OCEAN_COASTAL` | small_1 1、small_2 2、small_3 0.25、small_4 4、small_5 2、medium_1 1 | 春：small_7 1 |
| `OCEAN_SWELL` | small_1 1、small_3 0.25、medium_1 2、medium_2 1、medium_4 1、medium_5 2 | 秋：small_6 1；冬：medium_8 1；夏：small_8 1 |
| `OCEAN_ROUGH` | small_3 0.25、medium_2 2、medium_3 1、medium_4 2、medium_5 1 | — |
| `OCEAN_BRINEPOOL` | （空表） | — |
| `OCEAN_HAZARDOUS` | medium_3 4 | — |
| `OCEAN_WATERLOG` | small_2 1、small_4 0.25、medium_9 4 | 秋：small_6 2；春：small_7 2 |

追加行写的是 `GROUND.OCEAN_*`，与基础表的 `WORLD_TILES.OCEAN_*` 是同一批编号（原版海洋地皮在 `GROUND` 与 `WORLD_TILES` 里同值）：[常量](../../../raw/current/scripts/constants.lua#L753-L763)、[注册沿用 id](../../../raw/current/scripts/tilemanager.lua#L128-L157)、[海洋地皮](../../../raw/current/scripts/tiledefs.lua#L152-L155)。所以追加落进的是同一条地皮。选中逻辑是“当前季节表→按 `GetTileAtPoint` 取该格→加权抽一条”，见 [[reference/components/schoolspawner]]。**`OCEAN_BRINEPOOL` 是空表，鱼群不会在此类水面自然生成**。口水鱼（small_9）**不在任何季节表里**，鱼书与诱鱼剂都走 `SpawnSchool`→`PickSchool`，同样刷不出它；它唯一的主动来源是海草 `waterplant` 的 `childspawner`（`childname = "oceanfish_small_9"`，上限 1 条、半径 4.5、240 秒再生、白花 120 秒），花粉落地时 `ReleaseAllChildren` 放出；另两条只是“物品变回世界鱼”：`_inv` 落水、砸开鱼箱（最多 5 条）。[鱼书](../../../raw/current/scripts/prefabs/books.lua#L558-L583)、[诱鱼剂](../../../raw/current/scripts/prefabs/chum.lua#L19-L33)、[海草](../../../raw/current/scripts/prefabs/waterplant.lua#L13-L13)、[鱼群入口](../../../raw/current/scripts/prefabs/waterplant.lua#L467-L474)、[花粉放出](../../../raw/current/scripts/prefabs/waterplant.lua#L493-L495)、[砸箱](../../../raw/current/scripts/prefabs/fish_box.lua#L56-L85)、[回水](../../../raw/current/scripts/prefabs/oceanfish.lua#L62-L66)

### 谱系与捕获参数

“饵偏好”是该鱼在 `TUNING.OCEANFISH_LURE_PREFERENCE` 里的乘数档，值为 0 的风格对它**完全无效**（如素食鱼的 `spoon`＝0）；“食性”是 `eater:SetDiet` 的可食组，决定它主动去吃哪类东西。[偏好表](../../../raw/current/scripts/tuning.lua#L322-L332)、[应用点](../../../raw/current/scripts/components/oceanfishinghook.lua#L31-L46)、[设食性](../../../raw/current/scripts/prefabs/oceanfish.lua#L357-L363)

| 简中名（注册名） | 重量 | 走／跑 | 群档／散布 | 群寿命 | 饵偏好 | 食性 |
|---|---|---|---|---|---|---|
| 小孔雀鱼（small_1） | 48.34–60.30 | 0.8／2.5 | LARGE（6–10）／2 | MEDIUM | SMALL_OMNI | OMNI |
| 针鼻喷墨鱼（small_2） | 37.54–57.62 | 1.5／3.0 | MEDIUM（4–6）／3 | MEDIUM | SMALL_OMNI | OMNI |
| 小饵鱼（small_3） | 39.66–63.58 | 1.2／2.5 | MEDIUM／3 | MEDIUM | SMALL_MEAT | MEAT |
| 三文鱼苗（small_4） | 39.70–56.26 | 1.2／2.0 | MEDIUM／3 | MEDIUM | SMALL_OMNI | OMNI |
| 爆米花鱼（small_5） | 33.08–47.74 | 1.0／2.0 | MEDIUM／3 | MEDIUM | SMALL_VEGGIE | VEGGIE |
| 落叶比目鱼（small_6） | 28.87–44.44 | 1.5／2.0 | MEDIUM／3 | MEDIUM | SMALL_VEGGIE | VEGGIE |
| 花朵金枪鱼（small_7） | 53.64–63.36 | 0.8／2.5 | MEDIUM／3 | MEDIUM | SMALL_VEGGIE | VEGGIE |
| 炽热太阳鱼（small_8） | 41.14–56.78 | 1.5／3.0 | MEDIUM／3 | MEDIUM | SMALL_MEAT | MEAT |
| 口水鱼（small_9） | 31.15–49.20 | 1.0／2.0 | TINY（1–3）／2 | SHORT | SMALL_VEGGIE | VEGGIE |
| 泥鱼（medium_1） | 154.32–214.97 | 1.2／3.0 | MEDIUM／3 | MEDIUM | OMNI | OMNI |
| 斑鱼（medium_2） | 172.41–228.88 | 2.5／2.5 | SMALL（2–5）／6 | MEDIUM | MEAT | MEAT |
| 浮夸狮子鱼（medium_3） | 246.77–302.32 | 2.2／3.5 | MEDIUM／3 | MEDIUM | MEAT | MEAT |
| 黑鲶鱼（medium_4） | 193.27–278.50 | 1.4／2.5 | MEDIUM／3 | MEDIUM | OMNI | OMNI |
| 玉米鳕鱼（medium_5） | 161.48–241.80 | 1.3／2.8 | MEDIUM／3 | MEDIUM | VEGGIE | VEGGIE |
| 花锦鲤（medium_6） | 188.88–238.88 | 1.2／3.0 | MEDIUM／3 | MEDIUM | OMNI | OMNI |
| 金锦鲤（medium_7） | 188.88–238.88 | 1.2／3.0 | MEDIUM／3 | MEDIUM | OMNI | OMNI |
| 冰鲷鱼（medium_8） | 190.90–270.70 | 1.5／3.0 | MEDIUM／3 | MEDIUM | OMNI | OMNI |
| 甜味鱼（medium_9） | 210.50–315.14 | 1.2／3.0 | SMALL（2–5）／3 | MEDIUM | BERRY | BERRY |

上表逐条出自 [小型定义](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L188-L602) 与 [中型定义](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L604-L1021)。`walkspeed`／`runspeed` 既写进 `locomotor`，又作为 [`oceanfishable:StrugglingSetup`](../../../raw/current/scripts/components/oceanfishable.lua#L56-L65) 的速度上限：与竿夹角超过 90° 时按当前张力减速（最多减 0.8 倍），朝着竿时按张力的一半加速，见 [UpdateRunSpeed](../../../raw/current/scripts/components/oceanfishable.lua#L105-L118)。

### 注册名对照（世界态／物品态）

给上表括号中的编号加 `oceanfish_` 得世界态名，再添 `_inv` 得物品态名。游动鱼群给世界态名前缀 `schoolherd_`，例如斑鱼对应 `oceanfish_medium_2`、`oceanfish_medium_2_inv` 和 `schoolherd_oceanfish_medium_2`。[鱼态注册](../../../raw/current/scripts/prefabs/oceanfish.lua#L589-L617)、[群体注册](../../../raw/current/scripts/prefabs/schoolherd.lua#L168-L180)

### 掉落、烤制与食用

四张表分别是 `loot`（普通）、`heavy_loot`（重鱼）、`cooking_product`（上火烤）、`perish_product`（腐坏替换）；`loot`／`heavy_loot` 是多件固定列表而不是概率表，**列出的每件都会掉**。[四张表](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L106-L147)

| 简中名 | 普通掉落 | 重鱼掉落（≥70% 重量） | 烤制产物 | 腐坏产物 | 食用（饥／生／智） | FOODTYPE |
|---|---|---|---|---|---|---|
| 小孔雀鱼 | fishmeat_small | fishmeat | fishmeat_small_cooked | fishmeat_small | 12.5／1／0 | MEAT |
| 针鼻喷墨鱼 | fishmeat_small | fishmeat | fishmeat_small_cooked | fishmeat_small | 12.5／1／0 | MEAT |
| 小饵鱼 | fishmeat_small | fishmeat | fishmeat_small_cooked | fishmeat_small | 12.5／1／0 | MEAT |
| 三文鱼苗 | fishmeat_small | fishmeat | fishmeat_small_cooked | fishmeat_small | 12.5／1／0 | MEAT |
| 爆米花鱼 | corn_cooked | — | corn_cooked | corn_cooked | 12.5／3／0 | VEGGIE |
| 落叶比目鱼 | plantmeat | — | plantmeat_cooked | spoiled_food | 12.5／0／−10 | MEAT |
| 花朵金枪鱼 | plantmeat | — | plantmeat_cooked | spoiled_food | 12.5／0／−10 | MEAT |
| 炽热太阳鱼 | fishmeat_small_cooked | fishmeat_cooked | fishmeat_small_cooked | fishmeat_small | 12.5／1／0 | MEAT |
| 口水鱼 | fishmeat_small | fishmeat | fishmeat_small_cooked | fishmeat_small | 12.5／1／0 | MEAT |
| 泥鱼 | fishmeat | fishmeat＋fishmeat_small | fishmeat_cooked | fishmeat | 25／8／0 | MEAT |
| 斑鱼 | fishmeat | fishmeat＋fishmeat_small | fishmeat_cooked | fishmeat | 25／8／0 | MEAT |
| 浮夸狮子鱼 | fishmeat | fishmeat＋fishmeat_small | fishmeat_cooked | fishmeat | 25／8／0 | MEAT |
| 黑鲶鱼 | fishmeat | fishmeat＋fishmeat_small | fishmeat_cooked | fishmeat | 25／8／0 | MEAT |
| 玉米鳕鱼 | corn | — | corn_cooked | corn | 25／3／0 | VEGGIE |
| 花锦鲤 | fishmeat（活动期＋金块×2） | fishmeat＋fishmeat_small（活动期＋金块×3） | fishmeat_cooked | fishmeat | 25／8／0 | MEAT |
| 金锦鲤 | 同上 | 同上 | fishmeat_cooked | fishmeat | 25／8／0 | MEAT |
| 冰鲷鱼 | fishmeat＋ice×2 | fishmeat＋fishmeat_small＋ice×2 | fishmeat_cooked | fishmeat | 25／8／0 | MEAT |
| 甜味鱼 | fishmeat | fishmeat＋fishmeat_small | fishmeat_cooked | fishmeat | 25／8／0 | MEAT |

三维取自 `EDIBLE_VALUES_*` 五档：小型肉 12.5／1／0、小型素 12.5／3／0、叶肉 12.5／0／−10、中型肉 25／8／0、中型素 25／3／0；对应常量 `HEALING_TINY` 1／`HEALING_SMALL` 3／`HEALING_MEDSMALL` 8、`CALORIES_SMALL` 12.5／`CALORIES_MED` 25、`SANITY_SMALL` 10。[五档定义](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L168-L172)、[常量](../../../raw/current/scripts/tuning.lua#L2031-L2071)。锅食材值另算：小型 `meat 0.5／fish 0.5`、中型 `meat 1／fish 1`、冰鲷另加 `frozen 1`，两条素食鱼写 `veggie 1`。[食材档](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L163-L166)

`FOODTYPE` 只有两条素食鱼（爆米花鱼、玉米鳕鱼）是 `VEGGIE`，其余都是 `MEAT`；`foodtype == MEAT` 时物品态还会补 `edible.ismeat = true`。注意 `fishtype` 只决定 `ediblefish_<fishtype>` 标签，与 `foodtype` 不是同一件事：落叶比目鱼／花朵金枪鱼的 `fishtype` 是 `veggie`、被吃时却按 `MEAT` 结算。[赋值](../../../raw/current/scripts/prefabs/oceanfish.lua#L517-L532)、[标签](../../../raw/current/scripts/prefabs/oceanfish.lua#L313-L315)

### 特殊件

- **炽热太阳鱼（small_8）是行走的热源与灯**：`heater = { carriedheat = 70, heat = 70, carriedheatmultiplier = 2 }`、`propagator = { propagaterange = 3, heatoutput = 2 }`、`light = { r = 0.6, i = 0.5, f = 1, c = 235/255,165/255,12/255 }`；small_8 与 small_9 是仅有的两条没有 `dynamic_shadow` 的鱼。[定义](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L507-L553)、[挂载](../../../raw/current/scripts/prefabs/oceanfish.lua#L550-L571)
- **冰鲷鱼（medium_8）方向相反**：`heater = { endothermic = true, carriedheat = -5, heat = -5, carriedheatmultiplier = 2 }`，构造时 `SetThermics(false, true)` 把组件标成吸热而非放热；它没有 `light` 也没有 `propagator`。[定义](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L928-L974)、[吸热分支](../../../raw/current/scripts/prefabs/oceanfish.lua#L558-L560)、[组件语义](../../../raw/current/scripts/components/heater.lua#L25-L36)
- **口水鱼（small_9）是移动灭火器**：`firesuppressant = true` 让世界态加 `firedetector`（`range` 7、`detectPeriod` 4、`fireOnly`）与 `wateryprotection`，并把 `inst.LaunchProjectile` 指向 `launch_water_projectile`（生成 `waterstreak_projectile`）；定义里还带 `extra_anim_assets = {"oceanfish_small_sprinkler"}`、`extra_prefabs = {"waterstreak_projectile"}`。[接线](../../../raw/current/scripts/prefabs/oceanfish.lua#L381-L398)、[水弹](../../../raw/current/scripts/prefabs/oceanfish.lua#L215-L232)、[定义](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L555-L602)
- **黑鲶鱼（medium_4）扣幸运**：`luckitem = { luck = TUNING.BLACKCATFISH_LUCK }` 即 −0.25，物品态按正负打 `unluckyitem` 并 `SetLuck(−0.25)`；它不是装备，走 `GetLuck` 分支，所以**放在背包里就对持有者生效**。[定义](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L788-L788)、[常量](../../../raw/current/scripts/tuning.lua#L9340)、[生效路径](../../../raw/current/scripts/components/luckitem.lua#L39-L53)
- **花锦鲤／金锦鲤（medium_6／7）的 YOT 改写**：活动期由 `SpecialEventSetup()` 把两者的 `loot`／`heavy_loot` 换成 `MEDIUM_YOT`（普通表＝`fishmeat`＋2 块 `lucky_goldnugget`；重鱼表＝`fishmeat`＋`fishmeat_small`＋3 块）、`oncooked_fn` 设为烤制时额外掉 2 块金块，并以 0.5 的权重**新增**到近岸／中浪／汹涌三格（基线表里本来没有这两条，不是把已有权重压低）。该函数在世界 `specialeventsetup:OnPostInit` 里调一次，改的是模块级共享表；没有 else 分支回滚，活动结束后同一进程内再调一次也不会还原，只能重启进程／重载模块。[改写](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L1087-L1106)、[调用](../../../raw/current/scripts/components/specialeventsetup.lua#L303-L304)、[烤制回调](../../../raw/current/scripts/prefabs/oceanfish.lua#L539-L543)

## 世界态生命周期

### 斑鱼浅滩生成器

**宿主落点。** 地表新图在 `OceanSwell`（`OCEAN_SWELL`）的合适地皮以 `0.004` 抽点，浅滩候选权重为 `0.08`。`ocean_shoal` 直接取[普通档倍率](../../../raw/current/scripts/map/forest_map.lua#L86-L94)。按已有点数乘档位倍率并向下取整，再删减或按可用落点尝试补投。旧档由 `retrofit_salty` 在同类地皮补点。[房间](../../../raw/current/scripts/map/rooms/forest/terrain_ocean.lua#L35-L46)、[抽取](../../../raw/current/scripts/map/ocean_gen.lua#L757-L774)、[特殊倍率名单](../../../raw/current/scripts/map/forest_map.lua#L166-L174)、[设置映射](../../../raw/current/scripts/map/forest_map.lua#L246-L303)、[补投](../../../raw/current/scripts/map/ocean_gen.lua#L671-L701)、[删减](../../../raw/current/scripts/map/forest_map.lua#L914-L928)、[旧档补点](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L275-L290)、[分支](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L1519-L1522)

**放鱼与补充。** 主模拟用 `SetMaxChildren(TUNING.OCEANFISH_SHOAL.MAX_CHILDREN)` 初始化库存，默认库存与在外子代合计上限为 8。放鱼基础周期 5 秒，缺额再生基础周期 90 秒，每次补 1 条。两者各有 ±10% 计时浮动，组件按 5～不足 10 秒间隔更新。休眠取消宿主的延时放鱼任务，缺额仍可再生。休眠中到期的放鱼可排队，组件唤醒即安排执行；宿主另在唤醒 0.1 秒后尝试放完库存，连续失败 3 次即停止。[宿主接线](../../../raw/current/scripts/prefabs/oceanfish_shoalspawner.lua#L16-L67)、[调值](../../../raw/current/scripts/tuning.lua#L5090-L5096)、[库存](../../../raw/current/scripts/components/childspawner.lua#L315-L321)、[周期与更新](../../../raw/current/scripts/components/childspawner.lua#L153-L244)、[唤醒队列](../../../raw/current/scripts/components/childspawner.lua#L579-L596)、[放鱼条件](../../../raw/current/scripts/components/childspawner.lua#L717-L727)、[批量释放](../../../raw/current/scripts/components/childspawner.lua#L758-L778)

**单鱼落点与归属。** 以宿主为中心、半径 6，`wateronly` 先找避开平台、陆地视觉外沿和洞口的可游点，失败仍走组件的步行偏移后备，当前宿主配置下允许找到陆地。两轮都失败便保留库存。斑鱼成功出现后进 `arrive`，组件扣库存并用 `homeseeker.home` 绑定宿主；鱼的 `herdmember` 保持禁用。[宿主配置与入场](../../../raw/current/scripts/prefabs/oceanfish_shoalspawner.lua#L10-L14)、[半径与鱼种](../../../raw/current/scripts/prefabs/oceanfish_shoalspawner.lua#L55-L64)、[选址与回调](../../../raw/current/scripts/components/childspawner.lua#L505-L573)、[落点判定](../../../raw/current/scripts/simutil.lua#L330-L367)、[陆地判定](../../../raw/current/scripts/components/map.lua#L69-L73)、[库存扣除](../../../raw/current/scripts/components/childspawner.lua#L615-L632)、[认领](../../../raw/current/scripts/components/childspawner.lua#L457-L475)、[默认离群](../../../raw/current/scripts/prefabs/oceanfish.lua#L370-L372)

**回收与存档。** 未离场且仍持久化的斑鱼休眠后可被有效宿主收回。回收删除在外鱼实体并加回库存，捕走或离场删除则由 `onremove` 释放在外名额、等再生补充。宿主被移除时，在外鱼解除 `homeseeker.home`，无宿主的鱼之后按[单鱼休眠清除](#结束离群休眠清除与消失)处理。宿主随世界存档，`childspawner` 保存库存、在外鱼 GUID、排队状态和计时余量，读档后只认领成功加载的鱼；已经回收的鱼以库存数量保存。[回收](../../../raw/current/scripts/components/childspawner.lua#L668-L715)、[移除监听](../../../raw/current/scripts/components/childspawner.lua#L38-L42)、[再生](../../../raw/current/scripts/components/childspawner.lua#L739-L755)、[解除归属](../../../raw/current/scripts/components/homeseeker.lua#L1-L12)、[写档](../../../raw/current/scripts/components/childspawner.lua#L332-L377)、[读档](../../../raw/current/scripts/components/childspawner.lua#L434-L448)、[重连](../../../raw/current/scripts/components/childspawner.lua#L483-L503)、[世界保存条件](../../../raw/current/scripts/mainfunctions.lua#L1113-L1136)、[存档后处理](../../../raw/current/scripts/gamelogic.lua#L625-L629)

**遭遇接线。** 浅滩初始化向世界发 `ms_registerfishshoal`，邪天翁刷新器登记宿主并在宿主移除时注销。半上钩后首次有效收线时，鱼带钓者和有效的浅滩宿主发 `ms_shoalfishhooked_redux`，时序见[首次收线](#上钩挣扎与破水)。刷新器须无活体记录，且满足无活动计时或余时严格小于 10 秒之一，才按 30% 基率经幸运判定，掷中后把宿主设为唯一候选。后续见 [[reference/prefabs/malbatross#遭遇与仇恨|邪天翁遭遇]]。[登记](../../../raw/current/scripts/prefabs/oceanfish_shoalspawner.lua#L31-L33)、[候选增删与掷点](../../../raw/current/scripts/components/malbatrossspawner.lua#L83-L116)、[基率](../../../raw/current/scripts/tuning.lua#L5086-L5088)

### 群体选型、摆位与游荡

**选种与生成。** 工厂建空群。`SpawnSchool` 按季节地皮选种，有候选才在原点建群。逐鱼以原点加 `override_spawn_offset` 为中心，未指定则依次试半径 20、13、7，均失败回原点。按 `schoolmin`／`schoolmax` 抽条数，在中心 `schoolrange` 内找落点，可在平台上方，须通过海地皮、非视觉陆地及中心至落点的视线检查。首条立即生成，余条延后 0.1～不足 1.1 秒，只复查群有效。鱼同向、启用 `herdmember`、进 `arrive` 再入群。无落点则删群，计数含已排定条目。成功时在原点放 `fishschoolspawnblocker`，一游戏日内影响自然刷群概率。[选种](../../../raw/current/scripts/components/schoolspawner.lua#L120-L126)、[生成](../../../raw/current/scripts/components/schoolspawner.lua#L193-L259)、[落点](../../../raw/current/scripts/simutil.lua#L351-L365)、[自然生成](../../../raw/current/scripts/components/schoolspawner.lua#L157-L175)、[阻挡寿命](../../../raw/current/scripts/prefabs/fishschoolspawnblocker.lua#L17-L23)、[常量](../../../raw/current/scripts/tuning.lua#L5169-L5173)

**导航与成员同步。** 第 1、4 槽记原点，其余试找可游点。从第 2 槽起步，缺槽取第 1 槽坐标。`herd` 在半径 10 内周期收集同种 `herdmember` 标签鱼。并群限同种邻群，成员 <4、合计 ≤ 默认上限 12。更新范围设为 20。未排定切换且任一成员到群的水平距离平方严格小于 `herdarrivedist` 时，按 `herdwanderdelaymin`／`max` 延时递增槽号，缺下一槽回 1。更新时在导航点半径 8 内给各鱼独立抽 `herd_offset`。各鱼用 `oceanfishbrain` 与 `SGoceanfish` 分别处理上钩、避让与觅食，游荡取偏移，缺失取 `home`。[默认值与标签](../../../raw/current/scripts/components/herd.lua#L15-L69)、[聚集与更新](../../../raw/current/scripts/components/herd.lua#L151-L239)、[启用标签](../../../raw/current/scripts/components/herdmember.lua#L1-L7)、[导航与配置](../../../raw/current/scripts/prefabs/schoolherd.lua#L20-L147)、[平方距离](../../../raw/current/scripts/entityscript.lua#L1433-L1437)、[接线](../../../raw/current/scripts/prefabs/oceanfish.lua#L400-L401)、[游荡目标](../../../raw/current/scripts/brains/oceanfishbrain.lua#L44-L56)、[行为分支](../../../raw/current/scripts/brains/oceanfishbrain.lua#L177-L222)

### 上钩、挣扎与破水

| 阶段 | 触发与条件 | 鱼侧结果与证据 |
|---|---|---|
| 咬钩 | 鱼在 `FindFoodAction` 里找到 `fishinghook`（要求 `TestInterest` 通过且在饵半径内）或拖网饵；走近后的试咬分两路——**钓钩**按 interest 掷骰发 `ACTIONS.EAT`（首轮需 interest ≥0.2、>0.85 直接选 EAT，第 2–4 轮低于 0.2 仍按 interest 掷骰，`num_nibbles>=5` 先把兴趣标为丧失退出），**拖网饵**不走 interest、按 `.25×num_nibbles` 概率掷骰（未中转 WALKTO，到达后推 `dobreach`） | 双方都有 `oceanfishable` 时，`EAT.fn` 直接把钩子那根竿交给鱼：`doer.components.oceanfishable:SetRod(obj...:GetRod())`；旧目标（浮子）由 `SetTarget` 里的 `WasEatenByA` 移除。[EAT.fn](../../../raw/current/scripts/actions.lua#L799-L810)、[两类候选](../../../raw/current/scripts/brains/oceanfishbrain.lua#L92-L105)、[两种试咬](../../../raw/current/scripts/brains/oceanfishbrain.lua#L118-L145)、[目标切换](../../../raw/current/scripts/components/oceanfishingrod.lua#L260-L301) |
| 半钩住 | `oceanfishable:SetRod(rod)` 触发 `onsetrodfn` | 加 `partiallyhooked` 与 `scarytooceanprey` 两个标签；brain 的“Hooked”节点里 `partiallyhooked` 分支只 `StandStill`，此时鱼不挣扎。[OnSetRod](../../../raw/current/scripts/prefabs/oceanfish.lua#L165-L173)、[站桩分支](../../../raw/current/scripts/brains/oceanfishbrain.lua#L192-L201) |
| 摘钩窗口 | 进入 `bitehook_loop` 时 `SetTimeout(base + random×var)` | `SET_HOOK_TIME_SHORT`＝1＋0～0.5 秒、`SET_HOOK_TIME_MEDIUM`＝2＋0～0.5 秒；超时且仍 `partiallyhooked` 就进 `bitehook_escape` 并 `StopFishing("linetooloose")`——**玩家不拉线，鱼会自己脱钩**。[档位](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L175-L176)、[状态](../../../raw/current/scripts/stategraphs/SGoceanfish.lua#L175-L209) |
| 首次收线 | `Reel` 有 `oceanfishable` 目标和有效钓者时，先调 `OnReelingIn`，再处理张力和断线 | 鱼带 `partiallyhooked` 时移除该标签、重置挣扎（体力归 1、重排计时），若有效的 `homeseeker.home` 是 `oceanfish_shoalspawner`，触发[浅滩事件](#斑鱼浅滩生成器)。[鱼侧门禁](../../../raw/current/scripts/prefabs/oceanfish.lua#L151-L163)、[收线顺序](../../../raw/current/scripts/components/oceanfishingrod.lua#L230-L254) |
| 挣扎／疲惫 | `stamina_def` 的 `drain_rate`／`recover_rate` 在张力高／低时改体力，体力再插值出下一次挣扎／疲惫时长 | 挣扎时鱼绕钓者快游，体力耗尽转“疲惫”慢速，两种状态反复翻转；`tiredout_angles` 决定疲惫时朝竿方向的偏角。[体力循环](../../../raw/current/scripts/components/oceanfishable.lua#L134-L176)、[brain 分支](../../../raw/current/scripts/brains/oceanfishbrain.lua#L196-L200) |
| 破水表现 | `breach`／`bitehook_escape`／`eat`／`shoot` 共用 `SpawnSplashFx` 与 `SetBreaching` | 出水时切两面朝向、排序层回 `LAYER_WORLD`、开灯；入水前恢复六面与水下层、关灯。FX 从 `fish_def.breach_fx` 随机取（小型 `ocean_splash_small1/2`、中型 `ocean_splash_med1/2`），压在船底时跳过。[FX 选择](../../../raw/current/scripts/stategraphs/SGoceanfish.lua#L38-L66)、[FX 表](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L178-L182) |

### 结束：离群、休眠清除与消失

- **群体到期**。`schoolherd` 的 `lifetime` 按鱼种定义取值，常用档为 1–2 个游戏日。到期向当时的群成员各发一次 `doleave`，随后删除群实体并解除成员的群引用。每条鱼在状态图处理事件时同时没有 `busy`、`jumping` 才进 `leave`，进入时标记 `persists = false`，播完 `spawn_out` 删除。被门禁挡下的鱼留在水里，群体计时器对它也已结束。[档位](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L97-L104)、[定时](../../../raw/current/scripts/prefabs/schoolherd.lua#L80-L83)、[到期](../../../raw/current/scripts/prefabs/schoolherd.lua#L117-L124)、[解除成员](../../../raw/current/scripts/components/herd.lua#L46-L50)、[清除群引用](../../../raw/current/scripts/components/herd.lua#L127-L149)、[状态门禁](../../../raw/current/scripts/stategraphs/SGoceanfish.lua#L20-L24)、[离场状态](../../../raw/current/scripts/stategraphs/SGoceanfish.lua#L95-L107)
- **单鱼休眠清除**：跳过 `POPULATING` 阶段，其余情况下鱼在休眠后延时 0.1 秒，提前唤醒会取消。仍有效的 `homeseeker.home`、未 `leaving` 且仍 `persists` 时调用宿主 `childspawner:GoHome`；其余直接删除。`schoolherd` 另监听成员休眠，全部休眠会把整群连鱼一起删；成员移除至空时群体也删除。[鱼的延时与取消](../../../raw/current/scripts/prefabs/oceanfish.lua#L244-L255)、[鱼的处理](../../../raw/current/scripts/prefabs/oceanfish.lua#L181-L189)、[宿主回收](../../../raw/current/scripts/components/childspawner.lua#L701-L715)、[群体休眠](../../../raw/current/scripts/prefabs/schoolherd.lua#L99-L115)、[空群回调](../../../raw/current/scripts/prefabs/schoolherd.lua#L137-L145)、[空群判定](../../../raw/current/scripts/components/herd.lua#L127-L149)
- **游动鱼群存档**。`schoolspawner` 存读钩子为空，鱼、群及阻挡器按世界保存条件各自存档。群恢复导航槽、槽号与寿命余时，导航切换延时不写档。`herd` 按 GUID 重连已加载成员并恢复群引用与监听，`herdmember.enabled` 沿用鱼工厂的禁用值。鱼仍读 `herd_offset`，游荡半径取 `herdless_wander_dist` 或 16，新群成员启用后取 2。阻挡器恢复余时。[世界组件](../../../raw/current/scripts/components/schoolspawner.lua#L275-L282)、[世界保存](../../../raw/current/scripts/mainfunctions.lua#L1113-L1136)、[成员重连](../../../raw/current/scripts/components/herd.lua#L243-L266)、[入群接线](../../../raw/current/scripts/components/herd.lua#L101-L119)、[鱼读档](../../../raw/current/scripts/prefabs/oceanfish.lua#L257-L273)、[默认禁用](../../../raw/current/scripts/prefabs/oceanfish.lua#L370-L372)、[游荡半径](../../../raw/current/scripts/brains/oceanfishbrain.lua#L44-L48)、[位置](../../../raw/current/scripts/components/knownlocations.lua#L49-L58)、[群体延时及存读](../../../raw/current/scripts/prefabs/schoolherd.lua#L34-L97)、[计时](../../../raw/current/scripts/components/timer.lua#L122-L142)
- **`leaving` 标记**：停止钓鱼事件置 `leaving`；出水落回水面同时置 `leaving` 和 `persists = false`。两路都由 brain 在非跳跃时周期性发 `doleave`，状态图按处理事件时的 `busy`／`jumping` 标签决定是否进入 `leave`。[落水](../../../raw/current/scripts/prefabs/oceanfish.lua#L84-L99)、[状态图](../../../raw/current/scripts/stategraphs/SGoceanfish.lua#L20-L30)、[brain 离场](../../../raw/current/scripts/brains/oceanfishbrain.lua#L177-L190)
- **待核验（S10）**：`OnTimerDone` 里有 `lifespan` 分支（挂着竿就续 30 秒，否则移除 `oceanfishable` 并进 `leave`），但快照中**没有为海鱼启动该 timer 的代码**——全 `scripts` 搜 `"lifespan"` 共 6 处，除本函数两处外全在 `gelblob.lua`，`oceanfish.lua` 里唯一一次 `StartTimer` 就是这条续期。原版路径上它应属未接线／旧存档遗留，本页不把它当现行寿命机制。[处理分支](../../../raw/current/scripts/prefabs/oceanfish.lua#L140-L149)

## 出水与投射

钓上来的不是“鱼进背包”，而是**整只鱼被抛向岸上、在水陆分界处换形态**（S4）。顺序如下：

1. 玩家在可捕获距离内按 `ACTIONS.OCEAN_FISHING_CATCH`：`CatchFish` 把 `target` 传给 `oceanfishable:MakeProjectile()`，后者在鱼身上加 `complexprojectile`、把 `OnHit` 接到落点函数，并让鱼进 `launched_out_of_water`（循环播 `catching_loop`）、碰撞掩码切到只认地面、排序层回 `LAYER_WORLD`、开灯，先放一次水花。[制造投射物](../../../raw/current/scripts/prefabs/oceanfish.lua#L120-L138)、[CatchFish](../../../raw/current/scripts/components/oceanfishingrod.lua#L337-L361)
2. `launched_out_of_water` 里 `Locomotor:Stop`，鱼不再自己游；竿已在 `CatchFish` 末尾 `SetTarget(nil)` 解绑，所以飞行途中鱼与竿无引用。[状态](../../../raw/current/scripts/stategraphs/SGoceanfish.lua#L308-L317)、[解绑](../../../raw/current/scripts/components/oceanfishingrod.lua#L357-L357)
3. 弹道由 `complexprojectile` 统一结算：初速 12、重力 −30、发射偏移 (0,0.5,0)、目标高度 0.2；每帧把速度写进物理，`velocity.y < 0` 且世界 `y <= 0.05` 即视为落地并回调 `OnHit`——**判定只看高度，不看命中谁**。[发射参数](../../../raw/current/scripts/components/oceanfishingrod.lua#L95-L106)、[落地判定](../../../raw/current/scripts/components/complexprojectile.lua#L198-L211)
4. `OnProjectileLand` 用落点 `Map:IsPassableAtPoint` 二选一：

| 落点 | 处理 | 结果 |
|---|---|---|
| 可通行（岸／船面／陆地） | 生成 `fish_def.prefab.."_inv"`、继承位置与朝向、`SetLanded(true, false)`、`MakeMoistureAtLeast(MAX_WETNESS)` 打满湿、取消旧 flop 任务并立刻 `Flop`；若世界鱼有 `oceanfishable` 且物品有 `weighable` 则 `CopyWeighable` 搬重量，并把世界鱼的 owner 清空 | 世界鱼 `Remove`，得到一条**刚出水**的 `_inv`（满湿、有重量、带原钓者的 owner 记录）。[陆地分支](../../../raw/current/scripts/prefabs/oceanfish.lua#L102-L116) |
| 不可通行（水面） | 移掉 `complexprojectile`、碰撞掩码换回游泳组、排序层回水下、关灯、`weighable:SetPlayerAsOwner(nil)`、`leaving = true`、`persists = false`、回 `idle` 并 `RestartBrain("fish_out_of_water")`，放一次水花 | 不生成物品，鱼留在这片水面并进入离场流程，之后自行消失。[水面分支](../../../raw/current/scripts/prefabs/oceanfish.lua#L84-L100) |

反方向也有对称路径：物品态被丢到**水面**上时，`OnInventoryLanded` 会生成一只同名世界鱼（`leaving = true`、`persists = false`）、放水花、删掉物品；落到可通行处则只重置 flop 计时。[回水](../../../raw/current/scripts/prefabs/oceanfish.lua#L54-L72)

## 物品态

### 数值与转换

18 个 `_inv` 一致的部分：鲜度 `TUNING.PERISH_ONE_DAY`（1 天＝480 秒，S1／S9）、`ignorewentness = true`（湿了也不加速腐坏）、无堆叠、交易金值 `GOLD_VALUES.MEAT`＝1。差异只在下面几条链上。[鲜度](../../../raw/current/scripts/prefabs/oceanfish.lua#L502-L506)、[金值](../../../raw/current/scripts/prefabs/oceanfish.lua#L545-L546)、[金值常量](../../../raw/current/scripts/tuning.lua#L1956-L1962)

| 环节 | 规则 | 证据 |
|---|---|---|
| 腐坏 | 1 天后替换成 `perish_product`（多为 `fishmeat`／`fishmeat_small`；两条素食鱼是 `corn`／`corn_cooked`；叶肉两条是 `spoiled_food`） | [替换字段](../../../raw/current/scripts/prefabs/oceanfish.lua#L505)、[Perish](../../../raw/current/scripts/components/perishable.lua#L336-L369) |
| 烤制 | 只有 `cooking_product` 非空才挂 `cookable`（18 条全有）；**因为带 `smallcreature` 标签，`Cook()` 的鲜度折算整段被跳过**，产物按满鲜生成 | [挂载](../../../raw/current/scripts/prefabs/oceanfish.lua#L539-L543)、[跳过条件](../../../raw/current/scripts/components/cookable.lua#L18-L38) |
| 宰杀 | `murderable` 只提供标签，实际由 `ACTIONS.MURDER.fn` 调 `lootdropper:GenerateLoot()` 逐件生成 | [组件](../../../raw/current/scripts/components/murderable.lua#L1-L11)、[MURDER](../../../raw/current/scripts/actions.lua#L3167-L3191) |
| 交易 | 全部 `goldvalue = 1`（含两条素食鱼），过猪王 `> 0` 门槛；交付者判定见 [[reference/components/tradable]] | [赋值](../../../raw/current/scripts/prefabs/oceanfish.lua#L545-L546) |
| 作祟 | `MakeHauntableLaunchAndPerish` 用[共享抛射](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072)，写 `HAUNT_TINY`，已落地则清 `is_landed`，不扣鲜度 | [helper](../../../raw/current/scripts/standardcomponents.lua#L1232-L1235) |
| 鱼箱 | 18 种 `_inv` 均带鱼箱要求的 `smalloceancreature`。`preserver` 设基础倍率 −1/3。低于 0 度通常乘 0.75，若带 `frozen` 且未启 `frozenfiremult` 则与 0 取较小值，保留负倍率。高于 `TUNING.OVERHEAT_TEMP` 乘 1.25。`ignorewentness` 跳过潮湿修正。最后乘 `localPerishMultiplyer` 和 `PERISH_GLOBAL_MULT`（默认均为 1）。无其他修正时回鲜 `dt/3`，上限 100% | [过滤](../../../raw/current/scripts/containers.lua#L1303-L1311)、[箱](../../../raw/current/scripts/prefabs/fish_box.lua#L158-L166)、[基础倍率](../../../raw/current/scripts/components/preserver.lua#L8-L14)、[读取点](../../../raw/current/scripts/components/perishable.lua#L63-L68)、[后续倍率与结算](../../../raw/current/scripts/components/perishable.lua#L134-L154)、[扣时](../../../raw/current/scripts/components/perishable.lua#L190-L196)、[常量](../../../raw/current/scripts/tuning.lua#L2087-L2098) |

### 宰杀与重鱼表门槛

普通表与重鱼表是**二选一整体替换**，不是相加：`inv_common` 先用 `SetLoot(fish_def.loot)` 写下普通表，仅当该鱼定义了 `heavy_loot` 时才追加 `SetLootSetupFn(Inv_LootSetupFn)`；生成战利品时 `GenerateLoot` 先跑这个 setup 函数，若 `weighable:GetWeightPercent() >= TUNING.WEIGHABLE_HEAVY_LOOT_WEIGHT_PERCENT`（0.7）就 `SetLoot(heavy_loot)` 覆盖普通表。[接线](../../../raw/current/scripts/prefabs/oceanfish.lua#L510-L515)、[门槛函数](../../../raw/current/scripts/prefabs/oceanfish.lua#L234-L242)、[执行点](../../../raw/current/scripts/components/lootdropper.lua#L186-L191)、[常量](../../../raw/current/scripts/tuning.lua#L337-L338)

重量在构造时随机一次：`Lerp(weight_min, weight_max, math.random())`，`SetWeight` 会把值截到两位小数，`weight_percent` 由 min／max 重新映射，所以“≥70%”是相对该鱼自己的重量区间，不是绝对值——small_1 的 0.7 落在 56.7 以上（区间 48.34–60.30），medium_3 的 0.7 落在 285.7 以上（区间 246.77–302.32）。[抽重量](../../../raw/current/scripts/prefabs/oceanfish.lua#L11-L13)、[物品侧](../../../raw/current/scripts/prefabs/oceanfish.lua#L534-L537)、[截断与百分比](../../../raw/current/scripts/components/weighable.lua#L10-L12)

只有四条鱼没有 `heavy_loot`：small_5、small_6、small_7、medium_5——正好是 `fishtype = "veggie"` 的那四条（其中 small_6／7 的食用分类仍是 `MEAT`），宰杀只走普通表。[定义](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L372-L505)、[定义](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L791-L834)

重量还会记“归谁”：`CatchFish` 时 `SetPlayerAsOwner(fisher)`；若物品被怪物当作掉落物抛出，`on_loot_dropped` 会把 `prefab_override_owner` 记成掉落者的 prefab。展示端与奖杯判定见 [[reference/components/weighable]]（S5）。[owner](../../../raw/current/scripts/components/oceanfishingrod.lua#L346-L348)、[归属](../../../raw/current/scripts/prefabs/oceanfish.lua#L175-L179)

### flop、落地与回水

`_inv` 的拍尾有三个排期点：构造时 `math.random()*2+1` 即 1～3 秒后第一次；`on_landed` 落地时重排为 `math.random()+2+0.5*math.random(3)` 即约 2.5～4.5 秒；此后每次自我续排也是 `math.random()+2+0.5*num`（`num` 为本次 `flop_loop` 重复 1–3 次），同为约 2.5～4.5 秒。每轮播 `flop_pre`＋若干 `flop_loop`＋`flop_pst`，并按帧排 4 次落地音效；被拿进背包时 `onputinventory` 取消当前任务，`animover` 时补一次音效。**不能拾取时（如被容器锁定）`Flop` 直接返回并取消任务**。[Flop](../../../raw/current/scripts/prefabs/oceanfish.lua#L23-L52)、[拾取](../../../raw/current/scripts/prefabs/oceanfish.lua#L74-L79)、[音效](../../../raw/current/scripts/prefabs/oceanfish.lua#L412-L416)

### 温度、光照、幸运与灭火

- **温度**：`heater` 的 `heat`（放在地上影响周围）与 `carriedheat`（在背包里影响持有者）都从鱼定义读，`carriedheatmultiplier` 缺省 1、两条特殊鱼写 2；冰鲷走 `SetThermics(false, true)`。[挂载](../../../raw/current/scripts/prefabs/oceanfish.lua#L550-L561)、[语义](../../../raw/current/scripts/components/heater.lua#L54-L79)
- **光照**：只有 small_8 的 `light` 非空；世界态与物品态都 `AddLight()` 并按 `{r,i,f,c}` 设置，世界态初始 `Enable(false)`，只在 `SetBreaching(in_air=true)`／`OnMakeProjectile` 时打开。[世界态](../../../raw/current/scripts/prefabs/oceanfish.lua#L283-L290)、[物品态](../../../raw/current/scripts/prefabs/oceanfish.lua#L431-L437)、[开关](../../../raw/current/scripts/stategraphs/SGoceanfish.lua#L50-L66)
- **热扩散**：small_8 的 `propagator` 带 `propagaterange 3`、`heatoutput 2`，落地 `StartSpreading`、进背包 `StopSpreading`——即**只在世界里当热源**。[接线](../../../raw/current/scripts/prefabs/oceanfish.lua#L563-L571)、[组件](../../../raw/current/scripts/components/propagator.lua#L98-L110)
- **灭火**：口水鱼的世界态每 4 秒扫一次半径 7 内的火；醒着进 `shoot` 状态吐水弹，睡着则就地 `SpreadProtectionAtPoint`（默认半径 4）。水弹命中后放 `waterstreak_burst`、按 `WATERSTREAK_AOE_DIST`＝3 灭火并加湿，**不含降温项**。[扫描](../../../raw/current/scripts/components/firedetector.lua#L139-L170)、[回调](../../../raw/current/scripts/prefabs/oceanfish.lua#L203-L213)、[射击状态](../../../raw/current/scripts/stategraphs/SGoceanfish.lua#L319-L359)、[水弹命中](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L339-L369)

### UI 与采集册

- [鱼名](#名称核验)可带鲜度前缀。`displayadjectivefn` 先查 `stale`（[快渴死的](../../../raw/current/scripts/languages/chinese_s.po#L435590-L435592)），再查 `spoiled`（[口渴的](../../../raw/current/scripts/languages/chinese_s.po#L435570-L435572)）。`no_wet_prefix` 只屏蔽湿前缀，仍写湿度。[判定](../../../raw/current/scripts/prefabs/oceanfish.lua#L418-L422)、[挂接](../../../raw/current/scripts/prefabs/oceanfish.lua#L481-L484)
- 采集册只登记 `_inv`（`creature`、`flop_pst`、鲜度 480）。仅主模拟生成采集册时，`scrapbook_adddeps` 才合并 `loot` 与 `heavy_loot`。[采集册数据](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L1035-L1052)、[依赖](../../../raw/current/scripts/prefabs/oceanfish.lua#L490-L491)
- 可用采集册交叉核对：小型肉 12.5／1／0（small_5 为 12.5／3／0）、中型肉 25／8／0（medium_5 为 25／3／0），叶肉两条 −10 理智，与源码一致。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：oceanfishable | 世界态的“被钓”一侧：`makeprojectilefn`／`onreelinginfn`／`onsetrodfn` 三个钩子＋`StrugglingSetup`＋`catch_distance = 2.5` | 主模拟；上竿才逐帧更新、才加 `oceanfishing_catchable` | [[reference/components/oceanfishable]]；[接线](../../../raw/current/scripts/prefabs/oceanfish.lua#L350-L355) |
| 组件：eater | 按 `diet` 设可食组与偏好；brain 用它筛可吃的钩／饵／拖网 | 主模拟 | [赋值](../../../raw/current/scripts/prefabs/oceanfish.lua#L357-L363)、[筛选](../../../raw/current/scripts/brains/oceanfishbrain.lua#L90-L109) |
| 组件：herdmember | 工厂默认禁用，`schoolspawner` 生成时启用并入群；读档通过 GUID 恢复群引用，启用值沿用工厂默认 | 主模拟；基础鱼态的 `herdprefab` 指向同种游动鱼群 | [挂载](../../../raw/current/scripts/prefabs/oceanfish.lua#L370-L372)、[入群](../../../raw/current/scripts/components/schoolspawner.lua#L193-L204)、[重连](../../../raw/current/scripts/components/herd.lua#L257-L266) |
| 组件：weighable | 世界态只随机重量；物品态 `type = TROPHYSCALE_TYPES.FISH` 并接收拷贝 | 两端各一次 `Initialize`＋`SetWeight`，`type` 只在物品态 | [[reference/components/weighable]]；[世界态](../../../raw/current/scripts/prefabs/oceanfish.lua#L374-L379)、[物品态](../../../raw/current/scripts/prefabs/oceanfish.lua#L534-L537) |
| 组件：lootdropper | 普通表／重鱼表与 0.7 门槛；没有别的掉落入口 | 主模拟 | [[reference/components/lootdropper]]；[接线](../../../raw/current/scripts/prefabs/oceanfish.lua#L510-L515) |
| 组件：perishable | 1 天、`onperishreplacement`、`ignorewentness` | 主模拟；进鱼箱取 `preserver` 的基础负倍率，实际速率还受温度与局部／全局倍率影响 | [[reference/components/perishable]]；[接线](../../../raw/current/scripts/prefabs/oceanfish.lua#L502-L506) |
| 组件：cookable／edible／tradable | 烤制产物、三维与 `foodtype`、金值 1 | 主模拟；`cookable` 因 `smallcreature` 不继承鲜度 | [[reference/components/cookable]]、[[reference/components/edible]]、[[reference/components/tradable]]；[段](../../../raw/current/scripts/prefabs/oceanfish.lua#L517-L546) |
| 组件：heater／propagator／luckitem | small_8 的 70 度热源与灯、medium_8 的吸热、medium_4 的 −0.25 幸运 | 主模拟；`propagator` 随身停止、`luckitem` 在背包即生效 | [[reference/components/heater]]、[[reference/components/propagator]]、[[reference/components/luckitem]]；[段](../../../raw/current/scripts/prefabs/oceanfish.lua#L550-L576) |
| 组件：firedetector／wateryprotection | 口水鱼扫火、吐水弹、就地保护 | 主模拟；`fireOnly` 只认火与阴燃 | [[reference/components/firedetector]]、[[reference/components/wateryprotection]]；[接线](../../../raw/current/scripts/prefabs/oceanfish.lua#L381-L398) |
| SG／Brain | `SGoceanfish` 管 arrive／idle／leave／bitehook／breach／eat／shoot；`oceanfishbrain` 管游荡、上钩、躲避水花 | 主模拟装 SG 与 Brain | [SG](../../../raw/current/scripts/stategraphs/SGoceanfish.lua#L68-L365)、[Brain](../../../raw/current/scripts/brains/oceanfishbrain.lua#L173-L229) |
| 组件：complexprojectile | 出水投射的飞行与落地回调 | 只在投射期存在，落到水里会被移除 | [[reference/components/complexprojectile]]；[移除](../../../raw/current/scripts/prefabs/oceanfish.lua#L86-L86) |
| 组件：childspawner／homeseeker | 固定浅滩计库存、生成及回收斑鱼，按在外鱼记录恢复归属 | 主模拟；在外鱼通过 `homeseeker.home` 记宿主 | [[reference/components/childspawner]]、[斑鱼浅滩生成器](#斑鱼浅滩生成器)、[认领和恢复](../../../raw/current/scripts/components/childspawner.lua#L457-L503) |
| 下游：邪天翁刷新器／海洋拖网捕鱼器 | 刷新器跟踪浅滩并听收线事件；拖网补算休眠捕获时可按 `oceanshoalspawner` 找附近浅滩作为事件参数 | 主模拟；具体触发按各自门禁 | [[reference/prefabs/malbatross#遭遇与仇恨|邪天翁遭遇]]、[[reference/prefabs/ocean-trawler]]、[拖网补算](../../../raw/current/scripts/components/oceantrawler.lua#L305-L350) |
| 关联 Prefab：`waterplant`（海草） | 口水鱼唯一的主动来源：`childspawner.childname = "oceanfish_small_9"`，上限 1 条、半径 4.5、240 秒再生（白花 120 秒） | 主模拟；花粉落地 `pollenlanded` 才 `ReleaseAllChildren` 放出 | [配置](../../../raw/current/scripts/prefabs/waterplant.lua#L467-L474)、[放出](../../../raw/current/scripts/prefabs/waterplant.lua#L493-L495) |
| 关联 Prefab：`waterstreak_projectile` | 口水鱼吐出的水弹 | 由 `LaunchProjectile` 生成 | [注册](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L401-L405) |
| 关联 Prefab：破水水花 | `ocean_splash_small1/2`、`ocean_splash_med1/2` | 按 `breach_fx` 随机 | [[reference/prefabs/ocean_splash_med1]]；[表](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L178-L182) |
| 关联 Prefab：鱼肉两链 | 所有掉落、烤制与腐坏产物的数值归属 | 本页只写指向哪张表 | [[reference/prefabs/fishmeat]] |
| 资源：`anim/oceanfish_small.zip`／`oceanfish_medium.zip` | 两种 bank；每条鱼另有自己的 build，bank≠build 时把 build 也加进 assets | 原版资源，不随页分发 | [assets](../../../raw/current/scripts/prefabs/oceanfish.lua#L589-L599) |
| 关联 Prefab：oceanfishing-accessories | 咬钩链另一端：浮漂承载 charm（_ClacCharm），鱼偏好由 lure_data 调制 | — | [[reference/prefabs/oceanfishing-accessories]] |

## 典型接入

### 给没有重鱼表的鱼补一张重鱼表

- 前提与选择：服务端 `modmain.lua` 的 postinit，目标 `oceanfish_small_5_inv`（爆米花鱼）。选它是因为原版只给 14 条鱼装了门槛函数，`fishtype = "veggie"` 的那 4 条拿不到重鱼表；直接用原版同一套 `SetLootSetupFn` 机制补，而不是改 `TUNING` 或改共享定义表。[原版门槛](../../../raw/current/scripts/prefabs/oceanfish.lua#L234-L242)
- 生效与撤销：只影响之后生成的物品；已在背包里的鱼没有 `lootsetupfn`，宰杀仍走普通表。卸模组后新物品回到只有普通表。
- 原版依据：`GenerateLoot` 在任何随机／固定段之前先跑 `lootsetupfn`；`SetLoot` 只清 `chanceloot`／`randomloot`／`numrandomloot`，**不清** `chanceloottable`／`ifnotchanceloot`，所以 setup 里换表替换的是固定表与随机表，概率表与兜底表仍按原样结算。

```lua
-- modmain.lua：给爆米花鱼补重鱼掉落（阈值沿用原版 0.7）
local HEAVY = { "fishmeat", "fishmeat_small" }

local function UseHeavyLoot(lootdropper)
    local inst = lootdropper.inst
    local weighable = inst.components.weighable
    if weighable ~= nil
        and weighable:GetWeightPercent() >= GLOBAL.TUNING.WEIGHABLE_HEAVY_LOOT_WEIGHT_PERCENT then
        lootdropper:SetLoot(HEAVY)
    end
end

AddPrefabPostInit("oceanfish_small_5_inv", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    local lootdropper = inst.components.lootdropper
    if lootdropper ~= nil then
        lootdropper:SetLootSetupFn(UseHeavyLoot)
    end
end)
```

- 调整与验证：`WEIGHABLE_HEAVY_LOOT_WEIGHT_PERCENT` 是“相对该鱼 min～max 的百分比”，不是绝对重量；进游戏钓一条 35–40 的爆米花鱼看宰杀是否掉 `corn_cooked`，再钓一条接近 47 的看是否变成两件肉。本例未运行，只核对了 API 与调用顺序。

## 常见陷阱与限制

- **误区：世界里的鱼能杀掉取肉。** 世界态两条工厂都没有 `health`／`combat`／`lootdropper`，鱼只会在物品态被宰杀、腐坏或烤制；`fish_def.loot` 是给 `_inv` 读的数据。[世界态组件](../../../raw/current/scripts/prefabs/oceanfish.lua#L343-L401)
- **边界：`_inv` 不能叠，基础鲜度 1 天。** `inv_common` 没有 `stackable`，鲜度固定 `PERISH_ONE_DAY`＝480 秒（S9），别按“海鲜”套用池塘鱼或龙虾的天数。[鲜度](../../../raw/current/scripts/prefabs/oceanfish.lua#L502-L506)
- **重鱼表整体替换普通表**，所选表内每件都必掉。见[宰杀与重鱼表门槛](#宰杀与重鱼表门槛)。
- **边界：YOT 只在活动期生效，且改的是共享表。** `SpecialEventSetup()` 在 `OnPostInit` 调一次，直接改 `FISH_DEFS.oceanfish_medium_6/7` 的掉落与烤制回调，并以 0.5 权重把两者新增进三格地皮；函数没有 else 回滚，活动结束后同一进程内再 `OnPostInit` 也不会还原，只能重启进程／重载模块。[改写](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L1087-L1106)、[调用时机](../../../raw/current/scripts/components/specialeventsetup.lua#L303-L304)
- **误区：口水鱼是肉食鱼。** 它的 `diet` 是 `VEGGIE`、饵偏好 `SMALL_VEGGIE`（勺子饵权重 0），只是物品态按 `MEAT` 结算（食用分类 `edible_MEAT`）；`ediblefish_meat` 是**世界态**按 `fishtype` 打的标签——食性、`fishtype`、`foodtype` 三者分属不同字段，别互相推断。[定义](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L594-L602)、[偏好](../../../raw/current/scripts/tuning.lua#L324-L324)
- **边界：冰鲷与太阳鱼方向相反。** 一个 `heat = 70`／`carriedheat = 70`，一个 `endothermic` 且 `heat = -5`，`carriedheatmultiplier` 都是 2；冰鲷没有灯也没有 `propagator`。[定义](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L550-L552)、[定义](../../../raw/current/scripts/prefabs/oceanfishdef.lua#L973-L973)
- **误区：作祟能加快腐烂。** 作祟抛飞不扣鲜度，落水会变回世界鱼。[helper](../../../raw/current/scripts/standardcomponents.lua#L1232-L1235)
- **误区：烤鱼继承鲜度。** 通用 `Cook()` 只在“产物与原物都有 `perishable` 且原物不带 `smallcreature`”时才折算鲜度，而 18 个 `_inv` 全带 `smallcreature`，所以烤出来的鱼块是满鲜。[跳过](../../../raw/current/scripts/components/cookable.lua#L29-L34)
- **世界生成设置的范围**：`ocean_shoal` 作用于固定浅滩宿主的布点，游动鱼群由 `schoolspawner` 给[已有及新加入玩家](../../../raw/current/scripts/components/schoolspawner.lua#L132-L151)分别排程，不重复排同一人。见[斑鱼浅滩生成器](#斑鱼浅滩生成器)与[群体选型、摆位与游荡](#群体选型摆位与游荡)。[设置翻译](../../../raw/current/scripts/map/forest_map.lua#L245-L250)、[玩家排程](../../../raw/current/scripts/components/schoolspawner.lua#L95-L111)
- **未核验**：本页未运行游戏；挣扎体感、破水特效可见性、鱼箱回鲜速度与 YOT 掉落表现均为源码推导。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。斑鱼浅滩取普通档倍率，游动鱼群给已有玩家排程。物品态可带鲜度前缀，鱼箱冻结分支保留负倍率，作祟不扣鲜度，额外产出依赖仅在生成采集册时合并。仅静态核对，未实机测试。
- 源码核验（Steam buildid 26797476）：18 个游动鱼群的注册、成员生成、导航、存读与离场，简中名称及世界设置译名。鱼的两态工厂、钓起与落点转换、物品态结算，以及固定浅滩的布点、库存、归属、存读和邪天翁事件依据与 26474873 同内容的 Lua 来源沿用。
- 未覆盖：饵具数值与配方、拖网完整捕获交接、邪天翁完整刷新节奏，以及逐图浅滩数量与实际鱼群密度。
- 游戏运行：未运行。

## 相关链接

- 海钓链：[[reference/prefabs/fishing-tools]]、[[reference/components/oceanfishingrod]]、[[reference/components/oceanfishable]]
- 鱼群：[[reference/components/schoolspawner]]、[[reference/components/herdmember]]、[[reference/prefabs/fishschoolspawnblocker]]、[[reference/components/childspawner]]
- 物品侧：[[reference/components/weighable]]、[[reference/components/perishable]]、[[reference/components/lootdropper]]、[[reference/prefabs/fishmeat]]
- 破水 FX：[[reference/prefabs/ocean_splash_med1]]
- 同批海钓产物：[[reference/prefabs/wobster]]

返回 [[index/reference/prefabs/animal-food-index|蛋奶、蜂产品与野味水产]]、[[index/reference/prefabs/index|Prefab 索引]]。
