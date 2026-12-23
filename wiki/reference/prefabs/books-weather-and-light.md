---
title: "天气、光与温度书八件（book_brimstone、book_sleep、book_fire、book_temperature、book_light、book_light_upgraded、book_rain、book_moon）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "八本世界事件型技能书的实际效果、次数与失败门禁：17 次雷击请求（落点与结果由天气组件处理）、30 格催眠、灭火换火笔、把玩家与物品控到 35 度、两档光照时长（地震事件只有洞穴有监听）、可请求开关降雨（事件只改湿度、类型后续更新）并浇满农田、强行满月；公共工厂与阅读链见主章节。"
aliases: ["book_brimstone", "末日将至！", "硫磺书", "book_sleep", "睡前故事", "睡眠书", "book_fire", "意念控火术详解", "火书", "book_temperature", "控温学", "温度书", "book_light", "永恒之光", "光书", "book_light_upgraded", "永恒之光之复兴", "升级光书", "book_rain", "实用求雨仪式", "雨书", "book_moon", "月之魔典", "月亮书", "技能书", "读书", "book_brimstone_gilded", "末日将至：镀金版", "book_sleep_magazine", "晚间剧场时间表", "book_temperature_romance", "鱼密欧与猪丽叶"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/books.lua", "components/book.lua", "components/weather.lua", "components/freezable.lua", "components/sleeper.lua", "components/caveweather.lua", "components/clock.lua", "components/quaker.lua", "components/farming_manager.lua", "components/worldstate.lua", "prefabs/booklight.lua", "prefabs/firepen.lua", "prefabs/rock_ice.lua", "prefabs/forest_network.lua", "prefabs/cave_network.lua", "stategraphs/SGwilson.lua", "actions.lua", "componentactions.lua", "tuning.lua", "constants.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "recipes.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 天气、光与温度书八件（book_brimstone、book_sleep、book_fire、book_temperature、book_light、book_light_upgraded、book_rain、book_moon）

八本同属 `books.lua` 的 `book_defs`，经同一个 `MakeBook` 出口；工厂、READ 阅读链、物品属性与失败结算规则见 [[reference/prefabs/books-creature-and-web#书类工厂与阅读流程|书类工厂与阅读流程]]。召怪、控场五本见 [[reference/prefabs/books-creature-and-web]]，农业／研究书见 [[reference/prefabs/books-farming-and-research]]。

## 快速判断

- 职责与适用：八本都是同一工厂的技能书物品，效果几乎全交给世界侧组件（`weather`／`clock`／`quaker`）或独立实体（`booklight`／`firepen`）；书本身只做一次性判定与事件投递。[工厂](../../../raw/current/scripts/prefabs/books.lua#L992-L1051)
- 优先使用：查公共构造与阅读链看 [[reference/prefabs/books-creature-and-web#书类工厂与阅读流程|书类工厂与阅读流程]]；查单本数值与门禁看[注册与构造](#注册与构造)；查两档光书的差别看[升级版与基础版的差异](#升级版与基础版的差异)。
- 重要副作用：多数失败分支不扣次数（无 `weather` 组件、无火源、睡眠候选为空、洞穴里的雷书与月书、已满月），但读条仍会走完；成功时才 `ConsumeUse` 并结算理智。[结算](../../../raw/current/scripts/components/book.lua#L32-L43)
- 修改边界：不展开 `booklight`、`firepen` 本体与读书层 FX（[[reference/prefabs/fx_book_mount]]）；雨书只把世界湿度推到上限／下限，是否真正转成降雨要由天气模式在后续 tick 决定；不改季节、温度系统或天气预报。

## 注册与构造

八本共用 `MakeBook`，没有专属初始化分支；差异全部在 def 的 `uses`／`read_sanity`／`peruse_sanity`／`fx`／`fx_over`／`deps` 与各自的 `fn`。[导出](../../../raw/current/scripts/prefabs/books.lua#L1095-L1110)

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `book_brimstone` | `MakeBook` → 共用 `fn` | 5 次、−33／−33；`fx_over="lightning"`（读书时书页上层闪电）；`fn` 先要求 `TheWorld.net.components.weather`，否则静默失败；常量写 16，循环 `0..16` 实际投出 17 个 `ms_sendlightningstrike` 请求，半径 3–15、每步转 45°，间隔 0.3–0.5 秒；落点与结果由 `weather` 处理（可被避雷针／阻雷物改位置，或改播 `thunder`／`moonstorm_lightning`）。[定义](../../../raw/current/scripts/prefabs/books.lua#L349-L371) [天气处理](../../../raw/current/scripts/components/weather.lua#L663-L699) |
| `book_sleep` | 同上 | 5 次、−33／+33；`fx_book_sleep`＋骑乘版；`fn` 以读者为圆心 30 格：PVP 模式挑 `sleeper`／`player`，非 PVP 只挑带 `sleeper` 的对象（玩家不带该组件，因此不入选）；两分支 cant 都是 `playerghost`／`FX`／`DECOR`／`INLIMBO`，不含 `player`；候选集为空才 `NOSLEEPTARGETS`。候选非空时逐个跳过读者、冰冻、被钉、化石目标：有坐骑先推 `ridersleep`，有 `sleeper` 加 10／20，只有 `grogginess` 加 10／20，都没有则推 `knockedout`，每个目标各生成一个睡眠 FX；即使全部被跳过（例如 PVP 下范围内只有读者）仍返回成功并扣 1 次。[定义](../../../raw/current/scripts/prefabs/books.lua#L383-L427) [sleeper 标签](../../../raw/current/scripts/components/sleeper.lua#L15) [cant](../../../raw/current/scripts/prefabs/books.lua#L14-L16) |
| `book_fire` | 同上 | 3 次、−33／−33；`fx_book_fire`＋骑乘版、`deps firepen`；16 格内有火／阴燃才成功，否则 `NOFIRES`；每处点燃计 1、阴燃计 0.5 并 `Extinguish(true, 0)`；随后补火笔：手持是火笔且未满才加次数，手持已满则整段不动作；只有手持不是火笔才找背包里第一支未满的，找不到再凭空生成一支（新笔次数取 `min(火源计数, 10)`）。[定义](../../../raw/current/scripts/prefabs/books.lua#L614-L676) [上限](../../../raw/current/scripts/tuning.lua#L6837) |
| `book_temperature` | 同上 | 5 次、−33／+33；没有 `fx` 字段，`deps` 里两版玩家 FX 由 `fn` 自己生成；16 格内每个存活可见玩家：体温设 35、湿度清零、生成 FX、背包内每件带 `inventoryitem` 的物品烘干并把物品温度设 35；再对 16 格内带 `freezable`、不带 `frozen` 标签的对象调用 `Unfreeze()`：`freezable` 组件只在受冻时进入冻结态，`Unfreeze()` 仅对已冻结者生效，所以解冻的是被冻住的生物；`frozen` 是冰岩、雪球等冰制物的材质标签，不代表受冻状态。[定义](../../../raw/current/scripts/prefabs/books.lua#L712-L745) [cant](../../../raw/current/scripts/prefabs/books.lua#L28-L29) [标签](../../../raw/current/scripts/components/freezable.lua#L59) [解冻](../../../raw/current/scripts/components/freezable.lua#L284-L288) [冰岩](../../../raw/current/scripts/prefabs/rock_ice.lua#L341) |
| `book_light` | 同上 | 3 次、−33／+33；`fx_book_light`、`deps booklight`；推 `ms_forcequake`（本版只有洞穴 shard 的 `quaker` 监听，地表没有接收者），再在读者位置生成 `booklight` 并把时长设为半天（240 秒）。[定义](../../../raw/current/scripts/prefabs/books.lua#L757-L771) |
| `book_light_upgraded` | 同上 | 5 次、−33／+50；`fx_book_light_upgraded`、`deps booklight`；同样推 `ms_forcequake`（同样只有洞穴接收）并在读者位置生成 `booklight`，时长改为 2 天（960 秒）。[定义](../../../raw/current/scripts/prefabs/books.lua#L783-L797) |
| `book_rain` | 同上 | 5 次、−33／+33；`fx_book_rain`＋骑乘版；读回调时按当时的 `precipitation` 决定方向：非 none 就请求 `ms_forceprecipitation false`（把湿度推到底），否则请求 true（推到上限）；事件只改世界湿度，降水类型由后续天气 tick 更新。随后以读者为中心按 ±`TILE_SCALE`（4）逐点扫 9×9 个坐标，命中农田地块各加 100 湿度。[定义](../../../raw/current/scripts/prefabs/books.lua#L809-L833) [只改湿度](../../../raw/current/scripts/components/weather.lua#L586-L588) [洞穴同](../../../raw/current/scripts/components/caveweather.lua#L463-L465) [类型更新](../../../raw/current/scripts/components/worldstate.lua#L152-L158) |
| `book_moon` | 同上 | 3 次、−50／−33；`fx_book_moon`＋骑乘版；洞穴 `NOMOONINCAVES`、已满月 `ALREADYFULLMOON`；否则推 `ms_setmoonphase {moonphase="full"}`；若当时不是夜晚，只额外说一句台词。[定义](../../../raw/current/scripts/prefabs/books.lua#L845-L865) [月相](../../../raw/current/scripts/components/clock.lua#L232-L244) |

名称取自 `chinese_s.po`：末日将至！、睡前故事、意念控火术详解、控温学、永恒之光、永恒之光之复兴、实用求雨仪式、月之魔典。[BRIMSTONE](../../../raw/current/scripts/languages/chinese_s.po#L342595-L342596) [SLEEP](../../../raw/current/scripts/languages/chinese_s.po#L342665-L342666) [FIRE](../../../raw/current/scripts/languages/chinese_s.po#L342605-L342606) [TEMPERATURE](../../../raw/current/scripts/languages/chinese_s.po#L342670-L342671) [LIGHT](../../../raw/current/scripts/languages/chinese_s.po#L342635-L342636) [LIGHT_UPGRADED](../../../raw/current/scripts/languages/chinese_s.po#L342640-L342641) [RAIN](../../../raw/current/scripts/languages/chinese_s.po#L342650-L342651) [MOON](../../../raw/current/scripts/languages/chinese_s.po#L342645-L342646)

### 书籍皮肤

三款皮肤分别登记在各自的物品宿主。换肤后仍由该宿主的 `def` 决定雷击请求、催眠或控温的效果及次数，换肤与持书外观见 [[reference/prefabs/books-creature-and-web#书籍皮肤|书籍皮肤共用链]]。 [皮肤目录](../../../raw/current/scripts/prefabskins.lua#L352-L371)

三本书的原版配方均设置 `builder_tag="bookbuilder"`。薇克巴顿自带这个标签，菜单制作与读者条件见 [[reference/prefabs/books-creature-and-web#书类工厂与阅读流程|书类工厂与阅读流程]]。 [配方](../../../raw/current/scripts/recipes.lua#L279-L290)

| 物品宿主 | 皮肤注册／简中名 |
|---|---|
| `book_brimstone` | `book_brimstone_gilded`（末日将至：镀金版）。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L2598-L2607) [译名](../../../raw/current/scripts/languages/chinese_s.po#L398085-L398087) |
| `book_sleep` | `book_sleep_magazine`（晚间剧场时间表）。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L2631-L2640) [译名](../../../raw/current/scripts/languages/chinese_s.po#L398100-L398102) |
| `book_temperature` | `book_temperature_romance`（鱼密欧与猪丽叶）。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L2642-L2651) [译名](../../../raw/current/scripts/languages/chinese_s.po#L398105-L398107) |

### 升级版与基础版的差异

两本光是独立注册的两个物品，升级版不是运行时替换，也不能靠把基础书改名获得：

| 项目 | `book_light` | `book_light_upgraded` |
|---|---|---|
| 使用次数 | 3（`BOOK_USES_SMALL`） | 5（`BOOK_USES_LARGE`） |
| 阅读理智 | −33 | −33 |
| 翻阅理智 | +33 | +50 |
| `booklight` 时长 | 半天（240 秒） | 2 天（960 秒） |
| 读书 FX | `fx_book_light` | `fx_book_light_upgraded` |

数值证据见上表与两版 def；`BOOK_USES_SMALL`／`BOOK_USES_LARGE` 为 3／5，`TOTAL_DAY_TIME`＝`seg_time×16`＝480 秒。[次数](../../../raw/current/scripts/tuning.lua#L6857-L6858) [日长](../../../raw/current/scripts/tuning.lua#L19-L20) [常量](../../../raw/current/scripts/tuning.lua#L63) 农业侧的 `book_horticulture_upgraded` 同样独立注册，差异见 [[reference/prefabs/books-farming-and-research#两版园艺书的差异|两版园艺书的差异]]。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`weather` | 雷击（`ms_sendlightningstrike`）与降水（`ms_forceprecipitation`）的实际结算方 | 只挂在地表 shard 的 `forest_network`；洞穴 shard 是 `caveweather`，不响应闪电 | [[reference/components/weather]]；[闪电](../../../raw/current/scripts/components/weather.lua#L630-L661) [挂载](../../../raw/current/scripts/prefabs/forest_network.lua#L16-L22) |
| 组件：`caveweather` | 洞穴侧的降水监听者 | 监听 `ms_forceprecipitation`，所以雨书在洞穴也可请求开关降水（事件只改湿度，类型随后由天气模式决定） | [[reference/components/caveweather]]；[监听](../../../raw/current/scripts/components/caveweather.lua#L550) |
| 组件：`clock` | 月相书的目标 | `ms_setmoonphase` 把周期游标移到 `full` 并立即刷新月相 | [[reference/components/clock]]；[设置](../../../raw/current/scripts/components/clock.lua#L232-L244) |
| 组件：`quaker` | 两本光书都推 `ms_forcequake`，但 `quaker` 只由洞穴 shard 的 `cave_network` 添加，地表没有监听者 | 洞穴内正在地震时返回 false，不会叠加第二次；书不指定地震类型；地表读两本光书只生成 `booklight`，不触发地震 | [[reference/components/quaker]]；[强制地震](../../../raw/current/scripts/components/quaker.lua#L659-L665) [挂载](../../../raw/current/scripts/prefabs/cave_network.lua#L8-L10) |
| 关联 Prefab：`booklight` | 两本光书生成的光源实体 | 固定光照半径 3、强度 0.85；到时长淡出，存读档按剩余时间续 | [工厂](../../../raw/current/scripts/prefabs/booklight.lua#L54-L96) |
| 关联 Prefab：`firepen` | 火书的奖品／补充目标 | 本体上限 10 次、初始 1 次；耗尽自删 | Wiki 待建；[构造](../../../raw/current/scripts/prefabs/firepen.lua#L100-L119) |
| 关联机制：农田湿度 | 雨书按点加湿度 | 只有被 `farming_manager` 记录的农田地块接收，单点 +100 即到上限 100 | [接口](../../../raw/current/scripts/components/farming_manager.lua#L461-L470) [上限](../../../raw/current/scripts/tuning.lua#L5798) |

## 典型接入

### 在雨书读取后报告请求方向，而不是切换结果

目标模组 `modmain.lua`，无新资源：包装 `book` 组件的 `onread`，先记下调用前的 `precipitation`，再让原效果执行；成功后把「调用前状态」与「请求方向」发给读者。原回调只推 `ms_forceprecipitation` 改世界湿度，降水类型由天气 tick 之后才更新，所以回调返回这一刻读到的仍是旧类型；真正的结果要在 `precipitationchanged` 或之后的世界状态上观察，且天气模式可能让它不切换。[原效果](../../../raw/current/scripts/prefabs/books.lua#L815-L833) [事件只改湿度](../../../raw/current/scripts/components/weather.lua#L586-L588) [类型更新](../../../raw/current/scripts/components/worldstate.lua#L152-L158) [字段](../../../raw/current/scripts/components/book.lua#L9-L11)

```lua
AddPrefabPostInit("book_rain", function(inst)
    if not GLOBAL.TheWorld.ismastersim then return end
    local book = inst.components.book
    if book == nil or book.onread == nil then return end
    local previous = book.onread
    book.onread = function(item, reader)
        local before = GLOBAL.TheWorld.state.precipitation
        local success, reason = previous(item, reader)
        if success and reader ~= nil then
            reader:PushEvent("my_mod_rain_book_read", {
                before = before,
                requested = before == "none", -- true = 请求开始降水，false = 请求停止
            })
        end
        return success, reason
    end
end)
```

包装保留 `success, reason` 协议，因此原流程的“成功扣 1 次＋按 `read_sanity` 扣理智＋出 `fx_book_rain`”不变。`before` 是读取前的类型，`requested` 是按原 `fn` 的取反规则推出的请求方向（原 `fn` 在非 none 时请求 false、否则请求 true），二者都不是切换结果：`ms_forceprecipitation` 只把湿度推到上限／下限，`preciptype` 在后续天气 tick 才按模式切换，切换后才发 `precipitationchanged` 并更新 `TheWorld.state.precipitation`。事件不存档，重载后不再触发。[请求规则](../../../raw/current/scripts/prefabs/books.lua#L815-L820) [类型事件](../../../raw/current/scripts/components/weather.lua#L776-L779) [状态消费者](../../../raw/current/scripts/components/worldstate.lua#L266-L270)

## 常见陷阱与限制

- **洞穴里放不出雷**：`fn` 要求 `TheWorld.net.components.weather`；本版只有地表 shard 的 `forest_network` 挂 `weather`，洞穴读它直接失败且不扣次数。[门禁](../../../raw/current/scripts/prefabs/books.lua#L355-L357) [挂载](../../../raw/current/scripts/prefabs/forest_network.lua#L16-L22)
- **雷击不是 16 次**：循环是 `for k = 0, 16`，共 17 个 `ms_sendlightningstrike` 请求；落点与结果都由 `weather` 处理（避雷针／阻雷物改位置，可能改播 `thunder` 或 `moonstorm_lightning`），不能把请求坐标当最终落点。[循环](../../../raw/current/scripts/prefabs/books.lua#L360-L370) [天气处理](../../../raw/current/scripts/components/weather.lua#L663-L699)
- **雨书是开关请求不是加雨**：已在下雨时读会请求 `ms_forceprecipitation false`（把湿度推到底），浇地部分照常执行；请求只改湿度，是否真正停雨／转雨由天气模式在后续 tick 决定，同一时刻连读可能读到同一个旧类型、方向不会交替。[切换](../../../raw/current/scripts/prefabs/books.lua#L815-L820) [类型更新](../../../raw/current/scripts/components/worldstate.lua#L152-L158)
- **升级光书不只时长翻倍**：次数 3→5、时长半天→2 天、翻阅理智 +33→+50，正式阅读理智不变；两本各自消耗自己的耐久。[差异](#升级版与基础版的差异)
- **地表读光书不会地震**：两本都只推 `ms_forcequake`，而 `quaker` 只由洞穴 shard 的 `cave_network` 添加；地表没有监听者，读两本光书只有 `booklight`，不能拿它当“地表地震源”。[挂载](../../../raw/current/scripts/prefabs/cave_network.lua#L8-L10) [监听](../../../raw/current/scripts/components/quaker.lua#L751)
- **满月书在洞穴或满月时必失败**：两者都直接返回失败且不扣次数；非夜晚读仍会生效，只是多一句角色台词。[门禁](../../../raw/current/scripts/prefabs/books.lua#L853-L863)
- **火书会凭空发火笔**：身上没有火笔（或手持的不是火笔、背包里也没有未满的）时 `fn` 直接 `SpawnPrefab("firepen")` 并塞进背包；手持火笔已满则不补也不发。阴燃只算 0.5，所以计数可能带小数。[发放](../../../raw/current/scripts/prefabs/books.lua#L641-L673)
- **控温书对自己也生效**：读者本人也在 `FindPlayersInRange` 结果里，体温被设成 35、湿度清零，不是只给队友增益。[范围](../../../raw/current/scripts/prefabs/books.lua#L718-L736)

## 验证记录

- 整页基线为 Steam build `26474873`。用 `26797476` 核验「书籍皮肤」的三个注册、物品宿主、`SKIN_NAMES` 译名与原版配方的制作者标签。
- 源码审阅：2026-11-16，Steam buildid 26474873。核对八个注册的 def 与 `fn`、两档光书差异、`weather`／`caveweather`／`clock`／`quaker` 消费者、`booklight` 与 `firepen` 上限、雨书浇地接口；未覆盖：雷击重定向的完整分支、月相周期后续推进与睡眠目标的行为树。
- 名称核对：`chinese_s.po` 的 `STRINGS.NAMES.BOOK_*` 八键逐字比对。
- 游戏运行：未运行；17 次雷击的落点分布、雨书开关与浇地叠加、光书时长、满月书在白天与洞穴的表现待实测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/reading-role-gear-index|读物、角色道具与便携设备（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]。
