---
title: "墨荒的巨口与双翼"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查巨口和双翼墨荒的生成、索敌与队伍差异、巨口同目标预约、召唤体退场和掉落。"
aliases: ["shadowthrall_mouth", "shadowthrall_wings", "墨荒巨口", "墨荒双翼", "狞笑", "尖叫", "墨荒三口", "墨荒双翼朝谁攻击"]
tags: [prefab, creature, lifecycle, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/shadowthrall_mouth.lua", "prefabs/shadowthrall_wings.lua", "prefabs/shadowthrall_projectile_fx.lua", "components/shadowthrallmanager.lua", "components/lootdropper.lua", "components/combat.lua", "stategraphs/SGshadowthrall_mouth.lua", "stategraphs/SGshadowthrall_wings.lua", "stategraphs/SGshrouden.lua", "simutil.lua", "entityscript.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 墨荒的巨口与双翼

## 快速判断

`shadowthrall_mouth` 和 `shadowthrall_wings` 的基础简中同为「墨荒」。观察者有 `player_shadow_aligned` 时，名称回调分别显示「狞笑」「尖叫」。两者各有自己的状态图与行为树，本页用巨口与双翼区分。巨口的[[reference/prefabs/shadow_bishop_fx|替身]]承担跳跃移动，范围伤害在本体落地时执行。双翼把实际落点伤害交给[[reference/prefabs/shadowthrall_projectile_fx|弹体]]。 [巨口译名](../../../raw/current/scripts/languages/chinese_s.po#L352004-L352012) [双翼译名](../../../raw/current/scripts/languages/chinese_s.po#L352024-L352032) · [名称回调](../../../raw/current/scripts/prefabs/shadowthrall_mouth.lua#L33-L35) [双翼回调](../../../raw/current/scripts/prefabs/shadowthrall_wings.lua#L121-L123) · [注册](../../../raw/current/scripts/prefabs/shadowthrall_mouth.lua#L390-L391) [双翼注册](../../../raw/current/scripts/prefabs/shadowthrall_wings.lua#L350) · [巨口落地](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L613-L629) · [弹体范围](../../../raw/current/scripts/prefabs/shadowthrall_projectile_fx.lua#L35-L51)

## 裂隙编队与首领召唤

- [[reference/prefabs/rift-portals|裂隙]]相关投放由[[reference/components/shadowthrallmanager|墨荒管理器]]处理。选混合三人队时，双翼与[[reference/prefabs/shadowthrall-hands-horns|双手、犄角]]各占一槽；选巨口队时三个槽都生成巨口。调度器只对有实体追踪组件的成员写同伴关系，因此双翼会登记手、角，巨口工厂没有这个组件，其同目标约束来自独立的预约表。两队生成后都记裂缝原点为 `spawnpoint` 并进出场延时。受控裂缝的释放流程先清几类掉落配置再把在册墨荒生命设为 0；正常战斗死亡的图帧仍会运行，掉落配置已由管理器清掉。 [两种队伍及追踪门](../../../raw/current/scripts/components/shadowthrallmanager.lua#L211-L254) · [出场原点](../../../raw/current/scripts/components/shadowthrallmanager.lua#L453-L471) · [清场](../../../raw/current/scripts/components/shadowthrallmanager.lua#L394-L445) · [巨口主模拟装配](../../../raw/current/scripts/prefabs/shadowthrall_mouth.lua#L273-L336) [双翼追踪装配](../../../raw/current/scripts/prefabs/shadowthrall_wings.lua#L330-L345)
- 暗影憎恶也用这两个注册。其图直接生成、指定位置和方向，再调用 `OnShroudenSummon`。召唤体不存档，休眠或收到宿主的 `resetboss` 就移除。两者都卸脑、关闭普通重选和留敌回调、设无敌和不可点击／不可索敌，添宿主来源的 5 点位面加成。巨口直接进召唤咬，双翼直接进飞行散弹；二者的图都有自己的动画退场。召唤入口清固定掉落，巨口另清节庆附加、双翼撤冬季装饰回调。两处 `SetLoot(nil)` 本身不擦除共享概率表，正常退场也不走死亡掉落帧。 [首领构造入口](../../../raw/current/scripts/stategraphs/SGshrouden.lua#L374-L389) · [巨口构造](../../../raw/current/scripts/prefabs/shadowthrall_mouth.lua#L188-L215) · [双翼构造](../../../raw/current/scripts/prefabs/shadowthrall_wings.lua#L127-L152) · [位面调值](../../../raw/current/scripts/tuning.lua#L9763) · [SetLoot 和共享表](../../../raw/current/scripts/components/lootdropper.lua#L26-L38) · [正常退场](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L1062-L1078) [双翼退场](../../../raw/current/scripts/stategraphs/SGshadowthrall_wings.lua#L527-L550)

## 常规实体的索敌、掉落和存读

- 巨口 800 生命，普通攻击周期 4 秒、范围参数 4，潜伏切为 8 秒、12。索敌每 3 秒，已有玩家目标在严格 12 内时跳过重选，其他情况找 12 内最近可见活玩家；留敌要求可索敌且距自身严格小于 40。多个巨口共用按目标实体索引的咬击预约：已预约同一目标可续用；新预约须自身没有别的预约、目标有效、公共项为空，潜伏方另让给锁定同目标且不在冷却的显形巨口。普通咬结束通常留 3 秒共享门，潜伏咬第 22 帧交 4 秒门。移除会清该实例仍持有的预约，也会删替身。存档只额外记潜伏标志，读档进潜伏待机。 [常量](../../../raw/current/scripts/tuning.lua#L7744-L7759) · [潜伏调值切换](../../../raw/current/scripts/prefabs/shadowthrall_mouth.lua#L37-L67) · [索敌与预约](../../../raw/current/scripts/prefabs/shadowthrall_mouth.lua#L82-L148) · [找最近玩家](../../../raw/current/scripts/simutil.lua#L64-L81) · [清理与读档](../../../raw/current/scripts/prefabs/shadowthrall_mouth.lua#L150-L168) · [普通咬释放](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L797-L809) [潜伏咬释放](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L1206-L1215)
- 双翼 800 生命，周期 4 秒、范围参数 8。出场和隐形阶段跳过重选。若当前玩家目标的水平距离严格小于 8 加目标物理半径，或犄角吞下双翼当前或上一个目标，也跳过本轮重选；其余情况从自身严格 12 以内找最近的可见活玩家。留敌先过 `CanTarget`，再要求目标、手或角至少一者离双翼严格小于 40；所以队友在身边可以保住很远的目标。受击消息有施害者，且当前无满足上述近距条件的玩家目标时，才尝试对施害者调用 `SetTarget`。由无敌人变为有敌人时把新目标建议给队友。实际轮转和强制请求见[[reference/mechanisms/ai/shadowthrall-mouth-wings-brains|两种行为树]]。 [双翼选敌和分享](../../../raw/current/scripts/prefabs/shadowthrall_wings.lua#L30-L100) · [最近目标判定](../../../raw/current/scripts/components/combat.lua#L346-L348) · [范围](../../../raw/current/scripts/tuning.lua#L7737-L7742) · [水平距离](../../../raw/current/scripts/entityscript.lua#L1432-L1449) [找最近玩家](../../../raw/current/scripts/simutil.lua#L64-L81) · [索敌与保敌范围](../../../raw/current/scripts/tuning.lua#L7758-L7759)
- 常规战斗死亡按固定条和概率条分别结算。巨口在第 53 帧掉 3 件[[reference/prefabs/voidcloth|暗影碎布]]、1 份纯粹恐惧和 2 份噩梦燃料，另分别以基础 33%、50%、67% 各判是否多给一份；蛇年活动装配另加 5 条必定的幸运黄金。双翼第 32 帧结算，暗影碎布 2＋67%、纯粹恐惧 2＋33%、噩梦燃料 1＋67%，其冬季特殊装饰回调要手、角的引用都为空。概率条由有效施害者的通用运气修正。详细帧与敌人变更见[[reference/stategraphs/SGshadowthrall-mouth-wings|两种状态图]]。 [巨口表](../../../raw/current/scripts/prefabs/shadowthrall_mouth.lua#L16-L27) [蛇年加表](../../../raw/current/scripts/prefabs/shadowthrall_mouth.lua#L224-L230) [活动装配](../../../raw/current/scripts/prefabs/shadowthrall_mouth.lua#L334-L336) · [双翼表](../../../raw/current/scripts/prefabs/shadowthrall_wings.lua#L18-L28) [冬季回调](../../../raw/current/scripts/prefabs/shadowthrall_wings.lua#L156-L161) · [结算帧](../../../raw/current/scripts/stategraphs/SGshadowthrall_mouth.lua#L397-L403) [双翼结算帧](../../../raw/current/scripts/stategraphs/SGshadowthrall_wings.lua#L211-L217) · [运气与概率表](../../../raw/current/scripts/components/lootdropper.lua#L163-L183) [取表](../../../raw/current/scripts/components/lootdropper.lua#L213-L225)

## 验证记录

Steam 26474873 静态回源，覆盖两项真体及实际组件和队伍消费。未运行游戏，未实测多人轮转、动画打断或首领场地边界。武器、投射物独立工厂和完整首领战由各自入口承接。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/shadow-creatures-index|梦魇与暗影生物]]。
