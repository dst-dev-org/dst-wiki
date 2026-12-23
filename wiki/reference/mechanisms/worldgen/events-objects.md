---
title: 世界物件的随机损耗、点火与幽灵触发
created: 2026-12-12
updated: "2026-12-20"
type: mechanism
summary: 查奇遇物件如何随机损耗、墙体与燃烧脚本能否自动触发，以及眼骨拾取和墓地挖掘怎样决定幽灵数量与目标。
aliases: [random_damage, damagewalls, item_degrade, lightonfire, eyebone_ghost, graveyard_ghosts, 奇遇物品耐久, 矿工帽初始燃料, 挖完墓地刷鬼, 拾取眼骨刷鬼, 鬼魂跟随]
tags: [mechanism, worldgen, event, lifecycle]
dst_build: "steam-buildid:27519578"
sources:
  - map/static_layouts/small_boon.lua
  - map/traps.lua
  - scenarios/damagewalls.lua
  - scenarios/graveyard_ghosts.lua
  - components/scenariorunner.lua
  - worldgen_main.lua
  - map/level.lua
  - map/storygen.lua
  - map/object_layout.lua
  - map/boons.lua
  - scenarios/random_damage.lua
  - components/health.lua
  - components/finiteuses.lua
  - components/fueled.lua
  - prefabs/axe.lua
  - map/static_layouts/maxwellhome.lua
  - prefabs/hats.lua
  - scenarios/item_degrade.lua
  - prefabs/walls.lua
  - scenarios/lightonfire.lua
  - components/burnable.lua
  - debugcommands.lua
  - prefabs/gravestone.lua
  - prefabs/mound.lua
  - map/static_layouts/eyebone_grave.lua
  - prefabs/chester_eyebone.lua
  - map/static_layouts/dev_graveyard.lua
  - map/layouts.lua
  - scenarios/eyebone_ghost.lua
  - components/inventory.lua
  - components/inventoryitem.lua
  - components/workable.lua
  - prefabs/ghost.lua
  - brains/ghostbrain.lua
reliability: verified
validation: source-reviewed
status: active
---

# 世界物件的随机损耗、点火与幽灵触发

## 快速判断

