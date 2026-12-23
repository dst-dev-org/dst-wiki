---
title: "malbatrossspawner：邪天翁刷新调度"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "森林世界的邪天翁生成器登记鱼群，等世界设置计时到期、玩家靠近候选鱼群后调度邪天翁出场。"
aliases: [邪天翁刷新, 邪天翁生成器, Malbatross生成器, malbatrossspawner]
tags: [component, lifecycle, callback]
dst_build: "steam-buildid:27519578"
sources: ["components/malbatrossspawner.lua", "prefabs/forest.lua", "prefabs/malbatross.lua", "consolecommands.lua", "tuning.lua", "prefabs/oceanfish.lua", "components/oceanfishingrod.lua", "components/oceantrawler.lua", "util.lua", "languages/chinese_s.po", "stategraphs/SGmalbatross.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# malbatrossspawner：邪天翁刷新调度

## 快速判断

- 职责与适用：`forest` 世界的主模拟组件，监听 `ms_registerfishshoal` 等事件收集鱼群，通过 [[reference/components/worldsettingstimer]] 计时并在候选鱼群附近调度邪天翁（`malbatross`）出场。[主模拟断言](../../../raw/current/scripts/components/malbatrossspawner.lua#L7) [世界挂载](../../../raw/current/scripts/prefabs/forest.lua#L680) [简中译名](../../../raw/current/scripts/languages/chinese_s.po#L347735-L347737)
- 优先使用：要调整 Malbatross 出现节奏 → 改 `MALBATROSS_SPAWNDELAY_*` 调谐值；要立即拉 Boss → 控制台 `c_summonmalbatross()`（[实现](../../../raw/current/scripts/consolecommands.lua#L1048-L1053)）或组件 `Summon(player)`。
- 重要副作用：全服同时只有一只活体（`_activemalbatross`）；Boss 被杀或移除（`malbatrosskilled`／`malbatrossremoved`）后重新开计时（[事件](../../../raw/current/scripts/components/malbatrossspawner.lua#L289-L290)）。
- 修改边界：组件不存计时值本体（由 worldsettingstimer 持久化）；洗牌后的鱼群顺序不存档（源内 FIXME 注明，存读档可改变选中鱼群，[FIXME](../../../raw/current/scripts/components/malbatrossspawner.lua#L189-L193)）。

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `OnUpdate(dt)` | 组件更新 | 计时未到则停更新；否则按洗牌序列抽 `ceil(#鱼群 × 0.5)` 个测试，鱼群 `MALBATROSS_NOTICEPLAYER_DISTSQ`（20²）内有玩家即 `SummonMalbatross` 并停表（[更新](../../../raw/current/scripts/components/malbatrossspawner.lua#L133-L155)）。 |
| `Summon(target)` | debug／控制台入口 | 有鱼群时重建洗牌序列、把计时设为 5s 并启动更新；传实体时按距离排序（明确注明非正常玩法路径）（[Summon](../../../raw/current/scripts/components/malbatrossspawner.lua#L255-L278)）。 |
| `Relocate(target_malbatross)` | 传入邪天翁实体或 `nil` | 本体在实体休眠计时 `sleeping_relocate` 到期或 `depart` 退场动画结束时启动换区。它清除交战标志和收鱼计数，恢复到扣罚后的最大生命，再把自身传给世界组件。若仍有已登记的鱼群，组件重洗候选并将计时设为 0。传入本体时，若进食鱼群仍在候选中，就把该群移到末尾，再移除本体，由移除通知接续生成调度。[[reference/prefabs/malbatross#飞离与换区|飞离与换区]] [休眠计时](../../../raw/current/scripts/prefabs/malbatross.lua#L209-L226) [退场动画](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L233-L235) [本体重置与委托](../../../raw/current/scripts/prefabs/malbatross.lua#L70-L79) [世界换区](../../../raw/current/scripts/components/malbatrossspawner.lua#L157-L184) [移除通知](../../../raw/current/scripts/prefabs/malbatross.lua#L163-L165) [生成接续](../../../raw/current/scripts/components/malbatrossspawner.lua#L102-L106) |
| `OnSave/OnLoad/LoadPostPass` | 存读钩子 | 存 `_firstspawn`、`_timerfinished`、活体 GUID；读回后恢复计时完成态或倒计时（[存读](../../../raw/current/scripts/components/malbatrossspawner.lua#L194-L225)）。 |
| `GetDebugString()` | debug 文本 | 输出倒计时、洗牌鱼群数（[debug](../../../raw/current/scripts/components/malbatrossspawner.lua#L231-L253)）。 |

生成链：鱼群注册（`ms_registerfishshoal`）→ `TryBeginningMalbatrossSpawns` 无计时且未 pending 时开表：首次 0s，之后 `SPAWNDELAY_BASE(10 天) ± SPAWNDELAY_RANDOM(5 天)`（[开表](../../../raw/current/scripts/components/malbatrossspawner.lua#L65-L77)、[调谐](../../../raw/current/scripts/tuning.lua#L6079-L6082)）；`OnMalbatrossTimerDone` 置 pending 并启动更新（[计时回调](../../../raw/current/scripts/components/malbatrossspawner.lua#L122-L125)）。`SummonMalbatross` 复用现存实体或 `SpawnPrefab("malbatross")`，在鱼群外 10 单位可游泳偏移处落地，`RememberLocation("home")`＋`entitytracker` 记录进食鱼群，进入 `arrive` 状态（[召唤](../../../raw/current/scripts/components/malbatrossspawner.lua#L39-L63)）。

## 典型接入

### 通过上钩或网捕调整候选鱼群

- 前提与选择：海钓竿首次把有效鱼群宿主的鱼卷成完全上钩时，鱼发 `ms_shoalfishhooked_redux` 并附钓鱼者。醒时拖网实捕则用实际鱼的有效原版鱼群宿主发旧事件 `ms_shoalfishhooked`。唤醒补算掷中且加鱼后未逃鱼时，旧事件使用网旁第一个带 `oceanshoalspawner` 标签的实体。刷新器收到非空鱼群、无活体记录且无活动计时或剩余严格小于 10 秒时，以默认 30% 基率掷签，掷中便把该群设为唯一候选。活体对收鱼动作的反应见 [[reference/prefabs/malbatross#遭遇与仇恨|遭遇与仇恨]]。[钓竿](../../../raw/current/scripts/components/oceanfishingrod.lua#L230-L235) [鱼回调](../../../raw/current/scripts/prefabs/oceanfish.lua#L151-L163) [拖网实捕](../../../raw/current/scripts/components/oceantrawler.lua#L389-L419) [休眠补算](../../../raw/current/scripts/components/oceantrawler.lua#L333-L350) [补算调用](../../../raw/current/scripts/components/oceantrawler.lua#L369-L380) [事件门禁](../../../raw/current/scripts/components/malbatrossspawner.lua#L108-L120) [基率](../../../raw/current/scripts/tuning.lua#L5088)
- 生效与撤销：命运掷中后仍走同一条"计时到 0→玩家靠近→生成"链路；Boss 生成即占用唯一名额。

```lua
-- 服务端控制台/调试：在离玩家最近的鱼群立即进入生成流程
TheWorld.components.malbatrossspawner:Summon(ThePlayer)
```

- 调整与验证：玩家靠近判定为 20 单位，候选按比例取上整，默认至多测 `ceil(候选数 × 0.5)` 个。首次之后的常规计时为 10±5 天，即约 5–15 天，计时后还要等玩家接近候选。[检查](../../../raw/current/scripts/components/malbatrossspawner.lua#L133-L155) [距离](../../../raw/current/scripts/tuning.lua#L5086) [调谐](../../../raw/current/scripts/tuning.lua#L6079-L6082) [开表](../../../raw/current/scripts/components/malbatrossspawner.lua#L65-L77) [波动公式](../../../raw/current/scripts/util.lua#L547-L549)

## 常见陷阱与限制

- **无鱼群则永不生成**：`_fishshoals` 为空时不开表、`Summon` 直接返回；鱼群全部移除同样停摆（[前置检查](../../../raw/current/scripts/components/malbatrossspawner.lua#L65-L66)）。
- **必须是主分片世界组件**：构造断言 mastersim，客户端与从分片不存在该组件；`c_summonmalbatross` 在其上调 `Summon`（[控制台](../../../raw/current/scripts/consolecommands.lua#L1052)）。
- **读档改变"哪群出 Boss"**：洗牌序列不持久化，存读档后随机重排（[FIXME](../../../raw/current/scripts/components/malbatrossspawner.lua#L189-L193)）；`_firstspawn` 保证首次必出。
- **等待期的鱼群增减**：pending 期间鱼群数量变化会整体重洗（[重洗](../../../raw/current/scripts/components/malbatrossspawner.lua#L83-L90)），不保证先测某群。

## 验证记录

- 源码审阅：2026-10-28，Steam buildid 26230496。通读生成器的鱼群登记、计时与候选选择、出场、换区、存读档和调试逻辑，核对森林世界挂载、本体 `Relocate` 调用、`c_summonmalbatross` 入口及相关调谐值。2026-11-23 在 Steam buildid 26474873 核对 `STRINGS.NAMES.MALBATROSS` 的简中译名。未覆盖：malbatross prefab 的 arrive 行为、LuckFormulas.MalbatrossSpawn 公式细节。
- 结构检查：`validate_page.py` 与 `validate_source_links.py --strict` 通过；lua 示例通过 parser_probe 语法检查。
- 游戏运行：未运行。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-05）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
