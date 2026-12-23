---
title: "便携香料站（portablespicer）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "Warly 的便携调味设备：2 个固定用途格（未调味熟食＋调味料），点 COOK 后按 spicedfoods 表把料理换成 <料理>_<香料> 变体；keepspoilage=true 让可腐成品保留原料平均新鲜度（只统计带 perishable 的原料），未设烹饪倍率。拆解与收起沿用本组公共工厂：有内容或正在调味就拒绝右键拆解，锤击则先弹成品再倒料。"
aliases: ["portablespicer", "portablespicer_item", "portablespicer_item_placer", "便携香料站", "便携香料台", "便携调味站", "便携调味设备", "portable_spicer_porcelain", "portable_spicer_porcelain_item", "portable_spicer_rustic", "portable_spicer_rustic_item", "portable_spicer_silver", "portable_spicer_silver_item", "portable_spicer_survivor", "portable_spicer_survivor_item"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/portablespicer.lua", "containers.lua", "cooking.lua", "components/stewer.lua", "components/container.lua", "components/portablestructure.lua", "components/deployable.lua", "components/workable.lua", "components/burnable.lua", "actions.lua", "componentactions.lua", "recipes.lua", "tuning.lua", "prefabskin.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "standardcomponents.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 便携香料站（portablespicer）

## 快速判断

- 职责与适用：Warly 的便携**调味设备**。建筑态挂 `stewer`＋`container`，容器有两个固定用途格。第 1 格收未带 `spicedfood` 的 `preparedfood`，排除基础潮湿黏糊。第 2 格收带 `spice` 标签的调味料。调味结算查 `spicedfoods` 表。[槽位与过滤](../../../raw/current/scripts/containers.lua#L396-L432)、[装配](../../../raw/current/scripts/prefabs/portablespicer.lua#L272-L289)
- 优先使用：调槽位规则 → `containers.params.portablespicer.itemtestfn`（全局数据，改一次影响所有香料站）；调新鲜度与时长 → `stewer.keepspoilage`／`cooktimemult`（见[典型接入](#改香料站的新鲜度保留与调味时长)）；查料理→变体的产出与香料效果 → [[reference/prefabs/spices]]。
- 重要副作用：`keepspoilage = true` 只作用于**可腐成品**——成品初始新鲜度取「带 `perishable` 的原料」平均值（无样本记 1），默认（false）只补回损失的一半；取出时还要乘锅内剩余保鲜比例。开始调味时容器 `DestroyContents` 销毁并关闭，`canbeopened` 置 false，所以调味中右键拆解会被服务端判 `COOKING`。[新鲜度](../../../raw/current/scripts/components/stewer.lua#L146-L167)、[取出乘剩余比例](../../../raw/current/scripts/components/stewer.lua#L301-L309)、[关容器](../../../raw/current/scripts/components/stewer.lua#L174-L176)
- 修改边界：两注册互转、部署／收回、燃烧与存读档走本组共用链（见 [[reference/prefabs/portable-cookpot#便携结构公共工厂]]），本页只写差异；香料与变体的完整规则归 [[reference/prefabs/spices]]。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `portablespicer`（便携香料站，建筑态） | `fn`：Transform／AnimState／SoundEmitter／MiniMapEntity／Network → `SetDeploySmartRadius(DEPLOYSPACING.DEFAULT/2)` → `MakeObstaclePhysics(.5)` → 小地图 `portablespicer.png` → `structure`／`mastercookware`／`spicer`／`stewer` 标签 → bank＝build `portable_spicer`、播 `idle_empty` → `SetPrefabNameOverride("portablespicer_item")` → `SetPristine` → 主模拟：portablestructure→stewer→container→inspectable→lootdropper→workable(HAMMER×2)→hauntable→`MakeMediumBurnable(inst, nil, nil, true)`＋`MakeSmallPropagator`→OnSave/OnLoad | 无 `cooktimemult`（默认 1）；`stewer.keepspoilage = true`；[工厂](../../../raw/current/scripts/prefabs/portablespicer.lua#L234-L310)、[标签与名字](../../../raw/current/scripts/prefabs/portablespicer.lua#L249-L261) |
| `portablespicer_item`（同名，背包／部署态） | `itemfn`：Transform／AnimState／SoundEmitter／Network → `MakeInventoryPhysics` → 同 bank／build、播 `idle_ground` → `portableitem` 标签 → `MakeInventoryFloatable("med", nil, nil, nil, nil, swap_data)` → `SetPristine` → 主模拟：inspectable、inventoryitem、deployable（`restrictedtag="masterchef"`＋`ondeploy`）、hauntable、`MakeMediumBurnable`＋`MakeSmallPropagator` | 注册在第三行；[物品工厂](../../../raw/current/scripts/prefabs/portablespicer.lua#L330-L373)、[部署回调](../../../raw/current/scripts/prefabs/portablespicer.lua#L316-L328) |
| `portablespicer_item_placer` | `MakePlacer("portablespicer_item_placer", "portable_spicer", "portable_spicer", "idle_empty")` | 放置预览，不是物品；[注册行](../../../raw/current/scripts/prefabs/portablespicer.lua#L375-L377) |

`STRINGS.NAMES.PORTABLESPICER` 与 `PORTABLESPICER_ITEM` 同为「便携香料站」。[简中名](../../../raw/current/scripts/languages/chinese_s.po#L349994-L350002)

配方：`goldnugget` 2＋`cutstone` 3＋`twigs` 6，`TECH.NONE`，`builder_tag = "masterchef"`——只有 Warly 能造（[recipes.lua](../../../raw/current/scripts/recipes.lua#L99-L99)）。

### 便携香料站皮肤

Steam buildid 26797476 的八个皮肤注册分属建筑态 `portablespicer` 与物品态 `portablespicer_item`。每对各有同名的简中键，物品态皮肤使用同款建筑皮肤的 build。八个注册的 `rarity` 均为 `Distinguished`，`rarity_modifier` 均为 `Woven`。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L9862-L9952)、[宿主清单](../../../raw/current/scripts/prefabskins.lua#L1520-L1533)、[简中键](../../../raw/current/scripts/languages/chinese_s.po#L408695-L408732)

| 简中名 | 建筑态皮肤 | 物品态皮肤 |
|---|---|---|
| 陶瓷香料站 | `portable_spicer_porcelain` | `portable_spicer_porcelain_item` |
| 铸铁香料站 | `portable_spicer_rustic` | `portable_spicer_rustic_item` |
| 白银香料站 | `portable_spicer_silver` | `portable_spicer_silver_item` |
| 石制香料站 | `portable_spicer_survivor` | `portable_spicer_survivor_item` |

两态共用 init／clear，部署和收回都向对向宿主传 `linked_skinname` 与 `skin_id`，库存链接和预览见 [[reference/prefabs/portable-cookpot#便携厨房设备的皮肤配对]]。[回调](../../../raw/current/scripts/prefabskin.lua#L1286-L1298)、[收回](../../../raw/current/scripts/prefabs/portablespicer.lua#L38-L49)、[部署](../../../raw/current/scripts/prefabs/portablespicer.lua#L316-L328)

## 与共用工厂的差异

本页的部署、收回、燃烧与存读档沿用 [[reference/prefabs/portable-cookpot#便携结构公共工厂]]，差异集中在这几处：

- **容器是 2 个专用格**，不是锅的 4 格通投：`slotpos` 只有两格、`usespecificslotsforitems = true`、界面 `ui_cookpot_1x2`、按钮文案取 `STRINGS.ACTIONS.SPICE`（[参数](../../../raw/current/scripts/containers.lua#L396-L423)）。`acceptsstacks = false` 与锅相同。
- **产物查表走 `spicedfoods`**：`stewer` 用 `cooking.CalculateRecipe("portablespicer", 两格 prefab)` 选出变体，再 `GetRecipe` 按 prefab 名取该条目的 `perishtime`／`cooktime`／`basename`／`spice`；`cooking.lua` 把 `spicedfoods` 全表注册给 `portablespicer`（[注册](../../../raw/current/scripts/cooking.lua#L205-L208)、[取条目](../../../raw/current/scripts/cooking.lua#L233-L236)、[选方](../../../raw/current/scripts/cooking.lua#L268-L288)）。
- **未设 `cooktimemult`（沿用默认 1）**：调味时长＝`BASE_COOK_TIME × 配方 cooktime × 1`，与锅的 0.8 不同；`keepspoilage` 改为 true，但只对可腐成品参与计算（[新鲜度分支](../../../raw/current/scripts/components/stewer.lua#L150-L165)、[公式](../../../raw/current/scripts/components/stewer.lua#L167-L167)、[字段默认](../../../raw/current/scripts/components/stewer.lua#L34-L34)）。
- **拆解门禁与锅完全同构**：容器打开→`INUSE`、非空或已做好→`NOTEMPTY`、`canbeopened=false`（调味中）→`COOKING`；锤击绕开这些检查，转换时先 `Harvest` 成品再 `DropEverything`（[DISMANTLE](../../../raw/current/scripts/actions.lua#L4577-L4601)、[转换](../../../raw/current/scripts/prefabs/portablespicer.lua#L38-L49)）。
- **燃烧与锤击掉落与锅一致**：自定义 `OnBurnt` 生成 1 个 `ash` 并移除 `workable`／`portablestructure`、安排 `ErodeAway`，`onhammered` 的 `burnt` 掉落分支在正常路径不可达。但 `OnBurnt` 先跑的 `DefaultBurntStructureFn` 会清空容器、把 `stewer` 未收的产物弹到原位，所以只有「无材料且无待掉出的产物」时才只留 1 个灰；备料未开煮时掉材料，制作中／做好未取时掉 `product`（开调味后槽位已空，但 `stewer` 仍有未收产物，原料已在 `StartCooking` 被 `DestroyContents`），四种状态见 [[reference/prefabs/portable-cookpot#烧毁时内容物怎么处理]]（[清空容器](../../../raw/current/scripts/components/stewer.lua#L174-L176)、[烧毁产物](../../../raw/current/scripts/components/stewer.lua#L184-L195)、[OnBurnt](../../../raw/current/scripts/prefabs/portablespicer.lua#L217-L232)、[基础回调](../../../raw/current/scripts/standardcomponents.lua#L80-L92)、[锤击分支](../../../raw/current/scripts/prefabs/portablespicer.lua#L51-L66)）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：container | `WidgetSetup("portablespicer")` 取 2 专用格与过滤；`onopenfn`／`onclosefn` 接盖动画与音效，两处 `skip*snd` 关默认声效 | 主模拟持容器；客户端读 `replica.container` | [[reference/components/container]]；[装配](../../../raw/current/scripts/prefabs/portablespicer.lua#L281-L286)、[参数](../../../raw/current/scripts/containers.lua#L396-L432) |
| 组件：stewer | `keepspoilage = true`（只对可腐成品生效）；未设 `cooktimemult`（默认 1）；六个回调接开始／继续／完成／收获／变质的表现；产物展示要按 `recipe.spice` 叠盘子与香料符号 | 主模拟；配方按 `inst.prefab` 查，故走 `portablespicer` 表 | [[reference/components/stewer]]；[挂载](../../../raw/current/scripts/prefabs/portablespicer.lua#L272-L279)、[产物展示](../../../raw/current/scripts/prefabs/portablespicer.lua#L133-L158) |
| 组件：portablestructure | `SetOnDismantleFn(OnDismantle)` | 主模拟 | [[reference/components/portablestructure]]；[挂载](../../../raw/current/scripts/prefabs/portablespicer.lua#L269-L270) |
| 组件：deployable（物品态） | `restrictedtag="masterchef"`、`ondeploy` 生成建筑并播 `place` | 主模拟；客户端靠 replica 预览 | [[reference/components/deployable]]；[挂载](../../../raw/current/scripts/prefabs/portablespicer.lua#L360-L362) |
| 组件：workable | `HAMMER`、2 下；`onwork` 按「调味中／已做好／空」播不同动画，`onfinish` 转换 | 主模拟 | [[reference/components/workable]]；[配置](../../../raw/current/scripts/prefabs/portablespicer.lua#L291-L296) |
| 组件：inspectable | `getstatus` 给 `BURNT`／`DONE`／`EMPTY`／`COOKING_LONG`／`COOKING_SHORT` | 主模拟 | [[reference/components/inspectable]]；[状态](../../../raw/current/scripts/prefabs/portablespicer.lua#L192-L198) |
| 关联 Prefab：`spice_garlic` 等 | 第 2 格只收带 `spice` 标签的物品；变体条目来自 `spicedfoods` | 制作站（研磨器）产出，消费端是本机 | [[reference/prefabs/spices]]；[过滤](../../../raw/current/scripts/containers.lua#L425-L432) |
| 关联 Prefab：`ash`／`collapse_small` | 烧毁时生成 1 个灰；`collapse_small` 只在不可达的锤击 `burnt` 分支里 | 主模拟生成 | [[reference/prefabs/ashes-and-charcoal]]；[烧毁段](../../../raw/current/scripts/prefabs/portablespicer.lua#L217-L232) |
| 皮肤 | 四款各有建筑态与物品态注册，两态共用回调 | 主模拟实体与放置预览应用 build | [皮肤小节](#便携香料站皮肤) |
| 资源 | `anim/portable_spicer.zip`、`anim/cook_pot_food.zip`、`anim/plate_food.zip`、`anim/spices.zip`、界面 `anim/ui_cookpot_1x2.zip`、小地图 `portablespicer.png`；配方条目还会把 `overridebuild` 资产动态加入 | 静态声明；压缩包内容未验证 | [资源](../../../raw/current/scripts/prefabs/portablespicer.lua#L5-L31) |

## 典型接入

### 改香料站的新鲜度保留与调味时长

- 前提与选择：目标文件 `modmain.lua`；两个字段都在 `stewer` 上，`keepspoilage` 改「成品继承多少原料新鲜度」，`cooktimemult` 改「新一锅的时间」。不动 `containers.params`，避免影响其它模组的槽位包装。
- 生效与撤销：两者都只在 `StartCooking` 时读取——已开始的调味、存档恢复的剩余时间不按新值重算；停用后新构造的香料站恢复原值。
- 原版依据：[新鲜度分支](../../../raw/current/scripts/components/stewer.lua#L150-L165)、[时长公式](../../../raw/current/scripts/components/stewer.lua#L167-L167)、[字段默认](../../../raw/current/scripts/components/stewer.lua#L34-L34)。

```lua
-- modmain.lua：香料站按"损失一半"的默认规则算新鲜度，并把调味时间减半
AddPrefabPostInit("portablespicer", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return -- stewer 只在服务端
    end
    if inst.components.stewer ~= nil then
        inst.components.stewer.keepspoilage = false -- 默认：只补回损失的一半
        inst.components.stewer.cooktimemult = 0.5
    end
end)
```

- 调整与验证：`keepspoilage = false` 让可腐成品的初始新鲜度＝1 −(1 − 原料平均)×0.5，而不是直接取原料平均；平均只统计带 `perishable` 的原料，没有样本按 1，取出时还要乘锅内剩余保鲜比例。`0.5` 是时长乘数（越小越快），且是**赋值**（覆盖默认 1，不与其它 PostInit 的写入相乘），最后与配方自带 `cooktime` 相乘。示例仅做语法检查，未进游戏运行。

## 常见陷阱与限制

- **误区：香料站能像锅一样自由投 4 格。** 它只有 2 格且**按槽位分工**：第 1 格是非调味熟食、第 2 格是调味料；`wetgoop` 与已调味料理都进不去（[过滤](../../../raw/current/scripts/containers.lua#L425-L432)）。
- **误区：把香料站当烹饪锅用。** 两槽过滤会挡住生食材。`spicedfoods` 表的常规条目按基础熟食与香料名匹配，例外和投料门槛见[[reference/prefabs/crockpot-wet-goop#调味表与投料门禁|潮湿黏糊的调味条目]]。[槽位过滤](../../../raw/current/scripts/containers.lua#L425-L432)
- **边界：调味开始时原料就被销毁。** `StartCooking` 调 `container:DestroyContents()`、关闭容器并把 `canbeopened` 置 false，所以调味中途打不开容器也看不到原料；想提前结束只能锤（已做好的成品会先弹出；没做完则原料在开始时就被销毁）或等它完成（[开始](../../../raw/current/scripts/components/stewer.lua#L174-L176)、[转换](../../../raw/current/scripts/prefabs/portablespicer.lua#L38-L49)）。
- **边界：收起不带走成品。** 与锅同构：`ChangeToItem` 先 `Harvest`（成品弹到香料站位置）再 `DropEverything`，然后生成物品（[转换](../../../raw/current/scripts/prefabs/portablespicer.lua#L38-L49)）。
- **待核验：** 2 格界面的实际操作、`spice` 标签物品与变体在客户端的展示，未运行验证。

## 验证记录

- 源码审阅：2026-11-16，`steam-buildid:26474873`。实读 `prefabs/portablespicer.lua` 全文，核验容器两格参数与过滤、`stewer` 的 `keepspoilage`／时长／产物展示与变质、`spicedfoods` 的注册与查表、拆解与锤击转换、燃烧与掉落、皮肤 init 与 `chinese_s.po` 名称键。
- 2026-11-29 与 2026-12-01，Steam buildid 26797476。核验八个皮肤注册、宿主列表、简中键、稀有度配置、共用回调及两态传参。
- 未覆盖：`spicedfoods` 各条目的实际数值与 buff 结算（归 [[reference/prefabs/spices]]）、界面与动画资源内容、调味中途存读档的运行表现。
- 游戏运行：未运行；`validation` 保持 `source-reviewed`。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- [[reference/prefabs/portable-cookpot#便携结构公共工厂]]（本组部署／收回／燃烧／存读档共用链）
- [[reference/prefabs/spices]]（调味料本体与变体规则）、[[reference/prefabs/portable-blender]]（产出调味料的加工站）
- [[reference/components/stewer]]、[[reference/components/container]]、[[reference/components/portablestructure]]、[[reference/components/deployable]]
- [[reference/prefabs/portable-firepit]]、[[reference/prefabs/portable-tent]]、[[reference/prefabs/ashes-and-charcoal]]
- 返回 [[index/reference/prefabs/reading-role-gear-index|读物、角色道具与便携设备（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]
