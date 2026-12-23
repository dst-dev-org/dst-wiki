---
title: "可移植的地面蜡封植株（十种世界态）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "十种可挖回的地面蜡封植株，记录喷蜡时选取的阶段外观、地面显名、复种时恢复的阶段和对应库存件。"
aliases: ["bananabush_waxed", "berrybush2_waxed", "berrybush_juicy_waxed", "berrybush_waxed", "grass_waxed", "marsh_bush_waxed", "monkeytail_waxed", "rock_avocado_bush_waxed", "sapling_moon_waxed", "sapling_waxed", "地面蜡封植株", "可挖回的蜡封植株", "蜡封草", "地面蜡封树苗", "被吓得一动不动 草", "蜡封浆果丛", "berrybush_waxed_cawnival", "berrybush_waxed_mystical", "berrybush_waxed_swamp", "鸦年华灌木丛", "月亮灌木", "苔藓浆果灌木丛"]
tags: [prefab]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/waxed_plants.lua", "prefabs/waxed_plant_common.lua", "prefabs/plantables.lua", "prefabs/berrybush.lua", "prefabs/bananabush.lua", "prefabs/grass.lua", "prefabs/monkeytail.lua", "prefabs/marsh_bush.lua", "prefabs/sapling.lua", "prefabs/rock_avocado_bush.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "components/pickable.lua", "components/map.lua", "standardcomponents.lua", "entityscript.lua", "dlcsupport_strings.lua", "widgets/hoverer.lua", "constants.lua", "languages/chinese_s.po", "prefabskins.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 可移植的地面蜡封植株（十种世界态）

## 快速判断

