---
title: "木工椅子族（wood_chair、stone_chair、hermit_chair_rocking 等六注册）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "六注册可坐设施（五把木工台配方＋摇摇马经献祭套装部署，其中两把摇椅）共用 AddChair 工厂：面数、标签、组件接线一次成型，敲 1 点工作量即拆解并按 ceil(×0.5) 返料，烧毁后改按 0.25 计并另有 40% 木炭；落成推 CHEVO_makechair 但**不**直接完成隐士的 MAKE_CHAIR 任务——消费端只做评论，仿制遗物椅分支还可能送木工蓝图，任务由隐士自己坐下时的 onsatinchair 完成。离座有两条互不替代的协议：移除 sittable 组件走 OnRemoveFromEntity，移除本体走 onremove。"
aliases: ["wood_chair", "wood_stool", "stone_chair", "stone_stool", "hermit_chair_rocking", "yoth_chair_rocking", "yoth_chair_rocking_item", "木椅", "木凳", "石椅", "石凳", "浮木摇椅", "摇摇马", "椅子", "摇椅", "wood_chair_placer", "wood_stool_placer", "stone_chair_placer", "stone_stool_placer", "hermit_chair_rocking_placer", "yoth_chair_rocking_placer", "chair_stool_cawnival", "chair_stool_fantasy", "chair_stool_hallowed", "chair_stool_handmade", "chair_stool_rose", "chair_stool_western", "wood_chair_cawnival", "wood_chair_fantasy", "wood_chair_hallowed", "wood_chair_handmade", "wood_chair_rose", "wood_chair_western", "stonechair_stool_shell", "stonechair_stool_victorianblack", "stonechair_stool_victorianbrass", "stonechair_stool_victorianbronze", "stone_chair_rose", "stone_chair_shell", "stone_chair_victorianblack", "stone_chair_victorianbrass", "stone_chair_victorianbronze", "hermit_chair_rocking_yule"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/furniture_chairs.lua", "prefabs/ruinsrelic.lua", "prefabs/hermitcrab.lua", "brains/hermitcrabbrain.lua", "stategraphs/SGhermitcrab.lua", "stategraphs/SGwilson.lua", "componentactions.lua", "components/sittable.lua", "components/lootdropper.lua", "components/builder.lua", "components/pearldecorationscore.lua", "prefabutil.lua", "prefabskin.lua", "prefabs/skinprefabs.lua", "recipes.lua", "prefabs/carpentry_blades.lua", "prefabs/carpentry_station.lua", "tuning.lua", "constants.lua", "languages/chinese_s.po", "components/placer.lua", "components/playercontroller.lua", "components/inventoryitem_replica.lua", "components/deployable.lua", "actions.lua", "prefabskins.lua", "item_blacklist.lua", "skins_defs_data.lua", "widgets/redux/craftingmenu_skinselector.lua", "prefabs/reskin_tool.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 木工椅子族（wood_chair、stone_chair、hermit_chair_rocking 等六注册）

## 快速判断

- 职责与适用：`prefabs/furniture_chairs.lua` 用同一个 `AddChair` 工厂返回 6 个可坐设施、4 个椅背空壳、1 个部署套装和 6 个放置预览；注册名是 `wood_chair`／`wood_stool`／`stone_chair`／`stone_stool`／`hermit_chair_rocking`／`yoth_chair_rocking`，与文件名无关。[清单](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L352-L357)、[工厂](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L173-L342)
- 优先使用：要复用"可坐设施"这一整套接线，抄 `AddChair` 的顺序——障碍物理 0.25 → 面数 → 标签 → 服务端组件 → `onbuilt` → 摇椅监听 → 可燃；只想要不可坐的装饰家具时走 [[reference/prefabs/ruinsrelic]] 的装饰分支，不必为装饰挂 `sittable`。
- 重要副作用：`workable` 只有 1 点工作量，敲一下即拆——`OnHit` 先播 `hit` 并把坐者弹出，`OnHammered` 生成 `collapse_small`（材质按 `_burnable` 取 wood／stone）、掉落配方料、移除本体。[敲击](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L27-L43)
- 修改边界：椅背子实体的父级登记、`highlightchildren`、`SetFinalOffset` 与皮肤符号覆盖归 [[reference/prefabs/fence_gate_anim]]；坐姿状态机与占用协议归 [[reference/components/sittable]]；本页只写椅子族的注册、建造与材料、可坐与朝向、皮肤接入、拆毁与掉落。
- 名称：六把在 `chinese_s.po` 都有 `STRINGS.NAMES` 键——木椅／木凳／石椅／石凳／浮木摇椅（`HERMIT_CHAIR_ROCKING`）／摇摇马（`YOTH_CHAIR_ROCKING`），套装为 `YOTH_CHAIR_ROCKING_ITEM`＝摇摇马套装；6 个 `_placer` 与 4 个 `_back` 无显示名键。[木椅／木凳](../../../raw/current/scripts/languages/chinese_s.po#L355245-L355252) [石椅／石凳](../../../raw/current/scripts/languages/chinese_s.po#L352870-L352877) [浮木摇椅](../../../raw/current/scripts/languages/chinese_s.po#L346670-L346672) [摇摇马与套装](../../../raw/current/scripts/languages/chinese_s.po#L355845-L355852)

## 注册与构造

`AddChair(ret, name, bank, build, facings, hasback, deploy_smart_radius, burnable, inspection_override, kitdata)` 的实参决定差异，`name` 直接作为 `Prefab` 首参（[签名与实参表](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L173-L178)、[L352-L357](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L352-L357)）。

| 注册名（`Prefab` 首参） | `AddChair` 实参：bank／build／面数／背／可燃／检视键 | 差异与证据 |
|---|---|---|
| `wood_chair` | `wood_chair`／`wood_chair_chair`／4 面／有背／可燃／`WOOD_CHAIR` | bank 与 build 不同名，`assets` 因此额外加一份 bank 动画包（[L174-L180](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L174-L180)） |
| `wood_stool` | `wood_stool`／`wood_stool`／**无面**／无背／可燃／`WOOD_CHAIR` | `SetNoFaced` 但仍进非摇椅分支，挂 `faced_chair`＋`rotatableobject`（见陷阱） |
| `stone_chair` | `wood_chair`／`stone_chair`／4 面／有背／**不可燃**／`STONE_CHAIR` | 直接复用木椅 bank；`burnable=false` 同时决定敲碎 FX 材质为 stone（[L38](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L38)） |
| `stone_stool` | `wood_stool`／`stone_chair_stool`／**4 面**／无背／不可燃／`STONE_CHAIR` | 面数与标签层面：无背、碰撞（`MakeObstaclePhysics(0.25)`）、`faced_chair`＋`rotatableobject` 这几点与木凳相同（见陷阱），差别只在面数——木凳 `SetNoFaced`，石凳四面。**可燃性不同**：木凳 `burnable=true`、石凳 `burnable=false`，石凳因此不挂 `MakeSmallBurnable`／`OnChairBurnt`（[L353-L355](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L353-L355)、[L329-L333](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L329-L333)） |
| `hermit_chair_rocking` | 同名／同名／无面／有背／可燃／`WOOD_CHAIR` | 名称后缀 `_rocking` 触发摇椅分支，换 `limited_chair`＋`rocking_chair`（[L185](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L185)、[L270-L275](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L270-L275)） |
| `yoth_chair_rocking` | 同名／同名／无面／有背／可燃／`WOOD_CHAIR` | 摇椅分支另加 `yeehaw`；唯一带 `kitdata` 的椅子，因此多出套装注册 |

派生注册名（同文件一次返回，均非结构本体）：

| 派生注册名 | 生成条件 | 说明 |
|---|---|---|
| `wood_chair_back`／`stone_chair_back`／`hermit_chair_rocking_back`／`yoth_chair_rocking_back` | `hasback=true` | 空壳 `FX` 实体，面数跟随宿主参数、`persists=false`；父级与皮肤机制见 [[reference/prefabs/fence_gate_anim]]（[L187-L233](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L187-L233)） |
| `wood_chair_placer`／`wood_stool_placer`／`stone_chair_placer`／`stone_stool_placer`／`hermit_chair_rocking_placer`／`yoth_chair_rocking_placer` | 每次 `AddChair` 都以 `name.."_placer"` 注册 | 基础预览沿用对应动画 bank、build 和 `idle`，全部以四向和 15° 相机偏移初始化。本体面数由各自实参设置，凳子皮肤的初始化还可重设面数。[拼名](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L184) [工厂与实参](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L341-L359) [相机朝向](../../../raw/current/scripts/components/placer.lua#L508-L516) [木凳皮肤](../../../raw/current/scripts/prefabskin.lua#L216-L242) [石凳皮肤](../../../raw/current/scripts/prefabskin.lua#L272-L279) |
| `yoth_chair_rocking_item` | `kitdata` 非空 | `MakeDeployableKitItem`（[工厂](../../../raw/current/scripts/prefabutil.lua#L76-L77)）生成的可部署套装：`floatable_data={}`、`burnable_data={fuelvalue=TUNING.LARGE_FUEL}`——该表的真值触发 `MakeSmallBurnable`，`fuelvalue` 另在工厂里挂 `fuel` 组件（燃料值生效：[L120-L123](../../../raw/current/scripts/prefabutil.lua#L120-L123)、[L154-L157](../../../raw/current/scripts/prefabutil.lua#L154-L157)）、并设 `overridedeployplacername="yoth_chair_rocking_placer"`，部署仍用结构自己的预览（[L235-L247](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L235-L247)） |

结构本体的共同构造：`MakeObstaclePhysics(0.25)` → 面数 → 标签 → bank／build／`idle`／`SetFinalOffset(-1)`／`Hide("back_over")` → `SetPristine`；只有主模拟继续挂服务端组件、生成椅背与存档回调（[L249-L339](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L249-L339)）。除 `yoth_chair_rocking_item` 外没有物品形态：木工配方的 `product` 就是结构名，`builder` 对无 `inventoryitem` 的产物直接在放置点生成并推 `onbuilt`（[builder](../../../raw/current/scripts/components/builder.lua#L723-L825)）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `组件：sittable` | 主模拟添加；与 `OnHit` 的 `EjectOccupier`、`GetStatus` 的 `IsOccupied`、摇椅镜像的 `IsOccupiedBy` 协作；烧毁时 `RemoveComponent` | 只有挂上才加 `cansit`，才被 `SITON` 动作采集 | [[reference/components/sittable]]；[挂载](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L309)、[烧毁移除](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L149) |
| `组件：savedrotation` | `dodelayedpostpassapply=true`，读档后延迟套用朝向；与 `rotatableobject` 一起把朝向落到 `Transform` | 仅主模拟；朝向来源是 `Transform` 而不是面数。真的转起来还要三件事同时成立：手持带 `fencerotator` 组件的转具、走右键采集出的 `ROTATE_FENCE`、目标过 `cansit` 门禁（见陷阱） | [[reference/components/savedrotation]]；[L311-L312](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L311-L312)、[动作采集](../../../raw/current/scripts/componentactions.lua#L2327-L2333)、[执行](../../../raw/current/scripts/actions.lua#L5884-L5898) |
| `组件：workable` | `ACTIONS.HAMMER`、`SetWorkLeft(1)`、`OnHit`／`OnHammered` 双回调 | 所有六把一致；未 burnt 才播 `hit` 与弹出坐者 | [[reference/components/workable]]；[L314-L318](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L314-L318) |
| `组件：lootdropper` | 不设显式 `loot`，靠默认 `droprecipeloot` 按 `AllRecipes[椅子 prefab]` 返料 | 逐项 `ceil(amount×0.5)`；带 `burnt` 时改用 0.25 并另有 40% 掉 1 个 `charcoal`；带 `structure` 标签不转灰、保留配方料 | [[reference/components/lootdropper]]；[默认开关](../../../raw/current/scripts/components/lootdropper.lua#L14)、[百分比](../../../raw/current/scripts/tuning.lua#L155-L156)、[烧毁倍率](../../../raw/current/scripts/components/lootdropper.lua#L143-L147)、[木炭](../../../raw/current/scripts/components/lootdropper.lua#L252-L254)、[不转灰](../../../raw/current/scripts/components/lootdropper.lua#L424-L441)、[拆解同名覆盖](../../../raw/current/scripts/recipes.lua#L1680) |
| `组件：burnable`＋`propagator` | 仅 `burnable=true` 的四把：`MakeSmallBurnable(inst, nil, nil, true)`（结构模式）＋`MakeSmallPropagator`，并覆盖 `onburnt` | 石椅／石凳不加，故无 burnt 分支 | [L329-L333](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L329-L333)、[烧毁回调](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L140-L150) |
| `组件：inspectable` | `nameoverride` 写检视文本键（木凳仍用椅子键），`getstatus` 返回 `OCCUPIED`／`BURNT` | `nameoverride` 是检视串键而非显示名 | [[reference/components/inspectable]]；[L303-L305](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L303-L305)、[状态](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L152-L156) |
| `事件：ms_sync_chair_rocking` | 坐者 SG 把当前动画名推给椅子，椅子镜像 `rocking_pre`／`rocking_loop`／`rocking_pst` 并同步播放时间；`becomesittable` 时复位 | 只挂在两把 `_rocking`；推事件的是坐者（玩家 `SGwilson`、隐士 `SGhermitcrab`） | [椅子侧](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L86-L140)、[玩家推](../../../raw/current/scripts/stategraphs/SGwilson.lua#L23911-L23946)、[隐士推](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L4384-L4433) |
| `事件：CHEVO_makechair` | `OnBuilt` 推世界事件，载荷 `target=椅子, doer=builder` | 隐士消费点只做评论与（仿制椅情形的）木工蓝图赠送，**不**调用 `CompleteTask` | [推出](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L45-L53)、[消费](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1200-L1268)、[同事件来源](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L63-L66) |
| `任务：MAKE_CHAIR` | 完成事件是 `onsatinchair`：隐士自己坐进任意 `cansit` 椅子时由她的 SG 推出 | 玩家坐下（`SGwilson` 的 `start_sitting`）不推该事件；隐士由 brain 的 `DoChairSit` 主动找椅子 | [完成](../../../raw/current/scripts/prefabs/hermitcrab.lua#L2066-L2067)、[推事件](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L4424)、[找椅子](../../../raw/current/scripts/brains/hermitcrabbrain.lua#L473-L490) |
| `标签：faced_chair`／`rocking_chair` | 珍珠装饰评分把两类都算作"椅子"；隐士抱怨检测用 `faced_chair`／`limited_chair` 且排除 `uncomfortable_chair` | 只在椅子侧加，不看 Transform 面数 | [评分](../../../raw/current/scripts/components/pearldecorationscore.lua#L391-L393)、[隐士检测](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1007-L1008)、[L1126-L1135](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1126-L1135) |
| `关联 Prefab：collapse_small` | 拆毁特效，`SetMaterial` 取 wood／stone | 由 `_burnable` 决定，与是否真的烧过无关 | [L3-L4](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L3-L4)、[L35-L43](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L35-L43) |
| 皮肤 | 木凳、石凳的回调处理面向，木椅、石椅与浮木摇椅另处理椅背符号 | 按实际宿主见[椅凳皮肤](#椅凳皮肤) |

### 建造与材料

- 五个木工配方分别填写对应的 `placer`。本地控制器按 `recipe.placer` 生成预览并接建造点检查。确认后由主模拟生成配方产物、应用所选朝向并推 `onbuilt`。摇摇马配方产出套装，手持套装进入部署模式时由物品 Replica 读 `overridedeployplacername` 并生成 `yoth_chair_rocking_placer`。实际部署由 `DEPLOY` 调套装回调，生成摇摇马并移除套装。回调把预览转角作为 `onbuilt` 载荷传入，椅子的监听只用建造者字段。[预览入口](../../../raw/current/scripts/components/playercontroller.lua#L1551-L1568) [结构落点与朝向](../../../raw/current/scripts/components/builder.lua#L817-L825) [套装覆盖](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L235-L245) [名称解析](../../../raw/current/scripts/components/inventoryitem_replica.lua#L360-L369) [部署预览](../../../raw/current/scripts/components/playercontroller.lua#L2897-L2925) [部署动作](../../../raw/current/scripts/actions.lua#L1608-L1638) [调用回调](../../../raw/current/scripts/components/deployable.lua#L132-L142) [套装替换](../../../raw/current/scripts/prefabutil.lua#L67-L74) [椅子建成](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L45-L53)
- 木工台（`station_tag="carpentry_station"`）：`wood_chair`／`wood_stool` 各 1 木板、`hermit_chair_rocking` 4 浮木，属 `TECH.CARPENTRY_TWO`；`stone_chair` 2 切石＋2 绳、`stone_stool` 1 切石＋2 绳，属 `TECH.CARPENTRY_THREE`（[配方](../../../raw/current/scripts/recipes.lua#L1033-L1044)、[等级](../../../raw/current/scripts/constants.lua#L1337-L1338)）。`hermit_chair_rocking` 的 `hermit` 只是浮木主题命名，配方没有任何隐士／珍珠交易门禁，普通世界在木工台即可制作（[L1033](../../../raw/current/scripts/recipes.lua#L1033)）。
- `CARPENTRY_TWO` 是木工台基础树，`CARPENTRY_THREE` 需给木工台插上玻璃刀片——`carpentry_blade_moonglass` 把 `prototyper.trees` 换成 `CARPENTRY_STATION_STONE`（`CARPENTRY=3`）（[刀片](../../../raw/current/scripts/prefabs/carpentry_blades.lua#L43-L44)、[台](../../../raw/current/scripts/prefabs/carpentry_station.lua#L114-L126)、[树](../../../raw/current/scripts/tuning.lua#L1466-L1472)）。
- `yoth_chair_rocking_item` 走献祭：2 幸运金块、`TECH.KNIGHTOFFERING_THREE`（只有骑士神龛树给 `KNIGHTOFFERING=3`），动作为 `PERDOFFERING`（[配方](../../../raw/current/scripts/recipes.lua#L1104)、[树](../../../raw/current/scripts/tuning.lua#L1374-L1377)）。这一层之上还压着神龛自己的活动门禁：`yoth_knightshrine` 的建造配方是 `TECH.YOTH`，该等级默认 `{SCIENCE=10}`（与 `TECH.LOST` 同级、等同不可制），只有 `ApplySpecialEvent()` 命中对应活动时才被改写成 0。因此普通世界默认造不出骑士神龛、也就没有 `KNIGHTOFFERING`，套装实际只在活动世界或旧档遗留神龛旁可制（[神龛配方](../../../raw/current/scripts/recipes.lua#L1469)、[YOT 科技](../../../raw/current/scripts/constants.lua#L1313-L1322)、[归零](../../../raw/current/scripts/simutil.lua#L624-L647)）。

### 椅凳皮肤

| 实际宿主 | 皮肤名 | 注册与宿主列表 |
|---|---|---|
| `wood_stool` | `chair_stool_cawnival`（鸦年华凳）、`chair_stool_fantasy`（毒菌蟾蜍）、`chair_stool_hallowed`（蛛网凳）、`chair_stool_handmade`（舒适木凳）、`chair_stool_rose`（红木凳）、`chair_stool_western`（客厅木凳） | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L3239-L3303) [宿主列表](../../../raw/current/scripts/prefabskins.lua#L2789-L2797) [简中](../../../raw/current/scripts/languages/chinese_s.po#L398360-L398387) |
| `wood_chair` | `wood_chair_cawnival`（鸦年华彩带椅）、`wood_chair_fantasy`（四腿三叶草餐椅）、`wood_chair_hallowed`（破烂木椅）、`wood_chair_handmade`（舒适木椅）、`wood_chair_rose`（荆棘木椅）、`wood_chair_western`（客厅木椅） | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L19731-L19795) [宿主列表](../../../raw/current/scripts/prefabskins.lua#L2780-L2788) [简中](../../../raw/current/scripts/languages/chinese_s.po#L414290-L414317) |
| `stone_stool` | `stonechair_stool_shell`（贝艺凳）、`stonechair_stool_victorianblack`（铸铁凳子）、`stonechair_stool_victorianbrass`（古董黄铜凳子）、`stonechair_stool_victorianbronze`（古董青铜凳子） | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L12422-L12464) [宿主列表](../../../raw/current/scripts/prefabskins.lua#L1889-L1895) [简中](../../../raw/current/scripts/languages/chinese_s.po#L411100-L411117) |
| `stone_chair` | `stone_chair_rose`（玫瑰石椅）、`stone_chair_shell`（贝艺椅）、`stone_chair_victorianblack`（铸铁椅子）、`stone_chair_victorianbrass`（古董黄铜椅子）、`stone_chair_victorianbronze`（古董青铜椅子） | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L12367-L12420) [宿主列表](../../../raw/current/scripts/prefabskins.lua#L1881-L1888) [简中](../../../raw/current/scripts/languages/chinese_s.po#L411075-L411097) |
| `hermit_chair_rocking` | `hermit_chair_rocking_yule`（简中 `SKIN_NAMES` 为 `n/a`） | [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L6860-L6868) [宿主列表](../../../raw/current/scripts/prefabskins.lua#L1028-L1031) [简中键](../../../raw/current/scripts/languages/chinese_s.po#L402190-L402192) |

`chair_stool_fantasy` 的原文为 Toadstool，简中为「毒菌蟾蜍」。[简中](../../../raw/current/scripts/languages/chinese_s.po#L398365-L398367)

`hermit_chair_rocking_yule` 标为 `Complimentary` 并登记为全员免费款。它与隐士蜂箱、灯柱等冬宴款同用 `winters_feast` 门禁，制作皮肤选择器和换肤工具都在冬宴启用时才把它纳入候选。[免费登记](../../../raw/current/scripts/skins_defs_data.lua#L10157) [活动锁](../../../raw/current/scripts/item_blacklist.lua#L462-L469) [制作候选](../../../raw/current/scripts/widgets/redux/craftingmenu_skinselector.lua#L173-L179) [换肤候选](../../../raw/current/scripts/prefabs/reskin_tool.lua#L157-L165)

- 木凳转发 `skin_custom` 给面向 helper，原版建造未传该参数时仍为无面向；清肤也回无面向。石凳四款都传 8，清肤回到四面。圆桌也用同一面向 helper，但石圆桌清肤回无面向。[木凳与木桌回调](../../../raw/current/scripts/prefabskin.lua#L216-L243) [石凳与石桌回调](../../../raw/current/scripts/prefabskin.lua#L262-L279) [建造传参](../../../raw/current/scripts/components/builder.lua#L717-L725)
- 木椅、石椅与浮木摇椅换本体 build 后，在主模拟有 `back` 时覆写椅背符号，前两者用 `chair01_parts`，浮木摇椅用 `chair_parts`。椅背挂接与清理见 [[reference/prefabs/fence_gate_anim]]。[木椅回调](../../../raw/current/scripts/prefabskin.lua#L244-L261) [石椅回调](../../../raw/current/scripts/prefabskin.lua#L280-L297) [浮木摇椅回调](../../../raw/current/scripts/prefabskin.lua#L4037-L4051)

## 典型接入

### 让自建座椅并入原版坐姿与摇椅镜像

- 前提与选择：目标模组家具要在服务端挂 `sittable`；坐姿资源、上下椅动画与位置由**坐者**的 SG 负责，椅子只维护占用与自己的动画。仅客户端加组件不会产生 `cansit`。
- 生效与撤销：`SITON` 采集看 `cansit`，占位失败会由动作返回 false。让坐者离开椅子有**三条互不替代**的路径，写监听时不能只挂一条：
  1. **敲击**——`OnHit` 里调 `EjectOccupier`，由 `sittable` 推 `becomeunsittable`；坐者 SG 收到后走 `sit_jumpoff`（[OnHit](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L27-L43)、[EjectOccupier](../../../raw/current/scripts/components/sittable.lua#L54-L58)）。
  2. **移除组件**——`RemoveComponent("sittable")` 触发 `Sittable:OnRemoveFromEntity`，摘 `cansit`、摘对坐者的监听并推 `becomeunsittable`。烧毁完成走的就是这条（[移除钩子](../../../raw/current/scripts/components/sittable.lua#L60-L67)、[烧毁](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L140-L150)、[`RemoveComponent` 调 `OnRemoveFromEntity`](../../../raw/current/scripts/entityscript.lua#L670-L685)）。
  3. **移除本体**——`EntityScript:Remove()` 先 `PushEvent("onremove")` 再逐组件调 `OnRemoveEntity`，坐者 SG 监听的是 `onremove`（走 `stop_sitting_pst`），**不经过** `sittable` 的 `OnRemoveFromEntity`（[Remove](../../../raw/current/scripts/entityscript.lua#L1738-L1760)、[坐者侧监听](../../../raw/current/scripts/stategraphs/SGwilson.lua#L23780-L23795)）。
  
  所以被动离座在坐者侧有 `becomeunsittable` 与 `onremove` 两个入口，且两者落到的收尾状态不同；只监听 `becomeunsittable` 会漏掉"椅子被直接删掉"的情形。**着火本身也不算一条**：`sittable` 只在宿主有 `burnable` 时监听 `onignite`，而 `OnIgnite` 仅给坐者推 `sittableonfire`（原版只有玩家侧的 `wisecracker` 消费它、只播台词），椅子既不清占用也不摘组件，要等烧到 `onburnt` 删组件才断开；石椅／石凳不可燃，这两个分支对它们不生效（[OnIgnite](../../../raw/current/scripts/components/sittable.lua#L23-L25)、[挂监听条件](../../../raw/current/scripts/components/sittable.lua#L36-L38)）。摇椅还需在 `becomesittable` 时把 `rocking_loop` 复位回 `idle`，并解除对坐者的 `animover` 监听。
- 原版依据：[`AddChair`](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L249-L338)、[镜像与复位](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L86-L140)、[占用协议](../../../raw/current/scripts/components/sittable.lua#L23-L58)。
- 调整与验证：面数（`facings`）、`deploy_smart_radius`（配方 `min_spacing/2`）与 placer 朝向是三个独立参数；改动后要同时核对预览与落成后的可转性，本页未运行游戏验证。

## 常见陷阱与限制

- **面数与可坐、可转分开，可转还有第二道 `cansit` 门禁。** `facings` 只决定 `Transform` 面数，渲染几面不等于能不能转；可坐看 `sittable` 的 `cansit`；可转看 `rotatableobject`，但采集条件是 `target` 有 `rotatableobject` 且 `(not target:HasTag("faced_chair") or target:HasTag("cansit"))`——`cansit` 在有人占位时被属性回调摘掉，所以**有人坐着的四把朝向椅不可转**；两把摇椅走 `limited_chair` 分支、不挂 `rotatableobject`，任何状态都不可转。采集还要求这是**右键**动作并手持转具（`right` 为真才插入 `ROTATE_FENCE`），执行时 `ACTIONS.ROTATE_FENCE.fn` 再验一次手持物确带 `fencerotator` 组件，缺一则返回 false。同一条件里的 `not inst:HasTag("fire")`／`("burnt")` 测的是手持的旋转工具（`fence_rotator`／`yoth_lance`），不是椅子，别把它补到椅子上。`wood_stool` 是 `SetNoFaced` 却仍挂 `faced_chair`＋`rotatableobject`，`stone_stool` 四面、无背，也挂同一对标签——不能由"无面"推断"不可转"或"不可坐"（[L261-L279](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L261-L279)、[采集](../../../raw/current/scripts/componentactions.lua#L2327-L2333)、[执行](../../../raw/current/scripts/actions.lua#L5884-L5898)、[cansit 摘除](../../../raw/current/scripts/components/sittable.lua#L1-L7)）。
- **敲一下就被弹出又拆掉。** `SetWorkLeft(1)` 意味着一次敲击直接进 `OnHammered`，而 `OnHit` 在同一过程里先 `EjectOccupier`；边坐边敲的结果是坐者被弹起、椅子当场消失（[L27-L43](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L27-L43)）。
- **掉落不是固定表。** `lootdropper` 默认 `droprecipeloot=true`，按 `AllRecipes[结构名]` 逐项 `ceil(amount×0.5)` 返料；带 `burnt` 时倍率降到 0.25，并另有一次 40% 判定的 `charcoal`，而 `structure` 料不会被转成灰。`yoth_chair_rocking` 的建造配方名是 `yoth_chair_rocking_item`，因此靠 `DeconstructRecipe("yoth_chair_rocking", …)` 覆盖（[L1680](../../../raw/current/scripts/recipes.lua#L1680)、[烧毁倍率](../../../raw/current/scripts/components/lootdropper.lua#L145-L147)、[木炭](../../../raw/current/scripts/components/lootdropper.lua#L252-L254)、[不转灰](../../../raw/current/scripts/components/lootdropper.lua#L424-L441)）。
- **`CHEVO_makechair` 不推进隐士任务（勘误）。** 消费端只设置评论数据，并在目标是 `uncomfortable_chair`、建造者不会木工且岛内没有现成木工蓝图时，塞一张 `carpentry_station_blueprint` 给隐士再丢出——"只评论"仅在"不完成任务"这个意义上成立，仿制遗物椅分支是有实际副作用的。任务完成事件是隐士坐下时的 `onsatinchair`。玩家坐在仿制遗物椅（`ruinsrelic_chair`，带 `uncomfortable_chair`）上不推该事件，也不会被 brain 选为目标（[消费端](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1200-L1268)、[完成点](../../../raw/current/scripts/prefabs/hermitcrab.lua#L2066-L2068)）。
- **木工椅没有物品形态。** 五个木工配方的 `product` 就是结构名，`builder` 走"非 `inventoryitem` 产物"分支：在放置点 `SpawnPrefab` 结构、推 `onbuilt`；只有 `yoth_chair_rocking` 经 `yoth_chair_rocking_item` 套装部署（[builder](../../../raw/current/scripts/components/builder.lua#L799-L825)）。
- **按宿主查皮肤面数。** 原版木凳建造无面向，四款石凳皮肤会设八面，清肤回到四面。摇摇马在本版没有对应皮肤初始化回调。详见[椅凳皮肤](#椅凳皮肤)。
- **石椅石凳不可燃。** `burnable=false` 时既不加 `burnable`／`propagator`，`OnChairBurnt`、`burnt` 存档与"烧毁后删 `sittable`"分支对它们不生效（[门禁 L329-L333](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L329-L333)、[烧毁回调](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L140-L150)、[存档](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L158-L171)）。

## 验证记录

- 源码审阅：2026-11-18，steam-buildid:26474873。`furniture_chairs.lua` 全文（359 行：工厂、6 注册、4 椅背、1 套装、6 placer、摇椅镜像、敲击与烧毁、存档）＋ `recipes.lua`／`builder.lua`／`lootdropper.lua`／`sittable.lua`／`prefabskin.lua`／`skinprefabs.lua`／`componentactions.lua`／`actions.lua`／`entityscript.lua`／`hermitcrab.lua`／`hermitcrabbrain.lua`／`SGwilson.lua`／`SGhermitcrab.lua`／`ruinsrelic.lua`／`carpentry_blades.lua`／`carpentry_station.lua`／`tuning.lua` 的对应入口。
- 交叉核对：离座协议分「敲击／移除组件／移除本体」三条互不替代的路径——敲击走 `OnHit` → `EjectOccupier`，由 `sittable` 直接推 `becomeunsittable`，不调移除钩子；移除 `sittable` 组件才经 `OnRemoveFromEntity`；移除本体经 `EntityScript:Remove()` 推 `onremove`，坐者侧监听的是后者；摘要只否定"直接完成任务"，保留蓝图分支与占用门禁；可转另核转具、右键与执行期 `fencerotator` 复验。
- 名称核验：6 个 `STRINGS.NAMES` 键与 `YOTH_CHAIR_ROCKING_ITEM` 在 `chinese_s.po` 精确命中；6 个 `_placer` 与 4 个 `_back` 的键 0 命中，故不给它们官方译名。
- Steam build 26797476 复核六个预览注册、配方和套装入口、落成与部署分路及简中名称。2026-11-29 定向核对 22 个椅凳皮肤的实际宿主、简中键、面向参数与椅背回调。
- 未覆盖：动画 zip 与符号是否存在、皮肤视觉差异、`limited_chair`／`yeehaw` 的具体演出分支、隐士任务的触发频率与多人同步、返料实际落地表现（源码为确定性 `ceil(amount×0.5)`，烧毁时 0.25，未运行游戏实测）。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

## 相关链接

- [[reference/prefabs/fence_gate_anim]]（椅背空壳、父级登记与皮肤符号覆盖）
- [[reference/components/sittable]]（占用协议与 `cansit`）
- [[reference/prefabs/ruinsrelic]]（同推 `CHEVO_makechair`、可坐但带 `uncomfortable_chair` 的仿制遗物椅）

返回 [[index/reference/prefabs/carnival-event-index|嘉年华设施、布置与营地点缀（暂行索引）]]
