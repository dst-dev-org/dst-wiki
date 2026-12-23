---
title: "worldoverseer"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "Klei 遥测统计组件：周期性汇总玩家游玩时长、穿戴皮肤、合成物与房间装备情况，经 SendProfileStats 上报；仅 METRICS_ENABLED 构建安装。"
aliases: ["worldoverseer", "遥测统计", "world overseer", "统计上报"]
tags: [component, data]
size_class: simple
dst_build: "steam-buildid:27519578"
sources: ["components/worldoverseer.lua", "prefabs/cave.lua", "prefabs/forest.lua", "main.lua", "util/pool.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# worldoverseer

## 快速判断

- 职责与适用：世界组件，只做数据统计与上报（TheSim:SendProfileStats），无任何游戏玩法接口；仅当 `METRICS_ENABLED` 为真时在森林与洞穴 master_postinit 安装（正式客户端 main.lua 恒为 true）。[安装](../../../raw/current/scripts/prefabs/cave.lua#L547-L549) [森林安装](../../../raw/current/scripts/prefabs/forest.lua#L723-L725) [开关](../../../raw/current/scripts/main.lua#L70)
- 优先使用：无对外用例——模组不需要也不会受益于它；只想挂自己的统计可参考其事件监听集合（death/changeclothes/builditem/equipskinneditem 等）。[玩家监听](../../../raw/current/scripts/components/worldoverseer.lua#L330-L338)
- 重要副作用：构造起两个周期任务——每 5 分钟真实时间 Heartbeat（上报玩家与房间统计）、每 5 秒 HeartbeatPoll（仅主分片，追踪玩家会话 v2）；玩家加入即挂 6 类监听。[心跳](../../../raw/current/scripts/components/worldoverseer.lua#L357-L360) [会话轮询](../../../raw/current/scripts/components/worldoverseer.lua#L364-L419)
- 修改边界：无 OnSave/OnLoad/OnRemoveFromEntity，纯内存统计随会话丢弃；时间源在控制台平台用 GetTime、其余用 GetTimeReal（避免主机挂起计时失真）。[时间源](../../../raw/current/scripts/components/worldoverseer.lua#L6-L12)

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `Heartbeat()`（每 300s） | 内部 | DumpPlayerStats + DumpSessionStats：按玩家分段结算游玩秒数、累计穿戴皮肤时长（worn_items）、本段合成（crafted_items）与当前库存，再附房间元信息（人数/模式/密码/PVP/mod 状态等）上报。[玩家统计](../../../raw/current/scripts/components/worldoverseer.lua#L152-L193) [会话统计](../../../raw/current/scripts/components/worldoverseer.lua#L289-L328) |
| `HeartbeatPoll()`（每 5s，仅 mastershard） | 内部 | 以 os.time 维护 `_v2_seenplayers` 会话表：新玩家发 SESSION_BEGIN、退出发 SESSION_END、挂起超 15 分钟重开会话、累计 5 分钟发 HEARTBEAT。[会话轮询](../../../raw/current/scripts/components/worldoverseer.lua#L364-L419) |
| `OnPlayerDeath(player, data)`（death 监听） | 内部 | 上报 player.death：玩家年龄天数、世界天数、死因（cause，玩家击杀时为角色 prefab）。[死亡上报](../../../raw/current/scripts/components/worldoverseer.lua#L195-L213) |
| 皮肤/合成监听 | changeclothes / buildstructure / builditem / equipskinneditem / unequipskinneditem | 维护 worn_items 时间段与 crafted_items 计数；加入时手动补录初始穿戴（初始化早于监听）。[监听注册](../../../raw/current/scripts/components/worldoverseer.lua#L332-L349) |
| `GetWorldRecipeItems()` | 内部 | 遍历 Ents 时先跳过 `dbg_IsInPool(ent)` 为真的对象，再统计有 prefab 名且命中 AllRecipes 或带 `preparedfood` 的实体。仅 `BRANCH == "dev"` 且存在 TheSim 时才检查已回收或待失效对象，其他分支该函数为空。会话心跳仍附带转换后的物品统计。[调试条件](../../../raw/current/scripts/util/pool.lua#L1-L7) [回收判断](../../../raw/current/scripts/util/pool.lua#L68-L78) [房间物品](../../../raw/current/scripts/components/worldoverseer.lua#L273-L287) |
| `QuitAll()` | 内部 | 给所有 v2 会话补发 SESSION_END（关服路径）。[收尾](../../../raw/current/scripts/components/worldoverseer.lua#L422-L426) |

## 典型接入

### 参考其事件模式做模组侧统计

- 前提与选择：本组件无公开服务价值；模组做自己的统计时，可仿照它在 `ms_playerjoined` 时对玩家挂 death／changeclothes／builditem 监听、在离开时结算的结构，但应使用自己的存储与上报。
- 生效与撤销：组件常驻世界、不可卸载（无 OnRemoveFromEntity）；强行移除组件会留下已注册的世界事件监听（ms_playerjoined 等），这是它的实现边界而非接入指引。[注册](../../../raw/current/scripts/components/worldoverseer.lua#L23-L26)
- 原版依据：仅 METRICS_ENABLED 分支安装的既成事实——统计失败或剔除该组件不影响玩法。[安装分支](../../../raw/current/scripts/prefabs/cave.lua#L547-L549)

```lua
-- 仅供参考：读取世界是否有遥测组件（模组侧一般无需与其交互）
local function HasTelemetry()
    return TheWorld.components.worldoverseer ~= nil
end
```

- 调整与验证：无参数可调；上报行为依赖 Klei 后端，模组环境不可复现。

## 常见陷阱与限制

- **统计时间轴不进存档：** 会话中途重载世界后 `_seenplayers`/`_v2_seenplayers` 全空，重载前未结算的游玩时长丢失；这不是 bug 而是实现现状。[无存读](../../../raw/current/scripts/components/worldoverseer.lua#L1-L35)
- **HeartbeatPoll 只在主分片跑：** 从分片的 v2 会话完全依赖主分片视角（TheNet 客户端表），跨分片玩家的加入/退出只按主分片可见性记录。[分片门禁](../../../raw/current/scripts/components/worldoverseer.lua#L365-L367)
- **构造即重放在线玩家：** 组件创建时把 AllPlayers 逐个 OnPlayerJoined；晚于组件创建的动态玩家靠 ms_playerjoined。在这两个窗口之间挂自己的逻辑会漏人。[重放](../../../raw/current/scripts/components/worldoverseer.lua#L28-L30)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。物品统计先跳过已回收或待失效对象，池检查仅在有 TheSim 的 dev 分支生效。仅静态核对，未实机测试。
- 源码审阅：2026-10-28，Steam buildid 26230496；完整读取 worldoverseer.lua，核验心跳/轮询任务、统计字段、事件监听集与无存读事实；核对 forest/cave 的 METRICS_ENABLED 安装与 main.lua 开关。Stats 模块（stats.lua）的上下文表构建未展开。
- 结构检查：本页通过 validate_page.py 与 validate_source_links.py（严格）；Lua 示例经 parser_probe 语法检查。
- 游戏运行：未运行；上报内容与频率未实测（依赖 Klei 后端）。
- 2026-11-01 build 26335394：本页 sources 所引文件原始字节本轮全部未变（哈希等价批量沿用，无语义修订），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。

## 相关链接

- [[reference/components/autosaver]]：同属世界后台组件的存档侧对照。
