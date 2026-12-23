---
title: "ambientsound"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "世界环境音混音器：按玩家周围 11x11 地块统计混合至多 3 路环境声，随季节/降雨/昼夜调参，并叠加海浪与理智/启发循环声。"
aliases: ["环境音", "环境声混合", "ambientsound 组件"]
tags: [component, ui]
dst_build: "steam-buildid:27519578"
size_class: standard
sources: ["components/ambientsound.lua", "prefabs/forest.lua", "prefabs/cave.lua", "worldsettings_overrides.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# ambientsound

## 快速判断

- 职责与适用：挂在 TheWorld 上的客户端环境音驱动（forest.lua:631、cave.lua:341、lavaarena.lua:139、quagmire.lua:164 均在 `not TheNet:IsDedicated()` 分支内）；以玩家位置为中心的地块统计决定播放哪些环境声。
- 优先使用：改某地块的环境音 → `overrideambientsound` 事件（`{tile, override}`，:197-199、:305）；调昼夜参数 → `setambientsounddaytime` 事件（:201-220）；刷新已有声轨的昼夜参数 → `updateambientsoundparams` 事件（:227-233）。
- 重要副作用：常驻两路循环声——SANITY（:335-341、:355-356）与 ENLIGHT（:327-333、:357-358），参数随 `ThePlayer.replica.sanity` 每帧更新（:505-524）。
- 修改边界：组件不决定混音总线（reverb 用 `TheSim:SetReverbPreset`，:292-294）；洞穴世界初始化即 `SetWavesEnabled(false)` 并预设 `"cave"`（cave.lua:342-343）。

## 关键接口

| 接口/字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `SetReverbPreset` | `(preset) -> nil` | 透传 `TheSim:SetReverbPreset`；构造时设 `"default"`（:321）。 |
| `SetWavesEnabled` | `(enabled) -> nil` | 开关海浪声轨；洞穴世界传 false。:296-298、cave.lua:343 |
| `AMBIENT_SOUNDS`（局部表） | `tile -> {sound, wintersound, springsound, summersound, rainsound}` | 地块→环境声映射（:29-97）；quagmire 模式下 ROAD 被替换（:99-101）。 |
| `OnUpdate` | `(dt) -> nil` | 主循环：重采样混音、渐变音量、更新理智/启发参数（:376-524）；`OnPostInit` 先以 dt=20 快进一次（:366-370）。 |
| `GetDebugString` | `() -> string` | 调试输出当前混音、雨态、季节与参数。:530-541 |

## 关键流程：混音与衰减

1. 重采样触发：上次位置为空或玩家离上次采样点至少 4 单位（距离平方 ≥16，:385-391）时，以玩家为中心扫 11x11 地块（`HALF_TILES`=5，:17）。不可通行且无覆盖才计入 `wavecount`；有覆盖时照常按 `_tileoverrides[tile] or tile` 查环境声（:396-405）。
2. 选声优先级：大雨且在下雨取 `rainsound`，否则按季节取对应键（`SEASON_SOUND_KEY`，:103-109），再退回 `sound`。命中 `AMBIENT_SOUNDS.ABYSS.sound` 每格计 0.75，其余计 1。按加权计数排序，取前 3 路再求总数（:18、:406-436）。
3. 音量：每路按入选计数占比乘环境总音量（:478-503）。地表非白天及洞穴全时段启用光照衰减。玩家有 `LightWatcher` 时，亮于 0.9 降到 0.5，暗于 0.2 全量，中间用 `outCubic` 过渡（:133-135、:222-225、:441-454）。
4. 海浪：启用时将 `wavecount × WAVE_VOLUME_SCALE` 限在 0 至 1（比例为 3/(5²×8)，:19、:438），季节切换换曲（:239-248、:456-476）。
5. 理智两轨：insanity 模式取 `1-GetPercent()`，lunacy 模式取 `GetPercent()`，`dappereffects` 标签使参数平方（:505-524）。

地表监听 `phase`，洞穴监听 `cavephase` 和 `nightmarephase`。`changearea` 进入 `Nightmare` 区域或该区梦魇阶段变化时，按 `calm/warn/wild/dawn` 分别映射到 `day/dusk/night/dusk`。离区或区域数据为空时恢复 `cavephase`。独立的 `cavephase` 回调仍可在梦魇区更新参数（:251-269、:278-286、:312-319）。

## 典型接入

### 替换或屏蔽某地块的环境音（原版洞穴做法）

- 前提与选择：世界初始化后推 `overrideambientsound`；worldsettings_overrides.lua:4265-4298 的 `areaambientdefault` 在洞穴把多种地表地块映射到 SINKHOLE、把不可通行映射到 `"ABYSS"`，实现洞穴"清空地面声"。
- 生效与撤销：事件处理直接写 `_tileoverrides[data.tile]`（:197-199），撤销时用同一 `tile` 并省略 `override` 清掉覆盖。不可通行地块若把原键当覆盖值传回，仍会跳过浪声计数（:400-405）；override 值可以是 WORLD_TILES 常量或映射表中的字符串键（如 `"ABYSS"`，:94）。
- 原版依据：worldsettings_overrides.lua:4269-4278、components/ambientsound.lua:305。

```lua
-- 世界初始化后（客户端也需听到效果，事件在世界实体上广播）
AddPrefabPostInit("forest", function(world)
    world:DoTaskInTime(0, function()
        world:PushEvent("overrideambientsound",
            { tile = WORLD_TILES.GRASS, override = WORLD_TILES.FOREST })
    end)
end)
```

- 调整与验证：override 只影响查表不落存档，每次世界加载需重推；验证可对照 `GetDebugString` 输出（:530-541）。

## 常见陷阱与限制

- 专用服务器不挂载：代码读取 `ThePlayer` 与世界实体 SoundEmitter（:377、:478-503），客户端专属；主机玩家（非 dedicated 的 host）同样由本组件出声。
- 无声地块无兜底：查不到 `AMBIENT_SOUNDS[tile]` 的地块不计入混音（:403-405），自定义地块必须自行登记映射。
- 映射表不落存档、不随事件自动重算位置：`_lastplayerpos` 在部分事件里手动置 nil 触发重采样（:182-195、:239-242），新事件若改混音条件需同样处理。
- 鸟鸣参数依赖 lunarhailbirdsoundmanager：`GetDayTimeParam` 查 `inst.net.components.lunarhailbirdsoundmanager`（:167-176），该组件缺失时按常规昼夜参数。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。不可通行地块有覆盖时走环境声查表，深渊每格权重 0.75。洞内全时段启用光照衰减，并处理梦魇区昼夜参数。仅静态核对，未实机测试。
- 源码审阅：2026-10-28，steam-buildid:26230496，通读组件全部 499 行；挂载与洞穴预设 forest.lua:628、cave.lua:341-343，override 用例 worldsettings_overrides.lua:3879-3896 逐行核对。
- 游戏运行：未运行。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。

## 相关链接

- [[reference/components/ambientlighting]]
- [[reference/components/dsp]]
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-04）。
