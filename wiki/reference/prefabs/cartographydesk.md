---
title: "制图桌（cartographydesk）"
created: 2026-11-21
updated: 2026-12-20
type: prefab
summary: "制图桌提供制图科技 2 级和制图筛选器。地图卷轴制作完成时尝试记录建造者的探索，也可在桌上把带擦除组件的纸品还原成纸张。"
aliases: ["cartographydesk", "cartographydesk_placer", "制图桌", "制图科技", "制作地图卷轴", "制图桌擦除纸张", "地图卷轴回收莎草纸", "cartographydesk_advent", "cartographydesk_advent_glow_fx", "礼尚往来制图桌", "制图桌光晕"]
tags: [prefab, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/cartography_prototyper.lua", "prefabutil.lua", "languages/chinese_s.po", "recipes.lua", "tuning.lua", "components/prototyper.lua", "components/builder.lua", "widgets/redux/craftingmenu_widget.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwilson.lua", "entityscript.lua", "prefabs/mapscroll.lua", "components/papereraser.lua", "components/erasablepaper.lua", "components/maprecorder.lua", "components/inventory.lua", "standardcomponents.lua", "components/lootdropper.lua", "prefabs/cartographydesk_advent_glow_fx.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "prefabs/scrapbook_page.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 制图桌（cartographydesk）

## 快速判断

- 制图桌所用科技树为 `CARTOGRAPHY = 2`。普通制作下，[[reference/prefabs/mapscroll|地图卷轴]]需可用制图科技，消耗一支羽毛笔和一张莎草纸，制作完成时尝试记录建造者当时的探索内容。[科技树](../../../raw/current/scripts/tuning.lua#L1314-L1316)、[卷轴配方](../../../raw/current/scripts/recipes.lua#L816-L819)、[记录入口](../../../raw/current/scripts/prefabs/mapscroll.lua#L26-L31)
- 制图与擦纸分别接到 `prototyper` 和 `papereraser`。制图需要制作菜单及配方条件。擦纸把可擦纸品用在桌上，桌未着火或烧焦时才受理，默认返一张莎草纸。[主体接线](../../../raw/current/scripts/prefabs/cartography_prototyper.lua#L101-L128)、[擦除动作](../../../raw/current/scripts/actions.lua#L3932-L3940)、[擦除产物默认值](../../../raw/current/scripts/components/erasablepaper.lua#L12-L17)
- 本体配方需 `TECH.SCIENCE_ONE`，材料为指南针 ×1、木板 ×4。配方指定专用 placer，`min_spacing = 2`，本体设置智能部署半径 1。[建筑配方](../../../raw/current/scripts/recipes.lua#L382-L387)、[构造配置](../../../raw/current/scripts/prefabs/cartography_prototyper.lua#L82-L107)

## 注册与构造

| 注册名 | 初始化分界 | 实际职责及证据 |
|---|---|---|
| `cartographydesk` | `fn` 在 pristine 分界前建联网实体、碰撞、地图图标和动画，放 `structure`、`prototyper`、`papereraser` 标签。主模拟再挂组件及回调 | 简中名取 `STRINGS.NAMES.CARTOGRAPHYDESK`。[注册](../../../raw/current/scripts/prefabs/cartography_prototyper.lua#L146-L147)、[构造与端分界](../../../raw/current/scripts/prefabs/cartography_prototyper.lua#L82-L128)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L343420-L343422) |
| `cartographydesk_placer` | 同文件 `MakePlacer` 返回，本地无网络、不存档 | 制图桌配方预览，使用 `cartography_desk` bank／build 和 `idle`，不提供制图或擦纸。[工厂返回](../../../raw/current/scripts/prefabs/cartography_prototyper.lua#L146-L147)、[预览构造](../../../raw/current/scripts/prefabutil.lua#L1-L18)、[命名返回](../../../raw/current/scripts/prefabutil.lua#L57-L64) |
| `cartographydesk_advent_glow_fx` | 联网 FX，循环 `idle`，设置 `SetLightOverride(0.7)` 和显示偏移 1，不存档。主模拟随机设置起始帧 | 光晕使用 `cartographydesk_glowfx` bank 和 `cartography_desk` build，工厂没有添加 Light。[工厂](../../../raw/current/scripts/prefabs/cartographydesk_advent_glow_fx.lua#L1-L26)、[注册](../../../raw/current/scripts/prefabs/cartographydesk_advent_glow_fx.lua#L31) |

礼尚往来制图桌（`cartographydesk_advent`）的皮肤初始化在非预览且未烧焦时，从映射首项生成光晕，挂到桌上并覆盖 `glow` 符号。未烧焦的桌受锤击时，已有光晕播 `hit` 后循环 `idle`，桌面自身按选站状态恢复动画。主模拟监听 `burntup`，移除光晕并清空引用。皮肤清除函数只调用基础清除，未显式移除光晕，换肤后的显示待实测。[简中名](../../../raw/current/scripts/languages/chinese_s.po#L398300-L398302)、[皮肤定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L3104-L3114)、[映射](../../../raw/current/scripts/prefabskin.lua#L4153-L4155)、[初始化与清除](../../../raw/current/scripts/prefabskin.lua#L1086-L1101)、[基础清除](../../../raw/current/scripts/prefabskin.lua#L130-L142)、[锤击](../../../raw/current/scripts/prefabs/cartography_prototyper.lua#L24-L37)、[燃尽回调](../../../raw/current/scripts/prefabs/cartography_prototyper.lua#L45-L50)、[事件接线](../../../raw/current/scripts/prefabs/cartography_prototyper.lua#L124-L138)、[结构燃尽处理](../../../raw/current/scripts/standardcomponents.lua#L190-L197)、[发送事件](../../../raw/current/scripts/standardcomponents.lua#L52-L58)

## 关联机制导航

| 类型／对象 | 制图桌的接入与边界 | Wiki 与证据 |
|---|---|---|
| `prototyper` ／玩家 `builder` | 主模拟装制图树和进入／离开选站动画。桌体没有 `craftingstation` 组件或专用产物回调。站点筛选器由配方 UI 数据声明 | [[reference/components/prototyper]]、[[reference/components/builder]]、[宿主主模拟段](../../../raw/current/scripts/prefabs/cartography_prototyper.lua#L111-L141)、[制图站 UI 定义](../../../raw/current/scripts/recipes.lua#L21) |
| `papereraser` ／纸品 `erasablepaper` | 前者挂在桌上，委托后者生成产物并移除一件原物。有操作者库存时走 `GiveItem`，满栏可走溢出、活动物品或自定义处理，普通无法接收分支掉在操作者处。没有操作者库存时直接落到桌的位置 | [[reference/components/papereraser#关键接口|擦纸目标]]、[[reference/components/erasablepaper#关键接口|纸品与返料]]、[委托](../../../raw/current/scripts/components/papereraser.lua#L14-L16)、[发放入口](../../../raw/current/scripts/components/erasablepaper.lua#L1-L9)、[擦除执行](../../../raw/current/scripts/components/erasablepaper.lua#L31-L65)、[库存处理](../../../raw/current/scripts/components/inventory.lua#L1166-L1210)、[默认掉落位置](../../../raw/current/scripts/components/inventory.lua#L733-L744) |
| `workable`、`lootdropper`、`burnable`、`propagator` | 锤击配置 4 点工作量，完成移除本体并出木质倒塌表现。结构燃尽走标准焦架，烧焦状态存读 | [[reference/prefabs/collapse_big#注册与构造|倒塌特效]]、[锤拆](../../../raw/current/scripts/prefabs/cartography_prototyper.lua#L13-L37)、[烧毁读档](../../../raw/current/scripts/prefabs/cartography_prototyper.lua#L52-L62)、[安装](../../../raw/current/scripts/prefabs/cartography_prototyper.lua#L124-L141) |
| `inspectable`、`hauntable`、积雪 helper | 提供检视和常规微弱作祟配置，雪覆盖分 pristine 标记和主模拟安装 | [标记与检视](../../../raw/current/scripts/prefabs/cartography_prototyper.lua#L101-L117)、[作祟与积雪](../../../raw/current/scripts/prefabs/cartography_prototyper.lua#L124-L134) |
| `mapscroll`、`mapscroll_tricker` | 正常制作产生 `mapscroll`。另一卷轴注册与记录／分享机制归卷轴页 | [[reference/prefabs/mapscroll#获取入口|卷轴来源]]、[配方](../../../raw/current/scripts/recipes.lua#L816-L819) |

### 从选站到记录地图

1. 制作启用时，玩家 `builder` 在默认半径 4 内选符合条件的站，默认排除 `INLIMBO` 和 `fire`，并采用本次选中的一台的科技树。`OPEN_CRAFTING` 可请求以目标为当前站，下一次计算仍要通过有效性、距离等门禁。左键候选由 `prototyper` 动作发现，动作文字从该站 `PROTOTYPER_DEFS` 读取 `CARTOGRAPHY`。[搜索配置](../../../raw/current/scripts/components/builder.lua#L57-L60)、[范围](../../../raw/current/scripts/tuning.lua#L341-L346)、[选站](../../../raw/current/scripts/components/builder.lua#L235-L274)、[动作发现](../../../raw/current/scripts/componentactions.lua#L702-L706)、[动作执行](../../../raw/current/scripts/actions.lua#L3123-L3137)、[使用指定站](../../../raw/current/scripts/components/builder.lua#L428-L448)、[原型站距离门禁](../../../raw/current/scripts/components/prototyper.lua#L68-L77)。
2. 当制图桌是当前站且正常打开制作菜单时，`is_crafting_station = true` 使专用筛选按钮显示并选中工作站类别。实际生产的是配方 `mapscroll`。`nounlock = true` 使 `UnlockRecipe` 跳过永久记录，即使首次成功制作触到了学习分支，普通玩家离开且没有可用制图科技时也无法凭这次制作再做一张。[筛选按钮](../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L269-L286)、[打开菜单](../../../raw/current/scripts/widgets/redux/craftingmenu_widget.lua#L462-L489)、[配方](../../../raw/current/scripts/recipes.lua#L816-L819)、[制作门禁与首次制作回调](../../../raw/current/scripts/components/builder.lua#L1041-L1087)、[永久记录门禁](../../../raw/current/scripts/components/builder.lua#L463-L472)。
3. 地图卷轴走常规造物路径。`builder` 生成并交付卷轴后，调用 `prod:OnBuilt(建造者)`。卷轴的 `OnBuiltFn` 会调用 `maprecorder:RecordMap` 尝试记图。建造者没有 `MapExplorer` 时返回 `NOEXPLORER`。记录缺少有效数据时调用 `ClearMap` 并返回 `BLANK`。卷轴回调和 `EntityScript:OnBuilt` 都未处理失败返回，造物已交付且制作仍返回成功。[生成](../../../raw/current/scripts/components/builder.lua#L712-L738)、[交付与完成回调](../../../raw/current/scripts/components/builder.lua#L769-L793)、[EntityScript 转发](../../../raw/current/scripts/entityscript.lua#L1726-L1735)、[卷轴回调](../../../raw/current/scripts/prefabs/mapscroll.lua#L26-L31)、[有效数据门禁](../../../raw/current/scripts/components/maprecorder.lua#L26-L28)、[记录与失败返回](../../../raw/current/scripts/components/maprecorder.lua#L45-L65)。

### 擦纸和烧毁

- `ERASE_PAPER` 是右键动作，玩家主模拟状态图把它交给 `dolongaction`。选项查桌子的 `papereraser` 标签及 `fire`／`burnt`；实际执行重查物品和桌的对应组件以及两种火状态。默认产物为一张莎草纸，先成功生成合法库存物，再消耗一件原物。地图卷轴与 `mapscroll_tricker` 共用挂载了 `erasablepaper` 的主模拟初始化；本版 `mapscroll_sharkboi`、`mapscroll_crabking`、`mapscroll_pirate` 也走同一个 `common_serverfn`，转换后仍保留该组件。[三变体](../../../raw/current/scripts/prefabs/mapscroll.lua#L185-L259) [[reference/prefabs/scrapbook-page|丢失的图鉴页面]]也挂载此组件，擦除时从堆叠中取一页。[发现](../../../raw/current/scripts/componentactions.lua#L1230-L1237)、[动作定义](../../../raw/current/scripts/actions.lua#L469-L474)、[状态图](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1301)、[执行](../../../raw/current/scripts/actions.lua#L3932-L3940)、[纸张结算](../../../raw/current/scripts/components/erasablepaper.lua#L31-L65)、[两卷轴接线](../../../raw/current/scripts/prefabs/mapscroll.lua#L82-L141)、[图鉴页接线](../../../raw/current/scripts/prefabs/scrapbook_page.lua#L137-L152)。
- 着火临时退出普通选站范围，燃尽后标准处理设置 `burnt`、将锤击剩余工作量设成 1，移除 `prototyper`。擦纸仍由动作的 `burnt` 门禁挡下。锤拆未焦本体按配方返还指南针 ×1、木板 ×2，焦架返指南针 ×1、木板 ×1，另有 40% 木炭掉落检查。保存时正在燃烧也记为 `burnt`，加载调用燃尽回调。[结构焦化](../../../raw/current/scripts/standardcomponents.lua#L52-L70)、[移除组件](../../../raw/current/scripts/standardcomponents.lua#L110-L129)、[读档与锤拆](../../../raw/current/scripts/prefabs/cartography_prototyper.lua#L13-L21)、[保存与恢复](../../../raw/current/scripts/prefabs/cartography_prototyper.lua#L52-L62)、[默认返料算法](../../../raw/current/scripts/components/lootdropper.lua#L134-L157)、[配方与木炭](../../../raw/current/scripts/components/lootdropper.lua#L242-L254)、[返料系数](../../../raw/current/scripts/tuning.lua#L153-L157)。

## 验证记录

- 整页基线为 Steam build `26474873`。`27075228` 对照 `26797476` 定向核验制图桌、放置预览、译名、皮肤光晕及锤击与燃尽回调，并核对制图与擦纸接线及图鉴页回收。
- 源码审阅：2026-11-21，Steam build `26474873`。核对主体与预览、译名、科技与 UI 入口、普通玩家制作地图卷轴与原料、擦纸的动作收集和执行、锤击与焦化读档。
- 未覆盖制作菜单全部界面布局、真实放置碰撞、资源画面、跨分片分享行为的运行结果。游戏未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)更新来源行号与显示位置；本版新增三种 `mapscroll` 漩涡变体也经 `common_serverfn` 挂 `erasablepaper`，已补注；其余原结论沿用。未运行游戏。

返回 [[index/reference/prefabs/facility-crafting-index|制作与科技工作站]]。
