---
title: "煤炭（trap_fumarole）"
created: "2026-11-11"
updated: "2026-12-20"
type: prefab
summary: "可合成可部署的热石陷阱物品：带物品温度系统（0~25 度携带、放置后上限 90 度），按温度分三档外观，温度过 30 度且已放置时启动 0.5 秒周期扫描，给进入本格瓦片的生物／物品挂 trapfumaroleburning（按目标中心的半格坐标反查活跃陷阱结算）逐秒烧灼、烤熟食物并加热可引燃物；浇水对它降温并加湿（范围内其他合格实体同享处理），捡起过热会被烫（3 点基础火伤）。"
aliases: ["trap_fumarole", "煤炭", "Coals", "喷气孔陷阱", "气孔陷阱", "热石陷阱", "trap_fumarole_placer", "煤炭陷阱"]
tags: [prefab, item, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/trap_fumarole.lua", "prefabs/trap_fumarole_util.lua", "components/trapfumaroleburning.lua", "components/deployable.lua", "components/wateryprotection.lua", "componentutil.lua", "componentactions.lua", "actions.lua", "components/health.lua", "components/inventoryitem.lua", "prefabs/wateringcan.lua", "prefabs/waterprojectiles.lua", "worldtiledefs.lua", "constants.lua", "prefabs/cave_vent_mite.lua", "prefabs/cave_vents.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 煤炭（trap_fumarole）

## 快速判断

- 职责与适用：`trap_fumarole`（官方简中名"煤炭"，[po L353345-L353347](../../../raw/current/scripts/languages/chinese_s.po#L353345-L353347)）是**可合成、可部署的热石陷阱**：作为物品时带真实温度系统，部署到瓦片上转为陷阱形态，温度 >30 度（第 2/3 档）时周期扫描本格，把踩进来的生物与地上的物品挂上 [[reference/components/trapfumaroleburning|trapfumaroleburning]] 结算烧灼／烤制。做"格子级持续热源陷阱／烤场"时参照本页。
- 优先使用：改灼烧结算与烤制细节 → [[reference/components/trapfumaroleburning]]；改贴身火焰表现 → [[reference/prefabs/trap_fumarole_burn_fx]]；把它当重热／修复工具的热工具视角 → [[reference/prefabs/fumarole-tools]]。
- 重要副作用：激活陷阱期间每 0.5 秒有 5%（第 2 档）／10%（第 3 档）概率落 `fumarole_ember` 火星——**仅陷阱未睡眠时掷**，睡眠时扫描任务照跑但不落火星；每格最多 2 个烤制／接受热量名额（`ignite_num` 修饰表，一般温度变化与火伤不限名额）；捡起超过 30 度的煤炭会向有 `health` 的拾取者 `DoFireDamage` 提交基础值 3（无敌、火伤倍率与每秒上限由 health 组件结算）。
- 修改边界：只覆盖本文件 3 个注册中 `trap_fumarole` 与 `trap_fumarole_placer` 的部分；`trap_fumarole_burn_fx` 表现归既有 FX 页。洞穴地热环境层 `fumarolelocaltemperature`、洞穴喷气口实体 `cave_vent_rock` 与本 prefab **无代码依赖**（见验证记录），命名相近不构成机制关联。未运行游戏。

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `trap_fumarole` | `fn`：InventoryPhysics＋`SetDeploySmartRadius`＋物理半径 1 → 小地图图标 `trap_fumarole.png`（初始禁用）→ bank=build=`trap_fumarole`、动画 `item`、隐藏 glow/rock/shadow 层 → pristine 标签 `trap`＋`trap_fumarole`＋`inventoryitemtemperature`（[L576-L579](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L576-L579)）→ 主模拟：`inspectable`（HOT/WARM 状态）、`inventoryitem` 开温度（下限 0／持有时上限 25／初值 25／`fumaroletool_mod` −20 度修正／`INSULATION_LARGE` 240 保温／存读温度上下限）、`stackable`（10，`CanStackWithFn` 要求 `mineactive` 标签一致）、`deployable`（CUSTOM，`ondeploy`）、`hauntable`（自定义 `OnHaunt`）→ 监听入库／拾取／丢弃／传送／温度变化／起浮事件并算初始温度档（[L604-L634](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L604-L634)） | 物品与陷阱同体同注册，形态字段 `settrap` 区分；导出 `SetTrap`／`SetItem`／`IsActiveTrap`／`IsItem` 等给组件调用（[L642-L648](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L642-L648)）。温度档 1~3 对应动画 `idle_1`~`idle_3` 与亮度 {0, .125, .35}，物品态动画 `item`。 |
| `trap_fumarole_placer` | `MakePlacer(..., placer_postinit)`（[L719](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L718-L720)） | 放置预览：`snap_to_half_tile` 吸附半瓦片，坐标变化时按瓦片坐标伪随机摆 5~6 块石头（与实装同一 `RefreshRocks`，确定性布局）（[placer_postinit](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L672-L676)） |
| `trap_fumarole_burn_fx` | 同文件注册（[L720](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L718-L720)） | 受灼实体的贴身火焰层（`DECOR`＋`NOCLICK`，无 `FX` 标签、无自删），生灭完全由 trapfumaroleburning 组件管理——工厂与清理细节归 [[reference/prefabs/trap_fumarole_burn_fx]]，本页不重写 |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`deployable` | CUSTOM 模式 `CanDeployFn` → `TheWorld.Map:CanDeployFumaroleTrapAtPoint`（引擎判定，Lua 域只转发）；`ondeploy = OnDeploy` 吸附瓦片中心传送＋`SetTrap()` | DEPLOY 动作先 `RemoveItem`（单枚出堆）再 Deploy→ondeploy；失败原样退回 | [CanDeployFn](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L545-L546)、[OnDeploy](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L408-L415)；[[reference/components/deployable]] |
| 组件：`inventoryitem`＋温度 | 温度系统是档位与激活的唯一驱动：`temperaturedelta` → `UpdateTemperatureRange` 按阈值 {0, 30, 60} 从高到低比出档 1~3，档位变化换动画并重查激活任务；`fumaroletool_mod` 按附近外热源功率从 −20 线性缓到 0 | 档 3=HOT（>60 度）、档 2=WARM（>30）、档 1=≤30；`TEMPERATURE_RANGE_START_HOT = 2` | [档位判定](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L116-L125)、[温度事件接线](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L630-L634)；[[reference/components/inventoryitemtemperature]] |
| 组件：`trapfumaroleburning`（挂到受害者） | 激活任务 `OnUpdate` 每 0.5 秒扫描（半径约 4.4、排除 `FX`／`DECOR`／`INLIMBO`／飞行／不可攻击等，[标签表](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L47-L49)），候选须带存活 `health`／`inventoryitemtemperature`／`cookable`／可引燃 `propagator+burnable`，且本体与本格瓦片方形（半边长 1；本页「瓦片」均指陷阱坐标网格，`TILE_SCALE = 2`（[trap_fumarole_util.lua L3](../../../raw/current/scripts/prefabs/trap_fumarole_util.lua#L3)），为地图瓦片（4，[constants.lua L16-L17](../../../raw/current/scripts/constants.lua#L16-L17)）的一半）相交才 `AddComponent`——**挂组件≠生效**：结算端每帧用受害者**中心**的半格坐标反查活跃陷阱（[trapfumaroleburning.lua L57-L64](../../../raw/current/scripts/components/trapfumaroleburning.lua#L57-L64)），中心落在邻格而碰撞圆跨边进来的目标吃不到本陷阱的升温／火伤／烤制（邻格有活跃陷阱则归它结算），连续 1 秒查不到活跃陷阱组件自移除（[L135-L145](../../../raw/current/scripts/components/trapfumaroleburning.lua#L135-L145)）；扫描任务睡眠时照跑，火星只在未睡眠时掷（[trap_fumarole.lua L75-L84](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L75-L84)） | 仅主模拟、且 `settrap` 与档位 ≥2 才有任务（[CheckActiveTrap](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L93-L95)） | [扫描与挂组件](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L57-L69)；灼烧/烤制/火伤结算与 14 帧下限见 [[reference/components/trapfumaroleburning]]（点火倍率 {0,.5,1}×15 秒累计，[L77](../../../raw/current/scripts/components/trapfumaroleburning.lua#L77)、[L95](../../../raw/current/scripts/components/trapfumaroleburning.lua#L95)、[烤制与加热](../../../raw/current/scripts/components/trapfumaroleburning.lua#L107-L128)、[基础升温 3°/s×档位倍率](../../../raw/current/scripts/components/trapfumaroleburning.lua#L133)） |
| API／数据：瓦片登记表 `TrapFumaroleUtil` | `SetTrap`／`UnsetTrap` 把已放置陷阱按瓦片坐标登记到模块级 `TRAPS` 表（客户端也登记）——脚步声消费端按坐标查陷阱播 `run_hotrocks` 嘶声 | 双端；`OnUpdate` 的火伤／烤制结算也按该表反查本格陷阱 | [登记](../../../raw/current/scripts/prefabs/trap_fumarole_util.lua#L52-L62)、[脚步声消费](../../../raw/current/scripts/worldtiledefs.lua#L170-L173) |
| API／动作：`POUR_WATER` | `canpourwateron` 标签（仅陷阱态）让持水物右键出浇水动作；`POUR_WATER` 以**目标（煤炭）**为心结算（[动作 fn](../../../raw/current/scripts/actions.lua#L5424-L5442)→`SpreadProtection(act.target)`），AOE（浇水壶 2.25／水球默认 4 距离）内每个合格实体（排除 `FX`/`DECOR`/`INLIMBO`/`burnt`，浇水壶另排玩家）按序处理：可燃物熄灭、降温 5 度、**还加湿**——煤炭走默认 `inventoryitemmoisture`（[物品湿度安装](../../../raw/current/scripts/components/inventoryitem.lua#L84-L89)、[湿度路由](../../../raw/current/scripts/componentutil.lua#L2399-L2408)）；水球另有投掷命中链（[OnHitWater](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L101-L105) 以落点为心、降温 5 度/加湿 20、不排玩家）——**浇的是煤炭周围一圈，煤炭自己也被浇冷加湿** | 档位掉回 1 即自动停任务 | [动作出列](../../../raw/current/scripts/componentactions.lua#L2539-L2540)、[AOE 结算](../../../raw/current/scripts/components/wateryprotection.lua#L21-L47)、[实体降温路由](../../../raw/current/scripts/componentutil.lua#L2416-L2422)、[水壶配置](../../../raw/current/scripts/prefabs/wateringcan.lua#L130-L137)、[水壶配置值](../../../raw/current/scripts/tuning.lua#L5807-L5809)、[水球配置值](../../../raw/current/scripts/tuning.lua#L2954-L2957) |
| 关联 Prefab：`fumarole_ember`／`fumarole_cook_fx` | 陷阱自行生成火星；烤熟瞬间给熟物父挂烹熟烟 | 主模拟；均注册在 `fx.lua` | [[reference/prefabs/fumarole_ember]]；[火星](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L76-L82) |
| 资源：配方 燧石 4＋火腺 2＋硝石 4 | `TECH.SCIENCE_TWO`、`numtogive = 4`（一次合成 4 块） | 无世界生成摆放 | [recipes.lua L1087](../../../raw/current/scripts/recipes.lua#L1087)；[[reference/prefabs/mitegland|火腺]] |

## 典型接入

### 格子热源陷阱的形态切换与激活判据

- 前提与选择：需要"放下才生效、拿走即失效、按温度强弱分档"的地面设施时，复刻本模式：`settrap` 字段＋`mineactive` 等标签划形态，激活任务只在"陷阱态∧温度达档"时存在，温度回落自动停任务。
- 生效与撤销：`SetTrap` 关物理、开小地图、改温度上限到 90、登记瓦片表；`SetItem`（入库／拾取／丢弃／传送／起浮）反向恢复并删标签。存档只记 `settrap` 与温度上下限，读档 `SetTrap` 重建；石头群与同步动画由客户端 `DoSyncAnim` 按当前动画名本地重摆（[OnEntityWake 接线](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L435-L441)）。
- 原版依据：下列为改写展示节选（非逐字源码，行号为核验依据）。

```text
物品态   温度 ≤25、动画 item、无 mineactive/canpourwateron、可正常作祟（弹飞）
部署     DEPLOY（单枚出堆）→ CanDeployFumaroleTrapAtPoint（引擎）→ OnDeploy：
         GetTrapCenterPoint 吸附瓦片中心 → 传送 → SetTrap() → place 动画接 idle_<档>
陷阱态   上限 90 度；mineactive+canpourwateron 标签；物理关；小地图开
         档 ≥2 → 0.5 秒周期 OnUpdate（睡眠时照跑）：
           扫描（排除表见上）→ 与本格瓦片相交的候选挂 trapfumaroleburning
           组件侧按受害者中心的半格坐标反查活跃陷阱结算（中心邻格不生效）：
           升温 3°/s × 档位倍率(档2=.5、档3=1)、火伤 25/s × 倍率——两者不限名额；
           烤熟 cookable／给 propagator +25 热量走点燃累计，共用每格 ≤2 个名额
           （ignite_num 修饰表）
           5%/10% 概率落 fumarole_ember（仅未睡眠时掷）
浇水     右键 POUR_WATER → 以煤炭为心 AOE：降温 5 度＋加湿（周围合格实体同享）
         → 档 <2 停任务（陷阱还在、不再烧）
回收     只能捡起（SetItem 回物品态，温度上限回落 25）；捡取时 >30 度向有 health
         的拾取者提交 3 点基础火伤（无敌/倍率/每秒上限由 health 组件结算）
```

- 调整与验证：阈值全在 `TUNING.TRAP_FUMAROLE_*`（[tuning.lua L9537-L9548](../../../raw/current/scripts/tuning.lua#L9537-L9548)）；改扫描范围要同时注意 `AOE_RANGE_PADDING` 只影响扫描半径，实际挂组件判据是"与半边长 1 的瓦片方形相交"（源码注释自认这一点，[L27](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L27)）。示例只做语法检查，未在游戏内执行。

## 常见陷阱与限制

- **"煤炭"是物品名，不是燃料煤。** 检视名与展示名都是官方"煤炭"（`TRAP_FUMAROLE`），可作堆叠物品交易／存放，但它没有燃料组件——不能喂火堆；热工具族（`fumaroletool`）才是 `fumaroletool_mod` 的另一批使用者（同名修正 `-20`／`-30` 各自独立）。
- **堆叠按状态隔离。** `CanStackWithFn` 要求双方 `mineactive` 标签一致（[L541-L542](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L541-L542)）：已部署的陷阱不会与背包里的物品合并；捡回的陷阱恢复可堆叠。跨形态合并会被该函数拒绝而不是报错。
- **边界：浇水不灭火，只降温加湿。** 陷阱没有 `burnable`，`POUR_WATER` 对煤炭本体的效果是 AOE 里的温度结算＋加湿（走默认 `inventoryitemmoisture`，湿化与降温互不影响熄灭判断——本就没有熄灭）；若想把"浇水熄灭"做成硬清除，需要改 `OnTemperatureDelta` 或自加组件。
- **边界：石头群是客户端本地实体，火星是联网纯表现 FX。** `RefreshRocks` 只在非专用端跑（[SetTrap 段 L453-L455](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L446-L463)），专用服务器上没有石头实体；火星 `fumarole_ember` 是真联网实体但纯表现，主模拟生成、各端可见。改石头布局必须改确定性 PRNG（按瓦片坐标播种，[RefreshRocks L227-L229](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L227-L229)），否则两端/两次读档观感不一致。
- **边界：捡热石头会烫手但不会点燃。** `OnPickup` 在温度 >30 度时把煤炭压回 30 度，对有 `health` 的拾取者 `DoFireDamage(SMOTHER_DAMAGE)` 提交**基础值 3**＋`burnt` 事件（[L484-L495](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L484-L495)）；无敌（`IsInvincible`）、火伤倍率（`GetFireDamageScale`，火免为 0 即不结算）与每秒上限（`MAX_FIRE_DAMAGE_PER_SECOND`）仍由 health 组件处理（[health.lua L195-L237](../../../raw/current/scripts/components/health.lua#L195-L237)），不给拾取者挂燃烧；想让它引燃拾取者要另接线。
- **误区：`trap_fumarole` 与洞穴地热同源。** 代码域检索两方向均无依赖：陷阱不读 `fumarolelocaltemperature`（地热层装在 `cave_network` 世界实体上，[cave_network.lua L12](../../../raw/current/scripts/prefabs/cave_network.lua#L12)），地热层也不感知陷阱。**火腺掉自洞穴螨 `cave_vent_mite`**（掉落表与怪物肉随机一项，[cave_vent_mite.lua L184-L187](../../../raw/current/scripts/prefabs/cave_vent_mite.lua#L184-L187)，由 `cave_vent_mite_spawner` 产出）；岩口 `cave_vent_rock` 只掉石／宝石（[cave_vents.lua L53-L59](../../../raw/current/scripts/prefabs/cave_vents.lua#L53-L59)，med/low 两档同式）——岩口与螨虫都不生成陷阱。命名相近仅为主题关联。
- **作祟分形态。** 物品态被作祟弹飞（`OnHaunt` 返回 true），陷阱态返回 false——只进作祟冷却、无任何效果（[L509-L515](../../../raw/current/scripts/prefabs/trap_fumarole.lua#L509-L515)）。

## 验证记录

- 源码审阅：2026-11-11，steam-buildid:26474873（实读 `raw/current/BUILD.txt`）。完整读取 `prefabs/trap_fumarole.lua`（720 行）、`prefabs/trap_fumarole_util.lua`（111 行）、`components/trapfumaroleburning.lua`、`components/wateryprotection.lua`；按需读取 `components/deployable.lua` Deploy 段、`componentutil.lua` `DoDeltaTemperatureToEntity` 与 `DoDeltaMoistureToEntity`、`componentactions.lua` POUR_WATER 出列段、`actions.lua` POUR_WATER fn、`prefabs/wateringcan.lua` wateryprotection 配置、`prefabs/waterprojectiles.lua` 水球命中链、`components/inventoryitem.lua` 湿度安装、`components/health.lua` `DoFireDamage`、`worldtiledefs.lua` 脚步声段、`constants.lua` FRAMES/TILE_SCALE、`prefabs/cave_vent_mite.lua` 掉落段与 `prefabs/cave_vents.lua` 三档掉落表、`actions.lua` DEPLOY 段、`recipes.lua` 配方行、`tuning.lua` 全部 `TRAP_FUMAROLE_*` 键、`prefabs/cave_network.lua` 地热层安装行。对注册名全域反查：`trap_fumarole` 命中注册（L718）、依赖表、`recipes_filter.lua`、`scrapbook_prefabs.lua`、`actions.lua` 部署字符串（`trap_fumarole` 标签→"HOT_ROCKS"）与本文件内标签/资产字符串——无其他 `SpawnPrefab` 生成点；`trap_fumarole_placer` 命中注册（L719）；`trap_fumarole_burn_fx` 生成点唯一（trapfumaroleburning.lua，既有 FX 页已核）。
- 名称核验：工具箱 `inspect_prefab_names.py` 查 `chinese_s.po`——`STRINGS.NAMES.TRAP_FUMAROLE`＝"煤炭"（msgid "Coals"，锚点见快速判断）；温度前缀 `TEMPERATURE_PREFIX.TRAP_FUMAROLE.HOT`＝"烧红的"（[po L425385-L425387](../../../raw/current/scripts/languages/chinese_s.po#L425385-L425387)）。任务书暂拟名"喷气孔陷阱"非官方名，已按 .po 实显改题并在 aliases 保留常用措辞。
- 分档说明：`size_class: standard`——温度/形态/激活/浇水四条线共享一个实体，灼烧与烤制数值已由 [[reference/components/trapfumaroleburning]] 与既有 FX 页承载，本页只留判据与入口，单页可承载。
- 未覆盖：`CanDeployFumaroleTrapAtPoint` 引擎侧判定细节；`DoSyncAnim` 客户端逐帧重建的全分支（既有 FX 页同记未覆盖）；石头群动画观感；未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)更新来源行号与显示位置；本版 `TRAP_FUMAROLE_DAMAGE` 由 10 提到 25（[tuning.lua L9537](../../../raw/current/scripts/tuning.lua#L9537)，结算见 [trapfumaroleburning.lua L93-L104](../../../raw/current/scripts/components/trapfumaroleburning.lua#L93-L104)，仍乘档位与经过时间），已订正正文火伤；其余原结论沿用。未运行游戏。

## 相关链接

- [[reference/components/trapfumaroleburning|trapfumaroleburning 组件]]（灼烧结算权威页）、[[reference/prefabs/trap_fumarole_burn_fx|贴身火焰表现]]、[[reference/prefabs/fumarole_ember|火星与烹熟烟]]
- [[reference/prefabs/fumarole-tools|气孔工具族]]（互为加热／修复的伙伴机制）、[[reference/prefabs/mitegland|火腺]]（配方材料）
- 返回 [[index/reference/prefabs/index|Prefab 索引]]
返回 [[index/reference/prefabs/ammo-sailing-index|弹药、航海补给与投放]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
