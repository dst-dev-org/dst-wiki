---
title: "蜘蛛宝宝（webber_spider_minion）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "定位韦伯声明的熔炉蜘蛛宝宝、默认蜘蛛外观的联网工厂和活动服务端后置入口。召唤、跟随关系及清理需活动包取证。"
aliases: ["webber_spider_minion", "蜘蛛宝宝", "韦伯熔炉蜘蛛", "熔炉蜘蛛宝宝"]
tags: [prefab, creature, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/webber_spider_minions.lua", "prefabs/webber.lua", "prefablist.lua", "gamelogic.lua", "mainfunctions.lua", "entityscript.lua", "standardcomponents.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 蜘蛛宝宝（webber_spider_minion）

## 快速判断

- **职责与适用** — 蜘蛛宝宝是韦伯声明依赖的熔炉联网生物，有自己的角色物理和蜘蛛动画，构造的主模拟后置在活动模块。[韦伯依赖](../../../raw/current/scripts/prefabs/webber.lua#L15-L19) [工厂](../../../raw/current/scripts/prefabs/webber_spider_minions.lua#L16-L49)
- **优先使用** — 按单数注册名 `webber_spider_minion` 找实体，按复数文件名 `prefabs/webber_spider_minions` 找构造与活动接线。常规蜘蛛的喂食和招募见 [[reference/prefabs/spider-creatures|蜘蛛家族]]。[加载文件](../../../raw/current/scripts/prefablist.lua#L1434-L1440) [活动接线与注册](../../../raw/current/scripts/prefabs/webber_spider_minions.lua#L38-L49)
- **重要副作用** — 公共工厂使用半倍模型比例、四面朝向，默认循环播放蜘蛛 `idle`，并将发声倍数设为 0.3。[缩放与表现](../../../raw/current/scripts/prefabs/webber_spider_minions.lua#L14-L38)
- **修改边界** — 角色侧在熔炉模式交给活动版韦伯后置，蜘蛛侧在主模拟交给自己的活动后置。实际生成、编队、战斗与回收需追该模块。[角色入口](../../../raw/current/scripts/prefabs/webber.lua#L151-L156) [蜘蛛入口](../../../raw/current/scripts/prefabs/webber_spider_minions.lua#L38-L49)

## 注册与构造

| 注册名 | 加载与端分界 | 公共配置 |
|---|---|---|
| `webber_spider_minion` | 复数文件返回单数注册。`SetPristine` 后非主模拟返回，主模拟向蜘蛛的活动 `master_postinit` 传入 `inst` | Transform、AnimState、SoundEmitter、DynamicShadow、Network，调用 `MakeCharacterPhysics(inst, 10, .2)` 构造角色碰撞体，默认动画 bank／build 为 `spider`／`spider_build`。[公共构造与注册](../../../raw/current/scripts/prefabs/webber_spider_minions.lua#L16-L49) [物理 helper](../../../raw/current/scripts/standardcomponents.lua#L411-L425) |

游戏加载 `PREFABFILES` 中的 `webber_spider_minions` 并注册文件所返回的 Prefab。公共选名按注册名读取 `STRINGS.NAMES.WEBBER_SPIDER_MINION`，简中为「蜘蛛宝宝」。[加载文件](../../../raw/current/scripts/prefablist.lua#L1434-L1440) [加载循环](../../../raw/current/scripts/gamelogic.lua#L300-L302) [注册实现](../../../raw/current/scripts/mainfunctions.lua#L188-L201) [名称初始化](../../../raw/current/scripts/entityscript.lua#L840-L844) [简中译文](../../../raw/current/scripts/languages/chinese_s.po#L354735-L354737)

## 关联机制导航

| 对象 | 本页接线与条件 | Wiki／源码入口与证据 |
|---|---|---|
| 韦伯 `webber` | 角色依赖表列蜘蛛宝宝。在服务器游戏模式为 `lavaarena` 时，韦伯主模拟调用活动版 `prefabs/webber` 后置。实际谁生成蜘蛛、何时生成、是否设置领袖与召回，需活动模块证据 | [角色依赖](../../../raw/current/scripts/prefabs/webber.lua#L15-L19) [角色模式分支](../../../raw/current/scripts/prefabs/webber.lua#L151-L156) |
| 网络与写读端 | 蜘蛛宝宝实体本身带 Network，公共工厂先设物理、阴影和动画再分端。可见的公共工厂没有配置定向网络目标、父级或专属 classified，运行时宿主数据与消费者需追主模拟后置 | [公共联网与外观](../../../raw/current/scripts/prefabs/webber_spider_minions.lua#L16-L38) [分端与后置](../../../raw/current/scripts/prefabs/webber_spider_minions.lua#L38-L46) |
| 资源与死亡特效依赖 | 声明基础蜘蛛、普通蜘蛛、熔炉蜘蛛战士动画包与蜘蛛音效包。公共段默认使用普通蜘蛛 build，活动段切换与 `die_fx` 的实际生成待核。 | [资源与依赖](../../../raw/current/scripts/prefabs/webber_spider_minions.lua#L1-L12) · [默认表现](../../../raw/current/scripts/prefabs/webber_spider_minions.lua#L27-L36) · [[reference/prefabs/sugarwood_leaf_fx#注册与构造|死亡烟雾]] |

## 常见陷阱与限制

- 蜘蛛宝宝主模拟构造直接请求 `lavaarena_event_server/prefabs/webber_spider_minions`，韦伯一侧才有游戏模式判断。当前脚本快照中搜索 `webber_spider_minion`／`webber_spider_minions` 命中依赖、加载与注册、名称和台词及后置入口，且缺活动服务端目录。实际创建、跟随、受击／退场和死亡特效清理仍待该模块核验。[模块路径拼接](../../../raw/current/scripts/entityscript.lua#L77-L87) [蜘蛛活动入口](../../../raw/current/scripts/prefabs/webber_spider_minions.lua#L38-L49) [韦伯活动分支](../../../raw/current/scripts/prefabs/webber.lua#L151-L153)

## 验证记录

- 源码审阅（2026-11-29，Steam buildid 26797476）核对单数注册与复数加载名、简中名称、公共物理和动画，以及蜘蛛和角色的活动服务端入口。
- 未覆盖事件服务端中的召唤调用、宿主归属与写读字段、状态图、Brain、掉落与清理，以及角色公共控制和技能树先导。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/runtime-character-index|角色附属与装置代理]]。
