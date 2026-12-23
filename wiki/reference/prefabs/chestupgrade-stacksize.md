---
title: "弹性空间制造器（chestupgrade_stacksize）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "一次性宝箱升级件（upgrader 类型 CHEST）：对挂有对应 upgradeable 的宝箱使用一次即解除槽位堆叠上限（infinitestacksize）、锤毁在配方返料外追加启迪碎片（alterguardianhatshard）；以 UPGRADE 动作消费它的宿主仅龙鳞宝箱（注册名 dragonflychest）与普通宝箱两座，升级不可逆、不可叠加，有 TECH.LOST 配方与两处蓝图获取，还兼作沃尔特加量废料弹弓框的配料。"
aliases: ["chestupgrade_stacksize", "弹性空间制造器", "箱柜扩容升级", "宝箱扩容", "龙鳞宝箱升级件", "普通宝箱升级件"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/chestupgrade_stacksize.lua", "components/upgrader.lua", "components/upgradeable.lua", "components/container.lua", "components/lootdropper.lua", "prefabs/staff_common.lua", "prefabs/dragonfly_chest.lua", "prefabs/treasurechest.lua", "prefabs/collapsedchest.lua", "componentactions.lua", "actions.lua", "prefabs/player_common.lua", "prefabs/daywalker2.lua", "prefabs/wagstaff_machinery.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 弹性空间制造器（chestupgrade_stacksize）

## 快速判断

- 职责与适用：单一注册的 `upgrader` 型道具（`upgradetype = UPGRADETYPES.CHEST`）——对带对应 `upgradeable` 的宝箱使用一次，触发消费端 `OnUpgrade`。适合抄"upgrader/upgradeable 两端 + 类型标签握手"的升级件模板。[注册](../../../raw/current/scripts/prefabs/chestupgrade_stacksize.lua#L42)
- 优先使用：查获取途径（配方／蓝图／弹弓配料）看[获取](#获取)；查使用链与门禁看[使用链](#使用链)；查两座宝箱的升级效果差异看[升级效果](#升级效果)。
- 重要副作用。升级件由 `Upgrade` 消耗。升级宝箱锤毁时在配方返料外固定掉落 1 枚启迪碎片（`alterguardianhatshard`），结算见[升级效果](#升级效果)。[消耗](../../../raw/current/scripts/components/upgradeable.lua#L75-L92)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L341250-L341252)
- 修改边界。本页覆盖两宿主的升级、相关拆毁与回收。普通箱的完整接线见[[reference/prefabs/treasurechest#箱子拆毁烧毁与坍塌|箱子家族]]。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `chestupgrade_stacksize` | `fn`：公共端 Transform/AnimState/SoundEmitter/Network＋`MakeInventoryPhysics`、bank/build `chestupgrade_stacksize` 动画 `idle`、浮水 med → 主模拟 `tradable`＋`inspectable`＋`inventoryitem`（`SetSinks(false)` 不沉）＋`upgrader`（`upgradetype = UPGRADETYPES.CHEST`）＋`MakeHauntableLaunchAndSmash` | 无变体；无 `stackable`、无耐久；作祟只抛飞，不砸碎。[工厂](../../../raw/current/scripts/prefabs/chestupgrade_stacksize.lua#L5-L40) |

`upgrader` 组件挂载时经 `onupgradetype` 监听给实体加 `chest_upgrader` 标签，这是动作系统识别升级件的握手依据。[upgrader 标签](../../../raw/current/scripts/components/upgrader.lua#L1-L19)、[类型赋值](../../../raw/current/scripts/prefabs/chestupgrade_stacksize.lua#L34-L35)

## 使用链

使用路径是三重标签握手，缺一不可：

1. **物品端**：`upgrader` 组件给物品加 `chest_upgrader` 标签（上文）。
2. **玩家端**：所有玩家在构造时挂 `chest_upgradeuser` 标签（`UPGRADETYPES.CHEST.."_upgradeuser"`，`player_common.lua`）——任何人都能用，无技能门槛。[玩家标签](../../../raw/current/scripts/prefabs/player_common.lua#L2458-L2460)
3. **目标端**：全库恰好两座宝箱挂 CHEST 类型 `upgradeable`——**龙鳞宝箱（注册名 `dragonflychest`**，宿主文件与动画资源拼写是 `dragonfly_chest`，[L264-L266](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L264-L266)、[注册](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L273-L274)）与 `treasurechest`（普通宝箱，`regular_master_postinit` 内 [L400-L411](../../../raw/current/scripts/prefabs/treasurechest.lua#L400-L411)，注册本体 [L766](../../../raw/current/scripts/prefabs/treasurechest.lua#L766)）；组件经 `onstage` 监听给宝箱加 `chest_upgradeable` 标签（[目标标签](../../../raw/current/scripts/components/upgradeable.lua#L5-L20)）。同文件的 pandoraschest／minotaurchest／terrariumchest／sunkenchest 均未挂该类型（grep 仅两命中，见[陷阱](#常见陷阱与限制)）。

三者齐备时，`componentactions` 的 `upgrader` 分支向玩家提供 `ACTIONS.UPGRADE`（对目标使用）；动作执行 `upgradeable:Upgrade`——`numupgrades += upgradevalue`（本件为默认 1）、移除升级件、回调 `OnUpgrade`。[componentaction](../../../raw/current/scripts/componentactions.lua#L1898-L1907)、[UPGRADE fn](../../../raw/current/scripts/actions.lua#L4057-L4070)、[Upgrade](../../../raw/current/scripts/components/upgradeable.lua#L75-L92)

`Upgrader:CanUpgrade` 在动作内二次校验（类型匹配＋doer 标签）；`Upgradeable:CanUpgrade` 校验目标未到最高 stage（默认 3 stage，两座宝箱均未改）。[upgrader 校验](../../../raw/current/scripts/components/upgrader.lua#L21-L29)、[目标校验](../../../raw/current/scripts/components/upgradeable.lua#L60-L73)

## 获取

三条正式途径＋一条消耗出口：

- **配方（TECH.LOST 隐藏档）**：`chestupgrade_stacksize`＝废料（`wagpunk_bits`）4＋纯粹辉煌（`purebrilliance`）2＋启迪碎片（`alterguardianhatshard`）1，挂在 `TECH.LOST`——不进普通科技栏，**必须先学蓝图**。[配方](../../../raw/current/scripts/recipes.lua#L562)
- **蓝图来源一（`daywalker2` 单抽池）**：击杀拾荒疯猪（`daywalker2`，[po](../../../raw/current/scripts/languages/chinese_s.po#L344735-L344737)）时，`lootsetfn` 在**月亮裂隙已开启**（`riftspawner:GetLunarRiftsEnabled()`）时把本件蓝图列入 4 件 wagpunk 蓝图池、**单抽**（`numrandomloot = 1`）；16 格内有玩家没学会其中某件配方时，池子收窄为"未学会"的那几件。裂隙未开时**这只单抽池**只含 `wagpunkbits_kit`——但那只是 `lootsetfn` 的随机抽取部分：同一宿主还挂共享战利品表 `daywalker2`（4 条必出 `wagpunk_bits`＋0.5 齿轮、单片眼镜帽、雕像草图等），`GenerateLoot` 先出随机抽取、再照共享表逐条结算，所以常规掉落（含必出废料）不随裂隙开关变化。[蓝图池与收窄](../../../raw/current/scripts/prefabs/daywalker2.lua#L1018-L1057)、[共享掉落表](../../../raw/current/scripts/prefabs/daywalker2.lua#L46-L58)、[两路合并](../../../raw/current/scripts/components/lootdropper.lua#L186-L227)、[接线](../../../raw/current/scripts/prefabs/daywalker2.lua#L1217-L1219)
- **残骸蓝图**：锤毁[[reference/prefabs/wagstaff_machinery|被丢弃的垃圾]]时，检查距残骸 ≤4 世界单位的玩家。只纳入其中有人用 `KnowsRecipe` 判假的配方蓝图，空池时用全部四项。基础机会 0.4（`GetChance` 按运气修正），命中抽一张。[候选](../../../raw/current/scripts/prefabs/wagstaff_machinery.lua#L81-L118)、[接线](../../../raw/current/scripts/prefabs/wagstaff_machinery.lua#L155-L158)、[数值](../../../raw/current/scripts/tuning.lua#L8079-L8080)
- **消耗出口（沃尔特弹弓框）**：升级件还是 `slingshot_frame_wagpunk_1`（加量废料弹弓框）的配料——`slingshot_frame_wagpunk_0` 1＋`chestupgrade_stacksize` 1，`builder_skill = "walter_slingshot_frames"`，产物 `slingshot_frame_wagpunk`；拿它升级宝箱还是做弹弓框二选一。配方链两侧的既有口径：[[reference/prefabs/wagpunk-bits|废料页]]（本件消耗废料 4）、[[reference/prefabs/slingshot-accessories|弹弓配件页]]（加量框配料链），与本页一致。[弹弓框配方](../../../raw/current/scripts/recipes.lua#L239)

## 升级效果

两座宿主的 `OnUpgrade` 是同一套逻辑的两次实现，效果核心一致：

- 仅当 `numupgrades == 1`（首次）生效：置 `inst._chestupgrade_stacksize = true`；容器 `Close()` 后 `EnableInfiniteStackSize(true)`——所有槽位（含已有堆叠物）`stackable:SetIgnoreMaxSize(true)`，客户端经 `replica.container` 同步；检视状态变为 `UPGRADED_STACKSIZE`（龙鳞端 [getstatus](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L136-L138)、普通端 [regular_getstatus](../../../raw/current/scripts/prefabs/treasurechest.lua#L198-L199)）。[龙鳞 OnUpgrade](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L151-L170)、[普通 OnUpgrade](../../../raw/current/scripts/prefabs/treasurechest.lua#L312-L341)、[无限堆叠](../../../raw/current/scripts/components/container.lua#L1573-L1588)
- 共同收尾。`upgradetype` 置 `nil` 后摘除 `chest_upgradeable` 标签，改接升级版锤击与恢复回调。锤毁的固定掉落追加 1 枚 `alterguardianhatshard`。`SetLoot` 保留 `droprecipeloot` 默认开启，`GenerateLoot` 在找到本体配方时按锤拆规则合并返料。读档重放 `OnUpgrade` 时直接换外观。[龙鳞端](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L171-L185)、[普通端](../../../raw/current/scripts/prefabs/treasurechest.lua#L333-L341)、[普通箱读档](../../../raw/current/scripts/prefabs/treasurechest.lua#L366-L371)、[配方返料开关](../../../raw/current/scripts/components/lootdropper.lua#L14)、[SetLoot](../../../raw/current/scripts/components/lootdropper.lua#L30-L35)、[合并结算](../../../raw/current/scripts/components/lootdropper.lua#L236-L250)
- **坍塌与复原（升级后超量堆叠的宿主共同机制，成堆有条件）**：升级版敲毁回调先按"清空后剩余超量堆叠折算 ≥ 15 组常规堆"（`COLLAPSED_CHEST_EXCESS_STACKS_THRESHOLD`，[限额](../../../raw/current/scripts/tuning.lua#L8206-L8207)）判定；**过阈值也不必然成堆**——落点可通行（`IsPassableAtPoint`）时先把容器内容按常规堆上限拆块抛出最多 6 块（`COLLAPSED_CHEST_MAX_EXCESS_STACKS_DROPS`；超量堆经 `DropItemBySlot` 的 keepoverstacked 拆成 `originalmaxsize` 大小的块，[拆块](../../../raw/current/scripts/components/container.lua#L207-L218)、[实现](../../../raw/current/scripts/components/container.lua#L1019-L1037)），**仍有余货才转成坍塌堆**（普通宝箱 `collapsed_treasurechest`、龙鳞 `collapsed_dragonflychest`，龙鳞没有燃烧路径但有这条坍塌路径）；落点不可通行（沉水等）则按 15 块限额落料后**直接移除宝箱**，没有可重建的堆（普通端 [敲毁判定](../../../raw/current/scripts/prefabs/treasurechest.lua#L262-L289)、龙鳞端 [敲毁判定](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L88-L113)）。坍塌堆内**保存的就是同一宝箱实例**（挂到堆下、出场景），重建（constructionsite 完成）时把该实例放回原地并推 `restoredfromcollapsed`——两个宿主的该回调**只重播动画／音效**，不重建升级状态：升级标记 `_chestupgrade_stacksize`、改写后的掉落与 workable 回调都还在实例上，跨读档则由上面的 `OnLoad` 重放 `OnUpgrade` 保持。[复原＝放回同一实例](../../../raw/current/scripts/prefabs/collapsedchest.lua#L54-L80)、[复原回调只播表现](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L124-L128)、[普通端复原回调](../../../raw/current/scripts/prefabs/treasurechest.lua#L292-L300)。普通宝箱**烧毁**是另一条入口（`regular_OnBurnt` 会先摘 `upgradetype`），见[陷阱](#常见陷阱与限制)。
- **龙鳞宝箱特有**：物品升级路径生成 `chestupgrade_stacksize_taller_fx`，6 帧（`[CUHIDERFRAMES]`，与 fx.lua 人工同步）后换 bank/build `dragonfly_chest_upgraded` 并按原皮肤映射 `dragonflychest_upgraded_<skin>`——"长高"表现；本体不可燃烧。[FX 时序](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L159-L166)、[换装](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L140-L148)
- **普通宝箱特有**：物品升级路径生成 `chestupgrade_stacksize_fx`，6 帧后换 bank `chest_upgraded`／build `treasure_chest_upgraded` 并按原皮肤映射 `treasurechest_upgraded_<skin>`；被点燃烧毁时（`regular_OnBurnt`）也把 `upgradetype` 置 nil——烧毁复原后的宝箱不再可升级。[FX](../../../raw/current/scripts/prefabs/treasurechest.lua#L321-L331)、[换装](../../../raw/current/scripts/prefabs/treasurechest.lua#L302-L310)、[烧毁清类型](../../../raw/current/scripts/prefabs/treasurechest.lua#L343-L344)
- 绿杖按解构规则返料，再发 `ondeconstructstructure`。两箱在 `numupgrades > 0` 且仍有 `lootdropper` 时，由宿主回调另外掉 1 枚启迪碎片。[返料](../../../raw/current/scripts/prefabs/staff_common.lua#L663-L674)、[发事件](../../../raw/current/scripts/prefabs/staff_common.lua#L736)、[龙鳞回调](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L187-L192)、[普通箱回调](../../../raw/current/scripts/prefabs/treasurechest.lua#L373-L378)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`upgrader` | `upgradetype = UPGRADETYPES.CHEST`、默认 `upgradevalue = 1`、挂 `chest_upgrader` 标签 | 主模拟；类型监听加/摘标签 | [[reference/components/upgrader]]；[赋值](../../../raw/current/scripts/prefabs/chestupgrade_stacksize.lua#L34-L35) |
| 组件：`inventoryitem`／`tradable`／`inspectable`／`hauntable` | `SetSinks(false)` 不沉；作祟只抛飞，不砸碎 | 主模拟（浮水 pristine 前） | [[reference/components/inventoryitem]]、[[reference/components/tradable]]、[[reference/components/hauntable]]；[构造](../../../raw/current/scripts/prefabs/chestupgrade_stacksize.lua#L5-L40) |
| 目标组件：`upgradeable`（两座宝箱） | CHEST 类型端：挂 `chest_upgradeable` 标签、`Upgrade` 计数并回调 | 默认 3 stage/5 次每段（宝箱均未改）；升级后类型置 nil | [[reference/components/upgradeable]]；[龙鳞端](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L264-L266)、[普通端](../../../raw/current/scripts/prefabs/treasurechest.lua#L400-L411) |
| 目标组件：`container`（两座宝箱） | `EnableInfiniteStackSize(true)` 解除每格堆叠上限 | 主模拟＋replica 同步 | [[reference/components/container]]；[实现](../../../raw/current/scripts/components/container.lua#L1573-L1588) |
| 关联 Prefab：`dragonflychest` | CHEST 升级消费端，首次升级改接锤击和复原回调 | 主模拟 | [[reference/prefabs/dragonflychest#升级与读档|龙鳞宝箱]]；[类型](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L264-L266)、[注册名](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L273-L274)、[OnUpgrade](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L151-L179) |
| 关联 Prefab：`treasurechest`（箱子） | 消费端之二（`MakeChest` 注册本体） | 主模拟的升级、拆毁与恢复 | [[reference/prefabs/treasurechest#注册与构造|箱子家族]]；[注册](../../../raw/current/scripts/prefabs/treasurechest.lua#L766)、[OnUpgrade](../../../raw/current/scripts/prefabs/treasurechest.lua#L312-L341) |
| 关联 FX：`chestupgrade_stacksize_taller_fx`／`chestupgrade_stacksize_fx` | 分别用于龙鳞箱和普通箱，6 帧后换装 | 仅道具升级生成 | [[reference/prefabs/junk_break_fx#注册与构造|升级特效]]、[龙鳞](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L159-L166)、[普通](../../../raw/current/scripts/prefabs/treasurechest.lua#L321-L331) |
| 资源：`anim/chestupgrade_stacksize.zip` | 本体 bank/build、动画 `idle` | 无皮肤 | [资产](../../../raw/current/scripts/prefabs/chestupgrade_stacksize.lua#L1-L3) |

## 常见陷阱与限制

- **消费端只有两座宝箱（限 UPGRADE 动作）**：`UPGRADETYPES.CHEST` 的 upgradeable 注册全库仅 `dragonflychest`（龙鳞宝箱，宿主文件拼写 `dragonfly_chest`）与 `treasurechest`（普通宝箱）两处——同文件其余箱柜（pandoraschest／minotaurchest／terrariumchest／sunkenchest）与 smartchest 等均未挂该类型；用于其他箱子不会失败，而是**动作系统根本不提供 UPGRADE 选项**（该限定只针对 UPGRADE 这条使用路径，升级件仍可被配方、作祟等其他系统消耗）。[龙鳞端](../../../raw/current/scripts/prefabs/dragonfly_chest.lua#L264-L266)、[普通端](../../../raw/current/scripts/prefabs/treasurechest.lua#L400-L411)
- **普通宝箱烧毁会摘升级类型，可重建焦堆有形成条件**：`regular_OnBurnt` 把 `upgradetype` 置 nil——但"烧成可重建焦堆"同样要过条件：超量堆叠折算 ≥ 15 组**且**按 6 块限额落料后仍有余货，才转成焦堆（`ConvertToCollapsed(inst, true, true)`），否则走默认烧毁残骸、没有堆可重建（[烧毁分支](../../../raw/current/scripts/prefabs/treasurechest.lua#L343-L364)）；焦堆重建回的是同一实例，无限堆叠保留但不再接受新升级。龙鳞宝箱不可燃烧、无烧毁分支；两座升级后的宝箱**超量堆叠锤毁**按[升级效果](#升级效果)的同套条件坍塌，重建回同一实例、升级状态不回退。区分"烧焦焦堆"（普通宝箱独有、摘类型、有形成条件）与"超量坍塌堆"（两座都有、保状态、同样有形成条件）。[坍塌与复原](../../../raw/current/scripts/prefabs/collapsedchest.lua#L54-L80)
- **无限堆叠 ≠ 无限格数**：升级改的是每格堆叠上限（`infinitestacksize`），槽位数量不变（仍是宝箱原槽位数）；判断容量相关断言时区分"格数"与"每格堆叠"。[堆叠实现](../../../raw/current/scripts/components/container.lua#L543-L546)
- **升级件不沉水，作祟不砸碎**：`SetSinks(false)` 让它漂在海上；作祟走 `MakeHauntableLaunchAndSmash`，只注册 `OnHauntLaunch` 抛飞回调（不砸碎），不能据 helper 名推断会毁掉升级件。[构造](../../../raw/current/scripts/prefabs/chestupgrade_stacksize.lua#L19-L37)
- **名称**：`STRINGS.NAMES.CHESTUPGRADE_STACKSIZE` 实显"弹性空间制造器"；"箱柜扩容升级"是派发单工作名，留作别名。[po](../../../raw/current/scripts/languages/chinese_s.po#L344299-L344302)

## 验证记录

- 源码审阅：2026-11-19 二轮复检修订，Steam buildid 26474873。实读 `chestupgrade_stacksize.lua` 全文、`upgrader.lua`／`upgradeable.lua` 全文、`dragonfly_chest.lua` 与 `treasurechest.lua` 升级相关段（OnUpgrade/换装/OnLoad/坍塌判定与限额落料/复原回调/回收/注册行）、`collapsedchest.lua` 全文（同一实例放回与 restoredfromcollapsed 推送）、`container.lua` 无限堆叠实现与 `DropEverythingUpToMaxStacks`/`RemoveItem_Internal` 拆块段、`recipes.lua` 本件配方与弹弓框配料行、`daywalker2.lua` 蓝图池段与共享掉落表、`wagstaff_machinery.lua` 蓝图掉落段、`lootdropper.lua` 随机、共享表与固定掉落和配方返料合并段、`staff_common.lua` 解构返料与事件、`tuning.lua` 蓝图数值与坍塌限额、`componentactions.lua` upgrader 分支、`actions.lua` UPGRADE、`player_common.lua` 玩家标签行、po 名称键（含 daywalker2）；"CHEST 类型注册仅两处"按全库 grep（`UPGRADETYPES.CHEST`）核过。未覆盖：两枚升级 FX 内部、两座宝箱坍塌全流程余项、`replica.container` 网络同步细节。2026-11-21，build `26474873` 定向核对残骸蓝图筛选与单抽。
- 游戏运行：未运行；27519578 引用迁移沿用。
返回 [[index/reference/prefabs/vault-celestial-hermit-index|宝库、天体、隐士与解锁道具（暂行索引）]]。
