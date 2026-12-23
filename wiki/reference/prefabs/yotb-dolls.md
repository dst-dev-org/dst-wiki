---
title: "皮弗娄牛玩偶与款式碎片（yotb_beefalo_doll_*、yotb_pattern_fragment_1～3）"
created: "2026-11-12"
updated: "2026-12-20"
type: prefab
size_class: standard
summary: "牛年（Year of the Beefalo）两条道具链：比赛奖励的幸运金块在皮弗娄牛神龛换图样碎片（金块×5），碎片三件组合进缝纫机缝出皮肤蓝图，读蓝图解锁皮肤并附送同主题玩偶；玩偶可给裁判席'鉴定'，按玩偶固定的主题值选出点评档位、三段点评各从该档语句列表随机取一条——同一玩偶主题档位固定、具体台词随机，不是下场比赛的预告。本页写物品侧，设施侧归活动设施页。"
aliases: ["yotb_beefalo_doll_war", "yotb_beefalo_doll_doll", "yotb_beefalo_doll_festive", "yotb_beefalo_doll_nature", "yotb_beefalo_doll_robot", "yotb_beefalo_doll_ice", "yotb_beefalo_doll_formal", "yotb_beefalo_doll_victorian", "yotb_beefalo_doll_beast", "yotb_pattern_fragment_1", "yotb_pattern_fragment_2", "yotb_pattern_fragment_3", "皮弗娄牛玩偶", "战士皮弗娄牛玩偶", "款式碎片", "恐怖款式碎片", "正式款式碎片", "喜庆款式碎片", "Beefalo Doll", "Pattern Scrap", "牛年玩偶", "牛年图样"]
tags: [prefab, item, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/yotb_beefalo_dolls.lua", "prefabs/yotb_pattern_fragments.lua", "prefabs/yotb_blueprints.lua", "prefabs/yotb_stage.lua", "components/yotb_stager.lua", "components/yotb_sewer.lua", "components/yotb_skinunlocker.lua", "standardcomponents.lua", "yotb_costumes.lua", "yotb_sewing.lua", "containers.lua", "componentactions.lua", "actions.lua", "recipes.lua", "tuning.lua", "prefablist.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 皮弗娄牛玩偶与款式碎片（yotb_beefalo_doll_*、yotb_pattern_fragment_1～3）

## 快速判断

- 职责与适用：牛年活动的两条消耗品链——图样碎片是缝纫机的唯一原料，玩偶是蓝图阅读的产物兼裁判席提示器。适合查"碎片从哪来/怎么缝""玩偶怎么得/有什么用""给自定义活动接一条同构链"。[玩偶工厂](../../../raw/current/scripts/prefabs/yotb_beefalo_dolls.lua#L34-L99)、[碎片工厂](../../../raw/current/scripts/prefabs/yotb_pattern_fragments.lua#L8-L58)
- 优先使用：查缝纫配方与蓝图链见[缝纫与蓝图链](#缝纫与蓝图链)（蓝图本体见 [[reference/prefabs/blueprints|蓝图与建造计划]]）；查鉴定与比赛的关系见[鉴定链](#鉴定链)；裁判席／缝纫机／拴牛桩本体与比赛流程归活动设施页：[[reference/prefabs/yotb-stage|裁判席]]、[[reference/prefabs/yotb-sewingmachine|缝纫机]]、[[reference/prefabs/yotb-post|拴牛评选桩]]；活动开启门禁与神龛科技树的口径同 [[reference/prefabs/explosives]] 的农历神龛段。
- 重要副作用：两族都带 `fuel`(SMALL_FUEL)＋可燃可引燃（外部火源点燃），作祟**只弹开**（`MakeHauntableLaunchAndIgnite` 的回调返回 true，不点火）；碎片挂 `yotb_pattern_fragment` 标签——缝纫机容器只认这个标签；玩偶卖猪王值 3 金。[玩偶组件](../../../raw/current/scripts/prefabs/yotb_beefalo_dolls.lua#L60-L83)、[碎片组件](../../../raw/current/scripts/prefabs/yotb_pattern_fragments.lua#L34-L48)、[helper 实现](../../../raw/current/scripts/standardcomponents.lua#L1127-L1131)、[OnHauntLaunch](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072)
- 修改边界：比赛流程（队伍判定、红袋奖励、NPC 参赛者）与缝纫机/裁判席实体的摆放生成不展开；两族外观同用一张 anim（beefalo_doll.zip／pattern_fragment_N.zip），无独立 FX。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `yotb_beefalo_doll_war/doll/festive/nature/robot/ice/formal/victorian/beast`（战士/娃娃/喜庆/花朵/铁甲/寒霜/正式/维多利亚/幸运兽皮弗娄牛玩偶） | `make(name, build, bank, anim, category)` 连写 9 次（非循环）；bank/build 都是 `beefalo_doll`、anim＝主题名；公共端 `cattoy`＋`beefalo_doll` 标签＋漂浮 → 主模拟 appraisable＋inventoryitem(按主题换图标)＋stackable(40)＋inspectable(getstatus 活动期返回 "YOTB")＋tradable(goldvalue=3)＋fuel＋burnable＋hauntable；`inst.category` 记大写主题名 | 物品类别 `item`；9 件仅动画/图标/`category` 不同。[make 调用](../../../raw/current/scripts/prefabs/yotb_beefalo_dolls.lua#L91-L99)、[组件](../../../raw/current/scripts/prefabs/yotb_beefalo_dolls.lua#L60-L83)、[名称键](../../../raw/current/scripts/languages/chinese_s.po#L355625-L355667)、[金值](../../../raw/current/scripts/tuning.lua#L1963) |
| `yotb_pattern_fragment_1/2/3`（恐怖／正式／喜庆款式碎片） | `make(name, bank)` 连写 3 次；bank＝`pattern_fragment_N`、build＝注册名、anim `idle`；公共端 `cattoy`＋`yotb_pattern_fragment` 标签＋漂浮 → 主模拟 inventoryitem＋stackable(40)＋inspectable＋tradable（未写 goldvalue，默认 0）＋fuel＋burnable＋hauntable | 物品类别 `item`；碎片号与名称对应：1=恐怖、2=正式、3=喜庆。[make 调用](../../../raw/current/scripts/prefabs/yotb_pattern_fragments.lua#L56-L58)、[组件](../../../raw/current/scripts/prefabs/yotb_pattern_fragments.lua#L34-L48)、[名称键](../../../raw/current/scripts/languages/chinese_s.po#L355670-L355682) |

两族注册在 [prefablist.lua](../../../raw/current/scripts/prefablist.lua#L1546-L1549) 按文件名登记；玩偶另有 9 个注册名完整列在 `yotb_blueprints.lua` 的 prefabs 依赖表（[声明](../../../raw/current/scripts/prefabs/yotb_blueprints.lua#L7-L17)）——那是依赖声明，生成入口只有下面的蓝图阅读链。

## 缝纫与蓝图链

碎片→蓝图→玩偶的完整闭环（裁判席与缝纫机本体是神龛 `BEEFOFFERING_THREE` 科技的 kit 物品配方——`yotb_stage_item`／`yotb_sewingmachine_item`——部署而成（[配方](../../../raw/current/scripts/recipes.lua#L1158-L1163)），生成期与动作门禁见[鉴定链](#鉴定链)的门禁条）：

1. **碎片获得**（两处）：皮弗娄牛神龛（`yotb_beefaloshrine`）配方——幸运金块（`lucky_goldnugget`）×5 → 对应号碎片 1 件，`TECH.BEEFOFFERING_THREE`，即神龛科技树 `BEEFSHRINE = BEEFOFFERING 3 + PERDOFFERING 1`，本 build 只有该神龛提供 BEEFOFFERING（[配方](../../../raw/current/scripts/recipes.lua#L1161-L1163)、[科技树](../../../raw/current/scripts/tuning.lua#L1349-L1351)、[神龛接线](../../../raw/current/scripts/prefabs/yotb_beefaloshrine.lua#L35-L38)）；比赛颁奖后按参赛桩数抛随机碎片（每桩 1 件，[Give_Patterns](../../../raw/current/scripts/components/yotb_stager.lua#L1132-L1138)、[抛掷](../../../raw/current/scripts/components/yotb_stager.lua#L1029-L1031)）。
2. **缝纫机**：3 格容器只收 `yotb_pattern_fragment` 标签、不可叠放；装满 3 格出现 `readytosew` 标签与"缝纫"按钮（`ACTIONS.YOTB_SEW`），右键或按钮发起（[容器参数](../../../raw/current/scripts/containers.lua#L292-L339)、[动作条件](../../../raw/current/scripts/componentactions.lua#L1013-L1022)）。
3. **配方**：`yotb_costumes.costumes` 九套皮肤各有 `test`：war＝1 号×2＋2 号；doll＝2 号×2＋3 号；robot＝1 号×3；formal＝2 号×3；festive＝3 号×3；ice＝1 号×2＋3 号；nature＝3 号×2＋2 号；beast＝3 号×2＋1 号；victorian＝三色各 1；war/doll 优先级 1/2，其余并列 3，按最高优先级取唯一成品（[yotb_costumes.lua:1-153](../../../raw/current/scripts/yotb_costumes.lua#L1-L153)、[择方](../../../raw/current/scripts/yotb_sewing.lua#L36-L63)）。
4. **缝制**：配方命中→`DestroyContents` 吞掉碎片、`BASE_SEWING_TIME`（1/3 夜时长）后吐出对应主题蓝图；未命中→`REJECTION_SEWING_TIME` 后 `DropEverything` 退件（[StartSewing](../../../raw/current/scripts/components/yotb_sewer.lua#L100-L122)、[常量](../../../raw/current/scripts/tuning.lua#L6018-L6019)）。
5. **读蓝图**：蓝图挂 `yotb_skinunlocker`，玩家使用触发 `ACTIONS.YOTB_UNLOCKSKIN`——先 `makedoll` 抛出 1 个同主题玩偶，再解锁皮肤集并移除蓝图；**皮肤已解锁也照发玩偶**（判重分支在 makedoll 之后）（[动作](../../../raw/current/scripts/actions.lua#L5628-L5647)、[组件挂接](../../../raw/current/scripts/prefabs/yotb_blueprints.lua#L77-L87)、[动作资格](../../../raw/current/scripts/componentactions.lua#L3113-L3116)）。

## 鉴定链

- 使用条件：手持玩偶对带 `appraiser` 标签的实体使用 `ACTIONS.APPRAISE`——裁判席（`yotb_stage`）常挂该标签；`canappraisefn` 要求裁判席 SG 处于 `ready` 状态，否则报"NOTNOW"（[判定](../../../raw/current/scripts/prefabs/yotb_beefalo_dolls.lua#L26-L32)、[动作接线](../../../raw/current/scripts/componentactions.lua#L1049-L1052)、[标签](../../../raw/current/scripts/prefabs/yotb_stage.lua#L81-L83)）。
- 结算：`doappraise` 调裁判席的 `yotb_stager:appraisedoll(doll)`，把玩偶**固定 `category`** 折算的三项值（`yotb_costumes.categories[doll.category]` 的 FEARSOME/FESTIVE/FORMAL ×5）写入 `doll_values`，`GetParameterLineDoll` 按 `doll_values` 对照阈值选出对应档位的语句列表，三段点评各调 `selectcomment`（[L152-L154](../../../raw/current/scripts/components/yotb_stager.lua#L152-L154)）用 `math.random(1,#list)` 抽一条念出——**同一玩偶的主题档位固定、具体台词随机**，不是对下场比赛的预告（开赛的 `target_values` 另在赛前按 FEARSOME／FESTIVE／FORMAL 各自 `math.random(0, 25)` 随机，[L557-L566](../../../raw/current/scripts/components/yotb_stager.lua#L557-L566)，与玩偶无关；见下条门禁）；鉴定期间裁判席**临时**改状态：`workable:SetWorkable(false)`、移除 `yotb_conteststartable` 标签并生成 voice 代理，`Endppraisedoll` 结束时恢复并清空 `doll_values`；**鉴定不消耗玩偶**（[appraisedoll](../../../raw/current/scripts/components/yotb_stager.lua#L1229-L1260)、[选台词](../../../raw/current/scripts/components/yotb_stager.lua#L1277-L1285)、[状态恢复](../../../raw/current/scripts/components/yotb_stager.lua#L1317-L1322)、[动作本体](../../../raw/current/scripts/actions.lua#L774-L784)）。
- 门禁：比赛开始动作要求 `yotb_conteststartable` 标签＋`IsSpecialEventActive(SPECIAL_EVENTS.YOTB)`，与鉴定动作（只查 appraiser 标签）分属两套门禁（[开赛](../../../raw/current/scripts/componentactions.lua#L1024-L1027)、[鉴定](../../../raw/current/scripts/componentactions.lua#L1049-L1053)）；裁判席/缝纫机 kit 配方锁神龛科技 `BEEFOFFERING_THREE`（[recipes.lua:1158-L1163](../../../raw/current/scripts/recipes.lua#L1158-L1163)、[神龛配方](../../../raw/current/scripts/recipes.lua#L1464)），鉴定动作与缝纫机本身无活动开关；玩偶与碎片本身可在活动外留存与流通。

## 典型接入

### 复刻"碎片→合成→解锁＋附赠"三段链

- 前提与选择：自定义原料物挂 tag＋容器 `itemtestfn` 过滤，合成端抄 `yotb_sewer` 的"装满→按钮→吞料→计时→出货/退件"骨架，配方案表用 `test(ingcount)`＋priority 择方；解锁端把产物挂自定义 unlocker 组件并在动作 fn 里先发赠品再判重。
- 生效与撤销：缝纫中容器 `canbeopened=false` 防中途取料；退件走 `DropEverything`，出货飘出无宿主依赖；外部火源点燃走物品自身 burnable/propagator，作祟只弹开不点燃（见[陷阱](#常见陷阱与限制)），与合成端无关。
- 原版依据：[sewer 全文](../../../raw/current/scripts/components/yotb_sewer.lua#L1-L239)、[costumes 表](../../../raw/current/scripts/yotb_costumes.lua#L1-L153)、[解锁动作](../../../raw/current/scripts/actions.lua#L5628-L5647)。完整造物工程参照 [[index/cookbook/index]] 与 [[cookbook/new-item]]。

## 常见陷阱与限制

- **误区：玩偶能影响比赛评分**——鉴定念的是玩偶固定主题值对应的点评档位（同一玩偶主题档位固定、具体台词随机），期间只临时改裁判席状态（暂停可工作、移除开赛标签，结束恢复），不改比赛评分；比赛评分用 `skinner_beefalo` 的服装数值（`GetBeefScore`），与玩偶 `category` 互不相干（[评分](../../../raw/current/scripts/components/yotb_stager.lua#L695-L718)）。
- **边界：蓝图判重仍送玩偶**——`YOTB_UNLOCKSKIN` 先 `makedoll` 再查已解锁，重复蓝图等于固定玩偶刷点（[动作](../../../raw/current/scripts/actions.lua#L5628-L5647)）；玩偶本身无独立配方。
- **边界：碎片只能整装 3 格缝一次**——缝纫机 `acceptsstacks=false`，一组合成恰吞 3 件；堆叠的碎片要先拆堆（[容器参数](../../../raw/current/scripts/containers.lua#L322-L328)）。
- **边界：作祟只弹开、不点燃**——两族的 `MakeHauntableLaunchAndIgnite` 名字带 Ignite，实际直接调 `Launch`，已落地时再重置落地状态（[helper 实现](../../../raw/current/scripts/standardcomponents.lua#L1127-L1131)、[OnHauntLaunch](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072)）；外部火源经物品自身 burnable/propagator 仍可点燃（[玩偶](../../../raw/current/scripts/prefabs/yotb_beefalo_dolls.lua#L82-L82)、[碎片](../../../raw/current/scripts/prefabs/yotb_pattern_fragments.lua#L48-L48)）。
- **边界：碎片配方门禁是神龛专属**——`TECH.BEEFOFFERING_THREE` 与红鞭炮的 `PERDOFFERING_ONE` 不同：后者任一农历神龛都能做，前者只有皮弗娄牛神龛（BEEFSHRINE 树）满足（[树](../../../raw/current/scripts/tuning.lua#L1349-L1351)；鞭炮口径见 [[reference/prefabs/explosives]]）。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。MakeHauntableLaunchAndIgnite 只抛飞、不点燃，抛飞回调的返回值由假改为真。仅静态核对，未实机测试。
- 源码审阅：2026-11-12，Steam buildid 26474873。逐行实读 yotb_beefalo_dolls.lua、yotb_pattern_fragments.lua、yotb_blueprints.lua 全文；yotb_sewer.lua 全文（含存档/LongUpdate 段）；yotb_costumes.lua 全文（九套 test、categories、parts 全表）；yotb_sewing.lua 全文（65 行）；yotb_stager.lua 鉴定段（appraisedoll 三个 phase）、抛奖段（Tossprize/Tossprizes/Give_Patterns）与评分段；yotb_stage 标签段；containers.lua 缝纫机参数段；componentactions.lua 三处动作接线；actions.lua APPRAISE/YOTB_SEW/YOTB_UNLOCKSKIN 三 fn；recipes.lua 碎片三配方与 yotb_beefaloshrine 树接线；.po 12 个名称键实读。否定断言检索：`makedoll` 全库两处命中（定义＋动作调用）；`yotb_pattern_fragment` 消费端命中 containers/componentactions/recipes/scrapbook/prefablist，无其他生成点。未覆盖：比赛全流程（Start_phase2/3、目标值随机分布、NPC 参赛者）、缝纫机/神龛/裁判席的摆放与存档（设施侧）、yotb_skinunlocker 的皮肤集存档细节（`YOTB_unlockskinset` 调用链未展开）。
- 游戏运行：未运行。
返回 [[index/reference/prefabs/collectibles-index|货币、收藏与装饰]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
