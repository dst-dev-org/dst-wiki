---
title: "冬季惊喜礼物的机关载体（giftsurprise）"
created: "2026-11-20"
updated: "2026-11-20"
type: prefab
summary: "冬宴季地表的冬季惊喜树把机关与垫项写入礼物存档。机关令外包抖动并在拆包时替换为生物，垫项卸到地上即删除。"
aliases: ["giftsurprise", "冬季惊喜礼物", "礼物机关", "礼物藏猎犬", "冬宴季抖动礼物"]
tags: [prefab, item]
dst_build: "steam-buildid:26474873"
sources: [components/inventoryitem.lua, components/unwrappable.lua, components/wintersurprisespawner.lua, languages/chinese_s.po, mainfunctions.lua, prefablist.lua, prefabs/bundle.lua, prefabs/deerspawningground.lua, prefabs/forest.lua, prefabs/giftsurprise.lua, prefabs/winter_tree.lua, scenarios/gift_surprise.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 冬季惊喜礼物的机关载体（giftsurprise）

## 快速判断

- `giftsurprise` 是冬季惊喜礼物的内部库存实体。工厂关闭地面拾取，普通玩家接触的是外层礼物 `gift`。两件分别在各自工厂返回。[内部载体](../../../raw/current/scripts/prefabs/giftsurprise.lua#L53-L77)、[外层礼物](../../../raw/current/scripts/prefabs/bundle.lua#L679-L682)
- 生成器会先给机关载体配置生物，再加入未经配置的垫项，把内容写进外包存档。拆包时机关载体在落点换成生物，垫项在掉落回调中移除。[生成器](../../../raw/current/scripts/components/wintersurprisespawner.lua#L131-L164)、[机关与垫项](../../../raw/current/scripts/prefabs/giftsurprise.lua#L16-L34)、[默认掉落](../../../raw/current/scripts/prefabs/giftsurprise.lua#L65-L67)

## 注册与构造

`prefablist.lua` 列入 `giftsurprise`，实际返回只有这一名。简中名称键的值为 `???`，本页以功能描述作标题。[文件入口](../../../raw/current/scripts/prefablist.lua#L501)、[返回](../../../raw/current/scripts/prefabs/giftsurprise.lua#L77)、[名称键](../../../raw/current/scripts/languages/chinese_s.po#L343345-L343347)

| 形态 | 工厂与初始化 | 状态变化 |
|---|---|---|
| 默认载体 | 双端构造 Transform 和 Network，客户端在 `SetPristine` 后退出。主模拟挂 `inventoryitem`，设 `canbepickedup=false`，把默认掉落回调设为移除。 | 充作礼物大小计算的垫项，`OnDropped` 调用移除。[构造](../../../raw/current/scripts/prefabs/giftsurprise.lua#L53-L74)、[掉落回调](../../../raw/current/scripts/components/inventoryitem.lua#L378-L392) |
| 已配置的机关 | `SetCreatureSurprise(prefab)` 填写 `creature`，取消移除型掉落回调，并监听 `wrappeditem` 和 `unwrappeditem`。 | 装包时尝试请外包启用抖动。拆包时按记录的注册名生成生物并移除载体。[装包事件](../../../raw/current/scripts/prefabs/giftsurprise.lua#L10-L14)、[机关设置与拆包](../../../raw/current/scripts/prefabs/giftsurprise.lua#L16-L34)、[替换助手](../../../raw/current/scripts/mainfunctions.lua#L439-L448) |

## 冬季事件如何生成礼物

1. 地表 `forest` 在冬宴活动启用时安装 `wintersurprisespawner`。组件收集鹿生成点，只在冬季安排定时器，基础等待为 2 日加不足 1 日随机量。每冬上限计定时尝试，回调调用生成函数后即加 1。[地表挂载](../../../raw/current/scripts/prefabs/forest.lua#L684-L687)、[生成点登记](../../../raw/current/scripts/prefabs/deerspawningground.lua#L12)、[定时回调](../../../raw/current/scripts/components/wintersurprisespawner.lua#L220-L239)、[冬季启停](../../../raw/current/scripts/components/wintersurprisespawner.lua#L255-L291)、[基准参数](../../../raw/current/scripts/tuning.lua#L9245-L9248)
2. 生成器筛候选鹿点、有无附近玩家、行走落点、阻挡与结构。若有克劳斯袋，还应用同任务区与距离的条件。找到合格点后生成冬季盛宴树，标记 `is_leif` 并放两类礼物。有机关的礼物还混有普通战利品，另加一件已配置的载体并补到至少 4 条记录。生物名优先来自猎犬生成管理器，缺省为 `hound`。[袋与点位筛选](../../../raw/current/scripts/components/wintersurprisespawner.lua#L39-L81)、[候选点与树](../../../raw/current/scripts/components/wintersurprisespawner.lua#L188-L213)、[礼物分组](../../../raw/current/scripts/components/wintersurprisespawner.lua#L89-L119)、[填充](../../../raw/current/scripts/components/wintersurprisespawner.lua#L131-L155)
3. `WrapItems` 逐件保存记录后向原物推送 `wrappeditem`。配置过的机关调用外层礼物的 `MakeJiggle`，外包据记录数选择大小。普通礼物也能装满四项，采用大包外观。由机关启用 `jiggle` 的大包会安装地面抖动回调。拆包延时回调由 `MakeJiggle` 安装，只对带外观变体的大包生效。生成器最后移除原始物品，内容由礼物记录携带。[包装记录与通知](../../../raw/current/scripts/components/unwrappable.lua#L47-L70)、[事件回调](../../../raw/current/scripts/prefabs/giftsurprise.lua#L10-L14)、[普通礼物清单](../../../raw/current/scripts/prefabs/winter_tree.lua#L331-L345)、[大包判定与接线](../../../raw/current/scripts/prefabs/bundle.lua#L240-L268)、[抖动与延时](../../../raw/current/scripts/prefabs/bundle.lua#L155-L189)、[保存后清理](../../../raw/current/scripts/components/wintersurprisespawner.lua#L154-L164)

## 打开礼物与读档

- `Unwrap` 先按记录生成物品并恢复存档数据，然后调用该物的掉落回调，再推送 `unwrappeditem`。机关载体在恢复 `creature` 时重装监听并取消默认移除回调，因此能收到拆包事件。垫项仍执行默认删除。当配置的生物具有 `surprise_spawn` 状态时切入该态。有拆包者且生物挂 `combat` 时，回调只向该组件提交目标建议。[解包顺序](../../../raw/current/scripts/components/unwrappable.lua#L116-L137)、[恢复与替换](../../../raw/current/scripts/prefabs/giftsurprise.lua#L16-L44)
- 读档中恢复了一只独立的已配置载体时，`OnLoadPostPass` 检查它是否由库存持有。未被持有则直接复用机关的拆包替换，入口没有提供拆包者。[读档后置](../../../raw/current/scripts/prefabs/giftsurprise.lua#L37-L50)
- 树周围生成的外包另有 `gift_surprise` 场景脚本。它监听外包的 `unwrapped`，对非抖动礼物还监听 `onpickup`。首次触发时搜索 15 格内的冬季盛宴树或可拆包实体，给标记树与抖动礼物安排随机延时，分别尝试变树精和拆包，随后清除自身场景。单独打包机关只接上内部事件，生成器在外包上另装场景脚本。[场景条件](../../../raw/current/scripts/scenarios/gift_surprise.lua#L1-L33)、[监听清理](../../../raw/current/scripts/scenarios/gift_surprise.lua#L40-L44)、[外包安装](../../../raw/current/scripts/components/wintersurprisespawner.lua#L156-L163)

## 关联机制导航

| 入口 | 关系 | 证据 |
|---|---|---|
| [[reference/prefabs/bundle#打包链主章节|打包纸与包裹]]、[[reference/components/unwrappable]] | `gift` 承接包装记录、外包动画与拆包入口，机关载体只响应包装事件。 | [外包回调安装](../../../raw/current/scripts/prefabs/bundle.lua#L408-L415)、[机关事件安装](../../../raw/current/scripts/prefabs/giftsurprise.lua#L29-L34) |
| `inventoryitem` 与存档 | 平时限制拾取且默认落地移除。恢复 `creature` 会重接机关回调。 | [工厂与存读档](../../../raw/current/scripts/prefabs/giftsurprise.lua#L37-L74) |

## 验证记录

- 以 Steam build 26474873 核验注册、名称、地表冬宴季入口、两类外包与垫项、主模拟存读档和换生物链。
- 未运行游戏。未逐种核验猎犬变体状态、多人同时拆包、场景连锁顺序或客户端抖动画面。

返回 [[index/reference/prefabs/containers-documents-decor-index|容器、图纸与室内摆件]]。
