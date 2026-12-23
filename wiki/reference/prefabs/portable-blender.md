---
title: "便携研磨器（portableblender）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "Warly 的便携食品加工站：建筑态只提供 FOODPROCESSING 一级科技，凭它制作四件调味料，自己既不收料也不做饭；professionalchef 才能把它当原型机，masterchef 才能拿出来放。收起/锤击直接把建筑换回物品，没有容器与耐久可丢。"
aliases: ["portableblender", "portableblender_item", "portableblender_item_placer", "便携研磨器", "便携搅拌机", "研磨机", "portable grinding mill", "portable_blender_porcelain", "portable_blender_porcelain_item", "portable_blender_rustic", "portable_blender_rustic_item", "portable_blender_silver", "portable_blender_silver_item", "portable_blender_survivor", "portable_blender_survivor_item"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/portableblender.lua", "components/prototyper.lua", "components/builder.lua", "components/deployable.lua", "components/workable.lua", "components/burnable.lua", "actions.lua", "recipes.lua", "tuning.lua", "prefabskin.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "standardcomponents.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 便携研磨器（portableblender）

## 快速判断

- 职责与适用：Warly 的**便携食品加工站**。注册名是 `portableblender`，官方中英文都叫「便携研磨器／Portable Grinding Mill」——它没有容器、没有 `stewer`，**不收料也不做饭**；建筑态唯一玩法职责是挂 `prototyper`，给附近的 Warly 提供 `FOODPROCESSING` 一级科技，用来制作四件调味料。[注册](../../../raw/current/scripts/prefabs/portableblender.lua#L258-L260)、[原型机配置](../../../raw/current/scripts/prefabs/portableblender.lua#L153-L158)
- 优先使用：改加工科技 → `prototyper.trees`；改「谁能把它当工作站」→ `prototyper.restrictedtag`；改「谁能拿出来放」→ `deployable.restrictedtag`；四件调味料本体、配方与唯一消费端 → [[reference/prefabs/spices]]。
- 重要副作用：建筑态没有可携带状态，收起（右键拆解或锤击）只是 `SpawnPrefab("portableblender_item")` + 播放 `collapse` 后移除建筑；没有 `DropEverything` 之类的清空步骤需要担心。[转换](../../../raw/current/scripts/prefabs/portableblender.lua#L20-L25)
- 修改边界：两注册互转、部署与收回骨架、燃烧与存读档走本组共用链（见 [[reference/prefabs/portable-cookpot#便携结构公共工厂]]），本页只写差异；调味料的数值、buff 与消费归 [[reference/prefabs/spices]]。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `portableblender`（便携研磨器，建筑态） | `fn`：Transform／AnimState／SoundEmitter／MiniMapEntity／Network → `SetDeploySmartRadius(DEPLOYSPACING.DEFAULT/2)` → `MakeObstaclePhysics(.5)` → 小地图 `portableblender.png` → `structure`／`mastercookware` 标签 → bank＝build `portable_blender`、播 `idle` → `SetPrefabNameOverride("portableblender_item")` → `SetPristine` → 主模拟：portablestructure→prototyper→inspectable→lootdropper→workable(HAMMER×2)→hauntable→`MakeMediumBurnable(inst, nil, nil, true)`＋`MakeSmallPropagator`→OnSave/OnLoad | 建筑态**没有** container／stewer／cooker；[工厂](../../../raw/current/scripts/prefabs/portableblender.lua#L120-L181)、[标签与名字](../../../raw/current/scripts/prefabs/portableblender.lua#L135-L142) |
| `portableblender_item`（同名，背包／部署态） | `itemfn`：Transform／AnimState／SoundEmitter／Network → `MakeInventoryPhysics` → 同 bank／build、播 `idle_ground` → `portableitem` 标签 → `MakeInventoryFloatable(nil, 0.05, 0.7, nil, nil, swap_data)` → `SetPristine` → 主模拟：inspectable、inventoryitem、deployable（`restrictedtag="masterchef"`＋`ondeploy`）、hauntable、`MakeMediumBurnable`＋`MakeSmallPropagator`，并监听漂浮开始／结束隐藏 `shadow_ground` | 注册在第三行；[物品工厂](../../../raw/current/scripts/prefabs/portableblender.lua#L209-L256)、[部署回调](../../../raw/current/scripts/prefabs/portableblender.lua#L187-L199) |
| `portableblender_item_placer` | `MakePlacer("portableblender_item_placer", "portable_blender", "portable_blender", "idle")` | 放置预览，不是物品；[注册行](../../../raw/current/scripts/prefabs/portableblender.lua#L258-L260) |

`STRINGS.NAMES.PORTABLEBLENDER` 与 `PORTABLEBLENDER_ITEM` 同为「便携研磨器」。[简中名](../../../raw/current/scripts/languages/chinese_s.po#L349969-L349977)

配方：`goldnugget` 2＋`transistor` 2＋`twigs` 4，`TECH.NONE`，`builder_tag = "masterchef"`——只有 Warly 能造（[recipes.lua](../../../raw/current/scripts/recipes.lua#L98-L98)）。

### 便携研磨器皮肤

Steam buildid 26797476 的八个皮肤注册分属建筑态 `portableblender` 与物品态 `portableblender_item`。每对各有同名的简中键，物品态皮肤使用同款建筑皮肤的 build。八个注册的 `rarity` 均为 `Distinguished`，`rarity_modifier` 均为 `Woven`。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L9678-L9768)、[宿主清单](../../../raw/current/scripts/prefabskins.lua#L1492-L1505)、[简中键](../../../raw/current/scripts/languages/chinese_s.po#L408615-L408652)

| 简中名 | 建筑态皮肤 | 物品态皮肤 |
|---|---|---|
| 陶瓷研磨器 | `portable_blender_porcelain` | `portable_blender_porcelain_item` |
| 铸铁研磨器 | `portable_blender_rustic` | `portable_blender_rustic_item` |
| 白银研磨器 | `portable_blender_silver` | `portable_blender_silver_item` |
| 石制研磨器 | `portable_blender_survivor` | `portable_blender_survivor_item` |

两态共用 init／clear，部署和收回都向对向宿主传 `linked_skinname` 与 `skin_id`，库存链接和预览见 [[reference/prefabs/portable-cookpot#便携厨房设备的皮肤配对]]。[回调](../../../raw/current/scripts/prefabskin.lua#L1258-L1270)、[收回](../../../raw/current/scripts/prefabs/portableblender.lua#L20-L25)、[部署](../../../raw/current/scripts/prefabs/portableblender.lua#L187-L199)

## 与共用工厂的差异

本页的部署、收回、燃烧与存读档都沿用 [[reference/prefabs/portable-cookpot#便携结构公共工厂]]，差异只有这几点：

- **没有容器分支**：`ACTIONS.DISMANTLE.fn` 只在实体有 `container` 时查「已打开／非空／烹饪中」；研磨器两态都没有容器，所以拆解只剩「必须有 portablestructure」「燃烧中且无 campfire 标签则拒绝」与 `candismantle`（未设）三项（[门禁](../../../raw/current/scripts/actions.lua#L4577-L4601)）。
- **转换无内容可清**：`ChangeToItem` 只有 `SpawnPrefab` → 定位 → `collapse` 动画 → 声效，然后由 `OnDismantle` 移除；锤击完成也走同一函数（[转换](../../../raw/current/scripts/prefabs/portableblender.lua#L20-L25)、[拆解](../../../raw/current/scripts/prefabs/portableblender.lua#L68-L71)）。
- **烧毁分支与锅相同**：自定义 `OnBurnt` 先 `DefaultBurntStructureFn`，再生成 1 个 `ash`、移除 `workable`／`portablestructure`，`persists=false`、加 `FX`／`NOCLICK`、播 `burnt_collapse` 并在 `animover` 后 `ErodeAway`；所以烧毁只留这 1 个灰，`onhammered` 里保留的 `burnt` 掉落分支在正常路径不可达（[OnBurnt](../../../raw/current/scripts/prefabs/portableblender.lua#L73-L88)、[锤击分支](../../../raw/current/scripts/prefabs/portableblender.lua#L27-L42)）。
- **物品态同样可燃**：中型可燃（默认 20 秒）＋小火蔓延器，烧完按 [默认物品烧毁规则](../../../raw/current/scripts/standardcomponents.lua#L18-L44) 在原地留 1 个 `ash`（洋面除外）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：prototyper | `restrictedtag = "professionalchef"`；`trees = TUNING.PROTOTYPER_TREES.FOODPROCESSING`（＝`FOODPROCESSING = 1`）；`onturnon`／`onturnoff`／`onactivate` 负责靠近循环、交互动画与音效 | 主模拟判定；客户端只接收科技与动画结果 | [[reference/components/prototyper]]；[配置](../../../raw/current/scripts/prefabs/portableblender.lua#L153-L158)、[科技树](../../../raw/current/scripts/tuning.lua#L1395-L1397) |
| 组件：builder（消费端） | 只有带 `professionalchef` 的玩家能把它算进 `accessible_tech_trees`；`UsePrototyper` 对无标签者返回失败并带原因串 | 服务端组件；每次搜索附近原型机时过滤 | [[reference/components/builder]]；[筛选](../../../raw/current/scripts/components/builder.lua#L265-L274)、[使用检查](../../../raw/current/scripts/components/builder.lua#L428-L440) |
| 制作站定义 | `PROTOTYPER_DEFS.portableblender`：`is_crafting_station = true`、`action_str = "USE"`、过滤页签 `FOODPROCESSING`（简中「调味」） | 静态数据，供制作菜单与交互提示使用 | [定义](../../../raw/current/scripts/recipes.lua#L38-L38)、[页签名](../../../raw/current/scripts/languages/chinese_s.po#L431174-L431177) |
| 组件：portablestructure | `SetOnDismantleFn(OnDismantle)`，把右键拆解接到 `ChangeToItem` | 主模拟 | [[reference/components/portablestructure]]；[挂载](../../../raw/current/scripts/prefabs/portableblender.lua#L150-L151) |
| 组件：deployable（物品态） | `restrictedtag="masterchef"`、`ondeploy` 生成建筑并播 `place` | 主模拟；客户端靠 replica 的部署信息预览 | [[reference/components/deployable]]；[挂载](../../../raw/current/scripts/prefabs/portableblender.lua#L240-L242) |
| 组件：workable | `HAMMER`、2 下；`onwork` 按原型机开关状态选 `proximity_loop` 或 `idle`，`onfinish` 转换 | 主模拟 | [[reference/components/workable]]；[配置](../../../raw/current/scripts/prefabs/portableblender.lua#L162-L167) |
| 组件：burnable | 建筑中型可燃（structure=true）＋小火蔓延器；物品态中型可燃 | 双端挂载，服务端结算 | [[reference/components/burnable]]；[挂载](../../../raw/current/scripts/prefabs/portableblender.lua#L172-L175) |
| 关联 Prefab：`ash`／`collapse_small` | 烧毁时生成 1 个灰；`collapse_small` 只在不可达的锤击 `burnt` 分支里 | 主模拟生成 | [[reference/prefabs/ashes-and-charcoal]]；[烧毁段](../../../raw/current/scripts/prefabs/portableblender.lua#L73-L88) |
| 关联 Prefab：`spice_garlic` 等四件 | 四件调味料的配方要 `TECH.FOODPROCESSING_ONE`，由本机的科技覆盖；配方另要 `builder_tag = "professionalchef"` | 制作时结算 | [[reference/prefabs/spices]]；[配方](../../../raw/current/scripts/recipes.lua#L101-L104) |
| 皮肤 | 四款各有建筑态与物品态注册，两态共用回调 | 主模拟实体与放置预览应用 build | [皮肤小节](#便携研磨器皮肤) |
| 资源 | `anim/portable_blender.zip`、小地图 `portableblender.png` | 静态声明；压缩包内容未验证 | [资源](../../../raw/current/scripts/prefabs/portableblender.lua#L3-L6) |

## 典型接入

### 解除研磨器的部署角色限制（不改变使用与制作门槛）

- 前提与选择：目标文件 `modmain.lua`；只改 `deployable.restrictedtag`，因为「谁能放」「谁能当工作站」「谁能做调味料」是三套独立门禁，混改会让人误以为放开部署就能让所有人做调味料。
- 生效与撤销：赋值会走属性 setter，把 replica 的部署限制一并清掉，所以客户端预览与服务端 `Deploy` 同时放行；不触碰 `prototyper.restrictedtag` 与配方 `builder_tag`。停用后新构造的物品恢复原限制，已在世界里的物品不变。
- 原版依据：[setter 同步 replica](../../../raw/current/scripts/components/deployable.lua#L17-L22)、[资格判定](../../../raw/current/scripts/components/deployable.lua#L89-L102)、[原型机门禁](../../../raw/current/scripts/components/builder.lua#L428-L440)。

```lua
-- modmain.lua：任何人拿到便携研磨器都能放下（仍只有 Warly 能用它做调味料）
AddPrefabPostInit("portableblender_item", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return -- deployable 只在服务端；replica 由属性 setter 同步
    end
    if inst.components.deployable ~= nil then
        inst.components.deployable.restrictedtag = nil
    end
end)
```

- 调整与验证：只影响部署预览与 `Deploy`；地面判定、间距与骑乘／手持漂浮物分支不变。示例仅做语法检查，未进游戏运行。

## 常见陷阱与限制

- **误区：把研磨器当料理机／搅拌机往里放食材。** 两态都没有 container／stewer／cooker；研磨器的「加工」是打开制作站做配方（3 份原料 → 2 份调味料），不是投料等待输出。别名里的「搅拌机」是 `blender` 这个注册名的常见直译，不是它的玩法；官方中英文名都是「研磨器／Grinding Mill」（[po](../../../raw/current/scripts/languages/chinese_s.po#L349969-L349977)、[工厂](../../../raw/current/scripts/prefabs/portableblender.lua#L120-L181)）。
- **误区：部署资格等于使用资格。** 三层门禁彼此独立：`deployable.restrictedtag`（谁能放）、`prototyper.restrictedtag`（谁能把它算作原型机）、配方的 `builder_tag`（谁能做调味料）。
- **边界：它不会「烤东西」。** `mastercookware` 标签只用于右键拆解的发现条件（要求 `masterchef`），不代表它有烹饪功能；没有 `cooker` 也没有 `stewer`。
- **边界：没有容器就照抄锅的「收起清空」说法是错的。** 研磨器收起前后都没有内容物；共用链里只有锅／香料台需要「成品弹出、材料倒出」那段。
- **待核验：** 非 Warly 玩家在看菜单／交互时能看到的失败提示文案，以及多人同时打开制作站的表现，未运行验证。

## 验证记录

- 源码审阅：2026-11-16，`steam-buildid:26474873`。实读 `prefabs/portableblender.lua` 全文，核验 prototyper 的 `restrictedtag`／科技树／三个动画回调、`builder` 的门禁与科技树合并、`PROTOTYPER_DEFS` 的制作站定义、四条调味料配方的科技与 `builder_tag`、deployable 的资格与部署顺序、拆解与锤击转换、燃烧与掉落，以及 `chinese_s.po` 的本体名与四款皮肤名。
- 2026-11-29 与 2026-12-01，Steam buildid 26797476。核验八个皮肤注册、宿主列表、简中键、稀有度配置、共用回调及两态传参。
- 未覆盖：调味料配方注册与 buff 结算（归 [[reference/prefabs/spices]]）、制作菜单的实际展示、动画与压缩包内容。
- 游戏运行：未运行；`validation` 保持 `source-reviewed`。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- [[reference/prefabs/portable-cookpot#便携结构公共工厂]]（本组部署／收回／燃烧／存读档共用链）
- [[reference/prefabs/spices]]（四件调味料本体、配方与消费端）、[[reference/prefabs/farm-crops-spice]]（原料端）
- [[reference/components/prototyper]]、[[reference/components/builder]]、[[reference/components/deployable]]、[[reference/components/workable]]
- [[reference/prefabs/portable-spicer]]（把调味料用掉的设备）、[[reference/prefabs/portable-firepit]]、[[reference/prefabs/portable-tent]]
- [[reference/prefabs/ashes-and-charcoal]]（灰烬）
- 返回 [[index/reference/prefabs/reading-role-gear-index|读物、角色道具与便携设备（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]
