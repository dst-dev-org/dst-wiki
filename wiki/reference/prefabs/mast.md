---
title: "桅杆（mast 族，含破损桅 mast_broken）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "普通桅、飞翼风帆、龙翼桅各有套装和部署预览。部署后经 mast 组件向 boatphysics 登记帆力和速度上限，收放帆按进度结算。飞翼风帆反向起帆，龙翼桅与普通桅同数值。查普通桅与飞翼风帆皮肤、残骸船的破损桅、桅杆指针 rudder 及灯／避雷针挂载协议。"
aliases: ["mast", "mast_item", "mast_item_placer", "mast_malbatross", "mast_malbatross_item", "mast_malbatross_item_placer", "mast_yotd", "mast_yotd_item", "mast_yotd_item_placer", "mast_broken", "rudder", "桅杆", "桅杆套装", "飞翼风帆", "龙翼桅杆", "船帆", "帆", "桅杆指针", "mast_crabking", "mast_crabking_alt", "mast_crabking_alt_item", "mast_crabking_item", "mast_nautical", "mast_nautical_item", "mast_pirate", "mast_pirate_item", "mast_rose", "mast_rose_alt", "mast_rose_alt_item", "mast_rose_item", "mast_shadow", "mast_shadow_item", "mast_malbatross_tesla", "mast_malbatross_tesla_item", "mast_malbatross_wagstaff", "mast_malbatross_wagstaff_item"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/mast.lua", "prefabs/mast_broken.lua", "components/mast.lua", "components/boatphysics.lua", "components/deployable.lua", "components/map.lua", "components/upgradeable.lua", "components/upgrader.lua", "components/lootdropper.lua", "prefabs/player_common.lua", "componentactions.lua", "actions.lua", "constants.lua", "tuning.lua", "recipes.lua", "prefabs/rudder.lua", "map/layouts.lua", "stategraphs/SGwilson.lua", "languages/chinese_s.po", "recipe.lua", "prefabs/staff_common.lua", "prefabutil.lua", "components/inventoryitem_replica.lua", "components/playercontroller.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "skins_defs_data.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 桅杆（mast 族，含破损桅 mast_broken）

## 快速判断

- 职责与适用：普通桅、飞翼风帆、龙翼桅各有本体、套装和部署预览，同页收录破损桅与桅杆指针 `rudder`。部署后由 mast 组件向 boatphysics 提供帆力与速度上限。组件接口与帆力数学见 [[reference/components/mast]]，注册与部署见下文。[桅杆族](../../../raw/current/scripts/prefabs/mast.lua#L613-L623)、[破损桅](../../../raw/current/scripts/prefabs/mast_broken.lua#L133)、[桅杆指针](../../../raw/current/scripts/prefabs/rudder.lua#L61)
- 优先使用：调帆力／速度上限直接改组件字段（见下方典型接入）；查沉没表现走 [[reference/prefabs/boat_mast_sink_fx]]；给桅杆装灯或避雷针见 [[reference/prefabs/mast-upgrades]]，接入协议主章节在本页[挂载件接入](#挂载件接入协议共享主章节)。
- 重要副作用：部署套件即生成桅杆并经 mast 组件在下一帧绑定所在船（登记 `boatphysics:AddMast`、摘 `rotatableobject` 标签）；烧毁移除 mast 组件与挂载件；锤拆时，有本体配方的普通桅、破损桅与飞翼风帆按自身 DeconstructRecipe ×0.5 返料（烧毁后 ×0.25 并另掷 40% 木炭），有挂载件时另按子件配方 ×0.5 追加；整件全量回收路径是拆解杖——可回收的注册仅 mast／mast_broken／mast_malbatross 三条，龙翼桅（mast_yotd）无拆解配方、杖不可回收。[绑定](../../../raw/current/scripts/components/mast.lua#L41-L44)、[onburnt](../../../raw/current/scripts/prefabs/mast.lua#L234-L265)
- 修改边界：全部玩法逻辑在主模拟；三变体共享 `fn_pre`/`fn_pst`，只有动画资源与 malbatross 的帆参数覆写不同；破损桅无 mast 组件、不参与驱动；`rudder_turn_drag`/`max_velocity_mod` 字段本 build 无消费者（见陷阱）。[fn_pre](../../../raw/current/scripts/prefabs/mast.lua#L347-L369)、[fn_pst](../../../raw/current/scripts/prefabs/mast.lua#L371-L402)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `mast` | `fn`：`fn_pre`（Transform/AnimState/Light/SoundEmitter/Network/MiniMap，八面朝向、`structure`/`mast`/`rotatableobject` 标签）→ bank `mast_01`／build `boat_mast2_wip` → `SetPristine` → `fn_pst`（burnable/propagator/hauntable/inspectable＋mast＋lootdropper＋workable＋upgradeable＋事件）→ `sink_fx = "boat_mast_sink_fx"` | 船件 building；自带常驻 Light 实体（初始关闭，灯挂载时启用）；MINIMAP `mast.png`。[fn](../../../raw/current/scripts/prefabs/mast.lua#L404-L432)、[选名](../../../raw/current/scripts/prefabs/mast.lua#L427-L429) |
| `mast_item` | `item_fn`：`item_fn_pre`（`boat_accessory`/`deploykititem` 标签、库存物理、漂浮）→ bank/build `seafarer_mast` → `SetPristine` → `item_fn_pst`（deployable＋burnable＋fuel 等） | 桅杆套装（制作材料形态）；`MakeInventoryFloatable("med", 0.25, 0.83)`（第 4 参为缩放）；`fuel.fuelvalue = TUNING.LARGE_FUEL`（180）。[item_fn_pst](../../../raw/current/scripts/prefabs/mast.lua#L534-L550)、[漂浮](../../../raw/current/scripts/prefabs/mast.lua#L531)、[LARGE_FUEL](../../../raw/current/scripts/tuning.lua#L1687) |
| `mast_malbatross` | `malbatrossfn`：同 `fn_pre`/`fn_pst`，换 bank `mast_malbatross`，主模拟端覆写帆参数 | 飞翼风帆：`sail_force=1.3`、`max_velocity=4`、`SetReveseDeploy(true)`（源码拼写如此；置 `inverted=true`、`furlunits=0`、`is_sail_raised=true`）；`sink_fx="boat_malbatross_mast_sink_fx"`。[覆写](../../../raw/current/scripts/prefabs/mast.lua#L458-L466) |
| `mast_malbatross_item` | `malbatross_item_fn`：同 `item_fn` 换资源后重设 `setondeploy(inst, "mast_malbatross")` | 飞翼风帆套装；配方 `driftwood_log`×3＋`rope`×3＋`malbatross_feathered_weave`×4。[重指部署目标](../../../raw/current/scripts/prefabs/mast.lua#L587)、[配方](../../../raw/current/scripts/recipes.lua#L618) |
| `mast_yotd` | `yotd_fn`：同 `fn_pre`/`fn_pst` 换 build `yotd_boat_mast`，不覆写帆参数 | 龙翼桅杆：数值同 BASIC；`sink_fx="mast_yotd_sink_fx"`。[yotd_fn](../../../raw/current/scripts/prefabs/mast.lua#L471-L497) |
| `mast_yotd_item` | `yotd_item_fn`：同 `item_fn` 换 build，`setondeploy(inst, "mast_yotd")` | 龙翼桅杆套装；供奉配方 `lucky_goldnugget`×1（`TECH.DRAGONOFFERING_THREE`，`nounlock=true`）。[部署目标](../../../raw/current/scripts/prefabs/mast.lua#L608)、[配方](../../../raw/current/scripts/recipes.lua#L1118) |
| `mast_broken` | `prefabs/mast_broken.lua` 单注册：`NOBLOCK`＋`structure`/`mast`/`broken` 标签、`SetPrefabNameOverride("mast")`、生成 `rudder` 子实体、HAMMER×3、`MakeLargeBurnable(...,true)` | 破损桅：无 mast 组件不参与驱动；检视名经 override 显示为"桅杆"，简中 po 无 `STRINGS.NAMES.MAST_BROKEN` 键。[fn](../../../raw/current/scripts/prefabs/mast_broken.lua#L67-L129)、[覆盖名](../../../raw/current/scripts/prefabs/mast_broken.lua#L89) |

本页登记七个玩法对象（三桅三套装及破损桅）、三个部署预览和一个装饰子件。普通套装配方为 `boards`×3、`rope`×3、`silk`×8（`TECH.SEAFARING_ONE`）。简中名为桅杆／桅杆套装／飞翼风帆（套装）／龙翼桅杆（套装）。[普通套装配方](../../../raw/current/scripts/recipes.lua#L617)、[NAMES 区](../../../raw/current/scripts/languages/chinese_s.po#L347945-L348002)

### 三种套装的部署预览

| 注册名 | 套装 → 主模拟部署产物 | 预览 bank／build |
|---|---|---|
| `mast_item_placer` | `mast_item` → `mast` | `mast_01`／`boat_mast2_wip`，[注册](../../../raw/current/scripts/prefabs/mast.lua#L615) |
| `mast_malbatross_item_placer` | `mast_malbatross_item` → `mast_malbatross` | `mast_malbatross`／`boat_mast_malbatross_build`，[注册](../../../raw/current/scripts/prefabs/mast.lua#L619) |
| `mast_yotd_item_placer` | `mast_yotd_item` → `mast_yotd` | `mast_01`／`yotd_boat_mast`，[注册](../../../raw/current/scripts/prefabs/mast.lua#L623) |

三个 `MakePlacer` 均创建本地非联网的 `placer`，循环 `closed` 动画、八面朝向、固定镜头偏角 `0`。进入部署模式后，玩家控制器通过库存副本按物品注册名加 `_placer` 取得预览，并用同一物品的 `CanDeploy` 更新落点预览。执行 DEPLOY 时主模拟重新检查门禁，套装的 `ondeploy` 生成对应桅杆并应用传入的朝向。三个预览随物品部署阶段生成。[MakePlacer](../../../raw/current/scripts/prefabutil.lua#L1-L64)、[副本名称](../../../raw/current/scripts/components/inventoryitem_replica.lua#L347-L369)、[玩家预览](../../../raw/current/scripts/components/playercontroller.lua#L2897-L2930)、[动作](../../../raw/current/scripts/actions.lua#L1608-L1639)、[生成桅杆](../../../raw/current/scripts/prefabs/mast.lua#L500-L518)

### 桅杆与套装皮肤

Steam build 26797476 中，下列 18 项皮肤注册均为 `type = "item"`。普通桅的两列分别挂 `mast` / `mast_item`，飞翼风帆的两列分别挂 `mast_malbatross` / `mast_malbatross_item`。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L8002-L8197) · [宿主表](../../../raw/current/scripts/prefabskins.lua#L1211-L1240) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L404425-L404512)

| 桅杆皮肤 | 套装皮肤 | 简中名 |
|---|---|---|
| `mast_crabking`、`mast_crabking_alt` | `mast_crabking_item`、`mast_crabking_alt_item` | 帝王蟹风帆 |
| `mast_rose`、`mast_rose_alt` | `mast_rose_item`、`mast_rose_alt_item` | 玫瑰风帆 |
| `mast_nautical` | `mast_nautical_item` | 岩石大白鲨风帆 |
| `mast_pirate` | `mast_pirate_item` | 海寨桅杆 |
| `mast_shadow` | `mast_shadow_item` | 血色船帆 |
| `mast_malbatross_tesla` | `mast_malbatross_tesla_item` | 电弧焊接桅杆 |
| `mast_malbatross_wagstaff` | `mast_malbatross_wagstaff_item` | 废铁桅杆 |

- **同名账户键**。帝王蟹、玫瑰两族原版皮肤是 `Timeless`，`_alt` 配对是 `Loyal`。账户表把 `_alt_item` 连到 `_alt`，Lua 套装回调却以共用的原版 build 名设置 `linked_skinname`。预览取动画的皮肤 build，部署把 `linked_skinname` 和 `skin_id` 传给 `SpawnPrefab`，因此 `_alt_item` 此处传入的是没有 `_alt` 的皮肤名。[账户链接](../../../raw/current/scripts/skins_defs_data.lua#L4902-L4910) · [套装回调](../../../raw/current/scripts/prefabskin.lua#L2962-L2979) · [预览](../../../raw/current/scripts/components/playercontroller.lua#L2906-L2918) · [部署](../../../raw/current/scripts/prefabs/mast.lua#L500-L518)
- **飞翼风帆**沿用自身套装的部署目标与反向起帆，皮肤更换 build，两个本体族的换肤初始化均允许主模拟或 placer 执行。[飞翼皮肤](../../../raw/current/scripts/prefabskin.lua#L3023-L3040) · [飞翼工厂](../../../raw/current/scripts/prefabs/mast.lua#L458-L466) · [套装产物](../../../raw/current/scripts/prefabs/mast.lua#L585-L589)

### 桅杆指针（rudder）

`rudder` 是不持久化的联网装饰，使用 `boatpointer_small` bank／`boat_pointer_small` build，初始朝向 90 度，贴背景层播放 `idle`，带 `NOBLOCK`／`DECOR`。完好桅杆由 mast 组件构造时生成它，破损桅由本体工厂单独生成。两路在主模拟建引擎父子关系，并把它加入父桅的 `highlightchildren`。远端客户端复制后也为带 `mast` 标签的父实体登记高亮；删除时从仍能取得的父实体高亮列表摘除。烧毁桅杆时两路均主动删除该子件。[工厂和高亮回调](../../../raw/current/scripts/prefabs/rudder.lua#L6-L61)、[mast 组件生成](../../../raw/current/scripts/components/mast.lua#L39)、[设父与高亮](../../../raw/current/scripts/components/mast.lua#L130-L139)、[破损桅生成](../../../raw/current/scripts/prefabs/mast_broken.lua#L91-L106)、[桅杆烧毁](../../../raw/current/scripts/prefabs/mast.lua#L234-L245)、[破损桅烧毁](../../../raw/current/scripts/prefabs/mast_broken.lua#L42-L49)

“桅杆指针”是效果描述。英文显示名 Rudder 对应独立的 [[reference/prefabs/boat-rotator|转向舵（boat_rotator）]]，其设施动作控制船体旋转。[转向舵名称键](../../../raw/current/scripts/languages/chinese_s.po#L342530-L342532)

## 关联机制导航

### 风帆驱动链（mast 组件 ↔ boatphysics）

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：mast | `fn_pst` `AddComponent("mast")`；构造时挂[桅杆指针](#桅杆指针rudder)，下一帧 `GetCurrentPlatform()` 绑定船 | 三桅杆同链；绑定时同步船朝向并摘 `rotatableobject` | [[reference/components/mast]]；[绑定任务](../../../raw/current/scripts/components/mast.lua#L41-L44) |
| 组件：boatphysics | 绑定即 `boatphysics:AddMast` 登记；OnUpdate 逐桅汇总帆力与速度上限 | 服务端；船 `onremove`/`death` 自动解绑 | [[reference/components/boatphysics]]；[帆力汇总](../../../raw/current/scripts/components/boatphysics.lua#L545-L549) |
| 数值 | `CalcSailForce`＝`sail_force`×(1−`furlunits`/`furlunits_max`)（普通桅展开态）；BASIC 0.6／上限 2.5，MALBATROSS 1.3／4（`TUNING.BOAT.MAST`） | yotd 不覆写＝BASIC | [CalcSailForce](../../../raw/current/scripts/components/mast.lua#L86-L93)、[调参](../../../raw/current/scripts/tuning.lua#L4263-L4277) |
| 多桅叠加 | `GetMaxVelocity` 把各桅上限排序后第 n 台按 ×0.7^(n−1) 计入，再乘船本体 `max_velocity` 与 boatdrag 修正，封顶 `TUNING.BOAT.MAX_ALLOWED_VELOCITY`（10） | 同船可装多桅；锚（boatdrag）会乘速率并按 `sailforcemodifier` 折帆力 | [GetMaxVelocity](../../../raw/current/scripts/components/boatphysics.lua#L344-L386)、[锚修正](../../../raw/current/scripts/components/boatphysics.lua#L408-L414)、[封顶](../../../raw/current/scripts/tuning.lua#L4168) |
| 收／放帆动作 | 船面点击桅杆：`saillowered`→`RAISE_SAIL`→`UnfurlSail`（无人拉绳按 `autounfurlunits` 8/秒自动展开）；`sailraised`→`LOWER_SAIL_BOOST`→SGwilson `furl_boost`→`furl` 态 `AddSailFurler(doer,1)`，拉力仅在该玩家处于 pull 循环动画段时按帧计入（`GetCurrentFurlUnits`），≥95% 判收好 | 玩家侧接线在 SGwilson；furl 态以强度 1 覆写动作回调写入的强度；单人称约 5 秒（组件注释同口径） | [componentactions](../../../raw/current/scripts/componentactions.lua#L599-L613)、[RAISE_SAIL](../../../raw/current/scripts/actions.lua#L4837-L4846)、[LOWER_SAIL_BOOST](../../../raw/current/scripts/actions.lua#L4856-L4866)、[furl 态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L21680-L21693)、[OnUpdate 结算](../../../raw/current/scripts/components/mast.lua#L234-L259) |
| 舵向与急停 | `boatphysics.steering_rotate` 默认为 `false`，此时有玩家使用 [[reference/prefabs/steeringwheel#从动作候选到目标舵向|方向舵]] 也会把舵向传给已登记的帆（`SetRudderDirection` → `FacePoint`）；船 `SetHalting` 与实体休眠会 `CloseAllSails` | 烧毁桅已无 mast 组件，不参与 | [默认值](../../../raw/current/scripts/components/boatphysics.lua#L169)、[舵向分支](../../../raw/current/scripts/components/boatphysics.lua#L622-L629)、[帆的视觉朝向](../../../raw/current/scripts/components/mast.lua#L229-L232)、[SetHalting](../../../raw/current/scripts/components/boatphysics.lua#L655-L676)、[CloseAllSails](../../../raw/current/scripts/components/boatphysics.lua#L678-L687) |
| 关联 Prefab：boat_mast_sink_fx 族 | 组件 `OnRemoveEntity` 按 `sink_fx` 字段与 `boat_death` 选沉没动画，宿主三选一 | 玩家锤拆与快速拆船走 `collapse_small` | [[reference/prefabs/boat_mast_sink_fx]] |

### 部署与拆收

| 环节 | 行为 | 条件与证据 |
|---|---|---|
| 部署门禁 | `mast_item` deployable 用 `DEPLOYMODE.MAST`（常量值 7，与 `CUSTOM` 同值，保留名）→ 无自定义函数时走 `Map:CanDeployMastAtPoint`：点位为有效地形、1.5 单位内无 `mast` 标签实体、部署间距清空、平台半径补偿通行；客户端 replica 同一套判定，`IsDeployable` 另有骑乘／漂浮限制（漂浮中只可部署 `boatbuilder` 件） | [SetDeployMode](../../../raw/current/scripts/prefabs/mast.lua#L535-L538)、[常量](../../../raw/current/scripts/constants.lua#L2214-L2225)、[CanDeployMastAtPoint](../../../raw/current/scripts/components/map.lua#L402-L418)、[间距表](../../../raw/current/scripts/components/map.lua#L38)、[replica](../../../raw/current/scripts/components/inventoryitem_replica.lua#L348-L352)、[IsDeployable](../../../raw/current/scripts/components/deployable.lua#L89-L102) |
| ondeploy | `SpawnPrefab(目标注册名，皮肤)` → 禁碰撞瞬移 → place 动画 → 有朝向则 `SetRotation` 并写 `save_rotation=true`（该字段全 scripts 只写不读）→ 移除物品 | 三套装各指 mast／mast_malbatross／mast_yotd；鼠标有部署预览时，控制器把预览朝向写进部署动作。[setondeploy](../../../raw/current/scripts/prefabs/mast.lua#L500-L518)、[Deploy 调用](../../../raw/current/scripts/components/deployable.lua#L132-L147)、[鼠标部署朝向](../../../raw/current/scripts/components/playercontroller.lua#L5107-L5119) |
| 锤拆 | HAMMER×3 → `on_hammered`：`DropLoot`＝`lootsetup` 的子件半价返料（只按**仍挂载的**灯／避雷针查配方）＋**本体配方返料**（`GenerateLoot` 末尾按本体 prefab 追加，同 ×0.5 向上取整：普通桅返木板 2＋绳 2＋丝 4，飞翼风帆返浮木原木 2＋绳 2＋羽毛帆布 2；龙翼桅无本体条目，缺这部分；破损桅同普通桅数字，见下节）＋`collapse_small`（木材材质）；hammerer 不是绑定船时先 `SetBoat(nil)` 再 Remove；材料回收见拆解杖行，沉没表现归组件回调 | [on_hammered](../../../raw/current/scripts/prefabs/mast.lua#L73-L85)、[lootsetup](../../../raw/current/scripts/prefabs/mast.lua#L277-L288)、[本体返料叠加](../../../raw/current/scripts/components/lootdropper.lua#L242-L250) |
| 拆解杖 | `staff_common` 按 `AllRecipes[target.prefab]`（DeconstructRecipe 条目）掉全量材料后 Remove。可回收注册仅三条：mast／mast_broken→boards 3＋rope 3＋silk 8（recipes.lua#L1640–1641）、mast_malbatross→飞翼套装材料（#L1642）；`mast_yotd` 原版无拆解配方（recipes.lua 字面仅 `mast_yotd_item` 供奉条目），staff 目标过滤要求命中 `AllRecipes`，故杖不接受它为目标；随后向挂载件推 `ondeconstructstructure`（见挂载件接入——宿主无拆解条目就进不了杖的目标过滤，也就没有这次转发）；桅杆本体无 inventoryitem／finiteuses，`ingredient_percent` 取 1 | [destroystructure 与目标过滤](../../../raw/current/scripts/prefabs/staff_common.lua#L637-L642)、[目标谓词](../../../raw/current/scripts/prefabs/staff_common.lua#L766)、[事件转发与移除](../../../raw/current/scripts/prefabs/staff_common.lua#L736-L744)、[三条拆解条目](../../../raw/current/scripts/recipes.lua#L1640-L1642) |
| 烧毁 | `MakeLargeBurnable(...,true)`＋`MakeLargePropagator`＋`ignorefuel`；`onburnt`：先加 `burnt` 标签，再移除 mast 组件（不再出沉没 FX）、删 rudder、熄灯并移除灯／避雷针子件、清 fueled；烧毁后本体留存（`DefaultBurntStructureFn`：`burnt` 标签＋burnt 动画，可再被锤拆） | [fn_pst](../../../raw/current/scripts/prefabs/mast.lua#L372-L375)、[onburnt](../../../raw/current/scripts/prefabs/mast.lua#L234-L265)、[DefaultBurntStructureFn](../../../raw/current/scripts/standardcomponents.lua#L52-L58) |
| 存读 | 未绑船时存 `rotation`＋`is_sail_raised`；读档按 `inverted` 走 `SailFurled`/`SailUnfurled` 复原帆态；burnt 读档重走 `onburnt`；挂载件燃料／充能存读见挂载件接入 | [onsave](../../../raw/current/scripts/prefabs/mast.lua#L290-L308)、[onload](../../../raw/current/scripts/prefabs/mast.lua#L310-L345) |

### 挂载件接入协议（共享主章节）

桅杆侧只认 `upgradeable` 组件这一条口子，具体挂载件见 [[reference/prefabs/mast-upgrades]]：

| 环节 | 行为 | 证据 |
|---|---|---|
| 提供升级位 | `fn_pst` 装 `upgradeable`，`upgradetype = UPGRADETYPES.MAST`（常量 `"mast"`）→ 生 `mast_upgradeable` 标签；玩家侧常驻 `mast_upgradeuser` 标签 | [fn_pst](../../../raw/current/scripts/prefabs/mast.lua#L393-L395)、[标签同步](../../../raw/current/scripts/components/upgradeable.lua#L2-L15)、[UPGRADETYPES](../../../raw/current/scripts/constants.lua#L1968-L1976)、[玩家标签](../../../raw/current/scripts/prefabs/player_common.lua#L2458) |
| 接收升级 | 升级物品（upgrader 组件）对桅杆使用触发 `ACTIONS.UPGRADE` → `Upgradeable:Upgrade`：扣物品、`numupgrades += upgradevalue`、调 `onupgradefn`（mast 的 `OnUpgrade`） | [UPGRADE 动作](../../../raw/current/scripts/actions.lua#L4057-L4070)、[组件动作匹配](../../../raw/current/scripts/componentactions.lua#L1898-L1906)、[Upgrade](../../../raw/current/scripts/components/upgradeable.lua#L75-L93) |
| 分派安装 | `OnUpgrade` 按 `numupgrades`：1→`upgrade_lamp`，2→`upgrade_lightningrod`；先暂存物品的皮肤与 `upgrade_override` 供重生成子件；安装即 `upgradetype = nil`（摘 `mast_upgradeable`，一桅一件） | [OnUpgrade](../../../raw/current/scripts/prefabs/mast.lua#L214-L232) |
| 掉落与拆解 | 锤拆：桅杆 lootdropper 跑 `lootsetup`，按**仍挂载的**子件 DeconstructRecipe ×`HAMMER_LOOT_PERCENT`（0.5）向上取整算子件部分（此时 `GetRecipeLoot` 的 self.inst 是桅杆本体）；烧毁：onburnt 先向子件发 `mast_burnt` 并移除，子件经**自身** lootdropper 按同配方 ×0.5 掉（`GetRecipeLoot` 的 self.inst 换成子件——子件不带 burnt，×0.25 折率不在子件链路生效，只作用于烧毁宿主的本体返料）；拆解杖：宿主有拆解条目（mast／mast_broken／mast_malbatross）收到杖的 `ondeconstructstructure` 后才转发子件，按子件配方**全量**经桅杆 lootdropper 逐件 Spawn（龙蝇灯返幸运金块 3；yotd 桅无本体条目、杖够不着宿主，其挂载件也没有杖路径）；桅杆本体返料见拆收表与陷阱 | [lootsetup](../../../raw/current/scripts/prefabs/mast.lua#L277-L288)、[转发](../../../raw/current/scripts/prefabs/mast.lua#L267-L275)、[GetRecipeLoot 折率与取整](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[折率](../../../raw/current/scripts/tuning.lua#L155-L156)、[本体返料叠加](../../../raw/current/scripts/components/lootdropper.lua#L242-L250)、[烧毁清引用](../../../raw/current/scripts/prefabs/mast.lua#L254-L264) |
| 存读 | `lamp_fuel`／`lightningrod_chargeleft`／`saved_upgraded_from_item` 存桅杆侧；读档分支不同：灯重走 `upgrade_lamp`（未传跳过标志，**会**向灯实体补推 `onbuilt`），随后按存档值写燃料——上限抬到 max(新配置, 存量)，存档 0 直接熄灯；避雷针走 `upgrade_lightningrod(inst, true)` 跳过 `onbuilt`，经 `_setchargedfn` 恢复充能 | [onsave](../../../raw/current/scripts/prefabs/mast.lua#L300-L307)、[灯读档](../../../raw/current/scripts/prefabs/mast.lua#L328-L336)、[避雷针读档](../../../raw/current/scripts/prefabs/mast.lua#L337-L343)、[InitializeFuelLevel](../../../raw/current/scripts/components/fueled.lua#L289-L302) |

### 破损桅（mast_broken，随正文承载）

- 生成点：仅 AbandonedBoat1 静态布局 `mast_area`；全 scripts 字面检索 `"mast_broken"` 无其他生成入口。[布局](../../../raw/current/scripts/map/layouts.lua#L1126-L1152)
- 锤拆：`OnHammered` 在 worker 带 `boat` 标签时改出 `boat_mast_sink_fx`（原版只有平台销毁链以船为 destroyer 时成立），否则 `collapse_small`＋木材材质；无 lootsetup（无挂载件概念），但默认 lootdropper 的本体配方返料照常：木板 2＋绳 2＋丝 4，烧毁后按 ×0.25 折率为木板 1＋绳 1＋丝 2 并另掷 40% 木炭。[OnHammered](../../../raw/current/scripts/prefabs/mast_broken.lua#L15-L31)、[默认 lootdropper](../../../raw/current/scripts/prefabs/mast_broken.lua#L108-L109)
- 烧毁走 `DefaultBurntStructureFn`＋自删 `rudder` 子实体；`DeconstructRecipe("mast_broken")` 供拆解杖回收普通桅材料。[OnBurnt](../../../raw/current/scripts/prefabs/mast_broken.lua#L42-L49)、[条目](../../../raw/current/scripts/recipes.lua#L1641)

## 典型接入

### 调整既有桅杆的帆力与速度上限

- 前提与选择：服务端 `modmain.lua` 用 `AddPrefabPostInit`；帆力／上限是 mast 组件的公开字段（原版 malbatross 变体同款写法），不要改 boatphysics 的汇总逻辑。
- 生效与撤销：postinit 在工厂之后执行，服务端组件已存在即可覆写；`sail_force` 单位为帆力系数（普通 0.6），`max_velocity` 为速度上限系数（普通 2.5），最终受多桅 0.7 递减与全局封顶约束。
- 原版依据：[malbatross 覆写](../../../raw/current/scripts/prefabs/mast.lua#L458-L462)、[消费](../../../raw/current/scripts/components/boatphysics.lua#L545-L549)。

```lua
-- modmain.lua：加强普通桅杆
AddPrefabPostInit("mast", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    if inst.components.mast ~= nil then
        inst.components.mast.sail_force = 0.9   -- 默认 0.6
        inst.components.mast.max_velocity = 3.2 -- 默认 2.5
    end
end)
```

- 调整与验证：对 `mast_malbatross` 需另写一条 PostInit（其 postinit 已覆写过）；数值改变即时生效，无需重建船。

## 常见陷阱与限制

- **误区：锤拆桅杆零返料**：有本体配方的桅杆会返料——`GenerateLoot` 在 lootsetup 之后按**本体 prefab** 的 DeconstructRecipe 追加返料（`droprecipeloot` 默认开启，×`HAMMER_LOOT_PERCENT` 向上取整）：完好普通桅／破损桅返木板 2＋绳 2＋丝 4、飞翼风帆返浮木原木 2＋绳 2＋羽毛帆布 2；烧毁桅被锤按 burnt ×0.25 折率返木板 1＋绳 1＋丝 2（飞翼 1/1/1），并另掷 40% 木炭（`math.random() < 0.4`）。龙翼桅（mast_yotd）无本体拆解条目，锤拆无本体返料，烧毁后被锤仅剩 40% 木炭掷点。有挂载件时 `lootsetup` 另按子件配方 ×0.5 追加；烧毁回调已先移除子件并清引用，烧毁后锤拆无子件追加。整件全量回收路径是拆解杖（DeconstructRecipe 全量），且仅 mast／mast_broken／mast_malbatross 有条目——龙翼桅无拆解配方，杖不接受为目标。[lootsetup](../../../raw/current/scripts/prefabs/mast.lua#L277-L288)、[本体返料叠加](../../../raw/current/scripts/components/lootdropper.lua#L242-L250)、[折率与取整](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[staff](../../../raw/current/scripts/prefabs/staff_common.lua#L630-L663)、[burnt 木炭分支](../../../raw/current/scripts/components/lootdropper.lua#L252-L254)
- **误区：RAISE_SAIL 是收帆**：源码注释自认命名反向——`RAISE_SAIL` 是展开帆（出推力），`LOWER_SAIL_BOOST` 是收帆；字段 `is_sail_raised=true` 表示帆已展开。[注释](../../../raw/current/scripts/actions.lua#L4837)
- **边界：多桅不是线性叠加**：各桅上限排序后第 n 台 ×0.7^(n−1)，并封顶 `TUNING.BOAT.MAX_ALLOWED_VELOCITY`（10）。[GetMaxVelocity](../../../raw/current/scripts/components/boatphysics.lua#L344-L386)
- **边界：`rudder_turn_drag`／`mast.max_velocity_mod` 无消费者**：全 scripts 字面检索仅见赋值（组件默认＋malbatross 覆写）与一处注释赋值，没有任何读取点；调它们不影响船行为。boatdrag/anchor 同名字段才被消费。[赋值点](../../../raw/current/scripts/components/mast.lua#L29)、[SetVelocityMod](../../../raw/current/scripts/components/mast.lua#L104-L106)
- **边界：malbatross 是反向状态机**：`inverted=true` 时帆力与上限的成立条件与普通桅相反（见 `CalcSailForce`/`CalcMaxVelocity` 的 inverted 分支），粉猴按 `inverted` 选收放方向；本页不复制动画层断言，动画映射见 `SailFurled`/`SailUnfurled` 的 inverted 分支。[SetReveseDeploy](../../../raw/current/scripts/prefabs/mast.lua#L462)、[分支](../../../raw/current/scripts/components/mast.lua#L86-L102)、[粉猴消费](../../../raw/current/scripts/brains/powdermonkeybrain.lua#L96-L103)
- **边界：破损桅≠烧毁桅**：烧毁的 mast 保持本体（burnt 标签，换 burnt 动画，可再锤拆）；`mast_broken` 是独立注册、仅残骸船生成、无 mast 组件。[mast_broken 生成](../../../raw/current/scripts/map/layouts.lua#L1134)

## 验证记录

- 整页基线 Steam build 26474873。“桅杆与套装皮肤”按 Steam build 26797476 定向核对注册、译名、同名账户键、预览与 Lua 部署参数。

- 源码审阅：2026-11-18，Steam buildid 26474873。逐行核对 `prefabs/mast.lua` 全文（六注册＋placer、公共初始化分界、升级／掉落／存读回调、部署与烧毁链）与 `prefabs/mast_broken.lua` 全文；核 `components/mast.lua` 全文（状态机、绑定、结账方法）、boatphysics 帆力汇总／上限／舵向／急停消费点、deployable 与 map 部署门禁、upgradeable/upgrader 动作链、lootdropper GenerateLoot/GetRecipeLoot、SGwilson 收放帆状态接线、recipes/tuning/constants 数值、layouts 生成点、rudder 构造、简中名称键。2026-11-19 第二轮复验补核：lootdropper 的 `GenerateLoot` 本体配方叠加（`droprecipeloot` 默认开启）与 burnt 折率／木炭分支、`recipe.lua` 的 AllRecipes 注册链、`mast_broken` 默认 lootdropper、staff_common 的目标过滤与事件转发时序。字面检索（范围 raw/current/scripts）：`save_rotation` 仅 mast.lua:513 写、无读（另三处命中 quagmire_altar_statue.lua:1/22/34 是本地函数 `MakeStatue` 的同名形参，控制 `savedrotation` 组件，与本字段无关）；`rudder_turn_drag`／`max_velocity_mod`（mast 侧）仅赋值无消费；`"mast_broken"` 生成点仅 layouts.lua 一处；`ondeconstructstructure` 推送仅 staff_common.lua:720 一处（mast 侧两处为转发监听）。
- 未覆盖：动画 zip 内部符号、专用服务器观感、furl_boost→furl 全时序的逐帧表现（拉力计入窗口按代码条件记录）、皮肤物品的实际生成链（按 `saved_upgraded_from_item` 代码路径记录）。
- 2026-11-28 定向源码审阅（Steam build 26797476）：核对三个套装预览的注册、动态选名、落点检查和部署产物，以及 `rudder` 在完好／破损桅中的生成、父子与高亮登记、烧毁清理。按简中 `STRINGS.NAMES` 精确键复查，三个预览及指针无独立键。其余章节沿用原核验范围。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/boats-sailing-index|船体、航海设施与信号（暂行索引）]]；相关：[[reference/prefabs/mast-upgrades|桅杆升级件]]、[[reference/prefabs/boat_mast_sink_fx|船件沉没特效]]、[[reference/prefabs/boat-patches|船体部件]]、[[reference/prefabs/steeringwheel|方向舵]]、[[reference/components/mast|mast 组件]]。
