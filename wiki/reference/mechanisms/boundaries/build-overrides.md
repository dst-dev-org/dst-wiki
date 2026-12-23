---
title: 构建工具、全局覆盖、主题乐谱与编译字节码
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 查翻译模板与台词检查工具的输出、启动加载的覆盖文件、控制台乐谱的使用条件及 Lua 字节码的取证范围。
aliases: [POT 生成, 台词缺项, generate_worldgenoverride, globalvariableoverrides, c_guitartab, c_shellsfromtable, xbnyn]
tags: [mechanism, data, global]
dst_build: "steam-buildid:27519578"
sources:
  - createstringspo.lua
  - createstringspo_dlc.lua
  - fix_character_strings.lua
  - globalvariableoverrides.lua
  - globalvariableoverrides_clean.lua
  - globalvariableoverrides_monkey.lua
  - globalvariableoverrides_pax_server.lua
  - guitartab_dsmaintheme.lua
  - nis/xbnyn.lua
  - notetable_dsmaintheme.lua
  - tools/generate_worldgenoverride.lua
  - tools/getmissingstrings.lua
  - main.lua
  - strings.lua
  - mods.lua
  - update.lua
  - consolecommands.lua
  - mainfunctions.lua
reliability: verified
validation: source-reviewed
status: active
---

# 构建工具、全局覆盖、主题乐谱与编译字节码

## 快速判断

