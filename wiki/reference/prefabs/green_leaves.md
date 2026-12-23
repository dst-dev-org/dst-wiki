---
title: "树叶飘落与砍伐（green_leaves 族）"
created: "2026-10-30"
updated: "2026-12-20"
type: prefab
summary: "通用表四色八注册的树叶表现：绿叶／红叶／橙叶／黄叶各配飘落与砍伐两动画，由桦树林落叶树、越冬树与庆典广场树按树色与事件调用。"
aliases: ["green_leaves", "red_leaves", "orange_leaves", "yellow_leaves", "green_leaves_chop", "red_leaves_chop", "orange_leaves_chop", "yellow_leaves_chop", "落叶", "树叶", "四季树叶", "树叶飘落", "砍树叶", "落叶特效", "秋天落叶"]
tags: [prefab, fx]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/fx.lua", "fx.lua", "prefabs/deciduoustrees.lua", "prefabs/winter_tree.lua", "prefabs/carnival_plaza.lua", "languages/chinese_s.po", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 树叶飘落与砍伐（green_leaves 族）

## 快速判断

- 职责与适用：落叶树（桦树林树）与越冬树的树叶纯表现：`*_leaves` 为飘落、`*_leaves_chop` 为砍伐飞叶，四色两动画共 8 注册；无玩法组件。协议见 [[reference/mechanisms/generic-fx-factory|通用 FX 工厂]]。[条目](../../../raw/current/scripts/fx.lua#L378-L439)
- 优先使用：查"落叶／砍树飞叶"选本页；树的砍伐回调与可工作流程见 [[reference/components/workable|workable]]。
- 重要副作用：无；全部条目带 `leaf_rustle` 叶响音效。[条目](../../../raw/current/scripts/fx.lua#L378-L404)
- 修改边界：随生成一次性落点；动画是否循环未核验。[主模拟代理约 1 秒回池](../../../raw/current/scripts/prefabs/fx.lua#L201-L203)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `green_leaves_chop`／`red_leaves_chop`／`orange_leaves_chop`／`yellow_leaves_chop` | 通用表条目 → 重启代理，非专服端延后取本地表现 | bank=`tree_leaf_fx`，build=`tree_leaf_fx_<color>`，anim=`chop`，音效 `dontstarve_DLC001/fall/leaf_rustle`。[砍伐四条](../../../raw/current/scripts/fx.lua#L378-L404) |
| `green_leaves`／`red_leaves`／`orange_leaves`／`yellow_leaves` | 同上协议 | 同 bank／build，anim 换 `fall`；音效相同。[四条](../../../raw/current/scripts/fx.lua#L413-L439) |

定向检索简中 .po 未发现这 8 个注册名的 `STRINGS.NAMES` 键；标题中文为已核验的效果描述，非官方译名。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 工厂协议 | 通用表条目，差异仅 build 色与 chop／fall 动画 | 全族同协议 | [[reference/mechanisms/generic-fx-factory]]；[条目](../../../raw/current/scripts/fx.lua#L378-L439) |
| 生成者：桦树林落叶树 | builds 表按树当前 build 存 `fx`／`chopfx`（normal=绿叶，red／orange／yellow=秋色；barren 双 nil 不出叶）；`SpawnLeafFX` chop 分支出 chopfx、否则出 fx，燃烧、树桩、烧焦或休眠时跳过；按成长阶段调 y，砍伐叶另随机抬升 | 服务端；树处于 `colorful` 且醒着才安排周期飘叶 | [builds 表](../../../raw/current/scripts/prefabs/deciduoustrees.lua#L45-L110)、[SpawnLeafFX](../../../raw/current/scripts/prefabs/deciduoustrees.lua#L168-L200)、[周期](../../../raw/current/scripts/prefabs/deciduoustrees.lua#L232-L236)、[砍伐回调](../../../raw/current/scripts/prefabs/deciduoustrees.lua#L1374) |
| 生成者：越冬树（winter_deciduoustree 等） | 非立即切换且阶段大于 2 时，落叶过渡 11 帧后 `OnDropLeavesFX` 出 fall 版；`deciduous_onchop` 在 `leaf_build` 非空时动态拼名 `.."_chop"` 出砍伐版，stage 4 大树 y−0.3 | 服务端；`DECIDUOUS_COLORFUL_FX` 仅 red/orange/yellow，`leaf_id` 为 nil 时回退 `green_leaves` | [色表](../../../raw/current/scripts/prefabs/winter_tree.lua#L845-L859)、[落叶](../../../raw/current/scripts/prefabs/winter_tree.lua#L900-L907)、[生成](../../../raw/current/scripts/prefabs/winter_tree.lua#L861-L866)、[砍伐](../../../raw/current/scripts/prefabs/winter_tree.lua#L983-L987) |
| 生成者：鸦年华广场树 | 鸦年华（carnival）广场树每次被敲必生成一项：`orange_leaves_chop` 或 `yellow_leaves_chop` 各 50%，y 抬升随机 | 服务端；不使用绿／红 | [调用](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L43-L45) |
| 依赖声明 | deciduoustrees 的 prefabs 表声明四色＋chop＋purple 全套 | 仅声明；声明不等于生成 | [声明](../../../raw/current/scripts/prefabs/deciduoustrees.lua#L23-L33) |
| 资源 | bank=`tree_leaf_fx`，build 分四色 `tree_leaf_fx_<color>`；资源注释标注绿叶=春夏、红橙黄=秋 | 动画时长与循环性未核验 | [资产注释](../../../raw/current/scripts/prefabs/deciduoustrees.lua#L8-L11) |

## 典型接入

### 借用树叶表现

- 前提与选择：装饰性飘叶用 `*_leaves`，模拟砍伐用 `*_leaves_chop`；配色应与树色语义一致（绿=春夏、红橙黄=秋），越冬树叶色需自行映射 `leaf_id`。
- 生效与撤销：树叶一次落点，不跟随树体。`leaf_rustle` 在本地启动时播放，`animover` 后表现回池并停声。[发声](../../../raw/current/scripts/prefabs/fx.lua#L116-L125)、[停声](../../../raw/current/scripts/prefabs/fx.lua#L24-L27)、[结束分支](../../../raw/current/scripts/prefabs/fx.lua#L3-L9)
- 原版依据：落叶树点名 [SpawnLeafFX](../../../raw/current/scripts/prefabs/deciduoustrees.lua#L168-L197)。

```lua
local fx = SpawnPrefab("yellow_leaves_chop")
fx.Transform:SetPosition(x, y + math.random() * 2, z)
```

- 调整与验证：建摇摆任务时在 `TUNING.MIN_SWAY_FX_FREQUENCY` 和 `MAX_SWAY_FX_FREQUENCY` 之间随机取一次周期（1～2 个时段）。已建任务不会每次重抽。[摇摆任务](../../../raw/current/scripts/prefabs/deciduoustrees.lua#L231-L240)、[周期范围](../../../raw/current/scripts/tuning.lua#L790-L791)

## 常见陷阱与限制

- **误区：四色对应四季各一**：资源注释只标绿叶为春夏、红／橙／黄同属秋季 build；冬季落叶树走 barren build（fx 双 nil）不生成叶特效。[builds](../../../raw/current/scripts/prefabs/deciduoustrees.lua#L45-L110)
- **边界：越冬树的绿是回退值**：`DECIDUOUS_COLORFUL_FX` 只注册红／橙／黄三色，`leaf_id` 缺失时落叶／砍伐都回退 `green_leaves`；给越冬树配绿 leaf_id 并无独立绿色 colorful 项。[色表](../../../raw/current/scripts/prefabs/winter_tree.lua#L845-L859)
- **边界：purple_leaves 不在本族**：紫叶两条目用 `tree_monster_fx` bank（不同资源族），见 [[reference/prefabs/sugarwood_leaf_fx|特殊树叶与死亡烟]]；别按名称前缀并入。[紫叶条目](../../../raw/current/scripts/fx.lua#L406-L411)
- **误区：广场树会落全部四色**：鸦年华广场树每次必出其一，且只在橙／黄 chop 两名中二选一。[调用](../../../raw/current/scripts/prefabs/carnival_plaza.lua#L43-L45)
- **边界：动画是否循环未核验**：工厂调用一次 `SetBankAndPlayAnimation`，未显式传循环参数。[播放](../../../raw/current/scripts/prefabs/fx.lua#L140-L141)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。八名均在本地启动时播叶响，动画结束回池并停声。图鉴、挂饰与赠礼变化不改按树色选名和摇摆任务门禁。仅静态核对，未实机测试。
- 源码审阅：2026-10-30，Steam buildid 26230496。八条目配置、加载器协议、落叶树 builds／SpawnLeafFX／摇摆周期／砍伐回调、越冬树落叶与砍伐及色表回退、广场树分支逐条核验；.po 名称键定向核验无结果。未覆盖：树色随季节切换的完整状态机、动画资源内容、晚加入时序。
- 游戏运行：未运行；落叶频率与砍伐飞叶表现未实测。

返回 [[index/reference/prefabs/fx-world-index|天气、地形与生态痕迹]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。
