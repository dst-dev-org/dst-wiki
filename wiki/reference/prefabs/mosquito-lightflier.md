---
title: "蚊子与球状光虫（mosquito、lightflier）"
created: "2026-11-14"
updated: "2026-12-20"
type: prefab
summary: "prefabs/mosquito.lua 的蚊子与 lightflier.lua 的球状光虫：蚊子从蚊子池塘出生、喝血 4 口后自爆（34 点 3.5 格）、可网捕或沃特带麝香徒手抓、murder 每只 50% 出血囊；球状光虫从洞穴光虫花惊出、编队跟随背包带它的玩家、入容器启动腐坏计时（满鲜基准 960 秒）、普通死亡掉荧光果，并作蘑菇灯／赫奇的光电池。"
aliases: ["mosquito", "lightflier", "蚊子", "光飞者", "球状光虫", "捉蚊子", "抓蚊子", "月光蝇"]
tags: [prefab, creature, item]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "prefabs/mosquito.lua", "prefabs/lightflier.lua", "prefabs/lightflier_flower.lua", "prefabs/wormwood_lightflier.lua", "prefabs/formationleader.lua", "prefabs/mosquitobomb.lua", "prefabs/beeguard.lua", "prefabs/alterguardianhatshard.lua", "prefabs/pond.lua", "prefabs/tumbleweed.lua", "prefabs/mushroom_light.lua", "prefabs/hutch.lua", "prefabs/skilltree_wurt.lua", "brains/mosquitobrain.lua", "brains/lightflierbrain.lua", "stategraphs/SGmosquito.lua", "stategraphs/SGlightflier.lua", "stategraphs/commonstates.lua", "entityscript.lua", "standardcomponents.lua", "components/inventoryitem_replica.lua", "components/health_replica.lua", "components/lootdropper.lua", "components/childspawner.lua", "componentutil.lua", "actions.lua", "componentactions.lua", "containers.lua", "recipes.lua", "wx78_moduledefs.lua", "map/forest_map.lua", "map/rooms/cave/bluemush.lua", "map/rooms/cave/vents.lua", "map/rooms/cave/ruins.lua", "map/customize.lua", "entityreplica.lua", "components/kramped.lua", "tuning.lua", "worldsettings_overrides.lua", "constants.lua", "languages/chinese_s.po", "screens/redux/scrapbookdata.lua", "components/stackable.lua", "prefabs/corpses_defs.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: complex
---

# 蚊子与球状光虫（mosquito、lightflier）

本页覆盖两个注册：`mosquito.lua` 的 `mosquito`（蚊子）与 `lightflier.lua` 的 `lightflier`（简中实显**球状光虫**，本页以此为主显示；旧任务工作名"光飞者"保留作检索别名）。两者都是"捕虫网活捉→背包活体"链上的小生物：蚊子是会自爆的沼泽敌对虫，球状光虫是洞穴发光编队虫。与它们共用的通用捕获／随身计时链已在 [[reference/prefabs/bee-fireflies]] 写清，本页只写各自的差异；蚊子产物（血囊／麝香／注射液）各有归属页。

## 快速判断

