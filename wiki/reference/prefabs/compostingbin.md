---
title: "堆肥桶（compostingbin）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "核对堆肥桶的绿料与棕料投放、装料对计时的影响、堆肥生成、采集和烧拆存读档。"
aliases: ["compostingbin", "compostingbin_placer", "堆肥桶", "堆肥桶放什么", "堆肥比例", "堆肥时间", "堆肥桶绿料", "堆肥桶棕料"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/compostingbin.lua", "components/compostingbin.lua", "components/stackable.lua", "components/pickable.lua", "components/timer.lua", "components/lootdropper.lua", "components/burnable.lua", "prefabs/compost.lua", "prefabs/hambat.lua", "prefabs/pinecone.lua", "prefabutil.lua", "standardcomponents.lua", "entityscript.lua", "componentactions.lua", "actions.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 堆肥桶（compostingbin）

## 快速判断

- **职责与适用。** 堆肥桶把绿料与棕料转成 `compost`。正常逐件投料，最多容纳 6 份原料，至少 2 份才运行周期。每次结算耗两份料，桶边最多积 4 份待采成品，溢出直接抛出。[判料](../../../raw/current/scripts/prefabs/compostingbin.lua#L191-L213) [容量与结算](../../../raw/current/scripts/components/compostingbin.lua#L13-L34) [计时启动](../../../raw/current/scripts/components/compostingbin.lua#L51-L68) [成品上限](../../../raw/current/scripts/prefabs/compostingbin.lua#L264-L272)
- **优先使用。** 调整原版投料资格先看 `calcmaterialvalue`，只想让某个物品贡献绿料或棕料时看 [[reference/components/forcecompostable#关键接口]]。原桶按两色比例与总量决定每轮时长，已有 timer 的追加投料会重算剩余时间。[动作与分类](../../../raw/current/scripts/prefabs/compostingbin.lua#L191-L213) [刷新公式](../../../raw/current/scripts/components/compostingbin.lua#L99-L128)
- **重要副作用。** `ADDCOMPOSTABLE` 成功会消耗一件。烧尽清原料并停表，已有成品仍抛出。锤碎也先抛已有成品，再走配方返料与拆除。[消耗](../../../raw/current/scripts/components/compostingbin.lua#L132-L153) [烧尽](../../../raw/current/scripts/prefabs/compostingbin.lua#L113-L128) [锤碎](../../../raw/current/scripts/prefabs/compostingbin.lua#L57-L68)
- **修改边界。** 材料计数和计时由主模拟上的 `compostingbin`、`timer` 共同维护，成品实例和采集由宿主回调与 `pickable` 承接。动作展示查可投料标签，满桶由服务器判料拒绝。[主模拟接线](../../../raw/current/scripts/prefabs/compostingbin.lua#L374-L399) [动作候选](../../../raw/current/scripts/componentactions.lua#L1219-L1226) [判料容量](../../../raw/current/scripts/prefabs/compostingbin.lua#L191-L194)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `compostingbin` 堆肥桶 | `fn` 创建联机建筑和同名动画、小地图图标，初始化料堆表现和雪层。`SetPristine` 后由主模拟挂处理、计时、采收、拆除组件 | 科学二级（炼金引擎可提供）建造，配方 `boards ×3`、`spoiled_food ×1`、`cutgrass ×1`。[构造](../../../raw/current/scripts/prefabs/compostingbin.lua#L350-L399) [配方](../../../raw/current/scripts/recipes.lua#L447-L447) [名称键](../../../raw/current/scripts/languages/chinese_s.po#L344365-L344367) |
| `compostingbin_placer` | 同文件的 `MakePlacer` 返回非联网预览，用堆肥桶的 bank／build 与 `placer` 动画 | UI 放置预览注册，随主体归属。[两项返回](../../../raw/current/scripts/prefabs/compostingbin.lua#L430-L431) [预览工厂](../../../raw/current/scripts/prefabutil.lua#L1-L18) |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件 `compostingbin`、`timer` | 宿主提供判料、倍率、处理启停、投料、刷新表现及成功产出回调。组件用 `composting` 计时 | 主模拟。材料增减会刷新，`timerdone` 分别驱动计数／产物和动画 | [[reference/components/compostingbin#关键接口]]、[[reference/components/timer#生命周期]] [宿主配置](../../../raw/current/scripts/prefabs/compostingbin.lua#L383-L393) [组件计数](../../../raw/current/scripts/components/compostingbin.lua#L13-L34) [宿主动画](../../../raw/current/scripts/prefabs/compostingbin.lua#L246-L261) |
| 组件 `pickable` | `product` 为 `compost`，宿主按产量打开采集后 `PICK` 取走待采份数，宿主将待采计数清零并分别重绘原料和成品图层 | 主模拟。`pickable` 的 `canbepicked` 与 `caninteractwith` 同时满足才给标签，采下后不靠通用 `pickable` 再生 | [[reference/components/pickable]] [产物配置](../../../raw/current/scripts/prefabs/compostingbin.lua#L395-L399) [可采与回调](../../../raw/current/scripts/prefabs/compostingbin.lua#L178-L189) [标签和组件初始值](../../../raw/current/scripts/components/pickable.lua#L1-L7) [采收](../../../raw/current/scripts/components/pickable.lua#L535-L573) |
| 组件 `inspectable`、`lootdropper`、`workable` | 检视处理中的干湿比状态，处理溢出与破坏的掉落，设置锤击工作量 4 | 主模拟。正常锤拆用木质倒塌，焦架工作量由通用烧毁重设 | [[reference/components/workable]] [状态](../../../raw/current/scripts/prefabs/compostingbin.lua#L230-L237) [锤击接线](../../../raw/current/scripts/prefabs/compostingbin.lua#L401-L406) [烧毁工作量](../../../raw/current/scripts/standardcomponents.lua#L52-L70) |
| 组件 `hauntable`、`burnable`、`propagator`、`lunarhailbuildup` | 宿主设置 `HAUNT_TINY`，用中型可燃结构与传播器，以 `onburnt` 事件停止处理和卸成品。网络建筑的雪层初始化也挂月雹堆积 | 主模拟。烧尽事件与建筑焦架回调各有职责 | [[reference/components/lunarhailbuildup]] [组件接线](../../../raw/current/scripts/prefabs/compostingbin.lua#L408-L419) [雪层](../../../raw/current/scripts/standardcomponents.lua#L850-L862) [月雹挂载](../../../raw/current/scripts/standardcomponents.lua#L895-L898) [烧尽派发顺序](../../../raw/current/scripts/components/burnable.lua#L291-L299) |
| 关联 Prefab `compost`、`collapse_small` | 桶完成周期后以 `compost` 累积待采或抛出，拆除生成木质倒塌。堆肥添作燃料时的 `poopcloud` 由产物的 `FuelTaken` 生成 | 肥料的养分、燃料和使用方式归产物页 | [[reference/prefabs/fertilizer-materials#获得与生成]]、[[reference/prefabs/collapse_big#注册与构造]] [产物](../../../raw/current/scripts/prefabs/compostingbin.lua#L264-L272) [倒塌](../../../raw/current/scripts/prefabs/compostingbin.lua#L57-L68) [堆肥自己生成云](../../../raw/current/scripts/prefabs/compost.lua#L15-L24) |
| 资源 `compostingbin` 与料堆图层 | 未处理材料数除以 2 向下取整，按绿料比例选择干湿图层；成品图层最多 4 层。睡眠／唤醒回调只收放循环音 | 处理状态和画面由不同回调更新。睡眠回调没有暂停 `composting` timer | [资源](../../../raw/current/scripts/prefabs/compostingbin.lua#L3-L7) [成品图层](../../../raw/current/scripts/prefabs/compostingbin.lua#L71-L91) [干湿分档和料堆](../../../raw/current/scripts/prefabs/compostingbin.lua#L131-L162) [音效回调](../../../raw/current/scripts/prefabs/compostingbin.lua#L301-L310) |

## 从投料到取肥

1. **候选与判料。** 目标的 `compostingbin_accepts_items` 标签让食物或 `forcecompostable` 物品产生投料候选，食物候选排除 `ELEMENTAL`、`GEARS`、`INSECT`、`BURNT`。`ADDCOMPOSTABLE` 转交 `AddCompostable`，宿主首先查总量是否已满，再确认物品种类。[食物候选](../../../raw/current/scripts/componentactions.lua#L1219-L1226) [强制候选](../../../raw/current/scripts/componentactions.lua#L1282-L1285) [执行](../../../raw/current/scripts/actions.lua#L5548-L5551) [判料](../../../raw/current/scripts/prefabs/compostingbin.lua#L191-L213)
2. **分类与扣一件。** 有 `forcecompostable` 时优先按其字段定类，`green` 先于 `brown`，两者皆假即拒绝。常规食物中 `ROUGHAGE` 和 `WOOD` 算棕料，其余允许类别算绿料。每件只贡献一份，例如肉棒是绿料、松果是棕料。有效投料先执行投料回调，然后从堆中分出一件移除，最后才累计颜色计数并刷新。[分类](../../../raw/current/scripts/prefabs/compostingbin.lua#L16-L22) [实际定类](../../../raw/current/scripts/prefabs/compostingbin.lua#L196-L208) [肉棒](../../../raw/current/scripts/prefabs/hambat.lua#L80-L81) [松果](../../../raw/current/scripts/prefabs/pinecone.lua#L116-L117) [消耗](../../../raw/current/scripts/components/compostingbin.lua#L132-L164) [拆堆](../../../raw/current/scripts/components/stackable.lua#L109-L116)
3. **启动、追加与再开下一轮。** 总量至少 2 才处理。绿棕各半时基础 240 秒，纯单色时基础 480 秒，中间线性插值，按总量 `≥6`、`4–5`、`2–3` 分别再乘 `0.7`、`0.85`、`1`。基础值是 `day_time`（默认白天段 300 秒）的 0.8 与 1.6 倍。运行中补料会把新的总时长乘以旧剩余比例的平方来取得新剩余时间。到点先扣两份，有两色各扣一，有一个颜色至少两份就扣该色两份，再按余料刷新下一轮，最后执行成品回调。[时长定义](../../../raw/current/scripts/tuning.lua#L19-L27) [原版覆盖](../../../raw/current/scripts/tuning.lua#L5864-L5865) [量倍率](../../../raw/current/scripts/prefabs/compostingbin.lua#L274-L279) [时钟重算](../../../raw/current/scripts/components/compostingbin.lua#L99-L128) [周期阶段](../../../raw/current/scripts/components/compostingbin.lua#L13-L34)
4. **逐轮出肥与采集。** 待采数小于 4 时加一并开放 `PICK`。已达 4 时新的一份当场抛出，原有四份仍可采。采集时 `Pickable` 先生成 `compost`，挂 `stackable` 的成品按待采数合为一叠再交给玩家的 `GiveItem`，随后宿主清零待采成品计数，按现有原料数重绘原料堆并隐藏成品层。该回调保留绿棕计数与计时。[生产与上限](../../../raw/current/scripts/prefabs/compostingbin.lua#L264-L272) [成品可堆叠](../../../raw/current/scripts/prefabs/compost.lua#L65-L66) [采集执行](../../../raw/current/scripts/actions.lua#L1934-L1942) [生成和叠数](../../../raw/current/scripts/components/pickable.lua#L493-L512) [清零顺序](../../../raw/current/scripts/components/pickable.lua#L551-L557) [宿主清待采数](../../../raw/current/scripts/prefabs/compostingbin.lua#L184-L189) [重绘原料图层](../../../raw/current/scripts/prefabs/compostingbin.lua#L145-L154) [重绘成品图层](../../../raw/current/scripts/prefabs/compostingbin.lua#L71-L91)

## 烧拆与跨档恢复

| 触发 | 实际结果 | 证据 |
|---|---|---|
| 锤至工作量耗尽 | 正燃烧先熄火，把已积攒的成品逐份抛出，再结算配方返料和木质倒塌。桶随之移除，锤毁回调没有把未处理计数返成原料 | [锤毁与卸成品](../../../raw/current/scripts/prefabs/compostingbin.lua#L49-L68) [返料默认值](../../../raw/current/scripts/components/lootdropper.lua#L13-L14) [配方返料入口](../../../raw/current/scripts/components/lootdropper.lua#L236-L250) |
| 烧尽 | `onburnt` 事件到达设施时停表、抛已积成品，关闭采集，绿棕两类材料计数清零并撤投料候选。建筑默认的烧尽回调再标焦、切外观并调末次锤击工作量 | [事件先后](../../../raw/current/scripts/components/burnable.lua#L291-L299) [设施处理](../../../raw/current/scripts/prefabs/compostingbin.lua#L113-L128) [动作标签](../../../raw/current/scripts/components/compostingbin.lua#L1-L11) [默认烧尽](../../../raw/current/scripts/standardcomponents.lua#L52-L70) |
| 正常保存与读档 | `compostingbin` 保存绿／棕数量与当前总时长，`timer` 保存剩余时间。`pickable` 按其字段恢复 `canbepicked` 和 `caninteractwith`，桶的 `OnLoad` 再恢复待采数量并重绘原料和成品图层，存在 `composting` timer 时接回工作动画与音效 | [材料存档](../../../raw/current/scripts/components/compostingbin.lua#L170-L184) [计时存档](../../../raw/current/scripts/components/timer.lua#L122-L140) [采收可用状态](../../../raw/current/scripts/components/pickable.lua#L295-L304) [采收状态恢复](../../../raw/current/scripts/components/pickable.lua#L327-L349) [加载顺序](../../../raw/current/scripts/entityscript.lua#L2000-L2020) [宿主存档](../../../raw/current/scripts/prefabs/compostingbin.lua#L313-L347) |
| 正着火时保存 | 记为焦态并额外保存待抛成品数量。加载先抛这批成品，再执行默认焦态与设施清理，成品数清零后不会二次抛出 | [数量及焦态分支](../../../raw/current/scripts/prefabs/compostingbin.lua#L313-L335) [清零](../../../raw/current/scripts/prefabs/compostingbin.lua#L49-L55) |

## 常见陷阱与限制

- **投料候选和受理分层。** 满桶仍可能显示候选。`accepts_items` 管的是目标标签，直接调用 `AddCompostable` 只受宿主 `calcmaterialvalue` 约束。模组若增加特殊禁开或烧毁状态，应沿入口明确处理判料、计时与产物，不只修改标签。[标签开关](../../../raw/current/scripts/components/compostingbin.lua#L1-L11) [材料执行](../../../raw/current/scripts/components/compostingbin.lua#L132-L164) [宿主上限](../../../raw/current/scripts/prefabs/compostingbin.lua#L191-L213)

## 验证记录

- 源码审阅（2026-11-21，Steam build `26474873`）覆盖建造、投料动作与料色判定、计时、采收与溢出、火烧锤拆、跨档恢复和放置预览。
- 未实测游戏、多人动作展示、物理落点、具体动画时序与旧档迁移。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-food-storage-index|厨房与储藏设施]]。
