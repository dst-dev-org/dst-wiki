---
title: "留声机与唱片（phonograph／record）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "音频播放主章节：留声机是可摆在地面使用的唱片机，塞进带 phonograph_record 标签的唱片会走开机流程，但要有有效曲目、整机未被持有并真正进入 play_song 才起播，实际起播后 64 秒自动关停（定时上限；音频事件长度与是否循环未核），期间照护 8 格内作物；唱片只有两首内置曲目，五首具名曲目以 record 皮肤的形态存在。本体另有 7 个皮肤。"
aliases: ["phonograph", "decor_phonograph_cawnival", "decor_phonograph_fantasy", "decor_phonograph_hallowed", "decor_phonograph_handmade", "decor_phonograph_rose", "decor_phonograph_western", "phonograph_blueprint", "record", "record_creepyforest", "record_drstyle", "record_efs", "record_hallowednights", "record_blueprint", "留声机", "唱片", "惊悚森林", "D.R.风格", "E.F.S.", "万圣夜", "播放音乐", "作物照护", "decor_phonograph_advent", "姜饼留声机", "record_advent", "冬季盛宴唱片"]
tags: [prefab, item, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/phonograph.lua", "prefabs/records.lua", "components/trader.lua", "components/machine.lua", "components/inventory.lua", "components/furnituredecor.lua", "prefabskins.lua", "prefabskin.lua", "prefabs/skinprefabs.lua", "prefabs.lua", "skin_assets.lua", "skin_strings.lua", "prefabs/blueprint.lua", "recipes.lua", "tuning.lua", "actions.lua", "componentactions.lua", "gamemodes.lua", "constants.lua", "languages/chinese_s.po", "strings.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 留声机与唱片（phonograph／record）

## 快速判断

- 职责与适用：`phonograph`（留声机）是"唱片机设施"——本体是物品，丢在地上即可当设施用（`structure`＋`recordplayer`＋`groundonlymachine` 标签），自带一张有效唱片槽（容量 15，实际只留一张，见播放链）；`record`（唱片）是带 `phonograph_record` 标签的物品，也是本页曲目的载体。播放链（本批音频主章节）就在本页，[[reference/prefabs/w-radio]] 只引用不复述。
- 优先使用：改自动关机时限用 `PHONOGRAPH_PLAY_TIME`（只影响起播到关机的秒数，不改变音频事件长度／循环）；照护半径用 `PHONOGRAPH_TEND_RANGE`；曲目实际时长与循环取决于音频资源。自定义唱片的交付组件、识别标签和曲目字段见“典型接入”。唱片槽的通用件是 `inventory`＋`trader`，开关状态机是 [[reference/components/machine]]。
- 重要副作用：塞唱片时**先清空再放回**——上一张唱片会被丢到地上，然后这张重新塞回去并自动开机；从实际起播算起 64 秒自动停（不是塞片或开机的时刻）；锤 1 下整机拆毁：槽内唱片掉出，另按配方材料返还 50%（金块 2＋电子元件 1＋齿轮 1）。
- 修改边界：放置／取回语义归 [[reference/components/furnituredecor]]、[[reference/components/furnituredecortaker]]；皮肤机制归 [[reference/prefabs/decor-tableware]] 的"皮肤与蓝图纸"小节；本页只写本族自己的接线与差异。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `phonograph` | `Prefab("phonograph", fn, assets, prefabs)`（[L225](../../../raw/current/scripts/prefabs/phonograph.lua#L225-L225)），依赖数组只声明 `record`（[L8-L11](../../../raw/current/scripts/prefabs/phonograph.lua#L8-L11)）；pristine 前加 5 个标签（`structure`／`trader`／`recordplayer`／`furnituredecor`／`groundonlymachine`，[L153-L159](../../../raw/current/scripts/prefabs/phonograph.lua#L153-L159)） | 组件：`furnituredecor`、`inspectable`、`inventory`、`inventoryitem`、`lootdropper`、`machine`（地面专用）、`trader`（唱片槽）、`workable`（HAMMER 1 下）、`MakeHauntable`（[L181-L220](../../../raw/current/scripts/prefabs/phonograph.lua#L181-L220)）；另挂 `MiniMapEntity` 与小地图图 |
| `record` | `Prefab("record", fn, assets)`（[L115](../../../raw/current/scripts/prefabs/records.lua#L115-L115)）；pristine 前加 `cattoy`／`phonograph_record` 标签（[L82-L83](../../../raw/current/scripts/prefabs/records.lua#L82-L83)），并建 `net_string record_displayname`（[L88](../../../raw/current/scripts/prefabs/records.lua#L88-L88)） | 组件：`inventoryitem`、`inspectable`、`tradable`、`MakeHauntableLaunchAndIgnite`（[L99-L104](../../../raw/current/scripts/prefabs/records.lua#L99-L104)）；出生调 `SetRecord()` 落到 `default` 曲目（[L110](../../../raw/current/scripts/prefabs/records.lua#L110-L110)） |
| `record_advent`／`_creepyforest`／`_drstyle`／`_efs`／`_hallowednights` | 均为 `record` 的曲目皮肤，由 `CreatePrefabSkin` 注册、`record_init_fn` 带曲目名（[L10377-L10425](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10377-L10425)） | 主模拟把 `songToPlay_skin` 写进实例、把显示名换成皮肤名（[L2984-L3002](../../../raw/current/scripts/prefabskin.lua#L2984-L3002)）；留声机优先读它（[L94-L101](../../../raw/current/scripts/prefabs/phonograph.lua#L94-L101)） |
| `decor_phonograph_*` 7 个 | `phonograph` 的皮肤，`base_prefab = "phonograph"`；没有叫 `decor_phonograph` 的本体 prefab（[L3772-L3846](../../../raw/current/scripts/prefabs/skinprefabs.lua#L3772-L3846)） | 主模拟调用 `basic_init_fn` 设置皮肤并更新物品栏图标。[清单](../../../raw/current/scripts/prefabskins.lua#L1452-L1461)、[基础设置](../../../raw/current/scripts/prefabskin.lua#L106-L121) |
| `phonograph_blueprint`／`record_blueprint` | 由 `blueprint.lua` 按配方动态生成（[L239-L244](../../../raw/current/scripts/prefabs/blueprint.lua#L239-L244)） | 两条配方都非 `nounlock`、科技等级为正（`TECH.SCIENCE_TWO`），因此两张都会生成（[L62-L74](../../../raw/current/scripts/prefabs/blueprint.lua#L62-L74)） |

Steam build `27075228` 中，留声机的注册名和动画 bank 仍为 `phonograph`，动画包换为 `anim/decor_phonograph.zip`，初始 build 与清除皮肤时恢复的 build 都是 `decor_phonograph`。物品栏图标和小地图资源仍用 `phonograph`。[资源](../../../raw/current/scripts/prefabs/phonograph.lua#L1-L6)、[初始动画](../../../raw/current/scripts/prefabs/phonograph.lua#L149-L151)、[皮肤回调](../../../raw/current/scripts/prefabskin.lua#L316-L317)、[恢复外观](../../../raw/current/scripts/prefabskin.lua#L130-L134)

名称核验：`STRINGS.NAMES.PHONOGRAPH`＝留声机（[po:349634-349637](../../../raw/current/scripts/languages/chinese_s.po#L349634-L349637)）、`STRINGS.NAMES.RECORD`＝唱片（[po:351289-351292](../../../raw/current/scripts/languages/chinese_s.po#L351289-L351292)）；五首具名唱片的皮肤面板名走 `SKIN_NAMES.record_*`，物品实显名走 `STRINGS.NAMES.RECORD_*`（`record_init_fn` 把 `record_displayname` 设为皮肤 build 名，`DisplayNameFn` 再取 `STRINGS.NAMES[大写名]`；两组文本同值）[显示名选择](../../../raw/current/scripts/prefabs/records.lua#L57-L65)、[冬季盛宴键](../../../raw/current/scripts/strings.lua#L4211)（[po:351294-351317](../../../raw/current/scripts/languages/chinese_s.po#L351294-L351317)）。

配方与科技：留声机＝金块 3＋电子元件 2＋齿轮 1，`TECH.SCIENCE_TWO`（[L1051](../../../raw/current/scripts/recipes.lua#L1051)）；唱片＝洞穴蝙蝠翅膀 1＋木炭 1，`TECH.SCIENCE_TWO`＋指定图标（[L1052](../../../raw/current/scripts/recipes.lua#L1052)）。两条都无 `placer`——造出来是物品，丢到地上才成为"设施"。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`inventory` | 唱片槽：容量取全局 `MAXITEMSLOTS`（默认 15，[constants.lua L652](../../../raw/current/scripts/constants.lua#L652-L652)、[取值函数](../../../raw/current/scripts/gamemodes.lua#L311-L313)）；收片成功后，回调先 `DropEverything` 再放回新唱片，因此通常只留一张 | 仅 `phonograph`；服务端 | [[reference/components/inventory]]；[挂载](../../../raw/current/scripts/prefabs/phonograph.lua#L187-L187) |
| 组件：`trader` | 收唱片：`SetAcceptTest` 装的 `test` 只认 `phonograph_record` 标签，`deleteitemonaccept = false` 让物品留在槽里 | 仅 `phonograph`；服务端 | [[reference/components/trader]]；[接线](../../../raw/current/scripts/prefabs/phonograph.lua#L205-L208) |
| 组件：`machine` | 开关：`turnonfn = TryToPlayRecord`、`turnofffn = StopPlayingRecord`、`enabled` 初值 false、`SetGroundOnlyMachine(true)` | 仅 `phonograph`；客户端靠标签出候选（[候选](../../../raw/current/scripts/componentactions.lua#L2768-L2781)） | [[reference/components/machine]]；[接线](../../../raw/current/scripts/prefabs/phonograph.lua#L198-L202) |
| 组件：`workable` | 锤 1 下：先 `DropRecord` 再 `DropLoot`，落 `collapse_small`（木质）后移除 | 仅 `phonograph`；服务端 | [[reference/components/workable]]；[接线](../../../raw/current/scripts/prefabs/phonograph.lua#L211-L214) |
| 组件：`SoundEmitter` | 播放通道名 `"ragtime"`，停止时先 `KillSound` 再播结束音 | 仅 `phonograph`；服务端发起 | Wiki 待建；[播放](../../../raw/current/scripts/prefabs/phonograph.lua#L83-L92)、[停止](../../../raw/current/scripts/prefabs/phonograph.lua#L49-L65) |
| 组件：`furnituredecor` | 只加组件与 pristine 标签，没有上桌回调；被摆上餐桌时由家具端接管 | 两端 | [[reference/components/furnituredecor]]；[挂载](../../../raw/current/scripts/prefabs/phonograph.lua#L181-L181) |
| 标签：`phonograph_record` | 留声机用此标签筛选可接受的物品，取歌时只读带标签的第一件 | 唱片侧；两端都有标签 | [接受判定](../../../raw/current/scripts/prefabs/phonograph.lua#L32-L36)、[取歌](../../../raw/current/scripts/prefabs/phonograph.lua#L94-L101) |
| 数据：`songToPlay`／`songToPlay_skin` | 曲目字符串＝SoundEmitter 的路径；皮肤曲目优先 | 唱片侧（服务端） | [RECORDS 表](../../../raw/current/scripts/prefabs/records.lua#L8-L11)、[SetRecord](../../../raw/current/scripts/prefabs/records.lua#L13-L40) |
| 关联 Prefab：`record`（皮肤 5 个） | 五首具名曲目均由皮肤注入 | 见"皮肤与曲目" | [皮肤注册](../../../raw/current/scripts/prefabskins.lua#L1593-L1600) |

## 关键流程

### 播放链（本批音频主章节）

1. **收唱片**。`tradable` 为符合条件的目标提供 `GIVE` 候选。进入 `GIVE` 的 `trader` 分支后，若 `AbleToAccept` 不通过，动作返回 `false, reason`，其中 `reason` 可为 `nil`。通过后调用 `AcceptGift`，它会再查一次 `AbleToAccept`，然后由 `WantsToAccept` 调用留声机注册的 `ShouldAcceptItem` 检查 `phonograph_record` 标签。只有实际收片才走下一步。[动作执行](../../../raw/current/scripts/actions.lua#L2284-L2329)、[动作候选](../../../raw/current/scripts/componentactions.lua#L1869-L1877)、[接收门禁与顺序](../../../raw/current/scripts/components/trader.lua#L104-L134)、[接线](../../../raw/current/scripts/prefabs/phonograph.lua#L205-L208)、[标签判定](../../../raw/current/scripts/prefabs/phonograph.lua#L32-L36)
2. **先清空、再放回**：收片时 `AcceptGift` 因为 `deleteitemonaccept = false` 会先把唱片塞进留声机的 `inventory`，随后才调 `onaccept = OnGetItemFromPlayer`（[L129-L164](../../../raw/current/scripts/components/trader.lua#L129-L164)）；该回调第一件事是 `DropRecord()`——在播就先关机、把 `machine.enabled` 置假、`DropEverything()` 把（包括刚塞进去的）唱片全丢出来——再把这张唱片 `GiveItem` 放回去，播 `open` 动画，若没开就 `TurnOn`（[L38-L46](../../../raw/current/scripts/prefabs/phonograph.lua#L38-L46)）。源码注释直说这是为了让目标物品"失而复得"。
3. **开机校验**：`TryToPlayRecord` 取 `GetRecordSong()`（槽里第一张的 `songToPlay_skin` 或 `songToPlay`）；没歌或正被手持时把 `enabled` 置假并返回，否则置真、`PushAnimation("play_loop", true)`、延迟 0 秒调 `play_song`（`IsHeld()` 认任何直接 owner，装在容器里也算被持有；[L103-L114](../../../raw/current/scripts/prefabs/phonograph.lua#L103-L114)）。
4. **播与副作用**：`play_song` 在命名通道 `"ragtime"` 播歌，并起两个任务——`TUNING.PHONOGRAPH_PLAY_TIME`＝64 秒后自动 `TurnOffMachine`（计时从进入 `play_song` 时起算，即实际起播，不是开机时刻）；每秒一次 `song_update`，对半径 `TUNING.PHONOGRAPH_TEND_RANGE`＝8 内的 `tendable_farmplant` 调 `farmplanttendable:TendTo()`（[L83-L92](../../../raw/current/scripts/prefabs/phonograph.lua#L83-L92)、[L67-L74](../../../raw/current/scripts/prefabs/phonograph.lua#L67-L74)、[tuning.lua L8049-L8050](../../../raw/current/scripts/tuning.lua#L8049-L8050)）。
5. **停机链与五条路径**：`StopPlayingRecord` 取消 `_play_song_task`（零延迟起播任务）与 `_tend_update_task`（每秒照护）、回 `idle`、`KillSound("ragtime")`、播 `gramaphone_end`、推 `turnedoff`（[L49-L65](../../../raw/current/scripts/prefabs/phonograph.lua#L49-L65)）；它**不取消** `_stop_song_task`——那是 `play_song` 每次成功播放时先取消再重排的自动关机定时（[L86-L89](../../../raw/current/scripts/prefabs/phonograph.lua#L86-L89)）。五条路径分开看：
   - **装片**：`GIVE` 触发收片回调后 → `DropRecord`（在播则先 `TurnOff`）→ `GiveItem` 放回 → `open` 动画 → 没开就 `TurnOn`（步骤 2，[L38-L46](../../../raw/current/scripts/prefabs/phonograph.lua#L38-L46)）。
   - **开机状态**：`Machine:TurnOn` 先调 `turnonfn`，随后**无条件**写 `ison`（[machine L86-L93](../../../raw/current/scripts/components/machine.lua#L86-L93)）；`ison` 为真不等于真的在播。
   - **实际起播**：`TryToPlayRecord` 只在"槽里有歌且未被手持"时排 `play_song`，否则把 `enabled` 置假后返回（[L103-L114](../../../raw/current/scripts/prefabs/phonograph.lua#L103-L114)）。
   - **手动停止**：右击 → `machine:TurnOff()` → `StopPlayingRecord`；旧 `_stop_song_task` 仍在，到点会再触发一次 `TurnOffMachine`（重复停机不报错，会再推一次 `turnedoff`）。
   - **到时关停**：`play_song` 的 64 秒定时 → `TurnOffMachine` → `machine:TurnOff()` → `StopPlayingRecord`（[L83-L92](../../../raw/current/scripts/prefabs/phonograph.lua#L83-L92)、[L76-L81](../../../raw/current/scripts/prefabs/phonograph.lua#L76-L81)）。
6. **客户端**：声音由服务端 `SoundEmitter` 播出，Lua 侧没有为播放单独写 RPC／netvar；客户端能不能出"关机"候选看 `machine` 的标签（`turnedon`／`enabled`／`groundonlymachine`），不看声音状态。引擎侧广播细节不在本页核验范围。
7. **状态恢复**：`machine.enabled` 初值 `false`，没唱片时不出开关；`OnDroppedFromInventory` 与实体 `OnLoad` 只在有唱片时把它置真（[L123-L134](../../../raw/current/scripts/prefabs/phonograph.lua#L123-L134)）。`machine` 组件另存自己的 `ison` 并在读档时重调开关（[machine L50-L61](../../../raw/current/scripts/components/machine.lua#L50-L61)），所以"是否续播"要同时看 `ison` 与 `TryToPlayRecord` 的判定（槽里有歌、未被手持），不能只看实体 `OnLoad`。

### 唱片与曲目

- `records.lua` 的 `RECORDS` 只有两项：`default`＝`dontstarve/music/gramaphone_ragtime`、`balatro`＝`…gramaphone_balatro`（带自己的 build 与图标）（[L8-L11](../../../raw/current/scripts/prefabs/records.lua#L8-L11)）。`SetRecord` 会把曲目写进 `songToPlay`。仅在未关联皮肤时更新显示名、检视名和库存图标，同时按曲目配置决定是否切换 build（[L13-L40](../../../raw/current/scripts/prefabs/records.lua#L13-L40)）。
- 五首具名曲目是**皮肤**：`record_init_fn` 设 `songToPlay_skin`、把显示名覆盖成皮肤名、记 `linked_skinname`、挂皮肤音效（[L2984-L3002](../../../raw/current/scripts/prefabskin.lua#L2984-L3002)）。清除皮肤时恢复基础曲目外观并清空 `songToPlay_skin` 和 `linked_skinname`，下次取歌回落到 `songToPlay`。[清除](../../../raw/current/scripts/prefabskin.lua#L3003-L3018)、[优先级](../../../raw/current/scripts/prefabs/phonograph.lua#L94-L101)
- 存读：`record` 只存非 `default` 的 `recordname`（[L43-L55](../../../raw/current/scripts/prefabs/records.lua#L43-L55)）；皮肤关系由皮肤系统自己恢复，不写进存档的这几个字段。

### 皮肤与曲目（机制见餐桌页主章节）

| 皮肤注册名 | 简中名（SKIN_NAMES po 行） | 备注 |
|---|---|---|
| `decor_phonograph_advent` | 姜饼留声机（[简中](../../../raw/current/scripts/languages/chinese_s.po#L398600-L398602)） | 本体皮肤 |
| `decor_phonograph_cawnival` | 鸦年华氛围机（[398605-398607](../../../raw/current/scripts/languages/chinese_s.po#L398605-L398607)） | 本体皮肤 |
| `decor_phonograph_fantasy` | 花之旋律（[398610-398612](../../../raw/current/scripts/languages/chinese_s.po#L398610-L398612)） | 本体皮肤 |
| `decor_phonograph_hallowed` | 幽美旋律发声器（[398615-398617](../../../raw/current/scripts/languages/chinese_s.po#L398615-L398617)） | 本体皮肤 |
| `decor_phonograph_handmade` | 田园唱机（[398620-398622](../../../raw/current/scripts/languages/chinese_s.po#L398620-L398622)） | 本体皮肤 |
| `decor_phonograph_rose` | 镀金玫瑰留声机（[398625-398627](../../../raw/current/scripts/languages/chinese_s.po#L398625-L398627)） | 本体皮肤 |
| `decor_phonograph_western` | 客厅留声机（[398630-398632](../../../raw/current/scripts/languages/chinese_s.po#L398630-L398632)） | 本体皮肤 |
| `record_advent` | 冬季盛宴（[简中](../../../raw/current/scripts/languages/chinese_s.po#L410185-L410187)） | 曲目皮肤，[音频事件](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10377-L10385)为 `dontstarve/music/gramaphone_wintersfeast2026` |
| `record_creepyforest` | 惊悚森林（[410190-410192](../../../raw/current/scripts/languages/chinese_s.po#L410190-L410192)） | 曲目皮肤，`gramaphone_creepyforest` |
| `record_drstyle` | D.R.风格（[410195-410197](../../../raw/current/scripts/languages/chinese_s.po#L410195-L410197)） | 曲目皮肤，`…_drstyle` |
| `record_efs` | E.F.S.（[410200-410202](../../../raw/current/scripts/languages/chinese_s.po#L410200-L410202)） | 曲目皮肤，`…_efs` |
| `record_hallowednights` | 万圣夜（[410205-410207](../../../raw/current/scripts/languages/chinese_s.po#L410205-L410207)） | 曲目皮肤，`…_hallowednights` |

七款本体皮肤的类型均为 `item`。姜饼留声机是 `Loyal`，其余六款是 `Distinguished`，带 `Woven` 修饰。五款曲目皮肤中，冬季盛宴与万圣夜为 `Loyal`，均有 `CRAFTABLE`，主题标签分别为 `ADVENT` 和 `HALLOWED`。其余三款为 `Complimentary`，标签为空。注册字段不足以确定实际获取渠道。[本体皮肤](../../../raw/current/scripts/prefabs/skinprefabs.lua#L3772-L3846)、[曲目皮肤](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10377-L10425)、[本体动态资源](../../../raw/current/scripts/skin_assets.lua#L1808-L1821)、[曲目动态资源](../../../raw/current/scripts/skin_assets.lua#L5198-L5207)、[本体英文名](../../../raw/current/scripts/skin_strings.lua#L1332-L1338)、[曲目英文名](../../../raw/current/scripts/skin_strings.lua#L3649-L3653)

## 典型接入

### 加一首能被留声机播放的自定义唱片

- 在自定义唱片的 Prefab 工厂中，先创建联网实体并准备外观、物理和物品栏图标。下列片段从公共段添加标签开始。主模拟挂 `inventoryitem` 以便入栏，并挂 `tradable`，让未骑乘的玩家对带 `trader` 标签的地面留声机获得常规 `GIVE` 候选。留声机还会独立检查唱片标签。[原版构造](../../../raw/current/scripts/prefabs/records.lua#L67-L104)、[留声机标签](../../../raw/current/scripts/prefabs/phonograph.lua#L153-L159)、[动作条件](../../../raw/current/scripts/componentactions.lua#L1869-L1877)
- 每次开机时，`GetRecordSong` 只取库存中首件带 `phonograph_record` 标签的物品。移除标签会让它被跳过。若仍选中该物品，则按 `songToPlay_skin or songToPlay` 取歌。有皮肤曲目时，单改 `songToPlay` 不会换歌。清除皮肤曲目后，下次取歌才回落到基础曲目。没有曲目或整机仍被持有时不会安排播放。[库存筛选](../../../raw/current/scripts/components/inventory.lua#L1601-L1622)、[取歌与开机](../../../raw/current/scripts/prefabs/phonograph.lua#L94-L114)、[清除皮肤](../../../raw/current/scripts/prefabskin.lua#L3003-L3018)
- 将示例中的原版曲目替换为已加载的音频事件名。事件由 `SoundEmitter:PlaySound` 播放，实际时长与循环属性取决于音频包。[原版曲目](../../../raw/current/scripts/prefabs/records.lua#L8-L11)、[播放](../../../raw/current/scripts/prefabs/phonograph.lua#L83-L92)

```lua
-- 公共段，放在已有联网实体的 SetPristine 之前
inst:AddTag("phonograph_record")
inst.entity:SetPristine()
if not TheWorld.ismastersim then
	return inst
end
-- 主模拟
inst.songToPlay = "dontstarve/music/gramaphone_ragtime"
inst:AddComponent("inventoryitem")
inst:AddComponent("inspectable")
inst:AddComponent("tradable")
return inst
```

- 片段只设置基础曲目，不能直接套用原版 `record_init_fn`。它在检查主模拟之前就调用 `inst.record_displayname:set(build_name)`。原版在公共段创建这个 `net_string` 并绑定显示名函数，片段没有创建该字段。若实现皮肤覆盖，需同时处理初始化、曲目清除和显示名恢复。[显示名接线](../../../raw/current/scripts/prefabs/records.lua#L82-L95)、[皮肤初始化及清除](../../../raw/current/scripts/prefabskin.lua#L2984-L3018)

## 常见陷阱与限制

- **`GIVE` 返回成功也可能没有收片**。例如普通 `tradable` 物品满足动作条件并通过 `AbleToAccept`，但缺少 `phonograph_record` 标签。此时 `WantsToAccept` 未通过，`AcceptGift` 返回 `false`，物品不会放入留声机，也不会触发收片回调。外层 `GIVE` 的 `trader` 分支忽略这个返回值，仍返回 `true`。[动作返回](../../../raw/current/scripts/actions.lua#L2322-L2329)、[接收与拒绝分支](../../../raw/current/scripts/components/trader.lua#L125-L164)、[标签与收片回调](../../../raw/current/scripts/prefabs/phonograph.lua#L32-L46)
- **边界：换唱片会掉一张**。清空发生在"新唱片已经被放进槽"之后，所以旧唱片与刚放进去的那张都会被丢出，然后只把新的放回——地上会多出一张旧唱片（[L38-L46](../../../raw/current/scripts/prefabs/phonograph.lua#L38-L46)）。这是源码写法的直接结果，不是拾取掉落。
- **边界：64 秒从实际起播算起，且不等于音频事件长度**。`PHONOGRAPH_PLAY_TIME` 的定时在 `play_song` 进入时才排（`TryToPlayRecord` 延迟 0 秒调它），起点是"有有效曲目＋整机未被持有＋真的进了 `play_song`"，不是塞片或开机的时刻；到点 `TurnOffMachine` 只停 Lua 这一侧，唱片留在槽里。Lua 只证实"以事件名播放一次＋到时关停"，音频事件自身长度与是否循环取决于音频包，本页未核；想继续听可以重新右击开机，或再塞一张唱片（塞片会先 `DropRecord` 再 `TurnOn`）（[L83-L114](../../../raw/current/scripts/prefabs/phonograph.lua#L83-L114)）。
- **边界：没唱片就没有开关**。`machine.enabled` 初值 `false`，且候选层要求 `enabled` 标签才出 `TURNON`／`TURNOFF`；同样，收进背包会立即关机（[L198-L202](../../../raw/current/scripts/prefabs/phonograph.lua#L198-L202)、[L117-L121](../../../raw/current/scripts/prefabs/phonograph.lua#L117-L121)）。
- **边界：锤一下就拆毁，但按配方材料部分回收**。`workable` 只设 1 下，回调先 `DropRecord`（槽内唱片掉出）再 `DropLoot`，最后落木质 `collapse_small` 并移除；`DropLoot` 无参时会并入配方材料的 50%（向上取整）＝金块 2＋电子元件 1＋齿轮 1；前提是 `droprecipeloot` 默认为真（[lootdropper#L14](../../../raw/current/scripts/components/lootdropper.lua#L14-L14)）（[L21-L30](../../../raw/current/scripts/prefabs/phonograph.lua#L21-L30)、[返还规则](../../../raw/current/scripts/components/lootdropper.lua#L242-L250)、[取整](../../../raw/current/scripts/components/lootdropper.lua#L143-L148)、[HAMMER_LOOT_PERCENT](../../../raw/current/scripts/tuning.lua#L155-L155)）。
- **曲目皮肤不能当作 `SetRecord` 的曲目键**。五款皮肤挂在 `record` 下，`RECORDS` 只识别 `default` 和 `balatro`。直接传入 `record_advent` 会走无效名称分支。[皮肤清单](../../../raw/current/scripts/prefabskins.lua#L1593-L1600)、[查表与返回](../../../raw/current/scripts/prefabs/records.lua#L8-L22)
- **边界：播放附带作物照护**。照护是播放期间的每秒任务，只对 `tendable_farmplant` 生效；关机即停，与"唱片内容"无关（[L67-L74](../../../raw/current/scripts/prefabs/phonograph.lua#L67-L74)）。同一个效果在 B.U.D.D.Y. 上也有，接线见其页。
- **待核验：皮肤曲目在 catalog 里的可达性**。五首曲目的 `skin_tags` 与稀有度不同（前表注），本页只核到注册字段，未核商店／掉落渠道。

## 验证记录

- 整页基线为 Steam build `26474873`。`27075228` 对照 `26797476` 定向核验动画资源与默认 build、七款本体皮肤、五款唱片皮肤的名称、曲目优先级和清除行为，以及自定义唱片片段的端分工、交付门禁与拒收时的动作返回。
- 源码审阅：2026-11-16，Steam buildid 26474873。两文件全文（注册、标签、全部组件接线、播放／停机／照护任务、存读、锤击）、`trader.AcceptGift` 与 `AbleToAccept`、`machine` 开关语义、6＋4 个皮肤注册与 `init_fn`、`TUNING` 两个常量、两条配方、`prefabskins`／`skinprefabs`／`skin_assets`／`skin_strings`／po 名称、蓝图纸生成条件。
- 未覆盖：音频资源本体（`.fev`／`.fsb`）与引擎侧声音广播；`decor_phonograph_*` 皮肤的实际外观；五首曲目皮肤的商店渠道。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

[[reference/prefabs/w-radio]]、[[reference/prefabs/decor-tableware]]、[[reference/components/trader]]、[[reference/components/machine]]、[[reference/components/inventory]]、[[reference/components/workable]]、[[reference/components/furnituredecor]]。
- 返回 [[index/reference/prefabs/containers-documents-decor-index|容器、图纸与室内摆件（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]
