---
title: "钓具箱与超级钓具箱（tacklecontainer、supertacklecontainer）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "钓具箱有 6 格，超级钓具箱有 15 格。两者均从隐士蟹商店兑换，只收带 oceanfishing_bobber／oceanfishing_lure 标签的浮标与假饵，各有贝壳、珠光皮肤和开合库存图。"
aliases: ["tacklecontainer", "supertacklecontainer", "钓具箱", "超级钓具箱", "贝壳钓具箱", "珠光钓具箱", "贝壳超级钓具箱", "珠光超级钓具箱", "海钓收纳箱", "tacklecontainer_shell", "tacklecontainer_shiny", "supertacklecontainer_shell", "supertacklecontainer_shiny"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/tacklecontainer.lua", "containers.lua", "components/container.lua", "components/inventoryitem.lua", "components/burnable.lua", "components/hauntable.lua", "actions.lua", "stategraphs/SGwilson.lua", "recipes.lua", "standardcomponents.lua", "prefabskins.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "languages/chinese_s.po", "prefabs.lua", "mainfunctions.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 钓具箱与超级钓具箱（tacklecontainer、supertacklecontainer）

## 快速判断

- 职责与适用：**同厂同构的两只可拾取收纳容器**——钓具箱 6 格（3×2）、超级钓具箱 15 格（3×5），收纳集合都是 `oceanfishing_bobber`／`oceanfishing_lure` 两种标签（浮标与假饵）。工厂 `MakeTackleContainer` 连调两次注册，差异只在传入的 bank／build／资源与名字分支。[两注册](../../../raw/current/scripts/prefabs/tacklecontainer.lua#L140-L141)、[工厂](../../../raw/current/scripts/prefabs/tacklecontainer.lua#L68-L138)
- 优先使用：查"某个浮标/假饵能不能放进去"看 `itemtestfn` 与标签来源（[[reference/prefabs/oceanfishing-accessories]]）；查"钓具箱怎么造/怎么换外观"看本页[关键流程](#关键流程)与[皮肤](#关联机制导航)；容器通用行为只读 [[reference/components/container]]。
- 重要副作用：箱子可燃，燃尽回调先 `DropEverything`（内容先落原地）再 `DefaultBurntFn`（**仅非海洋落点**生成灰烬，本体移除不受地图判断限制）；作祟只登记了裸 `hauntable` 与 `HAUNT_TINY`，**不会像本批其它容器那样被"弹飞"**；`droponopen = true` 与 `portablestorage` 组合让玩家在库存里直接开箱（链见 [[reference/prefabs/beargerfur-sack#关键流程]]）。
- 修改边界：本页只写收纳侧（格数、过滤、开合、燃烧、作祟、存档、皮肤关系）；浮标／假饵的抛投数值、装填与引力结算归 [[reference/prefabs/oceanfishing-accessories]] 与 [[reference/prefabs/fishing-tools]]，不在此重写。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `tacklecontainer`（钓具箱） | `MakeTackleContainer(name, bank, build, assets)` 返回的 `fn`：Transform／AnimState／SoundEmitter／MiniMapEntity／Network → bank／build／`closed` 动画（`scrapbook_anim = "closed"`）→ `MakeInventoryPhysics` → `MakeInventoryFloatable("small", 0.2, nil, …, {bank, anim="closed"})` → `SetPristine` → `portablestorage` → 主模拟：inspectable、container、inventoryitem、lootdropper、小燃烧＋传播、hauntable、存读 | 6 格（3×2）。布局键 `tacklecontainer`、`ui_tacklecontainer_3x2`、`type="chest"`。开合音 `hookline_2/characters/hermit/tacklebox/small_open`。[布局](../../../raw/current/scripts/containers.lua#L1609-L1626)、[注册调用](../../../raw/current/scripts/prefabs/tacklecontainer.lua#L140) |
| `supertacklecontainer`（超级钓具箱） | 同一 `fn`：只有传入的 bank／build／assets 与 `name` 不同；`name == "supertacklecontainer"` 时换大箱开合音，其余组件段完全一致 | 15 格（3×5）；布局键 `supertacklecontainer`、`ui_tacklecontainer_3x5`；开合音 `.../large_open`。[布局](../../../raw/current/scripts/containers.lua#L1638-L1655)、[声音分支](../../../raw/current/scripts/prefabs/tacklecontainer.lua#L124-L129) |

两个箱子共用同一 `Prefab(name, fn, assets, prefabs)` 调用，第四参引用全局 `prefabs`，宿主文件未定义专用依赖表。`Prefab` 构造器以传入的 `deps` 或空表为起点，再按 `PREFAB_SKINS[self.name]` 追加宿主对应的皮肤。`tacklecontainer` 加入 `tacklecontainer_shell`、`tacklecontainer_shiny`，`supertacklecontainer` 加入 `supertacklecontainer_shell`、`supertacklecontainer_shiny`。[共用调用](../../../raw/current/scripts/prefabs/tacklecontainer.lua#L137)、[两个宿主](../../../raw/current/scripts/prefabs/tacklecontainer.lua#L140-L141)、[依赖组装](../../../raw/current/scripts/prefabs.lua#L6-L18)、[两份皮肤表](../../../raw/current/scripts/prefabskins.lua#L1923-L1932)

两只共用 `_baseinventoryimagename = name`：开箱时库存图取 `GetSkinName() or _baseinventoryimagename` 再拼 `"_open"`，关箱有皮肤则回皮肤名、无皮肤则清空回默认（[开箱](../../../raw/current/scripts/prefabs/tacklecontainer.lua#L15-L24)、[关箱](../../../raw/current/scripts/prefabs/tacklecontainer.lua#L26-L44)）。

`STRINGS.NAMES` 中 `TACKLECONTAINER` 对应“钓具箱”，`SUPERTACKLECONTAINER` 对应“超级钓具箱”。`STRINGS.SKIN_NAMES` 中 `tacklecontainer_shell`、`tacklecontainer_shiny` 对应“贝壳钓具箱”“珠光钓具箱”，`supertacklecontainer_shell`、`supertacklecontainer_shiny` 对应“贝壳超级钓具箱”“珠光超级钓具箱”。[钓具箱](../../../raw/current/scripts/languages/chinese_s.po#L353010-L353012)、[超级箱](../../../raw/current/scripts/languages/chinese_s.po#L352935-L352937)、[普通箱皮肤](../../../raw/current/scripts/languages/chinese_s.po#L411210-L411217)、[超级箱皮肤](../../../raw/current/scripts/languages/chinese_s.po#L411195-L411202)

## 关键流程

### 获取与回收

- `recipes.lua` 里两只都以**隐士蟹商店兑换**出现：`hermitshop_tacklecontainer`＝空瓶 3、`TECH.HERMITCRABSHOP_THREE`、`nounlock`、`sg_state = "give"`、`product = "tacklecontainer"`（[L940](../../../raw/current/scripts/recipes.lua#L940)）；`hermitshop_supertacklecontainer`＝空瓶 6、`TECH.LOST`、同 `nounlock`／`sg_state`、`product = "supertacklecontainer"`、提示键 `NEEDSHERMITCRABSHOP_L4`（[L949](../../../raw/current/scripts/recipes.lua#L949)）。
- 回收：`DeconstructRecipe` 给拆解法杖用——钓具箱返 `cookiecuttershell` 2＋`rope` 1，超级钓具箱返 3＋2（[L1623-L1624](../../../raw/current/scripts/recipes.lua#L1623-L1624)）。
- **范围说明**：以上是 `recipes.lua` 中与本族相关的全部条目；本页没有逐一排查漂浮物、藏宝瓶、祝福、剧场奖励等非配方发放表，因此不把"商店兑换"写成唯一入口。

### 打开、过滤与自动入档

1. 开箱动作是 RUMMAGE（物品作 `invobject`）；`portablestorage` 让玩家在库存里直接打开、不丢地，完整共用链见 [[reference/prefabs/beargerfur-sack#关键流程]]（[标签](../../../raw/current/scripts/prefabs/tacklecontainer.lua#L95-L95)、[动作分支](../../../raw/current/scripts/actions.lua#L1103-L1133)）。
2. `WidgetSetup(name)` 从 `containers.params` 取布局与 `itemtestfn`，`numslots` 由 `#slotpos` 推导为 6／15（[WidgetSetup](../../../raw/current/scripts/components/container.lua#L86-L97)、[`widgetsetup`](../../../raw/current/scripts/containers.lua#L9-L17)）。
3. 过滤函数是 `item:HasAnyTag("oceanfishing_bobber", "oceanfishing_lure")`，两只共用同一份实现（超级箱直接引用钓具箱的 `itemtestfn`／`priorityfn`）（[钓具箱](../../../raw/current/scripts/containers.lua#L1628-L1632)、[超级箱](../../../raw/current/scripts/containers.lua#L1657-L1658)）。最终判定点仍是 `CanTakeItemInSlot` → `itemtestfn`。
4. `priorityfn` 复用同一函数：打开状态下新拾取的浮标／假饵会优先塞进箱；未打开时不参与"专用容器"候选——候选条件是 `not (droponopen or container.inst:HasTag("portablecontainer"))`，源码用的是 **`portablecontainer` 标签**（全 `scripts/` 只有 4 处 `HasTag` 比较、没有 `AddTag` 添加点），两只箱子实际靠 `droponopen = true` 被排除（[候选筛选](../../../raw/current/scripts/components/inventory.lua#L1469-L1494)、[容器侧同名判定](../../../raw/current/scripts/components/container.lua#L789-L798)）。
5. 入栏时 `OnPutInInventory` 强制关箱并播 `closed`（[回调](../../../raw/current/scripts/prefabs/tacklecontainer.lua#L46-L49)）。

### 燃烧、作祟与存档

- **燃烧**：`MakeSmallBurnable`＋`MakeMediumPropagator`，`SetOnBurntFn(onburnt)` 先 `DropEverything` 把内容丢在原地，再 `DefaultBurntFn`——**非海洋**落点才生成 1 份灰烬、随后移除本体，海上只掉内容不留灰（[燃烧段](../../../raw/current/scripts/prefabs/tacklecontainer.lua#L117-L119)、[onburnt](../../../raw/current/scripts/prefabs/tacklecontainer.lua#L51-L54)、[灰烬分支](../../../raw/current/scripts/standardcomponents.lua#L31-L43)）。
- **作祟**：只 `AddComponent("hauntable")` 并 `SetHauntValue(TUNING.HAUNT_TINY)`，`onhaunt` 保持默认（返回 true，仅作祟本身的光效／理智），没有 `MakeHauntableLaunch*` 的弹飞与掉物（[作祟段](../../../raw/current/scripts/prefabs/tacklecontainer.lua#L121-L122)、[默认反应](../../../raw/current/scripts/components/hauntable.lua#L1-L12)）。
- **存档**：内容物由 container 组件存读；本文件额外只记 `burnt`，读档若 `burnt` 则直接调用 `burnable.onburnt`（[存读](../../../raw/current/scripts/prefabs/tacklecontainer.lua#L56-L66)）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：container | `WidgetSetup(name)` 取对应布局与过滤；`droponopen = true`；`onopenfn`／`onclosefn` 做动画与库存图 | 仅主模拟持有；客户端由 replica 读同一份 params | [[reference/components/container]]；[装配](../../../raw/current/scripts/prefabs/tacklecontainer.lua#L103-L109) |
| 组件：burnable／propagator | 小型燃烧＋中型传播；燃尽先掉内容 | 主模拟；海上落点不生成灰烬 | [[reference/components/burnable]]；[挂载](../../../raw/current/scripts/prefabs/tacklecontainer.lua#L117-L119) |
| 组件：hauntable | 裸组件＋`HAUNT_TINY`，默认反应（不弹飞、不掉物） | 主模拟 | [[reference/components/hauntable]]；[挂载](../../../raw/current/scripts/prefabs/tacklecontainer.lua#L121-L122) |
| 组件：inventoryitem | 可拾取、可入栏；`SetOnPutInInventoryFn` 关箱；未设 `cangoincontainer = false` | 主模拟 | [[reference/components/inventoryitem]]；[回调](../../../raw/current/scripts/prefabs/tacklecontainer.lua#L112-L113) |
| 组件：lootdropper | 随实体生成，供调试／特殊掉落链使用；本文件不主动 `DropLoot` | 主模拟 | [[reference/components/lootdropper]]（若缺页见[挂载点](../../../raw/current/scripts/prefabs/tacklecontainer.lua#L115-L115)） |
| API／数据：`itemtestfn`／`priorityfn` | 两只共用一套：只收 `oceanfishing_bobber`／`oceanfishing_lure`；`priorityfn` 同函数 | 由 WidgetSetup 复制后转只读 | [过滤](../../../raw/current/scripts/containers.lua#L1628-L1632)、[只读化](../../../raw/current/scripts/components/container.lua#L86-L97) |
| 皮肤 | 两组贝壳、珠光各自跟随其 `base_prefab`。换皮时 `basic_init_fn` 设置 build 并按此刻开关状态选库存图，已打开时加 `_open`。清除时恢复默认 build 和默认库存图名。 | 主体仍按各自注册名设置布局、过滤和开合声音。虫胶钓具容器皮肤归 [[reference/prefabs/tacklestation|钓具容器]]。 | [清单](../../../raw/current/scripts/prefabskins.lua#L1923-L1932)、[超级箱两款](../../../raw/current/scripts/prefabs/skinprefabs.lua#L12633-L12653)、[普通箱两款](../../../raw/current/scripts/prefabs/skinprefabs.lua#L12666-L12686)、[两个初始化和清除函数](../../../raw/current/scripts/prefabskin.lua#L1690-L1694)、[共用初始化和清除](../../../raw/current/scripts/prefabskin.lua#L106-L134)、[布局装配](../../../raw/current/scripts/prefabs/tacklecontainer.lua#L103-L109)、[声音分支](../../../raw/current/scripts/prefabs/tacklecontainer.lua#L124-L129) |
| 资源 | 本体 `anim/tacklecontainer.zip`／`supertacklecontainer.zip`、界面 `ui_tacklecontainer_3x2`／`3x5`、库存图 `*_open`、小地图 `*.png` | 静态声明；皮肤用 `anim/dynamic/*_shell.zip` 一类动态包 | [资源注入](../../../raw/current/scripts/prefabs/tacklecontainer.lua#L68-L70)、[注册资源](../../../raw/current/scripts/prefabs/tacklecontainer.lua#L140-L141) |

## 典型接入

### 把钓具箱改成"只收浮标"

- 前提与选择：改 `containers.params.tacklecontainer` —— `WidgetSetup` 在**构造时**把 params 复制进组件并转只读（[复制与只读](../../../raw/current/scripts/components/container.lua#L86-L97)），所以必须在实体构造前改 params，而不是 `AddPrefabPostInit` 里改组件字段。
- 生效与撤销：模组加载时改的是 `containers.params` 共享表，之后新构造的箱子（含读档重建）按各自键复制新过滤；卸载模组并重载后恢复原表。`priorityfn` 与 `itemtestfn` 是两份独立引用，**必须一起替换**。**普通箱与超级箱不会互相同步**：`containers.lua` 在模块加载时就把当时的两份函数值赋给了 `supertacklecontainer`（[L1657-L1658](../../../raw/current/scripts/containers.lua#L1657-L1658)），之后再换普通箱的字段，超级箱仍指向旧函数。
- 原版依据：过滤函数与复用见 [钓具箱 params](../../../raw/current/scripts/containers.lua#L1628-L1632)；服务端与客户端都从同一 `containers.params` 取布局。

```lua
-- modmain.lua：钓具箱只收浮标（普通箱与超级箱各改各的）
local containers = GLOBAL.require("containers")

local function bobber_only(original)
    return function(container, item, slot)
        return item:HasTag("oceanfishing_bobber") and original(container, item, slot)
    end
end

local tackle = containers.params.tacklecontainer
local super = containers.params.supertacklecontainer

-- 两箱在模块加载时各自持有函数引用，必须分别替换 itemtestfn 与 priorityfn
tackle.itemtestfn = bobber_only(tackle.itemtestfn)
tackle.priorityfn = tackle.itemtestfn
super.itemtestfn = bobber_only(super.itemtestfn)
super.priorityfn = super.itemtestfn

-- 只想改普通箱：删掉 super 的两行即可——此时超级箱仍收假饵
```

- 调整与验证：用假饵（`oceanfishing_lure_*`）分别核对两箱——两处都替换后两箱都拒收；只替换普通箱时，普通箱拒收假饵、超级箱仍收（它的字段还是加载时取走的旧函数）。只想影响单只箱子得复制 `params` 到新键并换 `WidgetSetup` 的键。示例仅做语法检查，未在游戏内运行。

## 常见陷阱与限制

- **按基础实体和皮肤键选名。** `tacklecontainer.lua` 的两个 `Prefab` 返回项分别构造两种箱体。四款外观由 `CreatePrefabSkin` 注册为 `is_skin = true` 的条目，构造函数位为 `nil`。生成箱体时用 `tacklecontainer` 或 `supertacklecontainer` 作 `SpawnPrefab` 的第一参数，将对应皮肤键作为皮肤参数。[箱体工厂](../../../raw/current/scripts/prefabs/tacklecontainer.lua#L140-L141)、[皮肤工厂](../../../raw/current/scripts/prefabskin.lua#L4074-L4086)、[Prefab 构造字段](../../../raw/current/scripts/prefabs.lua#L6-L11)、[生成参数](../../../raw/current/scripts/mainfunctions.lua#L429-L437)
- **边界：两族容量差 2.5 倍**。3×2＝6 与 3×5＝15，布局键与界面动画包都不同；把超级箱的画布参数套给钓具箱会错位。
- **边界：作祟不会弹飞**。与 `battlesong_container`／`beargerfur_sack`／`slingshotammo_container` 不同，本文件没有 `MakeHauntableLaunch*`，只有默认反应的裸 `hauntable`（[对比：其它容器的 helper](../../../raw/current/scripts/standardcomponents.lua#L1337-L1340)）。
- **边界：燃烧会撒一地**。`onburnt` 先 `DropEverything`，火里烧掉等于把浮标／假饵丢进火场；没有"内容物防火"字段。
- **边界：过滤只认两个标签**。新浮标／假饵只要打上 `oceanfishing_bobber`／`oceanfishing_lure` 就能进箱（标签来源见 [[reference/prefabs/oceanfishing-accessories]]）；反过来，不带标签的钓具类物品（例如钓具广告图）进不去。
- **边界：箱子可被并进无过滤容器**。两只都没把 `cangoincontainer` 置 false（默认 true），能放进箱子／背包；但本族自身的 `itemtestfn` 只收浮标与假饵，所以**箱子之间装不进去**。

## 验证记录

- `dst_build` 记录 Steam build `26474873` 的整页核验基线，覆盖构造、布局、过滤、WidgetSetup、兑换及拆解。Steam build `26797476` 定向复核四个皮肤键、简中名、注册形态、换皮和开关库存图。
- 未覆盖：浮标／假饵的标签与数值（归既有页）、四款皮肤的贴图与动态包内容、商店等级解锁的实际流程、其它非配方发放表。
- 游戏运行：未运行；`validation` 保持 `source-reviewed`。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- [[reference/prefabs/oceanfishing-accessories]]（浮标与假饵族：标签、获取、装填）
- [[reference/prefabs/fishing-tools]]（海钓竿与钓具台等装备侧）
- [[reference/components/container]]、[[reference/components/burnable]]、[[reference/components/hauntable]]
- [[reference/prefabs/beargerfur-sack#关键流程]]（`portablestorage` 库存内打开共用链）
- [[index/reference/prefabs/ammo-sailing-index|弹药、航海补给与投放]]
- 返回 [[index/reference/prefabs/containers-documents-decor-index|容器、图纸与室内摆件（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]
