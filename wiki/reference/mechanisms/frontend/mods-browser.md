---
title: 模组浏览、排序与启停
created: 2026-12-12
updated: "2026-12-20"
type: mechanism
summary: 区分主菜单与开服界面共用的 Redux 模组列表，追踪筛选、启停、应用和取消如何影响模组索引与存档槽。
aliases: [ModsScreen, ModsTab, ModFilterBar, TopModsPanel, 客户端模组, 服务器模组, 获取模组, 模组列表排序, 模组无法勾选]
tags: [mechanism, ui, modding, server-client, lifecycle]
dst_build: "steam-buildid:27519578"
sources:
  - screens/redux/modsscreen.lua
  - screens/redux/servercreationscreen.lua
  - modindex.lua
  - widgets/redux/modstab.lua
  - shardsaveindex.lua
  - mods.lua
  - gamelogic.lua
  - screens/redux/mainscreen.lua
  - screens/redux/multiplayermainscreen.lua
  - languages/chinese_s.po
  - screens/redux/optionsscreen.lua
  - screens/redux/serverslotscreen.lua
  - widgets/redux/serversaveslot.lua
  - screens/redux/subscreener.lua
  - widgets/redux/modfilterbar.lua
  - stringutil.lua
  - main.lua
  - widgets/redux/filterbar.lua
  - widgets/redux/savefilterbar.lua
  - screens/redux/purchasepackscreen.lua
  - playerprofile.lua
  - widgets/redux/templates.lua
  - shardindex.lua
  - frontend.lua
  - widgets/screen.lua
  - widgets/widget.lua
  - widgets/redux/topmodspanel.lua
  - screens/mainscreen.lua
  - screens/multiplayermainscreen.lua
  - screens/modsscreen.lua
  - screens/servercreationscreen.lua
  - widgets/modstab.lua
  - widgets/topmodspanel.lua
reliability: verified
validation: source-reviewed
status: active
---

# 模组浏览、排序与启停

## 快速判断

