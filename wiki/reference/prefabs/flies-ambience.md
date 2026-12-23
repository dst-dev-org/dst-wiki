---
title: "苍蝇群环境特效（flies）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "肥料与头杆生成的联网蝇群装饰。主模拟按玩家远近切换蝇群动画，并结合实体睡醒控制嗡鸣，宿主管理子实体。"
aliases: ["flies", "苍蝇群", "肥料苍蝇", "头杆苍蝇", "蝇群嗡鸣", "苍蝇特效"]
tags: [prefab, fx, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/flies.lua", "components/playerprox.lua", "simutil.lua", "entityscript.lua", "prefabs/poop.lua", "prefabs/guano.lua", "prefabs/compostwrap.lua", "prefabs/mosquitofertalizer.lua", "prefabs/stickheads.lua", "prefabs/diseaseflies.lua", "prefabs/compost.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 苍蝇群环境特效（flies）

## 快速判断

- `flies` 是有蝇群动画和嗡鸣的联网装饰。主模拟用 `playerprox` 判断附近任何符合条件的玩家：进入 2 单位内即收起蝇群并停声，近态中 3 单位内已无这类玩家才恢复。飞虫外观来自动画，工厂没有生物行为、伤害、传病、引擎光照或热源组件。[工厂和声画回调](../../../raw/current/scripts/prefabs/flies.lua#L6-L69) · [近远分界](../../../raw/current/scripts/components/playerprox.lua#L44-L60) · [距离检查](../../../raw/current/scripts/simutil.lua#L159-L171)
- 粪肥、鸟粪、肥料包、嗡嗡肥料、猪头、鱼人头通过 `SpawnChild` 生成它。宿主入包、点燃或移除的清理边界见[宿主生命周期](#宿主生命周期)。[头杆生成](../../../raw/current/scripts/prefabs/stickheads.lua#L120-L139) · [肥包入包](../../../raw/current/scripts/prefabs/compostwrap.lua#L38-L60) · [宿主译名示例](../../../raw/current/scripts/languages/chinese_s.po#L348720-L348722)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `flies` | `fn` 添加 Transform、AnimState、SoundEmitter、Network，使用 `flies` bank/build。共用 Lua 构造调用 `PlayAnimation("swarm_pre")`，没有传循环参数，再设 `NOCLICK`、`DECOR` 与 `SetPristine`，远程客户端随后返回。 | 主模拟才排队循环 `swarm_loop`、装配 `playerprox` 的近远回调并延时初始化。简中 `.po` 精确 `STRINGS.NAMES.FLIES` 无匹配，标题取实际动画和声音用途。[共用构造](../../../raw/current/scripts/prefabs/flies.lua#L38-L54) · [分支与装配](../../../raw/current/scripts/prefabs/flies.lua#L56-L67) · [注册](../../../raw/current/scripts/prefabs/flies.lua#L72) |

## 近远、睡醒与声画

- 无专服特判。房主和专服的主模拟装配 `playerprox`、触发近远声画调用。远程客户端的本地构造既不排队循环段，也不安装用于处理玩家近远的回调。实体有 Network，远程最终看到或听到的表现还涉及引擎复制。`playerprox` 默认 `AnyPlayer`、无生存状态过滤，每 `10 * FRAMES` 检查。进入近态和保持近态分别用距离平方严格小于 `2²` 和 `3²`，查询包含可见性条件。同一群的表现由全体相关玩家共同决定。[装配](../../../raw/current/scripts/prefabs/flies.lua#L38-L69) · [默认与调度](../../../raw/current/scripts/components/playerprox.lua#L127-L143) · [近远状态](../../../raw/current/scripts/components/playerprox.lua#L44-L60) · [靠近查询](../../../raw/current/scripts/simutil.lua#L64-L80) · [远离查询](../../../raw/current/scripts/simutil.lua#L159-L171)
- 近态入口停掉名为 `flies` 的嗡鸣并播 `swarm_pst`。远态入口播 `swarm_pre` 再接 `swarm_loop`，实体醒着才开始嗡鸣。初始化任务先强制检查，再根据睡眠及近态决定开声，随后装好睡醒回调。入睡停声，唤醒且仍为远态才开声。组件也在睡醒钩子调度或停止检测，动画／声音的切换不会删掉这只 FX。[回调](../../../raw/current/scripts/prefabs/flies.lua#L6-L35) · [组件唤醒、睡眠与移除](../../../raw/current/scripts/components/playerprox.lua#L190-L222)

## 宿主生命周期

| 宿主 | 创建条件 | 撤销与证据 |
|---|---|---|
| `poop`、`guano` | 主模拟构造直接生成，落地时缺群则补建。 | 入包、点燃时删群并清引用。[粪肥回调](../../../raw/current/scripts/prefabs/poop.lua#L16-L45) · [粪肥接线](../../../raw/current/scripts/prefabs/poop.lua#L103-L117) · [鸟粪回调](../../../raw/current/scripts/prefabs/guano.lua#L16-L38) · [鸟粪接线](../../../raw/current/scripts/prefabs/guano.lua#L97-L111) |
| `compostwrap` | 主模拟构造安排延时 0 的初始化。若先落地并生成则取消这项待办。 | 入包、点燃删已有蝇群，若尚未生成则取消待办，以处理合成进包的时序。[点燃](../../../raw/current/scripts/prefabs/compostwrap.lua#L16-L24) · [落地与入包](../../../raw/current/scripts/prefabs/compostwrap.lua#L38-L60) · [库存接线](../../../raw/current/scripts/prefabs/compostwrap.lua#L108-L109) · [点燃接线及延时](../../../raw/current/scripts/prefabs/compostwrap.lua#L127-L134) |
| `mosquitofertilizer` | 文件名为 `mosquitofertalizer.lua`。在落地回调中缺群才生成，构造仅安装该回调。 | 入包或点燃删群并清引用。[点燃](../../../raw/current/scripts/prefabs/mosquitofertalizer.lua#L20-L26) · [落地与入包](../../../raw/current/scripts/prefabs/mosquitofertalizer.lua#L45-L55) · [接线与实际注册](../../../raw/current/scripts/prefabs/mosquitofertalizer.lua#L118-L138) |
| `pighead`、`mermhead` | 两个注册共用的工厂在主模拟阶段直接生成。 | 锤拆移除宿主时由 Lua 子实体清理处理。满月、作祟与玩法在头杆自身。[共用工厂](../../../raw/current/scripts/prefabs/stickheads.lua#L120-L150) · [两个注册](../../../raw/current/scripts/prefabs/stickheads.lua#L155-L180) · [锤拆](../../../raw/current/scripts/prefabs/stickheads.lua#L27-L39) |

各宿主的 `SpawnChild` 会经 `AddChild` 写入 Lua `parent`／`children` 并设置引擎父关系，没调用 `Follower:FollowSymbol`。手动移除子实体会从宿主的 Lua 表摘除，移除宿主则迭代 Lua 子实体调用 `Remove()`。普通 `compost` 的工厂走自身施肥和燃烧装配。`diseaseflies` 另有同名素材与音效、不同的生成和播放链。[SpawnChild 与 AddChild](../../../raw/current/scripts/entityscript.lua#L896-L935) · [移除子实体](../../../raw/current/scripts/entityscript.lua#L1738-L1754) · [宿主回收](../../../raw/current/scripts/entityscript.lua#L1787-L1792) · [普通堆肥工厂](../../../raw/current/scripts/prefabs/compost.lua#L34-L90) · [病害蝇群表现](../../../raw/current/scripts/prefabs/diseaseflies.lua#L20-L38)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 端与生效条件 | Wiki／源码入口 |
|---|---|---|---|
| 组件 `playerprox` | 近远阈值 `2, 3` 与睡醒时检测 | 主模拟 | [[reference/components/playerprox]] · [设置](../../../raw/current/scripts/prefabs/flies.lua#L62-L67) |
| 网络与资源 | 共用 Transform／AnimState／SoundEmitter／Network。声明 `anim/flies.zip`，声音路径 `dontstarve/common/flies` | 共用基础声画及网络实体，主模拟设置近远表现 | [资源声明](../../../raw/current/scripts/prefabs/flies.lua#L1-L4) · [声画](../../../raw/current/scripts/prefabs/flies.lua#L6-L27) · [构造](../../../raw/current/scripts/prefabs/flies.lua#L38-L60) |
| 宿主 Prefab | 肥料与头杆各自创建或撤销 `flies` | 主模拟 | [[reference/prefabs/fertilizer-materials]] · [[reference/prefabs/compostwrap]] · [[reference/prefabs/stickheads]] |
| 相关 Prefab `diseaseflies` | 复用苍蝇素材及音效的病害表现 | 单独注册 | [[reference/prefabs/diseaseflies]] · [表现](../../../raw/current/scripts/prefabs/diseaseflies.lua#L20-L38) |

## 验证记录

- 源码审阅覆盖注册、近远及睡醒、六个原版宿主注册的创建和回收，正向用 scripts 内精确 `flies` 字面核对并查同版注册索引。
- 未覆盖独立刷出的 `flies` 存读档、远程客户端实际看到的循环与近远切换、引擎声音复制及视觉距离实测。
- 游戏未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/effects-and-markers-index|增益、标记与表现]]。
