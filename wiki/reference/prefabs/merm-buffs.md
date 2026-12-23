---
title: "鱼人之王贡品增益（mermking_buff 三变体）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "区分沃特与鱼人随从如何获得三种贡品增益。三叉戟提高攻击倍率并给守卫开放幸运三连击，皇冠分别支持守卫闪避与理智光环修正，大理石甲按目标分档吸收伤害。"
aliases: ["mermking_buff_trident", "mermking_buff_crown", "mermking_buff_pauldron", "mermkingtridentbuff", "mermkingcrownbuff", "mermkingpauldronbuff", "鱼人王贡品增益", "鱼人守卫闪避", "鱼人三连击", "鱼人王护肩"]
tags: [prefab]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/mermking_gear_buffs.lua", "prefablist.lua", "prefabs/wurt.lua", "prefabs/mermking.lua", "prefabs/merm.lua", "prefabs/skilltree_wurt.lua", "prefabs/player_common.lua", "components/mermkingmanager.lua", "components/shard_mermkingwatcher.lua", "components/debuffable.lua", "components/debuff.lua", "components/attackdodger.lua", "components/combat.lua", "components/health.lua", "components/sanity.lua", "stategraphs/SGmerm.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 鱼人之王贡品增益（mermking_buff 三变体）

## 快速判断

