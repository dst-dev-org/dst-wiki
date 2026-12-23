---
title: "猎犬丘（houndmound）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "以猎犬为常规出巢单位的地表巢丘，具有 300 生命。苏醒开启定时放犬，非致命受击或通过条件的作祟尝试放出丘内全部库存。自然出巢与主动迎敌各有品种选择链。丘体死亡时通用生成门槛拦下新放犬，丘体掉猎犬牙和骨头碎片，并有几率出宝石。"
aliases: ["houndmound", "猎犬丘", "猎犬巢", "猎犬丘放犬", "猎犬牙来源"]
tags: [prefab, building, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/houndmound.lua", "prefabs/hound.lua", "brains/houndbrain.lua", "components/childspawner.lua", "components/worldsettingstimer.lua", "components/health.lua", "worldsettingsutil.lua", "worldsettings_overrides.lua", "tuning.lua", "map/rooms/forest/blockers.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 猎犬丘（houndmound）

## 快速判断

- 职责与适用：猎犬丘以 300 生命承受战斗伤害。苏醒开启定时出巢，非致命受击有一次批量放犬尝试。鬼魂作祟还要通过概率与索敌。查出巢品种看[自然出巢与主动迎敌](#自然出巢与主动迎敌)，查丘体清除与掉落看[摧毁与掉落](#摧毁与掉落)。
- 优先使用：查出巢周期需要读取 `childspawner` 的周期。工厂传给 `worldsettingstimer` 注册助手的两个名义上限交叉，实际计时另取出巢组件本身的周期。[工厂周期绑定](../../../raw/current/scripts/prefabs/houndmound.lua#L176-L186)、[外部计时器调度](../../../raw/current/scripts/worldsettingsutil.lua#L87-L121)
- 重要副作用：受击与作祟都可能请求一批猎犬应战，常规出犬另由苏醒开启的定时器处理。[出巢构造](../../../raw/current/scripts/prefabs/houndmound.lua#L141-L213)
- 修改边界：伤害和狗池由主模拟处理，地图图标和障碍由工厂预先设置。[入口](../../../raw/current/scripts/prefabs/houndmound.lua#L141-L213)

## 注册与构造

| 注册／显示名 | 构造与初始化 |
|---|---|
| `houndmound`／猎犬丘 | 文件只返回该结构。`fn` 设置障碍、动画 `hound_base`、地图图标和 `structure`、`houndmound` 等标签。主模拟注册生命、出巢、季节监听、受击、死亡、作祟、检查与下雪处理。地表森林的房间配置可生成。[工厂](../../../raw/current/scripts/prefabs/houndmound.lua#L141-L213)、[简中键](../../../raw/current/scripts/languages/chinese_s.po#L346760-L346762)、[房间配置样例](../../../raw/current/scripts/map/rooms/forest/blockers.lua#L117-L127) |

## 关联机制导航

| 入口 | 用途与定位 |
|---|---|
| [[reference/components/childspawner|childspawner]] | 管理丘内库存与外出猎犬，判定是否能出巢及采用哪种猎犬。[实际出巢](../../../raw/current/scripts/components/childspawner.lua#L615-L629)、[稀有品种优先级](../../../raw/current/scripts/components/childspawner.lua#L517-L529) |
| [[reference/components/worldsettingstimer|worldsettingstimer]] | 处理受世界设置控制的出巢、补员计时。存读档基于名义上限换算。[绑定与预载](../../../raw/current/scripts/worldsettingsutil.lua#L71-L121)、[保存与载入](../../../raw/current/scripts/components/worldsettingstimer.lua#L176-L202) |
| [[reference/prefabs/houndstooth|猎犬牙]]、[[reference/prefabs/boneshard|骨头碎片]] | 查丘体固定掉落的实物条目。 |

## 自然出巢与主动迎敌

普通设置每座新丘随机容纳 2 或 3 只记在该丘名下的猎犬。补员基准 180 秒，自然连续出巢基准 30 秒，各有 ±10% 波动。丘体苏醒调用 `StartSpawning` 将出巢计时置零，并开循环声。睡眠回调关声，定时出巢在丘体休眠时排队，唤醒后才尝试生成。存档若沿用旧 `childspawner` 内部计时数据，加载前会换算进世界计时器。[默认值](../../../raw/current/scripts/tuning.lua#L1129-L1133)、[基础时段](../../../raw/current/scripts/tuning.lua#L19-L20)、[周期波动](../../../raw/current/scripts/components/childspawner.lua#L153-L163)、[唤醒置零](../../../raw/current/scripts/components/childspawner.lua#L262-L269)、[丘体回调](../../../raw/current/scripts/prefabs/houndmound.lua#L128-L139)、[生成与补员计时](../../../raw/current/scripts/worldsettingsutil.lua#L34-L59)、[预载迁移](../../../raw/current/scripts/worldsettingsutil.lua#L71-L84)

| 触发 | 出巢与选种 |
|---|---|
| 自然计时 | 常规是 `hound`。冬季把稀有品种设为 `icehound`，夏季设为 `firehound`，两者基础概率均为 20%。春秋把季节稀有概率置零。[季节映射](../../../raw/current/scripts/prefabs/houndmound.lua#L87-L99)、[更新订阅](../../../raw/current/scripts/prefabs/houndmound.lua#L176-L189) |
| 活着时受击 | `SpawnAllGuards` 按回调当时的丘内库存逐只尝试。主动选种先按世界 `cycles` 和 `HOUND_SPECIAL_CHANCE` 做一次幸运判定。通过时冬／春请求冰猎犬，夏／秋请求火猎犬，未通过则请求普通猎犬。`childspawner` 还会先按当前季节做自己的稀有判定，命中时可覆盖主动请求。成功生成且可战斗的迎击犬会设攻击者为目标，并暂缓攻击 1.5 至不足 3.5 秒。[主动选种与逐只尝试](../../../raw/current/scripts/prefabs/houndmound.lua#L30-L73)、[阈值表](../../../raw/current/scripts/tuning.lua#L1491-L1498)、[稀有结果优先](../../../raw/current/scripts/components/childspawner.lua#L517-L529) |
| 鬼魂作祟 | 先要求丘的出巢门槛通过，再作一半概率判定。在距离 25 内查找可被丘体战斗组件选中、带 `_combat` 且通过排除标签的目标，找到才走同一批量放犬回调。猎犬、丘、玩家鬼魂等在排除表中。[作祟索敌](../../../raw/current/scripts/prefabs/houndmound.lua#L101-L126)、[一半概率](../../../raw/current/scripts/tuning.lua#L3061)、[出巢门槛](../../../raw/current/scripts/components/childspawner.lua#L717-L727) |

世界设置可改变巢丘容量、周期或启用状态。未启用时新构造会清空丘内库存，已存档的库存需结合组件加载检查。成功出巢的猎犬通过 `homeseeker` 取得巢丘作为家，默认猎犬 Brain 把家位用于追击范围和游荡目标。[世界设置分档](../../../raw/current/scripts/worldsettings_overrides.lua#L639-L674)、[禁用初始化](../../../raw/current/scripts/prefabs/houndmound.lua#L176-L186)、[库存读档](../../../raw/current/scripts/components/childspawner.lua#L434-L454)、[分配家位](../../../raw/current/scripts/components/childspawner.lua#L457-L474)、[默认猎犬 Brain](../../../raw/current/scripts/prefabs/hound.lua#L524-L542)、[家位距离](../../../raw/current/scripts/brains/houndbrain.lua#L53-L63)、[游荡](../../../raw/current/scripts/brains/houndbrain.lua#L231-L243)

## 摧毁与掉落

战斗伤害把丘体生命打到零会触发 `death`。死亡回调调用 `ReleaseAllChildren`，实际生成门槛拦住生命已经归零的丘，所以这里不会追加放犬。回调移除碰撞、播放死亡动画、停循环声，并在丘的位置掉猎犬牙 ×3 和骨头碎片 ×2。概率表还分别列红宝石 1% 和蓝宝石 1%。[死亡门槛和事件](../../../raw/current/scripts/components/health.lua#L547-L591)、[死亡回调](../../../raw/current/scripts/prefabs/houndmound.lua#L75-L85)、[出巢门槛与批量释放](../../../raw/current/scripts/components/childspawner.lua#L721-L773)、[掉落表](../../../raw/current/scripts/prefabs/houndmound.lua#L19-L28)

## 验证记录

- 2026-11-21，Steam build 26474873。静态追查工厂、通用出巢和计时、季节和选种、猎犬 Brain 与死亡顺序，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-settlements-index|聚落与巢穴设施]]。
