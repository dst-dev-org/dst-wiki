---
title: 玩家给火坑添燃料（ADDFUEL）
created: 2026-12-04
updated: "2026-12-20"
type: mechanism
summary: 从鼠标拿起干木头、左键点火坑，追到远端预测、主模拟重选候选，以及短动作第 6 帧的扣料和燃料结算。
aliases: [ADDFUEL, ADDWETFUEL, 玩家给火坑添燃料, 添柴动画播了却不扣木头, 添加燃料动作预测]
tags: [mechanism, actions, state-machine, server-client, energy]
dst_build: "steam-buildid:27519578"
sources: [widgets/invslot.lua, components/inventory.lua, prefabs/log.lua, prefabs/firepit.lua, constants.lua, components/fuel.lua, components/fueled.lua, componentactions.lua, components/playeractionpicker.lua, bufferedaction.lua, components/playercontroller.lua, prefabs/player_common.lua, components/locomotor.lua, networkclientrpc.lua, stategraphs/SGwilson_client.lua, stategraphs/SGwilson.lua, entityscript.lua, actions.lua, components/stackable.lua, tuning.lua, "components/inventory_replica.lua", "prefabs/inventory_classified.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 玩家给火坑添燃料（ADDFUEL）

## 快速判断

- **原版操作。** 在普通生存世界，用存活、步行、空闲且动作未受阻的玩家，从自己的物品栏拿起一叠干木头（`log`），将鼠标移到可见的地面火坑（`firepit`）上，出现添料提示时单击左键。选取器使用鼠标上的活动物品，动作中的 `doer` 是玩家、`target` 是火坑、`invobject` 是这叠木头。[活动物品与目标](../../../../raw/current/scripts/components/playeractionpicker.lua#L409-L437) [动作字段](../../../../raw/current/scripts/bufferedaction.lua#L2-L9)
- **接入原版添料。** 若要复用木头对火坑的路径，给新物品的 [[reference/components/fuel|fuel]] 沿用 `FUELTYPE.BURNABLE` 并配置燃料值，让新宿主的 [[reference/components/fueled|fueled]] 接受该类型。客户端用类型标签选动作，主模拟再检查组件及宿主的附加条件。从原版 `ADDFUEL` 复用这条路径时，可以直接沿用普通玩家已有的短动作。[木头的配置](../../../../raw/current/scripts/prefabs/log.lua#L27-L39) [火坑的配置](../../../../raw/current/scripts/prefabs/firepit.lua#L213-L222) [收料检查](../../../../raw/current/scripts/components/fueled.lua#L197-L212)
- **扣料时机。** 开启移动预测的远端玩家进入短动作时，先播拾取动画，再尝试发送带动作编号的左键请求。控制器须持有 `classified` 且其 `iscontrollerenabled:value()` 为真，才调用发送回调。发送检查未通过时，动画照播，这次预演不会发出带编号请求。主模拟进入自己的短动作后，到状态时间轴的 `6 * FRAMES` 才尝试执行。执行成功会消耗一件，火坑实际增加量受上限约束。[预测入场](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L3168-L3182) [发送检查](../../../../raw/current/scripts/components/playercontroller.lua#L5819-L5836) [主模拟时间轴](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L8044-L8060) [资源提交](../../../../raw/current/scripts/components/fueled.lua#L209-L228)

## 关键流程

### 从物品栏到左键候选

1. 鼠标上无活动物品时，普通点击自己物品栏里未锁定的木头格，不按检视、交易或拆堆修饰键。动作阻断会挡下强制检视，普通点击仍可走 `Click`，尝试 `TakeActiveItemFromAllOfSlot`。远端库存代理未忙、活动位空且格内有物时先预演换格，再发仅带格号的取物请求。主模拟从自己的物品栏整叠取出前还要求 `inventory.isvisible` 为真，其余条件满足才把木头设为活动物品。再点世界中的火坑时，左键选择的是 `GetUseItemActions(target, useitem)`，由**物品**收集 `USEITEM`。[格子点击](../../../../raw/current/scripts/widgets/invslot.lua#L16-L39) [整叠取出](../../../../raw/current/scripts/widgets/invslot.lua#L161-L173) [本端分派](../../../../raw/current/scripts/components/inventory_replica.lua#L450-L456) [远端预演](../../../../raw/current/scripts/prefabs/inventory_classified.lua#L826-L836) [主模拟收包](../../../../raw/current/scripts/networkclientrpc.lua#L653-L670) [库存切换](../../../../raw/current/scripts/components/inventory.lua#L2201-L2213) [左键分流](../../../../raw/current/scripts/components/playeractionpicker.lua#L431-L442) [收集入口](../../../../raw/current/scripts/components/playeractionpicker.lua#L215-L220)
2. 木头的 `fuel` 默认类型为 `BURNABLE`，产生 `BURNABLE_fuel`；火坑的 `fueled` 默认同型，开启 `accepting` 后产生 `BURNABLE_fueled`。`USEITEM.fuel` 用 `pairs(FUELTYPE)` 遍历枚举，遇到物品具有的首个 `*_fuel` 标签时检查目标对应的 `*_fueled`，随后结束，无论目标标签是否匹配。物品有多个枚举内的燃料标签时，首个命中取决于 `pairs` 的遍历顺序，声明顺序不保证优先级。木头命中 `BURNABLE` 且火坑标签匹配，按物品 `GetIsWet()` 插入干料 `ADDFUEL` 或湿料 `ADDWETFUEL`。表外自定义标签不会进入这项遍历；`USAGE` 宿主由缝补条件维护 `needssewing`，开启 `accepting` 不会自动加 `USAGE_fueled`。骑乘时它只接受属于骑手的库存目标，地面火坑过不了这道门。暴食模式中另有已打开炖锅对特定食材的提前返回。[燃料类型枚举](../../../../raw/current/scripts/constants.lua#L1994-L2006) [物品标签](../../../../raw/current/scripts/components/fuel.lua#L1-L18) [宿主默认值](../../../../raw/current/scripts/components/fueled.lua#L92-L102) [缝补类型条件](../../../../raw/current/scripts/components/fueled.lua#L9-L16) [接收开关的标签](../../../../raw/current/scripts/components/fueled.lua#L45-L55) [骑乘与炖锅门禁](../../../../raw/current/scripts/componentactions.lua#L1310-L1319) [遍历与提前返回](../../../../raw/current/scripts/componentactions.lua#L1320-L1327)
3. 候选按优先级降序并经过动作过滤，对实体目标包装为 `BufferedAction(玩家, 火坑, 动作, 木头, …)`。燃料收集器本身不读 `right`；默认选择器取左右各自首项，若动作和用物相同则清掉右键项。控制器缓存结果，普通左键按下取 `GetLeftMouseAction()`。全动作阻断时，干湿两种添料候选都会被过滤。若无其他候选，控制器再用当前过滤器检查兜底的 `WALKTO`，拒绝时会在按下通知前返回。已有添料动作不走这次检查。若自定义物品兼有其他用途，先看实际选中的首项。[阻断函数](../../../../raw/current/scripts/components/playeractionpicker.lua#L11-L13) [过滤器选择](../../../../raw/current/scripts/components/playeractionpicker.lua#L61-L78) [排序、过滤与包装](../../../../raw/current/scripts/components/playeractionpicker.lua#L151-L174) [两键去重](../../../../raw/current/scripts/components/playeractionpicker.lua#L658-L675) [缓存候选](../../../../raw/current/scripts/components/playercontroller.lua#L2842) [左键取动作](../../../../raw/current/scripts/components/playercontroller.lua#L4843-L4854)

### 房主、远端预测与主模拟重选

| 从哪端点击 | 谁先处理这个动作 |
|---|---|
| 房主本地玩家 | 左键走主模拟分支，`DoAction` 把本端候选交给 `locomotor:PushAction`，使用 `SGwilson`。这一条点击没有远端请求往返。[左键分端](../../../../raw/current/scripts/components/playercontroller.lua#L4902-L4905) [控制器派发](../../../../raw/current/scripts/components/playercontroller.lua#L4692-L4706) [玩家挂图](../../../../raw/current/scripts/prefabs/player_common.lua#L2879-L2886) |
| 远端本地玩家开启移动预测 | 非主模拟的存活玩家按设置挂 `locomotor` 和 `SGwilson_client`。若本端还未登记主键按下（`remote_controls[CONTROL_PRIMARY] == nil`），先登记并发无参 `RPC.LeftClick`。收到无参通知时，主模拟的控制器通过 `IsEnabled()` 检查且无本地输入处理器时，先清掉战斗目标，把 `remote_controls[CONTROL_PRIMARY]` 置为 `0`，并在重选候选前返回。点击时，控制器在 `DoAction` 前按 `act.action ~= ACTIONS.WALKTO` 和 `CanLocomote()` 两个条件装配 `preview_cb`。添料动作通过本端检查后交给 `PreviewAction` 接近火坑，抵达时由实体尝试进入客户端预测状态。带编号请求由回调发送，调用条件见下文「预测端入场」。[预测开关与挂图](../../../../raw/current/scripts/prefabs/player_common.lua#L877-L908) [玩家设置](../../../../raw/current/scripts/prefabs/player_common.lua#L1019-L1027) [无参通知与回调装配](../../../../raw/current/scripts/components/playercontroller.lua#L4929-L4944) [无参通知转交](../../../../raw/current/scripts/networkclientrpc.lua#L95-L99) [主模拟处理无参通知](../../../../raw/current/scripts/components/playercontroller.lua#L4959-L4968) [派发预演](../../../../raw/current/scripts/components/playercontroller.lua#L4705-L4707) [走向目标](../../../../raw/current/scripts/components/locomotor.lua#L967-L979) [抵达分端](../../../../raw/current/scripts/components/locomotor.lua#L1623-L1638) |
| 远端本地玩家关闭移动预测 | 关闭已有预测会清理状态图和本地 `locomotor`。无本地移动器的左键路径装 `non_preview_cb`；原版添料动作没有 `pre_action_cb`，故 `DoAction` 开头就发带编号的请求，不经过本地短动作。[清理预测](../../../../raw/current/scripts/prefabs/player_common.lua#L921-L930) [动作定义](../../../../raw/current/scripts/actions.lua#L379-L380) [预回调字段](../../../../raw/current/scripts/actions.lua#L338) [请求内容](../../../../raw/current/scripts/components/playercontroller.lua#L4922-L4927) [即时发送](../../../../raw/current/scripts/components/playercontroller.lua#L4605-L4615) |

**远端请求传什么。** 左键请求带动作编号、点击坐标、鼠标目标等，不传木头实体或燃料量。RPC 对带参数请求检查类型、换算平台坐标，并检查玩家到换算后点击点的水平距离平方是否 ≤ 4096（距离 64）。通过这道门后才将请求交给控制器；玩家何时走到火坑的动作距离，另由移动器判断。主模拟在控制器启用且无本地输入处理器时，用自己的活动物品、请求坐标和目标重新取鼠标候选。按动作 `code` 与 `mod_name` 匹配可接受项后才 `DoAction`。例如请求干料而服务器重选为湿料，两者不匹配时不会启动该干料动作。[发送参数](../../../../raw/current/scripts/components/playercontroller.lua#L4934-L4939) [RPC 入参与坐标门禁](../../../../raw/current/scripts/networkclientrpc.lua#L76-L107) [点击点的距离检查](../../../../raw/current/scripts/networkclientrpc.lua#L43-L45) [服务端重新选取](../../../../raw/current/scripts/components/playercontroller.lua#L4959-L4983) [匹配及派发](../../../../raw/current/scripts/components/playercontroller.lua#L4998-L5025)

### 两端的短动作各做什么

- **预测端入场。** 两个添料动作都映射到客户端 `doshortaction`。普通角色停止移动、播放 `pickup` 并排入 `pickup_lag`，入场立即调用 `PerformPreviewBufferedAction()`。有 `playercontroller` 时，实体把尚未标为 `ispreviewing` 的缓冲交给控制器。`RemoteBufferedAction` 要求控制器持有 `classified` 且其 `iscontrollerenabled:value()` 为真，才向玩家派 `pre_remotebufferedaction`，直接传缓冲动作对象。随后按需补报预测位置，最后调用 `preview_cb` 发送带编号请求。发送检查未通过时，本端仍把缓冲标为 `ispreviewing`。该标记会阻止这份缓冲再次经 `PerformPreviewBufferedAction()` 尝试发送。之后按服务器状态匹配及预测摊平结果、缓冲动作消失或超时退出；超时分支清本地缓冲。到这里仍没有调用 `ADDFUEL.fn`。[客户端处理器](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L362-L363) [预测入场与退出](../../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L3168-L3200) [预演转交与标记](../../../../raw/current/scripts/entityscript.lua#L1633-L1639) [发送检查和回调](../../../../raw/current/scripts/components/playercontroller.lua#L5819-L5836)
- **主模拟接近火坑。** 移动器先 `TestForStart`，地面火坑走 `GoToEntity`。原版添料动作没有单独设置距离，基础到达阈值取 `ARRIVE_STEP` 加火坑与玩家的物理半径；更新时还会考虑本次步长。玩家到目标的水平距离平方落入阈值、缓冲仍有效时，抵达分支才把动作交给实体。[移动器起始检查](../../../../raw/current/scripts/components/locomotor.lua#L1014-L1023) [地面目标](../../../../raw/current/scripts/components/locomotor.lua#L1068-L1080) [动作配置](../../../../raw/current/scripts/actions.lua#L379-L380) [到达距离取值](../../../../raw/current/scripts/components/locomotor.lua#L1113-L1137) [逐次比较](../../../../raw/current/scripts/components/locomotor.lua#L1586-L1596) [抵达提交](../../../../raw/current/scripts/components/locomotor.lua#L1623-L1638)
- **主模拟进入短动作。** 实体通过起始检查后调用 `StartAction`。若它返回假值，实体也会发 `performaction`，随即 `Fail()` 并清缓冲，未进入短动作的执行帧。原版干湿添料的处理器均指定 `doshortaction`；成功入场时记下动作，普通角色播 `pickup` 接 `pickup_pst`。状态时间轴第 6 帧解除 `busy` 并调用 `PerformBufferedAction()`。此时尚有缓冲动作才发 `performaction` 并调用 `BufferedAction:Do()`，再次检查目标、用物有效性及原本持有的物品是否仍由玩家持有，通过后才调 `action.fn`。[起始检查及处理器拒绝](../../../../raw/current/scripts/entityscript.lua#L1657-L1683) [主模拟处理器](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L1046-L1047) [短动作时间轴](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L8031-L8060) [执行事件与结果](../../../../raw/current/scripts/entityscript.lua#L1687-L1715) [最终有效性检查](../../../../raw/current/scripts/bufferedaction.lua#L22-L46)
- **提前离开。** 若这次状态在第 6 帧前退出，它尚未从该帧提交添料。主图退出时仅在缓冲仍为入场记下的动作，且没有控制器或 `lastheldaction` 与它不同时清掉缓冲。路上目标或缓冲动作失效也可先被移动器清掉。[路上失效](../../../../raw/current/scripts/components/locomotor.lua#L1571-L1580) [退出条件](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L8064-L8074)

### 一根木头何时被消耗，火坑增加多少

1. **先从库存取一件。** 玩家分支先 `inventory:RemoveItem(act.invobject)`。堆叠超过一件就拆下一件，原堆减一；活动物品只有一件时清空活动位并取出原实体。然后才调用火坑的 `TakeFuelItem(fuel, act.doer)`。[动作顺序](../../../../raw/current/scripts/actions.lua#L2189-L2195) [拆堆或清活动位](../../../../raw/current/scripts/components/inventory.lua#L1395-L1421) [默认拆一件](../../../../raw/current/scripts/components/stackable.lua#L109-L116)
2. **接收后先改火坑，再销毁取出的木头。** `fueled` 检查 `accepting`、实际燃料类型与可选 `cantakefuelitemfn`。未改原版参数、干木头、玩家及宿主无额外倍率时，一根提供 `MED_FUEL × FIREPIT_BONUS_MULT = 45 × 2 = 90`。例如结算前 `currentfuel = 200`，本次写到 290；若为 350 则只写到上限 360。随后在燃料上调用 `Taken(火坑)`，由燃料发 `fueltaken` 并调用自己的可选 `ontaken`。宿主的可选 `ontakefuelitemfn` 在 `item:Remove()` 前收到该件木头；另一个可选回调 `ontakefuelfn` 在移除后收到添料量。普通火坑只配置后者来播放添料声，最后由 `fueled` 在火坑上发 `takefuel`。这个事件的 `fuelvalue` 是夹上限前的量；槽已满时仍可接受并消耗一根。[配置基数](../../../../raw/current/scripts/tuning.lua#L19-L29) [木头基础量](../../../../raw/current/scripts/tuning.lua#L1685) [火坑上限和倍率](../../../../raw/current/scripts/tuning.lua#L1707-L1710) [接收类型](../../../../raw/current/scripts/components/fueled.lua#L169-L174) [结算与事件次序](../../../../raw/current/scripts/components/fueled.lua#L197-L228) [数值夹限](../../../../raw/current/scripts/components/fueled.lua#L305-L322) [火坑添料回调](../../../../raw/current/scripts/prefabs/firepit.lua#L217-L221) [添料声](../../../../raw/current/scripts/prefabs/firepit.lua#L37-L38) [燃料取用事件](../../../../raw/current/scripts/components/fuel.lua#L31-L35)
3. **接收失败时看退回位置。** 如果已取出木头，但目标缺少 `fueled` 或 `TakeFuelItem` 返回假值，动作先尝试把拆出的一件放回仍是活动物品且未满的原堆；否则或尚有余料时走 `GiveItem`。这条失败路径可能改变物品所在位置，库存无法容纳时还要看活动位、剩余物处理或掉落分支。若在 `BufferedAction:Do()` 的有效性检查就失败，则根本没运行取料步骤。[退料条件](../../../../raw/current/scripts/actions.lua#L2193-L2207) [库存容纳失败的分流](../../../../raw/current/scripts/components/inventory.lua#L1175-L1210) [执行前失效](../../../../raw/current/scripts/bufferedaction.lua#L22-L26)

## 典型接入

**排查“显示添料，播了动画，火坑数值没涨”。** 先记下未满火坑的 `currentfuel` 与鼠标上干木头的堆数，然后单击一次。先在主模拟核对物品栏可见性和实际活动物品，再到远端查左键候选的 `action.id`、`target` 和 `invobject`，并确认实际发出了带编号的 `RPC.LeftClick`。开预测时，若带编号的请求没发出，依次查 `preview_cb` 是否装配、客户端是否进入短动作、`RemoteBufferedAction` 的发送检查是否通过。确认请求已发，再到主模拟核对重选的动作、玩家和火坑。看到 `performaction` 时，将事件里的 `action` 与本次主模拟的缓冲动作对应，查同一动作是否进入 `doshortaction` 并走到第 6 帧：启动被拒时也会收到同名事件。确认到了执行帧，再用玩家的 `actionfailed` 或火坑的 `takefuel` 及库存、燃料前后值判断结果。换成关闭预测的远端或接近满值的火坑，分别复查发送时机与容量夹限。预测开关见 [[reference/components/playercontroller|玩家控制器]]，持续消耗见 [[reference/prefabs/firepit#燃料进出与木炭|火坑燃料进出]]。[预测点击与发送回调](../../../../raw/current/scripts/components/playercontroller.lua#L4929-L4944) [发送检查](../../../../raw/current/scripts/components/playercontroller.lua#L5819-L5836) [启动被拒也发事件](../../../../raw/current/scripts/entityscript.lua#L1679-L1682) [实际执行帧](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L8051-L8059) [执行与失败事件](../../../../raw/current/scripts/entityscript.lua#L1693-L1715) [宿主成功事件](../../../../raw/current/scripts/components/fueled.lua#L216-L228)

## 常见陷阱与限制

- 湿木头的动作 ID 为 `ADDWETFUEL`，与干料共享执行函数；结算时仍重新读实际燃料的湿态并施加湿料倍率。若行为体没有走“身上有库存且给了用物”的分支，但有 `fueler`，函数另可用行为体自身作燃料来源，不经过上述玩家扣木头路径。[动作分支与共享函数](../../../../raw/current/scripts/actions.lua#L2189-L2214) [选取实际燃料与倍率](../../../../raw/current/scripts/components/fueled.lua#L197-L214)
- 同样把物品点到火坑上，`USEITEM.cookable` 遇到符合条件的烹饪目标会提出 `COOK`，它有单独的动作优先级。想改出哪种提示，查 [[reference/api/actions/add-component-action#关键流程|组件动作候选的收集与排序]]；想让另一个动作使用不同的两端状态，查 [[reference/api/actions/add-stategraph-action-handler#关键流程|状态图如何消费动作处理器]]。[烹饪候选](../../../../raw/current/scripts/componentactions.lua#L1105-L1113) [动作优先级](../../../../raw/current/scripts/actions.lua#L374-L380)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。普通点击仍可预演取整叠，主模拟要求物品栏可见。干湿添料候选另受动作过滤，预演先派事件再按需补报位置和调用回调。第 6 帧结算与退料顺序未变。仅静态核对，未实机测试。
- 源码审阅：Steam build 26797476，核对鼠标活动木头对地面火坑的候选、预测开关、回调装配与发送门禁、主模拟重选、双端短动作、取料／退料与火坑数值。
- 未覆盖：手柄、暂停界面、特殊角色状态、模组覆盖后的实效及联机中发送门禁窗口的实际时长。
- 游戏运行：未运行。上文堆数、燃料数值及排障步骤为源码推导和待实测观察点。

返回 [[index/reference/mechanisms/player-actions/index|玩家动作执行与预测]]。
