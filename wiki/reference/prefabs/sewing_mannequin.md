---
title: "假人（sewing_mannequin）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "把手、头、身体三槽的装备实体装到假人上展示，或与玩家逐槽互换。普通库存格为零，交换走库存装备门禁。"
aliases: ["sewing_mannequin", "假人", "装备假人", "假人互换衣服", "假人展示装备", "假人取回装备", "sewing_mannequin_placer", "sewing_mannequin_an", "新假人"]
tags: [prefab, building, event, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/sewing_mannequin.lua", "languages/chinese_s.po", "recipes.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwilson.lua", "components/trader.lua", "components/activatable.lua", "components/inventory.lua", "components/equippable.lua", "components/lootdropper.lua", "components/workable.lua", "components/savedrotation.lua", "components/fencerotator.lua", "components/stageactingprop.lua", "play_commonfn.lua", "entityscript.lua", "standardcomponents.lua", "prefabskin.lua", "prefabs/skinprefabs.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 假人（sewing_mannequin）

## 快速判断

- **实物装备。** 假人接受手、头、身体槽的 `equippable`，接收后先试着丢出同槽旧件，再尝试把交入的一件穿上。零个普通库存格和装备槽是两套容量。[许可与接收](../../../raw/current/scripts/prefabs/sewing_mannequin.lua#L16-L33)、[库存和交易者](../../../raw/current/scripts/prefabs/sewing_mannequin.lua#L224-L232)、[交易搬运](../../../raw/current/scripts/components/trader.lua#L129-L157)
- **互换衣服。** `EQUIPMENTSWAP` 是 `ACTIVATE` 的显示动词。假人或人物三槽至少一边有装备时，主模拟逐槽尝试互换。卸装阻止、角色装备限制和库存后路影响实际去向。[简中动作](../../../raw/current/scripts/languages/chinese_s.po#L55-L57)、[激活](../../../raw/current/scripts/prefabs/sewing_mannequin.lua#L55-L97)、[动词](../../../raw/current/scripts/prefabs/sewing_mannequin.lua#L156-L158)、[交换](../../../raw/current/scripts/components/inventory.lua#L156-L190)
- **退件。** 未焦时锤击尝试卸装备，其中设有 `keepondeath` 的物件会跳过，末锤再返配方料。烧尽按普通卸物处理，随后进入默认焦架。衣柜式皮肤选择走 [[reference/prefabs/wardrobe|衣柜]]。[锤击](../../../raw/current/scripts/prefabs/sewing_mannequin.lua#L36-L51)、[装备过滤](../../../raw/current/scripts/components/inventory.lua#L1906-L1917)、[焦化](../../../raw/current/scripts/prefabs/sewing_mannequin.lua#L100-L111)

## 注册与构造

| 注册名 | 工厂与端分界 | 证据 |
|---|---|---|
| `sewing_mannequin`（假人） | `fn` 创建网络建筑、四向动画、地图图标、动态影、`equipmentmodel`／`canwearhat`／`rotatableobject`／`stageactor`，两端构造 `talker`。主模拟才挂检查、返料、舞台角色、库存、交易、激活、旋转存档、显色、发光、可燃和作祟。 | [准备和端分界](../../../raw/current/scripts/prefabs/sewing_mannequin.lua#L162-L209)、[主模拟装配](../../../raw/current/scripts/prefabs/sewing_mannequin.lua#L214-L269)、[注册](../../../raw/current/scripts/prefabs/sewing_mannequin.lua#L274-L275)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L351900-L351902) |
| `sewing_mannequin_placer` | 同厂建造预览，使用 `placer` 动画。主体科学一，2 蛛丝、2 木板、3 草。 | [注册与预览](../../../raw/current/scripts/prefabs/sewing_mannequin.lua#L274-L275)、[配方](../../../raw/current/scripts/recipes.lua#L590)、蓝图沿 [[reference/prefabs/blueprints]]。 |
| `sewing_mannequin_an`（新假人） | `skinprefabs.lua` 的皮肤键，通过公共外观初始化修改动画 build。 | [皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L11404-L11413)、[皮肤回调](../../../raw/current/scripts/prefabskin.lua#L442-L447)、[初始化](../../../raw/current/scripts/prefabskin.lua#L106-L112)、[皮肤译名](../../../raw/current/scripts/languages/chinese_s.po#L410645-L410647) |

## 关联机制导航

| 对象 | 接入与作用 | 入口与证据 |
|---|---|---|
| `trader`、`inventory`、`equippable` | 非消耗交易允许非 tradable，交到后用装备槽保存真实物件。装备本身的 `onequip` 和模型专用回调均可执行。 | [[reference/components/trader]]、[[reference/components/inventory]]、[[reference/components/equippable]]、[设施配置](../../../raw/current/scripts/prefabs/sewing_mannequin.lua#L224-L232)、[模型回调顺序](../../../raw/current/scripts/components/equippable.lua#L92-L106) |
| `activatable`、`ACTIVATE`、玩家 SG | 非燃烧／阴燃时，由 `inactive` 状态提供动作，快速激活走 `doshortaction`，第 6 帧执行。设施每次激活安排 5 帧后恢复 `inactive`。 | [[reference/components/activatable]]、[候选](../../../raw/current/scripts/componentactions.lua#L142-L156)、[服务端动作](../../../raw/current/scripts/actions.lua#L3096-L3114)、[选择状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1108-L1111)、[执行帧](../../../raw/current/scripts/stategraphs/SGwilson.lua#L8031-L8059)、[恢复](../../../raw/current/scripts/prefabs/sewing_mannequin.lua#L68-L97) |
| `fencerotator`、`savedrotation` | `rotatableobject` 使手持转具可提供旋转候选，旋转由转具组件执行。假人保存非零朝向，读档后再安排一次延迟应用。 | [[reference/components/savedrotation]]、[候选](../../../raw/current/scripts/componentactions.lua#L2327-L2332)、[旋转](../../../raw/current/scripts/components/fencerotator.lua#L5-L20)、[宿主配置](../../../raw/current/scripts/prefabs/sewing_mannequin.lua#L246-L252)、[存读](../../../raw/current/scripts/components/savedrotation.lua#L7-L25) |
| `stageactor`、`talker` | 舞台以标签发现候选并检查服装，假人由自己的 `acting`／`ontalk` 监听播放动作／声音。 | [[reference/components/stageactor]]、[舞台候选](../../../raw/current/scripts/components/stageactingprop.lua#L105-L124)、[演出推事件](../../../raw/current/scripts/play_commonfn.lua#L44-L54)、[假人表现](../../../raw/current/scripts/prefabs/sewing_mannequin.lua#L129-L137)、[监听](../../../raw/current/scripts/prefabs/sewing_mannequin.lua#L263-L266) |

## 交件与逐槽交换

- **交给假人。** 主模拟 `GIVE` 查交易目标和 `AbleToAccept`，交易组件验收后从堆叠取出一件或从原所有者移走，再走非消耗 `GiveItem` 和设施 `onaccept`。假人无普通格，`GiveItem` 走余物处理分支，尝试用 `DropItem` 把物品放到假人脚下。接着同一次交易调用里的 `onaccept` 会先尝试卸出同槽旧物，再用 `Equip` 尝试收回新件并装备。交易接受和换上是两个步骤，装备失败不会自动把旧件穿回。[执行](../../../raw/current/scripts/actions.lua#L2304-L2332)、[取件和回调](../../../raw/current/scripts/components/trader.lua#L129-L157)、[无可用格的后路](../../../raw/current/scripts/components/inventory.lua#L1166-L1210)、[落地位置和锁槽门禁](../../../raw/current/scripts/components/inventory.lua#L721-L749)、[设施回调](../../../raw/current/scripts/prefabs/sewing_mannequin.lua#L16-L33)、[装备早退](../../../raw/current/scripts/components/inventory.lua#L1266-L1281)
- **点击互换。** 动作候选未查双方是否有装备，`OnActivate` 执行才用三槽任一已占用的条件。通过后按手、头、身体次序调用 `SwapEquipment`，再根据这些调用返回决定演出。组件先尝试两边卸装，再分别尝试为对方装备，受限的装备改走 `GiveItem`。该函数在两边库存有效后可以返回真，即使实际没有换成；卸装阻止、背重物造成的手／身联动与装备拒绝仍可能改变实际结果。[候选](../../../raw/current/scripts/componentactions.lua#L142-L156)、[设施执行](../../../raw/current/scripts/prefabs/sewing_mannequin.lua#L55-L97)、[逐槽交换](../../../raw/current/scripts/components/inventory.lua#L156-L190)、[锁卸装](../../../raw/current/scripts/components/inventory.lua#L1219-L1227)、[装备和重物](../../../raw/current/scripts/components/inventory.lua#L1266-L1281)、[手身联动](../../../raw/current/scripts/components/inventory.lua#L1304-L1316)、[角色限制](../../../raw/current/scripts/components/equippable.lua#L147-L162)
- **回收与跨档。** 未焦锤击工作量为 6，每次 `onhit` 调 `DropEverything(true)`，装备循环跳过 `inventoryitem.keepondeath`，随后末锤的 `onhammered` 另发配方返料。烧尽先删交易与激活组件，再用 `DropEverything()` 按普通规则卸物，才调用默认烧焦并留下 1 点工作量。两路实际掉落均经过 `DropItem`，锁槽等条件仍可挡掉落。正常档由 `inventory` 保存仍持久化的装备，读档先恢复组件，再由宿主的 `burnt` 数据回放烧焦卸货。载入装备过程中跳过宿主的装备音效。[锤击和装配](../../../raw/current/scripts/prefabs/sewing_mannequin.lua#L235-L259)、[锤击卸装](../../../raw/current/scripts/prefabs/sewing_mannequin.lua#L36-L51)、[锤击顺序](../../../raw/current/scripts/components/workable.lua#L148-L164)、[装备过滤](../../../raw/current/scripts/components/inventory.lua#L1873-L1877)、[装备卸出](../../../raw/current/scripts/components/inventory.lua#L1906-L1917)、[掉落门禁](../../../raw/current/scripts/components/inventory.lua#L721-L731)、[返料](../../../raw/current/scripts/components/lootdropper.lua#L242-L250)、[烧焦顺序](../../../raw/current/scripts/prefabs/sewing_mannequin.lua#L100-L111)、[焦架](../../../raw/current/scripts/standardcomponents.lua#L52-L70)、[库存保存](../../../raw/current/scripts/components/inventory.lua#L192-L216)、[装备读档](../../../raw/current/scripts/components/inventory.lua#L293-L314)、[宿主载入](../../../raw/current/scripts/prefabs/sewing_mannequin.lua#L122-L151)、[载入顺序](../../../raw/current/scripts/entityscript.lua#L2000-L2021)

## 验证记录

- 源码审阅：Steam build `26474873`，核对主体、预览及皮肤、三槽实物交换、演员与朝向接入、拆烧和存读档。
- 未覆盖：逐件服装实显、舞台剧本和演出音效、多玩家同帧、物理落点与旧档实机。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-camp-index|营地与生活设施]]。
