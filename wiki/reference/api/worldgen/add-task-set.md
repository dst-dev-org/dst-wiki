---
title: AddTaskSet 注册并修改世界生成任务集
created: "2026-12-03"
updated: "2026-12-20"
type: api
summary: 在 modworldgenmain.lua 注册任务集，由本轮 overrides.task_set 选择，并在任务入列前按 ID 或对当前任务集修改副本。
aliases: [AddTaskSet, AddTaskSetPreInit, AddTaskSetPreInitAny, task_set, 添加生物群落选项, 修改世界生成任务集]
tags: [modding, worldgen]
dst_build: "steam-buildid:27519578"
sources:
  - gamemodes.lua
  - mods.lua
  - modutil.lua
  - util.lua
  - gamelogic.lua
  - worldgen_main.lua
  - screens/redux/servercreationscreen.lua
  - widgets/redux/modstab.lua
  - widgets/redux/serversettingstab.lua
  - widgets/redux/worldsettings/worldsettingstab.lua
  - widgets/redux/worldsettings/worldsettingsmenu.lua
  - widgets/redux/worldsettings/settingslist.lua
  - widgets/spinner.lua
  - languages/chinese_s.po
  - map/customize.lua
  - map/locations.lua
  - map/level.lua
  - map/network.lua
  - map/tasksets.lua
  - map/tasksets/forest.lua
  - map/storygen.lua
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# AddTaskSet 注册并修改世界生成任务集

## 快速判断

