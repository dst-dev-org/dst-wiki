---
title: "冰眼结晶器（deerclopseyeball_sentryward）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "冰眼结晶器收存符合标签的眼球后覆盖半径 35 的环境温度为 −10，生成近身冰圈，并定期尝试生成小冰川。正常取回眼球时关闭这些效果。套装由辉煌铁匠铺科技制作，需在周围有陆地的位置部署。"
aliases: ["deerclopseyeball_sentryward", "deerclopseyeball_sentryward_kit", "deerclopseyeball_sentryward_kit_placer", "冰眼结晶器", "冰眼结晶器套装", "局部降温", "眼球降温设施"]
tags: [prefab, building, item, aura]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/deerclopseyeball_sentryward.lua", "prefabs/deerclops_eyeball.lua", "components/inventoryitemholder.lua", "components/temperatureoverrider.lua", "components/periodicspawner.lua", "components/perishable.lua", "components/wildfires.lua", "components/lootdropper.lua", "prefabutil.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 冰眼结晶器（deerclopseyeball_sentryward）

## 快速判断

- 职责与适用：插入符合标签的独眼巨鹿眼球后提供区域降温、近身冰圈及小冰川生成，套装和预览同属此族，冰圈为关联注册。[激活](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L153-L188)、[本族配置与注册](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L485-L501)
- 优先使用：查 [放入眼球和作用范围](#放入眼球和作用范围) 的两种半径与取回，查 [制作、布置和拆除](#制作布置和拆除) 的陆地布置门禁和返材。
- 重要副作用：眼球作为持物保存。通过取回动作移出眼球时，取出回调停用局部温度、地图揭示、生成器及冰圈任务。若持物实体由外部直接删除，组件只清持物引用，见 [放入眼球和作用范围](#放入眼球和作用范围)。[取出回调](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L196-L227)
- 修改边界：区域覆温由 `temperatureoverrider` 注册并供按坐标查温度的系统查询；近身冰圈独立筛选和处理实体，入口见 [[reference/prefabs/crabking_claw_shadow#冰圈结算deerclopseyeballsentrywardfx|冰圈结算]]。[环境温度](../../../raw/current/scripts/components/temperatureoverrider.lua#L14-L36)、[近身更新](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L549-L582)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
| --- | --- | --- |
| `deerclopseyeball_sentryward` | `sentrywardfn` 装网络、地图、光源、动画、温度查询组件及同步位；主模拟配置持物、拆除、地图揭示和生成 | 世界设施。初始化调用空状态，检视返回 `NOEYEBALL`。[工厂](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L391-L459)、[主模拟](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L462-L512)、[空状态](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L231-L233) |
| `deerclopseyeball_sentryward_kit` | `MakeDeployableKitItem` 设 `DEPLOYMODE.CUSTOM` 与局部放置判定 | 库存套装，可布置为同名设施。[判定和注册](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L638-L648) |
| `deerclopseyeball_sentryward_kit_placer` | `MakePlacer` 用设施 bank/build 与 `idle_loop`，附放置预览回调 | 放置预览，由回调挂范围辅助。[预览回调](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L517-L524)、[注册](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L645-L648) |

简中 `STRINGS.NAMES.DEERCLOPSEYEBALL_SENTRYWARD` 为「冰眼结晶器」，`DEERCLOPSEYEBALL_SENTRYWARD_KIT` 为「冰眼结晶器套装」。同厂 `deerclopseyeball_sentryward_fx` 由独立的 [冰圈页](#关联机制导航) 入口承接。[名称键](../../../raw/current/scripts/languages/chinese_s.po#L344830-L344837)、[注册](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L645-L648)

## 关联机制导航

| 对象 | 使用范围与接线 | 依据 |
| --- | --- | --- |
| `inventoryitemholder` 与独眼巨鹿眼球 | 持物白名单认物品标签 `deerclops_eyeball`，主模拟给入和取出回调切换功能 | [[reference/components/inventoryitemholder#关键接口]]、[[reference/prefabs/boss-parts|独眼巨鹿眼球]]、[[reference/prefabs/deerclops#死亡掉落与留尸边界|普通巨鹿掉落]]、[标签](../../../raw/current/scripts/prefabs/deerclops_eyeball.lua#L21)、[接线](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L485-L488) |
| `temperatureoverrider` | 两端安装，主模拟写入温度和半径并按持物开启，由坐标查询消费 | [[reference/components/temperatureoverrider#关键接口]]、[安装](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L438-L444)、[写入](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L498-L501)、[查询](../../../raw/current/scripts/components/temperatureoverrider.lua#L14-L36) |
| `lighttweener`、`deployhelper`、`_active`／`_onhit` | 灯光与放置辅助；地图外观、活动态及受击眼球表现按主模拟和客户端回调衔接，专用服务器不装放置辅助 | [装配](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L432-L459) |
| `maprevealer` 与 `globalmapicon` | 给入时同步启动地图揭示，缺图标时排零延时任务生成。正常取回时停止揭示并移除已生成的图标。若在待建任务执行前就取回，取出回调既不取消任务，创建函数也不复查眼球，因而仍可能创建图标 | [创建图标](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L146-L151)、[启用及调度](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L182-L187)、[关闭](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L220-L227) |
| `periodicspawner` 与 [[reference/prefabs/rock-ice#温度型冰川|温度型冰川]] `rock_ice_temperature` | 持物启用定期生成；成功生成的小冰川初始阶段为 `short` | [设置](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L490-L499)、[生成回调](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L362-L366) |
| `deerclopseyeball_sentryward_fx` | 插入时生成在宿主坐标，取出或设施移除时 `KillFX`；玩法主属和目标规则见 [[reference/prefabs/crabking_claw_shadow#冰圈结算deerclopseyeballsentrywardfx|冰圈结算]] | [生成](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L174-L183)、[取回](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L213-L226)、[移除时](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L235-L239) |
| `inspectable`、`workable`、`lootdropper`、`hauntable` | 主模拟检视和拆除，锤击工作量 4；`MakeHauntableWork` 只注册返回 false 的 `_hauntempty`，作祟不推进工作 | [组件装配](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L470-L488)、[作祟接线](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L505-L510)、[作祟 helper](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |

## 放入眼球和作用范围

- 持物组件要求库存物品带 `deerclops_eyeball` 标签，设施使用单个持物位。正常给入通过 `OnEyeballGiven` 启用，正常取出通过 `OnEyeballTaken` 关闭。读档会为有效且持久化的存档持物重新生成物品，若 `GiveItem` 成功就重新开启。若持物实体被直接删除，`onremove` 只清组件引用，不触发宿主关闭回调；设施效果可能继续。定时生成器的调度由设施回调控制，运行期间没有从此持物位扣料的接线。[持物过滤](../../../raw/current/scripts/components/inventoryitemholder.lua#L89-L107)、[取出回调](../../../raw/current/scripts/components/inventoryitemholder.lua#L189-L209)、[持物存档](../../../raw/current/scripts/components/inventoryitemholder.lua#L214-L233)、[直接移除监听](../../../raw/current/scripts/components/inventoryitemholder.lua#L37-L55)、[监听注册](../../../raw/current/scripts/components/inventoryitemholder.lua#L146-L150)、[宿主开闭](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L153-L227)
- **环境层**的配置半径为 **35**、覆温 **−10**。读取 `GetTemperatureAtXZ` 时，多个有效覆温区重叠就取覆盖该点且中心最近的一处。处于本设施覆温结果下，野火的温度门会拒绝候选；查看食物腐烂的消费者自身分支，例如口袋容器内的物品改用世界温度。[配置](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L498-L499)、[数值](../../../raw/current/scripts/tuning.lua#L8001-L8003)、[范围选择](../../../raw/current/scripts/components/temperatureoverrider.lua#L14-L36)、[野火门](../../../raw/current/scripts/components/wildfires.lua#L51-L59)、[腐烂环境温度](../../../raw/current/scripts/components/perishable.lua#L172-L177)
- **近身层**另由冰圈任务按目标标签和组件处理灭火、减温、冷量和困倦，普通生成时起始半径 0.25（世界填充阶段直接采用目标半径），逐次接近 **3.5**。是否能冻结仍由冷量门与目标自身规则决定，见 [冰圈的玩法页](#关联机制导航)。[冰圈任务](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L544-L582)、[初始半径](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L617-L633)
- **小冰川**：生成器正常调度的等待为 7 天加最多 5 天随机量；每次尝试在距设施 5–12 单位中选取距离和有效步行偏移，候选点周围 2 单位需是陆地且无计入障碍的实体。生成器另检查中心 12 单位内同类密度上限 6 和候选点距在检索范围内同类至少 5 单位；失败会进入生成器重试路径。[计时与门槛](../../../raw/current/scripts/tuning.lua#L8005-L8009)、[候选点](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L369-L387)、[调度](../../../raw/current/scripts/components/periodicspawner.lua#L91-L109)、[生成器门禁](../../../raw/current/scripts/components/periodicspawner.lua#L128-L181)、[重排任务](../../../raw/current/scripts/components/periodicspawner.lua#L210-L214)

## 制作、布置和拆除

- 套装需要 `LUNARFORGING_TWO`，`nounlock=true`，`station_tag="lunar_forge"` 供站点制作栏过滤。材料为满火花柜 ×1、月亮碎片 ×8、纯粹辉煌 ×5、月岩 ×3。制作栏与临时科技见 [[reference/prefabs/lunar-forge#原型机与制作栏|辉煌铁匠铺]]；满火花柜获取见 [[reference/prefabs/security-pulse-cage|火花柜]]。[配方](../../../raw/current/scripts/recipes.lua#L858)
- 套装可在 `CanDeployAtPoint` 允许且位置周围半径 3.5 满足 `IsSurroundedByLand` 时布置；布置工厂生成世界设施、发 `onbuilt` 再移除套装。[自定义布置](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L638-L648)、[套装布置回调](../../../raw/current/scripts/prefabutil.lua#L67-L74)
- 锤拆工作量 4，按结构拆除表和 50% 向上取整，返空火花柜 ×1、月亮碎片 ×4、纯粹辉煌 ×3、月岩 ×2。满柜成分标记 `deconstruct`，实际递归到满柜拆除配方取空柜。拆除最后经无接取者的 `TakeItem()` 将当前持物卸到地面。[锤拆](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L116-L128)、[持物落地](../../../raw/current/scripts/components/inventoryitemholder.lua#L165-L207)、[结构拆除表](../../../raw/current/scripts/recipes.lua#L1674)、[满柜拆除表](../../../raw/current/scripts/recipes.lua#L1579-L1580)、[递归结算](../../../raw/current/scripts/components/lootdropper.lua#L134-L158)、[比例](../../../raw/current/scripts/tuning.lua#L155-L156)

## 常见陷阱与限制

- 防野火的判断取当前位置的环境覆温，近身灭火来自半径趋近 3.5 的冰圈，后者只对筛中的目标执行。替换冰圈美术时要保留该玩法回调及 `KillFX` 清理。[野火门槛](../../../raw/current/scripts/components/wildfires.lua#L51-L59)、[冰圈清理与目标规则](../../../raw/current/scripts/prefabs/deerclopseyeball_sentryward.lua#L528-L582)

## 验证记录

- 2026-11-28 定向复核 Steam build 26797476 的温度型冰川关联条目，确认 `periodicspawner` 绑定的注册与生成回调指定的 `short` 初始阶段。该版的「冰眼结晶器」「冰眼结晶器套装」名称键、译文和原锚点一致。
- 源码审阅：2026-11-19，Steam buildid 26474873。核验名称、工厂、布置与返材，持物开闭、独立环境温度和近身冰圈、地图与小冰川生成接线。
- 未覆盖所有局部温度消费者、与外部温度覆盖重叠时的实际地图表现，以及地图图标的客户端显示差异。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)更新来源行号与显示位置；另按 standardcomponents 空回调复核修正作祟表述（见上）；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/functional-structures-index|功能结构部署包（暂行索引）]]。
