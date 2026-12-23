---
title: "纸灯笼花瓣飘落特效（lantern_flower_fx_held）"
created: "2026-10-29"
updated: "2026-12-20"
type: prefab
summary: "纸灯笼皮肤提灯的飘落花瓣特效组：手持形态分批调度 42 个本地花瓣，地面形态关闭时按存活时间选择直接移除或播放收尾。小熊软糖灯沿用这套机制。"
aliases: ["lantern_flower_fx_held", "lantern_flower_fx_ground", "纸灯笼特效", "纸灯笼花瓣", "提灯花瓣特效"]
tags: [prefab, fx, lifecycle, server-client]
size_class: standard
dst_build: "steam-buildid:27519578"
sources: ["prefabs/lantern_flower_fx.lua", "prefabs/lantern_insect_fx.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "prefabs/mininglantern.lua", "components/equippable.lua", "languages/chinese_s.po", "prefabs/lantern_dessert_fx.lua", "prefabs/lantern_gothic_fx.lua", "prefabs/lantern_winter_fx.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 纸灯笼花瓣飘落特效（lantern_flower_fx_held）

## 快速判断

- 职责与适用：纸灯笼（官方皮肤译名，见下）提灯的飘落花瓣特效组。一个工厂文件注册 `lantern_flower_fx_held` 与 `lantern_flower_fx_ground` 两个 Prefab：主模拟执行 [lantern_on](../../../raw/current/scripts/prefabskin.lua#L3483-L3525) 时按 `inventoryitem.owner` 选择。有直接持有者时用 held，否则用 ground。held 发射器本体无 AnimState，可见物是非专服端分批创建的本地花瓣，最多 42 个；ground 是联网动画实体。
- 优先使用：查"纸灯笼／花瓣飘落特效"选本页；本页也说明 dessert／gothic／insect／winter 共用的调度与清理机制。提灯照明不来自本工厂：照明是独立 `lanternlight` 实体（`entity:AddLight()`）。[照明实体](../../../raw/current/scripts/prefabs/mininglantern.lua#L206-L230)
- 重要副作用：花瓣只在有图形端的机器上由发射器用 DoTaskInTime 拉起并按 animover 自我重播；专服上 held 只剩联网空壳。地面实体靠 animover 在 petal_loop 上自循环，KillFX 在存活时间为零时立即删除，正值时先标记 killed，等播完 pst 再删。
- 修改边界：本工厂无 AddLight／Light 组件、无 SoundEmitter；花瓣实体非联网、不入存档（persists=false）。动画循环参数与端分界见下表；换肤清理协议在 [lantern_clear_fn](../../../raw/current/scripts/prefabskin.lua#L3553-L3567)。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `lantern_flower_fx_held` | heldfn → Transform／Network＋FX 标签 → 非专服调度 6 股×7 变体花瓣（本地实体，非 SpawnPrefab）→ SetPristine → 主模拟 persists=false | 发射器本体无 AnimState；不安装 KillFX；花瓣 bank lantern_flower_fx、build lantern、符号 petal、动画 petalfall1..7。[发射器](../../../raw/current/scripts/prefabs/lantern_flower_fx.lua#L71-L104)、[花瓣构造](../../../raw/current/scripts/prefabs/lantern_flower_fx.lua#L35-L58) |
| `lantern_flower_fx_ground` | groundfn → Transform／AnimState／Network＋FX 标签 → petal_pre → SetPristine → 主模拟 POPULATING 直入 petal_loop 随机帧、监听 animover、安装 KillFX | 联网动画实体；persists=false；动画 pre／loop／pst 未显式传循环参数，loop 靠 animover 重播。[构造](../../../raw/current/scripts/prefabs/lantern_flower_fx.lua#L119-L151)、[注册](../../../raw/current/scripts/prefabs/lantern_flower_fx.lua#L153-L154) |

皮肤键 `STRINGS.SKIN_NAMES.lantern_flower` 为"纸灯笼"（官方译名）；未发现 FX 注册名的直接 NAMES 翻译条目，标题"花瓣飘落特效"是按 petalfall 动画名写的已核验效果描述，非官方译名。[译名](../../../raw/current/scripts/languages/chinese_s.po#L402539-L402542)。alt 皮肤 `lantern_flower_alt`（build_name_override 同为 lantern_flower）复用同一组 FX。[alt 定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L7641-L7651)

### 与同族的同构关系

以 lantern_flower 为基准逐个比对 dessert／gothic／insect／winter，五个工厂共用相同的移动判断、动画重播与地面清理流程。heldfn 安排 6 股×7 个变体，股距 86/6 帧，偏移为 1/7/13/30/41/58/67 帧。地面形态通常由 pre 进入 loop，POPULATING 时直接从 loop 随机帧开始。各工厂的资源、动画和注册名如下。

| 工厂文件 | bank | 花瓣符号覆盖 | 花瓣动画前缀 | 注册名 |
|---|---|---|---|---|
| lantern_flower_fx.lua | `lantern_flower_fx` | `petal` | `petalfall` | …_fx_held／…_fx_ground |
| lantern_dessert_fx.lua | `lantern_dessert_fx` | `glowflake` | `petalfall` | `lantern_dessert_fx_held`／`lantern_dessert_fx_ground` |
| [lantern_gothic_fx.lua](../../../raw/current/scripts/prefabs/lantern_gothic_fx.lua#L46-L52) | `lantern_gothic_fx` | `glowflake` | `glowfall` | 同上结构 |
| lantern_insect_fx.lua | `lantern_insect_fx` | `glowflake` | `petalfall` | 同上结构 |
| [lantern_winter_fx.lua](../../../raw/current/scripts/prefabs/lantern_winter_fx.lua#L46-L52) | `lantern_winter_fx` | `snowflake` | `snowfall` | 同上结构 |

insect 和 dessert 都用 `glowflake`（同 gothic）及 `petalfall`（同 flower），各用自己的 bank 和皮肤 build。[insect 花瓣](../../../raw/current/scripts/prefabs/lantern_insect_fx.lua#L46-L52)、[dessert 花瓣](../../../raw/current/scripts/prefabs/lantern_dessert_fx.lua#L35-L58)。[小熊软糖灯](../../../raw/current/scripts/prefabs/skinprefabs.lua#L7616-L7627)传入 `glowflake` 与 `lantern_dessert_fx`，偏移为 (67, -7, 0)。宿主按两项[覆盖地面实体](../../../raw/current/scripts/prefabskin.lua#L3512-L3516)，手持花瓣自行覆盖。见[手持调度](../../../raw/current/scripts/prefabs/lantern_dessert_fx.lua#L71-L104)、[地面清理与注册](../../../raw/current/scripts/prefabs/lantern_dessert_fx.lua#L106-L154)。其他同族页见 [[reference/prefabs/lantern_gothic_fx_held]]／[[reference/prefabs/lantern_insect_fx_held]]／[[reference/prefabs/lantern_winter_fx_held]]。crystal 与 tesla 是另外两种更简单的工厂，不在此同构组：[[reference/prefabs/lantern_crystal_fx_ground]]／[[reference/prefabs/lantern_tesla_fx_held]]。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 来源皮肤：lantern_flower | fx_prefab 表第 1／2 项经 SKIN_FX_PREFAB 保存，lantern_init_fn 读出为 _heldfx／_groundfx | 仅主模拟（init_fn 有 ismastersim 分界）；提灯无皮肤时不接 FX | [皮肤定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L7629-L7639)、[映射保存](../../../raw/current/scripts/prefabskin.lua#L4153-L4155)、[init_fn](../../../raw/current/scripts/prefabskin.lua#L3527-L3551) |
| 宿主事件：lantern_on／lantern_off | 提灯 turnon／turnoff 推送事件，宿主监听后生成／Kill 本组 FX；unequipped 与 onremove 也触发 lantern_off | 仅主模拟。turnon 要求燃料非空。初始化皮肤时若 machine.ison 为真，也会直接调用 lantern_on | [开](../../../raw/current/scripts/prefabs/mininglantern.lua#L64-L89)、[关](../../../raw/current/scripts/prefabs/mininglantern.lua#L91-L110)、[监听](../../../raw/current/scripts/prefabskin.lua#L3541-L3544)、[初始调用](../../../raw/current/scripts/prefabskin.lua#L3548-L3550)、[unequipped 推送](../../../raw/current/scripts/components/equippable.lua#L122) |
| held 装载协议 | SpawnPrefab(held) → SetParent(owner.entity)＋Follower:FollowSymbol(owner.GUID, "swap_object", 67, -7, 0) | Follower 由宿主添加；本工厂不建 Follower | [装载](../../../raw/current/scripts/prefabskin.lua#L3489-L3502) |
| ground 落地协议 | SpawnPrefab(ground) → SetParent(inst.entity)（inst 为提灯）；有 KillFX 时再监听提灯 enterlimbo 记录 _lastpos | 仅 ground 装此监听；held 不装 | [落地](../../../raw/current/scripts/prefabskin.lua#L3508-L3522)、[enterlimbo](../../../raw/current/scripts/prefabskin.lua#L3442-L3461) |
| 移动门控 | CheckMoving 周期比较发射器父级位置，记录 ismoving。step 1/2/4/5 只在创建和每次 animover 时按此值显隐 | 仅非专服；step 0/3 恒显 | [显隐](../../../raw/current/scripts/prefabs/lantern_flower_fx.lua#L15-L33)、[首次调用](../../../raw/current/scripts/prefabs/lantern_flower_fx.lua#L51-L55)、[CheckMoving](../../../raw/current/scripts/prefabs/lantern_flower_fx.lua#L60-L69)、[调度](../../../raw/current/scripts/prefabs/lantern_flower_fx.lua#L80-L93) |
| 照明分工 | 本组 FX 无 Light；照明由 turnon 生成的 lanternlight 实体承担（强度／半径随燃料插值） | lanternlight 独立联网实体，非本工厂产物 | [照明实体](../../../raw/current/scripts/prefabs/mininglantern.lua#L206-L230)、[燃料插值](../../../raw/current/scripts/prefabs/mininglantern.lua#L34-L41) |
| 资源 | anim/dynamic/lantern_flower.zip＋PKGREF lantern_flower.dyn；bank lantern_flower_fx、build lantern | 声明与使用已核验，包内容未解包 | [资源声明](../../../raw/current/scripts/prefabs/lantern_flower_fx.lua#L1-L5) |

## 典型接入

### 复用花瓣流或调整密度

- 前提与选择：模组皮肤要仿"边走边飘落"效果时，照抄 heldfn 协议：发射器为联网 FX 实体，花瓣用普通 CreateEntity 本地函数创建（不经 SpawnPrefab、无 Network），持有者移动状态由 CheckMoving 写入发射器字段。
- 生效与撤销：花瓣随 animover 重播把自身 SetPosition 到发射器世界坐标（非父子跟随）；发射器被 Remove 后，花瓣下次 animover 检测到 petalemitter 失效即 Remove。[重播与跟随](../../../raw/current/scripts/prefabs/lantern_flower_fx.lua#L19-L33)
- 原版依据：宿主侧装载／清理见上表；换肤走 lantern_clear_fn 统一 lantern_off。

```lua
-- 股间隔与变体偏移（源码常量，单位帧）
-- 自有工厂内：inst 为发射器，CreatePetal 为本地花瓣构造函数。
-- 仅在非专服分支执行这份调度；这里只示范每股的第一个变体。
for i = 0, 5 do
    local delay = i * 86 / 6 * FRAMES
    inst:DoTaskInTime(delay + FRAMES, CreatePetal, 1, i)
end
-- 其余变体按 7/13/30/41/58/67 帧偏移调度。
```

- 调整与验证：改股数／偏移只动 heldfn 调度表；脚本拼出 petalfall1..7，动画包内容未解包，新增变体需自备动画。

## 常见陷阱与限制

- **误区：花瓣是联网实体**：CreatePetal 创建的是无 Network 组件的本地实体（源码注释 Non-networked entity），专服上完全不存在；只有发射器本体联网。想同步花瓣状态必须自建 netvar 协议。[花瓣构造](../../../raw/current/scripts/prefabs/lantern_flower_fx.lua#L35-L58)
- **误区：KillFX 立即删除地面实体**：ground 的 KillFX 在 `inst:GetTimeAlive() > 0` 时只置 `killed = true`，由 animover 处理器切 petal_pst、播完才 Remove；否则直接 Remove。held 变体没装 KillFX，宿主 lantern_off 直接 Remove。[KillFX](../../../raw/current/scripts/prefabs/lantern_flower_fx.lua#L7-L13)、[收尾](../../../raw/current/scripts/prefabs/lantern_flower_fx.lua#L106-L117)、[宿主分派](../../../raw/current/scripts/prefabskin.lua#L3463-L3481)
- **边界：宿主符号覆盖对 held 跳过**：lantern_on 覆盖皮肤符号前检查 `AnimState ~= nil`，held 发射器没有 AnimState，实际符号覆盖由每个花瓣各自 OverrideItemSkinSymbol 完成。[宿主检查](../../../raw/current/scripts/prefabskin.lua#L3493-L3497)、[花瓣覆盖](../../../raw/current/scripts/prefabs/lantern_flower_fx.lua#L48)
- **边界：拾起位置还原依赖 enterlimbo**：拾起点亮提灯时变换先被清、lantern_off 后到，ground 实体靠 enterlimbo 记录的 _lastpos（含父级旋转换算）落回拾起点，存活时间为正时再播 pst；绕过宿主协议直接操作 FX 不会得到该还原。[enterlimbo](../../../raw/current/scripts/prefabskin.lua#L3442-L3461)

## 验证记录

- 源码审阅：2026-10-30，Steam buildid 26230496；完整 155 行工厂、flower／flower_alt 皮肤定义与 fx_prefab 映射、SKIN_FX_PREFAB 保存、lantern_init_fn／on／off／enterlimbo／clear_fn、mininglantern turnon／turnoff／lanternlight／ondropped、equippable 的 unequipped 推送点、皮肤译名检索已核验；gothic／insect／winter 三文件逐对 diff 同构已核验。未覆盖：动画包内容未解包、最终视觉、花瓣重播时序实测、引擎侧 skin init_fn 调用点。
- 游戏运行：未运行。
- 结构检查：validate_page 与 validate_source_links --strict 通过（实际结果见本批交付报告）。

返回 [[index/reference/prefabs/fx-skin-index|皮肤与装备挂件]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-03）。

- 2026-12-20 按 Steam buildid 27519578 核对。小熊软糖灯并入五组同构提灯特效。按直接持有者选形态。非专服分批调度 42 个本地花瓣，在创建和重播时检查显隐。地面关闭时存活时间为正才播收尾。仅静态核对，未实机测试。
