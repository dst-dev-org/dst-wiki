---
title: "圣殿锻台与钥石试炼托盘（vault_refiner_pedestal）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "钥石试炼的脉冲基座和杠杆推进装置，取下圣匣的钥石后同一托盘换成圣殿锻台，显现后提供 VAULT_REFINE 一级制作。"
aliases: ["vault_refiner_pedestal", "vault_key_activator", "vault_crawler_lever", "vault_key_pedestal", "vault_key_activator_plate", "vault_key_pedestal_plate", "圣殿锻台", "圣匣", "脉冲基座", "圣殿试炼杠杆", "钥石试炼托盘", "钥石试炼锻台解锁", "圣殿锻台怎么开", "传送宝珠精炼", "戍卫塔套装制作"]
tags: [prefab, building, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/vault_key_activator.lua", "prefabs/vault_key_trial.lua", "prefabs/vaultroom_defs.lua", "prefabs/vault_markers.lua", "prefabs/vault_key.lua", "prefabs/vault_lobby_exit.lua", "prefabs/archive_props.lua", "brains/archive_securitypulsebrain.lua", "prefabs/archive_chandelier.lua", "prefabs/security_pulse_cage.lua", "prefabs/staff_common.lua", "prefabs/vault_crawler.lua", "components/virtualroomset.lua", "components/activatable.lua", "components/pickable.lua", "components/prototyper.lua", "components/builder.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwilson.lua", "stategraphs/SGvault_crawler.lua", "physics.lua", "tuning.lua", "constants.lua", "recipes.lua", "recipes_filter.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 圣殿锻台与钥石试炼托盘（vault_refiner_pedestal）

## 快速判断

- 职责：圣殿钥石试炼里的制作站与布点底座。四个脉冲进度、四个插槽进度达标时可亮内圈。试炼的共享任务槽空闲时才调用或安排 `RevealKey`，由中央托盘亮出圣匣或在已有 `VAULT_KEY_FOUND` 时选锻台。采得钥石后同一托盘也会改放锻台。[进度与分流](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L31-L71) · [进度计数](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L97-L124) · [采后换台](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L217-L240)
- 查怎么点亮基座和拉杆见[脉冲基座与杠杆](#脉冲基座与杠杆)，查钥石到工作台见[圣匣与锻台的更换](#圣匣与锻台的更换)，查一换三与戍卫塔套装见[锻台科技与制作](#锻台科技与制作)。钥石本身获取与去向归[[reference/prefabs/vault-key|钥石]]。
- 四种上层件的工厂均设 `persists=false`。常规持久状态归托盘和试炼关联，读档可能直接重建上层件。[基座](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L90-L100) · [杠杆](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L197-L210) · [圣匣](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L309-L328) · [锻台](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L430-L446) · [托盘存读](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L607-L638)

## 注册与构造

| 注册名 | 组装和工作职责 | 工厂与注册 |
|---|---|---|
| `vault_refiner_pedestal` 圣殿锻台 | 固定工作站。公共构造为联网的发光上层件，指定碰撞半径覆盖值。`SetPristine` 后主模拟接 `inspectable`、`prototyper`；显现完成再挂可用标签 | [工厂](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L396-L448) · [返回](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L706) |
| `vault_key_pedestal` 圣匣 | 中央的单次采收上层件，主模拟接 `inspectable`、`pickable`、`stalkerinspectable`，采物时移掉 NPC 检视组件 | [工厂](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L274-L328) · [移除组件](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L223-L240) · [返回](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L705) |
| `vault_key_activator` 脉冲基座 | 外围托盘上层件，带 `security_powerpoint`、光球远搜目标距离配置 `pulse_findrange=6`，主模拟接 `inspectable` 并消费两种送电事件 | [工厂](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L58-L100) · [返回](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L703) |
| `vault_crawler_lever` 杠杆 | 外围托盘上层件，主模拟接 `inspectable`、`activatable`，显现完可拉。首次唤醒若未处于平台上就布置寻路墙，移除时撤掉自己布的墙 | [构造和寻路](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L138-L210) · [返回](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L704) |
| `vault_key_activator_plate` | `MakePlate` 外围托盘，半径 0.6，闭合时禁用碰撞，无聚焦布尔。开板后生成脉冲基座或杠杆 | [外围布置](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L284-L287) · [共用托盘](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L640-L693) · [返回](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L707) |
| `vault_key_pedestal_plate` | `MakePlate` 中央托盘，半径 1，带聚焦布尔，承载圣匣和锻台 | [中央布置](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L330-L336) · [共用托盘](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L640-L693) · [返回](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L708) |

上层件的简中走各自 `STRINGS.NAMES` 键。两个托盘未见对应的简中名键，表内用注册名区分；圣匣的 `stalkerinspectable` 采用 `vault_key` 作为 NPC 检视键，普通设施名称仍用圣匣自身译名。[杠杆与基座键](../../../raw/current/scripts/languages/chinese_s.po#L354005-L354032) · [圣匣键](../../../raw/current/scripts/languages/chinese_s.po#L354040-L354042) · [锻台键](../../../raw/current/scripts/languages/chinese_s.po#L354100-L354102) · [NPC 覆名](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L309-L315)

## 脉冲基座与杠杆

1. 圣殿中心配置的房间表在 `key1` 局部布局中生成 `vault_key_trial` 并初始化。试炼在中间放 1 个钥石托盘，四方放 4 个脉冲托盘和相应吊灯，另建四组戍卫柱和插槽。[房间配置](../../../raw/current/scripts/prefabs/vault_markers.lua#L288-L299) · [布置调用](../../../raw/current/scripts/components/virtualroomset.lua#L1143-L1160) · [试炼宿主](../../../raw/current/scripts/prefabs/vaultroom_defs.lua#L1204-L1213) · [装置位置](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L284-L336)
2. `activator_off_idle` 才能正式接电。基座可接收档案馆光球的 `possess` 事件：光球 Brain 先在 20 单位内搜目标，再按基座 `pulse_findrange=6` 过滤跟随距离。光球自己每 0.25 秒另按 `possession_range=0.2` 查找附体目标，符合条件才推 `possess`。例如相距 4 单位的待机基座若被 Brain 选中可成为跟随目标，此时仍在附体范围之外。满[[reference/prefabs/security-pulse-cage|火花柜]]也可触发 `ms_depositspark`。附体事件先移掉仍带 `power_point` 的脉冲；待机基座点亮 24 帧、移掉 `security_powerpoint` 并禁点，令托盘置一次 `gotspark`，发 `ms_vaultactivator_changed`。基座点亮动画结束时，托盘关闭并撤上层件。火花柜的实际消费分支独立于基座二次动画判定。[基座远搜配置](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L94-L98) · [Brain 候选](../../../raw/current/scripts/brains/archive_securitypulsebrain.lua#L121-L139) · [跟随节点](../../../raw/current/scripts/brains/archive_securitypulsebrain.lua#L153-L162) · [光球实际附体](../../../raw/current/scripts/prefabs/archive_props.lua#L499-L514) · [范围常量](../../../raw/current/scripts/prefabs/archive_props.lua#L424-L427) · [定时扫描](../../../raw/current/scripts/prefabs/archive_props.lua#L611-L629) · [火花柜消费者](../../../raw/current/scripts/prefabs/security_pulse_cage.lua#L166-L177) · [基座执行](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L25-L56) · [托盘进度](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L592-L605)
3. 四个托盘全已得电，试炼排队唤起各戍卫柱并尝试开插槽。插槽还要等附近的 `epic` 候选离开；运行期陆续处理柱子后，试炼才调度有对应吊灯的托盘打开成杠杆。杠杆显现完成后将 `activatable.inactive` 置真，进入正常拉杆候选。玩家执行 `ACTIVATE` 后才开始 `lever_pull` 动画，再到动画结束回调发事件；试炼令对应吊灯走坠落分支，并向尚存活的已追踪戍卫塔建议以有效拉杆者为目标。杠杆消失完成后合上托盘。吊灯的坠落动画结束才实际生成[[reference/prefabs/vault_crawler#吊灯生成与试炼登记|辉光象鼻虫]]并令它进入 `spawn`，试炼收到掉落事件后转为追踪象鼻虫。[调度](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L141-L251) · [实际开槽](../../../raw/current/scripts/prefabs/vault_crawler.lua#L410-L427) · [拉杆动画](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L105-L136) · [场景动作](../../../raw/current/scripts/componentactions.lua#L142-L155) · [主端执行](../../../raw/current/scripts/actions.lua#L3096-L3113) · [单次激活](../../../raw/current/scripts/components/activatable.lua#L48-L68) · [[reference/prefabs/archive_chandelier|蠕虫吊灯]] · [吊灯生成与动画](../../../raw/current/scripts/prefabs/archive_chandelier.lua#L478-L515) · [转追踪](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L465-L476)
4. 试炼在 `ms_vaultsocketed_changed` 后重算，与四座基座的进度合为八项。辉光象鼻虫在滚动状态找到符合条件的插槽时，先切入 `socketed`，再由本体清状态图、停行为树、设不可索敌和无敌并清敌，随后关物理、移到插槽中心。插槽置位后对试炼发事件。达八项时，有内圈实体就点亮它。只有共享 `inst.task` 为空才推进出物：装载阶段立即调用 `RevealKey`，运行期安排 1 秒后调用。若任务槽已被唤柱、开杠杆等周期任务占用，本轮只更新进度表现，不排出物任务。`RevealKey` 执行时查已追踪的中央托盘及是否已挂上层件，再读取世界找钥石标记，未重新逐项计数。[滚动检测](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L582-L587) · [状态委托](../../../raw/current/scripts/stategraphs/SGvault_crawler.lua#L607-L617) · [象鼻虫进槽](../../../raw/current/scripts/prefabs/vault_crawler.lua#L100-L124) · [状态事件](../../../raw/current/scripts/prefabs/vault_crawler.lua#L443-L474) · [八项与回调](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L31-L71) · [周期任务换接](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L219-L225) · [唤柱排程](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L245-L251) · [杠杆任务清理](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L161-L175) · [计数](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L97-L125) · [监听](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L479-L482)

## 圣匣与锻台的更换

- **取钥石。** 圣匣 `pickable:SetUp("vault_key", 1000000)` 默认产一件，工厂随即 `Pause`，采收不会开自然重生任务。`PICK` 执行以组件实际可采和可交互为准，先生成产品再调用 `onpickedfn`；钥石一生成就在主模拟置 `VAULT_KEY_FOUND`。钥石交给玩家时的满包处理见[[reference/prefabs/vault-key#生成链从圣匣上采下|钥石获取]]。[圣匣接线](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L309-L317) · [默认产量](../../../raw/current/scripts/components/pickable.lua#L222-L228) · [采收结算](../../../raw/current/scripts/components/pickable.lua#L535-L573) · [动作执行](../../../raw/current/scripts/actions.lua#L1934-L1954) · [世界标记](../../../raw/current/scripts/prefabs/vault_key.lua#L84-L97)
- **原位换台。** `pedestal_OnKeyTaken` 使圣匣不可点、清掉采资格并播放退场动画；动画结束才请求 `OpenPlate("vault_refiner_pedestal")`。若托盘已完全打开则直接清旧上层件并生成新件，用 `SetParent` 与 `.plate` 连接。普通运行时锻台等自身显现结束才恢复 `prototyper` 标签、去掉 `NOCLICK`，有托盘时发 `ms_vaultrefiner_revealed`。[取钥与换台](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L217-L240) · [替换](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L479-L493) · [已开或动画中](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L533-L562) · [工作站启用](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L379-L388)
- **裂口。** 试炼监听锻台显现事件，检查中央托盘返回的 `GetOpenPrefab()` 是锻台、且在册裂口存在时调用其 `Open`。托盘查询既能看现挂实体也能回排队发出的注册名。读档后处理再检查裂口；`POPULATING` 时裂口直接进入开放态，运行期通常先排 1 秒再动画。该链与锻台提供配方的判定分开。[查询](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L588-L590) · [检查和监听](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L43-L51) · [绑定与读档](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L268-L275) · [回读补检](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L367-L379) · [执行入口](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L479-L482) · [裂口开法](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L211-L242)

## 锻台科技与制作

- 锻台的 `prototyper.trees` 取 `VAULT_REFINER_PEDESTAL`，其中 `VAULT_REFINE = 1`。制作界面分类定义为 `is_crafting_station`，但实体通过 `prototyper` 供科技。主端 Builder 默认在研究距离 4 内寻找带 `prototyper` 标签的站点，选定后复制科技树；玩家正常左键「操作」走 `OPEN_CRAFTING`，经站点覆写和 Builder 门禁选择目标，覆写有效也须通过距离检查。[工厂](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L430-L446) · [等级](../../../raw/current/scripts/tuning.lua#L1474-L1476) · [4 单位](../../../raw/current/scripts/tuning.lua#L344) · [界面定义](../../../raw/current/scripts/recipes.lua#L46) · [场景与执行](../../../raw/current/scripts/componentactions.lua#L702-L705) · [动作](../../../raw/current/scripts/actions.lua#L3123-L3138) · [简中动作](../../../raw/current/scripts/languages/chinese_s.po#L1460-L1462) · [站点选择](../../../raw/current/scripts/components/builder.lua#L234-L274) · [覆写门禁](../../../raw/current/scripts/components/builder.lua#L428-L448) · [距离](../../../raw/current/scripts/components/prototyper.lua#L68-L74)
- 配方表将下列两项登记为 `TECH.VAULT_REFINE_ONE` 和 `nounlock=true`：未精炼宝珠 ×1 产[[reference/prefabs/vault-orb|传送宝珠碎片]] ×3，且解构法杖按 `no_deconstruction` 排除该配方；戍卫塔核心 ×1、火花插槽 ×1、曲柄关节器 ×2 制[[reference/prefabs/vault-pillar-guard|戍卫塔套装]]。常规制作依当前站点科技，不永久解锁。制作成功的 Builder 通过当前有效站点调用 `Activate`，锻台播放使用动画，重置自己的动画时长任务，结束按 `prototyper.on` 复原接近状态或停止循环声。[科技](../../../raw/current/scripts/constants.lua#L1340) · [两个配方](../../../raw/current/scripts/recipes.lua#L1090-L1091) · [解构门禁](../../../raw/current/scripts/prefabs/staff_common.lua#L637-L641) · [栏目配置](../../../raw/current/scripts/recipes_filter.lua#L586-L588) · [不永久学习](../../../raw/current/scripts/components/builder.lua#L463-L472) · [常规制作消费](../../../raw/current/scripts/components/builder.lua#L1053-L1075) · [激活链](../../../raw/current/scripts/components/builder.lua#L68-L74) · [组件委托](../../../raw/current/scripts/components/prototyper.lua#L80-L86) · [动画](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L335-L377)

## 托盘表现与存读档

- 托盘开板后才激活自己的碰撞并置前景同步布尔，非专用端据此建立本地 `plate_front` 层，闭合时移除前景与上层件。从闭合态发起开板时调用 `LaunchArea` 处理附近可抛物品，筛除带 `locomotor` 或 `INLIMBO` 的库存物，并检查弹跳与物理状态。试炼戍卫塔有目标时，中央托盘拒绝新请求的聚焦。本地收到聚焦时，玩家和托盘都要位于圣殿地图范围。[表现与换件](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L453-L585) · [网络同步](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L670-L682) · [抛物](../../../raw/current/scripts/physics.lua#L222-L234) · [战斗检测](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L416-L423)
- 托盘存 `gotspark`，按现挂件组件记 `pedestal`、`pedestal_picked` 或 `refiner`；排队注册名和动画帧未写进该回调。读取优先重开锻台，其次重开圣匣并按需走取钥退场；无中央件记录时按是否得电保持合板或打开基座。读入房间时 `POPULATING` 包住造实体与 post-pass，相关开板／显现逻辑可跳动画，试炼重绑并重算进度。锻台构造中立即启用时，若托盘尚未装到 `.plate` 就不会在该次启用回调发显现事件。[保存与分支](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L607-L638) · [装载边界](../../../raw/current/scripts/components/virtualroomset.lua#L1183-L1195) · [立即启用](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L379-L388) · [构造分流](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L439-L446) · [试炼补检](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L339-L379)

## 关联机制导航

| 类型／对象 | 实际作用 | 入口 |
|---|---|---|
| `inspectable`、`stalkerinspectable` | 前四注册在主模拟可普通检视，圣匣在取物前另有 NPC 覆名 | [[reference/components/inspectable]] · [[reference/components/stalkerinspectable]] · [圣匣挂载](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L305-L317) |
| `activatable`／玩家 SG | 杠杆用站立式互动，主端 `ACTIVATE` 按组件选择 `dostandingaction` | [[reference/components/activatable]] · [杠杆设置](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L197-L209) · [SG 动作](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1087-L1110) |
| `pickable`／玩家 SG | 圣匣产品是钥石。走长拾取状态时，未骑行者的 `high_dolongaction` 用高位动作，结束才调用 `PerformBufferedAction` | [[reference/components/pickable]] · [匣配置](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L296-L312) · [玩家状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L8364-L8409) |
| `prototyper`／`builder` | 锻台接收当前制作人和配方调用，提供一级圣殿科技 | [[reference/components/prototyper]] · [[reference/components/builder]] · [工厂接线](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L430-L437) |
| `vault_key_trial`／`vault_key_exit` | 试炼负责世界布点、进度与裂口事件，两个注册另归 | [试炼](../../../raw/current/scripts/prefabs/vault_key_trial.lua#L325-L336) · [裂口工厂返回](../../../raw/current/scripts/prefabs/vault_lobby_exit.lua#L421-L422) |
| `vault_activator`／`vault_key_pedestal` 资源 | 动画 bank/build 复用在各自上层件与托盘，托盘前景由本地实体表现 | [资产](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L1-L9) · [前景](../../../raw/current/scripts/prefabs/vault_key_activator.lua#L495-L523) |

## 验证记录

- 2026-11-21，Steam build `26474873`。核验六个同厂注册、名称与角色，试炼主端布置和两种进度、钥石到锻台与出口，制作配方及轮换装载恢复。
- 未核试炼怪物后续战斗、多人抢交、特殊地图中的装置交互或实际镜头表现，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-ruins-index|远古科技与遗迹设施]]。
