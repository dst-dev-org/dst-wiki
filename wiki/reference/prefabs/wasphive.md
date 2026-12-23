---
title: "杀人蜂蜂窝（wasphive）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "杀人蜂蜂窝按玩家远近迟滞、受击、点燃和作祟尝试放蜂。普通池补充与周期放出有不同字段、门禁与结果。"
aliases: ["wasphive","杀人蜂蜂窝","杀人蜂窝","杀人蜂蜂窝靠近出蜂","杀人蜂蜂窝掉落"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wasphive.lua","languages/chinese_s.po","components/childspawner.lua","components/playerprox.lua","components/health.lua","components/combat.lua","components/lootdropper.lua","standardcomponents.lua","worldsettingsutil.lua","worldsettings_overrides.lua","tuning.lua","map/forest_map.lua","prefabs/bee.lua","simutil.lua"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 杀人蜂蜂窝（wasphive）

## 快速判断

- 发现距离小于 10 的可见活玩家时进入近态，仍有可见活玩家的距离小于 13 时保持近态。首次探测到的玩家若已点亮 `wormwood_bugs`，本次近端转换仍发生，放蜂请求跳过。受击、点燃及作祟另有入口。[点燃、接近与受击](../../../raw/current/scripts/prefabs/wasphive.lua#L14-L53)、[作祟](../../../raw/current/scripts/prefabs/wasphive.lua#L64-L90)、[接线](../../../raw/current/scripts/prefabs/wasphive.lua#L155-L163)、[迟滞条件](../../../raw/current/scripts/components/playerprox.lua#L44-L60)、[最近可见活玩家](../../../raw/current/scripts/simutil.lua#L64-L80)、[远端范围检测](../../../raw/current/scripts/simutil.lua#L159-L171)
- 默认普通池 5、紧急池 8，靠填满两池及补充积累。普通周期出蜂启动旗标默认关闭，且构造中写入的 `childspawner` 字段未配置默认 `childname`；实际防卫按显式 `killerbee` 调用。[配置](../../../raw/current/scripts/prefabs/wasphive.lua#L131-L158)、[默认字段](../../../raw/current/scripts/components/childspawner.lua#L52-L80)、[两池初始化](../../../raw/current/scripts/components/childspawner.lua#L315-L329)、[名称选择](../../../raw/current/scripts/components/childspawner.lua#L517-L528)

## 注册与构造

| 注册与显名 | 工厂及身份 | 差异与证据 |
|---|---|---|
| `wasphive` 杀人蜂蜂窝 | 唯一工厂返回，带 `hive`、`structure`、`WORM_DANGER`，具有网络、地图图标及碰撞。主模拟上限 250 生命值 | 动画 bank／build 为 `wasphive`。地表 `angrybees` 映射包含巢体与散置的 `killerbee`。[构造与端边界](../../../raw/current/scripts/prefabs/wasphive.lua#L96-L129)、[返回](../../../raw/current/scripts/prefabs/wasphive.lua#L172-L181)、[简中名](../../../raw/current/scripts/languages/chinese_s.po#L354580-L354582)、[布点映射](../../../raw/current/scripts/map/forest_map.lua#L210) |

## 关联机制导航

| 对象 | 本设施如何使用 | 入口与证据 |
|---|---|---|
| `childspawner`、`worldsettingstimer` | 两池与定时补充，PreLoad 接入旧子体计时存档迁移 | [[reference/components/childspawner]]、[[reference/components/worldsettingstimer]]。[旧档接线](../../../raw/current/scripts/prefabs/wasphive.lua#L92-L94)、[挂载](../../../raw/current/scripts/prefabs/wasphive.lua#L131-L146)、[兼容数据](../../../raw/current/scripts/worldsettingsutil.lua#L71-L84) |
| `playerprox`、`combat`、`health`、`hauntable` | 接近、受击、死亡和作祟条件各走不同回调 | [[reference/components/playerprox]]、[[reference/components/combat]]、[[reference/components/health]]、[[reference/components/hauntable]]。[生命值](../../../raw/current/scripts/prefabs/wasphive.lua#L127-L129)、[挂载](../../../raw/current/scripts/prefabs/wasphive.lua#L155-L174) |
| `burnable`、`propagator`、`lootdropper`、`inspectable` | 大型燃烧、中型传播、固定掉落和检查，共有覆雪表现 | [[reference/components/burnable]]、[[reference/components/propagator]]、[[reference/components/lootdropper]]、[[reference/components/inspectable]]。[挂载](../../../raw/current/scripts/prefabs/wasphive.lua#L148-L170) |
| `killerbee`、`honey`、`honeycomb` | 防卫子体和固定掉落 | [[reference/prefabs/bee-fireflies]]、[[reference/prefabs/honey]]、[[reference/prefabs/honeycomb]]。[实际放蜂](../../../raw/current/scripts/prefabs/wasphive.lua#L14-L53)、[固定表](../../../raw/current/scripts/prefabs/wasphive.lua#L149-L150) |

## 两个蜂池怎样补充和释放

- **补充。** 初始化用 `SetMaxChildren` 和 `SetMaxEmergencyChildren`，两者按上限减巢外数设置池内数，新巢在默认设置下分别为 5、8。世界设置计时器到期时，若开启恢复且仍有缺口，`DoRegen` 给每个未满池加 1。基础周期 20 秒，组件默认波动 ±10%，世界设置可改周期、容量和紧急人数统计半径。关闭设置时普通池构造置零、世界设置计时器停用，紧急释放另受 `canemergencyspawn` 禁用。组件读档仍可装回普通池内数，之后若满足普通池门禁，显式调用可放出这些蜂。[恢复存档池](../../../raw/current/scripts/components/childspawner.lua#L434-L454)、[两池门禁](../../../raw/current/scripts/components/childspawner.lua#L721-L737)、[容量与设置门禁](../../../raw/current/scripts/prefabs/wasphive.lua#L131-L146)、[基础参数](../../../raw/current/scripts/tuning.lua#L1156-L1161)、[可配置数值](../../../raw/current/scripts/worldsettings_overrides.lua#L1216-L1245)、[周期抽取](../../../raw/current/scripts/components/childspawner.lua#L113-L119)、[默认波动](../../../raw/current/scripts/components/childspawner.lua#L153-L163)、[补充两池](../../../raw/current/scripts/components/childspawner.lua#L185-L193)、[设置池容量](../../../raw/current/scripts/components/childspawner.lua#L315-L329)、[计时回调](../../../raw/current/scripts/worldsettingsutil.lua#L50-L58)
- **普通周期通道。** 工厂设置了周期和计时器，但未调用 `StartSpawning()`。组件初始化的 `spawning=false` 阻止普通周期放出；若只补开关，组件读取的 `childname` 仍为空，默认 `SpawnChild()` 也得不到 `killerbee`。正面例子是[[reference/prefabs/beehive|野生蜂窝]]，为周期放工蜂同时配置正确名字和启动门禁。[构造接线](../../../raw/current/scripts/prefabs/wasphive.lua#L127-L176)、[原始字段](../../../raw/current/scripts/components/childspawner.lua#L52-L80)、[默认名字消费](../../../raw/current/scripts/components/childspawner.lua#L517-L576)、[普通释放](../../../raw/current/scripts/components/childspawner.lua#L615-L623)、[周期条件](../../../raw/current/scripts/worldsettingsutil.lua#L34-L46)
- **显式释放。** 接近、受击、点燃均调用 `ReleaseAllChildren(...,"killerbee")`；作祟先要通过普通池能放蜂和随机门禁，再查 25 内可战斗目标并借用受击回调。普通池先尝试，成功才扣池并登记巢外子体，失败三次结束该轮尝试；紧急池按统计范围内非幽灵玩家数（每人 1 个）设预算，按 `maxemergencychildren - emergencychildreninside` 计占用，已死且未补回的紧急蜂仍占预算。池内库存和设置门禁仍要满足。统计半径默认为 25，可随世界设置变动。生成还需要可用落点，对有无敌标记的目标可早退。潜在 13 只为两池的默认合计容量，实际单次成功释放数还取决于这些条件。[三个触发入口](../../../raw/current/scripts/prefabs/wasphive.lua#L14-L53)、[作祟门禁](../../../raw/current/scripts/prefabs/wasphive.lua#L64-L90)、[查落点与设目标](../../../raw/current/scripts/components/childspawner.lua#L547-L575)、[产出计数及配额](../../../raw/current/scripts/components/childspawner.lua#L615-L665)、[释放条件](../../../raw/current/scripts/components/childspawner.lua#L717-L737)、[死蜂清场](../../../raw/current/scripts/components/childspawner.lua#L749-L755)、[双池顺序](../../../raw/current/scripts/components/childspawner.lua#L758-L792)
- **接近如何重复触发。** 组件用默认 `AnyPlayer` 模式，醒来开启检查。远状态选择严格小于 10 的最近可见活玩家，先置近态，再调用宿主。仍有任一可见活玩家距巢严格小于 13 时，后到的玩家不会再触发近端。技能只豁免该次接近释放，受击与作祟走独立门禁；杀人蜂自己的周期索敌和生成时传入攻击者也各有接线。[AnyPlayer](../../../raw/current/scripts/components/playerprox.lua#L44-L60)、[最近可见活玩家](../../../raw/current/scripts/simutil.lua#L64-L80)、[远端范围检测](../../../raw/current/scripts/simutil.lua#L159-L171)、[默认模式](../../../raw/current/scripts/components/playerprox.lua#L127-L158)、[调度](../../../raw/current/scripts/components/playerprox.lua#L190-L218)、[豁免位置](../../../raw/current/scripts/prefabs/wasphive.lua#L33-L53)、[杀人蜂周期索敌](../../../raw/current/scripts/prefabs/bee.lua#L112-L124)、[生成时的目标](../../../raw/current/scripts/components/childspawner.lua#L554-L568)

## 拆毁与着火

死亡回调先移除出蜂组件再掉落 3 蜂蜜＋1 蜜脾，致死击的受击回调在死亡处理之后。直接烧尽则使用通用烧毁回调，陆地上生成一团灰烬后移除；燃烧时被击杀的固定战利品由 `lootdropper` 的燃烧改写分支处理，详见[[reference/prefabs/beehive#拆毁与着火|蜂窝同一拆毁机制]]。[点燃与死亡](../../../raw/current/scripts/prefabs/wasphive.lua#L14-L31)、[固定掉落与回调接线](../../../raw/current/scripts/prefabs/wasphive.lua#L149-L165)、[扣到零的死亡事件](../../../raw/current/scripts/components/health.lua#L584-L603)、[扣血](../../../raw/current/scripts/components/combat.lua#L678-L687)、[受击回调顺序](../../../raw/current/scripts/components/combat.lua#L715-L719)、[直接烧尽](../../../raw/current/scripts/standardcomponents.lua#L18-L44)、[选择烧毁回调](../../../raw/current/scripts/standardcomponents.lua#L190-L197)、[战利品改写](../../../raw/current/scripts/components/lootdropper.lua#L415-L445)

## 常见陷阱与限制

- **补充与放出。** 普通池补充有独立计时，普通周期放蜂未启动，组件的默认 `childname` 为空。接近、受击和点燃时，宿主按各自门禁显式指定 `killerbee`，实际放出还要有池内库存和可用落点。[宿主触发](../../../raw/current/scripts/prefabs/wasphive.lua#L14-L53)、[构造配置](../../../raw/current/scripts/prefabs/wasphive.lua#L127-L176)、[组件初值](../../../raw/current/scripts/components/childspawner.lua#L52-L80)、[生成与放蜂条件](../../../raw/current/scripts/components/childspawner.lua#L547-L575)、[两池门禁](../../../raw/current/scripts/components/childspawner.lua#L717-L737)

## 验证记录

- 核验唯一注册与简中名、两池和世界设置计时、近远切换与技能门禁、受击／烧拆和作祟的实际调用。
- 未覆盖多人场景触发精确时点、随机寻点及世界生成落蜂数量的实测。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-food-storage-index|厨房与储藏设施]]。
