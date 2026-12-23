---
title: "蜜蜂地雷（beemine、beemine_maxwell）"
created: "2026-11-14"
updated: "2026-12-20"
type: prefab
summary: "mine 组件驱动的阵营地雷：普通蜜蜂地雷（可入栏、无耐久，两版都可锤拆）触发后播 explode 动画，9 帧后先判触发时捕获的目标，为空或失效则在 25 格内兜底找目标，找到才尝试生成 4 只 bee；有选中目标就由地雷给目标发一次 coveredinbees（即使生成全失败或个体无 combat 也发），SetTarget 只对生成成功且有 combat 的个体逐只执行；找不到目标则既不生成也不发事件；布防／弹起状态下每 4~5 秒摇一次铃；麦斯威尔的蚊子陷阱（beemine_maxwell）同工厂、改生成 mosquito、不可入栏，仅世界布景。"
aliases: ["beemine", "beemine_maxwell", "beemine_placer", "蜜蜂地雷", "麦斯威尔的蚊子陷阱", "蚊子陷阱", "蜂雷", "beemine_heart", "beemine_jamjar", "你要蜜蜂地雷吗？", "爆炸蜜蜂罐"]
tags: [prefab, item, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/beemine.lua", "components/mine.lua", "components/workable.lua", "components/lootdropper.lua", "components/hauntable.lua", "components/inventoryitem.lua", "components/deployable.lua", "components/map.lua", "prefabs/bee.lua", "prefabs/mosquito.lua", "components/wisecracker.lua", "map/rooms/forest/blockers.lua", "map/rooms/test.lua", "map/terrain.lua", "map/static_layouts/skeleton_entomologist.lua", "map/tasks.lua", "map/tasks/maxwell.lua", "map/tasksets.lua", "map/tasksets/forest.lua", "prefabs/forest.lua", "prefabskins.lua", "recipes.lua", "actions.lua", "componentactions.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskin.lua", "components/builder.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: standard
---

# 蜜蜂地雷（beemine、beemine_maxwell）

## 快速判断

- 职责与适用：`BeeMine(name, alignment, skin, spawnprefab, isinventory)` 一个工厂出两个注册。触发由 `mine` 组件负责（半径 `TUNING.BEEMINE_RADIUS`＝3、对齐 `player`），命中后**不直接造成伤害**；9 帧后以触发时捕获的 `mine:GetTarget()` 为准，原目标为空或失效时在 25 格内兜底找目标，找到才尝试生成 `TUNING.BEEMINE_BEES`＝4 只 `bee`，且只有生成成功、带 `combat` 的个体才 `SetTarget`。普通版可入栏；两版都可锤拆；Maxwell 版生成 `mosquito`、对齐 `nobody`、不可入栏。[工厂](../../../raw/current/scripts/prefabs/beemine.lua#L175-L256) [注册](../../../raw/current/scripts/prefabs/beemine.lua#L258-L260) [数值](../../../raw/current/scripts/tuning.lua#L1111-L1112)
- 优先使用：触发半径／对齐／复位语义改 [[reference/components/mine]]；锤拆流程改 [[reference/components/workable]]；"可入栏物＋MakePlacer 预览＋deployable"三件套的通用流程归 [[reference/prefabs/farm-plow#部署三件套共享规则主章节|耕地机页的部署三件套主章节]]，本页只写本宿主多出来的部分。
- 重要副作用：**爆炸后会立即 `RemoveComponent("mine")` 与 `RemoveComponent("inventoryitem")` 并 `persists = false`**，实体靠 `animover` 自删——这 9 帧里存档会丢掉整颗雷（源码注释自认）。[爆炸清理](../../../raw/current/scripts/prefabs/beemine.lua#L82-L98)
- 修改边界：本页不重写 `mine` 的搜索／睡眠／存读，也不展开蜂群 AI（`bee`／`mosquito` 的行为归各自页）。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `beemine` | `BeeMine("beemine", "player", "bee_mine", "bee", true)` → `fn()`：实体／`MakeInventoryPhysics`／`SetDeploySmartRadius(DEPLOYSPACING_RADIUS[LESS]/2)`／小地图 `beemine.png`／bank=build `bee_mine`、播 `idle` → 标签 **`mine`**（不是 `trap`）→ `SetPristine` → 主模拟：`mine`（`SetOnExplodeFn`／`SetAlignment`／`SetRadius`／`SetOnResetFn`／`SetOnSprungFn`／`SetOnDeactivateFn`）／`beeprefab = "bee"`／`inspectable`／`lootdropper`／`workable`（HAMMER ×1，两版共用）／`inventoryitem`（`SetSinks(true)`）／`deployable`／`hauntable` → `mine:Reset()` → 接 `OnEntitySleep/Wake` | 无 `finiteuses`：**不会用坏**，只能锤拆或用掉。[工厂体](../../../raw/current/scripts/prefabs/beemine.lua#L190-L253) |
| `beemine_maxwell` | `BeeMine("beemine_maxwell", "nobody", "bee_mine_maxwell", "mosquito", false)` | 资产多插一张 `MINIMAP_IMAGE beemine`（`name ~= "beemine"` 分支）；`isinventory = false` → 不挂 `inventoryitem`／`deployable`，也不做进去的 `SetSinks`；`workable` 在 `isinventory` 判断之前挂，两版都可锤。[资产分支](../../../raw/current/scripts/prefabs/beemine.lua#L176-L188) [调用](../../../raw/current/scripts/prefabs/beemine.lua#L260) |
| `beemine_placer` | `MakePlacer("beemine_placer", "bee_mine", "bee_mine", "idle")` | 只服务普通版放置预览。[注册](../../../raw/current/scripts/prefabs/beemine.lua#L259) |

- **名称核验**：`STRINGS.NAMES.BEEMINE`＝**蜜蜂地雷**、`STRINGS.NAMES.BEEMINE_MAXWELL`＝**麦斯威尔的蚊子陷阱**，均为简中实显名。[蜂雷键](../../../raw/current/scripts/languages/chinese_s.po#L342064-L342067) [Maxwell 键](../../../raw/current/scripts/languages/chinese_s.po#L342069-L342072)
- **皮肤**：`beemine_heart`（你要蜜蜂地雷吗？）、`beemine_jamjar`（爆炸蜜蜂罐）的 `base_prefab` 均为 `beemine`。两种皮肤经 `beemine_init_fn` 应用各自 build，有库存组件时也改图标。制作把所选皮肤交给配方产物，部署在同一个地雷实体上布防与移位。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L2136-L2155) · [宿主列表](../../../raw/current/scripts/prefabskins.lua#L271-L275) · [简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L395210-L395217) · [初始化](../../../raw/current/scripts/prefabskin.lua#L1657-L1658) · [通用皮肤钩子](../../../raw/current/scripts/prefabskin.lua#L106-L134) · [配方](../../../raw/current/scripts/recipes.lua#L509) · [制作产物](../../../raw/current/scripts/components/builder.lua#L723-L727) · [部署](../../../raw/current/scripts/prefabs/beemine.lua#L106-L110)
- **注意：带 `deployable` 的物品不会拿到 `SETMINE`／`SETTRAP` 文案。** `DROP.strfn` 只在 `not invobject:HasActionComponent("deployable")` 时才按标签给文案；普通版挂了 `deployable`，所以那条分支根本不会进入，玩家看到的是部署动作文案而非"设置地雷"（Maxwell 版 `isinventory = false`，连 `deployable` 都没有，也就谈不上丢弃文案）。[drop 分支](../../../raw/current/scripts/actions.lua#L1193-L1206) [deployable 挂载](../../../raw/current/scripts/prefabs/beemine.lua#L239-L241)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`mine` | `SetRadius(3)`／`SetAlignment("player"`｜`"nobody")`／四个回调；`OnExplode(inst)` **忽略 target 参数**，只读 `mine:GetTarget()` | 主模拟；构造尾 `Reset()` | [[reference/components/mine]]；[配置](../../../raw/current/scripts/prefabs/beemine.lua#L216-L222) [读目标](../../../raw/current/scripts/prefabs/beemine.lua#L90) |
| 组件：`workable` | `SetWorkAction(ACTIONS.HAMMER)`／`SetWorkLeft(1)`／`SetOnFinishCallback(onhammered)`；`onhammered` 只调 `mine:Explode(worker)`，**不生成掉落** | 主模拟；两版都挂 | [[reference/components/workable]]；[配置](../../../raw/current/scripts/prefabs/beemine.lua#L228-L231) [锤击](../../../raw/current/scripts/prefabs/beemine.lua#L100-L104) |
| 组件：`lootdropper` | 挂了但从未配置，`onhammered` 也不调 `DropLoot`——结果是不掉任何材料 | 主模拟；两版都挂 | [[reference/components/lootdropper]]；[挂载](../../../raw/current/scripts/prefabs/beemine.lua#L227) |
| 组件：`inventoryitem` | `SetOnPutInInventoryFn(StopRattling)`／`SetOnDroppedFn(OnDropped → mine:Deactivate())`／`SetSinks(true)` | 仅普通版 | [[reference/components/inventoryitem]]；[配置](../../../raw/current/scripts/prefabs/beemine.lua#L233-L242) |
| 组件：`deployable` | `ondeploy = ondeploy`（`mine:Reset()`＋传送）、`SetDeploySpacing(DEPLOYSPACING.LESS)` | 仅普通版 | [[reference/components/deployable]]；[配置](../../../raw/current/scripts/prefabs/beemine.lua#L239-L241) |
| 组件：`hauntable` | `OnHaunt`：未布防→弹飞；已触发→false；按 `HAUNT_CHANCE_RARE` 直接 `mine:Explode(nil)`；否则重播一次摇晃 | 主模拟 | [[reference/components/hauntable]]；[OnHaunt](../../../raw/current/scripts/prefabs/beemine.lua#L155-L173) |
| API／数据：摇晃任务 | `StartRattling`／`StopRattling`／`MineRattle`：`Reset`（构造与部署）与 `SetSprung` 启动，`MineRattle` 每 `4+math.random()` 秒播 `hit`→`idle` 与音效；进包、`Deactivate`、爆炸停止；睡眠记 `nextrattletime`，醒来按剩余或 0.5~5 秒补排 | 主模拟；普通版进包即停 | [任务](../../../raw/current/scripts/prefabs/beemine.lua#L3-L56) [睡眠衔接](../../../raw/current/scripts/prefabs/beemine.lua#L43-L56) |
| API／数据：`TUNING.BEEMINE_*` | 蜂数 4、半径 3 | 编译期常量 | [tuning](../../../raw/current/scripts/tuning.lua#L1111-L1112) |
| 关联 Prefab：`bee`／`mosquito` | `inst.beeprefab` 决定生成什么（普通版 bee、Maxwell 版 mosquito） | 主模拟 | [[reference/prefabs/bee-fireflies|蜜蜂与杀人蜂]]、[[reference/prefabs/mosquito-lightflier|蚊子与光飞者]]；[赋值](../../../raw/current/scripts/prefabs/beemine.lua#L224) |
| 关联 Prefab：bramble-trap | 同族 mine 地雷：可部署、按玩家阵营搜索、耗尽留残骸 | —| [[reference/prefabs/bramble-trap]] |
| 消费端：`coveredinbees` | 找到有效目标后由地雷发一次该事件（生成全失败或个体无 combat 也发）；当前唯一监听者是 `wisecracker`（说一句 `ANNOUNCE_BEES`） | 主模拟派发 | [派发](../../../raw/current/scripts/prefabs/beemine.lua#L78) [监听](../../../raw/current/scripts/components/wisecracker.lua#L157-L159) |

## 关键流程：触发与蜂群

```text
布防  部署动作 → deployable:ondeploy → mine:Reset() + 传送到落点
      （丢地上不布防：inventoryitem 的 ondrop 回调先 mine:Deactivate()）
检测  mine 每 1~2 秒 MineTest：FindEntity(半径 3, must={_combat},
      oneof={monster,character,animal}, 默认 test=存活∧combat:CanBeAttacked,
      cant={notraptrigger,flying,ghost,playerghost,spawnprotection}
           + alignment 标签；普通版 player 额外排 player/possessedbody，
             Maxwell 版 nobody 不额外排)
      → 命中即 Explode(target)
爆炸  OnExplode：停摇晃 → 若已有 spawntask 直接 return（幂等） →
      先捕获 mine:GetTarget() 作为任务参数 → workable:SetWorkable(false)
      → 播 explode/beemine_launch → 9 帧后 SpawnBees(该目标)
      同时：监听 animover→Remove、RemoveComponent inventoryitem/mine、
            persists=false、物理关 → 动画播完自删
蜂群  SpawnBees：原目标 nil 或失效 → FindEntity(25, 无 test/must,
      oneof={character,animal,monster}, cant={insect,playerghost})
      （FindEntity 另排自身与不可见实体；不按 alignment、不查 _combat）
      → 仍无目标：不生成、不发事件
      → 有目标：先记住该目标；尝试生成 4 只 beeprefab，在自身 1 格半径内随机方位传送
      → 仅生成成功且有 combat 的个体 SetTarget(target)
      → 无论四只是否生成成功，最后给该目标 PushEvent("coveredinbees")
锤拆  HAMMER ×1 完成（两版）→ onhammered → mine:Explode(worker)
      → 与触发同一条爆炸链（worker 正常时为蜂群目标），不掉落任何材料
```

- **伤害来自蜂群，不来自地雷**：`OnExplode` 没有 `GetAttacked`，`TUNING.BEE_DAMAGE` 等伤害值归 `bee`／`mosquito` 本体。[OnExplode](../../../raw/current/scripts/prefabs/beemine.lua#L82-L98) [蜂群](../../../raw/current/scripts/prefabs/beemine.lua#L58-L80)
- **`SpawnBees` 的兜底搜索与 `mine` 组件不是一套表**：目标为空或失效时用文件内 `TARGET_CANT_TAGS`／`TARGET_ONEOF_TAGS`，只排 `insect`／`playerghost`，`oneof={character,animal,monster}`，没有 `_combat`、没有默认存活／`CanBeAttacked` 测试，也不按 `alignment`；`FindEntity` 自身另排 `inst` 与不可见实体。它不排 `flying`／`ghost`／`spawnprotection`，可能挑到与组件搜索不同的目标；仍找不到就不生成蜂群、不发事件。[兜底表](../../../raw/current/scripts/prefabs/beemine.lua#L58-L64) [FindEntity](../../../raw/current/scripts/simutil.lua#L31-L42)

## 典型接入

### 换成"触发后生成自定生物"的同型地雷

- 前提与选择：`inst.beeprefab` 是**实例字段**而不是常量，`SpawnBees` 只读它；把生成物换成自有 Prefab 只需覆盖该字段，不必改 `SpawnBees` 本身。
- 生效与撤销：只影响新生成／新读档实例；`SpawnBees` 仅在存在有效目标（原目标有效或 25 格内兜底成功）时尝试生成 4 只，并只对生成成功且带 `combat` 的个体调 `SetTarget`；目标 Prefab 不必带 `combat`，但缺 `combat` 的个体会跳过设目标（生成物仍出现）。
- 原版依据：`inst.beeprefab = spawnprefab`，Maxwell 版即靠这条参数换成 `mosquito`。[赋值](../../../raw/current/scripts/prefabs/beemine.lua#L224) [生成](../../../raw/current/scripts/prefabs/beemine.lua#L66-L77) [双注册差异](../../../raw/current/scripts/prefabs/beemine.lua#L258-L260)

```lua
AddPrefabPostInit("beemine", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    if inst.components.mine == nil then
        return
    end
    inst.beeprefab = "killerbee"
end)
```

- 调整与验证：`killerbee` 与 `bee` 同工厂、带 `combat`，属于可用的替换目标；生成数量仍由 `TUNING.BEEMINE_BEES` 决定。三种入口共用同一条件：①作祟 `OnHaunt` 调 `mine:Explode(nil)`，`GetTarget()` 为 nil，9 帧后走 25 格兜底，仍无目标就不生成也不发 `coveredinbees`；②锤拆 `mine:Explode(worker)`，worker 正常时就是蜂群目标；③正常触发后原目标在 9 帧内失效，兜底搜索启动。另注意有选中目标但四只全没生成时仍会发 coveredinbees；SetTarget 才逐只附条件。示例只做语法检查，未在游戏内执行。

## 世界生成与测试房间（MaxPuzzle3、Minefield）

| 房间／布局 | 摆放 | 证据 |
|---|---|---|
| `Minefield` | `distributepercent = 0.5`，`beemine_maxwell = 4`；**房间定义首行注释即 "DO NOT USE -- it destroys performance, so many mosquitos!!"**，正式任务表未引用（见下） | [房间](../../../raw/current/scripts/map/rooms/forest/blockers.lua#L137-L149) |
| `MaxPuzzle3`（测试房间） | `distributeprefabs.beemine_maxwell = 12`；`map/tasks/maxwell.lua` 另有同名任务定义 | [房间](../../../raw/current/scripts/map/rooms/test.lua#L41-L57) [任务定义](../../../raw/current/scripts/map/tasks/maxwell.lua#L23-L33) |
| `skeleton_entomologist` 静态布局 | 两处 `type = "beemine"`（**普通版**，不是 maxwell 版） | [布局](../../../raw/current/scripts/map/static_layouts/skeleton_entomologist.lua#L83-L90) [第二处](../../../raw/current/scripts/map/static_layouts/skeleton_entomologist.lua#L138-L145) |

- **`MaxPuzzle3` 分三层看，不能直接当实际生成入口**：①测试房间 `map/rooms/test.lua#L41-L57` 摆 12 个 `beemine_maxwell`；②任务定义 `map/tasks/maxwell.lua#L23-L33` 的 `AddTask("MaxPuzzle3")`，`map/tasks.lua#L127` 只是 `require("map/tasks/maxwell")` 加载定义；③实际可达：本快照 `map/tasksets` 全量检索 `MaxPuzzle3` 零命中，现有任务集不会选中它。因此不能把它写成冒险模式实际生成的入口；要证明可达，需补任务集或调试选择端的证据。[任务定义](../../../raw/current/scripts/map/tasks/maxwell.lua#L23-L33) [测试房间](../../../raw/current/scripts/map/rooms/test.lua#L41-L57) [任务集加载](../../../raw/current/scripts/map/tasksets.lua#L77-L80) [默认任务集](../../../raw/current/scripts/map/tasksets/forest.lua#L2-L23)
- **`Minefield` 只走调试／沙盒路径**：在全 `raw/current/scripts` 只有两处命中——房间定义 `map/rooms/forest/blockers.lua#L137` 与 `map/tasks.lua#L110` 的 `everything_sample`（导出为 `tasks.oneofeverything`，`map/tasks.lua#L180`），而后者只在 `worldgen_main.lua#L408-L410` 的 `if debug == true` 分支替换 `choose_tasks` 时使用；`map/tasks/forest.lua`／`caves.lua`／`DLCtasks.lua`／`moonisland_tasks.lua` 均无 `Minefield` 引用。**因此按当前快照，Minefield 只会在该调试／沙盒世界生成路径下出现，正式任务表不生成它**；检索范围为本快照全部 `.lua` 的字面量 `Minefield`，未覆盖引擎侧拼名。[沙盒任务表](../../../raw/current/scripts/map/tasks.lua#L93-L125) [导出](../../../raw/current/scripts/map/tasks.lua#L179-L184) [仅 debug 分支](../../../raw/current/scripts/worldgen_main.lua#L406-L410)
- 瓦片门禁只登记了 `beemine`（禁 ROAD／WOODFLOOR／SCALE／CARPET／CHECKER，另全局追加 ARCHIVE／VAULT 系列），查表按 Prefab 名进行，`beemine_maxwell` 取不到该条目；`Minefield` 的 `value = WORLD_TILES.MARSH`、`MaxPuzzle3` 同为 MARSH，都不在禁止表内。[过滤表](../../../raw/current/scripts/map/terrain.lua#L22) [查表键](../../../raw/current/scripts/components/map.lua#L613-L616) [全局追加](../../../raw/current/scripts/map/terrain.lua#L149-L154)

## 常见陷阱与限制

- **误区：蜜蜂地雷有耐久。** 工厂**没有 `finiteuses`**；`workable`（HAMMER ×1）在 `isinventory` 判断之前挂，**两版都可锤**；`inventoryitem`／`deployable` 只给普通版。它要么被触发炸掉，要么被锤掉，不存在"用了几次坏掉"。[组件清单](../../../raw/current/scripts/prefabs/beemine.lua#L216-L245)
- **误区：锤拆能回收材料。** `lootdropper` 虽挂着但没有任何战利品配置，`onhammered` 也只转发 `mine:Explode(worker)`，所以锤击等于自己踩雷（蜂群以锤击者为目标），不掉落任何物品。[锤击](../../../raw/current/scripts/prefabs/beemine.lua#L100-L104) [无掉落配置](../../../raw/current/scripts/prefabs/beemine.lua#L227)
- **边界：爆炸瞬间的存档会丢雷。** `OnExplode` 立刻卸掉 `mine`／`inventoryitem` 并置 `persists = false`，实体要等动画播完（9 帧后才生成蜂群、之后才 `animover`）才删除；这段窗口内保存，读档后这颗雷不存在，蜂群也不会补发。[清理与注释](../../../raw/current/scripts/prefabs/beemine.lua#L82-L98)
- **边界：Maxwell 版对齐值是 `nobody`。** `alignment` 是"要排除的标签"，全源码没有实体带 `nobody` 标签，因此它等价于"除公共排除表外不额外排除"——玩家也会踩响并成为蚊群目标；真正的过滤仍由 `_combat`＋`monster/character/animal` 与默认 test（存活且 `combat:CanBeAttacked`）决定。[过滤实现](../../../raw/current/scripts/components/mine.lua#L11-L27) [赋值](../../../raw/current/scripts/prefabs/beemine.lua#L218)
- **边界：兜底搜索与组件搜索不是同一份筛选。** `SpawnBees` 在目标为空或失效时另起 `FindEntity(25)`，没有 test、没有 `must`，`oneof={character,animal,monster}`、`cant={insect,playerghost}`；不排 `flying`／`ghost`／`spawnprotection`，也不按 `alignment`。`FindEntity` 自身还排 `inst` 与不可见实体；仍找不到就整段跳过，不生成蜂群也不发事件。[兜底](../../../raw/current/scripts/prefabs/beemine.lua#L60-L80) [FindEntity](../../../raw/current/scripts/simutil.lua#L31-L42)
- **边界：摇铃只在 `rattling` 为真时排。** `Reset`（构造与部署都调）与 `SetSprung` 启动；进包（普通版 `SetOnPutInInventoryFn`）、`Deactivate`（拾起／丢出／传送）、爆炸都会停止。所以从背包丢到地上的雷不摇，布防后才摇；平常周期是 `4 + math.random()`（4~5 秒），`SetSprung` 先排 1 秒；睡眠时把剩余时间记进 `nextrattletime`，醒来若已过期走 `.5 + 4.5 * math.random()` 补排，中途读档不保存该字段（不是 `persists`）。[摇铃](../../../raw/current/scripts/prefabs/beemine.lua#L3-L56)

## 验证记录

- 整页基线为 Steam buildid `26474873`。Steam buildid `26797476` 局部核对两条蜜蜂地雷皮肤的注册、简中键、初始化及制作和部署入口。

- 源码审阅：2026-11-14，steam-buildid:26474873。完整读取 `prefabs/beemine.lua`（260 行）、`components/mine.lua`（230 行）、`components/workable.lua`（208 行）；按需读取 `components/lootdropper.lua` 的 `DropLoot`／`GenerateLoot`、`components/hauntable.lua` 回调段、`components/inventoryitem.lua` 丢弃/入包事件、`components/deployable.lua` 的 `Deploy`、`components/wisecracker.lua` 的 `coveredinbees` 监听、`prefabs/bee.lua`／`prefabs/mosquito.lua` 的注册、`map/rooms/forest/blockers.lua`、`map/rooms/test.lua`、`map/terrain.lua`、`components/map.lua` 过滤查表、`map/static_layouts/skeleton_entomologist.lua`、`map/tasks.lua`、`map/tasks/maxwell.lua`、`map/tasksets.lua`／`map/tasksets/forest.lua` 的任务集加载与默认列表、`prefabs/forest.lua`、`recipes.lua#L509`、`actions.lua` 的 `DROP.strfn`／`DEPLOY.fn`、`componentactions.lua` 的 `mine` 候选、`tuning.lua#L1105-L1106`、`prefabskins.lua` 皮肤表、`languages/chinese_s.po` 名称键。
- 入口反查：`raw/current/scripts` 全量检索 `beemine`——生成／摆放入口为 `map/rooms/forest/blockers.lua#L146`（`beemine_maxwell`）、`map/rooms/test.lua#L50`（`beemine_maxwell`）、`map/static_layouts/skeleton_entomologist.lua#L83`／`#L138`（`type = "beemine"`）；合成入口 `recipes.lua#L509`（木板 1＋蜜蜂 4＋燧石 1，`TECH.SCIENCE_TWO`）；其余命中是皮肤／图鉴／竞技者箱展示位与 `BeeMine` 工厂内的资产分支。未发现 `SpawnPrefab("beemine")` 字面调用；`beemine_maxwell` 只作为房间 `distributeprefabs` 键与 `prefabs/forest.lua` 依赖出现，无循环工厂拼名。
- 未覆盖：`bee`／`mosquito` 的 AI、伤害与生命周期（归各自页）、`PICKABLE` 之外的蜂群行为；`Minefield` 已按字面量全量检索确认为仅调试路径可达，但未核验是否有事件／模组在运行期向任务表追加该房间。
- 是否运行游戏：未运行；以上均为 `26474873` 快照的源码静态审阅，行为未在游戏内复现。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- 组件主章节：[[reference/components/mine]]、[[reference/components/workable]]、[[reference/components/deployable]]、[[reference/components/lootdropper]]、[[reference/components/hauntable]]
- 生成物：[[reference/prefabs/bee-fireflies|蜜蜂与杀人蜂]]、[[reference/prefabs/mosquito-lightflier|蚊子与光飞者]]
- 同族地雷：[[reference/prefabs/trap-teeth|犬牙陷阱]]（有耐久、可复位）、[[reference/prefabs/starfish-trap|海星陷阱]]（不可复用）
- 返回 [[index/reference/prefabs/tools-traps-signals-index|陷阱、工具与信号]]、[[index/reference/prefabs/index|Prefab 索引]]
