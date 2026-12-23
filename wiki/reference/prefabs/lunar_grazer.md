---
title: "牧者（lunar_grazer）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查牧者从月亮裂隙生成、催眠与吞咬、受伤塌散和重聚，以及捕获与门户关闭的清理。"
aliases: [lunar_grazer, 牧者, 裂隙牧者, 裂隙吞噬者, 牧者催眠, 牧者捕获, 牧者重聚]
tags: [prefab, creature, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/lunar_grazer.lua, prefabs/lunarrift_portal.lua, prefabs/lunarthrall_plant.lua, stategraphs/SGlunar_grazer.lua, brains/lunar_grazer_brain.lua, components/health.lua, components/combat.lua, components/planarentity.lua, components/damagetyperesist.lua, components/explosive.lua, components/gestaltcage.lua, components/gestaltcapturable.lua, components/entitytracker.lua, components/lunarthrall_plantspawner.lua, stategraph.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 牧者（lunar_grazer）

## 快速判断

`lunar_grazer` 正式简中名为「牧者」。由[[reference/prefabs/rift-portals#月亮裂隙|月亮裂隙]]分阶段安排。主模拟实装[[reference/stategraphs/SGlunar_grazer|牧者状态图]]与[[reference/mechanisms/ai/lunar_grazer_brain|牧者行为树]]。生命上限 2400、最低 1，基础吞咬伤害 50、位面伤害 10，发动／命中距离参数 1.5／1.7、攻击周期 4 秒、步速 1.4。碎块形态仍是活体；可在恢复并获得目标后重聚。 [注册](../../../raw/current/scripts/prefabs/lunar_grazer.lua#L590) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L347694-L347697) · [接入](../../../raw/current/scripts/prefabs/lunar_grazer.lua#L438-L463) · [脑和图](../../../raw/current/scripts/prefabs/lunar_grazer.lua#L514-L519) · [调值](../../../raw/current/scripts/tuning.lua#L7653-L7666) · [重聚门](../../../raw/current/scripts/brains/lunar_grazer_brain.lua#L62-L71)

## 门户放出与跨存档

- 门户初始化和两次升级分别安排 1、2、3 只。候选先包含门户格，再加阶段范围内的月裂隙地块。候选格够用时可重复抽格，在格心抖动，每次延时为该格改地任务时间加 1 至不足 5 秒。候选格不足时整批改为近处径向抽点，延时 1 至不足 11 秒。距已有晶体过近时会额外试找可走偏移，查不到仍用原点。生成先定坐标，随后让活体记下出生点、跟踪门户并进入延时隐藏态。门户强制完成改地时，在范围内按 `lunar_aligned`、`NOCLICK` 双标签找候选，直接尝试调用其状态图的 `GoToState("spawndelay")`。调用点未核对 Prefab、状态图或目标状态，牧者的该状态会重新设 1 至不足 5 秒的隐藏计时。 [数量](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L41) · [定点和晶体检查](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L170-L194) · [选格及后备](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L196-L269) · [升级和初始化入口](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L306-L317) · [初始化计时消费者](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L349-L367) · [强制完成改地](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L452-L469) · [无目标状态时返回](../../../raw/current/scripts/stategraph.lua#L529-L535) · [牧者的延时态](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L120-L137) · [活体登记](../../../raw/current/scripts/prefabs/lunar_grazer.lua#L355-L360)
- 保存时若碎块显示或图带 `invisible`，就写 `debris` 标志。读档据此进 `dissipated` 重建碎块，非逐帧恢复。读档后仍有门户引用时重接移除监听；记录了出生点却找不到门户便移除。实体离屏且不在布置期间也检查这个条件。门户移除会让离屏牧者直接消失，清醒者收到强制退场事件。无出生点的独立实体不走上述缺门户删除门。 [存读与离屏](../../../raw/current/scripts/prefabs/lunar_grazer.lua#L339-L380) · [跟踪组件存读](../../../raw/current/scripts/components/entitytracker.lua#L39-L63) · [门户移除监听](../../../raw/current/scripts/prefabs/lunar_grazer.lua#L492-L498)
- 裂隙达到最大尺寸还会启动[[reference/prefabs/lunarthrall-plant#裂隙调度游离与附身|致命亮茄的植物潮]]。门户移除时，该调度器停止后续波次，已经附身的亮茄继续走自身的死亡和移除流程。 [满尺寸事件](../../../raw/current/scripts/prefabs/lunarrift_portal.lua#L306-L317) · [植物潮启停](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L147-L177) · [撤派](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L195-L211) · [亮茄清理](../../../raw/current/scripts/prefabs/lunarthrall_plant.lua#L196-L222)

## 催眠、受伤和捕获

- 催眠由本体任务结算。开启且实体在模拟中醒着时每秒扫一次，首次延时为 0 至不足 1 秒。先以 5.5 为搜索半径筛玩家或带 `sleeper` 的对象，排除玩家鬼魂、巨兽、月亮阵营和离场对象。候选须有效、可见且未死，未带 `waking`，再按水平距严格小于 2.5 加候选物理半径判定。玩家等带 `grogginess` 的对象须不带 `knockout`，其余带 `sleeper` 的对象须不带 `sleeping`。符合对应分支就加 1 点昏沉或睡意，时长参数 6，并给共享的短保护 0.5 秒。云关闭或本体离屏暂停任务。[[reference/prefabs/lunar_goop_cloud_fx|催眠云]]消费本体的云开关，粒子由表现页承接。 [扫描与保护](../../../raw/current/scripts/prefabs/lunar_grazer.lua#L178-L220) · [开关和时钟](../../../raw/current/scripts/prefabs/lunar_grazer.lua#L222-L245) · [实体唤醒与暂停](../../../raw/current/scripts/prefabs/lunar_grazer.lua#L339-L353) · [调值](../../../raw/current/scripts/tuning.lua#L7665-L7666)
- 正数普通战斗伤害经过位面实体的减伤公式，位面部分另结算。爆炸组件以爆炸物作施害者进入战斗。施害者或其武器带 `explosive` 时，战斗取牧者的 99999 分类倍率，再经过通常伤害结算。受击消息无 `spdamage.planar` 字段且当前生命仍至少 2200 时，跳过受击演出，实际扣血已先处理。普通伤害累计掉到门下也可在受击后融化，生命到 1 则另一条事件直接请求塌散。两条演出都可进入碎块形态，该状态每秒恢复 80；常规最低生命流程没有生成尸体或掉物。 [伤害装配](../../../raw/current/scripts/prefabs/lunar_grazer.lua#L438-L457) · [位面减伤](../../../raw/current/scripts/components/planarentity.lua#L7-L13) · [分类倍率](../../../raw/current/scripts/components/damagetyperesist.lua#L32-L42) · [扣血和受击事件](../../../raw/current/scripts/components/combat.lua#L645-L718) · [爆炸入口](../../../raw/current/scripts/components/explosive.lua#L95-L117) · [最低生命事件](../../../raw/current/scripts/components/health.lua#L566-L592) · [两条图入口](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L21-L35) · [回血状态](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L150-L175)
- 可捕获组件设等级 2 及位面标志。[[reference/prefabs/gestalt-cage|幻灵捕获机]]实际捕获要目标仍有效、严格近于 1 且组件启用，随后消耗原笼并生成二级位面装载态。牧者的成功回调使本体不再持久化，并立即把退场交状态图。捕获产物由笼具生成。 [本体装配](../../../raw/current/scripts/prefabs/lunar_grazer.lua#L468-L471) · [捕获执行](../../../raw/current/scripts/components/gestaltcage.lua#L10-L37) · [本体回调](../../../raw/current/scripts/prefabs/lunar_grazer.lua#L332-L335) · [捕获退场](../../../raw/current/scripts/stategraphs/SGlunar_grazer.lua#L48-L62)

## 附属表现

岩核见[[reference/prefabs/king_cane_fx|父挂岩核]]，六枚碎块见[[reference/prefabs/mushtree_tall_webbed_burntfx|牧者残骸特效]]，移动痕迹见[[reference/prefabs/lunar_goop_trail_fx|催眠黏液拖尾]]。本体离开碎块状态会隐藏碎块，若在显示碎块时移除则逐枚清掉。碎块实体既无库存物品组件也不存档。 [岩核和云挂载](../../../raw/current/scripts/prefabs/lunar_grazer.lua#L429-L434) · [碎块控制](../../../raw/current/scripts/prefabs/lunar_grazer.lua#L75-L102) · [本体清理](../../../raw/current/scripts/prefabs/lunar_grazer.lua#L161-L174) · [碎块工厂](../../../raw/current/scripts/prefabs/lunar_grazer.lua#L553-L586)

## 验证记录

- Steam build 26474873 静态核对门户两类点位、催眠、位面受伤、捕获、最低生命、持久化和清理。未运行游戏，未实测地砖边界、引擎父挂级联回收或客户端粒子表现。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/lunar-creatures-index|月灵与裂隙生物]]。

