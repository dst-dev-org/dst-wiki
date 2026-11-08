---
title: "化石碎片（fossil_piece）"
created: "2026-11-12"
updated: "2026-11-21"
type: prefab
summary: "洞穴获取的化石材料（挖石笋/蜘蛛洞、砍石树/暗影心脏静脉、击杀骨魔/蠕虫 boss）：可堆叠 40，右键部署一枚在地上立起不完整化石堆（fossil_stalker），或作为 FOSSIL 材质修复件把化石堆逐次垒高到 8 件——满 8 件只启用化石堆的交易资格，暗影心脏交换另有硬门禁（正确形态、夜间、无现存骨魔等）；本页覆盖 fossil_piece.lua 的 3 个注册与获取、部署、修复接线。"
aliases: ["fossil_piece", "化石碎片", "Fossil Fragments", "化石件", "化石", "fossil_piece_placer", "fossil_piece_clean"]
tags: [prefab, item]
dst_build: "steam-buildid:26474873"
sources: ["prefabs/fossil_piece.lua", "prefabs/fossil_mound.lua", "prefabs/stalagmite.lua", "prefabs/stalagmite_tall.lua", "prefabs/spiderhole.lua", "prefabs/stalker.lua", "prefabs/tree_rock_data.lua", "prefabs/tree_rocks.lua", "prefabs/shadow_heart_vein.lua", "prefabs/worm_boss.lua", "components/retrofitcavemap_anr.lua", "components/lootdropper.lua", "components/workable.lua", "components/repairer.lua", "components/repairable.lua", "componentactions.lua", "actions.lua", "components/inventory.lua", "constants.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 化石碎片（fossil_piece）

## 快速判断

- 职责与适用：`fossil_piece`（官方简中名"化石碎片"，英文 "Fossil Fragments"，[po L343064-L343067](../../../raw/current/scripts/languages/chinese_s.po#L343064-L343067)）是**洞穴的化石材料物品**：挖石笋族石笋、蜘蛛洞，砍石树或暗影心脏静脉，或击杀骨魔／蠕虫 boss 可能获得，自身能部署成化石堆（`fossil_stalker`），又是化石堆唯一认的 FOSSIL 修复材料。完整"化石堆 → 喂暗影心脏 → 召唤骨魔"召唤链中，本页负责材料端的获取、部署与修复接线；凑满 8 件只开启化石堆的交易资格，交换还需正确形态、夜间等硬门禁（见[关联行](#关联机制导航)）；化石堆本体与骨魔行为归各自页面。
- 优先使用：查从哪挖 → [获取](#获取)；查部署/修复数值 → [部署与修复接线](#典型接入)；查 4 种外形 → [注册与构造](#注册与构造)。
- 重要副作用：部署**每次消耗 1 枚**（堆叠自动拆 1），落地物是 `fossil_stalker` 化石堆；作祟必弹飞（`MakeHauntableLaunch`，点燃段在 helper 家族中已被注释 #HAUNTFIX）；`fossiltype`（1–4）只换动画，无玩法消费者。
- 修改边界：只覆盖本文件 3 个注册；化石堆 `fossil_stalker` 的工厂在 `fossil_mound.lua`（本页只引接线）、骨魔 `stalker` 族与暗影心脏在 boss／任务线页面（Wiki 待建，见关联导航）；未运行游戏。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `fossil_piece` | `fn`：InventoryPhysics → bank=build=`fossil_piece`、`SetFossilType(1)`（[L56-L58](../../../raw/current/scripts/prefabs/fossil_piece.lua#L56-L58)）→ 浮水 `("small", 0.0, {1.3, 0.75, 1.3})` → pristine → 主模拟：随机取型 `math.random(4)`（[L70](../../../raw/current/scripts/prefabs/fossil_piece.lua#L70)）→ `stackable`(40)→`tradable`→`inspectable`→`inventoryitem`→`MakeHauntableLaunch`→`deployable`(ondeploy、`DEPLOYSPACING.PLACER_DEFAULT`)→`repairer`（[L72-L89](../../../raw/current/scripts/prefabs/fossil_piece.lua#L72-L89)） | 物品；`f1`–`f4` 四种动画外形，仅 `SetFossilType` 播放（[L15-L20](../../../raw/current/scripts/prefabs/fossil_piece.lua#L15-L20)），全库无其他 `fossiltype` 消费端——外形是纯装饰，存档由 `OnSave`/`OnLoad` 保存并校验 1..4（[L22-L33](../../../raw/current/scripts/prefabs/fossil_piece.lua#L22-L33)）。 |
| `fossil_piece_placer` | `MakePlacer(..., "fossil_stalker", "fossil_stalker", "1_1")`（[L108](../../../raw/current/scripts/prefabs/fossil_piece.lua#L107-L109)） | 部署预览：借化石堆的 bank/build 播 `1_1`（1 件大小）；由 `inventoryitem_replica` 按 `prefab .. "_placer"` 约定取名，无独立实体逻辑。 |
| `fossil_piece_clean` | `cleanfn`：调 `fn()` 后 `SetPrefabName("fossil_piece")`（[L98-L105](../../../raw/current/scripts/prefabs/fossil_piece.lua#L98-L105)） | 兼容注册：注释自述 deprecated、仅为旧存档数据保留；功能与 `fossil_piece` 相同，名字回设主名。无世界／配方入口，仅注册命中。 |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`deployable` | 默认 `DEPLOYMODE.DEFAULT`（`ANYWHERE` 一行被注释），`ondeploy` 生成化石堆并播修理音效、`PreventCharacterCollisionsWithPlacedObjects` 防卡位 | 主模拟；每次部署消耗 1 枚（见典型接入） | [[reference/components/deployable]]；[接线](../../../raw/current/scripts/prefabs/fossil_piece.lua#L81-L85)、[ondeploy](../../../raw/current/scripts/prefabs/fossil_piece.lua#L35-L42) |
| 组件：`repairer` | `repairmaterial = MATERIALS.FOSSIL`（值 `"fossil"`，[constants.lua L1952](../../../raw/current/scripts/constants.lua#L1952)）、`workrepairvalue = 1` → 自动加 `work_fossil` 标签 | 主模拟；右击可修目标出 REPAIR 候选（需目标 `repairable_fossil`＋`workrepairable` 标签） | [[reference/components/repairer]]；[标签维护](../../../raw/current/scripts/components/repairer.lua#L9-L27)、[候选判定](../../../raw/current/scripts/componentactions.lua#L1688-L1696) |
| 组件：`stackable`／`inventoryitem` | `maxsize = TUNING.STACK_SIZE_SMALLITEM`（40） | 主模拟 | [[reference/components/stackable]]；[接线](../../../raw/current/scripts/prefabs/fossil_piece.lua#L72-L77)、[常量](../../../raw/current/scripts/tuning.lua#L81-L83) |
| 组件：`hauntable` | `MakeHauntableLaunch`：必弹飞、`HAUNT_TINY`；helper 家族的点燃段被注释（#HAUNTFIX） | 主模拟 | [[reference/components/hauntable]]；[弹飞实现](../../../raw/current/scripts/standardcomponents.lua#L1053-L1069)、[点燃注释段](../../../raw/current/scripts/standardcomponents.lua#L1191-L1217) |
| 关联 Prefab：`fossil_stalker` | 部署产物＝不完整化石堆（obstacle 物理尺寸 0.45）；可被化石碎片修复到 8 件、锤掉返还等量碎片；满 8 件才启用 trader（`trader:Enable`）——暗影心脏交换另有硬门禁：形态 `form`＝1（否则 WRONGSHADOWFORM）、夜间、世界管理器无已登记的 `stalker` 引用、给予者带 `areaaware`、灌注心脏仅限洞穴。献心人在中庭时，骨架的 8.5 单位范围内还须有可见且待命的远古大门。 | 主模拟；工厂在 `fossil_mound.lua` 的 `makemound("fossil_stalker")`（[L230](../../../raw/current/scripts/prefabs/fossil_mound.lua#L230)） | [[reference/prefabs/fossil_stalker|奇异的骨架]] · [修复/垒高](../../../raw/current/scripts/prefabs/fossil_mound.lua#L138-L141)、[返还](../../../raw/current/scripts/prefabs/fossil_mound.lua#L120-L136)、[八件启用 trader](../../../raw/current/scripts/prefabs/fossil_mound.lua#L109-L117)、[交换验收门禁](../../../raw/current/scripts/prefabs/fossil_mound.lua#L27-L43) |
| 关联 Prefab：`stalker`／`stalker_atrium`／`stalker_forest`／`stalker_npc` | 化石堆 `OnAccept` 是「经该化石堆召唤」链中的入口：按暗影心脏种类与所在区域生成——地表 `stalker_forest`、洞穴非中庭 `stalker`、中庭且有待命大门 `stalker_atrium`、洞穴＋灌注心脏 `stalker_npc`；其他骨魔来源归各自对象页，本页不参与 | 主模拟；洞穴／中庭分支条件归骨魔页 | **Wiki 待建**：[生成分支](../../../raw/current/scripts/prefabs/fossil_mound.lua#L45-L82) |
| API／数据：FOSSIL 修复链 | `Repairable:Repair` 校验同材质 → 工作面分支 `SetWorkLeft(workleft + 1)` → 消耗 1 枚 → 目标 `onrepaired` 垒高 1 层 | 化石堆 `maxwork = 8`，满 8 件拒绝再修 | [[reference/components/repairable]]；[工作面分支](../../../raw/current/scripts/components/repairable.lua#L117-L124)、[结算与消耗](../../../raw/current/scripts/components/repairable.lua#L148-L183) |
| 资源：ANIM `fossil_piece.zip` | bank＝build＝`fossil_piece`，动画 `f1`–`f4`（物品） | 公共端 | [assets](../../../raw/current/scripts/prefabs/fossil_piece.lua#L3-L6) |

## 获取

| 来源 | 数量与概率 | 证据 |
|---|---|---|
| [[reference/prefabs/stalagmites#采掘与掉落|石笋族]]（挖穿时一次掉落结算逐项判定） | 各变体生成时只挂对应的**一张**共享表：`stalagmite_full/med/low` 分别挂 `full_rock`/`med_rock`/`low_rock`、`stalagmite_tall` 分别挂高矮三表（[挂接](../../../raw/current/scripts/prefabs/stalagmite.lua#L127-L160)），每张表各只有 1 行 `fossil_piece 0.10`——一次挖穿只掷当前表的这一条，不叠算其他表 | [石笋表](../../../raw/current/scripts/prefabs/stalagmite.lua#L21-L52)、[高石笋表](../../../raw/current/scripts/prefabs/stalagmite_tall.lua#L18-L47) |
| 蜘蛛洞 `spiderhole` | 挖开 `spider_hole` 表：`1.00` ＋ `0.50` 两行逐项判定 → 无幸运修正基准期望 1.5 枚 | [掉落表](../../../raw/current/scripts/prefabs/spiderhole.lua#L27-L36) |
| 骨魔 `stalker`／`stalker_atrium`（击杀回收） | 共享掉落表 `'stalker'` 8 行 `{"fossil_piece", 1.00}` → 必返 8 枚；中庭变体 `AtriumLootFn` 的 `SetLoot(nil)`＋`AddChanceLoot` 只追加额外掉落、不覆盖该概率表 | [stalker 表](../../../raw/current/scripts/prefabs/stalker.lua#L82-L92)、[挂接](../../../raw/current/scripts/prefabs/stalker.lua#L1442)、[中庭追加](../../../raw/current/scripts/prefabs/stalker.lua#L1010-L1030) |
| 石树 `tree_rock` 族（砍树发放藤蔓抽取） | `WEIGHTED_VINE_LOOT` 区域表：`MUD_AREA` 权重 0.25、`CAVERN_AREA` 权重 2、`RUINS_ENTRANCE_AREA` 权重 0.15；每树按所在区域 roll 5 条、砍倒时逐条发放 | [区域表](../../../raw/current/scripts/prefabs/tree_rock_data.lua#L96-L132)、[数量常量](../../../raw/current/scripts/prefabs/tree_rocks.lua#L67)、[抽取](../../../raw/current/scripts/prefabs/tree_rocks.lua#L127)、[发放](../../../raw/current/scripts/prefabs/tree_rocks.lua#L619-L623) |
| 暗影心脏静脉 `shadow_heart_vein`（砍碎发放） | 消费同一张 `WEIGHTED_VINE_LOOT`（注释自述须与 tree_rocks 同步），每株只抽 1 件、砍碎时发放——抽中即得 1 枚 | [同表消费](../../../raw/current/scripts/prefabs/shadow_heart_vein.lua#L21-L22)、[抽 1 件](../../../raw/current/scripts/prefabs/shadow_heart_vein.lua#L77-L78)、[发放](../../../raw/current/scripts/prefabs/shadow_heart_vein.lua#L98-L103) |
| 蠕虫 boss `worm_boss`（节段死亡产出） | 节段死亡加权表含 `fossil_piece = 1`，每次节段死亡 roll 3 次、读档按存档点补发 3 次 | [加权表](../../../raw/current/scripts/prefabs/worm_boss.lua#L96-L118)、[节段死亡 3 roll](../../../raw/current/scripts/prefabs/worm_boss.lua#L999-L1001)、[读档补发](../../../raw/current/scripts/prefabs/worm_boss.lua#L476-L478) |
| 化石堆回炼（固定返还，不走概率表／加权抽取） | 锤掉 `fossil_stalker` 时 `lootsetfn` 按 `moundsize`（1–8）填表并 `SetLoot`，`GenerateLoot` 把 `self.loot` 逐项直接入列，无掷骰 | [lootsetfn 与发放](../../../raw/current/scripts/prefabs/fossil_mound.lua#L120-L135)、[loot 直接入列](../../../raw/current/scripts/components/lootdropper.lua#L236-L240) |
| ANR 旧洞穴改造 | **直接补生，不经掉落表**：旧档洞穴（`retrofit_artsandcrafts`）按现存蜘蛛洞离 10 的差额，每缺一处调用一次 `RetrofitNewCaveContentPrefab(inst, "fossil_piece", 1)` 直接生成 1 枚——选点带最小间距 1（末参＝间距）并可能失败，失败的缺额不补 | [改造入口](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L621-L642)、[选点与间距](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L52-L114) |

- **无配方、无静态布局直接生成**：`recipes.lua` 全文 `fossil` 0 命中；`map/` 目录递归 0 命中（B15 反例已查，见验证记录）；`SpawnPrefab` 字面检索 0 命中。上表获取路径分四条：**共享概率表**（石笋／蜘蛛洞／骨魔击杀，逐项判定）、**加权抽取**（石树藤蔓／暗影心脏静脉／蠕虫节段，各自抽取逻辑）、**固定返还**（化石堆回炼，按 `moundsize` 填表直接入列）、**旧档直接补生**（ANR 改造直接 `SpawnPrefab`）。`debugcommands.lua` 的 `c_spawn` 分组、`prefablist.lua` 与 scrapbook 元数据为调试／登记项，不是玩法获取路径。骨魔击杀与蠕虫节段的行为归 boss 页，本页只记材料回收。
- 共享概率表为**一次掉落结算逐项判定**：`≥1` 直接入列；`<1` 掷骰，且掉落者存在 lucky_user 时经 `GetEntityLuckChance` 幸运修正（[lootdropper.lua L173-L184](../../../raw/current/scripts/components/lootdropper.lua#L173-L184)、[逐项结算](../../../raw/current/scripts/components/lootdropper.lua#L213-L226)）；本页所标期望均为**无幸运修正基准**（源码推导）。加权抽取与固定返还走各自结算路径，不经此逐项判定。

## 典型接入

### 让化石碎片修复自定义的 workable 建筑

- 前提与选择：目标是"每枚碎片让结构恢复 1 点工作进度"（工作面分支）。目标端有 `workable`＋`repairable`，且 `workable` 配置了**正的 `maxwork`**——修理候选与结算都要求 `workable` 启用且 `workleft < maxwork`（组件默认 `maxwork = -1`，该条件永不成立，不配置就永远修不了；原版化石堆先 `SetMaxWork(8)` 再 `workleft = 1`，[fossil_mound.lua L200-L209](../../../raw/current/scripts/prefabs/fossil_mound.lua#L200-L209)）。材料端不用改——碎片自带 `work_fossil` 标签；两端的 `repairmaterial` 必须同为 `MATERIALS.FOSSIL`。
- 生效与撤销：REPAIR 候选由标签对自动成立（材料 `work_fossil` × 目标 `workrepairable`，且目标已有 `repairable_fossil`）；`workrepairable` 由 `workable` 按 `workleft < maxwork` 动态维护（[workable.lua L1-L5](../../../raw/current/scripts/components/workable.lua#L1-L5)）——可复核结果：工作量未满时目标显示 REPAIR 候选；加到满额（`workleft >= maxwork`）后候选消失、投料也不耗料（`Repair` 直接 false，[repairable.lua L117-L124](../../../raw/current/scripts/components/repairable.lua#L117-L124)）。结算成功则 `SetWorkLeft(workleft + 1)` 并消耗 1 枚。移除组件即撤销。

```lua
-- modmain.lua：让自定义结构吃「化石修复」（FOSSIL 材质，工作面分支）
AddPrefabPostInit("my_structure", function(inst)
    if GLOBAL.TheWorld.ismastersim then
        -- 目标须已有 workable；修理候选要求启用且 workleft < maxwork（默认 maxwork=-1 永不成立）
        inst.components.workable:SetMaxWork(8)
        -- 需要未满状态才会出 REPAIR 候选；满额后继续投料不耗料
        inst:AddComponent("repairable")
        inst.components.repairable.repairmaterial = GLOBAL.MATERIALS.FOSSIL
        -- 需要自定义垒高表现时再挂 onrepaired；不设则只补工作进度
    end
end)
```

- 调整与验证：示例给 `workable` 配置正 `maxwork = 8`（原版化石堆同款），并要求 `workleft` 未满才有 REPAIR 候选；示例走通用标签对路径（与化石堆同机制）；化石堆的 `onrepaired` 额外把 `moundsize`＋1 并在跨越 5 件门槛时重掷形态（[onrepaired](../../../raw/current/scripts/prefabs/fossil_mound.lua#L138-L141)、[形态判定](../../../raw/current/scripts/prefabs/fossil_mound.lua#L93-L118)）。`my_structure` 为占位注册名；示例只做语法检查，未在游戏内执行。

## 常见陷阱与限制

- **误区：化石外形影响玩法。** `fossiltype` 只决定物品动画，读档校验范围 1..4，全库无玩法消费者；"哪种化石能召唤"由化石堆的 `form`（1 正确／2、3 为 FUNNY 滑稽态）决定——且满 8 件只启用 trader，形态不符时交易验收直接拒绝（WRONGSHADOWFORM），夜间等其余门禁同样在交换时检查，那在化石堆页维护（[UpdateFossileMound](../../../raw/current/scripts/prefabs/fossil_mound.lua#L93-L118)、[验收门禁](../../../raw/current/scripts/prefabs/fossil_mound.lua#L27-L43)）。
- **边界：部署只在地面。** `deployable` 走默认 `DEPLOYMODE.DEFAULT`（`CanDeployAtPoint`），`ANYWHERE` 被注释禁用；水面上部署无效。部署消耗与堆叠拆分见下条。
- **边界：每次部署 1 枚、堆叠自动拆分。** DEPLOY 动作先 `Inventory:RemoveItem`（非整堆）拆出 1 枚再调 `Deploy`（[拆分点](../../../raw/current/scripts/components/inventory.lua#L1390-L1400)、[DEPLOY.fn](../../../raw/current/scripts/actions.lua#L1607-L1641)），`ondeploy` 再移除被拆出的那枚（[L41](../../../raw/current/scripts/prefabs/fossil_piece.lua#L35-L42)）——余堆留在背包，与 rope_bridge_kit 的 `keep_in_inventory` 多枚消耗口径不同（见 [[reference/prefabs/rope-bridge|绳桥套件页]]）。
- **边界：修复对象当前只有化石堆。** 全库 `repairable.repairmaterial = MATERIALS.FOSSIL` 的目标仅 `fossil_stalker` 一处；模组自行给目标加 `repairable` 才能扩展（[检索依据见验证记录](#验证记录)）。
- **作祟只有弹飞。** 同 B10-#6 口径：`MakeHauntableLaunch` 必弹飞、`HAUNT_TINY`，点燃段在 helper 家族中被注释（#HAUNTFIX）；本物品未挂燃烧组件，本身不可点燃（[弹飞](../../../raw/current/scripts/standardcomponents.lua#L1053-L1069)）。

## 验证记录

- 2026-11-21 定向源码审阅（Steam build 26474873）。核对普通与高形石笋的化石碎片掉落表和采掘入口。

- 源码审阅：2026-11-12，steam-buildid:26474873（实读 `raw/current/BUILD.txt`）。通读 `prefabs/fossil_piece.lua`（109 行）与 `prefabs/fossil_mound.lua`（230 行）；按需核对 `stalagmite.lua`／`stalagmite_tall.lua`／`spiderhole.lua` 掉落表、`stalker.lua` 掉落表与中庭追加、`tree_rock_data.lua`／`tree_rocks.lua`／`shadow_heart_vein.lua` 加权表与发放、`worm_boss.lua` 加权表与节段产出、`retrofitcavemap_anr.lua` 改造段、`lootdropper.lua` 逐项判定与幸运修正、`workable.lua`/`repairable.lua` 结算、`componentactions.lua` REPAIR 候选、`actions.lua` DEPLOY.fn、`inventory.lua` RemoveItem 拆堆、`constants.lua`/`tuning.lua` 相关键。 2026-11-21，Steam build `26474873`。复核骨架献心交易门槛、中庭大门距离与奇异的骨架入口。
- 否定断言检索：获取路径按**共享掉落表＋加权表＋`SpawnPrefab` 字面**三路并查——字面 `SpawnPrefab("fossil_piece")` 全域 0 命中；化石堆掉落（`lootsetfn`→DropLoot）、ANR 改造（`RetrofitNewCaveContentPrefab`）、`debugcommands.lua`（c_spawn 分组，调试）均经内部生成路径实现，上表来源由 `'stalker'` 掉落表、`WEIGHTED_VINE_LOOT` 加权表（石树／暗影心脏静脉）、`worm_boss` 加权表、`spider_hole`／石笋共享表补齐。`recipes.lua` 全文 `fossil` 0 命中、`map/` 目录递归 0 命中（静态布局无直接生成，B15 反例已执行）；`MATERIALS.FOSSIL` 修复目标全域检索仅 `fossil_mound.lua` 一处；`fossiltype` 全域仅本文件。`fossil_piece_clean`／`fossil_piece_placer` 仅注册行命中——负面结论已排除 `prefabs` 依赖表声明与注册清单命中（B17 反例口径）。
- 名称核验：工具箱 `inspect_prefab_names.py` 查 `chinese_s.po`——`STRINGS.NAMES.FOSSIL_PIECE`＝"化石碎片"（msgid "Fossil Fragments"，锚点见快速判断）。`fossil_piece_clean`／`fossil_piece_placer` 无 NAMES 键（内部对象，[名称目录](../../../wiki/assets/prefab-names.csv)同记录）。化石堆的说话键为 `FOSSIL_STALKER.*` DESCRIBE 组，归化石堆页。
- 未覆盖：化石堆形态重掷的随机分布实测、骨魔召唤分支与暗影心脏获取（归 boss／任务线页）、`tradable` 递礼的实际收益（猪王换金走通用 tradable 链，未逐条展开）；未运行游戏。

## 相关链接

- [[reference/prefabs/fossilized_break_fx|化石破碎 FX]]（同主题表现页；其 FOSSIL_PIECE po 锚点在旧版有漂移，以本页 L342979-L342982 为准）
- [[reference/components/repairer]]、[[reference/components/repairable]]、[[reference/components/deployable]]
- 返回 [[index/reference/prefabs/index|Prefab 索引]]
返回 [[index/reference/prefabs/living-supplies-index|生活用品与建材]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
