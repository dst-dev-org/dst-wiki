---
title: "浣猫行为树（catcoonbrain）"
created: "2026-11-22"
updated: "2026-12-20"
type: mechanism
summary: "查浣猫何时优先吐毛球或追击、地空玩具如何分流，以及下雨和库存满时回巢的实际候选门禁。"
aliases: ["catcoonbrain", "浣猫吐毛球优先级", "浣猫玩具怎么选", "浣猫库存满回巢"]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: ["brains/catcoonbrain.lua", "prefabs/catcoon.lua", "stategraphs/SGcatcoon.lua", "behaviourtree.lua", "behaviours/doaction.lua", "behaviours/chaseandattack.lua", "components/inventory.lua", "components/cattoy.lua", "actions.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 浣猫行为树（catcoonbrain）

## 快速判断

- **适用宿主**。[[reference/prefabs/catcoon|浣猫]]在主模拟安装本树。追击可排出攻击事件，吐毛球、逗玩和归巢走各自动作。真正出手、生成礼物或藏物的时点见[[reference/stategraphs/SGcatcoon|浣猫状态图]]。[工厂](../../../../raw/current/scripts/prefabs/catcoon.lua#L449-L462)、[节点顺序](../../../../raw/current/scripts/brains/catcoonbrain.lua#L142-L166)、[状态图路由](../../../../raw/current/scripts/stategraphs/SGcatcoon.lua#L5-L11)
- **优先入口**。想解释有战斗目标仍吐礼物、跟随时何时会归巢或玩具标签短时消失，分别看下方优先顺序、毛球时钟和候选副作用。

## 关键流程

### 选择行为的顺序

| 从高到低 | 候选与让位 |
|---|---|
| 受惊、恐慌、电栏 → 毛球 | 最先处理紧急分支，之后检查按领袖状态选出的毛球时钟。毛球条件满足时尝试提交 `HAIRBALL`，不会专门要求当前无战斗目标。下一条才是追击。[树顺序](../../../../raw/current/scripts/brains/catcoonbrain.lua#L142-L154)、[毛球候选](../../../../raw/current/scripts/brains/catcoonbrain.lua#L101-L124) |
| 追击 → 乞求 → 跟随 | `ChaseAndAttack` 的时间和放弃距离参数为 4 秒、12 单位。无更高优先级行为时，在非忙碌、有领袖且忠诚比例严格小于 .03 时，使用对领袖的地面逗玩动作作乞求。其后跟随距离参数为 0／6／25。[参数](../../../../raw/current/scripts/brains/catcoonbrain.lua#L9-L20)、[乞求和跟随](../../../../raw/current/scripts/brains/catcoonbrain.lua#L126-L153)、[追击退出](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L96-L114) |
| 雨天归巢 → 库存满归巢 → 地面或空中逗玩 | `raining` 为真时先尝试以跑动意图返巢。编号库存全有物品时再尝试走路返巢。两路的回调均从 `homeseeker.home` 取有效且未着火的住处。之后扫描玩具。[回巢候选](../../../../raw/current/scripts/brains/catcoonbrain.lua#L91-L99)、[优先级与动作用法](../../../../raw/current/scripts/brains/catcoonbrain.lua#L151-L161)、[编号槽满判定](../../../../raw/current/scripts/components/inventory.lua#L791-L799) |
| 面向领袖 → 无领袖时围绕巢穴限距 → 避开玩家 → 游荡 | 面向领袖会维持到目标变更。用于限距的住处另查 `burnt` 标签，且有领袖时不给这个中心。离巢上限参数为 30，向内返回阈值 15。最后的游荡以自身位置作中心，距离参数为 10。[中心条件](../../../../raw/current/scripts/brains/catcoonbrain.lua#L63-L89)、[根末尾](../../../../raw/current/scripts/brains/catcoonbrain.lua#L157-L165)、[距离](../../../../raw/current/scripts/brains/catcoonbrain.lua#L9-L15)、[巢限距](../../../../raw/current/scripts/tuning.lua#L2995-L2998) |

根节点重选周期参数 `0.25` 秒，实际访问时按调度判断是否重选，期间可以继续访问当前运行分支。`IfNode` 的前置条件成功后会继续访问后续节点。`DoAction` 取到候选后给 locomotor，并听缓冲动作的成功或失败；这一步只确认已提出动作。[根周期](../../../../raw/current/scripts/brains/catcoonbrain.lua#L157-L166)、[优先级节点](../../../../raw/current/scripts/behaviourtree.lua#L582-L633)、[IfNode 构造](../../../../raw/current/scripts/behaviourtree.lua#L768-L789)、[DoAction](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L56)

### 毛球时钟

- 工厂初始化 `last_hairball_time` 并抽两个间隔。有领袖用好友间隔，通常为 30–90 秒。无领袖用普通间隔，为半个至一个游戏日。接受礼物若走领袖分支，会重置上次时间并把好友间隔设为 2–4 秒。[初始化](../../../../raw/current/scripts/prefabs/catcoon.lua#L409-L417)、[赠礼接线](../../../../raw/current/scripts/prefabs/catcoon.lua#L288-L299)、[常量](../../../../raw/current/scripts/tuning.lua#L2987-L2994)
- 到期检查通过即重抽相应间隔，随后 `HairballAction` 仍要通过非 `busy` 门禁。动作目标为当时的领袖或空。重抽间隔已发生时，干呕可能尚未开始。上次时间由第 46 帧成功生成礼物的分支更新，选礼也在该帧重读领袖。[时间与候选](../../../../raw/current/scripts/brains/catcoonbrain.lua#L101-L124)、[按领袖选礼](../../../../raw/current/scripts/prefabs/catcoon.lua#L265-L271)、[生成时点](../../../../raw/current/scripts/stategraphs/SGcatcoon.lua#L253-L286)

### 逗玩候选会先改目标标签

1. 浣猫忙碌或 `hairball_friend_interval` 仍不超过 5 秒时不提出玩耍动作。后者直接查字段，未额外检查当前是否仍有领袖。可搜索时，在半径参数 25 内找位于可通行点且有 `cattoy`、`cattoyairborne`、`catfood` 任一标签的对象，并排除场景外、着火等类型。[候选过滤](../../../../raw/current/scripts/brains/catcoonbrain.lua#L23-L39)、[半径](../../../../raw/current/scripts/tuning.lua#L2974-L2976)
2. 空中标签对象未处于 `landing` 或 `landed` 时选 `CATPLAYAIR`。若距上次空中动作执行不足 15 秒，须玩具组件允许跳过这个限制才可继续。已进入落地状态的空中标签对象走地面动作。空中动作执行端在有行动者和目标时更新 `last_play_air_time`。[动作候选](../../../../raw/current/scripts/brains/catcoonbrain.lua#L39-L55)、[豁免](../../../../raw/current/scripts/components/cattoy.lua#L14-L20)、[执行端记时](../../../../raw/current/scripts/actions.lua#L3912-L3929)
3. 返回缓冲动作时便移除一个候选标签，按 `cattoyairborne`、`cattoy`、`catfood` 顺序选要移除的标签，并安排 30 秒后恢复。缓冲动作落空时，本轮标签任务已经安排。目标若仍带另一个候选标签，也仍可能被后续搜索命中。[标签顺序和恢复任务](../../../../raw/current/scripts/brains/catcoonbrain.lua#L30-L60)

## 常见陷阱与限制

- **世界下雨和 Brain 的返巢标志各有时点。** 世界开始下雨、载入后或失去雨免时，可在世界正在下雨且无雨免的情况下安排 2–6 秒后回读天气，任务运行时才写 `raining`。世界停雨事件的监听分支没有立即清这个字段。得到雨免会取消任务并清标志，归巢候选找不到有效且未燃烧的家也会清标志并尝试重新定时。[雨天宿主回调](../../../../raw/current/scripts/prefabs/catcoon.lua#L313-L351)、[监听接线](../../../../raw/current/scripts/prefabs/catcoon.lua#L449-L470)、[无巢候选回退](../../../../raw/current/scripts/brains/catcoonbrain.lua#L91-L99)

## 验证记录

- 源码审阅覆盖根节点顺序、赠礼缩短时钟、地空逗玩候选、玩具标签恢复及回巢候选。
- 未覆盖所有恐慌与导航节点的通用实现、阻挡地形行为和多人争用下的实机时序。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
