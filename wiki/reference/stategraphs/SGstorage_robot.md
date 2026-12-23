---
title: "瓦器人状态图"
created: 2026-12-12
updated: 2026-12-20
type: stategraph
summary: "查拾取与存放的提交帧、离态关箱、步行耗能和破损修复。"
aliases: [SGstorage_robot, 瓦器人拾取帧, 瓦器人存放帧]
tags: [mechanism, state-machine, event, actions, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGstorage_robot.lua, prefabs/storage_robot.lua, stategraphs/commonstates.lua, stategraph.lua, entityscript.lua, bufferedaction.lua, actions.lua, components/fueled.lua, components/inventory.lua, components/drownable.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 瓦器人状态图

## 快速判断

- 职责与适用：[[reference/prefabs/storage-robots|瓦器人]] 的 `storage_robot` 主模拟挂图后装 Brain，远端监听原点变化后返回。默认态 `idle`。[远端](../../../raw/current/scripts/prefabs/storage_robot.lua#L540-L542) · [挂图](../../../raw/current/scripts/prefabs/storage_robot.lua#L600-L601) · [注册](../../../raw/current/scripts/prefabs/storage_robot.lua#L623) · [图入口](../../../raw/current/scripts/stategraphs/SGstorage_robot.lua#L285)
- 优先使用：查 `PICKUP` 或 `STORE` 的提交时点看 `pickup` 与 `store` 的时间线，帧数从各自入态算起。[分派](../../../raw/current/scripts/stategraphs/SGstorage_robot.lua#L12-L13)
- 重要副作用：两态入态将质量设为 99999，离态按当时的燃料分段重新取质量。`store` 离态还遍历机器人打开的容器，向 `chest` 类型请求关闭。[质量](../../../raw/current/scripts/stategraphs/SGstorage_robot.lua#L39-L44) · [分段](../../../raw/current/scripts/prefabs/storage_robot.lua#L378-L384) · [离态](../../../raw/current/scripts/stategraphs/SGstorage_robot.lua#L168-L172) · [关箱](../../../raw/current/scripts/components/inventory.lua#L2118-L2123)
- 修改边界：屏幕外路径由宿主直接调用两个缓冲动作的 `Do()`，不经过下面两条时间线。[屏幕外执行](../../../raw/current/scripts/prefabs/storage_robot.lua#L224-L235)

## 关键流程

### 拾取与存放

| 忙碌状态 | 提交时点 | 后续及清理 |
|---|---|---|
| `pickup` | 第 27 帧先请求震屏，再调用 `PerformBufferedAction` | 第 37 帧以 20% 概率播拾取语音。离态恢复质量。[概率](../../../raw/current/scripts/stategraphs/SGstorage_robot.lua#L25) · [拾取](../../../raw/current/scripts/stategraphs/SGstorage_robot.lua#L109-L138) |
| `store` | 播 `dropoff`，第 6 帧调用 `PerformBufferedAction` | 第 50 帧播存放语音。离态先关箱再恢复质量。[存放](../../../raw/current/scripts/stategraphs/SGstorage_robot.lua#L142-L172) |

两态都在 `animover` 且 `AnimDone()` 时回待机。若提前切到其他有效状态，旧态离态处理仍执行，未到的帧事件不会由它补做。[返回](../../../raw/current/scripts/stategraphs/SGstorage_robot.lua#L29-L35) · [离态](../../../raw/current/scripts/stategraph.lua#L529-L539) · [重置时间线](../../../raw/current/scripts/stategraph.lua#L579-L591)

帧事件取当时的缓冲动作，未检查执行返回值。没有缓冲就无动作可做，目标失效、目标持有者改变等可让 `Do()` 失败。进入动作函数后也可能被拒绝，例如拾取其他人打开的容器或存放锁槽物品。因此后续语音无法证明物品已转移。[提交](../../../raw/current/scripts/entityscript.lua#L1687-L1716) · [有效性](../../../raw/current/scripts/bufferedaction.lua#L22-L46) · [拾取限制](../../../raw/current/scripts/actions.lua#L894-L910) · [存放限制](../../../raw/current/scripts/actions.lua#L2469-L2471)

### 步行与燃料

`locomote` 按只走不跑分派，`walk_start` 入态回调先调 `StartConsuming` 再由通用态前进。`walk_stop` 排入收步动画，离开收步态才调用 `StopConsuming` 并停走路、活动循环声。`idle` 入态发现空燃料直接转 `idle_broken`，有燃料时也会停消耗和移动，按动画长度超时重入。[分派](../../../raw/current/scripts/stategraphs/SGstorage_robot.lua#L5-L7) · [移动意图](../../../raw/current/scripts/stategraphs/commonstates.lua#L388-L405) · [接线](../../../raw/current/scripts/stategraphs/SGstorage_robot.lua#L254-L282) · [起步](../../../raw/current/scripts/stategraphs/commonstates.lua#L678-L692) · [收步](../../../raw/current/scripts/stategraphs/commonstates.lua#L734-L757) · [待机](../../../raw/current/scripts/stategraphs/SGstorage_robot.lua#L73-L104) · [开耗](../../../raw/current/scripts/components/fueled.lua#L269-L276) · [停耗](../../../raw/current/scripts/components/fueled.lua#L339-L347)

**步行第 5 帧的语音没有接入通用时间线。** 本图把 `walktimeline` 放在第六个参数 `fns` 内，而通用 `walk` 取第二个参数 `timelines.walktimeline`，这里第二个参数为 nil。待机仍会直接尝试播放中性语音。[传参](../../../raw/current/scripts/stategraphs/SGstorage_robot.lua#L254-L282) · [形参](../../../raw/current/scripts/stategraphs/commonstates.lua#L678) · [取值](../../../raw/current/scripts/stategraphs/commonstates.lua#L724) · [待机调用](../../../raw/current/scripts/stategraphs/SGstorage_robot.lua#L94)

### 破损、修复与落水

- 耗尽触发 `OnBroken`，先设置实体破损。未被持有且当前不在 `washed_ashore` 时才转 `breaking`，入态停步、调无参 `DropEverything()` 后播放破损表现，动画结束进 `idle_broken`。主槽仍跳过诅咒物，锁槽容器可掉内容而保留容器。读档发现燃料为空直接进 `idle_broken`，不重播破损掉物。[回调注册](../../../raw/current/scripts/prefabs/storage_robot.lua#L581-L592) · [破损与读档](../../../raw/current/scripts/prefabs/storage_robot.lua#L166-L188) · [动画](../../../raw/current/scripts/stategraphs/SGstorage_robot.lua#L215-L247) · [库存筛选](../../../raw/current/scripts/components/inventory.lua#L1873-L1903)
- `OnRepaired` 先移除实体标签 `broken`，图上仍有同名状态标签才切态。被持有时进 `idle`，否则 `repairing_pre` 动画结束转 `repairing`。前段离态恢复 `storage_robot` 外观，后段动画完成回待机。[分派](../../../raw/current/scripts/prefabs/storage_robot.lua#L174-L179) · [修复](../../../raw/current/scripts/stategraphs/SGstorage_robot.lua#L176-L211)
- `onsink` 通过通用门禁进 `sink` 后清缓冲、切碰撞掩码并停止 Brain。收到 `on_washed_ashore` 转 `washed_ashore`，离开 `sink` 恢复掩码并重启对应的 Brain 停止项。这里传入的 `idle_broken` 是上岸动画名。若溺水伤害未被浮具提前拦截且执行宿主回调，才由回调清空燃料并转入同名破损状态。[接入](../../../raw/current/scripts/stategraphs/SGstorage_robot.lua#L252) · [门禁](../../../raw/current/scripts/stategraphs/commonstates.lua#L2109-L2116) · [下沉](../../../raw/current/scripts/stategraphs/commonstates.lua#L2139-L2168) · [切换及清理](../../../raw/current/scripts/stategraphs/commonstates.lua#L2186-L2223) · [上岸](../../../raw/current/scripts/stategraphs/commonstates.lua#L2228-L2251) · [浮具](../../../raw/current/scripts/components/drownable.lua#L352-L357) · [伤害回调](../../../raw/current/scripts/components/drownable.lua#L390-L391) · [注册](../../../raw/current/scripts/prefabs/storage_robot.lua#L565-L566) · [清空](../../../raw/current/scripts/prefabs/storage_robot.lua#L323-L329)
- `onfallinvoid` 也有监听，但通用处理通过条件后请求的 `abyss_fall` 未在此图的状态表或追加的两组公共状态中定义。遇到无效状态名，框架打印提示并返回。[虚空事件](../../../raw/current/scripts/stategraphs/commonstates.lua#L2289-L2296) · [图尾](../../../raw/current/scripts/stategraphs/SGstorage_robot.lua#L252-L285) · [无效状态](../../../raw/current/scripts/stategraph.lua#L529-L534)

## 验证记录

- Steam build 26797476 核对提交门禁、离态清理、步行参数、破损修复和落水回调。
- 未覆盖选物优先级、全部容器类型与虚空场景实测。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/mechanical-creatures-index|机械生物状态图]]。
