---
title: "闪现焦点、藏宝与月风暴标记"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "区分远古织影者尖刺阵的手柄闪现焦点、瓶中信沉底宝物的地图标记与月风暴的雾上节点图标，按创建链、接收范围和清理条件定位。"
aliases: ["blinkfocus_marker", "messagebottletreasure_marker", "moonstormmarker_big", "monstormmarker_debug", "手柄闪现焦点", "尖刺阵闪现", "瓶中信藏宝标记", "月风暴地图标记"]
tags: [prefab, network-sync, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/blinkfocus_marker.lua", "prefabs/stalker.lua", "prefabs/staff_common.lua", "prefabs/wortox.lua", "util.lua", "prefabs/messagebottletreasure_marker.lua", "prefabs/messagebottle.lua", "prefabs/underwater_salvageable.lua", "components/treasuremarked.lua", "components/submersible.lua", "components/messagebottlemanager.lua", "components/mapspotrevealer.lua", "prefabs/moonstormmarker.lua", "prefabs/globalmapicon.lua", "components/moonstorms.lua", "components/moonstormmanager.lua", "entityscript.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 闪现焦点、藏宝与月风暴标记

## 快速判断

- 职责与适用：`blinkfocus_marker` 是手柄闪现准星的选点标记。藏宝标记与月风暴标记是带 `MiniMapEntity` 的联网地图实体。[闪现选点](../../../raw/current/scripts/util.lua#L1813-L1845) [藏宝构造](../../../raw/current/scripts/prefabs/messagebottletreasure_marker.lua#L18-L41) [月暴构造](../../../raw/current/scripts/prefabs/moonstormmarker.lua#L36-L62)
- 优先使用：查传送提示看[尖刺阵与手柄闪现](#尖刺阵与手柄闪现)，查瓶中信图标与揭图看[沉底宝物与阅读揭图](#沉底宝物与阅读揭图)，查远距离图标看[月风暴节点图标](#月风暴节点图标)。
- 重要副作用：新藏宝标记会进入世界管理器的活动藏宝集合，参与后续瓶中信选点。月风暴标记跟随风暴节点的创建与清空。[藏宝登记](../../../raw/current/scripts/components/messagebottlemanager.lua#L148-L171) [风暴节点](../../../raw/current/scripts/components/moonstorms.lua#L109-L142)
- 修改边界：三个工厂都先建立公共网络形态，再由主模拟接手计时、事件或代理图标。读者个人地图揭示另走该读者的 `player_classified`。[闪现构造](../../../raw/current/scripts/prefabs/blinkfocus_marker.lua#L14-L31) [阅读揭图](../../../raw/current/scripts/components/mapspotrevealer.lua#L50-L66)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `blinkfocus_marker` | `fn` 建 Transform、AnimState、Network、`blinkfocus` 标签与 `maxrange` net_float；主模拟挂 `MakeTemporary`、`SetMaxRange` | 标记工厂没有地图图标，也没给 AnimState 设置 bank、build 或动画。[工厂与注册](../../../raw/current/scripts/prefabs/blinkfocus_marker.lua#L14-L36) |
| `messagebottletreasure_marker` | `fn` 建 Transform、MiniMapEntity、Network，图标 `messagebottletreasure_marker.png`，优先级 6，`NOCLICK`、`NOBLOCK`；主模拟派发加入／移除事件 | 本体不存档。初始化只设图标和优先级，未设置雾上绘制、全局图标代理或读者专属网络目标。[工厂与注册](../../../raw/current/scripts/prefabs/messagebottletreasure_marker.lua#L18-L46) |
| `moonstormmarker_big` | `fn` 建 Transform、MiniMapEntity、SoundEmitter、Network；默认 `moonstormmarker0.png`，优先级 21，雾上绘制、不缓存、不休眠；主模拟安排代理与轮换 | 正常风暴节点用这一注册，随注册声明八张小地图图与 `globalmapicon`。共享工厂添加 SoundEmitter，整个工厂文件中没有音效播放调用。[图标资源](../../../raw/current/scripts/prefabs/moonstormmarker.lua#L1-L16) [声源](../../../raw/current/scripts/prefabs/moonstormmarker.lua#L41) [工厂与注册](../../../raw/current/scripts/prefabs/moonstormmarker.lua#L36-L68) |
| `monstormmarker_debug` | 共用上行的 `fn`、图标设置与雾上代理。Lua 工厂对两变体采用同样的可见设置，未单独设置缩放或接收者 | 该返回项未带资产和依赖表。名称开头确为 `monstorm`。全脚本 Lua 对两个拼法和月暴前缀定向检索，普通风暴创建 `moonstormmarker_big`，调试名仅定位到注册。[代理](../../../raw/current/scripts/prefabs/moonstormmarker.lua#L27-L34) [可见设置及返回](../../../raw/current/scripts/prefabs/moonstormmarker.lua#L36-L68) [风暴调用](../../../raw/current/scripts/components/moonstorms.lua#L114-L123) |

页名中的三个称呼描述实际用途。四个标记工厂均没有显示名覆盖，精确查简中 PO 的四个同名 `STRINGS.NAMES` 键未命中。「瓶中信」是调用方 `messagebottle` 的译名。[瓶中信名称](../../../raw/current/scripts/languages/chinese_s.po#L348200-L348202)

## 尖刺阵与手柄闪现

1. 织影者 `SpawnSnare` 在通过地面及洞口附近检查的点放置尖刺。至少建成一根才在阵心 `(x, 0, z)` 生成焦点，`maxrange` 写成阵半径 `r + 4`，在 7.5 秒后删除（6 ＋ 0.5 ＋ 1）。`MakeTemporary` 同时关闭持久化，再调用会重排删除任务。焦点本身没有写目标对象或玩家所有权。[成功分支](../../../raw/current/scripts/prefabs/stalker.lua#L556-L605) [阵半径](../../../raw/current/scripts/prefabs/stalker.lua#L608-L623) [寿命调值](../../../raw/current/scripts/tuning.lua#L3389-L3390) [暂存与范围接口](../../../raw/current/scripts/prefabs/blinkfocus_marker.lua#L1-L12)
2. 懒人魔杖与沃拓克斯的准星回调读取该标签。辅助函数扫描玩家周围 8 单位的 `blinkfocus` 实体，从非零范围值中选出可传送且距离严格小于自身范围的最小值。随后按获得的上限、距离大于 2 单位、夹角小于 30 度及可传送条件取第一个合格焦点。未选到焦点时才进入前向及锥形后备搜索。这个数值影响准星选点，实际闪现仍经施法方各自的动作链。[魔杖准星](../../../raw/current/scripts/prefabs/staff_common.lua#L525-L544) [沃拓克斯落点与准星](../../../raw/current/scripts/prefabs/wortox.lua#L495-L531) [扫描与后备](../../../raw/current/scripts/util.lua#L1784-L1875) [范围和角度](../../../raw/current/scripts/tuning.lua#L132-L135)

## 沉底宝物与阅读揭图

- 瓶中信取得揭示点时调用 `messagebottlemanager:UseMessageBottle`。适用的首次寄居蟹引导直接返回寄居蟹坐标。以已登记标记计数，低于上限 10 且定位成功才生成藏宝物并装 `on_submerge` 回调；满额时尝试返回仍有效的现有标记位置。宝物成功入水下打捞宿主后才推事件，且宿主须有 `treasuremarked`，才能生成标记并父挂到宿主。[瓶中信入口](../../../raw/current/scripts/prefabs/messagebottle.lua#L48-L55) [选点与门禁](../../../raw/current/scripts/components/messagebottlemanager.lua#L197-L238) [上限](../../../raw/current/scripts/tuning.lua#L5537) [下沉事件](../../../raw/current/scripts/components/submersible.lua#L181-L195) [组件接线](../../../raw/current/scripts/prefabs/underwater_salvageable.lua#L64-L73) [父挂](../../../raw/current/scripts/components/treasuremarked.lua#L7-L12)
- 标记主模拟在零延时任务登记加入，在标记自身 `onremove` 时从管理器集合撤下。宿主组件的 `TurnOff`（含显式移除组件）删除仍有效的标记，存档记录 `on`，读档后重新建标。宿主失去槽中物品时安排自身删除。宿主直接消失时，这里只核验到引擎父挂，Lua 的宿主删除回调没有另写标记删除。[标记事件](../../../raw/current/scripts/prefabs/messagebottletreasure_marker.lua#L10-L16) [事件接线](../../../raw/current/scripts/prefabs/messagebottletreasure_marker.lua#L37-L41) [管理器集合](../../../raw/current/scripts/components/messagebottlemanager.lua#L158-L171) [关闭与重建](../../../raw/current/scripts/components/treasuremarked.lua#L14-L35) [宿主退场](../../../raw/current/scripts/prefabs/underwater_salvageable.lua#L18-L26) [Lua 移除](../../../raw/current/scripts/entityscript.lua#L1738-L1760)
- 标记的图标没有读者筛选。阅读时发生的个人揭图由 `mapspotrevealer` 设置读者自己的 `player_classified` 坐标和开图事件，再延时 4 帧揭示该读者的地图区域。查阅读便签和空瓶流程见 [[reference/prefabs/utility-and-throwables#瓶中信系显影空瓶与恶液罐]]，查宿主打捞见 [[reference/prefabs/boat-waterpump-and-winch#放线与打捞]]。[标记构造](../../../raw/current/scripts/prefabs/messagebottletreasure_marker.lua#L18-L41) [阅读组件接线](../../../raw/current/scripts/prefabs/messagebottle.lua#L177-L182) [个人揭图](../../../raw/current/scripts/components/mapspotrevealer.lua#L50-L66)

## 月风暴节点图标

- 月风暴管理器更换节点时，先清旧节点，再传入新节点列表。每个节点各自在拓扑的 `cent` 生成一个标记。组件另写节点网络数组并发风暴事件，位置、风暴效果与地图图标分属不同路径。[管理器换区](../../../raw/current/scripts/components/moonstormmanager.lua#L377-L385) [节点网络字段](../../../raw/current/scripts/components/moonstorms.lua#L18-L25) [生成与事件](../../../raw/current/scripts/components/moonstorms.lua#L109-L128)
- 两注册的主模拟工厂都在零延时创建 `globalmapicon` 跟踪标记，采用雾上代理且没有单独接收者或标签限制。每 `4/30` 秒同步更换近处标记和代理的图标。默认贴图编号 0，内部序号初始化成 1，第一次轮换改成 2，后续对 8 取模。[创建及轮换](../../../raw/current/scripts/prefabs/moonstormmarker.lua#L18-L34) [初始化与返回](../../../raw/current/scripts/prefabs/moonstormmarker.lua#L44-L68) [轮换间隔](../../../raw/current/scripts/tuning.lua#L6261)
- 共享工厂未排标记自删任务。`AddMoonstormNodes` 登记它创建的正常标记，风暴结束或换区时由 `ClearMoonstormNodes` 逐一移除。自行生成调试标记时，调用方需负责清理。已建立的代理监听跟踪目标的 `onremove`，目标移除时也移除代理。[工厂任务](../../../raw/current/scripts/prefabs/moonstormmarker.lua#L59-L68) [登记](../../../raw/current/scripts/components/moonstorms.lua#L114-L123) [换区](../../../raw/current/scripts/components/moonstormmanager.lua#L377-L385) [结束与清空](../../../raw/current/scripts/components/moonstorms.lua#L130-L142) [代理清理](../../../raw/current/scripts/prefabs/globalmapicon.lua#L10-L29)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | Wiki／源码入口及证据 |
|---|---|---|
| `reticule`、`maxrange` | 魔杖与沃拓克斯设置选点回调，从场景焦点读取范围 | [魔杖](../../../raw/current/scripts/prefabs/staff_common.lua#L525-L535) [沃拓克斯](../../../raw/current/scripts/prefabs/wortox.lua#L508-L510) [同步字段](../../../raw/current/scripts/prefabs/blinkfocus_marker.lua#L19-L24) |
| `treasuremarked`、藏宝标记增删事件 | 水下宿主组件管开启、关闭和存读，世界组件统计当前标记 | [宿主组件，Wiki 待建](../../../raw/current/scripts/components/treasuremarked.lua#L7-L35) [管理器，Wiki 待建](../../../raw/current/scripts/components/messagebottlemanager.lua#L148-L171) |
| `moonstorms`、`globalmapicon` | 组件维护节点列表和标记实体；代理按标记坐标为其他玩家提供图标 | [[reference/components/moonstorms#关键接口]] [生成与撤销](../../../raw/current/scripts/components/moonstorms.lua#L109-L142)；[[reference/prefabs/runtime-global-map-icons#基础图标绑定与查询]] [代理建立](../../../raw/current/scripts/prefabs/moonstormmarker.lua#L27-L34) |

## 验证记录

- 源码审阅：2026-11-29，Steam build 26797476。核验四注册、生成调用、用途与接收范围、藏宝计数与存读、风暴图标更新与显式清理。未核验引擎图标裁剪、宿主直接移除时引擎父挂的清理，以及调试注册单独加载时的资产可用性。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/effects-and-markers-index]]。
