---
title: "便携烹饪锅（portablecookpot）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "Warly 的可部署厨锅有 4 个投料格，登记普通锅的共用食谱和沃利专属食谱，烹饪时长乘 0.8。收起时成品弹出、材料倒在地上、只带走锅本身；烧毁留灰，锤击绕开拆解门禁。本页承载本组「便携结构公共工厂」共用链（本体与 _item 互转、部署与收回门禁、燃烧与掉落、存读档），其余四件只写差异。"
aliases: ["portablecookpot", "portablecookpot_item", "portablecookpot_item_placer", "便携烹饪锅", "便携锅", "Warly 便携锅", "portable_cook_pot_porcelain", "portable_cook_pot_porcelain_item", "portable_cook_pot_rustic", "portable_cook_pot_rustic_item", "portable_cook_pot_silver", "portable_cook_pot_silver_item", "portable_cook_pot_survivor", "portable_cook_pot_survivor_item"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/portablecookpot.lua", "prefabs/portableblender.lua", "prefabs/portablespicer.lua", "prefabs/portablefirepit.lua", "prefabs/portabletent.lua", "components/portablestructure.lua", "components/deployable.lua", "components/stewer.lua", "components/container.lua", "components/workable.lua", "components/burnable.lua", "components/finiteuses.lua", "components/fueled.lua", "components/prototyper.lua", "components/builder.lua", "components/inspectable.lua", "components/playercontroller.lua", "actions.lua", "componentactions.lua", "containers.lua", "cooking.lua", "recipes.lua", "mainfunctions.lua", "prefabutil.lua", "standardcomponents.lua", "entityscript.lua", "prefabskin.lua", "prefabs/skinprefabs.lua", "constants.lua", "tuning.lua", "languages/chinese_s.po", "prefabskins.lua", "skins_defs_data.lua", "prefabs/warly.lua", "prefabs/skilltree_walter.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 便携烹饪锅（portablecookpot）

## 快速判断

- 职责与适用：Warly 的可部署厨锅，一个对象两个注册——建筑态 `portablecookpot`（structure／mastercookware／stewer）与背包态 `portablecookpot_item`。便携锅共用普通厨锅的基础菜表，另登记沃利专属锅料理。计时用 `cooktimemult = TUNING.PORTABLE_COOK_POT_TIME_MULTIPLIER`（0.8，**时长乘数不是速度**），4 个投料格复用 `containers.params.cookpot`。[注册](../../../raw/current/scripts/prefabs/portablecookpot.lua#L383-L385)、[食谱登记](../../../raw/current/scripts/cooking.lua#L189-L215)、[倍率](../../../raw/current/scripts/prefabs/portablecookpot.lua#L280-L281)、[容器参数](../../../raw/current/scripts/containers.lua#L348-L390)
- 优先使用：改烹饪时长 → 改 `stewer.cooktimemult`（见[典型接入](#只改便携锅的烹饪倍率)）；改收起行为 → `ChangeToItem` 配 `portablestructure:SetOnDismantleFn`；查拆解回调、右键资格与服务端门禁的分工 → [[reference/components/portablestructure]]；查锅内计时、材料结算与收获 → [[reference/components/stewer]]。
- 重要副作用：**收起会清空锅**——`ChangeToItem` 先把做好的成品 `Harvest` 出去（无 harvest 者时弹射到锅的位置），再 `DropEverything` 倒出材料，才生成物品；所以锅里的东西不会跟着锅走。[转换](../../../raw/current/scripts/prefabs/portablecookpot.lua#L37-L49)、[弹出成品](../../../raw/current/scripts/components/stewer.lua#L276-L310)
- 修改边界：本页覆盖两个注册、部署／收回、烧毁与锤击分支、存读档，以及五件的共用链；料理配方内容、锅内腐败与食物效果归 [[reference/components/stewer]] 与 `cooking` 相关页，不复述。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `portablecookpot`（便携烹饪锅，建筑态） | `fn`：Transform／AnimState／SoundEmitter／MiniMapEntity／Light／DynamicShadow／Network → `SetDeploySmartRadius(DEPLOYSPACING.DEFAULT/2)` → `MakeObstaclePhysics(.5)` → 小地图 `portablecookpot.png` → Light 先关（半径 .6、暖色）→ `structure`／`mastercookware`／`stewer` 三标签 → bank＝build `portable_cook_pot`、播 `idle_empty` → **`SetPrefabNameOverride("portablecookpot_item")`** → `SetPristine` → 主模拟：portablestructure→stewer→container→inspectable→lootdropper→workable(HAMMER×2)→hauntable→`MakeMediumBurnable(inst, nil, nil, true)`＋`MakeSmallPropagator`→OnSave/OnLoad | 注册在 `return` 三元组第二行；主模拟段与回调见[组件段](../../../raw/current/scripts/prefabs/portablecookpot.lua#L271-L315)、[标签与名字覆写](../../../raw/current/scripts/prefabs/portablecookpot.lua#L258-L269) |
| `portablecookpot_item`（同名，背包／部署态） | `itemfn`：Transform／AnimState／SoundEmitter／Network → `MakeInventoryPhysics` → 同 bank／build、播 `idle_ground` → `portableitem` 标签 → `MakeInventoryFloatable("med", 0.1, 0.8, nil, nil, swap_data)` → `SetPristine` → 主模拟：inspectable、inventoryitem、deployable（`restrictedtag="masterchef"`＋`ondeploy`）、hauntable、`MakeMediumBurnable`＋`MakeSmallPropagator` | 注册在第三行；[物品工厂](../../../raw/current/scripts/prefabs/portablecookpot.lua#L338-L381)、[部署回调](../../../raw/current/scripts/prefabs/portablecookpot.lua#L324-L336) |
| `portablecookpot_item_placer` | `MakePlacer("portablecookpot_item_placer", "portable_cook_pot", "portable_cook_pot", "idle_empty")` | 放置预览，**不是第三件物品**，不进物品计数；[注册行](../../../raw/current/scripts/prefabs/portablecookpot.lua#L383-L385) |

`STRINGS.NAMES.PORTABLECOOKPOT` 与 `PORTABLECOOKPOT_ITEM` 同为「便携烹饪锅」。[简中名](../../../raw/current/scripts/languages/chinese_s.po#L349979-L349987)

配方：`goldnugget` 2＋`charcoal` 6＋`twigs` 6，`TECH.NONE`，`builder_tag = "masterchef"`——只有 Warly 能造（[recipes.lua](../../../raw/current/scripts/recipes.lua#L97-L97)）。食谱侧 `cooking.lua` 把普通锅全表、Warly 便携菜与 `preparednonfoods` 都注册给 `portablecookpot`（[cooking.lua](../../../raw/current/scripts/cooking.lua#L189-L215)）。

### 便携烹饪锅皮肤

Steam buildid 26797476 的八个皮肤注册分属建筑态 `portablecookpot` 与物品态 `portablecookpot_item`。每对各有同名的简中键，物品态皮肤的 `build_name_override` 指向同款建筑皮肤的 build。八个注册的 `rarity` 均为 `Distinguished`，`rarity_modifier` 均为 `Woven`。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L9770-L9860)、[宿主清单](../../../raw/current/scripts/prefabskins.lua#L1506-L1519)、[简中键](../../../raw/current/scripts/languages/chinese_s.po#L408655-L408692)

| 简中名 | 建筑态皮肤 | 物品态皮肤 |
|---|---|---|
| 陶瓷烹饪锅 | `portable_cook_pot_porcelain` | `portable_cook_pot_porcelain_item` |
| 铸铁烹饪锅 | `portable_cook_pot_rustic` | `portable_cook_pot_rustic_item` |
| 白银烹饪锅 | `portable_cook_pot_silver` | `portable_cook_pot_silver_item` |
| 石制烹饪锅 | `portable_cook_pot_survivor` | `portable_cook_pot_survivor_item` |

### 便携厨房设备的皮肤配对

锅、研磨器和香料站各以一对 init／clear 为两态皮肤服务。init 把不带 `_item` 的 build 名存进 `inst.linked_skinname`，通过基础 helper 换外观；有 `inventoryitem` 时最终用 `<build>_item` 作库存图。clear 清空 `linked_skinname`，恢复默认 build 与库存图。每款的库存链接把 `_item` 皮肤配到同款建筑皮肤。[基础 helper](../../../raw/current/scripts/prefabskin.lua#L106-L142)、[三对回调](../../../raw/current/scripts/prefabskin.lua#L1258-L1298)、[库存链接](../../../raw/current/scripts/skins_defs_data.lua#L4951-L4962)

物品部署和建筑收回时，各自的回调把 `linked_skinname` 和 `skin_id` 传给对向宿主的 `SpawnPrefab`，例如锅部署生成 `portablecookpot`，收回生成 `portablecookpot_item`。客户端的部署预览另从物品动画读取 `GetSkinBuild()`，以该值生成放置预览。[锅部署](../../../raw/current/scripts/prefabs/portablecookpot.lua#L324-L336)、[锅收回](../../../raw/current/scripts/prefabs/portablecookpot.lua#L37-L49)、[预览](../../../raw/current/scripts/components/playercontroller.lua#L2899-L2915)

## 便携结构公共工厂

本组五件（本页、[[reference/prefabs/portable-blender]]、[[reference/prefabs/portable-spicer]]、[[reference/prefabs/portable-firepit]]、[[reference/prefabs/portable-tent]]）共用同一套「建筑态＋部署态物品」写法：本节是主章节，其余四页引用本节并只写差异。**它们都不是 `MakeDeployableKitItem` 生成的**——五份源码各自手写 `fn` 与 `itemfn`，文件尾都是「`Prefab(本体)`、`MakePlacer`、`Prefab(_item)`」三元组，所以 kit 工厂那套默认值（`deploykititem` 标签、`_prefab_to_deploy`、默认 `ondeploy` 直接生成并推 `onbuilt`、`burnable` 参数开启时的小可燃）在这里都不成立（[kit 工厂](../../../raw/current/scripts/prefabutil.lua#L76-L150)）。

### 一对象两注册：本体与 _item

- `_item` 是**部署态注册**，不是第二件可玩物品：它是同一件设备收起来后的背包形态，名称、皮肤、燃料／次数都要在两态之间手工搬运。索引与注册计数按「一件设备」写，不把 `_item` 另记一条物品。
- 锅、研磨器、香料台在建筑态调 `SetPrefabNameOverride("<本体>_item")`：部署后**显示名与检查描述都改走 `_item` 键**（`nameoverride` 同时供 name 与 description，[entityscript](../../../raw/current/scripts/entityscript.lua#L846-L850)、[取名顺序](../../../raw/current/scripts/entityscript.lua#L687-L692)）。本组三件的中英文名两态相同，所以只影响描述文本选键；火坑相反，显式不用它（见 [[reference/prefabs/portable-firepit]]）。
- 三件厨房设备各有四款皮肤，每款分别注册给建筑与物品，应用、清除及互转见[便携厨房设备的皮肤配对](#便携厨房设备的皮肤配对)。火坑与帐篷没有皮肤接线，部署时直接生成默认外观。

### 部署：item → 建筑

1. 物品挂 `deployable`：模式默认 `DEPLOYMODE.DEFAULT`（地面放置）、间距默认 `DEPLOYSPACING.DEFAULT`，只有火坑改成 `ONEPOINTFIVE`；`restrictedtag` 是部署资格（[字段与默认](../../../raw/current/scripts/components/deployable.lua#L31-L53)）。
2. `Deploy` 在服务端重跑一次 `CanDeploy`，通过才调 `ondeploy(inst, pt, deployer)`，随后推 `deployitem`；`ondeploy` 里物品会被移除（[Deploy](../../../raw/current/scripts/components/deployable.lua#L132-L147)、[CanDeploy](../../../raw/current/scripts/components/deployable.lua#L104-L130)）。
3. 资格判定 `IsDeployable`：`restrictedtag` 非空且放置者没有该标签 → false；骑乘／手持漂浮物另有分支（[IsDeployable](../../../raw/current/scripts/components/deployable.lua#L89-L102)）。角色标签来源：`masterchef`／`professionalchef`＝Warly（[warly](../../../raw/current/scripts/prefabs/warly.lua#L18-L19)），`portable_campfire_user`＝Walter 技能树节点激活时加上、失活时移除的标签（[技能节点](../../../raw/current/scripts/prefabs/skilltree_walter.lua#L393-L394)）；`pinetreepioneer`＝Walter 只用于**配方**的 `builder_tag`，帐篷的部署并没有用它。
4. 五个 `ondeploy` 是同一骨架的两种皮肤写法：锅／研磨器／香料台用 `SpawnPrefab(本体, inst.linked_skinname, inst.skin_id)`，火坑与帐篷没有皮肤、直接 `SpawnPrefab(本体)`；之后同为关碰撞／传送／开碰撞 → 播 `place` → 移除物品 → `PreventCharacterCollisionsWithPlacedObjects`；**不搬运容器内容**。火坑额外搬运燃料并延迟补入（见其页；[火坑](../../../raw/current/scripts/prefabs/portablefirepit.lua#L213-L228)、[帐篷](../../../raw/current/scripts/prefabs/portabletent.lua#L244-L261)）。
5. 结构侧用 `SetDeploySmartRadius(间距半径/2)` 登记自己的占地半径，供后续放置的间距计算读取（[常量注释与半径表](../../../raw/current/scripts/constants.lua#L2247-L2262)）。

### 收回：建筑 → item

- 建筑挂 `portablestructure` 并 `SetOnDismantleFn(回调)`；组件只把 `Dismantle(doer)` 转给回调，不生成物品、不转移内容、不查燃烧（[组件](../../../raw/current/scripts/components/portablestructure.lua#L1-L16)）。语义细节见 [[reference/components/portablestructure]]。
- 服务端 `ACTIONS.DISMANTLE.fn` 的门禁：必须有 `portablestructure`；燃烧中且没有 `campfire` 标签 → 失败（无提示）；有容器时依次拒绝「已打开」→`INUSE`、「非空或锅已做好」→`NOTEMPTY`、「`canbeopened` 为假」→`COOKING`；只有没有容器才查 `sleepingbag` 占用；最后才看实体自己的 `candismantle`——本组五件都没设该钩子（[DISMANTLE](../../../raw/current/scripts/actions.lua#L4577-L4601)）。烹饪中之所以被拦，是 `stewer` 开始与读档时把 `container.canbeopened` 置 false（[开始](../../../raw/current/scripts/components/stewer.lua#L176-L176)）。
- 右键菜单的发现条件与服务端**不是同一套**：`mastercookware` 要求 doer 带 `masterchef`，`portable_campfire` 要求 `portable_campfire_user`，容器还要求 `CanBeOpened` 且不是自己正开着（[componentactions](../../../raw/current/scripts/componentactions.lua#L677-L694)）。只改一端会出现「有菜单但执行失败」或反之。
- 锤击绕开上述门禁：`workable` 只数刀数（锅／研磨器／香料台／火坑 2 下；帐篷正常 4 下、烧毁后 1 下），`onfinish` 直接转换；所以**锅里还有东西时也能锤**，内容在转换里被弹出／倒出（[workable 刀数](../../../raw/current/scripts/prefabs/portablecookpot.lua#L299-L304)、[WorkedBy 只判 workleft](../../../raw/current/scripts/components/workable.lua#L123-L171)）。
- 转换有两种实现：①立即生成物品再 `inst:Remove()`（锅／研磨器／香料台／火坑）；②帐篷先移除组件、播 `disassemble`，等 `animover` 才 `ReplacePrefab` 并把 `finiteuses` 搬过去——`ReplacePrefab` 只做「同位重生＋删旧对象」，不自动搬组件数值（[ReplacePrefab](../../../raw/current/scripts/mainfunctions.lua#L439-L448)、[帐篷转换](../../../raw/current/scripts/prefabs/portabletent.lua#L19-L39)）。

### 烧毁、锤击与掉落分支

| 入口／状态 | 锅、研磨器、香料台 | 火坑 | 帐篷 |
|---|---|---|---|
| 建筑被烧毁 | `MakeMediumBurnable(inst, nil, nil, true)` → 自定义 `OnBurnt`：先 `DefaultBurntStructureFn`（该基础回调会先 `DropEverything` 清空容器、对 `stewer` 调 `StopCooking("fire")` 把未收产物弹到原位，并移除 burnable／sleepingbag），再原地生成 1 个 `ash`、移除 `workable` 与 `portablestructure`，`persists=false`、加 `FX`／`NOCLICK`、播 `burnt_collapse`，`animover` 后 `ErodeAway`（[OnBurnt](../../../raw/current/scripts/prefabs/portablecookpot.lua#L216-L231)、[基础回调](../../../raw/current/scripts/standardcomponents.lua#L52-L92)） | 建筑只挂了裸 `burnable` 加火苗 FX，**没有 `OnBurnt`**：它不会烧成焦架，火苗由 `fueled` 段位驱动；被浇灭时 `onextinguish` 把燃料清零（[挂载](../../../raw/current/scripts/prefabs/portablefirepit.lua#L175-L178)、[浇灭](../../../raw/current/scripts/prefabs/portablefirepit.lua#L47-L49)） | `MakeLargeBurnable(inst, nil, nil, true)` → `OnBurnt` 只做 `DefaultBurntStructureFn` ＋移除 `portablestructure`，不生成灰、不改 `persists`（[OnBurnt](../../../raw/current/scripts/prefabs/portabletent.lua#L85-L93)） |
| 烧毁后锤击 | **正常路径不可达**：`OnBurnt` 已移除 `workable` 且在 `burnt_collapse` 播完后 `ErodeAway`，所以 `onhammered` 里保留的「`burnt` → 灰＋`collapse_small`」分支只是代码遗留；`OnBurnt` 自身只新增 1 个灰，但前面的基础回调会按烧毁时的状态先掉出材料或产物（见下节四种状态）；「只剩 1 个灰」只对空闲设备成立，研磨器无容器与产物，恒为 1 灰（[OnBurnt](../../../raw/current/scripts/prefabs/portablecookpot.lua#L216-L231)、[onhammered](../../../raw/current/scripts/prefabs/portablecookpot.lua#L51-L66)） | 不适用 | `DropLoot()`（本文件没登记任何掉落）＋`collapse_big`（wood）FX，然后移除——帐篷的 `OnBurnt` 不会摘掉 `workable`，所以这一支**可达**（[OnHammered](../../../raw/current/scripts/prefabs/portabletent.lua#L41-L56)） |
| 正常锤击 | 先灭火再转换：锅会弹成品、倒材料（[onhammered](../../../raw/current/scripts/prefabs/portablecookpot.lua#L51-L66)） | 直接转换，燃料百分比带走、按条件掉 1 木炭 | 转换→动画结束替换并搬剩余次数 |
| 物品态被点燃 | `MakeMediumBurnable`（烧 20 秒）→ 默认 `DefaultBurntFn`：洋面外原地生成 1 `ash`，物品移除（[默认物品烧毁](../../../raw/current/scripts/standardcomponents.lua#L18-L44)、[helper](../../../raw/current/scripts/standardcomponents.lua#L178-L188)） | `MakeSmallBurnable(inst, 30)` | `MakeMediumBurnable` |

灰烬的留存时间与木炭获得链见 [[reference/prefabs/ashes-and-charcoal]]；火坑收起时的木炭另有一套条件，见其页。

### 烧毁时内容物怎么处理

`DefaultBurntStructureFn` 在 `OnBurnt` 开头执行：先对容器 `DropEverything`，再对 `stewer` 调 `StopCooking("fire")`；后者只要 `product ~= nil` 就 `SpawnPrefab(product)` 放到实体位置，**没有 `done` 门禁**——普通转换里的 `Harvest` 才有 `IsDone()` 检查，两条路径别混用。所以「只剩 1 个灰」只对**空闲**的锅／香料台成立：

| 烧毁时状态 | 容器里 | `stewer` 的 `product` | 烧毁后落在原地 |
|---|---|---|---|
| 空闲 | 空 | 无 | 1 个 `ash` |
| 备料未开煮 | 材料 | 无（`StartCooking` 才写入） | 材料（`DropEverything`）＋1 个 `ash` |
| 制作中 | 已在 `StartCooking` 被 `DestroyContents` 清空 | 有（开始时写入） | `product`（`StopCooking("fire")` 生成）＋1 个 `ash` |
| 做好未取 | 空 | 有 | `product`＋1 个 `ash` |

[基础回调](../../../raw/current/scripts/standardcomponents.lua#L80-L92)、[开始即清容器与写 product](../../../raw/current/scripts/components/stewer.lua#L146-L176)、[StopCooking 不查 done](../../../raw/current/scripts/components/stewer.lua#L184-L200)、[Harvest 的 done 门禁](../../../raw/current/scripts/components/stewer.lua#L276-L285)

### 存读档重建

- 建筑只需记住「已烧毁」：锅／研磨器／香料台的 `OnSave` 只写 `burnt`（燃烧中也写），`OnLoad` 直接调 `burnable.onburnt` 重建焦架；帐篷同构（[锅的存读](../../../raw/current/scripts/prefabs/portablecookpot.lua#L199-L209)、[帐篷的存读](../../../raw/current/scripts/prefabs/portabletent.lua#L69-L79)）。容器内容、锅内计时、燃料、次数分别由 container／stewer／fueled／finiteuses 自己保存。
- 物品态没有内容可存；火坑把燃料百分比存在物品的 `fuel` 字段上，帐篷靠 `finiteuses` 的 `uses`（[能量存档](../../../raw/current/scripts/prefabs/portablefirepit.lua#L230-L236)、[uses 存档](../../../raw/current/scripts/components/finiteuses.lua#L48-L56)）。
- 部署／收起的中间窗口不进存档，但两种窗口的读档结果不同：帐篷在收起动画中保存 → 读回**建筑**（替换未发生、动画进度不存）；火坑在部署后 13 帧内保存 → 待补的 `item.fuel` 只存在 `deploytask.fuel`，不进存档，读档后这段燃料丢失（旧包已在 `ondeploy` 时删除）。
- 三件厨房设备的皮肤跟着实体走（引擎存 `skinname`），部署与收起时手工把 `linked_skinname`／`skin_id` 传给对方；不传就掉回默认外观。火坑与帐篷没有皮肤，转换时直接 `SpawnPrefab(本体)`。

### 五件差异

| 注册对 | 中文名 | 部署／收回资格 | 关键组件与内容 | 收走时携带 |
|---|---|---|---|---|
| `portablecookpot`／`_item` | 便携烹饪锅 | 部署与右键拆解都要 `masterchef` | `stewer`（0.8 倍率）＋`container`（4 格、类型 cooker） | 无（成品弹出、材料倒出） |
| `portableblender`／`_item` | 便携研磨器 | 部署要 `masterchef`；当原型机用要 `professionalchef` | `prototyper`（FOODPROCESSING）；无容器 | 无（本来就没内容） |
| `portablespicer`／`_item` | 便携香料站 | 部署与右键拆解都要 `masterchef` | `stewer`（`keepspoilage=true`、无倍率）＋`container`（2 专用格） | 无 |
| `portablefirepit`／`_item` | 便携营火 | 部署要 `portable_campfire_user`，右键拆解菜单同（服务端不查该标签） | `fueled`（3 段）＋`cooker`；无容器 | 燃料百分比（＋满足条件时的木炭） |
| `portabletent`／`_item` | 宿营帐篷／帐篷卷 | 部署不限（配方仍限 Walter）；右键拆解看 `sleepingbag` 占用 | `sleepingbag`＋`finiteuses`（10 次） | 剩余次数 |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：stewer | `cooktimemult` 取 `TUNING.PORTABLE_COOK_POT_TIME_MULTIPLIER`＝0.8；接 `onstartcooking`／`oncontinuecooking`／`oncontinuedone`／`ondonecooking`／`onharvest`／`onspoil` 六个回调，负责动画、灯与音效 | 主模拟；食谱按 `inst.prefab` 查，故走 `portablecookpot` 表 | [[reference/components/stewer]]；[挂载](../../../raw/current/scripts/prefabs/portablecookpot.lua#L280-L287)、[倍率](../../../raw/current/scripts/tuning.lua#L4632) |
| 组件：container | `WidgetSetup("portablecookpot")`（＝`params.cookpot`：4 格、`acceptsstacks=false`、`type="cooker"`、只收烹饪原料）；`onopenfn`／`onclosefn` 接动画，两处 `skip*snd` 关掉默认音效 | 主模拟持容器；客户端读 `replica.container` | [[reference/components/container]]；[参数](../../../raw/current/scripts/containers.lua#L348-L390)、[装配](../../../raw/current/scripts/prefabs/portablecookpot.lua#L289-L294) |
| 操作：便携烹饪锅与便携香料站 | 建筑态带 `mastercookware`，主模拟打开容器时要求操作者带 `masterchef`，缺标签返回 `NOTMASTERCHEF` | `RUMMAGE` 与容器交互调用角色检查；烹饪按锅具表，食用走食者自身食性 | [[index/reference/prefabs/crockpot-portable-foods-index|沃利专属锅料理]]；[锅标签](../../../raw/current/scripts/prefabs/portablecookpot.lua#L258-L262)、[香料站标签](../../../raw/current/scripts/prefabs/portablespicer.lua#L249-L254)、[角色检查](../../../raw/current/scripts/actions.lua#L1024-L1027)、[开盖](../../../raw/current/scripts/actions.lua#L1094-L1103)、[容器交互](../../../raw/current/scripts/actions.lua#L2512-L2519) |
| 组件：portablestructure | 唯一作用：`SetOnDismantleFn(OnDismantle)`，把右键拆解接到 `ChangeToItem` | 主模拟；没有回调就什么都不发生 | [[reference/components/portablestructure]]；[挂载](../../../raw/current/scripts/prefabs/portablecookpot.lua#L277-L278) |
| 组件：deployable | 物品态：`restrictedtag="masterchef"`、`ondeploy` 生成建筑 | 主模拟；客户端靠 `replica.inventoryitem` 的部署信息预览 | [[reference/components/deployable]]；[挂载](../../../raw/current/scripts/prefabs/portablecookpot.lua#L368-L370) |
| 组件：workable | `HAMMER`、2 下；`onwork` 按状态播 hit 动画＋关盖音，`onfinish` 走 `onhammered` | 主模拟 | [[reference/components/workable]]；[配置](../../../raw/current/scripts/prefabs/portablecookpot.lua#L299-L304) |
| 组件：burnable | 建筑用 structure=true 的中型可燃＋小火蔓延器；物品态中型可燃 | 双端挂载，服务端结算 | [[reference/components/burnable]]；[挂载](../../../raw/current/scripts/prefabs/portablecookpot.lua#L309-L312) |
| 组件：inspectable | `getstatus` 依次给 `BURNT`／`DONE`／`EMPTY`／`COOKING_LONG`／`COOKING_SHORT` | 主模拟 | [[reference/components/inspectable]]；[状态](../../../raw/current/scripts/prefabs/portablecookpot.lua#L191-L197) |
| 关联 Prefab：`ash`／`collapse_small` | `OnBurnt` 自身只生成 `ash`；`collapse_small`（metal）只出现在不可达的锤击 `burnt` 分支 | 主模拟生成 | [[reference/prefabs/ashes-and-charcoal]]；[烧毁段](../../../raw/current/scripts/prefabs/portablecookpot.lua#L216-L231) |
| 关联 Prefab：`portablecookpot_item_placer` | 建造预览；与物品同名后缀不同 | 客户端预览 | [注册](../../../raw/current/scripts/prefabs/portablecookpot.lua#L383-L385) |
| 皮肤 | 四款各有建筑态与物品态注册，两态共用回调 | 主模拟实体与放置预览应用 build，部署及收回传所链接的皮肤和 ID | [皮肤配对](#便携厨房设备的皮肤配对) |
| 资源 | `anim/portable_cook_pot.zip`、料理外观 `anim/cook_pot_food.zip`、界面 `anim/ui_cookpot_1x4.zip`、小地图 `portablecookpot.png`；配方还会把各自的 `overridebuild` 资产动态加进 `assets` | 静态声明；未验证压缩包内容 | [资源](../../../raw/current/scripts/prefabs/portablecookpot.lua#L5-L30) |

## 典型接入

### 只改便携锅的烹饪倍率

- 前提与选择：目标文件 `modmain.lua`，复用原版锅的食谱、容器与回调，只改 `stewer.cooktimemult`。选 PostInit 而不是改全局 `TUNING`：该常量只有一个消费者，但 PostInit 能顺带确认组件存在，且不影响普通锅与档案锅。
- 生效与撤销：仅在新开一锅（`StartCooking`）时读取；已开始的任务、存档恢复的剩余时间不按新值重算。停用后新构造的锅恢复原倍率，已存在的锅不会回滚。
- 原版依据：[倍率挂载](../../../raw/current/scripts/prefabs/portablecookpot.lua#L280-L281)、[公式取字段](../../../raw/current/scripts/components/stewer.lua#L167-L176)、[常量](../../../raw/current/scripts/tuning.lua#L4632)。

```lua
-- modmain.lua：把便携锅的烹饪倍率直接赋值为 0.4（原版 0.8 的一半）
AddPrefabPostInit("portablecookpot", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return -- stewer 只在服务端
    end
    if inst.components.stewer ~= nil then
        inst.components.stewer.cooktimemult = 0.4
    end
end)
```

- 调整与验证：字段是「基础时长 × 食谱 cooktime × 倍率」的倍数，不是秒数。`= 0.4` 是**赋值**：同一字段上后执行的 PostInit 会覆盖先前的值，而不是相乘；若要在当前值上再减半，写成 `inst.components.stewer.cooktimemult = inst.components.stewer.cooktimemult * 0.5`。只影响之后新建的任务。示例仅做语法检查，未进游戏运行。

## 常见陷阱与限制

- **误区：收起锅能把锅里的东西带走。** `ChangeToItem` 先 `Harvest` 成品（无收获者时弹到锅的位置），再 `DropEverything`，然后才生成物品；物品没有容器，收回去的是空锅（[转换](../../../raw/current/scripts/prefabs/portablecookpot.lua#L37-L49)、[弹出](../../../raw/current/scripts/components/stewer.lua#L306-L310)）。
- **误区：锤击和右键拆解同一套门禁。** 右键拆解查容器是否开着／非空／烹饪中；`workable` 只看刀数，2 下后照样转换。要防止玩家锤掉满锅，得自己加 `onwork`／`workable` 门禁或改转换函数。
- **误区：烧毁后再锤还能再得一份灰。** 烧毁时 `OnBurnt` 已生成 1 个 `ash`，并移除 `workable`、安排 `ErodeAway`；锤击的 `burnt` 分支虽然写着 `SpawnLootPrefab("ash")`，但在正常路径下没有可锤的 `workable`，是代码遗留，不要照抄成「两段掉落」。另外 `OnBurnt` 开头调用的基础回调会按烧毁时的状态掉材料或产物（空闲／备料／制作中／做好未取四种，见上文小节），所以「烧毁只掉 1 个灰」只对空闲锅成立（[OnBurnt](../../../raw/current/scripts/prefabs/portablecookpot.lua#L216-L231)、[基础回调](../../../raw/current/scripts/standardcomponents.lua#L80-L92)、[锤击分支](../../../raw/current/scripts/prefabs/portablecookpot.lua#L56-L60)）。灰自身 25–35 秒后消失，见 [[reference/prefabs/ashes-and-charcoal]]。
- **边界：部署后显示名走 `_item` 键。** `SetPrefabNameOverride` 让部署态的显示名与检查描述取 `PORTABLECOOKPOT_ITEM`；中文两键同名所以看不出来，但自定义皮肤或改名时要同时改两键（[entityscript 注释](../../../raw/current/scripts/entityscript.lua#L846-L850)）。
- **边界：`_item` 不是第二件物品。** 它只在「收起」与「部署」之间出现，没有独立的获得配方；索引、掉落与注册计数都按一件设备算（[配方只登记 `portablecookpot_item`](../../../raw/current/scripts/recipes.lua#L97-L97)）。
- **待核验：** 双端菜单／服务端门禁在当前版本的实机表现、多人同时操作时的收起竞态，均未运行验证。

## 验证记录

- 源码审阅：2026-11-16，`steam-buildid:26474873`。实读五个便携 prefab 全文，核验 deployable 的资格与部署顺序、DISMANTLE 的发现与服务端门禁、portablestructure／stewer／container／workable／burnable／finiteuses／fueled／prototyper 的相关区间、`ReplacePrefab` 与 `MakeDeployableKitItem` 的差异、五个配方的 builder 条件、`tuning.lua` 的倍率与燃料常量、皮肤 init 与 `chinese_s.po` 的本体／`_item` 名称键。
- 2026-11-29 与 2026-12-01，Steam buildid 26797476。核验八个便携锅皮肤注册、宿主列表、简中键，以及三件厨房设备皮肤库存链接、两态回调、互转及部署预览的共用链。
- 未覆盖：料理配方与锅内腐败的完整结算（归 `stewer`／`cooking` 页）、烧毁／收起动画资源的实际内容、多人竞态与读档中间态的运行行为。
- 游戏运行：未运行；`validation` 保持 `source-reviewed`。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- [[reference/components/portablestructure]]（拆解回调、右键发现与服务端门禁）
- [[reference/components/stewer]]（锅内计时、材料结算与收获）
- [[reference/components/deployable]]、[[reference/components/container]]、[[reference/components/finiteuses]]、[[reference/components/fueled]]
- [[reference/prefabs/portable-blender]]、[[reference/prefabs/portable-spicer]]、[[reference/prefabs/portable-firepit]]、[[reference/prefabs/portable-tent]]（本组其余四件，差异互链）
- [[reference/prefabs/ashes-and-charcoal]]（灰烬与木炭）、[[reference/prefabs/spices]]（调味料与香料站）
- 返回 [[index/reference/prefabs/reading-role-gear-index|读物、角色道具与便携设备（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]
