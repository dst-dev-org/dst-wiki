---
title: 宝箱与容器的战利品表和陷阱变体
created: 2026-12-12
updated: "2026-12-20"
type: mechanism
summary: 按生成入口核对开局箱、洞穴冰箱、弃船钓具盒、背包和 checkmate 四箱的物资，并区分季节、蜂群、鬼魂陷阱的触发结果与挂载状态。
aliases: [开局箱物资, 弃船钓具盒, checkmate 四箱, chest_tools, chest_crafting, chest_totaldarkness_start, chest_presummer, chest_cavefood, container_giveloot, tacklecontainer_fishing, chestloot_checkmate_light, chestloot_checkmate_rot, chestloot_checkmate_refined, chestloot_checkmate_magic, chest_summer, chest_winter, chest_bees, chest_ghosts]
tags: [mechanism, worldgen, data, loot, callback]
dst_build: "steam-buildid:27519578"
sources:
  - scenarios/chest_tools.lua
  - scenarios/chest_crafting.lua
  - scenarios/chest_totaldarkness_start.lua
  - scenarios/chest_presummer.lua
  - scenarios/chest_cavefood.lua
  - scenarios/container_giveloot.lua
  - scenarios/tacklecontainer_fishing.lua
  - scenarios/chestloot_checkmate_light.lua
  - scenarios/chestloot_checkmate_rot.lua
  - scenarios/chestloot_checkmate_refined.lua
  - scenarios/chestloot_checkmate_magic.lua
  - scenarios/chest_summer.lua
  - scenarios/chest_winter.lua
  - scenarios/chest_bees.lua
  - scenarios/chest_ghosts.lua
  - map/static_layouts/default_plus_start.lua
  - map/static_layouts/total_darkness_start.lua
  - map/static_layouts/presummer_start.lua
  - map/static_layouts/cave_base_2.lua
  - map/static_layouts/cave_base_3.lua
  - map/static_layouts/skeleton_winter_easy.lua
  - map/static_layouts/abandonedboat.lua
  - map/static_layouts/maxwellhome.lua
  - map/static_layouts/trap_summer.lua
  - map/static_layouts/trap_winter.lua
  - map/static_layouts/trap_winter_deciduous.lua
  - map/levels/forest.lua
  - map/startlocations.lua
  - map/forest_map.lua
  - map/storygen.lua
  - map/graphnode.lua
  - map/layouts.lua
  - map/pointsofinterest.lua
  - map/traps.lua
  - map/tasks.lua
  - map/tasks/maxwell.lua
  - map/rooms.lua
  - map/rooms/test.lua
  - map/tasksets/forest.lua
  - map/rooms/forest/terrain_ocean.lua
  - map/ocean_gen.lua
  - containers.lua
  - prefabs/treasurechest.lua
  - prefabs/backpack.lua
  - prefabs/icebox.lua
  - prefabs/tacklecontainer.lua
  - prefabs/oceanfishingbobber.lua
  - prefabs/oceanfishinglure.lua
  - prefabs/blueprint.lua
  - recipes.lua
  - prefabs/diviningrod.lua
  - prefabs/ghost.lua
  - brains/ghostbrain.lua
  - components/childspawner.lua
  - components/seasons.lua
  - components/weather.lua
  - components/sanity.lua
  - tuning.lua
  - entityscript.lua
  - consolecommands.lua
  - debugcommands.lua
reliability: verified
validation: source-reviewed
status: active
---

# 宝箱与容器的战利品表和陷阱变体

## 快速判断

