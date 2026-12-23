---
title: 威尔逊技能树
created: 2026-12-01
updated: 2026-12-20
type: mechanism
summary: 按威尔逊的火炬、炼金术、胡须和亲和四组节点，定位前置条件、查询技能的物品与组件、配方门槛，以及技能生效和清理的位置。
aliases: [威尔逊技能树, skilltree_wilson, 胡须贮藏术, wilson_beard_7, 丢火炬, 暗影廷臣, 月光创新者]
tags: [mechanism, data, callback, recipe, tuning, equipslots]
dst_build: "steam-buildid:27519578"
sources: [prefabs/skilltree_wilson.lua, prefabs/skilltree_defs.lua, languages/chinese_s.po, widgets/redux/skilltreebuilder.lua, widgets/redux/skilltreewidget.lua, skilltreedata.lua, components/skilltreeupdater.lua, prefabs/wilson.lua, prefabs/torch.lua, prefabs/torchfire_common.lua, prefabs/queen_torch.lua, components/fueled.lua, actions.lua, tuning.lua, recipes.lua, components/builder.lua, components/builder_replica.lua, components/beard.lua, components/temperature.lua, prefabs/beard_sack.lua, containers.lua, components/container.lua, components/container_replica.lua, prefabs/container_opener.lua, networkclientrpc.lua, networking.lua, mainfunctions.lua, entityscript.lua, gamelogic.lua, prefabs/player_common_extensions.lua, prefabs/stalker.lua, prefabs/alterguardian_phase3.lua, components/damagetypebonus.lua, components/damagetyperesist.lua, components/combat.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 威尔逊技能树

## 快速判断

- **节点在哪里定义？** 公共注册器按角色名加载 `prefabs/skilltree_wilson`，把返回的 `SKILLS` 登记到 `SKILLTREE_DEFS.wilson`，把 `ORDERS` 用作面板分组。定位节点用表键，如 `wilson_torch_1`。角色的基础属性、固有胡须和食物偏好见 [[reference/prefabs/wilson|威尔逊]]。[注册](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L299-L311) [四组顺序](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L3-L8)
- **从哪一端改效果？** 火炬、胡须数值由物品或组件按当前技能取值，普通制作模式下查询转化配方会检查 `builder_skill`，亲和在主模拟的节点回调增删标签与伤害修正。节点的 `tags` 供技能树计数，实体标签由回调显式写入。[火炬](../../../raw/current/scripts/prefabs/torch.lua#L93-L114) [配方门槛](../../../raw/current/scripts/components/builder.lua#L875-L879) [标签计数](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L101-L117) [亲和回调](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L385-L407)
- **何时生效？** 开锁使相连节点可选，学习才调用 `ActivateSkill`。主模拟在选择发生变化且未静默时运行节点的 `onactivate`，再发 `onactivateskill_server`；物品可监听该事件重算。胡须贮藏术还要满足当时的毛量门槛。[可选状态](../../../raw/current/scripts/widgets/redux/skilltreebuilder.lua#L679-L701) [学习](../../../raw/current/scripts/widgets/redux/skilltreebuilder.lua#L890-L895) [激活分派](../../../raw/current/scripts/components/skilltreeupdater.lua#L73-L108) [毛量门槛](../../../raw/current/scripts/components/beard.lua#L253-L271)

## 关键接口

`root` 标记树根。普通根技能在建树时获得 `rpc_id`，界面据此将其列为可学；带 `lock_open` 的根锁没有 `rpc_id`，仅按条件开放后继节点。例如 `wilson_torch_lock_1` 达标后可学习的是节点 7。`connects` 在建树时转成后继的 `must_have_one_of`；节点自身的 `locks` 转成 `must_have_all_of`。普通学习按 XP 可分配的点数及前置关系校验，失败时撤回新选择。下文的箭头表示技能连线；火炬、胡须和炼金术的小节用数字代指本组节点键的后缀。[技能编号与锁计数](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L32-L43) [火炬根锁](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L203-L214) [界面根节点](../../../raw/current/scripts/widgets/redux/skilltreebuilder.lua#L650-L655) [连线与必需锁](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L45-L77) [点数与前置](../../../raw/current/scripts/skilltreedata.lua#L400-L436) [失败回退](../../../raw/current/scripts/skilltreedata.lua#L132-L145)

### 火炬 · `wilson_torch_*`

| 节点 | 实际消费者与修改位置 |
|---|---|
| 1 → 2 → 3，火炬寿命 | 普通火炬按持有者已点最高档取耗油倍率 0.84／0.68／0.50，写入 `fueled.rate_modifiers` 的 `wilsonskill` 键。燃料每次按经过时间 × 当前消耗速率 × 修正倍率扣减。装备时读取并监听技能增删，卸下时解除监听、移除修正。[节点](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L133-L165) [档值](../../../raw/current/scripts/tuning.lua#L7078-L7084) [写入与取档](../../../raw/current/scripts/prefabs/torch.lua#L85-L103) [监听](../../../raw/current/scripts/prefabs/torch.lua#L118-L126) [装备](../../../raw/current/scripts/prefabs/torch.lua#L162-L163) [卸下](../../../raw/current/scripts/prefabs/torch.lua#L184-L185) [扣减](../../../raw/current/scripts/components/fueled.lua#L327) |
| 4 → 5 → 6，火炬范围 | 普通火炬取最高档，把 2／3／4 传给火焰 FX 的 `SetLightRange`，默认传 1。这些数是 `TORCH_RADIUS` 和 `TORCH_FALLOFF` 的数组下标。按默认、一级、二级、三级的顺序，实际（半径，衰减）依次为（2，0.5）、（3，0.6）、（4，0.75）、（5，0.9）。另一消费者 `queen_torch` 用自己的公式，光源半径为 5 × 8/6、5 × 10/6、5 × 12/6。[节点](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L167-L200) [普通火炬](../../../raw/current/scripts/prefabs/torch.lua#L77-L81) [最高档](../../../raw/current/scripts/prefabs/torch.lua#L100-L111) [档位配置](../../../raw/current/scripts/tuning.lua#L7083-L7085) [光照参数表](../../../raw/current/scripts/tuning.lua#L7062-L7073) [半径与衰减](../../../raw/current/scripts/prefabs/torchfire_common.lua#L42-L50) [另一光源](../../../raw/current/scripts/prefabs/queen_torch.lua#L45-L63) |
| 7，丢火炬 | 火炬寿命 1–3 和火炬范围 4–6 都带 `torch1`。`wilson_torch_lock_1` 按该标签计数，激活 4–6 即可达到至少 3 个的开锁门槛，也可从两支合计。新增节点要带 `torch1` 并已激活才计入。点 7 后，威尔逊右键选点时检查所用物品（缺省取手持）是否同时带 `torch`、`special_action_toss`，满足才提供 `ACTIONS.TOSS`。动作检查投射组件和脱装限制，成功丢出再 `Launch`。普通火炬投出时记录投掷者当时的范围、耗油档，点燃后沿用；落地恢复可拾取，拾回清投掷记录。[两支节点标签](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L133-L200) [锁与节点](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L203-L224) [激活标签计数](../../../raw/current/scripts/prefabs/skilltree_defs.lua#L101-L117) [选点门槛](../../../raw/current/scripts/prefabs/wilson.lua#L29-L44) [动作执行](../../../raw/current/scripts/actions.lua#L3964-L3998) [投掷回调接线](../../../raw/current/scripts/prefabs/torch.lua#L479-L484) [投出与落地](../../../raw/current/scripts/prefabs/torch.lua#L298-L322) [拾回](../../../raw/current/scripts/prefabs/torch.lua#L344-L355) |

### 炼金术 · `wilson_alchemy_*`

转化使用原版 `Recipe2`。按 `builder_skill` 找对应节点，按 `product` 和 `numtogive` 找产物与数量。例如 `transmute_twigs` 的产品是 `twigs`，用 1 个木头换 2 个树枝。普通制作模式下，服务端 `KnowsRecipe` 与 `CanLearn` 查询该技能是否激活，客户端副本也作相应检查。自由制作时，若配方有效且产物未被 `PREFAB_SKINS_SHOULD_NOT_SELECT` 排除，`KnowsRecipe` 会在查技能前直接返回真。远端副本有 `classified` 时也有这条分支。两端的 `CanLearn` 仍校验 `builder_skill`。增加同技能的转化配方可沿用节点键，并在普通制作模式下验证节点失活后的查询结果。[木头译名](../../../raw/current/scripts/languages/chinese_s.po#L347555-L347557) [根节点配方](../../../raw/current/scripts/recipes.lua#L1472-L1473) [服务端自由制作](../../../raw/current/scripts/components/builder.lua#L841-L849) [服务端已知配方检查](../../../raw/current/scripts/components/builder.lua#L869-L880) [服务端学习检查](../../../raw/current/scripts/components/builder.lua#L954-L969) [远端自由制作](../../../raw/current/scripts/components/builder_replica.lua#L274-L285) [远端已知配方检查](../../../raw/current/scripts/components/builder_replica.lua#L305-L316) [远端学习检查](../../../raw/current/scripts/components/builder_replica.lua#L396-L418)

| 分支顺序 | 各节点对应的产物标识（同一格按节点分档） |
|---|---|
| 1，转化根 | `log`、`twigs`；1 向 2、3、4 分叉。[节点连线](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L16-L28) [配方](../../../raw/current/scripts/recipes.lua#L1472-L1473) |
| 2 → 5 → 6，宝石转化 | 2 为 `bluegem`、`redgem`、`purplegem`；5 为 `orangegem`、`yellowgem`；6 为 `greengem`、`opalpreciousgem`。[连线](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L31-L62) [配方](../../../raw/current/scripts/recipes.lua#L1475-L1483) |
| 3 → 7 → 8，矿石转化 | 3 为 `flint`、`rocks`；7 为 `goldnugget`、`nitre`；8 为 `marble`、`cutstone`、`moonrocknugget`。[连线](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L65-L96) [配方](../../../raw/current/scripts/recipes.lua#L1485-L1493) |
| 4 → 9 → 10，腐朽转化 | 4 为 `meat`、`smallmeat`；9 为 `beardhair`、`beefalowool`；10 为 `boneshard`、`houndstooth`、`poop`。[连线](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L99-L130) [配方](../../../raw/current/scripts/recipes.lua#L1495-L1503) |

### 胡须 · `wilson_beard_*`

| 节点 | 实际消费者与修改位置 |
|---|---|
| 1 → 2 → 3，胡须保温 | `beard:GetInsulation()` 取已点最高档 1.2／1.4／1.7，乘在原有 `bits × INSULATION_PER_BEARD_BIT × insulation_factor` 上，默认倍率 1。人物温度组件把结果加到冬季保温，从夏季保温扣除。[节点](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L227-L259) [档值](../../../raw/current/scripts/tuning.lua#L7088-L7090) [计算](../../../raw/current/scripts/components/beard.lua#L81-L92) [温度消费](../../../raw/current/scripts/components/temperature.lua#L274-L277) |
| 4 → 5 → 6，胡须生长 | `cycles` 推进且未暂停时，先正常长一天并跑该天回调，再按最高档向 `daysgrowthaccumulator` 加 0.05／0.30／0.55。余额向上取整，正数即兑换为额外生长日并扣回，逐天触发原有回调。阶段仍由角色本体的第 4／8／16 个**生长日**定义。[节点](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L262-L294) [档值](../../../raw/current/scripts/tuning.lua#L7093-L7095) [日结算](../../../raw/current/scripts/components/beard.lua#L7-L34) [周期监听](../../../raw/current/scripts/components/beard.lua#L69-L77) [阶段](../../../raw/current/scripts/prefabs/wilson.lua#L94-L100) [绑定](../../../raw/current/scripts/prefabs/wilson.lua#L152-L158) |
| 7，胡须贮藏术 | `wilson_beard_lock_1` 要求前两支中已激活的 `beard1` 节点合计至少 3 个。另有可用点、学习 7 后，节点的 `onactivate` 才调用现有胡须组件的 `UpdateBeardInventory()`。是否出现装备还取决于 `bits`，具体见下节。[锁与激活](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L297-L323) [译名](../../../raw/current/scripts/languages/chinese_s.po#L370740-L370742) |

### 亲和 · `wilson_allegiance_*`

两个终点都要求 `wilson_allegiance_lock_1`（已激活技能数至少 12），另各有一个击杀记录锁、一个相反亲和排除锁。可操作的技能界面逐个检查所需锁；只读查看时，击杀锁返回 `"question"`，不可据此断言观察对象的击杀记录。[计数锁](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L326-L337) [逐锁检查](../../../raw/current/scripts/widgets/redux/skilltreebuilder.lua#L693-L701) [问号显示](../../../raw/current/scripts/widgets/redux/skilltreebuilder.lua#L715-L724)

| 节点与附加门槛 | 主模拟增删的状态与配方消费者 |
|---|---|
| **暗影廷臣** `wilson_allegiance_shadow`。锁 2 要求 `fuelweaver_killed == "1"`；锁 4 要求当前技能无 `lunar_favor`。 | 添加实体标签 `player_shadow_aligned`；对应组件存在时，以角色为来源、此技能名为键，登记对 `shadow_aligned` 的受伤倍率 0.9、对 `lunar_aligned` 的攻击倍率 1.1。撤销时移除标签和同键修正。此节点另开放产出 `horrorfuel`、`dreadstone`、`nightmarefuel` 的转化配方。[两个锁](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L348-L375) [启停](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L385-L407) [配方](../../../raw/current/scripts/recipes.lua#L1505-L1507) |
| **月光创新者** `wilson_allegiance_lunar`。锁 3 要求 `celestialchampion_killed == "1"`；锁 5 要求当前技能无 `shadow_favor`。 | 添加 `player_lunar_aligned`；对 `lunar_aligned` 的受伤倍率 0.9、对 `shadow_aligned` 的攻击倍率 1.1，同样按来源和技能键撤销。转化配方产出 `purebrilliance` 或 `moonglass_charged`。[两个锁](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L419-L446) [启停](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L456-L478) [配方](../../../raw/current/scripts/recipes.lua#L1509-L1510) |

击杀锁读取的值来自成就通知。远古中庭形态的死亡处理排除衰变分支，天体 Boss 在第三阶段死亡时处理；两者向记录在攻击者名单中且仍在场的玩家发送相应键，客户端将值写成字符串 `"1"`。战斗倍率则按实体标签求值：抗性查攻击者或其武器，攻击加成查目标，再由战斗组件取用。[暗影通知](../../../raw/current/scripts/prefabs/stalker.lua#L1080-L1094) [月亮通知](../../../raw/current/scripts/prefabs/alterguardian_phase3.lua#L330-L342) [写入记录](../../../raw/current/scripts/networkclientrpc.lua#L1500-L1501) [倍率](../../../raw/current/scripts/tuning.lua#L7098-L7101) [抗性](../../../raw/current/scripts/components/damagetyperesist.lua#L32-L41) [加成](../../../raw/current/scripts/components/damagetypebonus.lua#L42-L47) [受击](../../../raw/current/scripts/components/combat.lua#L646) [攻击](../../../raw/current/scripts/components/combat.lua#L932)

## 关键流程

### 胡须贮藏术何时生成、换袋和清袋

1. **生成。** 胡须组件刷新时再次检查 7 是否已激活，再按 `bits` 从高到低判定。达到 1／3／9 分别对应 `beard_sack_1/2/3`。未点 7 时，即便满须也不开袋；已点 7 而无毛时，同样没有袋。袋子生成在主模拟并装备到 `EQUIPSLOTS.BEARD`；剃须、生长、重置都会重新计算。[毛量阈值](../../../raw/current/scripts/tuning.lua#L7632-L7635) [判档与装备](../../../raw/current/scripts/components/beard.lua#L253-L271) [日结](../../../raw/current/scripts/components/beard.lua#L27-L34) [剃须](../../../raw/current/scripts/components/beard.lua#L157-L163) [重置](../../../raw/current/scripts/components/beard.lua#L172-L179)
2. **换袋与显示。** 现有袋子的档位标签匹配就沿用；不符则取出物品、关闭并移除旧袋，装备新袋后逐件 `GiveItem(..., true)`，装不下的物品走掉落。三档容器分别有一、二、三格，按 `FOODGROUP.OMNI.types` 对应的 `edible_*` 标签收物。穿上时向持有者开容器，卸下时关闭。若主模拟已有袋而远端未见界面，沿定向的 `container_opener`、副本挂接、classified 与本机 HUD 检查。[换袋](../../../raw/current/scripts/components/beard.lua#L272-L281) [装入失败](../../../raw/current/scripts/components/container.lua#L558-L566) [槽与准入](../../../raw/current/scripts/containers.lua#L1357-L1381) [二档](../../../raw/current/scripts/containers.lua#L1390-L1415) [三档](../../../raw/current/scripts/containers.lua#L1424-L1451) [穿脱](../../../raw/current/scripts/prefabs/beard_sack.lua#L7-L12) [装备接线](../../../raw/current/scripts/prefabs/beard_sack.lua#L43-L53) [定向](../../../raw/current/scripts/components/container_replica.lua#L204-L205) [挂接](../../../raw/current/scripts/prefabs/container_opener.lua#L7-L13) [打开调度](../../../raw/current/scripts/components/container_replica.lua#L168-L175) [界面](../../../raw/current/scripts/components/container_replica.lua#L493-L500)
3. **失去技能或毛量。** 7 只定义激活回调。选角界面重置时清除该角色的技能选择，新生再装入新选择；游戏内远端客户端上报撤销的 RPC 分支没有调用服务端撤销。若主模拟已失去 7 或 `bits` 低于一级，下次刷新才掉出旧袋内容并移除袋。死亡时角色另走 `EmptyBeard` 直接清袋；鬼魂复活触发胡须重置。[节点回调](../../../raw/current/scripts/prefabs/skilltree_wilson.lua#L311-L323) [重选](../../../raw/current/scripts/widgets/redux/skilltreewidget.lua#L184-L193) [清选择](../../../raw/current/scripts/skilltreedata.lua#L20-L22) [新生选择](../../../raw/current/scripts/networking.lua#L266-L267) [静默装入](../../../raw/current/scripts/components/skilltreeupdater.lua#L237-L247) [游戏内 RPC](../../../raw/current/scripts/networkclientrpc.lua#L1195-L1204) [刷新清袋](../../../raw/current/scripts/components/beard.lua#L284-L287) [死亡清袋](../../../raw/current/scripts/prefabs/wilson.lua#L133-L137) [接线](../../../raw/current/scripts/prefabs/wilson.lua#L160-L163) [复活重置](../../../raw/current/scripts/components/beard.lua#L38-L57)
4. **普通重连。** `ResumeExistingUserSession` 对已有玩家调用 `SetPersistData`。胡须组件读回毛量和生长进度，回放阶段；技能组件先暂存技能数据。主模拟握手到 `STC_SENDINGSTATE` 时，若数据存在、角色匹配（或旧档缺角色名）且选择通过当前 XP 校验，才重放激活；其中有 7 就按当时毛量刷新。[玩家装载](../../../raw/current/scripts/mainfunctions.lua#L2120-L2125) [组件装载](../../../raw/current/scripts/entityscript.lua#L2000-L2015) [胡须回放](../../../raw/current/scripts/components/beard.lua#L196-L213) [暂存](../../../raw/current/scripts/components/skilltreeupdater.lua#L281-L285) [握手](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L1093-L1097) [校验与重放](../../../raw/current/scripts/components/skilltreeupdater.lua#L253-L272)
5. **世界加载后处理。** 世界加载遍历本次恢复的实体，显式派发 `LoadPostPass`，有相应组件存档时 `beard:LoadPostPass` 再刷新。排查普通玩家重连应从上一条的玩家装载和技能握手入手。[世界派发](../../../raw/current/scripts/gamelogic.lua#L626-L629) [组件派发](../../../raw/current/scripts/entityscript.lua#L1972-L1977) [胡须刷新](../../../raw/current/scripts/components/beard.lua#L216-L217)

## 验证记录

- 源码审阅于 2026-12-01 至 2026-12-02，Steam buildid 26797476。核对四组节点、前置与消费者，含火炬的标签计数、自由制作的配方检查，以及胡须袋的换档、清理、普通重连和世界加载。
- 未覆盖：其他角色的树、模组新增节点的联网兼容性、所有第三方装备与皮肤特效。
- 游戏运行：未运行，远端界面时序与改档后的现场表现仅据源码。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/index|内部机制索引]]。
