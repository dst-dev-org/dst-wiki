---
title: "林冠光束（lightrays_canopy）"
created: "2026-11-29"
updated: "2026-11-29"
type: prefab
summary: "大树干周围生成的联网树冠光束，按昼夜相位更新及当时的满月状态调节动画。非专用端有本地玩家时按镜头距离淡出。"
aliases: ["lightrays_canopy", "林冠光束", "树冠光柱", "大树干光束", "满月光束"]
tags: [prefab, fx, network-sync]
dst_build: "steam-buildid:27075228"
sources: ["prefabs/light_rays.lua", "components/distancefade.lua", "components/canopylightrays.lua", "prefabs/watertree_pillar.lua", "prefabs/canopyshadows.lua", "prefabs/oceantree_pillar.lua", "components/canopyshadows.lua", "prefabs/forest.lua", "map/layouts.lua", "components/worldstate.lua", "entityscript.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 林冠光束（lightrays_canopy）

## 快速判断

- 大树干 `watertree_pillar` 在主模拟安装 `canopylightrays`，组件延时铺放 `lightrays_canopy`。光束有独立世界坐标，实体无定时自删，组件走格点引用计数回收。重叠时有一条未对称登记的分支，见[布点与回收](#布点与回收)。[宿主](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L445-L463) · [生成与回收](../../../raw/current/scripts/components/canopylightrays.lua#L28-L63)
- 光束强度控制动画符号显隐，有本地玩家时也供 `distancefade` 计算透明度。工厂构造 Transform、AnimState、SoundEmitter、Network，添加的 Lua 组件是非专用端的 `distancefade`。此实现未创建引擎 `Light`、播放声音或施加热量与点燃。[构造及更新](../../../raw/current/scripts/prefabs/light_rays.lua#L78-L146) · [符号显隐](../../../raw/current/scripts/prefabs/light_rays.lua#L40-L58) · [透明度消费者](../../../raw/current/scripts/components/distancefade.lua#L25-L47)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `lightrays_canopy` | `makefn()` 返回工厂。八方向，初始及唤醒时转 45°，`lightrays` bank/build 循环 `idle_loop`。从 11 个光束符号中随机挑 2–3 个、不重复。设置 `NOCLICK`、`NOBLOCK` 等标签与 `persists = false`。 | 主模拟跨端分界后监听 `phase`。动画、相位网络变量、`raysdirty` 与周期更新在分界前安装。名称以实际注册名与动画用途为依据，简中 `.po` 精确 `STRINGS.NAMES.LIGHTRAYS_CANOPY` 无匹配，「林冠光束」为效果描述。宿主名「大树干」取同版译文。[宿主译名](../../../raw/current/scripts/languages/chinese_s.po#L351950-L351952) · [注册](../../../raw/current/scripts/prefabs/light_rays.lua#L151) · [随机显隐](../../../raw/current/scripts/prefabs/light_rays.lua#L11-L34) · [构造](../../../raw/current/scripts/prefabs/light_rays.lua#L83-L144) |

## 昼夜显隐与端分工

主模拟 `OnPhase` 把 `day`／`dusk`／`night` 分别写为 1／2／3。共用构造段安装的 `raysdirty` 回调按收到的值处理。`DAY` 在上次记录的 `lastphasefullmoon` 为假时设强度目标为 1，`DUSK` 设为 0.3，其余值进入按当时 `TheWorld.state.isfullmoon` 设为 1 或 0 的分支。每次处理后记录当前满月标志。构造时初始强度和目标均为 1。主模拟登记 `phase` 监听时不会立即读取相位，满月标志单独变化也不触发该相位监听。[相位编号](../../../raw/current/scripts/prefabs/light_rays.lua#L6-L10) · [写入](../../../raw/current/scripts/prefabs/light_rays.lua#L60-L72) · [同步配置](../../../raw/current/scripts/prefabs/light_rays.lua#L106-L144) · [监听登记](../../../raw/current/scripts/components/worldstate.lua#L281-L294)

共用周期任务每 `FRAMES` 把强度向目标推进 `0.5 / (5 * 30)`，强度到 0 时隐藏全部符号，回到正数时重抽光束。房主与远程客户端挂 `distancefade:Setup(15, 25)`。组件更新时没有 `ThePlayer` 就把动画颜色和透明度乘数恢复为 1 并返回，有本地玩家才依据镜头朝下方向的投影距离淡出，并乘以 `intensity`。符号显隐由独立的周期任务处理，专服也安装该任务并跳过 `distancefade`。实体没有 `Light`，相位与渐变只改变这套动画。[强度与符号](../../../raw/current/scripts/prefabs/light_rays.lua#L40-L58) · [任务及端分界](../../../raw/current/scripts/prefabs/light_rays.lua#L128-L144) · [透明度与睡醒更新](../../../raw/current/scripts/components/distancefade.lua#L17-L47)

## 布点与回收

- 主模拟的 `watertree_pillar` 把范围设为 `floor(SHADE_CANOPY_RANGE / 4)`，当前是 7 格。安装后安排 `DoTaskInTime(0)`，在宿主周围按圆形条件选格，每格以 0.1 概率通过。新建光束放到 4 单位网格中心、世界高度 0，未挂到树干上。大树干和海上树干的非专用端 `canopyshadows` 组件负责叶冠贴图，两者的组件挂载分属不同工厂分支。[范围常量](../../../raw/current/scripts/tuning.lua#L6335) · [大树干](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L435-L463) · [海上树干](../../../raw/current/scripts/prefabs/oceantree_pillar.lua#L549-L559) · [布点](../../../raw/current/scripts/components/canopylightrays.lua#L9-L18) · [生成](../../../raw/current/scripts/components/canopylightrays.lua#L28-L49) · [叶冠贴图](../../../raw/current/scripts/components/canopyshadows.lua#L78-L90)
- 格位首次创建时，宿主记录坐标并将光束 `refs` 设为 1。后续树冠命中同一格时只加 `refs`，不在该宿主的 `lightray_positions` 记格位。移除实体或组件只遍历已登记的格位，减到 0 才删实体和全局格表项。因此只走共享分支的宿主退出时不会减掉那次引用，重叠格可能留存。[登记差异](../../../raw/current/scripts/components/canopylightrays.lua#L36-L46) · [回收钩子](../../../raw/current/scripts/components/canopylightrays.lua#L20-L26) · [减引用](../../../raw/current/scripts/components/canopylightrays.lua#L52-L62)
- `prefabs/canopyshadows.lua` 的 `spawnshadow` 另有字面 `SpawnPrefab`，当前两处树干文件仅声明此脚本资产，scripts 内按 `spawnshadow` 与模块路径检索，未定位实际调用。`forest` 的依赖声明与 `map/layouts.lua` 中已注释的插入代码也属于定位线索。[辅助函数](../../../raw/current/scripts/prefabs/canopyshadows.lua#L18-L39) · [大树干资产](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L9) · [海上树干资产](../../../raw/current/scripts/prefabs/oceantree_pillar.lua#L6) · [世界依赖](../../../raw/current/scripts/prefabs/forest.lua#L423-L425) · [布局注释](../../../raw/current/scripts/map/layouts.lua#L48-L54)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 端与生效条件 | Wiki／源码入口 |
|---|---|---|---|
| 组件 `distancefade` | 有本地玩家时用镜头距离与相位强度合成透明度。无本地玩家时写回单位乘数。 | 非专用端，睡眠停止墙钟更新 | [[reference/components/distancefade]] · [配置](../../../raw/current/scripts/prefabs/light_rays.lua#L132-L136) · [更新](../../../raw/current/scripts/components/distancefade.lua#L17-L47) |
| 同步 `_rays`／`raysdirty` | 主模拟监听 `phase` 并写相位编号。`raysdirty` 处理 `DAY`、`DUSK` 与其余值，后者据事件时的满月状态定目标。每次更新后记下满月标志。 | 周期任务与事件在公共构造段，移除时走通用监听和任务清理 | [字段与监听](../../../raw/current/scripts/prefabs/light_rays.lua#L106-L144) · [移除](../../../raw/current/scripts/entityscript.lua#L1739-L1746) |
| 宿主 `watertree_pillar`／组件 `canopylightrays` | 根据格位生成和回收光束 | 主模拟。重叠格计数边界见上文 | [[reference/components/canopylightrays]] · [宿主安装](../../../raw/current/scripts/prefabs/watertree_pillar.lua#L462-L463) |
| 动画 `anim/lightrays.zip` | `lightrays` bank/build，`idle_loop`，按 `lightray1` 至 `lightray11` 显隐 | 公共构造与渐变更新 | [资源](../../../raw/current/scripts/prefabs/light_rays.lua#L3) · [动画](../../../raw/current/scripts/prefabs/light_rays.lua#L15-L34) · [使用](../../../raw/current/scripts/prefabs/light_rays.lua#L92-L94) |

## 验证记录

- 源码审阅覆盖注册、相位回调和动画显隐、距离淡出、原版组件生成与重叠格移除，以及辅助函数和布局候选。
- 未覆盖引擎网络 dirty 事件与世界满月更新在各端的实际先后、动态模组调用、素材外观。
- 游戏未运行。

返回 [[index/reference/prefabs/effects-and-markers-index|增益、标记与表现]]。