- **职责与适用**　要改原版容器场景，先对准布局里的宿主与 `scenario`。同一弃船里，`treasurechest` 挂 `chest_abandonedboat`，旁边的 `tacklecontainer` 才挂 `tacklecontainer_fishing`。[两件容器](../../../../raw/current/scripts/map/static_layouts/abandonedboat.lua#L113-L134)
- **优先使用**　追开局物资从 `start_location` 反查布局，追海上物资从海域的 `countstaticlayouts` 反查。下表给的是生成请求，抽条目、入箱失败、读档与公共判定见 [[reference/mechanisms/worldgen/containers-lifecycle|容器场景的装箱时机与一次性陷阱]]。[起点选择](../../../../raw/current/scripts/map/startlocations.lua#L94-L112) · [海域候选](../../../../raw/current/scripts/map/rooms/forest/terrain_ocean.lua#L35-L52)
- **重要副作用**　季节箱先给物资，命中后才发世界事件。蜂群箱则在判定前就安装生物生成器，命中后才给物资。[夏季箱](../../../../raw/current/scripts/scenarios/chest_summer.lua#L40-L57) · [蜂群箱](../../../../raw/current/scripts/scenarios/chest_bees.lua#L18-L24)
- **修改边界**　布局写有脚本名只说明绑定关系。核对实际预设、任务集和导出表后再判断能否自然出现。例如冬季背包所属的 `Winter` 表没有加入当前沙盒奇遇池。[奇遇分组与导出](../../../../raw/current/scripts/map/pointsofinterest.lua#L105-L140)

## 关键流程

### 初始物资与实际挂载

下列物资脚本以及后面的 checkmate、钓具盒均只导出 `OnCreate`。数量省略表示该条默认 1 件。宿主组件取决于主模拟构造，参见 [普通箱](../../../../raw/current/scripts/prefabs/treasurechest.lua#L144-L155)、[背包](../../../../raw/current/scripts/prefabs/backpack.lua#L262-L278)、[冰箱](../../../../raw/current/scripts/prefabs/icebox.lua#L72-L78)。正常 `treasurechest` 按 3×3 槽配置，九条以内不会因总槽数先抽掉部分条目。[设置槽数](../../../../raw/current/scripts/containers.lua#L9-L15) · [普通箱配置](../../../../raw/current/scripts/containers.lua#L1209-L1227)

| 脚本与装箱内容 | 布局及启用范围 |
|---|---|
| [chest_tools](../../../../raw/current/scripts/scenarios/chest_tools.lua#L4-L41) 请求 `axe`、`spear`、`shovel`、`hammer`、`pickaxe`，另请求 `backpack`、`bedroll_straw`、`diviningrod`、`gunpowder` 对应的 `_blueprint`。 | `DefaultPlusStart` 中的一只 [treasurechest](../../../../raw/current/scripts/map/static_layouts/default_plus_start.lua#L65-L73)。四个蓝图名需另查注册，见下文。 |
| [chest_crafting](../../../../raw/current/scripts/scenarios/chest_crafting.lua#L4-L47) 请求 `cutgrass`、`twigs` 各 30，`log`、`rocks` 各 20，`flint`、`goldnugget` 各 10，`gunpowder` 2、`silk` 6。 | 相同起点的[另一只箱子](../../../../raw/current/scripts/map/static_layouts/default_plus_start.lua#L91-L99)，与工具箱分开。 |
| [chest_totaldarkness_start](../../../../raw/current/scripts/scenarios/chest_totaldarkness_start.lua#L4-L38) 请求 `cutgrass`、`twigs` 各 6，`flint`、`log` 各 3，`goldnugget`、`axe` 各 1。 | `DarknessStart` 的[普通箱](../../../../raw/current/scripts/map/static_layouts/total_darkness_start.lua#L76-L84)。 |
| [chest_presummer](../../../../raw/current/scripts/scenarios/chest_presummer.lua#L2-L24) 请求 `log` 7、`winterhat` 1、`flint` 3。 | [PreSummerStart 的普通箱](../../../../raw/current/scripts/map/static_layouts/presummer_start.lua#L276-L284)。有[布局注册](../../../../raw/current/scripts/map/layouts.lua#L403-L407)，未查到该键被起点或房间选用，脚本本身不换季。 |
| [chest_cavefood](../../../../raw/current/scripts/scenarios/chest_cavefood.lua#L4-L56) 从七条中抽四条。`berries` 5–9、`carrot` 3–6、`lightbulb` 4–9、`batwing` 1、`meat` 2–4、`smallmeat` 与 `monstermeat` 各 2–5。每件入箱前分别给 `perishable:SetPercent` 传随机值。 | [MushBase](../../../../raw/current/scripts/map/static_layouts/cave_base_2.lua#L163-L171) 和 [SinkBase](../../../../raw/current/scripts/map/static_layouts/cave_base_3.lua#L97-L105) 都绑在 `icebox`。查到[两键注册](../../../../raw/current/scripts/map/layouts.lua#L724-L726)，未查到房间或任务选用这两个键。冰箱还会[筛选标签](../../../../raw/current/scripts/containers.lua#L1019-L1036)。 |
| [container_giveloot](../../../../raw/current/scripts/scenarios/container_giveloot.lua#L3-L25) 请求 `cutgrass` 20–25、`log` 10–14、`rocks` 9–13。 | [skeleton_winter_easy](../../../../raw/current/scripts/map/static_layouts/skeleton_winter_easy.lua#L94-L102) 绑在 `backpack`。`Winter` 局部表创建时加载布局，但沙盒表里的该组被注释，导出的 `Layouts` 从沙盒表汇总。[导出路径](../../../../raw/current/scripts/map/pointsofinterest.lua#L105-L140) |

**确认起点实际被选用**。`SURVIVAL_DEFAULT_PLUS` 设 `plus`，`LIGHTS_OUT` 设 `darkness`，两者各自映射到 `DefaultPlusStart` 与 `DarknessStart`。缺省 `start_location` 回退到 `default`。生成器读取 `start_setpeice`，起始节点把相应布局计数置 1，地面转换时按计数尝试放置。[plus 配置](../../../../raw/current/scripts/map/levels/forest.lua#L671-L679) · [注册](../../../../raw/current/scripts/map/levels/forest.lua#L716-L720) · [darkness 配置](../../../../raw/current/scripts/map/levels/forest.lua#L451-L458) · [起点映射](../../../../raw/current/scripts/map/startlocations.lua#L94-L112) · [布局表](../../../../raw/current/scripts/map/layouts.lua#L399-L407) · [读取覆盖](../../../../raw/current/scripts/map/forest_map.lua#L412-L418) · [写入计数](../../../../raw/current/scripts/map/storygen.lua#L653-L659) · [起点调用](../../../../raw/current/scripts/map/storygen.lua#L1339-L1344) · [按计数转换](../../../../raw/current/scripts/map/graphnode.lua#L260-L268)

**工具箱有九条请求，也要逐个核对名字**。定向蓝图按 `AllRecipes` 的键生成，排除 `nounlock`、有 `builder_tag` 或没有正科技等级的配方。当前配方表能定位 [bedroll_straw](../../../../raw/current/scripts/recipes.lua#L422)、[gunpowder](../../../../raw/current/scripts/recipes.lua#L507) 和 [backpack](../../../../raw/current/scripts/recipes.lua#L515)。`diviningrod` 有[实体注册](../../../../raw/current/scripts/prefabs/diviningrod.lua#L203)，但在本版 Lua 中未查到同名配方或 `diviningrod_blueprint` 的另行注册，不能据物资表承诺拿到这张蓝图。[筛选条件](../../../../raw/current/scripts/prefabs/blueprint.lua#L62-L73) · [按键注册及旧分类分支](../../../../raw/current/scripts/prefabs/blueprint.lua#L239-L250)

### checkmate 四箱的用途与边界

`MaxwellHome` 布局分别给四只 `treasurechest` 指定脚本，每只各跑一张表。房间模块与任务模块均有加载入口，`MaxHome` 任务指定同名房间，房间要求该布局 1 份。检索本版 `map/tasksets`、`map/levels` 未见 `MaxHome` 被列作任务，不能据此推断常规森林会生成四箱。[布局注册](../../../../raw/current/scripts/map/layouts.lua#L616-L621) · [房间模块](../../../../raw/current/scripts/map/rooms.lua#L40) · [房间](../../../../raw/current/scripts/map/rooms/test.lua#L85-L90) · [任务模块](../../../../raw/current/scripts/map/tasks.lua#L127) · [任务](../../../../raw/current/scripts/map/tasks/maxwell.lua#L35-L43)

| 布局对象 | 脚本与生成请求 |
|---|---|
| [第一箱](../../../../raw/current/scripts/map/static_layouts/maxwellhome.lua#L4189-L4197) | [chestloot_checkmate_light](../../../../raw/current/scripts/scenarios/chestloot_checkmate_light.lua#L3-L25) 给 `strawhat` 1、`fireflies` 2–4、`twigs` 4–5。 |
| [第二箱](../../../../raw/current/scripts/map/static_layouts/maxwellhome.lua#L4202-L4210) | [chestloot_checkmate_rot](../../../../raw/current/scripts/scenarios/chestloot_checkmate_rot.lua#L3-L17) 单条 `spoiled_food` 80–300 件。件数与所占槽数要分开算。 |
| [第三箱](../../../../raw/current/scripts/map/static_layouts/maxwellhome.lua#L4215-L4223) | [chestloot_checkmate_refined](../../../../raw/current/scripts/scenarios/chestloot_checkmate_refined.lua#L3-L29) 给 `boards` 5–7、`cutstone` 2–4、`rope` 和 `goldnugget` 各 4–5。 |
| [第四箱](../../../../raw/current/scripts/map/static_layouts/maxwellhome.lua#L4228-L4236) | [chestloot_checkmate_magic](../../../../raw/current/scripts/scenarios/chestloot_checkmate_magic.lua#L3-L33) 给 `livinglog`、`nightmarefuel`、`redgem`、`bluegem`、`purplegem`，各自随机取 5–10。 |

## 典型接入

### 改弃船钓具盒的种类或数量

1. **确认海域和候选数**。森林默认任务集的 `ocean_population` 含 `OceanSwell`，它给 `AbandonedBoat1` 和 `AbandonedBoat2` 各设一次 0–1 的计数函数。两者复用同一个布局，对周围物资区做不同替换。[默认任务集](../../../../raw/current/scripts/map/tasksets/forest.lua#L2-L5) · [海域清单](../../../../raw/current/scripts/map/tasksets/forest.lua#L68-L74) · [两个计数](../../../../raw/current/scripts/map/rooms/forest/terrain_ocean.lua#L47-L52) · [两套区域配置](../../../../raw/current/scripts/map/layouts.lua#L1126-L1150)
2. **区分请求和放置成功**。世界有海洋时，生成器使用已解析的海域房间逐个填充。海域的 `countstaticlayouts` 进入 `Ocean_PlaceSetPieces`，计数函数求值后才排队，随后打乱顺序尝试放置，成功数另计。成功放置的实体属性交给 `PopulateWorld_AddEntity` 保留场景名。[房间解析](../../../../raw/current/scripts/map/storygen.lua#L192-L203) · [海洋门禁与调用](../../../../raw/current/scripts/map/forest_map.lua#L884-L896) · [海域填充](../../../../raw/current/scripts/map/ocean_gen.lua#L784-L789) · [实体回调](../../../../raw/current/scripts/map/ocean_gen.lua#L719-L726) · [排队与放置](../../../../raw/current/scripts/map/ocean_gen.lua#L635-L652) · [场景字段](../../../../raw/current/scripts/map/graphnode.lua#L221-L228)
3. **改表时保留分组**。`tacklecontainer_fishing` 从 8 种浮标和 10 种拟饵中按条选取。依次为浮标 0–4、拟饵 1–2、浮标 1–2、拟饵 0–4、浮标 1–2。每条只挑一种，条间可以重复。五条完整执行时合计请求 **3–14 件**，实际占槽取决于并堆等条件。[数量与候选池](../../../../raw/current/scripts/scenarios/tacklecontainer_fishing.lua#L5-L34) · [五条配置](../../../../raw/current/scripts/scenarios/tacklecontainer_fishing.lua#L37-L58) · [调用与导出](../../../../raw/current/scripts/scenarios/tacklecontainer_fishing.lua#L63-L71)
4. **核对过滤**。普通 `tacklecontainer` 在主模拟配置 3×2 槽，过滤函数检查 `oceanfishing_bobber` 或 `oceanfishing_lure` 标签。新增候选时核对物品形态的注册和标签，浮标工厂另有 `_projectile`、`_floater` 变体。[宿主](../../../../raw/current/scripts/prefabs/tacklecontainer.lua#L97-L104) · [工厂入参](../../../../raw/current/scripts/prefabs/tacklecontainer.lua#L140) · [槽位与过滤](../../../../raw/current/scripts/containers.lua#L1622-L1629) · [浮标标签](../../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L260) · [浮标注册](../../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L347-L351) · [拟饵标签](../../../../raw/current/scripts/prefabs/oceanfishinglure.lua#L58) · [拟饵注册](../../../../raw/current/scripts/prefabs/oceanfishinglure.lua#L117)

### 让季节箱先装物资，触发后改变世界状态

两个脚本都在 `OnCreate` 装货，`OnLoad` 把专用回调交给公共陷阱，`OnDestroy` 转交公共清理。下列概率属于各条装箱请求。开箱或敲击另走[[reference/mechanisms/worldgen/containers-lifecycle#首次交互如何消耗陷阱|默认幸运判定]]。

| 脚本 | 初始条目 | 命中后依次执行 |
|---|---|---|
| [chest_summer](../../../../raw/current/scripts/scenarios/chest_summer.lua#L2-L36) | `firestaff` 1（0.33），`cutgrass` 40、`nitre` 40、`rocks` 20、`umbrella` 1（各 0.66），`reflectivevest` 1（0.8），`pickaxe` 1（默认概率）。 | 播放 `dragonfly/distant` 音效，发 `ms_setseason` 传 `summer`，再发两次 `ms_advanceseason`。[回调与接线](../../../../raw/current/scripts/scenarios/chest_summer.lua#L40-L65) |
| [chest_winter](../../../../raw/current/scripts/scenarios/chest_winter.lua#L2-L36) | `icestaff` 1（0.33），`cutgrass` 40、`twigs` 40、`log` 20（各 0.66），`winterhat`、`trunkvest_summer` 各 1（各 0.8），`axe` 1（默认概率）。 | 播放 `deerclops/distant` 音效，传 `winter` 设季，发两次推进事件，最后发 `ms_forceprecipitation` 并传入 `true`。[回调与接线](../../../../raw/current/scripts/scenarios/chest_winter.lua#L40-L64) |

**挂载范围**。[夏季布局](../../../../raw/current/scripts/map/static_layouts/trap_summer.lua#L81-L89)、[冬季布局](../../../../raw/current/scripts/map/static_layouts/trap_winter.lua#L81-L89) 和[落叶林冬季布局](../../../../raw/current/scripts/map/static_layouts/trap_winter_deciduous.lua#L81-L89) 都给普通箱写了场景名。`map/traps.lua` 中三处注册均被注释，因此该沙盒陷阱表不会选中它们。[三个分组](../../../../raw/current/scripts/map/traps.lua#L8-L29) · [导出](../../../../raw/current/scripts/map/traps.lua#L40-L60)

**世界事件的含义**。主模拟的 `seasons` 处理设季并更新模式。每次推进与 `ms_cyclecomplete` 走同一处理器，循环模式剩余天数大于 1 时扣 1 天，否则换季。两次推进不能直接按跨两季计算。`weather` 收到强制降水请求（`true`）时先把水汽推到上限，后续仍看降水模式、当前降水及温度，不能保证立刻下雪。[季节监听](../../../../raw/current/scripts/components/seasons.lua#L467-L470) · [设季](../../../../raw/current/scripts/components/seasons.lua#L349-L364) · [推进](../../../../raw/current/scripts/components/seasons.lua#L267-L305) · [天气监听](../../../../raw/current/scripts/components/weather.lua#L814) · [水汽](../../../../raw/current/scripts/components/weather.lua#L586-L587) · [模式](../../../../raw/current/scripts/components/weather.lua#L887-L893) · [水汽判定](../../../../raw/current/scripts/components/weather.lua#L907-L912) · [雨雪选择](../../../../raw/current/scripts/components/weather.lua#L419-L426)

### 区分蜂群和鬼魂的生成时机

这两份脚本在当前 Lua 检索范围内均未找到原版自动指定它们的入口。以下说明显式挂到合适容器并运行时的行为。

- **`chest_bees`** 只导出 `OnLoad` 和 `OnDestroy`。加载时添加 `childspawner`，指定 `bee`，按蜂箱参数设再生和释放周期、上限 5。初次启动只检查非冬季，随后监听 `isday`，转入非白天时停止出蜂，转入白天且非冬季时启动。生成器按自身更新和离屏条件出蜂，箱子尚未交互也可能出蜂。[安装和监听](../../../../raw/current/scripts/scenarios/chest_bees.lua#L28-L51) · [蜂箱参数](../../../../raw/current/scripts/tuning.lua#L1149-L1153) · [容量](../../../../raw/current/scripts/components/childspawner.lua#L315-L320) · [启停](../../../../raw/current/scripts/components/childspawner.lua#L262-L274) · [更新](../../../../raw/current/scripts/components/childspawner.lua#L207-L219)
- **蜂群命中与落空**。命中才加入 `honey` 6、`honeycomb` 6、`stinger` 5，生成器仍在时尝试放出余蜂再移除组件。能放多少取决于剩余数、唤醒条件和生成是否成功。落空时只走场景的公共清理，没执行移除生成器的分支。该脚本两条路径都没显式撤销 `isday` 观察，回调内部会检查组件是否还在。自定义箱若需一次交互后停止产蜂，在销毁路径另做清理。[物资与命中](../../../../raw/current/scripts/scenarios/chest_bees.lua#L2-L24) · [销毁与导出](../../../../raw/current/scripts/scenarios/chest_bees.lua#L54-L61) · [释放条件](../../../../raw/current/scripts/components/childspawner.lua#L721-L726) · [释放循环](../../../../raw/current/scripts/components/childspawner.lua#L766-L776) · [组件清理](../../../../raw/current/scripts/components/childspawner.lua#L121-L130) · [撤观察](../../../../raw/current/scripts/entityscript.lua#L1290-L1297)
- **`chest_ghosts`** 先装 `cutstone` 3、`goldenshovel` 1、`froglegs` 3。陷阱命中且 `TUNING.GHOST_ENABLED` 为真时，才以箱为圆心、半径取 10 个世界单位，随机起角试 12 个等分点，每个可通行点生成 `ghost`。生成后延迟 1 秒尝试写 `brain.followtarget`。即使关闭了幽灵或没有合适点位，后续仍对有理智组件的触发者请求 −50 理智并向世界请求降水，降水事件不要求触发者有理智组件。[物资](../../../../raw/current/scripts/scenarios/chest_ghosts.lua#L2-L14) · [布点与副作用](../../../../raw/current/scripts/scenarios/chest_ghosts.lua#L18-L52) · [三个入口](../../../../raw/current/scripts/scenarios/chest_ghosts.lua#L54-L70) · [理智常量](../../../../raw/current/scripts/tuning.lua#L2048) · [理智结算](../../../../raw/current/scripts/components/sanity.lua#L377-L387)

鬼魂脚本写的是跟随目标。`ghost` 的 Brain 还会检查目标是否有效、可见、存活和在距离范围内，可能清除目标。[Brain 引入](../../../../raw/current/scripts/prefabs/ghost.lua#L8) · [安装](../../../../raw/current/scripts/prefabs/ghost.lua#L83) · [目标检查](../../../../raw/current/scripts/brains/ghostbrain.lua#L17-L26) · [跟随行为](../../../../raw/current/scripts/brains/ghostbrain.lua#L55-L59)

## 常见陷阱与限制

- **调试成功无法证明正常生成**。`c_doscenario` 对选中实体清旧场景、刷新指定模块缓存、装新执行器并立即运行。`d_spawn_ds` 先生成宿主再做类似处理。验证布局时另查生成记录和实际宿主，复测旧档时也要避免先清掉原执行器。[选中实体](../../../../raw/current/scripts/consolecommands.lua#L332-L349) · [新建实体](../../../../raw/current/scripts/debugcommands.lua#L648-L664)
- **检索边界**。对本版 `scripts/**/*.lua` 查场景全名、布局路径与键、`scenariorunner` 调用、`scenario` 字段转传及 `chest_` 拼接。未查到选用或绑定的判断限于这些路径，外部模组、旧存档和手工传入的名字仍可能执行。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。鬼魂箱命中后仅在启用幽灵时尝试圆周布点。关掉幽灵仍执行理智与降水分支。仅静态核对，未实机测试。
- 源码审阅：2026-12-12，Steam build 26797476。核对物资表、布局绑定、起点与海域调用、季节和天气的事件消费者、蜂群清理和鬼魂跟随。
- 未覆盖：引擎对缺失预制物的处理、各随机种子最终放置结果、全部物品逐件堆叠与保鲜结果。
- 游戏运行：未运行。

返回 [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]]。
