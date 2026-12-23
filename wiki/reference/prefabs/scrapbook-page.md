---
title: "丢失的图鉴页面（scrapbook_page、scrapbook_page_special）"
created: "2026-11-12"
updated: "2026-12-20"
type: prefab
summary: "读（TEACH）后最多为读者图鉴随机登记 3~4 条未见条目（有几条有效候选就教几条，一条没教到则提示并保留）的纸类教学物品：同工厂两注册，普通页 40 叠可燃可擦回莎草纸；special 变体带网络 id 但本 build 特殊页注册表为空且 scripts 内无生成点。"
aliases: ["scrapbook_page", "scrapbook_page_special", "丢失的图鉴页面", "图鉴页", "采集册页", "Lost Scrapbook Page", "Scrapbook Page"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/scrapbook_page.lua", "scrapbookpartitions.lua", "main.lua", "components/scrapbookable.lua", "components/erasablepaper.lua", "components/papereraser.lua", "prefabs/cartography_prototyper.lua", "actions.lua", "networkclientrpc.lua", "constants.lua", "strings.lua", "prefabs/mound.lua", "prefabs/tumbleweed.lua", "prefabs/skeleton.lua", "messagebottletreasures.lua", "prefabs/forest.lua", "screens/redux/scrapbookdata.lua", "tuning.lua", "map/rooms/forest/terrain_ocean.lua", "map/layouts.lua", "map/static_layouts/abandonedboat.lua", "scenarios/chest_abandonedboat.lua", "languages/chinese_s.po", "standardcomponents.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 丢失的图鉴页面（scrapbook_page、scrapbook_page_special）

## 快速判断

- 职责与适用：`prefabs/scrapbook_page.lua` 同工厂注册两个纸类教学物品，读（TEACH 动作）后最多把读者图鉴（Scrapbook）里 3~4 条未见条目登记为已见——有效候选有几条就教几条，一条没教到则提示并保留物品。适合查"读后教学"的端分工、图鉴知识写在哪端、以及纸类物品的可擦/可燃组装。[注册](../../../raw/current/scripts/prefabs/scrapbook_page.lua#L176-L178)
- 优先使用：给物品接"教学"行为时复用 `scrapbookable`＋`SetOnTeachFn`（[接线](../../../raw/current/scripts/prefabs/scrapbook_page.lua#L157-L158)）；教学分支与登记逻辑在 `scrapbookpartitions.lua`，见下文[教学链](#教学链与图鉴数据端)。
- 重要副作用：`erasablepaper` 默认产物莎草纸——在[[reference/prefabs/cartographydesk|制图桌]]（`cartographydesk`）上使用 ERASE_PAPER 消耗一页换回莎草纸；`fuel`＝`SMALL_FUEL`（15）＋小型可燃可传火；作祟只弹开不点燃（见[陷阱](#常见陷阱与限制)）。[桌体注册](../../../raw/current/scripts/prefabs/cartography_prototyper.lua#L146)、[制图桌](../../../raw/current/scripts/languages/chinese_s.po#L343420-L343422)、[莎草纸](../../../raw/current/scripts/languages/chinese_s.po#L349535-L349537)、[擦除结算](../../../raw/current/scripts/components/erasablepaper.lua#L31-L53)、[燃料](../../../raw/current/scripts/prefabs/scrapbook_page.lua#L154-L155)
- 修改边界：Scrapbook 界面（`screens/redux/scrapbookscreen.lua`）与 `scrapbookdata.lua` 条目全集不在本页展开；note 类教学物品是另一文件 `prefabs/scrapbook_notes.lua`，本页只写教学分支里它的判定位。游戏运行表现未验证。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `scrapbook_page` | `commonfn(false)`：公共段（Transform/AnimState/Network、`MakeInventoryPhysics`、bank/build `scrapbook_page`、`cattoy`＋`scrapbook_page`＋`scrapbook_data` 标签、浮水、拾取音 `paper`）→ `SetPristine` 后主模拟加 `erasablepaper`／`inspectable`／`inventoryitem`／`tradable`／`stackable`（40）／`fuel`／`scrapbookable`＋小燃＋传播＋作祟 | 普通页，40 叠（`STACK_SIZE_SMALLITEM`）；`assets` 只声明 `anim/scrapbook_page.zip`。[公共段](../../../raw/current/scripts/prefabs/scrapbook_page.lua#L96-L127)、[主模拟](../../../raw/current/scripts/prefabs/scrapbook_page.lua#L133-L165)、[堆叠](../../../raw/current/scripts/prefabs/scrapbook_page.lua#L150-L152) |
| `scrapbook_page_special` | `commonfn(true)`：公共段同上；special 分支再加 `net_smallbyte` `_id`（`scrapbook_page._id`）、`displaynamefn`（按 `SPECIAL_SCRAPBOOK_PAGES_LOOKUP` 查名）、`SetPrefabNameOverride("scrapbook_page")`、`scrapbook_proxy`；主模拟不挂 `stackable`，改 `ChangeImageName`＋`SetId`／`OnSave`／`OnLoad` | 特殊页：`_id` 网络同步、存档存 `data.name`；**本 build `SPECIAL_SCRAPBOOK_PAGES_LOOKUP` 为空表**，`SetId` 不写入，显示名恒走 `UNKNOWN`——简中实显"不见了图鉴页"（`UNKNOWN` 简中"不见了"，[po](../../../raw/current/scripts/languages/chinese_s.po#L366629-L366632)），英文经 `SCRAPBOOK_PAGE_FMT` 拼成 "Lost Scrapbook Page" 与普通页同名；scripts 内无生成点（见[陷阱](#常见陷阱与限制)）。[special 分支](../../../raw/current/scripts/prefabs/scrapbook_page.lua#L115-L123)、[存取](../../../raw/current/scripts/prefabs/scrapbook_page.lua#L80-L94) |

## 教学链与图鉴数据端

1. 玩家对物品执行 TEACH 动作（`strfn` 按 `scrapbook_data` 标签给 "SCRAPBOOK" 文案）→ `scrapbookable:Teach` → 本页 `OnTeach`。[动作](../../../raw/current/scripts/actions.lua#L3250-L3265)
2. `OnTeach` 先用 `reserved_userid` 保证同时只有一名玩家在读（他人读会说 INUSE），预留 10 秒后自动取消；然后分端：doer 是远程客户端时 `SendRPCToClient(CLIENT_RPC.TryToTeachScrapbookData)`，让**客户端**自己学习；doer 即主机玩家时直接调用。[互斥与分流](../../../raw/current/scripts/prefabs/scrapbook_page.lua#L34-L56)
3. 客户端 `TheScrapbookPartitions:TryToTeachScrapbookData(false, inst)`（[RPC 定义](../../../raw/current/scripts/networkclientrpc.lua#L1547-L1549)）三分支：`_id > 0` → 特殊页教学；带 `scrapbook_note` 标签 → Note（登记后打开图鉴界面选中条目）；否则 Random——目标数 `math.random(3, 4)`，在全部未见条目（level<1）里逐次随机抽，抽中条目仅当 type 属于 `SCRAPBOOK_CATS` 才登记并计数，类别未命中只把它移出候选（该次不计数不登记）；候选池抽空即停，本次可能一条都没教到。[分支](../../../raw/current/scripts/scrapbookpartitions.lua#L388-L405)、[Random 循环](../../../raw/current/scripts/scrapbookpartitions.lua#L325-L356)
4. 学习结果经 `RPC.OnScrapbookDataTaught` 回到服务端实体（[处理器](../../../raw/current/scripts/networkclientrpc.lua#L1228-L1236)）→ `OnScrapbookDataTaught` 只看 `diduse`（本次是否至少教到一条）：`true` 时从堆叠抽 1 移除（无堆叠直接 `Remove`）——教到 1~2 条同样扣一页；`false`（一条都没教到：候选池空或抽中全是无效类别，不必然是"图鉴全满"）时 doer 说话 `ANNOUNCE_SCRAPBOOK_FULL`，物品保留。[结算](../../../raw/current/scripts/prefabs/scrapbook_page.lua#L11-L32)

关键端边界：`TheScrapbookPartitions` 在 `main.lua` 创建并 `Load`（[创建](../../../raw/current/scripts/main.lua#L430-L432)）——图鉴知识是**客户端（账号）数据**，服务端只负责扣物品与互斥；改"教什么"要动 `scrapbookpartitions.lua`，改"扣不扣物品"要动本页。`scrapbook_proxy = "scrapbook_page"` 让特殊页实体在图鉴侧重定向到普通页条目（[RedirectThing](../../../raw/current/scripts/scrapbookpartitions.lua#L139-L141)）。

## 获取来源

普通页 `scrapbook_page` 的全部生成点（special 无生成点）：

| 来源 | 条件与概率 | 证据 |
|---|---|---|
| 挖坟（`mound`） | `TryLuckRoll(SCRAPBOOK_PAGE_GRAVESTONE_CHANCE)`＝0.1 | [掉落](../../../raw/current/scripts/prefabs/mound.lua#L90-L91)、[数值](../../../raw/current/scripts/tuning.lua#L786) |
| 风滚草（`tumbleweed`） | 加权抽取 `chance = 0.25`（基础表总权重约 100.06，每次生成抽 3 项；非 25% 概率） | [表项](../../../raw/current/scripts/prefabs/tumbleweed.lua#L183)、[加权](../../../raw/current/scripts/prefabs/tumbleweed.lua#L208-L231) |
| 骸骨（`skeleton`） | 共享掉落表 `{'scrapbook_page', 0.10}`；`skeleton_player` 表没有 | [表](../../../raw/current/scripts/prefabs/skeleton.lua#L15-L18) |
| 瓶中信宝藏沉箱（`sunkenchest` 预设） | `guaranteed_loot` 0–1 页（saltminer/fisher/miner/splunker）或 0–3 页（traveler） | [数据](../../../raw/current/scripts/messagebottletreasures.lua#L56-L137) |
| 遗弃船宝箱（`chest_abandonedboat` 场景） | 开阔海 OceanSwell 房间按 `countstaticlayouts` 撒 AbandonedBoat1/2 静态布局，宝箱挂该场景；开箱按 0.66 判定得 1–3 页（`GetRandomAmount1to3`） | [房间](../../../raw/current/scripts/map/rooms/forest/terrain_ocean.lua#L35-L53)、[布局注册](../../../raw/current/scripts/map/layouts.lua#L1126-L1145)、[宝箱](../../../raw/current/scripts/map/static_layouts/abandonedboat.lua#L112-L123)、[战利品](../../../raw/current/scripts/scenarios/chest_abandonedboat.lua#L56-L59) |

**无配方**：`recipes.lua` 与 `recipes_filter.lua` 均无 `scrapbook_page`／`scrapbook_page_special`（全表检索 0 命中）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`scrapbookable` | TEACH 动作入口，`SetOnTeachFn(OnTeach)` | 仅主模拟 | [[reference/components/scrapbookable]]；[接线](../../../raw/current/scripts/prefabs/scrapbook_page.lua#L157-L158) |
| 组件：`erasablepaper`＋`papereraser` | ERASE_PAPER：纸在被擦位消耗、给 doer 莎草纸（`erased_prefab` 默认 `papyrus`） | `papereraser` 宿主为制图桌 `cartographydesk` | [[reference/components/erasablepaper]]、[[reference/components/papereraser]]；[动作](../../../raw/current/scripts/actions.lua#L3932-L3942)、[宿主](../../../raw/current/scripts/prefabs/cartography_prototyper.lua#L117) |
| 组件：`fuel`／`burnable`／`propagator` | `SMALL_FUEL`=15、`MakeSmallBurnable(SMALL_BURNTIME)`＋`MakeSmallPropagator` | 两注册都挂；普通页堆叠燃料同值 | [[reference/components/fuel]]、[[reference/components/burnable]]；[接线](../../../raw/current/scripts/prefabs/scrapbook_page.lua#L154-L161) |
| 组件：`hauntable` | `MakeHauntableLaunchAndIgnite`（实际只弹开） | 两注册；见陷阱 | [[reference/components/hauntable]]；[调用](../../../raw/current/scripts/prefabs/scrapbook_page.lua#L163) |
| 组件：`stackable`／`tradable`／`inspectable`／`inventoryitem` | 40 叠；交易值未设默认 0；可检视入栏；special 无 stackable | 仅主模拟 | [[reference/components/stackable]]、[[reference/components/tradable]]；[组件段](../../../raw/current/scripts/prefabs/scrapbook_page.lua#L137-L152) |
| API／数据：`SPECIAL_SCRAPBOOK_PAGES_LOOKUP` | 特殊页 `_id` → 页数据（含 `entries` 教学清单）；本 build 为空 | `constants.lua` 定义，`SPECIAL_SCRAPBOOK_PAGES` 反查表同步构建 | [定义](../../../raw/current/scripts/constants.lua#L2882-L2901)；`UNKNOWN` 英文 "Lost"／简中"不见了"（[strings](../../../raw/current/scripts/strings.lua#L19673-L19676)、[po](../../../raw/current/scripts/languages/chinese_s.po#L366629-L366632)） |
| 关联 Prefab：`papyrus` | 擦除产物（`erasablepaper.erased_prefab` 默认） | ERASE_PAPER 时生成并给 doer | 无独立 Wiki 页；[组件默认](../../../raw/current/scripts/components/erasablepaper.lua#L15) |
| 数据：`scrapbookdata.lua` 条目 | 图鉴界面条目（`stacksize=40`、`fuelvalue=15`、`specialinfo="SCRAPBOOKPAGE"`），`specialinfo` 在图鉴页展开说明文本 | 客户端 UI 数据 | [条目](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L1301)、[展示](../../../raw/current/scripts/screens/redux/scrapbookscreen.lua#L1803-L1808) |
| 关联 Prefab：`scrapbook_page` note 类 | 教学分支按 `scrapbook_note` 标签走 Note（打开图鉴选中） | 另一文件 `scrapbook_notes.lua` 按数据注册 `<name>_note` | 见 [[reference/prefabs/scrapbook-notes|研究笔记]]（6 注册、本 build 仅 mutations 可达）；[标签](../../../raw/current/scripts/prefabs/scrapbook_notes.lua#L108)、[注册](../../../raw/current/scripts/prefabs/scrapbook_notes.lua#L146) |
| 资源：`anim/scrapbook_page.zip` | bank/build `scrapbook_page`，动画 `idle` | 两注册共用 | [声明](../../../raw/current/scripts/prefabs/scrapbook_page.lua#L1-L3)、[设置](../../../raw/current/scripts/prefabs/scrapbook_page.lua#L105-L107) |
| 关联 Prefab：stash-map | 同走 erasablepaper 的 READ 纸张：海盗地图读后推图钉并揭示藏身处 | — | [[reference/prefabs/stash-map]] |

## 常见陷阱与限制

- **误区："MakeHauntableLaunchAndIgnite 会作祟点燃"。** 该 helper 注册的回调只弹开物品，返回 true，不点燃。[helper](../../../raw/current/scripts/standardcomponents.lua#L1127-L1131)、[OnHauntLaunch](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072)
- **special 变体当前不可获得**：`SPECIAL_SCRAPBOOK_PAGES_LOOKUP` 空表使 `SetId` 永不生效（`page_data == nil`），显示名经 `SCRAPBOOK_PAGE_FMT`（"{name}图鉴页"）落到简中"不见了图鉴页"、英文 "Lost Scrapbook Page"（与普通页英文名相同，简中不同）；scripts 全域只有 `forest.lua` 的 `prefabs` 声明引用它——依赖声明不证明生成。[查名](../../../raw/current/scripts/prefabs/scrapbook_page.lua#L58-L78)、[声明](../../../raw/current/scripts/prefabs/forest.lua#L469-L475)
- **一页最多教 3~4 条随机未见条目**：有效候选有几条就教几条，一条没教到则提示并保留物品——不存在"该页对应某个条目"的 1:1 映射，也不保证每次读都扣页；普通页教学走 Random 分支。教学写入客户端账号数据，换世界仍在，卸载存档/重装游戏语义未核验。[分支](../../../raw/current/scripts/scrapbookpartitions.lua#L388-L405)
- **擦除在制图桌**：ERASE_PAPER 的 `act.target` 是 `papereraser` 宿主、纸是 `act.invobject`，双方组件缺一不可，桌上有 `fire` 或 `burnt` 标签时也不能擦除。[动作](../../../raw/current/scripts/actions.lua#L3932-L3942)
- **官方名**：`SCRAPBOOK_PAGE`＝"Lost Scrapbook Page"／丢失的图鉴页面；特殊页无独立名称键，经 `SCRAPBOOK_PAGE_FMT` 显示——简中实显"不见了图鉴页"（`UNKNOWN` 简中"不见了"），英文与普通页同名。[普通页 po](../../../raw/current/scripts/languages/chinese_s.po#L351780-L351787)、[UNKNOWN po](../../../raw/current/scripts/languages/chinese_s.po#L366629-L366632)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。MakeHauntableLaunchAndIgnite 只抛飞、不点燃，抛飞回调的返回值由假改为真。仅静态核对，未实机测试。
- 整页基线为 Steam build `26474873`。`27075228` 对照 `26797476` 定向核验制图桌注册名和擦纸门禁、莎草纸译名、特殊页空表与缺省名称。
- 源码审阅：2026-11-12，Steam buildid 26474873。实读 `scrapbook_page.lua` 全文（两注册、公共段与 special 分工）、`scrapbookpartitions.lua` 教学三分支、`scrapbookable`/`erasablepaper`/`papereraser` 全文、TEACH 与 ERASE_PAPER 动作、两端 RPC 处理器、`main.lua` 创建点、特殊页常量与字符串、五个生成点（mound/tumbleweed/skeleton/messagebottletreasures/chest_abandonedboat 场景链）及 `forest.lua` 声明；配方缺席按全表检索确认。
- 2026-11-12 内部检视（RV3）修订：R1 补遗弃船宝箱获取链并把检索口径扩展到 `scripts/scenarios/` 与 `scripts/map/`（`scrapbook_page_special`、`stash_map`、`wagstaff_tool*`、`yotr_token`、`hermithouse_ornament` 在这两处均 0 命中）；R2 更正 special 页简中实显"不见了图鉴页"；R8 更正随机教学为"全未见条目逐次抽、类别命中才计数登记"。未覆盖：图鉴界面完整行为、`SCRAPBOOK_CATS` 全集条目、其他语言 `.po`。
- 游戏运行：未运行。
- 结构检查：validate_page 实测 84 行（standard 档内）通过；strict 源码链接 0 错（见交付机械校验，RV3 修订后复跑）。
返回 [[index/reference/prefabs/collectibles-index|货币、收藏与装饰]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
