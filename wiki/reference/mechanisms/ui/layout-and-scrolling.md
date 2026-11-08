---
title: 网格布局、分页列表与裁剪滚动
created: 2026-12-12
updated: 2026-12-12
type: mechanism
summary: 按控件复用方式选择列表，排查筛选后残留旧行、滚动定位和焦点错位，并区分几种可变尺寸背景。
aliases: [Grid, PagedList, ScrollableList, TrueScrollArea, TrueScrollList, ScrollingGrid, NineSlice, ThreeSlice, TileBG, Panel, 滚动后点错行, 滚动列表残留旧数据]
tags: [mechanism, ui]
dst_build: "steam-buildid:26797476"
sources:
  - screens/modconfigurationscreen.lua
  - screens/redux/feedbackscreen.lua
  - screens/redux/scrapbookscreen.lua
  - screens/redux/serverlistingscreen.lua
  - widgets/controls.lua
  - widgets/crafting.lua
  - widgets/grid.lua
  - widgets/nineslice.lua
  - widgets/pagedlist.lua
  - widgets/panel.lua
  - widgets/redux/craftingmenu_pinslot.lua
  - widgets/redux/templates.lua
  - widgets/scrollablelist.lua
  - widgets/threeslice.lua
  - widgets/tilebg.lua
  - widgets/truescrollarea.lua
  - widgets/truescrolllist.lua
  - widgets/widget.lua
reliability: verified
validation: source-reviewed
status: active
---

# 网格布局、分页列表与裁剪滚动

## 快速判断

