---
title: "猪屋（pighouse）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "猪屋管理单个猪人住户。按首住户、世界设置重生、昼暮放出和开关灯的触发链诊断出门、归巢及住户变异。"
aliases: ["pighouse", "pighouse_placer", "猪屋", "猪屋刷猪", "猪人回家", "猪屋开灯", "pighouse_advent", "巨型姜饼猪屋", "pighouse_cabin", "pighouse_gothic", "pighouse_hallowed", "pighouse_logcabin", "茅草村舍", "废弃庄园", "闹鬼陋屋", "乡村小屋"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/pighouse.lua", "languages/chinese_s.po", "prefabutil.lua", "recipes.lua", "tuning.lua", "components/spawner.lua", "worldsettingsutil.lua", "components/worldsettingstimer.lua", "worldsettings_overrides.lua", "prefabs/pigman.lua", "brains/pigbrain.lua", "brains/frankenpigbrain.lua", "stategraphs/SGpig.lua", "actions.lua", "components/workable.lua", "components/lootdropper.lua", "standardcomponents.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 猪屋（pighouse）

## 快速判断

- 职责与适用：一座猪屋由 `spawner` 管理一个猪人。查不到新猪人时，先区分首住户未生成、猪人仍在屋内，以及失去住户后尚在等待重生。世界设置控制重生计时，首次初始化可以直接收一个住户入屋。[初始化](../../../raw/current/scripts/prefabs/pighouse.lua#L356-L367)、[重生接线](../../../raw/current/scripts/prefabs/pighouse.lua#L470-L484)
- 优先使用：查首住户、重生或窗灯，依次检查猪人是否已经归屋、世界重生配置与开门事件。[依据](../../../raw/current/scripts/prefabs/pighouse.lua#L356-L367)
- 重要副作用：普通猪屋在洞穴白昼开始后按亮度尝试开门，住进科学怪猪后改用洞穴黄昏事件。靠近一间有住户的普通猪屋会熄灭其窗灯，远离或住户归巢时有各自的点灯检查。[昼暮开门](../../../raw/current/scripts/prefabs/pighouse.lua#L217-L253)、[归巢与距离](../../../raw/current/scripts/prefabs/pighouse.lua#L94-L159)、[变异模式](../../../raw/current/scripts/prefabs/pighouse.lua#L324-L354)
- 修改边界：窗和覆雪外观由非专用端创建，门灯、住户和存读档由服务端处理。[入口](../../../raw/current/scripts/prefabs/pighouse.lua#L420-L484)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `pighouse` 猪屋 | `fn` 创建建筑物理、网络实体和灯光。窗与覆雪视觉在非专用端创建，建筑在 `SetPristine` 后分出服务端的生成、燃烧、拆除和存读档 | 炼金引擎级 `SCIENCE_TWO` 配方为木板 4、石砖 3、猪皮 4。[注册和配置](../../../raw/current/scripts/prefabs/pighouse.lua#L420-L513)、[配方](../../../raw/current/scripts/recipes.lua#L582)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L349710-L349712) |
| `pighouse_placer` | 同文件经 `MakePlacer` 返回摆放预览 | 预览使用 `pig_house` 的 `idle`，共用结构配方；独立的预览工厂只安装摆放组件。[工厂返回](../../../raw/current/scripts/prefabs/pighouse.lua#L512-L513)、[预览 helper](../../../raw/current/scripts/prefabutil.lua#L1-L64) |

## 住户、开门与光照

1. **首次创建与重生。** 构造把 `pigman` 配给 `spawner` 并取消其初建计时。无住户、无等待定时且有子体名时，`oninit` 直接生成、认领并收进屋内。失去或解除归属的住户会安排重生计时，默认 4 个游戏日。世界中的猪人设置调整重生时长或停走计时。到期直接进入组件的 `ReleaseChild`，可以生成新住户并当场放出，该路径不经过猪屋的昼宵与亮度检查。[构造](../../../raw/current/scripts/prefabs/pighouse.lua#L470-L484)、[初始化](../../../raw/current/scripts/prefabs/pighouse.lua#L356-L367)、[失去住户](../../../raw/current/scripts/components/spawner.lua#L186-L209)、[到期与关停](../../../raw/current/scripts/worldsettingsutil.lua#L156-L209)、[组件放出](../../../raw/current/scripts/components/spawner.lua#L230-L292)、[定时器暂停](../../../raw/current/scripts/components/worldsettingstimer.lua#L62-L100)、[默认值](../../../raw/current/scripts/tuning.lua#L6060-L6063)、[猪人世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L2018-L2033)
2. **普通出门。** 启动后的相位检查遇到洞穴白昼或房屋着火，直接放出屋内住户，余下情况刷新邻近检测再检查窗灯。运行中的 `startcaveday` 为有住户且未烧毁的屋排队，等 1 至不足 3 秒检查光照是否大于 0.8。达到阈值则熄灯，再等 1 至不足 3 秒开门。过暗时在洞穴白昼内继续检查，已经排好的最终开门回调只再检查烧焦标签。[初次相位检查](../../../raw/current/scripts/prefabs/pighouse.lua#L298-L322)、[白昼门任务](../../../raw/current/scripts/prefabs/pighouse.lua#L217-L242)
3. **科学怪猪。** 猪人变异后按所在房屋或 `homeseeker` 的归属切换房屋模式。切换熄灯、移除 `playerprox`，把相位监听换成 `startcavedusk`，有住户且未烧毁时延迟 2 至不足 6 秒放出。若初始化时已是该模式，洞穴非白昼或房屋着火也可直接放出。失去住户后的回调恢复普通监听与邻近检测。[确定归属](../../../raw/current/scripts/prefabs/pigman.lua#L601-L622)、[变异分发](../../../raw/current/scripts/prefabs/pigman.lua#L679-L690)、[事件和初始相位](../../../raw/current/scripts/prefabs/pighouse.lua#L245-L253)、[房屋切换](../../../raw/current/scripts/prefabs/pighouse.lua#L298-L354)
4. **归巢与灯。** 普通猪人的归巢分支先要求世界非白昼（`not TheWorld.state.isday`），再判洞穴非白昼或猪人当前不在光里（`not inst:IsInLight()`）。它在没有领队、没有战斗目标而且家仍有效、未燃烧、未烧焦时才发出回家动作。科学怪猪的对应分支要求世界白昼，有有效的家且没有战斗目标。猪人 SG 执行 `GOHOME` 后由 `spawner` 接收所管且尚不在屋内的住户，将其移出场景并以房屋为父实体。普通屋在归巢后排一次约 1 秒的灯光检查，近距回调熄灯，远距回调按入居状态点灯，阈值分别为 10 和 13。未烧焦时住户出门会回满血，触发 `onvacatehome` 并关闭窗灯。[普通归巢](../../../raw/current/scripts/brains/pigbrain.lua#L125-L142)、[世界白昼与洞穴／光照门禁](../../../raw/current/scripts/brains/pigbrain.lua#L366-L375)、[科学怪猪归巢](../../../raw/current/scripts/brains/frankenpigbrain.lua#L17-L54)、[SG 动作](../../../raw/current/scripts/stategraphs/SGpig.lua#L1-L12)、[SG 执行](../../../raw/current/scripts/stategraphs/SGpig.lua#L638-L649)、[动作分派](../../../raw/current/scripts/actions.lua#L2957-L2967)、[接收入屋](../../../raw/current/scripts/components/spawner.lua#L295-L320)、[窗灯和出门](../../../raw/current/scripts/prefabs/pighouse.lua#L94-L178)、[距离配置](../../../raw/current/scripts/prefabs/pighouse.lua#L481-L484)

## 拆除、燃烧与存档

- 普通猪屋的锤击工作量为 4。最后一锤进入结算，熄灭火焰、清门任务、尝试放出住户、掉落返料和生成木质倒塌效果，然后移除建筑。普通状态按配方各材料的一半向上取整，返还木板、石砖和猪皮各 2，烧焦后再锤按配方四分之一向上取整。点燃时尝试放出屋内住户。烧尽由建筑燃烧 helper 停止灯光、把锤击工作量设为 1 并清理生成组件，有入居住户且屋已存在超过 5 秒时先尝试放出。房屋的烧尽监听清门任务和窗效果。[屋的锤拆](../../../raw/current/scripts/prefabs/pighouse.lua#L180-L215)、[点燃和烧尽](../../../raw/current/scripts/prefabs/pighouse.lua#L261-L295)、[锤击顺序](../../../raw/current/scripts/components/workable.lua#L148-L164)、[返料](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[掉落结算](../../../raw/current/scripts/components/lootdropper.lua#L242-L254)、[返料系数](../../../raw/current/scripts/tuning.lua#L155-L156)、[烧尽 helper](../../../raw/current/scripts/standardcomponents.lua#L52-L109)、[停灯](../../../raw/current/scripts/standardcomponents.lua#L124-L128)
- 保存时燃烧中也记为烧焦，载入烧焦记录执行烧尽逻辑。房屋保存屋内住户的实体记录，屋外住户保存引用 GUID 并在载入后回连。旧档的重生延迟通过房屋的 `OnPreLoad` 迁移到世界设置定时器。[房屋存读档](../../../raw/current/scripts/prefabs/pighouse.lua#L261-L295)、[住户存储](../../../raw/current/scripts/components/spawner.lua#L152-L183)、[屋外引用](../../../raw/current/scripts/components/spawner.lua#L212-L224)、[迁移](../../../raw/current/scripts/worldsettingsutil.lua#L182-L190)

## 关联机制导航

| 对象 | 本设施如何使用 | 入口与证据 |
|---|---|---|
| `spawner`、`homeseeker`、`worldsettingstimer` | 住户被认领时记录家与位置。房屋负责昼暮门禁，组件负责放出、进屋和重生。猪屋放出位置允许船平台，可用位置搜索失败时有随机偏移兜底 | [[reference/components/spawner]]、[[reference/components/homeseeker]]、[[reference/components/worldsettingstimer]]、[[reference/prefabs/rabbithouse]]。[认领、位置搜索](../../../raw/current/scripts/components/spawner.lua#L230-L292)、[猪屋配置](../../../raw/current/scripts/prefabs/pighouse.lua#L470-L484) |
| `pigman` | 猪屋把 `pigman` 配为住户 | 住户的招募、警戒与变身见 [[reference/prefabs/pigman|猪人与猪人守卫]]。[住户配置](../../../raw/current/scripts/prefabs/pighouse.lua#L472-L479) |
| `playerprox`、网络灯与本地窗 | 服务端决定灯的开关，非专用端以 `lit` 和灯状态更新窗及覆雪视觉 | [[reference/components/playerprox]]。[光照及窗状态](../../../raw/current/scripts/prefabs/pighouse.lua#L22-L89)、[端分界](../../../raw/current/scripts/prefabs/pighouse.lua#L420-L462) |
| 拆除、燃烧、倒塌和作祟 | 使用 `workable`、`lootdropper`、建筑燃烧和传播 helper；`MakeHauntableWork` 只注册返回 false 的 `_hauntempty`，作祟不推进工作；锤拆生成木质 `collapse_big` | [[reference/components/workable]]、[[reference/components/lootdropper]]、[[reference/components/burnable]]、[[reference/components/propagator]]、[[reference/components/hauntable]]、[[reference/prefabs/collapse_big]]。[挂载](../../../raw/current/scripts/prefabs/pighouse.lua#L465-L510)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |
| 猪屋皮肤 | 巨型姜饼猪屋 `pighouse_advent`、茅草村舍 `pighouse_cabin`、废弃庄园 `pighouse_gothic`、闹鬼陋屋 `pighouse_hallowed`、乡村小屋 `pighouse_logcabin` 经皮肤工厂注册。主模拟或预览的房屋换肤后，窗与覆雪分别在自身存在时换肤。清除时还原为 `pig_house` | [皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L9592-L9644)、[基础设施映射](../../../raw/current/scripts/prefabskins.lua#L1478-L1485)、[本体条件](../../../raw/current/scripts/prefabskin.lua#L106-L111)、[窗饰换皮](../../../raw/current/scripts/prefabskin.lua#L2105-L2122)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L407845-L407867) |
| 猪火炬 | 独立的猪人守卫设施，可用于查守卫生成与火焰表现 | [[reference/prefabs/pigtorch]]。 |

## 验证记录

- 整页基线 26474873。Steam build 27075228 定向核对猪屋五项皮肤、译名与窗饰换肤条件。
- 核验主体、预览、配方和简中名，追踪普通与变异住户的门禁、归巢、重生、拆除及存读档。皮肤核验至注册和归属。
- 未覆盖猪人全行为、皮肤逐款表现、船边出门和旧档迁移的游戏运行。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)更新来源行号与显示位置；另按 standardcomponents 空回调复核修正作祟表述（见上）；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-settlements-index|聚落与巢穴设施]]。
