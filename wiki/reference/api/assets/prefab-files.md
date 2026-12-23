---
title: PrefabFiles 声明模组 Prefab 文件
created: 2026-12-03
updated: "2026-12-20"
type: api
summary: 在 modmain.lua 声明待加载的 Prefab 文件，按各文件返回的注册名生成实体，并区分文件、Prefab 依赖和资源声明。
aliases: [PrefabFiles, 声明模组 Prefab, 注册自定义 Prefab, Prefab 文件名, Prefab 注册名, 一个文件返回多个 Prefab, LoadPrefabFile]
tags: [modding, prefab, lifecycle, engine]
dst_build: "steam-buildid:27519578"
sources: [mods.lua, modutil.lua, main.lua, mainfunctions.lua, prefabs.lua, util.lua, gamelogic.lua, worldgen_main.lua, widgets/redux/modstab.lua, entityscript.lua, screens/consolescreen.lua, widgets/textedit.lua, prefabs/fx.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# PrefabFiles 声明模组 Prefab 文件

## 快速判断

- 在已启用模组的 `modmain.lua` 将文件标识写入 `PrefabFiles`。例如填 `"my_mod_items"`，把定义放在 `scripts/prefabs/my_mod_items.lua`。已有数组时追加，保留原入口。完整可拾取物品见 [[cookbook/new-item#modmainlua-注册|新物品骨架]]。[入口绑定](../../../../raw/current/scripts/util.lua#L788-L795) [读取声明](../../../../raw/current/scripts/mods.lua#L643-L664)
- 每个文件直接 `return Prefab(...)`，多个定义用 `return Prefab(...), Prefab(...)`。文件加载时先登记工厂，需要新实例时由生成入口调用它。生成时填 `Prefab` 的注册名。[返回值注册](../../../../raw/current/scripts/mainfunctions.lua#L171-L205) [生成](../../../../raw/current/scripts/mainfunctions.lua#L373-L392)
- 进入模组界面时的部分加载与游戏正常资源阶段各有入口。用启动了该模组的测试世界检查注册和生成。[部分加载](../../../../raw/current/scripts/mods.lua#L374-L410) [进入世界](../../../../raw/current/scripts/gamelogic.lua#L1035-L1056)

## 关键接口

| 接口／配置项 | 写法及作用范围 |
|---|---|
| `PrefabFiles` | 模组环境字段，使用从 `1` 起且连续的字符串数组。填 `scripts/prefabs/` 下的模块标识，省略目录前缀和 `.lua` 扩展名。注册器先拼 `prefabs/`，游戏加载器再清理标识并转换分隔符，见下方加载定义步骤。`local PrefabFiles` 的作用域只在 Lua 文件内，注册器读取不到。[登记循环](../../../../raw/current/scripts/mods.lua#L643-L665) [标识处理](../../../../raw/current/scripts/main.lua#L163-L166) |
| `Prefab(name, fn, assets, deps)` | 用 `name` 生成注册键，构造器会剥掉旧式 `/` 路径前缀。使用带模组前缀的小写名称。`SpawnPrefabFromSim` 剥去路径前缀并转小写后查表，`PrefabExists` 直接按传入的键查表，Lua 的 `SpawnPrefab` 剥去路径前缀后，先用尚未转小写的名字尝试取通用 FX 代理，没拿到实体才把名称与其余参数交给 `TheSim`。`fn` 是生成实例时运行的工厂，`assets` 是这个定义声明的资源数组，`deps` 填依赖的 **Prefab 注册名**，两张表均可省略。相同文件可以返回几个不同注册名。[构造器](../../../../raw/current/scripts/prefabs.lua#L6-L19) [注册键](../../../../raw/current/scripts/mainfunctions.lua#L133-L142) [查找及工厂调用](../../../../raw/current/scripts/mainfunctions.lua#L373-L392) [查询和外层生成入口](../../../../raw/current/scripts/mainfunctions.lua#L425-L437) |
| `Asset(type, file, param)`、模组 [[reference/api/assets/assets-declaration#关键流程|Assets]] | `Asset` 保存类型、路径和参数。文件内 `Prefab` 的第三个参数归该定义，`modmain.lua` 的 `Assets` 由内部 `MOD_<模组目录名>` Prefab 承接。这个内部定义使用各返回 Prefab 的注册名作为依赖，并交给 `TheSim:LoadPrefabs`。两处资源数组都走 `TheSim:RegisterPrefab`，具体显示或播放由相应消费者决定。[Asset 构造器](../../../../raw/current/scripts/prefabs.lua#L25-L29) [模组资源壳](../../../../raw/current/scripts/mods.lua#L667-L680) [引擎注册](../../../../raw/current/scripts/mainfunctions.lua#L129-L150) |

## 关键流程

1. **执行入口。** `CreateEnvironment` 提供 `env`、`GLOBAL` 和 `MODROOT`。普通游戏的 `LoadMods()` 为模组建立环境，加入其 `scripts/?.lua` 搜索模式，先尝试 `modworldgenmain.lua`，再尝试 `modmain.lua`。`InitializeModMain` 通过模式兼容检查后在该环境运行入口。把声明拆入 `modimport` 的文件时，它仍写入当前环境，参见 [[reference/api/loading/modimport#关键接口|modimport]]。[环境](../../../../raw/current/scripts/mods.lua#L289-L319) [常规启动](../../../../raw/current/scripts/main.lua#L389-L399) [环境创建](../../../../raw/current/scripts/mods.lua#L476-L480) [搜索路径与入口顺序](../../../../raw/current/scripts/mods.lua#L524-L555) [绑定环境](../../../../raw/current/scripts/util.lua#L788-L795)
2. **加载定义。** 游戏的 `loadfile` 先删除 Lua 模式 `.lua` 的全部匹配，其中 `.` 可匹配任意单个字符，再删除所有 `scripts/` 字串。`dstwiki_lua_probe` 会变成 `dstwiki_probe`，`mylua.lua` 两处匹配都被删掉，变成 `m`。随后 `loadfn` 把标识中剩下的点和反斜杠转成 `/`，再沿当前 `package.path` 查找。用独有前缀并避开会被转换的片段，可减少文件误匹配。[`loadfile` 的两次替换](../../../../raw/current/scripts/main.lua#L163-L166) [`loadfn` 的转换与查找](../../../../raw/current/scripts/main.lua#L129-L147)

   `LoadPrefabFile` 在游戏全局环境中运行定义 chunk。定义中可直接使用游戏全局 `Prefab`、`CreateEntity`，模组入口的 `env`、`GLOBAL` 字段和局部变量不会传入。`LoadPrefabFile` 收到的模组根路径用于返回定义的**资源**搜索提示。[模组调用](../../../../raw/current/scripts/mods.lua#L654-L661) [执行与资源提示](../../../../raw/current/scripts/mainfunctions.lua#L171-L200)
3. **登记后交给引擎加载。** `LoadPrefabFile` 逐个辨认返回的 `Prefab` 对象并注册，记录定义；模组登记器再收集各注册名，汇入全局 `Prefabs` 和模组资源壳依赖。资源路径解析适用时，注册器解析并回填 `asset.file`，再把定义的资源和依赖交给 `TheSim:RegisterPrefab`。最后用资源壳的名字调用 `TheSim:LoadPrefabs`。[返回值](../../../../raw/current/scripts/mainfunctions.lua#L189-L205) [路径过滤及注册](../../../../raw/current/scripts/mainfunctions.lua#L95-L150) [模组加载](../../../../raw/current/scripts/mods.lua#L667-L680)

| 阶段 | 可观察的边界 |
|---|---|
| 普通游戏资源阶段 | `LoadAssets` 会调用模组 Prefab 注册。普通分支在 `FRONTEND` 和 `BACKEND` 均有调用；`LOAD_UPFRONT_MODE` 也在早返前调用。判断是否已登记要看当前进程中实际走过的加载路径。[提前注册](../../../../raw/current/scripts/gamelogic.lua#L159-L165) [前端资源分支](../../../../raw/current/scripts/gamelogic.lua#L200-L207) [装入前端资源](../../../../raw/current/scripts/gamelogic.lua#L234-L247) [后端资源分支](../../../../raw/current/scripts/gamelogic.lua#L297-L307) |
| 实际生成世界 | 生成脚本取得模组数据后调用 `LoadMods(true)`，此轮跳过 `modmain.lua`。把运行时 Prefab 声明留在普通游戏的入口。[生成入口](../../../../raw/current/scripts/worldgen_main.lua#L144-L148) [入口分支](../../../../raw/current/scripts/mods.lua#L539-L545) |
| 模组界面的前端部分加载 | 模组界面可调用 `FrontendLoadMod`，分别执行 `modservercreationmain.lua` 和 `modworldgenmain.lua`，使用两份临时环境。这条调用没有执行 `modmain.lua` 或模组 Prefab 注册。该前端环境另有 `ReloadFrontEndAssets`，它读取 `FrontEndAssets` 并通过 `MODFRONTEND_` 资源壳加载。[界面调用](../../../../raw/current/scripts/widgets/redux/modstab.lua#L975-L983) [前端入口](../../../../raw/current/scripts/mods.lua#L374-L410) [前端资源调用](../../../../raw/current/scripts/modutil.lua#L186-L193) [前端资源壳](../../../../raw/current/scripts/mainfunctions.lua#L224-L239) |

## 典型接入

### 用一个定义文件注册两个名称

新建本地测试模组，复用 [[cookbook/mod-starter#modinfolua|起步用的 modinfo.lua]]，只启用该模组并进入测试世界。以下两个探针只创建本地空实体，无额外资源、网络复制或可见外观，适合用承载测试世界的本机进程检查文件名和注册名。[进入世界前加载](../../../../raw/current/scripts/gamelogic.lua#L1035-L1056) [实体创建](../../../../raw/current/scripts/mainfunctions.lua#L512-L521)

`modmain.lua`

```lua
PrefabFiles = { "dstwiki_prefabfiles_pair" }
```

`scripts/prefabs/dstwiki_prefabfiles_pair.lua`

```lua
local function make_probe()
    local inst = CreateEntity()
    inst.entity:AddTransform()
    inst.persists = false
    return inst
end

return Prefab("dstwiki_prefabfiles_a", make_probe),
       Prefab("dstwiki_prefabfiles_b", make_probe)
```

进入测试世界后，把以下 Lua 的换行换成空格，在承载世界的本机进程控制台作为一条命令执行。预期输出两行注册名，生成后立即移除探针。[控制台执行路径](../../../../raw/current/scripts/screens/consolescreen.lua#L160-L175) [输入过滤](../../../../raw/current/scripts/widgets/textedit.lua#L196-L205) [实例命名](../../../../raw/current/scripts/mainfunctions.lua#L388-L417) [查询函数与生成入口](../../../../raw/current/scripts/mainfunctions.lua#L425-L437) [移除](../../../../raw/current/scripts/entityscript.lua#L1800-L1805)

```lua
assert(not PrefabExists("dstwiki_prefabfiles_pair"))
for _, name in ipairs({ "dstwiki_prefabfiles_a", "dstwiki_prefabfiles_b" }) do
    assert(PrefabExists(name), "missing prefab: " .. name)
    local inst = assert(SpawnPrefab(name), "spawn failed: " .. name)
    print(inst.prefab)
    inst:Remove()
end
```

游戏日志中的 `Registering prefab file: prefabs/dstwiki_prefabfiles_pair` 先于加载文件，后面两条缩进的注册名来自该文件的返回结果。在这个测试模组中，将声明改为 `local PrefabFiles` 并重启后，预期没有这条文件登记日志，命令在第一个 `missing prefab` 处停止。把声明恢复为环境字段再重新加载。结束测试时可停用整个测试模组。[注册日志与环境数据读取](../../../../raw/current/scripts/mods.lua#L643-L665) [存在性查询](../../../../raw/current/scripts/mainfunctions.lua#L425-L427)

## 常见陷阱与限制

- `PrefabFiles` 填成 `"prefabs/my_items"` 或 `"scripts/prefabs/my_items"` 时，拼前缀并清理后都查找模块键 `prefabs/prefabs/my_items`。找不到时，先看到 `Registering prefab file: prefabs/...`，随后看到 `error calling LoadPrefabFile`，模组被记录为出错。将条目改为 `"my_items"`，并检查 `scripts/prefabs/my_items.lua`。[前缀及日志](../../../../raw/current/scripts/mods.lua#L654-L661) [清理](../../../../raw/current/scripts/main.lua#L163-L166) [查找结果](../../../../raw/current/scripts/main.lua#L142-L151) [加载失败](../../../../raw/current/scripts/mainfunctions.lua#L171-L188) [错误记录](../../../../raw/current/scripts/mods.lua#L153-L165)
- 文件存在但找不到注册名时，先看 `PrefabFiles` 是否写入模组环境，再查定义文件是否直接**返回**了 `Prefab` 对象。单独调用 `Prefab(...)` 不会登记。`return {Prefab(...)}` 会将一个普通表作为返回值，`LoadPrefabFile` 跳过该表的类型登记，仍把它保留在返回数组中。模组登记器随后在保护调用外读取该表的 `prefab.name`，拼接日志时因该字段为 `nil` 报错。多个对象使用 `return Prefab(...), Prefab(...)`，使每个对象分别通过类型检查，并保持返回值连续。[类型检查及返回](../../../../raw/current/scripts/mainfunctions.lua#L188-L205) [保护调用](../../../../raw/current/scripts/mods.lua#L153-L165) [调用后的名字收集](../../../../raw/current/scripts/mods.lua#L654-L661)
- 日志已到文件名却出现 `error calling LoadPrefabFile` 时，先查模块路径和后续错误栈。找不到文件、语法诊断、运行 chunk 抛错或返回定义登记时资源解析失败，都会在 `LoadPrefabFile` 内抛错，由 `runmodfn` 捕获并把模组记为出错。[文件加载分支](../../../../raw/current/scripts/mainfunctions.lua#L171-L198) [资源解析](../../../../raw/current/scripts/util.lua#L638-L645) [保护调用](../../../../raw/current/scripts/mods.lua#L153-L165) [标记出错](../../../../raw/current/scripts/mods.lua#L584-L588)
- **同名定义会覆盖 Lua 查找结果。** 原版 `PREFABFILES` 与模组分别登记的常规 `LoadAssets` 分支先跑原版列表，再注册模组。模组按 `enabledmods` 列表遍历，此列表由 `LoadMods` 排序后填入。每次登记会以同一注册键写入 `Prefabs`，`SpawnPrefabFromSim` 读取最后写入的定义并调用其工厂，`PrefabExists` 只能确认键是否存在。登记时也按该键重新收集各模组的 `PrefabPostInit` 回调。遇到生成结果与预期不同，先检查同一注册键的定义，给自定义键加模组前缀。引擎侧同名注册的裁决未核验。[原版与模组的调用顺序](../../../../raw/current/scripts/gamelogic.lua#L234-L240) [提前登记分支](../../../../raw/current/scripts/gamelogic.lua#L159-L165) [模组排序与入列](../../../../raw/current/scripts/mods.lua#L491-L528) [模组按列表登记](../../../../raw/current/scripts/mods.lua#L638-L670) [Lua 表和引擎注册](../../../../raw/current/scripts/mainfunctions.lua#L133-L142) [回调收集](../../../../raw/current/scripts/mods.lua#L818-L837) [工厂选择](../../../../raw/current/scripts/mainfunctions.lua#L373-L392) [存在性查询](../../../../raw/current/scripts/mainfunctions.lua#L425-L427)
- **通用 FX 另有一张按名查找的表。** `prefabs/fx.lua` 读取 `require("fx")` 时建立它。只改 `Prefabs` 的同名记录不会改写这张表。匹配的名称可复用旧代理并跳过工厂，池里没有可用代理时先只把名称传给 `TheSim:SpawnPrefab`。这两路若已取得实体，就不会再转交皮肤和创建者参数。上面的两个探针名不在表中。[注册与查找](../../../../raw/current/scripts/prefabs/fx.lua#L239-L262) [回退条件](../../../../raw/current/scripts/mainfunctions.lua#L425-L437)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。区分登记表、通用 FX 查找表和引擎回退。路径末名在池查找前未转小写，常规双注册探针不命中池。仅静态核对，未实机测试。
- 源码审阅（2026-12-03，Steam buildid 26797476）：核对模组环境、文件键转换、返回值登记、同名定义在 Lua 层的覆盖、资源与依赖交给引擎、前端和世界生成的加载边界，以及双注册名示例、控制台验收和局部变量误写路径。
- 游戏运行未执行。引擎侧同名注册与资源驻留、地图及物品栏图标消费、远端客户端和独立服务器的显示效果未验证。

返回 [[index/reference/api/assets/index|Prefab 与资源声明 API]]。
