---
title: "沉没与单点水花（splash_sink 族）"
created: "2026-11-01"
updated: "2026-12-20"
type: prefab
summary: "实体沉没水花 splash_sink（SINKENTITY 选档协议）、海洋漩涡传送门水花 oceanwhirlportal_splash 与 pigshrine 泥花 mudpuddle_splash 三种通用表表现。"
aliases: ["splash_sink", "oceanwhirlportal_splash", "mudpuddle_splash", "沉没水花", "下沉水花", "漩涡传送门水花", "泥坑水花"]
tags: [prefab, fx]
dst_build: "steam-buildid:27519578"
sources: ["fx.lua", "ocean_util.lua", "prefabs/world.lua", "prefabs/oceanwhirlbigportal.lua", "prefabs/oceanwhirlportal.lua", "prefabs/bootleg.lua", "stategraphs/SGwilson.lua", "prefabs/tumbleweed.lua", "prefabs/monkeyhut.lua", "prefabs/waterplant_seed.lua", "components/flotsamgenerator.lua", "components/floater.lua", "components/oceanwhirlportalphysics.lua", "components/wagpunk_arena_manager.lua", "prefabs/wagpunk_floor_kit.lua", "prefabs/pigshrine.lua", "languages/chinese_s.po", "prefabs/fx.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 沉没与单点水花（splash_sink 族）

## 快速判断

- 职责与适用：三个落点表现注册——`splash_sink`（实体被水吞没／离场的下沉水花，SINKENTITY 选档协议主用）、`oceanwhirlportal_splash`（海洋漩涡传送门传送船只时入口／出口成对水花）、`mudpuddle_splash`（pigshrine 建筑建成／受击／被砸泥花）。机制互不相同，按小节分工；协议公共部分见 [[reference/mechanisms/generic-fx-factory|通用 FX 工厂]]。[条目](../../../raw/current/scripts/fx.lua#L1518-L1524)、[传送门花](../../../raw/current/scripts/fx.lua#L1689-L1698)、[泥花](../../../raw/current/scripts/fx.lua#L1466-L1472)
- 优先使用：实体从世界消失于水面需要水花→`splash_sink` 或整套 `GetSinkEntityFXPrefabs` 协议；漩涡传送门表现→`oceanwhirlportal_splash`；猪神殿类泥花借用→`mudpuddle_splash`。
- 重要副作用：无组件纯表现；`splash_sink` 与传送门花 fn 设海洋混合参数（贴水面着色）；泥花 `fn=fns.FinalOffset3`。
- 修改边界：全部落点式一次性；SINKENTITY 出图回退是 `splash_ocean`、虚空档是 fallingswish 烟，都不是本页注册；泥花唯一消费者是 pigshrine。[协议](../../../raw/current/scripts/ocean_util.lua#L188-L208)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `splash_sink` | 通用表条目 → 代理重启，非专服端延后取本地表现 | bank/build=`splash_water_drop`，anim=`idle_sink`，音效 `water/splash/small`；fn=`SetOceanBlendParams`。[条目](../../../raw/current/scripts/fx.lua#L1518-L1524) |
| `oceanwhirlportal_splash` | 同上协议 | 复用 `merm_king_splash` 资源（同名独立注册另有条目 [L1714-L1719](../../../raw/current/scripts/fx.lua#L1714-L1719)）；`tint=Vector3(0.5, 0.5, 1)`，默认 alpha 为 1，无声。`fn` 只设最终偏移 1 和海洋混合。[条目](../../../raw/current/scripts/fx.lua#L1689-L1698) |
| `mudpuddle_splash` | 同上协议 | bank/build=`mudsplash`，anim=`anim`，音效 `dontstarve/creatures/pengull/splash`，`fn=fns.FinalOffset3`。[条目](../../../raw/current/scripts/fx.lua#L1466-L1472) |

简中 [译名表](../../../raw/current/scripts/languages/chinese_s.po) 定向检索无这 3 个注册名的显示名键；标题中文为已核验效果描述，非官方译名。

## 关联机制导航

### splash_sink：SinkEntity 选档协议与离场点

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 协议：SINKENTITY_PREFABS | `OCEAN={splash_sink}`、`VOID={fallingswish_*}`、`FALLBACK={splash_ocean}` 三档；`GetSinkEntityFXPrefabs` 按地图边界与 tile 选档，出图强制回退 | ocean_util 全局；world.lua 把三组名加入预载 | [表](../../../raw/current/scripts/ocean_util.lua#L188-L192)、[选档](../../../raw/current/scripts/ocean_util.lua#L193-L208)、[预载](../../../raw/current/scripts/prefabs/world.lua#L292-L296) |
| 消费者：SinkEntity | 先掉落库存，再按选档逐个落花，带 `irreplaceable` 或 `shoreonsink` 的实体尝试冲岸，找不到岸点时遍历多人传送门。其余 `Remove` | 服务端；落花本身不决定物品去留 | [流程](../../../raw/current/scripts/ocean_util.lua#L210-L250)、fx 在 [L228-L233](../../../raw/current/scripts/ocean_util.lua#L228-L233) |
| 复用：oceanwhirlbigportal | 大传送门 `SplashWhirlportal` 对被传送者走同一 `GetSinkEntityFXPrefabs` | 主模拟收到 `migration_activate` 且有 `data.doer` 时按其位置选档。新增 `IsEnabled` 查图标，此回调未用它判断 | [调用](../../../raw/current/scripts/prefabs/oceanwhirlbigportal.lua#L213-L224)、[事件](../../../raw/current/scripts/prefabs/oceanwhirlbigportal.lua#L355-L361)、[图标](../../../raw/current/scripts/prefabs/oceanwhirlbigportal.lua#L43-L45) |
| 玩家浮具状态 | SGwilson `float_let_go`：手持浮具离手落水，普通分支第 36 帧找不到替代浮具且原手持物仍有效时落一枚。wx78 分支第 34 帧若手持物有 `playerfloater` 组件并在 `LetGo` 后仍有效，就落一枚；`float_hop_pre` 踏水跳第 6 帧落一枚于 (x,0,z) | 服务端状态图帧事件；`float_hop_pre` 跑到第 6 帧即出水花，不要求当时仍有浮具 | [float_let_go](../../../raw/current/scripts/stategraphs/SGwilson.lua#L26644-L26768)、[hop](../../../raw/current/scripts/stategraphs/SGwilson.lua#L26850-L26880) |
| 杂物离场点 | 风滚草离开有效地面 [tumbleweed](../../../raw/current/scripts/prefabs/tumbleweed.lua#L87-L93)；猴屋子猴无平台且落无效地面移除前 [monkeyhut](../../../raw/current/scripts/prefabs/monkeyhut.lua#L83-L97)；水草种弹命中不可通行点 [两处](../../../raw/current/scripts/prefabs/waterplant_seed.lua#L110-L118)、[onhit](../../../raw/current/scripts/prefabs/waterplant_seed.lua#L228-L235)；漂浮物到期且无 `overrideflotsamsinkfn` [flotsamgenerator](../../../raw/current/scripts/components/flotsamgenerator.lua#L205-L216) | 全部"实体即将 Remove"语义 | [[reference/components/flotsamgenerator]] |
| 漩涡打捞重定位 | winchtarget 被漩涡／wagpunk 场地移到海面点时落花：oceanwhirlportalphysics、wagpunk_floor_kit、wagpunk_arena_manager | 服务端；找不到可移入海面点时改调 `Salvage`，该分支不出水花 | [[reference/components/winchtarget]]、[[reference/components/oceanwhirlportalphysics]]、[漩涡](../../../raw/current/scripts/components/oceanwhirlportalphysics.lua#L185-L204)、[L56-L66](../../../raw/current/scripts/prefabs/wagpunk_floor_kit.lua#L56-L66)、[L1946-L1956](../../../raw/current/scripts/components/wagpunk_arena_manager.lua#L1946-L1956) |

### oceanwhirlportal_splash 与 mudpuddle_splash

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 消费者：oceanwhirlportal | `CheckForBoatsTick` 每 0.5 秒检查范围内船只，传送成立时在入口 (sx,sy,sz) 与出口实际选定点各落一枚 | 服务端周期任务；入口 blocker 未离开、无出口或出口 tracker 有 blocker 时跳过；出口位置受阻先搜索附近可传送偏移，仅搜索失败才放弃 | [周期](../../../raw/current/scripts/prefabs/oceanwhirlportal.lua#L10-L10)、[任务注册](../../../raw/current/scripts/prefabs/oceanwhirlportal.lua#L255-L255)、[选船门禁](../../../raw/current/scripts/prefabs/oceanwhirlportal.lua#L62-L93)、[出口门禁](../../../raw/current/scripts/prefabs/oceanwhirlportal.lua#L104-L133)、[双落](../../../raw/current/scripts/prefabs/oceanwhirlportal.lua#L138-L139) |
| 传送门来源 | bootleg 投掷生成入口／出口双向门户对（`CreateOceanWhirlportal`） | 服务端落点须通过 `IsOceanAtPoint`，否则出 `dirt_puff` | [bootleg](../../../raw/current/scripts/prefabs/bootleg.lua#L11-L21)、[落点判断](../../../raw/current/scripts/prefabs/bootleg.lua#L50-L62) |
| 消费者：pigshrine | 建成 onbuilt、被砸 onhammered、被敲时未烧毁且 workleft>0 的 onhit 三处于建筑位置落泥花 | 服务端建筑事件；当前唯一消费者 | [onbuilt](../../../raw/current/scripts/prefabs/pigshrine.lua#L142-L152)、[onhammered](../../../raw/current/scripts/prefabs/pigshrine.lua#L155-L166)、[onhit](../../../raw/current/scripts/prefabs/pigshrine.lua#L169-L180) |
| 资源 | `splash_water_drop`、`merm_king_splash`（共享）、`mudsplash` 三组 bank/build | 动画时长与循环性未核验 | [条目](../../../raw/current/scripts/fx.lua#L1518-L1524) |

pigshrine 的供奉与建筑行为见 [[reference/prefabs/year-shrines-offerings]]。漩涡传送门本体见 [[reference/prefabs/ocean-whirlpools#漩涡传送门|选船与落点]]，机制侧见 [[reference/components/oceanwhirlportalphysics|漩涡物理组件]]。

## 典型接入

### 借用沉没水花或整套选档表现

- 前提与选择：只缺水花直接生成 `splash_sink`；要与原版沉没表现完全一致（含出图回退）可复用 `GetSinkEntityFXPrefabs`（require "ocean_util" 后的全局函数）。
- 生效与撤销：本地表现收到 `animover` 后回池；实体移除逻辑仍由调用方负责，本花不清理任何东西。
- 原版依据：SinkEntity [选档与落花](../../../raw/current/scripts/ocean_util.lua#L210-L250)。

```lua
-- 只借水花：
SpawnPrefab("splash_sink").Transform:SetPosition(px, py, pz)

-- 或复用选档协议（与 SinkEntity 同步）：
local fx_prefabs = GetSinkEntityFXPrefabs(entity, px, py, pz)
if fx_prefabs ~= nil then
    for _, prefab in ipairs(fx_prefabs) do
        SpawnPrefab(prefab).Transform:SetPosition(px, py, pz)
    end
end
```

- 调整与验证：第一返回值是 Prefab 名列表（OCEAN 档即 `{"splash_sink"}`），仅出图回退另返回 `true`。生成后仍需自行完成实体 Remove／冲岸等收尾。

## 常见陷阱与限制

- **误区：splash_sink 是通用落水花**：物品落水的冷热分支在 floater→[[reference/prefabs/splash|splash 族]]；`splash_sink` 也会在打捞目标重定位后、玩家踏水跳时生成，不能据此推断实体消失。[对比](../../../raw/current/scripts/components/floater.lua#L172-L197)
- **边界：选档协议的三档不全是本页注册**：出图边界回退 FALLBACK=`splash_ocean`（旧海洋水花），VOID 档是 fallingswish 虚空烟；只有海面 tile 命中才是 `splash_sink`。[表](../../../raw/current/scripts/ocean_util.lua#L188-L208)
- **边界：传送门花的蓝色来自 tint 字段**：资源与 `merm_king_splash` 注册完全同 bank/build/anim，工厂在 `fn` 前用 `tint` 调 `SetMultColour(0.5,0.5,1,1)`，后续还有海洋混合；不能从资源名推断外观。[条目](../../../raw/current/scripts/fx.lua#L1689-L1698)、[染色](../../../raw/current/scripts/prefabs/fx.lua#L143-L147)
- **边界：mudpuddle_splash 唯一消费者是 pigshrine**：检索范围为 rg 全 scripts 根字面名＋动态 SpawnPrefab 拼名清单（无 mudpuddle 前缀拼接命中）；借用时注意其泥水音效与 pengull 水花声共用。[检索声明](../../../raw/current/scripts/fx.lua#L1466-L1472)

## 验证记录

- 2026-11-21 定向源码审阅（Steam build 26474873）。核对漩涡传送门主体入口及三个水花注册的简中名称检索。

- 源码审阅：2026-11-01，Steam buildid 26335394。三条目配置、SinkEntity 协议链（表／选档／SinkEntity／world 预载／大传送门复用）、SGwilson 两个浮具状态（含两分支门禁）、tumbleweed／monkeyhut／waterplant_seed／flotsamgenerator、漩涡与 wagpunk 三处重定位、oceanwhirlportal 传送流程（含出口 tracker blocker 与受阻后的偏移搜索）、bootleg 来源、pigshrine 三触发逐点核验；简中 .po 定向核验 3 注册名无显示名键；动画时长未核验。
- 游戏运行：未运行；下沉视觉、传送门蓝花与泥花音效未实测。

返回 [[index/reference/prefabs/fx-water-index|水面、航海与船件]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-03）。

- 2026-12-20 按 Steam buildid 27519578 核对。传送门蓝色改由 tint 配置，回调保留偏移和海洋混合。大漩涡按迁移者位置选档，图标状态不构成该回调门禁，沉没水花也可在实体保留时生成。仅静态核对，未实机测试。
