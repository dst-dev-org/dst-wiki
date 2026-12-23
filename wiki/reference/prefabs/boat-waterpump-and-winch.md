---
title: "消防泵与夹夹绞盘（waterpump、winch）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "消防泵在船上持续操作时向失火物附近发射水弹，按实际落点灭火。夹夹绞盘按线长和距离打捞，从水下载体取回原物，提爪后可取走或卸下物品。含偷盗绞盘皮肤。"
aliases: ["waterpump", "waterpump_placer", "消防泵", "winch", "winch_placer", "夹夹绞盘", "绞盘", "消防泵怎么灭火", "绞盘怎么打捞", "绞盘怎么卸货", "underwater_salvageable", "水下打捞载体", "winch_pirate"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/waterpump.lua", "prefabs/winch.lua", "prefabs/waterprojectiles.lua", "components/wateryprotection.lua", "components/winch.lua", "components/winchtarget.lua", "components/submersible.lua", "components/shelf.lua", "components/map.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwinch.lua", "recipes.lua", "recipe.lua", "simutil.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/underwater_salvageable.lua", "components/inventory.lua", "components/treasuremarked.lua", "components/messagebottlemanager.lua", "components/retrofitforestmap_anr.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "components/builder.lua", "components/playercontroller.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 消防泵与夹夹绞盘（waterpump、winch）

## 快速判断

- 消防泵在持续操作期间逐轮排水弹。排程要求泵有平台，真正发射时泵的位置还须避开可见陆地。水弹在实际落点周围 3 单位灭火。
- 夹夹绞盘在平台上放线，下降途中按线长检查首个目标的正深度。到底时，空爪可直接尝试打捞首个目标。搜索以绞盘为中心，收爪后才开放取物。地上激活只切换爪位。

## 建造与锤拆

两件配方都以对应的 `_placer` 预览直接部署，最小建筑间距为 1.5，均采用可通行陆地或合格平台的默认部署检查。消防泵在航海一级用 2 木板和 1 条口水鱼制成。夹夹绞盘配方标为 `TECH.LOST`，材料为 2 木板、1 石砖和 2 绳子。[recipes.lua L621-L624](../../../raw/current/scripts/recipes.lua#L621-L624)、[recipe.lua L143-L148](../../../raw/current/scripts/recipe.lua#L143-L148)、[map.lua L44-L66](../../../raw/current/scripts/components/map.lua#L44-L66)、[map.lua L624-L642](../../../raw/current/scripts/components/map.lua#L624-L642)、[简中口水鱼](../../../raw/current/scripts/languages/chinese_s.po#L349345-L349347)

两件都需 3 点锤拆工作量。完成时若还能取得所在平台，就向该平台发中型漏点请求。实际船体处理见 [[reference/prefabs/boat#漏水生成与修补接入|船体漏点]]。[waterpump.lua L20-L30](../../../raw/current/scripts/prefabs/waterpump.lua#L20-L30)、[waterpump.lua L258-L263](../../../raw/current/scripts/prefabs/waterpump.lua#L258-L263)、[winch.lua L57-L71](../../../raw/current/scripts/prefabs/winch.lua#L57-L71)、[winch.lua L511-L523](../../../raw/current/scripts/prefabs/winch.lua#L511-L523)

## 消防泵

`waterpump` 的简中名为「消防泵」。同厂的 `waterpump_placer` 是部署预览。[注册与预览](../../../raw/current/scripts/prefabs/waterpump.lua#L307-L308)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L354660-L354662)

### 操作、选点与落地灭火

1. 右键「抽取」调用 `channelable`。起手动画和后续每轮循环动画结束时，若泵仍有平台，排 7 帧后发射。停止操作会取消待发射任务，烧毁会清掉操作组件。放在可见陆地上也能操作，发射时遇可见陆地会直接跳过。[componentactions.lua L254-L261](../../../raw/current/scripts/componentactions.lua#L254-L261)、[简中抽取](../../../raw/current/scripts/languages/chinese_s.po#L1885-L1887)、[actions.lua L4298-L4310](../../../raw/current/scripts/actions.lua#L4298-L4310)、[waterpump.lua L65-L75](../../../raw/current/scripts/prefabs/waterpump.lua#L65-L75)、[waterpump.lua L77-L85](../../../raw/current/scripts/prefabs/waterpump.lua#L77-L85)、[waterpump.lua L176-L207](../../../raw/current/scripts/prefabs/waterpump.lua#L176-L207)、[waterpump.lua L247-L254](../../../raw/current/scripts/prefabs/waterpump.lua#L247-L254)
2. 发射时搜泵周围 7.5 单位，取搜索返回的第一个带 `fire` 或 `smolder` 的候选。候选排除玩家、怪物、已烧毁物、表现实体、装饰、不可点击物与暂不在场的实体。找不到时，按随机方向和距离选落点。[waterpump.lua L77-L107](../../../raw/current/scripts/prefabs/waterpump.lua#L77-L107)、[tuning.lua L5618-L5623](../../../raw/current/scripts/tuning.lua#L5618-L5623)
3. 水弹按实际命中位置扩散，范围为 3 单位，起火或闷烧的可燃物才执行灭火。扩散独立排除 `FX`、`DECOR`、`INLIMBO`、`burnt`、`player` 与 `shadow_fire`。同一次扩散也尝试给范围内适用实体和命中处土壤加潮湿。[waterprojectiles.lua L339-L369](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L339-L369)、[wateryprotection.lua L1-L12](../../../raw/current/scripts/components/wateryprotection.lua#L1-L12)、[wateryprotection.lua L21-L50](../../../raw/current/scripts/components/wateryprotection.lua#L21-L50)、[tuning.lua L2956](../../../raw/current/scripts/tuning.lua#L2956)

## 夹夹绞盘

`winch` 的简中名为「夹夹绞盘」。同厂的 `winch_placer` 是部署预览。激活检查 `winch_ready`，有平台时放线，无平台时切换地面爪位。[注册与预览](../../../raw/current/scripts/prefabs/winch.lua#L546-L547)、[简中名称](../../../raw/current/scripts/languages/chinese_s.po#L354840-L354842)、[winch.lua L251-L266](../../../raw/current/scripts/prefabs/winch.lua#L251-L266)、[SGwinch.lua L24-L86](../../../raw/current/scripts/stategraphs/SGwinch.lua#L24-L86)

### 偷盗绞盘皮肤

Steam build 26797476 的 `winch_pirate`（偷盗绞盘）是 `winch` 的 `type = "item"` 皮肤。绞盘走直接建造路径，制作预览以所选皮肤生成 `winch_placer`，主模拟建造以配方产物及构建参数生成 `winch`。皮肤回调允许 placer 执行，其他实体在主模拟用 `winch_pirate` 设置外观、以原版 `boat_winch` 为回退，脚下平台、打捞和收爪仍由原设施处理。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L18576-L18585) · [宿主表](../../../raw/current/scripts/prefabskins.lua#L2624-L2627) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L413795-L413797) · [配方](../../../raw/current/scripts/recipes.lua#L621) · [预览](../../../raw/current/scripts/components/playercontroller.lua#L1551-L1568) · [建造](../../../raw/current/scripts/components/builder.lua#L717-L729) · [换肤](../../../raw/current/scripts/prefabskin.lua#L696-L708)

### 放线与打捞

绞盘按自身脚下海洋地皮确定放线深度。有地皮信息时有效深度至少 2.8，没有地皮信息则返回 0。下放速度为每秒 2 线长单位，空爪上升为 1.8，载物上升为 1.1。[winch.lua L29-L39](../../../raw/current/scripts/prefabs/winch.lua#L29-L39)、[winch.lua L205-L230](../../../raw/current/scripts/prefabs/winch.lua#L205-L230)、[winch 组件 L203-L218](../../../raw/current/scripts/components/winch.lua#L203-L218)、[tuning.lua L5511-L5521](../../../raw/current/scripts/tuning.lua#L5511-L5521)

- **下降途中**每帧在绞盘周围 2.5 单位取搜索返回的首个可见 `winchtarget`。仅在该目标的 `depth` 为正且线长已达到该值时尝试打捞，随后移除目标并开始回升。首个目标不符合条件时，本帧不继续检查其他目标。可捞深度为 2 的例子见 [[reference/prefabs/oceanfishableflotsam#绞盘打捞水中形态|海洋浮物]]。[winch.lua L169-L189](../../../raw/current/scripts/prefabs/winch.lua#L169-L189)、[winch.lua L205-L217](../../../raw/current/scripts/prefabs/winch.lua#L205-L217)、[simutil.lua L31-L42](../../../raw/current/scripts/simutil.lua#L31-L42)
- **落到底部**时，空爪且绞盘仍在平台才按相同半径搜索。找到首个可见 `winchtarget` 就尝试打捞，不检查 `depth`。组件默认深度为 `-1`，表示使用所在处海洋深度。两路都会移除已尝试打捞的目标，只有返回实物时才收进单槽库存并向物品发 `on_salvaged`。只有底部捞到实物才给船 1 秒拖曳并等 0.45 秒回升。空爪捞空则等 0.3 秒。捞空时还可在 4.5 单位内另查 `underwater_salvageable`，最近操作者仍有效、有讲话组件且与绞盘的当前平台取值相同时才报失手（均无平台也符合该项检查）。[winch.lua L29-L39](../../../raw/current/scripts/prefabs/winch.lua#L29-L39)、[winch.lua L77-L96](../../../raw/current/scripts/prefabs/winch.lua#L77-L96)、[winch.lua L127-L167](../../../raw/current/scripts/prefabs/winch.lua#L127-L167)、[winch.lua L518-L523](../../../raw/current/scripts/prefabs/winch.lua#L518-L523)、[winchtarget.lua L1-L8](../../../raw/current/scripts/components/winchtarget.lua#L1-L8)、[winchtarget.lua L19-L34](../../../raw/current/scripts/components/winchtarget.lua#L19-L34)

### 水下打捞载体

`underwater_salvageable` 是单独注册的联网实体。共同初始化设水下动画层和 `NOCLICK`、`NOBLOCK`、`winchtarget`、`underwater_salvageable` 标签。主模拟设置默认深度的 `winchtarget`、可挂藏宝标记的 `treasuremarked` 和单格 `inventory`，库存允许收下通常不能放入容器的物品。普通沉底由 `submersible:MakeSunken` 检查落点、生成载体并放入原物。原物取回后的开启或采掘逻辑见 [[reference/prefabs/treasurechest#沉底宝箱|沉底宝箱]]、[[reference/prefabs/shell_cluster|贝壳堆]]。[注册](../../../raw/current/scripts/prefabs/underwater_salvageable.lua#L78) [显示与标签](../../../raw/current/scripts/prefabs/underwater_salvageable.lua#L31-L61) [主模拟装配](../../../raw/current/scripts/prefabs/underwater_salvageable.lua#L64-L73) [沉底入口](../../../raw/current/scripts/components/submersible.lua#L181-L195) [库存限制](../../../raw/current/scripts/components/inventory.lua#L231-L238) [默认深度](../../../raw/current/scripts/components/winchtarget.lua#L1-L9)

原厂沿用 `depth = -1`，因此由绞盘的到底路径打捞。`Salvage` 会先把原物的 `force_no_repositioning` 清为 `false`，载体回调只返回第 1 槽物品。绞盘将物品交入自身库存、发送 `on_salvaged` 后移除载体。载体另监听失物事件并安排零延迟移除。[取原物与清标志](../../../raw/current/scripts/components/winchtarget.lua#L19-L34) [返回库存与延迟清理](../../../raw/current/scripts/prefabs/underwater_salvageable.lua#L18-L26) [到底转移](../../../raw/current/scripts/prefabs/winch.lua#L127-L146) [下降门禁](../../../raw/current/scripts/prefabs/winch.lua#L169-L187)

通常随载体保存槽内可持久化的物品记录，读档按槽恢复。瓶中信藏宝走原物的 `on_submerge` 才打开挂在载体下的藏宝标记，组件保存标记开关并在读档后重建。旧档若进入沉物位置修正分支，会先取回槽中原物并在旧点重试 `OnLanded`，再移除旧载体。[库存存档](../../../raw/current/scripts/components/inventory.lua#L192-L206) [按槽恢复](../../../raw/current/scripts/components/inventory.lua#L293-L304) [藏宝接线](../../../raw/current/scripts/components/messagebottlemanager.lua#L148-L156) [注册原物事件](../../../raw/current/scripts/components/messagebottlemanager.lua#L207-L213) [挂标记](../../../raw/current/scripts/components/treasuremarked.lua#L1-L11) [标记存读](../../../raw/current/scripts/components/treasuremarked.lua#L24-L35) [位置修正](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L518-L545) [旧档分支](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L1540-L1543)

### 取物、卸下与读档

- 收爪后有货才开放取物和右键「扔到海里」。要装重物，先把它装备到身体槽。右键候选要求该物品带 `heavy`，且绞盘带 `can_use_heavy`、`inactive`，并符合未燃烧、未烧毁、地面爪未放下及无可取物的条件。提交时复查身体槽、绞盘的 `can_use_heavy` 和同一过滤条件，再把重物装到爪上。选卸货后先关闭取物，14 帧后掉下物品。绞盘仍在平台时，会给物品发 `onsink`，若物品带 `submersible`，还会尝试按绞盘位置沉水。此处须是海洋地皮且没有可见陆地，成功生成水下打捞物后才把物品放入其中。[winch.lua L191-L203](../../../raw/current/scripts/prefabs/winch.lua#L191-L203)、[winch.lua L340-L380](../../../raw/current/scripts/prefabs/winch.lua#L340-L380)、[winch.lua L45-L55](../../../raw/current/scripts/prefabs/winch.lua#L45-L55)、[submersible.lua L181-L195](../../../raw/current/scripts/components/submersible.lua#L181-L195)、[map.lua L105-L109](../../../raw/current/scripts/components/map.lua#L105-L109)、[shelf.lua L1-L19](../../../raw/current/scripts/components/shelf.lua#L1-L19)、[装载候选](../../../raw/current/scripts/componentactions.lua#L425-L432)、[装载提交](../../../raw/current/scripts/actions.lua#L5574-L5586)、[componentactions.lua L791-L795](../../../raw/current/scripts/componentactions.lua#L791-L795)、[componentactions.lua L980-L984](../../../raw/current/scripts/componentactions.lua#L980-L984)、[简中扔到海里](../../../raw/current/scripts/languages/chinese_s.po#L2300-L2302)、[actions.lua L5564-L5585](../../../raw/current/scripts/actions.lua#L5564-L5585)
- 未烧毁的绞盘读档先从恢复的库存重挂货架，再检查此时所在平台。若仍有平台，保存的回升状态直接完成收爪，保存的下降状态直接走到底回调，静止但线长大于 0 时重新开始收线。若无平台，保留已恢复的地面放爪状态，其余直接收爪。[winch.lua L383-L399](../../../raw/current/scripts/prefabs/winch.lua#L383-L399)、[winch.lua L402-L406](../../../raw/current/scripts/prefabs/winch.lua#L402-L406)、[winch.lua L426-L444](../../../raw/current/scripts/prefabs/winch.lua#L426-L444)、[winch 组件 L51-L64](../../../raw/current/scripts/components/winch.lua#L51-L64)、[winch 组件 L86-L96](../../../raw/current/scripts/components/winch.lua#L86-L96)

## 验证记录

- 整页基线 Steam build 26474873，核对普通注册、简中名称、配方、持续操作发射、灭火落点、打捞与卸货。“偷盗绞盘皮肤”按 Steam build 26797476 定向核对注册、译名、配方预览与换肤。
- `水下打捞载体` 按 Steam build 26797476 局部核对工厂、沉底、打捞转移、库存存读、藏宝标记和旧档位置修正。简中名称表未命中该载体的精确名称键。
- 范围包括本体脚下平台与地形的分支。水弹外观、全量可打捞对象及不同船体对漏点请求的处理另见对应实体。
- 未在游戏内实测动作、动画、联机延迟或读档。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-water-and-passage-index|水域、船具与通道]]。
