---
title: "nonslipgritsource"
created: "2026-10-21"
updated: "2026-12-20"
type: component
summary: "防滑粉与防滑颗粒入包时注册防滑来源。进入打滑累计且未受池覆盖时，选中的防滑粉按秒消耗，防滑颗粒按次铺池。"
aliases: ["nonslipgritsource", "防滑砂来源", "防滑砂"]
tags: [component, item, callback, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["components/nonslipgritsource.lua", "components/nonslipgrituser.lua", "components/slipperyfeet.lua", "components/nonslipgritpool.lua", "prefabs/nonslipgrit.lua", "componentutil.lua", "components/inventory.lua", "components/container.lua", "prefabs/player_common.lua", "util/sourcemodifierlist.lua", "stategraphs/SGwilson.lua", "tuning.lua", "stategraphs/SGwx78_common.lua", "stategraph.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# nonslipgritsource

## 快速判断

- 职责与适用：挂在防滑粉（`nonslipgrit`）与防滑颗粒（`nonslipgritboosted`）上，物品入包后把自身登记为持有者的防滑来源；真正跳过打滑累计的是持有者的 `nonslipgrituser` 与地面 `nonslipgritpool`，本组件只负责登记与消耗。[nonslipgritsource.lua:20-23](../../../raw/current/scripts/components/nonslipgritsource.lua#L20-L23)
- 优先使用：原版两件物品已完整接线；自定义防滑物品复用本组件，用 `SetOnDeltaFn` 定义累计分支选中该物品时的消耗，不要另写一套 source／user。[nonslipgrit.lua:69](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L69)
- 重要副作用：防滑粉在持有者满足下文累计条件、未受防滑池覆盖且该物品被选中时按 `dt` 扣燃料，并给**物品自身**挂 0.25 秒 `nonslipgrit_buff`（除 prefab 自身外无读取方）；防滑颗粒每次回调生成 1 个半径 3 的防滑池并扣 4 燃料，不挂 buff。[nonslipgrit.lua:17-19](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L17-L19) [nonslipgrit.lua:24-29](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L24-L29)
- 修改边界：仅在服务端添加，客户端没有该组件；只对 `components.slipperyfeet` 存在的持有者注册，否则拾取后完全无效果；无 OnSave，读档靠物品重新入包触发注册。[nonslipgrit.lua:54-55](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L54-L55)

## 关键接口

| 接口／字段 | 签名或约定 | 条件、作用与证据 |
|---|---|---|
| 构造 `NonSlipGritSource(inst)` | 无参数，组件挂在物品实体 | 构造即调用 `MakeComponentAnInventoryItemSource`，监听 `onputininventory`／`ondropped`／`onremove`；若构造时物品已有 owner 会立刻注册。[nonslipgritsource.lua:1-6](../../../raw/current/scripts/components/nonslipgritsource.lua#L1-L6) |
| `OnItemSourceNewOwner(owner)` | `owner` 为最终持有者 | 仅当 `owner.components.slipperyfeet` 存在才 `AddComponent("nonslipgrituser")`（没有则新建）并 `AddSource(self.inst)`；不补加 slipperyfeet，也不校验 owner 类型。[nonslipgritsource.lua:20-23](../../../raw/current/scripts/components/nonslipgritsource.lua#L20-L23) |
| `OnItemSourceRemoved(owner)` | 同上 | 调 `user:RemoveSource(self.inst)`；最后一个来源移除时 user 自删。[nonslipgritsource.lua:13-16](../../../raw/current/scripts/components/nonslipgritsource.lua#L13-L16) |
| `SetOnDeltaFn(fn)` | `fn(inst, dt)`，单槽覆盖 | 只由 user 的 `DoDelta` 调用；nil 时不扣料也不铺池，持有者的 user 仍可阻断打滑累计。[nonslipgritsource.lua:27-28](../../../raw/current/scripts/components/nonslipgritsource.lua#L27-L28) |
| `DoDelta(dt)` | `dt` 秒 | 直接转发给回调，不判断燃料、不负责移除物品；耗尽由 `fueled:SetDepletedFn(inst.Remove)` 处理。[nonslipgritsource.lua:31-33](../../../raw/current/scripts/components/nonslipgritsource.lua#L31-L33) [nonslipgrit.lua:63-67](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L63-L67) |
| `OnRemoveFromEntity()` | 无参 | 注销三个物品事件并补偿一次 `OnItemSourceRemoved`，避免持有者残留来源。[nonslipgritsource.lua:9-10](../../../raw/current/scripts/components/nonslipgritsource.lua#L9-L10) [componentutil.lua:1842-1849](../../../raw/current/scripts/componentutil.lua#L1842-L1849) |
| `itemsource_owner`／`itemsource_container` | 内部字段 | 由 helper 维护；容器易主时用 `inventoryitem:GetGrandOwner()` 重算 owner，再回调本组件。[componentutil.lua:1805-1816](../../../raw/current/scripts/componentutil.lua#L1805-L1816) |

### 注册、撤销与三层作用域

1. **物品层（source）**：每件防滑物品一个组件，服务端 prefab 添加、随物品存亡；入包事件把它接到持有者。[nonslipgrit.lua:54-55](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L54-L55)
2. **持有者层（user）**：每个持有者最多一个布尔来源表，由 source 在 `slipperyfeet` 存在时动态添加；不在任何 prefab 中显式注册。[nonslipgritsource.lua:20-23](../../../raw/current/scripts/components/nonslipgritsource.lua#L20-L23) [nonslipgrituser.lua:6](../../../raw/current/scripts/components/nonslipgrituser.lua#L6)
3. **地面层（pool）**：只有防滑颗粒生成；独立实体，半径 3，2 段（60 秒）后进入消失动画，供范围内处于打滑累计分支的实体查询。[nonslipgrit.lua:96-99](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L96-L99) [tuning.lua:9152-9154](../../../raw/current/scripts/tuning.lua#L9152-L9154)
4. 注册时机：物品 `onputininventory` → `itemsource_topocket` → grand owner；容器易主、丢弃、移除分别重算或撤销。[inventoryitem.lua:348-360](../../../raw/current/scripts/components/inventoryitem.lua#L348-L360) [componentutil.lua:1777](../../../raw/current/scripts/componentutil.lua#L1777)
5. 撤销：离手／被移除 → `OnItemSourceRemoved` → `user:RemoveSource`；source 自身移除时先注销监听。[componentutil.lua:1842-1849](../../../raw/current/scripts/componentutil.lua#L1842-L1849)

### 消耗链与 locomotor 的关系

- source 自己不计时、没有 OnUpdate；`DoDelta` 只由 user 从 `slipperyfeet:OnUpdate` 的 accumulate 分支按帧调用。[slipperyfeet.lua:249-252](../../../raw/current/scripts/components/slipperyfeet.lua#L249-L252)
- accumulate 只在 slipperyfeet 已有打滑来源时启动，启动和 `newstate` 时均要求状态带 `running` 或 `spinning`，并且状态与已穿戴装备都没有 `noslip`。[slipperyfeet.lua:117-130](../../../raw/current/scripts/components/slipperyfeet.lua#L117-L130) [slipperyfeet.lua:92-94](../../../raw/current/scripts/components/slipperyfeet.lua#L92-L94)
- 有 user 或站在 pool 上就跳过打滑累计；有 user 且不在 pool 上才调用 `user:DoDelta(dt)`。[slipperyfeet.lua:249-252](../../../raw/current/scripts/components/slipperyfeet.lua#L249-L252)
- 未受防滑保护时，`slipperyfeet` 用 `Physics:GetMotorSpeed()` 估算滑度累计速率。防滑物品的消耗不查实际速度。滑倒阈值是 `WILSON_RUN_SPEED*4`；locomotor 源码没有引用本组件，防滑不修改任何 speed multiplier。[阈值](../../../raw/current/scripts/components/slipperyfeet.lua#L59-L60) [消耗与累计](../../../raw/current/scripts/components/slipperyfeet.lua#L249-L259) [slipperyfeet.lua:175-180](../../../raw/current/scripts/components/slipperyfeet.lua#L175-L180) [slipperyfeet.lua:153-159](../../../raw/current/scripts/components/slipperyfeet.lua#L153-L159)
- 滑度达到或超过阈值时发 `feetslipped`，先派给当前状态。WX-78 的 `wx_spin` 带 `spinning`，状态内直接转 `slip`。有 `statemem.vx` 时先按速度方向转身，否则给 `slip` 传入速度 1。该回调未返回真值，随后仍会执行 `SGwilson` 全局回调。全局回调只在当前状态带 `running` 且无 `noslip` 时转 `slip`，已进入的 `slip` 不带 `running`。进入 `slip` 时调用 `locomotor:Stop()`，有 `slipperyfeet` 则将滑度归零。[状态回调返回值](../../../raw/current/scripts/stategraph.lua#L264-L271) [派发顺序](../../../raw/current/scripts/stategraph.lua#L463-L470) [旋转接入](../../../raw/current/scripts/stategraphs/SGwilson.lua#L29519) [旋转状态工厂](../../../raw/current/scripts/stategraphs/SGwx78_common.lua#L187) [旋转标签](../../../raw/current/scripts/stategraphs/SGwx78_common.lua#L285-L287) [旋转内处理](../../../raw/current/scripts/stategraphs/SGwx78_common.lua#L808-L815) [全局回调](../../../raw/current/scripts/stategraphs/SGwilson.lua#L2080-L2084) [进入滑倒](../../../raw/current/scripts/stategraphs/SGwilson.lua#L24386-L24404)

## 典型接入

### 原版宿主：`nonslipgrit` 与 `nonslipgritboosted`

- 文件与注册：`prefabs/nonslipgrit.lua`；`Prefab("nonslipgrit", fn, assets, prefabs)` 与 `Prefab("nonslipgritboosted", fn_boosted, assets, prefabs_boosted)`，两者共用 `fn_common`，在 mastersim 检查之后 `AddComponent("nonslipgritsource")` 并分别设 `OnDelta`／`OnDelta_Boosted`。[nonslipgrit.lua:54-55](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L54-L55) [nonslipgrit.lua:69-74](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L69-L74) [nonslipgrit.lua:377-378](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L377-L378)
- 单位与节奏：fueled 上限 100、`rate=0`；防滑粉 6 段＝180 秒（仅在累计分支选中该物品时消耗，每秒 100/180 燃料），每次回调重挂 0.25 秒 buff；防滑颗粒每次回调扣 4 并铺 1 池，设计 25 池、池各 60 秒。[nonslipgrit.lua:63-67](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L63-L67) [nonslipgrit.lua:160](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L160) [tuning.lua:9152-9154](../../../raw/current/scripts/tuning.lua#L9152-L9154)
- 位置与生效：防滑颗粒的池生成在物品世界坐标；物品在包内以 0,0,0 挂在持有者下，因此就是持有者脚下。入包即注册，离手／耗尽即撤销。[inventoryitem.lua:355-356](../../../raw/current/scripts/components/inventoryitem.lua#L355-L356) [nonslipgrit.lua:24-29](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L24-L29)
- 获取：Shell Weaver 配方 `shellweaver_nonslipgrit`／`shellweaver_nonslipgritboosted`。[recipes.lua:984-985](../../../raw/current/scripts/recipes.lua#L984-L985)
- 物品侧口径（注册、数值与获取）以物品页为准：见 [[reference/prefabs/nonslipgrit]]。

```lua
-- modmain.lua：给自定义物品补上与 nonslipgrit 相同的来源接线
AddPrefabPostInit("my_grit_item", function(inst)
    if not GLOBAL.TheWorld.ismastersim then
        return
    end
    local source = inst:AddComponent("nonslipgritsource")
    source:SetOnDeltaFn(function(item, dt)
        item.components.fueled:DoDelta(-dt * 100 / GLOBAL.TUNING.NONSLIPGRIT_TOTAL_USE_TIME)
    end)
end)
```

- 替换与验证：`my_grit_item` 换成目标物品 prefab，且该物品必须已有 `inventoryitem`、`fueled` 和服务端构造；100／180 沿用原版燃料点每秒公式，`dt` 单位为秒。若要在跑步或旋转时阻止打滑累计，持有者还必须已有 `slipperyfeet`，否则不会注册。

## 常见陷阱与限制

- **给没有 `slipperyfeet` 的生物用**：`OnItemSourceNewOwner` 直接跳过，防滑物品在手里也完全没有 user；不能由"加了 source"推出"会防滑"。[nonslipgritsource.lua:20-23](../../../raw/current/scripts/components/nonslipgritsource.lua#L20-L23)
- **把 `nonslipgrit_buff` 当玩家 buff**：它挂在 source 物品自己身上（`AddDebuff` 会自动补 `debuffable`），全库除 prefab 外无读取方；防滑判定是 owner 上是否存在 `nonslipgrituser`。[nonslipgrit.lua:17-19](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L17-L19) [entityscript.lua:2148-2150](../../../raw/current/scripts/entityscript.lua#L2148-L2150)
- **随身容器内的防滑物品是否消耗取决于能否被扫到**：helper 把容器持有者当 owner，防滑物品放进穿在身上的背包仍会注册 user；但 `user:DoDelta` 用 `Inventory:FindItem` 依次扫 itemslots → activeitem → `GetOverflowContainer()`（未设置 `ignoreoverflow` 时 BODY 槽内可打开的容器），命中溢出容器后再走 `Container:FindItem` 逐槽扫——所以溢出背包内的防滑物品也可能被选中扣料。只有“已挂 user、但该物不在扫描范围（例如不可打开的容器）且没有别的候选”时，才会只防滑、不扣物（源码推导，未运行）。[helper](../../../raw/current/scripts/componentutil.lua#L1805-L1816) [FindItem](../../../raw/current/scripts/components/inventory.lua#L623-L636) [overflow](../../../raw/current/scripts/components/inventory.lua#L1459-L1466) [Container:FindItem](../../../raw/current/scripts/components/container.lua#L763-L769)
- **多件防滑物品叠加**：user 只取 `FindItem` 的第一个 source 调 `DoDelta`，`_sources` 仅用于存在性；`pairs` 顺序不稳定，多件防滑物品不会更快消耗，也无法指定哪块被用。[nonslipgrituser.lua:20-21](../../../raw/current/scripts/components/nonslipgrituser.lua#L20-L21) [nonslipgrituser.lua:24-29](../../../raw/current/scripts/components/nonslipgrituser.lua#L24-L29)
- **防滑颗粒按回调铺池**：`OnDelta_Boosted` 每次调用扣 4 燃料并生成 1 池，调用频率跟随 `slipperyfeet` 更新而非每秒一次；站在已铺出的池内不会再调消耗回调，不能按连续 25 帧估算耗尽时间（源码推导，未运行，实际节奏需实测）。[nonslipgrit.lua:24-29](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L24-L29) [slipperyfeet.lua:249-252](../../../raw/current/scripts/components/slipperyfeet.lua#L249-L252)
- **撤掉 `slipperyfeet` 后残留 user**：`slipperyfeet:OnRemoveFromEntity` 不清理 `nonslipgrituser`；重新加回后旧 user 立即生效，可能已没有对应物品。[slipperyfeet.lua:78-90](../../../raw/current/scripts/components/slipperyfeet.lua#L78-L90)
- **把 pool 当永久防滑地面**：60 秒后计时器触发消失动画，动画结束才移除[到期](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L87-L94)，且只有防滑颗粒产生；防滑粉必须留在背包才有效。[nonslipgrit.lua:139-141](../../../raw/current/scripts/prefabs/nonslipgrit.lua#L139-L141)
- **端与存档**：source 只在 mastersim 添加，客户端不能查询；user 无 OnSave／OnLoad，读档依赖 `Inventory:OnLoad` → `GiveItem` → `OnPutInInventory` 重新发事件。[inventory.lua:293-301](../../../raw/current/scripts/components/inventory.lua#L293-L301) [inventory.lua:1184](../../../raw/current/scripts/components/inventory.lua#L1184) [inventoryitem.lua:348-360](../../../raw/current/scripts/components/inventoryitem.lua#L348-L360)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。状态和装备均无 noslip 的跑步或旋转可进入累计。滑倒事件先派给当前状态，WX-78 旋转状态可直接进入 slip。仅静态核对，未实机测试。
- 版本增量复核 26148036（2026-10-25）：锚点重定位 14 处（componentutil 来源 helper 段随 +231 大改平移至 1764-1842、inventoryitem OnPutInInventory 段 +4、entityscript AddDebuff +3、tuning NONSLIPGRIT 段 +17、recipes Shell Weaver +5、SGwilson feetslipped +49／slip 状态 +166，显示标签同步；slip 状态偏移与 player-hubs 分段表不符，已按新文件 rg＋逐行内容核对修正）；无结论修订——NONSLIPGRIT_TOTAL_USE_TIME=6 段／POOL_TIME=2 段值未变，nonslipgrit 族组件与 slipperyfeet 未变。依据：组内共享 componentutil diff＋tuning／player-hubs 地图（SGwilson slip 段以实测为准）＋变更清单命中 inventoryitem.lua（GetGrandOwner 重写语义等价，C-19）等。
- 源码审阅：2026-10-21，Steam buildid 25643519；完整读 `components/nonslipgritsource.lua`、`nonslipgrituser.lua`、`nonslipgritpool.lua`、`components/slipperyfeet.lua`、`prefabs/nonslipgrit.lua`；定向核验 componentutil 的 inventory item source 注册、slipperyfeet 消费链、SGwilson slip 分支、player_common／wx78_possessedbody 宿主及 tuning／recipe 数值。
- 结构与语法：本页 validate_page.py（12 字段与大小）通过；validate_source_links.py --strict 通过；文中 modmain 片段经 `parser_probe --syntax-only` 通过，仅验证 Lua 5.1 语法。
- 游戏运行：未运行；容器内注册、强化砂铺池节奏、多块砂消耗顺序、读档重注册待实测；未审阅其他防滑物品或模组改动。本页共 55 处源码引用。

相关：[[reference/components/locomotor]]；[[reference/components/inventoryitem]]；[[reference/components/fueled]]；[[reference/components/nonslipgrituser]]。
- 2026-11-01 build 26335394：本页 sources 所引文件原始字节本轮全部未变（哈希等价批量沿用，无语义修订），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。
