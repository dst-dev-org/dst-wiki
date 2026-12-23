---
title: "雨量计与温度测量仪（rainometer、winterometer）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "雨量计把世界降水进度映射到表盘，温度测量仪在站址采样环境温度。两者由主模拟每秒刷新，建成与未焦受击动画期间暂停，焦化后停止。"
aliases: ["rainometer", "winterometer", "雨量计", "温度测量仪", "温度计", "雨量计读数", "温度仪读数", "环境温度表", "rainometer_placer", "winterometer_placer", "rainometer_circus", "rainometer_swamp", "winterometer_circus", "winterometer_mystical", "华丽的雨量计", "原始雨量计", "热强度测量器", "装饰温度计"]
tags: [prefab, building, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/rainometer.lua", "prefabs/winterometer.lua", "prefabutil.lua", "languages/chinese_s.po", "recipes.lua", "components/weather.lua", "components/caveweather.lua", "prefabs/cave_network.lua", "components/worldstate.lua", "components/temperatureoverrider.lua", "components/fumarolelocaltemperature.lua", "tuning.lua", "entityscript.lua", "scheduler.lua", "standardcomponents.lua", "components/workable.lua", "components/lootdropper.lua", "prefabs/skinprefabs.lua", "prefabskin.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 雨量计与温度测量仪（rainometer、winterometer）

## 快速判断

- 雨量计读取本分片 `TheWorld.state.pop`，把湿气达到降水阈值的进度传给 `meter` 动画。只要世界处在一种降水类型中，天气就给 `pop = 1`，包括地表的雪和月雹、洞穴的酸雨。[仪表采值](../../../raw/current/scripts/prefabs/rainometer.lua#L14-L23)、[地表计算](../../../raw/current/scripts/components/weather.lua#L448-L453)、[洞穴降水类型与读数](../../../raw/current/scripts/components/caveweather.lua#L334-L353)
- 温度测量仪读取自身坐标的环境温度。数值夹在 0～70，反向映射为动画的 1～0，低于或高于界限都会停在相应端点。[计算](../../../raw/current/scripts/prefabs/winterometer.lua#L13-L22)、[上界](../../../raw/current/scripts/tuning.lua#L2311)、[局部温度](../../../raw/current/scripts/components/temperatureoverrider.lua#L14-L37)
- 两表由主模拟按 1 秒周期写 `AnimState`。建成与未焦受击会暂时给表现动画让位，`animover` 之后才恢复；普通燃尽或燃烧中存档再加载会留下停止更新的焦架。[雨量计任务](../../../raw/current/scripts/prefabs/rainometer.lua#L20-L32)、[温度计任务](../../../raw/current/scripts/prefabs/winterometer.lua#L19-L23)、[建成与焦化](../../../raw/current/scripts/prefabs/winterometer.lua#L47-L73)、[焦架 helper](../../../raw/current/scripts/standardcomponents.lua#L52-L70)

## 注册与构造

| 注册名 | 工厂与端分界 | 配方及实际职责 |
|---|---|---|
| `rainometer` 雨量计 | `fn` 构造联网实体、动画、声源、小地图、半径 0.4 碰撞和半径 1.25 智能部署。主模拟装工作组件和读数任务，动画 bank／build 为 `rain_meter` | 科学一级，木板 ×2、金块 ×2、绳子 ×2，最小建造间距 2.5。[构造](../../../raw/current/scripts/prefabs/rainometer.lua#L74-L125)、[工厂返回](../../../raw/current/scripts/prefabs/rainometer.lua#L128-L129)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L351275-L351277)、[配方](../../../raw/current/scripts/recipes.lua#L567) |
| `winterometer` 温度测量仪 | `fn` 构造同类联网实体及半径 0.4 碰撞，智能部署半径 1。主模拟装工作组件和读数任务，动画 bank／build 为 `winter_meter` | 科学一级，木板 ×2、金块 ×2，最小建造间距 2。[构造](../../../raw/current/scripts/prefabs/winterometer.lua#L76-L132)、[工厂返回](../../../raw/current/scripts/prefabs/winterometer.lua#L135-L136)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L355015-L355017)、[配方](../../../raw/current/scripts/recipes.lua#L566) |
| `rainometer_placer`、`winterometer_placer` | 各自主体工厂另用 `MakePlacer` 返回本地 `idle` 预览 | 无网络、不持久化，有 `placer` 组件，用于配方放置。[雨量计返回](../../../raw/current/scripts/prefabs/rainometer.lua#L129)、[温度测量仪返回](../../../raw/current/scripts/prefabs/winterometer.lua#L136)、[本地构造](../../../raw/current/scripts/prefabutil.lua#L1-L18)、[组件](../../../raw/current/scripts/prefabutil.lua#L31-L40)、[注册返回](../../../raw/current/scripts/prefabutil.lua#L64) |
| 另厂皮肤 `rainometer_circus`、`rainometer_swamp`，`winterometer_circus`、`winterometer_mystical` | 依次为华丽的雨量计、原始雨量计、热强度测量器、装饰温度计。皮肤回调沿各自 `base_prefab` 更换动画 build | 回调走 `basic_init_fn` 的 `SetSkin`，保留原读数链。[雨量计皮肤](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10323-L10342)、[温度仪皮肤](../../../raw/current/scripts/prefabs/skinprefabs.lua#L19249-L19268)、[回调](../../../raw/current/scripts/prefabskin.lua#L1520-L1524)、[外观操作](../../../raw/current/scripts/prefabskin.lua#L106-L121)、[雨量计皮肤译名](../../../raw/current/scripts/languages/chinese_s.po#L410150-L410157)、[温度仪皮肤译名](../../../raw/current/scripts/languages/chinese_s.po#L414075-L414082) |

## 关联机制导航

| 依赖或组件 | 设施内的作用 | 入口 |
|---|---|---|
| [[reference/components/weather]]、[[reference/components/caveweather]]、[[reference/components/worldstate]] | 各分片的天气将 `pop` 与 `precipitationrate` 分开写入 `weathertick`，世界状态保存这些值。雨量计只读取前者 | [地表发布](../../../raw/current/scripts/components/weather.lua#L491-L504)、[洞穴挂载](../../../raw/current/scripts/prefabs/cave_network.lua#L8-L14)、[洞穴发布](../../../raw/current/scripts/components/caveweather.lua#L364-L375)、[世界写入](../../../raw/current/scripts/components/worldstate.lua#L138-L146)、[采样](../../../raw/current/scripts/prefabs/rainometer.lua#L14-L17) |
| [[reference/components/temperatureoverrider]]、[[reference/components/fumarolelocaltemperature]] | 查询仪表站址，依次使用最近且覆盖位置的温度覆盖、喷气孔区域返回值、世界环境温度。实体自身的温度变化及火源对人物的热交换不在这个取值函数里 | [取位置和温度来源](../../../raw/current/scripts/components/temperatureoverrider.lua#L14-L37)、[喷气孔区域值](../../../raw/current/scripts/components/fumarolelocaltemperature.lua#L140-L165) |
| `inspectable`、`workable`、`lootdropper`、`hauntable` | 两者都提供查验和四点初始锤击工作量，完成锤拆返料并生成木质倒塌特效。主模拟挂 `MakeHauntableWork`（空回调，不推进工作）、雪覆盖和月雹积聚 helper | [雨量计接线](../../../raw/current/scripts/prefabs/rainometer.lua#L100-L123)、[温度仪接线](../../../raw/current/scripts/prefabs/winterometer.lua#L106-L130)、[[reference/prefabs/collapse_big#注册与构造|倒塌特效]]、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108) |
| `burnable`、`propagator` | 雨量计用中型燃烧 helper，默认 20 秒。温度测量仪用小型，默认 10 秒。两者同用小型蔓延和标准建筑焦化逻辑 | [雨量计接线](../../../raw/current/scripts/prefabs/rainometer.lua#L116-L121)、[温度仪接线](../../../raw/current/scripts/prefabs/winterometer.lua#L120-L126)、[helper](../../../raw/current/scripts/standardcomponents.lua#L166-L187)、[蔓延配置](../../../raw/current/scripts/standardcomponents.lua#L202-L215) |

### 表盘数值与刷新

- 无降水时，湿气位于下界、上界之间，`pop` 用 `(当前湿气 − 下界) / (上界 − 下界)`。上界为非正或当前湿气不高于下界时为 0，其余抵达上界的情况为 1。因此表盘可在无雨时上升，降水中也不会随降水强度变化。[计算优先级](../../../raw/current/scripts/components/weather.lua#L448-L453)、[分离的强度数据](../../../raw/current/scripts/components/weather.lua#L491-L504)
- 温度仪传给动画的是 `1 − clamp(站址温度, 0, 70) / 70`。在 0、35、70 时分别传 1、0.5、0。图鉴文案写 0～35 度，实际动画的输入界限按上述 Lua 公式，未测量画面刻度或其换算。[公式](../../../raw/current/scripts/prefabs/winterometer.lua#L13-L16)、[常量](../../../raw/current/scripts/tuning.lua#L2311)、[图鉴文案](../../../raw/current/scripts/languages/chinese_s.po#L366399-L366402)
- 主体在端分界前把动画百分比设为 0。主模拟构造结尾启动独立的 `DoPeriodicTask(1, 回调, 0)`，初始延迟参数为 0，由调度器排队。`onbuilt` 与未焦受击取消原任务，播放 `place` 或 `hit`。`animover` 仅在任务为空且未焦时重新排队，原版客户端分支直接返回。[雨量计暂停与接线](../../../raw/current/scripts/prefabs/rainometer.lua#L20-L32)、[雨量计建造](../../../raw/current/scripts/prefabs/rainometer.lua#L45-L52)、[雨量计端分界与监听](../../../raw/current/scripts/prefabs/rainometer.lua#L88-L114)、[温度仪暂停与建造](../../../raw/current/scripts/prefabs/winterometer.lua#L36-L55)、[温度仪端分界与监听](../../../raw/current/scripts/prefabs/winterometer.lua#L90-L128)、[周期调度](../../../raw/current/scripts/entityscript.lua#L1545-L1553)、[初始延迟](../../../raw/current/scripts/scheduler.lua#L295-L301)

### 焦化与锤拆

- 标准燃尽先置 `burnt` 再发 `burntup`，两表收到后取消采样。焦架的小地图图标停用，剩余锤击工作量设为 1。保存时焦架与正在燃烧的设施均记 `burnt`，载入直接调用对应 `onburnt`，没有保存表盘读数。[标准焦化](../../../raw/current/scripts/standardcomponents.lua#L52-L70)、[雨量计燃尽与存读](../../../raw/current/scripts/prefabs/rainometer.lua#L55-L71)、[温度仪燃尽与存读](../../../raw/current/scripts/prefabs/winterometer.lua#L57-L73)
- 锤拆若仍着火，完成回调先熄灭再掉落。`lootdropper` 默认按配方返料，两表未焦时每种材料返 1 份，焦态按 25% 逐项向上取整，此处每种仍是 1 份，并额外做一次 40% 木炭掉落检查。未焦的最后一下也会先跑受击，再走完成回调移除实体。[雨量计锤拆](../../../raw/current/scripts/prefabs/rainometer.lua#L3-L12)、[温度仪锤拆](../../../raw/current/scripts/prefabs/winterometer.lua#L25-L44)、[回调顺序](../../../raw/current/scripts/components/workable.lua#L148-L164)、[默认返料](../../../raw/current/scripts/components/lootdropper.lua#L13-L14)、[返料和木炭](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[掉落选择](../../../raw/current/scripts/components/lootdropper.lua#L242-L254)、[比例](../../../raw/current/scripts/tuning.lua#L155-L156)

## 验证记录

- 源码审阅于 2026-11-21，Steam build `26474873`。核验各注册、名称、两类读数的来源、夹限和任务时序、燃尽和返料。
- 游戏未运行。动画资源内的刻度、颜色和皮肤视觉、多人画面与真实放置碰撞未实测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)更新来源行号与显示位置；另按 standardcomponents hunk 复核，改正 `MakeHauntableWork` 可推进工作的表述（见上）；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-camp-index|营地与生活设施]]。
