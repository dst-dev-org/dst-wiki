---
title: "草席卷与毛皮铺盖（bedroll）"
created: "2026-11-12"
updated: "2026-12-20"
type: prefab
summary: "床卷双注册物品：草席卷（bedroll_straw）一次性多叠、回血理智打折；毛皮铺盖（bedroll_furry）三次使用耐久、入睡后把体温调节到舒适区间；本页写物品侧的注册差异、使用门禁与每秒恢复节奏，睡眠组件过程链接组件页。"
aliases: ["bedroll_straw", "bedroll_furry", "bedroll", "草席卷", "毛皮铺盖", "草卷", "毛皮卷", "床卷", "睡觉", "睡眠用品", "bedroll_furry_bearger", "bedroll_furry_catcoon", "bedroll_furry_potato", "bedroll_furry_quilt_blue_frost", "bedroll_furry_quilt_green_hunters", "bedroll_furry_quilt_grey", "bedroll_furry_quilt_orange_honey", "bedroll_furry_quilt_polkadot_blue_agean", "bedroll_furry_quilt_red_polkadot", "bedroll_furry_quilt_red_redbird", "bedroll_furry_quilt_white_ivory", "bedroll_furry_spider"]
tags: [prefab, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/bedroll.lua", "components/sleepingbag.lua", "components/sleepingbaguser.lua", "components/temperature.lua", "componentactions.lua", "stategraphs/SGwilson.lua", "actions.lua", "prefabs/walter.lua", "prefabs/wx78.lua", "recipes.lua", "tuning.lua", "standardcomponents.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "components/hauntable.lua", "skin_set_info.lua", "skinsutils.lua", "map/static_layouts/cave_base_2.lua", "map/static_layouts/oasis.lua", "map/static_layouts/skeleton_camper.lua", "prefabs/wickerbottom.lua", "scenarios/chest_cavesupplies.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 草席卷与毛皮铺盖（bedroll）

## 快速判断

- 职责与适用：`bedroll.lua` 注册两枚可携行床卷——草席卷（一次性，可堆叠）与毛皮铺盖（3 次使用耐久＋入睡后体温调节）；两枚都是玩家拿在手里对自身使用的 `sleepingbag` 类物品。占用、tick 与唤醒回调的组件过程见 [[reference/components/sleepingbag]]、[[reference/components/sleepingbaguser]]。
- 优先使用：调恢复／温度参数改 `sleepingbag` 字段与 `SetTemperatureTickFn`；改消耗规则换 `onwake` 或 `finiteuses`；复用整件物品照抄 `common_fn`。[参数](../../../raw/current/scripts/prefabs/bedroll.lua#L94-L122)
- 重要副作用：入睡后毛皮铺盖才调温（两路：睡眠期环境温度按 40 计＋tick 逐步调向 30–45 区间），睡眠中持续耗饥饿；草卷用坏从堆叠移除一张，毛皮按次消耗（第 3 次成功入睡醒来即坏）；床卷可当燃料（180 燃料值）。[onwake](../../../raw/current/scripts/prefabs/bedroll.lua#L11-L19)、[燃料](../../../raw/current/scripts/prefabs/bedroll.lua#L70-L71)
- 修改边界：服务端参数；门禁分布在动作候选（标签）、SG 拒绝（时段／危险／饥饿）与使用方回调三处，只加组件不构成可用床卷。本页未覆盖 SG 完整状态机与帐篷类建筑床具（[[reference/components/sleepingbag|sleepingbag]] 侧）。

## 注册与构造

| 注册名 | 中文名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|---|
| `bedroll_straw` | 草席卷 | `common_fn` 共同初始化 → 专属：恢复参数打折＋堆叠 | `health_tick`＝0.5／tick（默认 1 的 0.5 倍）、`sanity_tick`＝2/3／tick（默认 1 的 2/3 倍）；`stackable` 上限 10（`STACK_SIZE_LARGEITEM`）；无耐久组件——醒时 `onwake` 判"无 finiteuses 即用完"。[专属](../../../raw/current/scripts/prefabs/bedroll.lua#L85-L103) |
| `bedroll_furry` | 毛皮铺盖 | `common_fn` 共同初始化 → 专属：耐久＋温度调节 | `finiteuses` 3 次上限、`SLEEPIN` 每次消耗 1；两路调温均只在入睡后生效——`ambient_temp`＝40 覆盖睡眠期环境温度输入（[temperature.lua L341-L344](../../../raw/current/scripts/components/temperature.lua#L341-L344)），`SetTemperatureTickFn(temperaturetick)` 在 tick 内 <30 加 1、>45 减 1（`SLEEP_TEMP_PER_TICK`＝1）；`sleep_temp_min`／`max`＝30／45；无堆叠。[专属](../../../raw/current/scripts/prefabs/bedroll.lua#L105-L127) |

共同初始化（[common_fn L45-L83](../../../raw/current/scripts/prefabs/bedroll.lua#L45-L83)）：物理＋动画＋`MakeInventoryFloatable`；`inspectable`／`inventoryitem`；`fuel` 燃料值 `LARGE_FUEL`（＝180，[tuning.lua L1687](../../../raw/current/scripts/tuning.lua#L1687)）；`MakeSmallBurnable(inst, TUNING.LONG_BURNABLE)`——`LONG_BURNABLE` 在 tuning.lua 无定义，实际落到 `MakeSmallBurnable` 默认燃烧时间 10 秒（[standardcomponents L166-L176](../../../raw/current/scripts/standardcomponents.lua#L166-L176)）；`MakeSmallPropagator`；`sleepingbag`（tick 周期 1 秒、hunger −1／tick、health／sanity 默认各 1，`onwake` 接床卷消耗）；`MakeHauntableLaunchAndIgnite(inst)` 设小冷却，作祟弹飞、不点火。共享回调现返回 true，未被拟态拦截时 `DoHaunt` 会在床卷上发无载荷的 `haunted`。[注册](../../../raw/current/scripts/standardcomponents.lua#L1127-L1131) [回调](../../../raw/current/scripts/standardcomponents.lua#L1064-L1072) [成功分支](../../../raw/current/scripts/components/hauntable.lua#L82-L103)。名称核验：草席卷 [po:341980-341982](../../../raw/current/scripts/languages/chinese_s.po#L341980-L341982)、毛皮铺盖 [po:341975-341977](../../../raw/current/scripts/languages/chinese_s.po#L341975-L341977)。

配方：草席卷＝草 6＋绳 1（科学 1 档）；毛皮铺盖＝草席卷 1＋兔绒 2（科学 2 档）[recipes.lua L422-L423](../../../raw/current/scripts/recipes.lua#L422-L423)；草席卷另作便携帐篷材料（[L213](../../../raw/current/scripts/recipes.lua#L213-L213)）。除配方外的生成点在静态布局：毛皮铺盖布点于 `cave_base_2`（[L152](../../../raw/current/scripts/map/static_layouts/cave_base_2.lua#L152-L152)）并出现在剧情箱 `chest_cavesupplies`（[L77](../../../raw/current/scripts/scenarios/chest_cavesupplies.lua#L77-L77)）；草席卷布点于 `skeleton_camper`（[L94](../../../raw/current/scripts/map/static_layouts/skeleton_camper.lua#L94-L94)）与 `oasis`（[L199](../../../raw/current/scripts/map/static_layouts/oasis.lua#L199-L199)）。SpawnPrefab 与掉落表反查未命中（检索范围 prefabs／components／顶层 scripts）。

### 毛皮铺盖皮肤

Steam build `27519578` 的 12 条注册都绑定毛皮铺盖 `bedroll_furry`。物品的换皮回调用 `swap_bedroll_furry` 为默认 build，经通用 helper 以皮肤名更新库存图。使用时，有皮肤则以物品的皮肤 build 和 GUID，对睡眠者的 `swap_bedroll` 调用 `OverrideItemSkinSymbol`；基础铺盖和草席卷各走自己的默认符号覆盖。[清单](../../../raw/current/scripts/prefabskins.lua#L223-L237) [注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L1826-L1954) [物品换皮](../../../raw/current/scripts/prefabskin.lua#L1364-L1365) [库存图](../../../raw/current/scripts/prefabskin.lua#L106-L121) [睡眠换装](../../../raw/current/scripts/prefabs/bedroll.lua#L21-L31)

- `bedroll_furry_bearger` 熊獾毛皮铺盖、`bedroll_furry_catcoon` 浣猫午睡袋、`bedroll_furry_potato` 土豆午睡袋、`bedroll_furry_spider` 蛛网被褥。
- 八个「拼接床单」各用独立 build：`bedroll_furry_quilt_blue_frost`、`bedroll_furry_quilt_green_hunters`、`bedroll_furry_quilt_grey`、`bedroll_furry_quilt_orange_honey`、`bedroll_furry_quilt_polkadot_blue_agean`、`bedroll_furry_quilt_red_polkadot`、`bedroll_furry_quilt_red_redbird`、`bedroll_furry_quilt_white_ivory`。[简中键](../../../raw/current/scripts/languages/chinese_s.po#L394790-L394847)
- 新款 `bedroll_furry_quilt_polkadot_blue_agean` 与同后缀的上衣、裤子组成 `emote_sleepy` 第四套。拆解提示模拟扣去一件后，只要还凑得齐任意一套，`WillUnravelBreakEnsemble` 就返回 false。[四套清单](../../../raw/current/scripts/skin_set_info.lua#L317-L339) [套装判断](../../../raw/current/scripts/skinsutils.lua#L1276-L1305)

## 使用门禁与睡眠节奏

1. **动作候选**：手持床卷对自身右键 `SLEEPIN`（物品候选 [componentactions L803-L807](../../../raw/current/scripts/componentactions.lua#L803-L807)）：要求玩家、非 `insomniac`（薇克巴顿 [wickerbottom.lua L31](../../../raw/current/scripts/prefabs/wickerbottom.lua#L31-L31)）且床具无 `hassleeper` 占用。
2. **SG 拒绝**（[bedroll 态 L12467-L12492](../../../raw/current/scripts/stategraphs/SGwilson.lua#L12467-L12492)）：白天拒绝（洞穴内另提示）；附近有危险拒绝；饥饿低于 `CALORIES_MED`（＝25）拒绝；`sleepingbaguser:ShouldSleep()` 自定义检查可再拦——SG 取其**第二返回值作拒绝原因键**说话（反例：WX-78 常亮电路返回 `"ANNOUNCE_NOSLEEPHASPERMANENTLIGHT"`，[wx78.lua L477-L483](../../../raw/current/scripts/prefabs/wx78.lua#L477-L483)、[接线](../../../raw/current/scripts/prefabs/wx78.lua#L800-L800)）。拒绝时说话并回 idle，不消耗床卷。
3. **入睡动画与手持物**：`action_uniqueitem_pre` → `bedroll` → 循环 `bedroll_sleep_loop`；进入状态前手持物品已由动作层临时收纳。[注释](../../../raw/current/scripts/stategraphs/SGwilson.lua#L12501-L12503)
4. **每秒 tick**（`SLEEP_TICK_PERIOD`＝1，[tuning.lua L3083](../../../raw/current/scripts/tuning.lua#L3083)；`DoSleep` 入睡后才起周期任务，[sleepingbaguser.lua L40-L51](../../../raw/current/scripts/components/sleepingbaguser.lua#L40-L51)）：饥饿 −1（基值，乘人物倍率——沃尔特 ×0.5 `EFFICIENT_SLEEP_HUNGER_MULT`，[walter.lua L1190](../../../raw/current/scripts/prefabs/walter.lua#L1190-L1190)、[键值](../../../raw/current/scripts/tuning.lua#L3089)）；理智 +1（未满时，草卷 2/3；头戴 `good_sleep_aid` 标签再 ×1.3 `GOODSLEEP_SANITY`，[tuning.lua L6920](../../../raw/current/scripts/tuning.lua#L6920)）；未饿时回血 +1（草卷 0.5）；毛皮执行温度 tick——体温 <30 每秒 +1，>45 每秒 −1（`SLEEP_TEMP_PER_TICK`＝1，均为基值）。[SleepTick](../../../raw/current/scripts/components/sleepingbaguser.lua#L79-L108)、[temperaturetick](../../../raw/current/scripts/prefabs/bedroll.lua#L34-L43)
5. **唤醒**：世界 phase 变到非 `sleep_phase` 即醒（床卷 `sleep_phase` 默认 `"night"`，[sleepingbag.lua L41](../../../raw/current/scripts/components/sleepingbag.lua#L41-L41)：黄昏可入睡、入夜不醒、天亮醒）；饥饿归零强制醒；火伤／燃烧醒；死亡时先按"消费床卷"处理再结算死亡。醒后 `wakeup` 态，头部装备带 `good_sleep_aid` 标签时给 goodsleep 表现。[WakeUpTest](../../../raw/current/scripts/components/sleepingbaguser.lua#L32-L38)、[死亡顺序](../../../raw/current/scripts/stategraphs/SGwilson.lua#L2151)
6. **消耗结算**：醒来走 `sleepingbag.onwake`——草卷（无 finiteuses）直接从堆叠移除一张或移除整件；毛皮由 `finiteuses` 在 `SLEEPIN` 执行时消耗 1——**第 3 次成功入睡醒来即移除**（耐久已扣到 0，onwake 判 ≤0 拆除，不存在第 4 次使用）。[onwake](../../../raw/current/scripts/prefabs/bedroll.lua#L11-L19)、[消耗](../../../raw/current/scripts/prefabs/bedroll.lua#L114-L117)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`sleepingbag` | 床具侧占用标记、tick 参数、睡／醒回调、温度 tick | 两注册共用，参数各配；服务端 | [[reference/components/sleepingbag]]；[配置](../../../raw/current/scripts/prefabs/bedroll.lua#L76-L77) |
| 组件：`sleepingbaguser` | 玩家侧逐秒结算、phase 监听与饿醒 | 原版人物自带 | [[reference/components/sleepingbaguser]] |
| 组件：`finiteuses` | 毛皮铺盖按次耐久（`SLEEPIN` 1 次） | 仅 furry；服务端 | [配置](../../../raw/current/scripts/prefabs/bedroll.lua#L114-L117) |
| 组件：`stackable` | 草席卷 10 叠，用坏从堆叠抽一张 | 仅 straw | [配置](../../../raw/current/scripts/prefabs/bedroll.lua#L97-L98) |
| 组件：`fuel`／`burnable`／`propagator` | 大件燃料（180）、可燃可引燃、作祟弹飞 | 两注册共用 | [common_fn](../../../raw/current/scripts/prefabs/bedroll.lua#L70-L80) |
| SG：`bedroll`／`wakeup` | 入睡拒绝门禁、睡眠循环与醒来动画 | 玩家端；完整状态机归 SG／组件页 | [[reference/components/sleepingbaguser]]；[bedroll 态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L12467-L12551) |
| 关联 Prefab：`manrabbit_tail`（兔绒） | 毛皮铺盖配方材料 | 掉落与兔人机制归其页 | [[reference/prefabs/manrabbit-tail]] |
| 关联 Prefab：`portabletent_item` | 便携帐篷配方消费草席卷 | 制作链 | [配方](../../../raw/current/scripts/recipes.lua#L213-L213) |
| 资源：`swap_bedroll_straw`／`swap_bedroll_furry` | 睡眠换装动画（onuse 覆盖 sleeper 的 swap_bedroll 符号） | furry 支持皮肤 build | [onuse_straw／furry](../../../raw/current/scripts/prefabs/bedroll.lua#L21-L32) |

## 典型接入

### 自定义床卷改恢复与温度参数

- 前提与选择：模组 prefab 文件内对物品挂 `sleepingbag` 后按需覆写字段；参数在服务端 `ismastersim` 分支内配置，与原版 `bedroll_furry` 同位。
- 生效与撤销：参数只影响入睡后的逐秒结算；占用与唤醒回调由组件维护，移除床具或卸载其 `sleepingbag` 组件时调用 [DoWakeUp](../../../raw/current/scripts/components/sleepingbag.lua#L74-L93)。示例针对不可堆叠床卷，消耗可堆叠物时须像[草席卷](../../../raw/current/scripts/prefabs/bedroll.lua#L11-L19)那样取出一件再删除。

```lua
-- 服务端（ismastersim 分支内）：自定义床卷的恢复与温度档
inst:AddComponent("sleepingbag")
inst.components.sleepingbag.onwake = function(bed, sleeper) -- 醒时结算，如消耗耐久
    if inst.components.finiteuses == nil or inst.components.finiteuses:GetUses() <= 0 then
        inst:Remove()
    end
end
inst.components.sleepingbag.health_tick = TUNING.SLEEP_HEALTH_PER_TICK * 0.5
inst.components.sleepingbag.sanity_tick = TUNING.SLEEP_SANITY_PER_TICK * 2 / 3
inst.components.sleepingbag.sleep_temp_min = 20
inst.components.sleepingbag.sleep_temp_max = 50
inst.components.sleepingbag:SetTemperatureTickFn(function(bed, sleeper)
    local temp = GetEntityTemperature(sleeper)
    if temp ~= nil then
        if temp < bed.components.sleepingbag.sleep_temp_min then
            SetEntityTemperature(sleeper, temp + TUNING.SLEEP_TEMP_PER_TICK)
        elseif temp > bed.components.sleepingbag.sleep_temp_max then
            SetEntityTemperature(sleeper, temp - TUNING.SLEEP_TEMP_PER_TICK)
        end
    end
end)
```

- 调整与验证：`GetEntityTemperature`／`SetEntityTemperature` 为原版全局（本例照抄 [bedroll.lua L34-L43](../../../raw/current/scripts/prefabs/bedroll.lua#L34-L43) 的毛皮实现）；入睡仍受 SG 时段／危险／饥饿门禁约束。本示例按源码模式编写、未实际运行验证。

## 常见陷阱与限制

- **边界：睡眠不跳过世界时间**：DST 床卷睡眠是实时逐秒 tick（周期 1 秒），世界时间照常推进，睡到天亮靠 phase 监听唤醒，不是快进。[SleepTick](../../../raw/current/scripts/components/sleepingbaguser.lua#L79-L108)、[WakeUpTest](../../../raw/current/scripts/components/sleepingbaguser.lua#L32-L38)
- **边界：毛皮铺盖不吃针线包**：`SEW` 动作要求目标有 `fueled` 组件，毛皮铺盖只有 `finiteuses`，不可缝补；耐久用尽即坏。[SEW 门禁](../../../raw/current/scripts/actions.lua#L1015-L1025)
- **误区：挂上 sleepingbag 就能睡**：动作候选还要玩家端标签组合（非 insomniac、无占用），SG 还有白天／危险／饥饿三道拒绝；非玩家生物挂组件不会触发玩家睡姿。[候选](../../../raw/current/scripts/componentactions.lua#L803-L807)、[SG 拒绝](../../../raw/current/scripts/stategraphs/SGwilson.lua#L12475-L12485)
- **边界：草卷廉价但有恢复折扣**：回血 0.5／秒、回理智 2/3／秒均为源码基值（默认 1 的 0.5 与 2/3 倍，头饰／人物倍率另乘），且不调温；与毛皮的 3 次耐久＋30–45 度调温对照。[参数](../../../raw/current/scripts/prefabs/bedroll.lua#L94-L95)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。毛皮铺盖增至 12 款，其中 8 款同名拼接床单。新款进入 emote_sleepy 第四套。两种床卷作祟仍不点燃，共享回调成功时可发 haunted。仅静态核对，未实机测试。
- 源码审阅：2026-11-12／2026-11-15 复核，Steam buildid 26474873。bedroll.lua 全文（双注册、共同与专属初始化、onwake／temperaturetick）、sleepingbag.lua／sleepingbaguser.lua 全文、SLEEPIN 动作与三处候选、SG bedroll／wakeup 关键段、SEW 门禁、燃料与睡眠 tuning 常数、po 两键、配方三行、生成点反查（含 map／scenarios 布点命中）；入睡后 tick 与睡眠倍率链（GOODSLEEP_SANITY／沃尔特饥饿 0.5）、temperature 的睡眠期 ambient 覆盖、WX-78 cansleepfn 拒绝反例（2026-11-15 复核）。未覆盖：SG 睡眠完整状态机（含中断细节）、皮肤 build 的实际显示、非玩家 sleeper 使用。
- Steam build `26797476` 定向核对十一条皮肤注册、简中键、库存图与睡眠符号覆盖。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/living-supplies-index|生活用品与建材]]、[[reference/components/sleepingbag]]、[[reference/prefabs/manrabbit-tail]]、[[index/reference/prefabs/index|Prefab 索引]]。
