---
title: "龙鳞火炉（dragonflyfurnace）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "核对龙鳞火炉的常亮与供热、手持原料烤制、四格摧毁容器、受保护物品及关箱时序。"
aliases: ["dragonflyfurnace", "龙鳞火炉", "龙鳞火炉焚烧", "龙鳞火炉摧毁物品", "龙鳞火炉烤制", "龙鳞火炉取暖", "Salad Furnace", "saladfurnace", "dragonflyfurnace_placer", "dragonflyfurnace_adventure", "dragonflyfurnace_antique", "dragonflyfurnace_crystal", "不祥火炉", "利爪火炉", "水晶火炉"]
tags: [prefab, building, recipe, loot, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/dragonfurnace.lua", "prefabs/dragonfly.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "components/container.lua", "components/incinerator.lua", "components/cooker.lua", "components/heater.lua", "components/temperature.lua", "components/lootdropper.lua", "components/workable.lua", "components/named.lua", "components/named_replica.lua", "componentactions.lua", "actions.lua", "containers.lua", "networkclientrpc.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwilson_client.lua", "entityscript.lua", "mainfunctions.lua", "standardcomponents.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 龙鳞火炉（dragonflyfurnace）

## 快速判断

- 设施自身常亮，主模拟的默认放热输入为 115，也可持原料执行 `COOK`。四个容器槽承接「摧毁」，无需为这些功能添燃料。[公共光源](../../../raw/current/scripts/prefabs/dragonfurnace.lua#L141-L181)、[主模拟组件](../../../raw/current/scripts/prefabs/dragonfurnace.lua#L186-L219)、[摧毁按钮](../../../raw/current/scripts/containers.lua#L2052-L2097)、[烤制门槛](../../../raw/current/scripts/components/cooker.lua#L12-L18)
- 点「摧毁」先在主模拟移出并删除通过筛选的整堆，之后才闭箱并启动焚烧演出。水果蛋糕 `winter_food4`、`irreplaceable` 物品以及内部有物的容器受过滤保护。[删除入口](../../../raw/current/scripts/components/incinerator.lua#L40-L54)、[逐槽执行](../../../raw/current/scripts/components/container.lua#L344-L364)、[炉具回调与保护](../../../raw/current/scripts/prefabs/dragonfurnace.lua#L108-L138)
- 获取、教学与配方用料参照 [[reference/prefabs/boss-materials|鳞片与龙鳞火炉蓝图]]。通用预销毁事件、自定义过滤和返回值见 [[reference/components/incinerator#删除与事件的实际顺序|焚烧组件]]。[龙蝇掉落](../../../raw/current/scripts/prefabs/dragonfly.lua#L38-L42)、[配方](../../../raw/current/scripts/recipes.lua#L435)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `dragonflyfurnace` 龙鳞火炉 | `fn` 先建联网建筑、常亮 Light、小地图标记及 `cooker`、`HASHEATER`，主模拟才挂交互组件。 | `TECH.LOST`，鳞片 ×1、红宝石 ×2、木炭 ×10。检查状态直接返回 `HIGH`。[返回](../../../raw/current/scripts/prefabs/dragonfurnace.lua#L238-L240)、[构造](../../../raw/current/scripts/prefabs/dragonfurnace.lua#L141-L181)、[状态函数](../../../raw/current/scripts/prefabs/dragonfurnace.lua#L15-L17)、[配方](../../../raw/current/scripts/recipes.lua#L435)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L344960-L344962) |
| `saladfurnace` | 同厂的包装函数调用 `fn`，立即把运行实例的 Prefab 名设为 `dragonflyfurnace`。主模拟改绿并设置 `named` 的字面名称 `Salad Furnace`。 | 复用同一容器、烤制和放热。`GetSaveRecord` 记运行名，普通炉具加载 `salad` 标记后恢复绿外观及命名。客户端 `named` 通过 replica 接收名称。[包装及注册](../../../raw/current/scripts/prefabs/dragonfurnace.lua#L224-L240)、[实例名](../../../raw/current/scripts/entityscript.lua#L840-L844)、[生成名保留](../../../raw/current/scripts/mainfunctions.lua#L387-L406)、[存档键](../../../raw/current/scripts/entityscript.lua#L248-L252)、[变体存读](../../../raw/current/scripts/prefabs/dragonfurnace.lua#L79-L95)、[命名](../../../raw/current/scripts/components/named.lua#L9-L13)、[名称同步](../../../raw/current/scripts/components/named_replica.lua#L1-L27) |
| `dragonflyfurnace_placer` | 同厂的 `idle` 放置预览。 | 由龙鳞火炉建造配方指定。[返回](../../../raw/current/scripts/prefabs/dragonfurnace.lua#L238-L240)、[配方](../../../raw/current/scripts/recipes.lua#L435) |

## 关联机制导航

| 对象 | 炉具接入 | 入口与证据 |
|---|---|---|
| `heater`、`cooker` | 有效温度计算会纳入附近热源：常亮光照半径 1 属显示设置，默认 `heater` 按距离衰减。烤制消耗操作者库存里的原料，由 `COOK` 检查并返还成品。 | [[reference/components/heater]]、[[reference/components/temperature]]、[[reference/components/cooker]]。[光源](../../../raw/current/scripts/prefabs/dragonfurnace.lua#L156-L160)、[热源接线](../../../raw/current/scripts/prefabs/dragonfurnace.lua#L202-L211)、[默认放热和衰减](../../../raw/current/scripts/components/heater.lua#L11-L18)、[距离](../../../raw/current/scripts/components/heater.lua#L38-L56)、[温度消费](../../../raw/current/scripts/components/temperature.lua#L432-L477)、[烤制动作](../../../raw/current/scripts/actions.lua#L2014-L2041) |
| `container`、`incinerator` | 2×2 槽位用 `cooker` 类型。入槽拒绝 `irreplaceable`，运行时用更严的宿主过滤。按钮、右键候选与实际执行的门槛分别处理。 | [[reference/components/container]]、[[reference/components/incinerator]]。[安装](../../../raw/current/scripts/prefabs/dragonfurnace.lua#L193-L199)、[布局与按钮](../../../raw/current/scripts/containers.lua#L2052-L2097)、[按钮简中](../../../raw/current/scripts/languages/chinese_s.po#L1165-L1167)、[右键候选](../../../raw/current/scripts/componentactions.lua#L451-L460) |
| `workable`、`lootdropper`、`inspectable`、`hauntable` | 锤击初始 6 点。每次实际工作都尝试清槽并关箱，完成才返料并移除。作祟 helper 安装组件，当前回调直接返回 false。 | [[reference/prefabs/collapse_big]]。[工作量和回调](../../../raw/current/scripts/prefabs/dragonfurnace.lua#L186-L214)、[每次与完成](../../../raw/current/scripts/prefabs/dragonfurnace.lua#L19-L48)、[作祟](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |
| 皮肤与声音 | `dragonflyfurnace_adventure` 不祥火炉、`dragonflyfurnace_antique` 利爪火炉、`dragonflyfurnace_crystal` 水晶火炉共用基本皮肤入口。造好后第 30、40 帧各排一次声音，休眠停循环，唤醒时在建造第二阶段结束后恢复。 | [皮肤定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L4381-L4411)、[通用皮肤函数](../../../raw/current/scripts/prefabskin.lua#L1599-L1600)、[皮肤简中](../../../raw/current/scripts/languages/chinese_s.po#L398865-L398877)、[建造演出](../../../raw/current/scripts/prefabs/dragonfurnace.lua#L50-L77)、[休眠和唤醒](../../../raw/current/scripts/prefabs/dragonfurnace.lua#L98-L105) |

### 摧毁容器的实际结算

- 右键候选查未烧焦、操作者未骑乘、容器非空并由操作者打开。界面按钮有独立可用判断，远端经 RPC 检查操作者仍可用且打开该容器再分发。场景动作两端走 `doshortaction`。直接调用执行函数时只要求 `incinerator` 存在，组件只另验宿主存在 `container`。[右键](../../../raw/current/scripts/componentactions.lua#L451-L460)、[按钮](../../../raw/current/scripts/containers.lua#L2087-L2097)、[RPC](../../../raw/current/scripts/networkclientrpc.lua#L551-L567)、[主模拟状态图](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1716)、[客户端状态图](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L948)、[动作](../../../raw/current/scripts/actions.lua#L6054-L6060)、[组件](../../../raw/current/scripts/components/incinerator.lua#L40-L54)
- 宿主先拒绝水果蛋糕、不可替代物、仍有内容的子容器。合格槽位整堆移出，先向物品发 `onincinerated` 并按组件条件向操作者发杀生事件，最后删仍有效的实体。即使物品全部被过滤，只要进入组件执行也会调用炉具完成回调。[宿主过滤](../../../raw/current/scripts/prefabs/dragonfurnace.lua#L126-L138)、[逐槽删除](../../../raw/current/scripts/components/container.lua#L344-L364)、[事件与完成](../../../raw/current/scripts/components/incinerator.lua#L16-L54)
- 完成回调按 `incinerate` 后接 `hi`，关箱并设置 `canbeopened=false`，按当时的当前动画剩余时长加一帧安排解锁。这个时间管开箱。容器存档记录有效且可存的槽中物，读档用 `GiveItem` 装回，锁定时钟不在这份存档数据中。[宿主回调](../../../raw/current/scripts/prefabs/dragonfurnace.lua#L108-L124)、[状态同步](../../../raw/current/scripts/components/container.lua#L3-L5)、[容器存读](../../../raw/current/scripts/components/container.lua#L979-L1005)
- 锤击仍按 `onwork` 先结算卸货再关箱，最后一下完成时照走这一顺序。普通未焦炉具完成返鳞片 ×1、红宝石 ×1、木炭 ×5，并生成金属 `collapse_big` 后移除宿主。返料按配方各项的半数向上取整。[两回调](../../../raw/current/scripts/prefabs/dragonfurnace.lua#L19-L48)、[调用顺序](../../../raw/current/scripts/components/workable.lua#L148-L165)、[配方](../../../raw/current/scripts/recipes.lua#L435)、[返料](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[查配方](../../../raw/current/scripts/components/lootdropper.lua#L242-L250)、[比例](../../../raw/current/scripts/tuning.lua#L155-L156)

## 验证记录

- Steam build `26474873` 源码核验。覆盖工厂返回及实例名、外观／声音、热与烤制、摧毁候选及删除与关箱时序、容器保存和锤拆。
- 游戏未运行。多人同时操作、变体自然投放、皮肤资源实际效果和旧档恢复未实测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-camp-index|营地与生活设施]]。
