---
title: "企鸥与永冻企鸥（penguin、mutated_penguin）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查企鸥与永冻企鸥的冬季建群、繁殖群体、巢区打滑冰面、受击组队、变异来源和离季清理。"
aliases: [penguin, mutated_penguin, penguinherd, penguin_ice, 企鸥, 永冻企鸥, 企鹅, 变异企鹅, 企鸥冬季, 企鸥为什么走了, 企鸥巢区冰面]
tags: [prefab, creature, ai, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/penguin.lua, prefabs/penguinherd.lua, prefabs/penguin_ice.lua, prefabs/corpses_defs.lua, prefabs/corpses.lua, components/penguinspawner.lua, components/halloweenmoonmutable.lua, components/halloweenpotionmoon.lua, components/teamleader.lua, components/teamattacker.lua, components/herdmember.lua, components/herd.lua, components/mood.lua, components/slipperyfeet.lua, brains/penguinbrain.lua, stategraphs/commonstates.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 企鸥与永冻企鸥（penguin、mutated_penguin）

## 快速判断

- 冬季陆地边缘上岸的是企鸥或永冻企鸥。世界刷群、群内繁殖状态和临时战斗队伍是三个不同的入口。两种企鸥共用状态图和行为树，永冻型改用主动索敌、负理智光环和独立掉落表。[上岸](../../../raw/current/scripts/components/penguinspawner.lua#L161-L181)、[普通驱动](../../../raw/current/scripts/prefabs/penguin.lua#L249-L272)、[永冻驱动](../../../raw/current/scripts/prefabs/penguin.lua#L386-L417)
- 找下蛋、护蛋和撤离的判断见 [[reference/mechanisms/ai/penguinbrain|企鸥行为树]]。查滑行啄击、飞离和尸体变异时序见 [[reference/stategraphs/SGpenguin|企鸥状态图]]。蛋的配方、鲜度和用途见 [[reference/prefabs/bird-egg|鸟蛋]]。
- 查成员怎样进入繁殖状态，见[企鸥繁殖群体](#企鸥繁殖群体)。查巢区冰面何时打滑、何时淡出，见[巢区打滑冰面](#巢区打滑冰面)。

## 注册与构造

| 注册名 | 主模拟装配 | 变体字段与掉落 |
|---|---|---|
| `penguin` 企鸥 | `fn` 挂 `SGpenguin`、`penguinbrain`、饥饿、群居成员、战斗队员和单格库存；基础生命 150、伤害 33。[工厂与挂载](../../../raw/current/scripts/prefabs/penguin.lua#L218-L275)、[成员与库存](../../../raw/current/scripts/prefabs/penguin.lua#L279-L319)、[常量](../../../raw/current/scripts/tuning.lua#L575-L588) | `eggprefab = "bird_egg"`，接活体月亮魔药和尸体数据保存；基础概率表为乌鸦羽毛 20%、小肉 10%、鸡腿 10%。[概率表](../../../raw/current/scripts/prefabs/penguin.lua#L36-L47)、[配置](../../../raw/current/scripts/prefabs/penguin.lua#L313-L333)、[中文名](../../../raw/current/scripts/languages/chinese_s.po#L349555-L349557) |
| `mutated_penguin` 永冻企鸥 | `mutated_fn` 共用同图同树，基础生命 100、伤害 20，增加负理智光环和 `scarytoprey`、`lunar_aligned`、`soulless` 等标签。[联网构造](../../../raw/current/scripts/prefabs/penguin.lua#L351-L382)、[驱动与组件](../../../raw/current/scripts/prefabs/penguin.lua#L386-L417)、[常量](../../../raw/current/scripts/tuning.lua#L590-L591) | `eggprefab = "rottenegg"`，禁用留尸和后续月变；独立概率表为怪物肉 25%、冰 50%。[概率表](../../../raw/current/scripts/prefabs/penguin.lua#L43-L47)、[留尸标志](../../../raw/current/scripts/prefabs/penguin.lua#L390-L394)、[结尾配置及双注册](../../../raw/current/scripts/prefabs/penguin.lua#L455-L476)、[中文名](../../../raw/current/scripts/languages/chinese_s.po#L348880-L348882) |
| `penguinherd` 企鸥繁殖群体 | 非联网群体实体，安装 `herd` 和 `mood`。 | 成员用共同的 `penguin` 标签归群。繁殖状态通过成员事件传达。[构造与注册](../../../raw/current/scripts/prefabs/penguinherd.lua#L37-L65) |
| `penguin_ice` 巢区打滑冰面 | 联网载体带地图图标和淡出状态，附本地非联网冰面动画，主模拟安装 `slipperyfeettarget`。 | 世界生成器在巢区放置并管理存读档与清理。[构造与注册](../../../raw/current/scripts/prefabs/penguin_ice.lua#L143-L191)、[生成位置](../../../raw/current/scripts/components/penguinspawner.lua#L283-L291) |

「企鸥繁殖群体」和「巢区打滑冰面」是职责描述，本版简中 PO 未命中这两个独立注册的精确名称键。

两种工厂都先配置网络、动画和常用标签，`SetPristine` 后客户端返回。两型有单格、不接受叠物的库存。被点燃时直接替换第一格物品，若是熟蛋则一定替成腐烂鸟蛋，其他物品按约 70% 腐烂、30% 熟蛋分流，最后移除原物。[分端与普通库存](../../../raw/current/scripts/prefabs/penguin.lua#L218-L245)、[普通库存](../../../raw/current/scripts/prefabs/penguin.lua#L313-L319)、[永冻库存](../../../raw/current/scripts/prefabs/penguin.lua#L455-L457)、[点燃处理](../../../raw/current/scripts/prefabs/penguin.lua#L184-L195)

## 冬季建群、繁殖与战斗队伍

- [[reference/components/penguinspawner|企鸥生成器]]只尝试在冬季剩余大于 3 天时建群。新位置在启蒙区域且开关启用时，群初始标成变异，成员随后按群标记选 prefab 并进入 `appear`。加入现有队列和上岸的选址细节由生成器页承接。每次加员或移除成员重算变异比例，永冻成员严格过半才标为变异，包括相等时回普通图标。[季节门槛](../../../raw/current/scripts/components/penguinspawner.lua#L331-L335)、[新建群类型](../../../raw/current/scripts/components/penguinspawner.lua#L283-L291)、[上岸与成员移除](../../../raw/current/scripts/components/penguinspawner.lua#L124-L181)、[加员](../../../raw/current/scripts/components/penguinspawner.lua#L475-L494)
- 世界群体写 `colonyNum` 与巢区位置，角色存取保存群号并在对应群仍在时请求重新登记。换到非冬季时，世界组件先清成员群号并令冰面排队清除，之后清空群和总数；两型实体在唤醒或休眠时检查条件，无群号、非冬季或冬季不足 3 天就直接移除。恰剩 3 天时已停止新建，这条时间条件不会移除已登记的旧实体。[加员与位置](../../../raw/current/scripts/components/penguinspawner.lua#L475-L494)、[实体存取](../../../raw/current/scripts/prefabs/penguin.lua#L52-L66)、[季节扫尾](../../../raw/current/scripts/components/penguinspawner.lua#L436-L454)、[实体清理](../../../raw/current/scripts/prefabs/penguin.lua#L205-L214)
- 攻击候选的查找周期，普通型每 3 秒且有饥饿组件时要求已挨饿，搜半径 3；永冻型每 2 秒，搜半径 4 且另排除 `mutantdominant`。两型受击时也会尝试加入现成战斗队或建队。新队设最少队员 0，`CanAttack` 按成员数检查这个值，队通常直接可出令。直接共享攻击目标的分支反而要求队伍尚不能攻击；可出令时，轮到 `ATTACK` 的成员由队员组件取队伍的威胁作为目标。[普通和永冻索敌](../../../raw/current/scripts/prefabs/penguin.lua#L83-L153)、[装配周期](../../../raw/current/scripts/prefabs/penguin.lua#L257-L272)、[永冻装配周期](../../../raw/current/scripts/prefabs/penguin.lua#L396-L411)、[受击与共享](../../../raw/current/scripts/prefabs/penguin.lua#L155-L174)、[队伍许可](../../../raw/current/scripts/components/teamleader.lua#L194-L196)、[队伍指令](../../../raw/current/scripts/components/teamleader.lua#L331-L359)、[成员取目标](../../../raw/current/scripts/components/teamattacker.lua#L90-L114)

### 企鸥繁殖群体

- 两型企鸥都把 `herdmember.herdprefab` 设为 `penguinherd`。初次延时检查时，成员仍启用、无有效群归属且未死亡才在自己所在点生成群体，再就近收成员。群体设置收集范围 40、更新范围 20，移除末位成员后调用 `inst.Remove`。世界生成器追踪的 `colonyNum` 与这里的 `herdmember.herd` 分别维护。[普通装配](../../../raw/current/scripts/prefabs/penguin.lua#L286-L302)、[永冻装配](../../../raw/current/scripts/prefabs/penguin.lua#L428-L444)、[成员生成门禁](../../../raw/current/scripts/components/herdmember.lua#L10-L24)、[群体生成](../../../raw/current/scripts/components/herdmember.lua#L51-L60)、[范围与空群回调](../../../raw/current/scripts/prefabs/penguinherd.lua#L48-L60)、[末位移除](../../../raw/current/scripts/components/herd.lua#L127-L149)
- `mood` 配置繁殖时长 6 天、初始等待 0 天，构造立即检查。入群同步当前状态，状态变化时向全群成员派发 `entermood`／`leavemood`，由成员设置 `nesting`。该工厂的回调只在已有 `periodicspawner` 时才启停它，原版工厂只安装 `herd` 和 `mood`。实际出蛋由成员行为树在符合门禁时调度，延时回调生成各自的 `eggprefab`。[状态与组件](../../../raw/current/scripts/prefabs/penguinherd.lua#L6-L31)、[初始检查](../../../raw/current/scripts/prefabs/penguinherd.lua#L48-L60)、[计时实现](../../../raw/current/scripts/components/mood.lua#L38-L48)、[常量](../../../raw/current/scripts/tuning.lua#L575-L583)、[成员标记](../../../raw/current/scripts/prefabs/penguin.lua#L176-L182)、[行为出蛋](../../../raw/current/scripts/brains/penguinbrain.lua#L242-L273)

### 巢区打滑冰面

- 世界生成器在新建巢区与载入巢区记录时放置 `penguin_ice`，按变异标记选择图标。冰面载体自身禁存。实际打滑读取主模拟的 `slipperyfeettarget`，冰面需处于未淡出状态，且位置同时通过视觉边界矩形与其近似椭圆判定。跑步或旋转等符合状态门禁时，`slipperyfeet` 使用 2.75 作为打滑积累倍率。地图海冰瓦片另走该组件的瓦片检测分支，见 [[reference/components/slipperyfeet|打滑组件]]。[新建巢区](../../../raw/current/scripts/components/penguinspawner.lua#L283-L291)、[载入](../../../raw/current/scripts/components/penguinspawner.lua#L396-L413)、[点位和倍率](../../../raw/current/scripts/prefabs/penguin_ice.lua#L113-L141)、[挂载与禁存](../../../raw/current/scripts/prefabs/penguin_ice.lua#L177-L186)、[瓦片入口](../../../raw/current/scripts/components/slipperyfeet.lua#L7-L32)、[状态门禁](../../../raw/current/scripts/components/slipperyfeet.lua#L117-L123)、[倍率消费](../../../raw/current/scripts/components/slipperyfeet.lua#L223-L258)
- 唤醒时按积雪量初始化显隐，积雪严格大于 0.10 才显示。运行中跨过阈值时先更新 `isfaded`，约 5 秒的侵蚀动画另行推进。离季时世界生成器调用 `QueueRemove`，休眠或已淡完且无任务时立即移除，否则标记待移除，由淡出完成分支清理。进入休眠只取消淡出任务并停止监听积雪。[阈值及动画](../../../raw/current/scripts/prefabs/penguin_ice.lua#L8-L40)、[积雪和休眠](../../../raw/current/scripts/prefabs/penguin_ice.lua#L43-L80)、[排队清理](../../../raw/current/scripts/prefabs/penguin_ice.lua#L105-L111)、[离季调用](../../../raw/current/scripts/components/penguinspawner.lua#L436-L454)

## 活体与尸体变异

- 普通企鸥带 `halloweenmoonmutable`，万圣节月亮魔药调用它生成永冻型。通用变异保留原位置与生命比例，企鹅的回调仅复制 `colonyNum`，未在该回调重新登记世界群。旧实体被移除时，世界组件若仍追踪它就清成员记录。[魔药调用](../../../raw/current/scripts/components/halloweenpotionmoon.lua#L11-L29)、[组件装配](../../../raw/current/scripts/prefabs/penguin.lua#L313-L321)、[复制群号](../../../raw/current/scripts/prefabs/penguin.lua#L197-L199)、[活体变异](../../../raw/current/scripts/components/halloweenmoonmutable.lua#L28-L77)、[旧成员移除](../../../raw/current/scripts/components/penguinspawner.lua#L147-L159)
- 普通企鸥的尸体定义支持裂隙前月变并指定生成 `mutated_penguin`。走清醒尸体状态时，新实体会读尸体群号并请求加入原群。仍可变异但已休眠的尸体由组件直接 `ReplacePrefab`，不经过状态图的 `LoadCorpseData` 路径。查具体时间见 [[reference/stategraphs/SGpenguin#死亡和尸体变异|死亡和尸体变异]]。[尸体类型](../../../raw/current/scripts/prefabs/corpses_defs.lua#L382-L386)、[尸体两分支](../../../raw/current/scripts/prefabs/corpses.lua#L269-L279)、[群号保存](../../../raw/current/scripts/prefabs/penguin.lua#L68-L71)、[群号恢复](../../../raw/current/scripts/prefabs/penguin.lua#L340-L349)、[图移交](../../../raw/current/scripts/stategraphs/commonstates.lua#L2676-L2689)

## 验证记录

- Steam build 26797476 静态核对繁殖群体的构造、出蛋入口、巢区冰面的生成、打滑和清理。旧稿其余结论沿用 26474873 的源码审阅，所引脚本逐件同一，已引译文的锚点和内容一致。
- 未覆盖多人联机下的淡出观感与打滑频率。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
