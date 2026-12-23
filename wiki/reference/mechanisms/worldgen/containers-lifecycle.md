---
title: 容器场景的装箱时机与一次性陷阱
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 追踪布局的场景绑定、首次装箱与读档重挂，判断开箱或敲击怎样消耗陷阱、迷宫箱怎样选效果。
aliases: [容器场景生命周期, 开箱陷阱, chestfunctions, AddChestItems, InitializeChestTrap, OnOpenChestTrap, chest_openfunctions, chest_labyrinth, chest_labyrinth_mimic]
tags: [mechanism, worldgen, lifecycle, callback, loot]
dst_build: "steam-buildid:27519578"
sources:
  - map/static_layout.lua
  - map/object_layout.lua
  - map/graphnode.lua
  - map/forest_map.lua
  - mainfunctions.lua
  - entityscript.lua
  - gamelogic.lua
  - maputil.lua
  - components/scenariorunner.lua
  - components/container.lua
  - components/workable.lua
  - scenarios/chestfunctions.lua
  - componentutil.lua
  - scenarios/chest_openfunctions.lua
  - scenarios/chest_labyrinth.lua
  - scenarios/chest_labyrinth_mimic.lua
  - scenarios/archive_cookpot.lua
  - prefabs/treasurechest.lua
  - prefabs/chest_mimic.lua
  - util.lua
  - components/sanity.lua
  - components/hunger.lua
  - components/health.lua
  - components/inventory.lua
  - components/finiteuses.lua
  - components/perishable.lua
  - components/armor.lua
  - components/fueled.lua
  - prefabs/spider.lua
  - stategraphs/SGspider.lua
reliability: verified
validation: source-reviewed
status: active
---

# 容器场景的装箱时机与一次性陷阱

## 快速判断

