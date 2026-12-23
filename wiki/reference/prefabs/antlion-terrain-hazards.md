---
title: "蚁狮地陷、沙堡与沙刺（antlion_sinkhole、sandblock、sandspike）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "蚁狮地陷在选址后分三次塌陷，再以不平地面留存并自动修复。沙堡与沙刺在战斗中按位置生成，出土时按目标类别结算，成形为短时障碍，也可由点燃转为玻璃。"
aliases: ["antlion_sinkhole", "sandblock", "sandspike", "sandspike_short", "sandspike_med", "sandspike_tall", "坑", "蚁狮地陷", "地陷修复", "沙堡", "沙刺", "蚁狮沙刺", "沙刺玻璃化"]
tags: [prefab]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/antlion.lua", "prefabs/antlion_sinkhole.lua", "prefabs/sand_spike.lua", "components/sinkholespawner.lua", "components/unevenground.lua", "components/carefulwalker.lua", "components/combat.lua", "stategraphs/SGantlion_angry.lua", "entityscript.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
size_class: simple
status: active
---

# 蚁狮地陷、沙堡与沙刺（antlion_sinkhole、sandblock、sandspike）

## 快速判断

- 蚁狮的地陷由怒气计时触发；地点通过地皮、阻挡标签和通行检查后，才生成「坑」并开始塌陷。塌陷可破坏结构、采空植株及攻击目标。第三段之后留下不平地面，由修复计时逐步消失。 [怒气触发](../../../raw/current/scripts/prefabs/antlion.lua#L166-L173) · [选点](../../../raw/current/scripts/components/sinkholespawner.lua#L142-L179) · [塌陷与修复](../../../raw/current/scripts/prefabs/antlion_sinkhole.lua#L99-L165)
- 沙堡与沙刺来自蚁狮战斗状态图的不同招式。沙刺会对符合条件的移动战斗目标调用攻击，沙堡能毁坏结构和处理固定目标。成形后本体可被打碎，也会到期自毁，点燃后走独立玻璃化流程。 [招式选择](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L19-L30) · [出土结算](../../../raw/current/scripts/prefabs/sand_spike.lua#L95-L159) · [销毁与转化](../../../raw/current/scripts/prefabs/sand_spike.lua#L162-L227)

## 蚁狮地陷

`antlion_sinkhole` 独立注册，简中名「坑」。公共端用地面表现、小地图图标、放置间距和 `NOCLICK`，主模拟接 `timer` 与 `unevenground`。怒气调用的生成器在袭击时搜索落点，候选拒绝农田地皮之外的临时地皮、附近带 `antlion_sinkhole_blocker` 的实体以及周围通行检查不合格的点。成立时放置本体并发 `startcollapse`。沙刺对阻挡物的判断走下节自己的规则。 [注册](../../../raw/current/scripts/prefabs/antlion_sinkhole.lua#L261) · [名称](../../../raw/current/scripts/languages/chinese_s.po#L341435-L341437) · [端分界](../../../raw/current/scripts/prefabs/antlion_sinkhole.lua#L210-L256) · [生成门禁](../../../raw/current/scripts/components/sinkholespawner.lua#L142-L179)

### 塌陷与修复

1. 收到 `startcollapse` 立即结算一次，再每隔 1 秒结算一次，第三段停止。目标搜索半径为 3.5，第一段排除 `locomotor`，之后改为排除 `playerghost`，两套排除表还共同过滤飞、鸟、鬼魂等标签。每段另在 2.5 范围判定可弹起的库存物，排除带 `locomotor`／`INLIMBO` 的目标，再检查 `nobounce` 与活跃物理。 [阶段常量](../../../raw/current/scripts/prefabs/antlion_sinkhole.lua#L19-L20) · [排除标签](../../../raw/current/scripts/prefabs/antlion_sinkhole.lua#L72-L97) · [半径](../../../raw/current/scripts/tuning.lua#L3298-L3301) · [循环及收尾](../../../raw/current/scripts/prefabs/antlion_sinkhole.lua#L106-L128) · [抛起与起始](../../../raw/current/scripts/prefabs/antlion_sinkhole.lua#L167-L183)
2. 同一目标按顺序判定。可工作的砍、挖、锤、采掘目标，以及无动作且带 `NPC_workable` 的目标，前两段扣 1 点工作量，第三段走 `Destroy` 并清掉残桩。其次，可摘且无 `intense` 的实体由坑调用 `Pick`。其余存活且有战斗组件的目标，第三段若无 `locomotor` 直接请求 `Kill`，否则须过 `CanBeAttacked` 后传入 30 点伤害参数。 [按类结算](../../../raw/current/scripts/prefabs/antlion_sinkhole.lua#L129-L165) · [伤害参数](../../../raw/current/scripts/tuning.lua#L3318)
3. 完整坑开启半径 3 的不平地面。它向附近非幽灵玩家发送通知，由 `carefulwalker` 跟踪并在距离、行走方式等门禁成立时施加慢行倍率。默认修复的三段依次以 21、5、4 个完整世界日为基数，每段再加最多 1 个世界日的随机量。修复第一次降级就关掉不平地面，最后关闭持久化并侵蚀移除。存档记录正在塌陷的阶段或剩余修复次数。 [开启或关闭](../../../raw/current/scripts/prefabs/antlion_sinkhole.lua#L22-L34) · [通知](../../../raw/current/scripts/components/unevenground.lua#L13-L25) · [实际慢行门禁](../../../raw/current/scripts/components/carefulwalker.lua#L72-L101) · [每段修复](../../../raw/current/scripts/prefabs/antlion_sinkhole.lua#L54-L70) · [修复起表](../../../raw/current/scripts/prefabs/antlion_sinkhole.lua#L99-L104) · [时长](../../../raw/current/scripts/tuning.lua#L3320-L3327) · [存读档](../../../raw/current/scripts/prefabs/antlion_sinkhole.lua#L187-L206) · [[reference/prefabs/sinkhole_spawn_fx#关联机制导航|地陷尘爆与预警]]

## 沙堡与沙刺

`sandblock` 为「沙堡」，基名 `sandspike` 为「沙刺」。沙刺基名工厂随机选短、中、高并把实例 Prefab 字段设为对应的分型，三个定型注册是 `sandspike_short`、`sandspike_med`、`sandspike_tall`。三者的显示名称统一沿用 `sandspike`。主模拟为两种形状挂载生命、战斗及动画事件，关闭存档。 [注册](../../../raw/current/scripts/prefabs/sand_spike.lua#L320-L333) · [沙堡名称](../../../raw/current/scripts/languages/chinese_s.po#L351745-L351747) · [沙刺名称](../../../raw/current/scripts/languages/chinese_s.po#L351750-L351752) · [随机分型](../../../raw/current/scripts/prefabs/sand_spike.lua#L234-L254) · [取名与覆盖](../../../raw/current/scripts/entityscript.lua#L840-L850) · [主模拟接线](../../../raw/current/scripts/prefabs/sand_spike.lua#L284-L317)

战斗状态图有近程目标时，墙的冷却尚存就选沙刺，否则选围墙。沙刺先在目标点从大到小试尺寸，其余沿附近找可走偏移。围墙在蚁狮周边找可走位置，状态图传入 19 个布点尝试。两招共用间距检测，排除蚁狮地陷本体并检查 `groundspike` 或 `antlion_sinkhole_blocker` 的物理与间距。每个点需单独通过检查。 [招式选择](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L19-L30) · [间距与生成](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L42-L111) · [沙刺招式时机](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L358-L366) · [围墙时机](../../../raw/current/scripts/stategraphs/SGantlion_angry.lua#L420-L431)

| 形态 | 碰撞半径 | 最大生命 | 沙刺的基础攻击参数 | 出土结算后的自毁计时 |
|---|---:|---:|---:|---:|
| 短沙刺 | 0.2 | 25 | 100 | 6～7 秒 |
| 中沙刺 | 0.4 | 65 | 150 | 7～8 秒 |
| 高沙刺 | 0.6 | 100 | 200 | 8～10 秒 |
| 沙堡 | 1.1 | 250 | 该攻击分支不执行 | 15～16 秒 |

- **出土**。起初无敌、未启物理。前导动画结束后排两帧执行 `DoDamage`，激活物理并解除无敌。它按形态半径再加 0.5 搜索目标，依次判可工作、可采摘、存活战斗目标，并另抛起合格地面物品。两种形状对通过前序筛选且有生命、战斗组件但无移动组件的存活目标都调用 `Kill`。沙刺还对移动目标走 `IsValidTarget`／`DoAttack`。表中伤害是默认值，无武器攻击对适用的玩家目标另乘 0.5。后段出土动画结束时把实体固定为障碍。 [半径](../../../raw/current/scripts/prefabs/sand_spike.lua#L20-L29) · [数值](../../../raw/current/scripts/tuning.lua#L3345-L3368) · [前导状态](../../../raw/current/scripts/prefabs/sand_spike.lua#L256-L276) · [激活与伤害](../../../raw/current/scripts/prefabs/sand_spike.lua#L95-L159) · [默认伤害接线](../../../raw/current/scripts/prefabs/sand_spike.lua#L295-L307) · [玩家倍率消费](../../../raw/current/scripts/components/combat.lua#L871-L902) · [阶段事件](../../../raw/current/scripts/prefabs/sand_spike.lua#L191-L205) · [固定碰撞](../../../raw/current/scripts/prefabs/sand_spike.lua#L39-L50)
- **破坏或玻璃化**。自毁任务请求杀死本体，死亡回调关闭碰撞、卸载可燃性、清除转段监听，破碎动画结束后移除。出土后成功点燃会取消自毁任务，进入不可点击、无敌的转化态，安排 22 帧后的 [[reference/prefabs/glass_fx#消费者与触发窗口|玻璃化特效]]。换成 `glassblock` 或同尺寸 `glassspike` 的实际时点取决于转化动画的结束事件。 [自毁](../../../raw/current/scripts/prefabs/sand_spike.lua#L90-L110) · [玻璃任务及替换](../../../raw/current/scripts/prefabs/sand_spike.lua#L162-L189) · [帧数常量](../../../raw/current/scripts/prefabs/sand_spike.lua#L29) · [死亡收尾](../../../raw/current/scripts/prefabs/sand_spike.lua#L207-L228)

## 验证记录

- 源码审阅（2026-11-21，Steam buildid 26474873）：主注册和分型、地陷选址与修复、战斗布点和出土结算、死亡及点燃转化。
- 未覆盖跨分片预警广播、攻击护甲的完整结算与动画长度实测。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-natural-resources-index|野生采集物与地貌]]。
