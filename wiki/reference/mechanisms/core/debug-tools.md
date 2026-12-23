---
title: 调试菜单、控制台日志与对象检视
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 排查调试菜单为何打不开、命令在哪一端执行、日志为何看不到，以及怎样从堆栈、实体和递归表定位问题。
aliases: [DebugMenuScreen, debugmenu, DEBUG_MENU_ENABLED, CHEATS_ENABLED, CONSOLE_ENABLED, debugprint, stacktrace, debughelpers, inspect, c_dump, dtable, StackTrace]
tags: [mechanism, ui, global, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - debugmenu.lua
  - screens/DebugMenuScreen.lua
  - debugprint.lua
  - stacktrace.lua
  - debughelpers.lua
  - inspect.lua
  - main.lua
  - worldgen_main.lua
  - mainfunctions.lua
  - gamelogic.lua
  - constants.lua
  - input.lua
  - frontend.lua
  - screens/playerstatusscreen.lua
  - screens/consolescreen.lua
  - widgets/screen.lua
  - widgets/widget.lua
  - consolecommands.lua
  - components/health.lua
  - debugtools.lua
  - debugkeys.lua
  - strict.lua
  - util.lua
  - mods.lua
reliability: verified
validation: source-reviewed
status: active
---

# 调试菜单、控制台日志与对象检视

## 快速判断

- **职责与适用**　前端把文本调试菜单、输入命令的控制台、显示日志的浮层分开处理。排查打不开的问题，先看对应控制码和松开事件能否走到该分支。[前端分流](../../../../raw/current/scripts/frontend.lua#L458-L474)
- **优先使用**　已选中实体时，`c_dump()` 追实体字段和组件。观察含循环引用的普通表可取 `table.inspect` 的返回字符串。只需调用位置时，`debugstack` 可避开详细堆栈对局部变量的展开。[实体](../../../../raw/current/scripts/consolecommands.lua#L978-L983) · [格式化入口](../../../../raw/current/scripts/debugtools.lua#L1) · [简要堆栈](../../../../raw/current/scripts/debugtools.lua#L40-L68)
- **重要副作用**　详细堆栈的 `getdebugstack` 会用空表替换 `_G` 的元表，包括原来安装的严格读写检查。该函数返回前没有恢复它。[严格检查](../../../../raw/current/scripts/strict.lua#L1-L25) · [替换与返回](../../../../raw/current/scripts/stacktrace.lua#L79-L106)
- **修改边界**　程序入口加载 `stacktrace`、`debughelpers`、`consolecommands` 后，才按 `CHEATS_ENABLED` 决定是否加载 `debugcommands` 和 `debugkeys`。控制台函数已定义、界面可以打开、远程请求获准执行是三个独立判断。[模块顺序](../../../../raw/current/scripts/main.lua#L535-L545) · [发送分支](../../../../raw/current/scripts/screens/consolescreen.lua#L169-L173)

## 关键接口

### 哪个开关控制哪个入口

主程序的 `IsConsole()` 检查平台字符串 `PS4`、`XBONE`、`SWITCH`。这里的 Console 指游戏平台，不能据此判断能否输入 Lua。[平台判定](../../../../raw/current/scripts/main.lua#L9-L14)

| 入口 | 判断条件和可达范围 |
|---|---|
| 文本调试菜单 | `DEBUG_MENU_ENABLED` 在 `BRANCH == "dev"` 或「`IsConsole()` 且配置非 `PRODUCTION`」时为真。`CONTROL_OPEN_DEBUG_MENU` 在上述主机平台取 70，其余取 -1。控制码 70 也分配给了 `CONTROL_MENU_MISC_3`。即使开发分支开关为真，也不能据此给出 PC 上可用的物理快捷键。[条件](../../../../raw/current/scripts/main.lua#L69) · [控制码](../../../../raw/current/scripts/constants.lua#L186-L196) · [推屏](../../../../raw/current/scripts/frontend.lua#L463-L466) |
| 命令控制台与日志层 | 控制码 42 配合 `CONSOLE_ENABLED` 开控制台，43 配合 `SHOWLOG_ENABLED` 切换日志层。后者在主程序设为 true。检索本版 scripts 全部 Lua 的 `CONSOLE_ENABLED` 只命中前端读取，默认值与来源留待宿主核实。[控制码](../../../../raw/current/scripts/constants.lua#L163-L164) · [日志开关](../../../../raw/current/scripts/main.lua#L74) · [前端处理](../../../../raw/current/scripts/frontend.lua#L458-L474) |
| 原始调试热键 | `CHEATS_ENABLED` 取决于配置是否非 `PRODUCTION`。前端原始键处理还要有活动屏、控件未禁用、未转交强制文本输入且活动屏未消费，才走开启后的 `DoDebugKey`。[开关](../../../../raw/current/scripts/main.lua#L63) · [键盘处理](../../../../raw/current/scripts/frontend.lua#L1199-L1209) |
| 开发用 DBUI | `CAN_USE_DBUI` 要求 `CHEATS_ENABLED` 且平台为 `WIN32_STEAM` 或 `LINUX_STEAM`。`self.debugMenu` 来自 `dbui_no_package/debugmenu`，经 `OnRenderImGui` 调用。扫描本快照 Lua 路径未见该目录下的模块，无法从文本菜单推定 DBUI 行为。[开关](../../../../raw/current/scripts/main.lua#L63-L64) · [加载](../../../../raw/current/scripts/frontend.lua#L39) · [创建](../../../../raw/current/scripts/frontend.lua#L242-L247) · [渲染](../../../../raw/current/scripts/frontend.lua#L1586-L1588) [调用](../../../../raw/current/scripts/frontend.lua#L1626) |

**专服边界**　`Start` 构造 `FrontEnd` 的语句没有专服排除条件，主程序的日志接收器也没有这一层限制。但输入对象初始及重设鼠标时都要求非专服，常规 Redux 主屏的加载也排除了专服。仅从模块或前端对象存在，无法推出专服有本地交互画面。[启动](../../../../raw/current/scripts/mainfunctions.lua#L1440-L1448) · [输出](../../../../raw/current/scripts/main.lua#L179-L181) · [鼠标初始化](../../../../raw/current/scripts/input.lua#L22) [重设](../../../../raw/current/scripts/input.lua#L70) · [主屏](../../../../raw/current/scripts/gamelogic.lua#L39-L43)

### 输出去了哪里

| 入口 | 消费者与结果 |
|---|---|
| `print(...)` | `debugprint` 重定义全局函数，将各参数转成文本并在各项后追加制表符，再把一个字符串依登记顺序传给各 logger。`PRINT_SOURCE` 初始为 false，开启且取到来源时会在前面加文件和行号。`nolineprint(...)` 直接把原参数转给各 logger。[登记](../../../../raw/current/scripts/debugprint.lua#L1-L6) · [参数与分发](../../../../raw/current/scripts/debugprint.lua#L36-L71) |
| `AddPrintLogger(fn)` | 主程序接到 `TheSim:LuaPrint`，世界生成接到 `WorldSim:LuaPrint`。两个环境都加载了 `debugtools` 和 `stacktrace`，加载顺序不同。[主程序输出](../../../../raw/current/scripts/main.lua#L178-L181) [工具](../../../../raw/current/scripts/main.lua#L214) [堆栈](../../../../raw/current/scripts/main.lua#L535) · [世界生成](../../../../raw/current/scripts/worldgen_main.lua#L104-L114) |
| `GetConsoleOutputList()` | 返回内部表本身。仅 `IsNotConsole()` 时登记的 `consolelog` 会重新打包，按 CR 或 LF 拆出非空片段，从头删至最多 20 项。日志层显示时，前端更新会把这些项用换行拼接。世界生成自己的 `IsConsole` 只列 PS4、XBONE。[缓存](../../../../raw/current/scripts/debugprint.lua#L78-L101) · [切分](../../../../raw/current/scripts/util.lua#L73-L77) · [刷新条件](../../../../raw/current/scripts/frontend.lua#L758-L759) [显示](../../../../raw/current/scripts/frontend.lua#L700-L703) · [生成环境](../../../../raw/current/scripts/worldgen_main.lua#L63-L68) |
| `dtable(tab, depth)` | 表参数默认展开深度 1，再把字符串交给 `dprint`。后者要求 `CHEATS_ENABLED` 和 `CHEATS_ENABLE_DPRINT` 都为真，若配置用户名还要匹配。通过后经局部 `oldprint` 直达 `TheSim:LuaPrint`，绕开上述 logger 列表。[调用](../../../../raw/current/scripts/debugtools.lua#L384-L389) · [输出条件](../../../../raw/current/scripts/debugtools.lua#L243-L270) · [输出终点](../../../../raw/current/scripts/debugtools.lua#L209-L220) |

## 关键流程

### 前端怎样打开和关闭文本调试菜单

1. `Input:OnControl` 先把这类控制交给前端。`GetFadeLevel()` 大于零、处于无延迟计时的淡出阶段或有全局错误控件时，本次前端处理提前退出。前面的顶屏处理分支若返回真，也不会再开菜单。例如可见的玩家状态屏会消费菜单控制。[输入](../../../../raw/current/scripts/input.lua#L163-L168) · [禁用条件](../../../../raw/current/scripts/frontend.lua#L398-L401) · [处理优先级](../../../../raw/current/scripts/frontend.lua#L432-L465) · [状态屏](../../../../raw/current/scripts/screens/playerstatusscreen.lua#L98-L105)
2. 前端加载的是 `screens/DebugMenuScreen`。该类继承 `Screen`，从根目录 `debugmenu` 取得菜单类型，构造时挂遮罩和文本并隐藏日志。推屏时旧顶屏失活，新屏加入 `screenroot` 和屏幕栈，非鼠标跟踪状态下设置默认焦点，再激活新屏并刷新。[加载](../../../../raw/current/scripts/frontend.lua#L9-L10) · [菜单类](../../../../raw/current/scripts/screens/DebugMenuScreen.lua#L11-L37) [返回值](../../../../raw/current/scripts/screens/DebugMenuScreen.lua#L245) · [菜单类型](../../../../raw/current/scripts/debugmenu.lua#L266-L271) · [推屏](../../../../raw/current/scripts/frontend.lua#L982-L1002)
3. 激活时请求 `SetPause(true, "console")` 并重建 `TextMenu`。`InGamePlay()` 读的是 `inGamePlay`。游戏中才加入传送、时间、天气、玩家状态、生成和配方材料等入口。两个分支都有日志开关，之后都追加性能采集和语言选项。最后将菜单转成文本。[激活](../../../../raw/current/scripts/screens/DebugMenuScreen.lua#L62-L67) · [状态读取](../../../../raw/current/scripts/mainfunctions.lua#L1732-L1733) [初始化游戏](../../../../raw/current/scripts/gamelogic.lua#L1011) · [主选项](../../../../raw/current/scripts/screens/DebugMenuScreen.lua#L172-L198)
4. 基类未消费时，按下方向键对应的控制会移动光标或调整值，松开确认才执行动作或进入子菜单。子菜单会附加 Back。取消时逐层弹出并恢复光标，根层无法再弹才关屏。再次松开菜单控制可直接关闭。处理后通常重新设置菜单文本。[屏幕分发](../../../../raw/current/scripts/screens/DebugMenuScreen.lua#L202-L236) · [动作与子菜单](../../../../raw/current/scripts/debugmenu.lua#L36-L54) · [光标与压栈](../../../../raw/current/scripts/debugmenu.lua#L152-L161) · [取消](../../../../raw/current/scripts/debugmenu.lua#L16-L17) [分发](../../../../raw/current/scripts/debugmenu.lua#L178-L188) [恢复光标](../../../../raw/current/scripts/debugmenu.lua#L222-L233)
5. `Close` 调用 `SetPause(false)`、将时间倍率设为模块中的 1，再弹出顶屏。弹屏会失活、销毁并移除该屏，基类销毁调用 `Kill` 清理子控件和自身实例。若露出另一屏，会聚焦并重新激活。这里的 `SetPause` 管理本地标志、暂停混音及可选检查，不能据此认定整个联机世界暂停。[倍率初值](../../../../raw/current/scripts/screens/DebugMenuScreen.lua#L13) · [关闭](../../../../raw/current/scripts/screens/DebugMenuScreen.lua#L239-L242) · [弹屏](../../../../raw/current/scripts/frontend.lua#L1122-L1135) · [销毁](../../../../raw/current/scripts/widgets/screen.lua#L20-L21) · [清理](../../../../raw/current/scripts/widgets/widget.lua#L325-L333) · [暂停函数](../../../../raw/current/scripts/mainfunctions.lua#L967-L978)

### 控制台提交和菜单操作如何分流

- **键入命令**　控制台激活时显示日志、聚焦编辑框并按 `InGamePlay()` 设置初始远程状态。提交回调通常安排零延时任务，开发分支若历史面板可见会先收起面板并返回。屏幕失活会取消未执行任务。[激活与失活](../../../../raw/current/scripts/screens/consolescreen.lua#L26-L42) · [初始状态](../../../../raw/current/scripts/screens/consolescreen.lua#L60-L85) · [提交绑定](../../../../raw/current/scripts/screens/consolescreen.lua#L257) [调度](../../../../raw/current/scripts/screens/consolescreen.lua#L184-L208)
- **执行端**　`Run` 要求远程选项开启、`GetIsClient()` 为真，且满足服务器管理员或 `IsConsole()`，才向 `SendRemoteExecute` 传命令及投影坐标。其余走本地 `ExecuteConsoleCommand`。该函数在提供 GUID 时暂换 `ThePlayer`，按坐标设置输入覆盖，用 `pcall` 调用编译结果，失败时走 `nolineprint`。正常收尾恢复暂换的玩家并清空坐标覆盖，不自动打印成功返回值。[发送判断](../../../../raw/current/scripts/screens/consolescreen.lua#L160-L173) · [本地执行](../../../../raw/current/scripts/mainfunctions.lua#L2185-L2201)
- **菜单命令**　部分选项直接调用 `ConsoleRemote` 格式化字符串，再交 `c_remote` 投影并发送，不经过上面的控制台 `Run` 分支。日志开关直接改本地显示。两条发送路径均只能证明 Lua 发起请求，不能代替引擎授权或执行结果。[包装](../../../../raw/current/scripts/screens/DebugMenuScreen.lua#L53-L55) · [两类选项](../../../../raw/current/scripts/screens/DebugMenuScreen.lua#L172-L175) · [远程发送](../../../../raw/current/scripts/consolecommands.lua#L201-L203)

## 典型接入

### 查实体、闭包或共享表

- `c_dump()` 优先取调试实体，缺失才查鼠标处。有覆盖坐标时改用半径 1 内找到的首个可见实体。两者都没有时仍会调用 `DumpEntity`，后者直接读取 `ent.entity`，因此要先保证有目标。[选择](../../../../raw/current/scripts/consolecommands.lua#L978-L983) · [调试实体](../../../../raw/current/scripts/mainfunctions.lua#L672-L673) · [坐标分支](../../../../raw/current/scripts/consolecommands.lua#L10-L18) · [鼠标条件](../../../../raw/current/scripts/input.lua#L267-L273)
- `DumpEntity` 打印原生调试串，遍历实体字段，再对 `ent.components` 逐项调用 `DumpComponent`。函数字段显示定义文件与行号，带可调用 `IsValid` 的表会求值并显示有效性。单独的 `DumpUpvalues(func)` 按序读取闭包上值，直到取不到名字。[实体](../../../../raw/current/scripts/debughelpers.lua#L20-L39) · [组件](../../../../raw/current/scripts/debughelpers.lua#L5-L14) · [闭包](../../../../raw/current/scripts/debughelpers.lua#L44-L51)
- `table.inspect(t, depth)` 返回文本，先遍历表键、值和元表统计重复引用，再输出编号或深度占位符。即便只显示一层，预遍历也没有相同的深度上限。大对象宜先选取需要的字段。[预遍历](../../../../raw/current/scripts/inspect.lua#L100-L115) · [重复引用和深度](../../../../raw/current/scripts/inspect.lua#L148-L155) · [返回文本](../../../../raw/current/scripts/inspect.lua#L234-L242)

### 查模组加载错误为何带局部变量

`FrontendLoadMod` 部分加载模组时，`modservercreationmain.lua` 和 `modworldgenmain.lua` 两个入口以 `safe=true` 调用 `InitializeModMain`。通过兼容性检查且成功取得脚本函数后，这一路用 `RunInEnvironmentSafe`，执行报错时打印消息、详细堆栈和简要堆栈。常规加载处未传此标志，`RunInEnvironment` 用的是 `debug.traceback`。[前端加载](../../../../raw/current/scripts/mods.lua#L374-L378) · [前端入口](../../../../raw/current/scripts/mods.lua#L405-L406) · [常规入口](../../../../raw/current/scripts/mods.lua#L540-L544) · [加载分支](../../../../raw/current/scripts/mods.lua#L550-L570) · [两种错误处理](../../../../raw/current/scripts/util.lua#L788-L795)

`StackTraceToLog` 打印 `StackTrace()` 的结果。全局 `_TRACEBACK` 也指向 `StackTrace`。它先准备含 `debugstack()` 的备用文本，再保护调用 `DoStackTrace`。详细路径收集帧信息和局部变量，跳过名称以左括号开头的项，遇到表型 `self` 会遍历字段。`SaveToString` 保护字符串转换，超长值保留前 1024 字节并追加截断标记。[入口与回退](../../../../raw/current/scripts/stacktrace.lua#L109-L134) · [局部变量](../../../../raw/current/scripts/stacktrace.lua#L31-L68) · [转换](../../../../raw/current/scripts/stacktrace.lua#L13-L19)

## 常见陷阱与限制

- **选项显示值不保证和服务器一致。** `CheckBox` 向左、向右分别传 false、true。God Mode 项把值记到本地变量，却发送无参数的 `c_godmode()`。若在主模拟执行、选到非幽灵非尸体且有生命组件的玩家，命令按当前无敌状态取反，组件还会发出 `invincibletoggle`。重复按同一方向也可能改变实际结果。[左右操作](../../../../raw/current/scripts/debugmenu.lua#L104-L109) · [本地记录与命令](../../../../raw/current/scripts/screens/DebugMenuScreen.lua#L173) · [选玩家](../../../../raw/current/scripts/consolecommands.lua#L2-L3) [目标解析](../../../../raw/current/scripts/consolecommands.lua#L24-L28) · [执行分支](../../../../raw/current/scripts/consolecommands.lua#L793-L814) · [组件写入](../../../../raw/current/scripts/components/health.lua#L146-L148)
- **深栈不一定显示尾部。** 详细路径默认 top 为 12、bottom 为 10。两者之和足够时显示所计帧，否则只循环前 12 帧。简要的 `debugstack` 另有省略号和尾部循环。[详细路径](../../../../raw/current/scripts/stacktrace.lua#L83-L106) · [简要路径](../../../../raw/current/scripts/debugtools.lua#L52-L68)
- **调试输出可能静默。** 本版 `debugkeys` 的一处启用逻辑还要求用户名等于占位字符串，Steam Deck 在此前已返回。全量检索 scripts 下 Lua 的 `dtable`、`DumpUpvalues` 只命中定义，不能假定它们会随普通日志自动运行。[提前退出](../../../../raw/current/scripts/debugkeys.lua#L127-L128) · [启用条件](../../../../raw/current/scripts/debugkeys.lua#L141-L152)

## 验证记录

- 源码审阅　2026-12-12，Steam build 26797476。核对前端输入与清理、命令路由、打印接收器、实体和表检视、模组错误与堆栈路径。
- 未覆盖　平台物理绑定、DBUI 缺失模块、引擎远程授权和动态注入调用，未逐项验证所有菜单动作。
- 游戏运行　未运行，未发送远程命令。

性能采集与计数见 [[reference/mechanisms/core/profiling|Lua 性能剖析、实体计数与世界快照]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/core/index|核心系统与工具]]。
