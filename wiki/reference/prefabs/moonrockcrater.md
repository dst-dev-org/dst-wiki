---
title: "带孔月岩（moonrockcrater）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "prefabs/moonrockcrater.lua 单注册的月亮石修复器与月眼转换台：3 月岩合成，作为修复器给月岩墙补血一件 +80、给月亮石补 work 一件 +4，对准孔洞交任意彩色宝石即整件消耗并原位换成对应色月眼。"
aliases: ["moonrockcrater", "带孔月岩", "Cratered Moonrock", "月岩坑", "gemsocket"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/moonrockcrater.lua", "components/repairer.lua", "components/repairable.lua", "components/container.lua", "prefabs/mooneye.lua", "prefabs/archive_props.lua", "actions.lua", "simutil.lua", "brains/braincommon.lua", "brains/wobycommon.lua", "stategraphs/SGwilson.lua", "screens/redux/scrapbookdata.lua", "strings.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 带孔月岩（moonrockcrater）

## 快速判断

- 职责与适用：`prefabs/moonrockcrater.lua` 单注册 1 件 item（官方简中"带孔月岩"，[chinese_s.po L348450-L348452](../../../raw/current/scripts/languages/chinese_s.po#L348450-L348452)），与月岩同为 `MATERIALS.MOONROCK` 修复器但数值翻倍，唯一的玩法出口是把彩色宝石"嵌"进孔洞，整件换成对应颜色的月眼。
- 优先使用：想批量造月眼就先造带孔月岩再交宝石；核对修复数值看"修复供料口径"；宝石到月眼的逐色映射见"宝石换月眼"。
- 重要副作用：`SetSinks(true)`，落水沉没移除（[L74-L75](../../../raw/current/scripts/prefabs/moonrockcrater.lua#L74-L75)）；交出宝石时本体被 `Remove`（[L32](../../../raw/current/scripts/prefabs/moonrockcrater.lua#L32)）。
- 修改边界：月眼（`<colour>mooneye`）与月石／月岩墙本体机制不展开；本页 repairer 只写到消费所需。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `moonrockcrater` | `fn()`：Transform＋AnimState＋SoundEmitter＋Network → `MakeInventoryPhysics` → bank/build `mooneyes` 播 `crater`、`SetRayTestOnBB(true)` → 标签 `gemsocket`／`trader`／`give_dolongaction`（pristine 预挂为优化） → SetPristine → 非 master 返回 → master 挂 inspectable／inventoryitem／repairer／trader。 | item；无 SG／Brain、无皮肤分支；`assets` 只声明 `anim/mooneyes.zip`，`prefabs` 依赖表列 6 色月眼（转换产物声明，[L6-L14](../../../raw/current/scripts/prefabs/moonrockcrater.lua#L6-L14)）。[工厂 L42-L89](../../../raw/current/scripts/prefabs/moonrockcrater.lua#L42-L89)、[注册 L91](../../../raw/current/scripts/prefabs/moonrockcrater.lua#L91) |

master 段组件：`inspectable`；`inventoryitem` + `SetSinks(true)`（[L72-L75](../../../raw/current/scripts/prefabs/moonrockcrater.lua#L72-L75)）；`repairer`（材料 `MATERIALS.MOONROCK`、healthrepairvalue＝`TUNING.REPAIR_MOONROCK_CRATER_HEALTH`＝80、workrepairvalue＝`TUNING.REPAIR_MOONROCK_CRATER_WORK`＝4，[L77-L80](../../../raw/current/scripts/prefabs/moonrockcrater.lua#L77-L80)、[tuning.lua L2135-L2136](../../../raw/current/scripts/tuning.lua#L2135-L2136)）；`trader`（自定收礼测试与收货回调，[L82-L84](../../../raw/current/scripts/prefabs/moonrockcrater.lua#L82-L84)）；`MakeHauntableLaunch`（[L86](../../../raw/current/scripts/prefabs/moonrockcrater.lua#L86)）。`scrapbook_anim = "crater"`、`scrapbook_specialinfo = "CRATEREDMOONROCK"`（图鉴描述"Contains a gem-shaped socket."，[strings.lua L19092](../../../raw/current/scripts/strings.lua#L19092)）。

## 修复供料口径

- repairer 挂 `MATERIALS.MOONROCK` 后按数值分别给 `health_moonrock`／`work_moonrock` 标签（[repairer.lua L8-L24](../../../raw/current/scripts/components/repairer.lua#L8-L24)）；动作链、满值拒绝与扣件逻辑见 [[reference/prefabs/moonrocknugget]] 的同名章节，带孔月岩与月岩共用一套判定。
- 两个数值：血量通道一件 +80（目标：`wall_moonrock` 月岩墙），work 通道一件 +4（目标：月亮石 `moonbase`，满值 6、受损初始 4，1 件即从初始态补满且不超上限）（[tuning.lua L2135-L2136](../../../raw/current/scripts/tuning.lua#L2135-L2136)、[L2157-L2158](../../../raw/current/scripts/tuning.lua#L2157-L2158)）。月岩两通道各为其半——+40 血／+2 work（[tuning.lua L2138-L2139](../../../raw/current/scripts/tuning.lua#L2138-L2139)），即带孔月岩 80/4、月岩 40/2。

## 宝石换月眼

- **资格测试 `ItemTradeTest`**（[L16-L25](../../../raw/current/scripts/prefabs/moonrockcrater.lua#L16-L25)）：物品名末 3 字符必须是 `"gem"` 且带 `gem` 标签，否则拒收（`NOTGEM`）；名字倒数第 4～11 字符为 `"precious"` 的宝石（即 `opalpreciousgem`）也拒收（`WRONGGEM`）。
- **转换 `OnGemGiven`**（[L27-L40](../../../raw/current/scripts/prefabs/moonrockcrater.lua#L27-L40)）：取 `string.sub(item.prefab, 1, -4).."mooneye"` 动态拼出目标注册名并 `SpawnPrefab`，随后本体 `Remove`：在容器里就**尝试**同格 `GiveItem(mooneye, slot)`——该调用先过容器的 `CanTakeItemInSlot` 检查（[container.lua L447-L450](../../../raw/current/scripts/components/container.lua#L447-L450)），原版容器接受、月眼落回同格；容器拒绝时月眼改落在容器位置，不保证所有（含模组）容器都按同格接收；散落就原地 `SetPosition`，并播 `dontstarve/common/telebase_gemplace`。宝石不是"放进去"而是消耗——孔里不会留宝石。
- **逐色映射与月眼实显名**（月眼页逐注册核验，见 [[reference/prefabs/mooneye]]）：

| 交出的宝石 | 生成的注册名 | 简中实显 |
|---|---|---|
| `purplegem` | `purplemooneye` | 紫色月眼 |
| `bluegem` | `bluemooneye` | 蓝色月眼 |
| `redgem` | `redmooneye` | 红色月眼 |
| `orangegem` | `orangemooneye` | 橙色月眼 |
| `yellowgem` | `yellowmooneye` | 黄色月眼 |
| `greengem` | `greenmooneye` | 绿色月眼 |
| `opalpreciousgem` | （拒收 `WRONGGEM`） | — |

- `gemsocket` 不构成带孔月岩自身的机制，但消费端不止动作文案：GIVE 动作描述（[actions.lua L2216-L2223](../../../raw/current/scripts/actions.lua#L2216-L2223)）与 PICK 动作描述的 `UNSOCKET` 分支（[actions.lua L1930](../../../raw/current/scripts/actions.lua#L1930)）读它做文案；自动取物过滤 `PICKUP_CANT_TAGS` 含 `gemsocket`（[simutil.lua L407-L415](../../../raw/current/scripts/simutil.lua#L407-L415)），经 `FindPickupableItem`（[定义与过滤生效 simutil.lua L476-L487](../../../raw/current/scripts/simutil.lua#L476-L487)）被宠物取物（[braincommon.lua L504-L507](../../../raw/current/scripts/brains/braincommon.lua#L504-L507)）与沃比 fetch（[wobycommon.lua L65-L66](../../../raw/current/scripts/brains/wobycommon.lua#L65-L66)）等消费——落地带孔月岩不会被自动取物命中。档案馆供电查询还以 `gemsocket`＋`archive_switch` 双标签找 6 距离内已装石的插座（[archive_props.lua L790-L813](../../../raw/current/scripts/prefabs/archive_props.lua#L790-L813)）——带孔月岩只有前者、不满足该查询，也不带已装石实体才有的 `gem` 字段，不参与供电计数。`give_dolongaction` 让给礼走长动作状态（[SGwilson.lua L1269-L1277](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1269-L1277)）。

## 获得路径与配方

- **配方**：月岩 3 枚，`TECH.SCIENCE_TWO`（[recipes.lua L469](../../../raw/current/scripts/recipes.lua#L469)）。全 scripts 定向检索 `moonrockcrater` 无世界生成放置、无其他 Spawn 点——常规来源只有合成（检索命中：prefablist、recipes、debugcommands、scrapbook/skins 数据）。
- 图鉴 `scrapbookdata.lua` 把 6 色月眼与月岩记为本物的 deps（[scrapbookdata.lua L964](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L964)），仅供图鉴展示，不构成生成关系。

## 常见陷阱与限制

- **边界：宝石不可退还、孔洞不可倒空**：转换是"整件换整件"——交出宝石时带孔月岩本体立即移除（[L32](../../../raw/current/scripts/prefabs/moonrockcrater.lua#L32)），没有"取出宝石"或"还原月岩"的路径；想拿回月岩只能看月眼自己的拆解配方——配方登记含 1 宝石，但法杖路径不返普通宝石，实际只返带孔月岩（见月眼页）。
- **边界：修复目标不是自己**：repairer 是供料方；带孔月岩自身没有 repairable／workable，不能被修也不能被采。
- **边界：与月岩修复件不通用但可互换使用**：同一次 REPAIR 只按目标材料与通道取值，两件都是 `MOONROCK` 材料，玩家可任选；数值 80/4 与 40/2 不能混用推导。

## 验证记录

- 源码审阅：2026-11-17，steam-buildid:26474873。`prefabs/moonrockcrater.lua` 全文（91 行）；repairer 标签与 80/4 数值（tuning 精确行，月亮石 4/6 见 tuning L2147-L2148）；交易测试的字符串切片与 `precious` 拒收分支；转换目标名拼接、容器 `CanTakeItemInSlot` 门禁与同格/原地两种落点；`gemsocket` 消费端（文案、自动取物过滤、档案馆 gemsocket+archive_switch 双标签供电查询）；recipes 来源与 6 色 DeconstructRecipe 引用；po 名称键。修复链的动作判定沿用 [[reference/prefabs/moonrocknugget]] 同版结论，本页未重查。未核验：月眼侧完整机制（归月眼页）、REPAIR 动作的客户端标签预判（同上沿用）。
- 名称核验：`MOONROCKCRATER`＝带孔月岩（msgctxt 精确命中）；派发工作名"月岩坑"与实显不符，已进 aliases。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[reference/prefabs/moonrocknugget|月岩]]、[[reference/prefabs/mooneye|月眼]]、[[reference/prefabs/moonrockidol|月岩雕像]]、[[reference/prefabs/moonrockseed|天体宝球]]、[[index/reference/prefabs/base-and-mineral-materials-index|矿物与基础材料索引]]、[[index/reference/prefabs/vault-celestial-hermit-index|宝库、天体、隐士与解锁道具（暂行索引）]]。
