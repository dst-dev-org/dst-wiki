---
title: "鼹鼠（mole）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "单个注册的地表穴居小动物：从鼹鼠丘按昼夜刷出，偷走带 molebait 标签且带 bait 组件（或铃铛）的地面物品塞进自己 3 格背包，回洞时把背包里持久化的物品转进丘的库存；洞口被挖开时，丘自己的随机矿物与它收下的赃物一定会掉出来，洞里的鼹鼠会被弹出并吐掉背包，而在外的鼹鼠只会被记下「需要新家」。显示名随钻地状态在「鼹鼠」与「隆起的土堆」之间切换；带 canbetrapped 却把 trappable 两处都置 false，所以触发陷阱只会弹起放空、既不记录猎物也不删除自己，还会把它挂着的诱饵一起销毁；没有 burnable 且 fire_damage_scale = 0，因此没有烧成灰的掉落分支。"
aliases: ["mole", "鼹鼠", "Moleworm", "鼹鼠虫", "隆起的土堆", "偷东西的鼹鼠"]
tags: [prefab, creature, ai]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/mole.lua", "prefabs/molehill.lua", "brains/molebrain.lua", "stategraphs/SGmole.lua", "components/trap.lua", "components/lootdropper.lua", "components/eater.lua", "components/cookable.lua", "components/spawner.lua", "components/periodicspawner.lua", "prefabs/gunpowder.lua", "prefabs/beef_bell.lua", "actions.lua", "recipes.lua", "cooking.lua", "map/customize.lua", "map/forest_map.lua", "map/rooms/forest/terrain_grass.lua", "map/rooms/forest/terrain_forest.lua", "map/rooms/forest/terrain_noise.lua", "map/rooms/forest/terrain_rocky.lua", "map/rooms/forest/DLCrooms.lua", "worldsettings_overrides.lua", "standardcomponents.lua", "tuning.lua", "languages/chinese_s.po", "components/inventory.lua", "constants.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 鼹鼠（mole）

## 快速判断

