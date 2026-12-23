---
title: 裸鼹蝠（molebat）
created: 2026-11-22
updated: 2026-12-20
type: prefab
summary: 裸鼹蝠由普通档月亮洞穴光放出，可召一只结对同类，使用裸鼹蝠丘打盹，掉怪物肉或裸露鼻孔并另抽鸟粪。
aliases: [molebat, 裸鼹蝠, 裸鼹蝠生成, 裸鼹蝠打盹, 裸鼹蝠掉落]
tags: [prefab, creature, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/molebat.lua, prefabs/cavelightmoon.lua, prefabs/molebathill.lua, prefabs/corpses_defs.lua, components/spawner.lua, components/lootdropper.lua, components/combat.lua, components/eater.lua, components/edible.lua, components/entitytracker.lua, components/timer.lua, components/worldsettingstimer.lua, entityscript.lua, scheduler.lua, tuning.lua, worldsettingsutil.lua, worldsettings_overrides.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 裸鼹蝠（molebat）

## 快速判断

- `molebat` 的简中名是「裸鼹蝠」。[[reference/prefabs/cavelight_small|普通档月亮洞穴光]]放出裸鼹蝠，[[reference/prefabs/ground-burrows#裸鼹蝠丘|裸鼹蝠丘]]供打盹和清理。找食、找丘与召同类由[[reference/mechanisms/ai/molebatbrain|行为树]]发起，动作时点见[[reference/stategraphs/SGmolebat|状态图]]。[注册](../../../raw/current/scripts/prefabs/molebat.lua#L361) [译名](../../../raw/current/scripts/languages/chinese_s.po#L348295-L348297) [生成设置](../../../raw/current/scripts/prefabs/cavelightmoon.lua#L255-L278) [丘的接口](../../../raw/current/scripts/prefabs/molebathill.lua#L59-L73)

## 注册与生成

- 双端使用角色物理、六朝向和 `bat`、`cavedweller`、`lunar_aligned` 等标签。主模拟挂 `SGmolebat`、`molebatbrain`，生命 150，步速 5，攻击伤害 30、周期参数 2 秒、距离参数 2。零时长计时到点时记录当时的 `home` 坐标。[构造](../../../raw/current/scripts/prefabs/molebat.lua#L252-L302) [调值](../../../raw/current/scripts/tuning.lua#L5634-L5644) [初始坐标](../../../raw/current/scripts/prefabs/molebat.lua#L179-L187) [初始计时](../../../raw/current/scripts/prefabs/molebat.lua#L316-L338)
- `cavelightmoon` 普通档装 `spawner`，玩家触发近距回调且没有待生成时请求延迟 5 至不足 10 秒。放出时将子体切到 `fall`，若触发玩家仍有效则建议为战斗目标。世界「从不」使普通洞光的世界生成计时暂停，也使 `resetallysummon` 到期时不给召盟友资格。存档可另恢复已有资格。[近距和放出](../../../raw/current/scripts/prefabs/cavelightmoon.lua#L192-L208) [装配](../../../raw/current/scripts/prefabs/cavelightmoon.lua#L255-L286) [生成器](../../../raw/current/scripts/components/spawner.lua#L230-L244) [放出回调](../../../raw/current/scripts/components/spawner.lua#L280-L291) [世界频率](../../../raw/current/scripts/worldsettings_overrides.lua#L721-L744) [外部计时接线](../../../raw/current/scripts/worldsettingsutil.lua#L158-L179) [开关](../../../raw/current/scripts/worldsettingsutil.lua#L193-L209) [暂停门禁](../../../raw/current/scripts/components/worldsettingstimer.lua#L62-L100) [可召刷新](../../../raw/current/scripts/prefabs/molebat.lua#L179-L188) [资格存读](../../../raw/current/scripts/prefabs/molebat.lua#L200-L214)
- 工厂初次可召计时是 1 至不足 2 个时段。`summon` 事件立即清资格并尝试注册 1 至不足 2 倍 `MOLEBAT_ALLY_COOLDOWN` 的计时，默认基准为 2 个世界日。已有同名计时会拒绝覆盖。正常行为树要求有资格且无盟友引用，状态图实际生成帧只再查落点。找到才生成同类，双方互记 `ally`，新成员进 `fall` 并接收旧家坐标和可能存在的丘引用。新成员的零时长初始化计时仍会在后续调度中把 `home` 改写为自身位置。找不到落点时，事件已经消耗本次机会。[召出及分享](../../../raw/current/scripts/prefabs/molebat.lua#L30-L67) [召唤及坐标计时](../../../raw/current/scripts/prefabs/molebat.lua#L174-L188) [同名计时](../../../raw/current/scripts/components/timer.lua#L36-L49) [初始计时及监听](../../../raw/current/scripts/prefabs/molebat.lua#L324-L351) [零时长调度](../../../raw/current/scripts/scheduler.lua#L276-L292) [常量](../../../raw/current/scripts/tuning.lua#L5634-L5644)

## 索敌、打盹与战利品

- 每 3 秒从半径 5 的候选中优先找可见且能攻击的昆虫，才退到其他候选。搜索排除带 `bat`、`batdisguise` 等标签的对象。保留目标时要求存在已知家坐标，且目标距该点平方距离严格小于 225。挨打时若攻击者存在且无 `bat`，尝试设为目标，并在基准范围 40 内向通过存活等检查的 `bat` 同类建议敌人，累计 5 次 `SuggestTarget` 返回真即停止。目标是处于 `hiding` 状态的玩家时，建议可返回真而实际设敌被拒。[索敌与受击](../../../raw/current/scripts/prefabs/molebat.lua#L98-L150) [装配及常量](../../../raw/current/scripts/prefabs/molebat.lua#L293-L302) [调值](../../../raw/current/scripts/tuning.lua#L5634-L5644) [分享门禁](../../../raw/current/scripts/components/combat.lua#L187-L217) [建议](../../../raw/current/scripts/components/combat.lua#L232-L238) [实际设敌](../../../raw/current/scripts/components/combat.lua#L471-L480)
- `ShouldSleep` 不允许普通自发入睡。丘的 `TRAVEL` 回调触发 `Nap()` 时清意愿，施加 4 点睡意，时长参数为 120 至不足 180 秒。每 2.5 秒检查一次离丘平方距离，丘仍在且大于 36 才由该检查叫醒。通用唤醒条件、20 内带 `character` 的对象和地震开始也可唤醒，地震中打盹意愿不生效。[丘回调](../../../raw/current/scripts/prefabs/molebathill.lua#L69-L73) [睡眠门禁](../../../raw/current/scripts/prefabs/molebat.lua#L69-L96) [地震](../../../raw/current/scripts/prefabs/molebat.lua#L191-L198) [时长](../../../raw/current/scripts/tuning.lua#L5634-L5644) [时段](../../../raw/current/scripts/tuning.lua#L19-L20)
- 醒来重排打盹意愿并取消距离任务。实体仍在模拟更新时，若无同名计时则排 33 帧后标记清巢；实体处在模拟休眠时直接删丘。模拟休眠另可延时 3 秒检查，届时仍缓冲 `BREAK` 才清动作并删追踪的丘。读档时若存的是可召，就直接恢复资格并停止同名计时，随后可走正常召唤；存成正在睡则重新调 `Nap()`。打盹和清巢标志由宿主恢复，计时和可解析的实体引用由各组件承接。[醒来与计时](../../../raw/current/scripts/prefabs/molebat.lua#L152-L188) [直删](../../../raw/current/scripts/prefabs/molebat.lua#L23-L28) [存读和休眠](../../../raw/current/scripts/prefabs/molebat.lua#L200-L250) [计时存读](../../../raw/current/scripts/components/timer.lua#L122-L151) [引用存读](../../../raw/current/scripts/components/entitytracker.lua#L39-L64)
- 食性是杂食。对有 `monstermeat` 标签的食物，`strongstomach` 只阻止按负的基础生命值和负的基础理智值计算损失，裸鼹蝠本身没有理智组件。食物的 `edible:OnEaten` 仍照常执行。地面觅食门禁见[[reference/mechanisms/ai/molebatbrain|行为树]]。死亡权重池每次抽一件，怪物肉权重 2、[[reference/prefabs/batwing|裸露鼻孔]]权重 1；另外以基础 15% 判定[[reference/prefabs/fertilizer-materials|鸟粪]]。成尸路径会先存生成的战利品，普通路径在原地掉落。[食性及装配](../../../raw/current/scripts/prefabs/molebat.lua#L282-L351) [食物效果](../../../raw/current/scripts/components/eater.lua#L166-L170) [两项门禁](../../../raw/current/scripts/components/eater.lua#L211-L242) [吃后](../../../raw/current/scripts/components/eater.lua#L270-L276) [食物回调](../../../raw/current/scripts/components/edible.lua#L183-L186) [鸟粪概率](../../../raw/current/scripts/prefabs/molebat.lua#L18-L21) [掉落抽取](../../../raw/current/scripts/components/lootdropper.lua#L193-L226) [死亡结算](../../../raw/current/scripts/entityscript.lua#L2189-L2200) [尸体配置](../../../raw/current/scripts/prefabs/corpses_defs.lua#L925-L938)

## 验证记录

- 源码审阅：Steam build 26474873 的实体注册、月亮洞穴光放出、召同类、受击、打盹、存读与掉落。
- 未覆盖：地图全部生成模板、尸体腐化共用规则与实机掉落分布。游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
