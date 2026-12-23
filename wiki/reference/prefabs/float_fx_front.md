---
title: "漂浮物前后水环（float_fx_front）"
created: "2026-10-29"
updated: "2026-12-20"
type: prefab
summary: "海面漂浮物的前后两层本地水环。非专服端的 floater 分池取用、挂到宿主循环播放，离水通常回池，侵蚀时随主体淡出。"
aliases: ["float_fx_front", "float_fx_back", "float_fx", "漂浮水环", "浮物水环"]
tags: [prefab, fx, server-client]
size_class: simple
dst_build: "steam-buildid:27519578"
sources: ["prefabs/float_fx.lua", "components/floater.lua", "prefabs/pumpkin_bomb.lua", "simutil.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 漂浮物前后水环（float_fx_front）

## 快速判断

- 职责与适用：物品/实体浮在海面时脚下的**前后两层水环动画实体**：非联网（无 AddNetwork），Transform＋AnimState，海洋着色 SetOceanBlendParams；front 层正常深度、back 层压入 LAYER_BACKGROUND。成对使用。[工厂](../../../raw/current/scripts/prefabs/float_fx.lua#L6-L32)
- 优先使用：查"物品浮在水上的一圈水"选本页；主消费者是 floater 组件（客户端落水表现），另 pumpkin_bomb 碎块直接复用。
- 重要副作用：工厂即显式循环播放（`PlayAnimation(anim, true)`），**无自删路径**——寿命完全由生成方管理（回池、移除或 ErodeAway）。[动画](../../../raw/current/scripts/prefabs/float_fx.lua#L22-L29)
- 修改边界：工厂直接设 persists=false，无 SetPristine 或主客分支；floater 生成路径只装在非专用机器上（landeddirty 监听包在 `not TheNet:IsDedicated()` 内）。[监听](../../../raw/current/scripts/components/floater.lua#L11-L44)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `float_fx_front` | common_fn(true)：CreateEntity → Transform＋AnimState → persists=false → NOBLOCK/FX/ignorewalkableplatforms 标签 → build `float_fx`＋海洋着色 → bank `float_front`、播 `idle_front_small`（显式循环） | 正常渲染层；默认 small 尺寸动画。[工厂实现](../../../raw/current/scripts/prefabs/float_fx.lua#L6-L24)、[注册](../../../raw/current/scripts/prefabs/float_fx.lua#L42) |
| `float_fx_back` | common_fn(false)：同上，bank `float_back`、播 `idle_back_small`（显式循环） | 追加 SetLayer(LAYER_BACKGROUND) 背景层。[工厂](../../../raw/current/scripts/prefabs/float_fx.lua#L26-L29)、[注册](../../../raw/current/scripts/prefabs/float_fx.lua#L43) |

两注册名均无 NAMES 条目，标题中文为已核验效果描述，非官方译名。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：floater（宿主侧） | OnLandedClient 按需从前后两个池取用，统一 `SetParent` 到宿主并设置局部偏移和缩放，按 `SetSize` 的 size 覆写播 `idle_front/back_"..size`；离开水面 OnNoLongerLandedClient 通常回收，已标侵蚀则移除仍有效的水环 | 仅非专用机器；由 `_is_landed` net_bool 的 landeddirty 驱动 | [[reference/components/floater]]；[挂接](../../../raw/current/scripts/components/floater.lua#L134-L138)、[取用](../../../raw/current/scripts/components/floater.lua#L201-L217)、[分池](../../../raw/current/scripts/components/floater.lua#L289-L342)、[离水](../../../raw/current/scripts/components/floater.lua#L247-L282) |
| 净值：floater._is_landed / _erode_time | landeddirty 触发取用或清理；erodetimedirty 记 `_eroding`，对已有 fx 调 ErodeAway(腐蚀时长) | net_bool/net_float，主模拟写、非专用读 | [净值与监听](../../../raw/current/scripts/components/floater.lua#L11-L44)、[净值与宿主移除](../../../raw/current/scripts/components/floater.lua#L58-L69) |
| API：ErodeAway | 腐蚀淡出替代直接移除：默认 1 秒逐帧 SetErosionParams 后 Remove，并回调 floater:Erode | 传入时长可调；simutil 全局函数 | [实现](../../../raw/current/scripts/simutil.lua#L575-L597) |
| 生成者：pumpkin_bomb | 炸碎的南瓜碎块落水时从同一对池取用本 fx（显式 small 动画、SetParent）；腐蚀时随碎块一起 ErodeAway，不回池 | 碎块为非联网本地实体（[碎块工厂](../../../raw/current/scripts/prefabs/pumpkin_bomb.lua#L196-L218)）；承载爆炸特效的实体联网但其 OnEntityWake 在 SetPristine 前设置（[L295-L320](../../../raw/current/scripts/prefabs/pumpkin_bomb.lua#L295-L320)），仅非专服端首次唤醒时本地抛掷 | [碎块落水](../../../raw/current/scripts/prefabs/pumpkin_bomb.lua#L238-L254)、[腐蚀](../../../raw/current/scripts/prefabs/pumpkin_bomb.lua#L256-L264) |
| 资源 | anim/float_fx.zip（build `float_fx`；bank `float_front`/`float_back` 两个） | 声明与使用已核验，包内容未解包 | [资产声明](../../../raw/current/scripts/prefabs/float_fx.lua#L1-L4) |

## 典型接入

### 复用成对漂浮水环

- 前提与选择：下例直接创建非联网实体，绕过池，SpawnPrefab 后按需 SetParent 或定位；必须自己负责移除——这是与大多数"播完自删"FX 的关键差异。
- 生效与撤销：显式循环动画不会自然结束；离开水面直接 Remove，要淡出用 `ErodeAway(fx)`。
- 原版依据：floater 缺少可复用水环时才新建，复用时重置缩放。宿主移除时仅在未标记侵蚀时主动回收。pumpkin_bomb 也从池取用，但把水环挂到碎块后自行侵蚀。

```lua
local front = SpawnPrefab("float_fx_front")
front.entity:SetParent(inst.entity)
front.AnimState:PlayAnimation("idle_front_small", true) -- 显式循环
-- back 同理：SpawnPrefab("float_fx_back") + "idle_back_small"
-- 离开水面：front:Remove()；要淡出：ErodeAway(front)
```

- 调整与验证：floater 用 `idle_front_"..size` 覆写尺寸（size 由 SetSize 设置，源码注释 small/med/large）；bank 内非 small 动画是否齐全未解包核验。

## 常见陷阱与限制

- **边界：没有自删路径**：工厂无 animover 监听、动画显式循环（[工厂](../../../raw/current/scripts/prefabs/float_fx.lua#L22-L29)），忘记移除会永久留环；照抄"播完即删"的其他 FX 习惯会泄漏实体。
- **边界：非联网、各机本地生成**：专用服务器上 floater 不挂监听不生成（[floater](../../../raw/current/scripts/components/floater.lua#L41-L44)）；各客户端看到的是自己的本地水环。
- **误区：bank 叫 float_fx**：build 才是 `float_fx`，front/back 各用 `float_front`/`float_back` 两个 bank；换 bank 时别照抄 build 名。[工厂](../../../raw/current/scripts/prefabs/float_fx.lua#L19-L28)
- **边界：水环不带 SoundEmitter**。需要水声时请用带发声器的宿主播放。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。漂浮水环按前后层分池、统一父挂。正常离水时回收，侵蚀时移除，南瓜碎块在非专服端取用后自行侵蚀。仅静态核对，未实机测试。
- 源码审阅：2026-10-30，Steam buildid 26230496；54 行工厂全文、floater 组件落水/移除/腐蚀链与净值、pumpkin_bomb 碎块路径、ErodeAway 实现、NAMES 检索（无命中）已核验；动画包内容与 size 覆写动画齐全性、水面实际渲染效果未核验。
- 游戏运行：未运行。
- 结构检查：validate_page、validate_source_links --strict、label-check 通过（结果见本批交付报告）。

返回 [[index/reference/prefabs/fx-water-index|水面、航海与船件]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-1）。
