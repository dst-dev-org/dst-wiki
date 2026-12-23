---
title: "暗夜灯（nightlight）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "暗影燃料驱动的四段固定光源。建成从 180 燃料起步，熄灭时清空燃料，近处另计负理智光环。陆上实例可被查理救援的复活选点纳入候选，熄灭也保留登记。"
aliases: ["nightlight", "nightlight_placer", "nightmare_torch_relic", "暗夜灯", "华丽夜灯", "暗夜灯燃料", "暗夜灯理智", "查理复活点"]
tags: [prefab, building, aura, energy]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/nightlight.lua", "prefabs/nightlight_flame.lua", "prefabs/nightmarefuel.lua", "prefabs/horrorfuel.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "prefablist.lua", "prefabs/world.lua", "prefabs/gestalt_guard.lua", "prefabs/gestalt_guard_evolved.lua", "components/fueled.lua", "components/burnable.lua", "components/firefx.lua", "components/sanityaura.lua", "components/sanity.lua", "components/nightlightmanager.lua", "components/lootdropper.lua", "stategraphs/SGwilson.lua", "actions.lua", "componentactions.lua", "simutil.lua", "entityscript.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 暗夜灯（nightlight）

## 快速判断

- 职责与适用：暗夜灯是四段 `NIGHTMARE` 燃料光源。建造完成从 180 燃料亮起，容量 540。补入噩梦燃料或纯粹恐惧可续燃，燃料见底时灭火。[宿主配置](../../../raw/current/scripts/prefabs/nightlight.lua#L53-L69)、[容量和起步](../../../raw/current/scripts/tuning.lua#L1720-L1721)、[组件配置](../../../raw/current/scripts/prefabs/nightlight.lua#L137-L145)
- 优先使用：灯光大小看火苗 FX 与分段进度。观察者在最大计算半径的一半以内时，灯体回调提供基础 `-0.05`，组件还要判断作用距离并按距离平方衰减。[理智回调](../../../raw/current/scripts/prefabs/nightlight.lua#L38-L41)、[实际光照半径](../../../raw/current/scripts/components/burnable.lua#L176-L198)、[光环组件](../../../raw/current/scripts/components/sanityaura.lua#L25-L33)
- 重要副作用：灯仍在燃烧时遭直接熄灭会清空燃料。查理救援选点使用另一条世界登记链，已登记的暗夜灯熄灭后仍可被选中。[灭火回调](../../../raw/current/scripts/prefabs/nightlight.lua#L27-L36)、[入册和撤销](../../../raw/current/scripts/components/nightlightmanager.lua#L96-L120)、[复活选点](../../../raw/current/scripts/simutil.lua#L372-L403)
- 修改边界：本页覆盖暗夜灯的燃料、光环、查理救援与锤拆。活动代币点灯见 [[reference/prefabs/carnivaldecor-lamp|盛夏夜灯]]，孢子灯芯见 [[reference/prefabs/mushroom_light|蘑菇灯与菌伞灯]]。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `nightlight` 暗夜灯 | `fn` 建 Transform、AnimState、SoundEmitter、MiniMapEntity 和 Network，置障碍与 `structure`、`wildfireprotected` 后 `SetPristine`。主模拟挂火苗、理智、燃料、拆除、作祟及检查，末尾向世界发消息 | [加载入口](../../../raw/current/scripts/prefablist.lua#L847-L848)、[构造](../../../raw/current/scripts/prefabs/nightlight.lua#L91-L160)、[实际返回](../../../raw/current/scripts/prefabs/nightlight.lua#L163-L164)、[简中 `NIGHTLIGHT`](../../../raw/current/scripts/languages/chinese_s.po#L348930-L348932) |
| `nightlight_placer` | `MakePlacer` 使用 `nightmare_torch` bank 和 build 的 `idle` | 建造预览。[返回](../../../raw/current/scripts/prefabs/nightlight.lua#L163-L164) |
| `nightmare_torch_relic` 华丽夜灯 | 皮肤文件独立注册，归 `nightlight` 皮肤表，换皮并在主模拟加皮肤音效 | [皮肤表](../../../raw/current/scripts/prefabskins.lua#L1378-L1381)、[皮肤注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L8975-L8984)、[换皮](../../../raw/current/scripts/prefabskin.lua#L1115-L1125)、[简中皮肤名](../../../raw/current/scripts/languages/chinese_s.po#L404975-L404977) |

配方要求 `TECH.MAGIC_TWO`，消耗金块 4、噩梦燃料 2 和红宝石 1。[配方](../../../raw/current/scripts/recipes.lua#L434)

## 燃料、照明与理智

- `NIGHTLIGHT_FUEL_START` 和 `NIGHTLIGHT_FUEL_MAX` 使用默认黄昏与夜晚长度，4 段黄昏加 2 段夜晚，每段 30 秒，分别得到 180 和 540 燃料。正燃料按 `floor(percent × 4) + 1` 并限制在第 4 段，180 起步处于第 2 段。点火开始燃料任务，组件默认每秒按速率 1 扣料，开局 180 秒是该基础速率的推导。[默认段长](../../../raw/current/scripts/tuning.lua#L19-L29)、[常量](../../../raw/current/scripts/tuning.lua#L1720-L1721)、[段位](../../../raw/current/scripts/components/fueled.lua#L177-L179)、[基础速率](../../../raw/current/scripts/components/fueled.lua#L83-L102)、[开启消耗](../../../raw/current/scripts/components/burnable.lua#L369-L389)、[计时扣料](../../../raw/current/scripts/components/fueled.lua#L265-L278)、[每次更新](../../../raw/current/scripts/components/fueled.lua#L325-L337)
- 两种原版材料按 `FUELTYPE.NIGHTMARE` 进同一投料路径。干的噩梦燃料基础值 180，纯粹恐惧 360，潮湿材料按 0.75 倍计，燃料精通仍可改实际加入量。动作取件，组件按容量钳制并消耗已经受理的材料，所以接近满值时投入会浪费超额部分。`canlight = false` 保持普通可点燃标签关闭，正燃料档回调直接调用 `Ignite`。[噩梦燃料](../../../raw/current/scripts/prefabs/nightmarefuel.lua#L78-L85)、[纯粹恐惧](../../../raw/current/scripts/prefabs/horrorfuel.lua#L231-L239)、[燃料常量](../../../raw/current/scripts/tuning.lua#L1681-L1687)、[候选](../../../raw/current/scripts/componentactions.lua#L1310-L1328)、[动作](../../../raw/current/scripts/actions.lua#L2189-L2214)、[投入计算](../../../raw/current/scripts/components/fueled.lua#L197-L229)、[容量钳制](../../../raw/current/scripts/components/fueled.lua#L305-L319)、[火苗接线](../../../raw/current/scripts/prefabs/nightlight.lua#L119-L123)、[普通点燃标签](../../../raw/current/scripts/components/burnable.lua#L6-L17)
- 火苗是 `nightlight_flame`，四段高端半径分别为 2、3、4、5，强度均为 0.8。运行半径由 `firefx` 按段内百分比在两端插值并周期抖动。`sanityaura:GetAura` 先检查距离平方是否在默认作用范围（半径 10）内。通过时调用灯体的 `CalcSanityAura`，读取 `burnable` 当前开启火苗的最大计算半径。观察者距离严格小于该半径的一半，回调返回基础值 `-0.05`，其余情况返回 0。组件再将回调值除以 `max(1, 距离平方)`，角色 `sanity` 继续结算免疫、吸收、倍率与其他理智来源。[火苗数据](../../../raw/current/scripts/prefabs/nightlight_flame.lua#L13-L19)、[半径更新](../../../raw/current/scripts/components/firefx.lua#L51-L85)、[取计算半径](../../../raw/current/scripts/components/burnable.lua#L186-L198)、[灯光环](../../../raw/current/scripts/prefabs/nightlight.lua#L38-L41)、[距离比较](../../../raw/current/scripts/entityscript.lua#L1439-L1441)、[衰减公式](../../../raw/current/scripts/components/sanityaura.lua#L25-L33)、[默认范围](../../../raw/current/scripts/tuning.lua#L2243)、[角色结算](../../../raw/current/scripts/components/sanity.lua#L544-L575)、[最终速率](../../../raw/current/scripts/components/sanity.lua#L590-L609)
- 燃尽进 0 段调用 `Extinguish`。直接熄灭也停止燃料任务、撤掉附属火苗并触发 `onextinguish`，暗夜灯在事件中把余量初始化为 0 并去掉 `shadow_fire`。该标签在点火时加上，月灵守卫及其进化体命中有此标签且仍燃烧的目标时会调用灭火。作祟回调仅在未空且命中基础 50% 概率时主动清空。[燃料回调及标签](../../../raw/current/scripts/prefabs/nightlight.lua#L27-L63)、[熄灭](../../../raw/current/scripts/components/burnable.lua#L481-L492)、[作祟](../../../raw/current/scripts/prefabs/nightlight.lua#L71-L88)、[概率](../../../raw/current/scripts/tuning.lua#L3061)、[守卫命中](../../../raw/current/scripts/prefabs/gestalt_guard.lua#L144-L151)、[进化体命中](../../../raw/current/scripts/prefabs/gestalt_guard_evolved.lua#L174-L181)

## 查理复活、拆除与读档

- `TheWorld` 监听 `ms_registernightlight`。暗夜灯工厂先发注册事件，管理器等该灯的 `onbuilt`、`entitywake` 或 `entitysleep` 首个监听事件才检查平台。在这次检查时未处于平台才入册并记录地图视觉节点标签；已入册实例在 `onremove` 时注销。查理救援的状态图在超时时找复活点并传送，选择已入册、节点无 `lunacyarea` 且通过传送条件的最近灯，没有合格灯才回退出生点，再回退当前坐标。选出中心后尝试寻找无洞可站偏移，选灯门禁未检查燃烧或剩余燃料。[世界挂载](../../../raw/current/scripts/prefabs/world.lua#L589-L597)、[查询和入册](../../../raw/current/scripts/components/nightlightmanager.lua#L30-L65)、[缓存与监听](../../../raw/current/scripts/components/nightlightmanager.lua#L70-L120)、[选点和偏移](../../../raw/current/scripts/simutil.lua#L369-L404)、[玩家状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L4132-L4141)
- 初始锤拆需 4 点工作量。最终按基础配方逐项折半向上取整，通常返金块 2、噩梦燃料 1、红宝石 1，生成石材倒塌表现后移除。暗夜灯挂的是手工 `burnable`，配置中只有燃料驱动的火苗及点灭监听。[锤拆](../../../raw/current/scripts/prefabs/nightlight.lua#L14-L25)、[主模拟配置](../../../raw/current/scripts/prefabs/nightlight.lua#L119-L145)、[默认返料开关](../../../raw/current/scripts/components/lootdropper.lua#L9-L14)、[公式](../../../raw/current/scripts/components/lootdropper.lua#L134-L160)、[取当前配方](../../../raw/current/scripts/components/lootdropper.lua#L242-L254)、[半价常量](../../../raw/current/scripts/tuning.lua#L155-L156)
- 余燃料由组件保存。非满值写 `fuel`（包括空灯的 0），读档后按记录重新初始化。满值时组件省略该字段，当前工厂的新实例默认 180，因而满灯存档重建时走起步值。灯本身无额外燃料存档字段。[组件存读](../../../raw/current/scripts/components/fueled.lua#L133-L143)、[构造默认值](../../../raw/current/scripts/prefabs/nightlight.lua#L137-L160)、[宿主读档顺序](../../../raw/current/scripts/entityscript.lua#L2000-L2021)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `fueled`、`burnable` | 四段、接收噩梦类型。驱动 `fire_marker` 附属火苗与点灭事件 | 主模拟消费，附属火苗以网络实体呈现 | [[reference/components/fueled]]、[[reference/components/burnable]]、[[reference/prefabs/fire]]；[火苗与燃料](../../../raw/current/scripts/prefabs/nightlight.lua#L119-L145)、[FX 构造](../../../raw/current/scripts/prefabs/nightlight_flame.lua#L21-L50) |
| `sanityaura` | 挂 `CalcSanityAura`，提供按实际光照门禁计算的基础值 | 主模拟，组件还有默认作用距离与平方衰减 | [[reference/components/sanityaura]]；[回调](../../../raw/current/scripts/prefabs/nightlight.lua#L38-L41)、[挂载](../../../raw/current/scripts/prefabs/nightlight.lua#L125-L126)、[查询](../../../raw/current/scripts/components/sanityaura.lua#L25-L33) |
| `workable`、`lootdropper`、`hauntable`、`inspectable` | 锤击摆动、按配方返料、作祟清燃料、检查 | 主模拟 | [配置](../../../raw/current/scripts/prefabs/nightlight.lua#L129-L156)、[[reference/prefabs/collapse_big|倒塌表现]] |
| 世界 `nightlightmanager` | 接工厂事件，供查理救援查询 | 主模拟，首次检查平台 | [[reference/components/nightlightmanager]]；[推送](../../../raw/current/scripts/prefabs/nightlight.lua#L156-L160)、[实际消费者](../../../raw/current/scripts/simutil.lua#L377-L395) |
| 关联燃料与资源 | 噩梦燃料和纯粹恐惧共用燃料类型；bank/build 为 `nightmare_torch` | 燃料独立物品；动画压缩包仅核声明 | [[reference/prefabs/nightmare-fuel]]；[资源与构造](../../../raw/current/scripts/prefabs/nightlight.lua#L1-L12)、[动画对象](../../../raw/current/scripts/prefabs/nightlight.lua#L94-L112) |

## 验证记录

- 源码审阅：Steam build `26474873`，核对简中与注册、四段燃料、火苗与理智、作祟和守卫熄灭、查理复活的登记和消费者、锤拆及组件存读档。
- 未覆盖：光场实际边界、皮肤资源表现、地图节点和传送检查的引擎实现。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-camp-index|营地与生活设施]]。