- 职责与适用：`prefabs/mole.lua` 只有一个注册 `mole`，工厂 `fn` 内按「上下地状态」切换物理与显示名，玩法上分三段——钻地潜行、出土偷地面矿物、回洞入库。[注册](../../../raw/current/scripts/prefabs/mole.lua#L285)、[工厂](../../../raw/current/scripts/prefabs/mole.lua#L160-L283)
- 优先使用：要让它怕什么、偷什么 → [钻地、出土与偷窃](#钻地出土与偷窃)；要查掉落与烤制 → [掉落与烤制](#掉落与烤制)；要查陷阱为什么不产出猎物 → [[reference/prefabs/traps]]（S3 主章节，本页只写鼹鼠自己的两个 false）；要改容器／入栏行为 → [[reference/components/inventoryitem]]、[[reference/components/cookable]]。
- 重要副作用：`inventoryitem.trappable = false` 与 `lootdropper.trappable = false` 同时成立，所以陷阱只会弹起放空（并且挂在陷阱上的诱饵会被 `Remove()` 销毁，不是留在地面）；偷到**火药**时，火药进它背包的瞬间就自爆（`owner.prefab == "mole"` 专门分支）；鼹鼠丘被挖开时，丘自己的矿物与它收下的库存一定会掉，洞里的鼹鼠会被弹出并吐掉背包（在外的鼹鼠不会被弹出，也不会收到那一次通知）。[两个 false](../../../raw/current/scripts/prefabs/mole.lua#L231-L244)、[火药入栏](../../../raw/current/scripts/prefabs/gunpowder.lua#L26-L30)、[挖洞](../../../raw/current/scripts/prefabs/molehill.lua#L20-L35)
- 修改边界：不写鼹鼠丘的刷怪调度细节以外的世界生成权重、不写陷阱组件本体（S3）、不写 `molehat`／`rainhat` 本体（装备页），也不推测它没有的属性（本页六类否定断言都附检索范围，见[常见陷阱](#常见陷阱与限制)）。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `mole` | `fn()`：实体 → Transform／AnimState／SoundEmitter／Network → `MakeCharacterPhysics` → `SetUnderPhysics`（进入即「地下」：`notdrawable`、碰撞只留 WORLD／OBSTACLES）→ bank `mole`／build `mole_build`／播 `idle_under` → 标签 → `MakeFeedableSmallLivestockPristine` → `displaynamefn` → `SetPristine` 端分界。主模拟按顺序挂 `tradable`／`locomotor`／`SGmole`／`molebrain`／`cookable`／`health`／`combat`／`eater`／`lootdropper`／`inventory`／`inventoryitem`／`knownlocations`／`inspectable`／`sleeper`，再把 `SetUnderPhysics`／`SetAbovePhysics` 挂到实例上，最后接冻结、存读、事件与 `MakeFeedableSmallLivestock` | 唯一注册；`MakeSmallBurnableCharacter` 在源码里被注释掉，可燃性不存在。[工厂头](../../../raw/current/scripts/prefabs/mole.lua#L160-L194)、[组件段](../../../raw/current/scripts/prefabs/mole.lua#L208-L280)、[可燃被注释](../../../raw/current/scripts/prefabs/mole.lua#L263-L264) |

- **名称核验（三键，不是单键）**：工厂设了 `inst.displaynamefn`，显示名按状态取 `STRINGS.NAMES.MOLE_UNDERGROUND`（**隆起的土堆**，`Raised Dirt`）或 `STRINGS.NAMES.MOLE_ABOVEGROUND`（**鼹鼠**，`Moleworm`）；`STRINGS.NAMES.MOLE` 本身是「鼹鼠」但这条路径不走它。判定条件是「有 `noattack` 状态标签、不在 Limbo、且客户端拿不到拾取权」，命中显示「隆起的土堆」，否则显示「鼹鼠」；检视状态文本另由 `getstatus` 给 `HELD`／`UNDERGROUND`／`ABOVEGROUND`。[显示名](../../../raw/current/scripts/prefabs/mole.lua#L112-L124)、[MOLE](../../../raw/current/scripts/languages/chinese_s.po#L348290-L348292)、[MOLE_UNDERGROUND](../../../raw/current/scripts/languages/chinese_s.po#L348320-L348322)、[MOLE_ABOVEGROUND](../../../raw/current/scripts/languages/chinese_s.po#L348315-L348317)
- **标签**：`animal`、`prey`、`mole`、`smallcreature`、`canbetrapped`（源码注释写明只用于触发、留存另由 `trappable = false` 否掉）、`baitstealer`、`cattoy`、`catfood`、`whackable`、`stunnedbybomb`、`cookable`。[标签段](../../../raw/current/scripts/prefabs/mole.lua#L177-L190)
- **常量**：生命 `MOLE_HEALTH`＝30；移动速度 2.75；背包 3 格；`make_home_delay`＝随机 5–10 秒、`peek_interval`＝随机 15–25 秒（首次值，之后由状态机改写）；入栏鲜度 `TOTAL_DAY_TIME * 2`（2 天）。[常量](../../../raw/current/scripts/tuning.lua#L1484)、[初始值](../../../raw/current/scripts/prefabs/mole.lua#L249-L251)、[鲜度](../../../raw/current/scripts/prefabs/mole.lua#L276)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`lootdropper` | `SetLoot({"smallmeat"})`＋`trappable = false`：普通死亡固定 1 个小块肉，且不作为陷阱的战利品表 | 服务端 | [[reference/components/lootdropper#关键接口]]；[接线](../../../raw/current/scripts/prefabs/mole.lua#L231-L233) |
| 组件：`inventory` | 3 格赃物袋；满格即触发回家；回家时整包转进鼹鼠丘 | 服务端 | [[reference/components/inventory]]；[格子](../../../raw/current/scripts/prefabs/mole.lua#L235-L237)、[入库](../../../raw/current/scripts/prefabs/mole.lua#L44-L52) |
| 组件：`inventoryitem` | `canbepickedup = false`、`canbepickedupalive = true`、`trappable = false`、下沉；拾起与丢下回调由鲜度 helper 安装 | 主模拟 | [[reference/components/inventoryitem]]；[接线](../../../raw/current/scripts/prefabs/mole.lua#L239-L246) |
| 组件：`eater` | 食性 `FOODTYPE.ELEMENTAL`；Brain 里没有进食动作，实际「吃」是偷进背包 | 服务端；`CanEat` 要求目标带 `edible` | [[reference/components/eater#关键接口]]；[食性](../../../raw/current/scripts/prefabs/mole.lua#L228-L229)、[判定](../../../raw/current/scripts/components/eater.lua#L288-L302) |
| 组件：`cookable` | 直接烤制产物 `cookedsmallmeat`，并播一声鼹鼠死亡音效 | 主模拟 | [[reference/components/cookable#关键接口]]；[接线](../../../raw/current/scripts/prefabs/mole.lua#L216-L218) |
| 组件：`health`＋`combat` | 生命 30；`fire_damage_scale = 0`（火不造成伤害）；有 `combat` 但 Brain 无攻击节点 | 服务端 | [[reference/components/health]]；[生命与火伤](../../../raw/current/scripts/prefabs/mole.lua#L220-L225) |
| 组件：`sleeper` | `watchlight = true`＋`SetNocturnal(true)`：夜行、见光醒 | 主模拟 | [[reference/components/sleeper]]；[睡眠](../../../raw/current/scripts/prefabs/mole.lua#L256-L258) |
| 组件：`spawner`（宿主侧鼹鼠丘） | 丘按 `MOLE_ENABLED`／`MOLE_RESPAWN_TIME` 配成 `mole` 的 spawner；只在天黑后起刷 | 世界设置 `moles` 调 never 时 `MOLE_ENABLED = false` | [[reference/components/spawner]]；[丘的 spawner](../../../raw/current/scripts/prefabs/molehill.lua#L119-L123)、[世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L1903-L1927) |
| 组件：`homeseeker`（运行时才加） | 不是本工厂挂的：`spawner:TakeOwnership` 给子体补 `homeseeker` 并 `SetHome`，`ReleaseChild` 会移除它；因此非丘生成的鼹鼠没有家 | 服务端；由宿主决定 | [[reference/components/spawner]]；[补挂](../../../raw/current/scripts/components/spawner.lua#L206-L209)、[移除](../../../raw/current/scripts/components/spawner.lua#L306-L312) |
| SG／Brain：`SGmole`／`molebrain` | 状态含 `enter`／`peek`／`steal(_pre_above|_pre_under)`／`exit`／`gohome`／`make_molehill`／`stunned`；Brain 优先级：恐慌 → 建新家 → 逃跑 → 酸雨回家 → 定时探头 → 背包满回家 → `gohome` → 偷饵 → 白天回家 → 游荡 | 服务端决策、客户端表现 | [状态表](../../../raw/current/scripts/stategraphs/SGmole.lua#L94-L150)、[Brain](../../../raw/current/scripts/brains/molebrain.lua#L98-L119) |
| API／数据：`NAUGHTY_VALUE` | 击杀计孽值 1（与兔子同值） | 玩家击杀事件 | [常量](../../../raw/current/scripts/constants.lua#L2287) |
| 关联 Prefab：`molehill` | 出生点与赃物仓库；挖开时吐出全部赃物 | 见 [[reference/prefabs/ground-burrows#鼹鼠丘|鼹鼠丘的巢侧机制]] 和[本页布点段](#生成鼹鼠丘与地表布点) | [丘](../../../raw/current/scripts/prefabs/molehill.lua#L88-L131) |
| 关联 Prefab：`gunpowder` | 火药带 `molebait`＋`bait`，会被偷，且进鼹鼠背包的瞬间自爆 | 见[钻地、出土与偷窃](#钻地出土与偷窃) | [火药](../../../raw/current/scripts/prefabs/gunpowder.lua#L26-L30)、[偷窃判定](../../../raw/current/scripts/brains/molebrain.lua#L56-L58) |

## 关键流程

### 生成：鼹鼠丘与地表布点

- 鼹鼠本体不自己刷，靠 `molehill` 的 `spawner`：丘在天黑（且不是洞穴白天）时排 `math.random(5, 20)` 秒的延迟生成，白天把队列停掉；子体死亡、被拖走、被收进背包都会通知丘，按 `MOLE_RESPAWN_TIME`（4 个游戏日×野生动物重生修正）再刷。[丘的刷怪](../../../raw/current/scripts/prefabs/molehill.lua#L34-L61)、[延迟配置](../../../raw/current/scripts/prefabs/molehill.lua#L119-L123)、[常量](../../../raw/current/scripts/tuning.lua#L1817-L1818)
- 没有家的鼹鼠会自己造一个：`TestForMakeHome` 在没有有效 `homeseeker.home` 时记下时间戳，`make_home_delay`（5–10 秒）到点后由 Brain 触发 `ACTIONS.MAKEMOLEHILL`；该动作在鼹鼠脚下生成一个新的 `molehill` 并 `AdoptChild` 把它收作子体。[判定](../../../raw/current/scripts/prefabs/mole.lua#L126-L132)、[Brain 条件](../../../raw/current/scripts/brains/molebrain.lua#L31-L52)、[动作实现](../../../raw/current/scripts/actions.lua#L3741-L3747)
- 世界布点只在地表（森林）房间：`map/customize.lua` 的 `moles` 只声明 `world = {"forest"}`，`moles_setting` 用 `MOLE_ENABLED`／`MOLE_RESPAWN_TIME` 控制开关与周期；房间侧以 `molehill` 计数出现（草地／噪声地的 `smallmammal` 小包、森林与岩石地、DLC 房间各有权重）。[世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L1903-L1927)、[customize](../../../raw/current/scripts/map/customize.lua#L333)、[草地小包](../../../raw/current/scripts/map/rooms/forest/terrain_grass.lua#L16)、[森林](../../../raw/current/scripts/map/rooms/forest/terrain_forest.lua#L228)、[岩石地](../../../raw/current/scripts/map/rooms/forest/terrain_rocky.lua#L116)
- 洞穴侧检索范围：在本快照 `map/rooms/cave/**`、`map/rooms/cave` 的 `terrain_*` 与 `map/forest_map.lua`／`map/terrain.lua` 的注册表里，`molehill` 只出现在森林资源表与森林地形白名单中，未发现洞穴布点条目。[资源表](../../../raw/current/scripts/map/forest_map.lua#L182-L183)

### 钻地、出土与偷窃

- 两个物理档由本文件暴露给状态机：`SetUnderPhysics` 加 `notdrawable` 并把碰撞掩码缩到 WORLD／OBSTACLES，`SetAbovePhysics` 撤标签并换回角色物理；`SGmole` 在 `enter`／`peek`／`steal*` 等状态把鼹鼠抬到地表，`walk`／`idle`／`exit` 等状态再按下。[两档](../../../raw/current/scripts/prefabs/mole.lua#L92-L110)、[状态机切档](../../../raw/current/scripts/stategraphs/SGmole.lua#L94-L150)
- 偷窃目标：20 格内、带 `molebait` 标签、且（有 `bait` 组件**或**带 `bell` 标签）、不在 Limbo／不可达／火中；同一件物品被某只鼹鼠「选中」后 5 秒内其他鼹鼠不会抢。动作 `ACTIONS.STEALMOLEBAIT` 的有效性还要求目标未被持有、没在燃烧。[检索](../../../raw/current/scripts/brains/molebrain.lua#L56-L84)、[选中锁](../../../raw/current/scripts/brains/molebrain.lua#L60-L62)
- `bell` 那条分支在本快照走不到：候选池要求 `molebait` 标签，而全库唯一带 `bell` 的 `beef_bell` 没有 `molebait`（牛铃不会被偷）。[偷袭谓词](../../../raw/current/scripts/brains/molebrain.lua#L56-L58)、[唯一的 bell 标签](../../../raw/current/scripts/prefabs/beef_bell.lua#L323)
- 触发偷窃的门禁：出生满 3 秒、不在 `busy` 状态、当前不需要造新家、背包未满。[门禁](../../../raw/current/scripts/brains/molebrain.lua#L67-L71)
- 背包满、白天、酸雨、或收到 `gohome` 事件时回家；到家事件 `onwenthome` 把背包往丘的 50 格库存里转：`TransferInventory` 先逐格移出，只把 `item.persists` 为真的交给接收方，其余不会跟过去。[回家分支](../../../raw/current/scripts/brains/molebrain.lua#L100-L117)、[入库](../../../raw/current/scripts/prefabs/mole.lua#L44-L52)、[丘的库存](../../../raw/current/scripts/prefabs/molehill.lua#L116-L117)
- 定时探头：Brain 用 `last_above_time + peek_interval` 判定，`peek_interval` 每次探头时被重写成 20±5 秒。[判定](../../../raw/current/scripts/brains/molebrain.lua#L104-L108)、[重写](../../../raw/current/scripts/stategraphs/SGmole.lua#L112-L122)
- 被攻击时不会反击：`OnAttacked` 只把 30 格内同 tag 的鼹鼠（循环上限 5 个朋友、含自己最多推 6 次 `gohome`）赶回家；被作祟时按 `HAUNT_CHANCE_OFTEN` 触发一次 `MOLEPEEK`。[被打](../../../raw/current/scripts/prefabs/mole.lua#L23-L42)、[作祟](../../../raw/current/scripts/prefabs/mole.lua#L142-L150)
- 洞口被挖开（`DIG` 一次完成）：`dig_up` 先看 `spawner.child`——只要存在子体引用就把它的 `needs_home_time` 记为当前时间；**只有 `IsOccupied()`（子体挂在丘上）时**才 `SetQueueSpawning(false)`＋设 `onvacate` 再 `ReleaseChild()`，由回调给子体推 `molehill_dug_up`。子体在外时（有引用但父节点不是丘）这两步都不发生，那只鼹鼠不会被弹出、也收不到通知。无论子体状态，丘随后都会 `DropLoot()` 掉一件自己的随机矿物、`inventory:DropEverything(false, true)` 掉它收下的赃物，再删除自己。[挖洞](../../../raw/current/scripts/prefabs/molehill.lua#L20-L31)、[占用判定](../../../raw/current/scripts/components/spawner.lua#L222-L224)、[释放](../../../raw/current/scripts/components/spawner.lua#L246-L290)、[通知回调](../../../raw/current/scripts/prefabs/molehill.lua#L14-L18)、[子体反应](../../../raw/current/scripts/prefabs/mole.lua#L54-L59)

### 掉落与烤制

- 死亡掉落是**固定表**而不是概率表：`SetLoot({"smallmeat"})` 会把 `randomloot`／`numrandomloot`／`chanceloot` 一起清掉，所以每只普通死亡固定 1 个小块肉，没有权重可算。[清表](../../../raw/current/scripts/components/lootdropper.lua#L26-L33)、[接线](../../../raw/current/scripts/prefabs/mole.lua#L231-L233)
- 鼹鼠丘自己的掉落才是加权单抽：`rocks` 4／`nitre` 1.5／`goldnugget` 0.5／`flint` 1.5，`numrandomloot = 1`，权重和 7.5（归一后 53.3%／20%／6.7%／20%，此处权重和不是 1），每次挖开固定一件。[丘的表](../../../raw/current/scripts/prefabs/molehill.lua#L110-L114)、[加权抽取](../../../raw/current/scripts/components/lootdropper.lua#L99-L111)
- 没有烧成灰的分支：工厂里可燃那行被注释、`health.fire_damage_scale = 0`，`DropLoot` 的改写条件（带 `burnt` 或正在燃烧且挂了 `burnable`）都不成立，因此「普通燃烧死亡换 ash」对鼹鼠不适用。[可燃被注释](../../../raw/current/scripts/prefabs/mole.lua#L263-L264)、[火伤为 0](../../../raw/current/scripts/prefabs/mole.lua#L220-L223)、[改写条件](../../../raw/current/scripts/components/lootdropper.lua#L415-L445)
- 烤制与锅料是两套：`cookable.product = "cookedsmallmeat"`；同时 `cooking.lua` 把 `mole` 登记成 `meat = .5` 的锅料（未登记 `cancook`，所以没有 `mole_cooked` 别名）。缺 `cookable` 不等于不能入锅这条反例也适用于这里——两处分别接。[烤制](../../../raw/current/scripts/prefabs/mole.lua#L216-L218)、[锅料登记](../../../raw/current/scripts/cooking.lua#L138)

### 捕捉（S3 只引用）

- 鼹鼠同时把 `lootdropper.trappable` 与 `inventoryitem.trappable` 置 false，所以 `CanTargetBeTrapped` 一定返回 false：陷阱会 `springtrap` 并给鼹鼠推 `safelydisarmedtrap`，但**不记录任何战利品、也不把鼹鼠 `Remove`**；随后 `DoSpring` 在 `target == nil` 的分支里收尾，把陷阱置成「已弹起」。因为 `self.target` 恒为空，诱饵分支走的是 `else`——`self.bait:Remove()` **把诱饵实体销毁**；只有目标带 `baitstealer` 且有 `inventory` 时才会 `GiveItem` 转移诱饵，鼹鼠走不到这条。这个空弹陷阱有两条处置路径：手动检取（CHECKTRAP）走 `Harvest`，按 S3 的结算扣 1 次耐久（空弹也算，末次连陷阱一起耗尽）；直接拾起只走 `onpickup → Reset()`，不扣耐久，但要重新丢下布防才能再用。[两个 false](../../../raw/current/scripts/prefabs/mole.lua#L231-L244)、[判定与派发](../../../raw/current/scripts/components/trap.lua#L184-L201)、[弹起分支](../../../raw/current/scripts/components/trap.lua#L282-L292)、[诱饵分支](../../../raw/current/scripts/components/trap.lua#L313-L320)、[拾起重置](../../../raw/current/scripts/components/trap.lua#L29-L31)、[解挂](../../../raw/current/scripts/components/trap.lua#L400-L410)
- 通用陷阱逻辑、耐久与检取结算见 [[reference/prefabs/traps]]（S3 主章节）；本页只声明鼹鼠侧的取值。

### 入栏、带走与爆物

- 拾取走活捉：`canbepickedupalive = true`；入栏开始按 `TOTAL_DAY_TIME * 2` 腐坏、落地停表并切 `stunned`；拾起回调还会推一次不带数据的 `ontrapped` 事件（本文件没有监听它）。[拾取段](../../../raw/current/scripts/prefabs/mole.lua#L239-L246)、[拾起回调](../../../raw/current/scripts/prefabs/mole.lua#L68-L82)、[鲜度](../../../raw/current/scripts/prefabs/mole.lua#L276)、[helper](../../../raw/current/scripts/standardcomponents.lua#L980-L1002)
- 火药是它唯一会自伤的偷窃物：`gunpowder` 同时带 `molebait` 与 `bait`，鼹鼠会把它偷进背包；而火药自己的 `OnPutInInventoryFn` 里写着「owner 是 `mole` 就 `explosive:OnBurnt()`」，进包瞬间起爆。[火药标签与组件](../../../raw/current/scripts/prefabs/gunpowder.lua#L48-L78)、[入栏即爆](../../../raw/current/scripts/prefabs/gunpowder.lua#L26-L30)
- 配方消费三处：`molehat`（鼹鼠帽）2 只、`rainhat`（雨帽）2 只、`wx78module_nightvision` 1 只。[鼹鼠帽](../../../raw/current/scripts/recipes.lua#L432)、[雨帽](../../../raw/current/scripts/recipes.lua#L532)、[夜视模块](../../../raw/current/scripts/recipes.lua#L769)

## 典型接入

### 让自定义小动物也「偷东西回家入库」

- 前提与选择：目标已有 `inventory`（能装赃物）、`knownlocations`／`homeseeker`（有家）、`eater`，以及（可选）带 `idle` 状态的状态机——原版回家后会 `GoToState("idle")`，宿主没有这个状态就跳过那一步（示例已用 `HasState` 兜住）；照抄原版的四件套比改 `molebrain` 更省：`baitstealer` 标签（目标**本身可被记录**时，陷阱才会把诱饵 `GiveItem` 给它；鼹鼠因 `trappable=false` 走不到，见[常见陷阱](#常见陷阱与限制)）、被偷物要带 `bait` 组件**或** `bell` 标签、并且必须带 `molebait` 标签（原版里没有同时带 `bell` 与 `molebait` 的物品，所以实际可偷的都是带 `bait` 组件的 `molebait` 物品）、`onwenthome` 事件里的 `TransferInventory`、以及被挖家时的 `molehill_dug_up` 反应。
- 生效与撤销：只在服务端有意义；`homeseeker` 由宿主 `spawner:TakeOwnership` 提供，自己 `SpawnPrefab` 出来的个体没有家，`OnWentHome` 里的 `homeseeker.home` 会是 nil。`TransferInventory` 会先把物品从格位移出，再只把 `item.persists` 为真的交给接收方——未持久化的物品不会跟着转过去。
- 原版依据：`mole` 的回家入库只有三行（`homeseeker.home` → `inventory:TransferInventory(home)` → `sg:GoToState("idle")`），赃物转交依赖宿主丘自己有 `inventory`；转交的持久化筛选在 `TransferInventory` 里（[实现](../../../raw/current/scripts/components/inventory.lua#L120-L133)）。[入库](../../../raw/current/scripts/prefabs/mole.lua#L44-L52)、[丘的库存](../../../raw/current/scripts/prefabs/molehill.lua#L116-L117)

```lua
-- modmain.lua：给自己会往背包里捡东西的小动物接「回家入库」
local function OnWentHome(inst)
    local home = inst.components.homeseeker and inst.components.homeseeker.home or nil
    if home == nil or not home:IsValid() then
        return
    end
    if home.components.inventory ~= nil then
        -- 只转 persists 为真的物品；其余会在移出格位后不进入接收方
        inst.components.inventory:TransferInventory(home)
    end
    if inst.sg ~= nil and inst.sg:HasState("idle") then
        inst.sg:GoToState("idle")
    end
end

AddPrefabPostInit("my_hoarder", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    if inst.components.inventory == nil then
        return
    end
    inst:ListenForEvent("onwenthome", OnWentHome)
end)
```

- 调整与验证：`TransferInventory` 需要宿主有 `inventory`，且只带走 `persists` 为真的物品；没有家的个体永远收不到 `onwenthome`，需要自己补一个触发源（例如定时任务）。示例把状态复位包在 `sg ~= nil and sg:HasState("idle")` 里，因为原版那一步要求宿主状态机真有 `idle`。示例只做语法检查，未在游戏内执行。

## 常见陷阱与限制

- **误区：`canbetrapped` 就等于能抓。** 鼹鼠两处 `trappable = false`，弹起后走 `safelydisarmedtrap`，陷阱变成空弹状态，挂在陷阱上的诱饵被 `self.bait:Remove()` **销毁**（不是解挂留在地面）；要清掉这个空弹状态，检取（CHECKTRAP）会扣 1 次耐久，直接拾起则只是重置、不扣耐久但要重新丢下布防。一次布防的实际代价因此是「被销毁的诱饵（若走检取再加 1 次耐久）」，不是鼹鼠。判据与幸运兔王的反例见 [[reference/prefabs/traps]]（S3）。[两处 false](../../../raw/current/scripts/prefabs/mole.lua#L231-L243)
- **误区：鼹鼠会被火烧死、掉落变灰烬。** 工厂里 `MakeSmallBurnableCharacter` 被注释，`health.fire_damage_scale = 0`，两者共同导致 `DropLoot` 的烧毁改写不成立；想拿小块肉用普通攻击即可。[注释](../../../raw/current/scripts/prefabs/mole.lua#L263-L264)、[火伤](../../../raw/current/scripts/prefabs/mole.lua#L220-L223)
- **边界：`molebait` 标签只是「候选池」。** Brain 的 `IsMoleBait` 还要求 `bait` 组件或 `bell` 标签，且受 3 秒出生保护、`busy`、造新家、背包已满四道门禁限制；把物品只打上 `molebait` 并不会被偷。[候选与谓词](../../../raw/current/scripts/brains/molebrain.lua#L56-L73)
- **边界：鼹鼠不攻击。** 它有 `combat` 组件，但 `molebrain` 里没有任何攻击、追击或攻击墙节点，只有逃跑与回家；被打时它只通知同族回家。[被打](../../../raw/current/scripts/prefabs/mole.lua#L23-L42)、[Brain 表](../../../raw/current/scripts/brains/molebrain.lua#L98-L119)
- **边界：显示名不是静态名。** 钻地时 `SGmole` 给状态加 `noattack`，`displaynamefn` 据此显示「隆起的土堆」；改名要连同 `noattack` 状态标签与 `getstatus` 一起看，单看 `STRINGS.NAMES.MOLE` 会误判。[显示名](../../../raw/current/scripts/prefabs/mole.lua#L112-L124)、[状态加标签](../../../raw/current/scripts/stategraphs/SGmole.lua#L279-L296)
- **边界：锅料与烤制分开接线。** `cooking.lua` 把 `mole` 登记为 `meat = .5`（无 `cancook`），`cookable` 另给 `cookedsmallmeat`；只查其中一处会得出相反的结论。[锅料](../../../raw/current/scripts/cooking.lua#L138)、[烤制](../../../raw/current/scripts/prefabs/mole.lua#L216-L218)
- **边界：`bell` 分支是死代码。** `IsMoleBait` 允许「`bait` 组件或 `bell` 标签」，但候选池必须带 `molebait`；唯一带 `bell` 的 `beef_bell` 没有 `molebait`，所以模组想用 `bell` 标签喂鼹鼠时必须同时补 `molebait`。[谓词](../../../raw/current/scripts/brains/molebrain.lua#L56-L58)、[beef_bell](../../../raw/current/scripts/prefabs/beef_bell.lua#L323)
- **边界：火药入栏即爆，且发生在「进背包」这一刻。** 判定是 `owner.prefab == "mole"`，与偷窃动作无关；用其他方式让火药进鼹鼠背包（例如模组给物）同样会爆。[分支](../../../raw/current/scripts/prefabs/gunpowder.lua#L26-L30)
- **待核验：贼赃上限与丘库存的关系。** 丘的 `inventory.maxslots = 50`，未核验多次回洞后溢出时的落地位置与顺序。

## 验证记录

- 2026-11-21 定向源码审阅（Steam build 26474873）。核对鼹鼠主体与巢穴的检索归属，以及鼹鼠丘的生成和挖除入口。

- 源码审阅：2026-11-17，steam-buildid:26474873。通读 `prefabs/mole.lua`（285 行）、`prefabs/molehill.lua`（144 行）、`brains/molebrain.lua`（119 行）、`stategraphs/SGmole.lua` 的状态表与 `peek`／`enter`／`exit`／`steal` 段；按需核验 `components/trap.lua` 的门禁、弹起与解挂诱饵、`components/lootdropper.lua` 的固定表与加权抽取、`components/spawner.lua` 的 `TakeOwnership`／`ReleaseChild`、`prefabs/gunpowder.lua` 的入栏自爆、`actions.lua` 的 `MAKEMOLEHILL`、`recipes.lua` 的三条消费配方、`cooking.lua` 的 `mole` 登记、`worldsettings_overrides.lua` 的 `moles_setting`、森林房间与 `map/customize.lua`／`map/forest_map.lua` 的布点、`tuning.lua` 的 `MOLE_*`、`languages/chinese_s.po` 三个名称键。
- 否定断言的检索范围：洞穴布点（`map/rooms/cave/**`、`map/forest_map.lua`、`map/terrain.lua` 全量检索 `molehill`／`mole` 字面量）、可燃性（`prefabs/mole.lua` 全文、`standardcomponents.lua` 的 `MakeSmallBurnableCharacter` 定义、`DropLoot` 改写条件）、锅料（`cooking.lua` 全文的 `AddIngredientValues` 与 `aliases`）、攻击行为（`brains/molebrain.lua` 全文节点表）。未覆盖引擎侧运行期拼名。
- 未覆盖：鼹鼠丘各房间权重与实际刷出数量的世界生成结果（只核到权重与配置）、`molehat`／`rainhat`／夜视模块本体机制、`MOLEPEEK` 动作的动画细节。
- 是否运行游戏：未运行；偷窃门禁、回家入库与火药自爆均未在游戏内复现。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- 共享主章节：[[reference/prefabs/traps]]（S3 捕捉两判据）、[[reference/components/lootdropper#关键接口]]（S4 掉落口径）
- 产物与消费：[[reference/prefabs/smallmeat]]、[[reference/prefabs/explosives]]（火药）、[[reference/prefabs/gems]]、[[reference/prefabs/basic-mineral-materials]]（鼹鼠丘的矿物池）、[[reference/prefabs/hats-environment]]（鼹鼠帽与雨帽）
- 组件：[[reference/components/trap]]、[[reference/components/inventoryitem]]、[[reference/components/inventory]]、[[reference/components/eater]]、[[reference/components/cookable]]、[[reference/components/spawner]]、[[reference/components/sleeper]]、[[reference/components/health]]
- 相邻页：[[reference/prefabs/rabbit]]、[[reference/prefabs/birds]]、[[reference/prefabs/lightcrab]]
- 返回 [[index/reference/prefabs/capture-and-companions-index|捕获、养殖与伙伴物品（暂行索引）]]、[[index/reference/prefabs/animal-drops-index|动物掉落与巢材]]
