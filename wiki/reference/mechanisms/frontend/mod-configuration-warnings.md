---
title: 模组配置保存、依赖与警告
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 按宿主追踪配置项显示与保存，区分依赖冲突、兼容性提示、开服阻断和启动时的模组警告。
aliases: [ModConfigurationScreen, ModsListPopup, ModWarningScreen, 配置模组, 依赖其他模组, 被其他模组需要, 模组警告, 所有模组已禁用, 不再提示]
tags: [mechanism, ui, modding, callback, server-client]
dst_build: "steam-buildid:27519578"
sources:
  - widgets/redux/modstab.lua
  - mods.lua
  - languages/chinese_s.po
  - modindex.lua
  - screens/redux/modconfigurationscreen.lua
  - screens/redux/modsscreen.lua
  - screens/redux/servercreationscreen.lua
  - screens/modsscreen.lua
  - widgets/modstab.lua
  - screens/modconfigurationscreen.lua
  - shardsaveindex.lua
  - shardindex.lua
  - screens/redux/modslistpopup.lua
  - screens/redux/textlistpopup.lua
  - widgets/redux/templates.lua
  - main.lua
  - mainfunctions.lua
  - screens/modwarningscreen.lua
  - playerprofile.lua
  - modutil.lua
  - frontend.lua
  - widgets/screen.lua
  - widgets/widget.lua
reliability: verified
validation: source-reviewed
status: active
---

# 模组配置保存、依赖与警告

## 快速判断

