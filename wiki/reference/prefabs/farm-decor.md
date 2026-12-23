---
title: "旧农场装饰（farm_decor 的 15 个注册）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "按注册查旧农场的岩石、栅栏柱、木枝和标牌。涵盖普通、烧毁及放置预览；装饰表只在未注册的一档农场对应的普通布局中选用 signright。"
aliases: ["farm_decor", "farmrock", "farmrocktall", "farmrockflat", "stick", "stickright", "stickleft", "signleft", "fencepost", "fencepostright", "signright", "burntstickleft", "burntstick", "burntfencepostright", "burntfencepost", "burntstickright", "旧农场装饰", "旧农场放置预览装饰", "旧农场烧毁装饰"]
tags: [prefab, fx, server-client]
dst_build: "steam-buildid:27519578"
sources: [prefabs/farm_decor.lua, prefabs/farmplot.lua, prefabs/world.lua, prefabutil.lua, components/placer.lua, components/burnable.lua, standardcomponents.lua, entityscript.lua, gamelogic.lua, recipes.lua, debugkeys.lua, map/layouts.lua, map/static_layouts/teleportato_potato_layout.lua, languages/chinese_s.po]
reliability: verified
validation: source-reviewed
status: active
---

# 旧农场装饰（farm_decor 的 15 个注册）

## 快速判断

