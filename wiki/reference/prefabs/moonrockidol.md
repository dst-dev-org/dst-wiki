---
title: "月岩雕像（moonrockidol）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "prefabs/moonrockidol.lua 单注册的角色重塑钥匙：紫宝石＋月岩在天体球旁合成，靠近月岩天体传送门会亮起并换图，交给月亮石交易位（moontrader）触发角色重塑（尝试卸下并丢弃随身物品，主格跳过诅咒物，丢弃函数仍检查锁槽。入口也处理随从的库存、容器或插槽，角色监听和旧玩家删除另影响随从去向）。"
aliases: ["moonrockidol", "月岩雕像", "Moon Rock Idol", "月石像", "moonportalkey"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/moonrockidol.lua", "prefabs/multiplayer_portal.lua", "prefabs/player_common.lua", "prefabs/wendy.lua", "prefabs/waxwell.lua", "prefabs/wx78.lua", "prefabs/wx78_shadowdrone_harvester.lua", "components/inventory.lua", "components/playerspawner.lua", "components/follower.lua", "components/leader.lua", "components/petleash.lua", "components/moonrelic.lua", "components/moontrader.lua", "componentactions.lua", "stategraphs/SGwilson.lua", "recipes.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 月岩雕像（moonrockidol）

## 快速判断

- 职责与适用：`prefabs/moonrockidol.lua` 单注册 1 件 item（官方简中"月岩雕像"，[chinese_s.po L348455-L348457](../../../raw/current/scripts/languages/chinese_s.po#L348455-L348457)），是天体传送门的"钥匙"（`multiplayer_portal_moonrock`，官方名 [po L348760-L348762](../../../raw/current/scripts/languages/chinese_s.po#L348760-L348762)）：靠近门口会感应亮起，交出去则触发玩家角色重塑（reroll）。
- 优先使用：查"怎么触发重选角色"看"交给传送门"一节；查门口亮起／换图表现看"传送门感应"；做自定义 reroll 道具按本页组件配置抄。
- 重要副作用：交给传送门后**玩家本体被删除重建**（`ms_playerdespawnanddelete`），主动栏和装备栏逐件尝试丢弃，主格跳过诅咒物与锁槽物本体（见「交给传送门」）。当前随从的库存或容器会收到弃物调用，插槽物会被弹出。角色监听可移除随从（如阿比盖尔、影子仆人），其余直接跟随的普通随从在旧玩家离场时解除跟随。旧玩家移除时还会清除仍由其 `petleash` 登记的宠物。雕像本身被消耗。
- 修改边界：传送门本体（建造、三阶段、`CELESTIAL_PORTAL_BUILT` 世界标签）与重选角色的完整存读档协议只在消费所需范围内描述；`moontrader` 收礼目标本 build 内唯一（天体传送门，见"常见陷阱与限制"），不存在其他月岩交易目标。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `moonrockidol` | `fn()`：Transform＋AnimState＋Network → `MakeInventoryPhysics` → bank/build `moonrock_idol` 播 `idle` → 标签 `moonportalkey`／`donotautopick` → SetPristine → 非 master 返回 → master 挂 inspectable／inventoryitem／moonrelic 并接线。 | item；`assets` 含 `INV_IMAGE moonrockidolon`（感应态库存图）；无 SG／Brain、无皮肤分支。[工厂 L63-L101](../../../raw/current/scripts/prefabs/moonrockidol.lua#L63-L101)、[资源 L1-L5](../../../raw/current/scripts/prefabs/moonrockidol.lua#L1-L5)、[注册 L103](../../../raw/current/scripts/prefabs/moonrockidol.lua#L103) |

master 段组件：`inspectable`；`inventoryitem` + `SetSinks(true)`（落水沉没，[L86-L87](../../../raw/current/scripts/prefabs/moonrockidol.lua#L86-L87)）；`moonrelic`——空标记组件，唯一职责是让 `componentactions` 的 `moonrelic` 分支把 GIVE 动作收集出来（[moonrelic.lua L1-L5](../../../raw/current/scripts/components/moonrelic.lua#L1-L5)、[componentactions.lua L1519-L1523](../../../raw/current/scripts/componentactions.lua#L1519-L1523)：目标带 `moontrader` 标签且骑乘状态除外）。`MakeHauntableLaunch` 后监听 `onputininventory`／`ondropped`／`ms_moonportalproximity`，并设 `OnBuiltFn = onbuilt`（[L91-L98](../../../raw/current/scripts/prefabs/moonrockidol.lua#L91-L98)）。

## 传送门感应（表现层）

- 触发方是门不是雕像：`multiplayer_portal_moonrock`（月岩天体传送门）每 1 秒对 8 距离内带 `moonportalkey` 标签的实体 `PushEvent("ms_moonportalproximity", {instant})`，wake 时立即推一次（[multiplayer_portal.lua L340-L353](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L340-L353)）；该门在地表世界才挂 `moonportal` 标签与感应任务，洞穴分支不建（[L312-L330](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L312-L330)、[L404-L411](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L404-L411)）。
- 雕像反应（[onmoonportalproximity L43-L53](../../../raw/current/scripts/prefabs/moonrockidol.lua#L43-L53)）：事件到来时取消旧计时、库存图切为 `moonrockidolon`、不持有时播 `idol_pre`→`idol_loop` 并给 LightOverride 0.2（instant 参数为真则直接跳 loop）；1.05 秒内没有新事件即回 `idle` 并还原库存图（[onproximitytimeout L35-L41](../../../raw/current/scripts/prefabs/moonrockidol.lua#L35-L41)）。放进口袋（`onputininventory`）立即转暗。
- `moonrockidolon` 只是库存图名：`STRINGS.NAMES.MOONROCKIDOLON` 无键（po 定向检索无命中），显示名不随感应态变化。
- 刚建造时也感应：`onbuilt` 在 8 距离内找到 `moonportal` 标签实体就直接走 instant 亮起（[L55-L61](../../../raw/current/scripts/prefabs/moonrockidol.lua#L55-L61)）。

## 交给传送门（角色重塑）

- **动作入口**：雕像的 `moonrelic` 组件＋门的 `moontrader` 标签凑出 GIVE 动作（[componentactions.lua L1519-L1523](../../../raw/current/scripts/componentactions.lua#L1519-L1523)）；对带 `moonportal` 标签的门交给带 `moonportalkey` 标签的物品时，玩家 SG 走 `dochannelaction`（施法式长动作）而非普通 give（[SGwilson.lua L1269-L1278](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1269-L1278)）。
- **收礼门禁**（[multiplayer_portal.lua L355-L362](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L355-L362)）：物品必须带 `moonportalkey` 标签；门在洞穴时拒绝（`NOMOON`）。
- **收下即重塑**（[moonrock_onaccept L364-L389](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L364-L389)）：给者 `PushEvent("ms_playerreroll")`——角色监听各自清理自己的世界遗留物：温蒂的阿比盖尔进消散态并在 25 帧后移除（[wendy.lua L176-L189](../../../raw/current/scripts/prefabs/wendy.lua#L176-L189)、监听接线 [L425-L426](../../../raw/current/scripts/prefabs/wendy.lua#L425-L426)），麦斯威尔解散影子仆人（[waxwell.lua L140-L149](../../../raw/current/scripts/prefabs/waxwell.lua#L140-L149)、[L314](../../../raw/current/scripts/prefabs/waxwell.lua#L314)）；玩家 `socketholder` 的插槽物全部弹出抛投（[player_common.lua L1113-L1120](../../../raw/current/scripts/prefabs/player_common.lua#L1113-L1120)）。随后按对象分步：
  - **主库存**：`inventory:DropEverything()`（[multiplayer_portal.lua L366-L368](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L366-L368)）。主动使用栏与装备栏逐件调用 `DropItem`，两段循环自身不筛 `curseditem` 或 `islockedinslot`（[inventory.lua L1878-L1881](../../../raw/current/scripts/components/inventory.lua#L1878-L1881)、[L1911-L1916](../../../raw/current/scripts/components/inventory.lua#L1911-L1916)）。底层 `DropItem` 在整件丢弃时仍拒绝 `islockedinslot`（[锁槽门禁](../../../raw/current/scripts/components/inventory.lua#L721-L733)）。主格循环里带 `curseditem` 组件的物品整件跳过不落地，`islockedinslot` 锁槽物本体不落地——是容器的只倒出内容、本体留在库存（[inventory.lua L1885-L1904](../../../raw/current/scripts/components/inventory.lua#L1885-L1904)）。
  - **随从（入口处理物品）**：遍历当时仍在 `leader.followers` 中的实体。有 `inventory` 就调用它的 `DropEverything`，否则有 `container` 才调用容器的 `DropEverything`，实际弃物受各组件门禁约束。有 `socketholder` 时另将插槽物弹出抛投（[multiplayer_portal.lua L370-L385](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L370-L385)）。
  - **随从实体的去向**：角色监听如上移除自己的随从；仍直接跟随旧玩家的普通随从在旧玩家 despawn 时经 `leader:RemoveAllFollowers()` 解除跟随——删除链先 `player:OnDespawn`（内调 RemoveAllFollowers，[player_common.lua L1468-L1469](../../../raw/current/scripts/prefabs/player_common.lua#L1468-L1469)）再 `player:Remove()`（[playerspawner.lua L83](../../../raw/current/scripts/components/playerspawner.lua#L83)、[L97](../../../raw/current/scripts/components/playerspawner.lua#L97)），`Leader:RemoveFollower` 末尾 `SetLeader(nil)`（[leader.lua L170-L187](../../../raw/current/scripts/components/leader.lua#L170-L187)），随从实体留在世界；follower 组件对 leader 注册的 onremove 监听（[follower.lua L330](../../../raw/current/scripts/components/follower.lua#L330)、[L35-L37](../../../raw/current/scripts/components/follower.lua#L35-L37)）在 `SetLeader(nil)` 时先被注销（[L305](../../../raw/current/scripts/components/follower.lua#L305)），只是 leader 未走 despawn 链被直接移除时的兜底。**petleash 宠物不在此列**：玩家的 petleash 宠物在玩家实体移除时经组件 `OnRemoveEntity = DespawnAllPets` 逐宠清除（[petleash.lua L315](../../../raw/current/scripts/components/petleash.lua#L315)、DespawnPet [L242-L250](../../../raw/current/scripts/components/petleash.lua#L242-L250)），player_common 把 `ondespawnfn` 设为 `OnDespawnPet`——特效后 `pet:Remove()`（[player_common.lua L2811](../../../raw/current/scripts/prefabs/player_common.lua#L2811)、[L1522-L1527](../../../raw/current/scripts/prefabs/player_common.lua#L1522-L1527)）；双挂 petleash 与 follower 的宠物同样被删而非留在世界，如 WX-78 技能树影子无人机（petleash 附着 [wx78_shadowdrone_harvester.lua L39](../../../raw/current/scripts/prefabs/wx78_shadowdrone_harvester.lua#L39)、自带 follower [L155-L157](../../../raw/current/scripts/prefabs/wx78_shadowdrone_harvester.lua#L155-L157)），wx78 的 reroll 监听 `OnDeath` 不清理它（[wx78.lua L806](../../../raw/current/scripts/prefabs/wx78.lua#L806)、[L361-L371](../../../raw/current/scripts/prefabs/wx78.lua#L361-L371)），重选后无人机被移除。
  - **旧会话**：`SaveForReroll()` 存快照后推 `ms_playerdespawnanddelete`（[L387-L388](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L387-L388)），playerspawner 在变色任务后 `PlayerRemove` 删除玩家实体并删除会话（[playerspawner.lua L81-L97](../../../raw/current/scripts/components/playerspawner.lua#L81-L97)、[L151-L153](../../../raw/current/scripts/components/playerspawner.lua#L151-L153)、[L211-L213](../../../raw/current/scripts/components/playerspawner.lua#L211-L213)）。
  - **快照还原与取消路径**：快照由门保存，玩家下次入场在 `ms_newplayerspawned` 里 `LoadForReroll` 还原（[L413-L420](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L413-L420)）；未完成 despawn 就重新加入时 `ms_playerjoined` 直接清掉该玩家快照（[L422-L425](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L422-L425)）。实现细节（存哪些字段、如何选新角色）归传送门页，本页只证"雕像触发"这一步。

## 获得路径与配方

- **配方**：月岩 1＋紫宝石 1，`TECH.CELESTIAL_ONE`，`nounlock`（[recipes.lua L832](../../../raw/current/scripts/recipes.lua#L832)）。CELESTIAL 树来自天体宝球（[[reference/prefabs/moonrockseed]]）或月石祭坛；除此之外全 scripts 未检索到其他生成点。

## 常见陷阱与限制

- **边界：感应亮起不代表能交**：洞穴里 `multiplayer_portal_moonrock` 不挂 `moontrader` 收礼回调之外的部分（`moonportal` 标签、感应任务、fx 都不建，[L404-L411](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L404-L411)），且收礼测试直接拒洞穴（`NOMOON`）——雕像在洞穴门口不会亮起，也不会被接受。
- **边界：GIVE 门禁在门的组件里**：`moonrelic` 只是动作收集标记；真正能收下的是装了 `moontrader` 组件并配置 `SetCanAcceptFn` 的实体（[multiplayer_portal.lua L400-L402](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L400-L402)、[moontrader.lua L1-L41](../../../raw/current/scripts/components/moontrader.lua#L1-L41)）。本 build 内 `moontrader` 标签与组件的持有者只有天体传送门一处（pristine 标签 [multiplayer_portal.lua L325](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L325)、组件挂载 [L400](../../../raw/current/scripts/prefabs/multiplayer_portal.lua#L400)、组件构造加标签 [moontrader.lua L7](../../../raw/current/scripts/components/moontrader.lua#L7)），GIVE 动作目标唯一，不存在误交给其他 moontrader 实体的路径。
- **边界：`donotautopick`**：雕像不被自动拾取（如沃姆伍德触手/自动捡取类），需要手动拿（[L77](../../../raw/current/scripts/prefabs/moonrockidol.lua#L77)）。

## 验证记录

- 源码审阅：2026-11-17，steam-buildid:26474873。`prefabs/moonrockidol.lua` 全文（103 行）；`multiplayer_portal.lua` 的 moonportal/moontrader/感应任务/收礼/快照还原段（L307-L427）与注册表（L456-L458）；重塑弃置链（`ms_playerreroll` 角色清理、`inventory:DropEverything` 的诅咒物／锁槽物分支、随从容器处理、随从去向收口——despawn 解跟随链与 petleash `OnRemoveEntity` 清宠、playerspawner 会话删除与快照清回）；`moonrelic`／`moontrader` 组件全文；componentactions moonrelic 分支；SGwilson GIVE 分支；recipes 832 行与月门建造材料行（L1522）；po 名称键与 `MOONROCKIDOLON` 缺键检索；`moontrader` 标签持有者封闭检索（仅 multiplayer_portal.lua L325/L400 与组件构造 L7）。未核验：`SaveForReroll`／`LoadForReroll` 的具体存档字段、玩家重选角色的完整 UI 流程。
- 名称核验：`MOONROCKIDOL`＝月岩雕像（msgctxt 精确命中，[chinese_s.po L348455-L348457](../../../raw/current/scripts/languages/chinese_s.po#L348455-L348457)）；派发工作名"月石像"与实显不符，已进 aliases；[[reference/prefabs/moonrocknugget]] 的配方清单现与本页同一实显"月岩雕像"。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[reference/prefabs/moonrockseed|天体宝球]]、[[reference/prefabs/mooneye|月眼]]、[[reference/prefabs/moonrockcrater|带孔月岩]]、[[reference/prefabs/moonrocknugget|月岩]]、[[index/reference/prefabs/moon-island-index|月岛主题索引]]、[[index/reference/prefabs/vault-celestial-hermit-index|宝库、天体、隐士与解锁道具（暂行索引）]]。
