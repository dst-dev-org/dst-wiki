---
title: "空心树桩（catcoonden）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "浣猫的地表巢穴，接收归巢浣猫的可持久化物品。编号槽满时可先使用单独的临时持物位，触发剩余物品回调时才按槽龄替换。洗劫尝试放出在窝浣猫，并掉出首个有物编号槽的物品。累计失去九只受追踪的巢外浣猫后停产，修复期限经过并在实体唤醒时恢复。"
aliases: ["catcoonden", "空心树桩", "浣猫树桩", "洗劫空心树桩", "浣猫藏物"]
tags: [prefab, building, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/catcoonden.lua", "prefabs/catcoon.lua", "brains/catcoonbrain.lua", "stategraphs/SGcatcoon.lua", "actions.lua", "components/activatable.lua", "components/childspawner.lua", "components/combat.lua", "components/inventory.lua", "tuning.lua", "worldsettings_overrides.lua", "standardcomponents.lua", "map/rooms/forest/DLCrooms.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 空心树桩（catcoonden）

## 快速判断

- 职责与适用：空心树桩是地表浣猫的巢和藏物点。20 个编号槽满后还可能先用临时持物位，洗劫按编号槽取物。查[出巢、归巢与藏物](#出巢归巢与藏物)、[耗尽与修复](#耗尽与修复)和[洗劫与拆除](#洗劫与拆除)。[持物位分支](../../../raw/current/scripts/components/inventory.lua#L1175-L1188)、[洗劫取物](../../../raw/current/scripts/prefabs/catcoonden.lua#L145-L154)
- 优先使用：先查出巢、归巢与藏物一节中的归巢保管，再查洗劫是否还能取到某个编号槽。[依据](../../../raw/current/scripts/prefabs/catcoonden.lua#L145-L154)
- 重要副作用：仍被该树桩追踪的窝外浣猫被捕、死亡、移除或脱离追踪时会扣同一个次数。树桩在实体唤醒时检查修复期限。[巢外事件](../../../raw/current/scripts/components/childspawner.lua#L38-L49)、[扣次及恢复](../../../raw/current/scripts/prefabs/catcoonden.lua#L49-L91)
- 修改边界：工厂在主模拟配置库存、可激活和子体。本页只覆盖空心树桩的设施交互；浣猫本体见 [[reference/prefabs/catcoon|浣猫]]。[入口](../../../raw/current/scripts/prefabs/catcoonden.lua#L202-L304)

## 注册与构造

| 注册／显示名 | 构造与初始化 |
|---|---|
| `catcoonden`／空心树桩 | 文件只返回该结构。`fn` 初始化 `catcoon_den` 动画、地图图标和小型障碍，置 `structure`、`catcoonden`、`no_hideandseek` 等标签。主模拟安装 `workable`、`childspawner`、`inventory`、`lootdropper`、`activatable` 和可燃等机制。地表森林的房间配置可生成该注册。[工厂](../../../raw/current/scripts/prefabs/catcoonden.lua#L202-L304)、[简中键](../../../raw/current/scripts/languages/chinese_s.po#L343430-L343432)、[房间样例](../../../raw/current/scripts/map/rooms/forest/DLCrooms.lua#L121-L127) |

## 关联机制导航

| 入口 | 用途与定位 |
|---|---|
| [[reference/components/childspawner|childspawner]] | 管理窝内库存和窝外归属。树桩覆写出巢的雨天条件，订阅受追踪浣猫的损失回调。[绑定](../../../raw/current/scripts/prefabs/catcoonden.lua#L242-L270) |
| [[reference/components/activatable|activatable]] | 树桩给通用 `ACTIVATE` 提供专用动词 `RANSACK`，简中为「洗劫」。[设置](../../../raw/current/scripts/prefabs/catcoonden.lua#L198-L200)、[译文](../../../raw/current/scripts/languages/chinese_s.po#L115-L117) |
| [[reference/prefabs/kitcoon-den|小浣猫托儿所与逗猫玩具]] | `kitcoonden` 是小浣猫托儿所，收养小浣猫并主持捉迷藏。 |

## 出巢、归巢与藏物

- 普通设置下，窝内和受追踪的窝外浣猫合计容量为 1，补员基准 120 秒，连续出巢间隔基准 15 秒，各有 ±10% 波动。启用出巢时将首个出巢计时置零。雨中树桩无 `rainimmunity` 时拒绝出巢，通用门槛还要求实体有效、窝内有库存，且默认需唤醒。世界设置可调整开关、数量与补员周期，出巢间隔基准仍为 15 秒。[树桩雨天条件](../../../raw/current/scripts/prefabs/catcoonden.lua#L190-L195)、[基础时段](../../../raw/current/scripts/tuning.lua#L19-L20)、[树桩数值](../../../raw/current/scripts/tuning.lua#L2966-L2972)、[周期波动](../../../raw/current/scripts/components/childspawner.lua#L153-L163)、[启用出巢](../../../raw/current/scripts/components/childspawner.lua#L262-L269)、[出巢门槛](../../../raw/current/scripts/components/childspawner.lua#L717-L727)、[世界设置](../../../raw/current/scripts/worldsettings_overrides.lua#L1810-L1837)
- 浣猫挂有雨天标记或库存装满时，Brain 会在相应优先级尝试对有效且未燃烧的家发出 `GOHOME`。SG 按雨天标记选对应入巢状态，再执行动作。动作先向有 `force_onwenthome_message` 的浣猫发 `onwenthome`，再由目标巢的 `childspawner` 核对该浣猫是否在窝外表并处理归巢。[归巢目标](../../../raw/current/scripts/brains/catcoonbrain.lua#L91-L99)、[雨天标记](../../../raw/current/scripts/prefabs/catcoon.lua#L313-L328)、[Brain 调用](../../../raw/current/scripts/brains/catcoonbrain.lua#L142-L161)、[SG 路由](../../../raw/current/scripts/stategraphs/SGcatcoon.lua#L5-L10)、[动作执行帧](../../../raw/current/scripts/stategraphs/SGcatcoon.lua#L118-L162)、[动作次序](../../../raw/current/scripts/actions.lua#L2957-L2968)、[归巢检查](../../../raw/current/scripts/components/childspawner.lua#L668-L714)
- 浣猫监听 `onwenthome`，调用树桩藏物回调。`TransferInventory` 只向接收方交付带 `persists` 的物品。树桩有 20 个编号槽，新入槽时记入世界天龄。[事件绑定](../../../raw/current/scripts/prefabs/catcoon.lua#L449-L452)、[转存回调](../../../raw/current/scripts/prefabs/catcoon.lua#L330-L335)、[库存转移](../../../raw/current/scripts/components/inventory.lua#L120-L153)、[登记槽龄](../../../raw/current/scripts/prefabs/catcoonden.lua#L116-L124)、[编号槽数](../../../raw/current/scripts/tuning.lua#L2966-L2972)
- 新物品装不进编号槽时，`GiveItem` 先检查临时持物位 `activeitem`。该位为空且通过暂存分支的检查时，普通可入容器的物品可先留在那里。`GiveItem` 未进入该分支时才走 `HandleLeftoversFn`，由树桩移除登记天龄最小的槽内物品，再尝试把剩余物品放入该槽。同一天龄的槽由遍历顺序选定。[持物位与剩余回调的次序](../../../raw/current/scripts/components/inventory.lua#L1175-L1188)、[物品限制](../../../raw/current/scripts/components/inventory.lua#L801-L810)、[设置持物位](../../../raw/current/scripts/components/inventory.lua#L1250-L1264)、[按槽龄替换](../../../raw/current/scripts/prefabs/catcoonden.lua#L95-L114)

## 耗尽与修复

- `lives_left` 初始为 9。仍记在该树桩窝外表的浣猫触发 `ontrapped`、`death`、`onremove` 或 `detachchild` 时，损失回调撤监听、移出窝外记录并扣一次。正常归巢先移出窝外记录再移除实体，扣次回调已查不到这项记录，次数保持原值，窝内库存加回 1。第九次有效损失停止补员与出巢，把容量和窝内库存设为零，查看状态取 `EMPTY`。[丢失事件](../../../raw/current/scripts/components/childspawner.lua#L38-L49)、[归巢顺序](../../../raw/current/scripts/components/childspawner.lua#L668-L684)、[损失结算](../../../raw/current/scripts/components/childspawner.lua#L739-L755)、[耗尽回调](../../../raw/current/scripts/prefabs/catcoonden.lua#L81-L91)、[查看状态](../../../raw/current/scripts/prefabs/catcoonden.lua#L186-L188)
- 耗尽时按当时季节计算修复期限。夏季为 15 整天，其余季节加上不足 5 天的随机量。容量原为 2 时，归零仍保留巢外追踪表，另一只若在修复前也丢失，会再次扣次并从该次回调重算期限。到期后，下一次执行实体唤醒回调才重置次数为 9、重开补员和出巢，并把容量设为固定的 1，包含原世界设置容量为 2 的情形。耗尽状态下睡眠会清除库存，第一次切入耗尽外观的唤醒也会清库存、关闭激活，修复时再次清库存。存档保存还剩的次数或未到期的剩余时间，以及槽龄。[容量归零](../../../raw/current/scripts/components/childspawner.lua#L315-L321)、[世界设置容量](../../../raw/current/scripts/worldsettings_overrides.lua#L1810-L1837)、[修复常量](../../../raw/current/scripts/tuning.lua#L2966-L2972)、[修复与清理](../../../raw/current/scripts/prefabs/catcoonden.lua#L49-L91)、[存读档](../../../raw/current/scripts/prefabs/catcoonden.lua#L157-L184)

## 洗劫与拆除

- **洗劫**需要当前可激活，通用动作还排除阴燃或燃烧的树桩。回调先让附近受追踪的浣猫停止跟随同一操作者，并尝试让它们转而瞄准操作者。随后尝试放出窝内浣猫，最后从低到高找首个占用槽，将该槽整叠掉出并重置槽龄。所有编号槽均为空时，即便临时持物位有物也会返回 `EMPTY_CATCOONDEN`，此前两项尝试仍已执行。回调把 `inactive` 恢复为 `true`，只要保持可激活即可重复洗劫。[通用动作](../../../raw/current/scripts/actions.lua#L3096-L3113)、[激活门禁](../../../raw/current/scripts/components/activatable.lua#L48-L68)、[选敌约束](../../../raw/current/scripts/components/combat.lua#L232-L238)、[洗劫回调](../../../raw/current/scripts/prefabs/catcoonden.lua#L126-L155)、[整叠掉出参数](../../../raw/current/scripts/components/inventory.lua#L721-L733)
- **锤击**需 4 点 `HAMMER` 工作量，完工先尝试放出在窝浣猫，再掉出木头 ×2、树枝 ×2 和库存，生成木质 `collapse_small` 后移除树桩。烧尽走 `MakeMediumBurnable` 的默认移除路径，在陆地上生成灰烬。整个实体移除另外接入世界再生队列，尚存树桩的九次耗尽由其自身的修复回调管理。[锤击绑定](../../../raw/current/scripts/prefabs/catcoonden.lua#L235-L239)、[锤毁掉落与顺序](../../../raw/current/scripts/prefabs/catcoonden.lua#L18-L41)、[燃烧及再生绑定](../../../raw/current/scripts/prefabs/catcoonden.lua#L273-L282)、[默认烧尽处理](../../../raw/current/scripts/standardcomponents.lua#L18-L44)、[可燃助手](../../../raw/current/scripts/standardcomponents.lua#L178-L187)、[世界再生接线](../../../raw/current/scripts/standardcomponents.lua#L1627-L1640)

## 验证记录

- 2026-11-21，Steam build 26474873。静态追查工厂、库存、出巢门槛、Brain／SG／动作与存读档，未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-settlements-index|聚落与巢穴设施]]。
