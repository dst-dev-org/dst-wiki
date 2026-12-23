---
title: "书架（bookstation）"
created: 2026-11-21
updated: 2026-12-20
type: prefab
summary: "书架提供书籍制作科技 1 和二十格收纳。书格里带 book 标签和有限用途组件的物品每 30 秒恢复 1 个百分点，附近有符合条件的书籍制作者时恢复 2 个百分点。"
aliases: ["bookstation", "bookstation_placer", "bookstation_house", "书架", "书房", "薇克巴顿书架", "书架修书", "恢复书籍耐久", "书架写书"]
tags: [prefab, building, recipe]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/bookstation.lua", "prefabs/wickerbottom.lua", "prefabs/books.lua", "prefabs/cookbook.lua", "prefabs/papyrus.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "prefabutil.lua", "recipes.lua", "constants.lua", "tuning.lua", "containers.lua", "components/container.lua", "components/finiteuses.lua", "components/builder.lua", "components/giftreceiver.lua", "simutil.lua", "componentutil.lua", "entityscript.lua", "scheduler.lua", "standardcomponents.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 书架（bookstation）

## 快速判断

- 书架是可建造的原型机与二十格容器。书架配方无需科技，建造者须带 `bookbuilder`，原版薇克巴顿带此标签。成品提供 `BOOKCRAFT = 1`，例如供造升级园艺书和养蜂用书，制作这些书仍检查角色标签。[建造和书配方](../../../raw/current/scripts/recipes.lua#L267-L290)、[人物标签](../../../raw/current/scripts/prefabs/wickerbottom.lua#L30-L40)、[原型机树](../../../raw/current/scripts/prefabs/bookstation.lua#L237-L247)、[树等级](../../../raw/current/scripts/tuning.lua#L1452-L1454)
- 容器按 `bookcabinet_item` 收纳，恢复时只处理槽内带 `book` 且有 `finiteuses` 的物品。烹饪指南和莎草纸也能入格。普通每次增加 1 个百分点，距设施严格小于 12 且可见、存活、带 `bookbuilder` 的玩家在场时增加 2 个百分点。[分类](../../../raw/current/scripts/containers.lua#L1886-L1908)、[恢复](../../../raw/current/scripts/prefabs/bookstation.lua#L128-L149)、[数值](../../../raw/current/scripts/tuning.lua#L6831-L6834)、[玩家筛选](../../../raw/current/scripts/simutil.lua#L143-L156)
- 普通原型配方学习写入人物，修书则由书架实例的容器事件安排循环任务。改变科技只改原型树与配方门禁，改变耗用恢复则改容器筛选、修复目标或周期接线。[人物学习](../../../raw/current/scripts/components/builder.lua#L451-L472)、[修复任务](../../../raw/current/scripts/prefabs/bookstation.lua#L181-L198)

## 注册与构造

| 注册名 | 类别与初始化 | 入口 |
|---|---|---|
| `bookstation` | 书架。网络建筑先建碰撞和地图标记，预置 `structure`、`giftmachine`、`prototyper`。主模拟才挂原型机、容器、拆除和燃烧组件。配方为活木头 2、莎草纸 4、羽毛笔 1。 | [注册](../../../raw/current/scripts/prefabs/bookstation.lua#L281-L282)、[端分界和挂载](../../../raw/current/scripts/prefabs/bookstation.lua#L200-L269)、[配方](../../../raw/current/scripts/recipes.lua#L268) |
| `bookstation_placer` | 同厂放置预览，使用 `bookstation` bank/build 与 `idle` 动画。本地、无网络且不持久化。 | [预览注册](../../../raw/current/scripts/prefabs/bookstation.lua#L281-L282)、[预览 helper](../../../raw/current/scripts/prefabutil.lua#L1-L18) |
| `bookstation_house` | 跨厂皮肤「书房」。`skinprefabs.lua` 定义其基础对象为书架，皮肤回调沿用通用动画换皮。 | [皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L2664-L2672)、[书架换皮](../../../raw/current/scripts/prefabskin.lua#L1043-L1048)、[通用回调](../../../raw/current/scripts/prefabskin.lua#L106-L131) |

简中名称依据 `STRINGS.NAMES.BOOKSTATION` 与 `STRINGS.SKIN_NAMES.bookstation_house`。[书架实显](../../../raw/current/scripts/languages/chinese_s.po#L342579-L342582)、[皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L398109-L398112)

## 书籍制作与耐久恢复

- **写书。** 人物将书架选为当前原型机时把 `BOOKCRAFT = 1` 纳入可达科技。`PROTOTYPER_DEFS` 将本机设为普通原型机，使用角色配方的常规制作菜单。`BOOKCRAFT_ONE` 的七条书配方都检查 `bookbuilder`，例如 `book_horticulture_upgraded`、`book_bees`、`book_web`。普通未学书在满足材料、角色与科技条件后原型制作，成功回调学习配方，之后仍须满足角色和材料条件。选站和首制的共用入口见 [[reference/prefabs/researchlab#原型制作与学习|原型制作与学习]]。[书架 UI](../../../raw/current/scripts/recipes.lua#L16)、[书科技](../../../raw/current/scripts/constants.lua#L1329)、[原版书配方](../../../raw/current/scripts/recipes.lua#L270-L290)、[选站](../../../raw/current/scripts/components/builder.lua#L265-L274)、[首次角色门禁](../../../raw/current/scripts/components/builder.lua#L954-L979)、[已学角色门禁](../../../raw/current/scripts/components/builder.lua#L869-L888)、[成功学习](../../../raw/current/scripts/components/builder.lua#L1079-L1088)
- **入格与出格。** `container:WidgetSetup("bookstation")` 采用四列五行、`chest` 类型与专用物品筛选。标准可入容器检查通过后才看 `bookcabinet_item`。常规书同时带 `book` 与 `bookcabinet_item`，烹饪指南和莎草纸只有后者。`itemget` 在首次出现带 `book` 的槽中物时建一份任务，`itemlose` 在已无此标签的物品时取消。货架前景按已占物品槽比例显示分档，纸也占槽并参与外观计数。[容器检查](../../../raw/current/scripts/components/container.lua#L269-L295)、[物品筛选](../../../raw/current/scripts/containers.lua#L1886-L1908)、[书](../../../raw/current/scripts/prefabs/books.lua#L1007-L1010)、[指南](../../../raw/current/scripts/prefabs/cookbook.lua#L30)、[纸](../../../raw/current/scripts/prefabs/papyrus.lua#L15-L22)、[任务与外观](../../../raw/current/scripts/prefabs/bookstation.lua#L151-L198)
- **每架单独计时。** 任务创建后首次等待 30 秒，之后按同周期处理槽内所有合格对象。后入架的书沿用现有周期。每次重新找距架严格小于 12 的可见活玩家，其中存在任意一位带 `bookbuilder` 就取 ×2。同一拍只选一次倍率，多人不再叠加。恢复量按总用途的比例累加并封顶 100%，`finiteuses:SetPercent` 把比例乘总用途写回，可先累积小数用途。[恢复实现](../../../raw/current/scripts/prefabs/bookstation.lua#L128-L149)、[建任务](../../../raw/current/scripts/prefabs/bookstation.lua#L181-L198)、[秒与数值](../../../raw/current/scripts/tuning.lua#L19)、[配置](../../../raw/current/scripts/tuning.lua#L6831-L6834)、[周期 API](../../../raw/current/scripts/entityscript.lua#L1545-L1553)、[首次延时](../../../raw/current/scripts/scheduler.lua#L295-L300)、[距离与可见性](../../../raw/current/scripts/simutil.lua#L143-L156)、[玩家生命判断](../../../raw/current/scripts/componentutil.lua#L4-L19)、[用途比例](../../../raw/current/scripts/components/finiteuses.lua#L116-L122)
- **持久化与拆除。** 容器保存有效持久物品的槽位，读档重新生成物品并用 `GiveItem` 回填，恢复任务由新的入格事件重新起算。四点锤击完成时若正燃先灭火，再放出容器里的普通内容物、按配方返料并生成木倒塌特效。燃尽走默认焦化，放出普通内容物、关闭并移除容器、移除原型机，焦架剩一点工作量。保存时正燃也记为焦态，读档调烧尽回调。[保存与回填](../../../raw/current/scripts/components/container.lua#L979-L1005)、[入格事件](../../../raw/current/scripts/components/container.lua#L534-L547)、[宿主存档](../../../raw/current/scripts/prefabs/bookstation.lua#L48-L58)、[锤毁](../../../raw/current/scripts/prefabs/bookstation.lua#L14-L28)、[落地容器规则](../../../raw/current/scripts/components/container.lua#L182-L205)、[工作量与燃烧](../../../raw/current/scripts/prefabs/bookstation.lua#L253-L266)、[焦化](../../../raw/current/scripts/standardcomponents.lua#L52-L84)、[解绑原型机](../../../raw/current/scripts/standardcomponents.lua#L110-L129)

## 关联机制导航

| 对象 | 设施接线与范围 |
|---|---|
| `container`、`finiteuses`、`book` | 容器负责收纳和入格事件，有限用途负责实际百分比写回。修复检测使用游戏标签 `book`。阅读效果与常规书的构造见 [[reference/prefabs/books-creature-and-web#书类工厂与阅读流程|书类工厂与阅读流程]]。[设置容器](../../../raw/current/scripts/prefabs/bookstation.lua#L246-L251)、[恢复读取与写回](../../../raw/current/scripts/prefabs/bookstation.lua#L141-L149) |
| `prototyper` 与开礼物 | 原型机激活和 `ms_giftopened` 共用 `onactivate`，未焦状态播放 `craft`。人物 Builder 需选中该建筑、可见且人物库存开启，才交给 [[reference/components/giftreceiver|礼物组件]]。[激活回调](../../../raw/current/scripts/prefabs/bookstation.lua#L89-L104)、[设施监听](../../../raw/current/scripts/prefabs/bookstation.lua#L237-L244)、[监听开礼](../../../raw/current/scripts/prefabs/bookstation.lua#L271-L274)、[人物选礼物机](../../../raw/current/scripts/components/builder.lua#L311-L320)、[开礼事件](../../../raw/current/scripts/components/giftreceiver.lua#L92-L102) |
| `inspectable`、`workable`、`lootdropper`、`hauntable`、`burnable`、`propagator` 与月雹 | 主模拟处理检视、锤毁、作祟和燃烧，作祟值 `HAUNT_TINY`，雪覆盖 helper 引入月雹。木质 `collapse_small` 复用 [[reference/prefabs/collapse_big|建筑倒塌特效]]。[检视](../../../raw/current/scripts/prefabs/bookstation.lua#L237)、[挂载](../../../raw/current/scripts/prefabs/bookstation.lua#L253-L266)、[积雹 helper](../../../raw/current/scripts/standardcomponents.lua#L850-L863)、[生成特效](../../../raw/current/scripts/prefabs/bookstation.lua#L23-L27) |

## 验证记录

- 2026-11-21，Steam buildid 26474873。核验主体、同厂预览、跨厂皮肤、简中名称、书配方与角色门禁、容器与耐久、存档和燃锤路径。
- 未覆盖皮肤视觉、玩家界面、礼物网络服务和多人任务竞态的实机表现。游戏未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-crafting-index|制作与科技工作站]]。
