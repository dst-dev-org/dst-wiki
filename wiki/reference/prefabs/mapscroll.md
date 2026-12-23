---
title: "地图卷轴与漩涡地图（mapscroll、mapscroll_tricker、mapscroll_sharkboi、mapscroll_crabking、mapscroll_pirate）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "普通卷轴制作时尝试记图，同会话成功合并后自毁；伪装卷轴参与珍珠任务。mapscroll_sharkboi、mapscroll_crabking、mapscroll_pirate 可经 MakeWhirlpoolScroll 转换为危险巨型漩涡地图，读取时揭示启用的入口。"
aliases: ["mapscroll", "mapscroll_tricker", "mapscroll_sharkboi", "mapscroll_crabking", "mapscroll_pirate", "危险巨型漩涡地图", "地图卷轴", "完全无人岛地图", "漩涡地图", "地图卷轴与漩涡地图", "Map Scroll", "Map of Totally Uninhabited Island"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/mapscroll.lua", "components/maprecorder.lua", "components/builder.lua", "prefabs/player_classified.lua", "prefabs/player_common.lua", "prefabs/wagstaff_npc.lua", "components/wagpunk_arena_manager.lua", "prefabs/hermitcrab.lua", "prefabs/cartography_prototyper.lua", "components/erasablepaper.lua", "actions.lua", "componentactions.lua", "entityscript.lua", "recipes.lua", "strings.lua", "tuning.lua", "languages/chinese_s.po", "components/mapspotrevealer.lua", "components/sharkboimanager.lua", "prefabs/sharkboi_arena_shadow.lua", "prefabs/sharkboi_arena_shadow_data.lua", "stategraphs/SGcrabking.lua", "messagebottletreasures.lua", "stategraphs/SGmonkeyqueen.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 地图卷轴与漩涡地图（mapscroll、mapscroll_tricker、mapscroll_sharkboi、mapscroll_crabking、mapscroll_pirate）

## 快速判断

- 职责与适用：`mapscroll` 是"把某名玩家当时的探索进度写成一张纸"的消耗型地图道具；同文件的 `mapscroll_tricker` 数据同构、只在显示层伪装（检视名覆盖＋库存图标换成 `mapscroll`），真实 `prefab` 名仍是 `mapscroll_tricker`——珍珠／瓦格斯塔夫的准入正是按 prefab 名分流；它是月风暴期瓦格斯塔夫把真卷轴"复制"后的产物。要写"读图以后地图会怎样"看[关键流程](#关键流程从记录到合并)；要分辨五种注册和漩涡地图转换条件看[注册与构造](#注册与构造)。
- 优先使用：自定义"记录型地图"复用 `maprecorder` 组件（`RecordMap`／`TeachMap`／`IsTileSeeableInRecordedMap`），不要自己序列化地图；需要"读图不消耗"的另类形态时注意`TeachMap` 成功即 `Remove`。
- 重要副作用：**制作完成时尝试记图**。`builder` 交付卷轴后调 `product:OnBuilt(builder)`，经 `OnBuiltFn` 调用 `maprecorder:RecordMap(builder)`。缺 `MapExplorer` 或记录无有效数据时仍发卷轴。下述记录、合并与空白判定适用于仍有 `maprecorder` 的卷轴。读有效卷轴时要求 `IsCurrentWorld`（会话 id 相同）才合并，跨会话读返回 `WRONGWORLD` 且不消耗。空白卷轴被读时先 `Remove` 再返回 `BLANK`。
- 修改边界：`MapExplorer` 的位图格式与合并算法在引擎侧（`entity:AddMapExplorer()`，脚本只见到方法名），本页不还原其内部；珍珠／瓦格斯塔夫的任务状态机只写与卷轴有关的准入判定；未运行游戏。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `mapscroll` | `fn` → `common_clientfn`（Transform/AnimState/Network、`MakeInventoryPhysics`、bank `mapscroll`、build 默认 `mapscroll`，普通款工厂按世界切换、浮水、`mapscroll` 标签、拾取音 `paper`）→ 主模拟 `common_serverfn`：`tradable`／`inspectable`／`erasablepaper`／`maprecorder`（接 `SetOnTeachFn`、`SetOnDataChangedFn`）／`inventoryitem`／`fuel`(15)＋小燃＋传播＋`hauntable`，`OnBuiltFn = OnBuilt` | 正常制作完成时尝试记图，失败仍交付卷轴；洞穴里造的会切 `mapscroll_cave` 的 build 与图标，仅普通款主模拟在 `CREATING_SCRAPBOOK_DATA` 时设置 `scrapbook_tex = "mapscroll"`。[工厂](../../../raw/current/scripts/prefabs/mapscroll.lua#L60-L125) |
| `mapscroll_tricker` | `fn_tricker`：同 `common_clientfn`＋`common_serverfn`，额外 `inspectable.nameoverride = "mapscroll"` 与 `ChangeImageName("mapscroll")` | 洞穴里初始也用普通外观，另伪装两个**显示**字段：`inspectable.nameoverride`（检视标题）与 `ChangeImageName("mapscroll")`（库存图标），记录组件与门禁完全同构；`item.prefab` 不变，交易准入读的正是它；scripts 内唯一生成点是瓦格斯塔夫：先 `SpawnPrefab("mapscroll_tricker")`，再用 `TransferComponent` 把真卷轴的数据搬过去，最后 `item:Remove()` 删原卷轴。[变体](../../../raw/current/scripts/prefabs/mapscroll.lua#L127-L141)、[生成顺序](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1234-L1237) |
| `mapscroll_sharkboi`、`mapscroll_crabking`、`mapscroll_pirate` | 公共侧各用同名 build，主模拟初始也走 `common_serverfn`。仅这三种提供 `MakeWhirlpoolScroll()` | 直接生成仍有 `maprecorder`。转换后保留 `mapscroll` 标签和 `erasablepaper`，加 `whirlpoolscroll`，移除 `maprecorder` 并安装 `mapspotrevealer`。[构造与注册](../../../raw/current/scripts/prefabs/mapscroll.lua#L185-L259)、[转换与名称](../../../raw/current/scripts/prefabs/mapscroll.lua#L157-L171) |

**名称**：`STRINGS.NAMES.MAPSCROLL`＝"Map Scroll"／"地图卷轴"，`STRINGS.NAMES.MAPSCROLL_TRICKER`＝"Map of Totally Uninhabited Island"／"完全无人岛地图"；tricker 的 `nameoverride` 让检视标题按 `mapscroll` 显示。三种新卷轴默认也叫「地图卷轴」，转换后显示「危险巨型漩涡地图」（`MAPSCROLL_WHIRLPOOL`）。[po](../../../raw/current/scripts/languages/chinese_s.po#L347779-L347807)、[覆盖](../../../raw/current/scripts/entityscript.lua#L846-L850)

**漩涡地图**：存档写入 `data.whirlpoolscroll`，读档为真时重新转换。转换后不可再直接调用依赖 `maprecorder` 的 `OnBuiltFn`。玩家库存动作 `TEACH` 取文案键 `READ`，读取时查首个带 `oceanwhirlbigportal` 标签的实体。找不到返回 `MESSAGEBOTTLEMANAGER_NOT_FOUND`，找到但 `IsEnabled()` 为假返回 `WHIRLPOOL_NOT_FOUND`，两者均不耗图。取得位置且玩家有 `player_classified` 时，先排 4 帧后的 `RevealArea`，随即派 `on_reveal_map_spot_pst` 移除卷轴。[目标、移除与存读](../../../raw/current/scripts/prefabs/mapscroll.lua#L143-L183)、[制作回调](../../../raw/current/scripts/prefabs/mapscroll.lua#L26-L28)、[候选](../../../raw/current/scripts/componentactions.lua#L2806-L2810)、[动作](../../../raw/current/scripts/actions.lua#L3250-L3279)、[揭示顺序](../../../raw/current/scripts/components/mapspotrevealer.lua#L34-L68)

## 关键流程：从记录到合并

1. **记录（制作完成时一次）**：`RecordMap(target)` 先查 `target.player_classified.MapExplorer`，缺失返回 `false, "NOEXPLORER"`。否则调用 `MapExplorer:RecordMap()` 并连同会话 id、世界名、作者、`cycles + 1` 一起存。`HasData()` 为假时调用 `ClearMap()` 并返回 `false, "BLANK"`。[记录门禁与结果](../../../raw/current/scripts/components/maprecorder.lua#L45-L66) [角色生成分类实体](../../../raw/current/scripts/prefabs/player_common.lua#L2646-L2647)、[分类实体挂探索器](../../../raw/current/scripts/prefabs/player_classified.lua#L1350-L1354)
2. **写入点**：玩家制作交付卷轴后调 `prod:OnBuilt(self.inst)`，卷轴的 `OnBuiltFn` 调用 `RecordMap`。该回调不读取记录失败返回，制作仍成功。成功记下的数据对应建造者当时的探索，制作后的探索不会自动追加。[交付与完成回调](../../../raw/current/scripts/components/builder.lua#L769-L793)、[EntityScript 转发](../../../raw/current/scripts/entityscript.lua#L1726-L1735)、[卷轴回调](../../../raw/current/scripts/prefabs/mapscroll.lua#L26-L28)
3. **读图（TEACH 动作）**：`componentactions.maprecorder` 仅在 `doer == target` 且目标带 `player` 标签时挂 `ACTIONS.TEACH`；`ACTIONS.TEACH.fn` 走到 `maprecorder` 分支时调 `TeachMap(doer)`，并在 `reason == "BLANK"` 时也算动作成功（物品已在组件里被移除）。[挂动作](../../../raw/current/scripts/componentactions.lua#L1495-L1499)、[分派](../../../raw/current/scripts/actions.lua#L3268-L3273)
4. **三道门禁**，顺序固定：`HasData()` 假 → `inst:Remove()` + `false, "BLANK"`；`IsCurrentWorld()` 假（会话 id 不同，例如把主世界卷轴带到另一个存档世界）→ `false, "WRONGWORLD"`，**不扣物品**；读者没有 `MapExplorer`（脚本调用者/非玩家）→ `false, "NOEXPLORER"`，同样不扣。[门禁](../../../raw/current/scripts/components/maprecorder.lua#L68-L79)
5. **合并与销毁**：`MapExplorer:LearnRecordedMap(mapdata)` 成功（返回真）后才调 `onteachfn`（prefab 侧推 `learnmap` 事件）并 `self.inst:Remove()`；失败则原物保留。`LearnRecordedMap` 是引擎方法，脚本层只见到布尔返回值。[合并](../../../raw/current/scripts/components/maprecorder.lua#L81-L90)、[事件](../../../raw/current/scripts/prefabs/mapscroll.lua#L30-L32)
6. **揭示粒度**：唯一的"这张图里有没有某处"查询是 `IsTileSeeableInRecordedMap(target, tx, ty)`——按单个地块判断，说明记录的是**地块级探索集合**；珍珠／瓦格斯塔夫的任务正是用它检查"猴子岛所在格是否被记录过"。[查询](../../../raw/current/scripts/components/maprecorder.lua#L92-L104)、[任务用法](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L849-L864)

**存读**：`maprecorder` 的 `OnSave`／`OnLoad` 存 `mapdata`／`mapsession`／`maplocation`／`mapauthor`／`mapday` 五项；检视描述按 `STRINGS.MAPRECORDER.MAPDESC`＝"由{author}在第{day}天{location}绘制。" 拼，作者/天数缺失时用 `UNKNOWN_AUTHOR`／`UNKNOWN_DAY`。[存读](../../../raw/current/scripts/components/maprecorder.lua#L120-L148)、[描述](../../../raw/current/scripts/prefabs/mapscroll.lua#L34-L58)、[文案](../../../raw/current/scripts/languages/chinese_s.po#L339714-L339737)

## 获取入口

| 来源 | 条件与证据 |
|---|---|
| [[reference/prefabs/cartographydesk|制图桌制作]] | 配方 `featherpencil`×1＋`papyrus`×1、`TECH.CARTOGRAPHY_TWO`、**`nounlock`**（站点配方，因此没有对应 `mapscroll_blueprint`），动作串 `CARTOGRAPHY`。[桌体科技](../../../raw/current/scripts/prefabs/cartography_prototyper.lua#L119-L122)、[配方](../../../raw/current/scripts/recipes.lua#L817-L817) |
| `mapscroll_tricker` | 无配方、无掉落表：只由月风暴期瓦格斯塔夫在 `PEARLMAP` 状态下接收真卷轴后生成（见下）。[准入](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L886-L919) |
| 三种漩涡地图 | `mapscroll_sharkboi` 由[竞技场冰影](../../../raw/current/scripts/components/sharkboimanager.lua#L636-L646)指定，[作业完成](../../../raw/current/scripts/prefabs/sharkboi_arena_shadow.lua#L74-L85)时走[转换回调](../../../raw/current/scripts/prefabs/sharkboi_arena_shadow_data.lua#L31-L52)。`mapscroll_crabking` 见[帝王蟹死亡第 26 帧](../../../raw/current/scripts/stategraphs/SGcrabking.lua#L845-L850)及[宝藏额外抽取且仍有空位](../../../raw/current/scripts/messagebottletreasures.lua#L223-L239)。`mapscroll_pirate` 见[[reference/prefabs/monkeyqueen|女王的料理奖励]]（[第 12 帧](../../../raw/current/scripts/stategraphs/SGmonkeyqueen.lua#L153-L166)）。 |

**月风暴·珍珠地图链**（判定有效地图时须有 `maprecorder`，转成漩涡地图后不能通过）：`wagpunk_arena_manager:IsPearlMapValidToPearl` 要求 `item.prefab == "mapscroll_tricker"`，`IsPearlMapValidToWagstaff` 要求 `prefab ~= "mapscroll_tricker"`；两者都再要求记录里能看到 `storedx_monkey`／`storedz_monkey` 那一格。流程是"真卷轴交给瓦格斯塔夫 → 他先 `SpawnPrefab("mapscroll_tricker")`、再用 `TransferComponent` 把同一份 `maprecorder` 数据搬过去并 `Remove` 原卷轴 → 玩家把 tricker 交给珍珠"。伪装只到显示层（名称覆盖＋图标），两向准入仍读 `item.prefab` 与记录地块。隐士蟹在 `ShouldPearlAcceptMaps()` 为真时收带 `mapscroll` 标签的物品，否则以 `HERMITCRAB_REFUSE_MAPSCROLL` 拒收。[两向判定](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L849-L885)、[换取](../../../raw/current/scripts/prefabs/wagstaff_npc.lua#L1224-L1241)、[珍珠侧](../../../raw/current/scripts/prefabs/hermitcrab.lua#L206-L208)

## 典型接入

### 复用 maprecorder 做"一次性分享地图"

- 前提与选择：物品要有 `inventoryitem` 与可入栏形态；记录方必须是**玩家**（`target.player_classified` 存在）。服务端造物后用 `product:OnBuilt(builder)` 或直接 `inst.components.maprecorder:RecordMap(builder)`。
- 生效与撤销：`TeachMap` 成功即 `Remove` 本体，不经过背包扣堆叠；要"读后保留"得自己包一层，不改原组件。
- 原版依据：`maprecorder` 的三道门禁与销毁位置。[组件](../../../raw/current/scripts/components/maprecorder.lua#L68-L90)

```lua
-- modmain.lua：造出自定义卷轴后立刻写入建造者的探索进度
AddPrefabPostInit("my_map_scroll", function(inst)
    if not GLOBAL.TheWorld.ismastersim or inst.components.maprecorder == nil then
        return
    end
    inst.OnBuiltFn = function(item, builder)
        item.components.maprecorder:RecordMap(builder)
    end
end)
```

- 调整与验证：`RecordMap` 返回 `false, "BLANK"` 时物品会被 `ClearMap()` 清空，建议按返回值提示。照原版做"伪装变体"要同时设 `inspectable.nameoverride` 与 `inventoryitem:ChangeImageName(...)`（只设前者库存图标仍是变体自己的）；但 `item.prefab` 不会跟着变——任何按 prefab 名分流的准入（如珍珠／瓦格斯塔夫）都仍能识别它，别把显示伪装当成权限伪装。[变体](../../../raw/current/scripts/prefabs/mapscroll.lua#L127-L141)、[准入](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L865-L876)

## 常见陷阱与限制

- **误区："读图会揭示整张地图"。** 合并的是记录者当时**探索过**的地块集合；未探索区域、后来才探索的区域都不在。判断单点是否可见用 `IsTileSeeableInRecordedMap`。[记录](../../../raw/current/scripts/components/maprecorder.lua#L45-L66)
- **跨会话读不消耗也不生效**：`IsCurrentWorld` 比的是 `TheWorld.meta.session_identifier`，所以把卷轴带到别的存档世界读只得到 `WRONGWORLD`；`maplocation` 只用于描述里的"在洞穴里"文案与贴图。[会话](../../../raw/current/scripts/components/maprecorder.lua#L30-L32)、[错误分支](../../../raw/current/scripts/components/maprecorder.lua#L72-L74)
- **空白/坏数据的卷轴会被读掉**：`HasData()` 为假时 `TeachMap` 先 `Remove` 再返回 `BLANK`，而 `ACTIONS.TEACH.fn` 把 `BLANK` 当成功；这与 `WRONGWORLD`／`NOEXPLORER` 不同，后者保留物品。[对照](../../../raw/current/scripts/actions.lua#L3268-L3273)
- **记录型卷轴的动作文案不是"阅读"**：`ACTIONS.TEACH.strfn` 只为 `scrapbook_note`／`scrapbook_data`／`mapspotrevealer`／`recipescanner` 改文案，`maprecorder` 没分支，落在 `STRINGS.ACTIONS.TEACH.GENERIC`＝"学习"；机制与 [[reference/prefabs/stash-map]]（`mapspotrevealer` 分支，文案 READ）不同，别按海盗地图的"阅读"口径写。[strfn](../../../raw/current/scripts/actions.lua#L3250-L3259)、[文案](../../../raw/current/scripts/strings.lua#L686-L693)
- **任务验图先区分 tricker**：珍珠要求该名，瓦格斯塔夫排除该名；还须满足共用的记录与地块条件；把"完全无人岛地图"带去给瓦格斯塔夫在对应任务阶段会被以 `WAGSTAFF_MAPSCROLL_TRICKER` 拒收。别按物品名"完全无人岛"想当然当作垃圾图。[判定](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L849-L876)、[拒收](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L899-L919)
- **无堆叠、可擦、可燃**：`common_serverfn` 没有 `stackable`；挂 `erasablepaper`（默认产物 `papyrus` 莎草纸）与 `fuel`＝15、`MakeSmallBurnable`＝7.5 秒；五种注册都带 `tradable`（蓝图没有）。[组件段](../../../raw/current/scripts/prefabs/mapscroll.lua#L82-L102)、[擦除产物](../../../raw/current/scripts/components/erasablepaper.lua#L12-L17)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L349535-L349537)、[数值](../../../raw/current/scripts/tuning.lua#L1684-L1691)
- **洞穴图是同一件的 build 变体，不是第二注册**：`OnDataChanged` 按 `maplocation == "cave"` 换 build 与图标，这与普通款初始化时按当前世界选外观是两次判断。`mapscroll_cave` 没有独立注册。[注册](../../../raw/current/scripts/prefabs/mapscroll.lua#L255-L259)。[切换](../../../raw/current/scripts/prefabs/mapscroll.lua#L47-L57)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。五种卷轴初始可记图。三种新款显式转换后改用 mapspotrevealer，按标记读档恢复，读取时查入口，找不到或未启用不耗图。仅静态核对，未实机测试。
- 整页基线为 Steam build `26474873`。`27075228` 对照 `26797476` 定向核验制图桌科技、卷轴配方与记图失败分支，以及卷轴名称和描述。桌上光晕不影响制作。
- 源码审阅：2026-11-16，Steam buildid 26474873。逐行实读 `mapscroll.lua` 全文与 `maprecorder.lua` 全文（记录/门禁/存读/地块查询），`builder.lua` 的 `OnBuilt` 调用点、`componentactions` 与 `actions.lua` 的 `maprecorder` 分支、`entityscript` 的 `SetPrefabNameOverride`、瓦格斯塔夫 NPC 的换取段、`wagpunk_arena_manager` 的两向准入、`hermitcrab` 的收图条件、`recipes.lua` 的 `mapscroll` 配方与 `chinese_s.po` 的三个名称／描述键组。
- 未覆盖项：`MapExplorer:RecordMap`／`LearnRecordedMap` 的位图编码（引擎侧）；珍珠任务完整状态机与奖励；月风暴活动的开关条件；卷轴在多人同时读时的并发表现（未运行游戏）。
- 游戏运行：未运行。

## 相关链接

- 同域不同物品：[[reference/prefabs/stash-map|海盗地图（stash_map）]]——用 `mapspotrevealer` 推图钉并揭示区域，与本节的地图合并是两套组件
- 纸张共用机制：[[reference/components/erasablepaper]]、[[reference/components/papereraser]]、[[reference/components/fuel]]
- 同批同伴页：[[reference/prefabs/blueprints]]、[[reference/prefabs/cookbook-and-recipe-cards]]、[[reference/prefabs/sketches]]、[[reference/prefabs/scrapbook-notes]]

- 返回 [[index/reference/prefabs/containers-documents-decor-index|容器、图纸与室内摆件（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]
