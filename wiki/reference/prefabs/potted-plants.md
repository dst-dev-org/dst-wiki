---
title: "蕨类盆栽与多肉盆栽（pottedfern、succulent_potted）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "蕨类盆栽与多肉盆栽的制作、放置预览、外形读档、锤拆返料及珍珠装饰评分。两种都用科学二本建造，普通锤拆各返两类材料各一件。"
aliases: ["pottedfern", "pottedfern_placer", "succulent_potted", "succulent_potted_placer", "蕨类盆栽", "多肉盆栽", "盆栽配方", "盆栽拆除", "珍珠盆栽装饰", "pottedfern_advent", "pottedfern_advent2", "pottedfern_advent3", "迷你树盆栽", "pottedfern_cotl", "pottedfern_cotl2", "pottedfern_cotl3", "pottedfern_rose", "pottedfern_rose2", "pottedfern_rose3", "succulent_potted_bearclaw", "succulent_potted_kleimug"]
tags: [prefab, building, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/pottedfern.lua", "prefabs/succulent_potted.lua", "prefabs/cave_fern.lua", "recipes.lua", "components/lootdropper.lua", "components/pearldecorationscore.lua", "standardcomponents.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "prefabutil.lua", "components/playercontroller.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 蕨类盆栽与多肉盆栽（pottedfern、succulent_potted）

## 快速判断

- 两种都是放置在世界里的装饰设施。蕨类盆栽用蕨叶和外壳碎片，多肉盆栽用多肉植物和石砖，两条配方都要求 `TECH.SCIENCE_TWO`。[配方](../../../raw/current/scripts/recipes.lua#L735-L736)
- 完成 1 点 `HAMMER` 会先播盆碎特效，随后结算配方材料并移除，返料见[锤拆与燃烧](#锤拆与燃烧)。它们的 `pottedplant` 标签也用于珍珠装饰评分。[蕨类接线](../../../raw/current/scripts/prefabs/pottedfern.lua#L63-L80) [多肉接线](../../../raw/current/scripts/prefabs/succulent_potted.lua#L70-L91) [盆栽判定](../../../raw/current/scripts/components/pearldecorationscore.lua#L396-L398)

## 注册与构造

| 世界设施 | 放置预览与配方 | 名称与注册 |
|---|---|---|
| `pottedfern`（蕨类盆栽） | `pottedfern_placer` 的基础动画为 `f1`，换肤效果见[盆栽皮肤](#盆栽皮肤)。配方为 `foliage` ×2 ＋ `slurtle_shellpieces` ×1。[[reference/prefabs/cave-ferns#蕨类植物|地面蕨类植物]]可采得 [[reference/prefabs/lichen-foliage|蕨叶]]，另一种材料见 [[reference/prefabs/shell-materials|外壳碎片]]。 | [注册与 placer](../../../raw/current/scripts/prefabs/pottedfern.lua#L85-L86) [简中](../../../raw/current/scripts/languages/chinese_s.po#L350055-L350057) [蕨叶产物](../../../raw/current/scripts/prefabs/cave_fern.lua#L51-L55) |
| `succulent_potted`（多肉盆栽） | `succulent_potted_placer` 播 `idle`，配方为 `succulent_picked` ×2 ＋ `cutstone` ×1。植物材料参见 [[reference/prefabs/rock-avocado-fruit#多肉的世界态与物品态|地面多肉与采收物]]。 | [注册与 placer](../../../raw/current/scripts/prefabs/succulent_potted.lua#L97-L98) [简中](../../../raw/current/scripts/languages/chinese_s.po#L352925-L352927) |

两条配方的 `min_spacing` 均为 0.9，设施构造时登记智能部署半径 0.45。网络实体在 `SetPristine` 前设置外观和 `pottedplant` 标签，蕨类另有 `cavedweller`。检视、可燃、工作和掉落组件在主模拟挂载。两种 placer 的注册键用于放置预览。[配方](../../../raw/current/scripts/recipes.lua#L735-L736) [蕨类构造](../../../raw/current/scripts/prefabs/pottedfern.lua#L35-L74) [多肉构造](../../../raw/current/scripts/prefabs/succulent_potted.lua#L48-L81)

## 外形、读档与装饰评分

- **蕨类盆栽**初次构造从 `f1`～`f10` 随机选动画，存下 `animname` 并在读档时恢复。读档有 `skinname` 时最终播 `c`。[随机外形](../../../raw/current/scripts/prefabs/pottedfern.lua#L56-L61) [存读档](../../../raw/current/scripts/prefabs/pottedfern.lua#L13-L25)
- **多肉盆栽**在零延时任务中设置 `plantid`，未赋值时取 1～5，读档可先用保存的 `plantid` 初始化。编号 1 或有皮肤 build 时清除 `succulent` 符号覆盖，否则按编号覆写该符号。`onbuilt` 播放放置动画与制作音效。[外形及存读档](../../../raw/current/scripts/prefabs/succulent_potted.lua#L13-L31) [建造效果](../../../raw/current/scripts/prefabs/succulent_potted.lua#L41-L45) [任务与监听](../../../raw/current/scripts/prefabs/succulent_potted.lua#L83-L92)
- **珍珠装饰**扫描已启用装饰区内的候选时，两种都可凭 `pottedplant` 计入盆栽类，每盆原厂值 1 分，该类上限 10 分。装饰区与奖励详见 [[reference/prefabs/hermithouse#装饰区与解锁|隐士之家的装饰区]]。[分类门禁](../../../raw/current/scripts/components/pearldecorationscore.lua#L150-L155) [标签消费](../../../raw/current/scripts/components/pearldecorationscore.lua#L396-L398) [上限字段](../../../raw/current/scripts/components/pearldecorationscore.lua#L44-L51) [分值](../../../raw/current/scripts/tuning.lua#L9224-L9225)

### 盆栽皮肤

- `pottedfern` 的 `pottedfern_advent`、`pottedfern_advent2`、`pottedfern_advent3` 同译迷你树盆栽，`pottedfern_cotl`、`pottedfern_cotl2`、`pottedfern_cotl3` 同译山茶花坛，`pottedfern_rose`、`pottedfern_rose2`、`pottedfern_rose3` 同译玫瑰盆栽。每组无数字的注册在 `granted_items` 中列出同系列的 `2`、`3`；九款各传自己的 build。换肤设八面并播放 `c`。制作时选了皮肤，控制器将其传给同一个 `pottedfern_placer`，成功应用后预览也设八面并播放 `c`。本体清肤时恢复无面向并重播 `animname`。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L9954-L10045) [宿主列表](../../../raw/current/scripts/prefabskins.lua#L1534-L1545) [简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L408735-L408777) [应用与清理](../../../raw/current/scripts/prefabskin.lua#L1900-L1909) [制作预览传参](../../../raw/current/scripts/components/playercontroller.lua#L1551-L1562) [预览工厂](../../../raw/current/scripts/prefabutil.lua#L14-L31) [预览换肤门禁](../../../raw/current/scripts/prefabskin.lua#L106-L111)
- `succulent_potted_bearclaw`（熊獾掌多肉植物）和 `succulent_potted_kleimug`（科雷多肉杯）都绑定 `succulent_potted`。换肤清除 `succulent` 符号覆盖，清肤恢复基础 build 后调用 `SetupPlant()`，按已有 `plantid` 和皮肤 build 状态处理该符号。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L12613-L12631) [宿主列表](../../../raw/current/scripts/prefabskins.lua#L1918-L1922) [简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L411185-L411192) [应用与清理](../../../raw/current/scripts/prefabskin.lua#L357-L364) [SetupPlant](../../../raw/current/scripts/prefabs/succulent_potted.lua#L13-L23)

## 锤拆与燃烧

两种盆栽完成 1 点 `HAMMER` 时在原位生成材质为 `pot` 的 `collapse_small`，之后 `DropLoot`、删除本体。正常锤拆走 `lootdropper` 默认的配方返料，配方原料应返量按 50% 向上取整，两种均返各自的两类材料各一件。[蕨类完成回调](../../../raw/current/scripts/prefabs/pottedfern.lua#L27-L33) [多肉完成回调](../../../raw/current/scripts/prefabs/succulent_potted.lua#L33-L39) [组件默认](../../../raw/current/scripts/components/lootdropper.lua#L13-L14) [公式](../../../raw/current/scripts/components/lootdropper.lua#L134-L157) [配方消费](../../../raw/current/scripts/components/lootdropper.lua#L242-L249) [返料比例](../../../raw/current/scripts/tuning.lua#L155-L156)

烧尽走 `MakeSmallBurnable` 的默认非结构回调，在海面以外生成灰烬并移除。燃烧中完成锤拆时，要按 `DropLoot` 的燃烧换算检查产物。两族的作祟接线走 `MakeHauntableWork`，当前 helper 的工作回调直接返回 `false`。[默认烧尽](../../../raw/current/scripts/standardcomponents.lua#L18-L43) [接入](../../../raw/current/scripts/standardcomponents.lua#L166-L175) [燃烧中的锤拆](../../../raw/current/scripts/components/lootdropper.lua#L414-L444) [作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062)

## 验证记录

- 整页基线 26474873。Steam build 27075228 定向核对蕨类九项、多肉两项皮肤的注册、译名与换肤回调。
- 整页基线 Steam build 26474873。2026-11-29 在 Steam build 26797476 定向核对两类盆栽的 8 个皮肤注册、宿主、简中键与外形回调。

- Steam buildid 26474873 源码核验两主体、关联 placer、配方、外形与存档、装饰评分入口和拆除分支。
- 未穷举皮肤动画、外部布局来源及世界设置变体。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-natural-resources-index|野生采集物与地貌]]。
