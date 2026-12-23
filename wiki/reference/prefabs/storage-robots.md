---
title: "瓦器人（storage_robot）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "瓦器人用燃料驱动、自动修理机修复。与薇机人共用 storage_robot_common，按出生点、平台与容器余量筛选搬运目标。"
aliases: ["storage_robot", "瓦器人", "储存机器人", "W.O.B.O.T.", "storage_robot_common", "StorageRobotCommon", "机器人不捡物品"]
tags: [prefab, creature, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/storage_robot.lua", "prefabs/storage_robot_common.lua", "prefabs/winona_storage_robot.lua", "brains/storage_robotbrain.lua", "stategraphs/SGstorage_robot.lua", "stategraphs/commonstates.lua", "components/drownable.lua", "components/knownlocations.lua", "components/inventory.lua", "components/inventoryitem.lua", "components/stackable.lua", "components/container.lua", "components/fueled.lua", "components/recipescanner.lua", "components/forgerepairable.lua", "components/forgerepair.lua", "prefabs/forge_repair_kits.lua", "prefabs/wagpunk_bits.lua", "components/retrofitforestmap_anr.lua", "map/layouts.lua", "standardcomponents.lua", "actions.lua", "bufferedaction.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 瓦器人（storage_robot）

## 快速判断

- 职责与适用：可携带、放下后工作的收集／储存机器人。主模拟端挂 `inventory`（单格）、`trader`、`fueled`、`forgerepairable`、SG 与 Brain，靠 `StorageRobotCommon` 找物品与容器；官方简中名「瓦器人」取自 `STRINGS.NAMES.STORAGE_ROBOT`＝「W.O.B.O.T.」的简中译文。[工厂](../../../raw/current/scripts/prefabs/storage_robot.lua#L491-L623)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L352890-L352892)
- 优先使用：需要「捡物—送回容器」且用 `MAGIC` 燃料、由自动修理机修复的机器人时用本注册；电路供电、部署失活／再激活的工程版用 [[reference/prefabs/winona-storage-robot]]，两者不是同一注册。[注册](../../../raw/current/scripts/prefabs/storage_robot.lua#L623)
- 重要副作用：燃料耗尽进入 `broken`；满足睡眠传送条件时先回出生点、若传送把机器人唤醒则提前结束拾取流程，否则继续存物与屏幕外拾取；湿度影响燃料消耗率与火花间隔；被拾起时尝试把携带物品与头饰交给拾取者，无对应库存则丢下。[破损](../../../raw/current/scripts/prefabs/storage_robot.lua#L157-L180)、[睡眠传送](../../../raw/current/scripts/prefabs/storage_robot.lua#L260-L288)、[被拾起](../../../raw/current/scripts/prefabs/storage_robot.lua#L128-L150)
- 修改边界：`SCANNABLE_RECIPENAME = "winona_storage_robot"` 供扫描时查配方，不把本实体改成那个注册；修理材料接线见 [[reference/prefabs/wagpunk-bits]]。[扫描名](../../../raw/current/scripts/prefabs/storage_robot.lua#L516)、[配方查找](../../../raw/current/scripts/components/recipescanner.lua#L17-L30)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `storage_robot` | `Prefab("storage_robot", fn, assets)`；`fn` 公共端建实体＋角色物理、`companion`／`NOBLOCK`／`scarytoprey`／`storagerobot`／`irreplaceable` 标签、`_originx`／`_originz` netvar、非专用服挂 `deployhelper` → `SetPristine` → 主模拟挂 `knownlocations`／`inspectable`／`drownable`／`inventory`／`inventoryitem`／`locomotor`／`fueled`／`forgerepairable`／`trader`，`SetStateGraph("SGstorage_robot")`＋`SetBrain(brain)`，用 `MakeHauntable` 补 `hauntable`，监听到达／物品／装备／传送事件 | `return` 语句首个实参逐字为 `storage_robot`；无 placer，无 circuitnode／powerload。[注册](../../../raw/current/scripts/prefabs/storage_robot.lua#L623)、[构造](../../../raw/current/scripts/prefabs/storage_robot.lua#L491-L621) |

[垃圾场布局](../../../raw/current/scripts/map/layouts.lua#L1375-L1380)把 `storage_robot` 列在 `wobot_area`。另有[旧世界补建回调](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L1102-L1124)，进入 `needs_robot` 分支时生成瓦器人、定位、清空燃料并切到 `idle_broken`。这个初始状态不能推广到所有生成入口。[作祟接线](../../../raw/current/scripts/standardcomponents.lua#L1086-L1090)见 [[reference/components/hauntable#按效果选工厂]]。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`fueled` | `FUELTYPE.MAGIC`、初始 `STORAGE_ROBOT_FUEL`、5 段；`SetDepletedFn(OnBroken)`、`SetUpdateFn(OnUpdateFueled)`、`SetSectionCallback(FueledSectionCallback)`、`SetFirstPeriod(TURNON_FUELED_CONSUMPTION, TURNON_FULL_FUELED_CONSUMPTION)` | 仅主模拟；空燃料即 `broken`，不按满电默认推断 | [挂载](../../../raw/current/scripts/prefabs/storage_robot.lua#L581-L588) |
| 组件：`forgerepairable` | 设 `FORGEMATERIALS.WAGPUNKBITS`，燃料未满可用自动修理机（`wagpunkbits_kit`）。修理成功回满燃料、消耗一件，`OnRepaired` 移除 `broken` 标签，SG 带 `broken` 状态标签时按机器人是否被持有切 `idle` 或 `repairing_pre` | 主模拟，材料和可修标记均须通过 | [接线](../../../raw/current/scripts/prefabs/storage_robot.lua#L590-L592)、[可修标记](../../../raw/current/scripts/components/fueled.lua#L62-L80)、[校验](../../../raw/current/scripts/components/forgerepairable.lua#L58-L72)、[结算](../../../raw/current/scripts/components/forgerepair.lua#L40-L59)、[默认取一件](../../../raw/current/scripts/components/stackable.lua#L109-L116)、[回调](../../../raw/current/scripts/prefabs/storage_robot.lua#L174-L178) |
| 组件：`trader`（检查来物的 `equippable`） | `ShouldAcceptItem` 要求机器人本身未被持有，递入的物品为 `equipslot == EQUIPSLOTS.HEAD` 的帽子；`OnGetItemFromPlayer` 先尝试退还或丢下旧头饰再 `Equip`，`OnRefuseItemFromPlayer` 记录时间并出声 | 仅主模拟；`deleteitemonaccept = false`，物品归机器人 `inventory`。**头饰限制只约束玩家手递**——自动拾物走 `PICKUP`／`STORE` 动作，可把普通物品放进同一单格 `inventory`，不受 `EQUIPSLOTS.HEAD` 限制 | [手递接受](../../../raw/current/scripts/prefabs/storage_robot.lua#L398-L423)、[持有判断](../../../raw/current/scripts/components/inventoryitem.lua#L462-L463)、[自动拾物](../../../raw/current/scripts/prefabs/storage_robot.lua#L224-L229)、[挂载](../../../raw/current/scripts/prefabs/storage_robot.lua#L594-L598) |
| 事件／状态：`equip`／`unequip`／`itemget`／`itemlose` | 戴非 `open_top_hat` 的头饰隐藏灯光与天线；`OnInventoryChange` 在有携带物且头饰允许时显示 `light_on` 并给 `ball` 加辉光 | 仅主模拟；无物品时隐藏灯光 | [装备](../../../raw/current/scripts/prefabs/storage_robot.lua#L425-L470)、[监听](../../../raw/current/scripts/prefabs/storage_robot.lua#L605-L609) |
| SG／Brain：[[reference/stategraphs/SGstorage_robot]]／[[reference/mechanisms/ai/storage_robotbrain]] | 构造末尾 `SetStateGraph`＋`SetBrain`；拾起、破损、修复、落地有各自的切换条件 | 仅主模拟；状态名含 `idle`／`idle_broken`／`breaking`／`repairing_pre`／`washed_ashore` | [挂载](../../../raw/current/scripts/prefabs/storage_robot.lua#L600-L601)、[状态切换](../../../raw/current/scripts/prefabs/storage_robot.lua#L113-L180) |
| 工具／数据：`StorageRobotCommon` | 与薇机人共用[出生点和搬运筛选](#出生点和搬运筛选)，由宿主与 Brain 调用 | 主模拟；网络坐标另供范围提示使用 | [引入](../../../raw/current/scripts/prefabs/storage_robot.lua#L16-L17)、[函数表](../../../raw/current/scripts/prefabs/storage_robot_common.lua#L189-L207) |
| 行为：屏幕外拾取／睡眠传送 | 睡着时 `DoOffscreenPickup` 找物与容器，按距离／移速估算时间，先对 `PICKUP` 和 `STORE` 两个 `BufferedAction` 各调 `Do()`，再按估算时间 `fueled:DoDelta` 扣燃料；`OnEntitySleep` 延时发 `DoSleepTeleport` 回出生点 | 仅主模拟；入睡与延时传送两处均拦截 Limbo、空燃料、`drowning` 或 `falling`；拾取任务入口另查是否还在睡眠。传送后若被唤醒则提前 `return`，不继续存物与后续拾取；未被唤醒才先尝试存放携带物（未找到容器则丢下）、再启动 1.5 秒拾取任务 | [拾取](../../../raw/current/scripts/prefabs/storage_robot.lua#L196-L240)、[传送](../../../raw/current/scripts/prefabs/storage_robot.lua#L260-L306) |
| 环境：湿度／溺水 | `OnUpdateFueled` 设 `rate = 1 + moisture/TUNING.MAX_WETNESS`，潮湿时按间隔在原地生成 `sparks`。下沉后 `WashAshore` 先传送，安排 4 秒后发 `on_washed_ashore`。`sink` 收到事件转入 `washed_ashore`，入态才调 `TakeDrowningDamage` | 主模拟。若库存查到已启用的浮具（可装备的还须已装备），该函数提前返回。执行到宿主 `OnTakeDrowningDamage` 才清空燃料并转 `idle_broken`；SG 接线里的同名参数指定上岸动画 | [火花](../../../raw/current/scripts/prefabs/storage_robot.lua#L332-L349)、[SG 接线](../../../raw/current/scripts/stategraphs/SGstorage_robot.lua#L252)、[下沉](../../../raw/current/scripts/stategraphs/commonstates.lua#L2163-L2168)、[传送与事件](../../../raw/current/scripts/components/drownable.lua#L171-L186)、[转态](../../../raw/current/scripts/stategraphs/commonstates.lua#L2186-L2191)、[入态结算](../../../raw/current/scripts/stategraphs/commonstates.lua#L2241-L2251)、[浮具判定](../../../raw/current/scripts/components/drownable.lua#L328-L330)、[提前返回](../../../raw/current/scripts/components/drownable.lua#L352-L357)、[回调](../../../raw/current/scripts/components/drownable.lua#L390-L391)、[注册](../../../raw/current/scripts/prefabs/storage_robot.lua#L565-L566)、[清空燃料](../../../raw/current/scripts/prefabs/storage_robot.lua#L323-L329) |
| 分段形态 | 空燃料为 0，否则为 `min(floor(percent*5)+1, 5)`。切段回调对第 0、1 段用 small，第 2 段用 med，二者相对 FULL 降低步速、增加质量。第 5 段恢复 FULL 步速、质量和角色物理，SG 无 `broken` 标签或机器人被持有时才在这里恢复 build | 主模拟；20% 已是第 2 段，40% 已是第 3 段，但第 3、4 段在此回调中没有换形分支。SG 另取质量和音效后缀 | [段数](../../../raw/current/scripts/prefabs/storage_robot.lua#L22-L24)、[段计算](../../../raw/current/scripts/components/fueled.lua#L177-L178)、[触发条件](../../../raw/current/scripts/components/fueled.lua#L305-L318)、[回调](../../../raw/current/scripts/prefabs/storage_robot.lua#L351-L393)、[参数](../../../raw/current/scripts/tuning.lua#L8211-L8219)、[SG 消费](../../../raw/current/scripts/stategraphs/SGstorage_robot.lua#L44-L48) |
| 存读档 | `OnLoad` 时空燃料调 `SetBroken` 并进 `idle_broken`，再 `UpdateSpawnPointOnLoad`；无 `OnSave` 钩子 | 仅主模拟 | [加载](../../../raw/current/scripts/prefabs/storage_robot.lua#L184-L192) |

### 出生点和搬运筛选

`prefabs/storage_robot_common.lua` 返回函数表，模块自身没有 Prefab 注册。两台机器人各自引入它，瓦器人构造时安装 Brain，[[reference/prefabs/winona-storage-robot|薇机人]] 在 `OnDeploy` 安装同一 Brain 和自己的 `SGwinona_storage_robot`。[工程版引入](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L15-L16) · [部署](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L174-L195) · [薇机人译名](../../../raw/current/scripts/languages/chinese_s.po#L354905-L354907)

**出生点有两套坐标。** 瓦器人落地延时检查未因溺水返回时或收到传送事件时调用 `UpdateSpawnPoint`。Brain 初始化传 `true`，缺少 `knownlocations` 或已有 `spawnpoint` 时直接返回。越过这道检查后，有 Brain 就先解除原目标占用，位置可通行才记录平面世界坐标并写 `_originx` 和 `_originz`；在平台上另记 `spawnpoint_local`，离开平台后更新时清掉局部点。[落地](../../../raw/current/scripts/prefabs/storage_robot.lua#L96-L110) · [传送](../../../raw/current/scripts/prefabs/storage_robot.lua#L474-L475) · [初始化](../../../raw/current/scripts/brains/storage_robotbrain.lua#L167-L168) · [写入](../../../raw/current/scripts/prefabs/storage_robot_common.lua#L16-L45) · [范围提示](../../../raw/current/scripts/prefabs/storage_robot.lua#L64-L75)

- `GetSpawnPoint` 有局部点且当前有平台时用**当前平台**转回世界坐标，否则依次取世界点、机器人当前位置。[[reference/components/knownlocations#关键接口]] 负责保存和恢复记录。[取点](../../../raw/current/scripts/prefabs/storage_robot_common.lua#L2-L13) · [持久化](../../../raw/current/scripts/components/knownlocations.lua#L29-L57)
- `UpdateSpawnPointOnLoad` 直接用世界点或当前位置回填网络坐标，返回是否有世界点，不补写缺失记录。瓦器人忽略返回值；薇机人有电且返回真才走读档直接部署分支，`SetWasDeployed(false)` 调 `ClearSpawnPoint` 清除两条位置记录。[读档与清除](../../../raw/current/scripts/prefabs/storage_robot_common.lua#L49-L70) · [瓦器人](../../../raw/current/scripts/prefabs/storage_robot.lua#L184-L191) · [薇机人读档](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L411-L414) · [取消部署记录](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L165-L170)

**排查机器人不捡物品**时依次看三处。两种搜索都读 `TUNING.STORAGE_ROBOT_WORK_RADIUS`（15 个世界单位），按查询结果顺序取首个通过者。[半径](../../../raw/current/scripts/tuning.lua#L8209)

1. `FindItemToPickupAndStore` 在机器人周围查 `_inventoryitem`，排除 `heavy`、`fire`、`INLIMBO` 等标签，还要求离出生点不超过同一半径。找不到匹配容器的物品会被跳过，成功返回物品和容器。[双重范围和标签表](../../../raw/current/scripts/prefabs/storage_robot_common.lua#L158-L181)
2. `FindItemToPickupAndStore_filter` 要求物品可拾取、可入容器、未被持有、处在可通行点且与机器人平台相同。排除储存机器人、碰撞掩码命中机器人物理组的活动物体、陷阱和挂在陷阱上的饵。有 Brain 时还问 `ShouldIgnoreItem`；传了 `match_item` 时要求它能与候选堆叠。以候选的 `CanStackWith` 统计库存内可合堆数量，取 `HasItemThatMatches` 第二返回值作 `count`。[过滤和计数](../../../raw/current/scripts/prefabs/storage_robot_common.lua#L105-L155) · [占用](../../../raw/current/scripts/brains/storage_robotbrain.lua#L28-L42) · [堆叠](../../../raw/current/scripts/components/stackable.lua#L72-L85) · [库存](../../../raw/current/scripts/components/inventory.lua#L1551-L1569)
3. `FindContainerWithItem` 围绕**出生点**查 `_container`，排除 `companion`、`portablestorage` 等标签。需要可通行、同平台、无 `dryingrack`、类型为 `chest` 或 `pack`，且 `canbeopened` 或 `canacceptgivenitems` 成立。槽内须已有同 prefab，空箱即使能放也不选。以堆叠上限（不可堆叠取 1）调用 `CanAcceptCount`，返回值须**严格大于** `count`（省略为 0），无须能放下整堆候选。[选箱](../../../raw/current/scripts/prefabs/storage_robot_common.lua#L75-L100) · [同名检查](../../../raw/current/scripts/components/container.lua#L826-L838) · [容量](../../../raw/current/scripts/components/container.lua#L377-L444)

**找到候选后仍可能失败。** Brain 生成拾取动作，存入前另找容器。薇机人还用这些查询判断能否重新部署。瓦器人屏幕外拾取只接第一个返回值，再查一次容器且省略 `count`。实际动作另有门禁，例如容器拒绝该物品时 `STORE` 可失败。屏幕外路径拿到容器后不检查两个 `Do()` 的返回值就继续扣估算燃料。[Brain 拾取](../../../raw/current/scripts/brains/storage_robotbrain.lua#L63-L79) · [另查容器](../../../raw/current/scripts/brains/storage_robotbrain.lua#L98-L102) · [再激活](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L205-L216) · [屏幕外路径](../../../raw/current/scripts/prefabs/storage_robot.lua#L206-L235) · [执行返回](../../../raw/current/scripts/bufferedaction.lua#L22-L36) · [存入限制](../../../raw/current/scripts/actions.lua#L2544-L2550)

## 常见陷阱与限制

- **与薇机人当同一注册的两形态**：`storage_robot` 与 `winona_storage_robot` 是独立文件、独立 `Prefab(...)` 注册，前者用 `fueled`＋自动修理机，构造即挂 SG／Brain，后者用电路充能与部署失活；共享 `StorageRobotCommon` 和 Brain。[注册](../../../raw/current/scripts/prefabs/storage_robot.lua#L623)、[工程版注册](../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L827)
- **`SCANNABLE_RECIPENAME` 当生成名**：它只是扫描识别用的配方名字段，不会把本实体变成 `winona_storage_robot`，也不是生成入口。[字段](../../../raw/current/scripts/prefabs/storage_robot.lua#L516)
- **把手递头饰限制套到自动拾物**：`trader.ShouldAcceptItem` 的 `EQUIPSLOTS.HEAD` 约束递入的物品，未被持有的要求针对机器人自身；机器人睡着后 `DoOffscreenPickup` 用 `PICKUP`／`STORE` 动作捡的普通物品可进单格 `inventory`，不受该限制。两者是不同的入库路径。[手递](../../../raw/current/scripts/prefabs/storage_robot.lua#L398-L400)、[自动拾物](../../../raw/current/scripts/prefabs/storage_robot.lua#L206-L229)、[拾取动作](../../../raw/current/scripts/actions.lua#L934-L961)
- **误区：睡眠传送必然继续拾取**：`DoSleepTeleport` 通过入口检查后先传送回出生点，若传送把机器人唤醒就直接 `return`，当次不再存携带物、也不启动拾取任务；只有仍睡着才继续。屏幕外拾取则是先对 `PICKUP`／`STORE` 调 `Do()` 再按估算时间扣燃料。[传送](../../../raw/current/scripts/prefabs/storage_robot.lua#L260-L288)、[动作顺序](../../../raw/current/scripts/prefabs/storage_robot.lua#L228-L235)
- **破损与修理材料**：`OnBroken` 会加 `broken` 标签、移除物理碰撞体、换图标与图片名；自动修理机通过 `forgerepair` 匹配材料键，原始废料挂的是 `repairer`。[破损](../../../raw/current/scripts/prefabs/storage_robot.lua#L157-L180)、[修理机](../../../raw/current/scripts/prefabs/forge_repair_kits.lua#L38-L58)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L354245-L354247)、[废料](../../../raw/current/scripts/prefabs/wagpunk_bits.lua#L45-L48)、[[reference/prefabs/wagpunk-bits]]

## 验证记录

- 源码审阅：2026-12-12，Steam buildid 26797476。核对注册与译名、构造分端、修理、手递、分段、湿度、上岸伤害、睡眠任务、存读档及两族共用的位置和搬运筛选。
- 未覆盖全部世界生成条件、Brain 决策、SG 各状态帧和资源表现。
- 游戏运行：未运行；修理、递送、睡眠传送与溺水分支待实测。

相关：[[reference/prefabs/winona-storage-robot]]、[[reference/prefabs/wagpunk-bits]]

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/machinery-automation-index|机械、自动化与角色装备边界（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]。
