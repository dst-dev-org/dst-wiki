---
title: "oceantrawler"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "海洋拖网捕鱼器的放收网、醒时捕获与休眠补算逻辑，含饵料、溢出与逃逸，以及放网满载时的一角鲸、岩石大白鲨和鱿鱼生成倍率。"
aliases: ["oceantrawler", "海洋拖网", "拖网船", "捕鱼网", "ocean trawler"]
tags: [component, item, loot]
dst_build: "steam-buildid:27519578"
sources: ["components/oceantrawler.lua", "prefabs/ocean_trawler.lua", "actions.lua", "components/schoolspawner.lua", "components/squidspawner.lua", "prefabs/staff_common.lua", "standardcomponents.lua", "tuning.lua", "prefabs/forest.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# oceantrawler

## 快速判断

- 职责与适用：ocean_trawler 实体的组件（配合 container、timer），管理"放下→捕鱼→收起"循环；捕获结果写入容器（`<鱼>_inv` 变体），不是通用容器或渔竿逻辑。[安装](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L162-L163)
- 优先使用：放/收/修走动作系统（LOWER/RAISE/FIX 动作调 `Lower()`/`Raise()`/`Fix()`）；状态查询用 `IsLowered()`/`HasFishEscaped()`/`HasCaughtItem()`。[动作](../../../raw/current/scripts/actions.lua#L5124-L5144)
- 重要副作用：放网锁容器并切换小地图图标。满载后捕到的鱼记在 `overflowfish`，收网或锤毁时释放仍存条目；逃逸则清掉容器内容与溢出表，标记待修。[放网](../../../raw/current/scripts/components/oceantrawler.lua#L113-L125) [收网](../../../raw/current/scripts/components/oceantrawler.lua#L190-L203) [锤毁](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L33-L53) [逃逸](../../../raw/current/scripts/components/oceantrawler.lua#L231-L259)
- 修改边界：唤醒补算要求世界端有 `schoolspawner` 组件并能在该点给出鱼种；逃逸标记会阻止放网后的捕获，原版可在收网后修复。[休眠门禁](../../../raw/current/scripts/components/oceantrawler.lua#L308-L322) [醒时门禁](../../../raw/current/scripts/components/oceantrawler.lua#L389-L393) [修复](../../../raw/current/scripts/components/oceantrawler.lua#L205-L209)

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| 捕获参数（构造字段） | number | `range=2.5`（搜鱼半径）、`checkperiod=0.75`（醒时检查周期）、`catchfishchance=0.125`、`sleepcheckperiod=TUNING.SEG_TIME`（构造时取值）、`sleepcatchfishchance=0.0625`（每次休眠补算的基础概率）、`baitcatchfishmodifier=2`、`overflowescapepercent=0.2`。均为可直接覆写的实例字段。[构造](../../../raw/current/scripts/components/oceantrawler.lua#L24-L49) |
| `Lower()`／`Raise()` | — | 切 `lowered`、`trawler_lowered` 标签、SG lower/raise 状态与小地图图标；放网关容器，收网解锁、弹出溢出鱼并刷新网外观。[放/收](../../../raw/current/scripts/components/oceantrawler.lua#L113-L125) [收](../../../raw/current/scripts/components/oceantrawler.lua#L190-L203) |
| `Fix()` | — | 清 `trawler_fish_escaped` 标记（修网动作），只改状态不清容器。[修复](../../../raw/current/scripts/components/oceantrawler.lua#L205-L209) |
| `GetBait(eater_prefab)` | → item 或 nil | 按 oceanfishdef 的鱼食性在容器里找匹配饵料（跳过 oceanfish 标签物品）；捕获概率乘 `baitcatchfishmodifier`，命中则消耗该饵。[饵匹配](../../../raw/current/scripts/components/oceantrawler.lua#L136-L160) |
| `AddFish(fishprefab)`（内部） | — | 未满则 SpawnPrefab(`<鱼>_inv`) 入容器；已满进 `overflowfish` 并跑溢出逃逸判定。醒时与休眠补偿两条路径共用它。[加鱼](../../../raw/current/scripts/components/oceantrawler.lua#L282-L303) |
| `SimulateCatchFish()` | 内部（唤醒时调用） | 把累计休眠时长除以 `sleepcheckperiod` 后向下取整为次数。每次以 `sleepcatchfishchance` 为基础，乘 `Map:CalcPercentOceanTilesAtPoint(…, 25)` 的海面占比、附近拖网（默认半径 16）的均摊系数和当次饵倍率后掷随机数；命中后加入鱼，若未触发逃逸则走附近鱼群的 `ms_shoalfishhooked` 处理。[默认半径](../../../raw/current/scripts/components/oceantrawler.lua#L29) [补算](../../../raw/current/scripts/components/oceantrawler.lua#L308-L360) |
| `OnUpdate(dt)` | 内部 | 醒着且放网、未逃逸时找 2.5 内最近海洋鱼（活的、非 limbo/untrappable/库存），按 `catchfishchance × 饵倍率` 捕获：移除原鱼、入网、命中鱼群 home 时推 `ms_shoalfishhooked`。[醒时捕获](../../../raw/current/scripts/components/oceantrawler.lua#L389-L423) |
| `GetOceanTrawlerSpawnChanceModifier(spawnpoint)` | → number | 放网且容器存在并满载时返回 `TUNING.OCEAN_TRAWLER_SPAWN_FISH_MODIFIER`（默认 2），其余返回 1。`schoolspawner` 在涌浪／粗糙海域成功生成鱼群后，把倍率用于一角鲸（`gnarwail`）与岩石大白鲨（`shark`）的生成尝试；`squidspawner` 用它乘鱿鱼（`squid`）的初始生成概率。[加成](../../../raw/current/scripts/components/oceantrawler.lua#L128-L134) [默认值](../../../raw/current/scripts/tuning.lua#L6112) [鱼群后续尝试](../../../raw/current/scripts/components/schoolspawner.lua#L243-L253) [一角鲸与岩石大白鲨生成](../../../raw/current/scripts/components/schoolspawner.lua#L41-L77) [鱿鱼生成概率](../../../raw/current/scripts/components/squidspawner.lua#L68-L95) [鱿鱼实体](../../../raw/current/scripts/components/squidspawner.lua#L44-L48) [一角鲸译名](../../../raw/current/scripts/languages/chinese_s.po#L346085-L346087) [岩石大白鲨译名](../../../raw/current/scripts/languages/chinese_s.po#L352095-L352097) [鱿鱼译名](../../../raw/current/scripts/languages/chinese_s.po#L352755-L352757) |
| `OnSave()`／`OnLoad(data)` | — | 存 lowered、已睡累计时长、overflowfish、fishescaped；OnLoad 恢复小地图图标与逃逸标签。[存读](../../../raw/current/scripts/components/oceantrawler.lua#L63-L95) |

### 网外观与休眠切换

网面符号（net_empty/medium/full/untied）由 `itemget`/`itemlose` 容器事件驱动，逃逸时换成 net_untied；实体休眠取消周期任务并记起始时间，唤醒跑一次 SimulateCatchFish 后恢复任务。[外观](../../../raw/current/scripts/components/oceantrawler.lua#L3-L22) [休眠](../../../raw/current/scripts/components/oceantrawler.lua#L362-L381)

## 典型接入

### 修改拖网船的捕获速度或饵料效果

- 前提与选择：在主模拟调整目标拖网的实例字段。构造时从 `TUNING.SEG_TIME` 缓存 `sleepcheckperiod`；对已有实例可直接改该字段来调整补算次数，用 `sleepcatchfishchance` 调每次的基础概率。`TUNING.OCEAN_TRAWLER_SPAWN_FISH_MODIFIER` 由满载的生成查询即时读取，捕鱼另用醒时或休眠捕获字段。[构造](../../../raw/current/scripts/components/oceantrawler.lua#L24-L43) [补算](../../../raw/current/scripts/components/oceantrawler.lua#L319-L338) [生成查询](../../../raw/current/scripts/components/oceantrawler.lua#L128-L134)
- 生效与撤销：改 checkperiod 需在放网状态下重新 StartUpdate 才生效（任务周期在启动时固定）；`Reset()` 会清空溢出与逃逸状态但保留容器内容。[任务启动](../../../raw/current/scripts/components/oceantrawler.lua#L222-L226) [Reset](../../../raw/current/scripts/components/oceantrawler.lua#L51-L61)
- 原版依据：动作层 LOWER/RAISE/FIX 是唯一官方入口，客户端表现为 SG 状态与音效；直接调 Lower/Raise 绕过动作仍会正常切状态。[动作绑定](../../../raw/current/scripts/actions.lua#L5124-L5144)

```lua
-- 服务器端：给世界现有拖网船提高醒时捕获概率与搜索半径
AddPrefabPostInit("ocean_trawler", function(inst)
    if not TheWorld.ismastersim then
        return
    end
    if inst.components.oceantrawler ~= nil then
        inst.components.oceantrawler.catchfishchance = 0.25 -- 默认 0.125
        inst.components.oceantrawler.range = 4 -- 默认 2.5
    end
end)
```

- 调整与验证：postinit 时组件已安装（在 prefab master 分支 AddComponent 之后）；捕获仍有随机性，验证建议配合 GetDebugString 或容器物品统计观察。[安装顺序](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L162-L163)

## 常见陷阱与限制

- **休眠补偿需要 schoolspawner：** 世界端须有 `schoolspawner`（森林世界默认安装），且能给当前点位选到鱼种，补算才继续。[门禁](../../../raw/current/scripts/components/oceantrawler.lua#L313-L322) [安装](../../../raw/current/scripts/prefabs/forest.lua#L647)
- **逃逸是"整网清空"不是漏几条：** 溢出判定命中即清空全部容器物品、溢出列表并标记逃逸；醒着逃逸还会把网内实体弹出。逃逸状态持续到 Fix，期间醒睡两条路径都不再捕鱼。[逃逸](../../../raw/current/scripts/components/oceantrawler.lua#L231-L259)
- **分别核对容器与溢出掉落。** 收网和锤毁都会把仍存的 `overflowfish` 条目生成并弹出；烧焦当次处理实际容器内的物品，溢出留待后续锤毁等释放入口。拆解法杖倒出实际容器后移除设施，未调用溢出释放。参见 [[reference/prefabs/ocean-trawler#移除与恢复]]。[溢出释放](../../../raw/current/scripts/components/oceantrawler.lua#L176-L203) [锤毁和烧焦](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L33-L73) [烧焦容器](../../../raw/current/scripts/standardcomponents.lua#L52-L84) [法杖倒箱](../../../raw/current/scripts/prefabs/staff_common.lua#L676-L682) [法杖移除](../../../raw/current/scripts/prefabs/staff_common.lua#L736-L745)
- **饵料要符合当次鱼种的食性。** `GetBait` 要求物品可食、匹配 `edible_*` 食性标签且不带 `oceanfish` 标签，捕获命中后消耗匹配饵。[食性匹配](../../../raw/current/scripts/components/oceantrawler.lua#L136-L160) [消耗](../../../raw/current/scripts/components/oceantrawler.lua#L282-L291)
- **组件自带 timer：** 构造里 `AddComponent("timer")`；容器由 prefab 安装，WidgetSetup 为 4 槽（ui_cookpot_1x4），"满载"即 4 格。[构造](../../../raw/current/scripts/components/oceantrawler.lua#L45-L48) [容器定义](../../../raw/current/scripts/containers.lua#L1855-L1869)

## 验证记录

- 源码审阅：2026-11-18，Steam buildid 26474873。核对组件安装、放收与修网、醒时捕获、休眠补算和饵料、生成倍率的门禁与消费及对应生物译名、溢出和逃逸、不同移除路径及存读档。未展开具体鱼种权重或被注释的 `CheckForMalbatross`。
- 结构检查：本页通过 validate_page.py 与 validate_source_links.py（严格）；Lua 示例经 parser_probe 语法检查。
- 游戏运行：未运行；捕获概率体感、满载吸引与逃逸触发未实测。

相关：[[reference/components/schoolspawner]]、[[reference/components/oceanfishingrod]]。
- 2026-11-01 build 26335394：本页 sources 所引文件原始字节本轮全部未变（哈希等价批量沿用，无语义修订），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

## 相关链接

- [[reference/components/schoolspawner]]：休眠补算的鱼种来源；也在鱼群生成后消费一角鲸与岩石大白鲨的倍率。
- [[reference/components/squidspawner]]：满载拖网提高鱿鱼生成率。
- 2026-11-08 build 26474873：本页随版本迁移升版（锚点迁移 0 处），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-09）。
