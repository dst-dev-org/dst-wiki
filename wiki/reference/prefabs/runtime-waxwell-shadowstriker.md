---
title: "暗影（waxwell_shadowstriker）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "定位麦斯威尔声明的熔炉暗影、初始隐藏的联网工厂和活动服务端后置入口。召唤、突袭执行及退场需活动包取证。"
aliases: ["waxwell_shadowstriker", "暗影", "麦斯威尔熔炉暗影", "熔炉暗影突袭"]
tags: [prefab, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/waxwell_shadowstriker.lua", "prefabs/waxwell.lua", "prefablist.lua", "gamelogic.lua", "mainfunctions.lua", "entityscript.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 暗影（waxwell_shadowstriker）

## 快速判断

- **职责与适用** — 这是麦斯威尔依赖表里的熔炉暗影。公共工厂创建联网、初始隐藏的带剑暗影形体，只有主模拟在构造中调用活动后置。[麦斯威尔依赖](../../../raw/current/scripts/prefabs/waxwell.lua#L13-L21) [形体与初始隐藏](../../../raw/current/scripts/prefabs/waxwell_shadowstriker.lua#L16-L53)
- **优先使用** — 查活动接入，从麦斯威尔的 `lavaarena` 分支和暗影自己的 `master_postinit` 两处定位。查暗影秘典的仆人与角斗士，见 [[reference/prefabs/shadowwaxwell|麦斯威尔的暗影傀儡与召唤载体]]。[角色分支](../../../raw/current/scripts/prefabs/waxwell.lua#L328-L334) [暗影后置](../../../raw/current/scripts/prefabs/waxwell_shadowstriker.lua#L47-L55)
- **重要副作用** — 公共构造把碰撞组设为 `CHARACTERS`、掩码设为 `GROUND`，在主／非主模拟分流前添加 `scarytoprey` 与 `NOBLOCK` 并调用 `Hide()`。[物理、标签与隐藏](../../../raw/current/scripts/prefabs/waxwell_shadowstriker.lua#L35-L53)
- **修改边界** — 公共 Lua 证明注册、构造、角色依赖和活动模块入口。召唤时点、战斗与回收取决于活动模块的实际接线。[模块加载](../../../raw/current/scripts/entityscript.lua#L77-L87)

## 注册与构造

| 注册名 | 加载与端分界 | 公共配置 |
|---|---|---|
| `waxwell_shadowstriker` | `PREFABFILES` 列出同名文件，文件末尾返回 `Prefab("waxwell_shadowstriker", fn, assets, prefabs)`。构造在 `SetPristine` 后向非主模拟返回，主模拟向暗影的活动 `master_postinit` 传入 `inst` | Transform、AnimState、SoundEmitter、Physics、Network。四面朝向，`lavaarena_shadow_lunge` bank／覆盖 build，`waxwell_shadow_mod` 主 build，黑色与半透明乘色，`swap_object` 使用影剑符号。[加载清单](../../../raw/current/scripts/prefablist.lua#L1430-L1437) [工厂](../../../raw/current/scripts/prefabs/waxwell_shadowstriker.lua#L16-L58) |

加载循环把文件交给 `LoadPrefabFile`，由返回值注册 Prefab。公共选名按注册名读取 `STRINGS.NAMES.WAXWELL_SHADOWSTRIKER`，简中为「暗影」。[加载循环](../../../raw/current/scripts/gamelogic.lua#L300-L302) [登记实现](../../../raw/current/scripts/mainfunctions.lua#L188-L201) [名称初始化](../../../raw/current/scripts/entityscript.lua#L840-L844) [简中译文](../../../raw/current/scripts/languages/chinese_s.po#L354720-L354722)

## 关联机制导航

| 对象 | 本页接线与条件 | Wiki／源码入口与证据 |
|---|---|---|
| 麦斯威尔 `waxwell` | 角色依赖表声明暗影。角色自身主模拟在服务器游戏模式为 `lavaarena` 时进入活动版 `prefabs/waxwell` 后置，可据此定位角色接入；实际生成调用与暗影所有权待活动模块核验 | [依赖声明](../../../raw/current/scripts/prefabs/waxwell.lua#L13-L21) [角色模式分支](../../../raw/current/scripts/prefabs/waxwell.lua#L328-L334) |
| 网络与写读端 | 该暗影 Prefab 自身携带 Network，公共段写入初始隐藏与外观，非主模拟到 `SetPristine` 后返回。可见的公共工厂没有设置实体父级、定向网络目标或专属 classified，运行时绑定需继续追主模拟后置 | [公共实体与外观](../../../raw/current/scripts/prefabs/waxwell_shadowstriker.lua#L16-L33) [端分流](../../../raw/current/scripts/prefabs/waxwell_shadowstriker.lua#L42-L55) |
| 资源与 Prefab 依赖 | 三个动画资源对应暗影的 bank、外观与影剑符号。文件还声明雕像转场、两种暗影斩击特效和火花依赖，实际使用点待活动模块核验。 | [资源与声明](../../../raw/current/scripts/prefabs/waxwell_shadowstriker.lua#L1-L14) · [[reference/prefabs/icespike_fx_1#注册与构造|雕像转场]] · [[reference/prefabs/firesplash_fx#关联机制导航|暗影斩击特效]] · [[reference/prefabs/weaponsparks|武器命中火花]] |

## 常见陷阱与限制

- 暗影自身主模拟分支直接请求 `lavaarena_event_server/prefabs/waxwell_shadowstriker`，角色一侧才以服务器游戏模式判断是否进入活动版麦斯威尔后置。当前脚本快照中搜索 `waxwell_shadowstriker` 只命中注册、加载或依赖及事件入口，且缺活动服务端目录。实际召唤、攻击状态、启用显形、目标与撤场由待核验的活动模块补足。[模块路径拼接](../../../raw/current/scripts/entityscript.lua#L77-L87) [暗影主模拟入口](../../../raw/current/scripts/prefabs/waxwell_shadowstriker.lua#L47-L55) [角色游戏模式判断](../../../raw/current/scripts/prefabs/waxwell.lua#L328-L334)

## 验证记录

- 源码审阅（2026-11-29，Steam buildid 26797476）核对注册、简中名称、动画和物理初值、联网工厂和角色的活动服务端分流。
- 未覆盖事件服务端中的生成调用、宿主绑定与网络所有权、状态图与战斗消费者、死亡／活动结束清理，以及角色公共控制与配装。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/runtime-character-index|角色附属与装置代理]]。
