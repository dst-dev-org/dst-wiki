---
title: 瓦器人与薇机人的搬运行为树
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 查两种机器人如何争用地面物品、决定拾取或存入，以及何时先丢下货物再返回出生点或请求休眠。
aliases: [storage_robotbrain, 瓦器人拾取优先级, 薇机人低电返航, 机器人抢物品]
tags: [mechanism, ai, actions, event]
dst_build: "steam-buildid:27519578"
sources: [brains/storage_robotbrain.lua, prefabs/storage_robot.lua, prefabs/winona_storage_robot.lua, prefabs/storage_robot_common.lua, stategraphs/SGstorage_robot.lua, stategraphs/SGwinona_storage_robot.lua, components/inventory.lua, components/inventoryitem.lua, components/locomotor.lua, behaviours/doaction.lua, behaviours/standstill.lua, behaviourtree.lua, bufferedaction.lua, entityscript.lua, brain.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 瓦器人与薇机人的搬运行为树

## 快速判断

- **宿主**。主模拟中，[[reference/prefabs/storage-robots|瓦器人]]构造时配 `SGstorage_robot`。[[reference/prefabs/winona-storage-robot|薇机人]]在 `OnDeploy` 装 `SGwinona_storage_robot` 和同一 Brain，失活时若有 SG 会撤脑、清图和动作。[瓦器人加载](../../../../raw/current/scripts/prefabs/storage_robot.lua#L16) · [主模拟](../../../../raw/current/scripts/prefabs/storage_robot.lua#L540-L545) · [安装](../../../../raw/current/scripts/prefabs/storage_robot.lua#L600-L601) · [薇机人加载](../../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L15) · [主模拟](../../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L711-L718) · [部署](../../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L174-L194) · [失活](../../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L233-L243)
- **优先入口**。查搜索范围、平台和容器资格看[[reference/prefabs/storage-robots#出生点和搬运筛选|出生点和搬运筛选]]。判断何时丢货、占用物品或停止搬运要看候选回调，部分操作在提交动作前就已发生。[拾取](../../../../raw/current/scripts/brains/storage_robotbrain.lua#L47-L79) · [存放与返回](../../../../raw/current/scripts/brains/storage_robotbrain.lua#L84-L128)
- **边界**。`SetBrain` 在休眠、待判休眠或场景外可只存构造函数。启动建树后，初始化回调才请求 `UpdateSpawnPoint(inst, true)`，已有出生点时保留。屏外模拟搬运另走宿主逻辑。[安装门禁](../../../../raw/current/scripts/entityscript.lua#L1129-L1142) · [启动](../../../../raw/current/scripts/brain.lua#L206-L218) · [初始化](../../../../raw/current/scripts/brains/storage_robotbrain.lua#L167-L169) · [保留已有点](../../../../raw/current/scripts/prefabs/storage_robot_common.lua#L16-L22) · [屏外路径](../../../../raw/current/scripts/prefabs/storage_robot.lua#L206-L235)

## 关键流程

### storage_robotbrain

内外优先级周期参数均为 0.25 秒。SG 有 `busy` 或 `broken` 时不走工作子树。重评从拾取开始，首个 `RUNNING` 或 `SUCCESS` 分支获选，期间可续访当前运行项。[树](../../../../raw/current/scripts/brains/storage_robotbrain.lua#L133-L160) · [重评](../../../../raw/current/scripts/behaviourtree.lua#L582-L632) · [条件重查](../../../../raw/current/scripts/behaviourtree.lua#L661-L675)

拾取、存入两项的候选函数开头都检查 `LOW_BATTERY_GOHOME`、燃料比例**严格低于 2%** 且可取出生点。三者同时成立才在此处提前返回。薇机人设该标志，取点在缺记录时仍回退到当前位置。这个检查在 `DoAction` 的 `READY` 阶段执行，不能据此认定低电瞬间会取消已提交的动作。[宿主标志](../../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L717-L718) · [阈值](../../../../raw/current/scripts/tuning.lua#L3738) · [回退](../../../../raw/current/scripts/prefabs/storage_robot_common.lua#L5-L13) · [两处门禁](../../../../raw/current/scripts/brains/storage_robotbrain.lua#L47-L90) · [动作阶段](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L55)

| 优先级 | 候选与已发生的副作用 |
|---|---|
| 1 拾取 | 有活动物品先尝试整叠随机方向丢出。再查首个非空物品槽，已有不可堆叠或满叠物品就让位。否则把槽内物品传给公共筛选，只接收返回的物品。先登记占用，再构造 `PICKUP`。传入 `arrivedist` 的值分别为瓦器人 0、薇机人 1。[候选](../../../../raw/current/scripts/brains/storage_robotbrain.lua#L55-L79) · [查槽](../../../../raw/current/scripts/components/inventory.lua#L781-L788) · [丢弃与锁槽](../../../../raw/current/scripts/components/inventory.lua#L721-L744) · [动作参数](../../../../raw/current/scripts/bufferedaction.lua#L2-L16) · [瓦器人](../../../../raw/current/scripts/prefabs/storage_robot.lua#L545) · [薇机人](../../../../raw/current/scripts/prefabs/winona_storage_robot.lua#L717) |
| 2 存入 | 先取首个非空槽，再用活动物品兜底。无物品直接让位。有物品就先解除占用，重新查容器，查到才返回 `STORE`。[存入](../../../../raw/current/scripts/brains/storage_robotbrain.lua#L92-L102) |
| 3 返回 | 先取点。有点就解除占用，并按存入顺序找一件物品尝试整叠丢出。**之后**才判断距离平方是否小于 0.25。即使已在近处、没有返回移动动作，丢物也可能发生。其余情况返回 `WALKTO`，传入 `distance = 0.2`。[返回](../../../../raw/current/scripts/brains/storage_robotbrain.lua#L107-L128) · [移动分派](../../../../raw/current/scripts/components/locomotor.lua#L1018-L1033) |
| 4 站定 | 站定与等待序列并行。等待满 6 秒或带低电返航标志且低于阈值，任一满足即向自己发 `sleepmode`。此处不再查出生点。站定节点本身持续运行，更高优先级分支可在重评时抢占。[等待及派发](../../../../raw/current/scripts/brains/storage_robotbrain.lua#L141-L156) · [并行判据](../../../../raw/current/scripts/behaviourtree.lua#L661-L694) · [到时](../../../../raw/current/scripts/behaviourtree.lua#L283-L295) · [站定](../../../../raw/current/scripts/behaviours/standstill.lua#L10-L28) |

### 谁能拾取已被选中的物品

模块共享表按物品记录机器人实例。`IgnoreItem` 先撤旧记录，再占用新目标，并在物品上监听 `onputininventory`。筛选回调只排除其他机器人已占用的物品。入库事件不核对接收方，回调直接清占用。停脑也会清理，目标仍有效时移除事件监听。[共享表与回调](../../../../raw/current/scripts/brains/storage_robotbrain.lua#L8-L42) · [过滤](../../../../raw/current/scripts/prefabs/storage_robot_common.lua#L127-L133) · [事件来源](../../../../raw/current/scripts/components/inventoryitem.lua#L357-L360) · [停脑](../../../../raw/current/scripts/brain.lua#L246-L255) · [清理](../../../../raw/current/scripts/brains/storage_robotbrain.lua#L163-L165)

### 动作与休眠请求交给谁

`DoAction` 空返回即失败。拿到动作后注册结果回调并推给移动组件，实际拾取、存入还要过各自状态图。薇机人拾取帧会重查目标是否有效、未离场且足够近，否则清动作。[提交](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L55) · [[reference/stategraphs/SGstorage_robot|瓦器人状态图]] · [薇机人动作](../../../../raw/current/scripts/stategraphs/SGwinona_storage_robot.lua#L3-L7) · [拾取检查](../../../../raw/current/scripts/stategraphs/SGwinona_storage_robot.lua#L161-L168) · [存入](../../../../raw/current/scripts/stategraphs/SGwinona_storage_robot.lua#L205-L210) · [瓦器人动作](../../../../raw/current/scripts/stategraphs/SGstorage_robot.lua#L12-L13)

在 scripts 的 Lua 中按 `sleepmode` 检索，接收端命中薇机人 SG。空闲时直接进 `poweroff`，忙时记 `wantstosleep`，关机动画完成后才调用失活。不能把共用 Brain 发事件等同于瓦器人也走此退场链。[事件](../../../../raw/current/scripts/stategraphs/SGwinona_storage_robot.lua#L18-L24) · [关机回调](../../../../raw/current/scripts/stategraphs/SGwinona_storage_robot.lua#L100-L119)

## 验证记录

- 已核对双宿主装配、工作优先级、占用释放、低电和空闲分支，以及动作执行交界。
- 未覆盖容器最终接纳结果、屏外模拟全流程或改造后的多人竞争。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/mechanical-creatures-index|机械生物行为树]]。
