---
title: 海洋漂浮道具、船上交互与海钓扩展
created: "2026-12-12"
updated: "2026-12-20"
type: cookbook
summary: 制作可漂浮、检查时识别所在船只的单次鱼饵，接入海钓竿并调整对泥鱼的吸引力，沿鱼群生成、上钩与落点核对收获。
aliases: [海洋道具, 船上交互, 自定义海钓鱼饵, 海鱼生成权重, 漂浮与落水, ocean-and-fishing]
tags: [cookbook, item, prefab, lifecycle, modding, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - mods.lua
  - networking.lua
  - mainfunctions.lua
  - prefabs.lua
  - entityscript.lua
  - consolecommands.lua
  - standardcomponents.lua
  - ocean_util.lua
  - componentactions.lua
  - actions.lua
  - containers.lua
  - tuning.lua
  - prefabs/seeds.lua
  - prefabs/boat.lua
  - prefabs/oceanfishingrod.lua
  - prefabs/oceanfishinglure.lua
  - prefabs/oceanfishingbobber.lua
  - prefabs/oceanfishdef.lua
  - prefabs/oceanfish.lua
  - prefabs/forest.lua
  - prefabs/schoolherd.lua
  - brains/oceanfishbrain.lua
  - stategraphs/SGoceanfish.lua
  - stategraphs/SGwilson.lua
  - components/inspectable.lua
  - components/map.lua
  - components/container.lua
  - components/inventoryitem.lua
  - components/inventoryitem_replica.lua
  - components/floater.lua
  - components/walkableplatform.lua
  - components/drownable.lua
  - components/oceanfishingtackle.lua
  - components/oceanfishingrod.lua
  - components/oceanfishingrod_replica.lua
  - components/oceanfishinghook.lua
  - components/oceanfishable.lua
  - components/schoolspawner.lua
  - components/specialeventsetup.lua
  - languages/chinese_s.po
reliability: verified
validation: source-reviewed
status: active
---

# 海洋漂浮道具、船上交互与海钓扩展

## 适用条件

给已有世界模组加一件“泥鱼饵”。丢进普通海面能漂，在甲板上检查能辨认是否同船，装进原版海钓竿后沿用种子饵参数，将对泥鱼的引力乘二。示例不改原版竿、鱼种表或鱼群密度。需要换浮标、调鱼群或处理沉船时，再沿对应分支展开。[海钓竿名](../../raw/current/scripts/languages/chinese_s.po#L349160-L349162) [泥鱼名](../../raw/current/scripts/languages/chinese_s.po#L349170-L349172)

先分清三种对象。松散道具的 `floater` 负责水面表现，竿内物品的 `oceanfishingtackle` 提供钓具数据，抛出去后水上的浮标实体持有 `oceanfishable` 和 `oceanfishinghook`。直接把鱼饵扔进海里不会启动竿的钓鱼流程。[漂浮组件](../../raw/current/scripts/standardcomponents.lua#L1565-L1583) [钓具数据](../../raw/current/scripts/components/oceanfishingtackle.lua#L19-L31) [浮标组件](../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L223-L235)

## 最小 demo

### 两端加载同一份道具

在已有 `modinfo.lua` 中确认以下两项，保留其余配置。见 [[reference/api/modinfo/fields#运行端与用户配置|运行端声明]]、[客户端启用](../../raw/current/scripts/networking.lua#L347-L355)。

```lua
client_only_mod = false
all_clients_require_mod = true
```

将下段并入 `modmain.lua` 顶层。改 `my_mod_` 时同步改文件名、注册名、大写显示名键和测试命令。[全局入口](../../raw/current/scripts/mods.lua#L288-L292) [加载返回值](../../raw/current/scripts/mainfunctions.lua#L188-L201) [构造参数](../../raw/current/scripts/prefabs.lua#L6-L12) [加载文件](../../raw/current/scripts/mods.lua#L654-L664) [名称读取](../../raw/current/scripts/entityscript.lua#L840-L843)

```lua
PrefabFiles = PrefabFiles or {}
PrefabFiles[#PrefabFiles + 1] = "my_mod_bait"
GLOBAL.STRINGS.NAMES.MY_MOD_BAIT = "泥鱼饵"
```

### 可漂浮的单次鱼饵

新建 `scripts/prefabs/my_mod_bait.lua`。原版种子提供地面动画、物品栏图标和抛竿时的饵图。替换美术时，地面 `bank/build`、图名和挂钩用的 `build/symbol` 要分别处理。`charm_mod_fn` 是钩端调用的倍率函数，本例只对世界态泥鱼返回 2，其他情况返回 1。[原版资源](../../raw/current/scripts/prefabs/seeds.lua#L4-L8) [种子外观](../../raw/current/scripts/prefabs/seeds.lua#L64-L76) [饵图与数据](../../raw/current/scripts/prefabs/seeds.lua#L159-L163) [原版倍率接线](../../raw/current/scripts/prefabs/oceanfishinglure.lua#L22) [图名同步](../../raw/current/scripts/components/inventoryitem_replica.lua#L131-L133)

```lua
local assets = {
    Asset("ANIM", "anim/seeds.zip"),
    Asset("ANIM", "anim/oceanfishing_lure_mis.zip"),
}

local function charm_modifier(fish)
    return fish ~= nil and fish.prefab == "oceanfish_medium_1" and 2 or 1
end

local function describe(inst, viewer)
    local boat = viewer ~= nil and viewer:GetCurrentPlatform() or nil
    if boat ~= nil and boat:IsValid() and boat:HasTag("boat")
        and boat.components.walkableplatform ~= nil then
        if inst:GetCurrentPlatform() == boat then
            return "饵和我在同一条船上。"
        end
        return "我在船上，饵却不在这条船上。"
    end
    return "可以装进海钓竿的鱼饵槽（第 2 格）。"
end

local function fn()
    local inst = CreateEntity()
    inst.entity:AddTransform()
    inst.entity:AddAnimState()
    inst.entity:AddNetwork()
    MakeInventoryPhysics(inst)
    inst.AnimState:SetBank("seeds")
    inst.AnimState:SetBuild("seeds")
    inst.AnimState:PlayAnimation("idle")
    inst.AnimState:SetRayTestOnBB(true)
    inst:AddTag("oceanfishing_lure")
    MakeInventoryFloatable(inst, "small", 0.05, 0.8)

    inst.entity:SetPristine()
    if not TheWorld.ismastersim then
        return inst
    end

    inst:AddComponent("inventoryitem")
    inst.components.inventoryitem:ChangeImageName("seeds")
    inst:AddComponent("inspectable")
    inst.components.inspectable.descriptionfn = describe

    inst:AddComponent("oceanfishingtackle")
    inst.components.oceanfishingtackle:SetupLure({
        build = "oceanfishing_lure_mis",
        symbol = "hook_seeds",
        single_use = true,
        lure_data = TUNING.OCEANFISHING_LURE.SEED,
        fns = { charm_mod_fn = charm_modifier },
    })
    return inst
end

return Prefab("my_mod_bait", fn, assets)
```

两端创建外观、物理、`oceanfishing_lure` 标签和带网络变量的 `floater`。主模拟负责库存、检查文字和钓具组件。`SetupLure(data)` 同时保存 `data.lure_data` 与整个 `data`，后者还包含符号、单次使用标记和函数表。这里只读原版参数，若要改数值请自建一份数据，直接改共享表会影响引用它的其他饵。[物品物理](../../raw/current/scripts/standardcomponents.lua#L379-L394) [原版顺序](../../raw/current/scripts/prefabs/seeds.lua#L88-L100) [漂浮网络量](../../raw/current/scripts/components/floater.lua#L58-L59) [图名改写](../../raw/current/scripts/components/inventoryitem.lua#L470-L472) [取用函数表](../../raw/current/scripts/components/oceanfishingrod.lua#L121-L127) [[cookbook/new-item#文件与加载|新物品加载]]

### 从装填到消耗

1. **先看槽位**。装备原版竿会打开容器。第 1 格校验 `oceanfishing_bobber`，第 2 格校验 `oceanfishing_lure`。标签解决装填，实际抛投还要竿能读到组件。竿在 `itemget`、`itemlose` 后更新客户端距离。无浮标、只装本饵时，基础 `dist_max` 5 加种子饵 1 得 6，送到 replica 时向下取整。抛投另有距离精度与角度偏移，6 不能当落点保证。[装备开容器](../../raw/current/scripts/prefabs/oceanfishingrod.lua#L25-L30) [槽位](../../raw/current/scripts/containers.lua#L1342-L1345) [读取](../../raw/current/scripts/prefabs/oceanfishingrod.lua#L55-L67) [监听](../../raw/current/scripts/prefabs/oceanfishingrod.lua#L190-L195) [竿基础值](../../raw/current/scripts/tuning.lua#L267) [种子参数](../../raw/current/scripts/tuning.lua#L298) [同步计算](../../raw/current/scripts/components/oceanfishingrod.lua#L129-L136) [取整](../../raw/current/scripts/components/oceanfishingrod_replica.lua#L36-L41)
2. **再看抛投**。右键地点分支在 replica 无目标时检查海面或虚拟海洋，水平距离须大于 2。`OCEAN_FISHING_CAST` 把玩家与位置交给 `Cast(fisher, targetpos)`，重新缓存两槽数据、算偏移、发射投射物并替换饵图。无浮标沿用 `oceanfishingbobber_none_projectile`。竿有效且落在海面或虚拟海洋时才生成对应浮标，将竿绑到 `oceanfishable`，把饵参数和函数交给 `oceanfishinghook`。[地点候选](../../raw/current/scripts/componentactions.lua#L2169-L2182) [距离门槛](../../raw/current/scripts/componentactions.lua#L4-L12) [动作](../../raw/current/scripts/actions.lua#L1399-L1406) [默认与回调](../../raw/current/scripts/prefabs/oceanfishingrod.lua#L179-L184) [缓存与投射](../../raw/current/scripts/components/oceanfishingrod.lua#L139-L184) [落点分流](../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L36-L61)
3. **看鱼有没有兴趣**。原版海鱼搜索时检查鱼钩所在海面、兴趣状态和饵半径。钩的 `_ClacCharm` 将 `charm + reel_charm × reel_mod` 与时段、鱼种偏好、天气等系数及自定义倍率相乘。泥鱼使用 `OMNI`，其中 `seed` 系数为 0.25。静止且 `reel_mod` 为 0、其他系数均为 1 时，本饵的引力为 `0.2 × 0.25 × 2 = 0.1`。鱼脑还会按累计兴趣和试探次数决策，乘二并不保证咬钩。其余系数不变，若拖动使 `reel_mod` 达到 1，种子饵的引力变为 `(0.2 - 0.3) × 0.25 = -0.025`，本饵乘二后为 `-0.05`。[鱼种偏好](../../raw/current/scripts/prefabs/oceanfishdef.lua#L642-L645) [偏好表](../../raw/current/scripts/tuning.lua#L326-L327) [算法](../../raw/current/scripts/components/oceanfishinghook.lua#L31-L45) [兴趣与移动修正](../../raw/current/scripts/components/oceanfishinghook.lua#L60-L85) [搜钩](../../raw/current/scripts/brains/oceanfishbrain.lua#L92-L100) [试探决策](../../raw/current/scripts/brains/oceanfishbrain.lua#L130-L139)
4. **确认扣饵时点**。竿换目标时调用 `OnHookedSomething`。浮标带钩，投射物带 `projectile`，这两种目标都不会触发单次饵扣除。新目标无钩且无投射物标签时，竿从槽中移除并销毁单次钓具。鱼通过 `EAT` 接竿、成为新目标时就会消耗本饵，之后脱钩也不返还。[接竿](../../raw/current/scripts/actions.lua#L806-L808) [双向关联](../../raw/current/scripts/components/oceanfishable.lua#L67-L89) [目标回调](../../raw/current/scripts/components/oceanfishingrod.lua#L286-L294) [飞行标签](../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L115-L116) [扣饵分支](../../raw/current/scripts/prefabs/oceanfishingrod.lua#L118-L135) [[reference/components/oceanfishingtackle#关键接口|钓具接口]]

## 按需求扩展

### 浮标、收线与实际收获

- **改为自定义浮标**。先将 `modmain.lua` 的 `GLOBAL.STRINGS.NAMES.MY_MOD_BAIT` 改为“种子浮标”。在 `describe` 的两句船上提示中把“饵”换成“浮标”，岸上提示改为“可以装进海钓竿的浮标槽（第 1 格）”。将道具的共同端标签换成 `oceanfishing_bobber`，把主模拟的整段 `SetupLure` 调用换成下段，仍放在同一个 `scripts/prefabs/my_mod_bait.lua` 的 `fn` 内。将文件末行替换为 `return Prefab("my_mod_bait", fn, assets, { "oceanfishingbobber_ball_projectile" })`。这里保留种子外观演示槽位切换，抛出后借原版球形浮标，原有引力函数不再生效。若改投射物名，需要一起提供对应的水面形态和命中回调。[参数顺序](../../raw/current/scripts/components/oceanfishingtackle.lua#L19-L22) [浮标参数](../../raw/current/scripts/tuning.lua#L271) [球形配置](../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L7) [原版物品接线](../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L258-L274) [命中接线](../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L133-L140) [多形态注册](../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L343-L351) [[reference/prefabs/oceanfishing-accessories#注册与构造|钓具形态清单]]

```lua
inst.components.oceanfishingtackle:SetCastingData(
    TUNING.OCEANFISHING_TACKLE.BOBBER_BALL,
    "oceanfishingbobber_ball_projectile"
)
```

- **改收线难度**。鱼端 `StrugglingSetup(walk_speed, run_speed, stamina_def)` 接速度和体力表，`catch_distance` 独立设置。挂竿会打上 `partiallyhooked`，首次相应收线移除标签并重设挣扎，超时仍半挂会逃脱。对已配置体力的鱼，高张力扣体力，低张力恢复。收线前已高张力且更新后达到断线阈值可能丢钓具。[鱼端初始化](../../raw/current/scripts/prefabs/oceanfish.lua#L343-L355) [半挂与重置](../../raw/current/scripts/prefabs/oceanfish.lua#L151-L171) [等待与逃脱](../../raw/current/scripts/stategraphs/SGoceanfish.lua#L175-L206) [体力变化](../../raw/current/scripts/components/oceanfishable.lua#L120-L140) [收线](../../raw/current/scripts/components/oceanfishingrod.lua#L230-L248) [[reference/components/oceanfishable#关键接口|可钓目标]]
- **核对落点**。正常持竿时距离小于 `catch_distance + 持有者物理半径 + 0.25` 才满足近距判断。更新时维护 `oceanfishing_catchable`。在 `fishing_idle` 下，对非投射物、可收取的目标，鱼钩走停止，鱼走收获。`CatchFish` 将目标转为投射物并发 `fishcaught`，并未直接放进背包。原版鱼的命中回调以 `IsPassableAtPoint` 分支，可通行处生成 `_inv` 物品，不可通行处恢复水态并离开。移动船上要核对鱼的最终落点。[距离与标签](../../raw/current/scripts/components/oceanfishable.lua#L125-L154) [严格小于](../../raw/current/scripts/entityscript.lua#L1439-L1441) [动作选择](../../raw/current/scripts/componentactions.lua#L86-L99) [收获](../../raw/current/scripts/components/oceanfishingrod.lua#L337-L358) [落点](../../raw/current/scripts/prefabs/oceanfish.lua#L81-L125) [[reference/prefabs/ocean-fish#出水与投射|出水形态]]

### 新鱼与鱼群分开接入

`local FISH_DATA = require("prefabs/oceanfishdef")` 是原版消费者的局部绑定。模块导出 `fish`、`school` 和 `SpecialEventSetup`。要查“为什么没遇到目标鱼”，按下列顺序检查。

| 层次 | 以泥鱼为例 |
|---|---|
| 鱼种 | `FISH_DATA.fish.oceanfish_medium_1` 提供 `prefab`、`bank`、`build`、`stamina`、`lures`、`schoolmin`、`schoolmax`、`schoolrange` 和鱼群寿命等。`oceanfish.lua` 遍历 `fish` 构造世界态和 `_inv`，`schoolherd.lua` 另行构造 `schoolherd_` 加鱼种名。只在工厂运行后补表不会重跑注册。[导入](../../raw/current/scripts/prefabs/oceanfish.lua#L1) [泥鱼定义](../../raw/current/scripts/prefabs/oceanfishdef.lua#L604-L647) [导出](../../raw/current/scripts/prefabs/oceanfishdef.lua#L1109) [鱼工厂](../../raw/current/scripts/prefabs/oceanfish.lua#L601-L619) [群工厂](../../raw/current/scripts/prefabs/schoolherd.lua#L168-L180) |
| 候选 | `FISH_DATA.school[季节][海洋地皮][鱼种键]` 是相对权重。初始秋季近岸泥鱼权重 1，`OCEAN_SWELL` 为 2。其余季节从秋季深拷贝后再调整，特殊活动还可能改表。查当前季节和实际生成点地皮，不能把权重当百分比。[权重](../../raw/current/scripts/prefabs/oceanfishdef.lua#L1025-L1048) [季节与活动](../../raw/current/scripts/prefabs/oceanfishdef.lua#L1073-L1104) [活动调用](../../raw/current/scripts/components/specialeventsetup.lua#L303-L306) [加权选择](../../raw/current/scripts/components/schoolspawner.lua#L120-L125) |
| 生成 | 地表世界主模拟挂 `schoolspawner`。自然尝试先看海域占比、阻挡与附近鱼数，测试每个候选点时试选鱼群，`SpawnSchool` 再选。建群后随机目标数量，每条还要找到可游偏移。返回的 `count` 包含已排期的鱼，延时执行时仍要求群有效，不能当作现场存活数。[地表接线](../../raw/current/scripts/prefabs/forest.lua#L642-L648) [排程](../../raw/current/scripts/components/schoolspawner.lua#L95-L110) [资格与选点](../../raw/current/scripts/components/schoolspawner.lua#L159-L188) [入群与排期](../../raw/current/scripts/components/schoolspawner.lua#L193-L238) [空群与返回值](../../raw/current/scripts/components/schoolspawner.lua#L243-L259) |

自建鱼种时保持定义键与 `prefab` 一致。群的导航和寿命会用 `inst.fishprefab` 回查 `fish`。需同时核对资源依赖、鱼的行为树与状态图、`herdmember`、出水及回水转换，再开放生成权重。这里只复用已有鱼种。见 [群导航](../../raw/current/scripts/prefabs/schoolherd.lua#L57-L82)、[群鱼种键](../../raw/current/scripts/prefabs/schoolherd.lua#L157-L163)、[鱼的控制器](../../raw/current/scripts/prefabs/oceanfish.lua#L400-L401)、[[reference/components/schoolspawner#关键流程|自然生成]] 和 [[reference/prefabs/ocean-fish#世界态生命周期|海鱼生命周期]]。

### 船上交互与落水

- **检查时重新取平台**。`LOOKAT` 通过 `GetDescription(viewer)` 读取回调。这里即时比较查看者与道具的 `GetCurrentPlatform()`，并核对 `boat` 标签和 `walkableplatform`。主模拟会先查父实体平台，再看自身平台，所以这只能判断当前归属，不能证明道具散落在甲板上。要做扣料或维修，执行时另验归属、距离、权限和目标是否有效。过暗、幽灵或默剧角色可能走其他描述路径。[检查动作](../../raw/current/scripts/actions.lua#L1268-L1278) [描述门槛](../../raw/current/scripts/components/inspectable.lua#L53-L84) [平台查询](../../raw/current/scripts/entityscript.lua#L1864-L1872) [船标签](../../raw/current/scripts/prefabs/boat.lua#L381-L384) [船平台](../../raw/current/scripts/prefabs/boat.lua#L412-L413) [[reference/components/walkableplatform#关键流程|平台成员更新]]
- **道具漂浮**。`MakeInventoryFloatable(inst, size, offset, scale, swap_bank, float_index, swap_data)` 的前三个配置控制水纹尺寸、垂直偏移与缩放，缩放可传单值或三轴数组。默认不切换动画库。`on_landed` 后主模拟检查海面、地面和平台，满足时同步漂浮状态。拾起会重设落地状态，客户端撤销浮动效果。沉没判定另读 `inventoryitem.sinks` 和地形，本例沿用 `false`。水纹尺寸不改变物品物理半径。[偏移与比例](../../raw/current/scripts/components/floater.lua#L81-L115) [海面](../../raw/current/scripts/components/map.lua#L105-L109) [落水检查](../../raw/current/scripts/components/floater.lua#L129-L132) [状态和表现](../../raw/current/scripts/components/floater.lua#L193-L215) [拾起](../../raw/current/scripts/components/inventoryitem.lua#L447-L450) [撤销](../../raw/current/scripts/components/floater.lua#L237-L282) [默认值](../../raw/current/scripts/components/inventoryitem.lua#L73-L81) [沉没判据](../../raw/current/scripts/ocean_util.lua#L180-L185) [[reference/components/floater#关键接口|漂浮参数]]
- **船体移除**。主模拟对平台成员发 `onsink`，带 `drownable` 的成员还会收到岸点。清场另按半径和过滤条件处理，符合条件的散落物调用 `SetLanded(false, true)` 重新检测落地。玩家收到事件仍需通过存活、状态标签和 `ShouldDrown()` 检查。仍在平台上时该判定可拒绝下沉。进入 `sink` 后另有玩家漂浮装备分支，物品上的 `floater` 不给玩家提供浮力。[平台移除](../../raw/current/scripts/components/walkableplatform.lua#L24-L49) [清场](../../raw/current/scripts/components/walkableplatform.lua#L80-L97) [重新轮询](../../raw/current/scripts/components/inventoryitem.lua#L513-L535) [安全检查](../../raw/current/scripts/components/drownable.lua#L29-L43) [落水门槛](../../raw/current/scripts/components/drownable.lua#L55-L80) [玩家事件](../../raw/current/scripts/stategraphs/SGwilson.lua#L2265-L2274) [漂浮与落水分支](../../raw/current/scripts/stategraphs/SGwilson.lua#L13346-L13382) [[reference/components/drownable#关键流程|落水处理]]

## 边界与验证

- **中断清理**。原版竿的 `StopFishing(reason, lost_tackle)` 停止更新、通知并解除目标。断线和超距会传丢失标记，卸竿或离开相关状态导致中断时视目标而定。标记为真会销毁竿容器里的内容，即使不是单次饵也可能损失。不要在道具端重复删饵或另起常驻任务。自定义竿若在外部目标上注册监听，换目标需解绑旧目标，终止时也要处理目标已被移除的情况。[中断](../../raw/current/scripts/components/oceanfishingrod.lua#L303-L313) [结束](../../raw/current/scripts/components/oceanfishingrod.lua#L363-L378) [切换监听](../../raw/current/scripts/components/oceanfishingrod.lua#L260-L288) [竿回调](../../raw/current/scripts/prefabs/oceanfishingrod.lua#L102-L115) [容器销毁](../../raw/current/scripts/components/container.lua#L330-L342) [[reference/components/oceanfishingrod#关键接口|竿与目标]]
- **待执行验收**。在测试世界由有权限的玩家于服务端控制台分别执行 `c_give("oceanfishingrod")`、`c_give("my_mod_bait", 4)`。主机与远端分别检查岸上、同船、海面漂浮及拾起后的表现。分别核对鱼饵版与浮标版的显示名、三种检查提示和允许装入的槽位。用鱼饵版比较空钩收回、咬钩后脱逃、断线和正常收获的库存变化。在移动船上核对捕获提示与实际物品，再在备份档对比船体移除时散落物和玩家的处理。停用前结束钓鱼并清理道具，包括竿内存货，备份后重启两端。[发放命令](../../raw/current/scripts/consolecommands.lua#L486-L505)

核验范围为 Steam buildid 26797476 的物品加载、漂浮、同船检查、钓具消费、鱼群注册与生成、收线与落点、平台移除及玩家落水入口。未覆盖独立新鱼种的完整实现、所有特殊水域与角色、资源实物或跨模组兼容，未运行游戏。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/cookbook/index|cookbook 场景导航]]。
