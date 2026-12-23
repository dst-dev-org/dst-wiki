---
title: "战歌歌纸与伴随 buff（battlesong_durability 等十首）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "薇格弗德十首战歌的物品侧：歌纸注册名取 song_defs 键名，七首常驻歌另注册 CLASSIFIED 隐身 buff，效果写在 ONAPPLY／ONDETACH／ONINSTANT 回调里。"
aliases: ["battlesong", "battlesong_durability", "battlesong_healthgain", "battlesong_sanitygain", "battlesong_sanityaura", "battlesong_fireresistance", "battlesong_lunaraligned", "battlesong_shadowaligned", "battlesong_instant_taunt", "battlesong_instant_panic", "battlesong_instant_revive", "battlesong_durability_buff", "battlesong_healthgain_buff", "battlesong_sanitygain_buff", "battlesong_sanityaura_buff", "battlesong_fireresistance_buff", "battlesong_lunaraligned_buff", "battlesong_shadowaligned_buff", "战歌", "战歌纸", "歌纸", "薇格弗德战歌"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/battlesongdefs.lua", "prefabs/battlesongs.lua", "components/singinginspiration.lua", "components/erasablepaper.lua", "prefabs/wathgrithr.lua", "componentactions.lua", "prefabs/player_classified.lua", "prefablist.lua", "recipes.lua", "tuning.lua", "screens/redux/scrapbookdata.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 战歌歌纸与伴随 buff（battlesong_durability 等十首）

## 快速判断

- 职责与适用：十首战歌各对应一张可拾取的纸片物品（`inventoryitem`＋`singable`），同一工厂 `song_fn` 造外观与组件；歌的效果写在 `songdata` 的 `ONAPPLY`／`ONDETACH`／`ONINSTANT` 回调里，常驻七首再由 `buff_fn` 造一个隐身 debuff 实体（`<歌纸名>_buff`）挂到受歌目标身上，立即型三首没有这个实体。[总表](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L46-L48) [工厂](../../../raw/current/scripts/prefabs/battlesongs.lua#L332-L347)
- 优先使用：改歌的效果或数值看“典型接入”；查唱歌资格、灵感槽位与重施加节奏读 [[reference/components/singinginspiration|singinginspiration]]；查号子罐收纳（按 `battlesong` 标签）读 [[reference/prefabs/character-containers|character-containers]]；查头顶音符与 attach／detach 表现读 [[reference/prefabs/wathgrithr_spirit|wathgrithr_spirit]]。
- 重要副作用：常驻歌每 0.5 秒对 12 距离内的友方玩家及其随从重施加一次 debuff（PVP 下不纳入其他玩家，但先纳入歌手本身，再追加歌手自身的随从与库存中 leader 物品的随从；随从同样受 critter／死亡／敌意与距离过滤），目标侧 `battlesong_count` 累加并点亮 HUD `hasinspirationbuff`；最后一层脱落时才播退场 FX 并清位。[重施加](../../../raw/current/scripts/components/singinginspiration.lua#L385-L391) [计数](../../../raw/current/scripts/prefabs/battlesongs.lua#L248-L257)
- 修改边界：本页只管十首 def 的注册、字段与效果；槽位计算、PVP 与瞬时目标筛选归组件页，FX 注册归 wathgrithr_spirit。歌纸没有 `finiteuses`（相关代码整段被注释）。[注释](../../../raw/current/scripts/prefabs/battlesongs.lua#L134-L137)

## 注册与构造

| 注册名（歌纸／伴随 buff） | 工厂与初始化分界 | 效果、字段与证据 |
|---|---|---|
| `battlesong_durability`／`battlesong_durability_buff`（武器化的颤音） | 共用 `song_fn`；非 INSTANT，另注册同名 `_buff` | 持在手的武器（`EQUIPSLOTS.HANDS`，需同时有 `weapon` 与 `finiteuses`）每次攻击磨损 ×0.75，换／摘手装备时增删 modifier。[ONAPPLY](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L50-L59) [ONDETACH](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L69-L73) |
| `battlesong_healthgain`（心碎歌谣） | 同上 | 受歌者每次有效命中回血 1，带 `battlesinger` 标签的薇格弗德本人只回 0.5；被弹反的投射物与无 `inventoryitem` 的假武器不算命中。[回调](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L84-L95) [数值](../../../raw/current/scripts/tuning.lua#L5012-L5013) |
| `battlesong_sanitygain`（醍醐灌顶华彩） | 同上 | 每次有效命中回理智 1（判定与回血歌共用同一套命中过滤）。[回调](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L106-L113) |
| `battlesong_sanityaura`（英勇美声颂） | 同上 | 受歌者的负理智光环 ×0.5（`sanity.neg_aura_modifiers`），脱落时移除。[ONAPPLY](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L124-L127) [ONDETACH](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L130-L133) |
| `battlesong_fireresistance`（防火假声） | 同上 | 外源火焰伤害 ×0（`externalfiredamagemultipliers` 置 0），脱落时移除。[回调](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L144-L153) |
| `battlesong_lunaraligned`（启迪摇篮曲） | 同上；`REQUIRE_SKILL="wathgrithr_allegiance_lunar"` | 受 `lunar_aligned` 来源伤害 ×0.9，对 `shadow_aligned` 目标伤害 ×1.05；两处 modifier 都以歌名作 key。[加成](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L164-L171) |
| `battlesong_shadowaligned`（黑暗悲歌） | 同上；`REQUIRE_SKILL="wathgrithr_allegiance_shadow"` | 受 `shadow_aligned` 来源伤害 ×0.9，对 `lunar_aligned` 目标伤害 ×1.05。[加成](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L193-L200) |
| `battlesong_instant_taunt`（粗鲁插曲） | `INSTANT`：只注册歌纸，`AddSong` 跳过 buff | 对非 `bird` 且有 `combat` 的目标 `SetTarget(singer)`，落点生成引述 FX（0–0.25 秒随机延迟）。[ONINSTANT](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L226-L230) [延迟](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L13-L23) |
| `battlesong_instant_panic`（惊心独白） | `INSTANT` | 对 `hauntable.panicable` 目标 `Panic(6 秒)`＋落点引述 FX。[ONINSTANT](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L242-L246) |
| `battlesong_instant_revive`（战士重奏） | `INSTANT`；`REQUIRE_SKILL="wathgrithr_songs_revivewarrior"` | 对 `playerghost` 目标 0.5–3 秒后推 `respawnfromghost`（数据 `{ user = singer }`）并在原地落雷；`CUSTOMTARGETFN` 在 PVP 返回 nil，否则在 12 距离内随机挑 min(人数, 2) 名玩家。[复活](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L258-L261) [选目标](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L264-L276) |

### 公共工厂与注册

- **注册名规则**：`song_tunings` 的键 `k` 就是歌纸注册名（`Prefab(name, …)` 的 name 实参），`songdata.NAME` 是 `k.."_buff"`、`ITEM_NAME` 是 `k`，三者在表构造后统一写入。[写名](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L298-L303) [注册](../../../raw/current/scripts/prefabs/battlesongs.lua#L344-L346)
- **每首固定资产**：`anim/battlesongs.zip`、库存图 `<name>_unavaliable`（拼写如此）、依赖脚本 `battlesongdefs.lua`；prefabs 依赖只加 buff 名与 `ATTACH_FX`／`DETACH_FX`，不加 `LOOP_FX`。[资产与依赖](../../../raw/current/scripts/prefabs/battlesongs.lua#L332-L342)
- **装载入口**：`prefablist` 的 `battlesongs` 模块在启动时被 require，结尾 `return unpack(songs)` 一次交出 10 张歌纸＋7 个隐身 buff；scrapbook 数据也按这十个歌纸名逐条登记，可作注册名的交叉核对点。[装载](../../../raw/current/scripts/prefablist.lua#L105) [图鉴条目](../../../raw/current/scripts/screens/redux/scrapbookdata.lua#L121-L130)
- **常驻歌序号**：`AddNewBattleSongNetID` 给非 INSTANT 歌分配 1–7 的 `battlesong_netid` 并断言总数小于 8，供 `player_classified.inspirationsongs` 三槽与 HUD 反查。[序号](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L287-L296) [反查](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L306-L308)
- **立即型成本与冷却**：taunt／panic `DELTA = 100/6`（≈16.7 灵感）、`COOLDOWN = 10 秒`；revive `DELTA = 100×5/6`（≈83.3）、`COOLDOWN = 150 秒`。这些值在 defs 建表时抄进 `songdata`，之后改 `TUNING` 不影响已构造的 def。[成本](../../../raw/current/scripts/tuning.lua#L4996-L4997) [冷却](../../../raw/current/scripts/tuning.lua#L7214-L7215)
- **组件清单（主模拟端）**：`inventoryitem`（`SetOnPutInInventoryFn`）、`singable`、`inspectable`、`erasablepaper`（默认擦回 `papyrus`）、`fuel`（`SMALL_FUEL`）＋`MakeSmallBurnable`、`MakeHauntableLaunch`；INSTANT 歌额外加 `rechargeable`，充放电回调都刷库存图。客户端只拿到网络实体与 `songdata`，没有这些组件。[构造](../../../raw/current/scripts/prefabs/battlesongs.lua#L122-L165) [擦除默认值](../../../raw/current/scripts/components/erasablepaper.lua#L12-L17)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：singinginspiration | 消费 `songdata`：`CanAddSong` 判 `REQUIRE_SKILL`／槽位／`DELTA`，`AddSong` 入栈或走瞬时，`InstantInspire` 执行 `ONINSTANT` | 仅薇格弗德主模拟端 | [[reference/components/singinginspiration]]；[资格](../../../raw/current/scripts/components/singinginspiration.lua#L179-L190) |
| 组件：debuff | buff 实体的载体：attach 施加 `ONAPPLY`、extend 续期、detach 执行 `ONDETACH` | 主模拟端隐形实体 | [buff 工厂](../../../raw/current/scripts/prefabs/battlesongs.lua#L303-L329) |
| 组件：singable | 歌纸侧的唱歌入口，动作系统按 `songdata` 决定 SING／SING_FAIL | 客户端也读 `songdata`（在 `SetPristine` 之前赋值） | [[reference/components/singable]]；[动作侧](../../../raw/current/scripts/componentactions.lua#L2909-L2935) |
| 组件：rechargeable | 仅 INSTANT 歌纸；激活技能后 `Discharge(COOLDOWN)` 走歌纸冷却 | 未激活技能时永远满充，改为扣灵感 | [放电](../../../raw/current/scripts/components/singinginspiration.lua#L241-L251) |
| 组件：inventoryitem | 库存图按 `CanAddSong` 在 `<name>` 与 `<name>_unavaliable` 间切换；未激活号子罐技能时，入包会检查是否已有 6 种不同战歌并触发解锁 RPC | 两端可见 | [切图](../../../raw/current/scripts/prefabs/battlesongs.lua#L3-L10) [解锁检查](../../../raw/current/scripts/prefabs/battlesongs.lua#L82-L102) |
| 网络：player_classified | `inspirationsongs` 三槽存 netid，`hasinspirationbuff` 随计数置位 | 服务端写、客户端读；`inspirationsongchanged` 推 HUD | [netvar](../../../raw/current/scripts/prefabs/player_classified.lua#L1404-L1410) |
| 数据：`songdata` 字段 | `ONEXTENDED`／`TICK_FN` 有钩子实现但十首都没设；`TICK_RATE`／`USES` 只剩注释（`finiteuses` 那段被整段注释）；`DETACH_FX` 曾被注释误写成 `DETTACH_FX` | 按实现读字段 | [字段注释](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L43-L45) [续期钩子](../../../raw/current/scripts/prefabs/battlesongs.lua#L264-L269) |
| 关联 Prefab：`battlesong_*_buff` | 七首常驻歌的隐身载体，随歌纸一起注册，不是独立物品 | 客户端一帧后自删 | [注册](../../../raw/current/scripts/prefabs/battlesongs.lua#L344-L346) |
| 关联 Prefab：FX 族 | `ATTACH_FX`／`DETACH_FX`／`LOOP_FX` 都是 `fx.lua` 注册的表现实体，不随歌纸注册 | 见该页 | [[reference/prefabs/wathgrithr_spirit]] |
| 关联 Prefab：`battlesong_container` | 按 `battlesong` 标签收歌纸 | 见容器页 | [[reference/prefabs/character-containers]] |
| 配方 | 十首均 `TECH.NONE`：七首 `builder_tag="battlesinger"`，三首 `builder_skill` 与 `REQUIRE_SKILL` 同名 | 材料逐首不同 | [配方](../../../raw/current/scripts/recipes.lua#L180-L191) |

## 典型接入

### 调一首歌的数值（先分清加载时求值与运行时读取）

- 前提与选择：defs 表在 `require("prefabs/battlesongdefs")` 时构造，`DELTA`／`COOLDOWN` 这类字段在那一刻就把 `TUNING` 值抄进 `songdata`；`ONAPPLY` 等回调里的 `TUNING.*` 是每次结算时现读。要改前者必须在 prefab 加载前（modmain 顶层）覆写。
- 生效与撤销：覆写 `TUNING` 不改存档；直接改 `songdata` 表会同时影响同歌的所有实例。
- 原版依据：[表构造](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L224-L238)、[运行时读取](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L84-L95)。

```lua
-- modmain.lua：必须在 prefabs/battlesongdefs.lua 被 require 之前执行
-- 下面的数值是示例值，不是原版值（原版：成本 100/6≈16.7 与 100×5/6≈83.3，冷却 10 秒与 150 秒）
TUNING.BATTLESONG_INSTANT_COST = 30           -- 示例；仅 taunt／panic 的 DELTA
TUNING.BATTLESONG_INSTANT_COST_HIGH = 60      -- 示例；仅 revive 的 DELTA
TUNING.SKILLS.WATHGRITHR.BATTLESONG_INSTANT_COOLDOWN = 5 -- 示例；仅 taunt／panic 的基值冷却，revive 不读它
TUNING.SKILLS.WATHGRITHR.BATTLESONG_INSTANT_COOLDOWN_HIGH = 60 -- 示例；仅 revive 的冷却（原版 150 秒）
TUNING.BATTLESONG_HEALTHGAIN_DELTA = 2        -- 回调运行时读取，随时改都生效
```

- 调整与验证：`DELTA` 是灵感绝对值（0–100），`COOLDOWN` 是秒；表只构造一次，改快照字段要重启进程再验，运行时读取项可用 `singinginspiration:GetDebugString()` 对照。示例刻意取了非原版成本／冷却以免误认，照抄时改用上文“立即型成本与冷却”的原版常量。

## 常见陷阱与限制

- **注册名不是 `songdata.NAME`。** 歌纸注册名是 `song_defs` 的键（`battlesong_durability` 等），`songdata.NAME` 是 buff 实体名 `<键>_buff`；按 `NAME` 去 `SpawnPrefab` 会拿到隐形 buff 而不是歌纸。[写名](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L298-L303) [注册](../../../raw/current/scripts/prefabs/battlesongs.lua#L344-L346)
- **buff 是 CLASSIFIED 隐身实体。** `entity:Hide()`、`persists = false`、客户端构造即自删；它不进库存、不参与搜索，存档里也不会出现，读档后靠 0.5 秒重施加重建。[工厂](../../../raw/current/scripts/prefabs/battlesongs.lua#L303-L329)
- **立即型没有 buff，也不进计数。** `AddSong` 只给非 INSTANT 注册 buff，所以三首立即歌不改变 `battlesong_count`、不点亮 `hasinspirationbuff`；它们的 `ATTACH_FX` 也不参与 buff 挂载：taunt／panic 由 `ONINSTANT` 在落点生成引述 FX，revive 的 `battlesong_instant_electric_fx` 在本快照内没有生成点（只有定义与字段引用，见 FX 页）。[跳过](../../../raw/current/scripts/prefabs/battlesongs.lua#L345-L347) [落点](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L13-L23)
- **同目标多首叠加靠不同 buff 名。** 歌名不同即不同 debuff；`battlesong_count` 是目标级汇总，只有归零那一次才播 `DETACH_FX` 并清 `hasinspirationbuff`，中途掉一首不会退场。[脱落](../../../raw/current/scripts/prefabs/battlesongs.lua#L278-L300)
- **续期窗口：停唱后最多约 2 秒才失效。** 0.5 秒重施加把 `expire_time` 续到 1 秒后，过期判定在 1 秒周期 tick（初延迟 1＋随机）里做。[续期](../../../raw/current/scripts/prefabs/battlesongs.lua#L264-L269) [tick](../../../raw/current/scripts/prefabs/battlesongs.lua#L216-L230)
- **同曲不会叠加，但组件不查重。** 动作侧用 `IsSongActive`（比较 `NAME`）拦重复演唱；直接 `AddSong` 会把同一首插两次、占两个槽。[拦截](../../../raw/current/scripts/componentactions.lua#L2909-L2935) [查重](../../../raw/current/scripts/components/singinginspiration.lua#L82-L89)
- **非 INSTANT 歌最多 7 首。** `AddNewBattleSongNetID` 断言 `battlesong_netid < 8`，超出要连同 `player_classified` 的 netvar 一起改。[断言](../../../raw/current/scripts/prefabs/battlesongdefs.lua#L290-L296)
- **目标没有 `health` 或已死，buff 下一拍就停。** tick 只看 `health` 存在且未死，死亡事件另行 Stop。[tick](../../../raw/current/scripts/prefabs/battlesongs.lua#L216-L230)
- **`LOOP_FX` 不在歌纸的 prefabs 依赖里。** 改 `LOOP_FX` 不会自动带上依赖，原版靠 `fx.lua` 统一注册；目标头顶的 `battlesong_loop` 也只由 `CheckForLoopFx` 动态生成。[依赖](../../../raw/current/scripts/prefabs/battlesongs.lua#L339-L342) [循环](../../../raw/current/scripts/prefabs/battlesongs.lua#L198-L213)
- **库存图后缀拼作 `_unavaliable`。** 切图逻辑与资产声明都用这个拼写，改名会丢图。[切图](../../../raw/current/scripts/prefabs/battlesongs.lua#L3-L10)
- **歌纸可在制图原型机上擦回纸莎草。** `erasablepaper` 未调用 `SetErasedPrefab`，默认 `papyrus`；原版唯一带 `papereraser` 的是制图原型机。[默认值](../../../raw/current/scripts/components/erasablepaper.lua#L12-L17) [动作](../../../raw/current/scripts/actions.lua#L3932-L3941)

## 验证记录

- 源码审阅：2026-11-16，steam-buildid:26474873。实读 `prefabs/battlesongdefs.lua`（311 行）与 `prefabs/battlesongs.lua`（356 行）全文，核验十首 def 的字段与回调、工厂注册名、buff 生命周期、netid 与槽位上限；回源 singinginspiration 的资格／施加／存读、componentactions 的演唱拦截、wathgrithr 的槽位阈值、player_classified 的三槽 netvar、recipes 的获取条件与 po 的十首简中名。
- 未覆盖：未逐首实测效果数值与掉层时序；`ONEXTENDED`／`TICK_FN` 只有钩子、没有原版用例，未验自定义歌；号子罐收纳细节归 character-containers。
- 游戏运行：未运行。

相关：[[reference/components/singinginspiration]]、[[reference/components/singable]]、[[reference/prefabs/wathgrithr_spirit]]、[[reference/prefabs/character-containers]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/reading-role-gear-index|读物、角色道具与便携设备（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]。
