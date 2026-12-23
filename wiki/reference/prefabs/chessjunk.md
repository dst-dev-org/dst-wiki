---
title: "损坏的发条装置（chessjunk）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "查损坏发条装置的遗迹包装器、三种固定型、锤拆掉落与齿轮重组。"
aliases: ["chessjunk", "chessjunk1", "chessjunk2", "chessjunk3", "chessjunk_spawner", "chessjunk_ruinsrespawner_inst", "损坏的发条装置", "棋子残骸", "发条废料堆", "发条装置修复", "发条装置锤拆", "发条装置掉落"]
tags: [prefab, worldgen, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/chessjunk.lua", "prefabs/ruinsrespawner.lua", "prefabs/gears.lua", "prefabs/clockwork_common.lua", "components/repairable.lua", "components/workable.lua", "components/lootdropper.lua", "componentutil.lua", "entityscript.lua", "map/static_layouts/ruins_start.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 损坏的发条装置（chessjunk）

## 快速判断

- 新装置有 3 点锤击工作量，可直接敲碎结算废料。想重组则用 [[reference/prefabs/clockwork-parts|齿轮]]，每件补 1 点，达到满值 6 时安排 0.7 秒后的重组，期间先锤尽会打断。[工作量与修复](../../../raw/current/scripts/prefabs/chessjunk.lua#L206-L215)、[齿轮](../../../raw/current/scripts/prefabs/gears.lua#L87-L90)、[补量](../../../raw/current/scripts/tuning.lua#L2117)、[重组排程](../../../raw/current/scripts/prefabs/chessjunk.lua#L89-L104)、[锤拆移除](../../../raw/current/scripts/prefabs/chessjunk.lua#L106-L120)
- 锤碎触发发条生成的基础概率为 10%。重组回调实际执行时才尝试交友，并结算原掉落表和一次额外的齿轮机会。[锤碎](../../../raw/current/scripts/prefabs/chessjunk.lua#L106-L120)、[基础概率](../../../raw/current/scripts/tuning.lua#L9401)、[交友与修好掉落](../../../raw/current/scripts/prefabs/chessjunk.lua#L61-L87)

## 随机入口、固定型与名称

`chessjunk` 的随机工厂从 1–3 号里取一个，立即把 prefab 名写成对应的固定型。运行显示与存档使用改后的名字。三个简中键都显示「损坏的发条装置」。三个固定型可各自构造，共用同一工厂逻辑，出生的发条类型权重不同。[随机工厂及注册](../../../raw/current/scripts/prefabs/chessjunk.lua#L225-L252)、[设名](../../../raw/current/scripts/entityscript.lua#L840-L844)、[存档](../../../raw/current/scripts/entityscript.lua#L248-L252)、[三译名](../../../raw/current/scripts/languages/chinese_s.po#L343595-L343607)

| 固定型 | 重组或唤出时的损坏发条 |
|---|---|
| `chessjunk1` | 发条主教 50%，发条骑士 50%。 |
| `chessjunk2` | 发条战车 30%，发条骑士 70%。 |
| `chessjunk3` | 发条战车 30%，发条主教 70%。 |

权重来自按类型选生成物的表达式。[选型](../../../raw/current/scripts/prefabs/chessjunk.lua#L46-L56)

废墟起始布局放 `chessjunk_spawner`，包装器以 `chessjunk_ruinsrespawner_inst` 存档。首生和复位都走 `chessjunk` 随机入口，在册对象是实际生成的固定型残骸。醒着时播放对应型号的受击和待机动画，另放大一团烟；休眠时仍可生成残骸。锤尽和重组都会移除原残骸，包装器随移除注销在册对象；锤拆唤出的或重组出的损坏发条均走残骸的独立生成路径。首生、清场和重置见[[reference/prefabs/clockworks#遗迹刷新包装器|遗迹刷新包装器]]。[布局例](../../../raw/current/scripts/map/static_layouts/ruins_start.lua#L92) · [包装注册](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L84-L101) · [对象注销](../../../raw/current/scripts/prefabs/ruinsrespawner.lua#L1-L11) · [随机入口、回调和工厂接线](../../../raw/current/scripts/prefabs/chessjunk.lua#L231-L252) · [拆修互斥与移除](../../../raw/current/scripts/prefabs/chessjunk.lua#L46-L120)

## 锤拆与齿轮重组

1. 锤拆耗尽先掉物、移除装置。常规表中一条 `trinket_6` 必出。另对同类小玩具、其他小玩具、齿轮、红宝石、绿黄紫橙宝石与铥矿分别掷骰。齿轮和红宝石各基础 25%，四种低概率宝石各 5%，铥矿 1%。发条骑士之年期间，1 号和 2 号另加基础 66% 和 100% 的对应红包机会，红包内包装一块幸运黄金。[表](../../../raw/current/scripts/prefabs/chessjunk.lua#L30-L42)、[挂表与活动](../../../raw/current/scripts/prefabs/chessjunk.lua#L197-L204)、[活动译名](../../../raw/current/scripts/languages/chinese_s.po#L434095-L434097)、[红包内物](../../../raw/current/scripts/prefabs/chessjunk.lua#L145-L159)、[概率条目结算](../../../raw/current/scripts/components/lootdropper.lua#L202-L227)
2. 锤拆另走一次基础 10% 的发条生成判定，正运气降低、负运气提高这个判定。成功会请求落雷，并生成损坏发条，战斗组件可把拆除者设为目标。未出发条时播放金属倒塌。落雷请求的处理见 [[reference/prefabs/lightning]]。[锤拆分流](../../../raw/current/scripts/prefabs/chessjunk.lua#L106-L120)、[战斗目标](../../../raw/current/scripts/prefabs/chessjunk.lua#L74-L77)、[基础概率](../../../raw/current/scripts/tuning.lua#L9401)、[公式](../../../raw/current/scripts/componentutil.lua#L2084-L2090)、[公式接线](../../../raw/current/scripts/componentutil.lua#L2136)
3. 齿轮修复沿用可修材料、工作量低于上限和消耗物品的规则。到 6 点时登记重组并排 0.7 秒，期间锤击仍可结算。若先锤尽，锤拆回调结算并移除实体，移除会取消待执行的重组。重组回调实际执行时才为现有掉落表增加一条基础 10% 的齿轮机会。基础 25% 的共享齿轮条目仍另外结算。随后原处生成[[reference/prefabs/clockworks#生成残骸重组与遗迹复苏|损坏发条]]，先尝试认修理者为领队，尝试失败才查 20 范围内的活玩家。跟随还受领队和跟随机械数量门禁影响。读档发现已排重组标志会重排其回调，沿用存的修理人信息。[工作量修复](../../../raw/current/scripts/components/repairable.lua#L117-L124)、[耗料](../../../raw/current/scripts/components/repairable.lua#L164-L182)、[重组与掉落](../../../raw/current/scripts/prefabs/chessjunk.lua#L80-L104)、[原挂表](../../../raw/current/scripts/prefabs/chessjunk.lua#L197-L215)、[锤拆移除](../../../raw/current/scripts/prefabs/chessjunk.lua#L106-L120)、[移除取消待办](../../../raw/current/scripts/entityscript.lua#L1738-L1754)、[交友回退](../../../raw/current/scripts/prefabs/chessjunk.lua#L61-L77)、[跟随门禁](../../../raw/current/scripts/prefabs/clockwork_common.lua#L231-L269)、[待办存读](../../../raw/current/scripts/prefabs/chessjunk.lua#L128-L143)

未到满量的锤击或修复工作量沿用可工作组件默认设置，存档没有保存这些部分进度。[默认保存开关](../../../raw/current/scripts/components/workable.lua#L27-L39)、[通用存读](../../../raw/current/scripts/components/workable.lua#L106-L120)、[工厂](../../../raw/current/scripts/prefabs/chessjunk.lua#L206-L220)

## 验证记录

- Steam build 26797476 静态核对两个包装器注册、随机入口及固定型、刷新回调、拆修后的名册归属和已有译名。原锤拆与重组审阅所引 Lua 与此版一致。
- 未遍历所有世界生成配置与损坏发条战斗。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-ruins-and-relics-index|遗迹机关、雕像与遗骨]]。
