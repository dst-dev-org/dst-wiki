---
title: "舒适的兔人（cozy_bunnyman）"
created: "2026-11-20"
updated: "2026-12-20"
type: prefab
summary: "兔年神龛供奉胡萝卜后安排舒适的兔人出土。交挑战手套会选择最近的已登记擂台，取枕与抵达由 Brain 和状态图后续处理。"
aliases: ["cozy_bunnyman", "舒适的兔人", "Cozy Bunnyman", "兔年神龛出兔", "挑战手套邀请兔人", "兔人枕头大战"]
tags: [prefab, creature, ai]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/cozy_bunnyman.lua", "prefabs/yotr_rabbitshrine.lua", "prefabs/yotr_fightring.lua", "brains/cozy_bunnymanbrain.lua", "stategraphs/SGcozy_bunnyman.lua", "components/trader.lua", "components/inventory.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 舒适的兔人（cozy_bunnyman）

## 快速判断

- **职责与适用**：兔年神龛生成的世界角色，拥有独立的 Brain 和状态图。玩家可向它交付[[reference/prefabs/yotr-token|挑战手套]]邀请它去[[reference/prefabs/yotr_fightring_torch#擂台套装与钟|枕头大战坑]]。接收手套时只登记擂台并设置取枕标记，抵达和开赛各有后续条件。[邀请回调](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L75-L134)、[擂台开赛](../../../raw/current/scripts/prefabs/yotr_fightring.lua#L890-L917)
- **优先入口**：查官方获取途径看[神龛供奉与生成](#神龛供奉与生成)，查邀请失败和已收手套看[挑战手套与抵达](#挑战手套与抵达)。枕头与装备注册见[[reference/prefabs/role-tools|角色与活动专用工具]]。

## 注册与构造

| 注册名 | 工厂与初始化分界 | 名称与行为 |
| --- | --- | --- |
| `cozy_bunnyman` | `fn` 公共段建有网络的兔人实体，挂外观、标签和对话组件；`SetPristine` 后主模拟安装库存、食性、战斗、交易、睡眠、归家与事件监听，最后安装 `cozy_bunnymanbrain` 和 `SGcozy_bunnyman` | 独立生物注册。简中名称键 `STRINGS.NAMES.COZY_BUNNYMAN` 为「舒适的兔人」；主模拟另用 `BUNNYMANNAMES` 为实例抽取名字。[公共段](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L439-L495)、[主模拟](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L497-L639)、[名称](../../../raw/current/scripts/languages/chinese_s.po#L344525-L344527) |

## 神龛供奉与生成

- 兔人神龛的供奉检测匹配 `carrot`。放上供奉后安排约 3 秒后的生成检查并开启制作科技；有供奉的非焦壳神龛载入时也走 `SetOffering`。生成检查要求兔年活动开启，位置从绕神龛的 9 个归家点分别寻找可行走偏移，再为尚未追踪兔人的序号排随机 0–5 秒的生成任务。任务执行时有对应落点才生成，9 是槽位数。[供奉](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L216-L249)、[载入](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L332-L348)、[生成检查](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L96-L110)、[缺位与落点](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L146-L171)、[槽位数](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L31)、[配置](../../../raw/current/scripts/tuning.lua#L6918)
- 生成函数直接调用 `SpawnPrefab("cozy_bunnyman")` 并进入 `spawn_pre`，神龛和兔人分别追踪对方。生成时记录归家枕头点，发一件身体枕、一件装备在手上的手持枕和一顶睡帽。[发放与定位](../../../raw/current/scripts/prefabs/yotr_rabbitshrine.lua#L102-L131)、[睡帽译名](../../../raw/current/scripts/languages/chinese_s.po#L348925-L348927)、[出土状态](../../../raw/current/scripts/stategraphs/SGcozy_bunnyman.lua#L534-L544)

## 挑战手套与抵达

- **交付门禁**：`trader` 接受带 `yotr_token` 的物品或该兔人可吃的食物。死亡、睡眠、忙碌、已参赛／观战、已有擂台或等待位置，以及追踪神龛有 `gameinprogress`，都可挡在交付前。`AcceptGift` 通过门禁后先尝试用 `GiveItem` 交给兔人库存，再执行接收回调。满栏时仍要经过库存的溢出处理，交易组件不以 `GiveItem` 的返回值决定是否执行回调。胡萝卜走欢呼并保留的分支，其他可食物可提交 `EAT`。[筛选](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L43-L73)、[交易配置](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L574-L579)、[交易顺序](../../../raw/current/scripts/components/trader.lua#L129-L157)、[库存溢出](../../../raw/current/scripts/components/inventory.lua#L1171-L1216)、[食物处理](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L104-L134)
- **选场与返还**：接收回调遍历 `TheWorld.yotr_fightrings`，以兔人自身位置的平方距离选最近擂台。没有可选擂台时尝试把手套交还。获得擂台时记入 `entitytracker` 的 `arena` 并置 `needspillow`；这一步没有检查擂台是否可开赛。回调也保留了已有 `arena` 时尝试返还的分支，常规交易此前会拦下该状态。[选场](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L59-L64)、[距离比较](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L75-L98)、[接收回调](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L104-L126)
- **取枕、出土与返家**：身体枕放下后用作归家点，并移除该枕自身的 `inventoryitem`。Brain 等兔人醒着，且未处于忙碌或表情状态。若追踪了地面枕，还须把枕收回，之后才向兔人推 `digtolocation`。状态图第 40 帧向仍有效的目标擂台推 `pillowfight_fighterarrived`。收到擂台停用事件后清擂台跟踪、丢战斗目标并延迟标记返家。[枕头回调](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L183-L202)、[Brain](../../../raw/current/scripts/brains/cozy_bunnymanbrain.lua#L622-L667)、[到场时序](../../../raw/current/scripts/stategraphs/SGcozy_bunnyman.lua#L728-L764)、[停用返家](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L377-L394)

## 关联机制导航

| 类型／对象 | 直接接入 | 阶段与证据 |
| --- | --- | --- |
| 组件：`trader`、`eater`、`inventory` | 交易门禁、`VEGGIE`／`RAW` 食性与携枕 | 主模拟挂载。[食性与库存](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L439)、[配置](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L532-L579) |
| 组件：`knownlocations`、`homeseeker`、`entitytracker` | 分别记位置、归家枕与神龛／擂台／地面枕实体 | 加载后安排 `connecttofloorpillow`，恢复尚在地上的归家枕；兔人移除时给追踪到的枕补回库存组件并清名。[追踪与恢复](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L297-L325)、[挂载](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L564-L578)、[加载后接入](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L628-L634) |
| SG／Brain | 选行为和执行挖地、动画、到场事件 | [安装](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L628-L634)、[Brain](../../../raw/current/scripts/brains/cozy_bunnymanbrain.lua#L808-L819)、[状态图](../../../raw/current/scripts/stategraphs/SGcozy_bunnyman.lua#L728-L788) |
| 关联 Prefab：`redpouch_yotr` | `setupprizes` 收到有效正数量时生成红包，默认包金块，记录赢家后由 Brain 安排放下 | [奖金打包](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L328-L351)、[事件接线](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L601-L610)、[Brain 放奖](../../../raw/current/scripts/brains/cozy_bunnymanbrain.lua#L162-L178) |

## 常见陷阱与限制

- 邀请与开赛分开。即使已经取枕抵达，玩家敲钟仍要手持带 `pillow` 的物品并通过擂台校验。[开赛](../../../raw/current/scripts/prefabs/yotr_fightring.lua#L890-L917)
- 主体存档钩子只在这里写回 `return_to_pillow_spot`。追踪实体由组件另管，奖品队列和小游戏进度不纳入本页的续局保证。[存读钩子](../../../raw/current/scripts/prefabs/cozy_bunnyman.lua#L429-L437)

## 验证记录

- 源码审阅：核验真注册、神龛生成门槛、挑战手套接收和返还、Brain 到场／返家、枕头恢复及发奖入口。
- 未覆盖：完整胡萝卜小游戏、擂台判胜与奖励表、客户端出土时序和跨档续局实测。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/capture-and-companions-index|捕获、养殖与伙伴物品]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