- **职责与适用**　查主模拟中物件生成后的一次性变化，以及等待拾取或挖掘的场景。先分清[奇遇区域](../../../../raw/current/scripts/map/static_layouts/small_boon.lua#L57-L77)、[墓地陷阱](../../../../raw/current/scripts/map/traps.lua#L4-L5)和仅在其他布局或调试路径可接的脚本。
- **优先使用**　先沿 [[reference/mechanisms/worldgen/events-starts#从布局到回调|从布局到回调]] 确认宿主得到 `scenario`。查伤损看 `OnCreate`，查幽灵看 `OnLoad` 在谁身上装了监听。
- **重要副作用**　[damagewalls](../../../../raw/current/scripts/scenarios/damagewalls.lua#L1-L16) 搜索半径达 1000，能波及布局外的墙。墓地则在[最后一次完工时重扫](../../../../raw/current/scripts/scenarios/graveyard_ghosts.lua#L38-L47)，启用幽灵时刷鬼位置可能超出初始监听集合。
- **修改边界**　[[reference/components/scenariorunner|场景执行器]] 的 [ClearScenario](../../../../raw/current/scripts/components/scenariorunner.lua#L35-L53) 只负责摘组件和调用可选的清理函数。它不撤销已写入的生命、耐久或燃烧状态，也不会替脚本逐个移除跨实体监听。

## 关键流程

### 奇遇与陷阱怎样选到宿主

[生成入口](../../../../raw/current/scripts/worldgen_main.lua#L402-L404) 在选好任务后执行 `AddSetPeices` 再分配布局。`traps` 未设 `never` 时[尝试抽一次](../../../../raw/current/scripts/worldgen_main.lua#L348-L350)，`boons` 未设 `never` 时按倍率决定[尝试次数](../../../../raw/current/scripts/worldgen_main.lua#L368-L373)。二者各从自己导出的 `Sandbox` 表取候选。

- [第一次抽区域](../../../../raw/current/scripts/worldgen_main.lua#L263-L282)若抽到 `Rare` 且随机值小于 0.98，或抽到空表，便去掉该区域重抽一次。第二次只检查非空，因此也可能从空区域改抽到 `Rare`。不能直接把 2% 当成墓地出现概率。
- [区域筛选与登记](../../../../raw/current/scripts/worldgen_main.lua#L285-L315)需要有合适任务，`Any` 与 `Rare` 都放宽背景地皮限制。候选先排除 [level_set_piece_blocker](../../../../raw/current/scripts/map/level.lua#L152-L158)，再由 [ChooseSetPieces](../../../../raw/current/scripts/map/level.lua#L187-L213) 分配到任务。[挑节点](../../../../raw/current/scripts/map/storygen.lua#L222-L260)还要避开入口、空白和不可通行房间等。没有合适节点时可能打印警告后中断该任务的这组分配。
- 按名解析时，[LayoutForDefinition](../../../../raw/current/scripts/map/object_layout.lua#L145-L167) 能从陷阱、奇遇等表取布局副本。`Dev Graveyard` 是[陷阱 Rare 成员](../../../../raw/current/scripts/map/traps.lua#L40-L60)，`small_boon` 则被 [Any 和 Rare 中不同具名奇遇](../../../../raw/current/scripts/map/boons.lua#L158-L185)复用。两者都是条件候选，仍须完成实际放置。

### 随机损耗跟随区域里的哪件物品

`small_boon` 把 `random_damage` 写在 `item_area`，旁边 `resource_area` 的属性为空。以 [WoodBoon](../../../../raw/current/scripts/map/boons.lua#L4-L24) 为例，非万圣夜时物品区从 `shovel`、`axe` 中抽一件，资源区给 `log`。活动分支则换成另一组内容。[区域展开](../../../../raw/current/scripts/map/object_layout.lua#L187-L223)对字符串结果逐个携带区域属性，然后[清掉已配置的区域键](../../../../raw/current/scripts/map/object_layout.lua#L230-L242)。因此损耗脚本随物品区结果走。若改用带自身 `properties` 的表项，要检查该分支的数组长度判断，只有字符串键的区域属性会被表项属性替换。

[首次执行 random_damage](../../../../raw/current/scripts/scenarios/random_damage.lua#L2-L20) 按下表自上而下命中第一项便停止。百分比表示传给 `math.random` 的上下界相对哪个最大值计算，非连续比例采样。没有对应组件便不改数值。

| 先后 | 计算与写入 | 核对重点 |
|---|---|---|
| 1　`health` | 在 `−0.75 × maxhealth` 到 0 间抽**增量**，以 `DoDelta(增量, 0, "dev")` 处理 | 叠加到当前生命，未保底。重定向、无敌、传送、吸收、单次伤害上限等都可能改变结果。[实际结算](../../../../raw/current/scripts/components/health.lua#L624-L643) |
| 2　`finiteuses` | 以 `total` 的 10%–75% 为边界，至少为 1，赋给 `current` | 这是覆盖剩余次数。字段[仍有关联回调](../../../../raw/current/scripts/components/finiteuses.lua#L1-L20)，但没有调用 [SetUses](../../../../raw/current/scripts/components/finiteuses.lua#L64-L77) 发出其 `percentusedchange`。 |
| 3、4　`condition`、`armor` | 都取各自 `maxcondition` 的 10%–75%，前者写 `current`，后者写 `condition` | 两个分支使用不同字段。脚本出现 `condition` 分支本身不足以证明当前有这种宿主。 |
| 5　`fueled` | 取 `maxfuel` 的 10%–75%，写 `currentfuel` | 会走[字段回调](../../../../raw/current/scripts/components/fueled.lua#L74-L80)及其[绑定](../../../../raw/current/scripts/components/fueled.lua#L112-L113)，没有显式调用 `InitializeFuelLevel`。 |

例如抽中[普通斧头](../../../../raw/current/scripts/prefabs/axe.lua#L291)，[工厂参数](../../../../raw/current/scripts/prefabs/axe.lua#L38-L44)没有禁用次数。非 `quagmire` 模式下[主模拟创建 finiteuses 并填满](../../../../raw/current/scripts/prefabs/axe.lua#L96-L116)，场景随后才重写剩余次数。调试时可对照 `current` 与 `total`，别只监听使用事件。

## 典型接入

### 给矿工帽设起始燃料，或单独处理墙与火

- **起始燃料**　[MaxwellHome 的矿工帽](../../../../raw/current/scripts/map/static_layouts/maxwellhome.lua#L4428-L4436) 带 `item_degrade`，选用边界见 [[reference/mechanisms/worldgen/events-starts#王座镜头需要有效的本地目标|王座所在布局]]。[MakeHat 传入 miner](../../../../raw/current/scripts/prefabs/hats.lua#L8305)，按[名称拼接](../../../../raw/current/scripts/prefabs/hats.lua#L19-L20)、[构造函数选择](../../../../raw/current/scripts/prefabs/hats.lua#L7058-L7060)和[返回注册](../../../../raw/current/scripts/prefabs/hats.lua#L7282)得到 `minerhat`。主模拟[初始化燃料](../../../../raw/current/scripts/prefabs/hats.lua#L763-L778)后，[item_degrade](../../../../raw/current/scripts/scenarios/item_degrade.lua#L1-L23) 在 `OnCreate` 以 `maxfuel` 的 40%–60% 为边界取值，再调 [InitializeFuelLevel](../../../../raw/current/scripts/components/fueled.lua#L289-L301)。该方法比较前后分段，跨段时调可选 `sectionfn` 并发 `onfueldsectionchanged`。脚本还导出空 `OnLoad` 和 `OnDestroy`，所以执行器可留存，正常读档靠 [hasrunonce](../../../../raw/current/scripts/components/scenariorunner.lua#L8-L23) 避免重掷。
- **附近墙体**　[damagewalls.OnCreate](../../../../raw/current/scripts/scenarios/damagewalls.lua#L1-L28) 以宿主坐标搜索，收集 `wall` 标签实体，对每个有 `health` 的目标分别走表中第一行的增量逻辑。宿主本身不必是墙。原版[墙标签](../../../../raw/current/scripts/prefabs/walls.lua#L287)和[半血初始化](../../../../raw/current/scripts/prefabs/walls.lua#L340-L345)说明为何不能承诺受损后仍至少有四分之一生命。
- **点火**　[lightonfire.OnCreate](../../../../raw/current/scripts/scenarios/lightonfire.lua#L1-L11) 只尝试对宿主的 `burnable` 无参调用 `Ignite`。[已在燃烧或有 fireimmune](../../../../raw/current/scripts/components/burnable.lua#L352-L354)时不进入点燃分支。进入后[停止阴燃、置燃烧、发 onignite 和调用回调](../../../../raw/current/scripts/components/burnable.lua#L369-L385)，还可能按组件配置启动耗燃料或传播。它和墙体脚本都没导出 `OnLoad`，首次正常执行即清场。

本版 Lua 未检出点名挂载 `damagewalls` 或 `lightonfire` 的原版布局或 Prefab。可追踪[调试入口 d_spawn_ds](../../../../raw/current/scripts/debugcommands.lua#L648-L664) 如何在生成宿主后按传入名称挂脚本。测试时应隔离附近墙体及可燃物，清场不会还原现场。

### 拾眼骨与挖墓地分别怎样刷幽灵

两者都以宿主为中心，在半径 20 内找带 `grave` 且有 `mound` 的实体，用 `mound` 引用作键去重。[墓碑](../../../../raw/current/scripts/prefabs/gravestone.lua#L229-L252)在主模拟创建这个子实体。[坟墓](../../../../raw/current/scripts/prefabs/mound.lua#L197-L202)带一次 `DIG` 的 `workable`。这里的半径按世界坐标计算，搜索不限制布局归属。

| 步骤 | `eyebone_ghost` 拾取 | `graveyard_ghosts` 挖掘 |
|---|---|---|
| 入口 | [eyebone_grave](../../../../raw/current/scripts/map/static_layouts/eyebone_grave.lua#L57-L78)把脚本挂在 `chester_eyebone`。本版 Lua 未检出按此路径装入该布局的入口。[眼骨](../../../../raw/current/scripts/prefabs/chester_eyebone.lua#L252-L255)本身有 `inventoryitem`。 | [Dev Graveyard](../../../../raw/current/scripts/map/static_layouts/dev_graveyard.lua#L185-L194)把它挂在墓志铭为 Kevin 的 `gravestone`。另见 [MaxwellHome 的 maxwelllight_area](../../../../raw/current/scripts/map/static_layouts/maxwellhome.lua#L1718-L1726)，该键未列在[这份区域映射](../../../../raw/current/scripts/map/layouts.lua#L616-L630)中，未核实能生成对应宿主。 |
| 装监听 | [OnLoad](../../../../raw/current/scripts/scenarios/eyebone_ghost.lua#L30-L36)保存[搜索快照](../../../../raw/current/scripts/scenarios/eyebone_ghost.lua#L1-L11)，监听眼骨自身 `onpickup`。不要求坟墓还可挖。 | [OnLoad](../../../../raw/current/scripts/scenarios/graveyard_ghosts.lua#L51-L60)只保留有 `workable` 的坟墓。宿主逐个监听这些子实体的 `workfinished`。初始集合为空时没有事件驱动结算。 |
| 事件与生成 | [物品栏接收路径](../../../../raw/current/scripts/components/inventory.lua#L1051-L1060)调用 [OnPickup](../../../../raw/current/scripts/components/inventoryitem.lua#L447-L459)，事件带 `owner`，发生在后续分配栏位之前。仅启用幽灵时[按缓存逐个生成](../../../../raw/current/scripts/scenarios/eyebone_ghost.lua#L14-L28)，取各坟墓届时的坐标。 | [OnGraveDug](../../../../raw/current/scripts/scenarios/graveyard_ghosts.lua#L38-L47)读取 `worker`，移除该监听和集合条目。只在删除后集合变空时[重新搜索](../../../../raw/current/scripts/scenarios/graveyard_ghosts.lua#L1-L10)，这次不筛 `workable`，仅启用幽灵时按[新集合逐个生成](../../../../raw/current/scripts/scenarios/graveyard_ghosts.lua#L13-L32)。 |
| 清理 | 生成调用返回后清场，[OnDestroy](../../../../raw/current/scripts/scenarios/eyebone_ghost.lua#L39-L43)撤销拾取监听。 | 完成生成检查后清场。[OnDestroy 为空](../../../../raw/current/scripts/scenarios/graveyard_ghosts.lua#L63-L71)，中途换场景时需另行清理尚未完工的监听。 |

[workable 的结算顺序](../../../../raw/current/scripts/components/workable.lua#L162-L166) 是先执行 `onfinish` 再发 `workfinished`。因此最后一座坟的[移除工作组件、自身出鬼或掉落判定](../../../../raw/current/scripts/prefabs/mound.lua#L70-L85)在场景重扫之前。已挖过但仍挂在墓碑上的坟墓也可成为重扫落点。调试数量时要把坟墓自身的生成与场景生成分开记录。

关闭 `TUNING.GHOST_ENABLED` 不影响眼骨的缓存、墓地的重扫或两者的场景清理。启用时，两条路径才每处尝试生成一只 `ghost`，1 秒后若幽灵有 Brain 则写 `brain.followtarget`，分别取拾取者和最后一名完工者。[普通幽灵](../../../../raw/current/scripts/prefabs/ghost.lua#L307)在[主模拟安装](../../../../raw/current/scripts/prefabs/ghost.lua#L79-L85)的是 [ghostbrain](../../../../raw/current/scripts/prefabs/ghost.lua#L8)。[跟随目标检查](../../../../raw/current/scripts/brains/ghostbrain.lua#L17-L32)可因失效、不可见、离场、缺生命组件、死亡或超距而清空目标，再寻找候选。[Follow 行为](../../../../raw/current/scripts/brains/ghostbrain.lua#L52-L59)使用这个字段，写入并不保证持续追随。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。眼骨拾取和墓地末次完工都在启用幽灵时才逐点生成，关闭幽灵仍保留缓存、重扫及场景清理。仅静态核对，未实机测试。
- 源码审阅　2026-12-12，Steam build 26797476。核对奇遇与陷阱抽取、六种脚本及宿主、事件和组件消费。在 scripts 下检索 Lua 的脚本名、布局路径、`scenariorunner` 与 `SetScript`，复查区域展开及按参数选脚本的入口。
- 未覆盖　引擎和外部模组注入、具体地图落点、失效坟墓引用的异常表现以及多人同时操作。
- 游戏运行　未运行游戏。

返回 [[index/reference/mechanisms/worldgen/index|世界生成与场景脚本]]。
