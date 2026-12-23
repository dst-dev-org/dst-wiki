---
title: 自定义植物、多阶段生长与农场播种
created: "2026-12-12"
updated: "2026-12-20"
type: cookbook
summary: 用自定义种子在土堆种下三阶段草株，成熟可采、采后再长，并按需要切换到原版作物的照料、养分与季节结算。
aliases: [自定义植物, 多阶段作物, 采后再生, 农场种子, 施肥与照料, plants-and-farming]
tags: [cookbook, prefab, item, lifecycle, modding, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - mods.lua
  - networking.lua
  - mainfunctions.lua
  - prefabs.lua
  - entityscript.lua
  - simutil.lua
  - consolecommands.lua
  - standardcomponents.lua
  - componentactions.lua
  - actions.lua
  - prefabs/grass.lua
  - prefabs/cutgrass.lua
  - prefabs/seeds.lua
  - prefabs/farm_soil.lua
  - prefabs/farm_plant_defs.lua
  - prefabs/farm_plants.lua
  - prefabs/veggies.lua
  - components/inventoryitem.lua
  - components/inventoryitem_replica.lua
  - components/farmplantable.lua
  - components/growable.lua
  - components/pickable.lua
  - components/witherable.lua
  - components/workable.lua
  - components/farmplantstress.lua
  - components/farmplanttendable.lua
  - components/farmsoildrinker.lua
  - components/farming_manager.lua
  - components/fertilizer.lua
  - components/map.lua
  - languages/chinese_s.po
reliability: verified
validation: source-reviewed
status: active
---

# 自定义植物、多阶段生长与农场播种

## 适用条件

想让玩家在锄好的土堆上播种，先决定收割后保留什么。下面的“再生草”保留原株，由 `growable` 控制两次生长，`pickable` 到成熟才开放采集。若要像胡萝卜植株一样按照料和土壤决定种子、巨型产物，沿用相同的播种入口，把种子指向原版作物即可。两种写法都不改原版种子。

本版土堆用 `farmplantable`，没有找到名为 `farmable` 的原版组件。旧农场设施用的 `plantable`、特定角色直接向地面部署种子的 `deployable` 是另两条路径。[普通种子的三条接线](../../raw/current/scripts/prefabs/seeds.lua#L159-L173) [土堆标签](../../raw/current/scripts/prefabs/farm_soil.lua#L111-L115) [[reference/prefabs/farm-crop-seeds#播种与种植路径|按播种目标选机制]]

## 最小 demo

### 登记新种子与草株

在已有世界模组的 `modinfo.lua` 保留其余配置，确认两端加载同一版。见 [[reference/api/modinfo/fields#运行端与用户配置|运行端声明]]、[客户端加载](../../raw/current/scripts/networking.lua#L347-L355)。

```lua
client_only_mod = false
all_clients_require_mod = true
```

在 `modmain.lua` 顶层合并下段。替换 `my_mod_` 前缀时同步改文件、注册名、名称大写键和测试命令。[模组环境](../../raw/current/scripts/mods.lua#L288-L292) [加载文件](../../raw/current/scripts/mods.lua#L654-L664) [名称读取](../../raw/current/scripts/entityscript.lua#L840-L843)

```lua
PrefabFiles = PrefabFiles or {}
PrefabFiles[#PrefabFiles + 1] = "my_mod_rush"
GLOBAL.STRINGS.NAMES.MY_MOD_RUSH = "再生草"
GLOBAL.STRINGS.NAMES.MY_MOD_RUSH_SEEDS = "再生草种子"
```

### 一颗种子与一株草

新建 `scripts/prefabs/my_mod_rush.lua`。此文件返回两个 Prefab。`crop` 同时决定播种目标和种子依赖。种子单件、不可食用，沿用原版种子的地面动画与物品栏图标。草株前 10 秒显示草茬，再用 20 秒长成，期间以缩小的草丛表示幼株。时长和缩放均为示例值。[接收多个返回值](../../raw/current/scripts/mainfunctions.lua#L188-L201) [依赖参数](../../raw/current/scripts/prefabs.lua#L6-L12) [种子资源](../../raw/current/scripts/prefabs/seeds.lua#L64-L76) [原种动画](../../raw/current/scripts/prefabs/seeds.lua#L145-L150) [草丛资源](../../raw/current/scripts/prefabs/grass.lua#L3-L7) [草茬](../../raw/current/scripts/prefabs/grass.lua#L99-L103)

```lua
local crop = "my_mod_rush"
local seed_assets = { Asset("ANIM", "anim/seeds.zip") }
local plant_assets = {
    Asset("ANIM", "anim/grass.zip"),
    Asset("ANIM", "anim/grass1.zip"),
}

local function seed_fn()
    local inst = CreateEntity()
    inst.entity:AddTransform()
    inst.entity:AddAnimState()
    inst.entity:AddNetwork()
    MakeInventoryPhysics(inst)
    inst.AnimState:SetBank("seeds")
    inst.AnimState:SetBuild("seeds")
    inst.AnimState:PlayAnimation("idle")
    inst.AnimState:SetRayTestOnBB(true)
    MakeInventoryFloatable(inst)

    inst.entity:SetPristine()
    if not TheWorld.ismastersim then
        return inst
    end

    inst:AddComponent("inventoryitem")
    inst.components.inventoryitem:ChangeImageName("seeds")
    inst:AddComponent("farmplantable")
    inst.components.farmplantable.plant = crop
    return inst
end

local function show_stage(inst, stage)
    local scale = stage == 2 and 0.55 or 1
    inst.Transform:SetScale(scale, scale, scale)
    if stage == 3 then
        inst.components.growable:StopGrowing()
        inst.components.pickable:Regen()
    else
        inst.components.pickable:MakeEmpty()
    end
    if stage == 1 then
        inst.AnimState:PlayAnimation("picked")
    else
        inst.AnimState:PlayAnimation("idle", true)
    end
end

local stages = {
    { name = "stubble", fn = show_stage, time = function() return 10 end },
    { name = "young", fn = show_stage, time = function() return 20 end },
    { name = "ripe", fn = show_stage },
}

local function restart(inst)
    local grow = inst.components.growable
    grow:SetStage(1)
    grow:StartGrowing()
end

local function dig_up(inst)
    inst.components.growable:StopGrowing()
    inst:Remove()
end

local function plant_fn()
    local inst = CreateEntity()
    inst.entity:AddTransform()
    inst.entity:AddAnimState()
    inst.entity:AddNetwork()
    inst.AnimState:SetBank("grass")
    inst.AnimState:SetBuild("grass1")
    inst.AnimState:PlayAnimation("picked")
    inst:AddTag("plant")

    inst.entity:SetPristine()
    if not TheWorld.ismastersim then
        return inst
    end

    inst:AddComponent("pickable")
    inst.components.pickable:SetUp("cutgrass", nil, 1)
    inst.components.pickable.onpickedfn = restart

    inst:AddComponent("growable")
    inst.components.growable.stages = stages
    inst.components.growable.growoffscreen = true
    restart(inst)

    inst:AddComponent("workable")
    inst.components.workable:SetWorkAction(ACTIONS.DIG)
    inst.components.workable:SetWorkLeft(1)
    inst.components.workable:SetOnFinishCallback(dig_up)
    return inst
end

return Prefab("my_mod_rush", plant_fn, plant_assets, { "cutgrass" }),
       Prefab("my_mod_rush_seeds", seed_fn, seed_assets, { crop })
```

两端都创建外观、网络实体和种子的漂浮组件。主模拟才挂物品栏、播种、采集、生长与挖掘逻辑。`ChangeImageName` 传 `seeds`，由 replica 拼上 `.tex` 再查图集。改为独立图标时沿用 [[cookbook/new-item#文件与加载|物品骨架]] 的加载位置。[物品物理](../../raw/current/scripts/standardcomponents.lua#L379-L394) [漂浮](../../raw/current/scripts/standardcomponents.lua#L1565-L1575) [图名](../../raw/current/scripts/components/inventoryitem.lua#L470-L472) [图名同步](../../raw/current/scripts/components/inventoryitem_replica.lua#L131-L133) [图集查找](../../raw/current/scripts/simutil.lua#L692-L700) [原版草丛分端](../../raw/current/scripts/prefabs/grass.lua#L221-L237)

### 从土堆到第一次收割

1. **选中土堆**。候选动作要求目标有 `soil` 且无 `NOCLICK`。执行 `PLANTSOIL` 时先从库存取种，再调用 `Plant(target, planter)`。返回失败时动作尝试把种子交还。组件解析到非空目标名后先移除土堆，接着生成植株、定位并发送 `on_planted`，向世界发 `itemplanted`，最后移除种子。生成结果直接用于定位，拼错目标名导致的错误没有自动恢复土堆的分支。[候选](../../raw/current/scripts/componentactions.lua#L1244-L1248) [取种与交还](../../raw/current/scripts/actions.lua#L4735-L4752) [实际播种顺序](../../raw/current/scripts/components/farmplantable.lua#L7-L29)
2. **关掉第二个计时器**。`SetUp(product, regen, number)` 初始设为可采，所以要立即进入第一阶段执行 `MakeEmpty()`。第二参传 `nil`，清空与采后均不另排再生任务。`SetStage` 调该阶段的 `fn(inst, stage, stagedata)`，`StartGrowing()` 取当前阶段的 `time`，正常晋级后组件会继续排下一段或在末段停止。`Regen()` 恢复可采。[初始值](../../raw/current/scripts/components/pickable.lua#L222-L227) [清空](../../raw/current/scripts/components/pickable.lua#L426-L445) [恢复](../../raw/current/scripts/components/pickable.lua#L386-L395) [设置阶段](../../raw/current/scripts/components/growable.lua#L207-L218) [开始计时](../../raw/current/scripts/components/growable.lua#L55-L78) [晋级](../../raw/current/scripts/components/growable.lua#L127-L147)
3. **核对产物**。`pickable` 标签随采集资格更新。正常玩家采集时，组件先生成一份“采下的草”并尝试交给库存，后调 `onpickedfn(inst, picker, loot)`，再清可采状态。本例回调只重启生长。不要补发第二份，也别只看 `PICK` 的布尔结果，该动作调用 `Pick` 后直接返回成功。[标签](../../raw/current/scripts/components/pickable.lua#L1-L6) [候选](../../raw/current/scripts/componentactions.lua#L665-L669) [产物](../../raw/current/scripts/components/pickable.lua#L493-L512) [回调时序](../../raw/current/scripts/components/pickable.lua#L551-L567) [动作](../../raw/current/scripts/actions.lua#L1934-L1953) [译名](../../raw/current/scripts/languages/chinese_s.po#L344695-L344697) [产物注册](../../raw/current/scripts/prefabs/cutgrass.lua#L63)

## 按需求扩展

### 接入原版农场结算

把文件开头的 `crop` 改为 `"farm_plant_carrot"` 并同步改种子显示名。新种子现在种出胡萝卜植株。独立草株仍以原名注册，旧株不随改动转换。收获用原作物掉落表，可能得到原版椭圆形种子，不会自动返还自定义种子。[植株名](../../raw/current/scripts/languages/chinese_s.po#L345300-L345302) [种子名](../../raw/current/scripts/languages/chinese_s.po#L343415-L343417) [按压力与巨型分支选产物](../../raw/current/scripts/prefabs/farm_plants.lua#L344-L361)

若要新增完整品种，先分开核对三处。仅把名字写入定义表不足以得到可玩的作物。

- **数据与植株**。`require("prefabs/farm_plant_defs").PLANT_DEFS` 按蔬菜键组织。模块初始化时补齐 `prefab`、`bank`、`build`、`product`、`product_oversized` 和 `seed` 等。末尾给新键设置的 `__newindex` 只标记 `modded` 并写表。`farm_plants.lua` 在执行时遍历，跳过 `data_only`，其余调用文件内的 `MakePlant`。事后加键不会重跑这次遍历。自行提供植株时按上例显式返回 Prefab，不假定能从模块外调用这个局部工厂。[字段派生](../../raw/current/scripts/prefabs/farm_plant_defs.lua#L254-L270) [写入与导出](../../raw/current/scripts/prefabs/farm_plant_defs.lua#L353-L361) [工厂依赖](../../raw/current/scripts/prefabs/farm_plants.lua#L767-L785) [注册过滤](../../raw/current/scripts/prefabs/farm_plants.lua#L928-L939)
- **种子与收获物**。`veggies.lua` 另遍历 `VEGGIES`，由 `SEEDLESS` 决定是否生成种子与巨型变体。`fn_seeds` 的 `farmplantable.plant` 拼成 `farm_plant_` 加蔬菜键。独立品种还要提供真实存在的产物、种子、资源及需要的变体。[胡萝卜条目](../../raw/current/scripts/prefabs/veggies.lua#L45-L47) [无种子名单](../../raw/current/scripts/prefabs/veggies.lua#L160-L168) [种子目标](../../raw/current/scripts/prefabs/veggies.lua#L514-L520) [多种形态](../../raw/current/scripts/prefabs/veggies.lua#L1086-L1108) [[reference/prefabs/farm-crop-seeds#注册与构造|种子工厂]]
- **阶段与收割**。原版普通植株的 `growable` 还受夜间光照与燃烧状态控制。进入 `full` 前先结算，再按条件判断巨型，开放采集并关闭照料。成熟作物以 `lootdropper` 决定收获，采后移除原株。不要给它直接套用上例的 `restart`。[暂停与恢复](../../raw/current/scripts/prefabs/farm_plants.lua#L31-L51) [初始生长](../../raw/current/scripts/prefabs/farm_plants.lua#L878-L887) [夜间监听](../../raw/current/scripts/prefabs/farm_plants.lua#L914-L918) [成熟](../../raw/current/scripts/prefabs/farm_plants.lua#L514-L533) [采集配置](../../raw/current/scripts/prefabs/farm_plants.lua#L303-L316) [移除](../../raw/current/scripts/components/pickable.lua#L575-L581) [[reference/prefabs/farm-plants#阶段链与生长结算|完整阶段链]]

### 分清照料、施肥和季节

| 需求 | 原版实际结算与扩展位置 |
|---|---|
| 照料一次 | `INTERACT_WITH` 调 `farmplanttendable:TendTo(doer)`。可照料且回调成功才关掉本次资格。作物回调只把 `happiness` 置为无压力。检查点累加有压力的类别，再把已消除的类别复位，下一阶段按阶段表重开照料。[动作](../../raw/current/scripts/actions.lua#L1554-L1563) [开关](../../raw/current/scripts/components/farmplanttendable.lua#L17-L25) [回调](../../raw/current/scripts/prefabs/farm_plants.lua#L115-L118) [计分](../../raw/current/scripts/components/farmplantstress.lua#L55-L68) [发芽](../../raw/current/scripts/prefabs/farm_plants.lua#L457-L466) |
| 施肥与浇水 | 地块施肥用 `MakeDeployableFertilizerPristine` 与 `MakeDeployableFertilizer`，测试农田地皮后将世界点转格坐标，补三项养分，再调 `OnApplied` 处理消耗。阶段结算按实际可扣量扣除和回补，供给不足记压力。水分另算本阶段湿润时长占比，低于阈值记压力。[地块施肥](../../raw/current/scripts/standardcomponents.lua#L1590-L1621) [地皮判定](../../raw/current/scripts/components/map.lua#L185-L187) [肥料消耗](../../raw/current/scripts/components/fertilizer.lua#L30-L47) [养分结算](../../raw/current/scripts/components/farming_manager.lua#L400-L454) [湿润比例](../../raw/current/scripts/components/farmsoildrinker.lua#L32-L38) [[reference/components/farming-manager#阶段养分消费与压力|养分消费]] |
| 改适生季节 | 胡萝卜的 `good_seasons` 包含秋、冬、春。它既用于阶段检查时判断季节压力，也在计算发芽及后续 `GetGrowTime` 时让适季时长乘 0.5。只豁免季节压力不会同步改变这两个计时函数，也不会清除其他压力。[适季表](../../raw/current/scripts/prefabs/farm_plant_defs.lua#L83-L86) [时长](../../raw/current/scripts/prefabs/farm_plants.lua#L364-L383) [检查项](../../raw/current/scripts/prefabs/farm_plants.lua#L199-L216) [检查点](../../raw/current/scripts/prefabs/farm_plants.lua#L223-L254) [[reference/components/farmplantstress#关键接口|压力接口]] |

上述七类压力、饮水与照料由植株工厂分别挂接。再生草仅使用土堆入口，没有这些组件。若只需移植草丛那样的枯萎，先看 [[reference/components/witherable#关键接口|枯萎与恢复]]。自然枯萎检查局部温度、是否淋雨等条件，走可采植物分支时会置贫瘠，复苏后若不再贫瘠会调 `MakeEmpty`。它不负责暂停上例的独立生长计时。需在进入贫瘠时停长、复苏后按设计重新排期，并阻止枯萎中成熟。对目标执行 `FERTILIZE` 另查 `CanBeFertilized`，与给地块补养分分开处理。[原版挂接](../../raw/current/scripts/prefabs/farm_plants.lua#L856-L870) [枯萎](../../raw/current/scripts/components/witherable.lua#L59-L85) [复苏](../../raw/current/scripts/components/witherable.lua#L102-L128) [目标施肥](../../raw/current/scripts/actions.lua#L1813-L1824) [贫瘠或枯萎](../../raw/current/scripts/components/pickable.lua#L251-L253)

## 边界与验证

- **重载**。本例打开 `growoffscreen`。生长中存档记录阶段和取整剩余时间，读档用 `SetStage` 重建外观，再按剩余时间计时。成熟时没有剩余时间，故在成熟回调显式停止构造时已经启动的第一段任务。两组件各自恢复，不能依赖遍历次序。改阶段编号或产品前另做旧档迁移。[离屏调度](../../raw/current/scripts/components/growable.lua#L28-L39) [保存与恢复](../../raw/current/scripts/components/growable.lua#L227-L268) [可采状态](../../raw/current/scripts/components/pickable.lua#L327-L345) [组件加载](../../raw/current/scripts/entityscript.lua#L2000-L2020) [[reference/components/growable#生命周期|计时与休眠]]
- **挖除**。`DIG` 工作量设为 1，完成时停长、移除，不另返种子或草，也不重建土堆。实体移除时会清理事件和挂在自身的待执行任务。若改成可再次部署的根茎，单独实现返还物和部署消费，见 [[cookbook/structures-and-deployables#两条放置路径|部署路径]]。[原版挖掘设置](../../raw/current/scripts/prefabs/farm_plants.lua#L889-L892) [完成回调](../../raw/current/scripts/components/workable.lua#L155-L168) [清理](../../raw/current/scripts/entityscript.lua#L1747-L1758)
- **待执行验收**。在测试世界由有权限的玩家于服务端控制台执行 `c_give("my_mod_rush_seeds", 2)`。主机与远端各播一颗，检查空地无土堆时的拒绝、成功后的物品数、两次阶段变化和两人抢采时实际收到的草。分别在幼株和成熟时保存重载，采后挖除并等过一轮，确认不再生。另起测试档切换胡萝卜路径，对比照料前后与适季、非适季的结算。停用前清理自定义种子及植株，备份后重启两端。[发放命令](../../raw/current/scripts/consolecommands.lua#L486-L505)

核验范围为 Steam buildid 26797476 的加载、土堆播种、阶段与采集、挖除、存读档以及原版农场结算入口。未覆盖自建完整品种的图鉴与随机种池、跨模组兼容和资源实物，未运行游戏。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/cookbook/index|cookbook 场景导航]]。
