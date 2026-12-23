---
title: "岩浆虫卵族四注册（lavae_egg、lavae_egg_cracked、lavae_cocoon、lavae_tooth）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "三份 prefab 文件的四个岩浆虫相关注册（两枚卵同文件，冷冻虫卵与尖牙各一文件）：完整卵与同名裂开态的孵化链（加热 10 秒裂开、裂开后舒适 960 秒、玩家靠近才出宠）、冷冻虫卵其实是宠物岩浆虫冻死后的掉物与孤儿院配方材料、岩浆虫尖牙是孵化产物兼宠物绑定物；含两枚卵共用「岩浆虫卵」译名的区分方式与龙蝇／克劳斯包裹两条获取路径。"
aliases: ["lavae_egg", "lavae_egg_cracked", "lavae_cocoon", "lavae_tooth", "岩浆虫卵", "裂开的岩浆虫卵", "冷冻虫卵", "岩浆虫尖牙"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lavae_egg.lua", "prefabs/lavae_cocoon.lua", "prefabs/lavae_tooth.lua", "prefabs/lavae_pet.lua", "prefabs/lavae.lua", "prefabs/dragonfly.lua", "prefabs/tallbirdegg.lua", "components/klaussackloot.lua", "mods.lua", "components/hatchable.lua", "components/petleash.lua", "components/inventoryitem.lua", "components/inventoryitem_replica.lua", "components/lootdropper.lua", "components/heater.lua", "components/bait.lua", "components/trap.lua", "brains/molebrain.lua", "stategraphs/SGlavae.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 岩浆虫卵族四注册（lavae_egg、lavae_egg_cracked、lavae_cocoon、lavae_tooth）

## 快速判断

- 职责与适用：`lavae_egg.lua` 出两枚「岩浆虫卵」（完整／裂开），两者共用同一套 `hatchable` 配置与同一个状态回调；`lavae_cocoon.lua` 的冷冻虫卵是独立物品（不是卵的另一种状态）；`lavae_tooth.lua` 的岩浆虫尖牙是孵化的产物兼宠物绑定物。[四注册](../../../raw/current/scripts/prefabs/lavae_egg.lua#L191-L192)、[冷冻虫卵](../../../raw/current/scripts/prefabs/lavae_cocoon.lua#L39-L39)、[尖牙](../../../raw/current/scripts/prefabs/lavae_tooth.lua#L89-L89)
- 优先使用：判断「这枚蛋能不能自己孵」「放进背包还孵不孵」看[孵化时序](#孵化时序)；判断「冷冻虫卵能不能保鲜或延后孵化」看[冷冻虫卵的定位](#冷冻虫卵的定位)。
- 重要副作用：完整卵一进入 `crack` 就被换成 `lavae_egg_cracked` 并自删，所以**完整卵本身永远走不到 `hatch`**；孵化产物不是成年岩浆虫，而是「尖牙＋宠物岩浆虫」。[换实体](../../../raw/current/scripts/prefabs/lavae_egg.lua#L83-L91)、[出宠](../../../raw/current/scripts/prefabs/lavae_egg.lua#L27-L38)
- 修改边界：`hatchable` 的温区／进度／存读规则归 [[reference/components/hatchable]]，宠物绑定语义归 [[reference/prefabs/beef-bell]]（S1），宠物本身的饥饿／烹饪／发光等行为不在本页。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `lavae_egg` | `default()` → `common_fn("idle")`：`MakeInventoryPhysics`、bank／build `lavae_egg`、缩放 0.75、`SetPristine` → 端分界 → `inventoryitem`（`SetSinks(true)`）、`inspectable`（`getstatus = describe`）、`hatchable`（`SetOnState(OnHatchState)`、`SetCrackTime(LAVAE_HATCH_CRACK_TIME)`、`SetHatchTime(LAVAE_HATCH_TIME)`、`SetHatchFailTime(LAVAE_HATCH_FAIL_TIME)`、`SetHeaterPrefs(true,true,true)`、`StartUpdating()`）、放下／放入回调、`OnLoadPostPass` | 岩浆虫卵／Lavae Egg；**没有 `playerprox`**，所以 `CheckHatch` 对它是空转。[工厂](../../../raw/current/scripts/prefabs/lavae_egg.lua#L121-L173) |
| `lavae_egg_cracked` | `cracked()` → 同一个 `common_fn("happy")`，端分界后把 `hatchable.state` 直接赋成 `"comfy"`（不走 `OnState`），再挂 `playerprox`（`SetDist(4, 6)`、`SetOnPlayerNear(CheckHatch)`） | 同样显示「岩浆虫卵」；唯一能真正孵化的形态，也是 `lavae_egg_cracked` 的唯一生成点（`lavae_egg` 的 `crack` 分支）。[工厂](../../../raw/current/scripts/prefabs/lavae_egg.lua#L175-L189)、[唯一生成点](../../../raw/current/scripts/prefabs/lavae_egg.lua#L85-L85) |
| `lavae_cocoon` | `fn()`：bank／build `lavae_cocoon`、`molebait` 标签、`SetPristine` → 端分界 → `inspectable`、`inventoryitem`（下沉）、`MakeHauntableLaunch`、`bait` | 冷冻虫卵／Chilled Lavae；**没有 `hatchable`／`health`／`lootdropper`**，不含任何温度或孵化逻辑。[工厂](../../../raw/current/scripts/prefabs/lavae_cocoon.lua#L7-L37) |
| `lavae_tooth` | `fn()`：bank／build `lavae_egg_tooth`、缩放 0.75、`MakeInventoryFloatable("small", 0.05)`、`donotautopick` 标签、`SetPristine` → 端分界 → `inventoryitem`、`inspectable`、`leader`、`petleash`（`SetPetPrefab("lavae_pet")`、`SetOnSpawnFn`、`SetOnDespawnFn`） | 岩浆虫尖牙／Lavae Tooth；宠物被绑定在**尖牙**这件物品上（`petleash` 把宠物存进尖牙的存档、并让宠物成为尖牙的跟随者）。[工厂](../../../raw/current/scripts/prefabs/lavae_tooth.lua#L49-L87) |

### 名称核验

`STRINGS.NAMES.LAVAE_EGG` 与 `STRINGS.NAMES.LAVAE_EGG_CRACKED` 的 `msgid` 都是 "Lavae Egg"、简中都是**岩浆虫卵**，两个键各命中一次；因此界面与鼠标悬停**无法靠名字区分**这两枚蛋。两枚卵也共用一个 `lavae_egg` build，且都没有设置 `imagename`／`INV_IMAGE`；物品栏图标按 `inst.prefab` 回退成 `<prefab>.tex`（与 build 无关），所以「同 build ⇒ 图标相同」并不成立；两个图标名随 prefab 不同（`lavae_egg.tex`／`lavae_egg_cracked.tex`），两枚贴图在美术上是否可辨需要 `images/` 资产——本快照 `raw/current` 只有 `BUILD.txt` 与 `scripts/`，本页未核。程序侧可靠区分是注册名与 `hatchable.state`；表现侧另有世界动画（完整卵 `idle`／裂开态 `happy`）与裂痕。[LAVAE_EGG](../../../raw/current/scripts/languages/chinese_s.po#L347400-L347402)、[LAVAE_EGG_CRACKED](../../../raw/current/scripts/languages/chinese_s.po#L347405-L347407)、[同 build](../../../raw/current/scripts/prefabs/lavae_egg.lua#L131-L133)、[两形态动画](../../../raw/current/scripts/prefabs/lavae_egg.lua#L165-L189)、[图标回退](../../../raw/current/scripts/components/inventoryitem_replica.lua#L151-L157)

`STRINGS.NAMES.LAVAE_COCOON`＝冷冻虫卵（msgid "Chilled Lavae"，注意原文不是 egg）、`STRINGS.NAMES.LAVAE_TOOTH`＝岩浆虫尖牙；`STRINGS.NAMES.LAVAE_PET`＝超级可爱岩浆虫是本页产物的名字，供对照。[LAVAE_COCOON](../../../raw/current/scripts/languages/chinese_s.po#L347395-L347397)、[LAVAE_TOOTH](../../../raw/current/scripts/languages/chinese_s.po#L347415-L347417)、[LAVAE_PET](../../../raw/current/scripts/languages/chinese_s.po#L347410-L347412)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`hatchable` | 两枚卵共用同一配置；`SetOnState(OnHatchState)` 接管 `crack`／`uncomfy`／`comfy`／`hatch`／`dead` 五个状态的表现与副作用 | 仅主模拟；`StartUpdating` 在工厂里就调用，`dead`／`hatch` 后不再更新 | [[reference/components/hatchable]]；[配置](../../../raw/current/scripts/prefabs/lavae_egg.lua#L148-L155)、[状态回调](../../../raw/current/scripts/prefabs/lavae_egg.lua#L83-L112) |
| 组件：`playerprox` | 只有裂开态挂（`SetDist(4, 6)`）：进入 4 格触发 `CheckHatch`，离开 6 格复位 | 这正是「卵到点也必须有人靠近才出宠」的原因 | [[reference/components/playerprox]]；[挂载](../../../raw/current/scripts/prefabs/lavae_egg.lua#L184-L186) |
| 组件：`heater`（**不是**卵自己挂） | `hatchable` 每 3 秒以半径 4（`HATCH_CAMPFIRE_RADIUS`）搜索带 `HASHEATER` 的实体，累加 `heater:GetHeat(inst)`，正值为加热、负值为制冷 | 温区判定完全看别的实体的热源，不看卵自身温度 | [搜索与累加](../../../raw/current/scripts/components/hatchable.lua#L106-L136)、[常量](../../../raw/current/scripts/tuning.lua#L1257-L1258) |
| 组件：`lootdropper` | 两枚卵都**没有在工厂里挂**该组件，只在需要掉东西时现挂：`SpawnLavae` 生成尖牙、`DropLoot` 在冻死分支掉 `rocks` | 运行时挂载，所以「卵一定有 lootdropper」不成立 | [[reference/components/lootdropper]]；[现挂](../../../raw/current/scripts/prefabs/lavae_egg.lua#L27-L38)、[冻死掉落](../../../raw/current/scripts/prefabs/lavae_egg.lua#L50-L56) |
| 组件：`inventoryitem` | 卵：可下沉、放下即恢复孵化更新、放入背包即停止更新；尖牙：可漂浮、`donotautopick`；冷冻虫卵：可下沉 | 背包暂停由 prefab 自己接线，组件不管 | [[reference/components/inventoryitem]]；[卵的接线](../../../raw/current/scripts/prefabs/lavae_egg.lua#L143-L160) |
| 组件：`petleash`＋`leader` | 尖牙持有 1 只 `lavae_pet`；`LinkPet` 让宠物成为尖牙的跟随者并把宠物存进尖牙的存档（宠物自身 `persists=false`） | 仅主模拟；`IsFull()` 只按 1 只上限判 | [[reference/prefabs/beef-bell]]（同型绑定语义）；[上限与存档](../../../raw/current/scripts/components/petleash.lua#L160-L206) |
| 组件：`bait`（＋`molebait` 标签） | 冷冻虫卵挂 `bait` 组件与 `molebait` 标签：鼹鼠会把它当诱饵搬走，陷阱的诱饵标签表也认 `molebait` | 只在主模拟挂 `bait` | [[reference/prefabs/mole]]；[诱饵判定](../../../raw/current/scripts/brains/molebrain.lua#L56-L65)、[标签表](../../../raw/current/scripts/components/trap.lua#L264-L264) |
| SG／Brain：`SGlavae`／`lavaepetbrain`（产物侧） | 产出的 `lavae_pet` 与成年 `lavae` 共用 `SGlavae`；冻死时 `thaw_break` 把掉落表换成宿主自己的 `FrozenLootTable` | 与本页四注册只是产物关系 | [[reference/prefabs/lavae_move_fx]]（同宿主的移动拖尾）；[冻碎换表](../../../raw/current/scripts/stategraphs/SGlavae.lua#L339-L352) |
| API／数据：`TUNING.LAVAE_HATCH_*`／`HATCH_*` | `CRACK_TIME` 10 秒、`HATCH_TIME`＝`total_day_time×2`＝960 秒、`HATCH_FAIL_TIME`＝`night_time`＝60 秒；`HATCH_UPDATE_PERIOD` 3 秒、`HATCH_CAMPFIRE_RADIUS` 4 格 | 编译期常量；时间基准见 [tuning](../../../raw/current/scripts/tuning.lua#L19-L29) | [孵化常量](../../../raw/current/scripts/tuning.lua#L2655-L2657)、[组件常量](../../../raw/current/scripts/tuning.lua#L1257-L1258) |
| 关联 Prefab：`lavae_pet` | 孵化产物：`SpawnLavae` 先生成尖牙，再让尖牙的 `petleash` 在卵的位置生成宠物 | 喂养、发热与冻碎见[[reference/prefabs/lavae#宠物孵出喂养与热量|超级可爱岩浆虫]] | 源码入口：[宠物](../../../raw/current/scripts/prefabs/lavae_pet.lua#L79-L182) |
| 关联 Prefab：`lavae`（成年岩浆虫） | **不是**本页卵的产物：它是龙蝇的 `rampingspawner` 小兵，冻死掉 `houndfire`／`rocks` | 与卵无生成关系，只有同 bank／同 SG | 源码入口：[成年虫](../../../raw/current/scripts/prefabs/lavae.lua#L1-L30) |
| 资源：`anim/lavae_egg.zip`、`anim/lavae_cocoon.zip`、`anim/lavae_egg_tooth.zip`、`sound/together.fsb` | 四件物品的 bank／build 与音效；卵与尖牙都缩放 0.75 | 原版资源，不随页分发 | [卵资产](../../../raw/current/scripts/prefabs/lavae_egg.lua#L1-L4)、[虫卵与尖牙资产](../../../raw/current/scripts/prefabs/lavae_tooth.lua#L1-L4) |

## 关键流程

### 孵化时序

```text
完整卵（lavae_egg）
  hatchable 每 3 秒结算：半径 4 内有净正热源才累计 progress；一旦离开热源 progress 清零
  progress ≥ 10 秒 → OnState("crack")
    宿主：SpawnPrefab("lavae_egg_cracked") 到同一位置 → 播 crack → pushed happy 循环 → 自删
裂开态（lavae_egg_cracked）
  工厂直接把 hatchable.state 设为 "comfy"；playerprox 4/6 格
  comfy 时 progress 累计到 960 秒 → OnState("hatch") → CheckHatch
      玩家在 4 格内且卵未被持有 → StartSpawn：canbepickedup=false、播 hatch
      动画结束（animover）→ SpawnLavae：生成 lavae_tooth → 尖牙的 petleash 在卵位置生成 lavae_pet → 卵 Remove
  不适（净热值 ≤ 0 或附近有吸热源）累计 60 秒 → OnState("dead")
      42 帧后 DropLoot（loot_cold = { "rocks" }）、canbepickedup=false、persists=false、播 toocold → animover 自删
```

- **`hatchable` 的温区只有「要不要加热／制冷」两个布尔**：本卵 `SetHeaterPrefs(true, true, true)`、`SetChillerPrefs` 保持默认全 `false`（不是 `nil`），所以只要净热值 ≤ 0 就置 `toocold` 并累计不适；`toohot` 在这套偏好下不会被置真（源码 `OnHatchState` 的注释「lavae egg can never be too hot」与此一致）。[偏好](../../../raw/current/scripts/prefabs/lavae_egg.lua#L154-L154)、[判定](../../../raw/current/scripts/components/hatchable.lua#L139-L189)
- **完整卵到不了自己的 `hatch`**：`crack` 一触发宿主就换成裂开态并自删；即使有办法让它停在 `hatch`，`CheckHatch` 还要求 `playerprox`，而完整卵没有这个组件。[检查条件](../../../raw/current/scripts/prefabs/lavae_egg.lua#L58-L65)
- **背包里不孵**：`OnPutInInventory` 调 `StopUpdating`，`OnDropped` 恢复并立刻补一次 `CheckHatch`；读档时 `OnLoadPostPass` 因为组件加载顺序可能反了，会再查一次 `IsHeld()`。[暂停与恢复](../../../raw/current/scripts/prefabs/lavae_egg.lua#L67-L81)
- **冻死分支的掉落是现挂的**：`DropLoot` 先 `AddComponent("lootdropper")` 再 `SetLoot(loot_cold)`，所以只会掉 `rocks`，不会走分享掉落表。[掉落](../../../raw/current/scripts/prefabs/lavae_egg.lua#L50-L56)

### 获取

| 注册 | 获取路径 | 证据 |
|---|---|---|
| `lavae_egg` | 龙蝇共用掉落表里 1 项 0.33 概率；克劳斯袋常规第四包从 `giant_loot3` 的 8 项中取 2 个不同项，岩浆虫卵新抽命中率 2/8＝25%。旧档可沿用预抽结果 | [龙蝇表](../../../raw/current/scripts/prefabs/dragonfly.lua#L38-L43)、[挂表](../../../raw/current/scripts/prefabs/dragonfly.lua#L562-L562)、[第三池](../../../raw/current/scripts/components/klaussackloot.lua#L24-L34)、[包裹抽取与存读](../../../raw/current/scripts/components/klaussackloot.lua#L127-L169) |
| `lavae_egg_cracked` | 无独立获取路径：`SpawnPrefab("lavae_egg_cracked")` 在 `raw/current/scripts` 全量检索只有 `lavae_egg.lua` 一处（另一处是同文件的注册行） | [唯一生成点](../../../raw/current/scripts/prefabs/lavae_egg.lua#L85-L85) |
| `lavae_cocoon` | 宠物岩浆虫**冻死**时：`lavae_pet` 的 `FrozenLootTable = "lavae_pet_frozen"`，`SGlavae` 的 `thaw_break` 换表后掉落（该表只有 `lavae_cocoon` 1.0） | [宿主设置](../../../raw/current/scripts/prefabs/lavae_pet.lua#L171-L172)、[掉落表](../../../raw/current/scripts/prefabs/lavae_pet.lua#L18-L21)、[换表](../../../raw/current/scripts/stategraphs/SGlavae.lua#L339-L352) |
| `lavae_tooth` | 只由卵孵化时生成；本快照配方表没有它（`recipes.lua` 全文件检索 `lavae_tooth` 零命中） | [生成点](../../../raw/current/scripts/prefabs/lavae_egg.lua#L31-L36) |

### 冷冻虫卵的定位

- 它**不是**「保存起来的岩浆虫卵」，也没有任何温度或孵化逻辑：组件只有 `inspectable`／`inventoryitem`／`hauntable`／`bait`，没有 `hatchable`。把它放进冰箱或火边不会推进任何状态。[组件清单](../../../raw/current/scripts/prefabs/lavae_cocoon.lua#L28-L34)
- 实际用途两条：①孤儿院的宠物配方材料 `critter_dragonling_builder`（`lavae_cocoon` 1＋[[reference/prefabs/crockpot-flower-salad-and-hot-chili#腹内升温与宠物配方|辣椒炖肉]] `hotchili` 1，`TECH.ORPHANAGE_ONE`）；②`bait`＋`molebait` 物品，会被鼹鼠当成诱饵搬走。[配方](../../../raw/current/scripts/recipes.lua#L824-L824)、[诱饵](../../../raw/current/scripts/brains/molebrain.lua#L56-L65)
- 与之对照：同名的成年 `lavae` 冻死用的是另一张表 `lavae_frozen`（`houndfire`＋`rocks`），不掉冷冻虫卵。[成年虫掉落表](../../../raw/current/scripts/prefabs/lavae.lua#L23-L30)

### 岩浆虫尖牙

- 尖牙本身就是「牵宠物的绳」：`petleash` 上限 1 只，`LinkPet` 把宠物设为尖牙的跟随者并把宠物写进尖牙的存档；宠物被移除时 `OnPetLost` 在**持有者对应格位**放一份 `ash` 并删除尖牙。[绑定](../../../raw/current/scripts/components/petleash.lua#L160-L173)、[丢失转换](../../../raw/current/scripts/prefabs/lavae_tooth.lua#L32-L47)
- 宠物被 `OnDespawn` 撤下时只播 `small_puff` 并移除宠物，尖牙保留；孵化时先查 `petleash:IsFull()`，满员就**根本不调用** `SpawnPetAt`（尖牙已生成、卵照删）。[撤下](../../../raw/current/scripts/prefabs/lavae_tooth.lua#L26-L30)、[孵化前的判空](../../../raw/current/scripts/prefabs/lavae_egg.lua#L31-L37)

## 典型接入

### 放宽卵的加热判定半径

- 前提与选择：`modmain.lua` 直接改常量表（`TUNING` 由 mod 环境直接导出，不必经 `GLOBAL`）；`hatchable:OnUpdate` 每次结算现读 `TUNING.HATCH_CAMPFIRE_RADIUS`，所以改表对下一帧生效。
- 生效与撤销：这是**全局**改动，而且改的是**正负热量的共同搜索半径**——`OnUpdate` 用同一个半径找带 `HASHEATER` 的实体、再按 `heater:GetHeat` 的符号累加，半径放大后远处的冷源（负热量）也会进来与火源互相抵消。对其它 `hatchable` 宿主是否「变松」要看它自己的偏好：高脚鸟蛋是 `SetHeaterPrefs(false, nil, true)`，白天排斥加热，多出来的热源反而会让它 `toohot`。撤销＝去掉该行并重载。
- 原版依据：读取点 [hatchable](../../../raw/current/scripts/components/hatchable.lua#L106-L136)、常量 [tuning](../../../raw/current/scripts/tuning.lua#L1257-L1258)、[高脚鸟蛋偏好](../../../raw/current/scripts/prefabs/tallbirdegg.lua#L210-L216)、[TUNING 导出](../../../raw/current/scripts/mods.lua#L278-L278)。

```lua
-- modmain.lua：加热判定半径 4 → 6 格（影响所有 hatchable 宿主）
TUNING.HATCH_CAMPFIRE_RADIUS = 6
```

- 调整与验证：单位是游戏距离（格），不是像素；改大后同一热源覆盖更远，同时也把更远的冷源纳入计算，净热值可能反降。本页只做源码核对，未在游戏内验证改值后的实际孵化表现。

## 常见陷阱与限制

- **误区：可以按名字或掉落区分两枚「岩浆虫卵」。** 两者的 `msgid` 与简中都完全相同，`lavae_egg_cracked` 也没有独立获取路径，只能由完整卵裂开产生；按名字区分会在代码与界面上同时失效，请按注册名（`lavae_egg`／`lavae_egg_cracked`）或 `hatchable.state` 区分。[名称](../../../raw/current/scripts/languages/chinese_s.po#L347400-L347407)、[唯一生成点](../../../raw/current/scripts/prefabs/lavae_egg.lua#L85-L85)
- **误区：冷冻虫卵能保鲜或延缓孵化。** 它没有 `hatchable`，也不参与任何温区判定；它的来源是宠物冻死，去向是孤儿院配方与诱饵。[组件清单](../../../raw/current/scripts/prefabs/lavae_cocoon.lua#L28-L34)
- **边界：卵的产物是宠物，不是成年岩浆虫。** `SpawnLavae` 生成 `lavae_tooth` 并让它的 `petleash` 生成 `lavae_pet`；成年 `lavae` 是龙蝇的小兵，两条链没有生成关系。[出宠](../../../raw/current/scripts/prefabs/lavae_egg.lua#L27-L38)、[成年虫](../../../raw/current/scripts/prefabs/lavae.lua#L1-L30)
- **边界：`hatch` 状态不等于马上出宠。** 到点后 `hatchable` 已 `StopUpdating` 并停在该状态，必须等 `playerprox` 观察到玩家进入 4 格、且卵不在背包里，才播孵化动画。[检查](../../../raw/current/scripts/prefabs/lavae_egg.lua#L58-L65)
- **边界：冻死掉落是单表必掉，不是共享表。** 走的是 `SetLoot({ "rocks" })` 的固定名单，与 `lootdropper` 的共享表、权重、配方返还都无关。[掉落](../../../raw/current/scripts/prefabs/lavae_egg.lua#L50-L56)
- **边界：尖牙丢了宠物就不再回来。** 宠物死亡会在原格位换成一撮 `ash`（尖牙一起消失），这不是「换一只新宠」；想再要一只只能重新孵卵。[掉落转换](../../../raw/current/scripts/prefabs/lavae_tooth.lua#L32-L47)
- **未使用的函数**：`lavae_egg.lua` 里的 `SpawnEggtooth` 定义后没有任何调用点（本文件仅定义处命中），真正生成尖牙的是 `SpawnLavae`；读代码时不要把两者当成两条路径。[死代码](../../../raw/current/scripts/prefabs/lavae_egg.lua#L22-L25)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。岩浆虫卵在第三池新抽命中率为 1/4，区别于龙蝇掉落表中的 0.33。仅静态核对，未实机测试。
- 源码审阅：2026-11-17，steam-buildid:26474873。通读 `prefabs/lavae_egg.lua`（192 行）、`prefabs/lavae_cocoon.lua`（39 行）、`prefabs/lavae_tooth.lua`（89 行）；按需读取 `components/hatchable.lua` 全文、`components/petleash.lua` 的绑定与存档段、`prefabs/lavae_pet.lua` 的掉落表设置、`prefabs/lavae.lua` 的掉落表、`prefabs/dragonfly.lua` 的共享表与挂表、`components/klaussackloot.lua` 的抽签段、`stategraphs/SGlavae.lua` 的冻碎换表、`brains/molebrain.lua` 的诱饵判定、`components/trap.lua` 的诱饵标签表、`recipes.lua` 的孤儿院配方、`tuning.lua` 的孵化常量与时间基准、`languages/chinese_s.po` 名称键。
- 未覆盖：`lavae_pet` 的饥饿／烹饪／发光行为与 `lavaepetbrain`、`hatchable` 各组件的热源输出算法（分属各自页面）、孤儿院小动物从配方到孵化的完整链。
- 游戏运行：未运行；以上均为该快照的源码静态审阅，孵化计时、背包暂停与冻死掉落未在游戏内复现。

## 相关链接

[[reference/components/hatchable]]、[[reference/components/lootdropper]]、[[reference/components/inventoryitem]]、[[reference/prefabs/lavae_move_fx]]、[[reference/prefabs/beef-bell]]（宠物绑定共享口径）、[[reference/prefabs/ashes-and-charcoal]]（宠物与灰烬的食性关系）。
- 返回 [[index/reference/prefabs/capture-and-companions-index|捕获、养殖与伙伴物品（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]。
