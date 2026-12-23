---
title: "海象与小海象（walrus、little_walrus）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查海象父子的猎队编制、仇恨和归家、两种吹箭的用途及成年海象的战利品。"
aliases: [walrus, little_walrus, 海象, 小海象, 海象父子, 海象猎队, 海象何时回家]
tags: [prefab, creature, ai, lifecycle]
dst_build: "steam-buildid:27519578"
sources: [prefabs/walrus.lua, prefabs/walrus_camp.lua, brains/walrusbrain.lua, components/combat.lua, components/homeseeker.lua, components/inventoryitem.lua, tuning.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 海象与小海象（walrus、little_walrus）

## 快速判断

- [[reference/prefabs/walrus-camp|海象营地]]按冬季占用与冷却补一只海象、一只小海象及最多两只寒冰猎犬。成年可带小海象，小海象可带猎犬。双注册共用 [[reference/stategraphs/SGwalrus|海象状态图]] 和 [[reference/mechanisms/ai/walrusbrain|海象行为树]]。[营地编组](../../../raw/current/scripts/prefabs/walrus_camp.lua#L199-L267)、[共用挂载](../../../raw/current/scripts/prefabs/walrus.lua#L152-L175)、[双注册](../../../raw/current/scripts/prefabs/walrus.lua#L240-L241)
- 随身吹箭武器由主模拟临时创建，战利品表另列玩家拾取的吹箭。成年才有 [[reference/prefabs/walrus-tusk|海象牙]] 条目。[随身武器](../../../raw/current/scripts/prefabs/walrus.lua#L88-L106)、[两套掉落](../../../raw/current/scripts/prefabs/walrus.lua#L23-L34)

## 注册与构造

| 注册与显示 | 工厂和装配 | 战利品表 |
|---|---|---|
| `walrus` 海象 | `create_normal` 使用 `walrus_build`、缩放 1.5，基础生命 300、伤害 33、攻击间隔 3 秒。[成年工厂](../../../raw/current/scripts/prefabs/walrus.lua#L208-L210)、[战斗装配](../../../raw/current/scripts/prefabs/walrus.lua#L169-L181)、[常量](../../../raw/current/scripts/tuning.lua#L553-L561)、[中文名](../../../raw/current/scripts/languages/chinese_s.po#L354505-L354507) | 肉和吹箭 `blowdart_pipe` 各一份，海象帽与海象牙的基础概率分别为 25% 和 50%。[成年表](../../../raw/current/scripts/prefabs/walrus.lua#L23-L29) |
| `little_walrus` 小海象 | `create_little` 用幼体外观、缩放 1，带 `taunt_attack` 并在主模拟追加 `follower`。基础生命 100、伤害 22、间隔 5.1 秒。近身攻击走共享伤害状态，远处的攻击尝试进嘲讽。[幼体工厂](../../../raw/current/scripts/prefabs/walrus.lua#L212-L237)、[常量](../../../raw/current/scripts/tuning.lua#L565-L568)、[中文名](../../../raw/current/scripts/languages/chinese_s.po#L347520-L347522) | 肉一份。[幼体表](../../../raw/current/scripts/prefabs/walrus.lua#L31-L34)、[替换掉落表](../../../raw/current/scripts/prefabs/walrus.lua#L221-L226) |

两端均设动画、网络、`character`、`walrus` 和 `houndfriend`。客户端在 pristine 返回，主模拟再挂进食、战斗、生命、掉落、物品栏、领队和溺水等组件。主模拟基础食谱为肉。[分端](../../../raw/current/scripts/prefabs/walrus.lua#L120-L150)、[基础装配](../../../raw/current/scripts/prefabs/walrus.lua#L152-L194)

## 营地、战斗和归家

- 营地新建成员时先跟踪并写入 `homeseeker.home`，编组后再放到各自出场位置。已有成年和小海象时将小海象的领袖设为成年，已有小海象才把猎犬的领袖设为小海象。季节、每日检查和死亡计时详见 [[reference/prefabs/walrus-camp#冬季补员|营地冬季补员]]。[记录与设家](../../../raw/current/scripts/prefabs/walrus_camp.lua#L140-L178)、[成员关系](../../../raw/current/scripts/prefabs/walrus_camp.lua#L208-L262)
- 两型用相同的寻敌谓词。约每秒搜索半径 10，候选须有 `_combat` 和生物、角色或怪物标签其一，并排除猎犬、海象。保持目标的距离严格小于 30。受击尝试设攻击者，并向附近的存活海象分享。分享半径取 30 再应用季节倍率，最多计五次 `SuggestTarget` 返回真，实际成功设目标仍由各接收者的战斗组件判定。[索敌](../../../raw/current/scripts/prefabs/walrus.lua#L36-L60)、[装配](../../../raw/current/scripts/prefabs/walrus.lua#L169-L178)、[调参](../../../raw/current/scripts/tuning.lua#L553-L561)、[共享计数](../../../raw/current/scripts/components/combat.lua#L188-L218)、[尝试设置](../../../raw/current/scripts/components/combat.lua#L232-L238)
- 停止白天时若实体已休眠，或者非白天进入休眠时，宿主可直接归家。找到已绑定的家才向家发送 `onwenthome`，再移除此实体。清醒的归家走行为树和缓冲动作。营地在事件里先取消跟踪，所以这种正常归家不会算一次成员死亡冷却。[休眠归家](../../../raw/current/scripts/prefabs/walrus.lua#L62-L86)、[住址失效清理](../../../raw/current/scripts/components/homeseeker.lua#L1-L16)、[营地归家](../../../raw/current/scripts/prefabs/walrus_camp.lua#L203-L206)、[取消跟踪](../../../raw/current/scripts/prefabs/walrus_camp.lua#L106-L124)


## 随身吹箭与掉落

共用工厂启动一秒任务。届时手部空着才创建非联网武器，用当时战斗组件的伤害和范围，发射 `blowdart_walrus`。武器不可持久化并带 `nosteal`，被掉出时移除的是武器。成年表的 `blowdart_pipe` 是单独生成的掉落条目。[延时接线](../../../raw/current/scripts/prefabs/walrus.lua#L194-L203)、[临时武器](../../../raw/current/scripts/prefabs/walrus.lua#L88-L106)、[物品落地回调](../../../raw/current/scripts/components/inventoryitem.lua#L378-L392)、[战利品](../../../raw/current/scripts/prefabs/walrus.lua#L23-L29)

## 常见陷阱与限制

- 敌对信号弹路径移动已有猎队成员并加 `flare_summoned`。两型随实体存读此标签，行为树据此停用无领袖的常态返营牵引。[移动与标记](../../../raw/current/scripts/prefabs/walrus_camp.lua#L403-L416)、[保存和恢复](../../../raw/current/scripts/prefabs/walrus.lua#L108-L118)、[牵引门禁](../../../raw/current/scripts/brains/walrusbrain.lua#L101-L110)

## 验证记录

- Steam build 26474873 静态核对两个注册、配队、归家、武器及掉落。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
