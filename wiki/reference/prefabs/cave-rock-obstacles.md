---
title: "喷气孔与块状废墟（cave_vent_rock、ruins_cavein_obstacle）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "喷气孔是可采掘的洞穴热源，有活动暗影裂隙时选择瘴气模式，世界生成可预设采掘量和掉落表。块状废墟来自远古守护者触发的落石，落地按目标类型结算并形成可采掘障碍。"
aliases: ["cave_vent_rock", "ruins_cavein_obstacle", "喷气孔", "块状废墟", "挖喷气孔", "喷气孔产物", "喷气孔瘴气", "远古守护者落石", "遗迹落石障碍", "远古守护者撞墙"]
tags: [prefab, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/cave_vents.lua", "prefabs/ruins_cavein_obstacle.lua", "prefabs/minotaur.lua", "components/lootdropper.lua", "components/riftspawner.lua", "components/timer.lua", "components/map.lua", "map/rooms/cave/vents.lua", "entityscript.lua", "stringutil.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
size_class: simple
status: active
---

# 喷气孔与块状废墟（cave_vent_rock、ruins_cavein_obstacle）

## 快速判断

- 洞穴喷气孔可采掘。默认选热气模式，暗影裂隙在活动池中时选择瘴气。预设尺寸与掉落表来自房间布置数据，可在读档恢复。 [喷气类型](../../../raw/current/scripts/prefabs/cave_vents.lua#L42-L51) · [预设](../../../raw/current/scripts/map/rooms/cave/vents.lua#L32-L40) · [读档](../../../raw/current/scripts/prefabs/cave_vents.lua#L313-L331)
- 块状废墟是远古守护者触发落石后留在场上的障碍。合格落地才结算周围目标，之后转成障碍碰撞，采掘完成给石头和概率燧石。 [守护者生成](../../../raw/current/scripts/prefabs/minotaur.lua#L344-L383) · [落点](../../../raw/current/scripts/prefabs/ruins_cavein_obstacle.lua#L183-L213) · [掉落表](../../../raw/current/scripts/prefabs/ruins_cavein_obstacle.lua#L16-L21)

## 喷气孔

`cave_vent_rock` 注册于 `cave_vents.lua`，简中「喷气孔」。双端先构造带地图图标的矿石外观，主模拟挂载掉落、温度、检视、采掘、计时及作祟 helper。世界生成的 `BGVentsRoom` 对同一注册设初始规格，可下发中档或小档的剩余工作量以及对应掉落表名。同一房间表另列[[reference/prefabs/cave_vent_mite#注册与生成|地热螨]]生成器。[同房间的生成器](../../../raw/current/scripts/map/rooms/cave/vents.lua#L43-L53) [注册](../../../raw/current/scripts/prefabs/cave_vents.lua#L449-L457) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L343505-L343507) · [构造](../../../raw/current/scripts/prefabs/cave_vents.lua#L359-L421) · [房间预设](../../../raw/current/scripts/map/rooms/cave/vents.lua#L32-L40) · [房间接线](../../../raw/current/scripts/map/rooms/cave/vents.lua#L54-L70)

| 初始规格 | `MINE` 工作量 | 挖完后该规格的共享表 |
|---|---:|---|
| 完整 | 6 | 石头×3，蓝宝石和红宝石各有一条基础 5% 的概率项 |
| 中档 | 4 | 石头×2 |
| 小档 | 2 | 石头×1 |

工厂默认完整规格。初始中档、小档使用 `cave_vent_rock_med`、`cave_vent_rock_low` 作为掉落表键。未采完时，剩余工作量 `<= 2` 为小档、`> 2` 且 `<= 4` 为中档，这两档会缩小碰撞胶囊。采掘回调保持原掉落表。采掘量启用组件存档，读档时从剩余量还原外观和碰撞，Prefab 另恢复保存的 `set_loot_table`。 [配置](../../../raw/current/scripts/tuning.lua#L8973-L8976) · [三张表](../../../raw/current/scripts/prefabs/cave_vents.lua#L53-L71) · [判档与读档回调](../../../raw/current/scripts/prefabs/cave_vents.lua#L132-L151) · [采掘完成](../../../raw/current/scripts/prefabs/cave_vents.lua#L248-L257) · [保存掉落表](../../../raw/current/scripts/prefabs/cave_vents.lua#L313-L331) · [工作量存档设置](../../../raw/current/scripts/prefabs/cave_vents.lua#L413-L421)

### 热气与瘴气

- 暗影裂隙在裂隙管理器的活动池里时选择瘴气，否则为热气。瘴气开启时显示红色喷口并添加 `miasma_venter` 标签。非世界填充时若有瘴气管理器，进入瘴气模式会尝试在周边八处造雾，后续计时每次向随机方向一格处提交造雾。热气与瘴气的喷发动画和声音都有醒态门禁。瘴气的造雾调用在该门禁之外。供热函数的热气值为 120，瘴气值为 90，均作 `heater` 的热源值。 [类型](../../../raw/current/scripts/prefabs/cave_vents.lua#L42-L51) · [活动池](../../../raw/current/scripts/components/riftspawner.lua#L316-L323) · [模式与喷发](../../../raw/current/scripts/prefabs/cave_vents.lua#L164-L245) · [热源](../../../raw/current/scripts/prefabs/cave_vents.lua#L286-L299) · [数值](../../../raw/current/scripts/tuning.lua#L8993-L8999)
- 裂隙池变更事件会重选模式。只有模式改变或进行世界填充初始化时才执行旧模式的停止回调与新模式的启动回调。睡眠事件暂停当时运行的喷发计时器，唤醒事件续跑已暂停的计时器。若喷气孔在睡眠中切换模式，启动回调仍可新建一个未暂停的喷发计时器。作祟命中会把已有喷发计时器的剩余量设为一帧，暂停中的表仍保持暂停。蟾蜍毒气选择与计时兑现目前留在注释内。 [模式重选与计时](../../../raw/current/scripts/prefabs/cave_vents.lua#L260-L283) · [模式起表](../../../raw/current/scripts/prefabs/cave_vents.lua#L198-L211) · [瘴气起表](../../../raw/current/scripts/prefabs/cave_vents.lua#L233-L241) · [默认起表](../../../raw/current/scripts/components/timer.lua#L36-L54) · [强制喷发与睡醒](../../../raw/current/scripts/prefabs/cave_vents.lua#L333-L357) · [事件与初始化](../../../raw/current/scripts/prefabs/cave_vents.lua#L429-L452) · [调节余量](../../../raw/current/scripts/components/timer.lua#L104-L114)
- 喷气的可见表现来自本体动画，[[reference/prefabs/cave_vent_ground_fx|喷气孔地面特效]] 在宿主文件只登记依赖。可部署的 [[reference/prefabs/fumarole-trap|煤炭陷阱]] 是独立的物品与热源。 [依赖](../../../raw/current/scripts/prefabs/cave_vents.lua#L8-L17) · [动画](../../../raw/current/scripts/prefabs/cave_vents.lua#L164-L171)

## 块状废墟

`ruins_cavein_obstacle` 的简中名称键为「块状废墟」，检视改用 `inspectable.nameoverride = "ROCK"` 选角色描述文案。本体带 `boulder` 和 `charge_barrier`，两个效果入口分别是落地碰撞和矿体的采掘回调。 [主注册](../../../raw/current/scripts/prefabs/ruins_cavein_obstacle.lua#L360-L361) · [名称键](../../../raw/current/scripts/languages/chinese_s.po#L351655-L351657) · [标签和组件](../../../raw/current/scripts/prefabs/ruins_cavein_obstacle.lua#L283-L330) · [检视查键](../../../raw/current/scripts/stringutil.lua#L364-L376)

1. 远古守护者的碰撞回调先筛实体有效、近期命中标记、玩家标签和速度平方。随后撞到带 `quake_on_charge` 的对象并过 `ram_quake` 冷却才尝试落石。有出生点且守护者距出生点严格小于 25 才搜索，随机做 3～4 轮，每轮至多挑 8 个候选，只对可通行且距离候选点 4 内无该标签柱子的点排延迟生成。撞废墟的 `charge_barrier` 是另外的眩晕信号。 [碰撞过滤](../../../raw/current/scripts/prefabs/minotaur.lua#L254-L291) · [冷却](../../../raw/current/scripts/prefabs/minotaur.lua#L207-L216) · [选点与生成](../../../raw/current/scripts/prefabs/minotaur.lua#L341-L383)
2. `fall` 生成警示影并从高度 35 落下，在高度不超过 0.2 时调用地图的视觉地面判定，失败就删除落石。通过后才检查 `Map:IsPointNearHole`：按带 `groundhole` 标签实体的外半径、默认 0.5 的外围余量及可选内半径判定，外半径和余量都可由该实体覆写。命中时生成地面碎屑并删除落石。其余有效落点按半径 6 扫描目标，跳过自身及带排除标签的实体，再按优先级尝试三类条件：带 `smashable` 且有生命组件的目标调 `Kill`，可工作的非捕网目标调 `Destroy`，其余存活且有战斗组件的目标要再过距中心严格小于 3 的门禁，才以 40 为伤害参数调用 `GetAttacked`。 [开始掉落](../../../raw/current/scripts/prefabs/ruins_cavein_obstacle.lua#L219-L238) · [地面分支](../../../raw/current/scripts/prefabs/ruins_cavein_obstacle.lua#L183-L204) · [视觉地面判断](../../../raw/current/scripts/entityscript.lua#L1847-L1849) · [地洞标签](../../../raw/current/scripts/components/map.lua#L206) · [近洞范围](../../../raw/current/scripts/components/map.lua#L214-L225) · [地面碎屑](../../../raw/current/scripts/prefabs/ruins_cavein_obstacle.lua#L66-L71) · [落地与范围](../../../raw/current/scripts/prefabs/ruins_cavein_obstacle.lua#L133-L176) · [伤害参数](../../../raw/current/scripts/tuning.lua#L6599)
3. 落地 0.5 秒后换成固定障碍，按周围角色位置调整碰撞半径，避免先挤住角色。矿体用 6 点 `MINE` 工作量。挖完生成 [[reference/prefabs/ruins_cavein_obstacle_rubble_fx|块状废墟的碎屑表现]] 并发声，然后结算两块石头和基础概率 60% 的燧石。宿主播破碎动画，动画结束触发侵蚀清理。 [逐步恢复碰撞](../../../raw/current/scripts/prefabs/ruins_cavein_obstacle.lua#L81-L131) · [落地后排程](../../../raw/current/scripts/prefabs/ruins_cavein_obstacle.lua#L151-L163) · [矿体接线](../../../raw/current/scripts/prefabs/ruins_cavein_obstacle.lua#L296-L301) · [工作量](../../../raw/current/scripts/tuning.lua#L856) · [采完回调](../../../raw/current/scripts/prefabs/ruins_cavein_obstacle.lua#L16-L43) · [逐项概率](../../../raw/current/scripts/components/lootdropper.lua#L213-L224)

## 验证记录

- 源码审阅（2026-11-21，Steam buildid 26474873）：实际注册和名称，喷气孔模式、基本产出与工作量存档，守护者落石选点、落地门禁和采掘结算。
- 未覆盖全部洞穴布点、瘴气场内部传播、引擎物理与角色实际伤害表现。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-natural-resources-index|野生采集物与地貌]]。
