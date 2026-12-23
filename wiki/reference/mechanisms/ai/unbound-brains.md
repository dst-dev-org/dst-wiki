---
title: 兔人与威尔逊同名 Brain 的挂载边界
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 区分未见原版挂载的两份 Brain 与实际入口，解释觅食门禁和按住主操作键时的追击分支。
aliases: [beardbunnymanbrain, wilsonbrain, 胡须兔人行为树, 威尔逊行为树]
tags: [mechanism, ai]
dst_build: "steam-buildid:27519578"
sources: [brains/beardbunnymanbrain.lua, brains/wilsonbrain.lua, prefabs/bunnyman.lua, prefabs/wilson.lua, prefabs/player_common.lua, components/knownlocations.lua, components/playercontroller.lua, behaviours/chaseandattack.lua, behaviourtree.lua, modutil.lua, entityscript.lua, brain.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 兔人与威尔逊同名 Brain 的挂载边界

## 快速判断

- **适用范围**。以下按类被安装且具备所需组件时解读。加载模块、安装构造函数、启动实例是三步。模组的 `AddBrainPostInit` 能拼接模块名加载类并登记回调，不能据此判断宿主用哪棵树。[登记](../../../../raw/current/scripts/modutil.lua#L627-L634) · [安装与休眠门禁](../../../../raw/current/scripts/entityscript.lua#L1129-L1142) · [启动](../../../../raw/current/scripts/brain.lua#L206-L224)
- **优先入口**。查低理智下的兔人用[[reference/mechanisms/ai/bunnymanbrain|兔人与吸血兔行为树]]，查玩家构造用[[reference/prefabs/wilson|威尔逊]]。本页两棵树都是按优先级重评，普通子节点先返回 `RUNNING` 或 `SUCCESS` 就挡住后项。[调度](../../../../raw/current/scripts/behaviourtree.lua#L582-L630)

## 关键流程

### beardbunnymanbrain

在本版 scripts 的 Lua 中按模块名及 `brains/` 拼接加载入口检索，未见原版指定该模块。文件头标明已停用且不维护，实际返回局部类 `WerePigBrain`。兔人构造用 `bunnymanbrain`，吸血形态另换 `vampirebunnybrain`。[文件头](../../../../raw/current/scripts/brains/beardbunnymanbrain.lua#L1-L7) · [类与返回](../../../../raw/current/scripts/brains/beardbunnymanbrain.lua#L43-L68) · [兔人加载](../../../../raw/current/scripts/prefabs/bunnyman.lua#L44) · [安装](../../../../raw/current/scripts/prefabs/bunnyman.lua#L685-L686) · [换脑](../../../../raw/current/scripts/prefabs/bunnyman.lua#L412-L423)

- 根周期参数为 0.5 秒。普通恐慌与电栏恐慌之后，若当前目标有 `combat`、默认伤害大于 0 且正瞄准自己，就跳过觅食。否则先在 10 范围内找自己能吃且位于可通行点的物品，返回 `EAT` 候选。节点名 `EatMeat` 没有附加肉类筛选。[取食和威胁判定](../../../../raw/current/scripts/brains/beardbunnymanbrain.lua#L15-L41) · [顺序](../../../../raw/current/scripts/brains/beardbunnymanbrain.lua#L49-L61)
- 再尝试追击（时间参数 10 秒、放弃距离 30），最后围绕 `home` 游荡（距离参数 20）。初始化完成会用当前位置覆盖 `home`。文件虽定义了 `GoHomeAction`，树里没有接入它。[常量](../../../../raw/current/scripts/brains/beardbunnymanbrain.lua#L9-L15) · [归巢函数](../../../../raw/current/scripts/brains/beardbunnymanbrain.lua#L26-L32) · [树和写点](../../../../raw/current/scripts/brains/beardbunnymanbrain.lua#L49-L65) · [覆盖条件](../../../../raw/current/scripts/components/knownlocations.lua#L61-L68)

### wilsonbrain

按模块名、类名及 `brains/` 拼接入口检索本版 Lua，只在本文件见到该类名，未定位到原版安装。威尔逊走角色工厂，主模拟安装 `SGwilson` 只能证明状态图接线。[角色工厂](../../../../raw/current/scripts/prefabs/wilson.lua#L170) · [主状态图](../../../../raw/current/scripts/prefabs/player_common.lua#L2879-L2886)

1. 根周期参数为 0。先查有无 `playercontroller` 且 `CONTROL_PRIMARY` 是否按下。控制器有本地处理器时读输入，否则读远端控制表。通过才尝试第一棵追击子树。首项未获选时，后项仍可追击，两项都传 5 秒，后项另传 `max_attacks = 1`。[树](../../../../raw/current/scripts/brains/wilsonbrain.lua#L3-L18) · [输入来源](../../../../raw/current/scripts/components/playercontroller.lua#L514-L519)
2. 两个节点都没传新目标回调。进入时校验战斗目标，缺目标即 `FAILED`。攻击与落空事件都会增加计数并清掉追击起点。后项检查到次数达标会清目标、停步并成功，空挥也可达标。超时检查在次数检查之后，超时则放弃并失败。[监听与计数](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L12-L34) · [启动](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L36-L52) · [检查顺序](../../../../raw/current/scripts/behaviours/chaseandattack.lua#L96-L114)

## 验证记录

- 已核对两类定义、加载检索范围、角色及兔人宿主与追击节点。
- 未覆盖外部模组、引擎侧动态安装或自行挂载后的组件兼容性。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
