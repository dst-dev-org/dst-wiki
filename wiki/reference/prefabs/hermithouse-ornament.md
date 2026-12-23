---
title: "风铃（hermithouse_ornament）"
created: "2026-11-12"
updated: "2026-12-20"
type: prefab
summary: "隐士居所装饰件：twigs+蜗牛龟壳片在隐士商店解锁后制作（好感满级＋计分启用后随带容器的五级房屋解锁，本身没有分数阈值），放入 hermithouse2 的四个装饰槽即以跟随 FX 挂上房体并计入珍珠装饰分；1~4 级房没有装饰槽（3/4 级只挂预置假装饰 FX）；10 皮肤、风摆动画与音效走 hermithouse_ornament_fx（laundry 与 wagstaff 物品复用）。"
aliases: ["hermithouse_ornament", "风铃", "隐士屋挂饰", "隐士之家装饰", "Wind Charm", "hermithouse_ornament_bow", "hermithouse_ornament_coral", "hermithouse_ornament_driftwood", "hermithouse_ornament_mushroom", "hermithouse_ornament_saltcrystal", "hermithouse_ornament_sanddollar", "hermithouse_ornament_snowflake", "hermithouse_ornament_stocking", "hermithouse_ornament_wood", "hermithouse_ornament_wreath"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/hermithouse_ornament.lua", "prefabs/hermithouse.lua", "containers.lua", "components/pearldecorationscore.lua", "prefabskin.lua", "prefabskins.lua", "prefabs/wagstaff_items.lua", "prefabs/hermithouse_laundry.lua", "item_blacklist.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po", "entityscript.lua", "brains/molebrain.lua", "prefabs/catcoon.lua", "prefabs/skinprefabs.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 风铃（hermithouse_ornament）

## 快速判断

- 职责与适用：隐士（寄居蟹婆婆）家园的装饰物品——放进五级房屋 `hermithouse2` 的装饰槽后以 `hermithouse_ornament_fx` 跟随动画挂上房体，并给珍珠装饰分贡献点数。适合查"物品 → 房体 FX"的 CloneAsFx 组装与"装饰分按标签计点"的接入。[物品工厂](../../../raw/current/scripts/prefabs/hermithouse_ornament.lua#L134-L175)
- 优先使用：给房屋接可装饰槽 → `container`＋`itemtestfn` 标签过滤＋`itemget/itemlose` 挂 FX（本页[装饰槽与 FX](#装饰槽与-fx)）；给装饰物接皮肤风效 → `CloneAsFx`＋`OnHermitHouseOrnamentSkinChanged` 模式。
- 重要副作用：`tradable.goldvalue = 3`（猪王收 3 金）；`molebait`＋`cattoy` 标签（无 `bait` 组件，鼹鼠自动选饵还要 `IsMoleBait`，本件不进该链；猫猫当玩具）；作祟只弹开（`MakeHauntableLaunch`，无点燃——本页不可燃）。[交易值](../../../raw/current/scripts/prefabs/hermithouse_ornament.lua#L166-L167)、[作祟](../../../raw/current/scripts/prefabs/hermithouse_ornament.lua#L169)
- 修改边界：隐士 NPC 好感系统（friendlevels）、珍珠装饰分全局结算与 `hermithouse` 建造链只在计分与解锁处点到为止；皮肤视觉资源不展开。未运行游戏。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `hermithouse_ornament` | `fn`：公共端 Transform/AnimState/Network＋`MakeInventoryPhysics(inst, 0.1)`、`hermithouse_ornament`＋`molebait`＋`cattoy` 标签、bank/build `hermithouse_ornament_shell` 动画 `grounded`、浮水（带 `swap_data`）→ 主模拟 `inspectable`＋`inventoryitem`＋`stackable`（40）＋`tradable`（`GOLD_VALUES.HERMITHOUSE_ORNAMENT`＝3）＋`MakeHauntableLaunch`，挂 `CloneAsFx`／`OnHermitHouseOrnamentSkinChanged` | 物品本体；皮肤经 `prefabskin` 的 `hermithouse_ornament_init_fn` 处理（见[皮肤与计分](#皮肤与计分)）。[工厂](../../../raw/current/scripts/prefabs/hermithouse_ornament.lua#L134-L175)、[注册](../../../raw/current/scripts/prefabs/hermithouse_ornament.lua#L177-L178) |
| `hermithouse_ornament_fx` | `fxfn`：Transform/AnimState/**Follower**/SoundEmitter/Network、`FX` 标签、bank/build `hermithouse_ornament_shell` 动画 `idle_loop` → 主模拟 `persists=false`，暴露 `dowind`／`AttachToParent`；客户端复刻时 `OnEntityReplicated` 重建高亮链 | 纯表现 FX：跟随房体 `follow_ornament_N` 符号位，可播 `place → idle_loop`，`dowind` 插播风摆；**同一 FX 也被 `hermithouse_laundry` 与 `wagstaff_items` 使用**（文件头 NOTE），`soundpath` 由风铃本体的发声克隆分支写入（[注入](../../../raw/current/scripts/prefabs/hermithouse_ornament.lua#L118-L125)），空路径时无 `idle_LP` 或风声，播放 `place` 时可用默认摆放音（[laundry 侧](../../../raw/current/scripts/prefabs/hermithouse_laundry.lua#L12-L17)、[wagstaff 侧](../../../raw/current/scripts/prefabs/wagstaff_items.lua#L6-L11)、[默认摆放音](../../../raw/current/scripts/prefabs/hermithouse_ornament.lua#L45-L53)）。[fxfn](../../../raw/current/scripts/prefabs/hermithouse_ornament.lua#L85-L116)、[复用注记](../../../raw/current/scripts/prefabs/hermithouse_ornament.lua#L11-L14) |

## 装饰槽与 FX

- **槽位与过滤**：五级房 `hermithouse2`（`hermithouse` 经建造升级而来）挂 `container`，四个槽位的 `itemtestfn` 只要求 `item:HasTag("hermithouse_ornament")`——洗衣物（`hermithouse_laundry`，同带此标签）与 `wagstaff_items` 的 `isornament` 物品同样可入槽。[容器过滤](../../../raw/current/scripts/containers.lua#L745-L752)、[洗衣标签](../../../raw/current/scripts/prefabs/hermithouse_laundry.lua#L28-L29)
- **挂接（真实物品入槽路径）**：房屋监听 `itemget`/`itemlose`——入槽即 `item:CloneAsFx()` 生成 FX，再由 `AttachFxToSlot` 先 `fx:AttachToParent(inst)`（首行 `entity:SetParent`，服务端顺带播落位动画/音效）后 `Follower:FollowSymbol(房体, "follow_ornament_"..slot)`；`itemlose` 走 `RemoveDecor` 显式 `Remove`。另有两条显式 `Remove`：同槽替换（`AddDecor` 先删旧 FX 再挂新的）与换皮重挂（`OnHermitHouseOrnamentSkinChanged` → `owner:RefreshDecor(item)`，`RefreshDecor` 同样先 `Remove` 再重建）。[挂接与替换](../../../raw/current/scripts/prefabs/hermithouse.lua#L58-L86)、[监听](../../../raw/current/scripts/prefabs/hermithouse.lua#L827-L830)
- **克隆细节**：`CloneAsFx` 带上原物品的皮肤 build 与 `skin_id`。仅在 `skin_nosound` 未设置时写 `soundpath`，无皮肤用 `shell` 音效集。路径为空时省略 `idle_LP` 循环音和风声，处于 `place` 动画时可播默认 `stocking_place`。[CloneAsFx](../../../raw/current/scripts/prefabs/hermithouse_ornament.lua#L118-L125)、[声音分支](../../../raw/current/scripts/prefabs/hermithouse_ornament.lua#L39-L66)、[挂接](../../../raw/current/scripts/prefabs/hermithouse_ornament.lua#L68-L78)
- **预置假装饰（3/4 级房，无容器）**：`lvl3_master_postinit` 先在 4 号槽生成一份假洗衣 FX，`lvl4_master_postinit` 再在 2 号槽补一份假风铃 FX——`AddFakeLaundry`／`AddFakeOrnament` 直接 `SpawnPrefab("hermithouse_ornament_fx")` 后 `AttachToParent`，不经物品入槽、不写容器；无容器分支换 yule 皮肤时，还会按 2 号假风铃当前皮肤在"无皮↔`wreath`"之间 `Remove` 后重建。所以"房体上有装饰 FX"不等于"有装饰槽"：可交互与计分都要五级 `hermithouse2` 的容器。[假装饰](../../../raw/current/scripts/prefabs/hermithouse.lua#L88-L96)、[3 级](../../../raw/current/scripts/prefabs/hermithouse.lua#L205-L208)、[4 级](../../../raw/current/scripts/prefabs/hermithouse.lua#L315-L318)、[换皮重建](../../../raw/current/scripts/prefabs/hermithouse.lua#L179-L188)
- **默认填充与换皮**：升级到 `hermithouse2` 时，1／4 槽放无皮的 `hermithouse_laundry_socks`／`hermithouse_laundry_shorts`，2／3 槽放无皮风铃／盐晶风铃，房屋为 yule 时改放花环／长袜。之后换入 yule，要求 2／3 槽恰为无皮风铃／盐晶风铃，再改为花环／长袜。目标为非 yule（含清皮）时，要求当前 2／3 槽恰为花环／长袜，再改回无皮风铃／盐晶风铃。两个方向都要求 1／4 槽为各自的无皮默认洗衣物。混搭会跳过联动，满足条件时 `ReskinEntity` 后物品侧刷新挂件。[升级填充](../../../raw/current/scripts/prefabs/hermithouse.lua#L490-L511)、[精确匹配](../../../raw/current/scripts/prefabs/hermithouse.lua#L99-L105)、[换皮](../../../raw/current/scripts/prefabs/hermithouse.lua#L155-L189)
- **制作解锁（三层门禁，风铃只看"带容器"）**：配方 `Recipe2("hermithouse_ornament", {Ingredient("twigs", 1), Ingredient("slurtle_shellpieces", 1)}, TECH.LOST, …)` 是隐藏配方（`TECH.LOST`），由隐士商店 `craftingstation` 按 `LearnItem`/`ForgetItem` 动态开关——外层是寄居蟹好感满级＋珍珠装饰分组件启用；进入外层后风铃那一行只判 `inst.components.container ~= nil`（即房屋已升级到 `hermithouse2`），**没有独立的当前装饰分阈值**（`UNLOCKABLE_RECIPES` 另四项才按 `minscore`/`maxscore` 开关，源码注释即 `"hermithouse_ornament" unlocks with "hermithouse2"`）。[配方](../../../raw/current/scripts/recipes.lua#L978)、[解锁判定](../../../raw/current/scripts/prefabs/hermithouse.lua#L246-L265)、[配方表与注释](../../../raw/current/scripts/prefabs/hermithouse.lua#L18-L25)

## 皮肤与计分

Steam build `26797476` 中，以下十种皮肤以物品 `hermithouse_ornament` 为基底，简中键均为 `n/a`。其中 `hermithouse_ornament_bow`、`hermithouse_ornament_snowflake`、`hermithouse_ornament_stocking`、`hermithouse_ornament_wreath` 列入冬日盛宴活动锁。另六种为 `hermithouse_ornament_coral`、`hermithouse_ornament_driftwood`、`hermithouse_ornament_mushroom`、`hermithouse_ornament_saltcrystal`、`hermithouse_ornament_sanddollar`、`hermithouse_ornament_wood`。[逐名注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L7013-L7112) [清单](../../../raw/current/scripts/prefabskins.lua#L1076-L1088) [简中键](../../../raw/current/scripts/languages/chinese_s.po#L402260-L402307) [活动锁](../../../raw/current/scripts/item_blacklist.lua#L474-L477)

换皮时更新物品的 build、bank 和库存图，已入槽的物品通知屋主刷新装饰；挂在房上的 FX 由物品克隆，传入皮肤 build 与 `skin_id`。`hermithouse_ornament_stocking` 注册 `nosound`，主模拟应用皮肤时置为 `skin_nosound`。长袜克隆的 `soundpath` 为空，跳过依赖路径的风声与循环音，处于 `place` 动画时仍可播放默认 `stocking_place`。[换皮与清除](../../../raw/current/scripts/prefabskin.lua#L3967-L3987) [库存图](../../../raw/current/scripts/prefabskin.lua#L106-L121) [长袜声音标记](../../../raw/current/scripts/prefabs/skinprefabs.lua#L7083-L7092) [标记读取](../../../raw/current/scripts/prefabskin.lua#L20-L50) [FX 克隆与刷新](../../../raw/current/scripts/prefabs/hermithouse_ornament.lua#L118-L132) [默认摆放音](../../../raw/current/scripts/prefabs/hermithouse_ornament.lua#L45-L53)

珍珠装饰分（`pearldecorationscore`）每周期扫描房屋 `container`：非洗衣类物品按标签计 ORNAMENTS 点——`wagstaff_item` 每件 8 分、活动期带 `hermithouse_winter_ornament` 标签的冬季皮肤每件 4 分、其余（含本页基础皮肤）每件 2 分；`hermithouse_winter_ornament` 标签在皮肤初始化时按 `SKINS_EVENTLOCK[build] == WINTERS_FEAST` 动态增删，且计分侧还要求当前处于冬日盛宴。洗衣物不计分。[计分](../../../raw/current/scripts/components/pearldecorationscore.lua#L534-L553)、[标签增删](../../../raw/current/scripts/prefabskin.lua#L3967-L3977)、[数值](../../../raw/current/scripts/tuning.lua#L9256-L9258)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`inventoryitem`／`stackable`／`tradable`／`inspectable` | 可拾取 40 叠、猪王 3 金、可检视 | 仅主模拟；不可燃、无 fuel | [[reference/components/inventoryitem]]、[[reference/components/tradable]]；[组件段](../../../raw/current/scripts/prefabs/hermithouse_ornament.lua#L160-L169) |
| 组件：`floater` | 浮水（small，带 `swap_data` 换持握图标） | 两端构造即挂 | [[reference/components/floater]]；[调用](../../../raw/current/scripts/prefabs/hermithouse_ornament.lua#L151-L152) |
| API／数据：`molebait`／`cattoy` 标签 | 仅标签；鼹鼠 TAKEBAIT 还要 `IsMoleBait`（`bait` 组件或 `bell`），本件不进自动选饵链；`cattoy` 供猫猫玩具判定 | 消费方在各自 AI | 无独立 Wiki 页；[选饵条件](../../../raw/current/scripts/brains/molebrain.lua#L56-L73)、[catcoon](../../../raw/current/scripts/prefabs/catcoon.lua#L274) |
| 关联 Prefab：`hermithouse`／`hermithouse2` | 容器宿主与 FX 挂靠点：真实物品入槽才 `CloneAsFx` 挂 FX，升级到 `hermithouse2` 时自动填充 2/3 槽 | 四槽容器只在 `hermithouse2`；3/4 级房只有固定槽位的预置假装饰 FX，无可交互槽、不计分 | [[reference/prefabs/hermithouse#施工与换屋|房屋建造链]]；[容器接线](../../../raw/current/scripts/prefabs/hermithouse.lua#L825-L832)、[假装饰](../../../raw/current/scripts/prefabs/hermithouse.lua#L315-L318) |
| 关联 FX：`hermithouse_ornament_fx` | 入槽后由 `CloneAsFx` 生成并 `FollowSymbol` 挂到房体；注册字段、清理、网络参数与高亮登记归 FX 页 | build 随物品皮肤，仅 `skin_nosound` 未设置时写 `soundpath`（无皮用 `shell`）。`persists=false` | [[reference/prefabs/king_cane_fx]] |
| 关联 Prefab：`hermithouse_laundry` | 共用 `hermithouse_ornament` 标签与同一 FX；不计装饰分 | 槽 1/4 洗衣物 | [[reference/prefabs/hermithouse-laundry]]；[FX 复用](../../../raw/current/scripts/prefabs/hermithouse_laundry.lua#L13) |
| 关联 Prefab：`wagstaff_items` | 同槽位竞品：`isornament` 的瓦格斯塔夫私人物品带同一标签、同 FX，8 分/件 | 同四槽；其获取不在本页 | Wiki 待建；[定义](../../../raw/current/scripts/prefabs/wagstaff_items.lua#L34-L37) |
| 关联 Prefab：`winter_tree` 系（冬树） | 冬季盛宴树 8 格容器凭同一 `hermithouse_ornament` 标签收风铃（树端仅作显示兼容） | `winter_twiggytree`／`winter_deciduoustree`／`winter_palmconetree` 同模板 | 口径见 [[reference/prefabs/winter-ornaments]]；[容器过滤](../../../raw/current/scripts/containers.lua#L778-L780) |
| 关联 Prefab：`hermitcrab`（隐士 NPC） | 配方解锁的 `craftingstation` 宿主与好感判定 | 满好感＋装饰分启用 | NPC 页 Wiki 待建，商店茶叶见 [[reference/prefabs/hermitcrab-tea]]；[解锁](../../../raw/current/scripts/prefabs/hermithouse.lua#L246-L265) |
| 资源：`anim/hermithouse_ornament_shell.zip` | 物品与 FX 共用 bank/build；皮肤换 build | 10 皮肤对应各自 build | [声明](../../../raw/current/scripts/prefabs/hermithouse_ornament.lua#L1-L4)、[皮肤表](../../../raw/current/scripts/prefabskins.lua#L1076-L1088) |

## 常见陷阱与限制

- **页面名勘误**：派发单工作名"隐士屋挂饰"，官方实显为 `HERMITHOUSE_ORNAMENT`＝"Wind Charm"／**风铃**；"挂饰"可作俗称检索。[po](../../../raw/current/scripts/languages/chinese_s.po#L346650-L346652)
- **风铃可以取出**：装饰槽持有实物，`itemlose` 时移除 FX。房屋换皮会联动 2／3 槽。换入 yule 只接受无皮风铃／盐晶风铃，目标为非 yule 只接受花环／长袜，且 1／4 槽均须为各自的无皮默认洗衣物。混搭会跳过联动。[精确匹配](../../../raw/current/scripts/prefabs/hermithouse.lua#L99-L105)、[换皮](../../../raw/current/scripts/prefabs/hermithouse.lua#L155-L189)
- **fx 分三层，清理证据也要分层看**：① 独立实体层——FX 有自己的 GUID、`persists=false` 不存档；② 引擎父挂＋符号跟随层——`AttachToParent` 首行 `inst.entity:SetParent(parent.entity)`，之后才 `FollowSymbol` 到 `follow_ornament_<slot>`，父挂给变换、`Follower` 给符号位；③ Lua 高亮链——`LinkHighlight` 把 FX 写进 `parent.highlightchildren`、`OnRemoveEntity = UnlinkHighlight` 反登记，客户端在 `OnEntityReplicated` 里按 `entity:GetParent()` 补链。**房体整体移除时的回收未核验**：`SetParent` 不写 `EntityScript.children`，而 `EntityScript:Remove` 的 Lua 回收只遍历 `children`（即 `AddChild` 登记过的子实体），本路径没有 `AddChild`，隐士屋也没有"整体移除时逐槽 `Remove`"的钩子；引擎父子链是否连带回收属引擎级联，本页不下断言，与 [[reference/prefabs/king_cane_fx#父挂跟随与高亮|FX 族页]] 同口径。[AttachToParent](../../../raw/current/scripts/prefabs/hermithouse_ornament.lua#L68-L83)、[挂接顺序](../../../raw/current/scripts/prefabs/hermithouse.lua#L58-L62)、[高亮链](../../../raw/current/scripts/prefabs/hermithouse_ornament.lua#L16-L37)、[AddChild](../../../raw/current/scripts/entityscript.lua#L921-L935)、[Remove 只回收 children](../../../raw/current/scripts/entityscript.lua#L1787-L1792)
- **冬季皮肤计分是"双门禁"**：物品带 `hermithouse_winter_ornament` 标签**且**当前处于冬日盛宴（`iswintersfeast`）才按 4 分计；活动外的冬季皮肤按 2 分计。装饰槽计分整块写在 `if self.inst.components.container` 内（基础 `LVL5_HOUSE` 分＋按标签统计的 `ORNAMENTS`：`wagstaff_item` 8 分、冬日盛宴期的冬季皮肤 4 分、其余 2 分）——只有五级 `hermithouse2` 有四槽容器，1~4 级房既不挂槽也不计装饰分，预置假装饰 FX 同样不计分。[计分](../../../raw/current/scripts/components/pearldecorationscore.lua#L534-L554)
- **风铃配方没有独立的当前分数阈值**：`CheckUnlocks` 里 `UNLOCKABLE_RECIPES` 四项按 `minscore`/`maxscore` 随分数开关，风铃那一行却只判 `inst.components.container ~= nil`（实质是"房屋已升到 `hermithouse2`"），且整段已在"好感满级＋计分组件启用"外层。反例：同一座五级房屋、好感满、计分启用，把 2/3 槽风铃取走使装饰分跌落，配方**不会**被锁回去（源码注释即 `"hermithouse_ornament" unlocks with "hermithouse2"`）；会让它消失的是外层失效——好感跌破满级，或计分组件被 `Disable`（如房屋搬离有效装饰区）——此时 `ClearAllUnlockedRecipes` 逐个 `ForgetItem`。已做出的风铃与已入槽的物品不受配方开关影响。[解锁判定](../../../raw/current/scripts/prefabs/hermithouse.lua#L246-L265)、[外层与清空](../../../raw/current/scripts/prefabs/hermithouse.lua#L236-L244)、[搬家开关](../../../raw/current/scripts/prefabs/hermithouse.lua#L851-L859)、[Disable](../../../raw/current/scripts/components/pearldecorationscore.lua#L263-L269)

## 验证记录

- 源码审阅：2026-11-12，Steam buildid 26474873。实读 `hermithouse_ornament.lua` 全文（物品/fx 双注册）、`hermithouse.lua` 的装饰槽挂接/解锁判定/升级填充/换皮段、`containers.lua` 的 hermithouse2 过滤、`pearldecorationscore.lua` 计分块、`prefabskin.lua` 皮肤初始化、`prefabskins.lua` 皮肤表、`wagstaff_items.lua` 与 `hermithouse_laundry.lua` 的标签/FX 复用、`item_blacklist.lua` 事件锁、`entityscript.lua` 的 `AddChild`/删除时 `children` 回收、配方与 tuning 数值、po 名称键。未覆盖：`pearldecorationscore` 全类别结算周期、`hermithouse` 建造与好感升级全链、皮肤视觉资源、房体整体移除时父挂 FX 的引擎级回收。
- 2026-11-14 内部检视（RV3）修订：R7 fx 陷阱改写为"独立实体＋SetParent 子实体＋符号位跟随"三层结构（`AttachToParent` 首行即 `SetParent`，引用换 `hermithouse_ornament.lua#L67-L68`）；R12 皮肤表引用改 L1046-L1058（原漏 wreath 所在 L1057，"10 皮肤"结论与 4 锁 winters_feast 不变）；R13 yule 换皮补"四槽恰为默认布局才执行"前置（`hermithouse.lua#L159-L163`）；R14 导航表补 `winter_tree` 系互收行；R15 核对 `soundpath` 的宿主注入与共享 FX。
- Steam build `26797476` 定向核对十个皮肤的物品宿主、简中键、库存图、活动标签和跟随 FX 的声音分支。
- 游戏运行：未运行。
- 结构检查：未执行（待主代理验收时按需运行）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
返回 [[index/reference/prefabs/collectibles-index|货币、收藏与装饰]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
