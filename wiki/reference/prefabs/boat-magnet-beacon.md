---
title: "自动航行灯塔（boat_magnet_beacon）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "制作即物品，初配先放入场景，由磁铁搜索距离严格小于 24 的最近可见未配对候选。配对后依次跟随灯塔当前所在船、携带者或灯塔自身；同船停拉且保留配对，已装船磁铁对异处有效目标超过 48 才会超距解绑。信标开关保留配对，成功 GUID 重连会开灯。"
aliases: ["boat_magnet_beacon", "自动航行灯塔", "磁铁信标", "船用信标", "磁铁浮标"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/boat_magnet_beacon.lua", "components/boatmagnetbeacon.lua", "components/boatmagnet.lua", "prefabs/boat_magnet.lua", "stategraphs/SGboatmagnetbeacon.lua", "stategraphs/SGboatmagnet.lua", "components/boatphysics.lua", "componentactions.lua", "actions.lua", "tuning.lua", "recipes.lua", "prefabutil.lua", "languages/chinese_s.po", "simutil.lua", "components/inventoryitem.lua", "entityscript.lua", "components/lootdropper.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 自动航行灯塔（boat_magnet_beacon）

## 快速判断

- `prefabs/boat_magnet_beacon.lua` 单注册 `boat_magnet_beacon`。初配先把灯塔丢到可见的场景中，再从磁铁端找距离严格小于 24 的最近合格未配对灯塔。配对后依次以灯塔当前所在船、携带者或灯塔自身为跟随目标。同船停止牵引并保留配对。[注册](../../../raw/current/scripts/prefabs/boat_magnet_beacon.lua#L110)、[搜索](../../../raw/current/scripts/components/boatmagnet.lua#L116-L126)、[可见与距离筛选](../../../raw/current/scripts/simutil.lua#L45-L62)、[跟随目标](../../../raw/current/scripts/components/boatmagnet.lua#L175-L188)、[同船分支](../../../raw/current/scripts/components/boatmagnet.lua#L294-L313)
- 查牵引力与速度公式见 [[reference/components/boatmagnet]]、[[reference/components/boatphysics]]。配对另一端是独立的 [[reference/prefabs/boat-magnet#安装配对与牵引|自动航行仪]]，由套装部署。
- 初配和 GUID 成功重连都会经 `PairWithMagnet` 开灯并换图 `boat_magnet_beacon_on`。右键信标关灯只停牵引，磁铁端 `BOAT_MAGNET_DEACTIVATE` 才执行手动解绑；解绑会自动关灯。磁铁已装船且有异处有效目标时，磁铁船心到目标超过 48 才触发超距解绑。[重连](../../../raw/current/scripts/components/boatmagnetbeacon.lua#L19-L38)、[配对与解绑](../../../raw/current/scripts/components/boatmagnetbeacon.lua#L149-L177)、[动作处理](../../../raw/current/scripts/actions.lua#L5016-L5044)、[超距门禁](../../../raw/current/scripts/components/boatmagnet.lua#L294-L325)
- 修改边界：无 deployable／placer——制作所得即物品形态，放置＝丢落（甲板／水面皆可）；全部玩法逻辑在主模拟，`SGboatmagnetbeacon` 也只在主模拟装载（工厂在客户端分支返回后才 `SetStateGraph`），客户端没有该 SG，动画表现由网络同步的 AnimState 播放呈现；`GetBoat` 只认带 `boat` 标签的平台。[工厂](../../../raw/current/scripts/prefabs/boat_magnet_beacon.lua#L53-L108)、[GetBoat](../../../raw/current/scripts/components/boatmagnetbeacon.lua#L116-L121)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `boat_magnet_beacon` | `fn`：Transform/AnimState/SoundEmitter/Network → `MakeInventoryPhysics`（可拾取）＋漂浮（默认小号）＋`boatmagnetbeacon`/`structure` 标签 → `SetPristine` → 主模拟：inspectable（getstatus 按配对态报 ACTIVATED/GENERIC）＋inventoryitem＋boatmagnetbeacon＋lootdropper＋workable(HAMMER×3)＋MakeSmallBurnable＋hauntable＋`SGboatmagnetbeacon`（客户端分支返回后才装载，仅主模拟持有） | 物品＋结构双形态一体：无 placer（配方直接给物品），`structure` 标签不构成部署门禁；配方 `cutstone`×2＋`transistor`×1＋`trinket_6`×1（`TECH.SEAFARING_ONE`）。[fn](../../../raw/current/scripts/prefabs/boat_magnet_beacon.lua#L53-L108)、[配方](../../../raw/current/scripts/recipes.lua#L633)、[getstatus](../../../raw/current/scripts/prefabs/boat_magnet_beacon.lua#L44-L51) |

名称经简中 po 核验：自动航行灯塔（`STRINGS.NAMES.BOAT_MAGNET_BEACON`），[po#L342510-L342512](../../../raw/current/scripts/languages/chinese_s.po#L342510-L342512)。检视文案按配对态区分（ACTIVATED"磁力！"／GENERIC），[po#L9830-L9839](../../../raw/current/scripts/languages/chinese_s.po#L9830-L9839)。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：boatmagnetbeacon | 构造即 `DoTaskInTime(0)` 读取当前平台并按存档 `magnet_guid` 搜索匹配的磁铁；`onpickup`/`ondropped` 事件更新 `ispickedup` 与船体记录 | 主模拟；重连匹配磁铁组件加载的 GUID，成功时经 `PairWithBeacon` → `PairWithMagnet` 自动开灯，即使 `OnLoad` 恢复了关灯标志 | [[reference/components/boatmagnetbeacon]]；[SetupBoatTask](../../../raw/current/scripts/components/boatmagnetbeacon.lua#L11-L41)、[灯塔读档](../../../raw/current/scripts/components/boatmagnetbeacon.lua#L76-L89)、[磁铁侧 GUID](../../../raw/current/scripts/components/boatmagnet.lua#L56-L70)、[配对开灯](../../../raw/current/scripts/components/boatmagnetbeacon.lua#L149-L162) |
| 配对协议 | 磁铁未配对且未着火、未烧毁时提供 `BOAT_MAGNET_ACTIVATE`，场景候选无 `right` 限制。SGboatmagnet 从 `search_pre` 进 `search_loop` 后查距离严格小于 24 的候选，筛选可见、未死亡、非幽灵、带 `boatmagnetbeacon` 标签且有灯塔组件的未配对实体，取最近者；成功时双向配对并开灯 | 初配先把灯塔丢到可见场景，例如甲板或水面。拾入普通库存时实体移出场景并隐藏，搜索要求可见；配对后仍可拾取携带 | [动作候选](../../../raw/current/scripts/componentactions.lua#L185-L193)、[搜索态](../../../raw/current/scripts/stategraphs/SGboatmagnet.lua#L127-L155)、[搜索与双向配对](../../../raw/current/scripts/components/boatmagnet.lua#L116-L148)、[候选比较](../../../raw/current/scripts/simutil.lua#L45-L62)、[入库存](../../../raw/current/scripts/components/inventoryitem.lua#L348-L354)、[移出场景](../../../raw/current/scripts/entityscript.lua#L348-L352) |
| 开关 | 右键已配对信标走 `BOAT_MAGNET_BEACON_TURN_ON/OFF`，切 `turnedoff`、换图、发开关事件并播 SG 过渡。场景候选额外排除 `burnt` 信标，物品栏候选检查 `paired` | 信标关灯停推并保留配对；磁铁端 `BOAT_MAGNET_DEACTIVATE` 执行手动解绑 | [场景与磁铁候选](../../../raw/current/scripts/componentactions.lua#L185-L203)、[物品栏候选](../../../raw/current/scripts/componentactions.lua#L2582-L2590)、[动作定义](../../../raw/current/scripts/actions.lua#L589-L592)、[动作处理](../../../raw/current/scripts/actions.lua#L5016-L5044)、[开关](../../../raw/current/scripts/components/boatmagnetbeacon.lua#L183-L209) |
| SG／Brain：SGboatmagnetbeacon | idle（受击播 hit_inactive/active 变体）→ place（经 `onbuilt` 事件进入，原版制造不触发，见陷阱）→ activate/deactivate（开关过渡）→ active 循环 | SG 仅主模拟装载（工厂客户端分支返回后才 `SetStateGraph`）；客户端无该 SG，只经同步的 AnimState 呈现动画；`onturnon` 事件也会驱入 activate | [状态表](../../../raw/current/scripts/stategraphs/SGboatmagnetbeacon.lua#L13-L144)、[装载时机](../../../raw/current/scripts/prefabs/boat_magnet_beacon.lua#L100-L102) |
| 跟随与牵引（磁铁端消费） | 磁铁船的受力目标依次取灯塔当前所在船、被拾起时的携带者、灯塔自身。同船发 `boatmagnet_pull_stop` 并保留配对；已装船磁铁取得异处有效目标后，磁铁船心到目标超过 48 才触发超距解绑。牵引力与速度分界见 [[reference/components/boatmagnet#力的分工磁铁算参数boatphysics-施力|磁铁的力与速度]] | 关灯时无牵引力，仍可检查超距；已进入异处分支却取不到跟随目标时另行解绑 | [GetBoat](../../../raw/current/scripts/components/boatmagnetbeacon.lua#L116-L121)、[GetFollowTarget](../../../raw/current/scripts/components/boatmagnet.lua#L175-L188)、[距离](../../../raw/current/scripts/components/boatmagnet.lua#L240-L256)、[出力](../../../raw/current/scripts/components/boatmagnet.lua#L258-L292)、[OnUpdate](../../../raw/current/scripts/components/boatmagnet.lua#L294-L334) |
| 关联 Prefab：`boat_magnet`（＋`boat_magnet_kit`/placer） | 配对另一端：`MakeDeployableKitItem` 套装（漂浮 med 0.77、`boat_accessory` 标签、`fuel` LARGE_FUEL 180、间距 MEDIUM、默认部署模式）部署 `boat_magnet` 并推 `onbuilt`；烧毁走 `DefaultBurntStructureFn` 并拆组件 | 磁铁和信标各是独立 prefab | [[reference/prefabs/boat-magnet#安装配对与牵引|自动航行仪]]；[套装工厂](../../../raw/current/scripts/prefabutil.lua#L67-L130)、[boat_magnet 注册](../../../raw/current/scripts/prefabs/boat_magnet.lua#L145-L147) |
| 锤拆与烧毁 | HAMMER×3 → `on_hammered` → `DropLoot`、木质 `collapse_small`、移除。完好灯塔锤拆按同名制作配方各取 0.5 后向上取整，返 `cutstone`、`transistor`、`trinket_6` 各 1。烧毁 `MakeSmallBurnable(inst)` 无 structure 标志，走 `DefaultBurntFn`（陆地成灰、海面直接消失），burnt 存档恢复 | 完好灯塔用拆解杖按配方全量回收，返 `cutstone`×2、`transistor`×1、`trinket_6`×1 | [锤拆](../../../raw/current/scripts/prefabs/boat_magnet_beacon.lua#L17-L25)、[工作量](../../../raw/current/scripts/prefabs/boat_magnet_beacon.lua#L83-L92)、[DropLoot](../../../raw/current/scripts/components/lootdropper.lua#L415-L416)、[默认读配方](../../../raw/current/scripts/components/lootdropper.lua#L236-L254)、[取整](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[系数](../../../raw/current/scripts/tuning.lua#L155-L156)、[配方](../../../raw/current/scripts/recipes.lua#L633)、[小燃默认](../../../raw/current/scripts/standardcomponents.lua#L166-L176)、[杖按配方](../../../raw/current/scripts/prefabs/staff_common.lua#L630-L663) |

## 典型接入

### 监听信标的开关事件

- 前提与选择：服务端 `modmain.lua`。`TurnOnBeacon`/`TurnOffBeacon` 被调用时向信标本体推 `onturnon`/`onturnoff`，配对与解绑也会调用这些方法。配对引用可经组件 `PairedMagnet()` 取回。
- 生效与撤销：`AddPrefabPostInit` 在工厂后执行，服务端监听即生效；组件方法调用时才会推事件，无需自行维护配对状态。
- 原版依据：[事件推送](../../../raw/current/scripts/components/boatmagnetbeacon.lua#L183-L209)、[PairedMagnet](../../../raw/current/scripts/components/boatmagnetbeacon.lua#L145-L147)。

```lua
-- modmain.lua：信标开机时向配对磁铁广播事件（服务端）
AddPrefabPostInit("boat_magnet_beacon", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    inst:ListenForEvent("onturnon", function(inst_)
        local beacon = inst_.components.boatmagnetbeacon
        local magnet = beacon ~= nil and beacon:PairedMagnet() or nil
        if magnet ~= nil then
            magnet:PushEvent("mybeacon_activated")
        end
    end)
end)
```

- 调整与验证：手动开灯、初配和 GUID 成功重连都会在灯塔上触发 `onturnon`。读档可先恢复 `turnedoff` 再因重连而开灯；需要区分手动开灯时，从 `BOAT_MAGNET_BEACON_TURN_ON` 动作入口识别来源。[手动开灯](../../../raw/current/scripts/actions.lua#L5023-L5033)、[重连入口](../../../raw/current/scripts/components/boatmagnetbeacon.lua#L19-L38)、[读档及配对开灯](../../../raw/current/scripts/components/boatmagnetbeacon.lua#L76-L89)、[配对开灯](../../../raw/current/scripts/components/boatmagnetbeacon.lua#L149-L162)

## 常见陷阱与限制

- **误区：信标是需要部署的建筑**：无 deployable／placer，制作直接进物品栏；"放置"就是把物品丢在甲板／水面（落水漂浮不沉，`sinks` 默认 false），随时可拾回；`structure` 标签只让它能被锤拆，不构成部署门禁。[工厂](../../../raw/current/scripts/prefabs/boat_magnet_beacon.lua#L53-L108)、[sinks 默认](../../../raw/current/scripts/components/inventoryitem.lua#L75)
- **锤拆默认读取制作配方**。`lootdropper.droprecipeloot` 默认为真，即使未设置固定掉落，完好灯塔锤拆仍返 `cutstone`、`transistor`、`trinket_6` 各 1。拆解杖另按全量回收，返 `cutstone`×2、`transistor`×1、`trinket_6`×1。[默认开关](../../../raw/current/scripts/components/lootdropper.lua#L10-L14)、[生成配方掉落](../../../raw/current/scripts/components/lootdropper.lua#L236-L254)、[配方](../../../raw/current/scripts/recipes.lua#L633)、[杖回收](../../../raw/current/scripts/prefabs/staff_common.lua#L630-L663)
- **初配只搜索可见且未配对的信标**。把灯塔从普通库存丢入场景再激活磁铁。手动解绑走磁铁端断开动作，移除或死亡一端也会解除；超距解绑要求磁铁已装船，且磁铁船心到异处有效目标超过 48。[候选谓词](../../../raw/current/scripts/components/boatmagnet.lua#L8-L12)、[可见性](../../../raw/current/scripts/simutil.lua#L45-L62)、[解除](../../../raw/current/scripts/components/boatmagnetbeacon.lua#L164-L177)、[超距门禁](../../../raw/current/scripts/components/boatmagnet.lua#L294-L325)
- **所在船优先于携带者**。配对后，拿着灯塔登上另一艘船时跟那艘船，已拾起且携带者未处于船上时才跟携带者，灯塔无携带者也无船时跟灯塔自身。灯塔与磁铁同船时停止牵引并保留配对。[GetBoat](../../../raw/current/scripts/components/boatmagnetbeacon.lua#L116-L121)、[GetFollowTarget](../../../raw/current/scripts/components/boatmagnet.lua#L175-L188)、[同船分支](../../../raw/current/scripts/components/boatmagnet.lua#L304-L313)
- **边界：place 状态无原版触发入口**：place 的入口是 `onbuilt` 事件（监听回调播放置放音效并驱入 place），但 builder 对**有 inventoryitem 的制造产物**走 `prod:OnBuilt`（逐组件调 `OnBuilt`＋`OnBuiltFn`，不推 `onbuilt` 事件），只有制造**非物品结构**才推 `onbuilt`；本件配方产物即物品形态（inventoryitem 常驻），故原版制造不会触发 place。该状态保留为事件入口（监听仍在），原版无自然入口，不要依赖其表现。[onbuilt 监听与 place 入口](../../../raw/current/scripts/prefabs/boat_magnet_beacon.lua#L27-L30)、[物品分支](../../../raw/current/scripts/components/builder.lua#L753-L791)、[结构分支](../../../raw/current/scripts/components/builder.lua#L821-L825)、[place 态](../../../raw/current/scripts/stategraphs/SGboatmagnetbeacon.lua#L34-L46)

## 验证记录

- 源码审阅：2026-11-18，Steam buildid 26474873。逐行核对 `prefabs/boat_magnet_beacon.lua` 全文与 `components/boatmagnetbeacon.lua` 全文（绑定／重连／配对／开关／存读）；核配对另一端 `components/boatmagnet.lua` 全文（搜索、跟随目标解析、力与上限、断开条件）与 `prefabs/boat_magnet.lua`（注册与套装）、SGboatmagnet/SGboatmagnetbeacon 状态表、boatphysics 磁铁力汇总、componentactions 两处动作入口、actions 定义、tuning 配对半径／距离／力值、prefabutil 套装工厂、recipes 与 po 名称键，另核初配的可见性过滤、入库存移出场景、完好灯塔的锤拆取整与拆解杖返料。
- 未覆盖：`SGboatmagnet` 牵引动画的逐帧表现、磁铁端 SG 与 `boatmagnet_pull_start/stop` 事件的完整动画衔接、信标被第三方容器持有（非随身）时的跟随归属（`GetParent` 分支按代码记录）、皮肤与图鉴条目。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/boats-sailing-index|船体、航海设施与信号（暂行索引）]]；相关：[[reference/components/boatmagnet|boatmagnet 组件]]、[[reference/components/boatmagnetbeacon|boatmagnetbeacon 组件]]、[[reference/components/boatphysics|boatphysics 组件]]。