- 旧农场的岩石、栅栏柱、木枝和标牌共用一个非联网的装饰工厂。基础农场 `slow_farmplot` 使用二档装饰，改良农场 `fast_farmplot` 使用三档装饰；本体在非专服端按本档和烧毁状态生成。放置器预览复用本档普通装饰的表。[装饰工厂](../../../raw/current/scripts/prefabs/farm_decor.lua#L8-L31)、[档位注册](../../../raw/current/scripts/prefabs/farmplot.lua#L375-L379)、[本体路径](../../../raw/current/scripts/prefabs/farmplot.lua#L297-L312)、[预览路径](../../../raw/current/scripts/prefabs/farmplot.lua#L354-L372)
- `signright` 已注册，且列在农场依赖表。装饰表只在一档普通布局选用它；该档本体的返回项被注释，现有预览接二档和三档。[依赖表](../../../raw/current/scripts/prefabs/farmplot.lua#L24-L26)、[一档布局](../../../raw/current/scripts/prefabs/farmplot.lua#L80-L84)、[实际返回](../../../raw/current/scripts/prefabs/farmplot.lua#L375-L379)

## 注册与构造

`item(name, bankname, buildname, animname, tag)` 返回 `Prefab`，各变体都创建 Transform／AnimState，加 `DECOR`，设 `persists = false` 并使用 `farm_decor` bank/build。只有调用签名传入 `NOCLICK` 的变体在工厂加该标签。下表数量按该档布局中实际参与循环的偏移数组计，预览只用普通列，烧毁列只用于本体。[工厂](../../../raw/current/scripts/prefabs/farm_decor.lua#L8-L31)、[依赖表](../../../raw/current/scripts/prefabs/farmplot.lua#L12-L31)、[生成循环](../../../raw/current/scripts/prefabs/farmplot.lua#L207-L222)、[预览循环](../../../raw/current/scripts/prefabs/farmplot.lua#L354-L372)

### 岩石

| 注册名 | 动画／工厂 `NOCLICK` | 普通／烧毁布局及证据 |
|---|---|---|
| `farmrock` | `1`／无 | 改良农场普通 7 个。[注册](../../../raw/current/scripts/prefabs/farm_decor.lua#L34-L36)、[布局](../../../raw/current/scripts/prefabs/farmplot.lua#L106-L145) |
| `farmrocktall` | `2`／无 | 改良农场普通 6 个。[注册](../../../raw/current/scripts/prefabs/farm_decor.lua#L34-L36)、[布局](../../../raw/current/scripts/prefabs/farmplot.lua#L112-L152) |
| `farmrockflat` | `8`／无 | 改良农场普通 5 个。[注册](../../../raw/current/scripts/prefabs/farm_decor.lua#L34-L36)、[布局](../../../raw/current/scripts/prefabs/farmplot.lua#L113-L139) |

### 栅栏柱

| 注册名 | 动画／工厂 `NOCLICK` | 普通／烧毁布局及证据 |
|---|---|---|
| `fencepost` | `5`／无 | 改良农场普通 3 个。[注册](../../../raw/current/scripts/prefabs/farm_decor.lua#L41-L42)、[布局](../../../raw/current/scripts/prefabs/farmplot.lua#L155-L166) |
| `fencepostright` | `9`／无 | 改良农场普通 2 个。[注册](../../../raw/current/scripts/prefabs/farm_decor.lua#L41-L42)、[布局](../../../raw/current/scripts/prefabs/farmplot.lua#L155-L166) |
| `burntfencepost` | `14`／无 | 改良农场烧毁 1 个，另两个偏移为注释。[注册](../../../raw/current/scripts/prefabs/farm_decor.lua#L46-L48)、[布局](../../../raw/current/scripts/prefabs/farmplot.lua#L191-L204) |
| `burntfencepostright` | `13`／无 | 改良农场烧毁 2 个。[注册](../../../raw/current/scripts/prefabs/farm_decor.lua#L46-L48)、[布局](../../../raw/current/scripts/prefabs/farmplot.lua#L191-L204) |

### 木枝

| 注册名 | 动画／工厂 `NOCLICK` | 普通／烧毁布局及证据 |
|---|---|---|
| `stick` | `3`／有 | 基础农场普通 2 个。[注册](../../../raw/current/scripts/prefabs/farm_decor.lua#L37-L39)、[布局](../../../raw/current/scripts/prefabs/farmplot.lua#L84-L101) |
| `stickleft` | `7`／有 | 基础农场普通 2 个。[注册](../../../raw/current/scripts/prefabs/farm_decor.lua#L37-L39)、[布局](../../../raw/current/scripts/prefabs/farmplot.lua#L84-L101) |
| `stickright` | `6`／有 | 基础农场普通 3 个。[注册](../../../raw/current/scripts/prefabs/farm_decor.lua#L37-L39)、[布局](../../../raw/current/scripts/prefabs/farmplot.lua#L84-L101) |
| `burntstick` | `12`／有 | 基础农场烧毁 2 个。[注册](../../../raw/current/scripts/prefabs/farm_decor.lua#L44-L48)、[布局](../../../raw/current/scripts/prefabs/farmplot.lua#L172-L189) |
| `burntstickleft` | `11`／有 | 基础农场烧毁 2 个。[注册](../../../raw/current/scripts/prefabs/farm_decor.lua#L44-L48)、[布局](../../../raw/current/scripts/prefabs/farmplot.lua#L172-L189) |
| `burntstickright` | `15`／有 | 基础农场烧毁 1 个，另两个偏移为注释。[注册](../../../raw/current/scripts/prefabs/farm_decor.lua#L44-L48)、[布局](../../../raw/current/scripts/prefabs/farmplot.lua#L172-L189) |

### 标牌

| 注册名 | 动画／工厂 `NOCLICK` | 普通／烧毁布局及证据 |
|---|---|---|
| `signleft` | `4`／有 | 基础农场、改良农场普通各 1 个。[注册](../../../raw/current/scripts/prefabs/farm_decor.lua#L40-L43)、[布局](../../../raw/current/scripts/prefabs/farmplot.lua#L100-L106) |
| `signright` | `10`／有 | 一档普通表有 1 个偏移，当前本体和预览注册只消费二档或三档。[注册](../../../raw/current/scripts/prefabs/farm_decor.lua#L40-L43)、[布局](../../../raw/current/scripts/prefabs/farmplot.lua#L80-L84)、[实际返回](../../../raw/current/scripts/prefabs/farmplot.lua#L375-L379) |

## 生成与切换

### 农场本体

- `plot(level)` 在非专服端初始化 `inst.decor` 并 `RefreshDecor(inst, false)`。刷新先逐件 `Remove()` 并取出旧装饰，再从当前表的每个键 `SpawnPrefab(item_name)`，将实体父节点设为农场、按原偏移定位并记入 `inst.decor`。该分支服务本地主机、远端画面，专服跳过装饰生成。[构造分支](../../../raw/current/scripts/prefabs/farmplot.lua#L297-L312)、[刷新](../../../raw/current/scripts/prefabs/farmplot.lua#L207-L222)
- 结构烧尽的 `DefaultBurntStructureFn` 推 `burntup`，本体令 `_burnt` net 布尔为真，非专服主机直接刷新，远端通过 `burntdirty` 消费当前真值。存档记录的是本体正在燃烧或已烧毁的状态；载入 `data.burnt` 时直接调用 `burnable.onburnt`，因此按同一烧毁链重建装饰。烧毁表只生成当前档登记的焦枝或焦柱。[结构回调绑定](../../../raw/current/scripts/standardcomponents.lua#L190-L199)、[烧毁通知](../../../raw/current/scripts/standardcomponents.lua#L52-L58)、[装饰回调](../../../raw/current/scripts/prefabs/farmplot.lua#L224-L233)、[存读档](../../../raw/current/scripts/prefabs/farmplot.lua#L243-L253)、[宿主接线](../../../raw/current/scripts/prefabs/farmplot.lua#L297-L325)
- 旧实体组键 `farmplot`、`farmplot2`、`farmplot3` 可由 `PopulateWorld` 补成对应基础、改良农场的注册名，记录已有显式 `v.prefab` 时保留该值。调试基地直接生成两种旧农场；旧结构的配方入口登记为拆解。更多本体入口见 [[reference/prefabs/legacy-farm-plots#实际入口]]。[替换表](../../../raw/current/scripts/gamelogic.lua#L348-L356)、[应用顺序](../../../raw/current/scripts/gamelogic.lua#L613-L620)、[调试生成](../../../raw/current/scripts/debugkeys.lua#L552-L581)、[拆解配方](../../../raw/current/scripts/recipes.lua#L1715-L1718)

### 放置预览

两种 `MakePlacer` 把 `placerdecor(level)` 作为构造末尾的 `postinit_fn`。预览按普通布局生成各装饰，另加 `CLASSIFIED`、`NOCLICK`、`placer`，关闭睡眠，父接预览实体并以相对坐标放置。`placer:LinkEntity` 将实体登记到 `linked`，跟随预览的显隐和红／绿着色。[实际注册](../../../raw/current/scripts/prefabs/farmplot.lua#L375-L379)、[预览构造](../../../raw/current/scripts/prefabutil.lua#L53-L64)、[预览装饰](../../../raw/current/scripts/prefabs/farmplot.lua#L354-L372)、[登记](../../../raw/current/scripts/components/placer.lua#L208-L213)、[显隐着色](../../../raw/current/scripts/components/placer.lua#L537-L574)

## 关联机制导航

| 类型／对象 | 用途与条件 | Wiki／源码入口及证据 |
|---|---|---|
| 上游 Prefab：`slow_farmplot`／`fast_farmplot` | 二档与三档本体，给装饰提供父实体、相对偏移和烧毁状态 | [[reference/prefabs/legacy-farm-plots#关联机制导航]]、[本体工厂](../../../raw/current/scripts/prefabs/farmplot.lua#L297-L325) |
| 上游 Prefab／组件：两种 `_farmplot_placer` 与 `placer` | 各自复用对应普通表；`placer.linked` 用于显示反馈 | [[reference/prefabs/legacy-farm-plots#关联机制导航]]、[装饰接线](../../../raw/current/scripts/prefabs/farmplot.lua#L354-L379)、[显隐着色](../../../raw/current/scripts/components/placer.lua#L537-L574) |
| 资源：`anim/farm_decor.zip` | 工厂从相同 bank/build 取编号动画 | [资源声明](../../../raw/current/scripts/prefabs/farm_decor.lua#L1-L6)、[动画设置](../../../raw/current/scripts/prefabs/farm_decor.lua#L22-L24) |

## 常见陷阱与限制

- 本体的 `inst.decor` 和预览的 `placer.linked` 是两个不同的 Lua 列表。切换本体装饰时有逐件移除；删除整个本体或预览时，所核 Lua 路径只见 `SetParent(inst.entity)` 的引擎父接，未见两路径登记到 `EntityScript.children` 或显式遍历列表删除。整机删除后的引擎侧装饰处置待实测。[本体刷新](../../../raw/current/scripts/prefabs/farmplot.lua#L207-L222)、[锤拆本体](../../../raw/current/scripts/prefabs/farmplot.lua#L38-L52)、[预览装饰](../../../raw/current/scripts/prefabs/farmplot.lua#L354-L372)、[placer 移除](../../../raw/current/scripts/components/placer.lua#L29-L41)、[Lua 子对象清理](../../../raw/current/scripts/entityscript.lua#L1787-L1804)
- 地图脚本中的 `TeleportatoPotatoLayout` 有 `farmplot` 布局记录。当前 `scripts/map` 精确查询仅定位到布局定义，默认世界选择该布局的条件及其实际复现未核实；旧存档兼容映射也不能补作 `signright` 的放置证据。[布局登记](../../../raw/current/scripts/map/layouts.lua#L691)、[布局记录](../../../raw/current/scripts/map/static_layouts/teleportato_potato_layout.lua#L85-L96)、[存档映射](../../../raw/current/scripts/gamelogic.lua#L348-L356)

## 验证记录

- 源码审阅：2026-11-28，Steam build 26797476。核验 15 项实际注册、普通与烧毁布局和生成循环、预览、旧档入口。简中词条有「基础农场」和「改良农场」；装饰自身未定位对应 `NAMES` 键。[基础农场](../../../raw/current/scripts/languages/chinese_s.po#L352429-L352432)、[改良农场](../../../raw/current/scripts/languages/chinese_s.po#L345399-L345402)
- 未覆盖：`signright` 的原版运行时生成入口、默认世界布局选择、引擎父实体整体移除时的装饰处置、动画包内图像。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/farming-and-planting-index|农业、栽种与地皮（暂行索引）]]。
