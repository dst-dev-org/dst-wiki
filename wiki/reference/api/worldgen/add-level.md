---
title: AddLevel 注册世界预设与生成回调
created: "2026-12-03"
updated: "2026-12-20"
type: api
summary: 在 modworldgenmain.lua 注册前端可选的世界预设，并在实际生成的任务入列前按关卡 ID 或通用回调修改 Level。
aliases: [AddLevel, AddLevelPreInit, AddLevelPreInitAny, 自定义世界预设, 世界预设不显示, 修改关卡生成]
tags: [modding, worldgen]
dst_build: "steam-buildid:27519578"
sources:
  - modutil.lua
  - modcompatability.lua
  - mods.lua
  - gamemodes.lua
  - gamelogic.lua
  - shardindex.lua
  - util.lua
  - worldgen_main.lua
  - map/levels.lua
  - map/level.lua
  - map/settings.lua
  - map/customize.lua
  - map/locations.lua
  - map/levels/forest.lua
  - map/tasksets/forest.lua
  - map/forest_map.lua
  - map/startlocations.lua
  - map/storygen.lua
  - screens/redux/presetpopupscreen.lua
  - screens/redux/servercreationscreen.lua
  - widgets/redux/worldsettings/presetbox.lua
  - widgets/redux/worldsettings/worldsettingsmenu.lua
  - widgets/redux/worldsettings/worldsettingstab.lua
reliability: verified
validation: source-reviewed
status: active
---

# AddLevel 注册世界预设与生成回调

## 快速判断

