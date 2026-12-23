---
title: "倒挂树屋光晕特效（rabbithouse_yule_glow_fx）"
created: "2026-10-29"
updated: "2026-12-20"
type: prefab
summary: "兔屋“倒挂树屋”皮肤的光晕动画实体：打上皮肤时随宿主生成并父子跟随，AnimState 自发光渲染属性，无 Light 组件。"
aliases: ["rabbithouse_yule_glow_fx", "倒挂树屋特效", "兔屋光晕", "yule glow fx"]
tags: [prefab, fx, lifecycle, server-client]
size_class: simple
dst_build: "steam-buildid:27519578"
sources: ["prefabs/rabbithouse_yule_glow_fx.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "languages/chinese_s.po", "prefabs/rabbithouse.lua", "standardcomponents.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 倒挂树屋光晕特效（rabbithouse_yule_glow_fx）

## 快速判断

- 职责与适用：兔屋（官方名"兔屋"）的"倒挂树屋"皮肤（官方译名）附带的持续光晕动画实体：单个联网动画实体随皮肤宿主生成、SetParent 跟随，工厂无 assets、无组件、无本地粒子。与提灯 FX 族的差别：不区分 held／ground、无 KillFX、生成不经事件协议而是皮肤初始化直接拉起。
- 优先使用：查"倒挂树屋／兔屋光晕"选本页；想要"皮肤自带常驻氛围 FX"范式时本页是最短原版参照。照明注意：SetLightOverride(0.7) 是 AnimState 渲染属性，全文件无 AddLight——不是 Light 组件，不能当作照明光源引用。[工厂](../../../raw/current/scripts/prefabs/rabbithouse_yule_glow_fx.lua#L1-L26)
- 重要副作用：PlayAnimation("idle", true) 显式传循环参数 true；SetFinalOffset(1) 压盖显示；persists=false 不入存档。
- 修改边界：两端均在 SetPristine 后设置 `persists=false`，非主模拟随即返回，主模拟再用 `SetFrame` 随机选取当前动画的起始帧；皮肤 init_fn 的引擎调用点在脚本外，双端实际调用情况未核验（参见下方陷阱）。[工厂体](../../../raw/current/scripts/prefabs/rabbithouse_yule_glow_fx.lua#L16-L24)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `rabbithouse_yule_glow_fx` | glowfn → Transform／AnimState／Network → bank rabbithouse_glowfx、build rabbit_house → idle 显式循环 → SetLightOverride(0.7)／SetFinalOffset(1) → FX 标签 → SetPristine → persists=false → 仅主模拟随机设帧 | 单一注册；无 assets 声明；POPULATING 无处理。[工厂](../../../raw/current/scripts/prefabs/rabbithouse_yule_glow_fx.lua#L1-L26)、[注册](../../../raw/current/scripts/prefabs/rabbithouse_yule_glow_fx.lua#L31) |

皮肤键 `STRINGS.SKIN_NAMES.rabbithouse_yule` 为"倒挂树屋"（官方译名，msgid "Topsy-Turvy Treehouse"）；宿主 `STRINGS.NAMES.RABBITHOUSE` 为"兔屋"；未发现 FX 注册名的直接 NAMES 翻译条目，标题"光晕特效"是按 SetLightOverride 与 idle 动画写的已核验效果描述，非官方译名。[皮肤译名](../../../raw/current/scripts/languages/chinese_s.po#L410125-L410127)、[宿主译名](../../../raw/current/scripts/languages/chinese_s.po#L351220-L351222)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 来源皮肤：rabbithouse_yule | fx_prefab 单项经 SKIN_FX_PREFAB 保存；皮肤仅此一个附加 Prefab | 初始化按皮肤、预览及烧焦状态判断，未检查季节 | [皮肤定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L10246-L10256)、[映射保存](../../../raw/current/scripts/prefabskin.lua#L4153-L4155) |
| 宿主初始化：rabbithouse_init_fn | 调用 basic_init_fn 后，非 placer 且非 burnt 时 SpawnPrefab 本 FX、SetParent(宿主)、对 "glow" 符号 OverrideItemSkinSymbol | placer 分支（放置预览）与 burnt 状态不生成；挂载分支自身不检查 ismastersim | [init_fn](../../../raw/current/scripts/prefabskin.lua#L1782-L1795) |
| 宿主清理：rabbithouse_clear_fn | 换肤时 Remove 本实体并清宿主 glow_fx 引用 | 与 basic_clear_fn 一起调用 | [clear_fn](../../../raw/current/scripts/prefabskin.lua#L1796-L1803) |
| 符号覆盖 | 宿主把皮肤 build 的 "glow" 符号覆盖到本实体（覆盖与工厂自身的 SetBuild 并存） | 生成时一次设置；符号内容未解包 | [覆盖](../../../raw/current/scripts/prefabskin.lua#L1789-L1791) |
| 资源 | 无 assets 声明；bank rabbithouse_glowfx、build rabbit_house 由 AnimState 调用 | 包是否随皮肤动态加载未解包核验 | [AnimState 设置](../../../raw/current/scripts/prefabs/rabbithouse_yule_glow_fx.lua#L8-L10) |

## 典型接入

### 借鉴皮肤常驻光晕范式

原版通道：皮肤 fx_prefab 表第 1 项 → rabbithouse_init_fn 在非 placer、非 burnt 时生成并父子挂到宿主。模组仿制要点：FX 工厂保持零组件＋显式循环；符号覆盖由宿主做（本工厂体内没有 OverrideItemSkinSymbol）；按皮肤清除和宿主燃尽两条路径处理移除。[init_fn](../../../raw/current/scripts/prefabskin.lua#L1785-L1794)

## 常见陷阱与限制

- **误区：SetLightOverride 就是光源**：它只让该动画贴图按比例摆脱光照压暗（自发光观感的渲染属性）；实体无 Light 组件、无 AddLight 调用，不会照亮周围，数值 0.7 的实际观感未运行核验。[工厂](../../../raw/current/scripts/prefabs/rabbithouse_yule_glow_fx.lua#L11)
- **边界：随机设帧和挂载是两个步骤**。光晕工厂只在主模拟执行 `SetFrame(math.random(帧数) - 1)`。[工厂分界](../../../raw/current/scripts/prefabs/rabbithouse_yule_glow_fx.lua#L18-L24) 兔屋的皮肤回调则在调用 `basic_init_fn` 后独立判断预览与烧焦状态，基础函数内的提前返回不结束外层回调。[基础函数](../../../raw/current/scripts/prefabskin.lua#L106-L111)、[挂载条件](../../../raw/current/scripts/prefabskin.lua#L1782-L1795)
- **光晕由宿主清理**。未烧焦时锤击兔屋会让现有光晕播放 `hit` 再排入 `idle`。清除皮肤和收到 `burntup` 都会移除现有光晕并清空引用，工厂没有安装 `KillFX`。[锤击接线](../../../raw/current/scripts/prefabs/rabbithouse.lua#L231-L235)、[受击](../../../raw/current/scripts/prefabs/rabbithouse.lua#L60-L70)、[皮肤清除](../../../raw/current/scripts/prefabskin.lua#L1796-L1803)、[监听](../../../raw/current/scripts/prefabs/rabbithouse.lua#L250-L253)、[燃尽处理](../../../raw/current/scripts/standardcomponents.lua#L178-L185)、[发送事件](../../../raw/current/scripts/standardcomponents.lua#L52-L58)、[燃尽清理](../../../raw/current/scripts/prefabs/rabbithouse.lua#L177-L190)

## 验证记录

- 整页基线为 Steam build `26474873`。`27075228` 对照 `26797476` 定向核验光晕工厂主模拟随机设帧、皮肤映射与译名、兔屋受击及燃尽清理。
- 源码审阅：2026-10-30，Steam buildid 26230496；完整 30 行工厂、rabbithouse_yule 皮肤定义与 fx_prefab 映射、SKIN_FX_PREFAB 保存、rabbithouse_init_fn／clear_fn、皮肤与宿主译名检索已核验。未覆盖：动画包内容未解包、SetLightOverride 实际观感、init_fn 双端调用情况、burnt 重建流程实测。
- 游戏运行：未运行。
- 结构检查：validate_page 与 validate_source_links --strict 通过（实际结果见本批交付报告）。

返回 [[index/reference/prefabs/fx-skin-index|皮肤与装备挂件]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-03）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
