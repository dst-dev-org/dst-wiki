---
title: "floater"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "物品/物件水面漂浮表现：落水时切换漂浮动画、生成前后水面特效、推漂浮事件，服务端另附湿度和降温。"
aliases: ["漂浮", "floater", "物品漂浮", "水面特效"]
tags: [component]
dst_build: "steam-buildid:27519578"
sources: ["components/floater.lua", "standardcomponents.lua", "simutil.lua", "prefabskin.lua", "prefabs/axe.lua", "components/map.lua", "entityscript.lua", "prefabs/winona_holoitems.lua", "componentactions.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# floater

## 快速判断

- 职责与适用：可落实体（多为 inventoryitem）接触海面时的表现层组件：服务端检测落水并加湿/降温/推事件，非专服端从前后两个 `EntityPool` 取 `float_fx_front`/`float_fx_back`，统一挂到宿主并设局部偏移和缩放（[取用](../../../raw/current/scripts/components/floater.lua#L201-L217)、[挂接](../../../raw/current/scripts/components/floater.lua#L134-L138)、[分池](../../../raw/current/scripts/components/floater.lua#L289-L331)、[监听](../../../raw/current/scripts/components/floater.lua#L3-L44)）。
- 优先使用：物品类 prefab 用 `MakeInventoryFloatable(inst, size, offset, scale, swap_bank, float_index, swap_data)` 一站式挂载（[包装](../../../raw/current/scripts/standardcomponents.lua#L1565-L1581)），`prefabs/*.lua` 中 453 个文件命中 `MakeInventoryFloatable(`，剔除[仅注释命中](../../../raw/current/scripts/prefabs/winona_holoitems.lua#L164-L167)后为 452 个文件；前后层产物见 [[reference/prefabs/float_fx_front|漂浮水面特效]]。
- 重要副作用：未被持有的物品落水时调用 `inventoryitem:MakeMoistureAtLeast(OCEAN_WETNESS)`（`likewateroffducksback` 除外），并设置温度百分比上限（[加湿](../../../raw/current/scripts/components/floater.lua#L173-L178)）。主模拟开始和停止漂浮时分别推 `floater_startfloating`、`floater_stopfloating`（[开始](../../../raw/current/scripts/components/floater.lua#L193-L195)、[停止](../../../raw/current/scripts/components/floater.lua#L237-L245)）。
- 修改边界：`ShouldShowEffect` 只调 `Map:IsOceanAtPoint(x, 0, z, nil)`，不传障碍标志。原版查询本身要求海洋地皮、非可视地面且此处无平台（[调用](../../../raw/current/scripts/components/floater.lua#L129-L132)、[地图判定](../../../raw/current/scripts/components/map.lua#L105-L109)）。

## 关键接口

| 接口／字段 | 签名或已核验类型 | 条件、作用与证据 |
|---|---|---|
| `SetIsObstacle()` | 无参 | 固定设 `is_obstable = true`，关闭飞溅、清零 `bob_percent`，主模拟还会解绑两项自动落地／离地监听。传 `false` 不能撤销（[实现](../../../raw/current/scripts/components/floater.lua#L71-L79)）。 |
| `SetSize(size)` | "small"/"med"/"large" | 选择特效动画档位（[实现](../../../raw/current/scripts/components/floater.lua#L81-L84)）。 |
| `SetVerticalOffset(offset)` / `SetScale(scale)` | offset: number；scale: number 或 {x,y,z} | 特效高度与三轴缩放，已生成特效即时应用（[实现](../../../raw/current/scripts/components/floater.lua#L86-L117)）。 |
| `SetBankSwapOnFloat(should_bank_swap, float_index, swap_data)` | float_index 负值=左 | 漂浮时切 `floating_item` bank 定格并按 swap_data 覆盖 `swap_spear` 符号（[设值](../../../raw/current/scripts/components/floater.lua#L119-L123)、[切换动画](../../../raw/current/scripts/components/floater.lua#L144-L164)）。 |
| `SetSwapData(swap_data)` | `{bank, anim, sym_name/sym_build}` | 仅换覆盖数据不启用 bank 切换（[实现](../../../raw/current/scripts/components/floater.lua#L125-L127)）。 |
| `IsFloating()` | → `bool` | 当前是否处于漂浮表现（[实现](../../../raw/current/scripts/components/floater.lua#L140-L142)）。 |
| `Erode(erode_time)` | 秒 | 主模拟显示中才置 `_erode_time` netvar，非专服端收到脏事件后标记 `_eroding`，对已有前后特效 `ErodeAway`（[监听回调](../../../raw/current/scripts/components/floater.lua#L20-L30)、[实现](../../../raw/current/scripts/components/floater.lua#L231-L235)、[消费](../../../raw/current/scripts/simutil.lua#L582-L583)）。 |

## 典型接入

### 让手持物品漂浮在水面

- 前提与选择：联网物品在双端公共构造、`SetPristine` 前调用 `MakeInventoryFloatable`，让两端都创建网络变量。以下片段假定已加载 `anim/swap_axe.zip`，自定义物品按实际资源替换符号、build 与复原动画（[资源](../../../raw/current/scripts/prefabs/axe.lua#L1-L5)、[斧头参数](../../../raw/current/scripts/prefabs/axe.lua#L38-L47)、[接入](../../../raw/current/scripts/prefabs/axe.lua#L88-L98)）。
- 生效与撤销：默认由主模拟的 `on_landed`／`on_no_longer_landed` 驱动。宿主销毁改由组件 `OnRemoveEntity` 调服务端离水方法，显示中才推停漂事件；此时实体已清理事件回调，不能依赖旧监听收到它。非专服端平时离水回收有效特效，腐蚀中离水则直接移除有效特效；销毁钩子跳过腐蚀中的回收（[监听与销毁](../../../raw/current/scripts/components/floater.lua#L35-L69)、[销毁顺序](../../../raw/current/scripts/entityscript.lua#L1749-L1765)、[离水](../../../raw/current/scripts/components/floater.lua#L237-L245)、[客户端清理](../../../raw/current/scripts/components/floater.lua#L247-L267)、[回收](../../../raw/current/scripts/components/floater.lua#L269-L282)）。
- 原版依据：皮肤应用后需重放漂浮状态与动画（[prefabskin](../../../raw/current/scripts/prefabskin.lua#L123-L139)）；`componentactions` 以 `IsFloating` 判定"地上机器"动作（[消费](../../../raw/current/scripts/componentactions.lua#L542)）；允许飞溅且宿主清醒、物品未被持有时，温度百分比降幅超过阈值才换 `hot_splash`（[[reference/prefabs/splash|splash 族页]]；[热溅判定](../../../raw/current/scripts/components/floater.lua#L180-L183)、[飞溅生成](../../../raw/current/scripts/components/floater.lua#L186-L191)）。

```lua
-- 联网 prefab 公共构造，在 SetPristine 前执行
MakeInventoryFloatable(inst, "small", 0.2, {1.0, 0.6, 1.0})
-- 需要漂浮时换动画才用：
inst.components.floater:SetBankSwapOnFloat(true, -11, {sym_name = "swap_axe", sym_build = "swap_axe"})
```

- 调整与验证：offset 是特效相对宿主的高度（默认 0）；`bob_percent` 控制浮动幅度参数（默认 1，[字段](../../../raw/current/scripts/components/floater.lua#L55)、[应用](../../../raw/current/scripts/components/floater.lua#L215)）。

## 常见陷阱与限制

- `MakeInventoryFloatable` 的 `swap_bank` 参数名虽含 bank，实际传的是"是否启用 bank 切换"布尔（[包装](../../../raw/current/scripts/standardcomponents.lua#L1577-L1580)），与组件接口名不同。
- 默认物品依赖物理落地事件：把实体直接 `SetPosition` 到海面而不触发 `on_landed` 不会出现特效；客户端特效由 `_is_landed` 的 `landeddirty` 事件驱动，dedicated 服务器不生成（[netvar](../../../raw/current/scripts/components/floater.lua#L58-L59)）。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。漂浮前后层分池。障碍模式解绑主模拟落地监听，水域查询不传障碍标志，销毁改走组件钩子。453 个命中文件含 1 个纯注释。仅静态核对，未实机测试。
- 源码审阅：2026-10-28，steam-buildid:26230496，覆盖组件全文、standardcomponents 包装、simutil 腐蚀链、prefabskin/componentactions 消费点；未运行游戏。
- 结构检查：validate_page.py、validate_source_links.py 与 Lua 语法探针通过。
- 2026-11-01 build 26335394：本页 sources 所引文件原始字节本轮全部未变（哈希等价批量沿用，无语义修订），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-3）。
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-02）。
