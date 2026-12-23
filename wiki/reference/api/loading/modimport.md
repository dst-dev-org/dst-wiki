---
title: modimport 拆分模组入口脚本
created: 2026-12-03
updated: "2026-12-20"
type: api
summary: 从模组根加载 Lua 文件，在调用入口的模组环境中执行，按运行时、世界生成和前端的加载边界选择导入位置。
aliases: [modimport, MODROOT, env, GLOBAL, modmain, modworldgenmain, modservercreationmain, 拆分 modmain, 导入文件路径, 导入子脚本读取局部变量, 前端部分加载]
tags: [modding, global, lifecycle, worldgen]
dst_build: "steam-buildid:27519578"
sources: [mods.lua, modutil.lua, util.lua, main.lua, worldgen_main.lua, mainfunctions.lua, gamelogic.lua, modindex.lua, widgets/redux/modstab.lua, strict.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# modimport 拆分模组入口脚本

## 快速判断

- 优先使用：把需要模组环境的顶层代码拆到子文件，再从所需阶段的入口调用 `modimport`。例如 `modimport("modmain/feature")` 加载模组根下的 `modmain/feature.lua`。[CreateEnvironment](../../../../raw/current/scripts/mods.lua#L289-L314)
- 重要副作用：导入同步执行，写入模组环境的字段在调用返回时即可读取。每次调用都会再次尝试加载并运行，导入文件的 `return` 值会被丢弃。[modimport](../../../../raw/current/scripts/mods.lua#L301-L315)
- 修改边界：调用点决定环境和可用 API。运行时初始化放在 `modmain.lua`，生成或前端共享文件只使用各自环境所具备的 API 和对象。完整模组入口见 [[cookbook/mod-starter#最小-demo|模组起步]]。[入口分支](../../../../raw/current/scripts/mods.lua#L539-L545)、[前端入口](../../../../raw/current/scripts/mods.lua#L384-L406)、[API 门禁](../../../../raw/current/scripts/modutil.lua#L430-L442)

## 关键接口

| 接口／名称 | 调用与作用范围 |
|---|---|
| `modimport(path)` | `path` 用模组根相对文件路径。末尾没有精确的 `.lua` 后缀时追加 `.lua`，再把路径拼到 `MODROOT` 后传给 `kleiloadlua`。成功时用 `setfenv` 绑定环境并直接执行，无参数传给文件顶层，也不返回文件结果。[路径与执行](../../../../raw/current/scripts/mods.lua#L301-L315) |
| `MODROOT` | 环境中的路径前缀，初始化为 `MODS_ROOT .. modname .. "/"`。`modimport` 调用时读取它。子目录里的导入文件继续按模组根写路径，例如 `modmain/feature.lua` 中也用 `modimport("modmain/helper")`。[初始化与消费](../../../../raw/current/scripts/mods.lua#L289-L306) |
| `env`、`GLOBAL` | `env` 起初指向当前模组环境自身，导入 chunk 绑定到这个自引用字段。调用文件的 `local` 只在其词法作用域内，跨文件共享数据可显式写到 `env` 中的自有表。`GLOBAL` 指向游戏 `_G`，`GLOBAL.X` 赋值成功时改变游戏全局表。需要读取游戏全局时，按 [[cookbook/mod-starter#全局名称与加载环境|全局名称与加载环境]] 选择显式读取或先建立读代理。[环境与绑定](../../../../raw/current/scripts/mods.lua#L258-L314) |

游戏启动和实际生成世界都加载 `strict`。开启严格检查时，普通 Lua 函数对 `_G` 中既不存在又未声明的键赋值，会抛出 `assign to undeclared variable`。遇到同样的缺键条件时，Lua 顶层 chunk 和 C 调用路径会登记该键，再写入值。[游戏启动](../../../../raw/current/scripts/main.lua#L178)、[世界生成启动](../../../../raw/current/scripts/worldgen_main.lua#L108)、[严格赋值检查](../../../../raw/current/scripts/strict.lua#L7-L19)

环境内的 `GetModConfigData` 已绑定当前模组名，可在导入文件里用于 [[reference/api/modinfo/configuration#读取配置值|读取配置值]]。`modinfo.lua` 用独立的元信息环境，未注入 `modimport`、`env` 或 `GLOBAL`。[配置包装器](../../../../raw/current/scripts/modutil.lua#L329-L332)、[元信息环境](../../../../raw/current/scripts/modindex.lua#L599-L617)

## 关键流程

以下按加载路径比较导入所用的环境。入口文件要先通过模式兼容检查，入口缺文件时加载器会跳过。[InitializeModMain](../../../../raw/current/scripts/mods.lua#L550-L571)

| 加载路径 | 入口顺序与导入边界 |
|---|---|
| 常规游戏加载 | `LoadMods()` 为模组建一份环境，先尝试执行 `modworldgenmain.lua`，后执行 `modmain.lua`，两者用同一张表。因此 `modmain.lua` 能读到本次 `modworldgenmain.lua` 留下的环境字段，后者执行时则不能依赖前者才设置的字段或代理。[启动调用](../../../../raw/current/scripts/main.lua#L389-L399)、[环境](../../../../raw/current/scripts/mods.lua#L476-L480)、[顺序](../../../../raw/current/scripts/mods.lua#L539-L545) |
| 实际生成世界 | 世界生成脚本取得模组数据后调用 `LoadMods(true)`。此轮执行 `modworldgenmain.lua`，跳过 `modmain.lua`。`modimport` 仍可用，`InsertPostInitFunctions` 会在安装 `AddAction` 等游戏 API 前提前返回。[生成入口](../../../../raw/current/scripts/worldgen_main.lua#L144-L148)、[加载条件](../../../../raw/current/scripts/mods.lua#L431-L436)、[顺序](../../../../raw/current/scripts/mods.lua#L539-L545)、[API 门禁](../../../../raw/current/scripts/modutil.lua#L430-L442) |
| 前端部分加载 | 例如在模组界面启用模组时，`FrontendLoadMod` 创建两份新环境，先尝试执行 `modservercreationmain.lua`，再用另一份执行 `modworldgenmain.lua`。为 `modservercreationmain.lua` 创建环境时，加载器将 `true` 作为 `CreateEnvironment` 的第三个参数。API 注入器收到这个 `isfrontend` 参数后注入 `ReloadFrontEndAssets`，脚本环境中没有相应的标志字段。两份环境各自有 `modimport`。直接写给一份 `env` 的字段留在该表中，另一份前端环境和常规加载新建的环境各有自己的表。这一条路径不执行 `modmain.lua`。[界面调用](../../../../raw/current/scripts/widgets/redux/modstab.lua#L975-L983)、[两份环境与入口](../../../../raw/current/scripts/mods.lua#L384-L406)、[参数传递](../../../../raw/current/scripts/mods.lua#L317)、[前端 API 注入](../../../../raw/current/scripts/modutil.lua#L178-L193)、[常规环境](../../../../raw/current/scripts/mods.lua#L476-L480) |

入口可见的全局名称与对象创建时机是两件事。在常规启动路径上，`TheWorld` 和 `ThePlayer` 初始为空。世界实例由后续 `PopulateWorld` 创建，此时仍检查 `ThePlayer` 为空。[初始绑定](../../../../raw/current/scripts/main.lua#L328-L333)、[模组加载](../../../../raw/current/scripts/main.lua#L389-L399)、[实例化](../../../../raw/current/scripts/gamelogic.lua#L391-L398)

## 典型接入

### 从 modmain 拆出子脚本并验证加载

在可启用的本地测试模组中保留 [[cookbook/mod-starter#最小-demo|起步用的 modinfo.lua]]，用下面两份文件测试。`modmain.lua` 在模组根，`modmain/import_probe.lua` 在该根的 `modmain/` 子目录。本例采用新建模组的原始环境，不加全局读代理，也不依赖资源、世界实例或玩家。让实际启用该模组的游戏进程正常加载，再查看该进程的日志。联机测试时按启用模组的客户端或服务器分片查对应日志，地表、洞穴分别查。[[cookbook/mod-starter#验证加载|验证加载]] [启动入口](../../../../raw/current/scripts/main.lua#L389-L399)、[注入与导入](../../../../raw/current/scripts/mods.lua#L263-L315)

`modmain.lua`

```lua
local API05_CALLER_ONLY = "modmain"
env.API05_IMPORT_PROBE = { runs = 0 }

local result = modimport("modmain/import_probe")
modimport("modmain/import_probe.lua")
print("[modimport demo] caller=" .. API05_CALLER_ONLY .. " runs=" .. env.API05_IMPORT_PROBE.runs .. " result=" .. tostring(result))
```

`modmain/import_probe.lua`

```lua
local probe = env.API05_IMPORT_PROBE
probe.runs = probe.runs + 1
print("[modimport demo] import runs=" .. probe.runs .. " caller=" .. tostring(API05_CALLER_ONLY))
return probe.runs
```

- 正常路径预期依次看到 `[modimport demo] import runs=1 caller=nil`、`[modimport demo] import runs=2 caller=nil`、`[modimport demo] caller=modmain runs=2 result=nil`。子文件两次都改到同一张表，顶层 `return` 被导入器丢弃。[绑定与调用](../../../../raw/current/scripts/mods.lua#L298-L315)
- 失败路径可把第一次导入改成指向一个不存在的文件 `modmain/absent_probe`，预期出现 `Error in modimport: modmain/absent_probe.lua not found!`，本次入口不会执行到第二次导入或末尾日志。先对照这次调用的 `modimport:` 日志核对目录与文件名，修正后重新加载。撤掉测试时恢复原入口并移除子文件。[找不到文件分支](../../../../raw/current/scripts/mods.lua#L301-L310)、[外层保护调用](../../../../raw/current/scripts/util.lua#L788-L795)

## 常见陷阱与限制

- `modimport:` 行先打印当前 `MODROOT` 与调用时传入的文件名，随后按需补 `.lua` 并加载文件。用这行核对目录与拼写，导入结果还要看后续日志。加载器返回 `nil` 会报 `not found`，返回诊断字符串时会附带该诊断抛错。子文件运行中抛出的错误同样中断未自行捕获错误的调用代码。入口加载器从外层保护调用处理异常；它可跳过缺失的入口文件，入口内缺失的导入文件则触发上述异常。[导入分支](../../../../raw/current/scripts/mods.lua#L301-L315)、[入口失败分支](../../../../raw/current/scripts/mods.lua#L550-L581)、[保护调用](../../../../raw/current/scripts/util.lua#L788-L795)
- 需要取得可复用模块的返回表时，可用普通 `require`。DST 的原版模块加载器按 `package.path` 查找；模组加载时会加上 `<模组根>/scripts/?.lua`。例如 `require("modmain/import_probe")` 在本模组的这条搜索路径下会找 `scripts/modmain/import_probe.lua`，本页的导入示例则从模组根找 `modmain/import_probe.lua`。原版加载器取得的模块在游戏全局环境执行，入口里的 `env`、`modname`、`modimport` 不会随调用传入。需要模组上下文时，由调用方显式传给模块函数；如果模块仍把缺失且未声明的名称当游戏全局读取，可能看到 `variable '…' is not declared`。[游戏模块加载器](../../../../raw/current/scripts/main.lua#L129-L153)、[世界生成模块加载器](../../../../raw/current/scripts/worldgen_main.lua#L29-L51)、[常规模组搜索路径](../../../../raw/current/scripts/mods.lua#L524-L528)、[前端模组搜索路径](../../../../raw/current/scripts/mods.lua#L397-L406)、[导入路径](../../../../raw/current/scripts/mods.lua#L301-L315)、[全局读取检查](../../../../raw/current/scripts/strict.lua#L21-L26)
- 定义 Prefab 文件时沿用 Prefab 加载入口，`LoadPrefabFile` 会读取 chunk 的返回值并注册其中的 Prefab。[Prefab 加载器](../../../../raw/current/scripts/mainfunctions.lua#L171-L205)

## 验证记录

- 源码审阅（2026-12-03，Steam buildid 26797476）：核对环境注入和全局访问条件、`modimport` 与普通 `require` 的路径和执行环境、入口与导入的错误分支、三条加载路径和示例的日志预期。
- 未覆盖具体阶段 API 清单、引擎文件加载器内部路径处理及初始化 Hook 的派发。
- 未运行 DST。示例日志、前端和世界生成路径均按源码推导。
- 2026-12-20，Steam build 27519578（R2-CARRY）：本页 sources 中 mainfunctions.lua 有变更；本版判断「来源虽变化，未发现需调整的结论或行号。」成立：复核 1 条指向这些文件的源码链接，均不在 diff hunk 内、新旧同行同文；正文未命中该批变更的事实符号，无结论受影响。 共享依据见 [沿用记录](../../../updates/build-27519578/index.md#wiki-沿用记录)；未运行游戏。

返回 [[index/reference/api/loading/index|模组加载 API]]。