- **优先使用**　在 `modworldgenmain.lua` 用 `AddLevel` 提供可选预设，用 `AddLevelPreInit` 或 `AddLevelPreInitAny` 调整实际生成的关卡。脚本入口与前端部分加载见 [[reference/api/worldgen/add-room#关键流程|世界生成 API 的加载路径]]，拆文件可用 [[reference/api/loading/modimport|modimport]]。[模组接口](../../../../raw/current/scripts/modutil.lua#L237-L249) [预设登记](../../../../raw/current/scripts/modutil.lua#L287-L293) [生成回调](../../../../raw/current/scripts/map/level.lua#L108-L127)
- **重要副作用**　ID 在三张表中都无冲突时，一次登记提供旧式关卡、世界设置预设、世界生成预设三个记录。同一 ID 可用于前端合并模式同时选取后两者。[三表登记](../../../../raw/current/scripts/map/levels.lua#L720-L744) [合并模式应用](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingstab.lua#L340-L354)
- **修改边界**　前端确认后将设置和生成选项合并成完整关卡数据。新世界生成时以传入的数据构造 `Level`，在任务集数据写入之后调用关卡回调。已有世界走存档读取路径。[合并选项](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingstab.lua#L458-L466) [读档与新建](../../../../raw/current/scripts/gamelogic.lua#L1092-L1114) [实际生成](../../../../raw/current/scripts/worldgen_main.lua#L386-L406) [写入任务集与回调](../../../../raw/current/scripts/map/level.lua#L89-L127)

## 关键接口

| 接口或字段 | 用法与生效条件 |
|---|---|
| `AddLevel(level_type, data)` | 模组环境函数，无返回值。传类型和预设表。常规生存地表用 `LEVELTYPE.SURVIVAL`、`location = "forest"`。给出字符串 `id`、界面 `name`、`desc`、`version = 2` 和键值表 `overrides`，无覆盖项也传 `{}`。登记直接读取 `data.overrides` 做拆分。[模组入口](../../../../raw/current/scripts/modutil.lua#L287-L293) [环境常量](../../../../raw/current/scripts/mods.lua#L280-L290) [生存类型](../../../../raw/current/scripts/gamemodes.lua#L13-L20) [构造数据](../../../../raw/current/scripts/map/level.lua#L4-L24) [拆分实现](../../../../raw/current/scripts/map/levels.lua#L720-L744) [覆盖项扫描](../../../../raw/current/scripts/map/customize.lua#L831-L846) |
| `AddLevelPreInit(levelid, fn)` | 以 `levelid` 为精确键追加 `fn(level)`，无返回值。生成时用当前关卡的 `self.id` 查找回调，大小写按 Lua 表键匹配。[登记](../../../../raw/current/scripts/modutil.lua#L237-L244) [按键取回](../../../../raw/current/scripts/mods.lua#L818-L837) [调用](../../../../raw/current/scripts/map/level.lua#L108-L116) |
| `AddLevelPreInitAny(fn)` | 向通用列表追加 `fn(level)`，无返回值。生成时先执行按 ID 匹配的列表，再执行通用列表。各模组列表按启用模组次序和各自登记次序取回，同一函数重复登记会增加调用次数。回调原地改 `Level`，调用处忽略返回值。实际生成中若任一关卡回调抛错，日志会出现 `error calling` 和堆栈，生成在进入地图尝试循环前中止。见 [[reference/api/worldgen/add-task#关键流程|PreInit 的错误处理]]。[登记](../../../../raw/current/scripts/modutil.lua#L245-L249) [列表取回](../../../../raw/current/scripts/mods.lua#L818-L837) [调用顺序](../../../../raw/current/scripts/map/level.lua#L112-L127) [回调错误与日志](../../../../raw/current/scripts/mods.lua#L153-L166) [生成端抛错](../../../../raw/current/scripts/mods.lua#L590-L598) [地图尝试顺序](../../../../raw/current/scripts/worldgen_main.lua#L402-L422) |

## 关键流程

1. **登记与拆分。** 缺少 `version` 或版本小于 2 时，升级器先深复制表。遇到旧式 `{键, 值}` 覆盖项时先调用 `moderror`。开启模组错误时抛出异常，登记中止。仅打印时继续，把条目转换到副本的 `ret.overrides`。旧分支清除 `set_pieces`、补 `location = "forest"` 时写入的是原表，后续构造 `Level` 时，返回的副本仍会因相应字段触发断言。新预设直接写新版表，把 `set_pieces`、`optionaltasks` 等任务集字段放在 [[reference/api/worldgen/add-task-set|任务集]]。[升级分支](../../../../raw/current/scripts/modcompatability.lua#L2-L47) [错误开关](../../../../raw/current/scripts/modutil.lua#L105-L117) [构造断言](../../../../raw/current/scripts/map/level.lua#L10-L22)

   登记顺序为完整 `Level`、SETTINGS、WORLDGEN。SETTINGS 摘取世界设置项和 `hideminimap`，WORLDGEN 从副本剔除拆出的设置键和 `hideminimap`。拆分器将 `flowers`、`flower_cave` 额外映射到对应的再生设置，原生成键仍留在 WORLDGEN。三个列表各自按忽略大小写的 ID 查重，精确大写的 `CUSTOM_` 为保留前缀。完整关卡重名会拦下本次三个登记。SETTINGS 重名时，若 `moderror` 仅打印，仍会尝试登记 WORLDGEN，若抛错则中止。WORLDGEN 重名会拒绝写入该侧。拆分阶段此前已写的记录会保留。[三表登记与查重](../../../../raw/current/scripts/map/levels.lua#L720-L783) [完整关卡查名](../../../../raw/current/scripts/map/levels.lua#L99-L148) [设置查名](../../../../raw/current/scripts/map/levels.lua#L260-L305) [生成查名](../../../../raw/current/scripts/map/levels.lua#L414-L459) [再生设置映射](../../../../raw/current/scripts/map/customize.lua#L831-L846)

2. **前端选择。** 建房界面按当前分类、游戏模式对应的 `level_type`、当前 `location` 和前端标志取候选。模组候选要匹配类型和位置，且 `hideinfrontend` 不能为 `true`。随后弹窗按候选 ID 取缓存中的 SETTINGS 数据，缓存未命中才按 ID 查询 SETTINGS 数据，两处都取不到则跳过条目。因此在缓存无记录时，只有 WORLDGEN 记录的候选不会显示。合并列表也会纳入匹配条件的 SETTINGS 候选，可显示仅有 SETTINGS 记录的条目。[窗体入参](../../../../raw/current/scripts/widgets/redux/worldsettings/presetbox.lua#L187-L214) [设置候选](../../../../raw/current/scripts/map/levels.lua#L220-L231) [生成候选](../../../../raw/current/scripts/map/levels.lua#L376-L387) [合并候选](../../../../raw/current/scripts/map/levels.lua#L540-L564) [弹窗缓存](../../../../raw/current/scripts/screens/redux/presetpopupscreen.lua#L22) [条目门禁](../../../../raw/current/scripts/screens/redux/presetpopupscreen.lua#L332-L345)

   合并模式确认时分别按相同 ID 查两侧。按 ID 查找忽略大小写，范围覆盖各类型，且不重跑位置或可见性筛选。查不到的一侧才用当前类型和位置的默认预设。因此确认一个确实只有 SETTINGS 数据的条目时，WORLDGEN 采用默认项。按 ID 读取时，各分类按各自规则合入位置默认数据。收集生成输入时，界面取选中的两侧预设，应用改项并合并，保留 WORLDGEN 的位置。[确认入口](../../../../raw/current/scripts/screens/redux/presetpopupscreen.lua#L361-L364) [按 ID 加载两侧](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingstab.lua#L340-L354) [设置查找](../../../../raw/current/scripts/map/levels.lua#L260-L305) [生成查找](../../../../raw/current/scripts/map/levels.lua#L414-L459) [旧式数据查找](../../../../raw/current/scripts/map/levels.lua#L99-L128) [选项收集](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingsmenu.lua#L283-L286) [界面调整](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingsmenu.lua#L315-L327) [合并](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingstab.lua#L458-L466)

3. **生成中修改。** 建房收集各分片的选项并序列化。分片从其生成选项提供完整 `level_data`，实际生成先构造 `Level`、选 Prefab swaps，再调用 `ChooseTasks`。它先读取 `overrides.task_set`，执行任务集回调，并把任务集字段复制到 `Level`。随后依次调用两类关卡回调，再将 `level.tasks` 的任务入列。此时改 `level.tasks` 可影响主任务列表。若要选取另一份任务集，应在 `ChooseTasks` 之前设置 `overrides.task_set`。[前端序列化](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L280-L292) [传递各分片数据](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L312-L340) [读取与存入分片选项](../../../../raw/current/scripts/shardindex.lua#L501-L525) [分片生成选项](../../../../raw/current/scripts/shardindex.lua#L584-L586) [生成参数](../../../../raw/current/scripts/gamelogic.lua#L1092-L1100) [生成顺序](../../../../raw/current/scripts/worldgen_main.lua#L386-L406) [任务集与关卡回调](../../../../raw/current/scripts/map/level.lua#L89-L127)

## 典型接入

### 选择地表预设并核对两个关卡回调

从 [[cookbook/mod-starter#最小-demo|模组起步文件]] 准备 `modinfo.lua`。将以下代码放在已启用的测试模组根目录的 `modworldgenmain.lua`，前端和实际生成都启用该模组，测试时关闭其他会修改生成的模组。在普通生存的地表新档，打开预设合并模式并确认选择「回调测试地表」，保留预设选项后创建世界。示例复用原版地表默认任务集和原生起点，无需新增资源。[地表默认任务集](../../../../raw/current/scripts/map/locations.lua#L2-L16) [两种原版起点](../../../../raw/current/scripts/map/startlocations.lua#L94-L106) [确认选择](../../../../raw/current/scripts/screens/redux/presetpopupscreen.lua#L361-L367) [加载生成模组](../../../../raw/current/scripts/worldgen_main.lua#L136-L148)

```lua
local preset_id = modname .. "_PresetProbe"

AddLevel(LEVELTYPE.SURVIVAL, {
    id = preset_id,
    name = "回调测试地表",
    desc = "用生成日志核对关卡回调顺序。",
    location = "forest",
    version = 2,
    overrides = {
        task_set = "default",
        start_location = "plus",
    },
})

AddLevelPreInit(preset_id, function(level)
    print("[AddLevel demo] matched=" .. level.id)
    level.overrides.start_location = "default"
end)

AddLevelPreInitAny(function(level)
    if level.location == "forest" then
        print("[AddLevel demo] current=" .. level.id .. " start=" .. tostring(level.overrides.start_location))
    end
end)
```

- **预期**　在生成日志中先看到带该 ID 的 `matched=`，再看到同一 ID 的 `current=` 和 `start=default`。起点选择晚于两个回调，原生起点日志预期随后打印 `Has start node` 和 `Clearing`。这些日志表明 Lua 取到了关卡及起点数据，地图仍需通过后续地形提交。任务选择和两个关卡回调位于地图重试循环之外。[回调顺序](../../../../raw/current/scripts/map/level.lua#L108-L127) [起点选取](../../../../raw/current/scripts/map/forest_map.lua#L402-L423) [起点日志](../../../../raw/current/scripts/map/storygen.lua#L942-L949) [任务选择与重试](../../../../raw/current/scripts/worldgen_main.lua#L402-L435) [地图提交](../../../../raw/current/scripts/map/forest_map.lua#L530-L537)
- **分开选择的对照**　保持同一测试环境。在新地表的分开模式中，世界生成侧选「回调测试地表」，世界设置侧选原版 `SURVIVAL_TOGETHER`，不另存预设。生成日志打印的输入表应同时含自定义 `worldgen_id`、原版 `settings_id` 及 `id = "SURVIVAL_TOGETHER"`。此例的原版 `default` 任务集保留传入的 ID，通用回调会打印 `current=SURVIVAL_TOGETHER`，自定义 ID 的 `matched=` 不出现。[原版设置预设](../../../../raw/current/scripts/map/levels/forest.lua#L292-L301) [普通预设选项](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingsmenu.lua#L283-L286) [两侧合并](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingstab.lua#L458-L466) [输入日志](../../../../raw/current/scripts/worldgen_main.lua#L379-L387) [原版默认任务集](../../../../raw/current/scripts/map/tasksets/forest.lua#L2-L78) [回调取回](../../../../raw/current/scripts/map/level.lua#L108-L121)
- **排查与撤销**　若自定义条目未显示，核对前端是否加载该模组、候选的类型和位置、`hideinfrontend`，以及同一 ID 的 SETTINGS 数据。撤销时移除这些登记，另建测试世界选择原版预设。[前端加载](../../../../raw/current/scripts/mods.lua#L384-L406) [列表及设置数据门禁](../../../../raw/current/scripts/screens/redux/presetpopupscreen.lua#L332-L345)

## 常见陷阱与限制

- **分开模式的关卡 ID。** 使用普通预设时，生成输入先合入 WORLDGEN，再合入 SETTINGS。后者覆盖通用 `id`，随后位置单独恢复为 WORLDGEN 的 `location`。输入保留两侧专属的 `worldgen_id` 和 `settings_id`。`Level` 构造器从输入的通用 `id` 初始化实例的 `self.id` 和 `self.worldgen_id`。排查钩子时先查输入日志，再核对任务集字段应用后、取回调当时的 `self.id`。若任务集数据改写了 `id`，则按改写后的值精确匹配。[合并与位置](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingstab.lua#L458-L466) [后表覆盖](../../../../raw/current/scripts/util.lua#L424-L452) [设置 ID](../../../../raw/current/scripts/map/settings.lua#L19-L23) [生成数据和实例](../../../../raw/current/scripts/worldgen_main.lua#L379-L387) [关卡 ID 初始化](../../../../raw/current/scripts/map/level.lua#L4-L8) [Level:SetID](../../../../raw/current/scripts/map/level.lua#L229-L233) [按键调用时点](../../../../raw/current/scripts/map/level.lua#L108-L120)
- 需要注册可选的起点组合时，先用 [[reference/api/worldgen/add-start-location|AddStartLocation]] 登记，再让预设 `overrides.start_location` 指向该注册名。已经构造的前端预设数据不会因生成回调改写 `Level` 而改变菜单显示。[前端预设选项](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingsmenu.lua#L380-L412) [配置消费](../../../../raw/current/scripts/map/forest_map.lua#L402-L423)

## 验证记录

- 源码审阅（2026-12-03，Steam buildid 26797476）覆盖旧格式转换、三表登记、前端筛选与应用、生成关卡回调次序与错误边界，以及示例日志的正常和对照分支。
- 未覆盖自定义分片覆盖文件的组合结果、原生地图布置和种子差异。
- 未运行游戏。前端条目和生成日志为按本版 Lua 源码推导的预期。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/api/worldgen/index|世界生成 API]]。
