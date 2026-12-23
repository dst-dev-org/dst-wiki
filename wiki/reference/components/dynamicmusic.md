---
title: "dynamicmusic"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "世界动态音乐组件：监听激活玩家的游戏事件，在 TheFocalPoint 上分 busy/danger/pirates 三通道切主题并管理优先级、延长与时段间奏。"
aliases: ["动态音乐", "战斗音乐切换", "dynamicmusic"]
tags: [component, ui]
dst_build: "steam-buildid:27519578"
sources: ["components/dynamicmusic.lua", "prefabs/cave.lua", "prefabs/forest.lua", "prefabs/player_common.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# dynamicmusic

## 快速判断

- 职责与适用：装在洞穴与地表世界上（[cave](../../../raw/current/scripts/prefabs/cave.lua#L340)、[forest](../../../raw/current/scripts/prefabs/forest.lua#L630)），双端存在但只在有本地焦点玩家时工作：跟随 `playeractivated` 给激活玩家挂事件监听，向 `TheFocalPoint.SoundEmitter` 播放（[L880-L898](../../../raw/current/scripts/components/dynamicmusic.lua#L880-L898)、[L849-L859](../../../raw/current/scripts/components/dynamicmusic.lua#L849-L859)）。
- 优先使用：模组播自家战斗曲走玩家 `triggeredevent` 事件（`{name, level, duration}` 匹配 `TRIGGERED_DANGER_MUSIC`，未注册名回退 ruins 曲，[L62-L222](../../../raw/current/scripts/components/dynamicmusic.lua#L62-L222)、[L673-L695](../../../raw/current/scripts/components/dynamicmusic.lua#L673-L695)）；活动 BGM 走 `play<theme>music` 系列事件（[监听表](../../../raw/current/scripts/components/dynamicmusic.lua#L768-L792)）。
- 重要副作用：切换主题会 `KillSound("busy")` 打断旧曲；疯狂/启蒙/昼夜切换播 stinger 并把 `_extendtime` 推迟 15s 抑制新曲（[L750-L766](../../../raw/current/scripts/components/dynamicmusic.lua#L750-L766)、[L820-L843](../../../raw/current/scripts/components/dynamicmusic.lua#L820-L843)）。
- 修改边界：无存档、无主端逻辑；音乐名/参数全在 `TheFocalPoint` 声音总线（busy/danger/pirates），组件不管理音量设置。

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `ShouldPlayDangerMusic(player, target)`（全局函数） | → bool | 目标需有 combat replica；排除猎物/鸟/影怪方/墙/蔬菜等标签；己方跟随的 shadowminion/abigail 不算威胁（[L2-L26](../../../raw/current/scripts/components/dynamicmusic.lua#L2-L26)）。 |
| `triggeredevent` 消费 | `{name, level, duration}` | level 选 `TRIGGERED_DANGER_MUSIC[name][level]`（空串＝静音层），同 level 只延长；与 busy/danger 通道互斥优先（[L673-L695](../../../raw/current/scripts/components/dynamicmusic.lua#L673-L695)）。 |
| `enabledynamicmusic` 世界事件 | bool | 幽灵化关闭（[player_common](../../../raw/current/scripts/prefabs/player_common.lua#L956)）、伍迪变身期间关闭（[woodie](../../../raw/current/scripts/prefabs/woodie.lua#L425-L452)）；关闭时清空 busy/danger（[L900-L910](../../../raw/current/scripts/components/dynamicmusic.lua#L900-L910)）。 |
| busy 主题入口 | `buildsuccess`/`performaction(working)`→StartBusy 15s；`playboatmusic`→StartOcean 30s；`isfeasting`/`playracemusic`/`playhermitmusic`/`playtrainingmusic`/`playfarmingmusic`/`playcarnivalmusic`/`stageplaymusic`/`playpillowfightmusic`/`playrideofthevalkyrie`/`playboatracemusic`/`playbalatromusic` → StartBusyTheme | 洞穴分 RUINS（areaaware `Nightmare`）/CAVE 主题；地表分 LUNARISLAND（`lunacyarea`）/FOREST 按季节曲目；非洞穴仅白天播 busy（[L276-L352](../../../raw/current/scripts/components/dynamicmusic.lua#L276-L352)、[L453-L473](../../../raw/current/scripts/components/dynamicmusic.lua#L453-L473)）。 |
| danger 入口 | `performaction(attack)` 与 `attacked` | 30 距离内有 epic（无 noepicmusic）选史诗曲，否则危险曲，按废墟/洞穴/季节取变体；10s 或 `gotnewitem` 等延长（[L641-L671](../../../raw/current/scripts/components/dynamicmusic.lua#L641-L671)、[受击过滤](../../../raw/current/scripts/components/dynamicmusic.lua#L730-L743)）。 |
| pirates 通道 | `playpiratesmusic` 事件启动 | 40 距离 `crewmember` 实体按距离 remap 音量；danger 在播时海盗 intensity 压到 0.5（[L568-L618](../../../raw/current/scripts/components/dynamicmusic.lua#L568-L618)、[L592-L611](../../../raw/current/scripts/components/dynamicmusic.lua#L592-L611)）。 |
| `hasinspirationbuff` 事件 | `{on}` | 沃拓克斯灵感 buff 调 danger 的 `wathgrithr_intensity` 参数（[L745-L748](../../../raw/current/scripts/components/dynamicmusic.lua#L745-L748)）。 |
| `wx_performedspinaction` | `{isattack}` | WX-78 旋转模块攻击/工作分流入 danger/busy（[L722-L728](../../../raw/current/scripts/components/dynamicmusic.lua#L722-L728)）。 |

## 关键流程

### 通道优先级与延长

1. 优先级固定 danger > pirates > busy：任何 danger/pirates 启动前先 `StopBusy`；busy 存在时再触发只把 `_extendtime` 推 15s（[L317-L322](../../../raw/current/scripts/components/dynamicmusic.lua#L317-L322)、[L648](../../../raw/current/scripts/components/dynamicmusic.lua#L648)）。
2. `gotnewitem` 触发 `ExtendBusy`（+10s）；到期检查 `_extendtime`，未到点重排任务（[L294-L315](../../../raw/current/scripts/components/dynamicmusic.lua#L294-L315)、[L562-L566](../../../raw/current/scripts/components/dynamicmusic.lua#L562-L566)）。
3. 时段间奏：非洞穴世界在 dawn/dusk 播 stinger，之后 15 秒抑制；洞穴世界不 WatchWorldState，只按 `_iscave` 恒可播 busy（[L820-L843](../../../raw/current/scripts/components/dynamicmusic.lua#L820-L843)、[L853-L857](../../../raw/current/scripts/components/dynamicmusic.lua#L853-L857)）。
4. 玩家切换（换人/退出）时全部监听与声音清理重建（[L880-L898](../../../raw/current/scripts/components/dynamicmusic.lua#L880-L898)）。

## 常见陷阱与限制

- **`triggeredevent` 名要先注册**：`TRIGGERED_DANGER_MUSIC` 表外的 name 一律回退 `default`（废墟史诗曲），想静音需显式给空串条目（[L218-L222](../../../raw/current/scripts/components/dynamicmusic.lua#L218-L222)）。
- **busy 在夜晚地表被静默拒绝**：`StartBusy` 第一行 `not (_iscave or _isday)` 直接 return，且 `playboatmusic` 等主题事件同样受此限制；需要夜间音乐必须走 triggeredevent/danger 通道（[L318-L319](../../../raw/current/scripts/components/dynamicmusic.lua#L318-L319)、[L361-L362](../../../raw/current/scripts/components/dynamicmusic.lua#L361-L362)）。
- **海盗音量独立于 danger**：海盗音乐以自身实体距离定音量，danger 播放时只把 intensity 参数降半，不会停掉海盗通道（[L596-L604](../../../raw/current/scripts/components/dynamicmusic.lua#L596-L604)）。

## 验证记录

- 源码审阅：2026-10-28，steam-buildid:26230496。覆盖组件全文、cave/forest 装配行、player_common 与 woodie 的 enabledynamicmusic 推送；未覆盖各 boss prefab 推 triggeredevent 的具体时机与舞台剧活动内部。
- 游戏运行：未运行。
- 结构检查：validate_page、validate_source_links --strict、Lua 语法探测通过（见批级记录）。
- 2026-11-01 build 26335394：本页 sources 所引文件原始字节本轮全部未变（哈希等价批量沿用，无语义修订），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
