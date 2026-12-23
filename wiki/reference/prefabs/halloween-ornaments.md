---
title: "万圣夜装饰（halloween_ornament_1～10）"
created: "2026-11-12"
updated: "2026-12-20"
type: prefab
size_class: standard
summary: "万圣夜（Hallowed Nights）十件可堆叠装饰球：塞进万圣夜完全正常的树 3 格容器即挂上树身，糖果袋也收；树容器可开性在实体构造（含读档重建）时按当时活动状态判定、同一实体存活期不变；产出门禁分散在各自产生点——活动撒点、坟 1/4 与风滚草/漂浮物幸运掷 10% 在回调内每次判定、三种变体怪在活动期初始化形态时加基础概率 10% 的专属条目（同一实体死亡不重验，活动外读档不恢复），落叶堆管理器在活动期秋季启用（留存堆扫取不重验，treat 档按权重装饰约 11.11%）。"
aliases: ["halloween_ornament_1", "halloween_ornament_2", "halloween_ornament_3", "halloween_ornament_4", "halloween_ornament_5", "halloween_ornament_6", "halloween_ornament_7", "halloween_ornament_8", "halloween_ornament_9", "halloween_ornament_10", "幽灵装饰", "蝙蝠装饰", "蜘蛛装饰", "触手装饰", "穴居悬蛛装饰", "乌鸦装饰", "科学怪猪装饰", "鱼人木乃伊装饰", "吸血兔装饰", "猎犬蝙蝠装饰", "万圣夜挂饰", "万圣节装饰", "Ghost Decoration"]
tags: [prefab, item, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/halloween_ornaments.lua", "prefabs/livingtree_halloween.lua", "prefabs/livingtree.lua", "prefabs/livingtree_root.lua", "prefabs/livingtree_root_planted.lua", "components/container.lua", "containers.lua", "prefabs/leafpile.lua", "components/leafpilemanager.lua", "prefabs/mound.lua", "prefabs/tumbleweed.lua", "prefabs/oceanfishableflotsam.lua", "prefabs/pigman.lua", "prefabs/merm.lua", "prefabs/bunnyman.lua", "entityscript.lua", "components/lootdropper.lua", "components/specialeventsetup.lua", "constants.lua", "tuning.lua", "prefablist.lua", "languages/chinese_s.po", "skins_defs_data.lua", "scrapbook_prefabs.lua", "screens/redux/scrapbookdata.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 万圣夜装饰（halloween_ornament_1～10）

## 快速判断

- 职责与适用：Hallowed Nights 限定的一族装饰物品，唯一装饰宿主是万圣夜"完全正常的树"（`livingtree_halloween`，容器可开性按实体构造/读档时的活动状态判定，见[装饰宿主](#装饰宿主)）；糖果袋可当收纳。适合查"装饰怎么挂上树/取回""活动里去哪里刷装饰""给自定义树接 decoratable＋容器挂饰"三类需求。[工厂循环](../../../raw/current/scripts/prefabs/halloween_ornaments.lua#L20-L75)、[容器参数](../../../raw/current/scripts/containers.lua#L970-L996)
- Steam build `27519578` 的默认主活动为 `WINTERS_FEAST`（上一版 `27075228` 为 `NONE`），额外活动表初始为空。实际世界的主活动为 `HALLOWED_NIGHTS` 或对应额外活动值为 `true` 时，万圣夜仍生效。[默认值](../../../raw/current/scripts/constants.lua#L858-L859)、[活动判定](../../../raw/current/scripts/constants.lua#L1095-L1097)
- 优先使用：查宿主与显示见[装饰宿主](#装饰宿主)；查产出见[获取渠道](#获取渠道)；冬宴同型机制对照 [[reference/prefabs/winter-ornaments]]（宿主、挂饰结算两族各自成页）。
- 重要副作用：全族是 `fuel`(TINY_FUEL) 燃料、`molebait`（鼹鼠饵）＋`cattoy`（猫玩具）；`halloween_ornament` 标签同时是树的容器收件条件与糖果袋收件条件。[加标签](../../../raw/current/scripts/prefabs/halloween_ornaments.lua#L35-L37)、[糖果袋](../../../raw/current/scripts/containers.lua#L1761-L1761)
- 修改边界：树的生长/砍伐/燃烧生命周期、落叶堆 trick/treat 全表与活动变体怪 AI 不展开；十件装饰之间除动画与漂浮参数外无任何数值差异。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `halloween_ornament_1`～`halloween_ornament_10`（幽灵／蝙蝠／蜘蛛／触手／穴居悬蛛／乌鸦／科学怪猪／鱼人木乃伊／吸血兔／猎犬蝙蝠装饰） | `MakeOrnament(ornamentid)` 循环 1..`NUM_HALLOWEEN_ORNAMENTS`(=10) 返回 10 个 Prefab，文件尾部 `return unpack(ornament)`；公共端 bank/build `halloween_ornaments`、anim `decor_N`、三标签、按 id 查 `FLOATER_PROPERTIES` 表配漂浮 → 主模拟记 `halloween_ornamentid`、inventoryitem、fuel(TINY_FUEL)、stackable(40)、hauntable | 物品类别 `item`；十件仅 anim id／漂浮参数不同，无专属组件或数值分支。[循环](../../../raw/current/scripts/prefabs/halloween_ornaments.lua#L70-L75)、[数量常量](../../../raw/current/scripts/constants.lua#L1234-L1234)、[漂浮表](../../../raw/current/scripts/prefabs/halloween_ornaments.lua#L6-L18)、[名称键](../../../raw/current/scripts/languages/chinese_s.po#L346400-L346447) |

注册名与 .po 名称键逐号对应（`STRINGS.NAMES.HALLOWEEN_ORNAMENT_1..10`）；源码文件尾部注释列出十件的形象对照，与 .po 实显一致。[注释](../../../raw/current/scripts/prefabs/halloween_ornaments.lua#L76-L87)

Steam build `26797476` 给 7–10 号装饰补登图鉴存储键，原有物品注册、条目配置和获取渠道沿用。Lua 在引擎提供 `AddScrapbook0Key` 的分支中，按 7、8、9、10 号分别登记到 14、15、0、8 号桶。缺少该接口时走签名校验。在线或离线账户是否成功保存仍需实测。[引擎门禁](../../../raw/current/scripts/skins_defs_data.lua#L5404-L5406)、[四项登记](../../../raw/current/scripts/skins_defs_data.lua#L6050-L6058)、[既有名单](../../../raw/current/scripts/scrapbook_prefabs.lua#L2136-L2139)、[既有图鉴条目](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L647-L655)。

## 装饰宿主

### 万圣夜完全正常的树（livingtree_halloween）

- 树本体是容器：`WidgetSetup("livingtree_halloween")` 三格（`ui_chest_3x1`），`itemtestfn` 只收 `halloween_ornament` 标签且不可叠放（[containers.lua:970-996](../../../raw/current/scripts/containers.lua#L970-L996)）；`canbeopened = IsSpecialEventActive(SPECIAL_EVENTS.HALLOWED_NIGHTS)` 在**实体构造期**赋值（[L343-L345](../../../raw/current/scripts/prefabs/livingtree_halloween.lua#L343-L345)），全文 4 处 IsSpecialEventActive 均在构造期、无活动切换监听，container 组件只读消费（[L794](../../../raw/current/scripts/components/container.lua#L794-L794)）。该布尔**不进存档**——树的 onsave/onload 只存 stump/burnt（[L265-L287](../../../raw/current/scripts/prefabs/livingtree_halloween.lua#L265-L287)），container 存取链只存/恢复槽位物品（[container.lua:979-1005](../../../raw/current/scripts/components/container.lua#L979-L1005)），读档重建时经构造重新求值。三场景：①活动期构造（种出或野外替换）→ 可开，同一实体存活期保持、活动结束也不关闭；②活动切换后原实体无回调不变——活动期造的树活动结束后仍可开，活动外造的树活动开始后仍关闭；③活动外读档重建 → 构造期判 false 容器关闭（活动期读档则可开）；槽位装饰照常恢复，**装饰保存与容器能否打开是两件事**。
- 挂饰结算：树监听容器 `itemget`/`itemlose`，用物品的 `halloween_ornamentid` 对树体符号 `decor<槽位>` 做 `OverrideSymbol(build, "decor_"..id)` 显示，取回即 `ClearOverrideSymbol`＋隐藏绳结符号；条件要求 item 带三个 override 字段之一，原版十件只填 `halloween_ornamentid`（[ShowDecor](../../../raw/current/scripts/prefabs/livingtree_halloween.lua#L255-L262)、[接线](../../../raw/current/scripts/prefabs/livingtree_halloween.lua#L369-L374)）。
- 树的来源（两条链，活动门禁各归各链）：①栽种链无任何活动门禁——`livingtree_root` 部署生成 `livingtree_sapling`（[部署](../../../raw/current/scripts/prefabs/livingtree_root.lua#L41-L45)），sapling 长到最终阶段无条件 `SpawnPrefab("livingtree_halloween")` 并 `growfromseed()` 从种子阶段长起（[growtree](../../../raw/current/scripts/prefabs/livingtree_root_planted.lua#L14-L21)、[最终阶段触发](../../../raw/current/scripts/prefabs/livingtree_root_planted.lua#L45-L45)、[从种子长起](../../../raw/current/scripts/prefabs/livingtree_halloween.lua#L242-L247)）；活动期外种树同样出万圣树，只是 sapling 与树的 eye 动画隐藏（[sapling](../../../raw/current/scripts/prefabs/livingtree_root_planted.lua#L71-L73)、[树](../../../raw/current/scripts/prefabs/livingtree_halloween.lua#L320-L321)）。②野外链才有活动期替换——worldgen 布局生成的 `livingtree` 实体在活动期间构造时安排零延时 `OnHalloweenSetup`，执行时非焦黑且非树桩才整体替换成 `livingtree_halloween` 并 `SetStage(#stages)` 直达最终阶段（[替换](../../../raw/current/scripts/prefabs/livingtree.lua#L120-L127)、[活动开关](../../../raw/current/scripts/prefabs/livingtree.lua#L209-L211)），栽种链根本不产生 `livingtree`。活动期树另有 −TUNING.SANITYAURA_MED 理智光环（[光环](../../../raw/current/scripts/prefabs/livingtree_halloween.lua#L347-L350)）。
- 收纳宿主：糖果袋 `candybag` 的 `itemtestfn` 额外收 `halloweencandy`／`halloween_ornament` 标签与 `trinket_` 前缀物品，只是携带收纳，不上树（[containers.lua:1761-L1761](../../../raw/current/scripts/containers.lua#L1761-L1761)；袋体详见 [[reference/prefabs/candybag]]）。

## 获取渠道

万圣夜未开启时载入世界，不会撒放装饰，挖坟、拾取风滚草或漂浮物时也不会追加装饰。后三种操作在各自的回调里检查活动。变体怪和落叶堆要分开看。

- **同一只变体怪**在万圣夜变身时会加入专属装饰的 `chanceloot` 条目。只要条目仍在，死亡时 `GenerateLoot` 就按它掷点，不再检查活动。基础概率为 10%，有幸运值来源时还会经过 `GetChance` 修正。[重设掉落表](../../../raw/current/scripts/components/lootdropper.lua#L30-L34)、[概率与掷点](../../../raw/current/scripts/components/lootdropper.lua#L173-L211)
- **活动外读档重建变体怪**时，若存档带有变体标记，三种怪的 `OnPreLoad` 只记下 `wasfranken`、`wasmummy` 或 `wasvampire`，不调用变身初始化。新建的 `lootdropper` 初始 `chanceloot` 为空，组件没有保存和加载该表的回调，旧实体的专属装饰条目不会随之恢复。活动期读档则按标记重新变身并配置掉落。[组件存档](../../../raw/current/scripts/entityscript.lua#L1936-L1958)、[预加载与组件读档](../../../raw/current/scripts/entityscript.lua#L1987-L2021)、[掉落初值](../../../raw/current/scripts/components/lootdropper.lua#L1-L19)、[猪人](../../../raw/current/scripts/prefabs/pigman.lua#L702-L722)、[鱼人](../../../raw/current/scripts/prefabs/merm.lua#L710-L721)、[兔人](../../../raw/current/scripts/prefabs/bunnyman.lua#L320-L340)
- **落叶堆**的生成开关初始关闭，世界初始化和秋季状态变化时检查万圣夜，活动生效才按是否秋季切换。活动外读档不会开启生成，但管理器会按存档中的 GUID 重新登记成功载入的旧堆。留存且仍可清扫的堆在扫取时重新掷点，不查活动。管理器停产后冬季跳过衰减，其他季节会逐堆清除，衰减本身不掉落。[季节与生成](../../../raw/current/scripts/components/leafpilemanager.lua#L136-L166)、[衰减](../../../raw/current/scripts/components/leafpilemanager.lua#L166-L179)、[存档与重新登记](../../../raw/current/scripts/components/leafpilemanager.lua#L191-L215)、[堆的存取](../../../raw/current/scripts/prefabs/leafpile.lua#L464-L478)、[扫取掷点](../../../raw/current/scripts/prefabs/leafpile.lua#L217-L218)

| 渠道 | 条件与概率 | 证据 |
|---|---|---|
| 活动开始撒点 | 世界初始化比对前后活动集，新增万圣夜才调用 setup。若进入旧档杂件计数分支，已有活动杂件超过 15 件即跳过。通过存档检查后，每号万圣夜杂件 ×2、每号装饰 ×1 入池洗牌。节点序号能被 4 整除时，在候选点找地面且半径 1 内无实体的位置，最多放 1 个 | [specialeventsetup.lua:57-85](../../../raw/current/scripts/components/specialeventsetup.lua#L57-L85)、[retrofit 跳过判定](../../../raw/current/scripts/components/specialeventsetup.lua#L38-L51)、[活动分发](../../../raw/current/scripts/components/specialeventsetup.lua#L274-L284)、[活动集差异](../../../raw/current/scripts/components/specialeventsetup.lua#L303-L322) |
| 坟堆（`mound` 挖掘） | 万圣夜生效且有挖掘者，成功出鬼给 `halloween_ornament_1`（幽灵装饰）；不出鬼→`math.random(40)<=10`＝1/4 发随机装饰 | [mound.lua:94-99](../../../raw/current/scripts/prefabs/mound.lua#L94-L99)、[出鬼分支](../../../raw/current/scripts/prefabs/mound.lua#L118-L120) |
| 风滚草拾取 | `TryLuckRoll(HALLOWEEN_ORNAMENT_TUMBLEWEED_CHANCE=0.1)` 追加 1 个随机装饰进 loot | [tumbleweed.lua:113-L117](../../../raw/current/scripts/prefabs/tumbleweed.lua#L113-L117)、[常量](../../../raw/current/scripts/tuning.lua#L2905) |
| 漂浮物拾取 | `TryLuckRoll(HALLOWEEN_ORNAMENT_FLOTSAM_CHANCE=0.1)` 追加 1 个随机装饰 | [oceanfishableflotsam.lua:189-L192](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L189-L192)、[常量](../../../raw/current/scripts/tuning.lua#L2906) |
| 落叶堆清扫 | 扫整堆**先选一次档**：按尺寸 trick 概率 25%/15%/5%、treat 恒 60%、余数碎屑（[RollLootFor](../../../raw/current/scripts/prefabs/leafpile.lua#L160-L214)、[常量](../../../raw/current/scripts/tuning.lua#L9830-L9834)）；treat 档内按权重抽（糖果 0.1/南瓜炸弹 0.3/trinket 0.4/装饰 0.1，权重总 0.9）→ 装饰每次约 11.11%、杂件约 44.44%（[LOOTDATA.TREAT](../../../raw/current/scripts/prefabs/leafpile.lua#L81-L90)、[L195-L209](../../../raw/current/scripts/prefabs/leafpile.lua#L195-L209)）；清扫走 `sweepable` 掉整堆 loot（[OnSweepedFn L433-L437](../../../raw/current/scripts/prefabs/leafpile.lua#L433-L437)、[L538-L539](../../../raw/current/scripts/prefabs/leafpile.lua#L538-L539)），普通 workable 拆除无掉落（`SetWorkAction(nil)`，[L534](../../../raw/current/scripts/prefabs/leafpile.lua#L534)）；烧毁时整堆产物统一换成灰烬（[L238-L249](../../../raw/current/scripts/prefabs/leafpile.lua#L238-L249)、[L272-L276](../../../raw/current/scripts/prefabs/leafpile.lua#L272-L276)）；衰减中的堆先禁用清扫再淡出自毁（[L348-L361](../../../raw/current/scripts/prefabs/leafpile.lua#L348-L361)） | [初始关闭](../../../raw/current/scripts/components/leafpilemanager.lua#L13-L16)、[启用、生成与衰减](../../../raw/current/scripts/components/leafpilemanager.lua#L127-L188) |
| 活动变体怪专属（基础 10%） | 三种变体在**形态初始化**时按活动加 `chanceloot`：科学怪猪（frankenpig）→`halloween_ornament_7`；鱼人木乃伊（mermummy）→`halloween_ornament_8`；吸血兔（vampire bunnyman）→`halloween_ornament_9`。同段为 3 颗随机糖果和 1 颗南瓜炸弹各加一条概率为 1 的记录，另加一条基础概率为 15% 的南瓜炸弹记录 | [pigman.lua:665-L673](../../../raw/current/scripts/prefabs/pigman.lua#L665-L673)、[merm.lua:1391-L1399](../../../raw/current/scripts/prefabs/merm.lua#L1391-L1399)、[bunnyman.lua:466-L475](../../../raw/current/scripts/prefabs/bunnyman.lua#L466-L475) |

`halloween_ornament_2..6、10`（蝙蝠/蜘蛛/触手/穴居悬蛛/乌鸦/猎犬蝙蝠）没有专属掉落者，只经通用渠道按号随机——即撒点、坟、风滚草、漂浮物与落叶堆 treat 档五行。该否定断言按"prefabs 目录全量检索 `halloween_ornament_`"核得：命中文件即上表与宿主/常量/名单文件，无其他生成点。[prefablist 登记](../../../raw/current/scripts/prefablist.lua#L537)

## 典型接入

### 给自定义建筑接"挂饰容器"

- 前提与选择：宿主挂 `container` 并 `WidgetSetup` 自己的参数表，`itemtestfn` 收 `halloween_ornament`（或自定义标签）；要"入槽即上身"就把显示逻辑绑在 `itemget`/`itemlose` 事件上，按槽位 `OverrideSymbol`——完全复制 livingtree_halloween 的三行写法即可。
- 生效与撤销：容器参数两端共享（客户端 `replica.container` 同一 itemtestfn）；取回/焚烧走 `itemlose` 与 burnt 检查，原版树在 burnt 时拒绝再挂（[ShowDecor 守卫](../../../raw/current/scripts/prefabs/livingtree_halloween.lua#L255-L262)）。
- 原版依据：[容器参数](../../../raw/current/scripts/containers.lua#L970-L996)、[事件接线](../../../raw/current/scripts/prefabs/livingtree_halloween.lua#L369-L374)。容器布局的客户端规则见 [[reference/components/container#新容器的客户端布局]]。

## 常见陷阱与限制

- **边界：装饰不随活动结束消失**——活动结束后树上已挂的装饰仍在（同一实体存活期容器不关闭；读档重建时容器可开性按当时活动状态重算，见[装饰宿主](#装饰宿主)），地上散落的也照常存在；活动结束后，同一只变体怪若仍带专属掉落条目，死亡时还有机会掉装饰。活动外读档不会恢复这条掉落，留存的落叶堆却仍有机会扫出装饰，见[获取渠道](#获取渠道)。[活动关闭](../../../raw/current/scripts/components/specialeventsetup.lua#L287-L296)、[落叶堆开关](../../../raw/current/scripts/components/leafpilemanager.lua#L127-L147)、[变体加条目](../../../raw/current/scripts/prefabs/pigman.lua#L665-L673)
- **边界：装饰不是树专属**——`halloween_ornament` 标签同时被糖果袋接收；放进糖果袋的装饰同样能再放进树容器。[糖果袋](../../../raw/current/scripts/containers.lua#L1761-L1761)
- **误区：挖坟必出装饰**——仅万圣夜生效且有挖掘者时追加。成功出鬼给幽灵装饰，否则才按 1/4 概率给随机装饰。`GHOST_ENABLED` 为假（如 `ghosts=never`）时不出鬼，出鬼概率取自 `GHOST_MOUND_DIG_CHANCE`。[出鬼判定](../../../raw/current/scripts/prefabs/mound.lua#L57-L82)、[分支](../../../raw/current/scripts/prefabs/mound.lua#L78-L120)。
- **边界：装饰球没有独立 FX prefab**——树身显示与地上动画全在本族 anim（`halloween_ornaments.zip`）内，无掉落特效；营造氛围的烟雾/鬼火归既有 FX 页。

## 验证记录

- Steam build 27075228 核对活动默认值、获取和容器门禁、变体怪和落叶堆的读档路径、图鉴登记与名称。其余结论沿用 26797476 的未变证据。
- 2026-11-28，Steam build `26797476` 定点复核。核对 7–10 号图鉴键及原有图鉴条目。比对装饰获取、容器接线与十个简中名的旧新证据。图鉴账户同步未运行。 [复查记录](../../updates/build-26797476/index.md#wiki-沿用记录)。

- 源码审阅：2026-11-12，Steam buildid 26474873。逐行实读 halloween_ornaments.lua 全文（工厂循环、漂浮表、两处 return）、livingtree_halloween.lua 容器/挂饰/活动段、livingtree.lua 替换段、livingtree_root_planted.lua 生成段；容器参数与糖果袋 itemtestfn 实读 containers.lua 对应段；获取渠道六行逐一读实现与常量（mound/tumbleweed/flotsam/leafpile＋leafpilemanager 门禁/pigman/merm/bunnyman 活动段）；specialeventsetup 撒点与活动分发段、constants.lua 数量常量、prefablist 登记位；.po 十个名称键实读并对照文件尾注释。否定断言检索范围：scripts 全目录检索式 `halloween_ornament_`（带尾下划线，实测命中 12 个文件）与 `halloween_ornament`（实测命中 16 个文件），逐一分类为生成点/宿主/名单/皮肤与图鉴数据/debug。未覆盖：树的生长阶段与燃烧、落叶堆 trick 触发细节（SPOOK 替换分支只读了 ornament 相关行）、活动变体怪的变身条件。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)更新来源行号与显示位置；另按 constants/mound 改动定向复核，更新默认主活动与坟堆出鬼门禁（见上）；未运行游戏。
返回 [[index/reference/prefabs/collectibles-index|货币、收藏与装饰]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
