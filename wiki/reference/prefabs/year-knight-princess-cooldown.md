---
title: "公主套装召骑士冷却（yoth_princesscooldown_buff）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
size_class: simple
summary: "公主套装失去最后一名随从或令骑士转敌对时可给玩家附加召唤冷却。主模拟按玩家持有的状态决定公主套装能否召出新的镀金骑士。默认三天，目标死亡或计时届满时解除，玩家的 debuffable 保存剩余时间。"
aliases: ["yoth_princesscooldown_buff", "公主套装召骑士冷却", "公主面具冷却", "镀金骑士召唤冷却"]
tags: [prefab, server-client, lifecycle]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/yoth_buffs.lua", "prefabs/hats.lua", "prefabs/costumes.lua", "components/yoth_knightmanager.lua", "components/debuff.lua", "components/debuffable.lua", "components/timer.lua", "entityscript.lua", "simutil.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 公主套装召骑士冷却（yoth_princesscooldown_buff）

## 快速判断

- **职责与适用**。`yoth_princesscooldown_buff` 是记录玩家召唤冷却的服务端状态实体。公主面具和公主服共用 `YOTH_PRINCESS` 套装名。面具的套装启用回调再向地面管理器登记持有者和面具。[面具回调](../../../raw/current/scripts/prefabs/hats.lua#L6288-L6296) · [套装启用](../../../raw/current/scripts/prefabs/hats.lua#L6345-L6358) · [二件装配](../../../raw/current/scripts/prefabs/hats.lua#L6419-L6435) · [衣装装配](../../../raw/current/scripts/prefabs/costumes.lua#L102-L108) · [面具译名](../../../raw/current/scripts/languages/chinese_s.po#L347920-L347922) · [公主服译名](../../../raw/current/scripts/languages/chinese_s.po#L344490-L344492)
- **优先使用**。查冷却归谁见[冷却附加与召唤执行](#冷却附加与召唤执行)，查续时、死亡和读档见[计时、解除与保存](#计时解除与保存)。套装的召唤门槛与排程见 [[reference/components/yoth_knightmanager#关键接口|骑士管理器关键接口]]。[状态回调](../../../raw/current/scripts/prefabs/yoth_buffs.lua#L1-L28)
- **重要副作用**。从玩家身上换掉有效套装可让仍跟着面具的骑士变敌对、转成可存档实体，并触发一次尝试加冷却。[停用](../../../raw/current/scripts/prefabs/hats.lua#L6359-L6372) · [敌对切换](../../../raw/current/scripts/prefabs/hats.lua#L6189-L6207)
- **修改边界**。神龛激活查询和套装召唤是管理器的两条入口。前者检查 `YOTH`，后者走套装登记与召唤条件。活动设置见 [[reference/prefabs/event-dependencies#世界活动启用|世界活动启用]]，神龛来源见 [[reference/prefabs/year-shrines-contests#各族的消费者|赛事神龛的消费者]]。[神龛入口](../../../raw/current/scripts/components/yoth_knightmanager.lua#L18-L40) · [套装入口](../../../raw/current/scripts/components/yoth_knightmanager.lua#L127-L181)

## 注册与构造

| 注册名 | 工厂与端 | 行为与名称 |
|---|---|---|
| `yoth_princesscooldown_buff` | `fn` 在非主模拟给误生成的实体排零延迟自删。主模拟添加 Transform、`CLASSIFIED`、`debuff`、`timer`，并设 `persists=false` 与 `debuff.keepondespawn=true`，无 Network。 | 冷却是内部状态，中文标题描述公主面具的实际用途。服务端 `debuffable` 按键生成并附加。[工厂与注册](../../../raw/current/scripts/prefabs/yoth_buffs.lua#L31-L59) · [生成与附加](../../../raw/current/scripts/components/debuffable.lua#L72-L107) |

## 冷却附加与召唤执行

- **谁会被附加**。面具失去最后一个 `knight_yoth`、主动把随从改为敌对，或生成随从后零延迟复核发现领袖为非玩家，都有尝试加冷却的接线。直接以面具的顶层库存持有者为准。顶层是非玩家时，在其 9 单位内按距离选最近且还没有此冷却的存活可见玩家。没有顶层持有者，或非玩家附近没有这种人，就找不到附加对象。选中玩家后调用 `AddDebuff`，实际附加仍受宿主可用与存活检查。[转敌对及归责](../../../raw/current/scripts/prefabs/hats.lua#L6189-L6239) · [随从移除接线](../../../raw/current/scripts/prefabs/hats.lua#L6263-L6277) · [查找玩家](../../../raw/current/scripts/simutil.lua#L116-L141) · [宿主检查](../../../raw/current/scripts/entityscript.lua#L2148-L2162)
- **召唤时如何读取冷却**。世界管理器用玩家身上的本状态判定召唤冷却。套装持有者为非玩家时，也会用附近玩家的状态判定。冷却只是召唤门槛之一，完整条件及排程见 [[reference/components/yoth_knightmanager#关键接口|骑士管理器关键接口]]。[冷却读取](../../../raw/current/scripts/components/yoth_knightmanager.lua#L50-L67) · [召唤入口](../../../raw/current/scripts/components/yoth_knightmanager.lua#L128-L138)
- **现存骑士的接管**。面具有独立的接管任务，条件看持有者、随从名额和附近骑士的领袖与种类。该任务不读取召唤冷却。[接管检查与接线](../../../raw/current/scripts/prefabs/hats.lua#L6297-L6351)

## 计时、解除与保存

- **开始与续时**。附加时设玩家为父实体，将自身位置归零，如 `buffover` 不存在则开表。默认 `3 × 16 × 30 = 1440` 秒，可传 `data.duration` 指定。按原键重施会延长已有表，条件是新时长超过剩余时间。计时器缺失时虽进入续时分支，`SetTimeLeft` 会直接返回，无法补建。[附加及续时](../../../raw/current/scripts/prefabs/yoth_buffs.lua#L1-L23) · [时长](../../../raw/current/scripts/tuning.lua#L19-L20) · [冷却常量](../../../raw/current/scripts/tuning.lua#L9306) · [同名重施](../../../raw/current/scripts/components/debuffable.lua#L95-L107) · [改表限制](../../../raw/current/scripts/components/timer.lua#L95-L114)
- **解除与恢复**。目标 `death` 或 `buffover` 到期都会调用 `debuff:Stop()`，从宿主移除键，脱离回调删除该实体。`keepondespawn` 使 `RemoveOnDespawn` 保留它。冷却由目标的 `debuffable` 主动记录并 `SpawnSaveRecord` 重挂，`timer` 复原余时，附加时看到已有计时器便沿用。[事件与删除](../../../raw/current/scripts/prefabs/yoth_buffs.lua#L1-L29) · [Stop](../../../raw/current/scripts/components/debuff.lua#L28-L32) · [保留与恢复](../../../raw/current/scripts/components/debuffable.lua#L39-L48) · [移除与存读档](../../../raw/current/scripts/components/debuffable.lua#L110-L150) · [保存余时](../../../raw/current/scripts/components/timer.lua#L122-L142)

## 验证记录

- 源码审阅：2026-11-28，Steam buildid 26797476。核对主注册、面具与管理器、玩家归责、冷却更新、既有骑士接管和父宿主保存计时。
- 未覆盖：迁移与快照下线过程中跟随骑士的完整路径、实机提示时序。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/year-events-index|新年活动设施]]。
