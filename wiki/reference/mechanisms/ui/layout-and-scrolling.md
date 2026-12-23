---
title: 网格布局、分页列表与裁剪滚动
created: 2026-12-12
updated: "2026-12-20"
type: mechanism
summary: 按控件复用方式选择列表，排查筛选后残留旧行、滚动定位和焦点错位，并区分几种可变尺寸背景。
aliases: [Grid, PagedList, ScrollableList, TrueScrollArea, TrueScrollList, ScrollingGrid, NineSlice, ThreeSlice, TileBG, Panel, 滚动后点错行, 滚动列表残留旧数据]
tags: [mechanism, ui]
dst_build: "steam-buildid:27519578"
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
  - screens/redux/purchasepackscreen.lua
  - widgets/redux/purchasewidget.lua
reliability: verified
validation: source-reviewed
status: active
---

# 网格布局、分页列表与裁剪滚动

## 快速判断

- 客户端已有整页内容，只需在窗口内移动，选 `TrueScrollArea`。若数据量大且每行布局相同，先看 Redux `TEMPLATES.ScrollingGrid` 怎样用固定数量的控件展示不同记录。[widgets/truescrollarea.lua:26-36](../../../../raw/current/scripts/widgets/truescrollarea.lua#L26-L36) [widgets/redux/templates.lua:2006-2024](../../../../raw/current/scripts/widgets/redux/templates.lua#L2006-L2024) [widgets/truescrolllist.lua:456-464](../../../../raw/current/scripts/widgets/truescrolllist.lua#L456-L464)
- 区分「格子里换控件」与「同一格换数据」。`Grid:AddItem` 替换时杀掉旧控件，`TrueScrollList:RefreshView` 则对所有预建控件重新调用更新函数，数据可为空。[widgets/grid.lua:139-156](../../../../raw/current/scripts/widgets/grid.lua#L139-L156) [widgets/truescrolllist.lua:456-472](../../../../raw/current/scripts/widgets/truescrolllist.lua#L456-L472)
- 确认滚动单位。`TrueScrollList` 按行计算，起点 `start_pos` 默认为 1，可设首部留白，`TrueScrollArea` 从纵向偏移 0 起算，`ScrollableList` 操作跳过的项目数。切换列表实现时不要沿用同一组滚动参数。[widgets/truescrolllist.lua:71-75](../../../../raw/current/scripts/widgets/truescrolllist.lua#L71-L75) [widgets/truescrollarea.lua:33-36](../../../../raw/current/scripts/widgets/truescrollarea.lua#L33-L36) [widgets/scrollablelist.lua:250-261](../../../../raw/current/scripts/widgets/scrollablelist.lua#L250-L261) [widgets/scrollablelist.lua:289-302](../../../../raw/current/scripts/widgets/scrollablelist.lua#L289-L302)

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

1. 宿主在 `grid_root` 挂单列 `ScrollingGrid`，分开提供造行函数 `ScrollWidgetsCtor` 和更新函数 `UpdateServerListWidget`。模板按可见行数再加两行准备控件，用 `Grid` 排列并承接焦点。下面的计算中，列数与行高来自模板传给列表的构造回调返回值。[screens/redux/serverlistingscreen.lua:1325-1339](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L1325-L1339) [widgets/redux/templates.lua:2006-2024](../../../../raw/current/scripts/widgets/redux/templates.lua#L2006-L2024) [widgets/redux/templates.lua:2036-2040](../../../../raw/current/scripts/widgets/redux/templates.lua#L2036-L2040)
2. 模板传的是 `opts.scroll_context`。服务器页在参数里写的是 `context`，不能把它当成必然传到回调的表。`TrueScrollList` 对缺失上下文另建空表，把 `list_root` 放在裁剪根下，构造末尾先 `SetItemsData(nil)` 并启动更新，模板随后才交初始数据。若 `start_padding` 或 `end_padding` 任一大于零，模板会在交数据前把两端的留白量（缺省为 0）各除以 `widget_height`，按行传给 `SetScrollPadding`。服务器页没有传这两个选项。更新函数须能在外层列表字段赋值完成前处理空槽。[widgets/redux/templates.lua:2048-2070](../../../../raw/current/scripts/widgets/redux/templates.lua#L2048-L2070) [widgets/truescrolllist.lua:23-32](../../../../raw/current/scripts/widgets/truescrolllist.lua#L23-L32) [widgets/truescrolllist.lua:45-46](../../../../raw/current/scripts/widgets/truescrolllist.lua#L45-L46) [widgets/truescrolllist.lua:55-63](../../../../raw/current/scripts/widgets/truescrolllist.lua#L55-L63) [widgets/truescrolllist.lua:95-99](../../../../raw/current/scripts/widgets/truescrolllist.lua#L95-L99)
3. 搜索开始时服务器页清空展示表并重设列表，刷新时再次交入 `viewed_servers`。`SetItemsData` 按项数除以列数向上取整，至少算一行。终点 `end_pos` 为总行数减可见行数，再加 `end_offset` 和 `end_scroll_offset`，最低为 `start_pos`。列表持有焦点且新表非空、原焦点索引失效时尝试聚焦首个控件。换数据本身不会无条件回顶。[screens/redux/serverlistingscreen.lua:902-908](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L902-L908) [screens/redux/serverlistingscreen.lua:1807](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L1807) [widgets/truescrolllist.lua:286-299](../../../../raw/current/scripts/widgets/truescrolllist.lua#L286-L299)
4. `RefreshView` 把当前行位置向下取整，减一后乘列数得到起始偏移。第 `i` 个控件收到 `context, widget, items[偏移+i], 偏移+i`。小数部分乘行高作为整棵列表根的纵向偏移，最后要求前端更新悬停焦点。[widgets/truescrolllist.lua:449-464](../../../../raw/current/scripts/widgets/truescrolllist.lua#L449-L464) [widgets/truescrolllist.lua:475-486](../../../../raw/current/scripts/widgets/truescrolllist.lua#L475-L486)
5. 服务器行先把数据交给名称过滤入口。有控件但数据为空时重置显示索引、清文字、隐图标、禁用行和光标。有数据时重新启用并分写展示索引与 `serverdata.actualindex`。点击结束读取行上最新的 `unfiltered_index`。照此接入时避免把造行时的编号闭包当成数据身份。[screens/redux/serverlistingscreen.lua:1159-1174](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L1159-L1174) [screens/redux/serverlistingscreen.lua:1183-1194](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L1183-L1194) [screens/redux/serverlistingscreen.lua:1025-1032](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L1025-L1032)

**带留白的两列网格**。直接调用 `SetScrollPadding(start_pad_rows, end_pad_rows)` 会把起点、当前位置和目标位置一起设为 `1 - start_pad_rows`，尾部留白存入 `end_scroll_offset`。再调 `SetItemsData` 才会重算终点。商城网格两端各留 30，行高 166，回顶时起点为 `1 - 30/166`。两列的起始偏移是 −2，前两次回填的索引为 −1、0，普通数组在这两处都取到 `nil`。商品卡隐藏内容并禁用。选中角色后另插入的 `{is_blank=true}` 占位格仍可启用，两种空位要分开处理。[widgets/truescrolllist.lua:102-107](../../../../raw/current/scripts/widgets/truescrolllist.lua#L102-L107) [screens/redux/purchasepackscreen.lua:780-805](../../../../raw/current/scripts/screens/redux/purchasepackscreen.lua#L780-L805) [screens/redux/purchasepackscreen.lua:1041-1051](../../../../raw/current/scripts/screens/redux/purchasepackscreen.lua#L1041-L1051) [widgets/redux/purchasewidget.lua:157-169](../../../../raw/current/scripts/widgets/redux/purchasewidget.lua#L157-L169)

### 滚动、焦点和拖动的分工

- 服务器行获焦时把自身报给 `OnWidgetFocus`。列表按控件引用确定池内序号与行，传入非池内对象会触发断言。上下移动先尝试列表逻辑，基类移动后落入空数据项会尝试把焦点还给原控件。[screens/redux/serverlistingscreen.lua:1025](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L1025) [widgets/truescrolllist.lua:411-421](../../../../raw/current/scripts/widgets/truescrolllist.lua#L411-L421) [widgets/truescrolllist.lua:547-569](../../../../raw/current/scripts/widgets/truescrolllist.lua#L547-L569)
- 基类未处理且按下时，还需列表有焦点或自定义检查通过，并且滚动条可见，才处理解析后的滚动键。手柄连接时步长减半。`Scroll` 只加目标位置，逐帧更新负责向目标靠近、限制边界并按变化刷新。`ResetScroll` 同步回到 `start_pos`，`ScrollToDataIndex` 按目标行减可见行数再加一，限制在 `start_pos` 到 `end_pos` 之间。直接调 `ScrollToScrollPos` 则先按传入值刷新，不立即限界。[widgets/truescrolllist.lua:381-385](../../../../raw/current/scripts/widgets/truescrolllist.lua#L381-L385) [widgets/truescrolllist.lua:630-651](../../../../raw/current/scripts/widgets/truescrolllist.lua#L630-L651) [widgets/truescrolllist.lua:368-378](../../../../raw/current/scripts/widgets/truescrolllist.lua#L368-L378) [widgets/truescrolllist.lua:338-356](../../../../raw/current/scripts/widgets/truescrolllist.lua#L338-L356) [widgets/truescrolllist.lua:362-365](../../../../raw/current/scripts/widgets/truescrolllist.lua#L362-L365)
- 拖动标记按下时锁定前端焦点，按住驱动拖动，正常点击结束清拖动标记、解锁并刷新。拖动按 `end_pos - start_pos` 的跨度从终点反推位置。定制滚动条先用 `CanScroll()` 检查跨度是否为正，再取 `GetPositionScale()`，避免除以零。[widgets/truescrolllist.lua:256-277](../../../../raw/current/scripts/widgets/truescrolllist.lua#L256-L277) [widgets/truescrolllist.lua:424-430](../../../../raw/current/scripts/widgets/truescrolllist.lua#L424-L430) 一般 `Widget:Kill` 负责停更、销毁子树和移除实例。自定义中途关闭路径时应另查焦点锁释放，不能只验证正常松开。[widgets/truescrolllist.lua:236-250](../../../../raw/current/scripts/widgets/truescrolllist.lua#L236-L250) [widgets/widget.lua:325-333](../../../../raw/current/scripts/widgets/widget.lua#L325-L333)

## 典型接入

### 图鉴长内容整体滚动

图鉴把排好的 `sub_root`、起点偏移和内容尺寸交给 `TrueScrollArea`，由页面挂载并转发焦点。有依赖按钮时继续把区域焦点转给首个按钮。区域把 `context.widget` 放入裁剪根，最大偏移按内容高度减裁剪高度并取非负值。[screens/redux/scrapbookscreen.lua:2231-2247](../../../../raw/current/scripts/screens/redux/scrapbookscreen.lua#L2231-L2247) [widgets/truescrollarea.lua:26-36](../../../../raw/current/scripts/widgets/truescrollarea.lua#L26-L36) [widgets/truescrollarea.lua:45-50](../../../../raw/current/scripts/widgets/truescrollarea.lua#L45-L50)

`OnControl` 的滚动分支要求按下、有焦点且滚动条可见。`OnUpdate` 混合当前值和目标值，越界时同步修正两者，位置变化超过阈值才刷新。刷新按 `offset.y + current_scroll_pos` 移动整个内容，并按可滚动性显隐滚动条。换了长文后若底部不可达，先查传入高度与建立区域时的末端值，`ResetScroll` 只归零并刷新。[widgets/truescrollarea.lua:236-257](../../../../raw/current/scripts/widgets/truescrollarea.lua#L236-L257) [widgets/truescrollarea.lua:165-198](../../../../raw/current/scripts/widgets/truescrollarea.lua#L165-L198) [widgets/truescrollarea.lua:218-232](../../../../raw/current/scripts/widgets/truescrollarea.lua#L218-L232)

### 可变尺寸的背景怎么选

| 需求 | 控件、实际宿主和重排边界 |
|---|---|
| 带装饰的窗口 | Redux `CurlyWindow` 用 `NineSlice`，顶饰为 `top_crown_fg` 和 `top_crown_bg`，底饰为 `bottom_crown`。宽限制在 190–1000，高限制在 90–530，再调 `SetSize`。该方法调中央块大小、重算各元素尺寸与位置。`SetScale` 按各轴是否参与拉伸分别处理。八个边角先于 `mid_center` 创建，可按 `top_left` 等字段取，`elements` 仍按原顺序保存边角。[widgets/nineslice.lua:67-97](../../../../raw/current/scripts/widgets/nineslice.lua#L67-L97) [widgets/redux/templates.lua:1757-1770](../../../../raw/current/scripts/widgets/redux/templates.lua#L1757-L1770) [widgets/nineslice.lua:154-175](../../../../raw/current/scripts/widgets/nineslice.lua#L154-L175) |
| 指定图集区和九切坐标 | 反馈屏的文本框背景用 `Panel`，设九切坐标、边框缩放和外尺寸。控件底层用实体的 `AddNineSlice`，`SetSize` 向模型传尺寸。[screens/redux/feedbackscreen.lua:95-104](../../../../raw/current/scripts/screens/redux/feedbackscreen.lua#L95-L104) [screens/redux/feedbackscreen.lua:191](../../../../raw/current/scripts/screens/redux/feedbackscreen.lua#L191) [widgets/panel.lua:10-21](../../../../raw/current/scripts/widgets/panel.lua#L10-L21) [widgets/panel.lua:145-153](../../../../raw/current/scripts/widgets/panel.lua#L145-L153) |
| 两端固定、中间重复 | `ThreeSlice:Flow` 按目标宽或高扣去两端。制作固定槽弹层改用 `ManualFlow`，以材料数和宽度上限的较小值指定横向填充块数。两入口都会先清掉 `parts` 里的旧块。[widgets/threeslice.lua:37-54](../../../../raw/current/scripts/widgets/threeslice.lua#L37-L54) [widgets/threeslice.lua:117-145](../../../../raw/current/scripts/widgets/threeslice.lua#L117-L145) [widgets/redux/craftingmenu_pinslot.lua:343](../../../../raw/current/scripts/widgets/redux/craftingmenu_pinslot.lua#L343) [widgets/redux/craftingmenu_pinslot.lua:316](../../../../raw/current/scripts/widgets/redux/craftingmenu_pinslot.lua#L316) |
| 每个槽位有独立位置 | 旧 `Crafting` 根据方向设分隔图再 `TileBG:SetNumTiles`。普通横向布局按 `GetSlotPos` 放制作槽。当前 HUD 的制作菜单另挂 Redux 类，旧布局不能直接推到新菜单。[widgets/crafting.lua:19](../../../../raw/current/scripts/widgets/crafting.lua#L19) [widgets/crafting.lua:102-114](../../../../raw/current/scripts/widgets/crafting.lua#L102-L114) [widgets/tilebg.lua:22-23](../../../../raw/current/scripts/widgets/tilebg.lua#L22-L23) [widgets/controls.lua:15-16](../../../../raw/current/scripts/widgets/controls.lua#L15-L16) [widgets/controls.lua:301-304](../../../../raw/current/scripts/widgets/controls.lua#L301-L304) |

## 常见陷阱与限制

- `TileBG` 重设格数会先 `KillAllChildren`，再建端图、格图和需要的分隔图。要跨重排保留的交互控件宜挂在背景的同级。[widgets/tilebg.lua:44-64](../../../../raw/current/scripts/widgets/tilebg.lua#L44-L64)
- `TrueScrollList` 的整行索引与 `TrueScrollArea` 的尺寸偏移用途不同。只移动画面时也要检查旧焦点项是否仍有数据，不能从滚动条位置反推当前选中的业务条目。[widgets/truescrolllist.lua:293-299](../../../../raw/current/scripts/widgets/truescrolllist.lua#L293-L299) [widgets/truescrollarea.lua:218-230](../../../../raw/current/scripts/widgets/truescrollarea.lua#L218-L230)

- 两种裁剪控件都用 `white.tex` 作背景并把透明度设为 0。替换图片或重新着色时一并核对透明度，实际鼠标命中需在客户端验证。[widgets/truescrolllist.lua:38-46](../../../../raw/current/scripts/widgets/truescrolllist.lua#L38-L46) [widgets/truescrollarea.lua:21-27](../../../../raw/current/scripts/widgets/truescrollarea.lua#L21-L27)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。按行设置首尾留白后重新交数据。商城两列回顶先收到索引 −1 和 0，缺数据与占位格的启用状态不同。CurlyWindow 高度上限为 530。仅静态核对，未实机测试。
- 2026-12-12 按 Steam build 26797476 审阅控件布局与释放、列表换表和焦点、服务器行与图鉴区域、背景重排。
- 未核引擎裁剪、拖动中途强制销毁、所有平台焦点路径和旧分页类的运行可达性。
- 未运行游戏。

服务器侧栏与旧版行光标见 [[reference/mechanisms/ui/selection-controls|按钮、旋转器、单选组与标签页的选择回调]]。换装网格的造格与回填见 [[reference/mechanisms/ui/templates-and-media|两套界面模板、物品图标与加载和媒体控件]]。

返回 [[index/reference/mechanisms/ui/screens-and-panels-index|界面控件、聊天与弹窗]]。
