---
title: Lua 性能剖析、实体计数与世界快照
created: 2026-12-12
updated: "2026-12-20"
type: mechanism
summary: 区分引擎采样与 Lua 函数统计，核对世界生成报告为何未写入、实体统计口径和性能元数据何时能带上存档。
aliases: [profiler, perfutil, newProfiler, PROFILE_world_gen, Grab Profile, ToggleFrameProfiler, CountEntities, GetProfilerMetaData, ExpandWorldFromProfile]
tags: [mechanism, engine, data, worldgen, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - util/pool.lua
  - profiler.lua
  - perfutil.lua
  - main.lua
  - worldgen_main.lua
  - mainfunctions.lua
  - gamelogic.lua
  - screens/DebugMenuScreen.lua
  - frontend.lua
  - input.lua
  - debugkeys.lua
  - update.lua
  - consolecommands.lua
  - mods.lua
  - shardindex.lua
  - entityscript.lua
  - debugtools.lua
reliability: verified
validation: source-reviewed
status: active
---

# Lua 性能剖析、实体计数与世界快照

## 快速判断

- **职责与适用**　查函数耗时看 `newProfiler` 安装的 Lua 钩子，查某次采集附带的环境字段看 `GetProfilerMetaData`。后者只组装表，不启动计时。[钩子](../../../../raw/current/scripts/profiler.lua#L143-L155) · [字段汇总](../../../../raw/current/scripts/perfutil.lua#L104-L110)
- **优先使用**　只想知道某个 Prefab 有多少实例时，控制台函数 `c_countprefabs(prefab, noprint)` 遍历执行端的 `Ents`，先跳过 `dbg_IsInPool` 识别的对象，再按 `prefab` 比较并返回匹配数。第二参数为真时省去打印。[按名称计数](../../../../raw/current/scripts/consolecommands.lua#L905-L916) [调试检查](../../../../raw/current/scripts/util/pool.lua#L68-L78)
- **重要副作用**　`start` 会重建统计表并设置调试钩子，`stop` 只接受当前运行实例，清除钩子和运行标记。两者没有保存、恢复原钩子的逻辑。[启动](../../../../raw/current/scripts/profiler.lua#L143-L155) · [停止](../../../../raw/current/scripts/profiler.lua#L168-L174)
- **修改边界**　主程序与世界生成都加载 `profiler`，这两处加载均未套 `CHEATS_ENABLED`。常规世界生成直接调用局部生成函数，不能据此预期自动写出性能报告。[主程序](../../../../raw/current/scripts/main.lua#L226) · [生成环境](../../../../raw/current/scripts/worldgen_main.lua#L129) · [实际返回](../../../../raw/current/scripts/worldgen_main.lua#L521-L532)

## 关键接口

### 同一份报告里，采样数和调用次数怎样读

`newProfiler(variant, sampledelay)` 默认选 `"time"`，间隔默认 100000。模式不在 `"time"`、`"call"` 之内，或已有实例运行时，构造函数打印提示并直接返回。运行前可以创建多个实例，启动时还会再查共享的 `_profiler.running`。模块把 `walltime` 绑定到局部表的 `os.clock`，读数取自该绑定。[时钟](../../../../raw/current/scripts/profiler.lua#L2-L3) · [构造](../../../../raw/current/scripts/profiler.lua#L116-L135) · [运行锁](../../../../raw/current/scripts/profiler.lua#L143-L153)

| 模式 | 何时累计 | 如何解释 |
|---|---|---|
| `time` | `debug.sethook` 的掩码为空，间隔传给指令计数参数。每次触发，从栈层 3 逐层向外遍历，给未被过滤的各层加一次计数和同一段时差，遍历结束后重设起点。 | 间隔不以毫秒计。父子可以同时计入一次采样的时差，各层总耗时不能直接相加。对计入统计的当前帧，若有上一轮访问的直接子帧，就按该子帧的 `last_caller.name` 将子耗时归为具名或匿名。即使子帧被过滤，循环末尾仍会把它记入 `last_caller`。[设置](../../../../raw/current/scripts/profiler.lua#L151-L155) · [遍历与计时](../../../../raw/current/scripts/profiler.lua#L298-L330) · [子帧归类与更新](../../../../raw/current/scripts/profiler.lua#L312-L327) |
| `call` | 以 `"cr"` 装钩子，未传采样间隔。调用时压入起始时刻，返回分支有栈记录才结算，先更新父记录，再给允许统计的函数累加次数和时间，最后出栈。 | 计数对应结算的调用。即使子函数本身被过滤，父记录也可能已经累计其耗时。[压栈](../../../../raw/current/scripts/profiler.lua#L236-L251) · [父子统计](../../../../raw/current/scripts/profiler.lua#L255-L289) |

`prevent(func, level)` 写入过滤表，省略等级取 1。构造时浅拷贝 `_profiler`，所以实例默认共用这张表。调用模式下父记录为 2 会把过滤传给后代，采样模式逐层判断表项是否为 nil，不能照搬调用模式的整支排除规则。[浅拷贝](../../../../raw/current/scripts/profiler.lua#L129-L135) · [设置与预置项](../../../../raw/current/scripts/profiler.lua#L602-L618) · [调用模式](../../../../raw/current/scripts/profiler.lua#L219-L229) · [采样模式](../../../../raw/current/scripts/profiler.lua#L305-L311)

`report(sort_by_total_time)` 返回字符串。默认按自身时间降序，参数为真值则按总时间降序。自身时间为总时间减去具名、匿名子调用时间，末尾合计也累加自身时间。文本把计时差乘 1000 后标为 ms，均值按本模式的计数作分母。[排序](../../../../raw/current/scripts/profiler.lua#L389-L405) · [计算与显示](../../../../raw/current/scripts/profiler.lua#L420-L440) · [返回](../../../../raw/current/scripts/profiler.lua#L464-L469)

### 性能元数据能说明哪一端的情况

`Start` 在建立前端后加载 `gamelogic`，后者先引入 `perfutil`，稍后才构造 `ShardGameIndex`。`GetProfilerMetaData()` 新建结果表，依次调用下列四个函数后立即返回。[启动顺序](../../../../raw/current/scripts/mainfunctions.lua#L1440-L1448) · [加载工具](../../../../raw/current/scripts/gamelogic.lua#L10) · [建立索引](../../../../raw/current/scripts/gamelogic.lua#L1260-L1262) · [组装顺序](../../../../raw/current/scripts/perfutil.lua#L104-L110)

| 写入者 | 条件与字段 |
|---|---|
| `GetProfilerServerStats` | `GetIsServer()` 为真再看 `IsDedicated()`，分别写 `ClientMode` 为 `Dedicated Server` 或 `Server`，非服务器写 `Client`。[端别](../../../../raw/current/scripts/perfutil.lua#L78-L86) |
| `GetProfilerSave` | 有世界、`TheWorld.ismastersim` 为真、索引有会话 ID 才查文件。非专服且未使用旧会话路径时，按槽位和字面分片名 `Master` 查读。专服或旧路径走 `GetWorldSessionFile`。文件非 nil 且读取回调报告成功才赋 `levelstring`。[两路读取](../../../../raw/current/scripts/perfutil.lua#L35-L54) · [槽位](../../../../raw/current/scripts/shardindex.lua#L250-L251) · [服务器数据与会话](../../../../raw/current/scripts/shardindex.lua#L580-L589) |
| `GetProfilerPlayers` | 取得客户端表才写 `numplayers` 和 `pings`。前者用表长，后者依次取 ping，以空格连接。缺 ping 时填 `host`，这里未验证该条目的主机身份。[客户端表](../../../../raw/current/scripts/perfutil.lua#L60-L73) |
| `GetProfilerModInfo` | 有世界才把服务器模组名拼成 `数量:[名称][名称]`。主模拟仅在 `IsNotConsole()` 为真时查询，保留已启用或强制启用的模组，排除标记为 `client_only_mod` 的项。PS4、XBONE、SWITCH 上的主模拟直接取得空列表，写入 `0:`。非主模拟使用缓存，缓存为 nil 时从网络取列表并缓存。[拼接](../../../../raw/current/scripts/perfutil.lua#L90-L100) · [平台判定](../../../../raw/current/scripts/main.lua#L9-L14) · [主模拟筛选](../../../../raw/current/scripts/mods.lua#L197-L214) · [端别与缓存](../../../../raw/current/scripts/mods.lua#L217-L224) |

读表时要分别看网络身份、主模拟标志和文件路径。代码没有用 `ismastershard` 判存档资格，也没有等待回调的步骤。缺 `levelstring` 时先查这几项和读取时序，不能仅凭缺字段判断存档损坏。

## 关键流程

### 先确定触发的是哪条采集路径

1. **菜单**　调试屏成功激活后，`Grab Profile` 在游戏内外分支汇合后加入，执行 `TheSim:Profile()` 后关屏。[菜单接线](../../../../raw/current/scripts/screens/DebugMenuScreen.lua#L172-L192)
2. **热键**　`CHEATS_ENABLED` 为真才从主程序加载 `debugkeys`。Steam Deck 在相关绑定前返回。原始按键经输入处理器转给前端，控件未禁用、有活动屏、没有被强制文本输入分支截走且该屏未消费时，前端才在开关开启下调用 `DoDebugKey`。[加载条件](../../../../raw/current/scripts/main.lua#L541-L543) · [提前返回](../../../../raw/current/scripts/debugkeys.lua#L127-L128) · [按键分发](../../../../raw/current/scripts/input.lua#L186-L191) · [前端监听](../../../../raw/current/scripts/frontend.lua#L221) · [按键门禁](../../../../raw/current/scripts/frontend.lua#L1199-L1209)
3. **同键顺序**　处理器按登记顺序遍历，首个真值中断。先登记的全局 `KEY_KP_DIVIDE` 处理器在按下时检查 Alt，按住才调 `TheSim:ToggleFrameProfiler()`，否则切换调试纹理。正常走完两支都返回真，后登记的同键游戏处理器收不到这次按下。[注册与短路](../../../../raw/current/scripts/debugkeys.lua#L86-L106) · [全局处理](../../../../raw/current/scripts/debugkeys.lua#L1242-L1252) · [后登记项](../../../../raw/current/scripts/debugkeys.lua#L1340-L1344)
4. **更新段标记**　例如更新前端时，`TheSim:ProfilerPush("fe")` 和 `ProfilerPop()` 包围错误界面或普通前端更新。这一段没有创建 Lua 分析器。[更新分支](../../../../raw/current/scripts/update.lua#L87-L97)

全量检索本版 `scripts/**/*.lua` 的 `newProfiler`、`_profiler`、`PROFILE_world_gen`、`GetProfiler*`、`ExpandWorldFromProfile`、`CountEntities`。模块外显式创建 Lua 分析器的命中在下述世界生成包装。未见该包装、元数据总入口、展开工具或无接收者的全局实体计数函数有其他 Lua 显式调用。`TheSim:CountEntities` 属于另一个接收者。不能从这些命中推定引擎内部如何调用 Lua。

## 典型接入

### 控制台计数与状态统计为何对不上

`c_countallprefabs()` 先排除 `dbg_IsInPool` 识别的对象，它们既不计入 `total` 也不进 `unknown`。其余条目按 `prefab` 的真值分别计数，按名称排序输出。`c_counttagged` 也先做同样的池检查。全局 `CountEntities()` 则先计入每个 `Ents` 条目，再独立检查无效、未休眠和无 Prefab，按各 Prefab 的数量降序打印。无效条目也继续参与后续检查，这三类数不能当互斥分组相加。对比时应固定执行端和采集时刻。[控制台统计](../../../../raw/current/scripts/consolecommands.lua#L931-L948) · [输出](../../../../raw/current/scripts/consolecommands.lua#L950-L968) · [状态统计](../../../../raw/current/scripts/perfutil.lua#L1-L31) · [有效性](../../../../raw/current/scripts/entityscript.lua#L1807-L1808) · [休眠判定](../../../../raw/current/scripts/entityscript.lua#L1498-L1499) [按标签](../../../../raw/current/scripts/consolecommands.lua#L918-L929)

`util/pool.lua` 加载时要求 `BRANCH == "dev"` 且全局已有 `TheSim` 才启动这一检查。调试分支能识别已换元表的对象和正在等待切换的实体。其他环境的检查函数没有返回值，仅靠它过滤不了仍登记在 `Ents` 的回池对象。`CountEntities` 不作这项检查，在调试环境直接调用已换元表实体的方法还有读取警告或报错的风险。[启用条件](../../../../raw/current/scripts/util/pool.lua#L1-L3) [元表与延后切换](../../../../raw/current/scripts/util/pool.lua#L24-L53) [判定与空函数](../../../../raw/current/scripts/util/pool.lua#L68-L78)

## 常见陷阱与限制

- **生成包装引用了同名全局函数。** `PROFILE_world_gen` 先启动采样，再引用 `LoadParametersAndGenerate`。后者的局部声明出现在包装之后，前面的引用按全局解析。检索全部 Lua 的该名称未见同名全局定义。若调用在此报错，顺序写在后面的 `stop` 也不会执行。文件末尾直接调用的才是该局部函数。[分析包装](../../../../raw/current/scripts/worldgen_main.lua#L212-L222) · [局部函数与正常入口](../../../../raw/current/scripts/worldgen_main.lua#L521-L532)
- **打开报告文件不代表写入。** 即使走到打开 `profile.txt` 的步骤，成功返回的文件句柄也仅充当 `report` 的真值排序参数。包装没有写出返回字符串。后续 `lua_report(tmp)` 把文本片段追加到表，包装随后转储的是分析器对象。生成子调用次数、时间的两段还都写成了 `children[i]`，按生成文本执行会覆盖此前同索引的子项列表。[调用与收尾](../../../../raw/current/scripts/worldgen_main.lua#L219-L229) · [参数](../../../../raw/current/scripts/profiler.lua#L370) · [返回文本](../../../../raw/current/scripts/profiler.lua#L469) · [子项输出](../../../../raw/current/scripts/profiler.lua#L506-L543) · [对象转储](../../../../raw/current/scripts/debugtools.lua#L135-L153)
- **展开工具依赖输入格式和回调时机。** `ExpandWorldFromProfile` 请求读取 `../profile.json`，随即从局部字符串查找固定元数据前缀及首个 `}},`。若未成功赋值就执行查找，会在 nil 上调用方法。截取解码后若 `args.levelstring` 为真值，会请求写入固定键 `profile_world`。这条路径没有通用格式校验或槽位恢复步骤。[读取与写入](../../../../raw/current/scripts/perfutil.lua#L113-L129)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。计数命令只跳过调试检查识别的池对象，区分 dev、发行与 CountEntities。再次检索性能入口并核对更新标记。仅静态核对，未实机测试。
- 源码审阅　2026-12-12，Steam build 26797476。核对 Lua 钩子与报告、生成入口、前端调用、实体统计和元数据分支。
- 未覆盖　引擎内部采集、时钟精度、原生回调时机、动态拼名和外部注入的调用。
- 游戏运行　未运行，未生成报告或读写实际世界存档。

菜单入口和控制台执行端见 [[reference/mechanisms/core/debug-tools|调试菜单、控制台日志与对象检视]]。

返回 [[index/reference/mechanisms/core/index|核心系统与工具]]。
