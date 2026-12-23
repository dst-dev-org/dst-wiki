---
title: "隐士迁居套装（hermitcrab_relocation_kit）"
created: "2026-11-17"
updated: "2026-12-20"
type: prefab
summary: "把珍珠婆婆整座小岛家园搬到新地点的一次性部署件：11 类登记实体（三类标记、五种房体形态、寄居蟹、腊肠架、蜂箱）按内置蓝图整体传送，部署旋转角只变换平面占位偏移，各实体最终朝向仍取蓝图第三位的原值；管理器存在且有已登记对象时才发生传送。"
aliases: ["hermitcrab_relocation_kit", "hermitcrab_relocation_kit_placer", "隐士迁居套装", "寄居蟹搬家工具", "迁居套装", "珍珠搬家"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/hermitcrab_relocation_kit.lua", "components/hermitcrab_relocation_manager.lua", "prefabs/hermitcrab.lua", "components/wagpunk_arena_manager.lua", "componentutil.lua", "prefabutil.lua", "recipes.lua", "languages/chinese_s.po", "prefabs/forest.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 隐士迁居套装（hermitcrab_relocation_kit）

## 快速判断

- 职责与适用：部署即拆除本体、把蓝图内登记的婆婆家园实体交给世界级 `hermitcrab_relocation_manager` 整体传送；自带 placer 预览 11 类实体的占位与有效性着色。适合抄"多实体组合蓝图 + 部署期旋转 + 管理器接管"的组装。[注册与 placer](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L365-L366)
- 优先使用：查部署门禁看[部署门禁](#部署门禁)；查蓝图内容与旋转变换看[蓝图与朝向](#蓝图与朝向)；查传送排程看[传送接管](#传送接管)；查获取看[获取](#获取)。
- 重要副作用：部署成功后本体 `Remove()`；传送结束时世界推 `ms_hermitcrab_relocated`（房屋据事件重估装饰分启用）。[部署](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L134-L153)、[结束事件](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L207-L211)
- 修改边界：婆婆实体登记（`ms_register_pearl_entity` 等）、装饰分与房屋建造链不展开；placer 的网格绘制 helper 只列入口。未运行游戏。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `hermitcrab_relocation_kit` | `fn`：公共端 Transform/AnimState/Network＋`MakeInventoryPhysics`、bank/build `hermitcrab_relocation_kit` 动画 `idle`、浮水 med、标签 `deploykititem`＋`usedeployspacingasoffset`、暴露 `PEARLSETPIECE_KIT` 与 `_custom_candeploy_fn` → 主模拟 `inspectable`＋`inventoryitem`＋`deployable`（`DEPLOYMODE.CUSTOM`，`ondeploy` 覆写） | 物品本体；蓝图常量与 placer 共用文件级表。[工厂](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L155-L195) |
| `hermitcrab_relocation_kit_placer` | `MakePlacer(name, nil…, 90, nil, PlacerPostinit)`：固定相机偏移 90，postinit 注入 `placervisuals`／`onupdatetransform`／`oncanbuild`／`oncannotbuild` | 纯预览实体：注释明确"placer 是可视化件，模组要改蓝图请改 kit 本身"——postinit 读的是文件级 `PEARLSETPIECE_KIT` 而非 `inst.PEARLSETPIECE_KIT`。[placer](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L326-L362)、[MakePlacer](../../../raw/current/scripts/prefabutil.lua#L1-L14) |

## 蓝图与朝向

`PEARLSETPIECE_KIT`（文件级常量）列出 11 类实体的相对偏移：`hermitcrab_marker`（岛心标记 1）、`hermitcrab_lure_marker`（水芽球标记 1）、`hermitcrab_marker_fishing`（钓鱼标记 16）、`hermithouse2`／`hermithouse`／`hermithouse_construction1~3`（房体五形态各 1，同点叠放——管理器按现有形态搬）、`hermitcrab`（婆婆本体偏移 2.5）、`meatrack_hermit`（腊肠架 6）、`beebox_hermit`（蜂箱 1）。每条记录是 `[x偏移, z偏移, 旋转角]` 三元组，**当前蓝图所有旋转角都是 0**。[蓝图](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L9-L63)

- **部署期旋转只转平面偏移**：`ondeploy` 按部署旋转角（`-rotation * DEGREES`）对每条记录只重写 `[1]`（x）与 `[2]`（z）两个分量，**第三位旋转角原样保留**，再把变换后的整套数据交给管理器——蓝图以"北向"书写，落点方向随部署角度。各实体的**最终朝向**是另一回事：管理器从记录 `[3]` 取角并原样 `SetRotation`，不加部署角——部署角从 0 改到 90 时，房体周围的点跟着转 90，蓝图里的单体朝向角仍是原值（本蓝图全 0，即实体保持蓝图默认朝向）。[ondeploy 只写第 1、2 项](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L134-L149)、[管理器按第 3 项取角](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L295-L305)、[SetRotation 原样](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L237-L249)
- **两份表各有读者**：摆放检查（`CLIENT_CanDeployKit`）与部署（`ondeploy`）读**物品实例表** `inst.PEARLSETPIECE_KIT`（构造时从文件级常量赋值，模组可按实例覆写）；placer 的绘图 postinit 读**文件级常量** `PEARLSETPIECE_KIT`（源码注释明确 placer 是可视化件、模组要改蓝图请改 kit 本身）。[实例表](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L175-L176)、[部署读取](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L139)、[placer 读文件表](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L336)
- **placer 预览**：`OnUpdateTransform` 按同一旋转公式逐点着色（不可用红 `(.75,.25,.25)`／可用绿 `(.25,.75,.25)`；钓鱼点还要 `IsOceanAtPoint`，水芽标记用 `idle_small_x` 红动画）；占位网格经 `GetHermitCrabOccupiedGrid` 画到 `gridplacer_group_outline`。半径表 `PLACER_RADIUS` 与管理器侧副本靠 `[HCRMRCS]` 注释人工同步（源码注释原文）。[预览着色](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L209-L295)、[半径同步注释](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L73-L81)、[管理器副本](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L188-L196)

## 部署门禁

`CLIENT_CanDeployKit`（部署客户端检查，挂 `_custom_candeploy_fn` 供 `DEPLOYMODE.CUSTOM`）逐条判定，全部通过才可放置：

1. 世界必须带 `forest` 标签（洞穴里不可用）。[世界门禁](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L87-L90)
2. **管理器存在时**才检查 `CanPearlMove()`＝`pearlmovingdata == nil`（没有正在进行的搬家），不空闲则拒绝并带 `HERMITCRAB_RELOCATE` 提示键——互斥判定的前提是 `TheWorld.components.hermitcrab_relocation_manager ~= nil`，管理器缺失时这一条整体跳过（同时部署退化为仅摆本体，见[传送接管](#传送接管)）。[搬家互斥](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L91-L94)、[CanPearlMove](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L282-L284)
3. 旋转后的每个落点：不在瓦格斯塔夫竞技场（`IsPointInWagPunkArena`）；有 `PLACER_RADIUS` 的点用 FindEntities 验证空旷（排除 `FX`/`NOCLICK`/`DECOR`/`INLIMBO`/`NOBLOCK`/`player`，部署者自身不算）；钓鱼点必须是海面（`IsOceanAtPoint`），其余点必须是永久地块（`IsLandTile` 且非临时地块，`WORLD_TILES.FARMING_SOIL` 农田例外）。[逐点检查](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L96-L131)、[地块过滤](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L83-L86)

## 传送接管

- **排程**：`SetupTeleportingPearlToSetPieceData` 遍历登记的珍珠实体按蓝图逐个对位（房体 `hermitcrab_fx_tall`、蜂箱/婆婆 `hermitcrab_fx_small`、腊肠架 `hermitcrab_fx_med`），每个实体错峰 0.25 秒×序号＋0~0.25 秒随机延迟；数据（含正在搬的 `movingents`）随世界存档。[排程](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L315-L349)
- **执行**：每实体走"消失（放 FX＋`RemoveFromScene`）→ 落位（`SetPosition`＋按蓝图旋转角 `SetRotation`）→ 出现（落点 `ClearSpotForRequiredPrefabAtXZ` 清障后回场）"三步；婆婆本体传送时 `sg.mem.teleporting` 置位并中断 GOHOME 缓冲动作；全部完成推 `ms_hermitcrab_relocated` 并清 `pearlmovingdata`。[三步传送](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L251-L280)、[清障](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L216-L226)
- **回退路径**：管理器不存在时（如模组移除），`ondeploy` 只把套件本体摆到落点、不发生传送——`else` 分支原样 `SetPosition`；此时门禁第 2 条的互斥检查也被跳过。[回退](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L151-L152)
- **世界组件挂载**：`hermitcrab_relocation_manager` 在 `forest.lua` 主世界构造时添加（仅地表世界）。[挂载](../../../raw/current/scripts/prefabs/forest.lua#L718)

## 获取

- 配方 `hermitcrab_relocation_kit`：饼干切割贝壳 4＋月岩 4，`TECH.LOST` 隐藏配方——不进普通科技栏，由婆婆商店 `craftingstation:LearnItem("hermitcrab_relocation_kit")` 点亮。[配方](../../../raw/current/scripts/recipes.lua#L952)
- 解锁门禁：婆婆商店开张（prototyper `onturnon`）时，若瓦格斯塔夫竞技场流程 `CanPearlShowRelocationItem()`（珍珠已收过有效地图且世界状态越过 `PEARLMOVE` 搬家阶段）且尚未学会，则 `LearnItem` 并播台词。[学习判定](../../../raw/current/scripts/prefabs/hermitcrab.lua#L373-L381)、[竞技场门禁](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L880-L882)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`deployable` | `DEPLOYMODE.CUSTOM`＋自定义 `CLIENT_CanDeployKit`＋`ondeploy` 覆写 | 主模拟执行部署；客户端过滤走 `_custom_candeploy_fn` | [[reference/components/deployable]]；[挂载](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L190-L192) |
| 组件：`placer`（placer 实体） | `MakePlacer` 常规位 + `PlacerPostinit` 注入可视化与可建性回调 | 纯本地预览、`persists=false`、非网络实体 | [[reference/components/placer]]；[postinit](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L326-L362)、[MakePlacer](../../../raw/current/scripts/prefabutil.lua#L1-L14) |
| 关联组件：`hermitcrab_relocation_manager` | 部署后接管整套传送（`SetupTeleportingPearlToSetPieceData`） | 仅地表主机（forest.lua 挂载）；`CanPearlMove` 互斥 | [[reference/components/hermitcrab_relocation_manager]]；[挂载](../../../raw/current/scripts/prefabs/forest.lua#L718) |
| 关联 Prefab：`hermithouse*` 五形态／`meatrack_hermit`／`beebox_hermit`／`hermitcrab`／三类标记 | 被传送的登记实体 | 按 prefab 名逐个对位，缺实体跳过 | [[reference/prefabs/hermithouse|隐士之家五阶段]]；婆婆 NPC 页 Wiki 待建；[对位](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L286-L313) |
| API／数据：`IsInValidHermitCrabDecorArea`／`GetHermitCrabOccupiedGrid` | placer 网格轮廓绘制与占位判定 | componentutil 内定义 | [网格](../../../raw/current/scripts/componentutil.lua#L1880-L1885)、[装饰区](../../../raw/current/scripts/componentutil.lua#L1973-L1979) |
| 资源：`anim/hermitcrab_relocation_kit.zip`＋`hermitcrab_home.zip`＋`meatrack_hermit.zip`＋`bee_box_hermitcrab.zip` | 物品本体与 placer 预览的四种 build | 预览 build 按 `PLACER_VISUALS` 选 | [资产](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L1-L7)、[视觉表](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L64-L72) |

## 常见陷阱与限制

- **蓝图是"目标布局"，不是"生成清单"**：`SetupTeleportingPearlEntityWithSetPieceData` 只搬**已登记存在**的实体，蓝图里同一坐标叠放的五种房体形态按当前实际形态各就各位；某类实体不存在（如婆婆已死）就跳过，不会凭空生成。多实体超出蓝图容量时 staging 分支报错提示。[对位逻辑](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L286-L313)
- **moving 状态是全局互斥（管理器存在时）**：管理器在且 `CanPearlMove()` 为假期间套件不可部署；`ms_hermitcrab_wants_to_teleport` 事件（婆婆侧请求）也只在搬家挂起时才触发执行。[互斥](../../../raw/current/scripts/components/hermitcrab_relocation_manager.lua#L482-L486)
- **半径表两处副本人工同步**：`PLACER_RADIUS` 在套件与 `hermitcrab_relocation_manager` 各有一份，源码用 `[HCRMRCS]` 注释标记同步义务；改蓝图半径必须两处一起改，否则预览与实际清障半径不一致。[两份副本](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L73-L81)
- **洞穴世界不可部署**：门禁要求 `TheWorld:HasTag("forest")`；placer postinit 在洞穴直接返回不建可视化，但物品仍可拿在手里。[洞穴分支](../../../raw/current/scripts/prefabs/hermitcrab_relocation_kit.lua#L329-L331)
- **名称实显"隐士迁居套装"**：派发单工作名"寄居蟹搬家工具"，`STRINGS.NAMES.HERMITCRAB_RELOCATION_KIT` 实显"隐士迁居套装"，工作名留作别名。[po](../../../raw/current/scripts/languages/chinese_s.po#L346599-L346602)

## 验证记录

- 源码审阅：2026-11-19 复检修订，Steam buildid 26474873。实读 `hermitcrab_relocation_kit.lua` 全文（双注册、蓝图含三元组旋转位、门禁、ondeploy 变换、placer）、`hermitcrab_relocation_manager.lua` 全文（排程/三步传送含 `SetRotation`/存档）、`forest.lua` 挂载行、`hermitcrab.lua` 商店学习段、`wagpunk_arena_manager.lua` 门禁函数、`prefabutil.lua` MakePlacer 签名、`componentutil.lua` 网格 helper、配方与 po 名称键；蓝图键数按逐键清点复核，蓝图三元组第三位全 0 按逐行核对。未覆盖：`GetHermitCrabOccupiedGrid` 网格算法内部、`ClearSpotForRequiredPrefabAtXZ` 实现、竞技场 STATES 全流程。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
返回 [[index/reference/prefabs/vault-celestial-hermit-index|宝库、天体、隐士与解锁道具（暂行索引）]]。
