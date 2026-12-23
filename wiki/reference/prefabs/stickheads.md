---
title: "鱼人头与猪头（mermhead、pighead）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "两个世界生成的头杆设施共用满月唤醒、作祟、烧焦与锤拆逻辑。锤拆收尾时若逢满月夜，额外掉一份噩梦燃料。"
aliases: ["mermhead", "pighead", "鱼人头", "猪头", "鱼人头杆", "猪头杆", "满月锤猪头", "满月锤鱼人头", "头杆拆解返料"]
tags: [prefab, event, loot, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/stickheads.lua", "components/worldstate.lua", "components/workable.lua", "components/hauntable.lua", "actions.lua", "components/lootdropper.lua", "standardcomponents.lua", "recipes.lua", "recipe.lua", "tuning.lua", "prefabs/staff_common.lua", "prefabs/flies.lua", "entityscript.lua", "map/rooms/forest/merms.lua", "map/rooms/forest/pigs.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 鱼人头与猪头（mermhead、pighead）

## 快速判断

- 职责与适用：鱼人头与猪头是世界生成的头杆，共用满月、作祟及锤拆逻辑，普通返料按各自配方结算。[世界状态与作祟](../../../raw/current/scripts/prefabs/stickheads.lua#L41-L102) · [两个注册](../../../raw/current/scripts/prefabs/stickheads.lua#L155-L180)
- 优先使用：两者是可作祟、可锤拆的世界设施。要收噩梦燃料，留最后一下锤击到 `TheWorld.state.isfullmoon` 为真时，此时会在常规返料之外生成 1 份。[锤击收尾](../../../raw/current/scripts/prefabs/stickheads.lua#L27-L39) · [满月标志](../../../raw/current/scripts/components/worldstate.lua#L72-L94)
- 重要副作用：月相和作祟都能让头杆进入苏醒动画；拆除的额外掉落只读锤拆结束瞬间的世界满月标志。[月相／作祟](../../../raw/current/scripts/prefabs/stickheads.lua#L48-L102) · [锤拆](../../../raw/current/scripts/prefabs/stickheads.lua#L27-L39)
- 修改边界：共用工厂在主模拟端生成苍蝇 FX，安装满月监听、作祟、锤击与烧焦处理。两注册的正常返料来自各自拆解配方。[工厂](../../../raw/current/scripts/prefabs/stickheads.lua#L104-L180) · [返料表](../../../raw/current/scripts/recipes.lua#L1612-L1613) · [掉落读取](../../../raw/current/scripts/components/lootdropper.lua#L242-L254)

## 注册与构造

| 注册 | 共同与专属构造 | 生成示例 |
|---|---|---|
| 鱼人头 `mermhead` | `create_mermhead` 调用 `create_common("merm_head")`，使用对应的 bank、build 与动画包。[注册](../../../raw/current/scripts/prefabs/stickheads.lua#L155-L180) · [资源](../../../raw/current/scripts/prefabs/stickheads.lua#L1-L9) | 猪人房间配置中有 `mermhead` 数量项，例如 [猪人房间](../../../raw/current/scripts/map/rooms/forest/pigs.lua#L34-L43)。 |
| 猪头 `pighead` | `create_pighead` 调用 `create_common("pig_head")`，使用对应的 bank、build 与动画包。[注册](../../../raw/current/scripts/prefabs/stickheads.lua#L155-L180) · [资源](../../../raw/current/scripts/prefabs/stickheads.lua#L1-L9) | 鱼人房间配置中有 `pighead` 数量项，例如 [鱼人房间](../../../raw/current/scripts/map/rooms/forest/merms.lua#L5-L11)。 |

两者初始化为 `idle_asleep`，共享结构标签和服务器行为。同版简中名称来自 [鱼人头](../../../raw/current/scripts/languages/chinese_s.po#L348119-L348122)、[猪头](../../../raw/current/scripts/languages/chinese_s.po#L349704-L349707)。[初始状态与端分界](../../../raw/current/scripts/prefabs/stickheads.lua#L104-L137)

## 满月、作祟与锤拆

- 创建时订阅并立即读取 `isfullmoon`。该值由常规世界时段是 `night` 且月相为 `full` 决定，源码另设 `iscavefullmoon`。未烧焦头杆随值变化苏醒或入睡，未烧焦挨锤时播放受击，再回到当前苏醒或睡眠对应的动画。[世界状态](../../../raw/current/scripts/components/worldstate.lua#L64-L94) · [即时读取](../../../raw/current/scripts/prefabs/stickheads.lua#L145-L146) · [动画回调](../../../raw/current/scripts/prefabs/stickheads.lua#L41-L62)
- 普通 `HAUNT` 会拒绝带 `haunted` 标签的头杆。通过动作门禁后，头杆回调要求尚未苏醒且未烧焦，成功立即播唤醒动画，4 秒后若仍醒、此时非满月夜且未烧焦则播入睡。回调不给锤击工作量。首次成功后的 5 秒冷却由组件单独计算，第 4 秒回睡时仍不能再次普通作祟，要等组件清除 `haunted` 标签。实体自身存档只写烧焦或燃烧标记，苏醒状态由当前世界状态和临时事件重建。[动作门禁](../../../raw/current/scripts/actions.lua#L3154-L3165) · [作祟及存档](../../../raw/current/scripts/prefabs/stickheads.lua#L64-L102) · [挂接](../../../raw/current/scripts/prefabs/stickheads.lua#L148-L150) · [标签](../../../raw/current/scripts/components/hauntable.lua#L5-L7) · [标签接线](../../../raw/current/scripts/components/hauntable.lua#L32) · [冷却启动](../../../raw/current/scripts/components/hauntable.lua#L88-L104) · [冷却与清除](../../../raw/current/scripts/components/hauntable.lua#L144-L164) · [5 秒配置](../../../raw/current/scripts/tuning.lua#L3055)
- 锤击初始工作量 3，烧焦后由通用结构回调改成 1。最后一击如正在燃烧先灭火，再创建木制坍塌 FX。只要此刻世界 `isfullmoon` 为真，就生成 1 份 `nightmarefuel`，之后处理常规掉落并移除设施。额外掉落没有苏醒或未烧焦的判断。[锤击配置](../../../raw/current/scripts/prefabs/stickheads.lua#L126-L146) · [烧焦工作量](../../../raw/current/scripts/standardcomponents.lua#L52-L70) · [锤击收尾](../../../raw/current/scripts/prefabs/stickheads.lua#L27-L39)

## 锤拆和魔杖返料

锤拆经 `lootdropper` 读取按注册名登记的 `DeconstructRecipe`，常规材料按原量的 50% 逐项向上取整。烧焦按 25% 逐项向上取整且独立有 40% 概率掉 1 木炭，并将鱼人头返料中的 `pondfish` 替换为 `fishmeat_small_cooked`（熟小鱼块）。拆解魔杖走自己的配方返料、移除路径，头杆的满月额外产物在锤击收尾回调内。[拆解表](../../../raw/current/scripts/recipes.lua#L1612-L1613) · [配方类型](../../../raw/current/scripts/recipe.lua#L239-L243) · [锤拆比例](../../../raw/current/scripts/tuning.lua#L155-L156) · [比例结算](../../../raw/current/scripts/components/lootdropper.lua#L134-L160) · [配方与木炭](../../../raw/current/scripts/components/lootdropper.lua#L242-L254) · [烧焦产物替换](../../../raw/current/scripts/components/lootdropper.lua#L415-L445) · [淡水鱼替换值](../../../raw/current/scripts/tuning.lua#L4545) · [熟小鱼块译名](../../../raw/current/scripts/languages/chinese_s.po#L345609-L345612) · [魔杖材料结算](../../../raw/current/scripts/prefabs/staff_common.lua#L637-L673) · [魔杖移除](../../../raw/current/scripts/prefabs/staff_common.lua#L736-L745)

| 注册 | 完好锤拆 | 烧焦锤拆的固定材料 | 拆解魔杖 |
|---|---|---|---|
| `mermhead` | 1 淡水鱼、2 腐烂物、2 树枝 | 1 熟小鱼块、1 腐烂物、1 树枝 | 1 淡水鱼、4 腐烂物、4 树枝 |
| `pighead` | 2 猪皮、2 树枝 | 1 猪皮、1 树枝 | 4 猪皮、4 树枝 |

## 关联机制导航

| 对象 | 作用与边界 | 入口 |
|---|---|---|
| `workable`、`lootdropper`、`inspectable` | 主模拟端挂载。锤击收尾进入掉落结算，检查组件用原版默认入口。 | [[reference/components/workable]] · [[reference/components/lootdropper]] · [[reference/components/inspectable]] · [工作量与收尾](../../../raw/current/scripts/components/workable.lua#L130-L170) · [接线](../../../raw/current/scripts/prefabs/stickheads.lua#L126-L137) |
| `burnable`、`propagator` | 两者用小型燃烧与传播 helper。烧焦用通用结构回调，读档可重演该回调。 | [[reference/components/burnable]] · [[reference/components/propagator]] · [工厂挂载](../../../raw/current/scripts/prefabs/stickheads.lua#L139-L143) · [结构燃烧 helper](../../../raw/current/scripts/standardcomponents.lua#L166-L176) · [保存](../../../raw/current/scripts/prefabs/stickheads.lua#L64-L74) |
| `hauntable`、`worldstate` | 满月事件与作祟各改动画。作祟组件单独维护 5 秒冷却和 `haunted` 标签。 | [[reference/components/hauntable]] · [[reference/components/worldstate]] · [接线](../../../raw/current/scripts/prefabs/stickheads.lua#L145-L150) · [冷却启动](../../../raw/current/scripts/components/hauntable.lua#L99-L104) · [标签清除](../../../raw/current/scripts/components/hauntable.lua#L144-L164) |
| `flies`、`collapse_small` | 服务器生成联网苍蝇 FX，`SpawnChild` 同时登记 Lua 子对象和引擎父子关系，头杆移除时清理子对象；锤拆另在原地创建木制坍塌 FX。 | [[reference/prefabs/collapse_big]] · [宿主生成](../../../raw/current/scripts/prefabs/stickheads.lua#L126-L137) · [苍蝇源码](../../../raw/current/scripts/prefabs/flies.lua#L38-L72)（Wiki 待建） · [SpawnChild](../../../raw/current/scripts/entityscript.lua#L896-L911) · [AddChild](../../../raw/current/scripts/entityscript.lua#L921-L935) · [子对象清理](../../../raw/current/scripts/entityscript.lua#L1787-L1792) · [坍塌](../../../raw/current/scripts/prefabs/stickheads.lua#L27-L39) |
| 返料物品与 `greenstaff` | 鱼、腐烂物、猪皮以及满月额外产物各有物品页，魔杖通过 `spellcaster` 绑定独立拆解回调。 | [[reference/prefabs/freshwater-fish#数值与消费端]] · [[reference/prefabs/spoiled-food]] · [[reference/prefabs/pigskin#猪类掉落实况]] · [[reference/prefabs/nightmare-fuel]] · [[reference/prefabs/staffs]] · [魔杖绑定](../../../raw/current/scripts/prefabs/staff_common.lua#L786-L792) |

## 验证记录

- 源码审阅：核对双注册、官译、房间生成示例、宿主与苍蝇清理、满月与作祟、烧焦和两条返料路径。
- 未覆盖：完整世界布局枚举、动画资源内容及游戏实测的满月切换边界。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-settlements-index|聚落与巢穴设施]]。
