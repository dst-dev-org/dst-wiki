---
title: "智囊团（seafaring_prototyper）"
created: 2026-11-21
updated: 2026-12-20
type: prefab
summary: "智囊团提供航海科技 2 级，可原型制作并学习船套装等航海配方。制作套装与之后部署船体是不同入口。"
aliases: ["seafaring_prototyper", "seafaring_prototyper_placer", "seafaring_prototyper_lighthouse", "智囊团", "灯塔智囊团", "航海科技", "学习船套装配方", "造船套装的工作台"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/seafaring_prototyper.lua", "prefabutil.lua", "languages/chinese_s.po", "recipes.lua", "tuning.lua", "techtree.lua", "widgets/widgetutil.lua", "widgets/redux/craftingmenu_widget.lua", "components/builder.lua", "components/prototyper.lua", "prefabs/boat.lua", "prefabskins.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "standardcomponents.lua", "components/lootdropper.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 智囊团（seafaring_prototyper）

## 快速判断

- 本体提供 `SEAFARING = 2`，配方 `boat_item`（船套装）只需求 `TECH.SEAFARING_ONE`。成功原型制作后可永久记住普通可学习配方，离开时按已学配方和材料制作。智囊团主体配方需 `TECH.SCIENCE_ONE` 和 4 块木板。[站体配方](../../../raw/current/scripts/recipes.lua#L382-L387)、[科技树](../../../raw/current/scripts/tuning.lua#L1318-L1320)、[航海配方](../../../raw/current/scripts/recipes.lua#L610-L624)、[制作学习](../../../raw/current/scripts/components/builder.lua#L1041-L1087)
- 智囊团用普通原型站交互与制作菜单图标，`PROTOTYPER_DEFS` 的 `is_crafting_station` 为 `false`。两种界面层与实际航海科技树分别配置。建成后要下水的是制作出的船套装，在 [[reference/prefabs/boat#建造与部署|单独的部署门禁]]通过后才生成木船。[UI 定义](../../../raw/current/scripts/recipes.lua#L13)、[筛选按钮](../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L269-L286)、[造船套装配置](../../../raw/current/scripts/prefabs/boat.lua#L1490-L1514)、[部署生成](../../../raw/current/scripts/prefabs/boat.lua#L722-L749)

## 注册与构造

| 注册名 | 初始化分界 | 实际职责及证据 |
|---|---|---|
| `seafaring_prototyper` | `fn` 在 pristine 前建联网实体、地图图标、动画、碰撞和本体标签。主模拟挂原型与锤拆组件，设置科技树和表现回调 | 正式简中名取 `STRINGS.NAMES.SEAFARING_PROTOTYPER`。配方 `min_spacing = 2`，本体智能部署半径 1。[注册](../../../raw/current/scripts/prefabs/seafaring_prototyper.lua#L150-L151)、[构造](../../../raw/current/scripts/prefabs/seafaring_prototyper.lua#L92-L145)、[配方](../../../raw/current/scripts/recipes.lua#L382-L387)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L351850-L351852) |
| `seafaring_prototyper_placer` | 同文件 `MakePlacer` 返回，本地无网络、不存档 | 供主体配方放置预览，`lighthouse` bank、`seafaring_prototyper` build、`idle` 动画。[返回](../../../raw/current/scripts/prefabs/seafaring_prototyper.lua#L150-L151)、[预览构造](../../../raw/current/scripts/prefabutil.lua#L1-L18)、[命名返回](../../../raw/current/scripts/prefabutil.lua#L57-L64) |
| `seafaring_prototyper_lighthouse` | 另厂 `CreatePrefabSkin` 登记，归本页的主体皮肤 | 简中为灯塔智囊团，皮肤接入修改动画 build。原型站判定仍用主体注册名和组件科技。[皮肤列表](../../../raw/current/scripts/prefabskins.lua#L1735-L1738)、[皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L11371-L11380)、[换皮回调](../../../raw/current/scripts/prefabskin.lua#L1687-L1688)、[应用 skin](../../../raw/current/scripts/prefabskin.lua#L106-L121)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L410630-L410632) |

## 关联机制导航

| 类型／对象 | 智囊团的接入与边界 | Wiki 与证据 |
|---|---|---|
| `prototyper` ／玩家 `builder` | 主模拟装航海树，选中用户集合的首位进入触发 `onturnon`，末位离开触发 `onturnoff`。另挂 `onactivate` 作为原型制作接入 | [[reference/components/prototyper#关键接口|原型站组件]]、[[reference/components/builder#关键接口|建造者组件]]、[组件接线](../../../raw/current/scripts/prefabs/seafaring_prototyper.lua#L118-L129)、[用户集合](../../../raw/current/scripts/components/prototyper.lua#L36-L65) |
| `workable`、`lootdropper`、`burnable`、`propagator` | 锤击配置 4 点工作量，完成掉返料、出木质倒塌特效并移除本体。着火存档和焦架共用读档恢复 | [[reference/prefabs/collapse_big#注册与构造|倒塌特效]]、[锤拆完成](../../../raw/current/scripts/prefabs/seafaring_prototyper.lua#L14-L36)、[读档](../../../raw/current/scripts/prefabs/seafaring_prototyper.lua#L47-L56)、[初始化](../../../raw/current/scripts/prefabs/seafaring_prototyper.lua#L129-L145) |
| `inspectable`、`hauntable` | 检视与微弱作祟配置 | [检视](../../../raw/current/scripts/prefabs/seafaring_prototyper.lua#L118-L127)、[作祟](../../../raw/current/scripts/prefabs/seafaring_prototyper.lua#L138-L145) |
| `boat_item`、`chesspiece_anchor_sketch` | 从航海配方取得的物品独立于站体。船套装用部署组件，锚雕塑草图的后续学习沿草图入口 | [[reference/prefabs/boat#建造与部署|船套装部署]]、[[reference/prefabs/sketches#获取入口|草图学习]]、[船套装配方](../../../raw/current/scripts/recipes.lua#L608-L619)、[草图配方](../../../raw/current/scripts/recipes.lua#L667-L674) |

### 航海科技与学习

- 制作启用时，`builder` 使用默认半径 4 内本次选中的一台可用原型站的科技树，不合并附近多台站。`SEAFARING` 可加上玩家自己的航海科技加成，配方按相应科技字段的阈值判定。当前站是智囊团时，默认不开启界面的专用工作站筛选按钮，普通制作入口仍能消费航海科技；自由建造有独立的按钮分支。[距离](../../../raw/current/scripts/tuning.lua#L341-L346)、[选站与取树](../../../raw/current/scripts/components/builder.lua#L235-L274)、[加成合并](../../../raw/current/scripts/components/builder.lua#L323-L344)、[可加成科技](../../../raw/current/scripts/techtree.lua#L63-L78)、[阈值比较](../../../raw/current/scripts/widgets/widgetutil.lua#L16-L24)、[筛选按钮](../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L269-L286)。
- 典型一级配方包括船套装、锚、桅杆、方向舵、锡鱼罐、船用照明与避雷附件。锚雕塑草图走原版 `Recipe` 声明，需 `TECH.SEAFARING_TWO`、一张莎草纸。草筏套装和船桨是 `TECH.NONE`，若查绞盘或码头套装，它们的 `TECH.LOST` 需求另算。锡鱼罐即使已经学会，放置条件仍限船平台或码头，详见 [[reference/prefabs/fish_box#注册与构造|锡鱼罐]]。[一级及零科技配方](../../../raw/current/scripts/recipes.lua#L610-L625)、[其他航海配方](../../../raw/current/scripts/recipes.lua#L626-L637)、[锚雕塑草图](../../../raw/current/scripts/recipes.lua#L667-L674)。
- 原型站提供临时的配方科技条件。以船套装为例，玩家有材料、通过可学门禁且科技满足时，第一次做出套装才触发激活和 `UnlockRecipe`，将可学习配方写进玩家建造者的配方列表。离开后通过记录放行普通制作。若最终要造出水面船体，还需在合格水域部署船套装。[菜单制作](../../../raw/current/scripts/components/builder.lua#L1041-L1087)、[可学习检查](../../../raw/current/scripts/components/builder.lua#L954-L969)、[写入配方](../../../raw/current/scripts/components/builder.lua#L451-L472)、[读取已学](../../../raw/current/scripts/components/builder.lua#L883-L907)、[部署判定与数据](../../../raw/current/scripts/prefabs/boat.lua#L1448-L1465)、[部署生成](../../../raw/current/scripts/prefabs/boat.lua#L722-L749)。

### 制作表现与拆除

- 正常选中时播放 `proximity_loop` 并开 `loop_sound`，普通退站末位关闭时转回 `idle` 并停声。首次原型制作完成走 `ActivateCurrentResearchMachine`，该站仍为有效当前站时经 `Prototyper:Activate` 调本体 `onactivate`，播放一次 `use` 及其音效。回调未根据产物筛选，普通已学航海配方的每次制作并不都调用此回调。[宿主动画与音效](../../../raw/current/scripts/prefabs/seafaring_prototyper.lua#L25-L89)、[激活派发](../../../raw/current/scripts/components/builder.lua#L68-L73)、[组件回调](../../../raw/current/scripts/components/prototyper.lua#L80-L87)、[制作回调分支](../../../raw/current/scripts/components/builder.lua#L1053-L1087)。
- 普通锤拆在移除前熄灭正在燃烧的火，按配方返木板 ×2；焦架只需 1 点剩余工作量，返木板 ×1，另有 40% 木炭掉落检查。保存时正燃或已焦均记 `burnt`，读档走标准焦化并移除 `prototyper`。本体使用木质倒塌特效。[锤拆与保存](../../../raw/current/scripts/prefabs/seafaring_prototyper.lua#L14-L22)、[保存恢复](../../../raw/current/scripts/prefabs/seafaring_prototyper.lua#L47-L56)、[结构焦化](../../../raw/current/scripts/standardcomponents.lua#L52-L70)、[组件清除](../../../raw/current/scripts/standardcomponents.lua#L110-L129)、[返料计算](../../../raw/current/scripts/components/lootdropper.lua#L134-L157)、[配方返料与木炭](../../../raw/current/scripts/components/lootdropper.lua#L242-L254)、[系数](../../../raw/current/scripts/tuning.lua#L153-L157)。

## 验证记录

- 源码审阅：2026-11-21，Steam build `26474873`。核对主体、预览与灯塔皮肤的注册和显示名，舰船相关配方的代表项、实际科技、菜单与原型学习分支、站体动画音效接线和焦架处理。
- 未覆盖真实放置碰撞、资源画面与音效播放、多人界面切换时序、各船与附件的完整部署链。游戏未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-crafting-index|制作与科技工作站]]。
