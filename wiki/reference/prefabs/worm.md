---
title: "洞穴蠕虫（worm）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查普通洞穴蠕虫的遗迹刷新、洞穴袭击波、伪装与掉落，以及镀金洞穴蠕虫的虫灯换身和红灯笼索敌。"
aliases: ["worm", "worm_spawner", "worm_ruinsrespawner_inst", "yots_worm", "Depths Worm", "洞穴蠕虫", "镀金洞穴蠕虫", "洞穴蠕虫伪装", "洞穴蠕虫刷新", "洞穴蠕虫掉落"]
tags: [prefab, creature, lifecycle, ai]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/worm.lua", "prefabs/worm_boss.lua", "prefabs/ruinsrespawner.lua", "prefabs/cave.lua", "prefabs/yots_worm_lantern.lua", "prefabs/wormlight_plant.lua", "map/rooms/cave/ruins.lua", "components/hounded.lua", "components/playerprox.lua", "components/pickable.lua", "components/combat.lua", "components/lootdropper.lua", "components/acidinfusible.lua", "components/burnable.lua", "stategraphs/SGworm.lua", "stategraph.lua", "entityscript.lua", "simutil.lua", "util.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 洞穴蠕虫（worm）

## 快速判断

- `worm` 是洞穴蠕虫，露出诱饵时显示「神秘植物」，移动或静候的土堆态显示「土堆」。真正能摘出小发光浆果的[[reference/prefabs/wormlight-fruit#神秘植物的采摘与再生|神秘植物]]是独立注册 `wormlight_plant`。蠕虫的诱饵采摘只触发攻击尝试，普通发光浆果来自死亡掉落。 [注册](../../../raw/current/scripts/prefabs/worm.lua#L511-L513) · [名称选择](../../../raw/current/scripts/prefabs/worm.lua#L162-L175) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L355270-L355272) · [土堆及伪装译名](../../../raw/current/scripts/languages/chinese_s.po#L355315-L355322) · [真正植株](../../../raw/current/scripts/prefabs/wormlight_plant.lua#L65-L90) · [诱饵接线](../../../raw/current/scripts/prefabs/worm.lua#L341-L348)
- 主模拟挂[[reference/stategraphs/SGworm|SGworm]]和[[reference/mechanisms/ai/wormbrain|wormbrain]]。基础生命 900、伤害 75、攻击距离参数 3、周期 4 秒、步速 4。主模拟默认酸浸套用 Berserker 的外部修饰，伤害 ×1.5、受伤 ×1.25、移速 ×1.25；实际启用由酸雨和避雨免疫门禁决定。 [驱动](../../../raw/current/scripts/prefabs/worm.lua#L374-L375) · [装配](../../../raw/current/scripts/prefabs/worm.lua#L317-L339) · [数值](../../../raw/current/scripts/tuning.lua#L1167-L1179) · [酸浸接线](../../../raw/current/scripts/prefabs/worm.lua#L360-L362) · [倍率](../../../raw/current/scripts/tuning.lua#L8229-L8234) · [施加与撤销](../../../raw/current/scripts/components/acidinfusible.lua#L140-L189)

## 两种生成入口

| 入口 | 实际生成与边界 |
|---|---|
| 遗迹地图与重置 | 一些遗迹房间布置 `worm_spawner`，包装器以 `worm_ruinsrespawner_inst` 存档，登记的是普通活体 `worm`。首生、清场与重置见[[reference/prefabs/clockworks#遗迹刷新包装器|遗迹刷新包装器]]。新体在登记及归位后直接进 `lure_enter`，这条回调无需包装器醒着。 [房间例](../../../raw/current/scripts/map/rooms/cave/ruins.lua#L35-L53) · [包装注册](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L84-L101) · [宿主接线](../../../raw/current/scripts/prefabs/worm.lua#L511-L513) · [新体回调](../../../raw/current/scripts/prefabs/worm.lua#L385-L387) |
| 洞穴袭击波 | 洞穴用 `wormspawn` 配置[[reference/components/hounded|hounded]]，基础、冬季和夏季键都指向 `worm`。预选升级时，对未延迟且处于陆地的玩家发送的告警可附 `ms_miniquake`（半径 20、持续 1.5 秒）；延迟告警只发声音事件。警告结束后走放出流程，选到落点才能生成，随后尝试建议玩家作为目标。已预选升级时，`ShouldUpgrade` 把该目标的剩余名额用于一次 `worm_boss` 放出尝试，扣除和消费升级标记都在放出前。巨大洞穴蠕虫是另一工厂的控制器及分段实体。 [升级告警配置](../../../raw/current/scripts/prefabs/cave.lua#L296-L311) [普通和延迟告警分派](../../../raw/current/scripts/components/hounded.lua#L891-L926) [世界装配](../../../raw/current/scripts/prefabs/cave.lua#L553-L555) · [波次对象](../../../raw/current/scripts/prefabs/cave.lua#L240-L254) · [升级门禁](../../../raw/current/scripts/prefabs/cave.lua#L265-L285) · [名额与标记](../../../raw/current/scripts/prefabs/cave.lua#L314-L321) · [扣减与放出](../../../raw/current/scripts/components/hounded.lua#L945-L971) · [放出设敌](../../../raw/current/scripts/components/hounded.lua#L408-L469) · [首领注册](../../../raw/current/scripts/prefabs/worm_boss.lua#L1666-L1677) |

## 诱敌、索敌与掉落

- 伪装是同一活体切换状态。近距组件从远转近，若当前有 `lure` 且没有待攻击任务，才为选中的玩家排 2 至不足 3 秒的攻击尝试。进入近距判定要求可见玩家距离严格小于 2，直到 5 内再无可见玩家才发远离回调并取消任务。已处于近距时切诱饵态本身不会重新触发靠近。 [近远回调](../../../raw/current/scripts/prefabs/worm.lua#L215-L226) · [装配](../../../raw/current/scripts/prefabs/worm.lua#L341-L348) · [近距缓存](../../../raw/current/scripts/components/playerprox.lua#L44-L60) · [近点比较](../../../raw/current/scripts/simutil.lua#L64-L90) · [远点比较](../../../raw/current/scripts/simutil.lua#L159-L172)
- 采摘立即调用同一攻击回调。回调当时要求目标存在且有效，依次尝试设敌、面向和 `TryAttack`，随后清任务。采摘组件没有配置产物，采摘会消费当前可摘标志。诱饵态正常退场恢复虫身，但状态图没有取消已排的近距攻击任务，任务回调也不会复核目标仍靠近或虫仍在诱饵态。 [攻击回调](../../../raw/current/scripts/prefabs/worm.lua#L147-L160) · [采摘接线](../../../raw/current/scripts/prefabs/worm.lua#L341-L348) · [默认产物](../../../raw/current/scripts/components/pickable.lua#L33-L46) · [产物门禁](../../../raw/current/scripts/components/pickable.lua#L450-L453) · [采摘回调与消费](../../../raw/current/scripts/components/pickable.lua#L535-L557) · [诱饵退场](../../../raw/current/scripts/stategraphs/SGworm.lua#L485-L545) · [出手门禁](../../../raw/current/scripts/components/combat.lua#L829-L842)
- 裸露和土堆都可运行周期重选，带 `lure` 时停掉此搜索。周期在构造时抽为 1.5 至不足 2.5 秒，搜半径 20 内可见、存活的角色／怪物／动物候选，排除 `prey`、`worm`、`INLIMBO`，并要求战斗和生命标签。本体留敌回调先拒绝所有带 `lure` 的状态，包括诱饵前摇、维持和收尾。目标为空、无效、缺生命组件或已死也会被拒。通过这些检查后，目标到已知家点或蠕虫自身的距离有任一严格小于 50 即通过距离门。外层战斗组件另查目标是否有效、未进 `INLIMBO`、有战斗组件且可受攻击。受击直接尝试设攻击者，并用基准 40 的范围向带 `worm` 的活对象分享，最多计 3 次 `SuggestTarget` 返回真。搜选和建议都不保证最终设敌。 [索敌与保持](../../../raw/current/scripts/prefabs/worm.lua#L111-L145) · [诱饵的三种状态](../../../raw/current/scripts/stategraphs/SGworm.lua#L461-L521) · [时钟](../../../raw/current/scripts/prefabs/worm.lua#L320-L325) · [抽值](../../../raw/current/scripts/util.lua#L547-L549) · [范围](../../../raw/current/scripts/tuning.lua#L1175-L1179) · [搜索](../../../raw/current/scripts/simutil.lua#L31-L42) · [受击分享](../../../raw/current/scripts/prefabs/worm.lua#L228-L237) · [分享与建议](../../../raw/current/scripts/components/combat.lua#L188-L238) · [通用重选](../../../raw/current/scripts/components/combat.lua#L248-L283) · [外层留敌](../../../raw/current/scripts/components/combat.lua#L309-L343)
- 死亡态入场时掉 4 怪物肉、1 份[[reference/prefabs/wormlight-fruit|发光浆果]]。蛇年活动期间创建的普通蠕虫还装一段掉落前处理，每次生成战利品时追加 3 条必中的幸运黄金条目。食用浆果后的[[reference/prefabs/wormlight|跟随光和 FX]]由物品工厂请求，蠕虫诱饵本身用自己的灯。 [基本表](../../../raw/current/scripts/prefabs/worm.lua#L55-L62) · [活动装配](../../../raw/current/scripts/prefabs/worm.lua#L378-L380) · [黄金条目](../../../raw/current/scripts/prefabs/worm.lua#L260-L264) · [生成及必掉](../../../raw/current/scripts/components/lootdropper.lua#L186-L224) · [掉落执行](../../../raw/current/scripts/stategraphs/SGworm.lua#L311-L319) · [本体灯](../../../raw/current/scripts/prefabs/worm.lua#L66-L109)

## 镀金洞穴蠕虫

- `yots_worm` 是蛇年的镀金洞穴蠕虫。[[reference/prefabs/year-snake-worm-lantern|蛇年假灯笼]]走 `ReplacePrefab` 生成该活体并令它进入 `lure_exit`。遗迹和洞穴袭击波的常规目标仍是 `worm`。镀金种沿用 `SGworm` 与 `wormbrain`，覆上活动外观，加 `wooden` 标签、燃烧组件，生命改为 600。其状态改变时按 `invisible` 状态标签增删 `fireimmune`。 [替换入口](../../../raw/current/scripts/prefabs/yots_worm_lantern.lua#L23-L30) · [共用图与脑](../../../raw/current/scripts/prefabs/worm.lua#L369-L380) · [状态与构造](../../../raw/current/scripts/prefabs/worm.lua#L481-L513) · [调值](../../../raw/current/scripts/tuning.lua#L8615) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L355975-L355977)
- 假灯点燃后延时换身。如果换身时假灯仍燃烧，回调会在新虫进入 `lure_exit` 后调用 `Ignite(true, doer)`。`lure_exit` 带 `invisible`，`GoToState` 返回前发出 `newstate`，同步监听已经给新虫加上 `fireimmune`。这次调用被 `burnable` 的免火门禁拦下，新虫没有被点燃。 [触发与换身](../../../raw/current/scripts/prefabs/yots_worm_lantern.lua#L23-L30) · [点燃回调](../../../raw/current/scripts/prefabs/yots_worm_lantern.lua#L58-L61) · [状态标签](../../../raw/current/scripts/stategraphs/SGworm.lua#L520-L530) · [标签与事件次序](../../../raw/current/scripts/stategraph.lua#L550-L599) · [同步派发](../../../raw/current/scripts/entityscript.lua#L1312-L1345) · [免火监听](../../../raw/current/scripts/prefabs/worm.lua#L481-L505) · [点火门禁](../../../raw/current/scripts/components/burnable.lua#L352-L356)
- 离开诱饵状态后扫描目标时，若有可见活目标手持带 `redlantern` 标签的物品，就优先返回这样的目标，并附上强制重选标志。留敌先验目标存活和有效性，有家点时还查目标到家不超过追击距离。通过后手持红灯笼可直接留敌，其他目标在搜索范围内另有红灯笼持有者时会被放弃。 [索敌与留敌](../../../raw/current/scripts/prefabs/worm.lua#L401-L479) · [强制重选的通用处理](../../../raw/current/scripts/components/combat.lua#L248-L283)
- 死亡基础表为怪物肉 ×2、木头 ×2，`yots_redlantern` 与荧光果 `lightbulb` 各以基础 50% 独立掷。共用构造在蛇年活动生效时，为普通体与镀金体都装上追加三块幸运黄金的回调。 [掉落表](../../../raw/current/scripts/prefabs/worm.lua#L45-L62) · [追加与装配](../../../raw/current/scripts/prefabs/worm.lua#L260-L264) · [活动检查](../../../raw/current/scripts/prefabs/worm.lua#L378-L380) · [活动池绑定](../../../raw/current/scripts/prefabs/worm.lua#L487-L501) · [概率条目](../../../raw/current/scripts/components/lootdropper.lua#L186-L227)

## 验证记录

- Steam build 26797476 静态核对遗迹两个包装注册、普通体再生回调、镀金种换身与主端装配、索敌和掉落，定点复核名称。普通体原审阅援引的 Lua 与此版一致。未遍历地图布点、镀金种全部战斗帧与首领分段机制，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
