---
title: "海洋拖网捕鱼器（ocean_trawler）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "海洋拖网捕鱼器套装部署成独立海面设施，按放网状态捕鱼与保鲜，收网、锤拆、烧毁和拆解各有不同结算。"
aliases: ["ocean_trawler", "ocean_trawler_kit", "ocean_trawler_kit_placer", "海洋拖网捕鱼器", "海洋拖网捕鱼器套装", "海洋拖网", "放网收网", "拖网逃鱼", "ocean_trawler_pirate", "ocean_trawler_pirate_kit"]
tags: [prefab, item, building, recipe, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/ocean_trawler.lua", "prefabutil.lua", "components/deployable.lua", "components/locomotor.lua", "components/map.lua", "components/lootdropper.lua", "components/oceantrawler.lua", "components/preserver.lua", "components/perishable.lua", "components/schoolspawner.lua", "components/squidspawner.lua", "prefabs/staff_common.lua", "standardcomponents.lua", "simutil.lua", "stategraphs/SGoceantrawler.lua", "stategraphs/SGwilson.lua", "actions.lua", "componentactions.lua", "constants.lua", "containers.lua", "recipe.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "components/playercontroller.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 海洋拖网捕鱼器（ocean_trawler）

## 快速判断

- 职责与适用：海洋拖网捕鱼器套装 `ocean_trawler_kit` 部署成可交互的独立海面设施 `ocean_trawler`，部署检查避开船体。[套装返回](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L179-L181) [海面门禁](../../../raw/current/scripts/components/map.lua#L377-L400)
- 优先使用：收网状态可打开容器，也可从关闭的容器直接右键放网。放网会关闭并锁住容器。捕获算法及调参入口见 [[reference/components/oceantrawler#关键接口]]。[开箱候选](../../../raw/current/scripts/componentactions.lua#L291-L305) [动作候选](../../../raw/current/scripts/componentactions.lua#L645-L657) [放网](../../../raw/current/scripts/components/oceantrawler.lua#L113-L125)
- 重要副作用：收网和设施锤毁都会结算仍在溢出表里的鱼。逃鱼会清掉该表与容器内容，收网后可手动修复。[收网](../../../raw/current/scripts/components/oceantrawler.lua#L176-L209) [逃逸](../../../raw/current/scripts/components/oceantrawler.lua#L231-L259) [锤毁](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L33-L53)
- 修改边界：客户端可读动作标签与复制的容器状态，捕鱼、库存、保鲜与掉落由主模拟结算。套装的放置预览和设施本体分别构造。[标签与分界](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L113-L163) [预览注册](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L179-L181)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `ocean_trawler_kit` | `MakeDeployableKitItem`，套装两端启用 `floater`，主模拟加入库存与部署等组件 | 简中「海洋拖网捕鱼器套装」。配方 `TECH.SEAFARING_ONE`，木板 2、绳子 2、蜘蛛丝 6。未传堆叠上限，工厂未为它添加 `stackable`。[名称](../../../raw/current/scripts/languages/chinese_s.po#L349405-L349407) [配方](../../../raw/current/scripts/recipes.lua#L631) [包装](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L179-L181) [工厂](../../../raw/current/scripts/prefabutil.lua#L76-L145) |
| `ocean_trawler` | 原版 `fn` 创建联网海面障碍及动画、小地图图标，主模拟接容器、捕鱼、锤拆、燃烧和状态图 | 简中「海洋拖网捕鱼器」。初始地图图标 `ocean_trawler.png`，放网后由组件改为 `ocean_trawler_down.png`。[名称](../../../raw/current/scripts/languages/chinese_s.po#L349400-L349402) [宿主工厂](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L99-L177) [切换](../../../raw/current/scripts/components/oceantrawler.lua#L113-L125) |
| `ocean_trawler_kit_placer` | `MakePlacer` 以 `ocean_trawler` bank／build 的 `idle` 做本地预览 | 最后一个实参 2.8 写入 `placer.offset`，与委托给套装 `deployable` 的部署间距分开配置。[调用](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L179-L181) [预览工厂](../../../raw/current/scripts/prefabutil.lua#L31-L47) |

### 白骨拖网渔船皮肤

Steam build 26797476 的两个 `CreatePrefabSkin` 注册均为 `type = "item"`。

| 皮肤注册 | `base_prefab` | 简中名 | 皮肤配置与证据 |
|---|---|---|---|
| `ocean_trawler_pirate` | `ocean_trawler` | [白骨拖网渔船](../../../raw/current/scripts/languages/chinese_s.po#L405050-L405052) | 海面设施皮肤，`granted_items` 列出 `ocean_trawler_pirate_kit`。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L9119-L9129) [清单](../../../raw/current/scripts/prefabskins.lua#L1405-L1408) |
| `ocean_trawler_pirate_kit` | `ocean_trawler_kit` | [白骨拖网渔船](../../../raw/current/scripts/languages/chinese_s.po#L405055-L405057) | 库存套装皮肤，`build_name_override` 指向 `ocean_trawler_pirate`。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L9131-L9141) [清单](../../../raw/current/scripts/prefabskins.lua#L1409-L1412) |

- 套装初始化把 `ocean_trawler_pirate` 同时用作动画 build 与 `linked_skinname`，库存图标名取 `GetSkinName()`。玩家控制器用套装动画的皮肤 build 生成放置预览。设施皮肤初始化固定使用原版 `water_shadow` 符号，并在本地预览或主模拟本体上套用皮肤 build。[套装与设施换皮](../../../raw/current/scripts/prefabskin.lua#L710-L734) [预览读取](../../../raw/current/scripts/components/playercontroller.lua#L2906-L2918)
- 从船上瞄准时仍走下节的海面部署检查。通过检查后，默认部署回调用 `linked_skinname` 和 `skin_id` 生成 `ocean_trawler`，把设施放到目标海面点，触发 `onbuilt`，再移除库存套装。[套装部署配置](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L179-L181) [海面门禁](../../../raw/current/scripts/components/map.lua#L377-L400) [部署回调](../../../raw/current/scripts/prefabutil.lua#L67-L74)

## 部署与网态

- **部署检查与换实体。** 套装设置 `DEPLOYMODE.WATER`、`DEPLOYSPACING.MEDIUM`（半径参数 1）。`CanDeploy` 转海面检查，额外带离岸、离船各 0.2；地图侧先拒绝无效地块和与平台半径相交的点，再检查空位与水面。从陆地或船上瞄准不可通行的海面等触发加距分支时，套装的 `usedeployspacingasoffset` 让 `ExtraDeployDist` 返回间距半径 1 加 `extra_deploy_distance` 的默认值 1。合计 2 是加到已有动作到达距离上的增量，部署位置仍为传入目标点。主模拟调用包装工厂的默认 `ondeploy`，产物创建成功后放到点位、推送 `onbuilt` 让设施进入 `place`，再移除套装。[间距配置](../../../raw/current/scripts/prefabutil.lua#L137-L145) [校验入口](../../../raw/current/scripts/components/deployable.lua#L104-L122) [间距](../../../raw/current/scripts/constants.lua#L2253-L2262) [地图检查](../../../raw/current/scripts/components/map.lua#L377-L400) [加距条件与计算](../../../raw/current/scripts/actions.lua#L166-L210) [动作接线](../../../raw/current/scripts/actions.lua#L407) [到达距离叠加](../../../raw/current/scripts/components/locomotor.lua#L1160-L1174) [部署执行](../../../raw/current/scripts/actions.lua#L1608-L1638) [换实体](../../../raw/current/scripts/prefabutil.lua#L67-L74) [建成处理](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L29-L31)
- **收网开箱、放网锁箱。** 容器四格，不接收堆叠，物品筛选接受 `cookable` 或 `oceanfish` 标签。设施未着火／未烧焦时，右键根据 `trawler_lowered` 提供放网或收网。放网标记状态、切换 SG 和小地图图标、禁止打开并关闭容器；收网恢复打开权限，抛出仍在表里的溢出鱼，再刷新网面符号。逃逸且已收网时左键提供修网，实际回调清除逃逸标记并刷新外观，未扣除材料。[容器](../../../raw/current/scripts/containers.lua#L1858-L1880) [开箱门禁](../../../raw/current/scripts/componentactions.lua#L291-L305) [动作选择](../../../raw/current/scripts/componentactions.lua#L645-L657) [动作执行](../../../raw/current/scripts/actions.lua#L5124-L5144) [放网](../../../raw/current/scripts/components/oceantrawler.lua#L113-L125) [收与修](../../../raw/current/scripts/components/oceantrawler.lua#L176-L209)
- **捕获入箱与保鲜。** 有容器、已放网且未逃逸时，醒着的检查从半径 2.5 内筛可见且符合标签和存活条件的海鱼，选中鱼有基础 0.125 捕获概率。饵须可食、匹配当次鱼种食性且不带 `oceanfish` 标签，默认把概率乘 2，命中后移除匹配饵，再根据剩余槽位放入 `<鱼>_inv` 或记溢出。休眠补算另外需要世界 `schoolspawner` 在点位给出鱼种，按经过时长除以构造时取得的 `sleepcheckperiod`（默认 `TUNING.SEG_TIME`）向下取整为次数，基础每次概率 0.0625 再乘海面占比、邻近拖网均摊系数与饵倍率。放网时仅给容器内带 `fish` 标签的物品提供 0.1 腐烂速率倍率，其余情况由 `preserver` 回落到 1。[捕获参数](../../../raw/current/scripts/components/oceantrawler.lua#L24-L43) [捕获筛选](../../../raw/current/scripts/components/oceantrawler.lua#L383-L423) [可见性](../../../raw/current/scripts/simutil.lua#L31-L41) [饵匹配](../../../raw/current/scripts/components/oceantrawler.lua#L136-L160) [入箱](../../../raw/current/scripts/components/oceantrawler.lua#L282-L303) [休眠补算](../../../raw/current/scripts/components/oceantrawler.lua#L308-L338) [保鲜配置](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L90-L97) [倍率](../../../raw/current/scripts/tuning.lua#L6112-L6113) [回落](../../../raw/current/scripts/components/preserver.lua#L8-L14) [新鲜度消费](../../../raw/current/scripts/components/perishable.lua#L66-L68)
- **满载时的生物生成倍率。** 被生成器选中的拖网已放网且容器存在并满载时，返回默认倍率 2，否则返回 1。`schoolspawner` 成功生成鱼群后且生成点为涌浪或粗糙海域时，把倍率用于一角鲸（`gnarwail`）和岩石大白鲨（`shark`）的生成尝试。`squidspawner` 则用倍率乘鱿鱼（`squid`）的初始生成概率，随后还按鱼量、月相、时段和数量门禁处理。[倍率门禁](../../../raw/current/scripts/components/oceantrawler.lua#L128-L134) [默认值](../../../raw/current/scripts/tuning.lua#L6112-L6113) [鱼群后续尝试](../../../raw/current/scripts/components/schoolspawner.lua#L243-L253) [一角鲸与岩石大白鲨生成](../../../raw/current/scripts/components/schoolspawner.lua#L41-L77) [鱿鱼生成概率](../../../raw/current/scripts/components/squidspawner.lua#L68-L95) [鱿鱼实体](../../../raw/current/scripts/components/squidspawner.lua#L44-L48) [一角鲸译名](../../../raw/current/scripts/languages/chinese_s.po#L346085-L346087) [岩石大白鲨译名](../../../raw/current/scripts/languages/chinese_s.po#L352095-L352097) [鱿鱼译名](../../../raw/current/scripts/languages/chinese_s.po#L352755-L352757)

## 移除与恢复

| 入口 | 实际处理与边界 |
|---|---|
| 锤拆／`death` 事件 | 初始 3 次锤击工作量。锤到底先 `DropLoot`，读取设施自己的拆解配方做锤拆比例退料（未焦木板 1／绳子 1／蜘蛛丝 3），再走 `ondeath`：木制坍塌效果、设施所在点落容器内容、抛仍存在的溢出鱼、移除设施。单独 `death` 监听从 `ondeath` 开始，未执行锤拆返料调用。[宿主工作量](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L139-L163) [回调](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L33-L53) [默认返料启用](../../../raw/current/scripts/components/lootdropper.lua#L1-L19) [配方索引](../../../raw/current/scripts/recipes.lua#L1664) [配方构造](../../../raw/current/scripts/recipe.lua#L170-L179) [返料来源](../../../raw/current/scripts/components/lootdropper.lua#L236-L254) [比例与取整](../../../raw/current/scripts/components/lootdropper.lua#L134-L160) [默认值](../../../raw/current/scripts/tuning.lua#L155-L156) |
| 烧毁 | 先逐槽读取带 `lootdropper` 的内容物并生成它们的 `GenerateLoot()` 结果，再执行通用烧焦处理。后者把原容器内容掉出、关箱并移除容器，同时改为 1 次锤击工作量。烧焦回调本身未释放溢出鱼，随后锤毁仍走宿主的 `ReleaseOverflowFish`；捕鱼查询则被已无容器的条件挡住。[烧毁回调](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L55-L73) [缺容器不捕鱼](../../../raw/current/scripts/components/oceantrawler.lua#L389-L393) [通用烧焦](../../../raw/current/scripts/standardcomponents.lua#L52-L84) [锤毁](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L33-L53) |
| 拆解法杖 | 对原版未加折损的设施使用拆解配方，材料原量 2／2／6，倒出实际容器内容，再按法杖路径移除。宿主没有 `ondeconstructstructure` 释放溢出鱼的监听，法杖路径与锤拆的溢出结算有别。[拆解配方](../../../raw/current/scripts/recipes.lua#L1664) [法杖材料和容器](../../../raw/current/scripts/prefabs/staff_common.lua#L637-L682) [法杖事件和移除](../../../raw/current/scripts/prefabs/staff_common.lua#L736-L745) [宿主事件装配](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L137-L177) |
| 存读档 | 宿主记下已烧焦或正在燃烧的情形，读档将其交烧焦回调；组件独立保存网态、休眠累计、溢出列表和逃逸状态，读到放网则调用 `Lower()` 重建放网接线，并恢复逃逸标签。[宿主](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L9-L19) [组件](../../../raw/current/scripts/components/oceantrawler.lua#L63-L95) |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`floater`、`inventoryitem`、`inspectable`、`deployable` | 包装工厂提供漂浮、拾取、检视与海面部署 | 套装；`floater` 在端分界前，其余为主模拟 | [[reference/components/deployable]]；[工厂](../../../raw/current/scripts/prefabutil.lua#L76-L145)、[漂浮 helper](../../../raw/current/scripts/standardcomponents.lua#L1565-L1580) |
| 组件：`burnable`、`propagator`、`fuel`、`hauntable` | 套装小物件燃烧传播与 `LARGE_FUEL`，作祟走抛掷；设施用大型燃烧与传播，作祟回调返回 false，不推进锤拆 | 主模拟；设施通过 `SetOnBurntFn` 接自定义烧毁 | [套装](../../../raw/current/scripts/prefabutil.lua#L120-L163)、[套装配置](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L180)、[设施](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L165-L169)、[作祟抛掷](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |
| 组件：`container`、`oceantrawler`、`timer`、`preserver` | 装鱼、处理捕鱼与网态、保鲜。容器打开／关闭回调各自播放音效；`timer` 由拖网组件加入 | 设施主模拟，容器动作读 replica；初始收网 | [[reference/components/oceantrawler]]；[宿主](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L137-L163)、[开关音效](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L21-L27)、[timer 与网面监听](../../../raw/current/scripts/components/oceantrawler.lua#L24-L49)、[容器动作](../../../raw/current/scripts/componentactions.lua#L291-L305) |
| 组件：`inspectable`、`lootdropper`、`workable` | 检视状态（逃逸优先于有货）、掉落与锤击；受击走 `hit` | 设施主模拟 | [检视](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L75-L88)、[安装](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L146-L163) |
| 组件：`placer`；SG：`SGoceantrawler` | 预览由 `MakePlacer` 构造；设施 SG 接部署、锤击、收放及捕获动画 | 预览为本地实体；设施 SG 在主模拟安装 | [placer 工厂](../../../raw/current/scripts/prefabutil.lua#L1-L64)、[设施接线](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L137-L163)、[SG 状态定义，Wiki 待建](../../../raw/current/scripts/stategraphs/SGoceantrawler.lua#L28-L154) |
| 数据：`overriderowaction`、`trawler_lowered`、`trawler_fish_escaped` | 划桨候选避让近处拖网交互，网态标签参与翻找、收放与修复候选 | 设施；避让会比较玩家／船与目标距离 | [初始标签](../../../raw/current/scripts/prefabs/ocean_trawler.lua#L115-L119)、[划桨检查](../../../raw/current/scripts/componentactions.lua#L103-L120)、[翻找](../../../raw/current/scripts/componentactions.lua#L296-L305)、[网态动作](../../../raw/current/scripts/componentactions.lua#L645-L657) |

## 常见陷阱与限制

- 操作入口优先复用原版动作候选与组件方法。收放和修网动作用同一距离配置 2.8，角色状态图以短动作收放、长动作修网；动作回调只查目标组件便调用方法，返回 `true` 本身不能证明选点、着火或网态门禁已重新通过。[距离](../../../raw/current/scripts/actions.lua#L599-L601) [角色 SG](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1507-L1509) [候选](../../../raw/current/scripts/componentactions.lua#L645-L657) [执行](../../../raw/current/scripts/actions.lua#L5124-L5144)
- 溢出不是额外可翻找的容器槽。满箱后每次添鱼用溢出条数乘 0.2 做逃逸判定；命中就清空容器与溢出表并标记逃逸。此后收网只释放当时仍存的条目，须先收网再经交互修复，才可继续原版捕鱼循环。[溢出判定](../../../raw/current/scripts/components/oceantrawler.lua#L231-L259) [入箱分支](../../../raw/current/scripts/components/oceantrawler.lua#L282-L303) [收修](../../../raw/current/scripts/components/oceantrawler.lua#L176-L209) [交互条件](../../../raw/current/scripts/componentactions.lua#L645-L657)

## 验证记录

- 整页基线 Steam build 26474873。Steam build 26797476 局部核对白骨拖网渔船的注册、归属、简中键、库存图标名、放置预览与部署换实体。未检查皮肤资源实物。
- 源码审阅：2026-11-18，Steam build 26474873。核对三注册、中文名、配方、海面部署与动作到达加距、开箱和收放／修复动作、饵料和捕获分支、满载倍率的生成尝试、掉落、燃烧及存读档。未展开鱼种权重表、皮肤资源内容、引擎碰撞与地图查询实现。
- 游戏运行：未运行。交互距离、门禁边界与捕获／逃逸体感未实测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/boats-sailing-index|船体、航海设施与信号（暂行索引）]]。
