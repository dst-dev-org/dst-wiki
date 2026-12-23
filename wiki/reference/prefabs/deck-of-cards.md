---
title: "牌堆与扑克牌（deck_of_cards、playing_card）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "原版扑克牌的一对 prefab：deck_of_cards 是可拾取的牌堆容器物品，playing_card 是单张牌；共用一个 bank／build 与牌面图集，抽牌、合牌、翻面与命中撒牌都在两个工厂里接线。"
aliases: ["deck_of_cards", "playing_card", "牌堆", "扑克牌", "卡牌", "抽牌", "发牌", "balatro 牌堆"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/deck_of_cards.lua", "prefabs/forest.lua", "actions.lua", "components/playingcardsmanager.lua", "componentutil.lua", "map/layouts.lua", "tuning.lua", "prefabskins.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 牌堆与扑克牌（deck_of_cards、playing_card）

## 快速判断

- 职责与适用：`deck_of_cards` 是可拾取的牌堆物品（容器语义由 `deckcontainer` 承担），`playing_card` 是单张牌；两者共用 bank／build `deck_of_cards` 与牌面图集，牌堆按张数切换外观并在库存图里叠出顶牌。[注册](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L425-L426) [尺寸桶](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L77-L110)
- 优先使用：抽牌走 `ACTIONS.DRAW_FROM_DECK`（从堆顶取一张、生成 `playing_card` 后塞进背包）；把散牌收进牌堆走 `ACTIONS.ADD_CARD_TO_DECK`；翻面走 `ACTIONS.FLIP_DECK` 推的 `flipdeck` 事件。[抽牌](../../../raw/current/scripts/actions.lua#L6476-L6508) [合牌](../../../raw/current/scripts/actions.lua#L6521-L6556)
- 重要副作用：牌堆被攻击命中会洗牌，首击后 5.5 秒内打满 10 次命中则把牌撒到地上（至少留 1 张）；牌堆自带 `health`（上限 9999＋10、最小 1、再生 9999＋10／0.1 秒）所以打不死；容器删空会移除实体（见 deckcontainer 页）。[命中](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L187-L197) [血量](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L279-L284)
- 修改边界：牌 ID 语义、发放与回收归 [[reference/components/playingcardsmanager|playingcardsmanager]]，容器增删／合并／拆分归 [[reference/components/deckcontainer|deckcontainer]]，单牌 id 与拆解归 [[reference/components/playingcard|playingcard]]；本页只管 prefab 构造、外观、存读与这些组件的接线。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `deck_of_cards`（牌堆） | `deck_fn`：Transform／AnimState／SoundEmitter／Network → bank＋build、播 `single` → 标签 `deck_of_cards`＋`deckcontainer` → `MakeInventoryFloatable(small, 0.1, 1.2)` → netvar `_top_card_id`（ushort）＋`_deck_size`（tinybyte）＋`layeredinvimagefn` → `SetPristine` 后客户端只挂 `invimagechanged` 并刷一次库存图；主模拟继续加 scrapbook 字段、`deckcontainer`（五个回调）、`inventoryitem`（图 `deckofcards0`）、`inspectable`、`combat`（`noimpactsound`）、`health`、`flipdeck`／`attacked` 监听、OnSave／OnLoad，并在 0 秒补牌。 | 牌堆是容器物品、不是生物；`_deck_size` 是外观桶（0–3）而不是张数。[构造](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L219-L296) [补牌](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L199-L205) |
| `playing_card`（扑克牌） | `card_fn`：同 bank／build 与 `single` 动画，固定 `OnGroundFixed`／`LAYER_BACKGROUND`／`scale(-1, 1.4)` → `MakeInventoryFloatable` → netvar `_card_id`（ushort）＋`displaynamefn` → `SetPristine` 后客户端挂 `cardidchanged`；主模拟加 `inventoryitem`（图 `deckofcardstandback`）、`inspectable`、`playingcard`（`on_new_id = set_cardid`）、`flipdeck` 监听、OnSave／OnLoad，并在 0 秒生成初始 ID。 | 单牌的朝向与图层和“只剩 1 张的牌堆”同一套表现；卡面靠覆盖 `swap_card` 符号。[构造](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L370-L422) |

### 资产、依赖与名称

- **共用资产**：`deck_assets` 含 `anim/deck_of_cards.zip`、`images/playingcards.xml／.tex` 与 4 张库存图 `deckofcards0`–`3`，两个 prefab 都引用；`deck_prefabs = {"playing_card"}` 只在牌堆上声明。[资产](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L1-L12) [依赖](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L24-L27)
- **卡面库存图**：加载时若有 `RegisterInventoryItemAtlas` 全局，会按 4 花色×13 点数把 52 张 `playingcardstand<id>.tex` 与背面 `playingcardstandback.tex` 注册进 `images/playingcards.xml`；该全局不存在时这段整段跳过。[注册](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L14-L22)
- **名称核验**：`STRINGS.NAMES.DECK_OF_CARDS`＝“牌堆”、`STRINGS.NAMES.PLAYING_CARD`＝“扑克牌”；卡面显示名走 `STRINGS.PLAYING_CARD_NAMES["CARD"..id]`，`CARD0`（背面）是通用名“扑克牌”。[牌堆名](../../../raw/current/scripts/languages/chinese_s.po#L344764-L344767) [卡名](../../../raw/current/scripts/languages/chinese_s.po#L349829-L349832) [卡面键](../../../raw/current/scripts/languages/chinese_s.po#L357439-L357442)
- **卡牌编码**：花色数 4、点数 13，ID 为 `suit * 100 + pip`；牌堆与单牌的互转都只搬这个整数。[常量](../../../raw/current/scripts/tuning.lua#L8677-L8678) [编码](../../../raw/current/scripts/components/playingcardsmanager.lua#L24-L29)

### 外观、耐久与存读

- **外观**：张数 1 用 `single` 并把实体压到背景层，≤13／≤26／更多分别用 `small`／`medium`／`large`；库存图由“尺寸桶底图＋顶牌小图＋偏移”两层拼成，顶牌 ID 经 `_top_card_id` 同步。[外观与库存图](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L40-L57)
- **耐久**：牌堆没有 `finiteuses`，只有 `health`：`SetMaxHealth(9999 + 10)`、`SetMinHealth(1)`、`StartRegen(9999 + 10, 0.1)`、`canmurder = false`、`canheal = false`，构成“打不烂”的设计值。[血量](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L279-L284)
- **存读**：牌堆自己只存 `revealed`，单牌自己只存 `faceup`；牌序列与牌 ID 分别由 `deckcontainer`、`playingcard` 组件存读（语义见组件页）。读档只恢复布尔与列表，外观和顶牌在 `OnLoad` 里按当前张数重算。[存读](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L207-L217)
- **皮肤**：`prefabskins.lua` 的 `PREFAB_SKINS` 没有这两个 prefab 的条目，po 也没有对应 `SKIN_NAMES`；外观全部由 build、张数桶与牌 ID 决定，不存在皮肤分支。[皮肤映射](../../../raw/current/scripts/prefabskins.lua)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：deckcontainer | 牌序列的唯一来源；工厂接 `on_card_added`／`on_card_removed`／`on_cards_added_bulk`／`on_deck_shuffled`／`on_split_deck` 五个回调 | 主模拟端；客户端无此组件 | [[reference/components/deckcontainer]]；[接线](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L263-L268) |
| 组件：playingcard | 单牌 id 读写；`on_new_id` 直接指向 `set_cardid`，ID 变化即换卡面 | 主模拟端持有，客户端靠 netvar 显示 | [[reference/components/playingcard]]；[接线](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L412-L413) |
| 组件：combat／health | 让牌堆可被攻击：`combat` 只关掉撞击声，`health` 提供“打不死”的数值 | 主模拟端 | [构造](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L275-L284) |
| 组件：inventoryitem／inspectable | 库存图、飘浮与检查面板；牌堆初始图 `deckofcards0`，散牌 `deckofcardstandback` | 两端各取所需 | [挂载](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L270-L273) |
| 网络：`_top_card_id`／`_deck_size`／`_card_id` | 顶牌 ID、外观桶、单牌 ID 三个 netvar；`layeredinvimagefn` 返回分层库存图 | 服务端写、客户端读 | [netvar](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L238-L243) |
| API：playingcardsmanager | 造牌堆 `MakeDeck(size)`、造散牌 `MakePlayingCard(id, facedown)`、给未定 ID 的牌补登记 `RegisterPlayingCard`；牌堆移除时按容器内容整组回收 ID | 只由 forest.lua 装到森林（地表）世界，洞穴主模拟没有 | [[reference/components/playingcardsmanager]]；[接口](../../../raw/current/scripts/components/playingcardsmanager.lua#L104-L121) [安装](../../../raw/current/scripts/prefabs/forest.lua#L734-L735) |
| 动作：DRAW_FROM_DECK／FLIP_DECK／ADD_CARD_TO_DECK | 抽牌、翻面、把散牌收进牌堆或把两张散牌合成新牌堆 | 服务端结算；动作入口由动作系统筛选 | [抽牌](../../../raw/current/scripts/actions.lua#L6476-L6508) [合牌](../../../raw/current/scripts/actions.lua#L6521-L6556) |
| 事件：`attacked`／`flipdeck` | `attacked` 命中计数并洗牌，满 10 击转撒牌；`flipdeck` 由动作推给物品，牌堆与单牌各自处理 | 主模拟端 | [监听](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L286-L289) |
| 标签：`deck_of_cards`／`deckcontainer` | 前者进 `NON_LIFEFORM_TARGET_TAGS`（汲命类效果排除），后者供容器识别 | 两端可见 | [标签表](../../../raw/current/scripts/componentutil.lua#L140-L149) [免责注释](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L233-L234) |
| 关联 Prefab：`playing_card`／生成点 | 牌堆里没有实体牌，只有 ID；抽牌、撒牌、地图布局 `balatro_card_area`（2–4 张）与管理器发牌才生成实体 | 见左 | [撒牌](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L167-L185) [布局](../../../raw/current/scripts/map/layouts.lua#L447-L447) |
| 资源：动画与图集 | `anim/deck_of_cards.zip`、`images/playingcards.xml／.tex`、库存图 `deckofcards0`–`3`、scrapbook 图 `deckofcards3`／`playingcardstandback` | 原版静态声明 | [资产](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L1-L12) |

## 典型接入

### 生成一副牌并取走顶牌

- 前提与选择：只在**森林（地表）主模拟端**成立——`playingcardsmanager` 由 forest.lua 装到森林世界，洞穴主模拟没有这个组件（直接解引用会报错）；另需一个有效玩家实体。走管理器造堆可取 ID 池里当前未使用的牌 ID（池空后退化为纯随机、不再保证唯一），并登记牌堆移除时的整组回收。
- 生效与撤销：`MakeDeck` 只负责生成与装填；给不进背包时原版**先丢掉当前手牌再放入手牌槽**，没有手牌才落地，这两条分支在 `DRAW_FROM_DECK` 里，自己抄取牌段要补上。无管理器的世界照原版兜底：`SpawnPrefab("playing_card")` 后用 `playingcard:SetID(id)` 写入牌 ID。
- 原版依据：[MakeDeck](../../../raw/current/scripts/components/playingcardsmanager.lua#L104-L121)、[抽牌段](../../../raw/current/scripts/actions.lua#L6476-L6508)、[安装点](../../../raw/current/scripts/prefabs/forest.lua#L734-L735)。

```lua
-- 森林（地表）主模拟端：先取门禁，洞穴等无 manager 的世界不能这样解引用
local manager = TheWorld.ismastersim and TheWorld.components.playingcardsmanager or nil
if manager == nil or player == nil or not player:IsValid() then
    return
end

local x, y, z = player.Transform:GetWorldPosition()
local deck = manager:MakeDeck(5)
deck.Transform:SetPosition(x, y, z)

local card = manager:MakePlayingCard(deck.components.deckcontainer:RemoveCard())
card.Transform:SetPosition(x, y, z)

local inventory = player.components.inventory
if not inventory:GiveItem(card, nil, Vector3(x, y, z)) then
    local active = inventory:GetActiveItem()
    if active ~= nil then
        inventory:DropItem(active, true, true, Vector3(x, y, z))
        inventory:GiveActiveItem(card)
    else
        card.components.inventoryitem:DoDropPhysics(x, y, z)
    end
end
```

- 调整与验证：`MakeDeck` 张数下限为 1；`MakePlayingCard` 传入显式 ID 时按传入值写入、不做查重。取最后一张时牌堆实体随即消失，位置要在删卡前先取。

## 常见陷阱与限制

- **牌堆生成后会自动补一张。** `Deck_GenerateInitialID` 在 0 秒检查容器，空堆就 `AddRandomCard`；要造空堆必须在同一帧先 `AddCards` 占位。[补牌](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L199-L205)
- **命中＝洗牌，首击后 5.5 秒内打满 10 击＝撒牌。** 第 1–9 击各自洗牌；清理任务只在首击时排一次（5.5 秒后计数归零），后续命中不重置计时，所以要在这段窗口内打满 10 下。第 10 击改走撒牌、不再洗牌：按当时张数分档（`(1+⌊张数/7⌋)` 帧，先取出的牌延迟更长）把牌撒到地上、至少留 1 张；计数要等清理任务到点才归零，期间再挨打仍走撒牌分支（张数不足时直接返回）。牌堆不会因此空掉。[命中](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L187-L197) [撒牌](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L173-L185)
- **撒出的牌不保留原牌面。** `toss_one_card` 只写 `_cardid` 作回收凭证，未写入 `playingcard` 的 ID；新牌在 0 秒按未定 ID 重新登记并翻成背面，所以散落牌的正面值和它在牌堆里的位置无关。[撒牌](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L167-L172) [重登记](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L340-L357)
- **抽空即失效。** 容器删到 0 张会移除牌堆实体（见 [[reference/components/deckcontainer]]）；`DRAW_FROM_DECK` 对空堆返回 false，不会生成牌。[抽牌](../../../raw/current/scripts/actions.lua#L6476-L6479)
- **背面牌在 netvar 上是 ID 0，组件里未发牌才是 -1。** `set_cardid` 在 `_faceup == false` 时清掉卡面符号并把 `_card_id`（netvar）置 0，库存图退成 `playingcardstandback`、显示名为 `CARD0`；`playingcard:GetID()` 的 -1 表示尚未登记，0 秒任务会补 ID。[置位](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L319-L332) [补 ID](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L340-L357)
- **翻面会整体倒序。** `FlipDeck` 同时反转 `deckcontainer` 并切换 `_revealed`；未揭示时强制把顶牌 netvar 写 0，所以“翻回来”不只是换一张图。[翻面](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L150-L156)
- **单牌默认正面、裸生成会翻成背面。** `_faceup` 初值为 true，但初始 ID 任务结尾会调用一次 `FlipSingleCard`；只有像管理器那样预先设好 ID（任务提前返回）才保持正面。[初始 ID](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L334-L357)
- **牌堆没有配方也没有战利品入口。** 本快照 scripts 内以 `deck_of_cards` 全名检索，生成点只有“两张散牌合堆”的动作；`MakeDeck` 是公开接口但没有原版调用者。想给它加获取途径要自己接配方或掉落。[合堆](../../../raw/current/scripts/actions.lua#L6538-L6554)
- **卡面图集是条件注册。** 没有 `RegisterInventoryItemAtlas` 全局时不会注册 52 张 `playingcardstand` 库存图，混用环境会出现空图。[注册](../../../raw/current/scripts/prefabs/deck_of_cards.lua#L14-L22)

## 验证记录

- 源码审阅：2026-11-16，steam-buildid:26474873。实读 `prefabs/deck_of_cards.lua`（426 行）全文，核验两个工厂、netvar 与外观桶、命中／撒牌、存读与皮肤；回源 actions.lua 的抽牌／翻面／合牌三段、playingcardsmanager 的发牌与 ID 回收、componentutil 的目标标签表、tuning 的花色点数与 po 的名称键；`deck_of_cards`／`playing_card` 全名检索覆盖 scripts 内生成点与皮肤映射。
- 未覆盖：未实测攻击牌堆的命中节奏与撒牌落点；容器与单牌 id 语义引用既有组件页（deckcontainer、playingcard 两页基线为 build 26335394，本轮未重读其组件实现）；未验证多人同时抽牌的顺序。
- 游戏运行：未运行。

相关：[[reference/components/deckcontainer]]、[[reference/components/playingcard]]、[[reference/components/playingcardsmanager]]、[[reference/prefabs/batbat]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/reading-role-gear-index|读物、角色道具与便携设备（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]。
