---
title: "沃比饥饿、指令与晾晒架代理"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "查询沃比饥饿徽章、指令轮盘与晾晒架槽位的宿主、网络目标、换形交接和界面消费。"
aliases: ["pet_hunger_classified", "woby_commands_classified", "woby_rack_container", "沃比饥饿徽章", "沃比指令同步", "沃比晾晒架容器", "沃比换形代理"]
tags: [prefab, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/pet_hunger_classified.lua", "prefabs/woby_commands_classified.lua", "prefabs/woby_rack.lua", "prefabs/wobysmall.lua", "prefabs/wobybig.lua", "prefabs/walter.lua", "prefabs/wobycommon.lua", "components/hunger.lua", "components/hunger_replica.lua", "components/wobyrack.lua", "components/dryingrack.lua", "components/container.lua", "components/container_replica.lua", "prefabs/container_classified.lua", "networkclientrpc.lua", "brains/wobycommon.lua", "containers.lua", "entityscript.lua", "mainfunctions.lua", "widgets/statusdisplays.lua", "screens/playerhud.lua", "widgets/containerwidget.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 沃比饥饿、指令与晾晒架代理

## 快速判断

- **职责与适用。** 沃比绑定玩家时接入定向给主人的饥饿和命令载体。晾晒架启用时另外建立一个挂在沃比本体下的容器实体，开架后用普通容器的槽位代理和 opener 同步给打开者。[小沃比绑定](../../../raw/current/scripts/prefabs/wobysmall.lua#L309-L335) · [大沃比绑定](../../../raw/current/scripts/prefabs/wobybig.lua#L694-L720) · [架容器创建](../../../raw/current/scripts/components/wobyrack.lua#L1-L8) · [槽位与 opener](../../../raw/current/scripts/components/container_replica.lua#L191-L206)
- **优先使用。** 查饥饿徽章，从 `pet_hunger_classified` 的玩家事件入手；查轮盘，从 `woby_commands_classified:GetValue` 与命令分派入手；查架上物品，经 `wobyrack:GetContainer()` 找外置 `container`。[徽章订阅](../../../raw/current/scripts/widgets/statusdisplays.lua#L119-L138) · [执行与读取](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L833-L843) · [读取优先级](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L892-L911) · [容器访问](../../../raw/current/scripts/components/dryingrack.lua#L50-L52)
- **重要副作用。** 换形复用前两个载体，并把它们挂接到新沃比。架中物品尝试交给新形态另建的架，没有接收容器或交接失败时按原位置放下。[小转大挂接](../../../raw/current/scripts/prefabs/wobysmall.lua#L418-L445) · [大转小挂接](../../../raw/current/scripts/prefabs/wobybig.lua#L803-L832) · [新架交接](../../../raw/current/scripts/prefabs/wobybig.lua#L853-L877)
- **修改边界。** 指令轮盘可以临时显示切换预览，服务端独立处理实际写入。架的开窗归容器打开记录，干燥归 `wobyrack`，普通背包及变形由 [[reference/prefabs/woby|大小沃比]] 接入。[预览](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L754-L789) · [服务端切换](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L286-L292) · [架组装](../../../raw/current/scripts/prefabs/wobybig.lua#L227-L248)

## 注册与构造

| 注册名 | 工厂与端分界 | 创建入口 |
|---|---|---|
| `pet_hunger_classified` | `fn` 两端建立 Network、隐藏实体并加 `CLASSIFIED`，主模拟另加 Transform。零延时静态任务后接监听，远端从网络父实体找到玩家并挂接，主模拟提供操作方法并设 `persists = false`。[构造与注册](../../../raw/current/scripts/prefabs/pet_hunger_classified.lua#L283-L345) · [远端挂接](../../../raw/current/scripts/prefabs/pet_hunger_classified.lua#L148-L157) | 大小沃比的 `LinkToPlayer` 在没有自己的饥饿代理时生成，先初始化宠物与 HUD 标记，再绑定主人。[小](../../../raw/current/scripts/prefabs/wobysmall.lua#L309-L328) · [大](../../../raw/current/scripts/prefabs/wobybig.lua#L694-L713) |
| `woby_commands_classified` | `fn` 同样为隐藏 `CLASSIFIED` 网络实体，主模拟另加 Transform。两端按各自实现接 `ExecuteCommand`，远端复制后绑定玩家，主模拟设 `persists = false`。[工厂](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L973-L987) · [两端接口与注册](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L1027-L1080) · [远端挂接](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L874-L886) | 大小沃比的 `LinkToPlayer` 在没有自己的命令代理时生成，先登记宠物并写 `woby` 实体引用，再绑定主人。沃尔特初次生成或读档重建宠物时调用这条绑定链。[小](../../../raw/current/scripts/prefabs/wobysmall.lua#L330-L336) · [大](../../../raw/current/scripts/prefabs/wobybig.lua#L715-L721) · [`InitializePetInst`](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L177-L191) · [初次绑定](../../../raw/current/scripts/prefabs/walter.lua#L578-L588) · [读档绑定](../../../raw/current/scripts/prefabs/walter.lua#L720-L738) |
| `woby_rack_container` | `containerfn` 两端加 Transform、Network 与 `CLASSIFIED`；`SetPristine` 后主模拟装 `container`、套用架的共享布局、设 `skipautoclose = true` 和 `persists = false`。[工厂与注册](../../../raw/current/scripts/prefabs/woby_rack.lua#L253-L283) | 大小形态 `EnableRack` 添加 `wobyrack` 时，由组件构造同步生成并 `entity:SetParent` 到沃比，向基类传入新实体的 `container`。[小](../../../raw/current/scripts/prefabs/wobysmall.lua#L167-L184) · [大](../../../raw/current/scripts/prefabs/wobybig.lua#L227-L248) · [组件构造](../../../raw/current/scripts/components/wobyrack.lua#L1-L8) |

## 饥饿与指令载体的归属与回收

1. 两个载体的 `_pet` 是当前沃比，`_parent` 记录绑定的玩家。首次初始化宠物且 `_parent` 为空时，网络父实体设为沃比，`SetClassifiedTarget` 传载体自身。绑定主人时，服务器把两个载体分别记到玩家同名字段，网络父实体和目标切到该玩家。远端从网络父实体直接挂到玩家，饥饿界面可读玩家字段；轮盘获取沃比则读 `woby` 网络引用。[饥饿初始化](../../../raw/current/scripts/prefabs/pet_hunger_classified.lua#L71-L91) · [饥饿玩家绑定](../../../raw/current/scripts/prefabs/pet_hunger_classified.lua#L108-L117) · [指令初始化](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L177-L191) · [指令玩家绑定](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L219-L227) · [轮盘读取](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L892-L902)
2. 换形时先跟旧沃比解绑监听，再替换实体并把现有载体初始化到新沃比。已有主人时，解绑宠物保留玩家父实体及目标；新形态 `LinkToPlayer` 对已有代理检查 `_parent` 仍为该玩家。命令载体先清再重写 `woby`，饥饿载体接入新宠物的 `hunger` replica 并更新大小标记。[饥饿解绑](../../../raw/current/scripts/prefabs/pet_hunger_classified.lua#L119-L128) · [指令解绑](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L249-L259) · [小转大](../../../raw/current/scripts/prefabs/wobysmall.lua#L418-L445) · [大转小](../../../raw/current/scripts/prefabs/wobybig.lua#L803-L832) · [替换原语](../../../raw/current/scripts/mainfunctions.lua#L439-L448)
3. 主模拟沃比移除且仍有主人时，各代理的宠物 `onremove` 回调清玩家字段并删除代理。玩家先移除时，两边回调都清 `_parent`，把网络父实体切回宠物、目标切回代理自身。远端移除饥饿代理会清玩家字段并请求隐藏徽章；移除指令代理会清玩家字段，有 HUD 时按当前打开的法术书检查是否关闭该沃比的轮盘，并清锁包用户命令。[饥饿的宠物／玩家清理](../../../raw/current/scripts/prefabs/pet_hunger_classified.lua#L93-L105) · [饥饿玩家先移除](../../../raw/current/scripts/prefabs/pet_hunger_classified.lua#L130-L142) · [指令的宠物清理](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L194-L207) · [指令玩家先移除](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L261-L275) · [饥饿远端回收](../../../raw/current/scripts/prefabs/pet_hunger_classified.lua#L269-L279) · [轮盘远端回收](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L952-L969)

## 饥饿徽章与命令轮盘

### pet_hunger_classified

主模拟 `InitializePetInst` 在 replica 尚无 classified 时接管它，并用 `hunger.current`／`hunger.max` 初始化网络字段。后续 `hunger` 的字段 setter 经 `hunger_replica:SetCurrent`／`SetMax` 调 `SetValue` 写入两个 `net_ushortint`。宠物 `hungerdelta` 还驱动非持续变动的脉冲位。本地房主对应的 `ThePlayer` 直接收到宠物事件，远端则在 `hungerdirty` 后用网络比例与脉冲位重建 `pet_hungerdelta`，切入或退出饥饿时另推玩家事件。[接入与初值](../../../raw/current/scripts/prefabs/pet_hunger_classified.lua#L71-L85) · [组件 setter](../../../raw/current/scripts/components/hunger.lua#L8-L14) · [replica 写入](../../../raw/current/scripts/components/hunger_replica.lua#L41-L51) · [`SetValue`](../../../raw/current/scripts/prefabs/pet_hunger_classified.lua#L5-L8) · [主模拟事件](../../../raw/current/scripts/prefabs/pet_hunger_classified.lua#L43-L69) · [远端事件](../../../raw/current/scripts/prefabs/pet_hunger_classified.lua#L159-L187) · [字段](../../../raw/current/scripts/prefabs/pet_hunger_classified.lua#L293-L308)

大小、冲刺饥饿消耗等旗标在绑定及相应状态变化时写 `flags`；形态皮肤可经 `SetBuild` 更新徽章的 `build`。主模拟 setter 与远端 dirty 处理都将变化转成玩家事件。`StatusDisplays` 为带 `dogrider` 标签的玩家创建徽章，收到 `show_pet_hunger` 时从玩家代理读当前百分比、上限、旗标和 build，后续 `pet_hungerdelta`、`pet_hunger_flags`、`pet_hunger_build` 更新徽章。[绑定写入](../../../raw/current/scripts/prefabs/wobybig.lua#L698-L710) · [冲刺标记](../../../raw/current/scripts/prefabs/wobybig.lua#L356-L371) · [皮肤写入例](../../../raw/current/scripts/prefabs/wobysmall.lua#L120-L130) · [setter](../../../raw/current/scripts/prefabs/pet_hunger_classified.lua#L16-L41) · [远端事件及初始显示](../../../raw/current/scripts/prefabs/pet_hunger_classified.lua#L189-L199) · [监听任务](../../../raw/current/scripts/prefabs/pet_hunger_classified.lua#L251-L267) · [徽章创建](../../../raw/current/scripts/widgets/statusdisplays.lua#L320-L327) · [徽章消费](../../../raw/current/scripts/widgets/statusdisplays.lua#L119-L138)

### woby_commands_classified

1. 以拾取切换为例，轮盘条目调用玩家代理的 `ExecuteCommand`。普通客户端切换要通过 `IsBusy_Client` 和该命令的技能检查；临时把相反值写入 `_preview.pickup` 并发 `RPC.WobyCommand`。轮盘的环形标记每帧通过 `GetValue("pickup")` 读预览优先值，因此可先反馈点击。收到 `isdirty` 或预览超时时清预览。[轮盘命令](../../../raw/current/scripts/prefabs/wobycommon.lua#L234-L252) · [调用代理](../../../raw/current/scripts/prefabs/wobycommon.lua#L72-L77) · [预览写入与撤销](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L747-L789) · [客户端分派](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L796-L805) · [忙碌门禁](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L827-L843) · [优先读取](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L896-L911) · [图标反馈](../../../raw/current/scripts/prefabs/wobycommon.lua#L88-L116) · [dirty 监听](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L915-L924)
2. RPC 服务器端要求命令编号通过 `checkuint`，且该玩家有 `playercontroller` 和命令代理，再从该玩家的代理分派。`PICKUP` 服务端再查 `walter_woby_itemfetcher`，通过才翻转 `pickup` 的 `net_bool`。沃比共有拾取行为节点通过 `ShouldPickup()` 消费该值，另外还检查当前是否允许拾取行为。[RPC](../../../raw/current/scripts/networkclientrpc.lua#L1281-L1293) · [技能映射](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L17-L29) · [检查](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L73-L79) · [服务端翻转](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L286-L292) · [拾取命令](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L375-L377) · [服务端分派](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L433-L440) · [同步字段](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L989-L996) · [行为节点](../../../raw/current/scripts/brains/wobycommon.lua#L83-L89)
3. 普通包的锁包命令使用专用 `baglockdirty`。服务端改变 `baglock` 后写回玩家字段，并通过 `RestrictContainer` 修改沃比本体普通包的准入标签。对有 HUD 的玩家，dirty 处理重设锁包／解锁用户命令并更新本机 Profile。[锁包状态](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L331-L337) · [命令分支](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L417-L430) · [准入写入](../../../raw/current/scripts/prefabs/wobycommon.lua#L636-L655) · [界面消费](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L98-L123)

## 晾晒架容器的打开与槽位同步

1. 主模拟沃比按 `walter_camp_wobyholder` 的激活状态开关挂架；读档时 `OnPreLoad` 见到 `data.wobyrack` 也会启用。大形态启用时调用 `EnableDrying()`；小形态启用路径建立容器和联动。普通背包开包后，`OnAnyOpen` 仅在打开者是 `_playerlink` 时替该人打开架；背包关闭时回调关架。若挂载时主人已开包，启用路径立即补开架。[大形态技能入口](../../../raw/current/scripts/prefabs/wobybig.lua#L681-L685) · [小形态技能入口](../../../raw/current/scripts/prefabs/wobysmall.lua#L296-L300) · [大形态开关与预载](../../../raw/current/scripts/prefabs/wobybig.lua#L227-L280) · [小形态开关与预载](../../../raw/current/scripts/prefabs/wobysmall.lua#L155-L208) · [大形态联动回调](../../../raw/current/scripts/prefabs/wobybig.lua#L178-L187)
2. 外置架的槽位同步、网络定向与远端开关窗沿用 [[reference/prefabs/runtime-container-proxies#槽位数据与打开记录|普通容器的槽位与打开记录]]。
3. 架容器设 `skipautoclose = true`，打开时跳过自动关闭所需的组件更新登记。`PlayerHud` 将 `top_rack` 放到 `containerroot_under`，`ContainerWidget` 读取共享布局，用 `ui_meatrack_3x1` 显示上方一排三格。[开关设置](../../../raw/current/scripts/prefabs/woby_rack.lua#L267-L269) · [更新登记门禁](../../../raw/current/scripts/components/container.lua#L617-L624) · [自动关闭更新](../../../raw/current/scripts/components/container.lua#L1059-L1076) · [布局配置](../../../raw/current/scripts/containers.lua#L174-L194) · [HUD 层级](../../../raw/current/scripts/screens/playerhud.lua#L398-L425) · [控件读布局](../../../raw/current/scripts/widgets/containerwidget.lua#L25-L43) · [创建槽位](../../../raw/current/scripts/widgets/containerwidget.lua#L134-L142)
4. 显式停用架时先撤掉背包的联动回调，再卸 `wobyrack`。卸载调用 `DryingRack:OnRemoveFromEntity` 停晾晒、掉出外置容器内容并删除容器实体。换形前快照晾晒进度并逐槽取出物品。换形绑定后若已有新架，就尝试放回并应用快照。缺新架或拒收时，对应物品落在旧实体的位置。[大形态关闭](../../../raw/current/scripts/prefabs/wobybig.lua#L258-L265) · [小形态关闭](../../../raw/current/scripts/prefabs/wobysmall.lua#L189-L200) · [卸载调用](../../../raw/current/scripts/entityscript.lua#L670-L684) · [外置容器清理](../../../raw/current/scripts/components/dryingrack.lua#L41-L48) · [小转大取架物](../../../raw/current/scripts/prefabs/wobysmall.lua#L400-L408) · [小转大归还](../../../raw/current/scripts/prefabs/wobysmall.lua#L466-L489) · [大转小取架物](../../../raw/current/scripts/prefabs/wobybig.lua#L785-L793) · [大转小归还](../../../raw/current/scripts/prefabs/wobybig.lua#L853-L877)

## 关联机制导航

| 对象 | 接入与证据 |
|---|---|
| `hunger`／`hunger_replica` | 主模拟的 `hunger` 仍持有实际饥饿值。饥饿载体从有 `_pet` 的实例读组件，远端无 `_pet` 时读自己的网络值。[读取分支](../../../raw/current/scripts/prefabs/pet_hunger_classified.lua#L205-L235) |
| `wobyrack`／`dryingrack` | [[reference/components/wobyrack|沃比晾晒架组件]]持有外置容器对象，并监听其槽位事件驱动晾晒；进度和承接组件生命周期见组件页。[基类构造](../../../raw/current/scripts/components/dryingrack.lua#L4-L24) |
| `woby_rack_swap_fx` | 大形态启用挂架时另生成两层换装实体，管理动画和高亮；本页的 `woby_rack_container` 承接物品槽。[[reference/prefabs/witchbroom_fx#wobyrackswapfx-烘干架两层|架的视觉层]]。[创建点](../../../raw/current/scripts/prefabs/wobybig.lua#L227-L248) · [同文件两注册](../../../raw/current/scripts/prefabs/woby_rack.lua#L282-L283) |
| `wobycourier` | 快递的记箱坐标写入命令载体，并有独立地图消费链，见 [[reference/components/wobycourier|沃比快递组件]]。[坐标字段](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L997-L1003) · [地图事件](../../../raw/current/scripts/prefabs/woby_commands_classified.lua#L862-L872) |

## 验证记录

- 源码审阅于 2026-11-29，Steam build `26797476`。核对三个内部注册的创建、父实体、目标切换和清理，以及饥饿徽章、拾取和锁包、晾晒槽位界面的代表读写链。精确简中名称键无匹配，标题使用职责描述。
- 未覆盖公共预测与技能树握手、玩家先移除后无主载体的引擎清理、直接删除沃比时引擎移除架子实体的细节、晾晒数值及快递执行细节。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/runtime-character-index|角色附属与装置代理]]。