- **职责与适用**　排查模组开发时遇到的工具脚本、配置样例和控制台数据。判断它们会不会影响游戏，先查谁加载文件，再查谁使用结果。[main.lua:538](../../../../raw/current/scripts/main.lua#L538) [consolecommands.lua:1926-1937](../../../../raw/current/scripts/consolecommands.lua#L1926-L1937)
- **优先使用**　查运行时译文覆盖见 [[reference/mechanisms/core/localization-fonts|翻译、字体加载与加载画面提示]]。主程序将 `POT_GENERATION` 设为假，离线生成器在加载 `strings` 前设为真。[main.lua:75](../../../../raw/current/scripts/main.lua#L75) [createstringspo.lua:24-25](../../../../raw/current/scripts/createstringspo.lua#L24-L25)
- **重要副作用**　有的工具在模块顶层直接写文件，例如世界配置生成器会以写入模式打开相对路径 `worldgenoverride.lua`，已有内容可能被覆盖。[tools/generate_worldgenoverride.lua:87-95](../../../../raw/current/scripts/tools/generate_worldgenoverride.lua#L87-L95)
- **修改边界**　启动时按固定名称加载全局覆盖文件，乐谱则在调用控制台函数时取默认值。仅凭文件随包分发，无法认定其中的配置或曲目已生效。[main.lua:372](../../../../raw/current/scripts/main.lua#L372) [consolecommands.lua:1729-1733](../../../../raw/current/scripts/consolecommands.lua#L1729-L1733)

## 关键流程

### 生成翻译模板与检查角色台词

| 工具 | 输入与实际输出 |
|---|---|
| 基础翻译模板 | `strings.lua` 在注释中给出命令行用法。生成器按首参数选择平台，未匹配时取 `WIN32_STEAM`。顶层调用 V2 将 `STRINGS` 的有效条目按键路径整理成 `languages/strings.pot`，以路径作 `msgctxt`，留空 `msgstr`。写 `english.po` 的调用被注释。[strings.lua:16-18](../../../../raw/current/scripts/strings.lua#L16-L18) [createstringspo.lua:14-25](../../../../raw/current/scripts/createstringspo.lua#L14-L25) [createstringspo.lua:137-154](../../../../raw/current/scripts/createstringspo.lua#L137-L154) [createstringspo.lua:163-172](../../../../raw/current/scripts/createstringspo.lua#L163-L172) [createstringspo.lua:285-290](../../../../raw/current/scripts/createstringspo.lua#L285-L290) [createstringspo.lua:310-313](../../../../raw/current/scripts/createstringspo.lua#L310-L313) |
| DLC 翻译模板 | 另设模块搜索路径，依次列出 `DLC0001`、`DLC0002` 和当前目录，加载 `strings`。V2 的目标是 `..\DLC0001\scripts\languages\strings.pot`。两个生成器的 `BRANCH` 判断都在注释里。[createstringspo_dlc.lua:13-23](../../../../raw/current/scripts/createstringspo_dlc.lua#L13-L23) [createstringspo_dlc.lua:245-249](../../../../raw/current/scripts/createstringspo_dlc.lua#L245-L249) [createstringspo_dlc.lua:278-290](../../../../raw/current/scripts/createstringspo_dlc.lua#L278-L290) [createstringspo.lua:301-310](../../../../raw/current/scripts/createstringspo.lua#L301-L310) |
| 台词排序 | 给出首参数时，脚本以它为模块名加载台词，递归整理字符串和子表，按生成的条目排序。第二参数指定输出，省略时写到首参数加 `.lua` 的路径，可能覆盖输入。[fix_character_strings.lua:3-4](../../../../raw/current/scripts/fix_character_strings.lua#L3-L4) [fix_character_strings.lua:18-30](../../../../raw/current/scripts/fix_character_strings.lua#L18-L30) [fix_character_strings.lua:34-40](../../../../raw/current/scripts/fix_character_strings.lua#L34-L40) |
| 台词缺项 | 顶层调用 `TestStrings`，依赖宿主提供 `PREFABFILES` 和 `DST_CHARACTERLIST`。它用 `loadfile` 执行候选文件，过滤皮肤及忽略项，先查威尔逊的 `DESCRIBE`，将缺项标为 `MISSING` 后作其他角色的比对基准。输出文件打开成功才写 `MISSINGSTRINGS.lua`，供查缺，未回写角色文件。[tools/getmissingstrings.lua:277-285](../../../../raw/current/scripts/tools/getmissingstrings.lua#L277-L285) [tools/getmissingstrings.lua:346-356](../../../../raw/current/scripts/tools/getmissingstrings.lua#L346-L356) [tools/getmissingstrings.lua:368-401](../../../../raw/current/scripts/tools/getmissingstrings.lua#L368-L401) [tools/getmissingstrings.lua:240-245](../../../../raw/current/scripts/tools/getmissingstrings.lua#L240-L245) |

### 世界配置导出与启动覆盖

- **导出世界配置**　脚本注释给的是游戏内控制台加载方法。模块取生存模式设置与世界生成两类预设各自的第一项，按定制选项的 `default` 组织覆盖表，再打印并写文件。这里导出的是模板，不能据此读取当前存档的实际设置。[tools/generate_worldgenoverride.lua:1-5](../../../../raw/current/scripts/tools/generate_worldgenoverride.lua#L1-L5) [tools/generate_worldgenoverride.lua:38-47](../../../../raw/current/scripts/tools/generate_worldgenoverride.lua#L38-L47) [tools/generate_worldgenoverride.lua:52-64](../../../../raw/current/scripts/tools/generate_worldgenoverride.lua#L52-L64) [tools/generate_worldgenoverride.lua:69-81](../../../../raw/current/scripts/tools/generate_worldgenoverride.lua#L69-L81)
- **启动覆盖**　`main.lua` 在加载 `map/levels` 前请求 `globalvariableoverrides`。同名文件仅含一行注释。[main.lua:372-375](../../../../raw/current/scripts/main.lua#L372-L375) [globalvariableoverrides.lua:1](../../../../raw/current/scripts/globalvariableoverrides.lua#L1) 另一个文件 [globalvariableoverrides_clean.lua](../../../../raw/current/scripts/globalvariableoverrides_clean.lua) 实测为 0 字节。
- **带后缀的样例**　`_monkey` 和 `_pax_server` 都将 `DISABLE_MOD_WARNING` 设为真，会挡住 `mods.lua` 中要求该值为假的前端警告分支。前者还将 `MODS_ENABLED` 设为真，后者设置两小时的 `SERVER_TERMINATION_TIMER`。这些赋值须执行相应文件才会发生，且 `update.lua` 的倒计时与退出代码整段位于块注释中，不能据此预期定时关服。[globalvariableoverrides_monkey.lua:1-2](../../../../raw/current/scripts/globalvariableoverrides_monkey.lua#L1-L2) [globalvariableoverrides_pax_server.lua:1-2](../../../../raw/current/scripts/globalvariableoverrides_pax_server.lua#L1-L2) [mods.lua:774-778](../../../../raw/current/scripts/mods.lua#L774-L778) [update.lua:109-137](../../../../raw/current/scripts/update.lua#L109-L137)

### 控制台如何读取两份主题乐谱

主程序加载 `consolecommands`。两份数据用于按音高和位置摆放贝壳，加载命令模块本身不会播放主题曲。[main.lua:538](../../../../raw/current/scripts/main.lua#L538) [consolecommands.lua:1845-1850](../../../../raw/current/scripts/consolecommands.lua#L1845-L1850)

- `c_guitartab` 在 `songdata == nil` 时默认加载吉他谱。它将非负品位与调弦、移调值相加，返回结果中含转换后的 `songtable`。仅需转谱时可把第三参数 `dont_spawn_shells` 设为真，跳过对 `c_shellsfromtable` 的调用。[guitartab_dsmaintheme.lua:58](../../../../raw/current/scripts/guitartab_dsmaintheme.lua#L58) [consolecommands.lua:1926-1940](../../../../raw/current/scripts/consolecommands.lua#L1926-L1940) [consolecommands.lua:1952-1979](../../../../raw/current/scripts/consolecommands.lua#L1952-L1979)
- 直接调 `c_shellsfromtable`，当 `song` 为 `nil` 或 `false` 时才取默认音符表。表中每组的 `t` 与间距倍率相乘后传给定位函数，控制空间偏移。自动移调分支在找到相应贝壳时生成实体并设定音阶。[notetable_dsmaintheme.lua:5-9](../../../../raw/current/scripts/notetable_dsmaintheme.lua#L5-L9) [notetable_dsmaintheme.lua:50](../../../../raw/current/scripts/notetable_dsmaintheme.lua#L50) [consolecommands.lua:1733](../../../../raw/current/scripts/consolecommands.lua#L1733) [consolecommands.lua:1793-1801](../../../../raw/current/scripts/consolecommands.lua#L1793-L1801) [consolecommands.lua:1855-1878](../../../../raw/current/scripts/consolecommands.lua#L1855-L1878)

## 常见陷阱与限制

- 在本版 `scripts/` 全部文本中按不含扩展名的文件名检索，忽略大小写并保留注释。两份 POT 生成器和世界配置生成器的文件名只见于注释，台词排序、台词缺项工具和三个带后缀的全局覆盖文件均未见按名引用。此范围无法排除外部脚本调用或动态拼名。
- [nis/xbnyn.lua][xbnyn] 实测 18,900 字节，前五字节为 `1B 4C 75 61 51`（`\x1bLuaQ`，Lua 5.1 编译字节码）。上述文本检索未命中 `xbnyn`。`PlayNIS` 动态拼接 `nis/` 与参数，检索该函数名仅命中定义，未见调用点。[mainfunctions.lua:869-870](../../../../raw/current/scripts/mainfunctions.lua#L869-L870)

[xbnyn]: ../../../../raw/current/scripts/nis/xbnyn.lua

## 验证记录

- 源码审阅：2026-12-12，Steam build 26797476，核对工具输入输出、启动覆盖、乐谱消费者、文件大小、字节码头及文本引用。
- 未覆盖：外部构建流程、引擎侧调用与动态传参。未反编译字节码。
- 游戏运行：未运行游戏，未执行工具脚本。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/boundaries/index|非玩法与源码边界]]。