- **职责与适用**　前端有两个宿主。独立 `ModsScreen` 把 `ModsTab` 插入窗口，服务器模组行采用只读样式。满足 `IsNotConsole()` 的开服屏幕在 `mods_root` 下挂同一组件，并允许编辑服务器模组。[screens/redux/modsscreen.lua:38](../../../../raw/current/scripts/screens/redux/modsscreen.lua#L38-L43) [screens/redux/servercreationscreen.lua:58](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L58) [screens/redux/servercreationscreen.lua:85](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L85-L86) [screens/redux/servercreationscreen.lua:835](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L835-L845)
- **优先使用**　查某模组在哪个列表看 `KnownModIndex` 的 `client_only_mod` 分类，查谁能切换看行控件和宿主设置，查谁随世界保存看 `SetSlotEnabledServerMods`。[modindex.lua:164](../../../../raw/current/scripts/modindex.lua#L164-L181) [widgets/redux/modstab.lua:476](../../../../raw/current/scripts/widgets/redux/modstab.lua#L476) [shardsaveindex.lua:587](../../../../raw/current/scripts/shardsaveindex.lua#L587-L597)
- **重要副作用**　确认切换就会改动内存中的启用标记并触发前端脚本装卸。应用时按 `slotnum > -1` 分流到槽位保存或淡出重置。[widgets/redux/modstab.lua:974](../../../../raw/current/scripts/widgets/redux/modstab.lua#L974-L984) [widgets/redux/modstab.lua:1401](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1401-L1421)
- **修改边界**　收藏影响前端显示顺序。加载时另按模组优先级等排序。配置值、依赖确认与警告详见 [[reference/mechanisms/frontend/mod-configuration-warnings|模组配置保存、依赖与警告]]。[widgets/redux/modstab.lua:694](../../../../raw/current/scripts/widgets/redux/modstab.lua#L694-L729) [mods.lua:500](../../../../raw/current/scripts/mods.lua#L500-L524)

## 关键接口

### 从实际入口选文件

| 场景 | 构造与挂载 |
|---|---|
| 多人主菜单的「模组」 | `LOAD_FRONTEND` 显示主屏。PS4 有专用选择，其余非专服分支取 Redux，进入多人主菜单时构造 Redux 的 `MultiplayerMainScreen`。[gamelogic.lua:39](../../../../raw/current/scripts/gamelogic.lua#L39-L44) [gamelogic.lua:1191](../../../../raw/current/scripts/gamelogic.lua#L1191-L1195) [screens/redux/mainscreen.lua:16](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L16) [screens/redux/mainscreen.lua:216](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L216-L221) |
| 独立模组屏幕 | `MODS_ENABLED` 时插入按钮，`OnModsButton` 将导入的 Redux 屏幕类交给 `_FadeToScreen` 构造。它用 Redux 标签页，默认焦点交给该页。[screens/redux/multiplayermainscreen.lua:13](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L13) [screens/redux/multiplayermainscreen.lua:982](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L982-L985) [screens/redux/multiplayermainscreen.lua:903](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L903-L904) [screens/redux/multiplayermainscreen.lua:721](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L721-L726) [screens/redux/modsscreen.lua:1](../../../../raw/current/scripts/screens/redux/modsscreen.lua#L1) [screens/redux/modsscreen.lua:17](../../../../raw/current/scripts/screens/redux/modsscreen.lua#L17-L18) [screens/redux/modsscreen.lua:52](../../../../raw/current/scripts/screens/redux/modsscreen.lua#L52-L53) [languages/chinese_s.po:437230](../../../../raw/current/scripts/languages/chinese_s.po#L437230-L437232) |
| 语言选项中的模组链接 | Steam 且前屏名为 `MultiplayerMainScreen` 时可请求语言模组数据。列表构建成功后点击先访问 URL，`last_item` 为假才切到同一 Redux 模组屏幕。左右按钮都按该行起始下标计算这个标志。[screens/redux/optionsscreen.lua:17](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L17) [screens/redux/optionsscreen.lua:392](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L392-L393) [screens/redux/optionsscreen.lua:517](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L517-L518) [screens/redux/optionsscreen.lua:1346](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L1346-L1362) [screens/redux/optionsscreen.lua:1288](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L1288-L1292) [screens/redux/optionsscreen.lua:1298](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L1298-L1305) |
| 从已有存档开服 | 多人菜单先进入槽位屏幕。那里虽导入创建屏幕，实际列表构造的是 `ServerSaveSlot`，其接受输入走 `onclick`，已有槽在淡出回调中推入 Redux 创建屏幕。[screens/redux/multiplayermainscreen.lua:19](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L19) [screens/redux/multiplayermainscreen.lua:817](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L817-L830) [screens/redux/serverslotscreen.lua:6](../../../../raw/current/scripts/screens/redux/serverslotscreen.lua#L6-L7) [screens/redux/serverslotscreen.lua:264](../../../../raw/current/scripts/screens/redux/serverslotscreen.lua#L264-L275) [widgets/redux/serversaveslot.lua:1](../../../../raw/current/scripts/widgets/redux/serversaveslot.lua#L1) [widgets/redux/serversaveslot.lua:268](../../../../raw/current/scripts/widgets/redux/serversaveslot.lua#L268-L275) [widgets/redux/serversaveslot.lua:34](../../../../raw/current/scripts/widgets/redux/serversaveslot.lua#L34-L42) [screens/redux/servercreationscreen.lua:4](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L4) |

### 三个子页与焦点

`ModsTab` 是 Widget。构造时先缓存索引再更新模组信息。内部 `client` 和 `server` 共用 `mods_page`，`showcase` 单独构造 Redux `TopModsPanel`。独立入口默认选客户端，开服入口内部默认选服务器，整个开服屏幕初始化后仍先显示设置。[widgets/redux/modstab.lua:62](../../../../raw/current/scripts/widgets/redux/modstab.lua#L62-L78) [widgets/redux/modstab.lua:181](../../../../raw/current/scripts/widgets/redux/modstab.lua#L181-L217) [screens/redux/servercreationscreen.lua:108](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L108-L113)

`Subscreener` 切换时先隐藏各子页，再显示目标，更新焦点与活动键，最后调用选择回调。列表按上次所选模组名恢复详情，找不到时有行就取首行。过滤栏的焦点转发在有列表项时指向列表，否则留在过滤栏。[screens/redux/subscreener.lua:73](../../../../raw/current/scripts/screens/redux/subscreener.lua#L73-L96) [widgets/redux/modstab.lua:317](../../../../raw/current/scripts/widgets/redux/modstab.lua#L317-L353) [widgets/redux/modstab.lua:245](../../../../raw/current/scripts/widgets/redux/modstab.lua#L245-L253) [widgets/redux/modfilterbar.lua:19](../../../../raw/current/scripts/widgets/redux/modfilterbar.lua#L19-L27)

界面文字分别为「客户端模组」「服务器模组」「获取模组」。[languages/chinese_s.po:437945](../../../../raw/current/scripts/languages/chinese_s.po#L437945-L437947) [languages/chinese_s.po:438215](../../../../raw/current/scripts/languages/chinese_s.po#L438215-L438217) [languages/chinese_s.po:438225](../../../../raw/current/scripts/languages/chinese_s.po#L438225-L438227)

## 关键流程

### 从索引到可见行

1. **排序**　`UpdateModsOrder` 分别排序两张名称表。收藏在前，同组比较小写展示名去掉 `%W` 后拼原展示名的键。星标按钮写入 Profile 并刷新视图，顺序由后续排序重算。[widgets/redux/modstab.lua:694](../../../../raw/current/scripts/widgets/redux/modstab.lua#L694-L730) [widgets/redux/modstab.lua:1066](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1066-L1077) [playerprofile.lua:491](../../../../raw/current/scripts/playerprofile.lua#L491-L496)
2. **筛选**　`ModFilterBar` 绑定工坊／本地、已启用／已禁用和搜索。按钮状态以 `modfilter` 分类存入 Profile。恢复时先抑制逐项回调，最后合并刷新。按钮对应的条件在可见时才参与，所有参与条件都要通过。[widgets/redux/modstab.lua:225](../../../../raw/current/scripts/widgets/redux/modstab.lua#L225-L241) [widgets/redux/modfilterbar.lua:31](../../../../raw/current/scripts/widgets/redux/modfilterbar.lua#L31-L39) [widgets/redux/modfilterbar.lua:64](../../../../raw/current/scripts/widgets/redux/modfilterbar.lua#L64-L69) [widgets/redux/modfilterbar.lua:100](../../../../raw/current/scripts/widgets/redux/modfilterbar.lua#L100-L105) [playerprofile.lua:395](../../../../raw/current/scripts/playerprofile.lua#L395-L416) [widgets/redux/modfilterbar.lua:242](../../../../raw/current/scripts/widgets/redux/modfilterbar.lua#L242-L261)
3. **搜索**　输入变化触发 `RefreshModFilter`。查询串转大写、首尾处理后为空则放行，否则依次与大写目录名、展示名比较。匹配器去掉双方的 ASCII 空格，先查字面子串。未命中且处理后搜索串大于 3 字节时，再用原长度和少一字节的长度尝试 `do_search_subwords`，限制值均为 1。不要把长度当作汉字数。[输入与过滤](../../../../raw/current/scripts/widgets/redux/modfilterbar.lua#L117-L151) [共享匹配](../../../../raw/current/scripts/stringutil.lua#L625-L643) [widgets/redux/modstab.lua:951](../../../../raw/current/scripts/widgets/redux/modstab.lua#L951-L955)
4. **重建**　只有需要更新且未拖动列表时才继续重建普通行。此处按当前分类和本地模组存在性调整来源筛选，独立屏幕的服务器分类隐藏状态筛选。普通行保留原表 `index` 和过滤后 `widgetindex`。下载行在另一张表，数字索引先取普通行再接下载行。[widgets/redux/modstab.lua:752](../../../../raw/current/scripts/widgets/redux/modstab.lua#L752-L784) [widgets/redux/modstab.lua:791](../../../../raw/current/scripts/widgets/redux/modstab.lua#L791-L827) [widgets/redux/modstab.lua:15](../../../../raw/current/scripts/widgets/redux/modstab.lua#L15-L27) [widgets/redux/modstab.lua:907](../../../../raw/current/scripts/widgets/redux/modstab.lua#L907-L935)
5. **刷新下载**　`UpdateForWorkshop` 取得目录锁后更新索引、图标和两类下载信息。下载列表未变且未强制刷新，或正在拖动时，登录状态下会请求工坊查询，随后解锁返回。继续重建时会排除已在普通名称表中的下载项，并要求后续重排。[widgets/redux/modstab.lua:848](../../../../raw/current/scripts/widgets/redux/modstab.lua#L848-L877) [widgets/redux/modstab.lua:909](../../../../raw/current/scripts/widgets/redux/modstab.lua#L909-L941)

**限定搜索扩展的范围。** 旧版 [`ModFilterBar` 局部匹配器](../../../../raw/archive/build-27075228/scripts/widgets/redux/modfilterbar.lua#L115-L133) 已迁至 `stringutil.lua`，主程序加载后以全局 `search_match(search, str)` 调用。取旧局部函数的补丁会失效。若只改模组匹配，保留栏内的空串处理和其他过滤条件。替换全局实现还会影响皮肤、存档和商城搜索。[加载](../../../../raw/current/scripts/main.lua#L204) [皮肤](../../../../raw/current/scripts/widgets/redux/filterbar.lua#L208-L221) [存档](../../../../raw/current/scripts/widgets/redux/savefilterbar.lua#L109-L111) [商城](../../../../raw/current/scripts/screens/redux/purchasepackscreen.lua#L407-L420)

### 为什么服务器行能看却不能直接勾选

- 普通行才接入详情、切换和收藏回调。下载行转交专用控件。独立屏幕的服务器行调用 `SetModReadOnly(true)`，隐藏复选框和状态，详情改为「模组可被查看并配置。」。[widgets/redux/modstab.lua:366](../../../../raw/current/scripts/widgets/redux/modstab.lua#L366-L376) [widgets/redux/modstab.lua:463](../../../../raw/current/scripts/widgets/redux/modstab.lua#L463-L476) [widgets/redux/templates.lua:849](../../../../raw/current/scripts/widgets/redux/templates.lua#L849-L859) [widgets/redux/modstab.lua:1190](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1190-L1193) [languages/chinese_s.po:438315](../../../../raw/current/scripts/languages/chinese_s.po#L438315-L438317)
- 双击逻辑在客户端行或服务器可编辑时记录初次点击时间。但若行背景收到 `CONTROL_MENU_MISC_1` 释放，前面的控件和原处理器未消费且行数据存在，仍调用 `EnableCurrent`。该入口按当前分类和原表索引找模组，没有再次判断只读标志。改输入时须逐条检查，手柄实际路由尚未实测。[widgets/redux/modstab.lua:380](../../../../raw/current/scripts/widgets/redux/modstab.lua#L380-L392) [widgets/redux/modstab.lua:417](../../../../raw/current/scripts/widgets/redux/modstab.lua#L417-L429) [widgets/redux/modstab.lua:1020](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1020-L1034)
- 配置服务器时，客户端分类仍在菜单中。可操作的客户端行也用相同切换函数。开服保存收集的是服务器模组名单，`IsNotConsole()` 时按普通启用或强制启用判定，排除纯客户端模组。[widgets/redux/modstab.lua:184](../../../../raw/current/scripts/widgets/redux/modstab.lua#L184-L194) [modindex.lua:144](../../../../raw/current/scripts/modindex.lua#L144-L151) [mods.lua:197](../../../../raw/current/scripts/mods.lua#L197-L214)

### 切换、保存与撤销

| 阶段 | 状态变化和边界 |
|---|---|
| 切换确认 | 经依赖与重启分支到达 `OnConfirmEnable` 后，已启用的先卸载再禁用。未启用的先启用，再尝试前端加载并登记依赖。宿主有 `DirtyFromMods` 时收到槽号，独立屏幕置脏，开服屏幕另刷新模式、按钮和世界标签页。[widgets/redux/modstab.lua:1031](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1031-L1062) [widgets/redux/modstab.lua:974](../../../../raw/current/scripts/widgets/redux/modstab.lua#L974-L984) [widgets/redux/modstab.lua:1010](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1010-L1016) [screens/redux/modsscreen.lua:125](../../../../raw/current/scripts/screens/redux/modsscreen.lua#L125-L130) [screens/redux/servercreationscreen.lua:710](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L710-L716) |
| 前端脚本 | 模组存在时，`FrontendLoadMod` 读取主机配置，在临时搜索路径下尝试 `modservercreationmain.lua`、`modworldgenmain.lua`，随后恢复路径。初始化还检查兼容性及文件是否存在。卸载清理地图定制数据、依赖和前端资源。[mods.lua:374](../../../../raw/current/scripts/mods.lua#L374-L410) [mods.lua:550](../../../../raw/current/scripts/mods.lua#L550-L568) [mods.lua:413](../../../../raw/current/scripts/mods.lua#L413-L428) |
| 装载存档 | `SetDataOnTabs` 先给模组页设置槽。相同槽号直接返回，变化时卸载全部前端模组，再请求读取槽位并重新加载启用的服务器模组。空槽读取直接返回。现有 Master 先禁用服务器模组，再按记录启用并恢复配置。仅调用 `UpdateSaveSlot` 只更新标签页槽号。[screens/redux/servercreationscreen.lua:206](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L206-L213) [widgets/redux/modstab.lua:1553](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1553-L1582) [shardsaveindex.lua:621](../../../../raw/current/scripts/shardsaveindex.lua#L621-L625) [shardindex.lua:600](../../../../raw/current/scripts/shardindex.lua#L600-L613) [mods.lua:366](../../../../raw/current/scripts/mods.lua#L366-L371) |
| 独立屏幕应用 | `ModsScreen:Apply` 虽传入 `true`，`ModsTab:Apply()` 按槽号判断。两种宿主都先取消周期任务、请求保存索引和 Profile、禁用菜单。独立屏幕保留初始槽号 `-1`，淡出回调卸载图标，执行 `ForceAssetReset` 与 `SimReset`。[screens/redux/modsscreen.lua:174](../../../../raw/current/scripts/screens/redux/modsscreen.lua#L174-L176) [widgets/redux/modstab.lua:69](../../../../raw/current/scripts/widgets/redux/modstab.lua#L69) [widgets/redux/modstab.lua:1401](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1401-L1421) [modindex.lua:184](../../../../raw/current/scripts/modindex.lua#L184-L211) |
| 开服应用 | 创建流程进入 `onCreate` 后，有模组页则调用其应用。有槽号时调用槽位收集与保存。空槽暂存于 `enabled_mods_cache`，已有槽写入 Master 并标脏。创建屏幕再序列化 `GetSlotEnabledServerMods` 到 `cluster_info.mods_config`，交给启动调用。[screens/redux/servercreationscreen.lua:280](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L280-L284) [screens/redux/servercreationscreen.lua:325](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L325-L338) [widgets/redux/modstab.lua:1411](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1411-L1415) [shardsaveindex.lua:581](../../../../raw/current/scripts/shardsaveindex.lua#L581-L617) [shardindex.lua:618](../../../../raw/current/scripts/shardindex.lua#L618-L621) [screens/redux/servercreationscreen.lua:399](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L399) [screens/redux/servercreationscreen.lua:424](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L424-L429) |
| 取消 | 独立屏幕有修改先确认，清脏后走 `FadeBack`，其淡入结束回调调用标签页取消。开服屏幕在非空槽且脏时可选择保存再退出，此处 `SaveChanges` 直接收集服务器模组并保存槽位。退出时标签页取消会卸载前端模组并恢复缓存的 `savedata` 和 `modsettings`。别据此推断 Profile 或已写入的配置文件也撤销。[screens/redux/modsscreen.lua:141](../../../../raw/current/scripts/screens/redux/modsscreen.lua#L141-L169) [frontend.lua:1081](../../../../raw/current/scripts/frontend.lua#L1081-L1094) [screens/redux/servercreationscreen.lua:224](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L224-L225) [screens/redux/servercreationscreen.lua:731](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L731-L756) [screens/redux/servercreationscreen.lua:777](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L777-L782) [widgets/redux/modstab.lua:1391](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1391-L1397) [modindex.lua:1071](../../../../raw/current/scripts/modindex.lua#L1071-L1086) |

### 激活与销毁

两个 Redux 宿主都转发激活、失活和销毁。激活时先启动工坊刷新和顺序刷新，再恢复筛选。两个启动方法各取消旧任务、直接刷新一次并提交静态周期任务，周期参数分别为 `TUNING.MODS_QUERY_TIME` 和 `FRAMES * 2`。失活回调保存 Profile，打开上层弹窗不会由该回调停止轮询。[screens/redux/modsscreen.lua:179](../../../../raw/current/scripts/screens/redux/modsscreen.lua#L179-L198) [screens/redux/servercreationscreen.lua:151](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L151-L179) [widgets/redux/modstab.lua:642](../../../../raw/current/scripts/widgets/redux/modstab.lua#L642-L659) [widgets/redux/modstab.lua:1441](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1441-L1445) [widgets/redux/modstab.lua:1464](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1464-L1465) [frontend.lua:982](../../../../raw/current/scripts/frontend.lua#L982-L988)

`_CancelTasks` 处理这两个周期句柄。标签页在取消、应用或销毁时调用它。销毁还卸载并注销 `MODSCREEN_` 前缀的图标 Prefab。屏幕出栈会触发销毁，基类 `Screen:OnDestroy` 调用 `Kill`，递归清掉子控件并移除实例。[widgets/redux/modstab.lua:631](../../../../raw/current/scripts/widgets/redux/modstab.lua#L631-L639) [widgets/redux/modstab.lua:1391](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1391-L1404) [widgets/redux/modstab.lua:1426](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1426-L1429) [widgets/redux/modstab.lua:1324](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1324-L1331) [frontend.lua:1123](../../../../raw/current/scripts/frontend.lua#L1123-L1135) [widgets/screen.lua:20](../../../../raw/current/scripts/widgets/screen.lua#L20-L21) [widgets/widget.lua:325](../../../../raw/current/scripts/widgets/widget.lua#L325-L333)

## 典型接入

### 追踪「获取模组」为何停在加载状态

定位 `widgets/redux/topmodspanel.lua` 的 `OnStatsQueried`。标签页构造子页时即创建面板，构造器填入 9 个占位链接、发起 `QueryTopMods`，焦点转给网格。回调按第一参成功标志、第二参 JSON 文本处理。实例失效、请求失败、内容过短或解码未取得非空名称表时会提前返回。[widgets/redux/modstab.lua:4](../../../../raw/current/scripts/widgets/redux/modstab.lua#L4-L8) [widgets/redux/modstab.lua:196](../../../../raw/current/scripts/widgets/redux/modstab.lua#L196-L203) [widgets/redux/topmodspanel.lua:12](../../../../raw/current/scripts/widgets/redux/topmodspanel.lua#L12-L18) [widgets/redux/topmodspanel.lua:35](../../../../raw/current/scripts/widgets/redux/topmodspanel.lua#L35-L36) [widgets/redux/topmodspanel.lua:62](../../../../raw/current/scripts/widgets/redux/topmodspanel.lua#L62-L75) [widgets/redux/topmodspanel.lua:89](../../../../raw/current/scripts/widgets/redux/topmodspanel.lua#L89-L101)

先核实实际回包长度和名称表是否为连续数组，再看链接表。取样要求不重复，若数组长度为 1 至 8，就无法凑足 9 个不同下标。正常取得标题后才更新文字，有对应 URL 才绑定点击。扩展面板时保留实例有效性检查，并为短列表设置取样上限。[widgets/redux/topmodspanel.lua:78](../../../../raw/current/scripts/widgets/redux/topmodspanel.lua#L78-L86) [widgets/redux/topmodspanel.lua:101](../../../../raw/current/scripts/widgets/redux/topmodspanel.lua#L101-L114)

## 常见陷阱与限制

- **切页没有重算筛选**　`_SetModsList` 先把 `currentmodtype` 设为传入值，再与同一个值比较。该处条件无法因普通分类切换而成立。排查时分开观察列表换表、`UpdateModsOrder` 实际重建与激活时的 `RefreshFilterState`。[widgets/redux/modstab.lua:301](../../../../raw/current/scripts/widgets/redux/modstab.lua#L301-L314) [widgets/redux/modstab.lua:334](../../../../raw/current/scripts/widgets/redux/modstab.lua#L334-L350) [widgets/redux/modstab.lua:761](../../../../raw/current/scripts/widgets/redux/modstab.lua#L761-L783) [widgets/redux/modstab.lua:1441](../../../../raw/current/scripts/widgets/redux/modstab.lua#L1441-L1444)
- **改旧屏幕看不到效果**　旧主屏确有自己的多人菜单调用链。旧多人菜单的模组按钮推入旧 `ModsScreen`，其内部自建推荐区，用 `QueryStats` 查询，`EnableCurrent` 只在客户端分类赋模组名。前述 Redux 启动分支没有经过这条链。[screens/mainscreen.lua:16](../../../../raw/current/scripts/screens/mainscreen.lua#L16) [screens/mainscreen.lua:211](../../../../raw/current/scripts/screens/mainscreen.lua#L211) [screens/multiplayermainscreen.lua:26](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L26) [screens/multiplayermainscreen.lua:604](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L604-L611) [screens/modsscreen.lua:55](../../../../raw/current/scripts/screens/modsscreen.lua#L55) [screens/modsscreen.lua:236](../../../../raw/current/scripts/screens/modsscreen.lua#L236-L240) [screens/modsscreen.lua:428](../../../../raw/current/scripts/screens/modsscreen.lua#L428-L434) [screens/modsscreen.lua:1190](../../../../raw/current/scripts/screens/modsscreen.lua#L1190-L1206)
- **旧推荐面板的实际宿主**　旧多人菜单的开服回调构造旧创建屏幕。后者分开挂载旧 `ModsTab` 和旧 `TopModsPanel` 并相互设置引用。推荐面板用 `QueryStats`，显示启动更新，隐藏先改运动状态，退回后停止更新并隐藏。旧标签页的应用分支调用 `SaveGameIndex`，与上文的分片索引路径不同。[screens/multiplayermainscreen.lua:34](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L34) [screens/multiplayermainscreen.lua:484](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L484-L493) [screens/servercreationscreen.lua:11](../../../../raw/current/scripts/screens/servercreationscreen.lua#L11-L12) [screens/servercreationscreen.lua:91](../../../../raw/current/scripts/screens/servercreationscreen.lua#L91) [screens/servercreationscreen.lua:838](../../../../raw/current/scripts/screens/servercreationscreen.lua#L838-L845) [widgets/modstab.lua:976](../../../../raw/current/scripts/widgets/modstab.lua#L976-L979) [screens/servercreationscreen.lua:1077](../../../../raw/current/scripts/screens/servercreationscreen.lua#L1077-L1083) [screens/servercreationscreen.lua:1032](../../../../raw/current/scripts/screens/servercreationscreen.lua#L1032-L1033) [widgets/topmodspanel.lua:76](../../../../raw/current/scripts/widgets/topmodspanel.lua#L76-L82) [widgets/topmodspanel.lua:104](../../../../raw/current/scripts/widgets/topmodspanel.lua#L104-L131) [widgets/modstab.lua:993](../../../../raw/current/scripts/widgets/modstab.lua#L993-L1002)

## 验证记录

- 2026-12-12，Steam build 26797476。静态核对主菜单、语言选项和开服挂载，列表、推荐、启停、退出与槽位交接。旧版范围为本版 Lua 的直接引用与上述构造路径。
- 未覆盖外部模组动态替换、引擎工坊响应、手柄实际焦点分派与启动后的服务器进程。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：按本轮 Update 报告与预检稿合入（正文修订与引用文件迁移；ui-32、script-125）；未运行游戏。

返回 [[index/reference/mechanisms/frontend/index|前端界面]]。
