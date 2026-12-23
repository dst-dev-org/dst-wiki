---
title: "个人漂浮装置（flotationcushion）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "落水保险兼水上施工台：落水时 SGwilson 检索玩家可检索库存（inventory.isopen 时按物品槽→活动物品→当前 overflow 查有 playerfloater 组件、无 equippable 组件的该件；延时入口转态前复查仍须命中），找到后才自动装备到手部进入漂浮态——不溺水不掉包；穿身背包这一检索域还受 ignoreoverflow 与 BODY 容器可开启限制；漂浮期间只能部署船件（boatbuilder），离开漂浮态时丢弃在身边；equippable 组件为运行时动态挂载，读档可过渡重建。含鸦年华漂浮垫的装备外观。"
aliases: ["flotationcushion", "个人漂浮装置", "漂浮垫", "救生垫", "游泳圈", "flotationcushion_cawnival"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
size_class: simple
sources: ["prefabs/flotationcushion.lua", "components/playerfloater.lua", "components/inventory.lua", "components/deployable.lua", "stategraphs/SGwilson.lua", "prefabs/player_common.lua", "recipes.lua", "standardcomponents.lua", "languages/chinese_s.po", "actions.lua", "components/inventory_replica.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 个人漂浮装置（flotationcushion）

## 快速判断

- 职责与适用：`prefabs/flotationcushion.lua` 单注册 `flotationcushion`。它是可随身携带的落水保险：落水时 SGwilson 检索玩家可检索库存（物品槽、活动物品、当前 overflow——穿身背包这一域还受 ignoreoverflow 与 BODY 容器可开启限制），找到该件且延时入口复查仍命中才进入漂浮态（不溺水不掉包），漂浮期间可以施放船件——原版唯一"漂浮中还能部署"的场景。组件接口归 [[reference/components/playerfloater]]。[注册](../../../raw/current/scripts/prefabs/flotationcushion.lua#L76)
- 优先使用：查"怎么不掉进海里／漂浮时怎么造船"读本页；查落水惩罚本身（掉包、岸点）归 drownable（Wiki 待建，源码 components/drownable.lua）；船件部署门禁对照 [[reference/components/deployable]]。
- 重要副作用：装备到 `HANDS` 槽前会先丢掉当前手部物品并关闭背包容器；漂浮态由 SGwilson `float` 状态承载，离场时漂浮垫被丢弃（非收回）。[AutoDeploy](../../../raw/current/scripts/components/playerfloater.lua#L40-L54)、[LetGo](../../../raw/current/scripts/components/playerfloater.lua#L56-L59)
- 修改边界：`equippable` 组件为运行时动态挂载——漂浮期间存在、常态移除；读档可按存档 `equipped` 标志先过渡重建，再由读档清理／恢复路径处置（常态无装备槽，不能手动穿上）。全部玩法逻辑在主模拟，客户端靠 `__equippable` 标签在 pristine 态同步装备可见性。[equippable 动态挂载](../../../raw/current/scripts/components/playerfloater.lua#L33-L38)、[读档过渡重建](../../../raw/current/scripts/components/playerfloater.lua#L67-L83)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `flotationcushion` | `fn`：Transform/AnimState/Network → `MakeInventoryPhysics` → 漂浮 `MakeInventoryFloatable("small", 0.1, {1.1, 1, 1.1})`（第 4 参缩放为表）→ `cattoy`＋`playerfloater` 标签（pristine，两端可见）＋`__equippable`（pristine 专用，主模拟随即移除待组件复制）→ 主模拟：playerfloater（接管 equippable 的穿脱回调）＋inspectable＋inventoryitem | 制作配方 `mosquitosack`×1＋`rope`×1（`TECH.SEAFARING_ONE`）；名称经简中 po 核验＝个人漂浮装置。[fn](../../../raw/current/scripts/prefabs/flotationcushion.lua#L28-L74)、[配方](../../../raw/current/scripts/recipes.lua#L634)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L345650-L345652) |

### 鸦年华漂浮垫皮肤

Steam build 26797476 的 `flotationcushion_cawnival`（鸦年华漂浮垫）是 `flotationcushion` 的 `type = "item"` 皮肤。通用换肤回调在主模拟为物品设置动画皮肤和库存图像，正在漂浮时重切漂浮动画。落水触发自动装备后，`OnEquip` 按皮肤 build 覆盖玩家的 `swap_float` 符号并发 `equipskinneditem`，卸下带皮肤的漂浮垫时发 `unequipskinneditem`。落水检索和船件部署沿用基底行为。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L5937-L5945) · [宿主表](../../../raw/current/scripts/prefabskins.lua#L894-L897) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L400790-L400792) · [换肤入口](../../../raw/current/scripts/prefabskin.lua#L1036-L1041) · [通用回调](../../../raw/current/scripts/prefabskin.lua#L106-L129) · [装备回调](../../../raw/current/scripts/prefabs/flotationcushion.lua#L6-L26)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：playerfloater | 构造即挂组件并写 `playerfloater` 标签；`SetOnEquip/OnUnequip` 转发到本件动画（`swap_float` 符号覆盖，皮肤走 OverrideItemSkinSymbol） | 主模拟；组件本身不装 equippable | [[reference/components/playerfloater]]；[OnEquip](../../../raw/current/scripts/prefabs/flotationcushion.lua#L6-L17)、[组件构造](../../../raw/current/scripts/components/playerfloater.lua#L1-L8) |
| 落水触发链 | 四个溺水入口，复查时机各不同：`sink`（普通溺水）onenter 先查 `FindPlayerFloater`（inventory isopen，且物品有 `playerfloater` 组件、无 `equippable` 组件）记录分支，第 75 帧复查后转 `float_pre_splash`（水花声改在 72 帧）；`sink_fast` 第 15 帧复查转同态（水花声新增于 12 帧）；`abandon_ship`（弃船跳海）第 19 帧复查转同态；`sink_instant`（无溺水动画的即时入口）onenter 查到后直接进 `float_pre`。三个延时入口的复查落空则回落 drownable 溺水（`sink` 会补查落水点、`sink`/`sink_fast` 随后 `DropInventory`）；`float_pre_splash`/`float_pre` 的 onenter 都调 `AutoDeploy`（丢手部物品、关背包、动态加 equippable 装到 HANDS、`PreventUnequipping`） | 主模拟；检索域见下行 | [IsPlayerFloater](../../../raw/current/scripts/stategraphs/SGwilson.lua#L749-L757)、[sink 两次查与落空分支](../../../raw/current/scripts/stategraphs/SGwilson.lua#L13346-L13382)、[sink_fast 第 15 帧](../../../raw/current/scripts/stategraphs/SGwilson.lua#L13470-L13501)、[sink_instant 直进 float_pre](../../../raw/current/scripts/stategraphs/SGwilson.lua#L13558-L13585)、[abandon_ship 第 19 帧](../../../raw/current/scripts/stategraphs/SGwilson.lua#L13664-L13705)、[float_pre_splash 与 AutoDeploy](../../../raw/current/scripts/stategraphs/SGwilson.lua#L25916-L25933) |
| 检索边界 | `Inventory:FindItem` 依次查物品槽 → 活动物品 → 当前 overflow（`GetOverflowContainer`，即穿在身上的背包容器，其内物品同样参与判定——但 inventory `ignoreoverflow` 置位时跳过该域，且 BODY 装备须有 container 组件并 `canbeopened` 才算数）；普通外部容器（箱子、船载容器等）不在检索范围。判定谓词按服务端**组件**执行：`playerfloater` 组件存在且 `equippable` 组件不存在，`playerfloater` **标签**不参与服务端判定——标签的客户端消费在 DROP 动作串（strfn 要求本件**无 deployable 动作组件**，再查 `HasTag("playerfloater")`＋`replica.equippable` 才给 PLAYERFLOATER 串） | 主模拟判定；玩家 isopen 由 inventory_replica 在主模拟构造后下一帧 `Open` 置位；pristine 期加标签是组件注释的推荐做法（非唯一时机），目的是客户端实体生成时即带标签，供 DROP 串等客户端判定即时可用 | [FindPlayerFloater](../../../raw/current/scripts/stategraphs/SGwilson.lua#L753-L758)、[FindItem 检索域](../../../raw/current/scripts/components/inventory.lua#L623-L636)、[overflow 条件](../../../raw/current/scripts/components/inventory.lua#L1459-L1466)、[Open 排程](../../../raw/current/scripts/components/inventory_replica.lua#L14-L19)、[DROP 动作串条件](../../../raw/current/scripts/actions.lua#L1193-L1205) |
| 漂浮期间门禁 | `inventory.floaterheld`（HANDS 槽持有 playerfloater 时置位）→ `Deployable:IsDeployable` 只放行 `boatbuilder` 标签件（"can only deploy boats while floating"）；部署动作走专用 `DEPLOY_FLOATING`；DROP 的掉落方向改为随机散落 | 客户端 replica 同步 floaterheld；其他交互门禁未逐条核验 | [IsDeployable](../../../raw/current/scripts/components/deployable.lua#L96-L99)、[置位](../../../raw/current/scripts/components/inventory.lua#L1374-L1375)、[DEPLOY_FLOATING](../../../raw/current/scripts/components/playercontroller.lua#L1056-L1064)、[DROP 散落](../../../raw/current/scripts/actions.lua#L1186-L1188) |
| 离场与存读 | float 态离场调 `LetGo`（`PreventUnequipping` 解除后随机方向丢弃本件）；读档：存档记 `equipped` 则先重建 equippable（过渡态），`LoadPostPass` 对未持有时移除（组件注释注明经库存装载的路径不走该清理），player_common 读档尾部再对未进漂浮态的手持漂浮垫调 `Reset` 归还 | 服务端；equippable 读档可过渡重建，最终由清理／恢复路径处置 | [LetGo 调用](../../../raw/current/scripts/stategraphs/SGwilson.lua#L25983-L25985)、[组件存读](../../../raw/current/scripts/components/playerfloater.lua#L67-L83)、[Reset](../../../raw/current/scripts/prefabs/player_common.lua#L1350-L1353) |
| API／数据：`cattoy` 标签 | 进入猫狸玩耍目标池（catcoonbrain `PLAY_TAGS` 含 `cattoy`；kitcoonbrain 同引用） | 与漂浮玩法无关的附加消费 | [catcoonbrain](../../../raw/current/scripts/brains/catcoonbrain.lua#L24-L44) |

## 典型接入

### 给自定义物品接漂浮垫行为

- 前提与选择：自定义物品应是**可入栏（inventoryitem）、可装备**的物品——漂浮期由 `playerfloater` 组件动态挂载 `equippable`，勿给自定义物品自带常驻 `equippable` 组件（自带常驻 `equippable` 反而让 SGwilson 检索谓词不命中，漂浮保险失效）；要显示原版 PLAYERFLOATER 的 DROP 提示，物品须无 `deployable` 动作组件；该限制属于提示层。服务端挂 `playerfloater` 组件（自带 `SetOnEquip`/`SetOnUnequip` 接管口，组件构造即补加同名标签），并按组件注释**推荐**在 prefab 公共构造（`SetPristine` 之前）添加 `playerfloater` 标签——这是推荐做法而非唯一时机，目的是客户端实体生成时即带标签，供客户端 DROP 动作串等判定即时可用。
- 生效与撤销：落水时命中检索条件、且延时入口复查仍命中才自动装备；无需自行处理 equippable（`AutoDeploy`/`LetGo` 由组件与 SGwilson 驱动）；移除组件时组件 `OnRemoveFromEntity` 会摘标签。
- 原版依据：[漂浮垫工厂](../../../raw/current/scripts/prefabs/flotationcushion.lua#L28-L74)、[组件构造与 pristine 建议](../../../raw/current/scripts/components/playerfloater.lua#L1-L8)、[DROP 动作串消费标签](../../../raw/current/scripts/actions.lua#L1193-L1202)。

```lua
-- my_float_item 的 prefab fn 公共段（两端都会执行）：标签推荐在 SetPristine 之前添加（组件注释明记的推荐做法）
inst:AddTag("playerfloater")
inst.entity:SetPristine()
```

```lua
-- modmain.lua：服务端给自定义物品挂组件
AddPrefabPostInit("my_float_item", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    inst:AddComponent("playerfloater")
end)
```

- 调整与验证：组件默认行为已含自动装备与离场丢弃；要自定义装备动画再调 `SetOnEquip`/`SetOnUnequip`（原版漂浮垫在该回调里覆盖 `swap_float` 符号）；不含 `boatbuilder` 标签的物品在漂浮中不可部署（部署门禁在 deployable 侧，不在本组件）。

## 常见陷阱与限制

- **误区：可以手动装备漂浮垫**：常态无 `equippable` 组件（不能穿上占槽）；equippable 在落水转漂浮的 `AutoDeploy` 里动态创建并 `PreventUnequipping`，离场由 `LetGo` 移除，读档时也可能按存档 `equipped` 标志先重建、再由读档清理／归还路径处置——它是"落水自动生效"的保险，不是常驻装备。[动态挂载](../../../raw/current/scripts/components/playerfloater.lua#L33-L38)、[读档过渡重建](../../../raw/current/scripts/components/playerfloater.lua#L67-L83)
- **误区：漂浮垫防一切落水惩罚**：它把溺水转为漂浮态（不掉物品栏、不传送），但进入漂浮前会先丢掉手部物品、关闭背包容器；离开漂浮态时本件也被丢弃在落点附近（随机方向），不是收回物品栏。[AutoDeploy](../../../raw/current/scripts/components/playerfloater.lua#L40-L54)、[LetGo](../../../raw/current/scripts/components/playerfloater.lua#L56-L59)
- **边界：检索只覆盖玩家可检索库存的三个域**：`FindPlayerFloater` 要求 `inventory.isopen`，判定按服务端组件执行（物品有 `playerfloater` 组件、无 `equippable` 组件，不看标签）；`Inventory:FindItem` 依次查物品槽、活动物品、当前 overflow——穿在身上的背包内也查得到，但 overflow 域本身受 `ignoreoverflow` 与 BODY 容器 `canbeopened` 限制，普通外部容器（箱子、船载容器等）不在范围。玩家 isopen 由 inventory_replica 在主模拟构造后下一帧 `Open` 置位。[FindPlayerFloater](../../../raw/current/scripts/stategraphs/SGwilson.lua#L753-L758)、[FindItem 检索域](../../../raw/current/scripts/components/inventory.lua#L623-L636)、[overflow 条件](../../../raw/current/scripts/components/inventory.lua#L1459-L1466)、[Open 排程](../../../raw/current/scripts/components/inventory_replica.lua#L14-L19)
- **边界：漂浮中部署受限**：只放行 `boatbuilder` 件并改走 `DEPLOY_FLOATING`；非船件的部署动作被 `IsDeployable` 拒绝。[门禁](../../../raw/current/scripts/components/deployable.lua#L96-L99)

## 验证记录

- 整页基线 Steam build 26474873。“鸦年华漂浮垫皮肤”按 Steam build 26797476 定向核对身份、译名、库存图像、漂浮动画与玩家装备符号回调。

- 源码审阅：2026-11-18，Steam buildid 26474873。逐行核对 `prefabs/flotationcushion.lua` 全文与 `components/playerfloater.lua` 全文（动态 equippable、AutoDeploy/LetGo/Reset、存读）；核 SGwilson 溺水三入口的检索点与 float_pre_splash 离场调用、inventory 的 floaterheld 置位与 isopen、deployable 漂浮门禁、playercontroller 的 DEPLOY_FLOATING 选择、actions 的 DROP 散落分支、catcoonbrain PLAY_TAGS、recipes 与 po 名称键。2026-11-19 第二轮复验补核：inventory `GetOverflowContainer` 的 ignoreoverflow／BODY 容器 canbeopened 限制、actions `DROP.strfn` 的无 deployable＋replica.equippable 条件、playerfloater 组件注释的 pristine 推荐语义、SGwilson sink 入口的两次检索与落空回落。
- 未覆盖：float 态的完整状态机（移动、登岸、与乘骑／变身交互）、drownable 溺水本体行为、playercontroller 其余 floaterheld 门禁（攻击等）逐条清单、皮肤资源内符号与游戏实显。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)更新来源行号与显示位置；并按本版 `sink`／`sink_fast` 时间线订正水花声帧位（分别在 72、12 帧；浮具复查仍为 75、15 帧）。其余原结论沿用，未运行游戏。

返回 [[index/reference/prefabs/boats-sailing-index|船体、航海设施与信号（暂行索引）]]；相关：[[reference/components/playerfloater|playerfloater 组件]]、[[reference/components/deployable|deployable 组件]]。
