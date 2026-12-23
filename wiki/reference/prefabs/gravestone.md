---
title: "墓碑（gravestone）"
created: 2026-11-17
updated: "2026-12-20"
type: prefab
summary: "原版墓碑（gravestone）世界设施：按世界日期与温蒂技能概率绑定小幽灵、可装饰成恶花墓；GRAVEDIG 动作先让挖墓工具存档降阶、再让墓碑播滑落动画并延时销毁，两步都不产出 dug_gravestone（该库存态已核注册与反向部署，常规获得入口全 scripts 未核实）。"
aliases: ["gravestone", "墓碑", "dug_gravestone", "挖出的墓碑", "dug_gravestone_placer", "小幽灵之家", "装饰墓碑", "恶花墓", "gravestone_fantasy", "gravestone_fantasy2", "gravestone_fantasy3", "gravestone_fantasy4", "gravestone_gothic", "gravestone_gothic2", "gravestone_gothic3", "gravestone_gothic4", "dug_gravestone_fantasy", "dug_gravestone_fantasy2", "dug_gravestone_fantasy3", "dug_gravestone_fantasy4", "dug_gravestone_gothic", "dug_gravestone_gothic2", "dug_gravestone_gothic3", "dug_gravestone_gothic4", "沉睡墓碑", "哥特墓碑"]
tags: [prefab, building, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/gravestone.lua", "prefabs/graveurn.lua", "actions.lua", "tuning.lua", "map/rooms/forest/graveyard.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "entityscript.lua", "skinsutils.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: complex
---

# 墓碑（gravestone）

> 本页是原版实现的入口，只说明工厂与组装关系；小幽灵→幽魂花的后续链见 [[reference/prefabs/ghost-remedies]]，起灵表现见 [[reference/prefabs/attune_out_fx]]，回收容器见 [[reference/prefabs/graveurn]]。

## 快速判断

- 职责与适用：墓碑是墓地里的**不可拾取世界设施**（tag `grave`／`gravediggable`），同时是小幽灵（`smallghost`）绑定的"家"与温蒂技能可装饰的载体；`dug_gravestone` 是已注册、可拾取、可反向部署还原墓碑的库存形态，但本版**未核实其常规获得入口**——常规挖墓两步都不产出它（见"生成入口"）。做"墓地布点／温蒂复活流／墓碑装饰／起灵特效"时读本页，本体工厂在 [L218-L289](../../../raw/current/scripts/prefabs/gravestone.lua#L218-L289)、挖出形态在 [L384-L427](../../../raw/current/scripts/prefabs/gravestone.lua#L384-L427)。
- 优先使用：查"墓碑怎么生成小幽灵／装饰怎么变恶花／墓碑挖掉后发生什么"到本页；小幽灵埋玩具长幽魂花的内部流程读 [[reference/prefabs/ghost-remedies]]，不在此展开。
- 重要副作用：日期变更时可能生成并绑定 `smallghost`（[on_day_change](../../../raw/current/scripts/prefabs/gravestone.lua#L23-L46)）；挖除会销毁本体、生成 `attune_out_fx` 并侵蚀 `mound`（[OnDugUp](../../../raw/current/scripts/prefabs/gravestone.lua#L67-L84)）；装饰期启用两枚计时器并向 `decoratedgrave_ghostmanager` 注册（[initiate_flower_state](../../../raw/current/scripts/prefabs/gravestone.lua#L104-L122)）。
- 修改边界：只覆盖三注册（`gravestone`／`dug_gravestone`／`dug_gravestone_placer`）的工厂、组件装配、小幽灵门禁、装饰计时与存读档；温蒂复活墓（`wendy_resurrectiongrave`）、`smallghost` 本体、`mound` 内部、`decoratedgrave_ghostmanager` 消费端与 FX 内容不展开。本页需整体保留三注册工厂分界、生成门禁的概率累加、装饰两计时时序与存读档三段顺序，拆开会丢失条件关联。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `gravestone` | `fn`：Transform／AnimState／MiniMapEntity／Network／SoundEmitter → tag `grave`／`gravediggable`、bank／build `gravestone`／`gravestones`、`Hide("flower")` → `SetPristine` → 非主模拟早退；主模拟随机 `random_stone_choice`(1–4) 与 `_epitaph_index`、`SpawnChild("mound")`，再挂 5 组件与存读档／计时／世界监听 | 世界设施，不可拾取；[L218-L289](../../../raw/current/scripts/prefabs/gravestone.lua#L218-L289)、[注册](../../../raw/current/scripts/prefabs/gravestone.lua#L434) |
| `dug_gravestone` | `dug_fn`：Transform／AnimState／Network → MakeInventoryPhysics、bank／build、`Hide("flower")` → `SetPristine` → 非主模拟早退；主模拟 `SetStoneType`／`SetEpitaph` 方法、`deployable`、`inspectable`、`inventoryitem:SetSinks(true)`、随机墓石与图标、存读档 | 库存形态，可拾取、会沉水、可部署还原 `gravestone`；[L384-L427](../../../raw/current/scripts/prefabs/gravestone.lua#L384-L427)、[注册](../../../raw/current/scripts/prefabs/gravestone.lua#L435) |
| `dug_gravestone_placer` | `MakePlacer("dug_gravestone_placer", "gravestone", "gravestones", "grave1", ..., dug_placer_postinit)`；`dug_placer_postinit` 仅 `Hide("flower")` | 放置预览，非实体本体；[L430-L439](../../../raw/current/scripts/prefabs/gravestone.lua#L430-L439) |

**名称**：`STRINGS.NAMES.GRAVESTONE`＝"墓碑"（msgid "Headstone"，[po](../../../raw/current/scripts/languages/chinese_s.po#L346164-L346167)）；`STRINGS.NAMES.DUG_GRAVESTONE` 同为"墓碑"（[po](../../../raw/current/scripts/languages/chinese_s.po#L345074-L345077)）。勿与 `graveurn`「灵魂容器」混淆——后者是收纳墓碑的可拾取容器，见 [[reference/prefabs/graveurn]]。本页三个注册名逐字取自首个实参，与文件名一致。

**生成入口**：`gravestone` 由世界生成按房间／静态布局布点（forest 墓地、洞穴遗迹等，如 [graveyard.lua](../../../raw/current/scripts/map/rooms/forest/graveyard.lua#L10) 每房间 4–`4+rand(4)` 座；静态布局 `type = "gravestone"`）；运行期温蒂配方产物 `wendy_recipe_gravestone` 写完墓志铭后在原地生成一座（见 [[reference/prefabs/attune_out_fx]] 的复用条目）。未逐房间统计布点数量，按布局定义处理。

**`dug_gravestone` 获得入口（未核实）**：该库存态已核注册（`dug_fn`／`dug_gravestone_placer`）与反向部署（`OnDugDeployed` 把它还原成 `gravestone`，[L313-L351](../../../raw/current/scripts/prefabs/gravestone.lua#L313-L351)），但**常规挖墓并不产出它**：`ACTIONS.GRAVEDIG.fn` 的顺序是先 `tool.components.gravedigger:OnUsed(doer, target)` 让工具存档＋降阶，再 `target.components.gravediggable:DigUp(tool, doer)` 触发目标 `OnDugUp` 播墓石滑落／土堆侵蚀／延时删除本体（[actions.lua L6239-L6253](../../../raw/current/scripts/actions.lua#L6239-L6253)、[OnDugUp](../../../raw/current/scripts/prefabs/gravestone.lua#L67-L84)）。回收（容器存档）与销毁（本体 `Remove`）是同一动作里**先后**的两步，不是二选一的互斥分支；两步都没有 `SpawnPrefab("dug_gravestone")`。全 `scripts` 检索直接生成、配方产出、皮肤（`dug_gravestone_*` 仅有皮肤条目）与同名依赖线索，均未定位常规获得入口，按缺口处理，不声称存在某种稳定获得方式。

### 地上墓碑与库存墓碑的皮肤

| 简中名 | `gravestone` 世界态 | `dug_gravestone` 库存态 |
|---|---|---|
| 沉睡墓碑 | `gravestone_fantasy`、`gravestone_fantasy2`、`gravestone_fantasy3`、`gravestone_fantasy4` | `dug_gravestone_fantasy`、`dug_gravestone_fantasy2`、`dug_gravestone_fantasy3`、`dug_gravestone_fantasy4` |
| 哥特墓碑 | `gravestone_gothic`、`gravestone_gothic2`、`gravestone_gothic3`、`gravestone_gothic4` | `dug_gravestone_gothic`、`dug_gravestone_gothic2`、`dug_gravestone_gothic3`、`dug_gravestone_gothic4` |

十六项都是 `type = "item"`，按各自宿主登记。世界态的 `granted_items` 逐项绑定同后缀的库存态皮肤；库存态的 `build_name_override` 正好是对应世界态皮肤键。[世界态声明](../../../raw/current/scripts/prefabs/skinprefabs.lua#L6398-L6491) [库存态声明](../../../raw/current/scripts/prefabs/skinprefabs.lua#L4598-L4690) [宿主名单](../../../raw/current/scripts/prefabskins.lua#L975-L985) [库存态名单](../../../raw/current/scripts/prefabskins.lua#L725-L735) [世界态简中键](../../../raw/current/scripts/languages/chinese_s.po#L401000-L401037) [库存态简中键](../../../raw/current/scripts/languages/chinese_s.po#L398965-L399002)

世界态初始化在主模拟按 build 尾数播放 `grave1` 至 `grave4`，无数字后缀按 1。库存态部署取 `GetSkinBuild()`，它读取上述 build 覆写。源码调用了 `gsub` 却没接返回值，实际交给 `SpawnPrefab("gravestone", skin_build, inst.skin_id)` 的仍是这个 build。随后按库存实体的 `random_stone_choice` 排落地与常驻动画。[皮肤回调](../../../raw/current/scripts/prefabskin.lua#L1876-L1894) [GetSkinBuild](../../../raw/current/scripts/entityscript.lua#L830-L834) [build 取值](../../../raw/current/scripts/skinsutils.lua#L131-L138) [部署](../../../raw/current/scripts/prefabs/gravestone.lua#L313-L324)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `组件：gravediggable` | 本体的 `ondug = OnDugUp`，被挖时销毁本体 | 主模拟；`dug_gravestone` 不挂此组件 | [挂载](../../../raw/current/scripts/prefabs/gravestone.lua#L255-L256) |
| `组件：hauntable` | `SetOnHauntFn(OnHaunt)`，作祟只换墓志铭、不弹飞／点燃；换铭文仅在未设自定义铭文（无 `setepitaph`）且备选台词多于 1 条时发生，否则只把 `hauntvalue` 设 TINY | 主模拟；`hauntvalue` 按是否可换铭文取 SMALL／TINY | [挂载](../../../raw/current/scripts/prefabs/gravestone.lua#L259-L260)、[回调](../../../raw/current/scripts/prefabs/gravestone.lua#L48-L63) |
| `组件：inspectable` | 描述取随机墓志铭 `STRINGS.EPITAPHS[_epitaph_index]`，可被自定义铭文／装饰流程改写 | 主模拟；`setepitaph`／`epitaph_index` 决定存读档口径 | [挂载](../../../raw/current/scripts/prefabs/gravestone.lua#L263-L264)、[读档](../../../raw/current/scripts/prefabs/gravestone.lua#L167-L174) |
| `组件：timer` | 装饰态两枚计时 `petal_decay`（时长 `TUNING.PERISH_FAST`）与 `try_evil_flower`；`timerdone` 统一分发 | 主模拟；只在 `upgradeable.stage>1` 时启动 | [挂载](../../../raw/current/scripts/prefabs/gravestone.lua#L267)、[分发](../../../raw/current/scripts/prefabs/gravestone.lua#L137-L148) |
| `组件：upgradeable` | `numstages=2`、`upgradesperstage=WENDYSKILL_GRAVESTONE_DECORATECOUNT`(3)、`UPGRADETYPES.GRAVESTONE`；升阶→`OnDecorated`，每次升级→`OnPetalAdded` | 主模拟；装饰用花瓣推进阶段 | [挂载](../../../raw/current/scripts/prefabs/gravestone.lua#L270-L275) |
| `世界监听：cycles` | `WatchWorldState("cycles", on_day_change)`，每次日期变更重查小幽灵 | 主模拟；`cycles` 每次增减都会触发回调（非布尔单向） | [注册](../../../raw/current/scripts/prefabs/gravestone.lua#L281)、[回调](../../../raw/current/scripts/prefabs/gravestone.lua#L23-L46) |
| `Prefab：smallghost` | 门禁满足时 `SpawnPrefab("smallghost")` 并 `LinkToHome(本墓碑)` | 主模拟、仅服务端；`inst.ghost` 有效期间不再生成，绑定失效后可重试 | [生成](../../../raw/current/scripts/prefabs/gravestone.lua#L36-L44) |
| [[reference/prefabs/mound#坟包和墓碑|坟墓的坟包（mound）]] | 本体 `SpawnChild("mound")`，按偏移贴地；挖除或部署时按土堆状态侵蚀／设动画 | 主模拟；子实体由引擎父挂 | [生成](../../../raw/current/scripts/prefabs/gravestone.lua#L251-L252)、[部署处理](../../../raw/current/scripts/prefabs/gravestone.lua#L341-L349) |
| `Prefab：attune_out_fx` | 挖除、恶花落点、装饰完成三处按世界坐标落点；机制见 [[reference/prefabs/attune_out_fx]] | 服务端；借同一注册作"起灵"表现 | [挖除](../../../raw/current/scripts/prefabs/gravestone.lua#L67-L68)、[恶花](../../../raw/current/scripts/prefabs/gravestone.lua#L89-L100)、[装饰](../../../raw/current/scripts/prefabs/gravestone.lua#L124-L128) |
| `Prefab：flower_evil`／`ghostflower_spirit1_fx` | 试探以半径 3（`2×FLOWER_SPAWN_RADIUS`）数 `flower` 标签实体，少于上限才在半径 1.5 内生成 1 朵恶花；每次加花瓣落 spirit FX | 主模拟；冬季不生成；统计的是所有 `flower` 标签花，不是"已有三朵恶花" | [恶花](../../../raw/current/scripts/prefabs/gravestone.lua#L86-L101)、[spirit](../../../raw/current/scripts/prefabs/gravestone.lua#L131-L134) |
| `API／数据：decoratedgrave_ghostmanager` | `TheWorld.components.decoratedgrave_ghostmanager:RegisterDecoratedGrave(inst)` 在装饰开始时登记 | 主模拟；消费端行为未展开 | [登记](../../../raw/current/scripts/prefabs/gravestone.lua#L121) |
| `资源：`anim/gravestones.zip`、`INV_IMAGE dug_gravestone[2-4]` | 本体／挖出形态动画与库存图标，`MiniMapEntity` 用 `gravestones.png` | 原版资源，自备需对齐 bank／build／anim | [assets](../../../raw/current/scripts/prefabs/gravestone.lua#L1-L17) |

## 关键流程

### 小幽灵生成（日期变更门禁）

1. `on_day_change` 由 `cycles` 世界监听驱动。先过两道前置门才进入概率计算：世界里至少一名玩家（`#AllPlayers > 0`）、本墓碑 `inst.ghost` 为空或已失效（`not inst.ghost or not inst.ghost:IsValid()`）——任一不满足即整段跳过，不掷骰（[L23-L25](../../../raw/current/scripts/prefabs/gravestone.lua#L23-L25)）。第二道门意味着绑定一旦失效（如幽灵删除），下一次日期变更可重新生成并绑定。
2. 概率从 `TUNING.GHOST_GRAVESTONE_CHANCE`＝0.05 起算；每名带 `ghostlyfriend` 的玩家按幸运公式追加一项基础 5%，若该玩家点亮 `wendy_smallghost_1` 再追加一项基础 10%（[数值](../../../raw/current/scripts/tuning.lua#L778)、[技能档](../../../raw/current/scripts/tuning.lua#L8638)）。各项**累加成总概率后统一掷一次** `math.random()`，不是逐项独立判定。
3. 掷中后再查空位：`TheSim:FindEntities` 以 50 世界距离（`UNIQUE_SMALLGHOST_DISTANCE`）找带 `ghostkid` 的实体，排除 `questing`（正在接任务、跟随他人）的幽灵——**附近只有接任务的幽灵不阻挡生成**；范围内无符合条件的幽灵才生成并 `LinkToHome`（[L36-L44](../../../raw/current/scripts/prefabs/gravestone.lua#L36-L44)、[半径](../../../raw/current/scripts/tuning.lua#L4800)）。

### 装饰态与计时

- 升阶到 stage 2 触发 `OnDecorated`：落点 `attune_out_fx` → `initiate_flower_state` 显示 `flower`、启动 `petal_decay` 与 `try_evil_flower` 两计时、向 manager 登记（[L104-L129](../../../raw/current/scripts/prefabs/gravestone.lua#L104-L129)）。
- `petal_decay` 到期：隐藏 `flower`、`upgradeable:SetStage(1)` 退回未装饰、停 `try_evil_flower`（[L138-L141](../../../raw/current/scripts/prefabs/gravestone.lua#L138-L141)）。其时长 `TUNING.PERISH_FAST` 只为匹配花瓣腐坏率，用的是 **timer 计时器，不是 `perishable` 组件**。
- `try_evil_flower` 到期：非冬季时以 `TheSim:CountEntities(ix, iy, iz, 2×FLOWER_SPAWN_RADIUS(=3), {"flower"})` 统计**半径 3 内所有 `flower` 标签的花**，计数小于 `WENDYSKILL_GRAVESTONE_EVILFLOWERCOUNT`(3) 才在半径 1.5 的随机角度处落 1 朵 `flower_evil`＋`attune_out_fx`，再重排下一次计时（[L86-L101](../../../raw/current/scripts/prefabs/gravestone.lua#L86-L101)、[L142-L146](../../../raw/current/scripts/prefabs/gravestone.lua#L142-L146)）。上限比较针对 `flower` 标签总数，不是"已有恶花数"。

## 常见陷阱与限制

- **误区：作祟会弹飞或点燃墓碑。** 本体直接挂 `hauntable` 并设自定义 `OnHaunt`，从不调用 `Launch` 或点燃，与 `MakeHauntableLaunchAndIgnite` 之类 helper 无关。换铭文有明确前提：**只有 `not inst.setepitaph`（未设自定义铭文）且 `#STRINGS.EPITAPHS > 1`（备选多于一条）时才换**，并保证与旧铭文不同、`hauntvalue` 取 SMALL；否则（含已设自定义铭文）只把 `hauntvalue` 设 TINY，不改描述，两种情形都返回 true（[OnHaunt](../../../raw/current/scripts/prefabs/gravestone.lua#L48-L63)）。检索范围：`gravestone.lua` 全文（439 行）无 `Launch`／`*Ignite` helper 调用，作祟副作用只有 `OnHaunt` 一处。
- **边界：`cycles` 监听每次日期变更都触发，不等于"生成一次"。** `on_day_change` 每次都重查前置与概率，已绑定有效 `ghost` 的墓碑会提前返回；不要把它当作一次性事件。[回调](../../../raw/current/scripts/prefabs/gravestone.lua#L23-L46)
- **边界：`petal_decay` 不是腐坏组件。** 全文无 `perishable`／`fuel`／`cookable`／`stackable` 挂载；花瓣计时是 `timer` 实现的展示状态（B08 反例对照：挂组件不等于开始腐坏，这里连组件都没有）。[组件段](../../../raw/current/scripts/prefabs/gravestone.lua#L255-L278)
- **时序：读档顺序影响计时恢复。** `initiate_flower_state` 先 `TimerExists` 再决定是否 `StartTimer`，因为实体 `OnLoad` 发生在 `timer` 组件的 `OnLoad` 之后——若计时已由存档恢复，不重复启动（源码注释见 [L107-L113](../../../raw/current/scripts/prefabs/gravestone.lua#L107-L113)）。存读档三段 `OnLoad`／`OnSave`／`OnLoadPostPass` 见 [L150-L210](../../../raw/current/scripts/prefabs/gravestone.lua#L150-L210)；`OnLoadPostPass` 才把 `ghost_id` 解析回实体并重链。
- **边界：一次 `GRAVEDIG` 同时走"容器存档降阶"和"本体挖除销毁"，是同一动作的先后两步，不是互斥二选一。** 动作先 `tool.components.gravedigger:OnUsed` 让 `graveurn` 存档＋把 `upgradeable` 降回 stage 1、掉回花瓣，再 `target.components.gravediggable:DigUp` 触发 `OnDugUp` 播滑落／侵蚀土堆／延时删本体（[容器存档处理](../../../raw/current/scripts/prefabs/graveurn.lua#L140)、[actions.lua L6239-L6253](../../../raw/current/scripts/actions.lua#L6239-L6253)、[OnDugUp](../../../raw/current/scripts/prefabs/gravestone.lua#L67-L84)）。两步都不产出 `dug_gravestone`；其常规获得入口本版未核实（见"生成入口"）。容器侧见 [[reference/prefabs/graveurn]]。

## 验证记录

- 整页基线为 Steam build 26474873。Steam build 26797476 定向核对两种宿主的十六项皮肤、简中键、build 覆写与库存态部署。

- 2026-11-21，Steam build 26474873。核对墓碑与坟包的关联入口，以及挖墓动作中灵魂容器记录墓碑的步骤。

- 源码审阅：2026-11-17，steam-buildid 26474873。`prefabs/gravestone.lua` 全文逐行核对（三注册、fn／dug_fn、全部挂载、小幽灵门禁、装饰计时、存读档三段）；`graveurn.lua` 只核回收对照；`actions.lua` GRAVEDIG 顺序、`tuning.lua` 四处数值、`.po` 两条名称键按精确键命中；世界生成抽查墓地房间与静态布局。外检 R21/R23 轮补核 GRAVEDIG 两步顺序、生成两道门、作祟换铭文前提与恶花统计口径。
- 未覆盖：`dug_gravestone` 常规获得入口（全 scripts 检索无果，按缺口处理）、`smallghost`／`mound`／`decoratedgrave_ghostmanager` 内部机制、各房间完整布点数量、动画资源帧长、`wendy_recipe_gravestone` 内部。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/cave-ancient-shadow-index|洞穴、远古、祭坛与影界任务物（暂行索引）]]
