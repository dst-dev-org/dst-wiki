---
title: "自动航行仪（boat_magnet）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "从自动航行仪套装部署至磁铁端搜索配对、船体接入、牵引和超距退出，说明安装在陆地、同船灯塔、烧毁与读档重连的边界。"
aliases: ["boat_magnet", "boat_magnet_kit", "boat_magnet_kit_placer", "自动航行仪", "自动航行仪套装", "船用磁铁", "自动牵引船", "船跟随"]
tags: [prefab, building, item, recipe, loot, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/boat_magnet.lua", "prefabutil.lua", "recipes.lua", "recipe.lua", "components/deployable.lua", "components/map.lua", "components/boatmagnet.lua", "components/boatmagnetbeacon.lua", "components/boatphysics.lua", "simutil.lua", "stategraphs/SGboatmagnet.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwilson_client.lua", "componentactions.lua", "actions.lua", "components/lootdropper.lua", "standardcomponents.lua", "prefabs/staff_common.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 自动航行仪（boat_magnet）

## 快速判断

- 自动航行仪是向船体 `boatphysics` 提供牵引方向和速度参数的部署设施，套装是库存物。[[reference/prefabs/boat-magnet-beacon|自动航行灯塔]] 是可携带的跟随目标端，磁铁与灯塔各自独立制作。[套装与设施](../../../raw/current/scripts/prefabs/boat_magnet.lua#L145-L147)、[两个配方](../../../raw/current/scripts/recipes.lua#L632-L633)、[船体接入](../../../raw/current/scripts/components/boatmagnet.lua#L84-L100)
- 首次配对先将灯塔丢到可见的场景中，再从磁铁端搜索距离严格小于 24 的最近合格未配对灯塔。灯塔开关控制牵引并保留配对，磁铁端的断开动作解除双方连接。合格陆地也可部署，缺少宿主船时组件没有可推动的船。[地图测试](../../../raw/current/scripts/components/map.lua#L316-L321)、[搜索／解除](../../../raw/current/scripts/components/boatmagnet.lua#L116-L173)、[可见与距离筛选](../../../raw/current/scripts/simutil.lua#L45-L62)、[[reference/prefabs/boat-magnet-beacon#关联机制导航|灯塔摆放与开关]]、[施力前置](../../../raw/current/scripts/components/boatmagnet.lua#L258-L273)、[TUNING](../../../raw/current/scripts/tuning.lua#L4309-L4317)
- 同船灯塔使船到目标的方向为零，停止牵引并保留配对。磁铁已装船且取得异处有效跟随目标时，磁铁船心到目标超过 48 才触发超距解绑。关灯时无牵引力，这条超距判断仍生效。[方向](../../../raw/current/scripts/components/boatmagnet.lua#L240-L256)、[牵引与解绑](../../../raw/current/scripts/components/boatmagnet.lua#L258-L334)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `boat_magnet` | 世界设施。共享构造加 `boatmagnet`、`structure` 标签、障碍物物理与朝向；pristine 之后主模拟装 `boatmagnet`、锤拆和燃烧等组件及 `SGboatmagnet` | 查看状态的 `ACTIVATED` 来自 `IsActivated()`，即已关联灯塔，跟是否当下施力分开。[构造](../../../raw/current/scripts/prefabs/boat_magnet.lua#L76-L142)、[激活定义](../../../raw/current/scripts/components/boatmagnet.lua#L102-L108) |
| `boat_magnet_kit` | `MakeDeployableKitItem` 造可漂浮的库存套装，`med`／缩放 0.77，带 `boat_accessory`，`LARGE_FUEL`，默认部署模式、间距 `MEDIUM`；参数未设置堆叠 | 简中“自动航行仪套装”，`TECH.SEAFARING_ONE`，木板×2＋石砖×2＋电子元件×1＋`trinket_6`×1。公共工厂成功生成设施后推 `onbuilt`、再移除套装。[注册](../../../raw/current/scripts/prefabs/boat_magnet.lua#L145-L147)、[工厂](../../../raw/current/scripts/prefabutil.lua#L67-L76)、[默认模式](../../../raw/current/scripts/components/deployable.lua#L31-L45)、[配方](../../../raw/current/scripts/recipes.lua#L632)、[中文名](../../../raw/current/scripts/languages/chinese_s.po#L342505-L342517) |
| `boat_magnet_kit_placer` | 绑 `boat_magnet` bank/build 的 `idle` 放置预览。`MakePlacer` 构造不联网、不存档 | 建成时由设施 `onbuilt` 播放声音并进入 `place`。[注册](../../../raw/current/scripts/prefabs/boat_magnet.lua#L145-L147)、[placer 工厂](../../../raw/current/scripts/prefabutil.lua#L1-L18)、[建成反馈](../../../raw/current/scripts/prefabs/boat_magnet.lua#L33-L36) |

## 安装、配对与牵引

1. 套装走 `DEPLOYMODE.DEFAULT`。地图层检查可走陆地或步行平台，按套装部署间距检查净空；有鼠标目标时还筛选目标标签。实际 `CanDeploy` 先检查部署者资格，骑乘时仅放行带 `complexprojectile` 的物品，持漂浮物时仅放行带 `boatbuilder` 标签的物品，磁铁套装没有这两个资格。普通 `DEPLOY` 动作将 `mouseover` 传为 `nil` 后重验。公共套装工厂仅在生成设施成功后才设置世界坐标、推 `onbuilt` 并移除套装。主模拟 `boatmagnet` 的零帧任务只接受带 `boat` 标签的平台，找到船后经 `SetBoat` 登记到 `boatphysics`，并监听船死亡或移除。陆地上的磁铁仍可搜索配对。[地面和平台](../../../raw/current/scripts/components/map.lua#L44-L72)、[地图净空](../../../raw/current/scripts/components/map.lua#L316-L321)、[部署者门禁](../../../raw/current/scripts/components/deployable.lua#L89-L117)、[动作重验](../../../raw/current/scripts/actions.lua#L1608-L1639)、[套装工厂](../../../raw/current/scripts/prefabutil.lua#L67-L74)、[安装任务](../../../raw/current/scripts/components/boatmagnet.lua#L46-L54)、[SetBoat](../../../raw/current/scripts/components/boatmagnet.lua#L84-L100)、[动作选择](../../../raw/current/scripts/componentactions.lua#L185-L193)
2. 场景动作排除 `fire` 和 `burnt`，未配对提供 `BOAT_MAGNET_ACTIVATE`，已配对提供 `BOAT_MAGNET_DEACTIVATE`，此处都没有 `right` 条件。激活动作打开 `search_pre`，转 `search_loop` 后在 `animover` 查一次。候选须可见、未死亡、非幽灵、带 `boatmagnetbeacon` 标签且有灯塔组件，其 `PairedMagnet()` 须为空。距离比较严格小于 24²；默认查询会先过滤已被占用的灯塔，再找距离最近者。成功会双向配对、灯塔自动开机、磁铁开更新并进 `success`，没有候选进 `fail`。[场景动作](../../../raw/current/scripts/componentactions.lua#L185-L193)、[执行](../../../raw/current/scripts/actions.lua#L5009-L5021)、[搜索演出](../../../raw/current/scripts/stategraphs/SGboatmagnet.lua#L106-L175)、[预筛谓词](../../../raw/current/scripts/components/boatmagnet.lua#L8-L12)、[查询](../../../raw/current/scripts/components/boatmagnet.lua#L116-L148)、[距离比较](../../../raw/current/scripts/simutil.lua#L45-L62)、[灯塔配对](../../../raw/current/scripts/components/boatmagnetbeacon.lua#L149-L162)
3. 磁铁跟随点取灯塔所在船，退到已拾起灯塔的父实体，再退到灯塔自身。磁铁船心到目标提供方向和距离；超过 `CalcMagnetForce` 的近距阈值且灯塔开启时，才给 `boatphysics` 提供力值 0.6。`boatphysics` 汇总后按时间步与船速上限更新速度，磁铁组件本身更新外观朝向和连接状态。牵引起始距离与追随速度阈值见 [[reference/components/boatmagnet#力的分工磁铁算参数boatphysics-施力|磁铁组件的力与速度]]。[跟随点](../../../raw/current/scripts/components/boatmagnet.lua#L175-L188)、[速度上限](../../../raw/current/scripts/components/boatmagnet.lua#L190-L238)、[力值](../../../raw/current/scripts/components/boatmagnet.lua#L258-L292)、[数值](../../../raw/current/scripts/tuning.lua#L4309-L4317)、[汇总](../../../raw/current/scripts/components/boatphysics.lua#L551-L563)、[推进](../../../raw/current/scripts/components/boatphysics.lua#L488-L504)
4. `OnUpdate` 要求磁铁已绑定船且仍有灯塔及其组件。同船分支先发 `boatmagnet_pull_stop` 并返回，保留配对；取得异处有效跟随目标后，磁铁船心到目标的距离超过 48 才触发超距解绑。按磁铁的断开动作或销毁一端也会解除；灯塔用开关暂停或恢复牵引时保留配对。磁铁回调与 SG 用事件更新 `pull_pre`／`pull_pst` 等表现，绑定与出力条件以组件为准。[判定顺序](../../../raw/current/scripts/components/boatmagnet.lua#L294-L334)、[距离起点](../../../raw/current/scripts/components/boatmagnet.lua#L240-L256)、[磁铁解绑](../../../raw/current/scripts/components/boatmagnet.lua#L150-L173)、[灯塔开关](../../../raw/current/scripts/components/boatmagnetbeacon.lua#L183-L209)、[表现回调](../../../raw/current/scripts/prefabs/boat_magnet.lua#L39-L61)、[SG 事件](../../../raw/current/scripts/stategraphs/SGboatmagnet.lua#L1-L13)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `inventoryitem`／`deployable`／`floater`／`inspectable`／`fuel` | 公共套装工厂负责库存形态、漂浮、部署和可燃燃料接入，小燃小传播及闹鬼抛起也由工厂配置 | 漂浮在 pristine 前设定，库存与燃料在主模拟接入 | [[reference/components/deployable]]；[工厂构造](../../../raw/current/scripts/prefabutil.lua#L79-L167)、[套装传参](../../../raw/current/scripts/prefabs/boat_magnet.lua#L145-L147) |
| `boatmagnet`／`boatphysics`／`boatmagnetbeacon` | 主模拟磁铁绑定船与灯塔，按灯塔当前所在船、携带者、灯塔自身的顺序解析跟随目标，实际推船由船体更新处理 | 初装配对由磁铁发起；存档恢复由灯塔端零帧重连 | [[reference/components/boatmagnet]]、[[reference/components/boatphysics]]、[[reference/prefabs/boat-magnet-beacon#关联机制导航|自动航行灯塔的重连与开关]]；[跟随目标](../../../raw/current/scripts/components/boatmagnet.lua#L175-L188)、[船上登记](../../../raw/current/scripts/components/boatmagnet.lua#L84-L100)、[重连](../../../raw/current/scripts/components/boatmagnetbeacon.lua#L11-L41) |
| `inspectable`／`lootdropper`／`workable`／`burnable`／`propagator`／`hauntable` | 世界设施按配对状态显示检查词；新设施锤拆工作量为 3；小型结构燃烧、蔓延和闹鬼工作；拆除有 `collapse_small` 表现 | 主模拟，燃尽执行结构烧毁、脱船和移除磁铁组件 | [[reference/components/workable]]、[[reference/components/burnable]]；[安装](../../../raw/current/scripts/prefabs/boat_magnet.lua#L110-L135)、[回收与烧毁](../../../raw/current/scripts/prefabs/boat_magnet.lua#L11-L31) |
| `SGboatmagnet` 与玩家动作 | 磁铁图处理配对和拉动表现，玩家图收到启动和断开动作后走 `doshortaction` | 设施 SG 安装在主模拟；玩家客户端有对应预测动作 | [安装](../../../raw/current/scripts/prefabs/boat_magnet.lua#L135-L140)、[服务端玩家图](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1487-L1491)、[客户端玩家图](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L746-L750)、[磁铁搜索图](../../../raw/current/scripts/stategraphs/SGboatmagnet.lua#L106-L175) |
| 资源：`boat_magnet`／`collapse_small` | kit 与设施使用同一 bank/build，建成播放 `monkeyisland/autopilot/magnet_place`，锤拆坍塌用木材表现 | 设施在烧毁状态使用 `burnt` 表现 | [资源声明和回调](../../../raw/current/scripts/prefabs/boat_magnet.lua#L1-L36)、[设施使用](../../../raw/current/scripts/prefabs/boat_magnet.lua#L90-L100) |

## 常见陷阱与限制

- **配对不等于出力**。`IsActivated()` 只查 `beacon` 引用。没绑定宿主船、灯塔关闭、同船或跟随距离过近时，即使配对，牵引仍没有力。装到陆地后的配对表现也不能当作船已登记的证据。[激活定义](../../../raw/current/scripts/components/boatmagnet.lua#L102-L114)、[力值门禁](../../../raw/current/scripts/components/boatmagnet.lua#L258-L292)、[同船停拉](../../../raw/current/scripts/components/boatmagnet.lua#L294-L313)
- **存档保存匹配键，重连重新筛候选**。磁铁组件保存当时自身 `GUID`，恢复到 `magnet_guid`（兼容旧 `prev_guid`）；灯塔存对端 GUID，自己的初始化任务在 48 范围内找带 `boatmagnet` 且无 `paired`、已加载匹配键的磁铁。找到后调用 `PairWithBeacon`，灯塔的 `PairWithMagnet` 会开灯，所以重连成功可覆盖先前的关灯值。找不到时清掉待配键。[磁铁存读](../../../raw/current/scripts/components/boatmagnet.lua#L56-L70)、[灯塔任务和门禁](../../../raw/current/scripts/components/boatmagnetbeacon.lua#L11-L61)、[灯塔存读](../../../raw/current/scripts/components/boatmagnetbeacon.lua#L67-L97)、[重连再开灯](../../../raw/current/scripts/components/boatmagnetbeacon.lua#L149-L162)
- **卸下方式决定后续状态和返料**。烧毁先走 `DefaultBurntStructureFn`，把锤拆剩余工作设为 1，再 `SetBoat(nil)`、移除磁铁组件并进入 `burnt`；组件卸除会取消待初始化任务并解绑。未烧毁时锤拆调用 `DropLoot()`，同名 `DeconstructRecipe` 使它返 `boards`、`cutstone`、`transistor`、`trinket_6` 各 1；烧毁残件按烧毁返料规则。拆解杖走同名返料表的独立路径，完好目标的材料数为 2、2、1、1。[磁铁回收／烧毁](../../../raw/current/scripts/prefabs/boat_magnet.lua#L11-L31)、[烧毁工作量](../../../raw/current/scripts/standardcomponents.lua#L52-L70)、[卸组件](../../../raw/current/scripts/components/boatmagnet.lua#L72-L100)、[返料表](../../../raw/current/scripts/recipes.lua#L1665)、[同名注册](../../../raw/current/scripts/recipe.lua#L174-L179)、[锤拆比例消费](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[默认返配方](../../../raw/current/scripts/components/lootdropper.lua#L236-L254)、[系数](../../../raw/current/scripts/tuning.lua#L155-L156)、[拆解杖](../../../raw/current/scripts/prefabs/staff_common.lua#L637-L673)

## 验证记录

- 源码审阅：2026-11-18，Steam buildid 26474873。核对三注册、简中名、配方、套装转设施、装船时点、场景动作、搜索过滤、配对与牵引、超距、读档匹配和回收。
- 未覆盖：不同海况下牵引轨迹、专服网络时序实测、多装置合力的几何实测、灯塔放在第三方容器等父实体组合、动画资源观感。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/boats-sailing-index|船体、航海设施与信号（暂行索引）]]；相关：[[reference/prefabs/boat|船体本体]]、[[reference/prefabs/boat-magnet-beacon|自动航行灯塔]]。
