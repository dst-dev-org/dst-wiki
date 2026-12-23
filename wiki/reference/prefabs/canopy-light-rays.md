---
title: "林冠光束（lightrays_canopy）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "大树干按格点生成联网光束。主模拟选择动画符号，非专服端按昼夜和月相调强度，再用镜头投影淡出。说明重叠格子的回收边界。"
aliases: ["lightrays_canopy", "林冠光束", "树冠光柱", "大树干光束", "满月光束"]
tags: [prefab, fx, network-sync]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/light_rays.lua", "components/distancefade.lua", "components/canopylightrays.lua", "prefabs/watertree_pillar.lua", "prefabs/canopyshadows.lua", "prefabs/oceantree_pillar.lua", "components/canopyshadows.lua", "prefabs/forest.lua", "map/layouts.lua", "components/worldstate.lua", "entityscript.lua", "tuning.lua", "languages/chinese_s.po", "components/updatelooper.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 林冠光束（lightrays_canopy）

## 快速判断

- 大树干 `watertree_pillar` 在主模拟安装 `canopylightrays`，组件延时铺放 `lightrays_canopy`。光束有独立世界坐标，实体无定时自删，组件走格点引用计数回收。重叠时有一条未对称登记的分支，见[布点与回收](#布点与回收)。[宿主](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L445-L463) · [生成与回收](../../../raw/current/scripts/components/canopylightrays.lua#L28-L63)
- **区分符号和强度。** 在 `27519578`，主模拟选择光束符号。非专服端根据相位计算强度，有本地玩家时再由 `distancefade` 乘入投影透明度。实体有 Transform、AnimState、SoundEmitter 和 Network，未创建引擎 `Light`，也没有播放声音、加热或点燃逻辑。[构造及分端](../../../raw/current/scripts/prefabs/light_rays.lua#L78-L124) · [符号选择](../../../raw/current/scripts/prefabs/light_rays.lua#L6-L17) · [透明度消费者](../../../raw/current/scripts/components/distancefade.lua#L25-L47)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `lightrays_canopy` | `fn` 直接注册。构造时设八向和 45°，循环播放 `lightrays` 的 `idle_loop`。带 `ignorewalkableplatforms`、`NOBLOCK`、`NOCLICK`，主模拟标记 `persists = false`。 | 主模拟初建时从 11 个符号中随机选 2 至 3 个，不重复。简中表未命中 `STRINGS.NAMES.LIGHTRAYS_CANOPY`，本页按用途称林冠光束，宿主译名为大树干。[宿主译名](../../../raw/current/scripts/languages/chinese_s.po#L354665-L354667) · [注册](../../../raw/current/scripts/prefabs/light_rays.lua#L126) · [随机显隐](../../../raw/current/scripts/prefabs/light_rays.lua#L6-L17) · [构造](../../../raw/current/scripts/prefabs/light_rays.lua#L78-L124) |

## 昼夜显隐与端分工

原有的 `RAYS_ID`、`_rays` 网络变量和 `raysdirty` 监听已移除。当前代码把符号选择与本地强度拆开，两者都依据世界的 `phase`。变化中单独更新月相不直接触发这里的相位监听。[旧编号](../../../raw/archive/build-27075228/scripts/prefabs/light_rays.lua#L6-L10) · [旧同步和周期任务](../../../raw/archive/build-27075228/scripts/prefabs/light_rays.lua#L109-L128) · [现有订阅](../../../raw/current/scripts/prefabs/light_rays.lua#L51-L72) · [世界更新顺序](../../../raw/current/scripts/components/worldstate.lua#L72-L93)

- **主模拟。** 构造时抽一次符号。唤醒时订阅 `ServerOnPhase` 并立即传入当前相位，休眠时解除。仅白天且此时 `isfullmoon` 为假才重抽。世界切相时先通知 `phase` 监听者，随后才写 `isfullmoon`，所以从满月夜转白天的这次通知可跳过重抽。唤醒时主动调用看到的是当时的实际值。[初始化](../../../raw/current/scripts/prefabs/light_rays.lua#L118-L121) · [唤醒与休眠](../../../raw/current/scripts/prefabs/light_rays.lua#L51-L72) · [通知](../../../raw/current/scripts/components/worldstate.lua#L26-L35) · [状态赋值](../../../raw/current/scripts/components/worldstate.lua#L72-L79)
- **本地表现。** 远端客户端在构造时订阅并调用 `OnPhase`。非专服主模拟在唤醒时做这两件事，休眠时解绑。白天或 `night` 且 `moonphase == "full"` 时目标为 1，黄昏为 0.3，其余为 0。专服只处理主模拟一侧。[目标值](../../../raw/current/scripts/prefabs/light_rays.lua#L41-L49) · [主模拟](../../../raw/current/scripts/prefabs/light_rays.lua#L58-L72) · [远端](../../../raw/current/scripts/prefabs/light_rays.lua#L97-L116)

强度和目标初始为 1。目标不同且没有 `updatelooper` 时才添加组件并注册 `UpdateIntensity`。每次更新以 `0.5 / (5 * 30)` 向目标推进，达到目标后移除整个组件。模组预先安装该组件会挡住挂接，在渐变中追加的其他回调则可能随组件一起丢失。[强度和挂接](../../../raw/current/scripts/prefabs/light_rays.lua#L19-L39) · [更新登记与清理](../../../raw/current/scripts/components/updatelooper.lua#L14-L29) · [调用方式](../../../raw/current/scripts/components/updatelooper.lua#L53-L68)

非专服端另挂 `distancefade:Setup(15, 25)`。没有 `ThePlayer` 时将动画乘色恢复为全 1 并提前返回。有玩家时以镜头方向投影计算淡出，再乘当前强度。到达强度 0 不再由旧周期任务隐藏全部符号。[强度读取](../../../raw/current/scripts/prefabs/light_rays.lua#L74-L76) · [配置](../../../raw/current/scripts/prefabs/light_rays.lua#L100-L110) · [墙钟更新](../../../raw/current/scripts/components/distancefade.lua#L17-L47)

## 布点与回收

- 主模拟的 `watertree_pillar` 把范围设为 `floor(SHADE_CANOPY_RANGE / 4)`，当前是 7 格。安装后安排 `DoTaskInTime(0)`，在宿主周围按圆形条件选格，每格以 0.1 概率通过。新建光束放到 4 单位网格中心、世界高度 0，未挂到树干上。大树干和海上树干的非专用端 `canopyshadows` 组件负责叶冠贴图，两者的组件挂载分属不同工厂分支。[范围常量](../../../raw/current/scripts/tuning.lua#L6353) · [大树干](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L435-L463) · [海上树干](../../../raw/current/scripts/prefabs/oceantree_pillar.lua#L549-L559) · [布点](../../../raw/current/scripts/components/canopylightrays.lua#L9-L18) · [生成](../../../raw/current/scripts/components/canopylightrays.lua#L28-L49) · [叶冠贴图](../../../raw/current/scripts/components/canopyshadows.lua#L78-L90)
- 格位首次创建时，宿主记录坐标并将光束 `refs` 设为 1。后续树冠命中同一格时只加 `refs`，不在该宿主的 `lightray_positions` 记格位。移除实体或组件只遍历已登记的格位，减到 0 才删实体和全局格表项。因此只走共享分支的宿主退出时不会减掉那次引用，重叠格可能留存。[登记差异](../../../raw/current/scripts/components/canopylightrays.lua#L36-L46) · [回收钩子](../../../raw/current/scripts/components/canopylightrays.lua#L20-L26) · [减引用](../../../raw/current/scripts/components/canopylightrays.lua#L52-L62)
- `prefabs/canopyshadows.lua` 的 `spawnshadow` 另有字面 `SpawnPrefab`，当前两处树干文件仅声明此脚本资产，scripts 内按 `spawnshadow` 与模块路径检索，未定位实际调用。`forest` 的依赖声明与 `map/layouts.lua` 中已注释的插入代码也属于定位线索。[辅助函数](../../../raw/current/scripts/prefabs/canopyshadows.lua#L18-L39) · [大树干资产](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L9) · [海上树干资产](../../../raw/current/scripts/prefabs/oceantree_pillar.lua#L6) · [世界依赖](../../../raw/current/scripts/prefabs/forest.lua#L423-L425) · [布局注释](../../../raw/current/scripts/map/layouts.lua#L48-L54)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 端与生效条件 | Wiki／源码入口 |
|---|---|---|---|
| 组件 `distancefade` | 有本地玩家时用镜头距离与相位强度合成透明度。无本地玩家时写回单位乘数。 | 非专用端，睡眠停止墙钟更新 | [[reference/components/distancefade]] · [配置](../../../raw/current/scripts/prefabs/light_rays.lua#L100-L110) · [更新](../../../raw/current/scripts/components/distancefade.lua#L17-L47) |
| 世界 `phase` 与组件 `updatelooper` | 主模拟以 `ServerOnPhase` 刷符号，非专服端以 `OnPhase` 调强度 | 远端在构造时登记，主模拟随睡醒解绑和重挂。实体移除时框架停止世界监听 | [[reference/components/updatelooper]] · [主模拟](../../../raw/current/scripts/prefabs/light_rays.lua#L51-L72) · [远端](../../../raw/current/scripts/prefabs/light_rays.lua#L100-L116) · [移除](../../../raw/current/scripts/entityscript.lua#L1747-L1754) |
| 宿主 `watertree_pillar`／组件 `canopylightrays` | 根据格位生成和回收光束 | 主模拟。重叠格计数边界见上文 | [[reference/components/canopylightrays]] · [宿主安装](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L462-L463) |
| 动画 `anim/lightrays.zip` | `lightrays` bank/build，`idle_loop`，按 `lightray1` 至 `lightray11` 显隐 | 公共动画构造，主模拟选择符号 | [资源](../../../raw/current/scripts/prefabs/light_rays.lua#L3) · [动画](../../../raw/current/scripts/prefabs/light_rays.lua#L6-L17) · [使用](../../../raw/current/scripts/prefabs/light_rays.lua#L89-L91) |

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。林冠光束移除旧相位编号与 dirty 回调。主模拟选符号，非专服端按相位调强度，渐变会占用并移除整个 updatelooper。仅静态核对，未实机测试。
- 源码审阅覆盖注册、相位回调和动画显隐、距离淡出、原版组件生成与重叠格移除，以及辅助函数和布局候选。
- 旧版记录未覆盖引擎 dirty 事件及满月更新在各端的实际先后。新版已核 Lua 内相位回调顺序，未测跨端表现同步、动态模组干预和素材外观。
- 游戏未运行。

返回 [[index/reference/prefabs/effects-and-markers-index|增益、标记与表现]]。
