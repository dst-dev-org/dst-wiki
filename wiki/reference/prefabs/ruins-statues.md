---
title: "远古雕像（遗迹采掘与刷新）"
created: "2026-11-26"
updated: "2026-12-20"
type: prefab
summary: "遗迹中的远古雕像采尽会掉铥矿。原版带宝石型另掉嵌入的宝石，无宝石型另掉噩梦燃料。梦魇狂暴时采尽可能放出梦魇生物，遗迹重置检查时名册为空的刷新宿主会原位补生。"
aliases: ["远古雕像", "遗迹雕像", "废墟雕像", "远古雕像怎么挖", "遗迹雕像掉什么宝石", "遗迹雕像怎么刷新", "ruins_statue_head", "ruins_statue_head_nogem", "ruins_statue_mage", "ruins_statue_mage_nogem", "ruins_statue_head_spawner", "ruins_statue_head_nogem_spawner", "ruins_statue_mage_spawner", "ruins_statue_mage_nogem_spawner", "ruins_statue_head_ruinsrespawner_inst", "ruins_statue_head_nogem_ruinsrespawner_inst", "ruins_statue_mage_ruinsrespawner_inst", "ruins_statue_mage_nogem_ruinsrespawner_inst"]
tags: [prefab, worldgen, loot, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/statueruins.lua", "prefabs/ruinsrespawner.lua", "components/objectspawner.lua", "components/retrofitcavemap_anr.lua", "components/workable.lua", "components/lootdropper.lua", "components/worldstate.lua", "components/finiteuses.lua", "prefabs/atrium_gate.lua", "prefabs/pickaxe.lua", "entityscript.lua", "mainfunctions.lua", "gamelogic.lua", "scheduler.lua", "map/tasks/ruins.lua", "map/rooms/cave/ruins.lua", "map/layouts.lua", "map/static_layout.lua", "map/object_layout.lua", "map/graphnode.lua", "map/static_layouts/brokenaltar.lua", "prefablist.lua", "actions.lua", "bufferedaction.lua", "util.lua", "componentutil.lua", "standardcomponents.lua", "fx.lua", "prefabs/nightmarecreature.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 远古雕像（遗迹采掘与刷新）

## 快速判断

- 遗迹的远古雕像是可采掘的固定物件，有小型头像与大型法师像，各有带宝石和无宝石注册。查怎么挖、掉哪颗宝石见[采掘与掉落](#采掘与掉落)。同名的[[reference/prefabs/atrium-landmarks#远古雕像|中庭远古雕像]]是另一组注册。[雕像构造](../../../raw/current/scripts/prefabs/statueruins.lua#L239-L252) · [四种本体](../../../raw/current/scripts/prefabs/statueruins.lua#L343-L346)
- 查布局和重置用[生成、重置与存档](#生成重置与存档)。布局放 `*_spawner`，它创建的无网络宿主以 `*_ruinsrespawner_inst` 保存。由宿主补生要等重置检查，直接创建雕像本体只接雕像自己的组件。[本体组件](../../../raw/current/scripts/prefabs/statueruins.lua#L278-L306) · [两层工厂](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L84-L103)
- 挖尽先结算掉落并播岩石碎裂，再按完成时的梦魇狂暴状态掷骰，最后移除雕像。刷新前的清障也可以触发可工作物件自己的完成回调。[完成回调](../../../raw/current/scripts/prefabs/statueruins.lua#L139-L150) · [清障](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L15-L26) · [工作完成判定](../../../raw/current/scripts/components/workable.lua#L145-L166)

## 注册与构造

`prefablist.lua` 加载 `statueruins`，下表四行各列一个雕像本体、一个世界生成入口和一个存档宿主。`Inst` 与 `WorldGen` 分别拼接 `_ruinsrespawner_inst`、`_spawner`。四个本体在网络端分界前均覆写名称键为 `ancient_statue`，简中显示「远古雕像」。两个后缀工厂创建的宿主是 `CLASSIFIED` 非联网实体，内部注册用后缀区分。[加载入口](../../../raw/current/scripts/prefablist.lua#L1247) · [拼名工厂](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L84-L100) · [宿主构造](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L52-L66) · [名称覆写](../../../raw/current/scripts/prefabs/statueruins.lua#L268-L275) · [显示名取值](../../../raw/current/scripts/entityscript.lua#L687-L692) · [简中译名](../../../raw/current/scripts/languages/chinese_s.po#L341405-L341407)

| 本体注册 | 世界生成入口 | 存档宿主 | 工厂与差异 |
|---|---|---|---|
| `ruins_statue_head` | `ruins_statue_head_spawner` | `ruins_statue_head_ruinsrespawner_inst` | `gem(true)`，带宝石小头像。[本体](../../../raw/current/scripts/prefabs/statueruins.lua#L343) · [宿主派生](../../../raw/current/scripts/prefabs/statueruins.lua#L347) |
| `ruins_statue_head_nogem` | `ruins_statue_head_nogem_spawner` | `ruins_statue_head_nogem_ruinsrespawner_inst` | `nogem(true)`，无宝石小头像。[本体](../../../raw/current/scripts/prefabs/statueruins.lua#L344) · [宿主派生](../../../raw/current/scripts/prefabs/statueruins.lua#L348) |
| `ruins_statue_mage` | `ruins_statue_mage_spawner` | `ruins_statue_mage_ruinsrespawner_inst` | `gem()`，带宝石大型法师像。[本体](../../../raw/current/scripts/prefabs/statueruins.lua#L345) · [宿主派生](../../../raw/current/scripts/prefabs/statueruins.lua#L349) |
| `ruins_statue_mage_nogem` | `ruins_statue_mage_nogem_spawner` | `ruins_statue_mage_nogem_ruinsrespawner_inst` | `nogem()`，无宝石大型法师像。[本体](../../../raw/current/scripts/prefabs/statueruins.lua#L346) · [宿主派生](../../../raw/current/scripts/prefabs/statueruins.lua#L350) |

## 采掘与掉落

1. 四个本体在主模拟安装 `workable`，选择 `ACTIONS.MINE`，初始为 `TUNING.MARBLEPILLAR_MINE` 的 10 点工作量。`MINE` 按所用工具、工作者效率及其倍率计算本次作业量，余量严格低于总量的三分之二、三分之一时换 `hit_med`、`hit_low`，优先取低档。普通镐给 `MINE` 配置基础耐久消耗 1，缓冲动作返回成功且工具仍有效才通知工具组件扣用量。[作业配置](../../../raw/current/scripts/prefabs/statueruins.lua#L286-L290) · [常量](../../../raw/current/scripts/tuning.lua#L861) · [动画阈值](../../../raw/current/scripts/prefabs/statueruins.lua#L128-L136) · [作业量](../../../raw/current/scripts/actions.lua#L1694-L1736) · [镐](../../../raw/current/scripts/prefabs/pickaxe.lua#L101-L109) · [动作成功后处理](../../../raw/current/scripts/bufferedaction.lua#L22-L36) · [有限用量](../../../raw/current/scripts/components/finiteuses.lua#L101-L113)
2. 按原版初始化，带宝石型从绿、红、蓝、黄、橙、紫六种等权抽一颗。`SetGemmed` 设置可见宝石符号和实例掉落，固定一块铥矿与所见的宝石。无宝石型的共享表固定一块铥矿与一份噩梦燃料。两支均另掷一次基础 5% 的铥矿机会，有有效的最后工作者时按 `LootDropperChance` 修正。[六色候选](../../../raw/current/scripts/prefabs/statueruins.lua#L43-L50) · [等权取项](../../../raw/current/scripts/util.lua#L259-L277) · [带宝石设置](../../../raw/current/scripts/prefabs/statueruins.lua#L194-L198) · [两支初始化](../../../raw/current/scripts/prefabs/statueruins.lua#L311-L332) · [无宝石表](../../../raw/current/scripts/prefabs/statueruins.lua#L53-L57) · [概率与固定掉落结算](../../../raw/current/scripts/components/lootdropper.lua#L163-L239)
3. 工作归零时 `workable` 已记下工作者，再调雕像的完成回调。它先 `DropLoot`，再生成设为岩石材质的 `collapse_small`。仅当世界的 `isnightmarewild` 为真才掷基础 30% 的生怪判定。通过后另掷基础 50% 来选 `nightmarebeak`，否则选 `crawlingnightmare`。两次 `TryLuckRoll` 分用雕像生怪和选尖喙的运气公式。最后雕像移除。[工作回调顺序](../../../raw/current/scripts/components/workable.lua#L145-L166) · [雕像完成回调](../../../raw/current/scripts/prefabs/statueruins.lua#L139-L150) · [世界状态](../../../raw/current/scripts/components/worldstate.lua#L108-L113) · [30% 基础值](../../../raw/current/scripts/tuning.lua#L9424) · [两种运气公式](../../../raw/current/scripts/componentutil.lua#L2171-L2177) · [掷骰](../../../raw/current/scripts/componentutil.lua#L2237-L2250)

带宝石雕像把当前宝石写成 `data.gem`。读档先按保存的本体注册构造，若有 `data.gem` 再调用 `SetGemmed`，把外观和实例掉落一同恢复。若人为给 `_nogem` 本体的存档填入合法宝石键，`SetGemmed` 设置实例掉落时会保留初始化挂接的共享表。采尽时两套叠加，固定两块铥矿、一份噩梦燃料与该宝石，另独立掷两次基础 5% 的铥矿机会。[本体存读](../../../raw/current/scripts/prefabs/statueruins.lua#L217-L224) · [读档构造顺序](../../../raw/current/scripts/mainfunctions.lua#L464-L503) · [共享表挂接](../../../raw/current/scripts/prefabs/statueruins.lua#L323-L330) · [实例掉落设置](../../../raw/current/scripts/prefabs/statueruins.lua#L194-L198) · [两个字段](../../../raw/current/scripts/components/lootdropper.lua#L26-L34) · [叠加结算](../../../raw/current/scripts/components/lootdropper.lua#L202-L239)

雕像的采掘只设初始余量，沿用 `workable.savestate = false`，原版读档按初始余量构造。[作业配置](../../../raw/current/scripts/prefabs/statueruins.lua#L286-L290) · [默认存档开关](../../../raw/current/scripts/components/workable.lua#L27-L35) · [存读余量](../../../raw/current/scripts/components/workable.lua#L106-L121)

## 生成、重置与存档

### 布局入口与首次生成

- 洞穴 `SacredDanger` 任务以 `BGSacred` 为背景房间。其 `distributeprefabs` 列出四个 `*_spawner`，头像与法师两类均为带宝石权重 `.1`、无宝石 `.2`。破损祭坛房间还固定引用 `BrokenAltar` 布局，样本放两个带宝石入口，分别对应头像和法师。分布权重与静态点位各有入口。[遗迹任务](../../../raw/current/scripts/map/tasks/ruins.lua#L156-L167) · [背景布点](../../../raw/current/scripts/map/rooms/cave/ruins.lua#L385-L417) · [房间选择布局](../../../raw/current/scripts/map/rooms/cave/ruins.lua#L372-L380) · [布局登记](../../../raw/current/scripts/map/layouts.lua#L835-L838) · [两个静态点](../../../raw/current/scripts/map/static_layouts/brokenaltar.lua#L100-L118)
- `*_spawner` 工厂创建宿主，把同一实体的 prefab 名设为 `*_ruinsrespawner_inst`，标记 `resetruins` 并排零延时任务。引擎保留工厂写过的名字，之后按 `self.prefab` 保存。[世界生成工厂](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L88-L100) · [保留工厂改名](../../../raw/current/scripts/mainfunctions.lua#L387-L397) · [实体存档名](../../../raw/current/scripts/entityscript.lua#L248-L254)
- `BrokenAltar` 的两个雕像点没有 `data` 或 `id`。布局转换传递点位属性，生成记录只在属性提供对应字段时写入。`PopulateWorld` 同步用 `SpawnSaveRecord` 创建宿主、设置坐标并登记到 `newents`。缺 `data` 时宿主的 `OnLoad` 保留工厂刚设的标记，接着同步的 `LoadPostPass` 在该位置生成雕像并消耗标记。零延时任务最早在下一 tick 执行，此时标记已清。运行时直接 `SpawnPrefab` 创建 `*_spawner` 时，由排队任务在执行时的宿主位置完成首次生成。[两个点位](../../../raw/current/scripts/map/static_layouts/brokenaltar.lua#L100-L118) · [对象属性](../../../raw/current/scripts/map/static_layout.lua#L93-L110) · [属性传递](../../../raw/current/scripts/map/object_layout.lua#L481) · [记录选填字段](../../../raw/current/scripts/map/graphnode.lua#L204-L228) · [创建、设位与登记](../../../raw/current/scripts/mainfunctions.lua#L464-L503) · [实体加载回调](../../../raw/current/scripts/entityscript.lua#L2019-L2020) · [同步加载](../../../raw/current/scripts/gamelogic.lua#L613-L629) · [宿主标记与后置检查](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L33-L49) · [调度入口](../../../raw/current/scripts/entityscript.lua#L1555-L1560) · [至少下一 tick](../../../raw/current/scripts/scheduler.lua#L276-L285)

### 遗迹重置与读档

- 中庭大门完成过载爆炸时向世界发 `resetruins`。宿主收到后记标记，排 0 至不足 0.75 秒的尝试。任务执行时标记仍在且 `objectspawner.objects` 为空，才在出生点半径 1 内查找排除 `INLIMBO` 的实体，对有 `workable` 且动作非 `NET` 的目标调用 `Destroy(v)`，再按最初的本体注册生成新雕像，登记并设位。`Destroy` 自身还检查 `CanBeWorked()`。带宝石的新雕像重新抽宝石，宿主醒着才额外播一层 `statue_transition`。检查时名册若仍有雕像，例如只挖了一部分、实体仍在，本次略过清障和补生，仍会清掉重置标记。[过载爆炸](../../../raw/current/scripts/prefabs/atrium_gate.lua#L397-L416) · [监听与排程](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L65-L75) · [清障、生成与消耗标记](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L13-L33) · [Destroy 前置检查](../../../raw/current/scripts/components/workable.lua#L73-L76) · [带宝石初始化](../../../raw/current/scripts/prefabs/statueruins.lua#L311-L320) · [重生效果](../../../raw/current/scripts/prefabs/statueruins.lua#L336-L340)
- 共用名册规则见[[reference/components/objectspawner#关键流程|对象登记与 GUID 恢复]]与[[reference/components/objectspawner#原版-ruinsrespawner宿主补齐移除登记与遗迹重置|遗迹宿主的移除登记]]。此族的四个构造调用均未传启用换体接管的第三参数。雕像采尽调用 `Remove()`，宿主在 `onremove` 回调中退登记。下一次重置检查若遇到空名册，才在原位补生。名册保存 GUID 引用，宿主另存 `resetruins` 标记。加载后置阶段先尝试从 `newents` 恢复名册及移除监听。宿主仍有待处理的 `resetruins` 标记才会检查，名册为空才在原位生成雕像。标记可从存档恢复，也可由 `*_spawner` 工厂在无 `data` 的布局首生中留下。手工只生成 `_ruinsrespawner_inst` 会得到空名册宿主，首次生成的标记和零延时任务由 `_spawner` 分支设置。[此族调用](../../../raw/current/scripts/prefabs/statueruins.lua#L347-L350) · [采尽移除](../../../raw/current/scripts/prefabs/statueruins.lua#L150) · [移除事件](../../../raw/current/scripts/entityscript.lua#L1747-L1753) · [退登记](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L1-L9) · [宿主保存与恢复](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L36-L49) · [构造和换体开关](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L62-L77) · [GUID 读写](../../../raw/current/scripts/components/objectspawner.lua#L7-L34) · [后置读档顺序](../../../raw/current/scripts/entityscript.lua#L1972-L1983) · [首次生成分支](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L88-L100)
- 洞穴旧档修补还有直接创建 `_ruinsrespawner_inst` 的入口。`retrofit_heartoftheruins_statuechessrespawners` 为真时先清标记，再针对四个雕像注册搜索现有实体，为匹配雕像创建同位置宿主并 `TakeOwnership` 原雕像，沿用它的宝石和当时状态。[修补门禁](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L719-L723) · [四个注册](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L463-L471) · [动态拼名与接管](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L236-L246)

## 关联机制导航

| 对象 | 雕像或宿主如何使用 | 入口 |
|---|---|---|
| `workable`、`lootdropper` | 本体主模拟挂载，分别负责采掘和完工掉落。大理石出现在加载依赖与图鉴依赖过滤清单中，各变体的掉落配置见[采掘与掉落](#采掘与掉落)。 | [[reference/components/workable#关键接口]]、[[reference/components/lootdropper#关键接口]] · [依赖声明](../../../raw/current/scripts/prefabs/statueruins.lua#L14-L40) · [组件安装](../../../raw/current/scripts/prefabs/statueruins.lua#L286-L295) |
| `inspectable`、`stalkerinspectable` | 两种检视在本体主模拟安装，后者给小型和大型分别使用 `ruins_statue_head`、`ruins_statue_mage` 的检视键。共同显示名仍由 `ancient_statue` 覆写。 | [[reference/components/inspectable#关键接口]]、[[reference/components/stalkerinspectable#关键接口]] · [实际挂载](../../../raw/current/scripts/prefabs/statueruins.lua#L268-L284) |
| `hauntable`、`roseinspectable` | `MakeHauntableWork` 安装作祟组件，不消耗工作量，空回调返回 `false`。玫瑰残影 helper 安装 `roseinspectable` 并配置强制诱导冷却，激活时生成 `nightmarefuel`，已开对应技能并通过运气判定则升级为 `horrorfuel`。 | [[reference/components/hauntable#关键接口]]、[[reference/components/roseinspectable#关键接口]] · [本体接线](../../../raw/current/scripts/prefabs/statueruins.lua#L297-L298) · [作祟实现](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) · [残影分支与配置](../../../raw/current/scripts/componentutil.lua#L616-L645) |
| `nightmarephase`、`lightdirty` | 主模拟监看梦魇相位，`wild` 半径目标 4 并切 `_night` 与辉光，`warn` 或 `dawn` 目标 2，其余为 0。初始化和休眠时立即更新，醒着的相位变动排不足 2 秒延迟。客户端监听 `lightdirty` 并按网络值插值。非即时且 `_night` 后缀翻转时工厂另外播两层转换特效。 | [阶段和排程](../../../raw/current/scripts/prefabs/statueruins.lua#L153-L190) · [灯光和客户端监听](../../../raw/current/scripts/prefabs/statueruins.lua#L254-L275) · [插值](../../../raw/current/scripts/prefabs/statueruins.lua#L63-L86) · [两层特效](../../../raw/current/scripts/prefabs/statueruins.lua#L89-L102) |
| `objectspawner` | 两个宿主工厂共同安装，首次生成或读档恢复后登记雕像，后续移除由宿主退登记。 | [[reference/components/objectspawner#关键接口]] · [工厂接线](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L62-L75) |
| `statue_transition`、`statue_transition_2`、`collapse_small` | 相位变化可生成两层，刷新回调只用 `statue_transition`，采尽用岩石碎裂。 | [[reference/prefabs/icespike_fx_1#关联机制导航]]、[[reference/prefabs/collapse_big#注册与构造]] · [转换 FX 定义](../../../raw/current/scripts/fx.lua#L510-L526) · [矿掘碎裂](../../../raw/current/scripts/prefabs/statueruins.lua#L139-L147) · [刷新回调](../../../raw/current/scripts/prefabs/statueruins.lua#L336-L340) |
| 铥矿、宝石、噩梦燃料、`nightmarebeak`、`crawlingnightmare` | 掉落和现场生成分别按采掘完成分支判定。梦魇生物的工厂入口见源码。 | [[reference/prefabs/thulecite#获取|铥矿的其他来源]] · [掉落与生怪](#采掘与掉落) · [梦魇生物定义](../../../raw/current/scripts/prefabs/nightmarecreature.lua#L279-L290) |
| 雕像资源 | 小型用 `statue_ruins_small`，大型用 `statue_ruins`，带宝石贴图分别查对应 `_gem` build，四种本体共用 `statue_ruins.png` 地图图标。`OnEntityWake` 只给小像安装，用于浮空嗡鸣。 | [资源声明](../../../raw/current/scripts/prefabs/statueruins.lua#L4-L11) · [外观和图标](../../../raw/current/scripts/prefabs/statueruins.lua#L239-L248) · [宝石符号](../../../raw/current/scripts/prefabs/statueruins.lua#L194-L198) · [苏醒声音](../../../raw/current/scripts/prefabs/statueruins.lua#L201-L214) · [小像挂载](../../../raw/current/scripts/prefabs/statueruins.lua#L300-L304) |

## 常见陷阱与限制

- 采尽时用世界的狂暴标记，雕像自身的夜态后缀可以延迟改变。看到夜态或灯亮时，应按完成当下的世界状态判断是否会掷生怪骰。[阶段延迟](../../../raw/current/scripts/prefabs/statueruins.lua#L153-L190) · [完成门禁](../../../raw/current/scripts/prefabs/statueruins.lua#L145-L150) · [状态更新](../../../raw/current/scripts/components/worldstate.lua#L108-L113)
- 重置门禁检查宿主登记，不按同名实体或目视空地去重。只在宿主附近另放同款、且未登记进去时，它仍可能进入半径 1 的 `Destroy` 清障，走自己的采尽回调。已经消耗的重置标记也不会因稍后移除雕像而再次生效。[名册门禁与清障](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L13-L33) · [移除退登记](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L1-L9) · [作业完成](../../../raw/current/scripts/components/workable.lua#L73-L76)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。MakeHauntableWork 注册返回假的空回调，不消耗工作量。仅静态核对，未实机测试。
- 2026-11-26，按 Steam build `26474873` 的源码和同版注册清单核验四本体、八个宿主入口、简中显示名、掉落与相位门禁、洞穴布局和旧档修补样本、重置和后置读档顺序。关联组件核验至本组接线和已说明的消费分支。
- 未实跑游戏。布局核到房间与静态样本，未枚举全部布点、种子下的实际数量或旧档修补标记的所有来源。未展开梦魇生物 AI、资源包内容或其他刷新家族行为。

返回 [[index/reference/prefabs/landmark-ruins-and-relics-index|遗迹机关、雕像与遗骨]]。