- **职责与适用**　在主模拟的容器宿主上，先分开看「箱内有什么」和「谁触发什么」。迷宫箱在 `OnCreate` 装货，在脚本 `OnLoad` 才随机确定陷阱并监听交互。[宿主组件](../../../../raw/current/scripts/prefabs/treasurechest.lua#L144-L165) · [迷宫脚本](../../../../raw/current/scripts/scenarios/chest_labyrinth.lua#L59-L75)
- **优先使用**　只需初始物资时，导出 `OnCreate` 调 `AddChestItems` 即可。希望未触发的陷阱跨读档继续生效时，再配对实现脚本 `OnLoad` 和 `OnDestroy`。[执行顺序](../../../../raw/current/scripts/components/scenariorunner.lua#L35-L51)
- **重要副作用**　`InitializeChestTrap` 把 `onopen` 和 `worked` 接到同一个回调。首次事件正常处理完就清场景，**掷点落空也消耗机会**。[事件闭包](../../../../raw/current/scripts/scenarios/chestfunctions.lua#L54-L61)
- **修改边界**　`chest_openfunctions` 返回五种效果供脚本选取，本身缺少执行器要求的入口。要改一类箱子的效果池，先定位选取处。组件通用接口见 [[reference/components/scenariorunner|scenariorunner]]。[导出表](../../../../raw/current/scripts/scenarios/chest_openfunctions.lua#L114-L123) · [脚本检查](../../../../raw/current/scripts/components/scenariorunner.lua#L26-L32)

## 关键流程

### 从布局属性到首次执行与读档

1. **布置宿主**。静态布局读取对象的 `properties`，交给放置回调。地面节点的 `AddEntity` 会先检查陆地，传入 `PopulateWorld_AddEntity` 后才把 `prefab_data.scenario` 写成实体记录的顶层 `scenario`。也有直接写记录的路径，如 `Labyrinth` 标签分支在迷宫返回的 `types[idx] == 0` 位置写 `pandoraschest` 和 `chest_labyrinth`。[属性转换](../../../../raw/current/scripts/map/static_layout.lua#L93-L110) · [传参](../../../../raw/current/scripts/map/object_layout.lua#L476-L481) · [节点](../../../../raw/current/scripts/map/graphnode.lua#L238-L244) · [写记录](../../../../raw/current/scripts/map/graphnode.lua#L218-L228) · [迷宫分支](../../../../raw/current/scripts/map/forest_map.lua#L655-L678)
2. **装配与恢复**。`SpawnSaveRecord` 成功生成有效实体后，看顶层 `saved.scenario` 或 `saved.data.scenariorunner` 补组件。前者直接 `SetScript`，后者经 `SetPersistData` 进入组件 `OnLoad(data)`，可再按存档的 `scriptname` 载入并恢复真值 `hasrunonce`。此时还没执行场景的同名回调。[装配顺序](../../../../raw/current/scripts/mainfunctions.lua#L494-L503) · [组件分派](../../../../raw/current/scripts/entityscript.lua#L2000-L2014) · [组件存取](../../../../raw/current/scripts/components/scenariorunner.lua#L8-L23)
3. **运行脚本**。整图载入在实体和世界 `LoadPostPass` 后遍历 `Ents` 执行 `Run`。运行期的 `SpawnLayout_AddFn` 则对刚生成的实体先做后处理再单独 `Run`。单独调用 `SetScript` 会加载模块，不能据此认定已经装箱。[整图](../../../../raw/current/scripts/gamelogic.lua#L613-L634) · [单体](../../../../raw/current/scripts/maputil.lua#L483-L500) · [加载与执行](../../../../raw/current/scripts/components/scenariorunner.lua#L26-L44)
4. **区分持久内容和临时监听**。有 `OnCreate` 且尚无已运行标记才调用，正常返回后置标记。随后每次 `Run` 都尝试脚本 `OnLoad(inst, runner)`，缺少它就 `ClearScenario`。容器自己保存有效且可持久化的物品，恢复时按槽位再交给 `GiveItem`。因此读档时别在脚本 `OnLoad` 里无条件补一轮货。[运行分支](../../../../raw/current/scripts/components/scenariorunner.lua#L35-L44) · [容器存取](../../../../raw/current/scripts/components/container.lua#L979-L1001)

### 装箱的抽取和失败处理

`chestfunctions.AddChestItems(chest, loot, num)` 要求宿主已有 `container`。调战利品时分三层检查。

| 层次 | 实际消费规则 |
|---|---|
| 选条目 | 上限取 `num` 或总槽数 `numslots`，不扣已占槽。只有数组长度超过上限才随机无放回抽条目。`PickLootItems` 每抽一项就从传入数组删除它，模块级共享表可能影响下一箱。需要重复抽取时给每箱新建外层数组。[抽取](../../../../raw/current/scripts/scenarios/chestfunctions.lua#L1-L17) |
| 选种类与件数 | 每条先取 `item` 或条目本身，候选为表时随机选一个值。随后掷一次 `math.random() <= (chance or 1)`，再取 `count`（默认 1，函数会在未命中时也被调用）。命中后循环生成同一种物品，每件非空结果先做 `initfn(item)` 再入箱。这里没有调用幸运掷点。[逐条处理](../../../../raw/current/scripts/scenarios/chestfunctions.lua#L20-L43) |
| 实际入箱 | `GiveItem` 会检查容器与物品限制，可并堆或找空槽。末尾失败分支默认把物品放到宿主位置并返回假。装箱助手不检查返回值，生成返回空时仅打印提示。[准入](../../../../raw/current/scripts/components/container.lua#L269-L295) · [入箱](../../../../raw/current/scripts/components/container.lua#L447-L451) · [并堆与空槽](../../../../raw/current/scripts/components/container.lua#L503-L526) · [失败落点](../../../../raw/current/scripts/components/container.lua#L557-L566) · [调用](../../../../raw/current/scripts/scenarios/chestfunctions.lua#L36-L43) |

一轮结束后只查宿主 `slots` 是否为空。若仍空，递归重试当前局部 `loot`。已抽成子集时沿用该子集。原本已有物品则本轮全落空也可以结束。对永远无法接受候选的空箱，代码没有重试上限，先校验容器过滤条件再配表。[判空](../../../../raw/current/scripts/components/container.lua#L111-L112) · [递归](../../../../raw/current/scripts/scenarios/chestfunctions.lua#L49-L50)

### 首次交互如何消耗陷阱

1. **事件先后**。新开启者被记入 `openlist` 后，容器先发 `onopen`（带 `doer`），后处理仅首位开启者执行的 `onopenfn`。工作路径在宿主上发 `worked`（带 `worker` 和剩余工作量），早于 `onwork` 与完工处理，触发无需等拆完。[开箱](../../../../raw/current/scripts/components/container.lua#L617-L634) · [事件顺序](../../../../raw/current/scripts/components/container.lua#L656-L663) · [工作](../../../../raw/current/scripts/components/workable.lua#L145-L165)
2. **判定对象**。`InitializeChestTrap(inst, runner, openfn, chance)` 将 `data.player` 写成 `data.doer or data.worker`。`OnOpenChestTrap` 用该对象掷点，不先筛玩家标签。基础阈值 `p` 默认 0.66，缺对象、缺 `luckuser` 或幸运值 `L` 为零时按基础值。负幸运用 `p × (1 + 0.5 × abs(L))`，正幸运用 `p × 0.75 / (0.75 + L)`，随机值小于或等于阈值才命中。[陷阱公式](../../../../raw/current/scripts/scenarios/chestfunctions.lua#L54-L72) · [幸运读取与回退](../../../../raw/current/scripts/componentutil.lua#L2203-L2213) · [掷点](../../../../raw/current/scripts/componentutil.lua#L2237-L2250)
3. **命中与清理**。命中才播放声音、尝试生成两种特效并调用 `openfn(inst, runner, data)`。若有触发者，在其身上安排 1 秒后的台词任务，有 `talker` 才说话。无论是否命中，公共闭包都在 `OnOpenChestTrap` 正常返回后清场景。`ClearScenario` 先移组件再调用已导出的 `OnDestroy(inst)`，脚本需转调公共清理函数才能按原函数引用撤下两条监听。[命中分支](../../../../raw/current/scripts/scenarios/chestfunctions.lua#L72-L96) · [调用外层](../../../../raw/current/scripts/scenarios/chestfunctions.lua#L55-L58) · [清场](../../../../raw/current/scripts/components/scenariorunner.lua#L48-L51) · [撤监听](../../../../raw/current/scripts/scenarios/chestfunctions.lua#L101-L105)

## 典型接入

### 让迷宫箱在装货后随机选择一种效果

`chest_labyrinth` 和 `chest_labyrinth_mimic` 都在脚本 `OnLoad` 里用 `GetRandomItem` 抽一个函数，传给公共初始化器。载入尚未消耗的陷阱时会重新抽，开箱时才判定是否执行。`archive_cookpot` 虽加载相同模块，却只导出给容器添加 `refined_dust` 的 `OnCreate`。[普通箱](../../../../raw/current/scripts/scenarios/chest_labyrinth.lua#L62-L75) · [拟态脚本](../../../../raw/current/scripts/scenarios/chest_labyrinth_mimic.lua#L94-L107) · [按表值抽取](../../../../raw/current/scripts/util.lua#L259-L277) · [锅的导出](../../../../raw/current/scripts/scenarios/archive_cookpot.lua#L1-L19)

| 抽中的键 | 命中后尝试的效果与限制 |
|---|---|
| `sanity`、`hunger`、`health` | 取 `doer or worker`，缺目标或相应组件就返回。理智、饥饿分别传入 −20 至 20 的随机整数，生命传入 0 至 20。数值是 `DoDelta` 入参，组件可重定向或拒绝。[三个回调](../../../../raw/current/scripts/scenarios/chest_openfunctions.lua#L1-L36) · [理智](../../../../raw/current/scripts/components/sanity.lua#L377-L387) · [饥饿](../../../../raw/current/scripts/components/hunger.lua#L128-L143) · [生命](../../../../raw/current/scripts/components/health.lua#L624-L641) |
| `inventory` | 取同一目标的物品栏。按四个等长区间依次对应 `finiteuses`、`perishable`、`armor`、`fueled`，先定类再随机挑一件，空类直接返回。搜索范围含物品槽、装备、鼠标持物及溢出容器。给原比例加约 ±0.2 的随机偏移，再交 `SetPercent`。[选类与修改](../../../../raw/current/scripts/scenarios/chest_openfunctions.lua#L40-L69) · [搜索范围](../../../../raw/current/scripts/components/inventory.lua#L638-L664) · [偏移公式](../../../../raw/current/scripts/util.lua#L547-L548) |
| `summonmonsters` | 从表中取 `spider_dropper` 及初始化函数。以箱为圆心、半径 4 个世界单位，随机起角，最多试 12 个等分点。只在陆地地皮生成并进入 `dropper_enter`，目标 1–3 只，点位不足可少于目标。[取键和值](../../../../raw/current/scripts/util.lua#L281-L296) · [布点](../../../../raw/current/scripts/scenarios/chest_openfunctions.lua#L75-L110) · [注册](../../../../raw/current/scripts/prefabs/spider.lua#L1189) · [工厂](../../../../raw/current/scripts/prefabs/spider.lua#L880-L884) · [默认状态图](../../../../raw/current/scripts/prefabs/spider.lua#L645) · [入场状态](../../../../raw/current/scripts/stategraphs/SGspider.lua#L561-L572) |

`inventory` 里只有使用次数分支显式取与 1 的较小值。其他三个分支的 `math.min` 只有一个实参。实际限制仍看组件，使用次数从正值降至零可执行耗尽回调，易腐物有腐烂周期时比例限制为 0–1，护甲会跳过不可破坏状态，燃料走差量更新。[次数](../../../../raw/current/scripts/components/finiteuses.lua#L120-L121) · [耗尽](../../../../raw/current/scripts/components/finiteuses.lua#L64-L73) · [易腐](../../../../raw/current/scripts/components/perishable.lua#L282-L286) · [护甲](../../../../raw/current/scripts/components/armor.lua#L89-L99) · [燃料换算](../../../../raw/current/scripts/components/fueled.lua#L255-L257) · [燃料结算](../../../../raw/current/scripts/components/fueled.lua#L305-L318)

### 判断重置遗迹后是否重新装箱

`pandoraschest` 的 `resetruins` 监听会根据拟态组件、启用状态与随机阈值决定是否替换宿主，随后检查当前宿主有没有执行器。没有才进入清货和重挂分支，先掉出 `irreplaceable` 物品、销毁剩余内容，再选脚本并立即运行。反向从拟态箱重置时，旧箱清货判定在替换前，新宿主的执行器判定在替换后。[普通箱重置](../../../../raw/current/scripts/prefabs/treasurechest.lua#L437-L463) · [拟态箱重置](../../../../raw/current/scripts/prefabs/chest_mimic.lua#L141-L164)

## 常见陷阱与限制

- **监听了敲击却无反应**。普通 `treasurechest` 走可锤分支，`pandoraschest` 的 `indestructible` 为真，工厂跳过 `workable`。先查宿主是否产生事件。[两个构造参数](../../../../raw/current/scripts/prefabs/treasurechest.lua#L766-L768) · [工厂条件](../../../../raw/current/scripts/prefabs/treasurechest.lua#L159-L165)
- **同一实例反复运行**。每次初始化都会改写 `inst.scene_triggerfn`，公共清理只能按当前字段删除回调。重挂前先清旧场景或对已有脚本执行 `Reset`，确保旧脚本导出清理函数。直接覆盖 `SetScript` 不会重置已运行标记或清旧监听。[写入与绑定](../../../../raw/current/scripts/scenarios/chestfunctions.lua#L54-L61) · [删除引用](../../../../raw/current/scripts/entityscript.lua#L1249-L1255) · [覆盖](../../../../raw/current/scripts/components/scenariorunner.lua#L26-L32) · [复位](../../../../raw/current/scripts/components/scenariorunner.lua#L55-L61)
- **复制公共初始化器后报空值**。事件闭包用自由变量 `chestfunctions` 查找 `OnOpenChestTrap`，迷宫脚本在模块顶层给该名字赋值。单独移植时要核对闭包所在环境里的名字，调用方同名局部变量不会自动传进去。若回调抛错，后面的 `ClearScenario` 也无法按顺序执行。[赋值](../../../../raw/current/scripts/scenarios/chest_labyrinth.lua#L1-L2) · [闭包](../../../../raw/current/scripts/scenarios/chestfunctions.lua#L54-L58)

## 验证记录

- 源码审阅：2026-12-12，Steam build 26797476。核对布局与读档、容器持久化、装箱筛选、双事件、幸运判定、五种回调及遗迹重置。
- 未覆盖：模组改写的事件顺序、引擎内部随机实现及各物品耗尽后的专属行为。
- 游戏运行：未运行。

另见 [[reference/mechanisms/worldgen/containers-loot|宝箱与容器的战利品表和陷阱变体]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]]。
