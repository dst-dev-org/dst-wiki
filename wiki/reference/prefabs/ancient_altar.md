---
title: "远古伪科学站与损坏形态"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "远古伪科学站完好态供远古四级科技，损坏态供二级。铥矿或铥矿碎片补足损坏态工作量后原位换成完好态，锤击可降级或拆毁并触发随机生成。遗迹重置按原生成点的所属记录补回缺失设施。"
aliases: ["ancient_altar", "ancient_altar_broken", "ancient_altar_spawner", "ancient_altar_broken_spawner", "ancient_altar_ruinsrespawner_inst", "ancient_altar_broken_ruinsrespawner_inst", "远古伪科学站", "损坏的远古伪科学站", "远古祭坛", "修复远古伪科学站", "铥矿修祭坛", "敲远古祭坛", "遗迹重置伪科学站"]
tags: [prefab, building, recipe, loot, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/altar_prototyper.lua", "prefabs/ruinsrespawner.lua", "prefabs/atrium_gate.lua", "prefabs/thulecite.lua", "prefabs/thulecite_pieces.lua", "components/objectspawner.lua", "components/retrofitcavemap_anr.lua", "components/repairable.lua", "components/repairer.lua", "components/workable.lua", "components/prototyper.lua", "components/builder.lua", "components/lootdropper.lua", "entityscript.lua", "actions.lua", "componentactions.lua", "componentutil.lua", "standardcomponents.lua", "constants.lua", "tuning.lua", "recipes.lua", "map/static_layouts/altar.lua", "map/static_layouts/brokenaltar.lua", "map/static_layouts/rooms/room_armoury/one.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 远古伪科学站与损坏形态

## 快速判断

- 职责与适用：`ancient_altar` 与 `ancient_altar_broken` 是遗迹中的两级工作站。前者提供 `ANCIENT=4`，后者提供 `ANCIENT=2`。两者普通显示名都取「远古伪科学站」，损坏注册的独立简中键为「损坏的远古伪科学站」。[两形态构造](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L339-L359) · [损坏构造](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L443-L472) · [科技](../../../raw/current/scripts/tuning.lua#L1290-L1296)
- 优先使用：查铥矿与碎片需求看[损坏形态](#损坏形态)，查末锤后的随机生成及遗迹重置看[随机事件与遗迹重置](#随机事件与遗迹重置)。[修复换体](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L406-L420)
- 重要副作用：完整态被敲到工作量耗尽会降为 9／10 的损坏态。损坏态每次工作都会抽随机事件，最后一锤还会单独结算掉落并再抽一次。[降级](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L327-L336) · [损坏态回调](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L423-L441) · [工作顺序](../../../raw/current/scripts/components/workable.lua#L130-L166)
- 修改边界：换体、科技、耗料及产物由主模拟决定。客户端接收灯光字段并走渐变。远古宝箱是同区域的独立容器，参见 [[reference/prefabs/sacred_chest|远古宝箱]]。[共同工厂](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L240-L272)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `ancient_altar` | `complete_fn` → `common_fn("idle_full")`。创建网络、石质障碍、缩略图、声音、灯与 `crafting_table` 动画。主模拟挂检查、原型科技、工作量与作祟／残留辅助。 | 完整态锤击耗尽即降级，挂高阶科技和完整态反馈。[共同工厂](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L214-L274) · [完整工厂](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L339-L359) |
| `ancient_altar_broken` | `broken_fn` → `common_fn("idle_broken")`。主模拟增铥材修复及共享掉落，挂低阶科技和破损态反馈。 | 工厂默认工作量 1／10。两种注册均先设置 `SetPrefabNameOverride("ancient_altar")`，普通基础显示优先采用覆盖键。[破损工厂](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L443-L472) · [名称覆盖](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L240-L251) · [取名](../../../raw/current/scripts/entityscript.lua#L687-L695) · [简中键](../../../raw/current/scripts/languages/chinese_s.po#L341390-L341397) |
| `ancient_altar_ruinsrespawner_inst`、`ancient_altar_broken_ruinsrespawner_inst` | 两个 `RuinsRespawner.Inst` 创建无网络的重生记录实体。 | 各自保有站点原始生成形态，监听换体和遗迹重置。[共同返回](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L498-L506) · [重生工厂](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L52-L85) |
| `ancient_altar_spawner`、`ancient_altar_broken_spawner` | 两个 `RuinsRespawner.WorldGen` 作为布局入口，实例内改存档 Prefab 名为对应 `_ruinsrespawner_inst` 并零延时尝试生成。 | 完整／损坏布局分别指向两个入口，盔甲房也可用损坏入口。[地图工厂](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L84-L103) · [完整布局](../../../raw/current/scripts/map/static_layouts/altar.lua#L130-L136) · [损坏布局](../../../raw/current/scripts/map/static_layouts/brokenaltar.lua#L89-L95) · [盔甲房](../../../raw/current/scripts/map/static_layouts/rooms/room_armoury/one.lua#L114-L120) |

## 科技与两形态

### 完好形态

- 玩家启用制作时，`builder` 可采用合格的指定站点，否则在研究距离内搜寻并采用列表首个合格原型机的科技树。树来自当下所选设施。远古二级例有铥矿、铥矿徽章，四级例有多用斧镐、铥矿棒等。所列普通远古配方带 `nounlock=true`，制作不会加入永久配方，角色例外与配方附加门禁仍按各配方判断。[选台](../../../raw/current/scripts/components/builder.lua#L235-L274) · [原型机选中结果](../../../raw/current/scripts/components/builder.lua#L301-L305) · [配方示例](../../../raw/current/scripts/recipes.lua#L796-L813) · [成功制作后的学习分支](../../../raw/current/scripts/components/builder.lua#L1053-L1074)
- 完整站挂 `ANCIENTALTAR_HIGH`，初始工作量 1／1。锤击结束时原位生成 `ancient_altar_broken`，写入工作量 9，发送落雷事件并生成倒塌特效，抽一次随机事件，将新体通过 `onprefabswaped` 交给原监听者，然后删除旧体。[完整配置](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L348-L357) · [工作量常量](../../../raw/current/scripts/tuning.lua#L3242-L3243) · [完整态末锤](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L327-L336)

### 损坏形态

- 原始损坏态 1／10，完整站敲下来的损坏态 9／10。右键候选匹配 `work_thulecite` 与目标的材质和可修标签。主模拟再检查材料与剩余修复空间，用 `SetWorkLeft` 补到上限，每次成功只消费一件，然后通知修复回调。未达上限时播受击动画与修补声，补足时原地换成完好态并通知重生记录接管，旧体移除。[右键候选](../../../raw/current/scripts/componentactions.lua#L1688-L1707) · [铥材标识](../../../raw/current/scripts/constants.lua#L1944) · [REPAIR](../../../raw/current/scripts/actions.lua#L984-L999) · [工作量修复](../../../raw/current/scripts/components/repairable.lua#L117-L123) · [扣料与回调](../../../raw/current/scripts/components/repairable.lua#L148-L182) · [上限](../../../raw/current/scripts/components/workable.lua#L83-L93) · [换体](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L406-L420)
- 整块铥矿每件加 1.5，铥矿碎片每件加 0.25。未进一步敲损的原始损坏站需 6 块整铥或 36 片，刚敲降级的 9／10 站需 1 块整铥或 4 片，可以混用到补足为止。损坏态启用 `workable.savestate`，存读档保留当前工作量和上限。[整铥](../../../raw/current/scripts/prefabs/thulecite.lua#L30-L33) · [碎片](../../../raw/current/scripts/prefabs/thulecite_pieces.lua#L43-L45) · [修复常量](../../../raw/current/scripts/tuning.lua#L2121-L2125) · [损坏态工作量](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L465-L470) · [工作量存读档](../../../raw/current/scripts/components/workable.lua#L106-L120)
- 损坏站挂 `ANCIENTALTAR_LOW`。工作回调先播受击并抽一次，工作量耗尽再走销毁回调，按共享表必掉 2 铥矿，另对噩梦燃料、`trinket_6`、石头分别以 50% 基础概率抽取，实际概率可受最后工作者的运气影响。随后再抽一次随机事件并移除旧体。[主模拟工作和完成顺序](../../../raw/current/scripts/components/workable.lua#L145-L166) · [损坏态回调](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L423-L441) · [共享表](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L53-L59) · [逐条投掷](../../../raw/current/scripts/components/lootdropper.lua#L213-L224) · [最后工作者与运气](../../../raw/current/scripts/components/lootdropper.lua#L163-L184)

## 随机事件与遗迹重置

- 每次 `DoRandomThing` 按本厂权重表挑一类，分别按其数量尝试落点。例如选中杂物时至多尝试四次，每次须找到符合要求且不近洞口的可走偏移，`PickRandomTrinket()` 也须返回实体名才排程。延时任务挂在触发者身上，生成时会在所选点发落雷、生成倒塌特效并生成实体，有 `combat` 的产物会尝试把触发者设为目标。掉落概率表与这条随机生成独立。[权重与次数](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L62-L108) · [偏移与排程](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L147-L212) · [[reference/prefabs/trinkets|随机杂物]]
- 重生记录保存所属实体的 GUID，在后置读档恢复。完好换损坏、损坏换完好都先发 `onprefabswaped` 交接新体，移除旧体时才撤出原登记。中庭大门爆炸发 `resetruins` 后，记录实体随机延迟最多 0.75 秒尝试补站。只有已标记重置且所属表为空才处理，先对站点半径 1 内非 `INLIMBO` 的可工作实体尝试清理（捕虫网工作除外），再按布局原始形态生成。活着的变形站仍被持有，重置保留它。已保存的待重置标记也可在读取恢复所属表后尝试一次。[中庭触发](../../../raw/current/scripts/prefabs/atrium_gate.lua#L397-L420) · [交接与重置](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L1-L77) · [归属存读](../../../raw/current/scripts/components/objectspawner.lua#L7-L40) · [组件先后置读档](../../../raw/current/scripts/entityscript.lua#L1972-L1984)
- 旧地图补丁会为两形态补生成记录，并对缺站的遗迹祭坛节点补损坏态重生点。重生回调仅在记录实体未休眠时播放站体再现与石质倒塌效果。[旧图补丁](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L397-L414) · [两形态重生表现](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L475-L495)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `组件：prototyper`、原型选择 | 记录各玩家选用状态。服务端执行激活反馈，1.5 秒后结算提示声，损坏态还生成 `sanity_lower`。 | 两形态各自配置科技；首个使用者启用，最后停用者关停。 | [[reference/components/prototyper|原型机组件]] · [多玩家计数](../../../raw/current/scripts/components/prototyper.lua#L36-L64) · [完整制作反馈](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L298-L324) · [损坏制作反馈](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L381-L404) |
| `组件：workable、repairable、lootdropper` | 锤击、修补、掉落。修补料的标签由 `repairer` 按材质和值生成。 | 工作量两形态均有；修补与共享掉落限损坏形态。 | [[reference/components/workable|工作量]] · [[reference/components/repairable|修理目标]] · [[reference/prefabs/thulecite|整铥与碎片]] · [物品标签](../../../raw/current/scripts/components/repairer.lua#L8-L24) · [动作](../../../raw/current/scripts/actions.lua#L1781-L1791) |
| `组件：inspectable、stalkerinspectable、hauntable、roseinspectable` | 两形态共有的检查、暗影拆解名、作祟及残留目标。共用作祟 helper 的工作回调在此版本返回 false。残留 helper 强制触发冷却，满足薇诺娜技能及运气抽取时可升级为纯粹恐惧，默认噩梦燃料。 | 主模拟，损坏态对编织暗影命名另设覆盖。 | [挂载](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L264-L272) · [暗影检查名](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L450-L454) · [作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) · [残留结算](../../../raw/current/scripts/componentutil.lua#L616-L645) |
| `网络与资源：lightdirty、crafting_table、collapse_small、collapse_big` | 附带的灯字段同步给客户端，亮灭动画按 15／30 帧渐变。完成修复、锤击和未休眠重生各发相应效果。 | 灯和声音是表现反馈，科技取主模拟组件树。 | [灯光更新](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L111-L145) · [共同构造](../../../raw/current/scripts/prefabs/altar_prototyper.lua#L214-L259) · [[reference/prefabs/collapse_big|倒塌特效]] |
| `组件：objectspawner` | 重生记录存归属，换体时接管。 | 两类重生记录主端使用。 | [[reference/components/objectspawner|重生登记组件]] · [挂载](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L59-L77) |

## 验证记录

- 源码审阅：2026-11-21，Steam build `26474873`。核对两态、四个生成注册、原型机选择、铥材修复、工作与掉落、重置和存读档消费者。组件导航有历史版本入口，当期断言按列出的同版锚点。
- 未覆盖：全部旧图布局、跨房转移、逐距离地形的随机生成结果与美术资源。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-ruins-index|远古科技与遗迹设施]]。
