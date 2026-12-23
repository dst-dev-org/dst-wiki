---
title: "specialeventsetup"
created: "2026-10-28"
updated: "2026-12-20"
type: component
summary: "世界级节日事件装配器：读档对比前后激活事件，为万圣节补发饰品、为猫猫年布置捉迷藏基特猫，并推送事件装配钩子。"
aliases: ["specialeventsetup", "节日事件", "万圣节饰品补发", "猫猫年活动"]
tags: [component, lifecycle, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["components/specialeventsetup.lua", "constants.lua", "prefabs/mound.lua", "prefabs/forest.lua", "gamelogic.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# specialeventsetup

## 快速判断

- 职责与适用：森林世界主模拟在 `OnPostInit` 对比存档上次记录的主活动与额外活动集合、按当前世界设置应用后的活动集合，先关闭已移出的活动，再装配新加入的活动。[安装](../../../raw/current/scripts/prefabs/forest.lua#L674) [主模拟断言](../../../raw/current/scripts/components/specialeventsetup.lua#L9) [世界设置应用](../../../raw/current/scripts/gamelogic.lua#L365-L373) [差集与顺序](../../../raw/current/scripts/components/specialeventsetup.lua#L303-L322)
- 优先使用：模组监听世界事件 `ms_setupspecialevent`/`ms_shutdownspecialevent` 接入自己的节日（装配时 event 参数为事件枚举）；万圣节挖坟蝙蝠概率读公开字段 `halloween_bat_grave_spawn_chance`。[模组钩子](../../../raw/current/scripts/components/specialeventsetup.lua#L283-L284) [坟场消费](../../../raw/current/scripts/prefabs/mound.lua#L100-L113)
- 重要副作用：装配会直接 SpawnPrefab 修改世界（饰品散布、基特猫藏匿点），一次性执行不做增量；关闭路径目前只推事件，万圣节残留饰品清理是 TODO。[装配](../../../raw/current/scripts/components/specialeventsetup.lua#L274-L285) [关闭 TODO](../../../raw/current/scripts/components/specialeventsetup.lua#L290-L292)
- 修改边界：`OnSave` 写 `current_event`、`current_extra_events` 和蝙蝠概率；`OnLoad` 将存档中的活动读为 `prev_event`、`prev_extra_events` 供初始化比较，并兼容旧 `halloweentrinkets` 字段。[存读](../../../raw/current/scripts/components/specialeventsetup.lua#L328-L345)

## 关键接口

| 接口 | 条件、作用与证据 |
|---|---|
| `OnPostInit()` | 先调 `oceanfishdef.SpecialEventSetup()`（鱼类事件数据），再把上次与当前的主活动、额外活动各合成去重集合，去掉 `none` 后按差集关闭和装配。同一活动只在主项与额外项之间移动时，两次集合都包含它，不进入这两个分支。[实现](../../../raw/current/scripts/components/specialeventsetup.lua#L303-L322) [合并集合](../../../raw/current/scripts/constants.lua#L1114-L1123) |
| `SetupNewSpecialEvent(event)` | `YOT_CATCOON`→基特猫捉迷藏布置；`HALLOWED_NIGHTS`→饰品补发；其他事件只推钩子。无返回值。[实现](../../../raw/current/scripts/components/specialeventsetup.lua#L274-L285) |
| `ShutdownPrevSpecialEvent(event)` | 目前无内置清理（万圣节 TODO），仅推 `ms_shutdownspecialevent`。[实现](../../../raw/current/scripts/components/specialeventsetup.lua#L287-L296) |
| `ms_setupspecialevent`／`ms_shutdownspecialevent`（世界事件） | 模组接入点：data 为事件枚举。原版脚本内无消费者。[推送](../../../raw/current/scripts/components/specialeventsetup.lua#L284) [关闭推送](../../../raw/current/scripts/components/specialeventsetup.lua#L295) |
| `halloween_bat_grave_spawn_chance`（公开字段） | 挖坟蝙蝠累计概率：mound 每次挖坟失败累加 0.1～0.2，出蝙蝠即清零；存档保存。[字段](../../../raw/current/scripts/components/specialeventsetup.lua#L27) [消费](../../../raw/current/scripts/prefabs/mound.lua#L100-L113) |

### 万圣节饰品补发

主模拟初始化发现万圣夜加入当前活动集合时，装配入口调用补发。组件的 `prev_event` 非 `nil` 时先扫 `Ents`，按 Prefab 名拆出的单一数字累计现存 `trinket_32`～`trinket_46` 实体，数到第 16 个便返回，挂饰不计入。新世界的 `prev_event` 初值为 `NONE`，也会先扫描。读到缺少 `current_event` 的旧档时，`prev_event` 才会变为 `nil`。此时旧 `halloweentrinkets` 标记等于当前年份字符串便跳过补发；若标记为真值但与该字符串不同，仍先扫描；标记为 `nil` 或 `false` 时直接进入撒点。[装配入口](../../../raw/current/scripts/components/specialeventsetup.lua#L274-L285) [活动差集](../../../raw/current/scripts/components/specialeventsetup.lua#L316-L321) [年份来源](../../../raw/current/scripts/components/specialeventsetup.lua#L18) [初值](../../../raw/current/scripts/components/specialeventsetup.lua#L28-L29) [计数与年份分支](../../../raw/current/scripts/components/specialeventsetup.lua#L34-L59) [读档](../../../raw/current/scripts/components/specialeventsetup.lua#L337-L345)

撒点池含 32～46 号 [[reference/prefabs/trinkets#注册与构造|杂件]]各 2 份，以及 `halloween_ornament_1` 至 `halloween_ornament_<NUM_HALLOWEEN_ORNAMENTS>` 各 1 份。挂饰数量见 [[reference/prefabs/halloween-ornaments#注册与构造|万圣夜挂饰注册]]。遍历 `TheWorld.topology.nodes` 时，对 `i % 4 == 0` 的节点请求 5 个候选点；首个 `IsAboveGroundAtPoint` 为真且半径 1 内无实体的点放 1 件，随即处理下一节点。成功放置才推进池索引，洗牌后的池用取模循环取件。[杂件编号](../../../raw/current/scripts/constants.lua#L1608-L1609) [挂饰数量常量](../../../raw/current/scripts/constants.lua#L1234) [建池与撒点](../../../raw/current/scripts/components/specialeventsetup.lua#L61-L93)

### 猫猫年基特猫布置

8 种 kitcoon 变体各有专属生物群系与藏匿点数据（[数据表](../../../raw/current/scripts/components/specialeventsetup.lua#L236-L246)）；先经 `ms_collectallkitcoons` 收编现存个体避免重复生成，再逐只按“群系内合格藏匿点 → 补生成 fallback prefab → 应急小物（rocks/twigs/cutgrass/log）→ 全图任意点 → 出生点附近”的兜底链安置，全失败则直接把猫放出生点旁（[兜底链](../../../raw/current/scripts/components/specialeventsetup.lua#L98-L225)）。数据表对模组无钩子（源码 TODO 明示，[注释](../../../raw/current/scripts/components/specialeventsetup.lua#L248)）。

## 典型接入

### 模组节日接入装配/关闭钩子

- 前提与选择：服务端、森林世界（洞穴不装本组件）。监听世界事件即可在原版事件启停时机执行自己的装配；事件枚举自 `SPECIAL_EVENTS`。注意组件只对 `YOT_CATCOON`/`HALLOWED_NIGHTS` 有内置装配，其余枚举仅推事件——模组内容全部自行处理。[分发](../../../raw/current/scripts/components/specialeventsetup.lua#L277-L281)
- 生效与撤销：OnPostInit 每次世界加载各触发一次（新增装配、移除关闭）；世界运行中不会重复触发。[触发时机](../../../raw/current/scripts/components/specialeventsetup.lua#L309-L321)

```lua
-- modmain.lua：接入模组节日事件的装配与关闭
AddPrefabPostInit("world", function(inst)
    if not TheWorld.ismastersim then
        return
    end
    inst:ListenForEvent("ms_setupspecialevent", function(world, event)
        if event == SPECIAL_EVENTS.HALLOWED_NIGHTS then
            -- 自己的万圣节内容装配
        end
    end)
    inst:ListenForEvent("ms_shutdownspecialevent", function(world, event)
        -- 对应清理
    end)
end)
```

- 调整与验证：选 `SPECIAL_EVENTS` 中的事件，在世界设置中调整主项或该活动的额外选项后重载档位，观察初始化时的装配与关闭日志。仅在两个设置之间移动同一活动时，按集合不变处理。[枚举](../../../raw/current/scripts/constants.lua#L841-L857) [设置应用](../../../raw/current/scripts/gamelogic.lua#L365-L373) [日志分支](../../../raw/current/scripts/components/specialeventsetup.lua#L309-L320)

## 常见陷阱与限制

- **钩子只在装配时机推一次：** 世界加载完成后新增事件不会实时触发（对比逻辑只在 OnPostInit）；想运行中切换需自己处理实体与再触发。[单次触发](../../../raw/current/scripts/components/specialeventsetup.lua#L303-L322)
- **候选点全被拒绝时跳过该节点：** [万圣节饰品补发](#万圣节饰品补发)在单次遍历中检查返回的候选，当前节点没有合法点就继续，成功件数取决于找到合法点的节点数。[放置条件](../../../raw/current/scripts/components/specialeventsetup.lua#L72-L93)
- **猫猫年数据表无模组钩子：** `kitten_hiding_data` 是函数局部表，TODO 注释明确未提供扩展点；新增 kitcoon 变体需整体接管 `_SetupYearOfTheCatcoon` 或补发生成的猫。[TODO](../../../raw/current/scripts/components/specialeventsetup.lua#L248)
- **活动值在生成世界实体之前应用：** Steam build `27075228` 的初始主活动为 `none`，额外表为空。新进程保留默认设置时不补发万圣夜饰品。若上次存档含万圣夜、本次活动集合已移除它，则推送关闭事件。读档时，`DoInitGame` 把 shard 选项合入存档世界覆写，`PopulateWorld` 先应用主项与值为 `enabled` 的额外项，再生成世界。若在初始化比较完成后改活动全局，`OnSave` 会保存届时的值供下次比较。加载路径见 [[reference/prefabs/event-dependencies#世界活动启用|世界活动启用]]。[初始值](../../../raw/current/scripts/constants.lua#L858-L859) [合入 shard 选项](../../../raw/current/scripts/gamelogic.lua#L834-L840) [活动施加与生成世界](../../../raw/current/scripts/gamelogic.lua#L365-L391) [保存活动](../../../raw/current/scripts/components/specialeventsetup.lua#L328-L335)
- **存档字段与旧档迁移：** 新档记录 `current_event` 与 `current_extra_events`，读取时分别赋给组件的 `prev_event` 与 `prev_extra_events`，额外项缺省为空表。旧 `halloweentrinkets` 仍读入供万圣节饰品迁移。[存读](../../../raw/current/scripts/components/specialeventsetup.lua#L328-L345) [饰品迁移](../../../raw/current/scripts/components/specialeventsetup.lua#L34-L58)

## 验证记录

- 整页基线为 Steam build `26335394`。在 `27075228` 定向核对活动初值、读档应用及装配与关闭条件。
- 全页源码审阅于 2026-10-28 按 Steam buildid `26230496` 进行，覆盖活动对比、万圣节与猫猫年装配、存读迁移、钩子和挖坟蝙蝠消费端。
- `dst_build` 记载 2026-11-01 的迁移版本 `26335394`，迁移范围见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。
- Steam buildid `26797476` 的定向源码审阅覆盖读档主活动与额外活动、初始化差集、存档字段，以及万圣夜的补发门禁、物品池与候选点。
- 未运行游戏，各节日实体的具体玩法归各自页面。

相关：[[reference/components/carnivalevent]]、[[reference/components/regrowthmanager]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