- 客户端已有整页内容，只需在窗口内移动，选 `TrueScrollArea`。若数据量大且每行布局相同，先看 Redux `TEMPLATES.ScrollingGrid` 怎样用固定数量的控件展示不同记录。[widgets/truescrollarea.lua:26-36](../../../../raw/current/scripts/widgets/truescrollarea.lua#L26-L36) [widgets/redux/templates.lua:1981-1999](../../../../raw/current/scripts/widgets/redux/templates.lua#L1981-L1999) [widgets/truescrolllist.lua:445-453](../../../../raw/current/scripts/widgets/truescrolllist.lua#L445-L453)
- 区分「格子里换控件」与「同一格换数据」。`Grid:AddItem` 替换时杀掉旧控件，`TrueScrollList:RefreshView` 则对所有预建控件重新调用更新函数，数据可为空。[widgets/grid.lua:139-156](../../../../raw/current/scripts/widgets/grid.lua#L139-L156) [widgets/truescrolllist.lua:445-461](../../../../raw/current/scripts/widgets/truescrolllist.lua#L445-L461)
- 确认滚动单位。`TrueScrollList` 从第 1 行起算，`TrueScrollArea` 从纵向偏移 0 起算，`ScrollableList` 操作跳过的项目数。切换列表实现时不要沿用同一组滚动参数。[widgets/truescrolllist.lua:69-71](../../../../raw/current/scripts/widgets/truescrolllist.lua#L69-L71) [widgets/truescrollarea.lua:33-36](../../../../raw/current/scripts/widgets/truescrollarea.lua#L33-L36) [widgets/scrollablelist.lua:250-261](../../../../raw/current/scripts/widgets/scrollablelist.lua#L250-L261) [widgets/scrollablelist.lua:289-302](../../../../raw/current/scripts/widgets/scrollablelist.lua#L289-L302)

## 关键接口

### 固定网格和翻页

`Grid:FillGrid` 用项目数除列数向上取整，启用自然排列后重新初始化。初始化的 `Clear` 会杀掉坐标表中的控件。`AddItem(widget, c, r)` 以列、行为参数，以行、列存储，超过任一上界会退出。自然排列下第一个格子位于原点，横向用列号减一，纵向用一减行号，各乘对应间距。[widgets/grid.lua:200-204](../../../../raw/current/scripts/widgets/grid.lua#L200-L204) [widgets/grid.lua:19-26](../../../../raw/current/scripts/widgets/grid.lua#L19-L26) [widgets/grid.lua:42-48](../../../../raw/current/scripts/widgets/grid.lua#L42-L48) [widgets/grid.lua:139-156](../../../../raw/current/scripts/widgets/grid.lua#L139-L156) [widgets/grid.lua:164-170](../../../../raw/current/scripts/widgets/grid.lua#L164-L170)

加入格子后 `DoFocusHookups` 清除原方向并查相邻格，横纵循环各自控制是否连接对边。中间空格不会自动跨过去找更远的控件。要接外部方向，留意后续加项会重做连接。[widgets/grid.lua:51-75](../../../../raw/current/scripts/widgets/grid.lua#L51-L75) [widgets/grid.lua:153-155](../../../../raw/current/scripts/widgets/grid.lua#L153-L155)

`PagedList` 接受固定槽位和更新函数，槽位数决定每页容量。建议传非空槽位数组。换数据时页数至少为一，通过 `ChangePage(0)` 把当前页限制在范围内。刷新时即使末页缺项也会以 `nil` 调更新函数，再对槽位调用 `Show`，因此应清空槽位内部的显示内容。全快照 Lua 按 `PagedList` 和 `widgets/pagedlist` 检索，未确认外部构造入口，此处只描述模块。[widgets/pagedlist.lua:17-32](../../../../raw/current/scripts/widgets/pagedlist.lua#L17-L32) [widgets/pagedlist.lua:56-59](../../../../raw/current/scripts/widgets/pagedlist.lua#L56-L59) [widgets/pagedlist.lua:68-83](../../../../raw/current/scripts/widgets/pagedlist.lua#L68-L83) [widgets/pagedlist.lua:118-133](../../../../raw/current/scripts/widgets/pagedlist.lua#L118-L133)

### 直接管理列表项还是回填固定槽位

`ScrollableList` 既能接控件数组，也能接数据和固定槽位。模组配置屏在选项面板上挂空表，随后用 `SetList(self.optionwidgets)` 交给列表管理。[screens/modconfigurationscreen.lua:89](../../../../raw/current/scripts/screens/modconfigurationscreen.lua#L89) [screens/modconfigurationscreen.lua:161](../../../../raw/current/scripts/screens/modconfigurationscreen.lua#L161) [widgets/scrollablelist.lua:36](../../../../raw/current/scripts/widgets/scrollablelist.lua#L36) [widgets/scrollablelist.lua:57-63](../../../../raw/current/scripts/widgets/scrollablelist.lua#L57-L63)

| 场景 | 生命周期和回调 |
|---|---|
| `SetList(list, keepitems, scrollto, keeprelativefocusindex)` | 只有 `keepitems` 为假值且 `updatefn` 与 `static_widgets` 都为空时，才在这里逐个杀旧项并将新项挂为子控件。替换后按参数滚动、重算步长和焦点，可保留相对焦点索引，最后刷新。[widgets/scrollablelist.lua:530-553](../../../../raw/current/scripts/widgets/scrollablelist.lua#L530-L553) |
| 静态槽位 | 可见项按 `updatefn(widget, data, i)` 回填。数据少于槽位时，默认多余项隐藏。启用 `always_show_static_widgets` 则该分支以两个实参重新回填，空槽收到 `nil`，不能依赖第三参一直存在。[widgets/scrollablelist.lua:297-313](../../../../raw/current/scripts/widgets/scrollablelist.lua#L297-L313) [widgets/scrollablelist.lua:336-350](../../../../raw/current/scripts/widgets/scrollablelist.lua#L336-L350) |
| 滚动到边界 | 基类未消费时，按下且焦点和滚动条可见条件成立，或按下并强制转发，可处理前后滚动。`Scroll` 夹住偏移，仍刷新并调用已配置的 `onscrollcb`，返回值才表示偏移是否改变。[widgets/scrollablelist.lua:232-245](../../../../raw/current/scripts/widgets/scrollablelist.lua#L232-L245) [widgets/scrollablelist.lua:250-261](../../../../raw/current/scripts/widgets/scrollablelist.lua#L250-L261) [widgets/scrollablelist.lua:276-281](../../../../raw/current/scripts/widgets/scrollablelist.lua#L276-L281) |

## 关键流程

### Redux 服务器列表换数据后为什么点到旧行

1. 宿主在 `grid_root` 挂单列 `ScrollingGrid`，分开提供造行函数 `ScrollWidgetsCtor` 和更新函数 `UpdateServerListWidget`。模板按可见行数再加两行准备控件，用 `Grid` 排列并承接焦点。下面的计算中，列数与行高来自模板传给列表的构造回调返回值。[screens/redux/serverlistingscreen.lua:1325-1339](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L1325-L1339) [widgets/redux/templates.lua:1981-1999](../../../../raw/current/scripts/widgets/redux/templates.lua#L1981-L1999) [widgets/redux/templates.lua:2011-2015](../../../../raw/current/scripts/widgets/redux/templates.lua#L2011-L2015)
2. 模板传的是 `opts.scroll_context`。服务器页在参数里写的是 `context`，不能把它当成必然传到回调的表。`TrueScrollList` 对缺失上下文另建空表，把 `list_root` 放在裁剪根下，构造末尾先 `SetItemsData(nil)` 并启动更新，模板随后再喂初始数据。更新函数须能在外层列表字段赋值完成前处理空槽。[widgets/redux/templates.lua:2023-2039](../../../../raw/current/scripts/widgets/redux/templates.lua#L2023-L2039) [widgets/truescrolllist.lua:23-32](../../../../raw/current/scripts/widgets/truescrolllist.lua#L23-L32) [widgets/truescrolllist.lua:43-44](../../../../raw/current/scripts/widgets/truescrolllist.lua#L43-L44) [widgets/truescrolllist.lua:53-61](../../../../raw/current/scripts/widgets/truescrolllist.lua#L53-L61) [widgets/truescrolllist.lua:91-95](../../../../raw/current/scripts/widgets/truescrolllist.lua#L91-L95)
3. 搜索开始时服务器页清空展示表并重设列表，刷新时再次交入 `viewed_servers`。`SetItemsData` 重算总行数和末行位置，后者为总行数减可见行数再加 `end_offset`，最低为 1。列表持有焦点且新表非空、原焦点索引失效时尝试聚焦首个控件。换数据本身不会无条件回顶。[screens/redux/serverlistingscreen.lua:902-908](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L902-L908) [screens/redux/serverlistingscreen.lua:1807](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L1807) [widgets/truescrolllist.lua:275-288](../../../../raw/current/scripts/widgets/truescrolllist.lua#L275-L288)
4. `RefreshView` 取当前行位置整数部分，减一后乘列数得到起始偏移。第 `i` 个控件收到 `context, widget, items[偏移+i], 偏移+i`。小数部分乘行高作为整棵列表根的纵向偏移，最后要求前端更新悬停焦点。[widgets/truescrolllist.lua:438-453](../../../../raw/current/scripts/widgets/truescrolllist.lua#L438-L453) [widgets/truescrolllist.lua:464-475](../../../../raw/current/scripts/widgets/truescrolllist.lua#L464-L475)
5. 服务器行先把数据交给名称过滤入口。有控件但数据为空时重置显示索引、清文字、隐图标、禁用行和光标。有数据时重新启用并分写展示索引与 `serverdata.actualindex`。点击结束读取行上最新的 `unfiltered_index`。照此接入时避免把造行时的编号闭包当成数据身份。[screens/redux/serverlistingscreen.lua:1159-1174](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L1159-L1174) [screens/redux/serverlistingscreen.lua:1183-1194](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L1183-L1194) [screens/redux/serverlistingscreen.lua:1025-1032](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L1025-L1032)

### 滚动、焦点和拖动的分工

- 服务器行获焦时把自身报给 `OnWidgetFocus`。列表按控件引用确定池内序号与行，传入非池内对象会触发断言。上下移动先尝试列表逻辑，基类移动后落入空数据项会尝试把焦点还给原控件。[screens/redux/serverlistingscreen.lua:1025](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L1025) [widgets/truescrolllist.lua:400-410](../../../../raw/current/scripts/widgets/truescrolllist.lua#L400-L410) [widgets/truescrolllist.lua:536-558](../../../../raw/current/scripts/widgets/truescrolllist.lua#L536-L558)
- 基类未处理且按下时，还需列表有焦点或自定义检查通过，并且滚动条可见，才处理解析后的滚动键。手柄连接时步长减半。`Scroll` 只加目标位置，逐帧更新负责向目标靠近、限制边界并按变化刷新。`ResetScroll` 同步回顶，`ScrollToDataIndex` 按目标行减可见行数再加一并限制范围。[widgets/truescrolllist.lua:619-640](../../../../raw/current/scripts/widgets/truescrolllist.lua#L619-L640) [widgets/truescrolllist.lua:357-367](../../../../raw/current/scripts/widgets/truescrolllist.lua#L357-L367) [widgets/truescrolllist.lua:327-345](../../../../raw/current/scripts/widgets/truescrolllist.lua#L327-L345) [widgets/truescrolllist.lua:351-354](../../../../raw/current/scripts/widgets/truescrolllist.lua#L351-L354)
- 拖动标记按下时锁定前端焦点，按住驱动拖动，正常点击结束清拖动标记、解锁并刷新。一般 `Widget:Kill` 负责停更、销毁子树和移除实例。自定义中途关闭路径时应另查焦点锁释放，不能只验证正常松开。[widgets/truescrolllist.lua:225-239](../../../../raw/current/scripts/widgets/truescrolllist.lua#L225-L239) [widgets/widget.lua:325-333](../../../../raw/current/scripts/widgets/widget.lua#L325-L333)

## 典型接入

### 图鉴长内容整体滚动

图鉴把排好的 `sub_root`、起点偏移和内容尺寸交给 `TrueScrollArea`，由页面挂载并转发焦点。有依赖按钮时继续把区域焦点转给首个按钮。区域把 `context.widget` 放入裁剪根，最大偏移按内容高度减裁剪高度并取非负值。[screens/redux/scrapbookscreen.lua:2231-2247](../../../../raw/current/scripts/screens/redux/scrapbookscreen.lua#L2231-L2247) [widgets/truescrollarea.lua:26-36](../../../../raw/current/scripts/widgets/truescrollarea.lua#L26-L36) [widgets/truescrollarea.lua:45-50](../../../../raw/current/scripts/widgets/truescrollarea.lua#L45-L50)

`OnControl` 的滚动分支要求按下、有焦点且滚动条可见。`OnUpdate` 混合当前值和目标值，越界时同步修正两者，位置变化超过阈值才刷新。刷新按 `offset.y + current_scroll_pos` 移动整个内容，并按可滚动性显隐滚动条。换了长文后若底部不可达，先查传入高度与建立区域时的末端值，`ResetScroll` 只归零并刷新。[widgets/truescrollarea.lua:236-257](../../../../raw/current/scripts/widgets/truescrollarea.lua#L236-L257) [widgets/truescrollarea.lua:165-198](../../../../raw/current/scripts/widgets/truescrollarea.lua#L165-L198) [widgets/truescrollarea.lua:218-232](../../../../raw/current/scripts/widgets/truescrollarea.lua#L218-L232)

### 可变尺寸的背景怎么选

| 需求 | 控件、实际宿主和重排边界 |
|---|---|
| 带装饰的窗口 | Redux `CurlyWindow` 用 `NineSlice`，加顶饰和底饰并限制尺寸，再 `SetSize`。该方法调中央块大小、重算各元素尺寸与位置。`SetScale` 按各轴是否参与拉伸分别处理。[widgets/redux/templates.lua:1732-1745](../../../../raw/current/scripts/widgets/redux/templates.lua#L1732-L1745) [widgets/nineslice.lua:145-166](../../../../raw/current/scripts/widgets/nineslice.lua#L145-L166) |
| 指定图集区和九切坐标 | 反馈屏的文本框背景用 `Panel`，设九切坐标、边框缩放和外尺寸。控件底层用实体的 `AddNineSlice`，`SetSize` 向模型传尺寸。[screens/redux/feedbackscreen.lua:95-104](../../../../raw/current/scripts/screens/redux/feedbackscreen.lua#L95-L104) [screens/redux/feedbackscreen.lua:191](../../../../raw/current/scripts/screens/redux/feedbackscreen.lua#L191) [widgets/panel.lua:10-21](../../../../raw/current/scripts/widgets/panel.lua#L10-L21) [widgets/panel.lua:145-153](../../../../raw/current/scripts/widgets/panel.lua#L145-L153) |
| 两端固定、中间重复 | `ThreeSlice:Flow` 按目标宽或高扣去两端。制作固定槽弹层改用 `ManualFlow`，以材料数和宽度上限的较小值指定横向填充块数。两入口都会先清掉 `parts` 里的旧块。[widgets/threeslice.lua:37-54](../../../../raw/current/scripts/widgets/threeslice.lua#L37-L54) [widgets/threeslice.lua:117-145](../../../../raw/current/scripts/widgets/threeslice.lua#L117-L145) [widgets/redux/craftingmenu_pinslot.lua:343](../../../../raw/current/scripts/widgets/redux/craftingmenu_pinslot.lua#L343) [widgets/redux/craftingmenu_pinslot.lua:316](../../../../raw/current/scripts/widgets/redux/craftingmenu_pinslot.lua#L316) |
| 每个槽位有独立位置 | 旧 `Crafting` 根据方向设分隔图再 `TileBG:SetNumTiles`。普通横向布局按 `GetSlotPos` 放制作槽。当前 HUD 的制作菜单另挂 Redux 类，旧布局不能直接推到新菜单。[widgets/crafting.lua:19](../../../../raw/current/scripts/widgets/crafting.lua#L19) [widgets/crafting.lua:102-114](../../../../raw/current/scripts/widgets/crafting.lua#L102-L114) [widgets/tilebg.lua:22-23](../../../../raw/current/scripts/widgets/tilebg.lua#L22-L23) [widgets/controls.lua:15-16](../../../../raw/current/scripts/widgets/controls.lua#L15-L16) [widgets/controls.lua:301-304](../../../../raw/current/scripts/widgets/controls.lua#L301-L304) |

## 常见陷阱与限制

- `TileBG` 重设格数会先 `KillAllChildren`，再建端图、格图和需要的分隔图。要跨重排保留的交互控件宜挂在背景的同级。[widgets/tilebg.lua:44-64](../../../../raw/current/scripts/widgets/tilebg.lua#L44-L64)
- `TrueScrollList` 的整行索引与 `TrueScrollArea` 的尺寸偏移用途不同。只移动画面时也要检查旧焦点项是否仍有数据，不能从滚动条位置反推当前选中的业务条目。[widgets/truescrolllist.lua:282-288](../../../../raw/current/scripts/widgets/truescrolllist.lua#L282-L288) [widgets/truescrollarea.lua:218-230](../../../../raw/current/scripts/widgets/truescrollarea.lua#L218-L230)

## 验证记录

- 2026-12-12 按 Steam build 26797476 审阅控件布局与释放、列表换表和焦点、服务器行与图鉴区域、背景重排。
- 未核引擎裁剪、拖动中途强制销毁、所有平台焦点路径和旧分页类的运行可达性。
- 未运行游戏。

服务器侧栏与旧版行光标见 [[reference/mechanisms/ui/selection-controls|按钮、旋转器、单选组与标签页的选择回调]]。换装网格的造格与回填见 [[reference/mechanisms/ui/templates-and-media|两套界面模板、物品图标与加载和媒体控件]]。

返回 [[index/reference/mechanisms/ui/screens-and-panels-index|界面控件、聊天与弹窗]]。
