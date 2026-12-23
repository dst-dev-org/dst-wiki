---
title: "珍珠的茶店（hermitcrab_teashop）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "珍珠的茶店建在装饰区内，玩家靠近时可召珍珠到店。珍珠在店才提供茶配方，装饰分达到 50／75 后降低八款常规茶的干花材用量。冬季盛宴另售不分档的节日欢愉茶。正常完成泡茶会朝最近可见的存活玩家方向抛出。若离柜先于抛茶，原料已扣且本单不出茶。"
aliases: ["hermitcrab_teashop", "珍珠的茶店", "废弃的茶店", "珍珠茶店怎么建", "珍珠为什么不来茶店", "珍珠茶店装饰分折扣", "hermitcrab_teashop_placer", "hermitcrab_teashop_yule"]
tags: [prefab, building, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/hermitcrab_teashop.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "prefabs/hermitcrab.lua", "prefabs/hermithouse.lua", "brains/hermitcrabbrain.lua", "stategraphs/SGhermitcrab.lua", "stategraphs/SGhermitcrab_teashop.lua", "recipes.lua", "standardcomponents.lua", "components/hermitcrab_relocation_manager.lua", "components/pearldecorationscore.lua", "components/playerprox.lua", "components/builder.lua", "components/lootdropper.lua", "simutil.lua", "physics.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 珍珠的茶店（hermitcrab_teashop）

## 快速判断

- 职责与适用：把珍珠的茶饮交易放进独立建筑。满好感且住所的装饰评分启用时，装饰分达到 25 解锁茶店建造，已解锁时低于 15 才收回。建造落点还须通过装饰区占地检测。[房屋登记阈值](../../../raw/current/scripts/prefabs/hermithouse.lua#L14-L24)、[解锁和收回](../../../raw/current/scripts/prefabs/hermithouse.lua#L224-L267)、[配方](../../../raw/current/scripts/recipes.lua#L961-L973)
- 优先使用：玩家靠近完整茶店可触发珍珠到店，珍珠在店才挂载茶配方。装饰分 50／75 切换常规茶配方，冬季盛宴可再学一款固定价的茶。茶饮效果与喝空退瓶查 [[reference/prefabs/hermitcrab-tea|寄居蟹茶]]。[靠近](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L135-L159)、[进店](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L183-L197)、[配方档](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L75-L102)
- 重要副作用：成功委托先扣空瓶和相应材料，随后珍珠进入泡茶状态，暂时撤掉柜台交易。正常出茶按最近可见存活玩家决定抛出方向。若扣料后、抛茶前触发珍珠离柜，本单不出茶，也不退料。[扣料](../../../raw/current/scripts/components/builder.lua#L712-L721)、[泡茶](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L31-L36)、[抛茶](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L4722-L4744)、[最近玩家](../../../raw/current/scripts/simutil.lua#L64-L85)、[抛射处理](../../../raw/current/scripts/physics.lua#L114-L137)、[离开事件](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L199-L215)、[离柜状态](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L4747-L4762)
- 修改边界：搬家后旧址离开现用装饰区时会进入废弃流程。修改落点或搬家接入应保留两端检查，避免留下可放置却无法招来珍珠的茶店。[放置](../../../raw/current/scripts/prefabs/hermithouse.lua#L666-L699)、[区域变化](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L253-L272)

## 注册与构造

| 注册名／形态 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `hermitcrab_teashop` | `Prefab` → `fn` → 网络建筑设置物理、图标、灯、显示名、灯柱协作及 `net_entity` → 主模拟创建前景、组件、事件和店铺 SG | 默认简中为“珍珠的茶店”。`abandoned` 标记让 `DisplayNameFn` 返回“废弃的茶店”。废弃是同一注册的运行形态。[注册](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L488)、[构造](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L328-L442)、[取名](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L249-L260)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L346610-L346617) |
| `hermitcrab_teashop_placer` | `MakePlacer`，茶店的 `idle` 放置预览 | 配方通过 `placer` 指定。简中主名用于成品，预览无同名 `NAMES` 译项。[注册](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L489)、[配方](../../../raw/current/scripts/recipes.lua#L973) |
| `hermitcrab_teashop_front` | `Prefab` → `fn_front`，网络前景层，标 `FX`；服务端创建后设引擎父实体，客户端复制回调登记高亮子实体 | 两层由宿主同步播放动画。前景在服务端设 `persists = false`，无独立设施交互或同名 `NAMES` 译项，主归属复用 [[reference/prefabs/fence_gate_anim#注册与构造|附属表现子实体]]。[创建](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L377-L384)、[动画](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L38-L46)、[前景](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L445-L490) |
| 跨厂皮肤 `hermitcrab_teashop_yule` | `CreatePrefabSkin` 接入主店，皮肤回调对本体和已存在的前景切换茶店 build | 简中皮肤名与描述的译项均为 `n/a`。冬季盛宴启用时，评分器在实际读取到 `_yule` 外观且通过正常评分门禁后，另加冬季外观分 2。它与同类型建筑基础分去重分开计算。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L6937-L6945)、[两层外观](../../../raw/current/scripts/prefabskin.lua#L4053-L4065)、[皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L402225-L402227)、[描述](../../../raw/current/scripts/languages/chinese_s.po#L381115-L381117)、[评分](../../../raw/current/scripts/components/pearldecorationscore.lua#L501-L523)、[2 分](../../../raw/current/scripts/tuning.lua#L9260) |

### 建造、选址与茶价

- 建造用木板 ×5、藤壶 ×6、蜘蛛丝 ×8，配方写 `TECH.LOST`、`nounlock`，归珍珠本人的制作站；店本身随后才承接茶品委托。满好感与房屋评分启用是建造配方登记的共同门槛，首次登记须 ≥25，加工站仍记得配方时 ≥15 即可继续保留。装饰区按中心及 1.4 世界单位圆周上的八个点逐个测，另有 2.5 的配方最小间距。住所修复和评分启用归 [[reference/prefabs/hermithouse|隐士之家]]。[藤壶简中](../../../raw/current/scripts/languages/chinese_s.po#L341780-L341782)、[原料与放置](../../../raw/current/scripts/recipes.lua#L961-L973)、[放置检测](../../../raw/current/scripts/prefabs/hermithouse.lua#L666-L699)、[配方登记](../../../raw/current/scripts/prefabs/hermithouse.lua#L14-L24)、[门槛与收回](../../../raw/current/scripts/prefabs/hermithouse.lua#L224-L267)
- 常规茶的价格读取当前珍珠住所的 `pearldecorationscore`。低于 50 用 1 档，50 至不足 75 用 2 档，75 起用 3 档。常规茶每瓶都要空瓶 1 个，普通干叶用量依次 8／6／4，稀有干叶 6／4／2。柜台先忘掉原有条目，再为 8 种茶各学当前档的配方。评分变动时，仅在店里仍挂有 `prototyper` 的情况下即时刷新，重新开柜台也会重算。[换档与制作站](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L75-L103)、[世界事件监听](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L426-L431)、[常规茶与冬茶用量](../../../raw/current/scripts/recipes.lua#L1512-L1529)
- **节日欢愉茶。** 刷新菜单时若 `SPECIAL_EVENTS.WINTERS_FEAST` 激活，常规茶学完后再学 `hermitcrabtea_wintersfeast`。商品和配方同名，不拼等级。固定用 `messagebottleempty` 和 `wintersfeastfuel` 各 1 个。配方本身在三档循环外登记。模组若在店铺营业中切换活动，应另核菜单刷新时机。这里只见建柜台和评分事件触发 `UpdateRecipes`。[依赖和常规名单](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L8-L29)、[菜单与激活](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L75-L102)、[冬茶配方](../../../raw/current/scripts/recipes.lua#L1529)
- 完整且未着火、未烧焦、未废弃的茶店在有效装饰范围内可贡献一次同类建筑 +10 分。评分器每轮按该 prefab 去重，同类建筑的这笔基础分不叠加。这一装饰加分可参与茶价计算，和珍珠自身好感是两套量。[单类计分](../../../raw/current/scripts/components/pearldecorationscore.lua#L61-L73)、[实体过滤](../../../raw/current/scripts/components/pearldecorationscore.lua#L424-L432)、[候选范围](../../../raw/current/scripts/components/pearldecorationscore.lua#L470-L507)、[每轮去重重置](../../../raw/current/scripts/components/pearldecorationscore.lua#L572-L585)、[加分](../../../raw/current/scripts/tuning.lua#L9193-L9208)

### 到店与出茶

1. 茶店的 `playerprox` 配置靠近 5、远离 6。接近时店铺若着火或烧焦，会清掉本轮靠近标志；存在珍珠但无可用 Brain，或店在有效装饰区外，也清掉标志重试。可达时加入珍珠 Brain 的候选店并请求更新。进入普通步行分支还受 Brain 的白昼／`AllNightTest` 及行为优先级约束；路径直接检测不通时记下传送目标，珍珠的 SG 在后续空闲／跳舞路径消费它，实际到达前还会核目标存在有效。步行中卡住也可改走传送。[距离](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L396-L399)、[靠近](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L135-L159)、[近远检测](../../../raw/current/scripts/components/playerprox.lua#L44-L60)、[选择与步行](../../../raw/current/scripts/brains/hermitcrabbrain.lua#L687-L718)、[跨昼夜测试](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1851-L1860)、[记号消费](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L572-L583)、[传送执行](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L991-L1038)、[卡住](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L2818-L2825)
2. 到店事件让建筑挂出茶柜台，珍珠被移到店的位置，停 Brain、关自身物理并移除她原有的普通商店 `prototyper`。茶品用 `manufactured` 配方。Builder 在主模拟重验当前制作站与配方，再扣料，成功后活动制作站调用 `onactivate` 叫珍珠泡茶，柜台立即撤掉，避免此段连续接单。[进店](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L183-L197)、[珍珠切换](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1756-L1772)、[制作站重验](../../../raw/current/scripts/components/builder.lua#L657-L678)、[扣料](../../../raw/current/scripts/components/builder.lua#L710-L723)、[成功回调](../../../raw/current/scripts/components/builder.lua#L1045-L1075)、[开始泡茶](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L31-L36)
3. 正常完成泡茶时，珍珠的 `brewing_teashop` 动画完成后切到 `throwtea_teashop`。第 1 帧先清 `brewing` 标签，再生成指定茶，以最近可见存活玩家为抛射目标，然后恢复茶柜台。抛物不进玩家背包，未找到目标时抛射函数用相机方向。[出茶时序](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L4698-L4762)、[查最近玩家](../../../raw/current/scripts/simutil.lua#L64-L85)、[实际抛出](../../../raw/current/scripts/physics.lua#L114-L137)
4. `playerprox` 进入靠近状态后，周期检查距店严格小于 6 世界单位的范围。失去范围内最后一名可见玩家时，远离回调清候选与传送标记并令珍珠离柜，点燃也会触发离柜。远离检查按范围和可见性判断，付款人单独离开而店边仍有可见玩家时，不会因此触发离柜。若离柜事件在抛茶帧前使珍珠切到 `leave_teashop`，本单失去生成茶的机会，离柜路径不退掉先前扣下的材料。移除设施走即时离柜清理。[周期与默认筛选](../../../raw/current/scripts/components/playerprox.lua#L127-L150)、[远离检查](../../../raw/current/scripts/components/playerprox.lua#L44-L60)、[可见和距离](../../../raw/current/scripts/simutil.lua#L159-L172)、[清候选](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L161-L175)、[离柜及点火](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L199-L243)、[离柜事件](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L546-L552)、[生成与离柜状态](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L4722-L4762)、[扣料](../../../raw/current/scripts/components/builder.lua#L712-L721)

## 关联机制导航

| 对象 | 茶店的使用方式 | 入口与证据 |
|---|---|---|
| `craftingstation`、`prototyper` | 前者随主模拟宿主初始化，后者由服务状态动态添加和撤掉，用于开关茶菜单及派泡茶活。`onturnonfordoer` 给有音乐事件的买家周期推音乐，关站取消对应任务 | [[reference/components/craftingstation]]、[[reference/components/prototyper]]。[挂载](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L386-L407)、[音乐与柜台](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L56-L103) |
| `playerprox`、`inspectable`、`hauntable` | 主模拟安排靠近／远离、检查状态和微小作祟值。店的检查函数读取店铺自身 SG 的 `brewing` 标记，原版实际泡茶由珍珠的 SG 持有该标记 | [[reference/components/playerprox]]、[[reference/components/inspectable]]、[[reference/components/hauntable]]。[组件](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L386-L402)、[状态函数](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L177-L181)、[店铺状态](../../../raw/current/scripts/stategraphs/SGhermitcrab_teashop.lua#L18-L67)、[珍珠状态](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L4698-L4745) |
| `workable`、`lootdropper`、`burnable`、`propagator` | 主模拟普通 4 点锤工，完成调用配方返料并生成木质大坍塌特效。烧焦经通用回调变为 1 点锤工；着火与烧毁分别处理珍珠离店和外观 | [[reference/components/workable]]、[[reference/components/lootdropper]]、[[reference/components/burnable]]、[[reference/components/propagator]]。[锤拆](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L105-L113)、[挂载](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L389-L411)、[烧焦](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L293-L296)、[通用烧焦](../../../raw/current/scripts/standardcomponents.lua#L52-L70)、[返配方材料](../../../raw/current/scripts/components/lootdropper.lua#L236-L254) |
| `lightpostpartner`、灯和天气 helper | 两端按 `hermitcrab_lightpost` 标识对接灯柱。本体灯只在非昼且店内还有珍珠引用时亮；构造接入积雪与大型冰雹堆积辅助 | [[reference/components/lightpostpartner]]。[灯](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L121-L133)、[类型和积雪初始化](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L341-L368)、[天气辅助](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L433-L440) |
| 店铺 SG 与珍珠 SG、Brain | 店铺 SG 消费建造／锤击并同步前景。珍珠自己的 SG 执行到达、泡茶、抛茶与离开，Brain 选择可用茶店并寻路 | [店铺 SG](../../../raw/current/scripts/stategraphs/SGhermitcrab_teashop.lua#L1-L67)、[珍珠的装配](../../../raw/current/scripts/prefabs/hermitcrab.lua#L2036-L2040)、[珍珠的事件](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L542-L553)、[决策](../../../raw/current/scripts/brains/hermitcrabbrain.lua#L687-L718)。专门机制页待建 |
| `net_entity`、前景与资源 | 店铺把珍珠引用复制到客户端；变化时清旧高亮和点击转发，再把新珍珠的点击目标设为店。前景与本体共用 `anim/hermitcrab_teashop.zip`，分层绘制 | [声明](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L3-L13)、[复制](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L274-L291)、[接线](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L351-L384)、[前景](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L445-L485) |
| 住所与产物 | 搬迁管理器给当前住所和珍珠引用，店铺读取住所评分；八种常规茶与一种冬茶由茶品页登记，出茶调用在珍珠 SG | [[reference/components/hermitcrab_relocation_manager]]、[[reference/components/pearldecorationscore]]、[[reference/prefabs/hermitcrab-tea|寄居蟹茶]]。[找住所](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L354-L365)、[名单](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L8-L29)、[实际抛茶](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L4731-L4738) |

## 常见陷阱与限制

- 装饰区变化使完整店铺失去范围资格时，店先错峰生成 `hermitcrab_fx_med`，再于 12 帧后设 `abandoned`、移除 `playerprox`。保存时，废弃进行中也写废弃；读档恢复破损名和状态。区域监听来源见 [[reference/prefabs/hermitcrab-relocation-kit|隐士搬迁工具]] 的相关流程。[废弃](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L249-L272)、[存读](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L298-L326)、[区域监听](../../../raw/current/scripts/standardcomponents.lua#L1768-L1799)
- 存档只在店内珍珠仍带 `brewing` 时写待出产品 `tea_product`，读档直接从店铺抛出该物品，未再次检查活动是否开放。正常出茶帧先清 `brewing`，因此不会重复保存已出茶。扣料后尚未抛茶就切到离柜状态时，珍珠已不带 `brewing`，此后保存不会写 `tea_product`，读档也不会补发这笔订单。[存读](../../../raw/current/scripts/prefabs/hermitcrab_teashop.lua#L298-L326)、[标签与退场状态](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L4722-L4762)

## 验证记录

- 源码审阅：2026-11-21，Steam buildid 26474873。核对三项同厂注册及节庆皮肤、简中显示路径、建造与茶价门槛、到店、泡茶与远离／点燃打断、废弃／拆毁／存读及端分界。
- 未覆盖：特殊地形寻路、多人接单竞争、其他异常打断与引擎时序和实际画面。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/facility-settlements-index|聚落与巢穴设施]]。

- 2026-12-20 按 Steam buildid 27519578 核对。八款常规茶仍按装饰分换档。刷新时冬季盛宴另加固定价冬茶，抛茶前的读档补发按产品名执行。仅静态核对，未实机测试。
