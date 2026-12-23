---
title: 两套界面模板、物品图标与加载和媒体控件
created: 2026-12-12
updated: "2026-12-20"
type: mechanism
summary: 从玩家总览、交易和换装的实际调用区分同名模板与物品图标，查过滤刷新、加载提示、错误界面和视频的退出路径。
aliases: [TEMPLATES.old, ItemImageText, ItemImage, ItemSelector, FilterBar, ShadowedText, LoadingWidget, CancelTipWidget, ScriptErrorWidget, MouseTracker, Countdown, MovieDialog, Video, 隐藏筛选后物品仍不见, 加载提示不刷新]
tags: [mechanism, ui]
dst_build: "steam-buildid:27519578"
sources:
  - frontend.lua
  - gamelogic.lua
  - languages/chinese_s.po
  - mainfunctions.lua
  - screens/moviedialog.lua
  - screens/multiplayermainscreen.lua
  - screens/redux/compendiumscreen.lua
  - screens/redux/mainscreen.lua
  - screens/redux/panels/cinematicspanel.lua
  - screens/redux/playersummaryscreen.lua
  - screens/redux/serverlistingscreen.lua
  - screens/redux/wardrobescreen.lua
  - screens/tradescreen.lua
  - skinsutils.lua
  - update.lua
  - widgets/canceltipwidget.lua
  - widgets/countdown.lua
  - widgets/itemimage.lua
  - widgets/itemselector.lua
  - widgets/loadingwidget.lua
  - widgets/mousetracker.lua
  - widgets/redux/clothingexplorerpanel.lua
  - widgets/redux/filterbar.lua
  - widgets/redux/itemexplorer.lua
  - widgets/redux/itemimage.lua
  - widgets/redux/loadingwidget.lua
  - widgets/redux/shadowedtext.lua
  - widgets/redux/templates.lua
  - widgets/scripterrorwidget.lua
  - widgets/templates.lua
  - widgets/video.lua
reliability: verified
validation: source-reviewed
status: active
---

# 两套界面模板、物品图标与加载和媒体控件

## 快速判断

