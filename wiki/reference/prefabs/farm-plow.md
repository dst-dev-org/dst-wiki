---
title: "耕地机（farm_plow、farm_plow_item）"
created: "2026-11-14"
updated: "2026-12-20"
type: prefab
summary: "耕地机钻孔生成并绑定土堆；成功换地后杂物落点可先使土堆塌陷或破土，收尾只解绑仍绑定的土堆。部署包 CUSTOM 按格部署、共 4 次，放置器显示地块轮廓；含部署三件套共享规则。"
aliases: ["farm_plow", "farm_plow_item", "farm_plow_item_placer", "耕地机", "Garden Digamajig", "犁地机", "部署包", "翻地"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/farm_plow.lua", "prefabs/farm_soil.lua", "components/terraformer.lua", "components/deployable.lua", "components/inventoryitem.lua", "components/inventoryitem_replica.lua", "components/placer.lua", "components/playercontroller.lua", "components/timer.lua", "components/finiteuses.lua", "components/map.lua", "prefabs/gridplacer.lua", "prefabutil.lua", "prefabs/charlie_stage.lua", "prefabs/hedgehound_bush.lua", "prefabs/hound.lua", "standardcomponents.lua", "actions.lua", "componentactions.lua", "bufferedaction.lua", "entityscript.lua", "constants.lua", "tuning.lua", "recipes.lua", "recipes_filter.lua", "worldgen_main.lua", "map/boons.lua", "map/forest_map.lua", "map/object_layout.lua", "screens/redux/scrapbookdata.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: standard
---

# 耕地机（farm_plow、farm_plow_item）

## 快速判断

- 职责与适用：一个文件里两套工厂加一个预览工厂——本体 `farm_plow` 是落地的犁地设施（`terraformer`＋钻孔计时，完成后把整格换成农田土壤再自毁），`farm_plow_item` 是可入栏的部署包（4 次），`farm_plow_item_placer` 是客户端预览。想借鉴"一次性设施＋可回收道具"或"物品→放置器→部署"三段式时读这里。[三注册](../../../raw/current/scripts/prefabs/farm_plow.lua#L362-L364)
- 优先使用：查部署包如何接 `deployable`／自定义门禁／放置器命名读[部署三件套](#部署三件套共享规则主章节)；改犁地时长与碎屑读[注册与构造](#注册与构造)的数值表并配合 [[reference/components/terraformer#关键接口]]；改次数语义读 [[reference/components/finiteuses#关键接口]]；改耗时逻辑本身读[典型接入](#延长或缩短钻孔时长)。
- 重要副作用：钻孔生成并绑定土堆。成功换地后，在采纳的杂物落点先处理附近土堆，可能使其塌陷或破土。成功或失败都发 `finishplowing` 解绑仍绑定的土堆，提前锤拆则使这类土堆塌陷。部署先扣一次，再写供返还的道具存档记录。详见[关键流程](#关键流程钻孔--犁地--返还)及 [[reference/prefabs/farm-soil#农田杂物]]。
- 修改边界：玩法组件都在主模拟装配；但部署包的 `MakeInventoryFloatable` 与 `_custom_candeploy_fn` 在 `SetPristine` 之前执行，客户端实体同样带 floater 和自定义门禁字段，放置器则是非联网的本地实体。本页不展开 `terraformer` 的门禁与地块选择细节、`placer` 的轴对齐逻辑、皮肤与图鉴面板行为。[pristine 分界](../../../raw/current/scripts/prefabs/farm_plow.lua#L212-L216)、[部署包公共段](../../../raw/current/scripts/prefabs/farm_plow.lua#L294-L305)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `farm_plow` | `main_fn`：实体基础＋`SetDeploySmartRadius(1)`＋`MakeObstaclePhysics(inst, 0.5)` → bank／build `farm_plow`、`OverrideSymbol("soil01", …)`、`scrapbook_anim = "idle_place"`、`scrapbook_specialinfo = "FARMPLOW"` → 标签 `scarytoprey` → `SetPristine` 端分界 → 主模拟：`inspectable`、`workable`（HAMMER／1 下）、`timer`、`MakeMediumBurnable(inst, nil, nil, true)`＋`MakeLargePropagator`、`terraformer`（`turf = FARMING_SOIL`、`onterraformfn = OnTerraform`、`plow = true`）、监听 `timerdone`、存读档回调 | 世界设施；不可拾取（无 `inventoryitem`）；建筑类燃料参数 `true` 选 `DefaultBurntStructureFn`（燃尽加 `burnt` 标签而非掉灰烬）。[本体工厂](../../../raw/current/scripts/prefabs/farm_plow.lua#L193-L246)、[结构燃尽](../../../raw/current/scripts/standardcomponents.lua#L178-L188) |
| `farm_plow_item` | `item_fn`：实体基础＋`MakeInventoryPhysics`＋`idle_packed` 动画＋`scrapbook_specialinfo = "FARMPLOW"` → `usedeploystring`＋`tile_deploy` 标签、`MakeInventoryFloatable("small", 0.1, 0.8)`、`_custom_candeploy_fn = can_plow_tile` → `SetPristine` → 主模拟：`inspectable`、`inventoryitem`、`deployable`（`DEPLOYMODE.CUSTOM`＋`ondeploy`）、`finiteuses`（上限＝当前＝`TUNING.FARM_PLOW_USES`，耗尽 `SetOnFinished(inst.Remove)`）、`MakeSmallBurnable`＋`MakeSmallPropagator`＋`MakeHauntableLaunch` | 可拾取部署包；`tile_deploy` 让 DEPLOY 候选走 `DEPLOY_TILEARRIVE`。[部署包工厂](../../../raw/current/scripts/prefabs/farm_plow.lua#L277-L325)、[标签分支](../../../raw/current/scripts/componentactions.lua#L2089-L2110) |
| `farm_plow_item_placer` | `placer_fn`：`CLASSIFIED`／`NOCLICK`／`placer` 标签、`SetCanSleep(false)`、`persists = false` → bank／build `farm_plow` 播 `idle_place`、`SetLightOverride(1)` → `placer.snap_to_tile = true` → 生成 `tile_outline` 子实体并 `LinkEntity` | 非联网客户端预览，走自定义工厂而不是 `MakePlacer`；`snap_to_tile` 让预览吸附地块中心。[预览工厂](../../../raw/current/scripts/prefabs/farm_plow.lua#L333-L360)、[吸附](../../../raw/current/scripts/components/placer.lua#L411-L442) |

数值与时长（tuning 键＋本版实际值，`seg_time = 30` 秒）：

| 键 | 值 | 作用点 |
|---|---|---|
| `FARM_PLOW_USES` | 4 | 部署包 `finiteuses` 上限与初始值 |
| `FARM_PLOW_DRILLING_DURATION` | `seg_time * 0.5`＝15 秒 | `timer:StartTimer("drilling", …)`，到点才 `Terraform` |
| `FARM_PLOW_DRILLING_DEBRIS_MIN／MAX` | 2／4 | 每次犁地的 `farm_soil_debris` 抽取**尝试次数**，不是保底数量；与已生成点距离 <1 的抽取直接跳过 |
| `FARM_PLOW_DRILLING_DIRT_DELAY_BASE_START／END` | 1.5／0.2 秒 | `dirt_anim` 的间隔按进度从 1.5 线性插值到 0.2 |
| `FARM_PLOW_DRILLING_DIRT_DELAY_VAR` | 0.3 秒 | 每个 `dirt_anim` 追加 `math.random() * 0.3` |

[数值表](../../../raw/current/scripts/tuning.lua#L5783-L5790)、[`seg_time`](../../../raw/current/scripts/tuning.lua#L19-L20)、[计时消费](../../../raw/current/scripts/prefabs/farm_plow.lua#L144-L153)

名称核验（简中 `.po` 的 `msgctxt`）：`STRINGS.NAMES.FARM_PLOW`＝耕地机（Garden Digamajig）、`STRINGS.NAMES.FARM_PLOW_ITEM`＝耕地机（同一实显名）；放置器 `farm_plow_item_placer` 无 `NAMES` 键（预览实体不进入名称体系）。检视语 `DESCRIBE.FARM_PLOW`＝方便的地块设备。、配方描述 `RECIPE_DESC.FARM_PLOW_ITEM`＝为你的植物犁一块地。、图鉴特殊说明 `SCRAPBOOK.SPECIALINFO.FARMPLOW`。[NAMES.FARM_PLOW](../../../raw/current/scripts/languages/chinese_s.po#L345384-L345387)、[NAMES.FARM_PLOW_ITEM](../../../raw/current/scripts/languages/chinese_s.po#L345389-L345392)、[DESCRIBE.FARM_PLOW](../../../raw/current/scripts/languages/chinese_s.po#L12499-L12502)、[RECIPE_DESC](../../../raw/current/scripts/languages/chinese_s.po#L359795-L359797)、[SCRAPBOOK.SPECIALINFO](../../../raw/current/scripts/languages/chinese_s.po#L364450-L364452)

获取途径（三条已核验入口，配方不是唯一来源）：

- **配方**：`farm_plow_item`＝木板 3＋绳子 2＋燧石 2，`TECH.SCIENCE_ONE`；挂在 `GARDENING` 制作分类。[配方](../../../raw/current/scripts/recipes.lua#L441)、[分类](../../../raw/current/scripts/recipes_filter.lua#L1209-L1215)
- **世界布景宝箱**：`map/boons.lua` 的 `FarmingBoon` 物品区首项就是 `farm_plow_item`（同一区还放植物登记帽、便便、腐烂食物、鸟粪）。boon 的放置由 `worldgen_main.AddSetPeices` 负责：默认档 `MULTIPLY.default = 1`，抽取次数是 `math.random(floor(3*1), ceil(8*1))`＝3～8 次，每次再随机选一个 boon 布局；把世界选项的 boons 调成 `never` 则整段跳过。[FarmingBoon](../../../raw/current/scripts/map/boons.lua#L105-L114)、[抽取](../../../raw/current/scripts/worldgen_main.lua#L368-L373)、[倍率表](../../../raw/current/scripts/map/forest_map.lua#L86-L94)、[随机布局](../../../raw/current/scripts/worldgen_main.lua#L263-L283)
- **舞台奖励**：`charlie_stage` 的 `REWARDPOOL` 中 `farmer` 一行含 `farm_plow_item`；表演完成且未 `skip_hound_spawn` 时随机抽一行，该行三项（`name` 字段不进 `ipairs`）先由 `hedgehound_bush` 挂载、化成 `hedgehound` 后各带一项，击杀带 `farm_plow_item` 的那只才掉。[奖励池](../../../raw/current/scripts/prefabs/charlie_stage.lua#L154-L162)、[发放](../../../raw/current/scripts/prefabs/charlie_stage.lua#L172-L181)、[灌木转猎犬](../../../raw/current/scripts/prefabs/hedgehound_bush.lua#L45-L69)、[猎犬死亡掉落](../../../raw/current/scripts/prefabs/hound.lua#L863-L869)

## 部署三件套（共享规则主章节）

本批其它"物品→放置器→部署"页面（陷阱、荆棘陷阱、蜜蜂地雷等）引用本节，只写自身差异。

1. **可入栏物**：`inventoryitem` 让物品能进背包；`deployable` 额外加 `deployable` 标签（构造时自动加）。是否真的能"放下去"由 `deployable.mode` 决定，模式枚举 `DEPLOYMODE`（`DEFAULT = 1`、`TURF = 3`、`PLANT = 4`、`WALL = 5`、`WATER = 6`、`CUSTOM = 7`，与 `MAST` 同值）。[枚举](../../../raw/current/scripts/constants.lua#L2214-L2225)、[组件构造](../../../raw/current/scripts/components/deployable.lua#L31-L53)
2. **预览实体名**：客户端不读固定字段，而是按 `inventoryitem_replica:GetDeployPlacerName()` 取名——`usegridplacer` 为真返回 `"gridplacer"`，否则返回 `inst.overridedeployplacername` 或 `inst.prefab.."_placer"`；`playercontroller` 用这个名字 `SpawnPrefab` 并在物品换手／换肤时重建。所以 `farm_plow_item` → `farm_plow_item_placer` 是**命名约定**，不是数组声明。[取名](../../../raw/current/scripts/components/inventoryitem_replica.lua#L360-L368)、[生成与销毁](../../../raw/current/scripts/components/playercontroller.lua#L2897-L2927)
3. **预览门禁与预览形态**：预览实体自己不带 `inventoryitem`，判定来自 `placer.testfn` 回调——`Placer:TestCanBuild()` 在 `override_testfn` 为空时以 `(inst:GetPosition(), inst:GetRotation())` 调它并取两个返回值（可建／鼠标遮挡）；部署流程由 `playercontroller` 在生成预览时给每个 deployplacer 装一个 testfn，内部转调物品的 `replica.inventoryitem:CanDeploy`；`CUSTOM` 分支在客户端也直接调物品上的 `_custom_candeploy_fn`（该字段在 pristine 前赋值），不是读服务端组件。吸附方式按字段名区分（注意不是 `snap_to_grid`）：`snap_to_tile` 吸到地块中心、`snaptogrid` 做整格取整、`snap_to_meters` 做米级取整、`snap_to_boat_edge` 吸船边、`snap_to_half_tile` 用陷阱专用点算中心；它们是同一条 `elseif` 链上的互斥分支（源码两处分支（无手柄 L413-L433、手柄 L453-L472）的次序都是 snap_to_tile → snap_to_meters → snaptogrid → snap_to_boat_edge → snap_to_half_tile），命中一个就不再往下判。原版另有一个通用工厂 `MakePlacer(name, bank, build, anim, …)`（它写的是 `placer.snaptogrid` 与 `placer.snap_to_meters`），本页的 `farm_plow_item_placer` 属于自己写的特例（要挂 `tile_outline` 子实体、直接置 `snap_to_tile`）。[测试回调](../../../raw/current/scripts/components/placer.lua#L231-L242)、[吸附分支](../../../raw/current/scripts/components/placer.lua#L403-L442)、[部署预览 testfn](../../../raw/current/scripts/components/playercontroller.lua#L2914-L2925)、[`MakePlacer` 字段](../../../raw/current/scripts/prefabutil.lua#L31-L33)、[`tile_outline` 注册](../../../raw/current/scripts/prefabs/gridplacer.lua#L348)
4. **落点判定**：`Deployable:CanDeploy` 先过 `IsDeployable`（`restrictedtag`、骑乘只允许 `complexprojectile`、手持浮标只允许 `boatbuilder`），再按模式分派；`CUSTOM` 分支直接调 `inst._custom_candeploy_fn(inst, pt, mouseover, deployer, rot)`，这个字段是**物品侧**的约定（赋值必须早于 `SetPristine` 才在客户端可用），不设则退回旧的 MAST 判定。replica 在主模拟有 `deployable` 组件时直接转发；纯客户端按模式各自判，`ANYWHERE` 只查 `IsPassableAtPoint`，服务端还带平台半径与船边距参数，两端结果可能不同。[分派](../../../raw/current/scripts/components/deployable.lua#L89-L130)、[副本同规则](../../../raw/current/scripts/components/inventoryitem_replica.lua#L327-L353)
5. **执行顺序**：`ACTIONS.DEPLOY.fn` 先 `CanDeploy` 复检，不通过直接返回失败；通过后按物品分三路——有 `complexprojectile` 就从背包 `DropItem` 并 `Launch`（不调 `deployable:Deploy`）；`deployable.keep_in_inventory_on_deploy` 为真则保留物品直接 `Deploy`；其余从背包／容器 `RemoveItem` 后 `Deploy`，失败才 `GiveItem` 放回。`Deploy` 内再判一次 `CanDeploy`，然后调用 `ondeploy`（原注释明确"物品可能已在 ondeploy 内被移除"），最后给部署者推 `deployitem`。客户端候选在 `CLIENT_REQUESTED_ACTION` 是三种部署动作时先收下，留给执行端复检。[动作](../../../raw/current/scripts/actions.lua#L1608-L1642)、[`Deploy`](../../../raw/current/scripts/components/deployable.lua#L132-L147)、[客户端候选](../../../raw/current/scripts/componentactions.lua#L2093-L2099)
6. **消耗与回收**：部署动作本身**不扣任何耐久**，扣次是 `ondeploy` 自己写的（本页是 `finiteuses:Use(1)`）；`OnUsedAsItem` 只在动作成功后才按 `SetConsumption` 结算，两条路径不要混。耗尽语义见 [[reference/components/finiteuses]]。[扣次](../../../raw/current/scripts/components/finiteuses.lua#L85-L87)、[成功后才回调](../../../raw/current/scripts/bufferedaction.lua#L22-L37)
7. **间距**：`SetDeploySmartRadius(radius)` 同时写**两个**不同的地方，不能只看实参。① 实体自身字段 `deploy_smart_radius = 1`，② 调 `TheWorld.Map:RegisterDeploySmartRadius(radius)` 往全局累加器写 `radius + DEPLOYSPACING_RADIUS[DEPLOYSPACING.LARGE] / 2` 并取全表最大值——`LARGE = 4.0`，所以本体实参 1 实际登记的是 `1 + 2.0 = 3.0`，不是 1.0。两者用途不同：实体字段在 `IsNearOther` 里参与两两间距（`other.deploy_smart_radius + (min_spacing or sqrt(min_spacing_sq)) / 2`），全局值则决定 `IsDeployPointClear` 的 `FindEntities` 查询半径下限（`math.max(DEPLOY_EXTRA_SPACING, min_spacing)`）。`SetDeployExtraSpacing` 共享同一个全局累加器，但**不加** LARGE/2 偏移（只取 `max(spacing, 旧值)`），所以两者混用时的登记值不等价。本体实参 1 的这段登记只服务通用间距判定；耕地机的按格门禁不读它，犁地阶段的 `terraform_extra_spacing` 也是另一套（`SetTerraformExtraSpacing`／`TERRAFORM_EXTRA_SPACING`）。[登记](../../../raw/current/scripts/entityscript.lua#L861-L870)、[聚合与偏移](../../../raw/current/scripts/components/map.lua#L14-L23)、[`LARGE` 档位](../../../raw/current/scripts/constants.lua#L2253-L2262)、[两两判定](../../../raw/current/scripts/components/map.lua#L244-L261)、[查询半径](../../../raw/current/scripts/components/map.lua#L263-L283)、[`SetDeployExtraSpacing`](../../../raw/current/scripts/entityscript.lua#L852-L859)、[terraform 间距](../../../raw/current/scripts/entityscript.lua#L872-L880)

## 关键流程：钻孔 → 犁地 → 返还

1. 本体在主模拟构造末尾用 `DoTaskInTime(0, StartUp)` 起播 `drill_pre`；`animover` 触发 `DoDrilling`：播 `drill_loop`＋循环音，**只有当前没有 `drilling` 计时**时才用 `TUNING.FARM_PLOW_DRILLING_DURATION`（15 秒）开表；已有计时则只按余量推算 `fx_time`，不重开。随后错峰排 4 个 `dirt_anim`（4 个象限各一次）。[启动](../../../raw/current/scripts/prefabs/farm_plow.lua#L167-L173)、[钻孔](../../../raw/current/scripts/prefabs/farm_plow.lua#L138-L153)
2. `dirt_anim` 按进度计算下一轮延迟。径向偏移平方和超过 `0.75²` 且 `CanTillSoilAtPoint(_x, 0, _z, true)` 通过时，先处理附近土堆，再生成 `farm_soil` 并 `SetPlowing(inst)`。土堆绑定本体的 `onremove` 和 `finishplowing`，结果见下方收尾与锤拆分支。[土堆生成](../../../raw/current/scripts/prefabs/farm_plow.lua#L104-L136)、[绑定](../../../raw/current/scripts/prefabs/farm_soil.lua#L59-L74)
3. 计时到点 `timerdone` 只认 `data.name == "drilling"`：有 `terraformer` 就 `Terraform(inst:GetPosition())`；返回 false 或没有组件则直接 `Finished`。[到点](../../../raw/current/scripts/prefabs/farm_plow.lua#L155-L165)
4. `Terraform` 通过 `CanPlowAtPoint`（可种植陆地、非 `GROUND_HARD`、`terraform_extra_spacing` 净空）才换地。`OnTerraform` 抽点 2～4 次，过近跳过，采纳的每个落点先 `CollapseSoilAtPoint` 再生成杂物。附近土堆可能因 `collapsesoil` 塌陷并解绑，或因 `breaksoil` 破土并保留绑定。随后放 4 个 `dirt_puff` 并调用 `Finished`，返回组件后再向本体推 `onterraform`。此处未传 doer。[组件](../../../raw/current/scripts/components/terraformer.lua#L12-L48)、[门禁](../../../raw/current/scripts/components/map.lua#L148-L160)、[抽点](../../../raw/current/scripts/prefabs/farm_plow.lua#L81-L102)、[土堆事件](../../../raw/current/scripts/components/map.lua#L177-L183)、[事件结果](../../../raw/current/scripts/prefabs/farm_soil.lua#L22-L57)
5. `Finished` 按记录返还道具，禁拾取并播 `collapse`、放一个 `dirt_puff`，`animover` 后恢复 `idle_packed` 与拾取。无记录则出 `collapse_small`。成功或失败到此都先发 `finishplowing`，当时仍绑定的土堆解绑，只有无 `NOBLOCK` 的恢复可点。本体随后移除，已解绑的土堆收不到该次 `onremove` 的塌陷回调。[收尾](../../../raw/current/scripts/prefabs/farm_plow.lua#L42-L68)、[解绑](../../../raw/current/scripts/prefabs/farm_soil.lua#L33-L41)
6. 锤拆（HAMMER，1 下）生成 `collapse_small`，按存档记录返还道具后直接移除本体，仍绑定的土堆收到 `onremove` 后塌陷。土堆摘 `soil` 并停止保存，已有 `NOBLOCK` 的播 `collapse_remove`，其余补 `NOCLICK`／`NOBLOCK` 后播 `till_remove`。`animover` 时删除。[锤拆](../../../raw/current/scripts/prefabs/farm_plow.lua#L28-L40)、[塌陷](../../../raw/current/scripts/prefabs/farm_soil.lua#L33-L57)
7. 存读档：本体只存 `deploy_item`（道具的完整存档记录）；`timer` 组件另行存 `timeleft`／`initial_time`，载入后若 `drilling` 计时还在就取消旧的启动任务并重播钻孔（读余量、不按新常量重开），避免读档后停在 `drill_pre`。[存读档](../../../raw/current/scripts/prefabs/farm_plow.lua#L175-L191)、[计时存档](../../../raw/current/scripts/components/timer.lua#L122-L142)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：terraformer | 本体挂载；`turf = FARMING_SOIL`、`plow = true`、`onterraformfn = OnTerraform` | 主模拟；`plow` 改走 `CanPlowAtPoint` | [[reference/components/terraformer#关键接口]]；[配置](../../../raw/current/scripts/prefabs/farm_plow.lua#L230-L233) |
| 组件：deployable | 部署包挂载；`DEPLOYMODE.CUSTOM`＋`ondeploy`，门禁函数写在物品的 `_custom_candeploy_fn` | 主模拟设值，replica 镜像模式与门禁 | [[reference/components/deployable#关键接口]]；[接线](../../../raw/current/scripts/prefabs/farm_plow.lua#L311-L313)、[门禁函数](../../../raw/current/scripts/prefabs/farm_plow.lua#L261-L275) |
| 组件：finiteuses | 上限＝当前＝4，耗尽 `inst.Remove` | 部署包专属；本体无次数组件 | [[reference/components/finiteuses#关键接口]]；[接线](../../../raw/current/scripts/prefabs/farm_plow.lua#L315-L318) |
| 组件：workable／timer | 本体锤拆（HAMMER／1 下）与钻孔计时 | 主模拟；`timer` 另参与存读档判断 | [[reference/components/workable#关键接口]]、[[reference/components/timer#关键接口]]；[接线](../../../raw/current/scripts/prefabs/farm_plow.lua#L220-L239) |
| 组件：inventoryitem／inspectable | 部署包可入栏、两形态可检视 | 主模拟 | [[reference/components/inventoryitem#关键接口]]、[[reference/components/inspectable#关键接口]]；[部署包](../../../raw/current/scripts/prefabs/farm_plow.lua#L307-L309)、[本体](../../../raw/current/scripts/prefabs/farm_plow.lua#L218) |
| helper：可燃／蔓延／漂浮／作祟 | 本体 `MakeMediumBurnable(inst, nil, nil, true)`＋`MakeLargePropagator`；部署包 `MakeSmallBurnable`＋`MakeSmallPropagator`＋`MakeInventoryFloatable("small", 0.1, 0.8)`＋`MakeHauntableLaunch` | 本体用结构燃尽回调（只加 `burnt`），部署包用默认燃尽（掉灰烬） | [[reference/components/burnable#关键接口]]、[[reference/components/floater#关键接口]]；[本体](../../../raw/current/scripts/prefabs/farm_plow.lua#L227-L228)、[部署包](../../../raw/current/scripts/prefabs/farm_plow.lua#L297-L322) |
| 动作：`ACTIONS.DEPLOY`／`DEPLOY_TILEARRIVE` | 部署包带 `tile_deploy` 标签，候选选 `DEPLOY_TILEARRIVE`（自定义到达判定：必须站在目标格内）；`strfn` 因 `usedeploystring` 返回 `"DEPLOY"` 台词 | 服务端结算；客户端同规则出候选 | [[reference/components/deployable#关键接口]]；[动作定义](../../../raw/current/scripts/actions.lua#L406-L408)、[到达判定](../../../raw/current/scripts/actions.lua#L121-L130)、[台词](../../../raw/current/scripts/actions.lua#L1644-L1661) |
| 关联 Prefab：`farm_soil` | `dirt_anim` 生成并 `SetPlowing`；`prefabs` 数组声明依赖 | 生成条件是 `CanTillSoilAtPoint(…, true)` | [[reference/prefabs/farm-soil#土堆]]；[生成](../../../raw/current/scripts/prefabs/farm_plow.lua#L119-L129)、[声明](../../../raw/current/scripts/prefabs/farm_plow.lua#L14-L19) |
| 关联 Prefab：`farm_soil_debris` | 换地后抽点 2～4 次，过近跳过；采纳落点先处理附近土堆再生成杂物 | 可挖除、尝试掉落，计入作物 `killjoys` 压力候选 | [[reference/prefabs/farm-soil#农田杂物]]；[抽点生成](../../../raw/current/scripts/prefabs/farm_plow.lua#L86-L94) |
| 关联 Prefab：`dirt_puff`／`collapse_small`／`tile_outline` | 扬尘、拆除 FX、地块轮廓 | 犁地／回收及预览各用对应的表现实体 | [完成扬尘](../../../raw/current/scripts/prefabs/farm_plow.lua#L96-L101)、[拆除表现](../../../raw/current/scripts/prefabs/farm_plow.lua#L28-L40)、[`tile_outline`](../../../raw/current/scripts/prefabs/gridplacer.lua#L348) |
| 数据：`SCRAPBOOK.SPECIALINFO.FARMPLOW` | 两形态共用同一图鉴说明键 | 图鉴面板行为未展开 | [[reference/components/inspectable]]；[本体](../../../raw/current/scripts/prefabs/farm_plow.lua#L208)、[部署包](../../../raw/current/scripts/prefabs/farm_plow.lua#L292) |
| 资源：`anim/farm_plow.zip`＋`anim/farm_soil.zip` | 本体与部署包共用 `farm_plow` bank／build，本体额外覆盖 `soil01` 符号 | 声明即使用 | [assets](../../../raw/current/scripts/prefabs/farm_plow.lua#L3-L12)、[符号覆盖](../../../raw/current/scripts/prefabs/farm_plow.lua#L204-L208) |

## 典型接入

### 延长或缩短钻孔时长

- 前提与选择：改 `TUNING.FARM_PLOW_DRILLING_DURATION` 只影响**尚未开表**的钻孔——`DoDrilling` 仅在 `TimerExists("drilling")` 为假时用这个键 `StartTimer`；不必改 prefab。
- 生效与撤销：已有计时（含存档恢复的）不会重开，到点时刻按 `timeleft` 的剩余走；新常量只参与 `fx_time` 与 `t` 的分母，视觉节奏可能跳变而完成时刻不变。停用模组后新计时恢复 15 秒。
- 原版依据：完成只由 `timerdone` 的 `drilling` 触发；`t = math.min(1, timer / TUNING.FARM_PLOW_DRILLING_DURATION)` 只封顶不封底，已有计时若新常量小于**剩余**时长（`fx_time = 新时长 − GetTimeLeft("drilling")` 为负），`t` 为负、扬尘间隔会大于 1.5 秒起点；例如旧 15 秒已过 2 秒、剩 13 秒，新改 5 秒时 `fx_time=-8`。[开表](../../../raw/current/scripts/prefabs/farm_plow.lua#L144-L153)、[插值](../../../raw/current/scripts/prefabs/farm_plow.lua#L131-L136)、[计时恢复](../../../raw/current/scripts/components/timer.lua#L122-L142)

```lua
-- modmain.lua（模组环境）：把一次犁地压缩到 5 秒
GLOBAL.TUNING.FARM_PLOW_DRILLING_DURATION = 5
```

- 调整与验证：单位是秒；`dirt_anim` 的 `delay` 由 1.5→0.2 的插值基值加 `math.random() * 0.3`，没有额外上限；时长设得比 1.5 秒基值还短时，第一次扬尘仍按 `t=0` 的 1.5 秒起算并排下一次，但计时到点会先 `Finished`，后续扬尘不一定来得及跑。

### 把部署包改成 10 次并保持"最后一次不返还"的原版语义

- 前提与选择：`finiteuses` 在主模拟构造尾部设值，`AddPrefabPostInit` 晚于工厂执行，直接覆盖即可；本体与部署包的返还链只读存档记录，不需要另接回调。
- 生效与撤销：新造实体按 10 次；载入时 `finiteuses` 只在存档写了 `uses` 时恢复剩余（满次实体没有该字段，会保留 postinit 的 10 次），`SetMaxUses(10)` 同时把上限改成 10。停用后新造实体恢复 4 次。
- 原版依据：`SetMaxUses`／`SetUses` 是 `farm_plow.lua` 自己的用法，`SetOnFinished(inst.Remove)` 决定最后一次部署后不再有道具可返还。[原用法](../../../raw/current/scripts/prefabs/farm_plow.lua#L315-L318)、[耗尽](../../../raw/current/scripts/components/finiteuses.lua#L64-L79)

```lua
-- modmain.lua（模组环境）
AddPrefabPostInit("farm_plow_item", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    local finiteuses = inst.components.finiteuses
    if finiteuses ~= nil then
        finiteuses:SetMaxUses(10)
        finiteuses:SetUses(10)
    end
end)
```

- 调整与验证：`Use(1)` 发生在 `ondeploy` 里、`GetSaveRecord()` 之前；初始剩余 M 时，第 k 次部署返还 `max(M−k, 0)` 次的道具。第 M 次部署 `Use(1)` 直接把道具移除，本体拿不到记录，最终只出 `collapse_small`，所以末次不返还。

## 常见陷阱与限制

- **误区：部署包最后 1 次部署也会掉回一个 0 次道具**。`item_ondeploy` 先 `finiteuses:Use(1)`，耗尽回调 `inst.Remove` 让物品失效，随后的 `if inst:IsValid()` 才写存档记录——最后一次部署的本体 `deploy_item_save_record` 为 nil，收尾只生成 `collapse_small`。[部署](../../../raw/current/scripts/prefabs/farm_plow.lua#L248-L259)
- **边界：本体不可拾取**。`main_fn` 全程没有 `inventoryitem`，移除本体的唯一途径是钻孔自然结束或锤拆（1 下 HAMMER）。[工厂](../../../raw/current/scripts/prefabs/farm_plow.lua#L193-L246)
- **边界：烧掉本体不等于烧掉道具**。本体用 `MakeMediumBurnable(inst, nil, nil, true)` 走结构燃尽（加 `burnt` 标签、保留 HAMMER 工作量 1），`onhammered` 没有 `burnt` 分支，锤掉仍按存档记录返还部署包、不掉灰烬。[结构燃尽](../../../raw/current/scripts/standardcomponents.lua#L52-L58)、[锤拆](../../../raw/current/scripts/prefabs/farm_plow.lua#L28-L40)
- **边界：落点门禁只认"可种植、不是农田土壤、同格无阻挡实体"**。`can_plow_tile` 要求 `CanPlantAtPoint` 为真、当前不是 `FARMING_SOIL`，且本格没有除自己／部署者之外的实体；豁免看的是实体标签（`NOBLOCK`／`locomotor`／`NOCLICK`／`FX`／`DECOR`），不是物理类型，也不查间距。部署时判一次，犁地时 `CanPlowAtPoint` 再查可种植与 `terraform_extra_spacing`，两处条件不同。[部署门禁](../../../raw/current/scripts/prefabs/farm_plow.lua#L261-L275)、[犁地门禁](../../../raw/current/scripts/components/map.lua#L148-L160)
- **边界：`tile_deploy` 改变的是动作与到达判定**，不是部署模式；预览仍按 `_placer` 命名约定取名。本体 `SetDeploySmartRadius(1)` 在全局累加器里登记的是 `1 + LARGE/2 = 3.0`（详见[部署三件套](#部署三件套共享规则主章节)第 7 条），这个值只服务通用间距判定（部署净空／两两间距及 `CanTillSoilAtPoint` 的净空查询）；耕地机的按格部署门禁不读它，犁地阶段的 `terraform_extra_spacing` 是另一套登记。
- **未核验**：`placer_invalid_fn`（提示玩家不能在此建造）在本文件里定义后没有赋给任何 `placer` 字段，实际不会触发；这一"死函数"是源码观察，不是可用接口。[定义](../../../raw/current/scripts/prefabs/farm_plow.lua#L327-L331)

## 验证记录

- 源码审阅：2026-11-16，steam-buildid 26474873。逐行读完 `prefabs/farm_plow.lua`（365 行，三工厂＋犁地／钻孔／存读档）与 `components/terraformer.lua` 全文；核验 `deployable` 的模式分派与 `Deploy` 顺序、`inventoryitem_replica` 的放置器取名、`playercontroller` 的预览生成／销毁、`placer` 的四种吸附分支与 `tile_outline` 注册、`Map` 的 `CanPlowAtPoint`／`CanPlantAtPoint`／`CollapseSoilAtPoint`／`CanTillSoilAtPoint`、`timer` 的 `timerdone` 事件名、`finiteuses` 的 `Use`／`SetUses`／`OnFinished`、`farm_soil` 的 `SetPlowing`／`onremove`／`finishplowing` 协作、`bufferedaction` 的成功后回调顺序、`DEPLOY` 与 `DEPLOY_TILEARRIVE` 的动作定义与台词、`worldgen_main` 的 boon 抽取、`charlie_stage` 奖励池与 `hedgehound_bush` 转猎犬、两条配方入口、tuning 五个键与 `seg_time`。
- 名称核验：`chinese_s.po` 的 `NAMES.FARM_PLOW`／`NAMES.FARM_PLOW_ITEM` 均为"耕地机"；`NAMES.FARM_PLOW_ITEM_PLACER` 与 `NAMES.FARM_PLOW_PLACER` 均无条目（放置器不参与名称体系）。
- 否定断言范围：`farm_plow` 不可入栏——判定依据是完整读取该工厂（`main_fn` L193-L246）后确认：全文件只有 `item_fn` 里的 L309 一处 `AddComponent("inventoryitem")`，本体工厂从未调用它，也没有经由 helper 间接获得（`MakeInventoryPhysics` 只加物理体）；部署包"不堆叠／不装备"依据是 `item_fn`（L277-L325）完整读取无 `stackable`／`equippable`，且全文件检索这两个标识符为 0 命中，非仅凭搜索。
- 2026-11-28 在 26797476 定向核验土堆与杂物生成及交互。五处简中 PO 锚点与旧版一致。整页仍按 26474873 核验范围标记。
- 游戏运行：未运行。未覆盖：动画包内部、多人同时部署的抢占、`farm_soil` 土堆外观与塌陷观感、`tile_outline` 视觉；27519578 引用迁移沿用（ALL）。

## 相关链接

- 组件：[[reference/components/terraformer]]、[[reference/components/deployable]]、[[reference/components/finiteuses]]、[[reference/components/placer]]、[[reference/components/farmtiller]]
- 同批与相邻页：[[reference/prefabs/farm-hoe]]（同一套农田工具族的 TILL 入口）、[[reference/prefabs/fumarole-tools]]、[[reference/prefabs/turfs]]（另一套"物品→地块"部署）、[[index/reference/prefabs/farming-and-planting-index]]
- 索引：[[index/reference/prefabs/tools-field-index]]、[[index/reference/prefabs/index]]

返回 [[index/reference/prefabs/farming-and-planting-index|农业、栽种与地皮]]、[[index/reference/prefabs/index|Prefab 索引]]。
