---
title: "法术冷却同步实体（spellbookcooldown）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "主模拟按玩家与法术键建立隐藏冷却实体，指定该玩家接收。轮盘读取本地倒数，收到百分比更新时校正。"
aliases: ["spellbookcooldown", "法术冷却同步实体", "法术轮盘冷却", "技能冷却剩余比例", "法术冷却网络同步"]
tags: [prefab, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/spellbookcooldown.lua", "components/spellbookcooldowns.lua", "prefabs/player_common.lua", "prefabs/ghostcommand_defs.lua", "prefabs/willow_ember.lua", "widgets/wheel.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 法术冷却同步实体（spellbookcooldown）

## 快速判断

- 职责与适用：隐藏的 `CLASSIFIED` Prefab，负责某个玩家的一条法术冷却。玩家的 `spellbookcooldowns` 组件按法术键管理条目。[实体构造](../../../raw/current/scripts/prefabs/spellbookcooldown.lua#L75-L104) [索引及创建](../../../raw/current/scripts/components/spellbookcooldowns.lua#L18-L63)
- 优先使用：启动、重启或停止走 [[reference/components/spellbookcooldowns#关键接口|玩家冷却组件]]。要查百分比和同步边界，读[比例与同步](#比例与同步)。[启动和停止](../../../raw/current/scripts/components/spellbookcooldowns.lua#L49-L74)
- 重要副作用：同名重启会把剩余比例设回 1，替换整段时长。到期或主动停止时条目删除，组件移除对应键。[重启](../../../raw/current/scripts/prefabs/spellbookcooldown.lua#L65-L73) [到期](../../../raw/current/scripts/prefabs/spellbookcooldown.lua#L21-L28) [解除登记](../../../raw/current/scripts/components/spellbookcooldowns.lua#L6-L15)
- 修改边界：主模拟以表中是否存在该键判断冷却，轮盘读本地剩余比例。客户端可先降到 0，再收到实体删除。实例不存档。[存在判定](../../../raw/current/scripts/components/spellbookcooldowns.lua#L25-L32) [零值与持久化](../../../raw/current/scripts/prefabs/spellbookcooldown.lua#L21-L28) [主模拟实例设置](../../../raw/current/scripts/prefabs/spellbookcooldown.lua#L113-L122)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `spellbookcooldown` | `fn` 在主模拟加 Transform 以跟随父实体睡眠状态；公共形态建 Network、隐藏、加 `CLASSIFIED`、三项网络量与 `updatelooper`；客户端监听 `namedirty` 和 `pctdirty` | 主模拟增加初始化／重启方法及 `LongUpdate`，设置 `persists=false`。[工厂](../../../raw/current/scripts/prefabs/spellbookcooldown.lua#L75-L122) [注册](../../../raw/current/scripts/prefabs/spellbookcooldown.lua#L125) |

标题是职责描述。该实体隐藏且未设置显示名覆盖，按实际注册键检索，简中 PO 未收录 `STRINGS.NAMES.SPELLBOOKCOOLDOWN`。

## 比例与同步

1. 玩家公共工厂挂 `spellbookcooldowns`。主模拟首次 `RestartSpellCooldown` 先对字符串键取 hash，再 SpawnPrefab，父接玩家、用 `SetClassifiedTarget` 定向给同一玩家，最后写入法术哈希和时长并登记。客户端的 `namedirty` 只尝试登记给已有该组件的 `ThePlayer`。两端登记都拒绝名称值 0 或重复键。[玩家组件](../../../raw/current/scripts/prefabs/player_common.lua#L2524) [建条目与登记](../../../raw/current/scripts/components/spellbookcooldowns.lua#L18-L63) [客户端接收](../../../raw/current/scripts/prefabs/spellbookcooldown.lua#L1-L8) [监听](../../../raw/current/scripts/prefabs/spellbookcooldown.lua#L104-L110)
2. `_len` 把秒数乘 10、四舍五入后钳到 0～65535，分辨率 0.1 秒，最大 6553.5 秒。起始剩余比例是 1，`_pct` 对应 180。按 wall update 的 `dt / 时长` 递减，主模拟也挂相同的 `LongUpdate`。时长为 0 时，待更新处理清理。[网络字段、默认值及长更新](../../../raw/current/scripts/prefabs/spellbookcooldown.lua#L85-L120) [计算及量化](../../../raw/current/scripts/prefabs/spellbookcooldown.lua#L19-L73)
3. 主模拟的 `syncdelay` 初始为 1 秒，比例和时长均大于 0 时，wall update 先减本次 `dt` 并钳到 0。剩余比例介于 0 和 1 之间时，`syncdelay` 大于 0 会调用 `_pct:set(...)` 并重置到 1，连续 `dt < 1` 可逐次调用这个 setter。`syncdelay` 降到 0 后只调用 `_pct:set_local(...)`，保持 `syncdelay = 0`。例如一次 `dt >= 1` 后仍有剩余冷却，后续正比例更新会继续走本地写入，显式重启会把比例和 `syncdelay` 都恢复到 1。实际发包频率待测。[初始值](../../../raw/current/scripts/prefabs/spellbookcooldown.lua#L113-L118) [更新顺序和写入分支](../../../raw/current/scripts/prefabs/spellbookcooldown.lua#L19-L63) [重启](../../../raw/current/scripts/prefabs/spellbookcooldown.lua#L70-L73)
4. 剩余比例大于 0 时，字节刻度为 1～180。客户端收到 `pctdirty` 时以收到的值除以 180 校正，再按本地 wall update 倒数。比例降到 0 时主模拟删除实体，客户端只归零显示值，已登记的条目等 `onremove` 再清。主动停止也通过删除实体撤销登记。[比例量化和归零](../../../raw/current/scripts/prefabs/spellbookcooldown.lua#L21-L49) [更新监听](../../../raw/current/scripts/prefabs/spellbookcooldown.lua#L104-L110) [删除登记](../../../raw/current/scripts/components/spellbookcooldowns.lua#L6-L15) [主动停止](../../../raw/current/scripts/components/spellbookcooldowns.lua#L66-L74)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | Wiki／源码入口及证据 |
|---|---|---|
| `updatelooper` | 公共工厂挂 `AddOnWallUpdateFn`，用帧间时间更新本端倒数 | [[reference/components/updatelooper#关键接口]] [调用](../../../raw/current/scripts/prefabs/spellbookcooldown.lua#L101-L102) |
| 温蒂指令、薇洛余烬 | 温蒂检查公共 `ghostcommand` 与单指令键，派发后启公共冷却；冲锋轮盘取两个键的剩余比例最大值并把 0 变为 nil。薇洛的月／暗焰先检查各自键，轮盘直接读其比例 | [[reference/prefabs/abigail#技能指令]] [温蒂门禁与启用](../../../raw/current/scripts/prefabs/ghostcommand_defs.lua#L124-L151) [轮盘读值](../../../raw/current/scripts/prefabs/ghostcommand_defs.lua#L247-L255)；[[reference/prefabs/glommer-were-ember#六法术与点数消耗]] [薇洛门禁](../../../raw/current/scripts/prefabs/willow_ember.lua#L431-L452) [月焰读值](../../../raw/current/scripts/prefabs/willow_ember.lua#L800-L805) [暗焰读值](../../../raw/current/scripts/prefabs/willow_ember.lua#L842-L847) |
| 轮盘 `checkcooldown` | 条目有动画且回调返回真值时禁用该按钮，按 `1 − 剩余比例` 播放恢复进度；返回 nil 时再走普通禁用门 | [轮盘消费，Wiki 待建](../../../raw/current/scripts/widgets/wheel.lua#L217-L247) |

## 常见陷阱与限制

- Lua 的 0 仍为真值。客户端短暂读到 0 时，直接返回数值的轮盘回调仍会留在冷却显示分支；温蒂冲锋的回调显式过滤了这一情况。实体是否存在、比例是否为正、施法结果分别在各自调用处分辨。[客户端归零](../../../raw/current/scripts/prefabs/spellbookcooldown.lua#L21-L28) [轮盘分支](../../../raw/current/scripts/widgets/wheel.lua#L217-L244) [显式过滤](../../../raw/current/scripts/prefabs/ghostcommand_defs.lua#L247-L255)

## 验证记录

- 源码审阅：2026-11-29，Steam build 26797476。核验注册、父接与可见范围、网络量、两端计时及移除、温蒂与薇洛的门禁和轮盘读值。未核验实际发包频率、掉线、分片迁移与网络延迟下的画面或到期时差。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/effects-and-markers-index]]。