- 客户端界面改图标先查工厂返回的对象。`widgets/templates` 和 `widgets/redux/templates` 都返回模板表，后者把前者挂在 `old`。Redux 玩家总览的近期物品仍走旧 `ItemImage`，换装网格的默认造格路径才用 Redux 同名类。[widgets/templates.lua:1465](../../../../raw/current/scripts/widgets/templates.lua#L1465) [widgets/redux/templates.lua:22](../../../../raw/current/scripts/widgets/redux/templates.lua#L22) [widgets/redux/templates.lua:2195](../../../../raw/current/scripts/widgets/redux/templates.lua#L2195) [widgets/redux/templates.lua:1723-1736](../../../../raw/current/scripts/widgets/redux/templates.lua#L1723-L1736) [widgets/redux/itemexplorer.lua:8](../../../../raw/current/scripts/widgets/redux/itemexplorer.lua#L8) [widgets/redux/itemexplorer.lua:788-790](../../../../raw/current/scripts/widgets/redux/itemexplorer.lua#L788-L790)
- 交易选择需要确认回调，展示图标可能直接禁用。排查点击无效时，先确认是禁用了控件、禁止自动选中，还是宿主拒绝加入。[widgets/templates.lua:1287-1289](../../../../raw/current/scripts/widgets/templates.lua#L1287-L1289) [widgets/itemimage.lua:187-206](../../../../raw/current/scripts/widgets/itemimage.lua#L187-L206) [screens/tradescreen.lua:885-890](../../../../raw/current/scripts/screens/tradescreen.lua#L885-L890)
- `FilterBar` 存过滤函数，按钮可另挂在选择器表头。隐藏按钮只影响按钮和布局，不能用来取消筛选。[widgets/redux/clothingexplorerpanel.lua:26-40](../../../../raw/current/scripts/widgets/redux/clothingexplorerpanel.lua#L26-L40) [widgets/redux/filterbar.lua:242-250](../../../../raw/current/scripts/widgets/redux/filterbar.lua#L242-L250) [widgets/redux/filterbar.lua:317-328](../../../../raw/current/scripts/widgets/redux/filterbar.lua#L317-L328)
- 加载提示、脚本错误和影片有不同宿主。前两者要查全局实例和输入处理器，影片退出则由 `MovieDialog` 轮询决定。[gamelogic.lua:46-58](../../../../raw/current/scripts/gamelogic.lua#L46-L58) [widgets/scripterrorwidget.lua:17-20](../../../../raw/current/scripts/widgets/scripterrorwidget.lua#L17-L20) [screens/moviedialog.lua:39-58](../../../../raw/current/scripts/screens/moviedialog.lua#L39-L58)

## 关键接口

### 两种 ItemImage 不能互换构造参数

| 控件 | 形态和数据入口 | 清空与输入 |
|---|---|---|
| `widgets/itemimage` | `Widget` 子类，参数依次为 `screen, type, name, item_id, timestamp, clickFn`。内挂 `UIAnim`，`SetItem` 按物品取 build 和稀有度，替换图标与边框。[widgets/itemimage.lua:8-19](../../../../raw/current/scripts/widgets/itemimage.lua#L8-L19) [widgets/itemimage.lua:87-96](../../../../raw/current/scripts/widgets/itemimage.lua#L87-L96) | 类型、名称都为空值时清覆盖、隐藏新标志并还原普通框。启用且还没 `clicked` 时处理确认，松开才考虑自动选中并调用已有 `clickFn`。[widgets/itemimage.lua:69-80](../../../../raw/current/scripts/widgets/itemimage.lua#L69-L80) [widgets/itemimage.lua:187-215](../../../../raw/current/scripts/widgets/itemimage.lua#L187-L215) |
| `widgets/redux/itemimage` | `Button` 子类，构造收 `user_profile, screen`，内挂 `AccountItemFrame` 和数量文字。`ApplyDataToWidget` 读 `item_key/item_id/acquire_timestamp/owned_count`。数量不大于 1 显示空串，大于 8 显示 `x9+`。[widgets/redux/itemimage.lua:8-23](../../../../raw/current/scripts/widgets/redux/itemimage.lua#L8-L23) [widgets/redux/itemimage.lua:149-169](../../../../raw/current/scripts/widgets/redux/itemimage.lua#L149-L169) | 空记录走 `SetItem(nil, nil, nil)`，清框和数量，按焦点与悬停配置更新提示。交互样式由 `SetInteractionState` 转给框，交互目标用高亮。[widgets/redux/itemimage.lua:45-51](../../../../raw/current/scripts/widgets/redux/itemimage.lua#L45-L51) [widgets/redux/itemimage.lua:81-85](../../../../raw/current/scripts/widgets/redux/itemimage.lua#L81-L85) [widgets/redux/itemimage.lua:140-146](../../../../raw/current/scripts/widgets/redux/itemimage.lua#L140-L146) [widgets/redux/itemimage.lua:180-188](../../../../raw/current/scripts/widgets/redux/itemimage.lua#L180-L188) |

### 玩家总览为什么仍然显示旧图标

Redux 玩家总览在底部创建近期物品区。不支持离线皮肤且离线时显示提示并给 `UpdateItems` 装空函数。其他情况预建 `TEMPLATES.ItemImageText()` 后隐藏。库存尚未下载或 `hide_items` 为真时隐藏条目并安排刷新。可显示后按时间倒序、同时间按物品 ID 升序排列，跳过 `mysterybox`，逐个 `SetItem` 和显示，达到近期条数上限即停。[screens/redux/playersummaryscreen.lua:10](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L10) [screens/redux/playersummaryscreen.lua:55](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L55) [screens/redux/playersummaryscreen.lua:117-132](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L117-L132) [screens/redux/playersummaryscreen.lua:136-159](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L136-L159)

这个模板向 `old.ItemImageText` 请求带图标的组合控件，再添加换行和同步更新名称的 `SetItem`。旧模板导入无 Redux 前缀的类，传空屏幕构造图标并 `Disable`。要改近期物品文字看外层包装，要改图标显示看旧类。[widgets/redux/templates.lua:1723-1738](../../../../raw/current/scripts/widgets/redux/templates.lua#L1723-L1738) [widgets/templates.lua:11](../../../../raw/current/scripts/widgets/templates.lua#L11) [widgets/templates.lua:1282-1295](../../../../raw/current/scripts/widgets/templates.lua#L1282-L1295)

## 关键流程

### 交易的「选择要交易的物品」

1. Redux 玩家总览将交易按钮接到 `screens/tradescreen`。交易屏在 `fixed_root` 挂 `ItemSelector`；选择器把焦点转给 `TrueScrollList`，指定 `SkinGridListConstructor` 造格、`UpdateSkinGrid` 回填。[screens/redux/playersummaryscreen.lua:12](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L12) [screens/redux/playersummaryscreen.lua:316](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L316) [screens/tradescreen.lua:131-139](../../../../raw/current/scripts/screens/tradescreen.lua#L131-L139) [screens/tradescreen.lua:234](../../../../raw/current/scripts/screens/tradescreen.lua#L234) [widgets/itemselector.lua:30-36](../../../../raw/current/scripts/widgets/itemselector.lua#L30-L36) [widgets/itemselector.lua:43-58](../../../../raw/current/scripts/widgets/itemselector.lua#L43-L58) [languages/chinese_s.po:447010-447012](../../../../raw/current/scripts/languages/chinese_s.po#L447010-L447012)
2. 交易屏刷新时汇集已选与移动中条目，按交易模式选过滤条件。选择器读库存皮肤列表，先过滤，再按 `item_id` 排除已占用实例，最后换表。机器使用中、售罄、切换中或退出中会禁用列表图标，其他情况恢复输入。[screens/tradescreen.lua:1007-1018](../../../../raw/current/scripts/screens/tradescreen.lua#L1007-L1018) [screens/tradescreen.lua:1034-1037](../../../../raw/current/scripts/screens/tradescreen.lua#L1034-L1037) [widgets/itemselector.lua:61-85](../../../../raw/current/scripts/widgets/itemselector.lua#L61-L85) [widgets/itemselector.lua:88-97](../../../../raw/current/scripts/widgets/itemselector.lua#L88-L97)
3. 造格函数用旧 `ItemImage`，焦点回报滚动列表，点击转给选择器。格子调用 `DisableSelecting` 只关掉自动撤选和选中，点击函数仍可运行。空数据回填时清图标、撤选、按配置清悬停文字。[skinsutils.lua:1001-1023](../../../../raw/current/scripts/skinsutils.lua#L1001-L1023) [skinsutils.lua:1042-1043](../../../../raw/current/scripts/skinsutils.lua#L1042-L1043) [widgets/itemimage.lua:58-59](../../../../raw/current/scripts/widgets/itemimage.lua#L58-L59) [widgets/itemimage.lua:194-203](../../../../raw/current/scripts/widgets/itemimage.lua#L194-L203) [skinsutils.lua:1053-1066](../../../../raw/current/scripts/skinsutils.lua#L1053-L1066) [skinsutils.lua:1076-1082](../../../../raw/current/scripts/skinsutils.lua#L1076-L1082)
4. `OnItemSelect` 把条目和当前图标世界坐标交给交易屏。`StartAddSelectedItem` 还要在已选和移动中条目之外找到空位，且物品字段有效才进入添加分支。单独关闭选择器的 `Close` 会销毁自身。[widgets/itemselector.lua:101-106](../../../../raw/current/scripts/widgets/itemselector.lua#L101-L106) [screens/tradescreen.lua:879-890](../../../../raw/current/scripts/screens/tradescreen.lua#L879-L890) [widgets/itemselector.lua:39-40](../../../../raw/current/scripts/widgets/itemselector.lua#L39-L40)

### 换装过滤怎样更新 Redux 图标

- `WardrobeScreen` 把各部位面板挂到根上。`ClothingExplorerPanel` 建单选 `ItemExplorer`，将自己列为输入接收者；衣服表、牛装表与基础皮肤表由角色和部位决定。过滤栏持有这个选择器，按钮、排序及搜索框挂到选择器表头。[screens/redux/wardrobescreen.lua:99-107](../../../../raw/current/scripts/screens/redux/wardrobescreen.lua#L99-L107) [widgets/redux/clothingexplorerpanel.lua:71-96](../../../../raw/current/scripts/widgets/redux/clothingexplorerpanel.lua#L71-L96) [widgets/redux/clothingexplorerpanel.lua:26-46](../../../../raw/current/scripts/widgets/redux/clothingexplorerpanel.lua#L26-L46)
- 面板显示时 `RefreshFilterState` 从 `Profile` 按分类和按钮 ID 读状态，恢复排序时暂缓选择器刷新，最后统一刷新。点击过滤按钮则改图标与 `filters[id]`，常规情况下先刷新选择器再写入偏好。组合谓词遍历现有函数，有一个不通过就拒绝该物品。[widgets/redux/clothingexplorerpanel.lua:66-68](../../../../raw/current/scripts/widgets/redux/clothingexplorerpanel.lua#L66-L68) [widgets/redux/filterbar.lua:46-59](../../../../raw/current/scripts/widgets/redux/filterbar.lua#L46-L59) [widgets/redux/filterbar.lua:65-85](../../../../raw/current/scripts/widgets/redux/filterbar.lua#L65-L85) [widgets/redux/filterbar.lua:317-328](../../../../raw/current/scripts/widgets/redux/filterbar.lua#L317-L328)
- 搜索框 `OnTextInputted` 撤销待执行任务，当前文本与已提交值不同时在过滤栏实例上安排 0.25 秒后执行 `OnTextEntered`。直接提交也会取消待执行任务，刷新未被抑制时重新筛选，并记录文本。空搜索串放行。[widgets/redux/filterbar.lua:173-197](../../../../raw/current/scripts/widgets/redux/filterbar.lua#L173-L197) [widgets/redux/filterbar.lua:201-209](../../../../raw/current/scripts/widgets/redux/filterbar.lua#L201-L209)
- `RefreshItems` 在列表存在时重建候选数据并按 `item_key` 过滤，随后 `SetItemsData`。未自定义构造或回填函数时，用 Redux 图标建格。回填时有数据就保存 `widget.data` 并回指控件，否则换为空表；再转给背景或控件应用数据，有记录才更新选中状态。[widgets/redux/itemexplorer.lua:561-565](../../../../raw/current/scripts/widgets/redux/itemexplorer.lua#L561-L565) [widgets/redux/itemexplorer.lua:583-605](../../../../raw/current/scripts/widgets/redux/itemexplorer.lua#L583-L605) [widgets/redux/itemexplorer.lua:137-160](../../../../raw/current/scripts/widgets/redux/itemexplorer.lua#L137-L160) [widgets/redux/itemexplorer.lua:788-799](../../../../raw/current/scripts/widgets/redux/itemexplorer.lua#L788-L799) [widgets/redux/itemexplorer.lua:842-859](../../../../raw/current/scripts/widgets/redux/itemexplorer.lua#L842-L859)
- 点击时要求当前 `w.data.item_key` 存在。先逐个调用接收者已有的 `_OnClickWidget`，再通知 `OnClickedItem`，后者收到当前数据和选中状态。服装面板在此将数据交给构造时传入的写入函数。[widgets/redux/itemexplorer.lua:813-828](../../../../raw/current/scripts/widgets/redux/itemexplorer.lua#L813-L828) [widgets/redux/clothingexplorerpanel.lua:61-63](../../../../raw/current/scripts/widgets/redux/clothingexplorerpanel.lua#L61-L63)

## 典型接入

### 交易摇杆跟踪鼠标后怎样解绑

`TradeScreen` 给机器挂 `MouseTracker`。它在动画上叠旧模板的透明按钮，点击走宿主函数，获焦回调可调用 `Start`。`Start` 以移动处理器是否已存在防重复注册，移动时按鼠标与摇杆世界坐标差求角度、切动画。`Stop` 移除处理器、清引用并恢复闲置动画。重置和退出都会停止，完成重置时若曾经启动则重启。[screens/tradescreen.lua:284](../../../../raw/current/scripts/screens/tradescreen.lua#L284) [widgets/mousetracker.lua:3-4](../../../../raw/current/scripts/widgets/mousetracker.lua#L3-L4) [widgets/mousetracker.lua:16-26](../../../../raw/current/scripts/widgets/mousetracker.lua#L16-L26) [widgets/templates.lua:858-866](../../../../raw/current/scripts/widgets/templates.lua#L858-L866) [widgets/mousetracker.lua:31-56](../../../../raw/current/scripts/widgets/mousetracker.lua#L31-L56) [screens/tradescreen.lua:435-439](../../../../raw/current/scripts/screens/tradescreen.lua#L435-L439) [screens/tradescreen.lua:496-499](../../../../raw/current/scripts/screens/tradescreen.lua#L496-L499) [screens/tradescreen.lua:787-792](../../../../raw/current/scripts/screens/tradescreen.lua#L787-L792)

### 加载图、文字和取消提示

`gamelogic` 用 `widgets/redux/loadingwidget` 构造全局加载控件，取消提示另在非专用服务器分支构造。`LoadAssets` 在预加载模式提前返回，继续的分支调用 `ShowLoading`，后者要求有实例且非专用服务器。`KeepAlive` 在渲染一帧前后标记下帧显示。[gamelogic.lua:46-58](../../../../raw/current/scripts/gamelogic.lua#L46-L58) [gamelogic.lua:159-167](../../../../raw/current/scripts/gamelogic.lua#L159-L167) [gamelogic.lua:127-143](../../../../raw/current/scripts/gamelogic.lua#L127-L143)

| 入口 | 显示与退出条件 |
|---|---|
| Redux `LoadingWidget` | 从未启用切到启用才显示并启动更新。提示文字和图标存在且非特殊背景才尝试挑选提示。`OnUpdate` 调 `KeepAlive` 后复位强制标志；有前端且未强制时读淡化值，否则取 1。低于 0.01 时调用禁用分支，隐藏、停更并尝试重新选图，能否换图还看索引和候选数量。[widgets/redux/loadingwidget.lua:183-213](../../../../raw/current/scripts/widgets/redux/loadingwidget.lua#L183-L213) [widgets/redux/loadingwidget.lua:217-226](../../../../raw/current/scripts/widgets/redux/loadingwidget.lua#L217-L226) [widgets/redux/loadingwidget.lua:267-268](../../../../raw/current/scripts/widgets/redux/loadingwidget.lua#L267-L268) [widgets/redux/loadingwidget.lua:278-280](../../../../raw/current/scripts/widgets/redux/loadingwidget.lua#L278-L280) [widgets/redux/loadingwidget.lua:157-174](../../../../raw/current/scripts/widgets/redux/loadingwidget.lua#L157-L174) |
| `ShadowedText` | Redux 加载文字用前景和偏移的阴影两份 `Text`。颜色接口保留阴影深色、同步透明度。动态补入的方法分别调用两份文字但没有转回返回值，依赖读取结果时要查具体方法。[widgets/redux/loadingwidget.lua:4](../../../../raw/current/scripts/widgets/redux/loadingwidget.lua#L4) [widgets/redux/loadingwidget.lua:135](../../../../raw/current/scripts/widgets/redux/loadingwidget.lua#L135) [widgets/redux/shadowedtext.lua:6-29](../../../../raw/current/scripts/widgets/redux/shadowedtext.lua#L6-L29) |
| 无 Redux 前缀的 `LoadingWidget` | 也有启停与淡化，低于阈值直接清启用标记、隐藏、停更。不能把它的实现当成上述全局实例的退出流程。[widgets/loadingwidget.lua:80-96](../../../../raw/current/scripts/widgets/loadingwidget.lua#L80-L96) [widgets/loadingwidget.lua:125-135](../../../../raw/current/scripts/widgets/loadingwidget.lua#L125-L135) |
| `CancelTipWidget` | 构造即隐藏并开始更新。启用时重置初始化标志，`KeepAlive` 按控制器 ID 组装文字。禁用或淡化低于阈值时隐藏并停更。`SetEnabled(true)` 分支只重置并显示，未见显式重启更新。`ShowCancelTip` 和 `HideCancelTip` 分别委托这两个分支。[widgets/canceltipwidget.lua:4-23](../../../../raw/current/scripts/widgets/canceltipwidget.lua#L4-L23) [widgets/canceltipwidget.lua:31-49](../../../../raw/current/scripts/widgets/canceltipwidget.lua#L31-L49) [widgets/canceltipwidget.lua:54-75](../../../../raw/current/scripts/widgets/canceltipwidget.lua#L54-L75) [gamelogic.lua:147-155](../../../../raw/current/scripts/gamelogic.lua#L147-L155) |

### 全局错误怎样接管输入

`SetGlobalErrorWidget` 遇到现有实例直接返回。前端尚未建立时缓存首个待显示错误，创建前端后再尝试构造。另一条 `CheckCachedError` 路径在有缓存且无全局实例时创建并压入屏幕栈。更新循环有全局错误时直接调用其 `OnUpdate`，常规前端更新在另一分支。[mainfunctions.lua:24-40](../../../../raw/current/scripts/mainfunctions.lua#L24-L40) [mainfunctions.lua:1446-1448](../../../../raw/current/scripts/mainfunctions.lua#L1446-L1448) [frontend.lua:1651-1659](../../../../raw/current/scripts/frontend.lua#L1651-L1659) [update.lua:91-95](../../../../raw/current/scripts/update.lua#L91-L95)

`ScriptErrorWidget` 注册通用控制与鼠标按键处理器，把主操作转成确认，设置自己的 UI 根。更新时若鼠标下第一个实体有控件就令其获焦，否则会尝试聚焦菜单首项，存在超时配置还会递减并在到期时调回调。以文件校验警告的继续按钮为例，`GoAway` 清全局引用、移除两项处理器、销毁控件并恢复 `LastUIRoot`。只隐藏控件会漏掉这些步骤。[widgets/scripterrorwidget.lua:9-20](../../../../raw/current/scripts/widgets/scripterrorwidget.lua#L9-L20) [widgets/scripterrorwidget.lua:80-103](../../../../raw/current/scripts/widgets/scripterrorwidget.lua#L80-L103) [widgets/scripterrorwidget.lua:110-123](../../../../raw/current/scripts/widgets/scripterrorwidget.lua#L110-L123) [mainfunctions.lua:2549-2556](../../../../raw/current/scripts/mainfunctions.lua#L2549-L2556)

### 「介绍影片」中途取消

Redux 图鉴挂影片面板，按钮停掉前端音乐并切到 `MovieDialog`。弹窗将 `Video` 挂到 `fixed_root`，请求加载、设置尺寸并播放。`Video` 把播放、完成查询和停止交给引擎 `VideoWidget`。[screens/redux/compendiumscreen.lua:66](../../../../raw/current/scripts/screens/redux/compendiumscreen.lua#L66) [screens/redux/panels/cinematicspanel.lua:12](../../../../raw/current/scripts/screens/redux/panels/cinematicspanel.lua#L12) [screens/redux/panels/cinematicspanel.lua:53-58](../../../../raw/current/scripts/screens/redux/panels/cinematicspanel.lua#L53-L58) [screens/redux/panels/cinematicspanel.lua:72-77](../../../../raw/current/scripts/screens/redux/panels/cinematicspanel.lua#L72-L77) [languages/chinese_s.po:440240-440242](../../../../raw/current/scripts/languages/chinese_s.po#L440240-L440242) [screens/moviedialog.lua:24-29](../../../../raw/current/scripts/screens/moviedialog.lua#L24-L29) [widgets/video.lua:3-6](../../../../raw/current/scripts/widgets/video.lua#L3-L6) [widgets/video.lua:62-79](../../../../raw/current/scripts/widgets/video.lua#L62-L79)

基类未消费时，按下菜单开始或确认会标记取消，尚未播完则请求停止。更新仍等 `IsDone` 才销毁视频，取消跳过片尾等待。弹窗按 `do_fadeback` 选择返回方式再调回调。此入口未传第三参，走弹栈，完成回调恢复音乐并显示父界面。[screens/moviedialog.lua:5-12](../../../../raw/current/scripts/screens/moviedialog.lua#L5-L12) [screens/moviedialog.lua:39-58](../../../../raw/current/scripts/screens/moviedialog.lua#L39-L58) [screens/moviedialog.lua:62-74](../../../../raw/current/scripts/screens/moviedialog.lua#L62-L74) [screens/redux/panels/cinematicspanel.lua:46-56](../../../../raw/current/scripts/screens/redux/panels/cinematicspanel.lua#L46-L56)

## 常见陷阱与限制

- 旧多人主菜单确实创建并隐藏 `Countdown`，但本文件里的 `self:UpdateCountdown()` 调用被注释。日期表若传到 `ShouldShowCountdown`，才会按更新、当前和构建时间的差值判定并按需更新显示。非 PS4 且非专用服务器的主菜单链加载 Redux 主界面，继而构造 Redux 多人主菜单，不能从旧文件推断当前会自动显示更新倒计时。[screens/multiplayermainscreen.lua:27](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L27) [screens/multiplayermainscreen.lua:189-191](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L189-L191) [screens/multiplayermainscreen.lua:227](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L227) [screens/multiplayermainscreen.lua:277](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L277) [screens/multiplayermainscreen.lua:1135-1143](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L1135-L1143) [widgets/countdown.lua:31-54](../../../../raw/current/scripts/widgets/countdown.lua#L31-L54) [gamelogic.lua:39-43](../../../../raw/current/scripts/gamelogic.lua#L39-L43) [screens/redux/mainscreen.lua:16](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L16) [screens/redux/mainscreen.lua:218](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L218)
- 取消提示负责呈现文案。服务器列表在取消松开且淡化值大于零的对应分支自己请求断开并隐藏提示。改提示文字与改取消行为应分别查控件和屏幕。[widgets/canceltipwidget.lua:40-47](../../../../raw/current/scripts/widgets/canceltipwidget.lua#L40-L47) [screens/redux/serverlistingscreen.lua:2399-2406](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L2399-L2406)

## 验证记录

- 2026-12-12 按 Steam build 26797476 审阅两套模板及图标、过滤、鼠标处理器、全局提示和错误、旧倒计时与影片生命周期。
- 未核库存和交易后端、全部历史入口、重复启用提示的实效、图集与媒体解码。
- 未运行游戏。

另见 [[reference/mechanisms/ui/selection-controls|按钮、旋转器、单选组与标签页的选择回调]]、[[reference/mechanisms/ui/layout-and-scrolling|网格布局、分页列表与裁剪滚动]] 和 [[reference/mechanisms/ui/text-input-prediction|文本框编辑、Steam Deck 键盘与词预测候选栏]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/ui/screens-and-panels-index|界面控件、聊天与弹窗]]。
