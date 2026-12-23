---
title: "旧式农作物与野生作物（plant_normal、plant_normal_ground）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "查旧种子怎样由农场生成农作物、子株怎样保存，以及野生作物分支的成熟计时、腐烂、收获和燃烧。"
aliases: ["plant_normal", "plant_normal_ground", "农作物", "野生作物", "旧式农作物", "旧农场播种", "旧作物腐烂", "旧作物生长"]
tags: [prefab, lifecycle, callback, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/plant_normal.lua", "prefabs/seeds.lua", "prefabs/veggies.lua", "components/plantable.lua", "components/grower.lua", "components/crop.lua", "components/witherable.lua", "components/inspectable.lua", "components/timer.lua", "components/halloweenmoonmutable.lua", "standardcomponents.lua", "actions.lua", "componentactions.lua", "entityscript.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 旧式农作物与野生作物（plant_normal、plant_normal_ground）

## 快速判断

- 职责与适用：`plant_normal` 是旧农场的农作物。另一个同厂注册 `plant_normal_ground` 是野生作物，带小地图图标和成熟腐烂计时，保留旧式 `crop` 连续进度。[两注册](../../../raw/current/scripts/prefabs/plant_normal.lua#L321-L325) · [构造差异](../../../raw/current/scripts/prefabs/plant_normal.lua#L207-L235)、[腐烂接线](../../../raw/current/scripts/prefabs/plant_normal.lua#L265-L273)
- 优先使用：查旧农场用地和时长倍率见[[reference/prefabs/legacy-farm-plots|旧式农场]]，查种子的旧 `product` 配置见[[reference/components/plantable#关键接口]]。原版普通种子和具名种子当前的直接部署生成现代 `farm_plant_*` 家族。[旧农场生成](../../../raw/current/scripts/components/grower.lua#L117-L135) · [普通种子部署](../../../raw/current/scripts/prefabs/seeds.lua#L131-L137) · [具名种子部署](../../../raw/current/scripts/prefabs/veggies.lua#L187-L202)
- 重要副作用：由农场播种生成的农作物交给父农场的 `grower` 组件保存；经 `grower:RemoveCrop` 移除最后一株时，农场回收播种点并扣一轮肥力。[生成](../../../raw/current/scripts/components/grower.lua#L124-L135) · [存读](../../../raw/current/scripts/components/grower.lua#L57-L65)、[恢复](../../../raw/current/scripts/components/grower.lua#L87-L108) · [清场](../../../raw/current/scripts/components/grower.lua#L149-L167)
- 修改边界：两种植株构造时建联网壳，成长、收获及烧毁在主模拟执行。野生作物的原版活生成入口待核。[端分界](../../../raw/current/scripts/prefabs/plant_normal.lua#L207-L235) · [旧地面路径注释](../../../raw/current/scripts/prefabs/veggies.lua#L187-L202)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| 农作物 `plant_normal` | `MakePlant("plant_normal", "plant_normal", false)` | 对动画设最终偏移 3；由 `grower` 开始生长时设 `persists=false`。工厂的普通形态不接成熟腐烂计时。[注册](../../../raw/current/scripts/prefabs/plant_normal.lua#L321) · [构造](../../../raw/current/scripts/prefabs/plant_normal.lua#L215-L224) · [计时分支](../../../raw/current/scripts/prefabs/plant_normal.lua#L265-L273) · [生成](../../../raw/current/scripts/components/grower.lua#L129-L132) |
| 野生作物 `plant_normal_ground` | `MakePlant("plant_normal_ground", "plant_normal_ground", true)` | 图标 `plant_normal_ground.png`；装 `timer`、采收保鲜处理、`timerdone` 和本体存读回调。[注册](../../../raw/current/scripts/prefabs/plant_normal.lua#L322) · [图标](../../../raw/current/scripts/prefabs/plant_normal.lua#L215-L224) · [主模拟变体](../../../raw/current/scripts/prefabs/plant_normal.lua#L265-L273) |

共有 Transform、AnimState、SoundEmitter、Network，按参数设置 bank／build，播 `grow`，隐藏 `mouseover`，加 `NPC_workable` 与 `witherable` 标签，再 `SetPristine` 并区分模拟端。主模拟再接 `crop`、`witherable`、`inspectable`、`workable`、`hauntable` 与燃烧组件。同厂三档挖起尘土的工厂见[[reference/prefabs/attackfx_handpillow_petals#作物挖起尘土plantnormallua-3-注册|作物挖起尘土]]。[共有壳](../../../raw/current/scripts/prefabs/plant_normal.lua#L207-L235) · [组件](../../../raw/current/scripts/prefabs/plant_normal.lua#L237-L273) · [工厂返回](../../../raw/current/scripts/prefabs/plant_normal.lua#L321-L325)

简中原名取 `STRINGS.NAMES.PLANT_NORMAL`、`PLANT_NORMAL_GROUND`。野生作物的检查语句开局复用 `plant_normal`，进入腐烂状态后切为 `spoiled_food`，这里改的是 `inspectable.nameoverride` 字段。[农作物名](../../../raw/current/scripts/languages/chinese_s.po#L349790-L349792) · [野生作物名](../../../raw/current/scripts/languages/chinese_s.po#L349795-L349797) · [检查名](../../../raw/current/scripts/prefabs/plant_normal.lua#L243-L247)、[腐烂检查名](../../../raw/current/scripts/prefabs/plant_normal.lua#L155-L158) · [字段说明](../../../raw/current/scripts/components/inspectable.lua#L1-L8)

## 播种与保存

- 普通种子保留 `plantable.product = pickproduct`，具名种子设对应最终产物名。玩家对旧农场执行 `PLANT` 时拆出种子送 `grower:PlantItem`；宿主先取字段（函数则传入种子执行），然后每个种植点生成一株 `plant_normal`。它调用 `crop:StartGrowing(产物, 种子基准秒数 × 农场倍率, 农场实体)`，把株设为不独立保存、记录到 `grower.crops`，并消费种子。[普通种子旧配置](../../../raw/current/scripts/prefabs/seeds.lua#L159-L173) · [具名种子旧配置](../../../raw/current/scripts/prefabs/veggies.lua#L514-L520) · [玩家动作](../../../raw/current/scripts/actions.lua#L2633-L2650) · [生成和消费](../../../raw/current/scripts/components/grower.lua#L110-L146)
- `StartGrowing` 设速率 `1 / grow_time`，每 2 秒推进一次。进度达到 1 时尝试成熟；自然增长和长期更新仍受旧作物光照、温度、雨、春季和枯萎状态影响；组件细节见[[reference/components/crop#关键接口]]。单独创建两种注册之一时，构造只挂组件和回调，自动启动成长要由外部调用或读档接续。[组件初值](../../../raw/current/scripts/components/crop.lua#L13-L28) · [自然增长](../../../raw/current/scripts/components/crop.lua#L112-L168) · [启动](../../../raw/current/scripts/components/crop.lua#L180-L203) · [长时间更新](../../../raw/current/scripts/components/crop.lua#L282-L288)
- 保存旧农场时，`grower` 按株取 `GetSaveRecord()`，重建后回写 `crop.grower`，定位、重登记 `crops` 并 `Resume()`。成长组件自己保存产物、进度、速率及成熟标记；`LoadPostPass` 还会对无 `grower` 的株调用 `Resume`。野生作物构造保留实体默认保存行为，并另外存 `rotten` 标记，已经腐烂的读档时恢复表现和产物。[子株存读](../../../raw/current/scripts/components/grower.lua#L57-L65)、[恢复](../../../raw/current/scripts/components/grower.lua#L87-L108) · [成长存读与恢复](../../../raw/current/scripts/components/crop.lua#L47-L82) · [默认保存](../../../raw/current/scripts/entityscript.lua#L215-L224) · [腐烂标记](../../../raw/current/scripts/prefabs/plant_normal.lua#L155-L188)
- `plant_normal_ground` 的活生成入口待核。同版 Lua 精确搜索命中 `plant_normal.lua` 的构造／表现分支、`seeds.lua` 和 `veggies.lua` 的依赖，以及 `veggies.lua` 中被注释的旧部署。现有部署分别生成 `farm_plant_randomseed` 或用 `farmplantable.plant` 取种名；现代土堆的 `PLANTSOIL` 是另一条入口。[普通种子依赖](../../../raw/current/scripts/prefabs/seeds.lua#L10-L17) · [普通种子部署](../../../raw/current/scripts/prefabs/seeds.lua#L131-L137) · [具名种子依赖和部署](../../../raw/current/scripts/prefabs/veggies.lua#L176-L202) · [现代土堆候选](../../../raw/current/scripts/componentactions.lua#L1244-L1248)

## 成熟枯萎与清理

| 触发 | 实际结果 |
|---|---|
| 成熟 | `crop:Mature` 需要产物且当前未成熟、未枯萎。两株从最终产物的动画 build 取 `<产物名>01` 覆盖 `swap_grown`，清除 DIG 工作动作。野生作物还预约 `rotting`，时长为产物 `VEGGIES` 的 `perishtime` 或 `TUNING.PERISH_MED`，再加 0 到不足 1 个时段的随机秒数。已有计时器同名时由组件拒绝重复启动。[成熟门禁](../../../raw/current/scripts/components/crop.lua#L251-L258) · [成熟回调](../../../raw/current/scripts/prefabs/plant_normal.lua#L30-L45) · [同名门禁](../../../raw/current/scripts/components/timer.lua#L36-L45) |
| 普通枯萎 | `witherable` 的枯萎处理调用 `crop:MakeWithered`，停成长并把产物换成 `cutgrass`。Prefab 回调移除成熟贴图和 DIG 工作动作，停止可能存在的腐烂计时。[枯萎分派](../../../raw/current/scripts/components/witherable.lua#L51-L57)、[落状态](../../../raw/current/scripts/components/witherable.lua#L75-L90) · [组件处理](../../../raw/current/scripts/components/crop.lua#L260-L280) · [植株回调](../../../raw/current/scripts/prefabs/plant_normal.lua#L47-L53) |
| 野生作物腐烂 | `timerdone` 只接名为 `rotting` 的事件，给植株加 `rotten`、尝试强制枯萎，再把最终产物覆写为 `spoiled_food`。读档以最终帧恢复 `rotten`，现场腐烂则播放该动画及音效。[腐烂与存读](../../../raw/current/scripts/prefabs/plant_normal.lua#L155-L188) |
| 收获 | 动作候选用 `readyforharvest`／`withered`，执行尝试 `crop:Harvest(doer)`。成功时生成产物、由给定收获者接收或按株坐标落地。野生作物在有 `perishable` 的产物上按剩余腐烂时间换算新鲜度。收尾有有效农场时交给 `RemoveCrop`，否则植株自删。[候选](../../../raw/current/scripts/componentactions.lua#L352-L356) · [动作](../../../raw/current/scripts/actions.lua#L2652-L2657) · [结算](../../../raw/current/scripts/components/crop.lua#L205-L248) · [新鲜度](../../../raw/current/scripts/prefabs/plant_normal.lua#L55-L68) |
| 挖起／作祟 | 构造时 DIG 工作量为 1，成熟和枯萎回调会清除此动作。结束回调先试无收获者的 `Harvest()`；失败才按生长进度播尘土、移除株，若属于仍有效的农场则经 `RemoveCrop`。作祟回调在未成熟、未枯萎时造 `spoiled_food` 调 `crop:Fertilize`，否则尝试 `workable:Destroy`。[接线](../../../raw/current/scripts/prefabs/plant_normal.lua#L237-L256) · [挖起结算](../../../raw/current/scripts/prefabs/plant_normal.lua#L100-L128) · [作祟](../../../raw/current/scripts/prefabs/plant_normal.lua#L136-L150) |
| 本体烧尽 | 有 `product_prefab` 才结算产物。枯萎给 `ash`，未成熟给 `seeds_cooked`，成熟给该产物的 `cookable.product` 或退回烤种子。卸下植株经农场 `RemoveCrop`（如有此组件），本体移除。正在燃烧时收获的替换分支见 `crop:Harvest`；农场先烧毁时走[[reference/prefabs/legacy-farm-plots#肥力与拆除|农场自己的火灾清株]]。[烧尽回调](../../../raw/current/scripts/prefabs/plant_normal.lua#L70-L98) · [收获时着火](../../../raw/current/scripts/components/crop.lua#L205-L216) |
| 万圣夜变异 | 成熟回调按最终产物在 `VEGGIES` 中的 `halloweenmoonmutable_settings` 决定是否挂变异组件；枯萎会卸除。收到 `onhalloweenmoonmutate` 且仍有农场组件时，宿主清掉成熟数据并经农场移除原株。[挂载](../../../raw/current/scripts/prefabs/plant_normal.lua#L34-L41) · [事件接线](../../../raw/current/scripts/prefabs/plant_normal.lua#L275-L282) · [卸除](../../../raw/current/scripts/components/crop.lua#L274-L279) · [变异事件](../../../raw/current/scripts/components/halloweenmoonmutable.lua#L35-L59) |

## 关联机制导航

| 类型／对象 | 宿主接线与适用条件 | Wiki／源码入口 |
|---|---|---|
| 组件：`crop`、`witherable` | 两株主模拟都挂，成熟与枯萎接回 Prefab | [[reference/components/crop]]、[[reference/components/witherable]] · [挂载](../../../raw/current/scripts/prefabs/plant_normal.lua#L237-L241) |
| 组件：`inspectable`、`workable`、`hauntable` | 检查状态分枯萎、成熟和成长；装挖起与作祟回调 | [[reference/components/inspectable]]、[[reference/components/workable]]、[[reference/components/hauntable]] · [检查状态](../../../raw/current/scripts/prefabs/plant_normal.lua#L130-L134) · [挂载](../../../raw/current/scripts/prefabs/plant_normal.lua#L243-L256) |
| 组件：`burnable`、`propagator` | 两株装小型燃烧／传播，接自定义烧尽并清掉默认点燃和熄灭回调以保护 `persists` | [[reference/components/burnable]]、[[reference/components/propagator]] · [接线](../../../raw/current/scripts/prefabs/plant_normal.lua#L258-L263) · [燃烧帮助函数](../../../raw/current/scripts/standardcomponents.lua#L166-L175)、[传播帮助函数](../../../raw/current/scripts/standardcomponents.lua#L202-L215) |
| 组件：`timer`、`halloweenmoonmutable` | `timer` 仅地面变体构造挂载；变异由产物配置动态挂载，枯萎卸除 | [[reference/components/timer]]、[[reference/components/halloweenmoonmutable]] · [计时安装](../../../raw/current/scripts/prefabs/plant_normal.lua#L265-L273) · [变异安装](../../../raw/current/scripts/prefabs/plant_normal.lua#L34-L41) · [卸除](../../../raw/current/scripts/components/crop.lua#L274-L279) |
| 关联 Prefab／数据：产物与尘土 | 已知 `VEGGIES` 产物、燃烧／枯萎产物及挖起效果写入依赖。尘土只在结算端按档位生成，产物 build 用于成熟贴图 | [[reference/prefabs/attackfx_handpillow_petals#挖起裁决链与档位选择]] · [依赖](../../../raw/current/scripts/prefabs/plant_normal.lua#L8-L20) · [生成尘土](../../../raw/current/scripts/prefabs/plant_normal.lua#L22-L28) · [外观资源](../../../raw/current/scripts/prefabs/plant_normal.lua#L192-L205) |

## 常见陷阱与限制

- 旧种子的 `plantable.product` 传给 `crop` 作为可生成的最终产物；成熟显示也使用产物 build。现代种子的 `farmplantable.plant` 才用于选现代植株。[旧组件字段](../../../raw/current/scripts/components/plantable.lua#L1-L5) · [旧产物解析](../../../raw/current/scripts/components/grower.lua#L117-L135) · [成熟显示](../../../raw/current/scripts/prefabs/plant_normal.lua#L30-L43) · [具名种子双配置](../../../raw/current/scripts/prefabs/veggies.lua#L514-L520)
- 地面计时、普通枯萎和本体烧尽都会改动可得产物；给旧植株换产物时应核对成熟外观键、产物可生成性和熟制回退。[成熟](../../../raw/current/scripts/prefabs/plant_normal.lua#L30-L45) · [腐烂](../../../raw/current/scripts/prefabs/plant_normal.lua#L155-L178) · [烧尽](../../../raw/current/scripts/prefabs/plant_normal.lua#L70-L98)

## 验证记录

- 源码审阅：2026-11-28，Steam buildid 26797476。核对两注册、简中名称、旧种子播种与现代部署分派、保存职责、成熟、枯萎、腐烂、收获、燃烧、挖起和变异回调。
- 待核验：野生作物的原版运行态创建入口、计时过程中存读档的实测剩余时间、游戏资产的产物 build 表现。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/farming-and-planting-index|农业、栽种与地皮]]。
