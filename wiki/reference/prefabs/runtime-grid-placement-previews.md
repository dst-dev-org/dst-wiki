---
title: "地块放置预览与轮廓"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "按六个注册定位地块吸附、农田图层、轴对齐标记、成组范围轮廓及各自的创建与清理入口。"
aliases: ["axisalignedplacement_outline", "gridplacer", "gridplacer_farmablesoil", "gridplacer_group_outline", "gridplacer_turfhat", "tile_outline", "地块放置预览", "农田土壤预览", "轴对齐放置轮廓", "地块范围轮廓"]
tags: [prefab, fx, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "prefabs/gridplacer.lua", "components/placer.lua", "components/playercontroller.lua", "components/inventoryitem_replica.lua", "components/deployable.lua", "components/deployhelper.lua", "components/autoterraformer.lua", "prefabs/turfs.lua", "prefabs/dock_kit.lua", "standardcomponents.lua", "prefabs/hermithouse.lua", "prefabs/hermitcrab_relocation_kit.lua", "prefabs/seeds.lua", "prefabs/farm_plow.lua", "prefabs/hats.lua", "actions.lua", "debugcommands.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 地块放置预览与轮廓

## 快速判断

- `gridplacer` 与 `gridplacer_farmablesoil` 装有 `placer`，将预览吸到地块中心。`tile_outline` 和 `axisalignedplacement_outline` 是由外层放置器驱动的贴地标记。[基础网格](../../../raw/current/scripts/prefabs/gridplacer.lua#L16-L89) [农田网格](../../../raw/current/scripts/prefabs/gridplacer.lua#L153-L190)
- 想画连在一起的地块边界，可从 `gridplacer_group_outline` 的 `PlaceGrid`／`RemoveGrid` 接入。它给每个格子生成一个 `gridplacer`，使相邻格共用的边不显示。[邻边更新](../../../raw/current/scripts/prefabs/gridplacer.lua#L195-L250) [格子增删](../../../raw/current/scripts/prefabs/gridplacer.lua#L252-L285)
- `gridplacer_turfhat` 随本地穿戴者更新，额外触发附近的部署辅助器。隐士之家在客户端还把成组轮廓的占位表用于装饰范围检查。[穿戴](../../../raw/current/scripts/components/playercontroller.lua#L41-L59) [辅助器](../../../raw/current/scripts/prefabs/gridplacer.lua#L92-L123) [装饰范围](../../../raw/current/scripts/prefabs/hermithouse.lua#L666-L678)
- 预览实体负责位姿、着色和范围显示。主模拟的 `DEPLOY` 通过物品 `deployable` 重新检查落点后执行物品自己的部署回调。铺地皮和施肥分别在回调里写地块类型、农田养分。[动作入口](../../../raw/current/scripts/actions.lua#L1608-L1642) [部署调用](../../../raw/current/scripts/components/deployable.lua#L104-L140) [地皮](../../../raw/current/scripts/prefabs/turfs.lua#L8-L17) [肥料](../../../raw/current/scripts/standardcomponents.lua#L1590-L1621)

## 注册与构造

`prefablist.lua` 以 `gridplacer` 加载此族，`prefabs/gridplacer.lua` 字面注册下表六项。六个工厂都加 `CLASSIFIED`、`NOCLICK`、`placer` 标签，关闭休眠、设 `persists = false` 并添加 Transform。工厂均未添加 Network，也未按 `ismastersim` 分支；实际在哪一端创建取决于下述宿主入口。有 AnimState 的五型共享 `gridplacer` bank/build。[加载](../../../raw/current/scripts/prefablist.lua#L526) [资源](../../../raw/current/scripts/prefabs/gridplacer.lua#L1-L4) [注册](../../../raw/current/scripts/prefabs/gridplacer.lua#L347-L352)

| 注册 | 工厂与表现 |
|---|---|
| `gridplacer` | `fn` 循环播 `anim`，置 `placer.snap_to_tile = true`，可放为原色、不可放染红，并显示实体。[构造与着色](../../../raw/current/scripts/prefabs/gridplacer.lua#L6-L43) |
| `gridplacer_farmablesoil` | `farmablesoil_fn` 使用同样的吸附设置和着色回调，额外挂接 `onupdatetransform`，初始化隐藏 `Layer 3`。[构造与图层](../../../raw/current/scripts/prefabs/gridplacer.lua#L153-L191) |
| `axisalignedplacement_outline` | `axisalignedplacement_outline_fn` 初始化时播 `tileunit`，使用 `LAYER_WORLD_BACKGROUND`，工厂未挂 `placer` 组件。`placer` 的 `CreateFloorDecal` 生成后按网格间距重设动画和缩放，默认间距下选 `unit`。[构造](../../../raw/current/scripts/prefabs/gridplacer.lua#L68-L90) [动画与间距](../../../raw/current/scripts/components/placer.lua#L54-L94) [默认配置](../../../raw/current/scripts/tuning.lua#L8772) |
| `gridplacer_group_outline` | `grid_group_fn` 挂 `placer` 并设地块吸附，按地图大小建 `DataGrid`，本体无 AnimState，由所持的单格实体绘制。[构造](../../../raw/current/scripts/prefabs/gridplacer.lua#L315-L345) |
| `gridplacer_turfhat` | `turfhat_fn` 播 `anim`，以 `updatelooper` 接线；`SetPlayer` 提供读取穿戴者位置的入口。[构造](../../../raw/current/scripts/prefabs/gridplacer.lua#L125-L151) |
| `tile_outline` | `tile_outline_fn` 播 `anim`，使用贴地背景层，工厂未挂 `placer` 组件。[构造](../../../raw/current/scripts/prefabs/gridplacer.lua#L45-L66) |

## 关联机制导航

| 对象 | 在本族中的作用 |
|---|---|
| `placer` | 放置器持有 builder、预览测试和外观回调。`SetBuilder` 启用墙钟更新，`OnUpdate` 先设置位置与执行 `onupdatetransform`，随后计算 `can_build` 并选择着色回调。[[reference/components/placer#关键接口|组件接口]]。[启动](../../../raw/current/scripts/components/placer.lua#L189-L205) [回调次序](../../../raw/current/scripts/components/placer.lua#L518-L559) |
| `inventoryitem_replica`／`deployable` | `GetDeployPlacerName` 优先读实际组件或远端 classified 的 `usegridplacer`，命中则取 `gridplacer`，否则退到 `overridedeployplacername` 或 `<prefab>_placer`。原版地皮与码头套装 `dock_kit` 都启用网格选项。部署型肥料设覆盖名并关闭网格选项。[取名](../../../raw/current/scripts/components/inventoryitem_replica.lua#L356-L369) [地皮](../../../raw/current/scripts/prefabs/turfs.lua#L66-L69) [码头套装](../../../raw/current/scripts/prefabs/dock_kit.lua#L87-L90) [肥料](../../../raw/current/scripts/standardcomponents.lua#L1609-L1621) |
| `deployhelper` | `TriggerDeployHelpers` 检查范围、过滤器和 `canenablehelper`，对命中者刷新或启动 helper；停止、休眠和移除可撤下表现。[触发](../../../raw/current/scripts/components/deployhelper.lua#L1-L15) [休眠与移除](../../../raw/current/scripts/components/deployhelper.lua#L27-L37) [启停](../../../raw/current/scripts/components/deployhelper.lua#L55-L87) |

## 创建、更新与撤销

### gridplacer 与 gridplacer_farmablesoil

本地放置更新在 `deploy_mode` 开启、无配方放置器、所选物可部署且未阻断全部动作时，按物品给的 placer 名和皮肤生成 `self.deployplacer`。该实例的 `testfn` 先确认物品有效且有副本，再调 `replica.inventoryitem:CanDeploy`，另返鼠标遮挡判断。名称或皮肤不匹配时先取消旧预览；阻断全部动作或其他放置条件失效时也走 `CancelDeployPlacement`，移除实体并清空引用。[创建与测试](../../../raw/current/scripts/components/playercontroller.lua#L2897-L2930) [取消](../../../raw/current/scripts/components/playercontroller.lua#L1543-L1549)

`gridplacer_farmablesoil` 更新位置后用 `IsFarmableSoilAtPoint` 切换 `Layer 3`，着色仍走公共可放／不可放回调。部署型肥料也用这个地图查询作为自己的 `_custom_candeploy_fn`；`DEPLOY` 成功后才由肥料回调加养分并调用 `OnApplied`。`gridplacer` 的原版地皮用例则由地皮回调 `Map:SetTile` 并扣一份地皮。[图层](../../../raw/current/scripts/prefabs/gridplacer.lua#L153-L190) [回调次序](../../../raw/current/scripts/components/placer.lua#L518-L539) [部署动作](../../../raw/current/scripts/actions.lua#L1608-L1642) [施肥](../../../raw/current/scripts/standardcomponents.lua#L1590-L1621) [铺地皮](../../../raw/current/scripts/prefabs/turfs.lua#L8-L17)

`TERRAFORM`、`POUR_WATER`、`POUR_WATER_GROUNDTILE` 的 `tile_placer` 也配置为 `gridplacer`。当具名动作通过预览筛选且没有配方或部署放置器时，本地控制器把它建在 `self.terraformer`，设置 builder 并立即更新；该条件失效或其他放置器出现时移除。此创建点未装上物品部署的 `testfn`。实际翻地调用物品的 `terraformer`，浇水调用 `wateryprotection`。[动作配置](../../../raw/current/scripts/actions.lua#L430) [浇水配置](../../../raw/current/scripts/actions.lua#L571-L572) [显示与回收](../../../raw/current/scripts/components/playercontroller.lua#L2932-L2984) [翻地](../../../raw/current/scripts/actions.lua#L2874-L2878) [浇水](../../../raw/current/scripts/actions.lua#L5424-L5448)

### axisalignedplacement_outline

`placer:SetBuilder` 在 builder 为 `ThePlayer` 时评估轴对齐资格，并按偏好和输入设备条件初始化辅助缓存。`CreateOffsetCache` 生成一个标记作父实体，把中心显示和周围圆形范围内的标记挂到该父实体；缓存写入位置偏移与 `canbuild` 结果，更新函数读结果切换动画、颜色与可见度。初始化可发生在辅助点当前不可见时。刷新间隔会重建缓存，移除放置器或 `placer` 组件时移除缓存父实体。[接入](../../../raw/current/scripts/components/placer.lua#L189-L205) [创建及挂接](../../../raw/current/scripts/components/placer.lua#L76-L127) [显示与测试](../../../raw/current/scripts/components/placer.lua#L275-L311) [刷新](../../../raw/current/scripts/components/placer.lua#L136-L148) [清理](../../../raw/current/scripts/components/placer.lua#L29-L41)

`CreateOffsetCache` 用 `1 / TUNING.AXISALIGNEDPLACEMENT_INTERVALS` 算网格间距，从 `halfunit`、`unit`、`doubleunit`、`tileunit` 中选择基准尺寸最接近的动画，再把间距除以基准尺寸作为缩放。`CreateFloorDecal` 将这套动画和缩放写到刚生成的标记。默认间隔配置为 `1`，标记初始重播 `unit`，缩放为 `1`。更新时，可放置继续用 `unit`，不可放置或尚无测试结果用 `unit_x`。[动画选择与应用](../../../raw/current/scripts/components/placer.lua#L54-L94) [默认配置](../../../raw/current/scripts/tuning.lua#L8772) [更新分支](../../../raw/current/scripts/components/placer.lua#L275-L294)

### gridplacer_group_outline

`PlaceGrid(tx, tz)` 以格坐标查 `outline_grid`，已有实体时直接返回，否则生成非联网 `gridplacer`、定位到地块中心并保存到表内。加格后隐藏两格的共边，删格时销毁对应实体、删表项并恢复仍在的邻边。`PlaceGridAtPoint`／`RemoveGridAtPoint` 先换算世界坐标。成组实体的着色回调遍历表内实体，移除监听逐一回收它们。[共边更新](../../../raw/current/scripts/prefabs/gridplacer.lua#L195-L250) [增删格](../../../raw/current/scripts/prefabs/gridplacer.lua#L252-L285) [着色与回收](../../../raw/current/scripts/prefabs/gridplacer.lua#L287-L341)

| 本地宿主 | 写入、读取与清理 |
|---|---|
| 已建成的隐士之家 | 非专用服务器进程在共用构造段挂 `deployhelper`。开启辅助且房屋所在格变动时，`OnEnableHelper` 生成或复用 `inst.group_outline`，用 `GetHermitCrabOccupiedGrid` 补格与删格。关闭辅助时移除成组实体并重置坐标，`deployhelper` 在休眠或移除时也走停用。客户端装饰范围检查查询该表的格子，主模拟查询 `pearldecorationscore:IsPointWithin`。[[reference/prefabs/hermithouse#装饰区与解锁|隐士之家装饰区]]。[挂接](../../../raw/current/scripts/prefabs/hermithouse.lua#L784-L795) [范围同步和重置](../../../raw/current/scripts/prefabs/hermithouse.lua#L625-L662) [两端读取](../../../raw/current/scripts/prefabs/hermithouse.lua#L666-L678) [辅助器清理](../../../raw/current/scripts/components/deployhelper.lua#L27-L37) |
| 隐士迁居套装放置器 | `onupdatetransform` 读取当前保存的 `placer.can_build`；它发生在本次 `TestCanBuild` 之前。该值为真、格坐标有变化且通过装饰区门禁时，创建或更新 `inst.group_outline`。该值为假时清坐标和轮廓，放置器移除也清轮廓。实际套装部署由 `ondeploy` 将旋转后的配套布局交给迁居管理器，无管理器时将套装移到部署点。[[reference/prefabs/hermitcrab-relocation-kit#蓝图与朝向|隐士迁居套装]]。[创建和更新](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L264-L295) [回调顺序](../../../raw/current/scripts/components/placer.lua#L518-L524) [显式清理](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L200-L208) [挂接](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L357-L366) [实际部署](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L134-L153) |

调试命令也能按鼠标世界坐标创建或复用成组轮廓，再添加或删除该格；这条入口使用调试文件的局部 `grid` 持有它。[调试入口](../../../raw/current/scripts/debugcommands.lua#L4545-L4556)

### gridplacer_turfhat

本地玩家的 `equip`／`unequip` 监听检查装备是否带 `turfhat` 标签，按需创建 `self.gridplacer` 并以 `SetPlayer(self.inst)` 接入。墙钟更新把位置写到玩家脚下的地块中心，并触发半径 64 的部署辅助器；普通更新也触发辅助器，省去写位置。装备条件不再成立时控制器先 `SetPlayer(nil)` 再移除并清引用；监听到玩家移除时 prefab 的回调调用 `SetPlayer()` 停止两类更新。具名装备 `antlionhat` 的主模拟组件 `autoterraformer` 才执行地皮读写。[[reference/prefabs/hats-environment#地形改造与孢子链|刮地皮头盔]]。[装备监听](../../../raw/current/scripts/components/playercontroller.lua#L41-L59) [两类更新与解绑](../../../raw/current/scripts/prefabs/gridplacer.lua#L92-L148) [装备标签和改造组件](../../../raw/current/scripts/prefabs/hats.lua#L2395-L2437) [装备启停](../../../raw/current/scripts/prefabs/hats.lua#L2371-L2393) [地块写入](../../../raw/current/scripts/components/autoterraformer.lua#L57-L104)

### tile_outline

| 创建入口 | 更新与清理 |
|---|---|
| `farm_plow_item_placer` 工厂 | 生成后 `SetParent` 挂到耕地机放置器，再 `LinkEntity` 让 `placer` 的默认分支一起更新显隐和着色。撤销部署时控制器移除放置器，轮廓通过引擎父子关系挂在该实例上。实际部署生成 `farm_plow` 并扣一次使用。[创建](../../../raw/current/scripts/prefabs/farm_plow.lua#L333-L364) [关联表现](../../../raw/current/scripts/components/placer.lua#L208-L213) [显隐与着色](../../../raw/current/scripts/components/placer.lua#L537-L573) [取消](../../../raw/current/scripts/components/playercontroller.lua#L1543-L1549) [部署](../../../raw/current/scripts/prefabs/farm_plow.lua#L248-L259) |
| `seeds_placer` 的 postinit | 生成后由宿主的 `onupdatetransform` 按 `CanTillSoilAtPoint` 切换显隐，可显示时写世界地块中心。轮廓监听宿主 `onremove` 并显式移除自己。种子部署另走 `can_plant_seed` 和主模拟 `OnDeploy`，前者的地图查询还传入第四参数 `true`，后者生成 `farm_plant_randomseed`。[[reference/prefabs/generic-seeds|种子与播种]]。[轮廓及回收](../../../raw/current/scripts/prefabs/seeds.lua#L194-L218) [实际部署](../../../raw/current/scripts/prefabs/seeds.lua#L131-L168) |

## 常见陷阱与限制

- `gridplacer` 和 `gridplacer_farmablesoil` 装了专用着色回调，`placer` 调用后会提前返回。两条回调都直接 `Show()`；继承 `placer` 的预览时要按所用回调判断鼠标挡住时会怎样显示，也要区分普通显隐和肥料的 `Layer 3` 单层显隐。[提前返回](../../../raw/current/scripts/components/placer.lua#L537-L573) [专用回调](../../../raw/current/scripts/prefabs/gridplacer.lua#L6-L14) [肥料图层](../../../raw/current/scripts/prefabs/gridplacer.lua#L153-L188)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。本地控制器在全动作阻断时取消部署预览。仅静态核对，未实机测试。
- 源码审阅覆盖 `steam-buildid:26797476` 的六项注册、构造、本地创建与清理、地块及成组数据的已列消费者。对简中 `STRINGS.NAMES` 和 `SKIN_NAMES` 精确键的查询未命中六项运行实体，标题采用功能描述。
- 玩家公共输入、跨端部署预测、轴对齐模式的公共控制与技能联动暂缓至 PC 先导。未运行游戏，父子实体的引擎回收与实际画面未实测。

返回 [[index/reference/prefabs/runtime-system-index|世界、会话与运行代理]]。