- 职责与适用：蚊子是 100 点生命的敌对飞行虫，命中敌人喝血，第 4 次命中后自爆（splat 第 11 帧把 `MOSQUITO_BURST_DAMAGE`＝34 作为交给 combat 的基础伤害，施加于筛选后的 3.5 格内目标，实际受伤再过目标自身减伤）；球状光虫是 25 点生命的发光虫（自带光源），会被编队系统吸到"背包里装着球状光虫的玩家"身边绕圈。[蚊子工厂](../../../raw/current/scripts/prefabs/mosquito.lua#L149-L276)、[球状光虫工厂](../../../raw/current/scripts/prefabs/lightflier.lua#L409-L537)
- 优先使用：查蚊子从哪来、什么时候回池塘看[蚊子的世界态](#蚊子的世界态池塘血与自爆)；查怎么抓、怎么处决看[蚊子的捕获与 murder](#蚊子的捕获与-murder)；查球状光虫的花、编队与抓住后看[球状光虫的花与编队](#球状光虫的花与编队)；查用途看[获得与消费](#获得与消费)。
- 重要副作用：蚊子 murder／容器内到点都按**每只**独立掷 50% 血囊；被作祟直接进入自爆状态（不掉血囊、只爆伤）；球状光虫被抓后与花的归属断开，放生要在别处重新认家，普通死亡掉 1 个荧光果 `lightbulb`。[掉落表](../../../raw/current/scripts/prefabs/mosquito.lua#L25-L28)、[作祟自爆](../../../raw/current/scripts/prefabs/mosquito.lua#L250-L258)、[球状光虫掉落](../../../raw/current/scripts/prefabs/lightflier.lua#L13-L16)
- 修改边界：蚊子血囊 `mosquitosack`、麝香 `mosquitomusk`、蚊血注射液 `mosquitomermsalve` 各归既有页，本页只在掉落与引怪链入口引用；月蛾 `moonbutterfly` 本体已收口；蚊子炸弹 `mosquitobomb` 的弹道与爆炸伤害归 [[reference/prefabs/ranged-weapons]]。

## 注册与构造

`prefablist.lua` 按文件名登记 `"mosquito"` 与 `"lightflier"`；两个文件各只导出 1 个 prefab。[登记](../../../raw/current/scripts/prefablist.lua#L825)、[lightflier 登记](../../../raw/current/scripts/prefablist.lua#L686)、[蚊子导出](../../../raw/current/scripts/prefabs/mosquito.lua#L278)、[球状光虫导出](../../../raw/current/scripts/prefabs/lightflier.lua#L539-L539)

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `mosquito` | `mosquito()` 直构：Transform／AnimState／DynamicShadow／SoundEmitter／Network → `MakeFlyingCharacterPhysics` → 标签 `mosquito`／`insect`／`flying`／`ignorewalkableplatformdrowning`／`smallcreature`／`cattoyairborne` → `MakeInventoryFloatable`＋`MakeFeedableSmallLivestockPristine` → `SetPristine` 后主模拟挂 brain、locomotor→SG、stackable＋inventoryitem（`grabbableoverridetag="mosquitograbber"`）、lootdropper、tradable、workable（NET）、可燃可冻、follower、health（100）、combat、可作祟、sleeper、knownlocations、inspectable，`MakeFeedableSmallLivestock`（960 秒） | 捕获后的"物品态"就是**同一个注册**：入包的是实体本体，没有衍生注册。喝血计数 `drinks` 初值 1、上限 `MOSQUITO_MAX_DRINKS`＝4，命中他人即 +1（[计数](../../../raw/current/scripts/prefabs/mosquito.lua#L244-L248)）。[工厂](../../../raw/current/scripts/prefabs/mosquito.lua#L149-L276)、[物品标志](../../../raw/current/scripts/prefabs/mosquito.lua#L204-L208) |
| `lightflier` | `fn` 直构：Transform／AnimState／SoundEmitter／DynamicShadow／**Light**（半径 1.8、强度 0.5、色 `(237,237,209)/255`、常开）／Network → `MakeGhostPhysics`（无碰撞）→ 标签 `lightflier`／`cavedweller`／`flying`／`insect`／`smallcreature`／`lightbattery`／`lunar_aligned`／`plantcreature` → `SetPristine` 后主模拟挂 locomotor→SG、stackable＋inventoryitem、tradable、workable（NET）、eater（纯素）、sleeper（永不自然入睡）、combat、health（25×联网修正）、lootdropper、inspectable、knownlocations＋homeseeker、可燃（6×植物系时长）可冻、follower＋formationfollower、`MakeFeedableSmallLivestock`（960 秒） | 入包时光照不参与照明（实体进 limbo），它的"电池"身份靠 `lightbattery` 标签被容器消费（见[获得与消费](#获得与消费)）。[工厂](../../../raw/current/scripts/prefabs/lightflier.lua#L409-L537)、[食性](../../../raw/current/scripts/prefabs/lightflier.lua#L485-L486)、[可燃](../../../raw/current/scripts/prefabs/lightflier.lua#L506-L509) |

两者都先于 `SetPristine` 加了 `MakeFeedableSmallLivestockPristine` 的 `small_livestock`／`show_spoilage` 标签；都不挂 `edible`（玩家不能吃它们，"edible 三维默认值"问题不适用），随身计时与蜂类共用同一套 livestock 组件。图鉴两行同样记 `stacksize=20`、`perishable=960`（球状光虫另记 25 血与 `lightbattery`）。蚊子与球状光虫在 replica 白名单内的组件是 combat／health／inventoryitem／stackable（两者另有 follower）；`workable` 靠 `NET_workable` 标签同步候选。[livestock 标签](../../../raw/current/scripts/standardcomponents.lua#L1026-L1029)、[蚊子图鉴](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L979)、[球状光虫图鉴](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L781)、[白名单](../../../raw/current/scripts/entityreplica.lua#L5-L26)

### 名称核验

`NAMES.MOSQUITO`＝蚊子、`NAMES.LIGHTFLIER`＝球状光虫（msgid "Bulbous Lightbug"），标题与正文主显示均用该实显名。检索别名"光飞者／月光蝇"没有实显键，属旧任务工作名，保留在 aliases 供检索。[MOSQUITO](../../../raw/current/scripts/languages/chinese_s.po#L348709-L348712)、[LIGHTFLIER](../../../raw/current/scripts/languages/chinese_s.po#L347494-L347497)

## 蚊子的世界态：池塘、血与自爆

**出生**：蚊子的 `childspawner` 生成通道只来自 `pond_mos`（蚊子池塘）：默认上限按池塘随机 3～4 只，放出与补充的基准间隔分别为 75 秒（`day_time/4`）与 150 秒（`day_time/2`）。世界设置可以调整间隔、上限或关闭放出与补充。世界生成 "ponds" 档同时放青蛙塘 `pond` 与蚊子塘 `pond_mos`；池塘本身可钓 `pondfish`。[pond 注册](../../../raw/current/scripts/prefabs/pond.lua#L507-L510)、[pondmos 配置](../../../raw/current/scripts/prefabs/pond.lua#L304-L337)、[数值](../../../raw/current/scripts/tuning.lua#L1142-L1145)、[时间基准](../../../raw/current/scripts/tuning.lua#L19-L27)、[世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L1928-L1957)、[[reference/prefabs/pond-and-oasis#地表池塘的冻融与子体|池塘放出条件]]、[世界生成](../../../raw/current/scripts/map/forest_map.lua#L185)

**回巢**：行为树在冬季或白天把蚊子送回它的池塘（GOHOME → `childspawner:GoHome`，被收回 `childreninside`，从世界里消失）；傍晚与夜里出来活动。它的选敌半径 `SpringCombatMod(20)`（春季 ×1.33），跳过背包带 `mosquitomusk` 标签物品的目标（麝香机制归 [[reference/prefabs/mosquitomusk]]）与 leader 的盟友。[回巢判定](../../../raw/current/scripts/brains/mosquitobrain.lua#L57-L59)、[GOHOME 结算](../../../raw/current/scripts/actions.lua#L2957-L2967)、[childspawner 收回](../../../raw/current/scripts/components/childspawner.lua#L701-L710)、[选敌](../../../raw/current/scripts/prefabs/mosquito.lua#L97-L111)

**喝血与自爆**：每次命中他人（`onattackother`）喝一口，肚皮视觉从 `body_2` 涨到 `body_4`；第 4 次命中后 `drinks` 超过 4，标记 `toofat` 并 `health:Kill()`。死亡状态按 `toofat` 分叉：普通死亡播 `death` 后走尸体链；自爆死亡进 death 时先结算掉落（**自爆的蚊子同样先掷血囊**），播 `explode_pre`，动画播完才转入 `splat` 状态。`splat` 播 `explode`：**第 11 帧（约 0.37 秒）是伤害点**——对 3.5 格内带 `_combat`／combat 组件的目标（FindEntities 排除昆虫、limbo、亡灵玩家、隐身、隐藏；结算再排除 `lastleader` 及其盟友）施加 `MOSQUITO_BURST_DAMAGE`＝34 点，**`animover` 才 `Remove()`**，伤害与清理不在同一帧。[喝血](../../../raw/current/scripts/prefabs/mosquito.lua#L123-L132)、[死亡分叉](../../../raw/current/scripts/stategraphs/SGmosquito.lua#L87-L120)、[splat 结算](../../../raw/current/scripts/stategraphs/SGmosquito.lua#L57-L85)、[伤害数值](../../../raw/current/scripts/tuning.lua#L1554-L1555)

**作祟自爆**：作祟蚊子有专属分支：按 `HAUNT_CHANCE_OCCASIONAL` 掷运直接 `GoToState("splat")`——这条路径**不经过死亡状态**（无掉落结算），只有 splat 第 11 帧的 34 点爆伤，动画结束同样 `Remove`。[作祟分支](../../../raw/current/scripts/prefabs/mosquito.lua#L250-L258)

**尸体边界**：SGmosquito 挂了通用尸体状态（名字拼成 `mosquitocorpse`），但和蜂一样过不了 `CanEntityBecomeCorpse` 的分支，普通死亡 2 秒侵蚀消失；自爆与作祟路径干脆直接 `Remove`。`mosquitocorpse` 定义存在而无常规生成入口。[尸体状态](../../../raw/current/scripts/stategraphs/SGmosquito.lua#L227-L227)、[替换条件](../../../raw/current/scripts/componentutil.lua#L1546-L1563)、[定义](../../../raw/current/scripts/prefabs/corpses_defs.lua#L959-L973)

## 蚊子的捕获与 murder

| 交互 | 触发 | 结果 | 证据 |
|---|---|---|---|
| 捕虫网活捉 | `workable`（NET，1 次）；`canbepickedup=false` 不能徒手捡 | `OnWorked` 把蚊子本体塞进工人背包，SG 回 idle、音效停 | [workable](../../../raw/current/scripts/prefabs/mosquito.lua#L218-L221)、[OnWorked](../../../raw/current/scripts/prefabs/mosquito.lua#L33-L41)、[NET 动作](../../../raw/current/scripts/actions.lua#L1860-L1879) |
| 徒手抓（沃特专属） | 执行者带 `mosquitograbber` 标签且蚊子可被捡 | `inventoryitem_replica:CanBePickedUp` 对带 `grabbableoverridetag` 标签的执行者放行活体直拾 | [override 标签](../../../raw/current/scripts/prefabs/mosquito.lua#L208)、[放行逻辑](../../../raw/current/scripts/components/inventoryitem_replica.lua#L88-L96) |
| 标签从哪来 | 沃特点亮 `wurt_mosquito_craft_2` 技能后，监听 `itemget`／`itemlose`，背包里有带 `mosquitomusk` 标签的东西就带上 `mosquitograbber` | 是"带麝香才能徒手抓"，不是抓了就有麝香效果；技能熄灭即移除标签 | [计数回调](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L45-L53)、[技能接线](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L191-L208) |
| 落地放生 | 丢出（含整叠拆分） | `OnDropped` 重置 workable、逐只分离，并在落点重新记录 home（之后回巢认这个新位置） | [OnDropped](../../../raw/current/scripts/prefabs/mosquito.lua#L56-L81) |
| murder | 对背包中活体执行 MURDER（health 默认可 murder） | 本体放到执行者脚下，按**叠内每只**各掷一次掉落直接塞进执行者背包，然后 `Remove`；不走 SG 死亡、不触发自爆 | [候选](../../../raw/current/scripts/componentactions.lua#L2752-L2756)、[可 murder 判定](../../../raw/current/scripts/components/health_replica.lua#L212-L214)、[结算](../../../raw/current/scripts/actions.lua#L3167-L3202) |
| 容器内到点 | 随身 2 天（960 秒）走完 | 给容器所属者推 `murdered`（`negligent=true`）并按叠内每只掷好掉落，先 `Remove` 本体，再逐组 `GiveItem` 进容器 | [接线](../../../raw/current/scripts/prefabs/mosquito.lua#L272)、[onperish](../../../raw/current/scripts/standardcomponents.lua#L937-L974) |

**掉落与 murder 产物**：死亡掉落走共享表 `SetSharedLootTable("mosquito", {{"mosquitosack", .5}})`——chance 0.5 是**概率**不是权重：每次死亡独立掷，50% 出 1 个血囊、50% 什么都不掉；murder 与容器到点按叠内只数逐只重掷。血囊物品侧归 [[reference/prefabs/mosquitosack]]。[掉落表](../../../raw/current/scripts/prefabs/mosquito.lua#L25-L28)、[逐项掷](../../../raw/current/scripts/components/lootdropper.lua#L202-L211)

**leader 分支**：`follower` 的 leader 只有一个原版入口——蚊子炸弹爆炸刷出的蚊子会把投掷者设为 leader（`wurt_mosquito_craft_3` 技能还能多刷 `SKILL_ADDITIONAL_MOSQUITOS` 只）。两处消费不同源：**选敌**跳过的是当前 leader（`follower:GetLeader()`）的盟友；**自爆**排除的是 `lastleader`——它只在获得非空 leader 时刷新（follower 的 `OnChangedLeader` 回调），失去 leader 不清空，即"最近一次非空 leader"。常规野外／池塘蚊子两者皆空。[炸弹刷怪](../../../raw/current/scripts/prefabs/mosquitobomb.lua#L38-L51)、[保存 lastleader](../../../raw/current/scripts/prefabs/mosquito.lua#L143-L147)、[选敌用当前 leader](../../../raw/current/scripts/prefabs/mosquito.lua#L97-L111)、[自爆用 lastleader](../../../raw/current/scripts/stategraphs/SGmosquito.lua#L75-L77)

## 球状光虫的花与编队

**出生宿主**：洞穴的 [[reference/prefabs/lightflier-flower#惊出召回与回巢|光虫花]]在成功采摘时从花茎放出一只球状光虫并推 `startled`。花暂停株内再生，子体死亡或被捕可解暂停，回巢则可使原株直接恢复。生成放置、株内再生与整株移除后的世界补种见 [[reference/prefabs/lightflier-flower]]。[惊出](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L81-L89)、[采摘与恢复](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L241-L281)

**认家与召回**：无家的球状光虫在 10 格内找带 `lightflier_home` 标签的花认领（`childspawner:TakeOwnership`）；存活超过 60 秒且外面孩子多于 1 只、或花标记"正在召回"时回花。回巢有两路条件：**休眠路**——世界日相监听只在实体睡着时安装（`OnEntitySleep` 挂 `isday` 监听，醒来或进 limbo 即撤），进入白天时挂起 `10 + math.random()` 秒任务，到点仅当家有效且带 childspawner 才执行 `GoHome`；**清醒路**——Brain 的 `GoHomeAction` 要求自身非 busy、家有效且有 childspawner、花未燃且当前不可采摘。[认家](../../../raw/current/scripts/brains/lightflierbrain.lua#L43-L73)、[回巢判定](../../../raw/current/scripts/brains/lightflierbrain.lua#L75-L85)、[休眠回巢与延时](../../../raw/current/scripts/prefabs/lightflier.lua#L312-L329)、[监听装撤](../../../raw/current/scripts/prefabs/lightflier.lua#L372-L392)、[清醒回巢](../../../raw/current/scripts/brains/lightflierbrain.lua#L46-L60)

**编队**：装着 `lightflier` 的玩家就是编队目标——每 1 秒在 9 格内找一个"背包有球状光虫且尚无编队"的玩家，生成隐形协调者 `formationleader`（最多 3 只成员、半径 4.1、旋转 0.9），成员由 `formationfollower` 驱动绕玩家飞。被攻击或整队被拉开 16 格以上会解散并进入约 4–5 秒（4＋随机 1 秒）的警戒（期间不再建队、远离威胁 8 格）；离开编队时若离家超过 28 格就把当前位置当新家、断开与花的关系。[建队](../../../raw/current/scripts/prefabs/lightflier.lua#L198-L218)、[找目标](../../../raw/current/scripts/prefabs/lightflier.lua#L220-L239)、[条件](../../../raw/current/scripts/prefabs/lightflier.lua#L71-L75)、[上限](../../../raw/current/scripts/prefabs/lightflier.lua#L209-L210)、[警戒](../../../raw/current/scripts/prefabs/lightflier.lua#L287-L304)、[离队](../../../raw/current/scripts/prefabs/lightflier.lua#L143-L160)、[威胁常量](../../../raw/current/scripts/brains/lightflierbrain.lua#L7-L10)、[目标筛选](../../../raw/current/scripts/brains/lightflierbrain.lua#L19-L36)。未入队时它们逃离带 `scarytoprey` 标签的生物（杀人蜂正带此标签）3.5 格。

**捕获与随身**：捕虫网 NET 1 次活捉；`OnWorked` 里先通知花的 childspawner `OnChildKilled`（腾出名额），再把本体给玩家。入包停找目标、停止编队跟随、**移除 homeseeker**、关嗡嗡声——从此与原花无关；丢出后在落点把当前位置记为新家，重新开始找编队与认家。入容器后启动 livestock 计时，满鲜按基础倍率为 960 秒（2 天）；喂蔬菜（eater 已限 `FOODTYPE.VEGGIE`）可重置满鲜。[OnWorked](../../../raw/current/scripts/prefabs/lightflier.lua#L182-L190)、[入包](../../../raw/current/scripts/prefabs/lightflier.lua#L254-L259)、[落地](../../../raw/current/scripts/prefabs/lightflier.lua#L261-L285)、[接线](../../../raw/current/scripts/prefabs/lightflier.lua#L527-L527)、[续命](../../../raw/current/scripts/standardcomponents.lua#L931-L935)

**死亡**：通用战斗状态 `death` 调用 `DropDeathLoot`，球状光虫直接进入 `DropLoot`。普通死亡按共享表 100% 掉 1 个荧光果 `lightbulb`。着火或带焦态标签时，`DropLoot` 会按燃烧掉落规则处理。灯槽内到期则由 `GenerateLoot` 和 `SpawnPrefab` 按叠内每只生成荧光果。击杀 1 只记 1 点淘气值（`NAUGHTY_VALUE.lightflier = 1`）。[掉落表](../../../raw/current/scripts/prefabs/lightflier.lua#L13-L16)、[可燃与掉落组件](../../../raw/current/scripts/prefabs/lightflier.lua#L498-L508)、[SG 状态](../../../raw/current/scripts/stategraphs/SGlightflier.lua#L144-L169)、[死亡状态](../../../raw/current/scripts/stategraphs/commonstates.lua#L1451-L1456)、[掉落调用](../../../raw/current/scripts/entityscript.lua#L2189-L2200)、[燃烧掉落](../../../raw/current/scripts/components/lootdropper.lua#L415-L444)、[容器内到期](../../../raw/current/scripts/standardcomponents.lua#L937-L972)、[淘气](../../../raw/current/scripts/constants.lua#L2295)

**与月蛾的区别**：月蛾（`moonbutterfly`）是月岛生物、走蝴蝶 SG、放生种月树苗、常驻腐坏；球状光虫是洞穴生物、自带光源、走自己的 SG 与编队 Brain、放生后重新认花。两者都带 `insect`／`flying`／可网捕叠 20，互不转化。月蛾本体页已收口：[[reference/prefabs/moonbutterfly]]。

## 获得与消费

### 蚊子

| 环节 | 内容 | 证据 |
|---|---|---|
| 获得 | 蚊子塘放出；风滚开箱 0.1 概率出活蚊（带仇恨，受 `MOSQUITO_POND_ENABLED` 门禁）；蚊子炸弹爆炸刷出（投掷者为 leader） | [风滚](../../../raw/current/scripts/prefabs/tumbleweed.lua#L200-L202)、[炸弹](../../../raw/current/scripts/prefabs/mosquitobomb.lua#L45-L51) |
| 消费 | 配方材料：蚊子炸弹（血囊 1＋蚊 4，`wurt_mosquito_craft_2`）；万圣疯科学"乐观实验"（蚊 1＋红蘑菇 1＋理智 10，产物瓶装／壶装乐观混合剂） | [炸弹](../../../raw/current/scripts/recipes.lua#L114-L114)、[药剂](../../../raw/current/scripts/recipes.lua#L1421)、[实验名](../../../raw/current/scripts/languages/chinese_s.po#L346374-L346377)、[产物名](../../../raw/current/scripts/languages/chinese_s.po#L346339-L346347) |
| 产物 | 死亡 50% 出血囊；血囊／麝香／注射液的物品侧各归 [[reference/prefabs/mosquitosack]]／[[reference/prefabs/mosquitomusk]]／[[reference/prefabs/mosquitomermsalve]] | [掉落表](../../../raw/current/scripts/prefabs/mosquito.lua#L25-L28) |

### 球状光虫

| 环节 | 内容 | 证据 |
|---|---|---|
| 获得 | [[reference/prefabs/lightflier-flower#惊出召回与回巢|光虫花]]采摘惊出 | [惊出](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L242-L261) |
| 消费 | `lightbattery` 标签被三类容器当光电池：[[reference/prefabs/mushroom_light|蘑菇灯与菌伞灯]]（两灯均放行 `lightbattery`，半径按合格槽数变化、强度系数固定。普通档保鲜基础倍率 0.25，满鲜且其他乘数保持 1 时推算约 8 天。有 `fulllighter` 槽时，灯固定用 5.5 半径，暂停直属槽内光虫的自然衰败。到期按叠内每只生成 1 个荧光果 `lightbulb`，先移除光虫，再尝试放回容器）、赫奇 Hutch（容器同 chester 无 itemtest 限制，照明电池按标签找）、yots_lantern_post（同标签放行） | [标签](../../../raw/current/scripts/prefabs/lightflier.lua#L444-L444)、[灯 itemtest](../../../raw/current/scripts/containers.lua#L670-L682)、[电池判定](../../../raw/current/scripts/prefabs/mushroom_light.lua#L113-L117)、[半径与保鲜档](../../../raw/current/scripts/prefabs/mushroom_light.lua#L119-L148)、[倍率](../../../raw/current/scripts/tuning.lua#L2092)、[启迪碎片标签](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L104-L106)、[到期结算](../../../raw/current/scripts/standardcomponents.lua#L937-L972)、[Hutch](../../../raw/current/scripts/prefabs/hutch.lua#L134-L136)、[灯笼柱](../../../raw/current/scripts/containers.lua#L688-L688) |
| 死亡产物 | 普通死亡 100% 掉 1 个荧光果 `lightbulb`，着火或焦态按燃烧掉落处理 | [掉落表](../../../raw/current/scripts/prefabs/lightflier.lua#L13-L16)、[燃烧掉落](../../../raw/current/scripts/components/lootdropper.lua#L415-L444) |
| WX-78 | `lightflier` 是 light2（强光）电路的扫描源（上限 6 份）；注意 light2 的配方材料是萤火虫不是球状光虫 | [扫描定义](../../../raw/current/scripts/wx78_moduledefs.lua#L1447)、[配方](../../../raw/current/scripts/recipes.lua#L772-L772) |
| Wormwood 技能宠 | `wormwood_lightflier` 是独立注册：配方（生命 10＋荧光果 1，`wormwood_allegiance_lunar_mutations_2` 技能）经 `wormwood_mutantproxy_lightflier` 变出、挂 petleash，存活 2.5 天后消失并弹回 1 个 lightbulb；与野生 `lightflier` 是两个实体 | [配方](../../../raw/current/scripts/recipes.lua#L350-L350)、[注册](../../../raw/current/scripts/prefabs/wormwood_lightflier.lua#L207-L207)、[寿命](../../../raw/current/scripts/tuning.lua#L7896)、[回收](../../../raw/current/scripts/prefabs/wormwood_lightflier.lua#L30-L37) |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`workable` | NET 动作、1 次；入包／落地后重置 | 主模拟；候选靠 `NET_workable` 标签 | [[reference/components/workable]]；[蚊子](../../../raw/current/scripts/prefabs/mosquito.lua#L218-L221)、[球状光虫](../../../raw/current/scripts/prefabs/lightflier.lua#L480-L483) |
| 组件：`inventoryitem`＋`stackable` | 只能网（蚊子可被 `mosquitograbber` 标签者徒手抓）；叠 20（默认 MEDITEM） | 主模拟；放行判定在 replica | [放行](../../../raw/current/scripts/components/inventoryitem_replica.lua#L88-L96)、[默认](../../../raw/current/scripts/components/stackable.lua#L28-L28) |
| 组件：`perishable` | 两者都是 960 秒（2 天）；进容器走表、落地暂停、喂食重置 | `MakeFeedableSmallLivestock` 这一份 | [[reference/components/perishable]]；[开关](../../../raw/current/scripts/standardcomponents.lua#L980-L1002) |
| 组件：`combat`／`health` | 蚊 100 血、伤 3、周期 7、距离 1.75；球状光虫 25 血、无主动攻击 | 主模拟；combat/health 在 replica 白名单 | [数值](../../../raw/current/scripts/tuning.lua#L1547-L1553)、[球状光虫](../../../raw/current/scripts/tuning.lua#L5665-L5672)、[白名单](../../../raw/current/scripts/entityreplica.lua#L5-L26) |
| 组件：`follower`／`formationfollower` | 蚊：leader 只由蚊子炸弹设置；球状光虫：编队成员驱动绕玩家 | 主模拟；formationleader 是隐形协调实体 | [炸弹设 leader](../../../raw/current/scripts/prefabs/mosquitobomb.lua#L49-L51)、[编队](../../../raw/current/scripts/prefabs/lightflier.lua#L511-L518)、[协调者注册](../../../raw/current/scripts/prefabs/formationleader.lua#L18-L18) |
| 组件：`grabbableoverridetag` | 蚊子把徒手拾取门禁改写为 `mosquitograbber` | 客户端候选＋服务端结算都在 inventoryitem replica | [设置](../../../raw/current/scripts/prefabs/mosquito.lua#L208)、[判定](../../../raw/current/scripts/components/inventoryitem_replica.lua#L88-L96) |
| 组件：`eater` | 球状光虫限 `FOODTYPE.VEGGIE`，被喂蔬菜重置计时；蚊子默认杂食 | 主模拟 | [球状光虫](../../../raw/current/scripts/prefabs/lightflier.lua#L485-L486)、[oneat](../../../raw/current/scripts/standardcomponents.lua#L931-L935) |
| SG／Brain：`SGmosquito`／`mosquitobrain` | 喝血涨肚、死亡分叉（普通／自爆）、回巢、追击 | 主模拟 | [SG](../../../raw/current/scripts/stategraphs/SGmosquito.lua#L229-L229)、[Brain](../../../raw/current/scripts/brains/mosquitobrain.lua#L91-L107) |
| SG／Brain：`SGlightflier`／`lightflierbrain` | 惊出、编队跟随、逃离威胁、双路回巢（休眠日相监听／清醒 Brain） | 主模拟；`burn_on_electrocute`（电击转燃烧） | [SG](../../../raw/current/scripts/stategraphs/SGlightflier.lua#L169-L169)、[Brain](../../../raw/current/scripts/brains/lightflierbrain.lua#L88-L131)、[电击](../../../raw/current/scripts/prefabs/lightflier.lua#L469-L469) |
| API／数据：`ACTIONS.NET`／`MURDER`／`GOHOME` | 捕捉、处决、回巢三个入口 | 通用链详见 [[reference/prefabs/bee-fireflies]] | [NET](../../../raw/current/scripts/actions.lua#L1860-L1879)、[MURDER](../../../raw/current/scripts/actions.lua#L3167-L3202)、[GOHOME](../../../raw/current/scripts/actions.lua#L2957-L2967) |
| API／数据：`NAUGHTY_VALUE` | 球状光虫 1 点淘气；蚊子无键不涨 | 克劳斯按 prefab 查表 | [表](../../../raw/current/scripts/constants.lua#L2270-L2298)、[消费](../../../raw/current/scripts/components/kramped.lua#L89-L89) |
| 关联 Prefab：[[reference/prefabs/lightflier-flower|光虫花]] | 出生宿主与召回者（`lightflier_home`） | 洞穴世界态，以 `childspawner` 记录巢外子体 | [认家标签](../../../raw/current/scripts/brains/lightflierbrain.lua#L43-L44)、[接线](../../../raw/current/scripts/prefabs/lightflier_flower.lua#L408-L412) |
| 关联 Prefab：`mosquitobomb` | 蚊子的刷怪入口与 leader 来源 | 弹道与爆炸伤害归 [[reference/prefabs/ranged-weapons]] | [刷怪](../../../raw/current/scripts/prefabs/mosquitobomb.lua#L45-L51) |
| 关联 Prefab：`butterfly` | 同属可网捕活体 | **本体页已收口**：[[reference/prefabs/butterfly]]，本页不重复 | [[reference/prefabs/butterfly]] |
| 关联 Prefab：`moonbutterfly` | 同族发光虫对照（月岛 vs 洞穴） | 本体页已收口：[[reference/prefabs/moonbutterfly]] | [[reference/prefabs/moonbutterfly]] |
| 关联 Prefab：`wormwood_lightflier` | Wormwood 技能宠（独立注册、独立 Brain） | 需技能与 petleash 名额 | [注册](../../../raw/current/scripts/prefabs/wormwood_lightflier.lua#L207-L207) |
| 关联 Prefab：`beeguard` | 蜂王战召出的守卫蜂（带 `scarytoprey`，是球状光虫天敌之一） | 不归本页展开 | [[reference/prefabs/bee-fireflies]]；[标签](../../../raw/current/scripts/prefabs/beeguard.lua#L487-L487) |
| 资源：`anim/mosquito.zip`／`lightflier.zip` | bank/build 同名；蚊子肚皮符号 `body_1..4` | 只核验声明，未验证资源内容 | [assets](../../../raw/current/scripts/prefabs/mosquito.lua#L1-L4)、[assets](../../../raw/current/scripts/prefabs/lightflier.lua#L1-L4) |

## 常见陷阱与限制

- **误区：蚊子爆炸是"喝饱了血"概率事件**。自爆严格由计数驱动：初值 1、每次命中 +1、上限 4——第 4 次命中后必炸，与目标是谁无关；作祟路径则跳过计数直接进入自爆状态。[计数](../../../raw/current/scripts/prefabs/mosquito.lua#L244-L248)、[作祟](../../../raw/current/scripts/prefabs/mosquito.lua#L251-L258)
- **边界：murder 蚊子不会引发自爆**。MURDER 把本体取出放地上后直接 `Remove`，不经过 SG 死亡与 splat 状态；掉落按叠内每只 50% 重掷直接进背包。自爆伤害只来自"第 4 口"与作祟两条路径。[murder 结算](../../../raw/current/scripts/actions.lua#L3167-L3202)
- **边界：自爆的蚊子也掉血囊**。掉落在死亡状态进入时就结算（先掷后爆），`explode_pre` 播完才进 splat；作祟直接进 splat 的那条才是完全无掉落。[死亡分叉](../../../raw/current/scripts/stategraphs/SGmosquito.lua#L87-L120)
- **误区：沃特随时能徒手抓蚊子**。徒手直拾的门禁是执行者带 `mosquitograbber` 标签，而该标签只在点亮 `wurt_mosquito_craft_2` 技能**且背包里有麝香**时存在；麝香本身的"不被选敌"效果另有页面。[标签来源](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L191-L208)
- **边界：抓走的球状光虫不再回原花**。入包移除 homeseeker；放生后要重新在 10 格内找 `lightflier_home` 认家，找不到就游荡。想"回收"到蘑菇灯里当电池，直接把抓到的塞进灯槽即可，灯不要求归属。[入包](../../../raw/current/scripts/prefabs/lightflier.lua#L254-L259)、[认家](../../../raw/current/scripts/brains/lightflierbrain.lua#L47-L58)
- **边界：球状光虫在两种蘑菇灯具中分两档**。常规保鲜基础倍率为 0.25。有 `fulllighter` 槽时归零，暂停直属槽内光虫的自然衰败并用半径 5.5。到期按叠内每只各生成 1 个荧光果，尝试放回灯容器，槽变动继续更新照明。详见 [[reference/prefabs/mushroom_light#灯芯染色与衰败|灯芯与衰败]]。[灯内结算](../../../raw/current/scripts/prefabs/mushroom_light.lua#L119-L148)、[启迪碎片](../../../raw/current/scripts/prefabs/alterguardianhatshard.lua#L104-L106)、[到期结算](../../../raw/current/scripts/standardcomponents.lua#L937-L972)
- **误区：手持球状光虫／萤火虫可以照明**。入包实体进 limbo，Light 不参与场景照明；球状光虫的照明用途是容器电池（蘑菇灯／Hutch／灯笼柱），不是随身光源。[lightbattery 消费](../../../raw/current/scripts/containers.lua#L671-L672)
- **边界：杀球状光虫涨淘气**。`NAUGHTY_VALUE.lightflier = 1`，与蝴蝶同档；蚊子、蜂、萤火虫都不在表里。[表](../../../raw/current/scripts/constants.lua#L2295)
- **未核验**： mosquitoes 在海上的行为细节（`pathcaps.allowocean` 的实际寻路）；`formationleader` 组件内部运转；蚊子塘世界设置关闭时的完整表现；球状光虫花的"再生长管理器"预算细节；皮肤与音效资源内容。

## 验证记录

- 源码审阅：2026-11-14，Steam buildid 26474873。核对 `prefabs/mosquito.lua` 全文（标签、组件序、喝血计数、选敌、掉落表、livestock 接线、作祟分支、grabbableoverridetag）、`prefabs/lightflier.lua` 全文（编队、认家、入包落地、食性、可燃、掉落表、livestock 接线）、`prefabs/lightflier_flower.lua` 的生成／采摘／召回段、`prefabs/wormwood_lightflier.lua` 注册与寿命、`prefabs/formationleader.lua` 注册行、`stategraphs/SGmosquito.lua`／`SGlightflier.lua` 全文、`brains/mosquitobrain.lua`／`lightflierbrain.lua` 全文、`prefabs/mosquitobomb.lua` 刷怪段、`prefabs/pond.lua` 三注册与 pondmos 配置、`prefabs/skilltree_wurt.lua` 蚊子技能组、`components/inventoryitem_replica.lua` 拾取放行、`components/health_replica.lua` CanMurder、`components/childspawner.lua` GoHome、`standardcomponents.lua` livestock/perishable/murder 链、`actions.lua` NET／MURDER／GOHOME、`componentactions.lua` 候选、`containers.lua` 蘑菇灯／灯笼柱 itemtest、`prefabs/mushroom_light.lua` 电池结算、`prefabs/hutch.lua` 电池查找、`recipes.lua` 相关条目、`wx78_moduledefs.lua` 扫描定义、`map/forest_map.lua` 池塘放置、洞穴房间与 customize 的花的生成放置、`componentutil.lua` 尸体条件、`entityreplica.lua` 白名单、`tuning.lua`／`constants.lua` 数值、`chinese_s.po` 名称键、`scrapbookdata.lua` 两行、`prefabs/tumbleweed.lua` 获得侧。
  未覆盖：蚊子炸弹弹道本体、`formationleader` 组件内部、花的再生长管理器预算、皮肤音效、海上寻路表现。
- 修订复验：2026-11-15（B20 外部检视 R05–R08）。名称键 `LIGHTFLIER`＝球状光虫；蘑菇灯两档（preserver 常规 0.25／有 `fulllighter` 设 0 并取半径 5.5）与启迪碎片 `fulllighter`＋`lightcontainer` 标签、叠内每只结算；球状光虫休眠日相回巢（`OnEntitySleep` 装撤监听、`10+math.random()` 延时、有效家校验）与清醒 Brain 条件；splat 第 11 帧伤害点（`_combat` 门禁、排除 `lastleader` 及盟友）与 `animover` 清理、作祟直进 splat。
- 游戏运行：未运行。自爆次数由计数推导（初值 1、上限 4）；天数由 `total_day_time`＝480 秒推导（960 秒＝2 天；蘑菇灯常规档"等效 8 天"＝960/0.25，为满鲜且其余乘数不变下的推算，`fulllighter` 档基础倍率为 0，暂停直属槽内光虫的自然衰败）；掉落概率 0.5 为 chance 直读。
- 结构检查：`validate_page.py --check-indexes` 通过（见交付回报）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- 通用捕获／随身计时链：[[reference/prefabs/bee-fireflies]]、[[reference/components/perishable]]
- 蚊子产物：[[reference/prefabs/mosquitosack]]、[[reference/prefabs/mosquitomusk]]、[[reference/prefabs/mosquitomermsalve]]
- 同族页面：[[reference/prefabs/butterfly]]（已收口）、[[reference/prefabs/moonbutterfly]]（已收口）
- 光源装备：[[reference/prefabs/lantern]]

返回 [[index/reference/prefabs/critters-role-consumables-index|堆叠活物与角色消耗]]、[[index/reference/prefabs/index|Prefab 索引]]。