- 职责与适用：防腐喷雾把十种原植株替换成对应地面蜡封实体。蜡封工厂按各自阶段键配置外观，这十种没有原株的成长、采摘或枯萎组件。[地面工厂](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L332-L377)、[喷蜡替换](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L543-L585)
- 优先使用：在[逐注册对应表](#逐注册对应表)查地面名和挖出的库存件。库存物品、复用放置器及部署间距见 [[reference/prefabs/waxed-plant-transplants#十个移栽注册与落地去向|蜡封移栽件表]]。
- 重要副作用：这十种地面株都用初始工作量 1 的 `DIG`。正常完成时生成对应 `dug_*_waxed`，再部署时恢复原先选中的阶段外观。阶段不再成长，配置的循环动画仍会播放。[工作量与动作](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L342-L357)、[动画配置](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L35-L45)、[挖起和部署](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L162-L176) [部署和复制](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L385-L415)
- 修改边界：正常喷蜡候选和执行、空生成时的失败分支，以及外观字段的存取集中在 [[reference/prefabs/waxed-plant-transplants#蜡封挖起与重新部署的共用规则|蜡封挖起与重新部署的共用规则]]。

## 注册与构造

`waxed_plants.lua` 为各株调用 `CreateWaxedPlant`，用原株名拼 `"_waxed"`。两端初始化各自 bank／build、循环动画、小地图图标、`waxedplant` 标签和积雪符号，再过 `SetPristine`。主模拟装配工作、掉落、检视、积雪与基本作祟，应用配置的色调函数。只有三种浆果丛和石果灌木丛配置 `MakeSmallObstaclePhysics(inst, 0.1)`。[地面工厂](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L279-L380)、[浆果丛碰撞参数](../../../raw/current/scripts/prefabs/waxed_plants.lua#L51-L64)、[石果丛碰撞参数](../../../raw/current/scripts/prefabs/waxed_plants.lua#L771-L782)

防腐喷雾入口来自原版植株的 `MakeWaxablePlant`。三种浆果丛用同一宿主构造，两种树苗也共用主模拟构造。香蕉丛、草、猴尾草、尖刺灌木、石果灌木丛分别安装该 helper。[浆果丛宿主](../../../raw/current/scripts/prefabs/berrybush.lua#L312-L324) [三种导出](../../../raw/current/scripts/prefabs/berrybush.lua#L370-L372)、[树苗宿主](../../../raw/current/scripts/prefabs/sapling.lua#L150-L165) [两种导出](../../../raw/current/scripts/prefabs/sapling.lua#L178-L208)、[香蕉丛](../../../raw/current/scripts/prefabs/bananabush.lua#L224-L231)、[草](../../../raw/current/scripts/prefabs/grass.lua#L277-L281)、[猴尾草](../../../raw/current/scripts/prefabs/monkeytail.lua#L148)、[尖刺灌木](../../../raw/current/scripts/prefabs/marsh_bush.lua#L117-L125)、[石果灌木丛](../../../raw/current/scripts/prefabs/rock_avocado_bush.lua#L306-L317)、[helper](../../../raw/current/scripts/standardcomponents.lua#L1681-L1685)

### 逐注册对应表

以下是地面悬停的基础名。正常悬停名为「被吓得一动不动 ＋ 基础名」，中间有一个空格。显示函数用 `data.nameoverride` 或原植株注册的大写 `STRINGS.NAMES` 键。两种树苗均显「树苗」，月树苗仍用 `sapling_moon` bank 与 build。草的地面名是「草」，挖出后是「草丛」。`waxed_plant` 是主模拟检视台词键。[工厂显名](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L307-L326)、[显示函数](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L180-L182)、[检视键](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L349-L357)、[悬停读取](../../../raw/current/scripts/widgets/hoverer.lua#L89-L93)、[显示名入口](../../../raw/current/scripts/entityscript.lua#L757-L767)、[修饰分支](../../../raw/current/scripts/entityscript.lua#L694-L711)、[拼接](../../../raw/current/scripts/dlcsupport_strings.lua#L77-L102)、[简中修饰词](../../../raw/current/scripts/languages/chinese_s.po#L449840-L449842)

| 地面注册 | 简中基础名 | 正常挖起的注册 | 初始动画与小地图图标 | 加载依据 |
|---|---|---|---|---|
| `bananabush_waxed` | 香蕉丛 | `dug_bananabush_waxed` | `idle_big`，`bananabush.png` | [工厂调用](../../../raw/current/scripts/prefabs/waxed_plants.lua#L731-L739)、[基础名](../../../raw/current/scripts/languages/chinese_s.po#L341755-L341757) |
| `berrybush_waxed` | 浆果丛 | `dug_berrybush_waxed` | `idle`，`berrybush.png` | [调用](../../../raw/current/scripts/prefabs/waxed_plants.lua#L682)、[基础名](../../../raw/current/scripts/languages/chinese_s.po#L342150-L342152) |
| `berrybush2_waxed` | 浆果丛 | `dug_berrybush2_waxed` | `idle`，`berrybush2.png` | [调用](../../../raw/current/scripts/prefabs/waxed_plants.lua#L683)、[基础名](../../../raw/current/scripts/languages/chinese_s.po#L342155-L342157) |
| `berrybush_juicy_waxed` | 多汁浆果丛 | `dug_berrybush_juicy_waxed` | `idle`，`berrybush_juicy.png` | [调用](../../../raw/current/scripts/prefabs/waxed_plants.lua#L684)、[基础名](../../../raw/current/scripts/languages/chinese_s.po#L342160-L342162) |
| `grass_waxed` | 草 | `dug_grass_waxed` | `idle`，`grass.png` | [工厂调用](../../../raw/current/scripts/prefabs/waxed_plants.lua#L702-L712)、[地面名](../../../raw/current/scripts/languages/chinese_s.po#L346140-L346142)、[库存名](../../../raw/current/scripts/languages/chinese_s.po#L345070-L345072) |
| `marsh_bush_waxed` | 尖刺灌木 | `dug_marsh_bush_waxed` | `idle`，`marsh_bush.png` | [工厂调用](../../../raw/current/scripts/prefabs/waxed_plants.lua#L716-L727)、[基础名](../../../raw/current/scripts/languages/chinese_s.po#L347840-L347842) |
| `monkeytail_waxed` | 猴尾草 | `dug_monkeytail_waxed` | `idle`，`monkeytail.png` | [工厂调用](../../../raw/current/scripts/prefabs/waxed_plants.lua#L758-L768)、[基础名](../../../raw/current/scripts/languages/chinese_s.po#L348360-L348362) |
| `rock_avocado_bush_waxed` | 石果灌木丛 | `dug_rock_avocado_bush_waxed` | `idle1`，`rock_avocado.png` | [工厂调用](../../../raw/current/scripts/prefabs/waxed_plants.lua#L772-L781)、[基础名](../../../raw/current/scripts/languages/chinese_s.po#L351500-L351502) |
| `sapling_waxed` | 树苗 | `dug_sapling_waxed` | `sway`，`sapling.png` | [调用](../../../raw/current/scripts/prefabs/waxed_plants.lua#L690)、[双树苗工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L84-L100)、[基础名](../../../raw/current/scripts/languages/chinese_s.po#L351760-L351762) |
| `sapling_moon_waxed` | 树苗 | `dug_sapling_moon_waxed` | `sway`，`sapling.png` | [调用](../../../raw/current/scripts/prefabs/waxed_plants.lua#L691)、[命名覆盖](../../../raw/current/scripts/prefabs/waxed_plants.lua#L84-L100)、[基础名](../../../raw/current/scripts/languages/chinese_s.po#L351760-L351762) |

这十条地面数据都用默认 `dug_<原植株>_waxed`，没有传 `inventoryitem` 覆写，也没有配置 `onconfigure_fn`／`ondisappear_fn`／`master_postinit`。树苗、草、尖刺灌木和猴尾草的地面部署占地半径用 `MEDIUM / 2`，即 0.5。其余用 `DEFAULT / 2`，即 1。该值用于相邻其他物体的放置检查。库存件自己的间距规则另见 [[reference/prefabs/waxed-plant-transplants#预览实际放置与失败路径|移栽件部署]]。[地面半径计算](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L294-L305)、[回收名默认值](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L338-L357)、[对应库存件的加载](../../../raw/current/scripts/prefabs/plantables.lua#L186-L193)、[间距常量](../../../raw/current/scripts/constants.lua#L2247-L2262)、[放置检查对占地半径的读取](../../../raw/current/scripts/components/map.lua#L244-L260)

## 喷蜡时如何选外观

| 对象 | 原植株条件 | 蜡封外观 |
|---|---|---|
| 三种浆果丛 | 共用 `Plantable_GetAnimFn`，先按 `CanBePicked()` 分出 `idle`，余下再查枯死 `IsBarren()` 或枯萎 `IsWithered()` 得 `dead`，其余得 `picked`。 | `idle` 和 `picked` 都循环同名 `idle` 动画。`idle` 隐藏 `berries`、`berriesmore`，`picked` 还隐藏 `berriesmost`。`dead` 播 `dead`。每种用自己的名称作为 bank／build。[阶段选择](../../../raw/current/scripts/prefabs/waxed_plants.lua#L14-L30)、[果实符号和工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L42-L64)、[可采和枯死取值](../../../raw/current/scripts/components/pickable.lua#L378-L384) |
| 草、猴尾草、尖刺灌木 | 同样优先取可采，再查枯死或枯萎。 | `idle`、`picked`、`dead` 分别播 `idle`、`picked`、`idle_dead`。草与猴尾草共用 `grass` bank，分别使用 `grass1` 和 `reeds_monkeytails` build。尖刺灌木用自己的 bank／build。[草映射](../../../raw/current/scripts/prefabs/waxed_plants.lua#L68-L76)、[尖刺灌木映射](../../../raw/current/scripts/prefabs/waxed_plants.lua#L134-L138)、[草与尖刺灌木工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L701-L728)、[猴尾草工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L757-L769) |
| 两种树苗 | 同样由可采、枯死或枯萎分流。 | `idle`、`picked`、`dead` 分别播 `sway`、`empty`、`idle_dead`。月树苗的外观继续使用 `sapling_moon`，显示键与图标用 `sapling`。[双树苗工厂](../../../raw/current/scripts/prefabs/waxed_plants.lua#L78-L100) |
| 香蕉丛 | 初次喷蜡先查枯死或枯萎，此时直接用 `dead`。其他情况读 `growable` 的当前阶段名，缺少阶段时返回 `tall`。 | `empty`／`small`／`normal`／`tall` 分别播 `idle_empty`／`idle_small`／`idle_medium`／`idle_big`，`dead` 播 `dead`。普通香蕉丛的生长定义提供这四个阶段名，枯死处理使普通株阶段回到 1，喷蜡优先得到 `dead` 键。[状态选择](../../../raw/current/scripts/prefabs/waxed_plants.lua#L104-L130)、[原株阶段](../../../raw/current/scripts/prefabs/bananabush.lua#L51-L76)、[普通株枯死](../../../raw/current/scripts/prefabs/bananabush.lua#L128-L134) |
| 石果灌木丛 | 初次喷蜡只读 `growable` 当前阶段名，缺少阶段时回 `stage_1`。普通株的枯死处理把阶段置 1，自己另外播放 `dead1`。 | 阶段 `stage_1` 至 `stage_4` 各自映射 `idle1` 至 `idle4`。普通株枯死走过 `makebarrenfn` 即选 `stage_1` → `idle1`，保留这一级的外观配置。[取阶段与动画](../../../raw/current/scripts/prefabs/waxed_plants.lua#L257-L271)、[普通株阶段表](../../../raw/current/scripts/prefabs/rock_avocado_bush.lua#L84-L115)、[普通株枯死](../../../raw/current/scripts/prefabs/rock_avocado_bush.lua#L202-L213) |

草与猴尾草在蜡封构造时独立取 0.75 至 1 的灰度。尖刺灌木取 0.5 至 1 的灰度。在本页十种植株中，只有尖刺灌木在两端把小地图优先级设为 −1。初次喷蜡会用原株本次颜色覆写构造值，完成喷蜡表现后回到该颜色。颜色未进入通用 `savedata`，由已挖出的物品部署或地面株读档时会重新走地面构造。保存有效阶段键的库存件会重放相应动画和果实符号遮蔽，通常从随机帧开始。未带阶段快照的蜡封库存件部署时从表列的地面初始动画开始，不会从一棵活株重新判阶段。[色调与图标](../../../raw/current/scripts/prefabs/waxed_plants.lua#L32-L38) [草的色调](../../../raw/current/scripts/prefabs/waxed_plants.lua#L74-L76) [品种接线](../../../raw/current/scripts/prefabs/waxed_plants.lua#L701-L728) [猴尾草接线](../../../raw/current/scripts/prefabs/waxed_plants.lua#L757-L769)、[地面构造色调](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L338-L347)、[设置和保存字段](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L35-L84)、[暂时变暗再还原](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L186-L223)、[部署恢复](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L385-L415)

### 普通浆果丛的皮肤

`berrybush_waxed_cawnival`（鸦年华灌木丛）、`berrybush_waxed_mystical`（月亮灌木）、`berrybush_waxed_swamp`（苔藓浆果灌木丛）均登记到 `base_prefab = "berrybush_waxed"`，初始化用对应的活株 `berrybush_*` build。`WaxPlant` 取原株的 skin build 与 `skin_id` 请求生成 `berrybush_waxed`。skin build 为空或 `skin_id` 为 0 时清空这两个参数。成功转换时再用原阶段和外观快照配置地面株。地面显名仍由 `displaynamefn` 处理。[皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L2312-L2348) · [宿主列表](../../../raw/current/scripts/prefabskins.lua#L301-L306) · [简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L395285-L395297) · [喷蜡生成与外观](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L543-L585)

地面株 `berrybush_init_fn` 给 build 加 `dug_` 形成关联皮肤名，挖起成功时把当前关联名和 `skin_id` 交给库存件，再浅复制地面株的 `savedata`。鸦年华灌木丛配置 `carnival_sparkle_bush`，皮肤钩子按 build 查 FX，非 placer 才生成子实体跟随 `bush_berry_build`。清皮回调请求设置默认 build，移除该 FX 并清除 `linked_skinname`，原地面 `savedata` 仍保留。库存到地面的反向接线见 [[reference/prefabs/waxed-plant-transplants#十个移栽注册与落地去向|蜡封移栽件]]，普通活株见 [[reference/prefabs/berry-bushes#普通浆果丛的皮肤|普通浆果丛的皮肤]]。[FX 定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L2312-L2324) · [皮肤组装与清除](../../../raw/current/scripts/prefabskin.lua#L790-L828) · [挖出传参](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L162-L176) · [浅复制](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L405-L407) · [默认 build](../../../raw/current/scripts/prefabskin.lua#L130-L134)

喷蜡时，原株 `AnimState:GetBuild()` 与蜡封株的工厂 build 不同才传入 build 覆写。`Configure` 在该分支保存覆写，有有效 skin build 时一并保存，并调用 `SetSkin(skin_build, build)`，否则调用 `SetBuild(build)`。库存件部署和地面株读档都能把这份快照重新交给 `Configure`，包括清皮后仍保留覆写的情形。这些是 Lua 发出的后置请求，实际资源、权限和 FX 表现需在游戏中核验。[喷蜡取值](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L550-L580) · [配置分支](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L19-L27) · [地面读档](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L227-L237) · [部署](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L385-L401)

## 关联机制导航

| 类型／对象 | 本页接入 | 关联条件与证据 |
|---|---|---|
| `workable`、`lootdropper` | 十种地面对象用 `DIG`，工作量耗完后按默认库存名尝试生成 | 主模拟。[[reference/components/workable#关键接口]]、[[reference/components/lootdropper#关键接口]]、[默认动作和回收名](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L342-L357)、[回收](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L162-L176) |
| `inspectable`、`hauntable` | 检视找 `waxed_plant`，作祟用基础 helper | 主模拟。[[reference/components/inspectable#关键接口]]、[[reference/components/hauntable#关键接口]]、[装配](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L349-L371)、[基本作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1086-L1090) |
| 积雪和防腐喷雾 | 两端先配置积雪符号，主模拟按世界雪面设置；喷蜡来自原株，替换时调用喷蜡 FX | [[reference/prefabs/event-and-carnival-gear|防腐喷雾]]、[[reference/prefabs/junk_break_fx|喷蜡特效]]、[积雪 helper](../../../raw/current/scripts/standardcomponents.lua#L843-L863)、[喷蜡替换入口](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L580-L585) |
| `dug_*_waxed` | 存放单株外观键，重种恢复该地面注册 | 逐注册对照和落点异常详见 [[reference/prefabs/waxed-plant-transplants#十个移栽注册与落地去向|十种库存移栽件]] 与 [[reference/prefabs/waxed-plant-transplants#蜡封挖起与重新部署的共用规则|共用规则]]。[移栽和浅复制](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L385-L415) |

## 常见陷阱与限制

- 仅从 `waxable` 标签和相同素材无法判断一定可喷蜡。例如原草工厂还返回 `depleted_grass`，但同版注册清单内没有 `depleted_grass_waxed`，`WaxPlant` 按原注册拼名检查后会返回假。对这十种表内目标，正常回收与重新部署只在原先对应的地面注册和库存注册之间往返。[原栽种草工厂](../../../raw/current/scripts/prefabs/grass.lua#L277-L281) [普通两种草导出](../../../raw/current/scripts/prefabs/grass.lua#L323-L325)、[地面草登记](../../../raw/current/scripts/prefabs/waxed_plants.lua#L701-L713)、[喷蜡注册门](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L543-L548)、[库存落地名](../../../raw/current/scripts/prefabs/waxed_plant_common.lua#L478-L487)

## 验证记录

- 整页基线为 Steam buildid `26474873`。Steam buildid `26797476` 局部核对普通浆果丛蜡封地面态三条皮肤、简中键、喷蜡与回收传参、清皮后保留的外观快照、复种与读档重配及狂欢火花挂接。

- 核验范围为 Steam build `26474873` 的十个世界态注册、显名、宿主喷蜡入口、阶段与外观、挖起和库存部署对应。
- 未覆盖资源内图像和动画、皮肤权限及引擎解析、多人交互或热量与酸雨的组合表现。
- 游戏运行未验证。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/plants-and-transplants-index|植株、树木与移植件]]。
