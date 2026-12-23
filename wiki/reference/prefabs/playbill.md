---
title: "节目单／舞台剧（playbill 剧目族）"
created: 2026-11-17
updated: "2026-12-20"
type: prefab
summary: "原版 playbill.lua 用同一 makeplay 工厂注册四部舞台剧节目单（the_doll／the_veil／the_vault／the_princess_yoth）：可拾取可交易、把剧本／演员／书封数据交给 playbill 组件；给讲台 GIVE 只调 SwapPlayBill 装载数据、AddPlay 不直接开演，真正开演走 PERFORM→DoPerformance；默认玩偶剧由舞台 setup 在未 loaded 时生成装讲台，公主剧由近人回调在祭坛活跃且无候选时调度生成带奖励的 hedgehound_bush。"
aliases: ["playbill", "节目单", "舞台剧节目单", "playbill_the_doll", "playbill_the_veil", "playbill_the_vault", "playbill_the_princess_yoth", "附魔玩偶", "黑罩", "发条骑士舞台剧"]
tags: [prefab, item, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/playbill.lua", "components/playbill.lua", "components/playbill_lecturn.lua", "components/stageactingprop.lua", "actions.lua", "prefabs/charlie_stage.lua", "prefabs/vaultroom_defs.lua", "standardcomponents.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 节目单／舞台剧（playbill 剧目族）

> 本页是原版实现入口，覆盖 `playbill.lua` 一处工厂产出的四部剧目物品。演出用的木偶 FX 见 [[reference/prefabs/marionette_appear_fx]]；服装来源见 [[reference/prefabs/role-tools]]；发条骑士相关视觉见 [[reference/prefabs/vault_compass_visual]]。`charlie_stage_post`／`charlie_lecturn` 只核验与本族接口相关的部分，演出机制内部不展开。

## 快速判断

- 职责与适用：`playbill.lua` 以 `makeplay(name, assets, prefabs, data)` 一个工厂注册**四部舞台剧节目单**——`playbill_the_doll`（附魔玩偶）、`playbill_the_veil`（黑罩）、`playbill_the_vault`（一份忏悔）、`playbill_the_princess_yoth`（我的四骑士与我）。每部是独立注册名、共用同一 `fn`，差别只在 build／书封、剧本数据与是否可燃。做"舞台剧道具／剧目数据接线／演出门禁"时读本页，工厂在 [L48-L122](../../../raw/current/scripts/prefabs/playbill.lua#L48-L122)、注册返回在 [L124-L128](../../../raw/current/scripts/prefabs/playbill.lua#L124-L128)。
- 优先使用：查"四部剧目注册名／节目单怎么驱动演出／哪部不燃／公主剧什么时候出现"到本页；木偶线影 FX 读 [[reference/prefabs/marionette_appear_fx]]，具体剧本文本与台词不展开。
- 重要副作用：物品把 `scripts`／`costumes`／`starting_act`／`book_build` 交给 `playbill` 组件（[L99-L104](../../../raw/current/scripts/prefabs/playbill.lua#L99-L104)），供讲台读取。`GIVE` 给带 `playbill_lecturn` tag 的讲台只调 `SwapPlayBill` **装载／交换**数据（换书封 override build、`stageactingprop:AddPlay` 只配 `costumes`／`scripts`／`current_act`），**不直接开演**；真正开演另走 `PERFORM`→`stageactingprop:DoPerformance`，且受 `play_in_progress` 等门禁约束（[GIVE](../../../raw/current/scripts/actions.lua#L2297-L2301)、[SwapPlayBill](../../../raw/current/scripts/components/playbill_lecturn.lua#L46-L85)、[AddPlay](../../../raw/current/scripts/components/stageactingprop.lua#L38-L54)、[PERFORM](../../../raw/current/scripts/actions.lua#L1594-L1599)、[演出门禁](../../../raw/current/scripts/components/stageactingprop.lua#L287-L302)）。
- 修改边界：只覆盖四注册的工厂、可燃分支、playbill 组件数据、讲台／舞台接口与公主剧投放门禁；`play_the_*` 剧本内容、`stageactingprop` 演出流程、`yoth_knightmanager` 内部、服装来源不展开。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `playbill_the_doll` | `makeplay("the_doll", ...)` → `fn` | 默认 build `playbill`、无可燃例外；依赖木偶 FX 两注册；[L124](../../../raw/current/scripts/prefabs/playbill.lua#L124) |
| `playbill_the_veil` | `makeplay("the_veil", ..., {build="playbill_void", lectern_book_build="charlie_lectern_void"})` | 黑罩剧，书封 `charlie_lectern_void`；[L125](../../../raw/current/scripts/prefabs/playbill.lua#L125) |
| `playbill_the_vault` | `makeplay("the_vault", ..., {build="playbill_ancient", lectern_book_build="charlie_lectern_ancient", noburn=true})` | 一份忏悔；**唯一 `noburn=true`**（检索范围：本文件 4 处 `makeplay` 实参，仅此一处传 `noburn`），不加 fuel／burnable／propagator，只走 `MakeHauntableLaunch`；[L126](../../../raw/current/scripts/prefabs/playbill.lua#L126) |
| `playbill_the_princess_yoth` | `makeplay("the_princess_yoth", ..., {build="playbill_princess_yoth", lectern_book_build="charlie_lectern_princess"})` | 我的四骑士与我，发条骑士年活动剧目；[L128](../../../raw/current/scripts/prefabs/playbill.lua#L128) |

四注册共用 `fn`：Transform／AnimState／Follower／Network → MakeInventoryPhysics、bank `playbill`／build 由 data 决定、`idle`、Floatable、tag `playbill`＋`furnituredecor` → `SetPristine` → 非主模拟早退；主模拟挂 `inventoryitem`（换图标为 build）、`furnituredecor`、`inspectable`、`tradable`、`playbill`，再按 `noburn` 分流（[L60-L119](../../../raw/current/scripts/prefabs/playbill.lua#L60-L119)）。每个注册还按 `require("play_"..name)` 载入对应剧本，并把木偶 FX 两注册列入依赖表（[L53-L58](../../../raw/current/scripts/prefabs/playbill.lua#L53-L58)、[依赖](../../../raw/current/scripts/prefabs/playbill.lua#L7-L46)）。

**名称**：四注册各有独立简中名（msgid 换行含"舞台剧"）：`PLAYBILL_THE_DOLL`＝"附魔玩偶\n舞台剧"、`PLAYBILL_THE_VEIL`＝"黑罩\n舞台剧"、`PLAYBILL_THE_VAULT`＝"任务完成\n一份忏悔"、`PLAYBILL_THE_PRINCESS_YOTH`＝"《我的四骑士与我》\n舞台剧"（[po](../../../raw/current/scripts/languages/chinese_s.po#L349799-L349817)）。注册名逐字取 `Prefab("playbill_"..name, ...)` 拼接后的实际值，与文件名 `playbill.lua` 不同——**没有名为 `playbill` 的注册**（检索范围：`source_index.py query prefab playbill` 全库 0 命中，且本文件 return 块仅 4 个拼接注册），标题的"节目单／舞台剧"是族主题描述，不是官方译名。

**生成入口/检索缺口**：
- `playbill_the_doll` 是**默认节目单**：舞台主体 [[reference/prefabs/charlie-stage-post#注册与舞台构造|charlie_stage_post]] 的 `DoTaskInTime(0, setup)` 在 `not inst.loaded`（首次放置、非读档）时生成一座讲台并 `SpawnPrefab("playbill_the_doll")` 当场 `SwapPlayBill` 装上，不是"玩家靠近才生成"（[setup L274-L292](../../../raw/current/scripts/prefabs/charlie_stage.lua#L274-L292)、[调度注册 L616-L639](../../../raw/current/scripts/prefabs/charlie_stage.lua#L616-L639)）。
- `playbill_the_veil` 由戴特定面具的玩家进入 `playerprox` 近人回调（`onplayernear`）时生成（[L400-L427](../../../raw/current/scripts/prefabs/charlie_stage.lua#L400-L427)）。
- `playbill_the_princess_yoth` 由同一近人回调在**祭坛活跃**（`yoth_knightmanager:IsKnightShrineActive()`）且附近未发现该候选时调度：`spawnhound(inst, "playbill_the_princess_yoth", …)` 先生成一只 `hedgehound_bush` 并 `SetReward("playbill_the_princess_yoth")`，节目单是这只树篱刺犬的掉落奖励，不是直接投放的地面节目单；"2 秒"是 `delay_princess_playbill_check` 的**重复预约间隔**（节流），不是查重后立刻生成（[onplayernear L401-L462](../../../raw/current/scripts/prefabs/charlie_stage.lua#L401-L462)、[spawnhound L141-L151](../../../raw/current/scripts/prefabs/charlie_stage.lua#L141-L151)）。
- `playbill_the_vault` 出现在 vault 房间的家具陈设（[vaultroom_defs.lua:1048](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1048)）。未逐场景穷举世界生成布点，按已定位的消费入口处理。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `组件：playbill` | 写入 `book_build`／`costumes`／`scripts`／`starting_act` 并把 `current_act` 初始化为起始幕；组件自身只有 `SetCurrentAct`／`OnSave`／`OnLoad` | 主模拟；数据由 `play_the_*` 提供 | [挂载](../../../raw/current/scripts/prefabs/playbill.lua#L99-L104)、[组件](../../../raw/current/scripts/components/playbill.lua#L2-L27) |
| `组件：furnituredecor` | 挂组件并预置 `furnituredecor` tag（优化），可被 vault 房间的 `furnituredecortaker` 收纳为陈设 | 主模拟；`the_vault` 由 vaultroom_defs 放进房间 | [挂载](../../../raw/current/scripts/prefabs/playbill.lua#L82-L94)、[收纳](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1048) |
| `组件：fuel`＋burnable／propagator | 非 `the_vault` 三注册挂 fuel（`SMALL_FUEL`）与小型可燃／传播；`the_vault` 跳过 | 主模拟；`noburn` 分支决定 | [分流](../../../raw/current/scripts/prefabs/playbill.lua#L106-L116) |
| `组件：hauntable` | 经 helper 添加；`noburn` 用 `MakeHauntableLaunch`，其余用 `MakeHauntableLaunchAndIgnite` | 主模拟；两者都只抛飞、不点燃 | [分流](../../../raw/current/scripts/prefabs/playbill.lua#L106-L116)、[LaunchAndIgnite](../../../raw/current/scripts/standardcomponents.lua#L1127-L1131)、[MakeHauntableLaunch](../../../raw/current/scripts/standardcomponents.lua#L1092-L1096)、[OnHauntLaunch](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072) |
| `消费链：playbill_lecturn` | `GIVE` 触发 `SwapPlayBill` 装载／交换本族数据、换书封 override build，`stageactingprop:AddPlay` 只配 `costumes`／`scripts`／`current_act` 数据不演出；开演另由 `PERFORM`→`DoPerformance`（受 `play_in_progress` 门禁） | 主模拟；节目单被 `ACTIONS.GIVE` 给带 `playbill_lecturn` tag 的讲台 | [GIVE](../../../raw/current/scripts/actions.lua#L2297-L2301)、[SwapPlayBill](../../../raw/current/scripts/components/playbill_lecturn.lua#L46-L85)、[AddPlay](../../../raw/current/scripts/components/stageactingprop.lua#L38-L54)、[PERFORM](../../../raw/current/scripts/actions.lua#L1594-L1599) |
| `宿主：charlie_stage_post` | 默认玩偶剧由 `setup` 在未 `loaded` 时生成装讲台；公主剧由近人回调在祭坛活跃且无候选时调度生成带奖励的 `hedgehound_bush`；按面具投放黑罩剧 | 主模拟；`yoth_knightmanager:IsKnightShrineActive()` 为真才走公主剧分支，2 秒为重复预约间隔 | [setup](../../../raw/current/scripts/prefabs/charlie_stage.lua#L274-L292)、[近人回调](../../../raw/current/scripts/prefabs/charlie_stage.lua#L401-L462)、[spawnhound](../../../raw/current/scripts/prefabs/charlie_stage.lua#L141-L151) |
| `Prefab：marionette_appear_fx`／`marionette_disappear_fx` | 四注册依赖表都列两注册，演出时由剧本 `marionetteon`／`off` 调用 | 依赖声明＋剧本调用，见专页 [[reference/prefabs/marionette_appear_fx]] | [依赖](../../../raw/current/scripts/prefabs/playbill.lua#L7-L46) |
| `资源：`anim/playbill.zip` 及各剧 build、INV_IMAGE | 共用 bank `playbill`，按 build 切剧目外观；书封 override build 由讲台应用 | 原版资源，自备需对齐 bank／build／图标 | [assets](../../../raw/current/scripts/prefabs/playbill.lua#L1-L46) |

## 常见陷阱与限制

- **边界：`noburn` 只有 `the_vault` 一部。** 其余三部挂 fuel／burnable／propagator 并可作燃料；`the_vault` 只走 `MakeHauntableLaunch`，既不加燃料组件也不进燃烧链。不要因为"节目单"是纸就推断全部可燃或全部不燃。[分流](../../../raw/current/scripts/prefabs/playbill.lua#L106-L116)
- **误区：可燃剧目会被作祟点燃。** `the_vault` 用 `MakeHauntableLaunch`，其余三部用 `MakeHauntableLaunchAndIgnite`。两者和 `MakeHauntableLaunchAndSmash` 共用抛飞回调，返回 true，不点燃也不砸碎。[LaunchAndIgnite](../../../raw/current/scripts/standardcomponents.lua#L1127-L1131)、[MakeHauntableLaunch](../../../raw/current/scripts/standardcomponents.lua#L1092-L1096)、[MakeHauntableLaunchAndSmash](../../../raw/current/scripts/standardcomponents.lua#L1098-L1102)、[OnHauntLaunch](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072)
- **边界：公主剧是活动期分支，且投放的是带奖励的刺犬而非直接节目单。** `playbill_the_princess_yoth` 由 `onplayernear` 在 `yoth_knightmanager:IsKnightShrineActive()` 为真、且附近未发现该节目单候选（含以 `hedgeitem` 形式携带的 `hedgehound`）时才调度；`delay_princess_playbill_check` 的 2 秒是**重复预约间隔**（节流重试），到点 `spawnhound` 生成 `hedgehound_bush` 并 `SetReward` 该节目单。不是任意存档／时刻常驻，也不是直接生成地面节目单。[近人回调](../../../raw/current/scripts/prefabs/charlie_stage.lua#L401-L462)、[spawnhound](../../../raw/current/scripts/prefabs/charlie_stage.lua#L141-L151)
- **边界：节目单只是数据载体，装载不等于开演。** 本族物品自身没有演出状态机；`GIVE`→`SwapPlayBill` 装载、`AddPlay` 配数据，真正开演走 `PERFORM`→`DoPerformance`。`playbill` 组件存的 `current_act` 与舞台 `stageactingprop` 实际读到的 `current_act` 是**两个字段**：`SwapPlayBill` 给舞台的 `play_data.current_act` 取的是 `starting_act`（不是组件当时存的 `current_act`），组件侧 `current_act` 另由 `ChangeAct`／组件存档维护；真正的台词／动作在 `play_the_*` 剧本里。[组件](../../../raw/current/scripts/components/playbill.lua#L2-L27)、[AddPlay 数据](../../../raw/current/scripts/components/playbill_lecturn.lua#L70-L84)、[stageactingprop](../../../raw/current/scripts/components/stageactingprop.lua#L38-L54)
- **读档顺序：讲台侧是 postpass 恢复，再交换、舞台从起始幕取 current_act。** `playbill_lecturn:LoadPostPass` 通过 `playbill_item_id` 在 `DoTaskInTime(0)` 里 `SwapPlayBill`，依赖 `self.stage` 此时已加载；交换时给舞台的 `current_act`／`starting_act` 都取节目单的 `starting_act`。本族物品侧无自己的 `OnLoadPostPass`（组件 `OnLoad` 只恢复它自己存的 `current_act`，与舞台读到的字段分开）。[组件读档](../../../raw/current/scripts/components/playbill.lua#L21-L25)、[讲台读档](../../../raw/current/scripts/components/playbill_lecturn.lua#L97-L110)、[交换](../../../raw/current/scripts/components/playbill_lecturn.lua#L70-L84)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。the_vault 用普通抛飞，其余三部用 LaunchAndIgnite。两路共享抛飞回调，返回真且不点火。仅静态核对，未实机测试。
- 2026-11-21，Steam build 26474873。核对默认节目单由舞台主体的首次部署回调装入讲台，以及舞台的相关导航。

- 源码审阅：2026-11-17，steam-buildid 26474873。`prefabs/playbill.lua` 全文逐行核对（makeplay 四注册、共同 `fn`、`noburn` 分流、依赖表）；`components/playbill.lua`／`playbill_lecturn.lua` 全文，`charlie_stage.lua` 只核节目单投放与活动门禁段，`vaultroom_defs.lua`／`standardcomponents.lua` 定向核对，`.po` 四条名称键按精确键命中。外检 R26/R27 轮补核 `actions.lua` 的 GIVE／PERFORM 两条入口、`stageactingprop.lua` 的 `AddPlay`／`DoPerformance` 门禁、`charlie_stage.lua` 的 `setup`／`spawnhound`／近人回调。
- 未覆盖：四部 `play_the_*` 剧本内容、`stageactingprop` 演出流程内部、`yoth_knightmanager` 内部、服装／木偶 FX 机制、全部世界生成布点。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/cave-ancient-shadow-index|洞穴、远古、祭坛与影界任务物（暂行索引）]]
