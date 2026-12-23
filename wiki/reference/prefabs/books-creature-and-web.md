---
title: "触手、鸟、蜂、蛛网与鱼书（book_tentacles、book_birds、book_bees、book_web、book_fish）"
created: "2026-11-16"
updated: "2026-12-20"
type: prefab
summary: "五本召怪／控场技能书的实际效果、次数与失败门禁，并承载全族共用的 MakeBook 工厂、READ 阅读链与书类物品属性：触手 3 根、鸟最多 30 只、守卫蜂 2 只、地面蛛网 1 片、鱼群 3 群。"
aliases: ["book_tentacles", "触手的召唤", "触手书", "book_birds", "世界鸟类大全", "鸟书", "book_bees", "养蜂笔记", "蜂书", "book_web", "克服蛛形纲恐惧症", "蛛网书", "book_fish", "垂钓者生存指南", "鱼书", "技能书", "书籍", "读书", "book_web_tallbird", "怪物巨著", "书籍皮肤"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefablist.lua", "prefabs/books.lua", "components/book.lua", "components/reader.lua", "actions.lua", "componentactions.lua", "components/commander.lua", "components/birdspawner.lua", "components/schoolspawner.lua", "prefabs/beeguard.lua", "prefabs/book_web_ground.lua", "prefabs/bookstation.lua", "simutil.lua", "prefabs/forest.lua", "containers.lua", "standardcomponents.lua", "stategraphs/SGwilson.lua", "prefabs/waxwell.lua", "prefabs/wurt.lua", "prefabs/wickerbottom.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "recipes.lua", "components/builder.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 触手、鸟、蜂、蛛网与鱼书（book_tentacles、book_birds、book_bees、book_web、book_fish）

本页覆盖 `books.lua` 中五个注册。本族其余十三本分两页：天气、光与温度八本见 [[reference/prefabs/books-weather-and-light|天气、光与温度书]]，农业、造林与研究五本（含隐藏施法实体）见 [[reference/prefabs/books-farming-and-research|农业、造林与研究书]]；各页写自己注册的 def 与 `fn`，公共工厂、阅读链与物品属性集中在本页[书类工厂与阅读流程](#书类工厂与阅读流程)。

## 快速判断

- 职责与适用：五本都是同一工厂产出的技能书物品（`book`＋`inventoryitem`＋`finiteuses`），读成功消耗一次耐久，效果全部落在世界侧（生成触手／鸟／蜂／蛛网／鱼群）。没有专属初始化分支，差异只在 def 字段和 `fn`。[工厂](../../../raw/current/scripts/prefabs/books.lua#L1024-L1046)
- 优先使用：查公共构造、阅读链、堆叠／燃料／耐久写[书类工厂与阅读流程](#书类工厂与阅读流程)；查单本效果与失败原因看[注册与构造](#注册与构造)表；查施法产物、FX 与可链接页看[关联机制导航](#关联机制导航)。
- 重要副作用：读成功才扣 1 次耐久并结算理智（`onread` 返回真值）；失败不扣次数、不出读书 FX。唯一例外是 `book_birds`：月雹期间先手动结算 `read_sanity` 再返回失败。[结算](../../../raw/current/scripts/components/book.lua#L32-L43) [月雹分支](../../../raw/current/scripts/prefabs/books.lua#L300-L312)
- 修改边界：本页不展开其余十三本书、读书法术演出（[[reference/prefabs/book_fx]]、[[reference/prefabs/fx_book_moon]]）与书本挂载层特效（[[reference/prefabs/fx_book_mount]]，12 个注册）；`books.lua` 内的 `SpawnPrefab` 目标都是独立注册，不是本族的物品条目。

## 注册与构造

`prefablist.lua` 登记的是文件 `"books"`，一个文件导出全部 prefab：18 个书 def 经 `MakeBook` 生成 18 个注册，加 1 个 `book_horticulture_spell`，再由 `fx_over`／`fx_under` 派生 6 组共 12 个层 FX（同文件 `MakeFX`）。[登记](../../../raw/current/scripts/prefablist.lua#L172) [导出](../../../raw/current/scripts/prefabs/books.lua#L1095-L1110)

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `book_tentacles` | `MakeBook` → 共用 `fn`，无专属初始化 | 5 次、正式阅读 −50（`SANITY_HUGE`）／翻阅 +50；`fx_under="tentacles"`、层音效第 22 帧；`fn` 在读者周围做 3 次半径 3–8 的扇形找点（每次 12 个候选角，要求 1 格内无实体、可通行、部署点空），全失败返回 `NOTENTACLEGROUND`；否则按 0.33 秒间隔逐根生成 `tentacle` 并置 `attack_pre`，伴随水花与镜头震动，部分落点失败仍算成功。[定义](../../../raw/current/scripts/prefabs/books.lua#L206-L262) |
| `book_birds` | 同上 | 3 次、−50／+50；`fx_book_birds`＋骑乘版；需要 `birdspawner` 组件，否则静默失败；竞技场屏障内 `BIRDSBLOCKED`；10 格内 `magicalbird` >30 → `WAYTOOMANYBIRDS`、>20 → `TOOMANYBIRDS`；基础 10–20 只，计数 ≤10 时再 +10，月雹后衰减系数 <1 时再向上取整打折；月雹期间改放尸体、先结算理智再 `DEADBIRDS`；每只走 `GetSpawnPoint`→`SpawnBird(pos, true)`，加 `magicalbird` 标签并以 `delay_glide` 依次入场。[定义](../../../raw/current/scripts/prefabs/books.lua#L273-L337) [召鸟](../../../raw/current/scripts/components/birdspawner.lua#L519-L532) |
| `book_bees` | 同上 | 3 次、−33／−33；`fx_book_bees`；`fn` 以读书时读者坐标 `(x,y,z)` 为圆心，先 `MakeGenericCommander`，每次 2 只：读者已有 `beeguard` 数 +2 >16 返回 `TOOMANYBEES`；外层在第 i×0.075 秒取半径 2 圆环上的落点，该任务内再排 i×0.1 秒的 FX 与 i×0.15 秒的出蜂（绝对时间约 0.175×i／0.225×i 秒）；出蜂时用最初 `(x,y,z)` 查 16 格内第一个带 `beequeen` 的实体（不排序、不是落点），有蜂王就加入其军队，没有才加入读者，并生成 `bee_poof_big`。[定义](../../../raw/current/scripts/prefabs/books.lua#L887-L921) [计数](../../../raw/current/scripts/components/commander.lua#L22-L33) |
| `book_web` | 同上 | 5 次、−33／+33；无 `fx`；`fn` 只在读者脚下生成一个 `book_web_ground` 并立即返回成功，没有目标或地面检查。蛛网半径 6、持续 1/4 天，对非玩家、非飞行、非玩家随从的地面单位把速度乘 0.25。[定义](../../../raw/current/scripts/prefabs/books.lua#L691-L701) [蛛网](../../../raw/current/scripts/prefabs/book_web_ground.lua#L7-L17) [数值](../../../raw/current/scripts/tuning.lua#L6853-L6855) |
| `book_fish` | 同上 | 3 次（硬编码，不用 `BOOK_USES_*`）、−33／+50；`fx_book_fish`＋`fx_under="fish"`；需要 `schoolspawner`；3 个目标各最多试 36 次，按 2π/18 换方向、10 格外生成鱼群（每次带 1–3 的随机偏移）；3 个目标全失败返回 `NOWATERNEARBY`。[定义](../../../raw/current/scripts/prefabs/books.lua#L558-L603) [鱼群](../../../raw/current/scripts/components/schoolspawner.lua#L206-L244) |

五本名称取自 `chinese_s.po` 的 `STRINGS.NAMES.*`：触手的召唤、世界鸟类大全、养蜂笔记、克服蛛形纲恐惧症、垂钓者生存指南。[TENTACLES](../../../raw/current/scripts/languages/chinese_s.po#L342675-L342676) [BIRDS](../../../raw/current/scripts/languages/chinese_s.po#L342590-L342591) [BEES](../../../raw/current/scripts/languages/chinese_s.po#L342585-L342586) [WEB](../../../raw/current/scripts/languages/chinese_s.po#L342680-L342681) [FISH](../../../raw/current/scripts/languages/chinese_s.po#L342610-L342611)

### 书类工厂与阅读流程

**工厂。** `MakeBook(def)` 先归集依赖：`def.deps` 原样进 `prefabs` 列表，`def.fx`／`def.fxmount` 追加，`def.fx_over`／`def.fx_under` 则拼成 `fx_<键>_over_book`／`_under_book` 及其 `_mount` 变体一并声明。随后 `fn` 建实体：Transform／AnimState／Network／`MakeInventoryPhysics`，bank 与 build 都是 `books`，动画名直接取 `def.name`，登记 `scrapbook_anim`，并把 `{bank="books", anim=def.name}` 交给 `MakeInventoryFloatable`，再在 pristine 前加 `book`、`bookcabinet_item` 两个标签；客户端在此返回。主模拟侧写入 `inst.def`、`swap_build="swap_books"`、`swap_prefix=def.name`，依次挂 `inspectable`、`book`（回调／两份理智／FX 全部来自 def）、`inventoryitem`、`finiteuses`（上限 `def.uses`、耗尽 `inst.Remove`）、`fuel`（`MED_FUEL`）、`MakeSmallBurnable(MED_BURNTIME)`、`MakeSmallPropagator`、`MakeHauntableLaunch`，最后由 `Prefab(def.name, fn, assets, prefabs)` 出口。[依赖](../../../raw/current/scripts/prefabs/books.lua#L963-L990) [构造](../../../raw/current/scripts/prefabs/books.lua#L992-L1051)

**作为物品的共享属性。** 没有 `stackable`，单格 1 件；没有 `erasable`／`writable`，不可擦写；不可食用。燃料值 `MED_FUEL`＝`seg_time×1.5`＝45，可燃时长 `MED_BURNTIME`＝`seg_time×0.5`＝15 秒（`seg_time`＝30）。[[reference/prefabs/bookstation|书架]]的容器按 `bookcabinet_item` 收：烹饪指南与莎草纸也带这个标签。带 `book` 标签和有限用途组件的槽内物，每 30 秒增加 1 个耐久百分点。距书架严格小于 12 的可见活玩家中有人带 `bookbuilder` 时，每次增加 2 个百分点，耐久封顶为 100%。[时段](../../../raw/current/scripts/tuning.lua#L19) [燃料](../../../raw/current/scripts/tuning.lua#L1685) [可燃](../../../raw/current/scripts/tuning.lua#L1692) [容器过滤](../../../raw/current/scripts/containers.lua#L1906-L1908) [名称](../../../raw/current/scripts/languages/chinese_s.po#L342580-L342582) [修复范围](../../../raw/current/scripts/prefabs/bookstation.lua#L128-L148) [周期](../../../raw/current/scripts/prefabs/bookstation.lua#L184) [书架数值](../../../raw/current/scripts/tuning.lua#L6831-L6834) [玩家筛选](../../../raw/current/scripts/simutil.lua#L143-L156)

**阅读链。** 本族只挂 `book` 组件，不冒用 `simplebook`（烹饪指南那条弹窗链）或 `spellbook`／`spellbookcooldowns`（阿比盖尔之花、薇洛余烬、沃尔特弹弓等物品技能轮盘；`books.lua` 全文没有这些字样）。链条如下：

| 阶段 | 位置 | 条件与结果 |
|---|---|---|
| 候选 | `componentactions` | 地面：doer 带 `reader` 标签且书不带 `fire`／`smolder`；库存：doer 带 `reader` 标签即可。[地面](../../../raw/current/scripts/componentactions.lua#L228-L232) [库存](../../../raw/current/scripts/componentactions.lua#L2592-L2596) |
| 动作 | `actions` | `READ` 只声明 `mount_valid`，无距离／冷却字段；`READ.fn` 见 `book`＋`reader` 走 `reader:Read`，见 `simplebook` 走它自己的 `Read` 并恒返回成功。[动作](../../../raw/current/scripts/actions.lua#L360) [分派](../../../raw/current/scripts/actions.lua#L1329-L1340) |
| 状态 | `SGwilson` | 读者带 `aspiring_bookworm` → `book_peruse`，第 98 帧结算（翻阅同样经 `Book:Interact` 调自己的回调）；否则 `book`（抬手动画结束）→ `book2`：本族书没有 `aoetargeting`／`spellbook`，`earlycast` 不成立，效果在 `fn50` 内执行：第 50 帧先解绑仍有效的手持书 FX、再 `PerformBufferedAction`（第 44 帧只登记该回调，repeatcast 分支才当场运行），第 19 帧只服务 `earlycast` 分支。[路由](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1051-L1056) [阅读](../../../raw/current/scripts/stategraphs/SGwilson.lua#L10052-L10142) [普通正式阅读](../../../raw/current/scripts/stategraphs/SGwilson.lua#L10280-L10324) [第 19 帧](../../../raw/current/scripts/stategraphs/SGwilson.lua#L10195-L10242) [翻阅](../../../raw/current/scripts/stategraphs/SGwilson.lua#L10392-L10431) |
| 效果 | `book` 组件 | `Interact` 调 `onread(书, 读者)`；返回真值才 `ConsumeUse()`（有 `finiteuses` 时扣 1）。[交互](../../../raw/current/scripts/components/book.lua#L32-L43) |
| 结算 | `book` 组件 | 成功且读者有 `sanity`：生成 def 的 `fx`／骑乘 `fxmount`，再按 `read_sanity×GetSanityPenaltyMultiplier()` 结算；翻阅分支只加 `peruse_sanity`，不乘倍率、也不跑 `reader.onread`。[正式](../../../raw/current/scripts/components/book.lua#L61-L80) [翻阅](../../../raw/current/scripts/components/book.lua#L45-L59) |

能读的角色由宿主决定：薇克巴顿挂 `reader`；麦斯威尔另设倍率 `MAXWELL_READING_SANITY_MULT`＝2.5；沃特 `SetAspiringBookworm(true)`，所以她的“读”走翻阅，消耗的是 `peruse_sanity` 与 1 次耐久。读者侧分派与标签维护见 [[reference/components/reader]]，书端结算见 [[reference/components/book]]。[薇克巴顿](../../../raw/current/scripts/prefabs/wickerbottom.lua#L71) [麦斯威尔](../../../raw/current/scripts/prefabs/waxwell.lua#L285-L286) [沃特](../../../raw/current/scripts/prefabs/wurt.lua#L641-L642) [倍率值](../../../raw/current/scripts/tuning.lua#L6860)

**制作菜单。** 蛛网书及另两页列出的五本带皮肤书，原版配方均设置 `builder_tag="bookbuilder"`，薇克巴顿自带该标签。普通菜单路径的已知配方和现场解锁都检查这个标签。自由建造的 `KnowsRecipe` 分支可在标签检查前放行这些配方。阅读侧按上表的 `reader` 条件分派。 [六本配方](../../../raw/current/scripts/recipes.lua#L272-L290) [薇克巴顿标签](../../../raw/current/scripts/prefabs/wickerbottom.lua#L30-L34) [制作菜单](../../../raw/current/scripts/components/builder.lua#L1041-L1089) [自由建造与标签](../../../raw/current/scripts/components/builder.lua#L841-L874) [解锁条件](../../../raw/current/scripts/components/builder.lua#L954-L969) [自由建造例外表](../../../raw/current/scripts/prefabskins.lua#L3054-L3080)

### 书籍皮肤

`book_web_tallbird`（怪物巨著）是物品 `book_web` 的皮肤。原版配方要求 `bookbuilder`，制作与读者条件见[书类工厂与阅读流程](#书类工厂与阅读流程)。阅读仍在读者脚下生成 `book_web_ground`，这次生成只传地面实体的注册名。 [皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L2653-L2662) [皮肤目录](../../../raw/current/scripts/prefabskins.lua#L372-L375) [译名](../../../raw/current/scripts/languages/chinese_s.po#L398110-L398112) [生成](../../../raw/current/scripts/prefabs/books.lua#L691-L701)

六款书籍皮肤共用 `basic_init_fn`／`basic_clear_fn`，为宿主物品设置皮肤 build、刷新图标，清除皮肤时恢复 `books` build 与默认图标。宿主的 `MakeBook(def)` 仍从 `def` 安装阅读、翻阅、效果与次数。其余五款见 [[reference/prefabs/books-weather-and-light#书籍皮肤|天气、光与温度书]]、[[reference/prefabs/books-farming-and-research#书籍皮肤|农业、造林与研究书]]。 [共用回调](../../../raw/current/scripts/prefabskin.lua#L1348-L1359) [基础换肤](../../../raw/current/scripts/prefabskin.lua#L106-L142) [宿主接线](../../../raw/current/scripts/prefabs/books.lua#L1020-L1037)

玩家状态图在正式阅读时用书的 `GetSkinBuild()` 替换 `book_open`、`book_closed`，翻阅时替换 `book_peruse`，均传入该书的 GUID。宿主提供 `swap_build="swap_books"` 和以注册名为 `swap_prefix` 的回退符号。 [阅读持书](../../../raw/current/scripts/stategraphs/SGwilson.lua#L10182-L10193) [翻阅持书](../../../raw/current/scripts/stategraphs/SGwilson.lua#L10403-L10416)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`book`／`reader` | 书端存放回调与两份理智、扣耐久；读者端按 `aspiring_bookworm` 选正式／翻阅 | 均为服务端组件；候选阶段还要 `reader` 标签 | [[reference/components/book]]；[[reference/components/reader]] |
| SG：`book`→`book2`／`book_peruse` | 读条与结算时点，`book2` 还负责书页层与层音效 | 主模拟状态；客户端预测另见图 | [阅读状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L10119-L10201) |
| 关联 Prefab：`tentacle`／`splash_ocean` | `book_tentacles` 生成，`deps` 同时声明 | 触手置 `attack_pre`；水花只作表现 | [书段](../../../raw/current/scripts/prefabs/books.lua#L247-L258) |
| 关联 Prefab：`book_web_ground` | `book_web` 生成一片地面蛛网 | 不存档（`persists=false`），到时自播消失动画 | [蛛网实体](../../../raw/current/scripts/prefabs/book_web_ground.lua#L31-L67) |
| 关联 Prefab：`beeguard`／`bee_poof_big` | `book_bees` 生成守卫蜂与烟团，`deps` 声明 | 蜂的归属见下文陷阱 | [[reference/prefabs/beeguard|嗡嗡蜜蜂]]；[[reference/prefabs/bee_poof_big]] |
| 关联 Prefab：`schoolherd_*` | `schoolspawner:SpawnSchool` 内部生成鱼群 | 只在可生成鱼群的水域成功 | [生成](../../../raw/current/scripts/components/schoolspawner.lua#L206-L244) |
| 资源：`anim/books.zip`、`anim/fx_books.zip` | 本文件书实体与层特效的资产；手持书动画另在 `book_fx` | 只核验声明，未验证资源内容 | [资产](../../../raw/current/scripts/prefabs/books.lua#L1-L10)；[[reference/prefabs/fx_book_mount]] |

## 典型接入

### 给现成书加翻阅反馈，不改动阅读效果

目标模组 `modmain.lua`，不新增资源：只包装该书的 `onperuse` 回调，让沃特式的翻阅在成功时多推一个私有事件；原公告语、理智与扣次数仍由原回调完成。`book` 组件没有 `GetOnPeruse`，字段就是 `onperuse`。[字段](../../../raw/current/scripts/components/book.lua#L5-L7) [调用](../../../raw/current/scripts/components/book.lua#L45-L52)

```lua
AddPrefabPostInit("book_bees", function(inst)
    if not GLOBAL.TheWorld.ismastersim then return end
    local book = inst.components.book
    if book == nil or book.onperuse == nil then return end
    local previous = book.onperuse
    book.onperuse = function(item, reader)
        local success = previous(item, reader)
        if success and reader ~= nil then
            reader:PushEvent("my_mod_bees_perused", { book = item })
        end
        return success
    end
end)
```

包装后的返回值就是原回调的返回值，因此“成功才扣 1 次耐久”的判定不变；返回 nil 会让这本书的翻阅既不扣次数也不加理智。事件只发给读者，不广播、不存档；停用并重载后不再包装。原书的读条、正式阅读效果与 FX 不受影响。

## 常见陷阱与限制

- **把 `SpawnPrefab` 的目标当成本族新注册**：`tentacle`、`splash_ocean`、`book_web_ground`、`beeguard`、`bee_poof_big`、`schoolherd_*` 都是别处的注册，`books.lua` 只是调用方；五本物品的主注册名见表格第一列。[调用点](../../../raw/current/scripts/prefabs/books.lua#L249-L254)
- **读书不只是薇克巴顿**：麦斯威尔与沃特同样有 `reader`，沃特走翻阅；麦斯威尔的 2.5 倍只作用于正式阅读的 `read_sanity`。[角色](../../../raw/current/scripts/prefabs/waxwell.lua#L285-L286)
- **蜂书召出的守卫不一定归读者**：出蜂时以读书时的读者坐标查 16 格内第一个 `beequeen`（不排序），命中则蜂加入蜂王、非玩家指挥者会走 `MakeHostile` 分支；`TOOMANYBEES` 只统计读者自己名下的 `beeguard`，被蜂王收走的不计入。[入伍](../../../raw/current/scripts/prefabs/beeguard.lua#L271-L287) [蜂王分支](../../../raw/current/scripts/prefabs/beeguard.lua#L384-L397)
- **读条结束没看到触手不代表失败**：只有 3 个落点全找不到才返回 `NOTENTACLEGROUND`；`fn` 返回 true 后触手在后台按 0.33 秒逐根出现，读条刚结束时还没生成不代表失败。[找点](../../../raw/current/scripts/prefabs/books.lua#L222-L251)
- **洞穴里鸟书与鱼书必失败**：两本分别依赖世界级 `birdspawner`／`schoolspawner`，本版只有地表世界添加这两个组件；洞穴读鸟书静默失败、鱼书报 `NOWATERNEARBY`，与附近有没有水无关。[鸟书](../../../raw/current/scripts/prefabs/books.lua#L279-L283) [鱼书](../../../raw/current/scripts/prefabs/books.lua#L564-L568) [地表世界](../../../raw/current/scripts/prefabs/forest.lua#L642-L649)
- **鱼书失败不一定是没水**：每个目标都按 2π/18 换方向重试至多 36 次，3 个目标全部失败才判 `NOWATERNEARBY`；只成功 1 群也照常扣次数。[循环](../../../raw/current/scripts/prefabs/books.lua#L575-L600)

## 验证记录

- 整页基线为 Steam build `26474873`。用 `26797476` 核验蛛网书皮肤注册、物品宿主、`SKIN_NAMES` 译名、六款皮肤的共用回调、两种持书外观的接线及书类制作标签与读者条件。
- 源码审阅：2026-11-16，Steam buildid 26474873。核对五个注册的 def 与 `fn` 全段、`MakeBook`／导出循环、READ 两端候选与状态路由、`book`／`reader` 结算、物品属性与书架修复链；未覆盖：层 FX 与手持书动画本体（归 [[reference/prefabs/fx_book_mount]]、[[reference/prefabs/book_fx]]）。
- 名称核对：`chinese_s.po` 的 `STRINGS.NAMES.BOOK_*` 五键逐字比对，注册名取 `book_defs` 首个字段。
- 游戏运行：未运行；触手落点判定、月雹分支、蜂王抢蜂与鱼群生成数量待实测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/reading-role-gear-index|读物、角色道具与便携设备（暂行索引）]]、[[index/reference/prefabs/index|Prefab 索引]]。
