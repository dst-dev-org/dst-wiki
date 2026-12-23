---
title: "栅栏与电栅栏（fence、fence_gate、fence_electric）"
created: "2026-11-12"
updated: "2026-12-20"
type: prefab
summary: "可堆叠部署的栅栏桩与栅栏门：物品态带燃料可燃、部署吸附 1×1 世界单位格中心并按邻居校准朝向，桩体承担阻挡与寻路墙并可旋转，门可开合并同步对门，电栅栏经 electricconnector 两两连成触电电场；另有 wagpunk 垃圾栅栏变体。"
aliases: ["fence", "fence_item", "fence_gate", "fence_gate_item", "fence_electric", "fence_electric_item", "fence_junk", "quagmire_park_gate", "fence_electric_field", "fence_item_placer", "fence_gate_item_placer", "fence_electric_item_placer", "木栅栏", "木门", "麻刺节点", "垃圾栅栏", "铁门", "栅栏", "电栅栏", "电围栏", "fence_ancient", "fence_ancient_item", "fence_factory", "fence_factory_item", "fence_fantasy", "fence_fantasy_item", "fence_gingerbread", "fence_gingerbread_item", "fence_gothic", "fence_gothic_item", "fence_hallowed", "fence_hallowed_item", "fence_picketbrown", "fence_picketbrown_item", "fence_pickettan", "fence_pickettan_item", "fence_picketwhite", "fence_picketwhite_item", "fence_rose", "fence_rose_item", "fence_shell", "fence_shell_item", "fence_victorianblack", "fence_victorianblack_item", "fence_victorianbrass", "fence_victorianbrass_item", "fence_victorianbronze", "fence_victorianbronze_item", "fence_gate_ancient", "fence_gate_gingerbread", "fence_gate_gothic", "fence_gate_hallowed", "fence_gate_picketbrown", "fence_gate_pickettan", "fence_gate_picketwhite", "fence_gate_rose", "fence_gate_shell", "fence_gate_victorianblack", "fence_gate_victorianbrass", "fence_gate_victorianbronze", "fencegate_ancient_item", "fencegate_gingerbread_item", "fencegate_gothic_item", "fencegate_hallowed_item", "fencegate_picketbrown_item", "fencegate_pickettan_item", "fencegate_picketwhite_item", "fencegate_rose_item", "fencegate_shell_item", "fencegate_victorianblack_item", "fencegate_victorianbrass_item", "fencegate_victorianbronze_item"]
tags: [prefab, item, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/fence.lua", "prefabs/fence_electric.lua", "prefabs/fence_electric_field.lua", "prefabs/blueprint.lua", "prefabs/junk_pile_big.lua", "prefabs/daywalker.lua", "components/electricconnector.lua", "components/teacher.lua", "stategraphs/SGfence_electric.lua", "stategraphs/commonstates.lua", "stategraphs/SGwilson.lua", "componentutil.lua", "behaviours/avoidelectricfence.lua", "brains/braincommon.lua", "brains/molebrain.lua", "brains/pigbrain.lua", "brains/bunnymanbrain.lua", "components/map.lua", "components/deployable.lua", "components/builder.lua", "componentactions.lua", "actions.lua", "components/wagpunk_manager.lua", "map/layouts.lua", "recipes.lua", "constants.lua", "tuning.lua", "prefabutil.lua", "standardcomponents.lua", "components/burnable.lua", "components/health.lua", "components/combat.lua", "mainfunctions.lua", "languages/chinese_s.po", "prefabs/furniture_chairs.lua", "components/sittable.lua", "components/fencerotator.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "skins_defs_data.lua", "components/playercontroller.lua", "components/inventoryitem_replica.lua", "components/updatelooper.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: complex
---

# 栅栏与电栅栏（fence、fence_gate、fence_electric）

## 快速判断

- 职责与适用：本页覆盖三族部署建筑——木栅栏桩 `fence`／木门 `fence_gate`（[fence.lua](../../../raw/current/scripts/prefabs/fence.lua#L941-L962)，官方简中"木栅栏""木门"，[po L345440-L345472](../../../raw/current/scripts/languages/chinese_s.po#L345440-L345472)）、电栅栏 `fence_electric`（"麻刺节点"，[fence_electric.lua](../../../raw/current/scripts/prefabs/fence_electric.lua#L317-L319)、[po L345445-L345457](../../../raw/current/scripts/languages/chinese_s.po#L345445-L345457)）及其电场实体 `fence_electric_field`，外加 wagpunk 垃圾栅栏 `fence_junk`（"垃圾栅栏"）与 Gorge 模式铁门 `quagmire_park_gate`（"铁门"）。做"物品→部署→阻挡→锤拆回收"的围栏类建筑、或接入触电电场时参照本页。
- 优先使用：复制同类建筑（桩＋门＋物品＋placer）的工厂结构 → [注册与构造](#注册与构造)；改部署校验、寻路墙、受击破坏链 → [部署建筑通用链](#部署建筑通用链主章节)；改朝向／旋转 → [朝向对齐与旋转](#朝向对齐与旋转)；改门逻辑 → [门的开合与锁定](#门的开合与锁定)；电击链 → [电栅栏与电场](#电栅栏与电场)；连接协议细节归 [[reference/components/electricconnector]]。
- 重要副作用：部署在 1×1 世界单位格中心（非地图瓦格）并按邻居校准朝向（[ondeploywall](../../../raw/current/scripts/prefabs/fence.lua#L826-L841)）；桩体既是物理障碍又注册寻路墙（[AddWall](../../../raw/current/scripts/prefabs/fence.lua#L312-L322)）；木栅栏族的**常规 combat 命中**被吸收拦血、只推进拆除进度（吸收限负向且未绕过吸收，[onhit](../../../raw/current/scripts/prefabs/fence.lua#L363-L365)、[health.lua L628-L631](../../../raw/current/scripts/components/health.lua#L628-L631)；绕过吸收的直伤可致死、烧毁直接移除，见[受击、血量与破坏回收](#受击血量与破坏回收)）；电栅栏被攻击且已连接时，服务器向存活、可电击、非电/魂刺激的近战攻击者推 `electrocute`，是否进状态由目标 SG 决定（[OnHit](../../../raw/current/scripts/prefabs/fence_electric.lua#L69-L90)）。
- 修改边界：`fence_gate_anim`／`quagmire_park_gate_anim` 两个门的表现子实体主归属 [[reference/prefabs/fence_gate_anim]]，本页只写生成触发；`quagmire_park_gate` 只在 quagmire（Gorge）模式生成。连接协议（`ConnectTo`／存读重建）归 [[reference/components/electricconnector]]，本页不重复。未运行游戏，全文为 source-reviewed。

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `fence` | `MakeWall(..., isdoor=false)` → [Prefab](../../../raw/current/scripts/prefabs/fence.lua#L762)：CreateEntity＋Transform/AnimState/SoundEmitter/Network → EightFaced、`SetDeploySmartRadius(0.5)`、`MakeObstaclePhysics(.5)`＋`DontRemoveOnSleep` → 标签 `wall`＋`fence`＋`alignwall`＋`noauradamage`＋`electricdamageimmune`＋`rotatableobject`（[L612-L622](../../../raw/current/scripts/prefabs/fence.lua#L612-L622)）→ 寻路墙 net_bool＋`makeobstacle`（[L650-L657](../../../raw/current/scripts/prefabs/fence.lua#L650-L657)）→ pristine（[L660-L667](../../../raw/current/scripts/prefabs/fence.lua#L660-L667)）→ 主模拟：inspectable、lootdropper（桩掉 `twigs`，[L690-L695](../../../raw/current/scripts/prefabs/fence.lua#L690-L695)）、workable/combat/health/burnable/hauntable（[L697-L733](../../../raw/current/scripts/prefabs/fence.lua#L697-L733)） | bank `fence`／`fence_thin`（宽窄两态，按旋转枚举切换，[L164-L195](../../../raw/current/scripts/prefabs/fence.lua#L164-L195)）；变体 build 随机 `variant_num` 仅 `fence_junk` 用到 |
| `fence_gate` | `MakeWall(..., isdoor=true)`：同上初始化＋标签 `door`＋net_bool `_isopen`/`_isswingright`、`GetActivateVerb`（[L634-L648](../../../raw/current/scripts/prefabs/fence.lua#L634-L648)）；主模拟生成门表现子实体 `fence_gate_anim` 并挂 `highlightforward`（[L679-L686](../../../raw/current/scripts/prefabs/fence.lua#L679-L686)）→ activatable＋`ToggleDoor`（[L735-L738](../../../raw/current/scripts/prefabs/fence.lua#L735-L738)） | 掉落 `boards`×2＋`rope`（[L8](../../../raw/current/scripts/prefabs/fence.lua#L8)）；无 klaussackkeyid |
| `fence_item` | `MakeInvItem("fence_item", "fence", ...)` → [Prefab](../../../raw/current/scripts/prefabs/fence.lua#L887)：InventoryPhysics＋标签 `fencebuilder`（门物品为 `gatebuilder`，[L852](../../../raw/current/scripts/prefabs/fence.lua#L852)）→ 主模拟：stackable（20，[L866-L867](../../../raw/current/scripts/prefabs/fence.lua#L866-L867)）、inventoryitem、deployable（`DEPLOYMODE.WALL`，ondeploy 生成 `fence`，[L872-L874](../../../raw/current/scripts/prefabs/fence.lua#L872-L874)）＋SmallBurnable（`MED_BURNTIME`）＋SmallPropagator＋fuel（`SMALL_FUEL`）＋HauntableLaunch（[L876-L882](../../../raw/current/scripts/prefabs/fence.lua#L876-L882)） | 部署时传递皮肤（`linked_skinname`/`skin_id`，[L827](../../../raw/current/scripts/prefabs/fence.lua#L827)） |
| `fence_item_placer` | `MakeWallPlacer` 包装 prefabutil 的 [MakePlacer](../../../raw/current/scripts/prefabutil.lua#L1)，八面向＋`onupdatetransform` 持续调用 `FixUpFenceOrientation`（[L892-L938](../../../raw/current/scripts/prefabs/fence.lua#L892-L938)） | 非门 placer 直接播 `idle`；门 placer 另建 `dooranim` 子实体跟随（[L897-L919](../../../raw/current/scripts/prefabs/fence.lua#L897-L919)） |
| `fence_gate_item` | 同 `fence_item`（`MakeInvItem(..., true)`），部署生成 `fence_gate` | 标签 `gatebuilder` |
| `fence_gate_anim` | `MakeWallAnim(..., true)` → [Prefab](../../../raw/current/scripts/prefabs/fence.lua#L812)：`FX` 标签、`persists=false`、客户端经 `OnEntityReplicated` 回填父引用（[L766-L813](../../../raw/current/scripts/prefabs/fence.lua#L766-L813)） | **主归属 [[reference/prefabs/fence_gate_anim]]**，本页只记生成触发 |
| `fence_gate_item_placer` | 同 `fence_item_placer`（门版） | 同上 |
| `quagmire_park_gate` | `MakeWall(..., true, "gate_key")`：门分支＋`klaussacklock`（[L740-L744](../../../raw/current/scripts/prefabs/fence.lua#L740-L744)） | Gorge 模式生成（quagmire taskset／[Quagmire_Kitchen 布局](../../../raw/current/scripts/map/layouts.lua#L992)）；quagmire 模式下[不装 workable/combat/health/burnable](../../../raw/current/scripts/prefabs/fence.lua#L697-L733) |
| `quagmire_park_gate_anim` | `MakeWallAnim(..., true)` | **主归属 [[reference/prefabs/fence_gate_anim]]** |
| `fence_junk` | `MakeWall(..., data)`：data 注入 `num_builds=3`（随机 build）、共享掉落表 `fence_junk`、标签 `junk_fence`、专属 work 回调与 `junk_break_fx` 依赖（[L953-L962](../../../raw/current/scripts/prefabs/fence.lua#L953-L962)） | 见 [垃圾栅栏变体](#垃圾栅栏变体) |
| `fence_electric` | `Prefab("fence_electric", fn, ...)` 单体工厂（[fence_electric.lua](../../../raw/current/scripts/prefabs/fence_electric.lua#L122-L211)）： obstacle/寻路同上 → 标签 `wall`＋`fence`＋`fence_electric`＋`noauradamage`＋`electric_connector`（**无** `electricdamageimmune`、**无** `rotatableobject`，[L135-L139](../../../raw/current/scripts/prefabs/fence_electric.lua#L135-L139)）→ `SetStateGraph("SGfence_electric")`＋electricconnector（max_links 2／link_range 10／field_prefab，[L179-L186](../../../raw/current/scripts/prefabs/fence_electric.lua#L179-L186)） | 无 burnable/fuel/propagator；受击走 `attacked` 事件触电反击（[电栅栏与电场](#电栅栏与电场)）；掉落 `wagpunk_bits`＋`moonglass`（[L14](../../../raw/current/scripts/prefabs/fence_electric.lua#L14)） |
| `fence_electric_item` | 单体 itemfn：标签 `fencebuilder`、stackable 20、deployable `DEPLOYMODE.WALL`、ondeploy 生成 `fence_electric` 并播 `place` 动画（[L215-L278](../../../raw/current/scripts/prefabs/fence_electric.lua#L215-L278)） | 无 burnable/fuel；部署不做朝向校准（无宽窄形态） |
| `fence_electric_item_placer` | `MakePlacer(..., placer_postinit)`：placer_postinit 追加连接距离预览圈（`firefighter_placement` 按 `ELECTRIC_FENCE_MAX_DIST` 缩放）（[L282-L315](../../../raw/current/scripts/prefabs/fence_electric.lua#L282-L315)） | 距离圈是显示件，不随改动后的 link_range 自动同步（同 [[reference/components/electricconnector]] 例） |
| `fence_electric_field` | `Prefab("fence_electric_field", fn)`（[fence_electric_field.lua](../../../raw/current/scripts/prefabs/fence_electric_field.lua#L348-L387)）：联网世界实体（net_byte `len`/`rot`、CLASSIFIED/notarget、`SetBeam`、三角网格物理＋碰撞回调、`persists=false`） | 归属判定：**非纯 FX**——有网络同步、独立物理与玩法结算（触电链），机制归本页[电栅栏与电场](#电栅栏与电场) |

配方与名称汇总见[配方与名称](#配方与名称)。`atrium_fence`、`crabking_icewall`、`wagpunk_cagewall` 等围栏形实体在各自文件独立注册，不属于本页两族工厂。

木栅栏、木门、铁门和垃圾栅栏现在只在主模拟生成图鉴数据时写入 `scrapbook_anim`、`scrapbook_build`、`scrapbook_bank`、`scrapbook_facing`。常规实例上的外观逻辑仍可查 `inst.anims`。独立工厂 `fence_electric` 保留主模拟的图鉴字段。[木栅栏工厂](../../../raw/current/scripts/prefabs/fence.lua#L662-L675)、[动画表](../../../raw/current/scripts/prefabs/fence.lua#L688)、[电栅栏工厂](../../../raw/current/scripts/prefabs/fence_electric.lua#L162-L171)

### 木栅栏与木门皮肤

本节核验于 Steam buildid 26797476。木栅栏和木门共 52 个 `CreatePrefabSkin` 注册，`type` 均为 `item`。木栅栏每款有 `fence_<款式>_item`（`base_prefab = fence_item`）和 `fence_<款式>`（`fence`）。木门每款有 `fencegate_<款式>_item`（`fence_gate_item`）和 `fence_gate_<款式>`（`fence_gate`）。库存链接也按这两套名字将物品皮肤配到同款部署皮肤。[逐名注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L4994-L5590)、[四个宿主的皮肤列表](../../../raw/current/scripts/prefabskins.lua#L783-L846)、[库存链接](../../../raw/current/scripts/skins_defs_data.lua#L4834-L4859)

| 木栅栏简中名 | 木栅栏皮肤（本体／套件） | 木门简中名 | 木门皮肤（本体／套件） |
|---|---|---|---|
| 古代栅栏 | `fence_ancient`、`fence_ancient_item` | 古代大门 | `fence_gate_ancient`、`fencegate_ancient_item` |
| 管道篱笆 | `fence_factory`、`fence_factory_item` | — | — |
| 魔幻篱笆 | `fence_fantasy`、`fence_fantasy_item` | — | — |
| 姜饼篱笆 | `fence_gingerbread`、`fence_gingerbread_item` | 姜饼门 | `fence_gate_gingerbread`、`fencegate_gingerbread_item` |
| 哥特栅栏 | `fence_gothic`、`fence_gothic_item` | 彩色玻璃门 | `fence_gate_gothic`、`fencegate_gothic_item` |
| 南瓜地栅栏 | `fence_hallowed`、`fence_hallowed_item` | 南瓜地大门 | `fence_gate_hallowed`、`fencegate_hallowed_item` |
| 胡桃尖篱笆 | `fence_picketbrown`、`fence_picketbrown_item` | 胡桃花园门 | `fence_gate_picketbrown`、`fencegate_picketbrown_item` |
| 灰白尖篱笆 | `fence_pickettan`、`fence_pickettan_item` | 灰白花园门 | `fence_gate_pickettan`、`fencegate_pickettan_item` |
| 白色尖篱笆 | `fence_picketwhite`、`fence_picketwhite_item` | 白色花园门 | `fence_gate_picketwhite`、`fencegate_picketwhite_item` |
| 玫瑰栅栏 | `fence_rose`、`fence_rose_item` | 玫瑰门 | `fence_gate_rose`、`fencegate_rose_item` |
| 贝艺栅栏 | `fence_shell`、`fence_shell_item` | 贝艺门 | `fence_gate_shell`、`fencegate_shell_item` |
| 铸铁篱笆 | `fence_victorianblack`、`fence_victorianblack_item` | 铸铁大门 | `fence_gate_victorianblack`、`fencegate_victorianblack_item` |
| 古董黄铜篱笆 | `fence_victorianbrass`、`fence_victorianbrass_item` | 古董黄铜门 | `fence_gate_victorianbrass`、`fencegate_victorianbrass_item` |
| 古董青铜篱笆 | `fence_victorianbronze`、`fence_victorianbronze_item` | 古董青铜门 | `fence_gate_victorianbronze`、`fencegate_victorianbronze_item` |

物品与部署态共用该款式的简中名。`factory` 和 `fantasy` 两款的注册只覆盖木栅栏。其余 12 款有各自的门皮肤配对。[简中名称键](../../../raw/current/scripts/languages/chinese_s.po#L400370-L400627)、[宿主列表](../../../raw/current/scripts/prefabskins.lua#L783-L846)

- **套件与预览。** 物品皮肤把同款部署注册名作为 build 和 `linked_skinname`，库存图用物品自己的皮肤键。部署回调以原宿主名、`linked_skinname` 和 `skin_id` 生成围栏或门，预览则取物品的 `AnimState:GetSkinBuild()` 作为皮肤参数，生成对应的 `_item_placer`。以古代大门为例，`fencegate_ancient_item` 为库存图键，预览和部署传入的皮肤参数为 `fence_gate_ancient`。[物品回调](../../../raw/current/scripts/prefabskin.lua#L2914-L2923)、[门套件回调](../../../raw/current/scripts/prefabskin.lua#L2937-L2946)、[部署与宿主](../../../raw/current/scripts/prefabs/fence.lua#L826-L841)、[放置器构造](../../../raw/current/scripts/prefabs/fence.lua#L941-L948)、[预览取参](../../../raw/current/scripts/components/playercontroller.lua#L2897-L2918)、[放置器命名](../../../raw/current/scripts/components/inventoryitem_replica.lua#L360-L369)
- **应用与清除。** 木栅栏直接更换本体 build，木门把皮肤和 `skin_id` 写到门叶 `dooranim`。部署门的门叶由 `fence_gate_anim` 提供，门预览则自己创建门叶。清除回调按 `base_prefab` 绑定，恢复默认 build。套件还清空 `linked_skinname`、恢复库存图，木门还清空门叶的 `skin_id`。转向沿用原宿主的宽窄 bank 切换，门则在门叶上切换和播放开合动画。[回调绑定](../../../raw/current/scripts/prefabskin.lua#L4157-L4162)、[木栅栏回调](../../../raw/current/scripts/prefabskin.lua#L2924-L2932)、[木门回调](../../../raw/current/scripts/prefabskin.lua#L2947-L2957)、[门叶生成](../../../raw/current/scripts/prefabs/fence.lua#L679-L686)、[预览门叶](../../../raw/current/scripts/prefabs/fence.lua#L896-L937)、[表现对象](../../../raw/current/scripts/prefabs/fence.lua#L49-L57)、[宽窄 bank](../../../raw/current/scripts/prefabs/fence.lua#L164-L195)、[开合动画](../../../raw/current/scripts/prefabs/fence.lua#L408-L434)

## 部署建筑通用链（主章节）

本节是本批"部署建筑口径"的主章节：物品→部署→阻挡→受击→破坏→回收的通用规则；[[reference/prefabs/walls|墙体]] 引用本节并只写墙体差异。

### 部署与放置校验

- 物品端 `deployable:SetDeployMode(DEPLOYMODE.WALL)`；`CanDeploy` 走 `TheWorld.Map:CanDeployWallAtPoint`（[deployable.lua](../../../raw/current/scripts/components/deployable.lua#L107-L129)）。
- 放置点吸附 **1×1 世界单位格**中心（`floor(pt)+0.5`；地图瓦格是 4 单位，[TILE_SCALE](../../../raw/current/scripts/constants.lua#L17)），要求地面可通行。带 `wall` 标签实体（栅栏与墙互占）按同单位格拦截，同一地图瓦片内可有多个墙/栅栏位置；**玩家占格只在视觉地面外沿分支参与检查**——[CanDeployWallAtPoint](../../../raw/current/scripts/components/map.lua#L336-L343) 把 `is_overhang` 传给 `check_player`（[L341-L342](../../../raw/current/scripts/components/map.lua#L341-L342)），默认搜索排除玩家（[L189-L192](../../../raw/current/scripts/components/map.lua#L189-L192)），故正常实地上玩家站格不禁放、外沿（视觉地面）上玩家占同格才拒绝；其他建筑仍经通用 `IsNearOther`（间距 1）阻挡（[IsNearOtherWallOrPlayer](../../../raw/current/scripts/components/map.lua#L328-L334)）。
- `ondeploy` 生成部署态注册（`fence_item`→`fence`、`fence_gate_item`→`fence_gate`、`fence_electric_item`→`fence_electric`），先关碰撞传送到单位格中心再恢复，`stackable:Get():Remove()` 扣一件（[L826-L841](../../../raw/current/scripts/prefabs/fence.lua#L826-L841)、[OnDeployFence](../../../raw/current/scripts/prefabs/fence_electric.lua#L225-L240)）；皮肤经 `linked_skinname`/`skin_id` 传入新实体。
- 木栅栏/木门部署后调 `FixUpFenceOrientation(wall, rot)` 按邻居校准朝向（见[朝向对齐与旋转](#朝向对齐与旋转)）；电栅栏不校准。
- 生成点：三类物品都只来自配方（[配方与名称](#配方与名称)）；`map/` 静态布局检索无 `fence`/`fence_gate`/`fence_electric` 布局放置（检索范围 `map/` 全目录，2026-11-12），例外是 `fence_junk` 由 wagpunk 系统动态铺设（见其小节）。

### 障碍与寻路

- `MakeObstaclePhysics(inst, .5)`＋`Physics:SetDontRemoveOnSleep(true)`：关闭碰撞≠移除实体（[L614-L615](../../../raw/current/scripts/prefabs/fence.lua#L614-L615)）。
- `_ispathfinding` net_bool 驱动 `TheWorld.Pathfinder:AddWall`／`RemoveWall`，`OnRemoveEntity` 清理登记（[L312-L342](../../../raw/current/scripts/prefabs/fence.lua#L312-L342)）。门开门（`clearobstacle`）会同时关物理与寻路墙（[L334-L337](../../../raw/current/scripts/prefabs/fence.lua#L334-L337)），寻路登记只在非平台位置生效（[L314-L321](../../../raw/current/scripts/prefabs/fence.lua#L314-L321)）。

### 受击、血量与破坏回收

- 血量形同虚设但吸收有成立条件：`health` 设 `MaxHealth(1)`＋`SetAbsorptionAmount(1)`，吸收只在**负向且未绕过吸收**（`ignore_absorb`）时把伤害减到 0（[health.lua L628-L631](../../../raw/current/scripts/components/health.lua#L628-L631)），绕过吸收的直伤仍可致死；`fire_damage_scale=0`、`canheal=false`、`nofadeout=true`（[L719-L725](../../../raw/current/scripts/prefabs/fence.lua#L719-L725)）；常规破坏进度实际由 **workable** 承担。
- 近战/伤害攻击 → combat `onhitfn` → `workable:WorkedBy(attacker)` 推进拆除（[L363-L365](../../../raw/current/scripts/prefabs/fence.lua#L363-L365)）；`combat:SetKeepTargetFunction(keeptargetfn)` 恒不追击（[L344-L346](../../../raw/current/scripts/prefabs/fence.lua#L344-L346)）。`death` 事件兜底调 `onhammered`（[L725](../../../raw/current/scripts/prefabs/fence.lua#L725)）。
- 拆除：workable `ACTIONS.HAMMER`、3 次（[L698-L701](../../../raw/current/scripts/prefabs/fence.lua#L698-L701)）；`onhammered` = `DropLoot` → 生成 `collapse_small`（材质 wood）→ `Remove`（[L348-L356](../../../raw/current/scripts/prefabs/fence.lua#L348-L356)）。每次锤击播 hit 动画（[onworked](../../../raw/current/scripts/prefabs/fence.lua#L358-L361)）。
- 回收＝锤拆掉原料（桩 `twigs`、门 `boards`×2＋`rope`），无 repairable 通道：栅栏不可修复。
- 可燃，且烧毁＝移除：`MakeMediumBurnable`（无 structure 参数）＋`MakeMediumPropagator`、`flammability=.5`、`nocharring=true`（[L727-L730](../../../raw/current/scripts/prefabs/fence.lua#L727-L730)）。两条火相关链路分列：**火伤**——`fire_damage_scale=0`，火不结算血伤；**烧毁**——helper 挂默认回调 `DefaultBurntFn`（[standardcomponents.lua L166-L187](../../../raw/current/scripts/standardcomponents.lua#L166-L187)），燃尽经 `burnable` 的 `onburnt` 回调**直接 `Remove` 实体**（[burnable.lua L297-L299](../../../raw/current/scripts/components/burnable.lua#L297-L299)），无烧毁替换态；灰烬只在 `not Map:IsOceanAtPoint` 落点生成、实体移除在该条件之外（[DefaultBurntFn L18-L44](../../../raw/current/scripts/standardcomponents.lua#L18-L44)）——水上烧毁不保证灰烬。Gorge 模式分支不装 workable/combat/health/burnable（[L697-L733](../../../raw/current/scripts/prefabs/fence.lua#L697-L733)）。
- 作祟：非 quagmire 模式的木栅栏族与电栅栏都调用 `MakeHauntableWork(inst)`。它设小冷却，注册返回 false 的 `_hauntempty`，**作祟不推进拆除**（[standardcomponents.lua L1060-L1108](../../../raw/current/scripts/standardcomponents.lua#L1060-L1108)）。

### 物品态组件

- stackable 20（`STACK_SIZE_MEDITEM`）、inventoryitem、inspectable、deployable；SmallBurnable（`MED_BURNTIME`）＋SmallPropagator＋fuel `SMALL_FUEL`；作祟 `MakeHauntableLaunch` 弹飞（[L866-L882](../../../raw/current/scripts/prefabs/fence.lua#L866-L882)）。`fence_electric_item` 只有 stackable/inventoryitem/inspectable/deployable＋hauntable（`MakeHauntableLaunch` 弹飞，[L265-L275](../../../raw/current/scripts/prefabs/fence_electric.lua#L265-L275)）。
- `wallbuilder`/`fencebuilder`/`gatebuilder` 标签只决定 DEPLOY 动作的显示文案分支（[actions.lua L1649-L1651](../../../raw/current/scripts/actions.lua#L1649-L1651)），不参与部署校验。

## 朝向对齐与旋转

- 旋转枚举：8 向（45°一档），偶数枚举＝窄墙 bank、奇数＝宽墙 bank，`SetOrientation` 切换（[L21-L36](../../../raw/current/scripts/prefabs/fence.lua#L21-L36)、[L164-L195](../../../raw/current/scripts/prefabs/fence.lua#L164-L195)）。
- `FixUpFenceOrientation`：半径 1.5 找 `wall` 标签邻居；优先取平行（同轴）的 fence/gate 邻居对齐旋转，被背面放置时转 180°；门按邻居位置算 `swingright`；找不到 fence/gate 才用第一个邻居（含普通墙）（[L239-L308](../../../raw/current/scripts/prefabs/fence.lua#L239-L308)）。
- 旋转工具：本族 `fence`、`fence_gate`、`quagmire_park_gate`、`fence_junk` 由 `MakeWall` 挂 `rotatableobject`，合格时右键调用目标的 `SetOrientation` 转动 45°，并播放 `fence_rotator_fx`。通用门禁见 [[reference/prefabs/fence_rotator#旋转与耐久]]。例如本族之外，木椅也有 `rotatableobject`，被占坐时会失去 `cansit`，此时右键候选被挡住。[围栏标签](../../../raw/current/scripts/prefabs/fence.lua#L622)、[转向与效果](../../../raw/current/scripts/components/fencerotator.lua#L10-L19)、[动作门禁](../../../raw/current/scripts/componentactions.lua#L2327-L2333)、[椅子标签](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L270-L279)、[木椅工厂调用](../../../raw/current/scripts/prefabs/furniture_chairs.lua#L352)、[占用标签更新](../../../raw/current/scripts/components/sittable.lua#L1-L7)
- 存档：`rot` 存 0-7 枚举，船上传送带 `boatrotation` 单独存（[onsave](../../../raw/current/scripts/prefabs/fence.lua#L487-L503)）；读档 `onload` 恢复朝向/门态/开锁态/变体（[L505-L540](../../../raw/current/scripts/prefabs/fence.lua#L505-L540)），`OnLoadPostPass` 处理船上旋转的新旧两种格式（[L542-L575](../../../raw/current/scripts/prefabs/fence.lua#L542-L575)）。

## 门的开合与锁定

- `activatable`（standingaction）触发 `ToggleDoor`：开关 `fence_gate` 本体并**同步对门**（`FindPairedDoor` 按 1.2/1.6 距离＋朝向匹配找另一扇），开＝`clearobstacle`（关物理＋寻路），关＝`makeobstacle`（[L402-L451](../../../raw/current/scripts/prefabs/fence.lua#L402-L451)、[FindPairedDoor](../../../raw/current/scripts/prefabs/fence.lua#L127-L151)）；动作文案 OPEN/CLOSE 由 `GetActivateVerb` 给出（[L453-L455](../../../raw/current/scripts/prefabs/fence.lua#L453-L455)）。
- 窄门偏移：`RefreshDoorOffset` 检测附近**非 alignwall** 的墙（如 `brokenwall_*`）决定门扇视觉偏移（[L197-L237](../../../raw/current/scripts/prefabs/fence.lua#L197-L237)、[FINDWALL_CANT_TAGS](../../../raw/current/scripts/prefabs/fence.lua#L17-L19)）；客户端开关门靠 `doorstatedirty` 调整排序偏移（[L74-L89](../../../raw/current/scripts/prefabs/fence.lua#L74-L89)）。
- 锁（仅 `quagmire_park_gate`）：`klaussacklock`＋`_isunlocked` net_bool；用 `gate_key`（klaussackkey）开锁，钥匙类型不符报 `QUAGMIRE_WRONGKEY`，解锁同步对门（[L465-L483](../../../raw/current/scripts/prefabs/fence.lua#L465-L483)）；锁定时显示名换 `QUAGMIRE_PARK_GATE_LOCKED`＝"锁住的铁门"（[displaynamefn](../../../raw/current/scripts/prefabs/fence.lua#L457-L459)、[po L350835-L350837](../../../raw/current/scripts/languages/chinese_s.po#L350835-L350837)）。组件口径归 [[reference/components/klaussacklock]]／[[reference/components/klaussackkey]]。

## 电栅栏与电场

### fence_electric：连接与触电反击

- 连接入口是玩家动作而非自动配对：左键无 `fully_electrically_linked` 标签的电栅栏 → `STARTELECTRICLINK`（切换 linking 状态）；右键已连接（`is_electrically_linked`）→ `ENDELECTRICLINK` 全断（[componentactions.lua L376-L384](../../../raw/current/scripts/componentactions.lua#L376-L384)、[fn](../../../raw/current/scripts/actions.lua#L6616-L6636)）。SG `linking_loop` 里 `FindAndLinkConnector` 在 10 格内找同标签对象并 `ConnectTo`（[SGfence_electric.lua L57-L93](../../../raw/current/scripts/stategraphs/SGfence_electric.lua#L57-L93)）；候选还须**对端处于 linking 状态**（点开一端时还需符合条件的另一端才成链；读档重建走 `on_load` 旁路）、对端未满 2 条（`fully_electrically_linked` 进 CANT 表）、未重复且双方不在平台（[IsLinking/CanLinkTo L25-L37](../../../raw/current/scripts/components/electricconnector.lua#L25-L37)、[候选过滤与 FindAndLinkConnector L52-L61](../../../raw/current/scripts/components/electricconnector.lua#L52-L61)、[ConnectTo 前置 L63-L65](../../../raw/current/scripts/components/electricconnector.lua#L63-L65)、[满链打标 L96-L97](../../../raw/current/scripts/components/electricconnector.lua#L96-L97)）；连接协议（双方登记、存读重建）归 [[reference/components/electricconnector]]。
- 普通搜寻和读档重建均要求双方不在平台上。`on_load` 只跳过对端 linking 检查。直接调 `ConnectTo` 只检查本端容量，模组要先做平台等资格判断。旧版电场上的[船只待办注释](../../../raw/archive/build-27075228/scripts/prefabs/fence_electric_field.lua#L292)已撤，平台限制仍见 [CanLinkTo](../../../raw/current/scripts/components/electricconnector.lua#L33-L37)、[建立与登记](../../../raw/current/scripts/components/electricconnector.lua#L63-L82)、[读档重建](../../../raw/current/scripts/components/electricconnector.lua#L132-L141)。
- 受击结算（`attacked` 事件 → [OnHit](../../../raw/current/scripts/prefabs/fence_electric.lua#L69-L90)，combat 的 `onhitfn` 被注释弃用，[L194-L196](../../../raw/current/scripts/prefabs/fence_electric.lua#L194-L196)）。两段判定**独立执行、不互斥**：
  - 早退：缺事件数据、缺 attacker 或**有明确** `damage<=0` 时直接返回，两段都不走（`damage` 字段缺省不早退，[L69-L72](../../../raw/current/scripts/prefabs/fence_electric.lua#L69-L72)）。
  - 拆除段 `workable:WorkedBy`：未连接 ∨ 攻击者免疫或不可被电（`attacker_electric_immune`＝`IsEntityElectricImmune`（无 `electricdamageimmune` 标签且背包不绝缘才为假，[IsEntityElectricImmune](../../../raw/current/scripts/componentutil.lua#L22-L24)）∨ 非 `CanEntityBeElectrocuted`（[componentutil.lua L997-L1001](../../../raw/current/scripts/componentutil.lua#L997-L1001)，两段共用的路由旗标，[L76](../../../raw/current/scripts/prefabs/fence_electric.lua#L76)）∨ `epic` ∨ 刺激为 `electric`（[L79-L81](../../../raw/current/scripts/prefabs/fence_electric.lua#L79-L81)）——远程武器与 `soul` 刺激**不在拆除条件里**，epic/免疫时远程攻击仍拆。
  - 触电段：服务器向攻击者 `PushEventImmediate("electrocute")`（0.4 秒、不引燃），条件＝攻击者存活 ∧ 非免疫 ∧ 已连接 ∧ 刺激非 `electric`/`soul` ∧ 非远程武器，**无 epic 判定**（[L84-L89](../../../raw/current/scripts/prefabs/fence_electric.lua#L84-L89)）；事件是否进入电击状态由目标 SG 的 `electrocute` 处理器决定（通用门禁见[电场实体](#fenceelectricfield电场实体)）。
  - 组合真值（"只电"均以目标 SG 放行为前提）：已连接＋**活着、非 epic、非电/魂刺激**的可电击普通近战 → **只电不拆**；已连接＋免疫或不可被电的远程 → **只拆不电**（路由旗标走拆除段，远程只关触电）；已连接＋`epic`＋`soul` 刺激 → **只拆不电**（epic 走拆除段，soul 关触电）；已连接＋活的可电击 `epic`＋普通近战 → **既拆又电**；未连接/免疫/不可被电/`electric` 刺激 → 只拆不电；已连接＋远程武器且非 epic、可电击、`stimuli ~= "electric"` → 两段都不执行（无效果；若刺激为 `electric`，同样的存活可电击非 epic 远程攻击者仍走拆除段，只拆不电）。
- 锤拆：3 次锤后 `OnHammered` = 掉落 → `Disconnect`（断全部连接并移除电场）→ `collapse_small`（材质 metal）→ `Remove`（[L54-L63](../../../raw/current/scripts/prefabs/fence_electric.lua#L54-L63)）；组件移除钩子同样触发 Disconnect（[electricconnector.lua L147-L148](../../../raw/current/scripts/components/electricconnector.lua#L147-L148)）。受击时 SG 进 `hit` 状态（[OnWorked](../../../raw/current/scripts/prefabs/fence_electric.lua#L65-L67)）。
- 血量/作祟口径与木栅栏相同（absorb 1、`MakeHauntableWork`）；连接时灯与电流符号显示由 `onlinkedfn`/`onunlinkedfn` 控制（[L92-L104](../../../raw/current/scripts/prefabs/fence_electric.lua#L92-L104)）。

### fence_electric_field：电场实体

- 生成：`ConnectTo` 在两桩中点生成、`SetBeam` 设置长度与角度（上限 15，net_byte 编码同步）（[ConnectTo](../../../raw/current/scripts/components/electricconnector.lua#L63-L82)、[SetBeam](../../../raw/current/scripts/prefabs/fence_electric_field.lua#L293-L301)）；`persists=false` 不存档，读档由 electricconnector 的 `LoadPostPass` 重建（[electricconnector.lua L118-L137](../../../raw/current/scripts/components/electricconnector.lua#L118-L141)）。
- 判定：碰撞组与 mask 在 [SetUpPhysics L303-L316](../../../raw/current/scripts/prefabs/fence_electric_field.lua#L303-L316)（`COLLISION.GROUND` 组 L306、mask 含障碍/角色/飞行/巨兽 L307-L313）；服务端 `RefreshSegs` 按梁建三角网格物理并挂碰撞回调（[L265-L267](../../../raw/current/scripts/prefabs/fence_electric_field.lua#L265-L267)、[BuildFenceMesh](../../../raw/current/scripts/prefabs/fence_electric_field.lua#L209-L231)）。原版注明 `SetCollides(false)` 下仍会回调（[注释与入队](../../../raw/current/scripts/prefabs/fence_electric_field.lua#L159-L181)）。
- **碰撞结算。** 主模拟把有效目标加入 `ENTS_TO_SHOCK[inst]`，同一电场同一批只收一次。电场临时注册 `OnPostUpdate`，逐个调用 `DoCollideShock`。目标有效、未进 limbo 且已过该场冷却时，立即推 `electrocute`，载荷含 0.4 秒时长和 `noburn=true`。不同电场独立排队，目标上不再创建 `do_collide_shock_task`，不能再按目标取消零延时任务。[入队与分派](../../../raw/current/scripts/prefabs/fence_electric_field.lua#L148-L181)、[触电与冷却](../../../raw/current/scripts/prefabs/fence_electric_field.lua#L124-L146)、[主模拟安装](../../../raw/current/scripts/prefabs/fence_electric_field.lua#L369-L384)
- **组件冲突。** 仅当场上没有 `updatelooper` 才添加组件并注册回调。模组预装会让队列缺少结算入口。处理后原版清队列并移除整个组件，附加任务也会受影响。移除场时还须保留 `OnRemoveEntity` 清队列。[注册与移除](../../../raw/current/scripts/prefabs/fence_electric_field.lua#L149-L181)、[清队列](../../../raw/current/scripts/prefabs/fence_electric_field.lua#L340-L342)、[调度](../../../raw/current/scripts/components/updatelooper.lua#L157-L172)
- 电场自身不结算伤害：目标侧由其 SG 的 `electrocute` 事件处理器进入电击状态——通用门禁在 `CommonHandlers.OnElectrocute`→`try_electrocute_onevent`（背包绝缘／`noelectrocute`／死亡／`nointerrupt` 等，[try_electrocute_onevent](../../../raw/current/scripts/stategraphs/commonstates.lua#L327-L336)）；玩家的 `electrocute` 状态只眩晕、播放电击 FX，不扣血（[SGwilson.lua L2631](../../../raw/current/scripts/stategraphs/SGwilson.lua#L2631)、[L3411-L3481](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3411-L3481)），带电武器的湿身伤害倍率在 combat 结算层（[[reference/prefabs/starfish-trap]] 的恒湿标记说明口径），不在这条推送链上。
- 电场发出事件就记冷却，即使状态图未放行。冷却按目标分档，先查 character 再查 epic：DEFAULT 1 秒／CHARACTER 2 秒／EPIC 3 秒，另加目标 `_electrocute_resist`（[SHOCK_COOLDOWNS](../../../raw/current/scripts/prefabs/fence_electric_field.lua#L94-L99)、[GetShockCooldown](../../../raw/current/scripts/prefabs/fence_electric_field.lua#L113-L119)）。
- 恐慌联动：被电且 SG 有 `electrocute` 标签的生物，若 Brain 装有 AvoidElectricFence 行为且来源场改变才触发——机制门禁是该行为构造器设置的 `_has_electric_fence_panic_trigger`（[avoidelectricfence.lua L10](../../../raw/current/scripts/behaviours/avoidelectricfence.lua#L7-L14)、[braincommon.lua L109-L110](../../../raw/current/scripts/brains/braincommon.lua#L109-L111)），helper `BrainCommon.ElectricFencePanicTrigger` 与手写 `WhileNode+AvoidElectricFence` 等价；触发时以场实体为载荷推 `shocked_by_new_field`，记 `panic_electric_field`，2 秒后遗忘（`ELECTRIC_FIELD_MOB_PANICTIME`，[L134-L141](../../../raw/current/scripts/prefabs/fence_electric_field.lua#L134-L141)）。消费者如鼹鼠（[molebrain.lua L94](../../../raw/current/scripts/brains/molebrain.lua#L94)）、猪人/兔人（手写，[pigbrain.lua L400-L402](../../../raw/current/scripts/brains/pigbrain.lua#L400-L402)、[bunnymanbrain.lua L173-L175](../../../raw/current/scripts/brains/bunnymanbrain.lua#L173-L175)），兔、蜘蛛、牛、猎犬、发条等 Brain 亦接（`brains/` 内 `ElectricFencePanicTrigger`/`AvoidElectricFence` 消费者）。
- 表现：梁按 2.15 单位分段、随机帧错开，休眠时清理分段并停循环音、恢复碰撞（[ClearSegs](../../../raw/current/scripts/prefabs/fence_electric_field.lua#L70-L86)）；唤醒重建并每秒强制物理步进（[L323-L338](../../../raw/current/scripts/prefabs/fence_electric_field.lua#L323-L338)）。分段 FX 是非联网本地实体，挂在 field 名下。
- 免疫：栅栏/墙带 `electricdamageimmune` → `IsEntityElectricImmune` 为真（[componentutil.lua L22-L24](../../../raw/current/scripts/componentutil.lua#L22-L24)），但注意该免疫不拦 `electrocute` 事件的通用门禁入口（commonstates 注释：玩家免疫仍进状态）；`noauradamage` 由 [[reference/components/aura]] 的排除表消费（[aura.lua L9](../../../raw/current/scripts/components/aura.lua#L9)）。

## 垃圾栅栏变体

- 工厂注入：`num_builds=3`（生成随机 `fence_junk_build1~3`，存档保留）、标签 `junk_fence`、共享掉落表 `fence_junk`（`wagpunk_bits` 25%＋`twigs` 100%）、专属回调（[L953-L962](../../../raw/current/scripts/prefabs/fence.lua#L953-L962)、[L11-L15](../../../raw/current/scripts/prefabs/fence.lua#L11-L15)）。
- work 行为替换：拆完时非 `junkmob` 才掉落；`junk` 标签工作者"修 junk"——重置 workleft 3 并回满血，工作倍率 0（拆不动）；`junkmob` 只播打击 FX（[L367-L399](../../../raw/current/scripts/prefabs/fence.lua#L367-L399)）。
- 生成点：Wagstaff 废料场系统 `WagpunkManager` 按预设坐标铺设，跳过海洋与已占用瓦格，用 `SetOrientation` 校准（[wagpunk_manager.lua L296-L316](../../../raw/current/scripts/components/wagpunk_manager.lua#L296-L316)）；`wagpunk_arena_manager` 亦按注册铺设。打击 FX 归 [[reference/prefabs/junk_break_fx]]。

## 配方与名称

| 注册名 | 配方 | 证据 |
|---|---|---|
| `fence_item` | twigs×3＋rope×1，SCIENCE_ONE，产 6 | [recipes.lua L595-L604](../../../raw/current/scripts/recipes.lua#L595-L604) |
| `fence_gate_item` | boards×2＋rope×1，SCIENCE_TWO | 同上 |
| `fence_rotator` | spear×1＋flint×2，SCIENCE_TWO（E 组装备，装备面归 [[reference/components/fencerotator]]） | [L606](../../../raw/current/scripts/recipes.lua#L606) |
| `fence_electric_item` | wagpunk_bits×6＋moonglass×6，TECH.LOST，产 4 | [L604](../../../raw/current/scripts/recipes.lua#L604) |

- `TECH.LOST`＝{MAGIC:10, SCIENCE:10, ANCIENT:10}（[constants.lua L1324](../../../raw/current/scripts/constants.lua#L1324)）：**不能经原型机科技或制作工位解锁**（工位只解锁 nounlock 配方，[builder.lua L276-L281](../../../raw/current/scripts/components/builder.lua#L276-L281)），但脚本侧有蓝图解锁链：非 nounlock、无 builder_tag、非 TECH.NONE 的配方逐个生成 `<配方>_blueprint`（[CanBlueprintSpecificRecipe](../../../raw/current/scripts/prefabs/blueprint.lua#L62-L74)、[注册循环 L240-L244](../../../raw/current/scripts/prefabs/blueprint.lua#L240-L244)；『等级 ≥10 排除』只在随机蓝图判定里，[L51-L53](../../../raw/current/scripts/prefabs/blueprint.lua#L51-L53)）。`fence_electric_item` 的蓝图生成点＝废料堆翻找：翻得偷窃物时累计 `fence_scavenge_count`，达 10 次（`RUMMAGE_COUNT_FOR_FENCE_BLUEPRINT`，[tuning.lua L8862](../../../raw/current/scripts/tuning.lua#L8862)）或 Daywalker 被击败即弹出 `fence_electric_item_blueprint`（[junk_pile_big.lua L348-L357](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L348-L357)、[SpawnBlueprintLoot L39-L47](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L39-L47)、[L28](../../../raw/current/scripts/prefabs/junk_pile_big.lua#L28)）；蓝图经 TEACH→`teacher:Teach`→`builder:UnlockRecipe` 入栏（[actions.lua L3261-L3267](../../../raw/current/scripts/actions.lua#L3261-L3267)、[teacher.lua L14-L25](../../../raw/current/scripts/components/teacher.lua#L14-L25)）。`wall_dreadstone_item` 的蓝图生成点＝击败 Daywalker 的掉落：共享掉落表 `"daywalker"` 含 `{ "wall_dreadstone_item_blueprint", 1 }` 恒掉（[daywalker.lua L41](../../../raw/current/scripts/prefabs/daywalker.lua#L41)、[L1100-L1102](../../../raw/current/scripts/prefabs/daywalker.lua#L1100-L1102)、[prefabs 声明 L21](../../../raw/current/scripts/prefabs/daywalker.lua#L21)）。
- 名称（[chinese_s.po](../../../raw/current/scripts/languages/chinese_s.po#L345440-L345481)）：`fence`/`fence_item`＝木栅栏、`fence_gate`/`fence_gate_item`＝木门、`fence_electric`/`fence_electric_item`＝麻刺节点、`fence_electric_field`＝麻刺、`fence_junk`＝垃圾栅栏、`quagmire_park_gate`＝铁门。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：deployable | 物品端 `DEPLOYMODE.WALL`＋ondeploy | 全部物品态 | [[reference/components/deployable]]；[L872-L874](../../../raw/current/scripts/prefabs/fence.lua#L872-L874) |
| 组件：workable/combat/health | HAMMER 3 次；onhitfn 推进 work；health absorb 1 | 桩/门/垃圾（非 quagmire 模式）；电栅栏改走 attacked 事件 | [[reference/components/workable]]、[[reference/components/combat]]、[[reference/components/health]]；[L697-L733](../../../raw/current/scripts/prefabs/fence.lua#L697-L733) |
| 组件：burnable/propagator/fuel | 桩/门/物品可燃可作燃料；电栅栏全族无 | 木栅栏族＋物品态 | [[reference/components/burnable]]、[[reference/components/fuel]]；[L727-L730](../../../raw/current/scripts/prefabs/fence.lua#L727-L730)、[L876-L882](../../../raw/current/scripts/prefabs/fence.lua#L876-L882) |
| 组件：activatable | 门开合动作入口 | 仅 isdoor | [[reference/components/activatable]]；[L735-L738](../../../raw/current/scripts/prefabs/fence.lua#L735-L738) |
| 组件：klaussacklock | `gate_key` 开锁 | 仅 quagmire_park_gate | [[reference/components/klaussacklock]]；[L740-L744](../../../raw/current/scripts/prefabs/fence.lua#L740-L744) |
| 组件：electricconnector | 两两连接生成电场 | 仅 fence_electric；协议归组件页 | [[reference/components/electricconnector]]；[L179-L184](../../../raw/current/scripts/prefabs/fence_electric.lua#L179-L184) |
| 组件：hauntable | 部署态 `MakeHauntableWork` 安装空效果回调，物品 `MakeHauntableLaunch` 弹飞 | 木栅栏族的部署态在 quagmire 模式跳过 | [[reference/components/hauntable]]；[standardcomponents.lua L1060-L1108](../../../raw/current/scripts/standardcomponents.lua#L1060-L1108) |
| 组件：stackable / inventoryitem | 物品态堆叠 20 | 全部物品态 | [[reference/components/stackable]]；[L866-L867](../../../raw/current/scripts/prefabs/fence.lua#L866-L867) |
| 同步：net_bool | `_isopen`/`_isswingright`（门）、`_isunlocked`（锁）、`_ispathfinding`（寻路墙） | 门/锁为门族专属 | [L634-L657](../../../raw/current/scripts/prefabs/fence.lua#L634-L657) |
| 同步：net_byte | field 的 `len`/`rot`，事件 `beamdirty` | 仅 fence_electric_field | [L362-L363](../../../raw/current/scripts/prefabs/fence_electric_field.lua#L362-L363) |
| SG：SGfence_electric | idle/hit/place/linking/disconnect 状态 | 仅 fence_electric（`SetStateGraph`） | [SGfence_electric.lua](../../../raw/current/scripts/stategraphs/SGfence_electric.lua#L3-L12) |
| API／数据：TUNING | `ELECTRIC_FENCE_MAX_LINKS`=2／`MAX_DIST`=10／`ELECTROCUTE_SHORT_DURATION`=0.4／`ELECTRIC_FIELD_MOB_PANICTIME`=2 | 电栅栏族 | [tuning.lua L8849-L8860](../../../raw/current/scripts/tuning.lua#L8849-L8860)、[L8690](../../../raw/current/scripts/tuning.lua#L8690) |
| 关联 Prefab：collapse_small | 锤拆 FX（wood／metal 材质） | 全族拆除时 | [L348-L356](../../../raw/current/scripts/prefabs/fence.lua#L348-L356)、[L58-L60](../../../raw/current/scripts/prefabs/fence_electric.lua#L58-L60) |
| 关联 Prefab：fence_gate_anim / quagmire_park_gate_anim | 门的表现子实体，主模拟生成并挂父 | 仅门族 | 主归属 [[reference/prefabs/fence_gate_anim]]；[L680-L682](../../../raw/current/scripts/prefabs/fence.lua#L680-L682) |
| 关联 Prefab：fence_rotator_fx | 旋转工具的打击 FX | fencerotator 使用时 | [[reference/components/fencerotator]]；[fencerotator.lua L10-L19](../../../raw/current/scripts/components/fencerotator.lua#L10-L19) |
| 关联 Prefab：electrocute / electrocute_fx | `electrocute` 事件的表现与状态结算归宿主 SG | 电击链目标端 | [[reference/prefabs/electrocute_fx]]；[DoCollideShock](../../../raw/current/scripts/prefabs/fence_electric_field.lua#L124-L146) |
| 资源：fence / fence_gate / fence_electric 等 anim zip | 工厂按 `anims` 表声明，宽窄两套 bank | 声明与使用一致（[MakeWall 资产](../../../raw/current/scripts/prefabs/fence.lua#L586-L600)） | [注册声明](../../../raw/current/scripts/prefabs/fence.lua#L941-L962) |

## 典型接入

### 修改栅栏锤拆掉落

- 前提与选择：`modmain.lua` 服务端；沿用 `AddPrefabPostInit`，在组件装配后改 lootdropper，端守卫沿用既有页例（[[reference/components/electricconnector]] 典型接入）。
- 生效与撤销：影响**之后创建或读档重建**的 `fence`——木栅栏未命中通用 FX 表，载入经 [常规生成分支](../../../raw/current/scripts/mainfunctions.lua#L435-L436) 触发当前 PrefabPostInit 再应用存档数据（[SpawnPrefabFromSim 的 PostInit](../../../raw/current/scripts/mainfunctions.lua#L394-L407)、[SpawnSaveRecord](../../../raw/current/scripts/mainfunctions.lua#L464-L475)），旧存档木栅栏被重建后锤拆即按新表掉落；本会话已在内存的既有实例不受影响；撤销＝移除代码后，之后创建/重建的实体回原掉落，内存中的不受影响。
- 原版依据：桩掉落由 `MakeWall` 的 `SetLoot` 设定（[L690-L695](../../../raw/current/scripts/prefabs/fence.lua#L690-L695)），`onhammered` 调 `DropLoot`（[DropLoot](../../../raw/current/scripts/prefabs/fence.lua#L348-L349)）。

```lua
-- modmain.lua：服务端把木栅栏的锤拆掉落改成两根树枝
AddPrefabPostInit("fence", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    inst.components.lootdropper:SetLoot({ "twigs", "twigs" })
end)
```

- 调整与验证：`SetLoot` 覆盖整表（桩原表只有 `twigs` 一项）；门与垃圾栅栏要分别 postinit（门是静态表 `DOOR_LOOT`、垃圾栅栏走 `SetChanceLootTable`）。示例为语法完整片段，数值未实测。

## 常见陷阱与限制

- **作祟不拆栅栏**：`MakeHauntableWork(inst)` 的回调恒返回 false。物品态走 `MakeHauntableLaunch(inst)`，固定小速度弹飞，返回 true。两个入口都不再读取自定义冷却等尾参（[standardcomponents.lua L1060-L1108](../../../raw/current/scripts/standardcomponents.lua#L1060-L1108)）。
- **攻击"打不死"但能"拆掉"，烧毁却能移除**：四种终态分列——常规武器命中＝吸收拦血＋combat `onhitfn` 推进 workable（[combat.lua L715-L720](../../../raw/current/scripts/components/combat.lua#L715-L720)）；HAMMER＝工作进度拆除；绕过吸收的直伤（`ignore_absorb`）可致死触发 `death`→`onhammered`；烧毁＝`DefaultBurntFn` 直接 Remove（见[受击、血量与破坏回收](#受击血量与破坏回收)可燃条）。写"血量 1"既不能推出"一刀摧毁"，也不能推出"火只伤血不拆栅栏"。
- **门禁两层**：部署校验（同单位格禁 `wall` 实体；玩家占格仅视觉地面外沿分支检查）与 `STARTELECTRICLINK` 的标签门禁是两层；`fully_electrically_linked` 后左键不再出现动作，但右键 Disconnect 仍可用（[componentactions.lua L376-L384](../../../raw/current/scripts/componentactions.lua#L376-L384)）。
- **电栅栏的 `fence` 标签无实际效果**：源码注释自认"doesn't actually do anything yet"（[L135-L139](../../../raw/current/scripts/prefabs/fence_electric.lua#L135-L139)）。该标签在雷击引燃筛选表 `LIGHTNING_BURNING_ONEOF_TAGS` 里（[componentutil.lua L1053](../../../raw/current/scripts/componentutil.lua#L1053)、[Ignite 分支 L1080-L1081](../../../raw/current/scripts/componentutil.lua#L1080-L1081)），但原版 `fence_electric` 无 burnable 组件，引燃分支不产生实际效果；朝向对齐查找按 `neighbor.prefab == "fence"` 精确匹配，电栅栏不会作为对齐参照，仅 `wall` 标签参与占位。
- **TECH.LOST 配方靠蓝图学、不靠原型机**：原型机/工位都点不出来（工位仅限 nounlock，[builder.lua L276-L281](../../../raw/current/scripts/components/builder.lua#L276-L281)）；`fence_electric_item` 蓝图出自废料堆翻找 10 次或 Daywalker 被击败（见[配方与名称](#配方与名称)），拿到蓝图走 TEACH 教学（[teacher.lua L14-L25](../../../raw/current/scripts/components/teacher.lua#L14-L25)）。
- **负面断言范围**：本页"无静态布局生成点"的检索范围是 `raw/current/scripts/map/` 全目录与注册清单（2026-11-12）；依赖表声明（如 walls.lua 的 `prefabs` 数组）不构成生成证据。
- **电场是玩法实体不是装饰**：移除/断电要用 `Disconnect` 或锤拆走 `OnHammered`；只 Remove field 实体会留脏登记（[[reference/components/electricconnector]] 陷阱节）。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。木栅栏图鉴字段受生成条件限制。电场按场排队，各自记冷却，预挂更新组件会干扰结算。船上建联仍受限。仅静态核对，未实机测试。
- 源码审阅：2026-11-12，Steam buildid 26474873。覆盖 fence.lua 全文（三工厂＋placer 与 10 注册）、fence_electric.lua 全文（3 注册）、fence_electric_field.lua 全文（1 注册）；消费端核验：deployable/map 的 WALL 部署校验、actions/componentactions 的三个动作、electricconnector 与 SGfence_electric 全文、componentutil 的免疫/可电击判定、braincommon 恐慌节点、wagpunk_manager 的垃圾栅栏铺设、recipes/tuning/constants 数值、po 名称键。未覆盖：Wagstaff 竞技场完整状态机（[[reference/components/wagpunk_manager]]）、各 Brain 的恐慌节点逐一安装位置（只验证 braincommon/avoidelectricfence 与消费者存在）、皮肤变体的资源细节。蓝图解锁链核验新增 sources：prefabs/blueprint.lua、prefabs/junk_pile_big.lua、components/teacher.lua、behaviours/avoidelectricfence.lua、components/builder.lua、map/layouts.lua 及 Brain 消费者样例（mole/pig/bunnyman）；`wall_dreadstone_item` 蓝图生成点＝Daywalker 掉落（daywalker.lua L21/L41/L1100-L1102，prefabs/daywalker.lua 已入 sources）。
- 皮肤增补：2026-11-29，Steam buildid 26797476。逐名核对 52 个注册的类型、宿主列表、库存链接和简中名，核对套件部署／预览和门叶应用／清除。尚未核验动画资源内容、实际渲染和凭据结算。
- 游戏运行：未运行。
- 结构检查：交稿前自检源码锚点首尾、注册清单与索引草案（见交付回报）。
- 选档说明：`size_class: complex`——栅栏/门/电栅栏/电场/垃圾变体五套形态与朝向、连接、触电三条协作链需整体保留，不宜拆页分摊（超 standard 预算按规则升档）。
返回 [[index/reference/prefabs/living-supplies-index|生活用品与建材]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