- **职责与适用**　先确定弹窗出现的阶段。Redux 模组标签页按操作推入配置屏幕、依赖清单或普通确认框。启动时的 `ModWarningScreen` 另由 `ModManager:SetPostEnv` 推入。[widgets/redux/modstab.lua:9](../../../../raw/current/scripts/widgets/redux/modstab.lua#L9-L11) [widgets/redux/modstab.lua:1234](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1234-L1236) [widgets/redux/modstab.lua:1472](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1472-L1473) [mods.lua:4](../../../../raw/current/scripts/mods.lua#L4) [mods.lua:774](../../../../raw/current/scripts/mods.lua#L774-L780)
- **优先使用**　查「配置模组」按钮先看所选模组的配置表是否非空，再看宿主传入的 `client_config`。该参数取 `not self.settings.is_configuring_server`，切换列表分类不改变这个计算。[languages/chinese_s.po:437985](../../../../raw/current/scripts/languages/chinese_s.po#L437985-L437987) [widgets/redux/modstab.lua:94](../../../../raw/current/scripts/widgets/redux/modstab.lua#L94) [widgets/redux/modstab.lua:1151](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1151-L1154) [modindex.lua:753](../../../../raw/current/scripts/modindex.lua#L753-L758) [widgets/redux/modstab.lua:1468](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1468-L1473)
- **重要副作用**　配置屏幕有修改时点「应用」就会单独请求写入配置。模组页应用、保存槽位和取消恢复索引见 [[reference/mechanisms/frontend/mods-browser|模组浏览、排序与启停]]。[languages/chinese_s.po:437890](../../../../raw/current/scripts/languages/chinese_s.po#L437890-L437892) [screens/redux/modconfigurationscreen.lua:241](../../../../raw/current/scripts/screens/redux/modconfigurationscreen.lua#L241-L250) [modindex.lua:858](../../../../raw/current/scripts/modindex.lua#L858-L878)
- **修改边界**　依赖清单的按钮由调用者定义。缺依赖时 `CONTROL_CANCEL` 绑定禁用分支，被其他模组需要时同一键绑定返回。[widgets/redux/modstab.lua:1268](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1268-L1281) [widgets/redux/modstab.lua:1315](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1315-L1320)

## 关键接口

### 配置来源与目标

| 从哪里打开 | 配置屏幕如何选项、选文件 |
|---|---|
| Redux 独立模组页 | `is_configuring_server = false`，即 `client_config = true`。服务器模组行也可配置。非纯客户端模组在此模式的配置文件名加 `_CLIENT`。[screens/redux/modsscreen.lua:38](../../../../raw/current/scripts/screens/redux/modsscreen.lua#L38-L43) [widgets/redux/modstab.lua:1190](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1190-L1193) [modindex.lua:86](../../../../raw/current/scripts/modindex.lua#L86-L94) |
| Redux 开服页 | `is_configuring_server = true`，即 `client_config = false`。非纯客户端模组跳过标有 `client` 真值的行。纯客户端模组通过此项筛选，两种模式均不加 `_CLIENT`。[screens/redux/servercreationscreen.lua:835](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L835-L843) [screens/redux/modconfigurationscreen.lua:19](../../../../raw/current/scripts/screens/redux/modconfigurationscreen.lua#L19-L28) [modindex.lua:86](../../../../raw/current/scripts/modindex.lua#L86-L94) |
| 旧独立屏幕与旧开服标签页 | 两者各自引用旧 `screens/modconfigurationscreen`，分别传 `true` 和 `false`。旧屏幕也传此参数读写，但建行时仅检查名称、选项与保存值或默认值，不做上述 `client` 筛选。旧版默认焦点给第一个选项。[screens/modsscreen.lua:9](../../../../raw/current/scripts/screens/modsscreen.lua#L9) [screens/modsscreen.lua:1303](../../../../raw/current/scripts/screens/modsscreen.lua#L1303-L1307) [widgets/modstab.lua:10](../../../../raw/current/scripts/widgets/modstab.lua#L10) [widgets/modstab.lua:1017](../../../../raw/current/scripts/widgets/modstab.lua#L1017-L1020) [screens/modconfigurationscreen.lua:28](../../../../raw/current/scripts/screens/modconfigurationscreen.lua#L28-L43) [screens/modconfigurationscreen.lua:158](../../../../raw/current/scripts/screens/modconfigurationscreen.lua#L158-L161) [screens/modconfigurationscreen.lua:198](../../../../raw/current/scripts/screens/modconfigurationscreen.lua#L198-L207) |

`GetModConfigurationName` 先拼 `modconfiguration_` 与模组目录名，非 release 分支再拼分支后缀，最后才做上述客户端后缀判断。只有取到 modinfo 才会进入加 `_CLIENT` 的分支。[modindex.lua:78](../../../../raw/current/scripts/modindex.lua#L78-L94)

### 可配置标记和可编辑行

Redux `ModConfigurationScreen` 是 Screen。加载后按 `ipairs` 遍历，要求有 `name`、`options`，且 `saved`、`default` 至少一项非 nil。默认先用 `saved`，值为 `false` 也保留。按钮可用只证明通过了外层非空表检查，不能据此推断当前模式有可编辑行。[screens/redux/modconfigurationscreen.lua:10](../../../../raw/current/scripts/screens/redux/modconfigurationscreen.lua#L10-L28) [modindex.lua:753](../../../../raw/current/scripts/modindex.lua#L753-L758)

恰好一个选项且展示文本长度为零时，界面隐藏旋转器，仍把标题留在待收集列表。屏幕把单列滚动网格设为默认焦点。行获焦刷新说明，重用行时重新设置 `real_index`，旋转器变化据此写回选项值、更新修改标记和说明并将屏幕置脏。[screens/redux/modconfigurationscreen.lua:100](../../../../raw/current/scripts/screens/redux/modconfigurationscreen.lua#L100-L112) [screens/redux/modconfigurationscreen.lua:119](../../../../raw/current/scripts/screens/redux/modconfigurationscreen.lua#L119-L137) [screens/redux/modconfigurationscreen.lua:156](../../../../raw/current/scripts/screens/redux/modconfigurationscreen.lua#L156-L176) [screens/redux/modconfigurationscreen.lua:179](../../../../raw/current/scripts/screens/redux/modconfigurationscreen.lua#L179-L191) [screens/redux/modconfigurationscreen.lua:203](../../../../raw/current/scripts/screens/redux/modconfigurationscreen.lua#L203-L208) [screens/redux/modconfigurationscreen.lua:211](../../../../raw/current/scripts/screens/redux/modconfigurationscreen.lua#L211-L217)

## 关键流程

### 从编辑到读回

1. **重置和返回**　「重置」在当前并非全默认时请求确认。确认后置脏，更新选项值、行选中值并刷新视图。返回时若脏且并非进入时与当前都为默认，会弹确认框。确认丢弃会依次弹出确认框和配置屏幕。手柄释放开始键且前端未追踪鼠标时可应用，释放菜单返回键可重置。[screens/redux/modconfigurationscreen.lua:43](../../../../raw/current/scripts/screens/redux/modconfigurationscreen.lua#L43-L49) [languages/chinese_s.po:438190](../../../../raw/current/scripts/languages/chinese_s.po#L438190-L438192) [screens/redux/modconfigurationscreen.lua:220](../../../../raw/current/scripts/screens/redux/modconfigurationscreen.lua#L220-L237) [screens/redux/modconfigurationscreen.lua:273](../../../../raw/current/scripts/screens/redux/modconfigurationscreen.lua#L273-L282) [screens/redux/modconfigurationscreen.lua:294](../../../../raw/current/scripts/screens/redux/modconfigurationscreen.lua#L294-L302) [screens/redux/modconfigurationscreen.lua:310](../../../../raw/current/scripts/screens/redux/modconfigurationscreen.lua#L310-L324)
2. **应用**　未修改时直接清脏并弹出。脏时 `CollectSettings` 把当前选项逐项打包为含 `saved = value` 的记录，交给 `SaveConfigurationOptions`。该方法在 `IsConsole()` 为真 或没有数据时提前返回，不执行传入回调。[screens/redux/modconfigurationscreen.lua:211](../../../../raw/current/scripts/screens/redux/modconfigurationscreen.lua#L211-L217) [screens/redux/modconfigurationscreen.lua:241](../../../../raw/current/scripts/screens/redux/modconfigurationscreen.lua#L241-L250) [modindex.lua:858](../../../../raw/current/scripts/modindex.lua#L858-L865) [main.lua:9](../../../../raw/current/scripts/main.lua#L9-L14)
3. **写入与重新读取**　先按名称修改内存中的 `saved`，再序列化并调用 `SavePersistentString`。其回调先运行屏幕传来的清脏与弹栈操作，再调用 `LoadModConfigurationOptions`。后者发出读取请求后返回现有配置表。读取回调成功解析非空数据且已有配置表时，按同名、非 nil 保存值更新 `saved_client` 或 `saved_server`，同时写通用 `saved`。[modindex.lua:792](../../../../raw/current/scripts/modindex.lua#L792-L797) [modindex.lua:864](../../../../raw/current/scripts/modindex.lua#L864-L878) [modindex.lua:812](../../../../raw/current/scripts/modindex.lua#L812-L823) [modindex.lua:841](../../../../raw/current/scripts/modindex.lua#L841-L844) [modindex.lua:761](../../../../raw/current/scripts/modindex.lua#L761-L771)
4. **世界槽位**　收集已启用服务器模组时使用 `LoadModConfigurationOptions(modname, false)` 的返回表，按名称取 `saved`，缺失才回退 `default`。重开已有 Master 槽时兼容旧 `config_data` 与 `configuration_options`，逐键设置后请求保存主机配置。[shardsaveindex.lua:587](../../../../raw/current/scripts/shardsaveindex.lua#L587-L607) [shardindex.lua:600](../../../../raw/current/scripts/shardindex.lua#L600-L613) [modindex.lua:847](../../../../raw/current/scripts/modindex.lua#L847-L852)

### 启停依赖与重启确认

`EnableCurrent` 先区分启用和禁用。启用时，`GetModDependencies(modname, true)` 按组检查依赖候选。只要组内任一候选已在本次递归共用的 `deps` 集合中，就跳过整组。例如已收录 B 时，遇到候选组 `[A, B]` 不会再加入 A。只有非空组内的候选都未收录时，才加入首项，随后对本层新增项递归。反向依赖查已登记的 `dependency_list`。判断「被需要」用 `server_dependency_list` 对应计数是否大于零。[widgets/redux/modstab.lua:1031](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1031-L1048) [modindex.lua:498](../../../../raw/current/scripts/modindex.lua#L498-L513) [modindex.lua:577](../../../../raw/current/scripts/modindex.lua#L577-L591) [modindex.lua:1136](../../../../raw/current/scripts/modindex.lua#L1136-L1142) [modindex.lua:1145](../../../../raw/current/scripts/modindex.lua#L1145-L1171) [modindex.lua:1175](../../../../raw/current/scripts/modindex.lua#L1175-L1204)

| 条件 | 进入的分支与实际影响 |
|---|---|
| 启用时递归依赖齐全 | `DoModsExistAnyVersion` 逐项看 `GetModInfo` 是否非 nil。先对存在且尚未启用的依赖调用 `OnConfirmEnable(false, …)`，再判断主体的 `restart_required`。在重启确认框选取消只弹出该框，前面已启用的依赖没有在该回调撤销。[modindex.lua:1243](../../../../raw/current/scripts/modindex.lua#L1243-L1258) [widgets/redux/modstab.lua:1037](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1037-L1059) [widgets/redux/modstab.lua:1210](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1210-L1215) |
| 依赖不齐，显示「依赖其他模组」 | 此路提前返回。选择启用先弹框，启用可用依赖，主体未启用则直接走 `OnConfirmEnable(false, …)`。主体原已启用则清理并重登记依赖。登记时缺失的工坊模组在未指定 `nosubscribe` 时请求订阅。选择禁用先处理反向依赖，再按启用状态处理主体。[languages/chinese_s.po:438080](../../../../raw/current/scripts/languages/chinese_s.po#L438080-L438082) [widgets/redux/modstab.lua:1228](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1228-L1245) [widgets/redux/modstab.lua:1259](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1259-L1281) [modindex.lua:1207](../../../../raw/current/scripts/modindex.lua#L1207-L1219) |
| 关闭被依赖的已启用模组，显示「被其他模组需要」 | 提前转入反向依赖弹窗。「禁用全部」先关仍启用的依赖方，再关仍启用的当前模组。取消按钮只弹框。[languages/chinese_s.po:438010](../../../../raw/current/scripts/languages/chinese_s.po#L438010-L438012) [languages/chinese_s.po:438085](../../../../raw/current/scripts/languages/chinese_s.po#L438085-L438087) [widgets/redux/modstab.lua:1031](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1031-L1036) [widgets/redux/modstab.lua:1219](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1219-L1224) [widgets/redux/modstab.lua:1285](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1285-L1296) [widgets/redux/modstab.lua:1310](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1310-L1320) |
| 到达常规重启判断 | `restart_required` 为真才弹重启确认。确认以 `restart=true` 切换，最后调用 `KnownModIndex:Save()` 后直接请求 `TheSim:Quit()`，此处没有等待保存回调。上面提前返回的弹窗路径不能套用这一步。[widgets/redux/modstab.lua:1050](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1050-L1059) [widgets/redux/modstab.lua:1010](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1010-L1016) |

**弹窗延迟出现。** 读槽时先传 `nosubscribe=true` 登记直接依赖，再检查递归依赖。若需要显示缺依赖提示而当前活动屏幕并非宿主，先按模组名入队。宿主激活时安排延迟 0.5 秒的任务，取出队列项后仅继续处理仍启用的主体。`AllModsSubscribed` 检查依赖计数；计数齐全会尝试启用已有依赖，否则重新请求显示并返回。[widgets/redux/modstab.lua:1563](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1563-L1578) [widgets/redux/modstab.lua:1228](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1228-L1234) [widgets/redux/modstab.lua:1432](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1432-L1458)

**清单内容和输入。** `ModsListPopup` 继承 `TextListPopup`，传入末参 `true` 跳过基类附加的返回按钮。焦点给列表。基类未消费的控制输入由按钮映射处理，释放匹配键时调用回调。[screens/redux/modslistpopup.lua:47](../../../../raw/current/scripts/screens/redux/modslistpopup.lua#L47-L54) [screens/redux/textlistpopup.lua:9](../../../../raw/current/scripts/screens/redux/textlistpopup.lua#L9-L10) [screens/redux/textlistpopup.lua:21](../../../../raw/current/scripts/screens/redux/textlistpopup.lua#L21-L32) [screens/redux/textlistpopup.lua:41](../../../../raw/current/scripts/screens/redux/textlistpopup.lua#L41-L44) [screens/redux/textlistpopup.lua:124](../../../../raw/current/scripts/screens/redux/textlistpopup.lua#L124-L136) [widgets/redux/templates.lua:1961](../../../../raw/current/scripts/widgets/redux/templates.lua#L1961-L1971)

清单优先显示模组展示名。Windows、Linux、macOS 的 Steam 分支只为非通用链接提供点击动作。缺依赖弹窗另开 `querynames`，传入查询的是当前展示文本，仍符合工坊标识形式才会查询。成功后改文字并刷新列表，代码在这里检查弹窗引用非 nil，未核实关闭后回调时机。[screens/redux/modslistpopup.lua:3](../../../../raw/current/scripts/screens/redux/modslistpopup.lua#L3-L25) [mods.lua:916](../../../../raw/current/scripts/mods.lua#L916-L946) [modindex.lua:701](../../../../raw/current/scripts/modindex.lua#L701-L707) [screens/redux/modslistpopup.lua:30](../../../../raw/current/scripts/screens/redux/modslistpopup.lua#L30-L37) [modindex.lua:230](../../../../raw/current/scripts/modindex.lua#L230-L238) [widgets/redux/modstab.lua:1281](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1281) [screens/redux/textlistpopup.lua:88](../../../../raw/current/scripts/screens/redux/textlistpopup.lua#L88-L91)

### 哪些警告会挡住开服

- **切换后的「模组警告」**　Redux 标签页已执行切换，且本地模组警告开关开启、正在配置服务器、模组处于启用状态、要求所有客户端安装且来自非工坊，才弹本地模组提示。旧开服标签页相应判断没有读取此开关。[languages/chinese_s.po:438110](../../../../raw/current/scripts/languages/chinese_s.po#L438110-L438112) [widgets/redux/modstab.lua:974](../../../../raw/current/scripts/widgets/redux/modstab.lua#L974-L1000) [modindex.lua:938](../../../../raw/current/scripts/modindex.lua#L938-L939) [widgets/modstab.lua:709](../../../../raw/current/scripts/widgets/modstab.lua#L709-L718)
- **DST 兼容性**　另一个独立检查在启用后发现 `dst_compatible` 为假值或 `dst_compatibility_specified == false` 时弹提示。缺省兼容字段会补成「兼容但未声明」，因此也能触发。两种确认按钮都只弹框。实际脚本初始化还要过 `IsModCompatibleWithMode`。同时声明纯客户端和所有客户端必装的冲突在解析处打印警告。[widgets/redux/modstab.lua:1003](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1003-L1008) [modindex.lua:679](../../../../raw/current/scripts/modindex.lua#L679-L686) [modindex.lua:745](../../../../raw/current/scripts/modindex.lua#L745-L750) [mods.lua:550](../../../../raw/current/scripts/mods.lua#L550-L555)
- **依赖未启用**　开服 `Create` 通过设置及在线状态等前置分支后，若任一正计数依赖未启用，就停在需要依赖的弹窗，确认只关闭。即使缺失项没有实际下载，检查本身也只看计数与启用标记。服务器模组出现在排序表且仍被需要时，刷新逻辑会尝试补启。[screens/redux/servercreationscreen.lua:462](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L462-L480) [screens/redux/servercreationscreen.lua:505](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L505-L530) [modindex.lua:1234](../../../../raw/current/scripts/modindex.lua#L1234-L1240) [widgets/redux/modstab.lua:739](../../../../raw/current/scripts/widgets/redux/modstab.lua#L739-L746)
- **槽位少了模组或有过期模组**　接下来依次检查原槽位名单与当前启用服务器名单的差集、已启用服务器工坊模组中非空工坊版本与本地版本不一致者。两处可选继续，带警告标志重新调用 `Create`。过期弹窗另有更新并切到模组页的选项，其强制更新会遍历客户端和服务器两份名单。[screens/redux/servercreationscreen.lua:611](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L611-L633) [widgets/redux/modstab.lua:356](../../../../raw/current/scripts/widgets/redux/modstab.lua#L356-L357) [widgets/redux/modstab.lua:960](../../../../raw/current/scripts/widgets/redux/modstab.lua#L960-L971) [screens/redux/servercreationscreen.lua:532](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L532-L570) [widgets/redux/modstab.lua:1515](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1515-L1536)

### 启动时的两个警告分支

启用模组功能时，启动加载索引后进入 `BeginStartupSequence`。非专服若成功读到上次启动标记为 `loading`，且 `GetModsToLoad()` 非空，才设置 `badload`，禁用并请求保存。正常写入启动标记时还看 `modsettings.disablemods`。[main.lua:523](../../../../raw/current/scripts/main.lua#L523-L530) [modindex.lua:97](../../../../raw/current/scripts/modindex.lua#L97-L119)

`Start` 调用 `CheckControllers`，其路径到达 `Check_Mods` 时，若模组功能开启则先调 `SetPostEnv`，再由 `EndStartupSequence` 写结束标志。[mainfunctions.lua:1465](../../../../raw/current/scripts/mainfunctions.lua#L1465) [mainfunctions.lua:1363](../../../../raw/current/scripts/mainfunctions.lua#L1363-L1370) [mainfunctions.lua:1436](../../../../raw/current/scripts/mainfunctions.lua#L1436) [mainfunctions.lua:1353](../../../../raw/current/scripts/mainfunctions.lua#L1353-L1359) [modindex.lua:125](../../../../raw/current/scripts/modindex.lua#L125-L133)

1. **「模组已安装！」**　`SetPostEnv` 汇总失败、强制启用和普通启用名称。若名称分组中存在非空内容，且引擎 `ShouldWarnModsLoaded()` 与 Profile 警告设置都放行，进入外层分支。内层还要求未设置禁用警告标志且当前在前端才推屏。[mods.lua:714](../../../../raw/current/scripts/mods.lua#L714-L738) [mods.lua:749](../../../../raw/current/scripts/mods.lua#L749-L758) [mods.lua:774](../../../../raw/current/scripts/mods.lua#L774-L791) [languages/chinese_s.po:437245](../../../../raw/current/scripts/languages/chinese_s.po#L437245-L437247)
2. **「所有模组已禁用」**　只有上一步的**外层条件不成立**才走 `elseif KnownModIndex:WasLoadBad()`。若仅内层条件拦下普通提示，不会回退到此处。此屏传入确认和论坛按钮，没有传显示禁用提示复选框的参数。[mods.lua:793](../../../../raw/current/scripts/mods.lua#L793-L804) [languages/chinese_s.po:437240](../../../../raw/current/scripts/languages/chinese_s.po#L437240-L437242)

`ModWarningScreen` 将菜单挂在根节点并作为默认焦点。普通提示传入 `showdisable=true`，勾选「不再提示」后把勾选状态取反写入 `Profile:SetModsWarning` 并请求保存。另点「禁用模组」才会调用 `DisableAllMods`、重置资源，并在索引保存回调中 `SimReset`。[screens/modwarningscreen.lua:11](../../../../raw/current/scripts/screens/modwarningscreen.lua#L11-L17) [screens/modwarningscreen.lua:77](../../../../raw/current/scripts/screens/modwarningscreen.lua#L77-L102) [playerprofile.lua:1268](../../../../raw/current/scripts/playerprofile.lua#L1268-L1280) [languages/chinese_s.po:436630](../../../../raw/current/scripts/languages/chinese_s.po#L436630-L436632) [languages/chinese_s.po:437225](../../../../raw/current/scripts/languages/chinese_s.po#L437225-L437227) [mods.lua:782](../../../../raw/current/scripts/mods.lua#L782-L791) [modindex.lua:942](../../../../raw/current/scripts/modindex.lua#L942-L951)

## 典型接入

### 服务器模组在主菜单里改过，进世界仍是旧值

先用同一个配置键对照独立入口与开服入口的文件名、当前返回的配置表和槽位保存值。若该项标有 `client = true`，先检查是否打算让客户端读取。模组环境的 `GetModConfigData(key, true)` 请求本地配置。常规选项中按读取方向优先取对应的 `saved_client` 或 `saved_server`，再回退通用 `saved` 和 `default`。对已知模组，`GetModConfigurationOptions_Internal` 按顺序选择配置表和读取方式。未强制本地读取且 `temp_enabled` 为真时，返回 `temp_config_options, true`，直接按键查值。若未命中这一条件，仍未强制本地读取，且当前为非世界生成阶段的非专服主机（`TheNet:GetIsServer() and not TheNet:IsDedicated()`），则返回 `temp_config_options, false`，按常规选项遍历。其余情况（含强制本地读取）返回 `modinfo.configuration_options, false`。[modutil.lua:329](../../../../raw/current/scripts/modutil.lua#L329-L331) [modindex.lua:779](../../../../raw/current/scripts/modindex.lua#L779-L788) [modutil.lua:34](../../../../raw/current/scripts/modutil.lua#L34-L55)

该主机分支加载模组时先以 `client_config = false` 请求主机配置，`SetTempModConfigData` 把返回的选项表引用存入 `temp_config_options`，随后以 `true` 请求客户端配置。排查时要对照同名选项的 `saved_server` 与 `saved_client`，这里没有复制一份独立的主机配置表。[mods.lua:463](../../../../raw/current/scripts/mods.lua#L463-L473) [modindex.lua:981](../../../../raw/current/scripts/modindex.lua#L981-L986) [modindex.lua:841](../../../../raw/current/scripts/modindex.lua#L841-L844) [modindex.lua:761](../../../../raw/current/scripts/modindex.lua#L761-L771)

若目标是让服务器采用新值，在开服入口确认该行可见、应用后再检查创建或保存槽位时收集的值。配置屏幕自身的 `Apply` 回调负责清脏和出栈，不能靠这个回调推断父屏幕已经置脏或保存了槽位。声明格式和读取示例见 [[reference/api/modinfo/configuration|modinfo 配置项与名称]]。[screens/redux/modconfigurationscreen.lua:241](../../../../raw/current/scripts/screens/redux/modconfigurationscreen.lua#L241-L250) [screens/redux/servercreationscreen.lua:731](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L731-L743) [shardsaveindex.lua:597](../../../../raw/current/scripts/shardsaveindex.lua#L597-L605)

## 常见陷阱与限制

- **屏幕关闭与写入成功**　弹栈会销毁屏幕并重新激活露出的栈顶。配置写回的包装回调直接调用上层回调再重读，此处并未按成功标志区分处理。排障需核对重新读取的内容。[frontend.lua:1123](../../../../raw/current/scripts/frontend.lua#L1123-L1135) [widgets/screen.lua:20](../../../../raw/current/scripts/widgets/screen.lua#L20-L21) [widgets/widget.lua:325](../../../../raw/current/scripts/widgets/widget.lua#L325-L333) [modindex.lua:872](../../../../raw/current/scripts/modindex.lua#L872-L878)
- **关闭普通警告后仍报错**　`SetPostEnv` 两条警告路径之后还调用 `DisplayBadMods`。非世界生成路径会对失败名单标记禁用并保存，有前端时还可走全局错误控件。排查脚本异常时要看这条单独路径。[mods.lua:804](../../../../raw/current/scripts/mods.lua#L804) [mods.lua:590](../../../../raw/current/scripts/mods.lua#L590-L617) [modindex.lua:993](../../../../raw/current/scripts/modindex.lua#L993-L998)

## 验证记录

- 2026-12-12，Steam build 26797476。静态核对两版配置屏幕、配置读写、依赖正反向确认、开服检查、启动标记和警告按钮。
- 未覆盖实际文件写入失败、工坊请求及弹窗销毁后的异步时序、第三方模组间的运行时冲突。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/frontend/index|前端界面]]。
