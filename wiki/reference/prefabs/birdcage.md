---
title: "鸟笼（birdcage）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "鸟笼用 occupiable 装取活鸟，用 trader 判定投喂并延迟结算。普通鸟可换蛋或种子，带 bird_mutant 的鸟改产腐烂鸟蛋或腐烂物，亮喙鸟另走月亮碎片门禁。饿死与中毒走单格货架。"
aliases: ["birdcage", "birdcage_placer", "鸟笼", "鸟笼喂食", "鸟笼换蛋", "鸟笼换种", "亮喙鸟投喂", "birdcage_adventure", "birdcage_circus", "birdcage_curly", "birdcage_gothic", "birdcage_gothicp", "birdcage_ornamental", "birdcage_pirate", "birdcage_romantic"]
tags: [prefab, building, recipe, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "prefabs/birdcage.lua", "prefabutil.lua", "recipes.lua", "languages/chinese_s.po", "constants.lua", "tuning.lua", "standardcomponents.lua", "entityscript.lua", "entityreplica.lua", "componentactions.lua", "componentutil.lua", "actions.lua", "components/occupiable.lua", "components/trader.lua", "components/shelf.lua", "components/inventory.lua", "components/inventory_replica.lua", "components/perishable.lua", "components/sleeper.lua", "components/lootdropper.lua", "components/timer.lua", "prefabs/birds.lua", "prefabs/birds_mutant.lua", "prefabs/birds_mutant_rift.lua", "prefabs/moonglass.lua", "prefabs/canary_poisoned.lua", "prefabs/structure_collapse_fx.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 鸟笼（birdcage）

## 快速判断

- 鸟笼是可建造的单鸟饲养设施。要复用装入和取出活物的流程，看 [住入、离笼与货架](#住入离笼与货架)。要调整喂食资格和产物，分别检查 `ShouldAcceptItem` 与 `DigestFood`，见 [投喂门禁与产出](#投喂门禁与产出)。
- 普通笼鸟可肉换鸟蛋、生作物换对应种子。带 `bird_mutant` 的月盲乌鸦和奇形鸟改变产物，亮喙鸟则按 `bird_mutant_rift` 走月亮碎片与冷却分支。[门禁与产出](../../../raw/current/scripts/prefabs/birdcage.lua#L106-L181)、[月盲乌鸦与奇形鸟](../../../raw/current/scripts/prefabs/birds_mutant.lua#L140-L147)、[亮喙鸟标签](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L145-L148)
- 投喂成功时先扣一件，约 2 秒后按当时的占用者结算。活鸟用占用槽，饿死后的小肉及中毒后换入的金丝雀走单格库存和货架。[扣料](../../../raw/current/scripts/components/trader.lua#L129-L155)、[投喂入队](../../../raw/current/scripts/prefabs/birdcage.lua#L183-L216)、[货架处理](../../../raw/current/scripts/prefabs/birdcage.lua#L424-L508)
- 装取、投喂、挂货架和拆除的接线均在主模拟执行。客户端动作候选由同步的组件动作和标签驱动，实际执行还经过动作及组件的门禁。[端分界](../../../raw/current/scripts/prefabs/birdcage.lua#L567-L633)、[动作候选同步](../../../raw/current/scripts/componentactions.lua#L3192-L3198)、[实际投喂动作](../../../raw/current/scripts/actions.lua#L2304-L2329)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `birdcage` | `prefablist.lua` 加载 `birdcage.lua`，由 `Prefab("birdcage", fn, …)` 返回。两端设置物理、地图图标、动画、`structure`／`cage` 标签，`SetPristine` 后主模拟继续挂载组件与监听 | 简中主名「鸟笼」来自 `STRINGS.NAMES.BIRDCAGE`。出生为空笼，配方 `TECH.SCIENCE_TWO`，需莎草纸 2、金块 6、种子 2。[加载](../../../raw/current/scripts/prefablist.lua#L135)、[注册](../../../raw/current/scripts/prefabs/birdcage.lua#L638-L657)、[构造](../../../raw/current/scripts/prefabs/birdcage.lua#L567-L600)、[名称路径](../../../raw/current/scripts/entityscript.lua#L840-L844)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L342190-L342192)、[配方](../../../raw/current/scripts/recipes.lua#L453) |
| `birdcage_placer` | 同文件 `MakePlacer` 返回放置预览，并由主体配方的 `placer` 字段引用 | 本地、非持久化的预览使用 `birdcage` bank、`bird_cage` build 和 `idle_empty` 动画。[注册](../../../raw/current/scripts/prefabs/birdcage.lua#L656-L657)、[本地工厂](../../../raw/current/scripts/prefabutil.lua#L1-L32)、[配方](../../../raw/current/scripts/recipes.lua#L453) |

### 鸟笼皮肤

Steam build `26797476` 的 8 个皮肤都绑定 `birdcage`，沿用笼体和放置预览的 `bird_cage` 基底 build。常规换皮回调在主模拟或 placer 上应用。两条恐怖鸟笼注册 `birdcage_gothic`、`birdcage_gothicp` 选用同一个 `birdcage_gothic` build。[清单](../../../raw/current/scripts/prefabskins.lua#L307-L317) [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L2350-L2435) [换皮与恢复](../../../raw/current/scripts/prefabskin.lua#L1602-L1603) [共用回调](../../../raw/current/scripts/prefabskin.lua#L106-L111) [放置预览](../../../raw/current/scripts/prefabs/birdcage.lua#L656-L657)

其余为 `birdcage_adventure` 镀金鸟笼箱子、`birdcage_circus` 神奇的杂耍、`birdcage_curly` 巴洛克鸟笼、`birdcage_ornamental` 装饰鸟笼、`birdcage_pirate` 海盗鸟笼、`birdcage_romantic` 浪漫鸟笼。[简中键](../../../raw/current/scripts/languages/chinese_s.po#L395300-L395337)

## 住入、离笼与货架

- **活鸟。** 空笼的 `occupiable.occupanttype = OCCUPANTTYPE.BIRD`，生成 `bird_occupiable` 标签。持有带 `bird` 标签的 `occupier` 时，`STORE` 经 `CanOccupy` 再从物品栏移走占用者。入笼把笼子记为鸟的 `occupier` owner，运行双方回调后把鸟登记为子对象并移出场景。笼子切到 FULL、启用交易与定时动画。有占用者时用 `HARVEST` 把同一实体交给玩家物品栏处理。空笼回调撤掉休眠组件并停用交易和动画任务。[动作筛选](../../../raw/current/scripts/componentactions.lua#L1525-L1537)、[执行](../../../raw/current/scripts/actions.lua#L2594-L2599)、[类型与占用](../../../raw/current/scripts/components/occupiable.lua#L1-L23)、[门禁与入笼](../../../raw/current/scripts/components/occupiable.lua#L52-L98)、[笼子回调](../../../raw/current/scripts/prefabs/birdcage.lua#L323-L370)、[取出活鸟](../../../raw/current/scripts/components/occupiable.lua#L104-L117)、[收取动作](../../../raw/current/scripts/actions.lua#L2670-L2684)
- **饥饿。** 笼子用鸟的 `perishable:GetPercent()` 作饥饿读数，缺组件时按 1。小动物腐坏计算先看物品栏 owner，再查 `occupier` owner。当 owner 带 `cage`、鸟带 `small_livestock` 且前置保鲜分支未命中时，笼养腐坏倍率为 0.25，湿度、温度和局部／全局倍率仍参与计算。查看状态会区分睡眠、低于 0.33 的 STARVING、低于 0.66 的 HUNGRY 和其余 OCCUPIED。[读数与查看](../../../raw/current/scripts/prefabs/birdcage.lua#L96-L98)、[状态](../../../raw/current/scripts/prefabs/birdcage.lua#L544-L565)、[小动物标签与鲜度组件](../../../raw/current/scripts/standardcomponents.lua#L1026-L1041)、[腐坏倍率](../../../raw/current/scripts/components/perishable.lua#L60-L164)、[倍率常量](../../../raw/current/scripts/tuning.lua#L2095-L2096)
- **饿死。** 当占用鸟发出 `perished`，`occupiable` 先执行空笼回调，再调 `OnBirdStarve`，最后清除占用并删除鸟。鸟笼进入 DEAD，生成一件 `smallmeat` 放入库存并挂上货架。挂货架会去掉 `occupiable`，启用 `TAKEITEM` 并监听货架物腐坏。取走时先解绑监听再恢复占用接线。[占用者腐坏](../../../raw/current/scripts/components/occupiable.lua#L75-L98)、[饿死](../../../raw/current/scripts/prefabs/birdcage.lua#L424-L441)、[挂架与取走](../../../raw/current/scripts/prefabs/birdcage.lua#L479-L508)、[动作标签与取物](../../../raw/current/scripts/components/shelf.lua#L1-L7)、[货架组件](../../../raw/current/scripts/components/shelf.lua#L34-L65)、[TAKEITEM](../../../raw/current/scripts/actions.lua#L3402-L3415)
- **中毒。** 世界有 `toadstoolspawner` 才接入 `birdpoisoned`。金丝雀吸气达到条件时向笼子推事件，笼子记下旧鸟剩余鲜度比例，移除旧鸟，进入 SICK，把新生成的 `canary_poisoned` 的当前鲜度再乘该比例并挂上货架。货架物腐坏时转 SKELETON，外观用乌鸦骨架，零延迟任务从库存第一格重新挂当时的物品。病鸟的腐坏替换是 `spoiled_food`，`Perish` 在推送 `perished` 后将替换物放回库存原槽。场景与病鸟后续行为见 [[reference/prefabs/canary-poisoned#获得鸟笼吸毒换鸟|金丝雀中毒]]。[金丝雀触发](../../../raw/current/scripts/prefabs/birds.lua#L129-L147)、[接线](../../../raw/current/scripts/prefabs/birdcage.lua#L638-L644)、[换鸟](../../../raw/current/scripts/prefabs/birdcage.lua#L457-L477)、[货架腐坏](../../../raw/current/scripts/prefabs/birdcage.lua#L408-L422)、[病鸟替换物](../../../raw/current/scripts/prefabs/canary_poisoned.lua#L106-L110)、[替换顺序](../../../raw/current/scripts/components/perishable.lua#L336-L377)
- **存读档。** 鸟笼本身存 `CAGE_STATE` 与 `bird_type`，自带的 SICK 动画由载入重启。活鸟由 `occupiable` 保存实体并读档重新 `Occupy`，货架物由 `inventory` 保存，`OnLoadPostPass` 把恢复后的第一格重新挂上货架。该批字段覆盖笼态、占用与货架，待消化任务留在运行中的笼子实体上。[笼侧保存／恢复](../../../raw/current/scripts/prefabs/birdcage.lua#L515-L542)、[活鸟保存／恢复](../../../raw/current/scripts/components/occupiable.lua#L120-L134)、[库存保存](../../../raw/current/scripts/components/inventory.lua#L192-L206)、[库存恢复](../../../raw/current/scripts/components/inventory.lua#L293-L304)、[消化任务](../../../raw/current/scripts/prefabs/birdcage.lua#L205-L216)

## 投喂门禁与产出

### 从交给鸟笼到扣料

1. 入笼启用 `trader` 后，带 `tradable` 动作组件的物品才会沿通常投喂路径对鸟笼提供 `GIVE`。服务器检查 `AbleToAccept`，包括启用状态、物品是否为拟态，以及世界设施正在睡眠等拒绝条件。笼子仅在笼鸟有 `sleeper` 时动态挂 `sleeper`，睡醒取决于鸟的默认睡醒测试与鲜度阈值 0.33。[候选动作](../../../raw/current/scripts/componentactions.lua#L1869-L1877)、[启停与睡眠](../../../raw/current/scripts/prefabs/birdcage.lua#L295-L370)、[睡醒测试](../../../raw/current/scripts/components/sleeper.lua#L94-L111)、[外层门禁](../../../raw/current/scripts/components/trader.lua#L104-L120)
2. `AcceptGift` 通过外层门禁后才调用 `WantsToAccept`，由笼子的 `ShouldAcceptItem` 决定想不想吃。普通鸟与 `bird_mutant` 分支要求有 `edible`，并命中小写 `<prefab>_seeds` 已注册、物品就是 `seeds`、物品名含 `_seeds` 或主食性为 `FOODTYPE.MEAT` 中的一项，再排除 `bird_egg`、`bird_egg_cooked`、`rottenegg`、`woby_treat`。亮喙鸟的 `bird_mutant_rift` 分支改用 `edible.foodtype == FOODTYPE.LUNAR_SHARDS`，冷却期间额外拒收 `moonglass_charged`。普通及注能月亮碎片均挂有 `tradable` 并使用 `LUNAR_SHARDS` 食性。[接受检查的接线](../../../raw/current/scripts/prefabs/birdcage.lua#L619-L623)、[拒喂清单](../../../raw/current/scripts/prefabs/birdcage.lua#L30-L39)、[分支](../../../raw/current/scripts/prefabs/birdcage.lua#L155-L181)、[碎片工厂](../../../raw/current/scripts/prefabs/moonglass.lua#L65-L78)、[两种碎片注册](../../../raw/current/scripts/prefabs/moonglass.lua#L150-L151)
3. 鸟笼沿用交易组件默认的单次一件和接收即删除，`OnGetItem` 随后排入 `60 * FRAMES` 的消化回调。拒喂测试返回假时走扑翅及音效，不扣物品。动作层的 `GIVE` 通过 `AbleToAccept` 后可返回成功，即使内部的 `AcceptGift` 拒喂。睡着时普通 `GIVE` 会先被外层拒绝，`OnGetItem` 自带的唤醒分支在动作门禁之后。[交易默认值](../../../raw/current/scripts/components/trader.lua#L25-L34)、[扣料与拒喂](../../../raw/current/scripts/components/trader.lua#L125-L164)、[动作返回值](../../../raw/current/scripts/actions.lua#L2304-L2329)、[排队及拒喂表现](../../../raw/current/scripts/prefabs/birdcage.lua#L183-L225)、[帧单位](../../../raw/current/scripts/constants.lua#L16)

### 延迟结算

| 结算时的笼鸟 | 实际产出 | 证据 |
|---|---|---|
| 普通鸟 | 主食性 `MEAT` 产 `bird_egg`。其余先尝试小写 `<prefab>_seeds` 注册，命中出该种子，未命中再抽鸟粪 `guano`。通用种子 `seeds` 走抽鸟粪分支 | [普通分支](../../../raw/current/scripts/prefabs/birdcage.lua#L123-L147)。物品入口见 [[reference/prefabs/bird-egg#获得路径|鸟蛋]]、[[reference/prefabs/farm-crop-seeds#获得与掉种|专用种子]]、[[reference/prefabs/generic-seeds|通用种子]]、[[reference/prefabs/fertilizer-materials#获得与生成|鸟粪]] |
| 带 `bird_mutant` 的月盲乌鸦和奇形鸟 | `MEAT` 产 `rottenegg`，其他已受理饲料产 `spoiled_food` | [分流](../../../raw/current/scripts/prefabs/birdcage.lua#L123-L147)、[两种变异鸟注册](../../../raw/current/scripts/prefabs/birds_mutant.lua#L284-L285)。见 [[reference/prefabs/mutant-birds#鸟笼消费|变异鸟的笼内行为]] |
| 带 `bird_mutant_rift` 的亮喙鸟（`mutatedbird`） | `LUNAR_SHARDS` 中，`moonglass_charged` 的回调命中该鸟的 `do_drop_brilliance` 才掉一个 `purebrilliance` 并清旗标。普通月亮碎片可喂饱，当前分支未配置产物。 | [月亮碎片分支](../../../raw/current/scripts/prefabs/birdcage.lua#L106-L122)、[饥饿重置](../../../raw/current/scripts/prefabs/birdcage.lua#L149-L152)、[亮喙鸟注册](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L265-L266)。见 [[reference/prefabs/purebrilliance#获取路径|纯粹辉煌]] |

- **鸟粪概率。** 0.33 是 `TryLuckRoll` 的基值。以投喂者运气 `l` 计算，`l < 0` 时阈值为 `0.33 + abs(l)`，`l > 0` 时为 `0.33 × 0.2 / (0.2 + l)`，零运气或缺投喂者用基值。命中后将生成的鸟粪实体缩放为 0.33。[基础值](../../../raw/current/scripts/tuning.lua#L9386)、[公式与掉落](../../../raw/current/scripts/prefabs/birdcage.lua#L100-L104)、[缩放](../../../raw/current/scripts/prefabs/birdcage.lua#L135-L145)、[取运气和比较](../../../raw/current/scripts/componentutil.lua#L2203-L2214)、[投掷](../../../raw/current/scripts/componentutil.lua#L2237-L2251)
- **亮喙鸟计数与冷却。** 受理注能月亮碎片时立即给当前鸟计数。默认达到 3 份便把计数清零，开启 480 秒冷却并更新发光，随即设 `do_drop_brilliance`。冷却跟鸟的 `timer` 组件走，存读档保存剩余时间。未达阈值的计数由鸟的 `OnSave` 写为 `infused_eaten`，`OnLoad` 却读取 `_infused_eaten`，原版正常存档恢复为 0。[计数与排队](../../../raw/current/scripts/prefabs/birdcage.lua#L205-L216)、[阈值和冷却常量](../../../raw/current/scripts/tuning.lua#L8871-L8872)、[一天时长](../../../raw/current/scripts/tuning.lua#L19-L20)、[冷却及光效](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L68-L103)、[计数保存／读取](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L113-L121)、[计时器保存／恢复](../../../raw/current/scripts/components/timer.lua#L122-L142)
- **换鸟、取鸟与拆笼。** 消化回调重新读 `GetBird(inst)`，有有效鸟且有 `perishable` 就把鲜度设回 1。掉落分支先于这项检查，取走笼鸟后仍可能由空笼结算已受理的肉并掉普通鸟蛋。亮喙鸟的产物旗标存在该鸟身上，没绑到触发阈值的第 3 份饲料。先执行的合格注能碎片回调可以消耗此旗标。拆笼移除实体时取消该笼的待执行任务。[读占用者](../../../raw/current/scripts/prefabs/birdcage.lua#L57-L59)、[消化与回满](../../../raw/current/scripts/prefabs/birdcage.lua#L106-L153)、[旗标与排队](../../../raw/current/scripts/prefabs/birdcage.lua#L205-L216)、[拆笼](../../../raw/current/scripts/prefabs/birdcage.lua#L372-L388)、[移除清任务](../../../raw/current/scripts/entityscript.lua#L1738-L1754)

## 关联机制导航

| 类型／对象 | 鸟笼的接入 | 阶段与条件 | Wiki／源码 |
|---|---|---|---|
| `occupiable`、鸟的 `occupier` | 入笼、出笼、占用者腐坏，货架结束后恢复占用回调 | 主模拟。原版普通鸟和两类变异鸟工厂挂载占用组件 | [[reference/components/occupiable]]、[[reference/components/occupier]]、[笼子配置](../../../raw/current/scripts/prefabs/birdcage.lua#L607-L611)、[普通鸟](../../../raw/current/scripts/prefabs/birds.lua#L330)、[月盲乌鸦与奇形鸟](../../../raw/current/scripts/prefabs/birds_mutant.lua#L166)、[亮喙鸟](../../../raw/current/scripts/prefabs/birds_mutant_rift.lua#L176) |
| `trader`、`lootdropper` | 收取与拒喂分开，消化调用 `SpawnLootPrefab` 抛出产物，锤完调用 `DropLoot` | 主模拟。有活占用鸟时开启交易 | [[reference/components/trader]]、[[reference/components/lootdropper]]、[挂载与接线](../../../raw/current/scripts/prefabs/birdcage.lua#L602-L623)、[产物生成和抛出](../../../raw/current/scripts/components/lootdropper.lua#L382-L411) |
| `inventory`、`shelf` | 单槽库存存死鸟产物或病鸟，货架切换 `TAKEITEM` 与占用资格 | 主模拟。读档后重挂第一格 | [[reference/components/inventory]]、[[reference/components/shelf]]、[挂载](../../../raw/current/scripts/prefabs/birdcage.lua#L628-L633)、[货架回调](../../../raw/current/scripts/prefabs/birdcage.lua#L479-L508)、[读档](../../../raw/current/scripts/prefabs/birdcage.lua#L535-L542) |
| `inspectable`、`sanityaura`、`sleeper` | 查看笼态，转发活占用鸟 `sanityaura:GetBaseAura(observer)`，按鸟的休眠能力挂载或拆掉笼侧休眠组件 | 主模拟。占用鸟缺光环时笼侧返回 0。带 `bird_mutant` 的工厂配置负光环 | [[reference/components/inspectable]]、[[reference/components/sanityaura]]、[[reference/components/sleeper]]、[工厂接线](../../../raw/current/scripts/prefabs/birdcage.lua#L602-L603)、[光环挂载](../../../raw/current/scripts/prefabs/birdcage.lua#L625-L626)、[光环转发](../../../raw/current/scripts/prefabs/birdcage.lua#L510-L513)、[休眠生命周期](../../../raw/current/scripts/prefabs/birdcage.lua#L323-L370)、[变异鸟光环](../../../raw/current/scripts/prefabs/birds_mutant.lua#L175-L176) |
| `workable`、`collapse_small` | `HAMMER` 工量为 4。完成时先取下活鸟并在笼位触发 `OnDropped`，再结算配方返料、卸空库存、生成金属材质的倒塌效果并移除笼子 | 主模拟。普通未烧毁配方返料按 0.5 向上取整，莎草纸 1、金块 3、种子 1 | [[reference/components/workable]]、[[reference/prefabs/collapse_big|倒塌效果]]、[工量接线](../../../raw/current/scripts/prefabs/birdcage.lua#L613-L617)、[拆除](../../../raw/current/scripts/prefabs/birdcage.lua#L372-L388)、[双体 FX 注册](../../../raw/current/scripts/prefabs/structure_collapse_fx.lua#L94-L95)、[返料默认参数](../../../raw/current/scripts/components/lootdropper.lua#L14)、[配方读取](../../../raw/current/scripts/components/lootdropper.lua#L242-L250)、[配方返料公式](../../../raw/current/scripts/components/lootdropper.lua#L134-L158)、[系数](../../../raw/current/scripts/tuning.lua#L155-L156)、[配方](../../../raw/current/scripts/recipes.lua#L453) |
| `lunarhailbuildup` | `MakeSnowCoveredPristine` 准备雪符号，联网主模拟宿主由 `MakeSnowCovered` 挂月雹堆积，使用 Large 档 | 构造时初始化，堆积可清理状态变化更新符号 | [[reference/components/lunarhailbuildup]]、[笼侧调用](../../../raw/current/scripts/prefabs/birdcage.lua#L594-L600)、[积雪及雹量](../../../raw/current/scripts/prefabs/birdcage.lua#L635-L636)、[联网挂载条件](../../../raw/current/scripts/standardcomponents.lua#L843-L863)、[符号更新接线](../../../raw/current/scripts/standardcomponents.lua#L891-L899)、[Large 档参数](../../../raw/current/scripts/standardcomponents.lua#L923-L928) |
| 动作同步、动画与资源 | `occupied`、`bird_occupiable`、`trader`、`takeshelfitem` 驱动动作选择。库存属于可复制组件，`inventory_classified` 的创建在同一构造器按 `player` 标签筛选。鸟笼用 `birdcage` bank、`bird_cage` build 和鸟的 build 覆盖。 | 动作候选检查标签。笼态选择动画后缀，`canary_poisoned` 与 `mutatedbird` 分别映射 `canary` 与 `bird_lunar` build 前缀 | [动作表同步](../../../raw/current/scripts/componentactions.lua#L3192-L3198)、[场景占用动作](../../../raw/current/scripts/componentactions.lua#L639-L643)、[场景货架动作](../../../raw/current/scripts/componentactions.lua#L791-L795)、[交易标签](../../../raw/current/scripts/components/trader.lua#L1-L13)、[复制清单](../../../raw/current/scripts/entityreplica.lua#L5-L26)、[库存复制构造](../../../raw/current/scripts/components/inventory_replica.lua#L9-L33)、[动画声明](../../../raw/current/scripts/prefabs/birdcage.lua#L1-L13)、[鸟种覆盖](../../../raw/current/scripts/prefabs/birdcage.lua#L41-L94) |

## 常见陷阱与限制

- 需要变更投喂规则时，连同 `SetAcceptTest` 对应的门禁和 `OnGetItem` 内排入消化的条件一起检查。只开放接收可能让交易层已删除饲料，消化任务却没有入队。动 `DigestFood` 时也要检查 60 帧内退出和换鸟的场景，回调收到的食物已由交易层移除，结算查的是执行当下的占用者。[删除和回调顺序](../../../raw/current/scripts/components/trader.lua#L129-L155)、[门禁与入队](../../../raw/current/scripts/prefabs/birdcage.lua#L155-L216)、[结算](../../../raw/current/scripts/prefabs/birdcage.lua#L106-L153)
- 定制空笼装入门禁时保留 `CanOccupy` 或等价外层验证。原版 `STORE` 会先检查空位、对应标签和 `occupier`，直接调用 `Occupy` 的内部条件只有空位、非空对象和 `occupier` 组件。[STORE](../../../raw/current/scripts/actions.lua#L2594-L2599)、[两个组件入口](../../../raw/current/scripts/components/occupiable.lua#L52-L73)

## 验证记录

- 源码审阅覆盖 Steam buildid 26474873 的主体与放置预览、组件接线、活鸟与货架、投喂门禁及结算、拆除和存读档。
- Steam build `26797476` 定向核对八个皮肤的注册、宿主、简中键与共用 build。
- 未覆盖皮肤资源实显、地图生成候选的实际投放、病鸟取出后的状态图全路径。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-food-storage-index|厨房与储藏设施]]。