- **优先使用**　需要独立可选的一组任务时，在 `modworldgenmain.lua` 用 `AddTaskSet` 登记，再让关卡的 `overrides.task_set` 指向其 ID。只调整原版或模组已有任务集时，按 ID 用 `AddTaskSetPreInit`。需要检查当前所选任务集时，用 `AddTaskSetPreInitAny`。[登记入口](../../../../raw/current/scripts/modutil.lua#L250-L265) [公开包装器](../../../../raw/current/scripts/modutil.lua#L294-L297) [生成选择](../../../../raw/current/scripts/map/level.lua#L89-L110)
- **重要副作用**　`AddTaskSet` 在传入表上补默认 `location` 并保存该表。真正选择时，按名回调先改本轮取出的深复制表，随后 Any 回调继续改同一张表。回调结束后，任务集的各字段会逐项赋给关卡对象。[登记及默认值](../../../../raw/current/scripts/map/tasksets.lua#L62-L71) [取表与复制](../../../../raw/current/scripts/map/tasksets.lua#L9-L17) [修改并应用](../../../../raw/current/scripts/map/level.lua#L89-L110)
- **修改边界**　创建服务器时，前端的“生物群落”选项读取登记数据。PreInit 的对象是实际生成所选任务集的副本，修改发生在关卡生成取表阶段。模组入口和重新加载见 [[reference/api/worldgen/add-room#关键流程|世界生成入口与前端加载]]。[世界生成选项](../../../../raw/current/scripts/map/customize.lua#L396-L402) [前端列表](../../../../raw/current/scripts/map/tasksets.lua#L19-L41) [简中标签](../../../../raw/current/scripts/languages/chinese_s.po#L433914-L433917) [生成加载](../../../../raw/current/scripts/worldgen_main.lua#L136-L148) [生成回调](../../../../raw/current/scripts/map/level.lua#L89-L110)

## 关键接口

| 接口或字段 | 用法与生效条件 |
|---|---|
| `AddTaskSet(id, data)` | `id` 使用带模组前缀的唯一字符串，`data` 为任务集定义表。按 ID 精确匹配原版及模组的登记表键，大小写和空格须与登记时一致。重名走 `moderror` 并拒绝写入。`data.location` 空缺时填 `"forest"`。前端候选用 `data.name` 作标签、`id` 作选项值。公开包装器无返回值。[包装器](../../../../raw/current/scripts/modutil.lua#L294-L297) [查名](../../../../raw/current/scripts/map/tasksets.lua#L9-L17) [登记](../../../../raw/current/scripts/map/tasksets.lua#L62-L71) [候选字段](../../../../raw/current/scripts/map/tasksets.lua#L19-L32) |
| `AddTaskSetPreInit(id, fn)` | 按任务集 ID 追加 `fn(taskset)`。实际生成使用匹配 ID 的回调，在应用任务集字段前修改副本。目标 ID 使用实际选项值，例如 `"default"`，可从前端候选的 `data` 对照。[登记](../../../../raw/current/scripts/modutil.lua#L250-L257) [候选字段](../../../../raw/current/scripts/map/tasksets.lua#L19-L32) [执行](../../../../raw/current/scripts/map/level.lua#L89-L110) |
| `AddTaskSetPreInitAny(fn)` | 追加 `fn(taskset)`，不筛 ID。回调参数为当前选取的数据表，调用者只传这一个参数。Any 回调在该 ID 的全部按名回调后运行。两类回调修改传入的同一份副本，调用者使用这张表继续生成，回调返回值不参与生成。[登记](../../../../raw/current/scripts/modutil.lua#L258-L265) [按名与 Any 执行](../../../../raw/current/scripts/map/level.lua#L95-L110) |
| `data.tasks`、`data.optionaltasks`、`data.numoptionaltasks` | `tasks` 是主任务名数组，按数组顺序入列。`numoptionaltasks` 为正且提供可选数组时，先用 `shuffleArray` 原地打乱 `optionaltasks`，再按顺序添加。单个条目可以是一组任务名数组，抽到该组时整组入列，计数逐个减，末组可超过名额。任务副本与房间修改见 [[reference/api/worldgen/add-task#关键流程|AddTask 的消费顺序]]。[入列实现](../../../../raw/current/scripts/map/level.lua#L123-L149) [原地打乱](../../../../raw/current/scripts/util.lua#L866-L873) |
| `data.valid_start_tasks` | 配置此字段时使用非空任务名数组，生成器从中随机取一个名称。省略字段或抽中的任务未在生成图中找到时，使用主区域的起始任务。若抽中的任务已在图中但没有合格的入口节点，取入口时会触发断言。原版地表 `default` 将 `Make a pick` 写进数组。见[[reference/api/worldgen/add-start-location#关键流程|起点房间的生成流程]]。[原版配置](../../../../raw/current/scripts/map/tasksets/forest.lua#L37-L39) [起始任务与回退](../../../../raw/current/scripts/map/storygen.lua#L916-L940) [入口资格与断言](../../../../raw/current/scripts/map/network.lua#L567-L576) |

## 关键流程

1. **前端列候选。** 创建服务器的世界生成菜单经 `Customize.GetWorldGenOptionsWithLocationDefaults` 读取 `task_set` 选项。该选项的描述函数 `GetGenTaskLists(location)` 直接枚举原版和模组登记，把标签与 ID 交给选项控件。以有效地表或洞穴 `location` 查询时，匹配 location 的任务集可入列表，匹配分支不检查 `hideinfrontend`。该函数列表为空时补显示用的 `default` 候选。选中后的值进入菜单 tweak，并在收集生成配置时写入 `overrides.task_set`。[世界生成菜单](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingsmenu.lua#L269-L275) [选项定义](../../../../raw/current/scripts/map/customize.lua#L396-L402) [选项展开](../../../../raw/current/scripts/map/customize.lua#L819-L828) [前端候选与显示回退](../../../../raw/current/scripts/map/tasksets.lua#L19-L41) [选项控件](../../../../raw/current/scripts/widgets/redux/worldsettings/settingslist.lua#L278-L310) [选中后写 tweak](../../../../raw/current/scripts/widgets/redux/worldsettings/settingslist.lua#L510-L518) [值优先级](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingsmenu.lua#L94-L102) [收集覆盖项](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingsmenu.lua#L315-L327)

   同一建房界面内若先构建地表选项、再启用模组，前端部分加载可以完成任务集登记。当前游戏模式的选中项位置未变时，`DirtyFromMods` 调用的普通 `Refresh` 重绘现有列表，新增候选要等 `RefreshOptionItems` 重新读取选项。[登记](../../../../raw/current/scripts/map/tasksets.lua#L62-L71) [启用时部分加载](../../../../raw/current/scripts/widgets/redux/modstab.lua#L974-L984) [通知界面](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1010-L1012) [普通刷新入口](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L710-L717) [更新模式控件](../../../../raw/current/scripts/widgets/redux/serversettingstab.lua#L361-L365) [模式选中事件](../../../../raw/current/scripts/widgets/spinner.lua#L518-L528) [重绘列表](../../../../raw/current/scripts/widgets/redux/worldsettings/settingslist.lua#L520-L525) [重新取选项](../../../../raw/current/scripts/widgets/redux/worldsettings/settingslist.lua#L417-L425)

2. **按本轮配置取定义。** 创建服务器收集生成配置，生成入口以本轮 `level_data` 构造 `Level`。`Level:ChooseTasks` 读取 `self.overrides.task_set`，未提供该值直接断言。原版地点给地表默认 `default`，给洞穴默认 `cave_default`。查询 ID 优先取模组登记，其次取原版登记，成功返回深复制表。ID 查无登记时返回 `nil`。[收集关卡配置](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingstab.lua#L458-L466) [创建服务器收集与序列化](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L284-L321) [生成配置](../../../../raw/current/scripts/gamelogic.lua#L1092-L1100) [构造关卡](../../../../raw/current/scripts/worldgen_main.lua#L379-L387) [地点默认](../../../../raw/current/scripts/map/locations.lua#L2-L33) [取实际 ID](../../../../raw/current/scripts/map/level.lua#L89-L94) [查询与复制](../../../../raw/current/scripts/map/tasksets.lua#L9-L17) [深复制](../../../../raw/current/scripts/util.lua#L906-L922)
3. **应用回调后再选任务。** `Level:ChooseTasks` 先收集并执行按 ID 回调，再收集并执行 Any。同一类内依 `ModManager.enabledmods` 顺序及各模组的登记顺序执行。任务集查无数据时，回调阶段的参数已是 `nil`，缺失数据的断言在这两轮回调之后。任一回调抛错会中止实际生成，可能先于缺失数据断言结束本轮；参见[[reference/api/worldgen/add-task#关键流程|生成回调的错误处理]]。有效表的字段随后赋给关卡，再执行[[reference/api/worldgen/add-level#关键流程|关卡回调]]、处理主任务和可选任务。[收集顺序](../../../../raw/current/scripts/mods.lua#L818-L838) [执行、缺失断言与应用](../../../../raw/current/scripts/map/level.lua#L89-L121) [任务入列](../../../../raw/current/scripts/map/level.lua#L123-L149)

## 典型接入

### 增加一套可选择的地表任务集

在测试模组根目录放入 `modworldgenmain.lua`，用[[cookbook/mod-starter#最小-demo|模组起步文件]]准备 `modinfo.lua`。示例用游戏内部 `map/tasksets` 模块的 `GetGenTasks("default")` 取原版地表任务集副本，保留其主任务、原版资源与布局限制。只改显示名，并在按名回调阶段把可选任务数改为 `6`。在空存档的建房设置中启用示例模组，确认地表的选项列表在登记之后构建，再从世界生成的“生物群落”选 `Task-set demo` 加模组名对应的选项。[模组环境](../../../../raw/current/scripts/mods.lua#L263-L291) [模块导出](../../../../raw/current/scripts/map/tasksets.lua#L86-L90) [地表定义](../../../../raw/current/scripts/map/tasksets/forest.lua#L2-L78) [前端部分加载](../../../../raw/current/scripts/mods.lua#L374-L406) [前端候选](../../../../raw/current/scripts/map/tasksets.lua#L19-L41)

若先构建列表、后启用模组，而且新存档的「游戏模式」有另一项可选的普通模式，先实际切到另一项，再切回用于测试的模式。这两次选择会经 `OnChangeGameMode` 重建世界选项。回到地表重新确认预设并选择示例任务集。未额外注册模式的发行版原版列表只有生存模式，此时仍需满足列表在登记后构建的前置条件。[空存档允许编辑](../../../../raw/current/scripts/widgets/redux/serversettingstab.lua#L428-L447) [模式选择事件](../../../../raw/current/scripts/widgets/redux/serversettingstab.lua#L143-L146) [建房模式切换](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L636-L642) [重建世界选项](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingstab.lua#L469-L488) [原版生存与旧模式](../../../../raw/current/scripts/gamemodes.lua#L13-L61) [另一内部模式](../../../../raw/current/scripts/gamemodes.lua#L100-L105) [候选过滤](../../../../raw/current/scripts/gamemodes.lua#L213-L231)

```lua
local tasksets = require("map/tasksets")
local taskset_id = modname .. "_ForestTaskSet"
local display_name = "Task-set demo: " .. modname
local taskset = tasksets.GetGenTasks("default")

taskset.name = display_name
AddTaskSet(taskset_id, taskset)

AddTaskSetPreInit(taskset_id, function(current)
    current.numoptionaltasks = 6
    print("[Task-set demo] Named: " .. tostring(current.numoptionaltasks))
end)

AddTaskSetPreInitAny(function(current)
    if current and current.name == display_name then
        print("[Task-set demo] Any: " .. tostring(current.numoptionaltasks))
    end
end)
```

单模组测试时，选中示例候选后创建世界，预期生成日志依次出现 `[Task-set demo] Named: 6` 和 `[Task-set demo] Any: 6`。随后从原版地表十项单名可选任务中抽六项，具体名称取决于打乱结果。生成参数与 `ChooseTasks` 中的两条回调日志均在地图尝试循环之前。同一次生成中，地图提交失败引发的重试会沿用已选任务，任务集回调日志只出现一轮。房间内容回调及起点日志在再次走到相应步骤时可重复。[默认可选任务](../../../../raw/current/scripts/map/tasksets/forest.lua#L24-L36) [打印生成参数](../../../../raw/current/scripts/worldgen_main.lua#L379-L387) [执行与入列](../../../../raw/current/scripts/map/level.lua#L89-L149) [任务选择与地图尝试](../../../../raw/current/scripts/worldgen_main.lua#L402-L435) [房间回调](../../../../raw/current/scripts/map/storygen.lua#L1269-L1280) [起点日志](../../../../raw/current/scripts/map/storygen.lua#L942-L947)

候选缺失时先检查前端列表是否在登记后重建。已选中候选却缺少回调日志时，先查 `error calling` 及堆栈，再核对生成参数中的 `overrides.task_set` 和模组是否在本轮加载。撤销时先换回原版选项，再移除示例并用新测试世界复查。

## 常见陷阱与限制

- **把按名回调的返回表当成替换结果**　应改回调参数上的字段。`Level` 在两轮回调后直接读取原先取出的表。若 `task_set` 指向已移除模组中的定义，改选仍存在的 ID 或恢复提供该定义的模组，避免生成用缺失 ID 断言中止。[参数与断言](../../../../raw/current/scripts/map/level.lua#L89-L110)

## 验证记录

- 源码审阅（2026-12-03，Steam buildid 26797476）覆盖登记、前端候选与选项传值、生成阶段按名与 Any 回调、可选任务消费及示例日志。
- 未覆盖种子差异、最终地图落点与引擎提交结果。
- 未运行游戏。标签显示和日志均为 Lua 与译名文件所支持的预期。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/api/worldgen/index|世界生成 API]]。