- 职责与适用：鱼人之王持有对应贡品后，符合技能条件的沃特给自己和 `ismerm` 随从施加三种独立状态。接受者获得的加成按自身组件、`isplayer` 与 `mermguard` 条件决定。[沃特施加](../../../raw/current/scripts/prefabs/wurt.lua#L189-L268)、[效果](../../../raw/current/scripts/prefabs/mermking_gear_buffs.lua#L54-L99)
- 优先使用：查贡品的收受、跨分片状态及掉出见 [[reference/prefabs/mermking|鱼人之王]]；查三叉戟武器本体见 [[reference/prefabs/trident|刺耳三叉戟]]；查注射液的定时再生见 [[reference/prefabs/mosquitomermsalve|蚊血注射液]]。
- 重要副作用：三叉戟的通用攻击乘数与鱼人守卫的三连击判定分开；皇冠只给非玩家守卫装闪避，带 `sanity` 的宿主另得负理智光环乘数。[三叉戟与皇冠](../../../raw/current/scripts/prefabs/mermking_gear_buffs.lua#L54-L84)、[守卫判定](../../../raw/current/scripts/prefabs/merm.lua#L1254-L1259)
- 修改边界：状态实体是主模拟隐藏载体。客户端可从宿主动画看到守卫闪避和三连击。贡品物件的简中名见下文，三个载体的精确 `STRINGS.NAMES` 键均未命中。[工厂](../../../raw/current/scripts/prefabs/mermking_gear_buffs.lua#L24-L46)、[三连击与闪避动画](../../../raw/current/scripts/stategraphs/SGmerm.lua#L726-L805)

## 注册与构造

`prefablist.lua` 加载 `mermking_gear_buffs`，`MakeBuff` 用 `"mermking_buff_"..name` 拼名。客户端构造安排零秒自删后返回；主模拟加 Transform、`CLASSIFIED`、隐藏与 `debuff`，并配置附着和脱离。附着父挂目标、把相对位置归零并订阅目标死亡，脱离撤回各自效果并删实体。[加载](../../../raw/current/scripts/prefablist.lua#L753)、[公共工厂](../../../raw/current/scripts/prefabs/mermking_gear_buffs.lua#L3-L47)

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `mermking_buff_trident` | `MakeBuff("trident", …)`。状态键 `mermkingtridentbuff` | 目标有 `combat` 时挂攻击乘数 ×1.05，脱离移除对应修正项。[变体](../../../raw/current/scripts/prefabs/mermking_gear_buffs.lua#L49-L65)、[键与施加](../../../raw/current/scripts/prefabs/wurt.lua#L189-L205) |
| `mermking_buff_crown` | `MakeBuff("crown", …)`。状态键 `mermkingcrownbuff` | 非玩家、带 `mermguard` 时添加 `attackdodger`，冷却 10 秒。有 `sanity` 时挂负理智光环乘数 ×0.95。脱离时非玩家路径移除闪避组件，有 `sanity` 就撤乘数。[变体](../../../raw/current/scripts/prefabs/mermking_gear_buffs.lua#L66-L85)、[键与施加](../../../raw/current/scripts/prefabs/wurt.lua#L216-L232)、[调参](../../../raw/current/scripts/tuning.lua#L8369-L8373) |
| `mermking_buff_pauldron` | `MakeBuff("pauldron", …)`。状态键 `mermkingpauldronbuff` | 有 `health` 时按 `target.isplayer` 选吸收率 10%（玩家）或 15%（其余对象），脱离移除对应修正项。[变体](../../../raw/current/scripts/prefabs/mermking_gear_buffs.lua#L86-L99)、[键与施加](../../../raw/current/scripts/prefabs/wurt.lua#L243-L259)、[调参](../../../raw/current/scripts/tuning.lua#L8372-L8373) |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`debuff`／`debuffable` | 按状态键生成并挂接，目标死亡时 `Stop`，由宿主移除并回调脱离 | 工厂没有配置计时器、周期任务或 Extend 回调。同键重复施加复用载体，三个不同键可同时存在 | [[reference/components/debuff]]、[[reference/components/debuffable]]；[同键分流](../../../raw/current/scripts/components/debuffable.lua#L95-L123)、[Extend](../../../raw/current/scripts/components/debuff.lua#L53-L56) |
| 组件：`combat`／`attackdodger` | 三叉戟乘数进入攻击伤害计算。皇冠闪避在 `GetAttacked` 有 health 和伤害且没有伤害转移目标的分支里执行，排除装备在自身的攻击来源，命中闪避后清普通与特殊伤害 | 冷却由守卫 `attackdodger` 计时，卸下组件时取消任务 | [[reference/components/combat]]；[攻击倍率](../../../raw/current/scripts/components/combat.lua#L931-L944)、[闪避结算](../../../raw/current/scripts/components/combat.lua#L610-L622)、[冷却与清理](../../../raw/current/scripts/components/attackdodger.lua#L30-L54) |
| 组件：`sanity`／`health` | 皇冠修正负理智光环乘数；护肩进入外部吸收表，参与允许吸收的负生命增量结算 | 护肩的百分数是该修正项，实际增量还受其他吸收项和 `ignore_absorb` 等条件影响 | [[reference/components/sanity]]、[[reference/components/health]]；[光环乘数](../../../raw/current/scripts/components/sanity.lua#L484-L486)、[生命结算](../../../raw/current/scripts/components/health.lua#L624-L631) |
| SG／事件：`SGmerm` | 守卫三连击按带领者的幸运掷点（基准 0.33），入状态设 ×0.5 攻击乘数，在 12／18／31 帧调用攻击，退出撤该乘数；皇冠闪避的 `attackdodged` 让活着的目标进 `dodge_attack` | 每次调用的结果仍由战斗结算决定。闪避后跳与扬尘来自宿主状态 | [守卫判断](../../../raw/current/scripts/prefabs/merm.lua#L1254-L1259)、[攻击分派](../../../raw/current/scripts/stategraphs/SGmerm.lua#L54-L58)、[三连击状态](../../../raw/current/scripts/stategraphs/SGmerm.lua#L726-L774)、[闪避事件](../../../raw/current/scripts/stategraphs/SGmerm.lua#L118-L122)、[闪避表现](../../../raw/current/scripts/stategraphs/SGmerm.lua#L778-L814)、[调参](../../../raw/current/scripts/tuning.lua#L8367-L8373) |

## 贡品与随从更替

- 贡品对应为刺耳三叉戟 `trident` → `wurt_mermkingtrident`，铥矿皇冠 `ruinshat` → `wurt_mermkingcrown`，大理石甲 `armormarble` → `wurt_mermkingshoulders`。鱼人之王的装备收礼分支要求献礼者有 `merm` 标签和该技能，且王的物品栏尚无该贡品。成功分支派发对应 added 事件，掉出有 removed 事件。[收礼与派发](../../../raw/current/scripts/prefabs/mermking.lua#L201-L262)、[掉出](../../../raw/current/scripts/prefabs/mermking.lua#L457-L468)、[刺耳三叉戟](../../../raw/current/scripts/languages/chinese_s.po#L353395-L353397)、[铥矿皇冠](../../../raw/current/scripts/languages/chinese_s.po#L351610-L351612)、[大理石甲](../../../raw/current/scripts/languages/chinese_s.po#L341525-L341527)
- `shard_mermkingwatcher` 转发对应 `_anywhere` 事件。沃特监听后检查自己的对应技能和 `mermkingmanager:Has…Anywhere()`，再向自己与现有鱼人随从发状态。技能激活／停用也接入相应的升降级函数。贡品移除回调移除沃特及当前随从的该状态。[跨分片](../../../raw/current/scripts/components/shard_mermkingwatcher.lua#L49-L148)、[跨分片查询](../../../raw/current/scripts/components/mermkingmanager.lua#L302-L333)、[监听](../../../raw/current/scripts/prefabs/wurt.lua#L679-L684)、[技能回调](../../../raw/current/scripts/prefabs/skilltree_wurt.lua#L320-L347)、[施加与解除](../../../raw/current/scripts/prefabs/wurt.lua#L189-L268)
- 新鱼人加入时按当前技能与贡品状态逐项补挂，鱼人随从离队时移除三个键，包括之后可能跟随别人的鱼人。[[reference/prefabs/merm|鱼人与鱼人守卫]]；[随从回调](../../../raw/current/scripts/prefabs/wurt.lua#L270-L304)、[玩家侧接线](../../../raw/current/scripts/prefabs/player_common.lua#L2377-L2387)

## 常见陷阱与限制

- 把皇冠状态用于模组宿主时，注意脱离分支会移除非玩家宿主的整个 `attackdodger` 组件。若宿主自己也用该组件，要一并核对其所有权及清理。原版沃特有 `mermguard` 标签，仍走玩家分支。[沃特标签](../../../raw/current/scripts/prefabs/wurt.lua#L403-L410)、[皇冠附着和移除](../../../raw/current/scripts/prefabs/mermking_gear_buffs.lua#L66-L85)

## 验证记录

- 源码审阅：2026-11-29，Steam build `26797476`。覆盖三种注册与名称键、供奉与沃特施加链、同键行为、宿主效果、客户端可见的宿主状态与解除条件。
- 未覆盖：跨分片切换的实机时序、动画资源内容、与模组修正项组合。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/effects-and-markers-index|效果与标记]]。
