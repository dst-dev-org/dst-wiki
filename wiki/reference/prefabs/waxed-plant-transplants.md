---
title: "蜡封移栽件（十种 dug_*_waxed）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "十种蜡封植株的挖掘产物是可拾取移栽件，成功部署后恢复对应蜡封植株。逐项列出简中实显、浮水与放置器参数，以及共享工厂的喷蜡、存读档和部署门槛。"
aliases: ["dug_bananabush_waxed", "dug_berrybush2_waxed", "dug_berrybush_juicy_waxed", "dug_berrybush_waxed", "dug_grass_waxed", "dug_marsh_bush_waxed", "dug_monkeytail_waxed", "dug_rock_avocado_bush_waxed", "dug_sapling_moon_waxed", "dug_sapling_waxed", "蜡封移栽件", "挖起的蜡封株", "蜡封植物怎么移植", "被吓得一动不动 香蕉丛", "被吓得一动不动 浆果丛", "被吓得一动不动 多汁浆果丛", "被吓得一动不动 草丛", "被吓得一动不动 尖刺灌木", "被吓得一动不动 猴尾草", "被吓得一动不动 石果灌木丛", "被吓得一动不动 树苗", "dug_berrybush_waxed_cawnival", "dug_berrybush_waxed_mystical", "dug_berrybush_waxed_swamp", "鸦年华灌木丛", "月亮灌木", "苔藓浆果灌木丛"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/plantables.lua", "prefabs/waxed_plant_common.lua", "prefabs/waxed_plants.lua", "prefabs/beeswax_spray.lua", "prefabs/skinprefabs.lua", "components/waxable.lua", "components/wax.lua", "components/finiteuses.lua", "components/workable.lua", "components/lootdropper.lua", "components/deployable.lua", "components/inventory.lua", "components/inventoryitem.lua", "components/inventoryitem_replica.lua", "components/playercontroller.lua", "components/map.lua", "componentactions.lua", "actions.lua", "standardcomponents.lua", "prefabutil.lua", "mainfunctions.lua", "entityscript.lua", "dlcsupport_strings.lua", "widgets/itemtile.lua", "widgets/hoverer.lua", "stringutil.lua", "constants.lua", "tuning.lua", "languages/chinese_s.po", "prefabskins.lua", "prefabskin.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 蜡封移栽件（十种 dug_*_waxed）

## 快速判断

- 职责与适用：这十个注册是可拾取的蜡封移栽件。完成对应蜡封植株的 `DIG` 工作后进入回收生成分支，成功部署时重新生成对应蜡封植株。[挖掘结算](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L162-L176)、[落地回调](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L385-L401)
- 优先使用：按下表区分库存与落地注册。移栽件统一使用 `PLANT`，沿用普通挖出件的放置器。五种用 `MEDIUM`，另外五种用 `DEFAULT`。[放置器和落地目标](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L478-L487)、[模式和间距](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L516-L524)
- 重要副作用：蜡封移栽件逐件持有地面外观数据且不可堆叠。部署生成后将数据用在蜡封地面实体，然后移除库存件。[数据与组件](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L499-L529)、[部署顺序](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L385-L415)
- 修改边界：此页登记库存件。地面名、阶段外观和挖回去向见 [[reference/prefabs/waxed-transplanted-plants#逐注册对应表|可移植的地面蜡封植株]]。巨型作物产物的打蜡和称重走巨型作物工厂的流程。[[reference/prefabs/giant-crops#打蜡换手与称重|巨型作物的打蜡与称重]]

## 注册与构造

`plantables.lua` 用每条 `data` 先生成普通挖出件，再打包 `dug_<name>_placer` 和 `CreateDugWaxedPlant(data)` 的返回值。蜡封构造从 `data.name` 推导 `parentprefab = "dug_"..data.name`，导出 `parentprefab.."_waxed"`，落地名从 `data.name.."_waxed"` 单独推导。这十条均使用该默认命名规则。[加载循环](../../../raw/current/scripts/prefabs/plantables.lua#L184-L193)、[库存名推导](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L440-L449)、[落地名](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L478-L487)、[工厂导出](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L538-L539)

### 简中显名与检视

两端设置 `displaynamefn`，从普通 `DUG_*` 的 `STRINGS.NAMES` 取基础名。`waxedplant` 标签使显示名在通常状态下按「被吓得一动不动 ＋ 基础名」拼接，中间有一个空格。库存栏和地面常规物品悬停均读取 `GetDisplayName`。检视台词另用 `inspectable` 的 `waxed_plant` 键。两种普通浆果丛同显示「浆果丛」，两种树苗同显示「树苗」。[基础名函数](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L180-L182)、[命名与标签](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L476-L487)、[基本名读取](../../../raw/current/scripts/entityscript.lua#L687-L692)、[显示名修饰](../../../raw/current/scripts/entityscript.lua#L694-L711)、[字符串拼接](../../../raw/current/scripts/dlcsupport_strings.lua#L77-L102)、[显示名入口](../../../raw/current/scripts/entityscript.lua#L757-L767)、[库存悬停](../../../raw/current/scripts/widgets/itemtile.lua#L456-L462)、[地面悬停](../../../raw/current/scripts/widgets/hoverer.lua#L89-L93)、[十项基础名](../../../raw/current/scripts/languages/chinese_s.po#L345050-L345102)、[蜡封修饰词](../../../raw/current/scripts/languages/chinese_s.po#L449840-L449842)、[检视名装配](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L501-L509)、[台词键使用](../../../raw/current/scripts/stringutil.lua#L364-L382)

### 十个移栽注册与落地去向

表内写基础名，实际名称按上节规则合成。浮水列依次为 `floater` 输入的尺寸、垂直偏移、缩放。库存态 `bank/build` 未标时均为 `name`，地上掉落动画统一用 `dropped`。每个库存件复用 `dug_<name>_placer`，预览动画来自 `data.anim` 或默认 `idle`。`data.anim` 只作用于预览工厂，库存工厂读取的是 `animname`。`DEFAULT`／`MEDIUM` 的基础间距分别为 2／1 世界单位，实际最小距离见下节。[库存动画及浮水](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L440-L474)、[原放置器参数](../../../raw/current/scripts/prefabs/plantables.lua#L186-L190)、[间距常量](../../../raw/current/scripts/constants.lua#L2247-L2262)

| 蜡封库存注册 | 基础名 | 落地的蜡封注册 | 库存参数与复用的预览 | 数据入口 |
|---|---|---|---|---|
| `dug_bananabush_waxed` | 香蕉丛 | `bananabush_waxed` | `DEFAULT`，`med / 0.2 / 0.95`，`dug_bananabush_placer` 播 `dead` | [数据](../../../raw/current/scripts/prefabs/plantables.lua#L170-L172)、[落地工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L730-L740) |
| `dug_berrybush_waxed` | 浆果丛 | `berrybush_waxed` | `DEFAULT`，`med / 0.2 / 0.95`，`dug_berrybush_placer` 播 `dead` | [数据](../../../raw/current/scripts/prefabs/plantables.lua#L122-L124)、[落地调用](../../../raw/current/scripts/prefabs/waxed_plants.lua#L682) |
| `dug_berrybush2_waxed` | 浆果丛 | `berrybush2_waxed` | `DEFAULT`，`large / 0.2 / 0.65`，`dug_berrybush2_placer` 播 `dead` | [数据](../../../raw/current/scripts/prefabs/plantables.lua#L127-L130)、[落地调用](../../../raw/current/scripts/prefabs/waxed_plants.lua#L683) |
| `dug_berrybush_juicy_waxed` | 多汁浆果丛 | `berrybush_juicy_waxed` | `DEFAULT`，`large / 0.025 / {0.65, 0.5, 0.65}`，`dug_berrybush_juicy_placer` 播 `dead` | [数据](../../../raw/current/scripts/prefabs/plantables.lua#L133-L136)、[落地调用](../../../raw/current/scripts/prefabs/waxed_plants.lua#L684) |
| `dug_grass_waxed` | 草丛 | `grass_waxed` | `MEDIUM`，`med / 0.1 / 0.92`，`grass/grass1`，`dug_grass_placer` 播 `idle` | [数据](../../../raw/current/scripts/prefabs/plantables.lua#L151-L154)、[落地工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L701-L713) |
| `dug_marsh_bush_waxed` | 尖刺灌木 | `marsh_bush_waxed` | `MEDIUM`，`med / 0.1 / 0.9`，`dug_marsh_bush_placer` 播 `idle` | [数据](../../../raw/current/scripts/prefabs/plantables.lua#L157-L159)、[落地工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L715-L728) |
| `dug_monkeytail_waxed` | 猴尾草 | `monkeytail_waxed` | `MEDIUM`，`med / 0.1 / 0.92`，`grass/reeds_monkeytails`，`dug_monkeytail_placer` 播 `idle` | [数据](../../../raw/current/scripts/prefabs/plantables.lua#L175-L179)、[落地工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L757-L769) |
| `dug_rock_avocado_bush_waxed` | 石果灌木丛 | `rock_avocado_bush_waxed` | `DEFAULT`，表内字面量为 `{"med", nil, 0.95}`，`rock_avocado/rock_avocado_build`，`dug_rock_avocado_bush_placer` 播 `dead1` | [数据](../../../raw/current/scripts/prefabs/plantables.lua#L162-L167)、[落地工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L771-L782) |
| `dug_sapling_waxed` | 树苗 | `sapling_waxed` | `MEDIUM`，`large / 0.1 / 0.55`，`dug_sapling_placer` 播 `idle` | [数据](../../../raw/current/scripts/prefabs/plantables.lua#L139-L142)、[落地调用](../../../raw/current/scripts/prefabs/waxed_plants.lua#L690) |
| `dug_sapling_moon_waxed` | 树苗 | `sapling_moon_waxed` | `MEDIUM`，`large / 0.1 / 0.55`，`dug_sapling_moon_placer` 播 `idle` | [数据](../../../raw/current/scripts/prefabs/plantables.lua#L145-L148)、[落地调用](../../../raw/current/scripts/prefabs/waxed_plants.lua#L691) |

库存工厂在两端应用浮水、捡拾物理、动画和名称，供图鉴使用 `scrapbook_proxy = parentprefab`。入栏图标同样取自普通挖出件。普通模板的 `inspectoverride`、`halloweenmoonmutable_settings` 只由普通移栽件工厂消费。十个蜡封件的主模拟组件有 `inventoryitem`、`inspectable`、`fuel`、`hauntable`、`deployable`。没有堆叠、可燃或火势传播组件，但作为燃料投入能接受它的对象时提供 `LARGE_FUEL`（180 秒的燃料时间值）。[普通构造](../../../raw/current/scripts/prefabs/plantables.lua#L84-L110)、[蜡封两端构造](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L461-L497)、[蜡封主模拟组件](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L499-L533)、[基础时段](../../../raw/current/scripts/tuning.lua#L19-L20)、[燃料常量](../../../raw/current/scripts/tuning.lua#L1683-L1687)

`dug_berrybush_waxed_cawnival`（鸦年华灌木丛）、`dug_berrybush_waxed_mystical`（月亮灌木）、`dug_berrybush_waxed_swamp`（苔藓浆果灌木丛）均登记到 `base_prefab = "dug_berrybush_waxed"`，各自的 build 沿用对应的 `berrybush_*`。`dug_berrybush_init_fn` 将该 build 保存为 `linked_skinname`，部署用它和 `skin_id` 请求生成 `berrybush_waxed`，成功后再用库存件 `savedata` 配置地面株。清皮回调请求恢复默认 build、清除关联名，并把图标恢复为普通移植件的 `parentprefab`。库存件仍保留此前复制来的 `savedata`，其中的 build 覆写在复种时仍可触发外观配置。[[reference/prefabs/waxed-transplanted-plants#普通浆果丛的皮肤|地面皮肤与挖起入口]] · [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L4562-L4596) · [宿主列表](../../../raw/current/scripts/prefabskins.lua#L719-L724) · [简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L398950-L398962) · [初始化及清除](../../../raw/current/scripts/prefabskin.lua#L825-L839) · [默认 build](../../../raw/current/scripts/prefabskin.lua#L130-L134) · [部署传参](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L385-L401) · [`plantprefab` 的取值](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L478-L487)

## 蜡封挖起与重新部署的共用规则

### 喷蜡转换与外观快照

1. `MakeWaxablePlant` 给原植株装 `WaxPlant`，并置 `needswaxspray`。收集动作候选时，`USEITEM` 与 `EQUIPPED` 都要求目标带 `waxable` 标签，且目标的 `needswaxspray` 与工具的 `waxspray` 相等。`EQUIPPED` 还要求 `right`。服务器的 `ACTIONS.WAX` 查目标是否具备 `waxable` 组件，并先处理拟态物限制，再调用 `Waxable:Wax`。该组件在目标需要喷雾且工具有 `wax` 组件时，才检查工具的 `GetIsSpray()`。工具无此组件时会跳过该门，依旧由目标的蜡封回调决定结果。防腐喷雾有 `wax` 喷雾设置和 `finiteuses`，蜡封回调返回真时扣一次。[helper](../../../raw/current/scripts/standardcomponents.lua#L1681-L1685)、[USEITEM 表](../../../raw/current/scripts/componentactions.lua#L1047-L1052)、[使用物动作候选](../../../raw/current/scripts/componentactions.lua#L1941-L1945)、[EQUIPPED 表](../../../raw/current/scripts/componentactions.lua#L2248-L2254)、[装备物动作候选](../../../raw/current/scripts/componentactions.lua#L2573-L2577)、[服务器动作](../../../raw/current/scripts/actions.lua#L5555-L5562)、[蜡封结算](../../../raw/current/scripts/components/waxable.lua#L38-L62)、[喷雾标签](../../../raw/current/scripts/components/wax.lua#L1-L7)、[喷雾属性](../../../raw/current/scripts/components/wax.lua#L19-L25)、[喷雾装配](../../../raw/current/scripts/prefabs/beeswax_spray.lua#L123-L138)、[次数扣减](../../../raw/current/scripts/components/finiteuses.lua#L85-L87)
2. `WaxPlant` 先查 `Prefabs[plant.prefab.."_waxed"]`，查不到就返回假。查到后取原株的 skin build 和 `skin_id` 请求生成。skin build 为空或 `skin_id` 为 0 时清空两个皮肤参数。`SpawnPrefab` 返回的是实际实体查找结果，若为空，`WaxPlant` 在紧接着调用 `waxed:GetParentCurrentAnimation` 时会报错，未执行原株移除。实体生成成功后才核对阶段动画键。阶段键在新实体 `animset` 中无匹配时，移除临时蜡封实体，回调返回假并保留原株。通过时收集原株 bank、build、阶段键、即时帧、缩放首返回值和颜色来 `Configure`，触发喷蜡表现，再移除原株。[注册、转换和失败路径](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L543-L585)、[实际实体返回](../../../raw/current/scripts/mainfunctions.lua#L429-L437)、[阶段键校验](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L88-L98)
3. 地面厂在主模拟默认装一个工作量的 `workable`、`lootdropper` 和 `inspectable`，配置 `data.action` 并容许 `master_postinit` 扩展。`Configure` 读对应动画键，循环播放配置的动画，按条目隐藏或覆写贴图、设小地图图标。若条目标 `stump`，移掉碰撞，工作动作改 `DIG`，有动态影子则关闭。通用厂把阶段作为外观数据处理，默认没有种植生长、采摘或可继续喷蜡的组件。[地面主模拟](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L332-L377)、[动画与树桩](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L35-L83)
4. 地面 `savedata` 记录有效动画键、需要覆写的 bank／build，以及非 1 的缩放首返回值。喷蜡快照只接 `GetScale()` 的三个返回值中的首值。`Configure` 在有 `data.scale` 时用它统一设置 X／Y／Z，非均匀输入的后两个轴没有另存。宿主 `onconfigure_fn` 在这些处理后执行，可另改外观或缩放。喷蜡仅在原株 `AnimState:GetBuild()` 与蜡封株的工厂 build 不同时传入 `data.build`。`Configure` 在该分支保存 build，有 `data.skin_build` 时一起保存并调用 `SetSkin(data.skin_build, data.build)`，否则调用 `SetBuild(data.build)`。原位喷蜡会传即时坐标、帧号和颜色供本次应用，这三个字段不写入通用 `savedata`。地面株读档和库存件复种都可重新应用保存的阶段及 build 覆写，通常从该动画的随机帧开始。Lua 调用对应的实际资源表现与皮肤权限需在游戏中核验。颜色还可受地面工厂本身的构造和回调影响。[外观写入与帧选择](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L8-L84)、[取缩放与快照字段](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L550-L580)、[地面存取](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L227-L237)、[构造色调](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L338-L347)

### 地面作业、拾取与保存

- 地面工作完成才进入 `OnWorked`。工具动作先校验当前可工作、目标动作匹配及工具限制，再送实际工作量进组件。默认回收名字为 `dug_<原植株>_waxed`，宿主可用 `inventoryitem` 参数给字符串或函数覆写。当前求值命中 `Prefabs` 且有 `lootdropper` 时进入回收分支，向 `SpawnLootPrefab` 传递再次求值的注册名和关联皮肤参数。生成物品后浅复制 `savedata`，然后移除地面植株。若 `SpawnLootPrefab` 返回空，紧接着的 `plant:CopySaveData` 会报错，当次已经结算的工作量未回退，也未执行移除或淡出。十种对应地面株默认工作量都是 1，动作都是 `DIG`。[工具动作](../../../raw/current/scripts/actions.lua#L1694-L1739)、[工作完成回调](../../../raw/current/scripts/components/workable.lua#L130-L166)、[工厂默认](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L342-L357)、[掉出物品](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L162-L176)、[掉落工厂返回](../../../raw/current/scripts/components/lootdropper.lua#L382-L412)、[浅复制](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L405-L415)
- `SpawnLootPrefab` 将成功生成的实体抛到地面，并处理世界湿度与掉落事件，挖掘回调没有直接把物品塞入作业者的栏位。移栽件入栏走普通 `inventoryitem`，入栏时由持有者接管实体，出栏解除所有权。移栽件的存档写入浅复制来的 `savedata`，读取时恢复表，库存物品实体统一用 `dropped` 动画，读档仅恢复供部署读取的数据表。[掉落生成](../../../raw/current/scripts/components/lootdropper.lua#L382-L409)、[入栏和出栏](../../../raw/current/scripts/components/inventoryitem.lua#L348-L376)、[移栽件数据](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L405-L415)、[库存动画](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L468-L474)
- 当前回收名不在 `Prefabs`、函数返回空，或场景实体缺少 `lootdropper` 时，共享的完成回调转入 `Disappear`。该回调停止保存、清碰撞，淡出约 2 秒后移除，可调用宿主的 `ondisappear_fn`；主通路没有生成移栽件。树、农作物和杂草是否存在可挖出件，应查各自地面工厂与注册表。[[reference/prefabs/ancient-trees#蜡封变体|远古树按阶段取回收件的例子]] [分流](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L162-L176)、[淡出时长](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L3-L4)、[淡出与宿主回调](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L102-L160)

### 预览、实际放置与失败路径

- 预览使用 `overridedeployplacername` 指向普通挖出件的 placer。预览采用工厂登记的基础动画和 build，客户端控制器还可用移栽件 `AnimState:GetSkinBuild()` 传入皮肤参数。实际部署先按物品当前 `linked_skinname` 与 `skin_id` 请求生成地面株，成功后才用库存件的 `savedata` 调用 `Configure`。[库存 placer 值](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L478-L487)、[预览名读取](../../../raw/current/scripts/components/inventoryitem_replica.lua#L360-L369)、[控制器创建](../../../raw/current/scripts/components/playercontroller.lua#L2899-L2918)、[预览动画初始化](../../../raw/current/scripts/prefabutil.lua#L1-L19)、[实际部署](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L385-L401)
- `PLANT` 的服务器检查先过 `IsDeployable`，例如骑乘只允许这条检查中的可投掷物，浮水持有状态只允许造船物。点位须为陆地且非硬地，并通过实体间距和机械竞技场屏障的禁置检查。`MEDIUM` 基础间距为 1，`DEFAULT` 为 2。邻物的智能半径、额外间距或库存物理半径可改变实际判定距离。[部署者与模式门禁](../../../raw/current/scripts/components/deployable.lua#L89-L129)、[地块门禁](../../../raw/current/scripts/components/map.lua#L167-L175)、[落点与基础间距](../../../raw/current/scripts/components/map.lua#L323-L326)、[临近实体判定](../../../raw/current/scripts/components/map.lua#L244-L282)、[间距读取](../../../raw/current/scripts/components/inventoryitem_replica.lua#L309-L321)、[常量](../../../raw/current/scripts/constants.lua#L2247-L2262)
- 正常 `ACTIONS.DEPLOY` 先校验位置，再从储存组件取出移栽件；组件 `Deploy` 会复查，若返回假，动作将物品交还储存组件。可落地时，回调生成指定蜡封地面注册，落点设置后应用 `savedata`，然后移除物品并可播放栽种声。普通移栽的 `OnTransplant` 属于普通 `dug_*` 的部署路径，蜡封部署使用配置外观的路径。[动作流程](../../../raw/current/scripts/actions.lua#L1608-L1642)、[部署组件](../../../raw/current/scripts/components/deployable.lua#L132-L147)、[蜡封落地](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L385-L401)、[普通落地](../../../raw/current/scripts/prefabs/plantables.lua#L17-L36)
- 异常边界：位置复查通过后，若蜡封地面 `SpawnPrefab` 返回 `nil`，回调提前返回，留住物品实体。`Deploy` 忽略回调返回值，仍推送 `deployitem` 并返回真。正常动作在调用前已把物品从存储中取出，这个异常不会走退回分支。十件的库存厂只加 `waxedplant` 等自身配置，缺少普通件的 `deployedplant` 标记，故不会走组件中依赖该标签的 `itemplanted` 事件分支。[空生成分支](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L385-L401)、[返回和事件](../../../raw/current/scripts/components/deployable.lua#L132-L147)、[动作的取出和退回](../../../raw/current/scripts/actions.lua#L1626-L1638)、[栏位物品解除所有权](../../../raw/current/scripts/components/inventory.lua#L1405-L1414)、[标记对照](../../../raw/current/scripts/prefabs/plantables.lua#L38-L52)、[蜡封标记](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L461-L487)

## 对应地面的外观差异

- 三种浆果丛都按父株的可采、枯死或枯萎、其余状态取 `idle`、`dead`、`picked` 键。可采形态循环 `idle` 并隐藏两组果实符号，摘空形态循环 `idle` 并隐藏三组，枯死形态用 `dead`。三种浆果丛分别以自己的注册作 bank/build。香蕉丛优先取枯死或枯萎，否则用生长阶段或回落 `tall`，外观由 `empty`、`small`、`normal`、`tall`、`dead` 五个键映射。[状态分流](../../../raw/current/scripts/prefabs/waxed_plants.lua#L14-L30)、[浆果丛工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L42-L64)、[香蕉阶段](../../../raw/current/scripts/prefabs/waxed_plants.lua#L104-L130)、[香蕉丛工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L730-L740)
- 草丛与猴尾草共用 `idle`、`picked`、`idle_dead` 映射和同一个随机色调函数，后者使用 `reeds_monkeytails` build。尖刺灌木也映射到这三个动画，另用自己的 bank/build、构造色调函数和小地图优先级。两种树苗以各自 bank/build 映射 `sway`、`empty`、`idle_dead`，在地面共用树苗显示键和图标。石果灌木丛从父株当前生长阶段取 `stage_1` 至 `stage_4`，用 `idle1` 至 `idle4`，缺少阶段时回落 `stage_1`。[草与树苗映射](../../../raw/current/scripts/prefabs/waxed_plants.lua#L68-L100)、[尖刺灌木映射](../../../raw/current/scripts/prefabs/waxed_plants.lua#L134-L138)、[石果灌木丛映射](../../../raw/current/scripts/prefabs/waxed_plants.lua#L257-L271)、[草与灌木调用](../../../raw/current/scripts/prefabs/waxed_plants.lua#L701-L728)、[猴尾草与石果丛调用](../../../raw/current/scripts/prefabs/waxed_plants.lua#L757-L782)

## 关联机制导航

| 类型／对象 | 如何接入 | 条件与入口 |
|---|---|---|
| `floater`、`inventoryitem` | 浮水由 `MakeInventoryFloatable(inst, unpack(data.floater or {}))` 构造，库存图标使用 `parentprefab` | 浮水设置在两端，库存组件在主模拟。[[reference/components/floater#关键接口]]、[[reference/components/inventoryitem#关键接口]]、[浮水 helper](../../../raw/current/scripts/standardcomponents.lua#L1565-L1583)、[挂载](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L468-L502) |
| `inspectable`、`fuel`、`hauntable` | 共用检视键和燃料值，作祟用基础 `MakeHauntable` | 主模拟。[[reference/components/inspectable#关键接口]]、[[reference/components/fuel#关键接口]]、[[reference/components/hauntable#关键接口]]、[挂载](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L508-L514)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1086-L1090) |
| `deployable`、普通移栽件及 placer | 负责预览和实际落地，蜡封物品沿用原 placer | 原厂参数和普通移栽件见 [[reference/prefabs/berry-bushes|浆果丛和香蕉丛]]、[[reference/prefabs/grass-saplings|草丛和树苗]]、[[reference/prefabs/plantables-remaining|尖刺灌木、石果灌木丛和猴尾草]]。[[reference/components/deployable#关键接口]]、[部署接线](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L516-L524) |
| `waxable`、`beeswax_spray`、`beeswax_spray_fx` | 原植株用喷雾入口，成功替换后生成喷蜡 FX，并让蜡封实体颜色渐变 | 主模拟。[[reference/components/waxable#关键接口]]、[[reference/prefabs/event-and-carnival-gear#防腐喷雾waxspray-目标过滤|防腐喷雾]]、[[reference/prefabs/junk_break_fx|喷蜡特效]]、[FX 与颜色](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L186-L223) |
| 地面 `workable`、`lootdropper`、`inspectable` 与覆盖积雪 | 工作完成分流用上文；积雪设置两端先覆盖符号，在主模拟应用世界状态 | [[reference/components/lootdropper#关键接口]]、[[reference/components/workable#关键接口]]、[工厂装配](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L307-L326)、[主模拟](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L349-L375)、[积雪 helper](../../../raw/current/scripts/standardcomponents.lua#L843-L863) |

## 验证记录

- 整页基线为 Steam buildid `26474873`。Steam buildid `26797476` 局部核对普通浆果丛蜡封库存态三条皮肤、简中键、清皮回调、部署传参和保存的外观覆写。

- 核验范围为 Steam build `26474873` 的十个动态注册、简中显名、注册模板、放置预览、外观配置、挖起、库存、存档和部署执行链。
- 未覆盖皮肤的资源及权限表现、落点引擎边界的实测、石果丛浮水参数表含空位时的引擎行为、其他蜡封宿主的专属后置逻辑。
- 游戏运行未验证。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/plants-and-transplants-index|植株、树木与移植件]]。
