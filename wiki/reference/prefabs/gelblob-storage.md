---
title: "恶液储存箱（gelblob_storage）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "暗影术基座配方产出恶液储存箱套件，制作回收装恶液的空瓶。部署后的设施用单个持物位展示食物，接受符合堆叠规则的追加，入箱暂停腐烂，整叠取出按原状态恢复计时。"
aliases: ["gelblob_storage", "gelblob_storage_kit", "gelblob_storage_kit_placer", "恶液储存箱", "恶液储存箱套件", "食物保鲜", "单叠保鲜"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/gelblob_storage.lua", "prefabutil.lua", "standardcomponents.lua", "components/builder.lua", "components/inventoryitemholder.lua", "components/edible.lua", "components/perishable.lua", "components/stackable.lua", "components/lootdropper.lua", "actions.lua", "componentactions.lua", "entityscript.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 恶液储存箱（gelblob_storage）

## 快速判断

- 职责与适用：固定展示、保鲜一个物品或一叠可兼容堆叠的食物。存入、取出及持物实体由 `inventoryitemholder` 管理。[持物配置](../../../raw/current/scripts/prefabs/gelblob_storage.lua#L195-L213)
- 优先使用：查 [存取和保鲜](#存取和保鲜) 的白名单、拆叠和保存。查 [制作与拆除](#制作与拆除) 的瓶罐回收、锤拆返料。
- 重要副作用：入箱把现有腐烂计时暂停，展示物仍在场景里但关闭直接拾取和点击；空箱状态由取尽或取回触发。[入箱](../../../raw/current/scripts/prefabs/gelblob_storage.lua#L64-L103)、[取尽](../../../raw/current/scripts/prefabs/gelblob_storage.lua#L105-L139)
- 修改边界：`inventoryitemholder` 自身负责存取，暂停腐烂、同步动作文案及可拾取性由箱体回调额外实现。[装配](../../../raw/current/scripts/prefabs/gelblob_storage.lua#L184-L213)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
| --- | --- | --- |
| `gelblob_storage` | `StorageFn` 设障碍、地图图标、动画与网络持物指针，`SetPristine` 后仅主模拟安装持物和锤拆逻辑 | 世界设施。检视状态为持物时 `FULL`。[状态](../../../raw/current/scripts/prefabs/gelblob_storage.lua#L153-L155)、[工厂](../../../raw/current/scripts/prefabs/gelblob_storage.lua#L159-L217) |
| `gelblob_storage_kit` | `MakeDeployableKitItem`，用 `kit` 动画，主模拟安装制作材料回收回调；部署生成箱体并移除套件 | 库存套件，可漂浮，工厂参数未传燃料或堆叠设置。[套件](../../../raw/current/scripts/prefabs/gelblob_storage.lua#L225-L244)、[部署共同工厂](../../../raw/current/scripts/prefabutil.lua#L67-L74)、[库存配置](../../../raw/current/scripts/prefabutil.lua#L120-L135) |
| `gelblob_storage_kit_placer` | `MakePlacer` 用箱体 bank/build 与 `placer` 动画 | 放置预览。[注册](../../../raw/current/scripts/prefabs/gelblob_storage.lua#L222-L229) |

简中 `STRINGS.NAMES.GELBLOB_STORAGE` 为「恶液储存箱」，`GELBLOB_STORAGE_KIT` 为「恶液储存箱套件」。[名称键](../../../raw/current/scripts/languages/chinese_s.po#L345905-L345912)

## 关联机制导航

| 对象 | 使用范围与接线 | 依据 |
| --- | --- | --- |
| `inventoryitemholder`、`takeitem` | 主模拟接受同叠补料，复制持物指针供客户端取物动作判断；显示依靠 Follower 的 `swap_object` 符号 | [[reference/components/inventoryitemholder#关键接口]]、[箱体接线](../../../raw/current/scripts/prefabs/gelblob_storage.lua#L184-L210)、[展示](../../../raw/current/scripts/prefabs/gelblob_storage.lua#L83-L103)、[取物候选](../../../raw/current/scripts/componentactions.lua#L491-L513) |
| `perishable`／`propagator` | 入箱暂停腐烂并关闭物品接受热传播；整叠取尽时按保存状态恢复腐烂，重新允许接受热传播 | [停计时](../../../raw/current/scripts/prefabs/gelblob_storage.lua#L83-L90)、[取出回调](../../../raw/current/scripts/prefabs/gelblob_storage.lua#L116-L139) |
| `lootdropper`、`inspectable`、`workable`、`hauntable` | 主模拟配置锤击工作量 4；`MakeHauntableWork` 只注册返回 false 的 `_hauntempty`，作祟不推进工作；拆除先掉返材，取出展示物，再移除设施 | [组件装配](../../../raw/current/scripts/prefabs/gelblob_storage.lua#L192-L215)、[锤拆](../../../raw/current/scripts/prefabs/gelblob_storage.lua#L35-L48)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |
| 恶液罐、空瓶子 | 制作套件时按实际使用的恶液罐回收空瓶，罐和瓶见[[reference/prefabs/utility-and-throwables|实用与投掷装备]]，小黏块来源与装瓶见[[reference/prefabs/gelblob#缩体抛块装瓶和回吸|恶液]] | [回收映射](../../../raw/current/scripts/prefabs/gelblob_storage.lua#L240-L241)、[回收计数](../../../raw/current/scripts/standardcomponents.lua#L1732-L1764) |

## 存取和保鲜

- 交物要求 `inventoryitem`，并携带至少一个 `edible_` 标签后缀：`GENERIC`、`MEAT`、`VEGGIE`、`SEEDS`、`BERRY`、`RAW`、`GOODIES` 或 `MONSTER`。通常由 `edible` 的主或副食物类型设置标签；持物位已占用时，已有物须可堆叠、未满且与来物相容，无法合并的余量返还操作者库存。[白名单](../../../raw/current/scripts/prefabs/gelblob_storage.lua#L15-L31)、[标签设置](../../../raw/current/scripts/components/edible.lua#L9-L15)、[实际门槛和给入](../../../raw/current/scripts/components/inventoryitemholder.lua#L89-L137)
- 建立展示时记录 `IsPerishing()` 后 `StopPerishing()`，然后令食物可见、关闭点击与拾取并设置跟随。追加合并时跳过重新布置与记录起停状态。合并可能改变已有一叠的鲜度数值，例如 `Perishable:Dilute` 的加权计算；暂停计时本身保留当前鲜度。[给入回调](../../../raw/current/scripts/prefabs/gelblob_storage.lua#L64-L103)、[堆叠中的加权调用](../../../raw/current/scripts/components/stackable.lua#L168-L176)、[余量合并](../../../raw/current/scripts/components/perishable.lua#L227-L235)
- 默认取整叠，持物可拆叠且检测到 `CONTROL_FORCE_STACK` 时提供单件动作；部分取出时箱体回调只播动画，留箱的原叠维持展示与暂停。整叠取出才清同步指针，若回调收到的物品仍有效，按 `_wasperishing` 决定是否重新 `StartPerishing`，并恢复点击、可拾取和传播属性。[取物候选](../../../raw/current/scripts/componentactions.lua#L491-L513)、[单件动作](../../../raw/current/scripts/actions.lua#L3432-L3436)、[拆叠与调用顺序](../../../raw/current/scripts/components/inventoryitemholder.lua#L165-L207)、[宿主回调](../../../raw/current/scripts/prefabs/gelblob_storage.lua#L105-L139)
- 持物组件为有效且可持久化的展示物保存实体记录，读档生成并重新走 `GiveItem`；组件恢复先于宿主的 `OnLoad`，后者按存档恢复真值的 `wasperishing`。鲜度余量由物品自己的 `perishable` 保存。[持物存取档](../../../raw/current/scripts/components/inventoryitemholder.lua#L214-L233)、[加载顺序](../../../raw/current/scripts/entityscript.lua#L2000-L2021)、[宿主存取档](../../../raw/current/scripts/prefabs/gelblob_storage.lua#L141-L149)、[鲜度存档](../../../raw/current/scripts/components/perishable.lua#L388-L405)

## 制作与拆除

- 套件需要 `SHADOWFORGING_TWO`，`nounlock=true`，`station_tag="shadow_forge"` 供站点制作栏过滤；配方为恶液罐 ×3、绝望石 ×5。站点见 [[reference/prefabs/shadow-forge|暗影术基座]]。套件的 `onPreBuilt` 根据本次用料收集恶液罐数量和来源容器，`OnBuiltFn` 回收对应数量的空瓶。部署后才得到带保鲜能力的设施。[配方](../../../raw/current/scripts/recipes.lua#L876)、[套件回收接线](../../../raw/current/scripts/prefabs/gelblob_storage.lua#L240-L241)、[回收结算](../../../raw/current/scripts/standardcomponents.lua#L1698-L1725)、[计数及挂钩](../../../raw/current/scripts/standardcomponents.lua#L1732-L1764)
- 套件配方标记 `no_deconstruction`；结构的返料另有配方，以绝望石 ×5、噩梦燃料 ×4 为基数。锤拆按 50% 向上取整，返绝望石 ×3、噩梦燃料 ×2。最后调用无接取者的 `TakeItem()`，持物若存在则整叠落地。[拆除表](../../../raw/current/scripts/recipes.lua#L1676)、[比例](../../../raw/current/scripts/tuning.lua#L155-L156)、[结算](../../../raw/current/scripts/components/lootdropper.lua#L134-L158)、[按实体配方取料](../../../raw/current/scripts/components/lootdropper.lua#L242-L249)、[锤拆](../../../raw/current/scripts/prefabs/gelblob_storage.lua#L35-L48)、[默认整叠落地](../../../raw/current/scripts/components/inventoryitemholder.lua#L165-L207)

## 常见陷阱与限制

- 模仿展示保鲜时须保留宿主回调；单独安装持物组件只提供存取。取物可能在给予操作者库存时完成堆叠，使传进回调的对象失效，原箱先清整叠的同步条目，再检查对象是否仍有效。[给入和取出回调](../../../raw/current/scripts/prefabs/gelblob_storage.lua#L64-L139)、[库存交付顺序](../../../raw/current/scripts/components/inventoryitemholder.lua#L189-L207)

## 验证记录

- 源码审阅：2026-11-19，Steam buildid 26474873。核验同厂注册、食物筛选与单叠操作、暂停与存档恢复、回收瓶罐和锤击返材。
- 未覆盖各种食物的特殊初始化、反常强制移动和客户端延迟下的表现。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)更新来源行号与显示位置；另按 standardcomponents 空回调复核修正作祟表述（见上）；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/functional-structures-index|功能结构部署包（暂行索引）]]。
