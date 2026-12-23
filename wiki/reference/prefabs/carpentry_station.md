---
title: "锯马（carpentry_station）"
created: 2026-11-21
updated: 2026-12-20
type: prefab
summary: "锯马默认提供木工二级，装月光玻璃锯片后升为三级。木石家具和批量木板、切石使用相应等级的原型科技。"
aliases: ["carpentry_station", "carpentry_station_placer", "锯马", "木工台", "锯马科技", "锯马图纸", "锯马装卸锯片", "批量制作木板和切石"]
tags: [prefab, building, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/carpentry_station.lua", "prefabs/carpentry_blades.lua", "prefabs/ruinsrelic.lua", "prefabs/hermitcrab.lua", "brains/hermitcrabbrain.lua", "simutil.lua", "stategraphs/SGhermitcrab.lua", "stategraphs/SGwilson.lua", "components/prototyper.lua", "components/inventoryitemholder.lua", "components/builder.lua", "components/lootdropper.lua", "componentactions.lua", "actions.lua", "recipe.lua", "recipes.lua", "recipes_filter.lua", "tuning.lua", "widgets/redux/craftingmenu_widget.lua", "widgets/widgetutil.lua", "standardcomponents.lua", "prefabutil.lua", "entityscript.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 锯马（carpentry_station）

## 快速判断

- **职责与适用。** 锯马是木工原型站。初始空槽提供 `CARPENTRY=2`，装月光玻璃锯片后改为 `CARPENTRY=3`，仍可接入二级配方，正常取刀后恢复二级。木制家具和摆件用二级，石制家具用三级。[空槽科技](../../../raw/current/scripts/prefabs/carpentry_station.lua#L181-L185) [科技树](../../../raw/current/scripts/tuning.lua#L1466-L1472) [木石配方](../../../raw/current/scripts/recipes.lua#L1033-L1046) [等级比较](../../../raw/current/scripts/widgets/widgetutil.lua#L16-L23)
- **优先使用。** 换刀从 `inventoryitemholder` 的放取回调入手。入槽的物品须带 `carpentry_blade` 标签，站体另查刀片的科技树和外观字段，受理后整棵换树。正常取出即恢复基础树。[装卸回调](../../../raw/current/scripts/prefabs/carpentry_station.lua#L114-L135) [槽设置](../../../raw/current/scripts/prefabs/carpentry_station.lua#L193-L196)
- **重要副作用。** 站点配方支持批量木板和切石，每次产出 5 个，均不写入人物的永久配方表。执行制作时，如果当前站正在播放 `use`，这两条配方会以 `BUSY_STATION` 拒绝。[配方条件](../../../raw/current/scripts/recipes.lua#L1048-L1049) [执行检查](../../../raw/current/scripts/components/builder.lua#L683-L688) [学习条件](../../../raw/current/scripts/components/builder.lua#L463-L472)
- **修改边界。** 组件、入槽、科技换树与拆除在主模拟。建站配方属 `TECH.LOST`，查图纸获取应从隐士对不舒适椅子的评论链入手。客户端工作站栏按当前站标签过滤，制作权限另走熟知配方、科技、材料和执行检查。[主模拟分界](../../../raw/current/scripts/prefabs/carpentry_station.lua#L155-L196) [建站配方](../../../raw/current/scripts/recipes.lua#L391-L391) [隐士分支](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1200-L1248) [菜单过滤](../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L190-L228) [菜单制作](../../../raw/current/scripts/components/builder.lua#L1041-L1089)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `carpentry_station` 锯马 | `fn` 创建联网建筑、图标与障碍物理，预置 `structure`、`carpentry_station`、`prototyper` 标签。主模拟挂原型站和单物品槽 | 建造用木板 ×4、燧石 ×4，`min_spacing=2.5`，部署智能半径 1.25。[构造](../../../raw/current/scripts/prefabs/carpentry_station.lua#L140-L168) [主模拟组装](../../../raw/current/scripts/prefabs/carpentry_station.lua#L170-L207) [建造配方](../../../raw/current/scripts/recipes.lua#L391-L391) [简中名称](../../../raw/current/scripts/languages/chinese_s.po#L343365-L343367) |
| `carpentry_station_placer` | 同厂 `MakePlacer`，复用站体 bank／build 和 `idle` | 本地、无网络的建造预览，随主体归属。[同厂返回](../../../raw/current/scripts/prefabs/carpentry_station.lua#L212-L213) [预览工厂](../../../raw/current/scripts/prefabutil.lua#L1-L18) |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 阶段与条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件 `prototyper` 与玩家 `builder` | 站体配置树和 `onturnon`、`onturnoff`、`onactivate`，玩家评估时复制当前站的树 | 首名使用者开站，最后一名离开关站。制作成功后启用站体回调的路径包括首做原型和 `nounlock` 菜单制作 | [[reference/components/prototyper]]、[[reference/components/builder]] [设施接线](../../../raw/current/scripts/prefabs/carpentry_station.lua#L51-L87) [使用者集合](../../../raw/current/scripts/components/prototyper.lua#L36-L65) [取当前树](../../../raw/current/scripts/components/builder.lua#L254-L274) [成功回调](../../../raw/current/scripts/components/builder.lua#L1053-L1088) |
| 组件 `inventoryitemholder` 与月光玻璃锯片 | 以标签收刀，真实道具作为站体子实体保存。刀片带树和动画 build | 主模拟，默认禁堆叠，普通存档恢复后通过同一接收回调重套 | [[reference/components/inventoryitemholder]]、[[reference/prefabs/carpentry-blade#注册与构造]] [配置](../../../raw/current/scripts/prefabs/carpentry_station.lua#L193-L196) [持有与回调](../../../raw/current/scripts/components/inventoryitemholder.lua#L139-L162) [保存还原](../../../raw/current/scripts/components/inventoryitemholder.lua#L214-L233) [刀片字段](../../../raw/current/scripts/prefabs/carpentry_blades.lua#L41-L59) |
| 组件 `workable`、`lootdropper`、`inspectable`、`hauntable` | 基础工作量 2，完成锤击后结算返料、取出仍在槽中的锯片、生成木质 `collapse_small` 并移除站体。检视可报 `BURNT`，作祟设置小值 | 主模拟 | [[reference/components/workable]]、[[reference/prefabs/collapse_big#注册与构造]] [构造](../../../raw/current/scripts/prefabs/carpentry_station.lua#L170-L191) [完成回调](../../../raw/current/scripts/prefabs/carpentry_station.lua#L18-L49) |
| 组件 `burnable`、`propagator` | 默认 20 秒的中型可燃建筑和小型热传播体，焚毁走通用建筑烧焦处理 | 主模拟，烧焦会移除原型站与刀片槽 | [[reference/components/burnable]] [辅助函数挂载](../../../raw/current/scripts/prefabs/carpentry_station.lua#L198-L200) [燃烧配置](../../../raw/current/scripts/standardcomponents.lua#L178-L187) [传播配置](../../../raw/current/scripts/standardcomponents.lua#L202-L215) [烧焦清理](../../../raw/current/scripts/standardcomponents.lua#L110-L129) |
| 菜单与表现资源 | `PROTOTYPER_DEFS` 的专属栏与站点图标和 `OPERATE` 文案。站体用同名 bank／build，含两个批量加工条目的独立图标 | 菜单读取当前站，敲击、建成、开关和加工触发站体动画及声音。加工刨屑 build 依据传入配方木工等级，装配外观另由刀片字段改变 | [站点数据](../../../raw/current/scripts/recipes.lua#L35-L35) [菜单开栏](../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L269-L285) [资源](../../../raw/current/scripts/prefabs/carpentry_station.lua#L3-L10) [动效](../../../raw/current/scripts/prefabs/carpentry_station.lua#L44-L94) |

## 图纸和木工配方

- **建站图纸。** 学会并实际建成仿制遗物椅（`ruinsrelic_chair`）后，新椅收到 `onbuilt`，并向世界发 `CHEVO_makechair`。隐士发图纸的分支要求椅子带 `uncomfortable_chair`、位于岛屿标记半径内，建造者尚未学会锯马，范围内也没有地上或他人持有的同款图纸。满足条件且未追踪待抛道具时，她会追踪自己已有的图纸，或新造一份放入自己库存并追踪。已有 `comment_data` 会保留，所以生成和排队可能先于此椅的评论。Brain 到达评论位置执行 `COMMENT`，状态图随后把图纸丢到场景中。进入抛物状态时若找到可见的存活玩家，就朝当时最近的一位抛出。学习图纸见[[reference/prefabs/blueprints|蓝图学习链]]。[建成事件](../../../raw/current/scripts/components/builder.lua#L817-L825) [椅子触发](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L53-L66) [椅子标签](../../../raw/current/scripts/prefabs/ruinsrelic.lua#L95-L101) [门禁与备件](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1200-L1256) [评论数据](../../../raw/current/scripts/prefabs/hermitcrab.lua#L1275-L1280) [Brain 评论入口](../../../raw/current/scripts/brains/hermitcrabbrain.lua#L720-L721) [评论动作](../../../raw/current/scripts/brains/hermitcrabbrain.lua#L312-L322) [状态图入队](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L316-L329) [抛物](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L2565-L2593) [最近玩家](../../../raw/current/scripts/entityscript.lua#L1457-L1460) [可见与存活判定](../../../raw/current/scripts/simutil.lua#L64-L84)
- **临近与专属栏。** 通用 `builder` 按更新选中的站复制科技，自动查找半径为 4，也可通过有效的交互选站覆盖。锯马启用 `CRAFTING_STATION` 栏，木工条目同时出现在过滤器列表和带 `station_tag="carpentry_station"` 的配方配置。这个标签由专属栏用来筛显示。家具和摆件能按常规原型流程学会。建造类家具走预制扣料／学习和实际落点确认。[更新与选站](../../../raw/current/scripts/components/builder.lua#L132-L134) [范围](../../../raw/current/scripts/tuning.lua#L344-L344) [取当前树](../../../raw/current/scripts/components/builder.lua#L235-L274) [专属条目](../../../raw/current/scripts/recipes_filter.lua#L871-L888) [配方标签](../../../raw/current/scripts/recipe.lua#L159-L159) [过滤方式](../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L190-L228) [菜单和落点](../../../raw/current/scripts/components/builder.lua#L1079-L1087) [预制](../../../raw/current/scripts/components/builder.lua#L1113-L1123) [预制学习](../../../raw/current/scripts/components/builder.lua#L1131-L1182)
- **批量加工。** 二级 `boards_bunch` 用原木 ×20 出木板 ×5。三级 `cutstone_bunch` 用石头 ×15 出切石 ×5。两条设 `nounlock`、`sg_state="give"`，玩家状态图在第 13 帧执行缓冲动作，`BUILD` 转至 `Builder:DoBuild`。此时查当前站是否正在播 `use`，许可后才生成产物和消耗材料。菜单制作成功后再调用站体 `Activate`，播切割动画；批量产物走普通配方发放路径。[两条配方](../../../raw/current/scripts/recipes.lua#L1048-L1049) [状态选择](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1181-L1189) [执行帧](../../../raw/current/scripts/stategraphs/SGwilson.lua#L12383-L12396) [动作](../../../raw/current/scripts/actions.lua#L2623-L2627) [拒绝与产物](../../../raw/current/scripts/components/builder.lua#L683-L688) [生成和扣料](../../../raw/current/scripts/components/builder.lua#L717-L738) [批量发放](../../../raw/current/scripts/components/builder.lua#L747-L784) [制作成功](../../../raw/current/scripts/components/builder.lua#L1074-L1087) [站体动画](../../../raw/current/scripts/prefabs/carpentry_station.lua#L73-L87)

## 装卸锯片与拆除

- **安装与退件。** 动作候选按空槽／有件标签，并检查燃烧状态。`GIVE` 实际交给槽组件核库存物与 `carpentry_blade` 标签，挂物后调用 `OnBladeGiven`。回调检查原型站、`blade_tech_tree` 和 `build_override`，缺一就走取回退件，取件回调在原型站仍在时恢复基础树，并清对应动画覆盖。外部代码若直接移除已装的刀片，槽组件的 `onremove` 监听只清空持有记录，站体科技与外观覆盖会保留。[移除监听](../../../raw/current/scripts/components/inventoryitemholder.lua#L26-L55) 原版玻璃刀片由独立 Prefab 注册，刀片制作属天体三级。[取件候选](../../../raw/current/scripts/componentactions.lua#L491-L511) [给件候选](../../../raw/current/scripts/componentactions.lua#L1450-L1454) [给件执行](../../../raw/current/scripts/actions.lua#L2342-L2343) [取件执行](../../../raw/current/scripts/actions.lua#L3408-L3410) [槽准入](../../../raw/current/scripts/components/inventoryitemholder.lua#L83-L108) [站体回调](../../../raw/current/scripts/prefabs/carpentry_station.lua#L114-L135) [刀片配方](../../../raw/current/scripts/recipes.lua#L841-L841)
- **烧拆与存档。** 锤完还在燃烧的站时先熄灭，正常返木板 ×2、燧石 ×2，再卸下刀片和移除。烧尽后通用回调先把工作量改为 1，再移除 `prototyper`，随后取出刀片并移除槽。此时取刀仍清外观，但已无站体科技可恢复，锤焦架只出一份灰烬。存档中保留刀片快照与宿主焦标记。读档组件先复原刀片，若保存时已烧焦或正燃烧，宿主回调随后按烧毁处理并卸刀。[锤拆](../../../raw/current/scripts/prefabs/carpentry_station.lua#L22-L42) [返料比例](../../../raw/current/scripts/tuning.lua#L155-L156) [返料取整](../../../raw/current/scripts/components/lootdropper.lua#L134-L160) [配方供返料](../../../raw/current/scripts/components/lootdropper.lua#L236-L254) [移除顺序](../../../raw/current/scripts/standardcomponents.lua#L110-L129) [焦架工作量](../../../raw/current/scripts/standardcomponents.lua#L52-L70) [存盘焦标记](../../../raw/current/scripts/prefabs/carpentry_station.lua#L96-L110) [组件先载入](../../../raw/current/scripts/entityscript.lua#L2000-L2020)

## 验证记录

- 源码审阅：2026-11-21，Steam build `26474873`。核站体和预览注册、站体配方来源、专属栏和科技树、锯片流程、批量加工及烧拆存读档。
- 未覆盖：动画包与锯片的视觉实效、多人同时下单及旧档场景的实机时序。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-crafting-index|制作与科技工作站]]。
