---
title: "试金石（resurrectionstone）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "鬼魂作祟激活态试金石可在原地复活。完成才记入该玩家在本分片的已用编号并掉落材料。石头通常冷却 20 秒，空出位置后可供其他玩家使用。"
aliases: ["resurrectionstone", "试金石", "试金石复活", "试金石怎么用", "试金石冷却", "试金石能用几次", "resurrectionstone_fantasy", "resurrectionstone_gothic", "魔法石", "复活石"]
tags: [prefab, worldgen, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/resurrectionstone.lua", "prefabs/player_common.lua", "prefabs/player_common_extensions.lua", "components/hauntable.lua", "components/touchstonetracker.lua", "components/cooldown.lua", "map/customize.lua", "map/layouts.lua", "map/static_layouts/resurrectionstone.lua", "actions.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 试金石（resurrectionstone）

## 快速判断

- 玩家鬼魂可对未用过且处于激活等待状态的试金石作祟。完成复活才记本玩家、本分片的使用记录并掉落材料。其他玩家等它充能、恢复可作祟后仍可使用。[作祟](../../../raw/current/scripts/prefabs/resurrectionstone.lua#L31-L43) [鬼魂门禁](../../../raw/current/scripts/components/hauntable.lua#L82-L98) [完成与冷却](../../../raw/current/scripts/prefabs/resurrectionstone.lua#L67-L106) [按会话记录](../../../raw/current/scripts/components/touchstonetracker.lua#L38-L79)

## 注册与分片记录

`resurrectionstone` 的简中名为「试金石」。地表和洞穴有 `touchstone` 世界生成选项，静态布局可放置它。主模拟初始化为石头分配未占用的正编号（1–63），石头单独保存该编号。用完后玩家的 `touchstonetracker` 为此正编号记账，保存时以 `TheWorld.meta.session_identifier` 为键，加载时只用当前会话的记录检查资格，保留其他分片记录待返回。两个分片的同数字编号不会互相占用玩家的一次额度。若超过可分配编号而保留 ID 0，记录组件不会写入该 ID。[注册](../../../raw/current/scripts/prefabs/resurrectionstone.lua#L408) [译名](../../../raw/current/scripts/languages/chinese_s.po#L351415-L351417) [地图设置](../../../raw/current/scripts/map/customize.lua#L407) [布局登记](../../../raw/current/scripts/map/layouts.lua#L264-L265) [布局对象](../../../raw/current/scripts/map/static_layouts/resurrectionstone.lua#L57) [分配与保存](../../../raw/current/scripts/prefabs/resurrectionstone.lua#L283-L329) [资格函数](../../../raw/current/scripts/prefabs/player_common.lua#L194-L200) [玩家使用与会话](../../../raw/current/scripts/components/touchstonetracker.lua#L1-L22) [分片存读](../../../raw/current/scripts/components/touchstonetracker.lua#L38-L79)

### 魔法石与复活石

`resurrectionstone_fantasy`（魔法石）与 `resurrectionstone_gothic`（复活石）均为 `resurrectionstone` 的 `type = "item"` 皮肤，回调替换试金石本体的默认 build `resurrection_stone`。试金石编号、作祟与充能仍在该宿主的工厂和回调里处理。[皮肤声明](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10926-L10945) [宿主名单](../../../raw/current/scripts/prefabskins.lua#L1668-L1672) [精确简中键](../../../raw/current/scripts/languages/chinese_s.po#L410440-L410447) [换皮回调](../../../raw/current/scripts/prefabskin.lua#L1705-L1706) [宿主构造](../../../raw/current/scripts/prefabs/resurrectionstone.lua#L349-L403)

## 作祟、复活与掉落

1. 普通 `HAUNT` 入口先筛目标有效性、组件与状态。石头的专用回调要求无待完成任务、玩家有资格检查且该石未用、当前正播 `idle_activate`。通过后播破裂、熄灯、排 10 秒防卡死任务。成功作祟且执行者带 `playerghost` 时，`hauntable` 发送来源为该石的 `respawnfromghost`。[作祟动作](../../../raw/current/scripts/actions.lua#L3154-L3164) [石头门禁](../../../raw/current/scripts/prefabs/resurrectionstone.lua#L15-L43) [鬼魂事件](../../../raw/current/scripts/components/hauntable.lua#L82-L98)
2. 正常从石头触发时，玩家先等 9 帧进入移动到复活源的流程，再带 51 帧等待，在此期间复活源如果失效或进了 limbo 会撤回。实际复活把玩家送到石头位置，向石发 `activateresurrection`，随后石头专用分支进入醒来动作。石头收到确认后取消超时，发闪电事件，掉石头 2、大理石 2、噩梦燃料 1，再开始充能并给该玩家发 `usedtouchstone`。[玩家排程](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L569-L612) [等待与失效回退](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L482-L504) [移至复活源](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L523-L535) [实际复活](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L327-L375) [完成回调](../../../raw/current/scripts/prefabs/resurrectionstone.lua#L96-L106) [掉落表](../../../raw/current/scripts/prefabs/resurrectionstone.lua#L380-L381)

## 超时、充能与再次使用

- 作祟后未收到实际复活确认时，10 秒超时不会记账或发掉落。如果仍处于复活或破损动画，超时回调播修复并重新点亮。实际结束后的默认充能 20 秒，充能开始撤作祟、放宽角色碰撞并熄灯。到点若自身物理半径内仍有未被排除且带 `Physics` 的阻挡对象，随机 5–8 秒再试；恢复激活动画后才由动画完成事件补回 `hauntable`。[超时](../../../raw/current/scripts/prefabs/resurrectionstone.lua#L15-L29) [开始充能](../../../raw/current/scripts/prefabs/resurrectionstone.lua#L45-L59) [阻挡与恢复](../../../raw/current/scripts/prefabs/resurrectionstone.lua#L62-L94) [冷却接线](../../../raw/current/scripts/prefabs/resurrectionstone.lua#L386-L399)
- `cooldown` 组件保存充能状态和剩余时间，读档按状态恢复计时或调用完成回调。石头的 10 秒防卡死任务是单独的瞬时任务。其他复活来源见 [[reference/prefabs/resurrectionstatue|肉块雕像]]、[[reference/prefabs/wendy_resurrectiongrave|温蒂祭坛]]、[[reference/prefabs/amulets|重生护符]] 和 [[reference/prefabs/multiplayer-portal#出生门复活|出生门复活]]。[组件存读](../../../raw/current/scripts/components/cooldown.lua#L64-L93) [石头保存字段](../../../raw/current/scripts/prefabs/resurrectionstone.lua#L300-L307) [石头主模拟接线](../../../raw/current/scripts/prefabs/resurrectionstone.lua#L386-L403) [复活来源分支](../../../raw/current/scripts/prefabs/player_common_extensions.lua#L366-L389)

## 验证记录

- 整页基线为 Steam build 26474873。Steam build 26797476 定向核对两项皮肤的注册、简中键与本体 build 替换。

- Steam build 26474873 源码核对注册、简中名称、鬼魂作祟、复活时序、冷却与分片内玩家使用记录。
- 未穷举所有布点、联机中断和引擎碰撞细节。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-water-and-passage-index|水域、船具与通道]]。
