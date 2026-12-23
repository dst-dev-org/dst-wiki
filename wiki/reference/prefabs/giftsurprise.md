---
title: "冬季惊喜礼物的机关载体（giftsurprise、giftsurprisenojiggle）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "冬季惊喜树与冬季盛宴蜡烛的坏礼都可藏猎犬。惊喜树机关请求外包抖动，蜡烛的机关无此提示。拆包时已配置的载体替换为生物，垫项落地后删除。"
aliases: ["giftsurprise", "giftsurprisenojiggle", "冬宴蜡烛坏礼", "冬季惊喜礼物", "礼物机关", "礼物藏猎犬", "冬宴季抖动礼物"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: [components/inventoryitem.lua, components/unwrappable.lua, components/wintersurprisespawner.lua, languages/chinese_s.po, mainfunctions.lua, prefablist.lua, prefabs/bundle.lua, prefabs/deerspawningground.lua, prefabs/forest.lua, prefabs/giftsurprise.lua, prefabs/winter_tree.lua, scenarios/gift_surprise.lua, tuning.lua, "prefabs/wintersfeastcandle.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 冬季惊喜礼物的机关载体（giftsurprise、giftsurprisenojiggle）

## 快速判断

- `giftsurprise` 与 `giftsurprisenojiggle` 是两种内部库存实体。工厂关闭地面拾取，普通玩家接触的是外层礼物 `gift`。外包不抖动也可能藏有猎犬。[内部载体](../../../raw/current/scripts/prefabs/giftsurprise.lua#L54-L76)、[外层礼物](../../../raw/current/scripts/prefabs/bundle.lua#L679-L682)
- 生成器会先给机关载体配置生物，再加入未经配置的垫项，把内容写进外包存档。拆包时机关载体在落点换成生物，垫项在掉落回调中移除。[生成器](../../../raw/current/scripts/components/wintersurprisespawner.lua#L131-L164)、[机关与垫项](../../../raw/current/scripts/prefabs/giftsurprise.lua#L17-L35)、[默认掉落](../../../raw/current/scripts/prefabs/giftsurprise.lua#L66-L68)

## 注册与构造

`prefablist.lua` 列入 `giftsurprise`，同一文件返回两个注册。`giftsurprisenojiggle` 通过 `SetPrefabNameOverride("giftsurprise")` 复用原显示名。简中名称键的值为 `???`，本页以功能描述作标题。[文件入口](../../../raw/current/scripts/prefablist.lua#L502)、[名称覆盖](../../../raw/current/scripts/prefabs/giftsurprise.lua#L87-L99)、[返回](../../../raw/current/scripts/prefabs/giftsurprise.lua#L113-L114)、[名称键](../../../raw/current/scripts/languages/chinese_s.po#L346010-L346012)

| 形态 | 工厂与初始化 | 状态变化 |
|---|---|---|
| 默认载体 | 双端构造 Transform 和 Network，客户端在 `SetPristine` 后退出。主模拟挂 `inventoryitem`，设 `canbepickedup=false`，把默认掉落回调设为移除。 | 充作礼物大小计算的垫项，`OnDropped` 调用移除。[构造](../../../raw/current/scripts/prefabs/giftsurprise.lua#L54-L75)、[掉落回调](../../../raw/current/scripts/components/inventoryitem.lua#L378-L392) |
| 已配置的 `giftsurprise` | `SetCreatureSurprise(prefab)` 填写 `creature`，取消移除型掉落回调，并监听 `wrappeditem` 和 `unwrappeditem`。 | 装包时尝试请外包启用抖动。拆包时按记录的注册名生成生物并移除载体。[装包事件](../../../raw/current/scripts/prefabs/giftsurprise.lua#L11-L15)、[机关设置与拆包](../../../raw/current/scripts/prefabs/giftsurprise.lua#L17-L35)、[替换助手](../../../raw/current/scripts/mainfunctions.lua#L439-L448) |
| `giftsurprisenojiggle` | 与原载体共用主客端分界、拾取限制和存读档路径。两个版本的 `SetCreatureSurprise(prefab)` 都返回载体自身。 | 配置后仅监听 `unwrappeditem`，不会请求外包抖动。未配置仍用落地删除的垫项逻辑。[变体](../../../raw/current/scripts/prefabs/giftsurprise.lua#L80-L110) |

## 冬季事件如何生成礼物

1. 地表 `forest` 在冬宴活动启用时安装 `wintersurprisespawner`。组件收集鹿生成点，先登记定时器，再监听并立即检查季态，只在冬季且配额未满、无活跃定时器时尝试启动，基础等待为 2 日加不足 1 日随机量。每冬上限计定时尝试，回调调用生成函数后即加 1。[地表挂载](../../../raw/current/scripts/prefabs/forest.lua#L687-L690)、[生成点登记](../../../raw/current/scripts/prefabs/deerspawningground.lua#L12)、[定时回调](../../../raw/current/scripts/components/wintersurprisespawner.lua#L220-L239)、[冬季启停](../../../raw/current/scripts/components/wintersurprisespawner.lua#L255-L292)、[基准参数](../../../raw/current/scripts/tuning.lua#L9280-L9283)
2. 生成器筛候选鹿点、有无附近玩家、行走落点、阻挡与结构。若有克劳斯袋，还应用同任务区与距离的条件。找到合格点后生成冬季盛宴树，标记 `is_leif` 并放两类礼物。机关包数量 `n` 为 2～8，另加 `ceil(n × 0.25)` 个普通包，所有包都安装场景。有机关的礼物还混有普通战利品，另加一件已配置的载体并补到至少 4 条记录。生物名优先来自猎犬生成管理器，缺省为 `hound`。[袋与点位筛选](../../../raw/current/scripts/components/wintersurprisespawner.lua#L39-L81)、[候选点与树](../../../raw/current/scripts/components/wintersurprisespawner.lua#L188-L213)、[礼物分组](../../../raw/current/scripts/components/wintersurprisespawner.lua#L89-L119)、[填充](../../../raw/current/scripts/components/wintersurprisespawner.lua#L131-L155)
3. `WrapItems` 逐件保存记录后向原物推送 `wrappeditem`。惊喜树配置的 `giftsurprise` 调用外层礼物的 `MakeJiggle`，外包据记录数选择大小。普通礼物也能装满四项，采用大包外观。由机关启用 `jiggle` 的大包会安装地面抖动回调。拆包延时回调由 `MakeJiggle` 安装，只对带外观变体的大包生效。生成器最后移除原始物品，内容由礼物记录携带。[包装记录与通知](../../../raw/current/scripts/components/unwrappable.lua#L43-L66)、[事件回调](../../../raw/current/scripts/prefabs/giftsurprise.lua#L11-L15)、[普通礼物清单](../../../raw/current/scripts/prefabs/winter_tree.lua#L360-L374)、[大包判定与接线](../../../raw/current/scripts/prefabs/bundle.lua#L240-L268)、[抖动与延时](../../../raw/current/scripts/prefabs/bundle.lua#L155-L189)、[保存后清理](../../../raw/current/scripts/components/wintersurprisespawner.lua#L154-L164)

冬季盛宴蜡烛的 `BADGIFT` 另走一条路径。外包同为 `gift`，装一件已配置 `hound` 的 `giftsurprisenojiggle` 和三件同名垫项，保存记录后移除原物并抛出礼物。这里没有给外包安装惊喜树的场景脚本。[蜡烛打包（Wiki 待建）](../../../raw/current/scripts/prefabs/wintersfeastcandle.lua#L343-L390)

## 打开礼物与读档

- `Unwrap` 先按记录生成物品并恢复存档数据，然后调用该物的掉落回调，再推送 `unwrappeditem`。两种载体的 `unwrappeditem` 都收到 `{bundle, doer}`。机关载体在恢复 `creature` 时重装监听并取消默认移除回调，因此能收到拆包事件。垫项仍执行默认删除。当配置的生物具有 `surprise_spawn` 状态时切入该态。有拆包者且生物挂 `combat` 时，回调只向该组件提交目标建议。[解包顺序](../../../raw/current/scripts/components/unwrappable.lua#L112-L133)、[恢复与替换](../../../raw/current/scripts/prefabs/giftsurprise.lua#L17-L45)
- 读档中恢复了一只独立的已配置载体时，`OnLoadPostPass` 检查它是否由库存持有。未被持有则直接复用机关的拆包替换，入口没有提供拆包者。[读档后置](../../../raw/current/scripts/prefabs/giftsurprise.lua#L38-L51)
- [[reference/prefabs/winter-feast-trees#送礼与惊喜|惊喜树]]周围生成的外包另有 `gift_surprise` 场景脚本。它监听外包的 `unwrapped`，对非抖动礼物还监听 `onpickup`。首次触发时搜索 15 格内的冬季盛宴树或可拆包实体，给标记树与抖动礼物安排随机延时，分别尝试变树精和拆包，随后清除自身场景。单独打包机关只接上内部事件，生成器在外包上另装场景脚本。[场景条件](../../../raw/current/scripts/scenarios/gift_surprise.lua#L1-L33)、[监听清理](../../../raw/current/scripts/scenarios/gift_surprise.lua#L40-L44)、[外包安装](../../../raw/current/scripts/components/wintersurprisespawner.lua#L156-L163)

## 关联机制导航

| 入口 | 关系 | 证据 |
|---|---|---|
| [[reference/prefabs/bundle#打包链主章节|打包纸与包裹]]、[[reference/components/unwrappable]] | `gift` 承接包装记录、外包动画与拆包入口，两个机关都响应拆包，只有原版 `giftsurprise` 注册装包事件。 | [外包回调安装](../../../raw/current/scripts/prefabs/bundle.lua#L408-L415)、[机关事件安装](../../../raw/current/scripts/prefabs/giftsurprise.lua#L30-L35) |
| `inventoryitem` 与存档 | 平时限制拾取且默认落地移除。恢复 `creature` 会重接机关回调。 | [工厂与存读档](../../../raw/current/scripts/prefabs/giftsurprise.lua#L38-L75) |

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。惊喜树机关请求外包抖动，蜡烛坏礼包用无晃动变体，四个同名记录中只有一个配置猎犬。两种载体均在读档后依条件恢复机关。仅静态核对，未实机测试。
- 以 Steam build 26474873 核验注册、名称、地表冬宴季入口、两类外包与垫项、主模拟存读档和换生物链。
- 未运行游戏。未逐种核验猎犬变体状态、多人同时拆包、场景连锁顺序或客户端抖动画面。

返回 [[index/reference/prefabs/containers-documents-decor-index|容器、图纸与室内摆件]]。
