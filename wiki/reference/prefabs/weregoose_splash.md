---
title: "鹅形态水花与羽毛（weregoose_splash）"
created: "2026-10-31"
updated: "2026-12-20"
type: prefab
summary: "十个通用表注册承载鹅形态水上移动表现：三档水花（run／step／walk）与羽毛拖尾由 SGwilson 三个 helper 按水陆分流，非扑翼状态另有周期涟漪，起飞羽毛沿轨迹落点；火药猴划船复用本名水花。移动时本地表现取位后解挂，起飞羽毛与划船水花直接落点。"
aliases: ["weregoose_splash", "weregoose_splash_med1", "weregoose_splash_med2", "weregoose_splash_less1", "weregoose_splash_less2", "weregoose_ripple1", "weregoose_ripple2", "weregoose_feathers1", "weregoose_feathers2", "weregoose_feathers3", "鹅形态水花", "水上羽毛", "涟漪特效"]
tags: [prefab, fx]
dst_build: "steam-buildid:27519578"
sources: ["fx.lua", "stategraphs/SGwilson.lua", "prefabs/woodie.lua", "stategraphs/SGpowdermonkey.lua", "languages/chinese_s.po", "prefabs/fx.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 鹅形态水花与羽毛（weregoose_splash）

## 快速判断

- 职责与适用：十个通用表注册承载鹅形态（伍迪月鹅）水上／陆地移动表现——三档水花、三段羽毛拖尾与两段涟漪；另有火药猴划船复用。工厂协议见 [[reference/mechanisms/generic-fx-factory|通用 FX 工厂]]。[条目组](../../../raw/current/scripts/fx.lua#L746-L842)
- 优先使用：查"鹅形态水花／水上羽毛／涟漪特效"到本页；变身烟见 [[reference/prefabs/werebeaver_transform_fx|变身切换烟]]。
- 五款水花（`weregoose_splash` 与 med／less 各两款）在本地启动时直接播鸟形水声，回池时停声。羽毛与涟漪无声，涟漪渲染在背景层。[水花条目](../../../raw/current/scripts/fx.lua#L767-L776)、[直接播声](../../../raw/current/scripts/prefabs/fx.lua#L116-L126)、[停声](../../../raw/current/scripts/prefabs/fx.lua#L24-L27)
- 十款都用 `DetachFromParent`。它只处理本地表现，有父级时把当前世界坐标写回再解除父级。起飞羽毛和划船水花直接落点，无需解挂。[解挂函数](../../../raw/current/scripts/fx.lua#L38-L43)、[水花调用](../../../raw/current/scripts/fx.lua#L767-L776)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `weregoose_splash` | 通用表条目带 fn：海面着色＋解挂取位 | bank=`splash_weregoose_fx`、build=`splash_water_drop`，anim=`idle`，sound=鸟形水声。[条目](../../../raw/current/scripts/fx.lua#L767-L776) |
| `weregoose_splash_med1`／`_med2` | 同上协议 | anim=`stationary`／`stationary2`，带水声。[条目](../../../raw/current/scripts/fx.lua#L778-L798) |
| `weregoose_splash_less1`／`_less2` | 同上协议 | anim=`stationary_small`／`stationary_small2`，带水声。[条目](../../../raw/current/scripts/fx.lua#L800-L820) |
| `weregoose_ripple1`／`_ripple2` | 同上协议，另设 `LAYER_WORLD_BACKGROUND` 背景层 | anim=`no_splash`／`no_splash2`，**无声**。[条目](../../../raw/current/scripts/fx.lua#L822-L842) |
| `weregoose_feathers1`／`_feathers2`／`_feathers3` | 条目带 fn：仅解挂取位（无着色） | bank／build=`weregoose_fx`，anim=`trail1～3`，**无声**。[条目](../../../raw/current/scripts/fx.lua#L746-L765) |

十名在简中 .po 均无 `STRINGS.NAMES` 键；标题中文为已核验的效果描述，非官方译名（伍迪官方名见 [po:355240-355242](../../../raw/current/scripts/languages/chinese_s.po#L355240-L355242)，火药猴见 [POWDER_MONKEY](../../../raw/current/scripts/languages/chinese_s.po#L350065-L350067)）。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 工厂协议 | 主模拟代理约 1 秒回池。非专服端以零延时任务启动本地表现，取代理父级和变换后直接调用 `fn` | 十款均未给表现加 `Follower`，通常在 `animover` 回池。再次取用时重置图层与海面混合参数 | [[reference/mechanisms/generic-fx-factory]]、[取位](../../../raw/current/scripts/prefabs/fx.lua#L105-L114)、[结束与初始化](../../../raw/current/scripts/prefabs/fx.lua#L3-L42)、[回调](../../../raw/current/scripts/prefabs/fx.lua#L159-L170)、[调度](../../../raw/current/scripts/prefabs/fx.lua#L178-L204) |
| 移动水花 helper（SGwilson） | `DoGooseRunFX`：水上落 `weregoose_splash`、陆地落 `weregoose_feathers1～3`（随机），父挂玩家；`DoGooseStepFX`／`DoGooseWalkFX`：水上分别落 `splash_med1～2`／`splash_less1～2` | 服务端；先 `drownable:IsOverWater()` 分流水陆 | [三 helper](../../../raw/current/scripts/stategraphs/SGwilson.lua#L151-L169) |
| helper 接线状态 | RunFX：`run` 两处帧（1／9 帧；另一处调用在长注释块内未启用）、`death` 15 帧（goose 分支）、`reviver_rebirth` 第 89 帧；StepFX：`idle` onupdate（idle_loop 第 5／14 帧）、`run_stop`、`acting_run_stop`；WalkFX：`run` 两处迷糊帧（4／17 帧，goosegroggy 分支）、`run_stop`、`acting_run_stop` | 服务端；代理均挂到玩家。`ConfigureRunState` 在滑冰分支前已分出鹅形态和迷糊鹅 | [跑步分支](../../../raw/current/scripts/stategraphs/SGwilson.lua#L478-L508)、[death](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3832-L3839)、[idle](../../../raw/current/scripts/stategraphs/SGwilson.lua#L4358-L4366)、[run 1 帧](../../../raw/current/scripts/stategraphs/SGwilson.lua#L11542-L11553)、[run 9 帧与迷糊 WalkFX](../../../raw/current/scripts/stategraphs/SGwilson.lua#L11684-L11715)、[run_stop](../../../raw/current/scripts/stategraphs/SGwilson.lua#L11836-L11845)、[acting_run_stop](../../../raw/current/scripts/stategraphs/SGwilson.lua#L23473-L23481)、[reviver_rebirth](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15480-L15484) |
| 停留涟漪（woodie） | `OnNewGooseState`：新状态不在扑翼清单或迷糊时，若尚无任务则延迟 `FRAMES` 首次执行，之后以 0.7 秒周期调用 `DoRipple` 落 `ripple1～2`（随机、父挂、水上判定在 helper 内）；进入非迷糊的扑翼状态或离开鹅形态时取消任务 | 服务端；扑翼清单= idle／run_start／run／weregoose_takeoff | [任务与清单](../../../raw/current/scripts/prefabs/woodie.lua#L975-L1012)、[订阅与取消](../../../raw/current/scripts/prefabs/woodie.lua#L1027-L1040) |
| 变回时水上水花 | `transform_goose_person` animover：前段动画播完、有回调且仍是 `wereplayer` 时执行回调，水上先落 `weregoose_splash`（父挂）再落变身烟 | 服务端；变身烟见 [[reference/prefabs/werebeaver_transform_fx|变身切换烟]] | [水上分支](../../../raw/current/scripts/stategraphs/SGwilson.lua#L3367-L3376) |
| 起飞羽毛 | `weregoose_takeoff` onupdate：每 7 帧在起飞点（y 随时间抬升）落点式生成 `weregoose_feathers1～3`（随机） | 服务端；不经父挂，直接 SetPosition | [onupdate](../../../raw/current/scripts/stategraphs/SGwilson.lua#L22555-L22573) |
| 跨生物复用（火药猴） | `SGpowdermonkey` 的 `row` 入态另播划船声，第 7 帧在身后 1 单位直接落 `weregoose_splash`，再检查 `crewmember` 并调用 `Row` | 服务端直接定位，无父挂或水面检测 | [spawnsplash](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L3-L11)、[row 入态](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L326-L341)、[划船帧](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L343-L352) |
| 资源 | 羽毛一套（weregoose_fx）、水花一套（splash_weregoose_fx／splash_water_drop，五款水花与两款涟漪分档） | 动画时长与循环性未核验 | [条目组](../../../raw/current/scripts/fx.lua#L746-L842) |

## 典型接入

### 给水生生物移动接同款水花

- 与原版 `DoGooseStepFX` 一样，先检查 `drownable:IsOverWater()`，再将代理挂到宿主。本地表现随后取位并解挂。
- 解挂后的水花留在落点，`animover` 时本地表现回池。代理回收有单独的计时。
- 原版依据：[DoGooseStepFX](../../../raw/current/scripts/stategraphs/SGwilson.lua#L151-L155)。

```lua
-- 服务端：在自定义生物的移动帧事件里调用
local function DoStepSplash(inst)
    if inst.components.drownable ~= nil and inst.components.drownable:IsOverWater() then
        SpawnPrefab("weregoose_splash_med"..tostring(math.random(2))).entity:SetParent(inst.entity)
    end
end
```

- 调整与验证：换 `weregoose_splash` 出大水花、`weregoose_ripple1～2` 出无声背景涟漪；陆地目标不要接水花组（无水陆分流时表现仍会播放）。

## 常见陷阱与限制

- **解挂时机**。`SetParent` 操作的是代理，`DetachFromParent` 运行在本地启动任务里。快速移动时应检查取位时刻与动作帧的偏差。需要持续跟随时另选保留父挂的定义。[本地取位](../../../raw/current/scripts/prefabs/fx.lua#L105-L114)、[解挂](../../../raw/current/scripts/fx.lua#L38-L43)
- **边界：无声注册**：feathers 三段与 ripple 两段无 sound 字段；带声水花为 5 注册。按"都是水花"统一补声会与原版表现不一致。[条目组](../../../raw/current/scripts/fx.lua#L746-L842)
- **边界：涟漪在背景层**：ripple 条目另设 `LAYER_WORLD_BACKGROUND`，叠放次序与水花不同；前景遮挡判断勿混用。[条目](../../../raw/current/scripts/fx.lua#L822-L831)
- **边界：命名带 weregoose 非鹅专属**：火药猴划船复用 `weregoose_splash` 本名；跨生物复用不改注册。[火药猴](../../../raw/current/scripts/stategraphs/SGpowdermonkey.lua#L343-L352)
- **边界：涟漪与移动水花无统一互斥门禁**：周期涟漪只在非扑翼清单状态（如 `run_stop`、攻击、工作）或迷糊时起；但 `run_stop` 状态自身同时接 StepFX／WalkFX 帧事件、迷糊时扑翼状态也照起涟漪任务——两类表现可以并存，不要假设互斥。扑翼清单含 idle／run_start／run／weregoose_takeoff。[任务与清单](../../../raw/current/scripts/prefabs/woodie.lua#L975-L1002)
- **边界：起飞羽毛是落点式**：takeoff 路径不经父挂，直接在轨迹点 SetPosition；与其他父挂路径的取位语义不同。[onupdate](../../../raw/current/scripts/stategraphs/SGwilson.lua#L22555-L22573)

## 验证记录

- 源码审阅：2026-10-31，Steam buildid 26230496。十注册配置（bank／build／anim／sound／fn 与解挂逻辑）、SGwilson 三 helper 与六类接线状态、woodie 周期涟漪与扑翼清单、变回水花、起飞羽毛、海猴复用、po 键缺失核验。未覆盖：动画资源内容、扑翼声与涟漪的音频细节、wereplayer 技能树触发链、晚加入时序。
- 游戏运行：未运行；水花与羽毛视觉未实测。

返回 [[index/reference/prefabs/fx-transition-index|变身、召唤、传送与退场]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-1）。
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-04）。

- 2026-12-20 按 Steam buildid 27519578 核对。十款在本地共用解挂函数，有父级才取位解挂。起飞羽毛和火药猴划船水花直接定位。滑冰分支排在鹅形态后，火药猴其它状态减声不影响划船。仅静态核对，未实机测试。
