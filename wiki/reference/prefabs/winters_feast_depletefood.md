---
title: "冬季盛宴餐桌食物枯竭特效（winters_feast_depletefood 等）"
created: "2026-11-01"
updated: "2026-12-20"
type: prefab
summary: "冬宴餐桌耗用食物后若仍有余份，每名同组进食者有 30% 概率触发随机闪粒。耗尽后延迟清桌时生成 burst。两项都由餐桌生成。"
aliases: ["winters_feast_depletefood", "winters_feast_food_depleted", "冬季盛宴食物枯竭特效", "盛宴餐桌特效", "食物耗尽特效", "winters feast 枯竭特效"]
tags: [prefab, fx, server-client]
size_class: simple
dst_build: "steam-buildid:27519578"
sources: ["fx.lua", "prefabs/fx.lua", "prefabs/table_winters_feast.lua", "components/wintersfeasttable.lua", "components/feasts.lua", "stategraphs/SGwilson.lua", "prefabs/wintersfeastcookedfoods.lua", "components/finiteuses.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 冬季盛宴餐桌食物枯竭特效（winters_feast_depletefood 等）

## 快速判断

- 职责与适用：`fx.lua` 通用表两条一次性动画特效，都是冬季盛宴餐桌（`table_winters_feast`）盛宴流程的纯视觉表现，落点式生成在餐桌位置。`winters_feast_depletefood` 是开餐过程特效：每次食物消耗按进食人数掷概率；`winters_feast_food_depleted` 是终局特效：食物耐久耗尽后在清桌任务里播 burst。两名语义分界以生成方代码为准，不是同一过程的两段名。选 simple 档：单一消费链、各注册差异仅一两处。
- 优先使用：查"盛宴餐桌食物枯竭／耗尽什么表现"读本页；代理与本地表现分工、`animover` 回池、专服无表现等公共协议只在 [[reference/mechanisms/generic-fx-factory#关键流程|通用 FX 工厂·关键流程]] 维护，本页不重复。
- 重要副作用：无玩法作用，条目无生效 sound——food_depleted 的 sound 被注释（[条目](../../../raw/current/scripts/fx.lua#L1792-L1800)），终局音效 `wintersfeast2019/winters_feast/table/fx` 由餐桌自身 SoundEmitter 播放（[音效路径](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L21)、[调用](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L188)）。
- 修改边界：po 无显示名键，标题中文为已核验效果描述、非官方译名；触发前提是桌上有带 `finiteuses` 的盛宴食物。普通锅菜可先通过[交易筛选](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L42-L53)，上架后被餐桌拒绝（`RefuseFood` bump／弹出，`canfeast=false`），不会进入消耗链；若直接调用组件入口，`DepleteFood` 对无 finiteuses 的食物也静默返回，两特效都不出。

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `winters_feast_depletefood` | bank/build `winters_feast_table_fx`，`anim` 函数返回 `tostring(math.random(5))`，`bloom = true`。fn 只设 `SetLightOverride(1)` 和 `SetFinalOffset(3)` | 非专服端启动本地表现时选 `"1"` 至 `"5"`，各端不保证选中同一片段。已取消先播占位动画再由 fn 重播的步骤。[条目](../../../raw/current/scripts/fx.lua#L1781-L1790)、[取值与播放](../../../raw/current/scripts/prefabs/fx.lua#L140-L141) |
| `winters_feast_food_depleted` | 同表同 bank/build，anim `"burst"`；fn 仅 `SetLightOverride(1)`＋`SetFinalOffset(3)`，无 bloom；`--sound = ,` 注释为空 | 耗尽终局特效，每次清桌任务生成一枚 burst。[条目](../../../raw/current/scripts/fx.lua#L1792-L1800) |

资源按工厂规则声明 `anim/winters_feast_table_fx.zip`；bank 内 1~5 号与 burst 动画的内容、时长在动画数据里，脚本不可见。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 生成者：餐桌盛宴回调 | 唯一生成文件：`ondepletefoodfn`→`spawnfx` 每名进食者 `math.random() < 0.3` 时延迟 `math.random()*1/3` 秒落点生成 depletefood；`onfinishfoodfn` 延迟 `math.random()*0.5` 秒清桌并生成 food_depleted | 主模拟 SpawnPrefab，`SetPosition` 取餐桌世界坐标，不父挂；专服只有代理 | [回调绑定](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L490-L492)、[同组计数与抽取](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L142-L167)、[OnFinishFood](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L169-L190)、[[reference/prefabs/table_winters_feast|餐桌本体]] |
| 触发链：wintersfeasttable | 世界组件 feasts 每 1/3 秒盛宴 tick 对每桌 `DepleteFood(#feasters)`：`finiteuses:Use()` 后物品仍有效且余量 >0 时调 `ondepletefoodfn`，否则调 `onfinishfoodfn`。每桌每轮只调用一次 `Use()`，过程特效的抽取次数由餐桌重新统计同组人数 | 玩家以 WINTERSFEAST_FEAST 动作开餐推 `feasterstarted` 才启动 tick | 组件消耗链 [[reference/components/wintersfeasttable#典型接入]]、盛宴 tick [[reference/components/feasts#关键接口]]、[同组消耗](../../../raw/current/scripts/components/feasts.lua#L80-L101)、[SG 入口](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1577-L1583) |
| 前提：盛宴食物 finiteuses | 可触发对象是 wintersfeastcookedfoods 生成的盛宴食物（uses 缺省 `TUNING.WINTERSFEASTBUFF.EATTIME`）；其 `SetOnFinished(Remove)` 被注释，删除改由餐桌负责 | 非盛宴食物先在餐桌投食阶段被拒绝（`RefuseFood`；`canfeast=false`）；直接进入组件入口时，无 finiteuses 也静默跳过 | [uses 配置](../../../raw/current/scripts/prefabs/wintersfeastcookedfoods.lua#L51-L55)、[投食分界](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L208-L229)、[RefuseFood](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L121-L133) |
| 关联 Prefab：wintersfeast-foods | 触发方：十八道冬宴菜按 1/3 秒一口被餐桌消耗，末份归零后排延迟清桌任务 | —| [[reference/prefabs/wintersfeast-foods]] |
| 公共工厂 | 主模拟安排代理 1 秒回池，非专服端另取本地表现。`burst` 本身无 bloom，复用曾播闪粒的实体时工厂清除泛光 | 两项均无生效 sound | [[reference/mechanisms/generic-fx-factory#关键流程]]、[泛光与监听](../../../raw/current/scripts/prefabs/fx.lua#L153-L159)、[代理](../../../raw/current/scripts/prefabs/fx.lua#L178-L203) |

## 典型接入

### 复刻餐桌枯竭表现

- 前提与选择：主模拟 `SpawnPrefab`＋落点，与原版生成者一致；表现由通用工厂自动分发，宿主侧无需清理。
- 生效与撤销：下例把两个落点调用并列，实际应按余份与清桌分支选用。本地表现正常到 `animover` 回池，代理另行回收。[结束](../../../raw/current/scripts/prefabs/fx.lua#L3-L9)
- 原版依据：[table_winters_feast.lua:144](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L144)、[:186](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L186)。

```lua
local fx = SpawnPrefab("winters_feast_depletefood")       -- 开餐闪粒（随机 1~5 号动画）
fx.Transform:SetPosition(table_inst.Transform:GetWorldPosition())
local burst = SpawnPrefab("winters_feast_food_depleted")  -- 耗尽终局 burst
burst.Transform:SetPosition(table_inst.Transform:GetWorldPosition())
```

- 调整与验证：概率、延迟与人数统计都在生成方回调内，FX 条目只承载表现；改行为需覆盖 `ondepletefoodfn`／`onfinishfoodfn` 或自建同构回调。

## 常见陷阱与限制

- **误区：两名是同一过程的两段**：depletefood 是每次消耗按人数逐名掷 30% 的过程特效（一桌多人同 tick 可出多枚），food_depleted 由延迟清桌的回调生成；分界在 [DepleteFood 的 uses 分支](../../../raw/current/scripts/components/wintersfeasttable.lua#L65-L81)，不按名称推断。
- **清桌延迟可能跨过下一轮消耗**。`Use()` 使剩余次数最低为零，但 `DepleteFood` 没有限制仅首次归零时才调用清桌回调。若 0～0.5 秒延迟跨过 1/3 秒的下一轮、桌组仍活跃且菜仍在槽，可能再次排清桌和 burst。是否实际重播未实测。[次数变化](../../../raw/current/scripts/components/finiteuses.lua#L64-L87)、[周期间隔](../../../raw/current/scripts/components/feasts.lua#L24)、[清桌任务](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L169-L190)
- **边界：区分专服生成与本地显示**：专服照常生成代理，无本地表现；非盛宴食物通常先在投食阶段被 `RefuseFood`，若绕过宿主直接进入组件入口，无 finiteuses 时 `DepleteFood` 静默返回，两名都不生成。[守卫](../../../raw/current/scripts/components/wintersfeasttable.lua#L68)、[投食分界](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L214-L229)
- **边界：终局音效不属于本 FX**：条目 sound 注释为空，`wintersfeast2019/winters_feast/table/fx` 由餐桌 SoundEmitter 在清桌延迟任务内播放；替换 FX 不影响该音效。[音效](../../../raw/current/scripts/prefabs/table_winters_feast.lua#L188)

## 验证记录

- 源码审阅：2026-11-01，Steam buildid 26335394。fx.lua 两条目逐字段核对（L2123-2144，含注释掉的 sound）；对 `depletefood`／`food_depleted` 子串在 scripts 根级、prefabs/、components/、stategraphs/ 全域 rg（含动态拼名模式 `winters_feast.*deplete` 等），命中仅 fx.lua（注册）、table_winters_feast.lua（生成 2 处）、wintersfeasttable.lua（`DepleteFood` 方法名，非生成）；触发链 wintersfeasttable／feasts／SGwilson／wintersfeastcookedfoods 已读上下文；chinese_s.po 定向检索两注册名与 bank 均无显示名键。动画内容与时长、客户端本地 Remove 的引擎行为未覆盖，公共工厂面见通用 FX 工厂页验证记录。
- 游戏运行：未运行。
- 结构检查：validate_page 与 validate_source_links --strict 通过（结果见本批交付报告）。

返回 [[index/reference/prefabs/fx-event-index|节庆、小游戏与事件模式]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-04）。

- 2026-12-20 按 Steam buildid 27519578 核对。冬宴闪粒改由本地 anim 函数选 1～5 号字符串。按同组人数抽取与延迟清桌分支保留，清桌延迟跨过下轮可能重复调度。仅静态核对，未实机测试。
