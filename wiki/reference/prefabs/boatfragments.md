---
title: "船碎片（boatfragment03、boatfragment04、boatfragment05）"
created: "2026-11-26"
updated: "2026-12-20"
type: prefab
summary: "船碎片是可锤拆的静态海面障碍，来自森林危险海域初始布置、旧档补填或海上漂浮物生成器。生成器产物约 3–4 个游戏日后沉没，未燃烧时锤拆得 1 块可拾取的木板。"
aliases: ["boatfragment03", "boatfragment04", "boatfragment05", "船碎片", "船体碎片", "锤拆船碎片", "船碎片生成"]
tags: [prefab, loot, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/boatfragments.lua", "languages/chinese_s.po", "entityscript.lua", "standardcomponents.lua", "prefabs/forest.lua", "components/flotsamgenerator.lua", "map/tasksets/forest.lua", "map/rooms/forest/terrain_ocean.lua", "map/forest_map.lua", "map/ocean_gen.lua", "map/graphnode.lua", "gamelogic.lua", "mainfunctions.lua", "savefileupgrades.lua", "components/retrofitforestmap_anr.lua", "actions.lua", "components/workable.lua", "components/lootdropper.lua", "prefabs/boards.lua", "prefabs/boat.lua", "components/edible.lua", "components/eater.lua", "prefabs/cookiecutter.lua", "brains/cookiecutterbrain.lua", "stategraphs/SGcookiecutter.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 船碎片（boatfragment03、boatfragment04、boatfragment05）

## 快速判断

- 三种船碎片都是半径 0.5 的静态海面障碍，动画变体共用锤拆与掉落逻辑。找来源见[生成与沉没](#生成与沉没)，按注册名改外观见[注册与构造](#注册与构造)。
- 完成锤拆会移除碎片，未燃烧时掉 1 块可拾取的木板 `boards`。见[锤拆回收](#锤拆回收)。碎片本体的木食、燃烧和作祟接入见[关联机制导航](#关联机制导航)。
- 海上漂浮物生成器给其产物挂约 3–4 个游戏日的沉没计时。新世界布置、旧档补填和直接实例化碎片走普通工厂，地形放置及工厂本身均不挂这一计时。见[生成与沉没](#生成与沉没)。

## 注册与构造

三种注册的简中基础名均为「船碎片」。`SetPrefabName` 按注册名的大写键取 `STRINGS.NAMES`，三种分别对应 `BOATFRAGMENT03`、`BOATFRAGMENT04`、`BOATFRAGMENT05`。[命名入口 L840-L844](../../../raw/current/scripts/entityscript.lua#L840-L844)、[简中译名 L342345-L342357](../../../raw/current/scripts/languages/chinese_s.po#L342345-L342357)

| 注册名 | 包装工厂 | 变体动画 |
|---|---|---|
| `boatfragment03` | `fn("03", 0.5)`，[L75](../../../raw/current/scripts/prefabs/boatfragments.lua#L75) | `land_03` 接循环 `idle_loop_03` |
| `boatfragment04` | `fn("04", 0.5)`，[L76](../../../raw/current/scripts/prefabs/boatfragments.lua#L76) | `land_04` 接循环 `idle_loop_04` |
| `boatfragment05` | `fn("05", 0.5)`，[L77](../../../raw/current/scripts/prefabs/boatfragments.lua#L77) | `land_05` 接循环 `idle_loop_05` |

`boatfragment01`、`boatfragment02` 仅出现在注释掉的返回项中。[返回表 L73-L77](../../../raw/current/scripts/prefabs/boatfragments.lua#L73-L77)

共享工厂在两端创建 Transform、AnimState、SoundEmitter、Network 和静态障碍物理，播放对应动画并加 `wet` 标签。引擎脚本的 `GetIsWet` 对有效且带该标签的实体返回真。客户端在 `SetPristine` 后提前返回，交互组件由服务端挂载。[工厂 L26-L52](../../../raw/current/scripts/prefabs/boatfragments.lua#L26-L52)、[障碍物理 L658-L669](../../../raw/current/scripts/standardcomponents.lua#L658-L669)、[湿度判定 L794-L801](../../../raw/current/scripts/entityscript.lua#L794-L801)

## 关联机制导航

| 对象 | 接入与证据 |
|---|---|
| `workable`、`lootdropper` | 服务端指定 `HAMMER`、初始工作量 2、共享掉落表 `boatfragment`。完工生成木板并播放 `collapse_small` 木质效果，详见[锤拆回收](#锤拆回收)。[L13-L24](../../../raw/current/scripts/prefabs/boatfragments.lua#L13-L24)、[L62-L68](../../../raw/current/scripts/prefabs/boatfragments.lua#L62-L68) |
| `inspectable`、`hauntable` | 服务端给碎片挂检查与作祟组件，作祟值为 `TUNING.HAUNT_TINY`，工厂无自定义作祟回调。[[reference/components/inspectable#关键接口|检查]]、[[reference/components/hauntable#关键接口|作祟]]。[L58-L60](../../../raw/current/scripts/prefabs/boatfragments.lua#L58-L60) |
| `burnable`、`propagator` | 两个大型 helper 在服务端挂载可燃与热传播组件，分别接默认燃尽回调和可受热引燃的传播配置。[[reference/components/burnable#生命周期|燃烧生命周期]]。[L55-L56](../../../raw/current/scripts/prefabs/boatfragments.lua#L55-L56)、[helper L190-L199](../../../raw/current/scripts/standardcomponents.lua#L190-L199)、[L232-L244](../../../raw/current/scripts/standardcomponents.lua#L232-L244) |
| `edible` | 服务端指定 `FOODTYPE.WOOD`，生命与饥饿值配置均为 0。该类型生成 `edible_WOOD` 标签并接入[木食路径](#海上木食与燃尽)。[L50-L53](../../../raw/current/scripts/prefabs/boatfragments.lua#L50-L53)、[edible L9-L16](../../../raw/current/scripts/components/edible.lua#L9-L16) |
| `timer`、`flotsam` | 漂浮物生成器按生成路径动态补组件和标签，见[生成与沉没](#生成与沉没)。[L303-L319](../../../raw/current/scripts/components/flotsamgenerator.lua#L303-L319) |
| 动画资源 | 声明 `anim/boat_brokenparts.zip`、`anim/boat_brokenparts_build.zip`，用 bank `boat_broken` 和 build `boat_brokenparts_build`。[L1-L5](../../../raw/current/scripts/prefabs/boatfragments.lua#L1-L5)、[L36-L39](../../../raw/current/scripts/prefabs/boatfragments.lua#L36-L39) |

## 生成与沉没

| 来源 | 实际生成 | 沉没计时 |
|---|---|---|
| 森林新世界的 `OceanHazardous` 海区 | 森林任务集把该房间加入海上布置。在启用海洋的世界生成链中，`PopulateOcean` 对匹配 `OCEAN_HAZARDOUS` 的地块执行 `0.15` 布置试掷，再从三种碎片和 `seastack` 的等权候选表中选择。结果写入实体记录，由载入世界时的 `SpawnSaveRecord` 实例化。[任务集 L68-L74](../../../raw/current/scripts/map/tasksets/forest.lua#L68-L74)、[房间 L82-L96](../../../raw/current/scripts/map/rooms/forest/terrain_ocean.lua#L82-L96)、[森林布置 L884-L897](../../../raw/current/scripts/map/forest_map.lua#L884-L897)、[抽取 L16-L51](../../../raw/current/scripts/map/forest_map.lua#L16-L51)、[海区生成 L757-L792](../../../raw/current/scripts/map/ocean_gen.lua#L757-L792)、[写记录 L204-L228](../../../raw/current/scripts/map/graphnode.lua#L204-L228)、[载入 L615-L620](../../../raw/current/scripts/gamelogic.lua#L615-L620)、[实例化 L464-L474](../../../raw/current/scripts/mainfunctions.lua#L464-L474) | 普通实体记录，未挂生成器计时。 |
| 森林旧档 Turn of Tides 补填 | 对旧森林档执行该升级且原地图无海洋时，升级器置 `retrofit_turnoftides`。组件读档后消费标记并清除，对 `OCEAN_HAZARDOUS` 的候选地块以 `0.15` 试掷，在三种碎片和 `seastack` 中等权抽取，通过 `SpawnPrefab` 直接放置。[升级 L900-L917](../../../raw/current/scripts/savefileupgrades.lua#L900-L917)、[恢复标记 L1934-L1945](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L1934-L1945)、[执行 L1467-L1474](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L1467-L1474)、[布置 L143-L151](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L143-L151)、[候选 L188-L203](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L188-L203) | 直接放置，未挂生成器计时。 |
| 运行中的森林世界 | `forest` 挂 `flotsamgenerator`。常规排程到点时，有当前平台的玩家须通过海洋及落点检查，之后加权抽选并生成。三种船碎片各权重 0.3，同表其余四项各 1。详见 [[reference/components/flotsamgenerator#关键接口|漂浮物生成器]]。[挂载 L682-L685](../../../raw/current/scripts/prefabs/forest.lua#L682-L685)、[候选 L19-L28](../../../raw/current/scripts/components/flotsamgenerator.lua#L19-L28)、[落点与排程 L68-L132](../../../raw/current/scripts/components/flotsamgenerator.lua#L68-L132)、[抽取 L185-L188](../../../raw/current/scripts/components/flotsamgenerator.lua#L185-L188)、[生成 L322-L341](../../../raw/current/scripts/components/flotsamgenerator.lua#L322-L341) | 加 `flotsam` 与 `flotsamgenerator_sink` 计时。 |

生成器寿命为 3 个游戏日加不足 1 个游戏日的随机量。到期时，船碎片走默认分支，在原位置生成 `splash_sink` 后移除，不经过锤拆掉落。锤拆等原因提前移除时，`onremove` 清计时与跟踪。生成器存档保存引用、剩余时间与标签状态，读档仅对解析到的实体重新挂接。[寿命 L40-L41](../../../raw/current/scripts/components/flotsamgenerator.lua#L40-L41)、[清理 L205-L220](../../../raw/current/scripts/components/flotsamgenerator.lua#L205-L220)、[挂接 L303-L319](../../../raw/current/scripts/components/flotsamgenerator.lua#L303-L319)、[保存 L377-L399](../../../raw/current/scripts/components/flotsamgenerator.lua#L377-L399)、[重挂 L409-L421](../../../raw/current/scripts/components/flotsamgenerator.lua#L409-L421)

## 锤拆回收

1. `HAMMER` 经 `DoToolWork` 检查工作动作，按工具或执行者的工作量结算。碎片初始剩余工作量为 2，每次计 1 单位且无额外修正时，两次完成。[[reference/components/workable#关键接口|工作量与回调]]。[动作 L1694-L1738](../../../raw/current/scripts/actions.lua#L1694-L1738)、[HAMMER L1781-L1792](../../../raw/current/scripts/actions.lua#L1781-L1792)、[完工 L130-L165](../../../raw/current/scripts/components/workable.lua#L130-L165)
2. 完工回调先 `DropLoot()`，再在原处生成木质 `collapse_small` 并移除本体。共享表中的 `boards: 1.00` 直接进入掉落清单。燃烧期间拆除会经过通用燃烧掉落处理，表项不承诺最终仍为木板。[[reference/components/lootdropper#关键接口|共享表与掉落]]。[回调与掉落表 L13-L24](../../../raw/current/scripts/prefabs/boatfragments.lua#L13-L24)、[共享表消费 L213-L227](../../../raw/current/scripts/components/lootdropper.lua#L213-L227)、[实际掉落 L415-L445](../../../raw/current/scripts/components/lootdropper.lua#L415-L445)
3. 掉出的木板 `boards` 有 `inventoryitem` 和浮水配置，碎片工厂挂载的是场景障碍与锤拆组件。[[reference/prefabs/basic-refined-materials#注册与构造|木板工厂]]。[木板浮水 L13-L23](../../../raw/current/scripts/prefabs/boards.lua#L13-L23)、[入库存 L39-L45](../../../raw/current/scripts/prefabs/boards.lua#L39-L45)、[碎片组件 L46-L68](../../../raw/current/scripts/prefabs/boatfragments.lua#L46-L68)

## 常见陷阱与限制

### 船体沉没的材料

`boat.lua` 中的三个碎片名来自依赖表。`SpawnFragment` 直接生成传入的注册名，木船、海盗船与古董船的 `sinkloot` 传入 `boards`。查其他船型的分支见 [[reference/prefabs/boat#损毁与沉没|船体损毁与沉没]]。另有独立的 [[reference/prefabs/oceanfishableflotsam#获取路径|可垂钓海洋残骸]]，其打捞、冲滩和拾取流程归对应工厂。[依赖 L64-L72](../../../raw/current/scripts/prefabs/boat.lua#L64-L72)、[生成 helper L345-L357](../../../raw/current/scripts/prefabs/boat.lua#L345-L357)、[木船 L784-L794](../../../raw/current/scripts/prefabs/boat.lua#L784-L794)、[海盗船 L923-L933](../../../raw/current/scripts/prefabs/boat.lua#L923-L933)、[古董船 L1002-L1012](../../../raw/current/scripts/prefabs/boat.lua#L1002-L1012)

### 海上木食与燃尽

- [[reference/prefabs/cookiecutter#木食船与受击|饼干切割机]]能将海上的 `edible_WOOD` 碎片选为木食。Brain 要求目标有效、通过近身检查、在海上且没有燃烧或闷烧，随后缓冲 `EAT`。跳跃状态在落水分支执行动作，成功进食后由 `edible` 移除碎片，绕开锤拆回调。[目标 L52-L62](../../../raw/current/scripts/prefabs/cookiecutter.lua#L52-L62)、[筛选 L85-L98](../../../raw/current/scripts/prefabs/cookiecutter.lua#L85-L98)、[食谱及安装 L194-L208](../../../raw/current/scripts/prefabs/cookiecutter.lua#L194-L208)、[Brain L22-L30](../../../raw/current/scripts/brains/cookiecutterbrain.lua#L22-L30)、[执行 L482-L485](../../../raw/current/scripts/stategraphs/SGcookiecutter.lua#L482-L485)、[EAT L799-L807](../../../raw/current/scripts/actions.lua#L799-L807)、[进食 L270-L278](../../../raw/current/scripts/components/eater.lua#L270-L278)、[移除 L216-L224](../../../raw/current/scripts/components/edible.lua#L216-L224)
- 烧至结束走大型可燃 helper 的 `DefaultBurntFn`，按该回调的海面判定决定是否生成灰烬后移除。判为海面时直接移除。该路径没有调用碎片的锤拆掉落。[配置 L190-L199](../../../raw/current/scripts/standardcomponents.lua#L190-L199)、[燃尽 L18-L44](../../../raw/current/scripts/standardcomponents.lua#L18-L44)

## 验证记录

- 源码审阅：2026-11-26，Steam build 26474873，核对三种注册、基础名、三路生成、计时清理、锤拆及木食和燃尽分支。
- 未覆盖地图随机分布的实测频率、旧档迁移实跑、配方与工具的全量变体。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/boats-sailing-index|船只与航海]]
