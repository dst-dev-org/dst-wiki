---
title: 账号物品、商城、交易小店与开箱
created: 2026-12-12
updated: "2026-12-20"
type: mechanism
summary: 查珍宝柜、商城、交易小店与宝库的实际入口，区分本地预览、拆散请求与账号拥有权。
aliases: [珍宝柜, 交易小店, 宝库, 皮肤拆散, 皮肤拆解, 账号物品, MTX, ItemExplorer, BarterQueue, PurchasePackScreen, PurchasePackPopup, TradeScreen, Klump]
tags: [mechanism, ui, network, data]
dst_build: "steam-buildid:27519578"
sources:
  - barterqueue.lua
  - emoji_items.lua
  - emote_items.lua
  - entitlementlookups.lua
  - idleanimations_items.lua
  - klump.lua
  - klump_files.lua
  - screens/redeemdialog.lua
  - screens/redux/barterscreen.lua
  - screens/redux/collectionscreen.lua
  - screens/redux/itemboxopenerpopup.lua
  - screens/redux/purchasepackpopup.lua
  - widgets/redux/purchasewidget.lua
  - screens/redux/itemservercontactpopup.lua
  - screens/redux/mysteryboxscreen.lua
  - screens/redux/purchasepackscreen.lua
  - screens/redux/skindebugscreen.lua
  - screens/redux/unraveldupesscreen.lua
  - screens/skinsitempopup.lua
  - screens/skinsscreen.lua
  - screens/thankyoupopup.lua
  - screens/tradescreen.lua
  - skinstradeutils.lua
  - trade_recipes.lua
  - widgets/magicskincollector.lua
  - widgets/redux/accountitemframe.lua
  - widgets/redux/barterwidget.lua
  - widgets/redux/beardsexplorerpanel.lua
  - widgets/redux/beefaloexplorerpanel.lua
  - widgets/redux/emojiexplorerpanel.lua
  - widgets/redux/emotesexplorerpanel.lua
  - widgets/redux/gameitemexplorerpanel.lua
  - widgets/redux/itemexplorer.lua
  - widgets/redux/loadersexplorerpanel.lua
  - widgets/redux/portraitbackgroundexplorerpanel.lua
  - widgets/redux/profileflairexplorerpanel.lua
  - widgets/skinannouncement.lua
  - widgets/skincollector.lua
  - components/skinner.lua
  - constants.lua
  - gamelogic.lua
  - languages/chinese_s.po
  - main.lua
  - networking.lua
  - screens/multiplayermainscreen.lua
  - screens/redux/mainscreen.lua
  - screens/redux/multiplayermainscreen.lua
  - screens/redux/playersummaryscreen.lua
  - skinsutils.lua
  - widgets/eventannouncer.lua
reliability: verified
validation: source-reviewed
status: active
---

# 账号物品、商城、交易小店与开箱

## 快速判断

- **职责与适用**　查 Klei 账号库存的浏览、消费与展示。交易小店提交账号物品实例 ID。排查世界背包的材料扣除时，应另查游戏内制作流程。[screens/tradescreen.lua:667](../../../../raw/current/scripts/screens/tradescreen.lua#L667-L673) [screens/tradescreen.lua:697](../../../../raw/current/scripts/screens/tradescreen.lua#L697-L703)
- **优先使用**　查 [[reference/mechanisms/frontend/morgue-and-player-summary|玩家总览「物品收藏」]] 的按钮回调。珍宝柜走 Redux 的 `CollectionScreen`，交易小店仍直接用 `screens/tradescreen`。[screens/redux/playersummaryscreen.lua:1](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L1-L12) [screens/redux/playersummaryscreen.lua:314](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L314-L322) [screens/redux/playersummaryscreen.lua:466](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L466-L476)
- **重要副作用**　`BarterScreen` 的「编织」和「拆散」向 `TheItems` 提交请求。成功回调通知宿主刷新库存和列表，失败走错误弹窗。[languages/chinese_s.po:427145](../../../../raw/current/scripts/languages/chinese_s.po#L427145-L427152) [screens/redux/barterscreen.lua:236](../../../../raw/current/scripts/screens/redux/barterscreen.lua#L236-L259) [widgets/redux/itemexplorer.lua:524](../../../../raw/current/scripts/widgets/redux/itemexplorer.lua#L524-L539)
- **修改边界**　模组可改本地展示，不能借此在 Klei 账号中伪造拥有权。总览取库存失败时，缺鉴权令牌会先弹提示并返回；有令牌时可选择重试，调用 `TheInventory:StartGetAllItems()`。联机选角还会按用户复核皮肤。[screens/redux/playersummaryscreen.lua:371](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L371-L376) [skinsutils.lua:1849](../../../../raw/current/scripts/skinsutils.lua#L1849-L1861) [skinsutils.lua:1890](../../../../raw/current/scripts/skinsutils.lua#L1890-L1898) [skinsutils.lua:1909](../../../../raw/current/scripts/skinsutils.lua#L1909-L1917) [networking.lua:214](../../../../raw/current/scripts/networking.lua#L214-L224)

## 关键接口

### 珍宝柜的八个浏览面板

能进入总览时，珍宝柜也可能缺少数据。`CollectionScreen:OnBecomeActive` 在尚无错误弹窗时先拦不支持离线皮肤的离线状态，再检查库存是否下载。角色页 `skins` 默认选中，其余八页挂在 `root` 下交给 `Subscreener` 切换。[screens/redux/collectionscreen.lua:54](../../../../raw/current/scripts/screens/redux/collectionscreen.lua#L54-L67) [screens/redux/collectionscreen.lua:82](../../../../raw/current/scripts/screens/redux/collectionscreen.lua#L82) [screens/redux/collectionscreen.lua:149](../../../../raw/current/scripts/screens/redux/collectionscreen.lua#L149-L153) [screens/redux/collectionscreen.lua:167](../../../../raw/current/scripts/screens/redux/collectionscreen.lua#L167-L173) [languages/chinese_s.po:427935](../../../../raw/current/scripts/languages/chinese_s.po#L427935-L427937)

| 选项 | 交给 `ItemExplorer` 的数据与查找入口 |
|---|---|
| 财物 | 传 `GetAllGameplayItems` 函数，构造浏览器时调用，遍历 `PREFAB_SKINS` 过滤出游戏物品皮肤。[widgets/redux/gameitemexplorerpanel.lua:132](../../../../raw/current/scripts/widgets/redux/gameitemexplorerpanel.lua#L132) [widgets/redux/itemexplorer.lua:36](../../../../raw/current/scripts/widgets/redux/itemexplorer.lua#L36-L38) [skinsutils.lua:1529](../../../../raw/current/scripts/skinsutils.lua#L1529-L1539) |
| 胡须 | 取 `MISC_ITEMS`，点击时在人偶上更新造型与胡须。[widgets/redux/beardsexplorerpanel.lua:83](../../../../raw/current/scripts/widgets/redux/beardsexplorerpanel.lua#L83-L90) [widgets/redux/beardsexplorerpanel.lua:108](../../../../raw/current/scripts/widgets/redux/beardsexplorerpanel.lua#L108) |
| 皮弗娄牛 | 按头、角、身体、脚、尾的下标切换 `BEEFALO_CLOTHING` 的物品类型。[widgets/redux/beefaloexplorerpanel.lua:197](../../../../raw/current/scripts/widgets/redux/beefaloexplorerpanel.lua#L197-L205) |
| 角色表情 | `EMOTE_ITEMS` 提供指令和动画数据，面板点击让人偶演示动作。[emote_items.lua:3](../../../../raw/current/scripts/emote_items.lua#L3-L15) [widgets/redux/emotesexplorerpanel.lua:75](../../../../raw/current/scripts/widgets/redux/emotesexplorerpanel.lua#L75-L76) [widgets/redux/emotesexplorerpanel.lua:94](../../../../raw/current/scripts/widgets/redux/emotesexplorerpanel.lua#L94) |
| 聊天表情 | `EMOJI_ITEMS` 提供输入名等数据，按 `emoji` 类型列图标。[emoji_items.lua:3](../../../../raw/current/scripts/emoji_items.lua#L3-L10) [widgets/redux/emojiexplorerpanel.lua:9](../../../../raw/current/scripts/widgets/redux/emojiexplorerpanel.lua#L9) [widgets/redux/emojiexplorerpanel.lua:55](../../../../raw/current/scripts/widgets/redux/emojiexplorerpanel.lua#L55-L69) |
| 背景图像 | `MISC_ITEMS` 中的 `playerportrait`，单选。[widgets/redux/portraitbackgroundexplorerpanel.lua:12](../../../../raw/current/scripts/widgets/redux/portraitbackgroundexplorerpanel.lua#L12) [widgets/redux/portraitbackgroundexplorerpanel.lua:109](../../../../raw/current/scripts/widgets/redux/portraitbackgroundexplorerpanel.lua#L109-L118) |
| 资料头像 | `MISC_ITEMS` 中的 `profileflair`，单选。[widgets/redux/profileflairexplorerpanel.lua:13](../../../../raw/current/scripts/widgets/redux/profileflairexplorerpanel.lua#L13) [widgets/redux/profileflairexplorerpanel.lua:110](../../../../raw/current/scripts/widgets/redux/profileflairexplorerpanel.lua#L110-L119) |
| 加载屏幕 | `MISC_ITEMS` 中的 `loading`，多选。[widgets/redux/loadersexplorerpanel.lua:10](../../../../raw/current/scripts/widgets/redux/loadersexplorerpanel.lua#L10) [widgets/redux/loadersexplorerpanel.lua:71](../../../../raw/current/scripts/widgets/redux/loadersexplorerpanel.lua#L71-L79) |

菜单键和简中名见 [screens/redux/collectionscreen.lua:113](../../../../raw/current/scripts/screens/redux/collectionscreen.lua#L113-L121) 与 [languages/chinese_s.po:427875](../../../../raw/current/scripts/languages/chinese_s.po#L427875-L427922)。待机动作另查 `IDLEANIMATIONS_ITEMS`。`Skinner:SetItemIdleAnimation` 在游戏内要求有用户 ID 且 `CheckClientOwnership` 通过，游戏外可直接查表。拿不到动画时清空记录。[constants.lua:508](../../../../raw/current/scripts/constants.lua#L508-L511) [idleanimations_items.lua:3](../../../../raw/current/scripts/idleanimations_items.lua#L3-L14) [components/skinner.lua:547](../../../../raw/current/scripts/components/skinner.lua#L547-L561)

### 预览、已拥有与可交易分别看什么

1. **看见图标**　财物详情挂 `AccountItemFrame`。它按物品键取图、稀有度和活动标识，按传入状态显示选中、锁或 DLC 标志。[widgets/redux/gameitemexplorerpanel.lua:81](../../../../raw/current/scripts/widgets/redux/gameitemexplorerpanel.lua#L81) [widgets/redux/accountitemframe.lua:22](../../../../raw/current/scripts/widgets/redux/accountitemframe.lua#L22-L28) [widgets/redux/accountitemframe.lua:102](../../../../raw/current/scripts/widgets/redux/accountitemframe.lua#L102-L121)
2. **列表标为拥有**　`ItemExplorer` 用 `GetFullInventory` 汇总件数与最新时间，再按类型和显示规则筛选；时间记录、默认拥有或 `CheckOwnership` 通过都能让条目标为拥有。受限角色默认皮肤也要查库，牛年套装过滤还可能改回未拥有。[widgets/redux/itemexplorer.lua:869](../../../../raw/current/scripts/widgets/redux/itemexplorer.lua#L869-L882) [widgets/redux/itemexplorer.lua:888](../../../../raw/current/scripts/widgets/redux/itemexplorer.lua#L888-L910) [widgets/redux/itemexplorer.lua:914](../../../../raw/current/scripts/widgets/redux/itemexplorer.lua#L914-L920) [skinsutils.lua:1478](../../../../raw/current/scripts/skinsutils.lua#L1478-L1486)
3. **联机选角**　`ValidateSpawnPrefabRequest` 对有效原版角色放行匹配的 `<角色名>_none`，其他基础皮肤须通过 `CheckClientOwnership` 且属于该角色。衣物另验非空、拥有权与衣物类型。这里核的是请求参数，不授予账号物品。[networking.lua:194](../../../../raw/current/scripts/networking.lua#L194-L204) [networking.lua:214](../../../../raw/current/scripts/networking.lua#L214-L245)
4. **编织或拆散按钮**　`IsUserCommerceAllowedOnItemData` 拒绝仅一件且标为 DLC 的条目，其余按 `CheckOwnership` 分流。拆散要求可交易件数大于零且卖价非零；编织要求未触发角色拥有权限制、可交易件数为零且买价非零。[widgets/redux/itemexplorer.lua:410](../../../../raw/current/scripts/widgets/redux/itemexplorer.lua#L410-L423) [skinsutils.lua:777](../../../../raw/current/scripts/skinsutils.lua#L777-L795) [skinsutils.lua:813](../../../../raw/current/scripts/skinsutils.lua#L813-L820) [skinsutils.lua:845](../../../../raw/current/scripts/skinsutils.lua#L845-L852)

## 关键流程

### 购物、宝库与兑换码

| 入口 | 请求与结果 |
|---|---|
| 总览 → 购物 | `IsNotConsole()` 为真时进 `PurchasePackScreen`，否则调用系统 DLC 商店。内嵌商城要求 `WIN32_RAIL` 或网络叠加层。初始目录只收 `MISC_ITEMS` 有定义的包。`SUPPORT_VIRTUAL_IAP` 为 false，此处不按购买模式过滤。空目录仅在支持离线皮肤且离线时显示禁用，其余显示加载失败。[购买类型开关](../../../../raw/current/scripts/screens/redux/purchasepackscreen.lua#L39) [screens/redux/playersummaryscreen.lua:31](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L31) [screens/redux/playersummaryscreen.lua:342](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L342-L349) [main.lua:9](../../../../raw/current/scripts/main.lua#L9-L15) [screens/redux/purchasepackscreen.lua:309](../../../../raw/current/scripts/screens/redux/purchasepackscreen.lua#L309-L337) [screens/redux/purchasepackscreen.lua:768](../../../../raw/current/scripts/screens/redux/purchasepackscreen.lua#L768-L777) [screens/redux/purchasepackscreen.lua:958](../../../../raw/current/scripts/screens/redux/purchasepackscreen.lua#L958-L965) |
| 查看内容 | 商品格收到非空且非占位的数据后，点击打开 `PurchasePackPopup(iap_def, screen_self)`。详情调用 `GetPurchasePackOutputItems` 填列表，展示行的 `item_id` 就是物品键，不能拿来当交易实例 ID。货币包隐藏内容栏。这里没有提交开箱。[列表工厂](../../../../raw/current/scripts/screens/redux/purchasepackscreen.lua#L780-L785) [点击](../../../../raw/current/scripts/widgets/redux/purchasewidget.lua#L58-L68) [构造](../../../../raw/current/scripts/screens/redux/purchasepackpopup.lua#L746-L757) [填表与显隐](../../../../raw/current/scripts/screens/redux/purchasepackpopup.lua#L1042-L1066) [产出与展示](../../../../raw/current/scripts/skinsutils.lua#L530-L548) |
| 购买 | 虚拟货币不足时会提示，确认不足只设置后续刷新标记和待查商品。足额且尚未确认则弹窗，确认后传 true 再进入 `purchasefn`。提交 `TheItems:StartPurchase(包键, 折扣, 回调)` 后，回调安排零延时处理。成功时普通包把 `display_items` 交给 `ItemBoxOpenerPopup`，货币包传 `bolts_source`，两者都不另调 `OpenBox`。失败仅 `CANCELLED` 静默，其余弹错。[余额](../../../../raw/current/scripts/screens/redux/purchasepackpopup.lua#L471-L494) [确认](../../../../raw/current/scripts/screens/redux/purchasepackpopup.lua#L497-L511) [购买与展示](../../../../raw/current/scripts/screens/redux/purchasepackpopup.lua#L515-L552) [取消和报错](../../../../raw/current/scripts/screens/redux/purchasepackpopup.lua#L553-L576) |
| 总览 → 宝库 | 前端离线或网络不在线时弹提示。在线进入 `MysteryBoxScreen`，点击开箱按钮按所选类型查库存实例 ID，先压入开箱窗。窗在 `PENDING_OPEN` 收到确认键松开才调 `_OpenItemBox`，执行外部传入的 `open_box_fn`。这条宝库路径向 `TheItems:OpenBox` 提交 ID。失败或返回空列表则报错；成功且非空才回填物品、刷新箱数。[screens/redux/playersummaryscreen.lua:478](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L478-L489) [skinsutils.lua:1418](../../../../raw/current/scripts/skinsutils.lua#L1418-L1427) [screens/redux/mysteryboxscreen.lua:140](../../../../raw/current/scripts/screens/redux/mysteryboxscreen.lua#L140-L167) [screens/redux/itemboxopenerpopup.lua:381](../../../../raw/current/scripts/screens/redux/itemboxopenerpopup.lua#L381-L393) [screens/redux/itemboxopenerpopup.lua:307](../../../../raw/current/scripts/screens/redux/itemboxopenerpopup.lua#L307-L326) |
| 多人主菜单自动箱 | `FinishedFadeIn` 检查登录令牌并优先处理新的 DLC 权益。取到自动箱条目后，非 `mysterybox` 只标记打开并递归检查。实际箱子会推入不可取消的开箱窗，确认后经传入回调提交实例 ID。[自动箱分流](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L1100-L1163) [确认松开](../../../../raw/current/scripts/screens/redux/itemboxopenerpopup.lua#L381-L393) |
| 总览 → 兑换 | 没有进行中的请求且兑换码长度符合要求时调用 `TheItems:RedeemCode`。失败显示状态提示；成功给 `ThankYouPopup` 的展示记录带 `item_id = 0`，因此揭示时跳过 `SetItemOpened`。[screens/redux/playersummaryscreen.lua:333](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L333-L335) [screens/redeemdialog.lua:171](../../../../raw/current/scripts/screens/redeemdialog.lua#L171-L176) [screens/redeemdialog.lua:187](../../../../raw/current/scripts/screens/redeemdialog.lua#L187-L197) [screens/redeemdialog.lua:250](../../../../raw/current/scripts/screens/redeemdialog.lua#L250-L267) [screens/thankyoupopup.lua:341](../../../../raw/current/scripts/screens/thankyoupopup.lua#L341-L345) |

**旧入口迁移。** 27075228 的[内容按钮](../../../../raw/archive/build-27075228/scripts/screens/redux/purchasepackscreen.lua#L424-L432)曾把 `display_items` 交给 [`ItemBoxPreviewer`](../../../../raw/archive/build-27075228/scripts/screens/redux/itemboxpreviewer.lua#L104-L121)。27519578 已删除该模块。扩展商品详情应从 `require("screens/redux/purchasepackpopup")` 返回的表取 `PurchasePackPopup`，商品卡还复用 `add_details`、`set_data`。下单入口是 `purchasefn`。[模块导出](../../../../raw/current/scripts/screens/redux/purchasepackpopup.lua#L1188-L1193) [商品卡导入](../../../../raw/current/scripts/widgets/redux/purchasewidget.lua#L6-L10)

**进入商城。** `PurchasePackScreen(prev_screen, user_profile, filter_info)` 现在保存并使用第二参。总览的转场函数传入资料，`ItemExplorer` 的按钮和手柄入口也传入当前上下文的资料和 `initial_item_key`。沿用旧调用传 nil 会在读取人偶造型时有风险。[总览转场](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L466-L472) [按钮](../../../../raw/current/scripts/widgets/redux/itemexplorer.lua#L198-L202) [手柄](../../../../raw/current/scripts/widgets/redux/itemexplorer.lua#L969-L976) [接收资料](../../../../raw/current/scripts/screens/redux/purchasepackscreen.lua#L113-L138) [读取造型](../../../../raw/current/scripts/screens/redux/purchasepackscreen.lua#L656-L667) 空目录提示不代表后续一定安全。首次刷新另从未套用界面筛选的目录建可解锁角色人偶，若提取的角色表为空，`self.posse[1]:GetPosition()` 会有空值风险。[首次刷新](../../../../raw/current/scripts/screens/redux/purchasepackscreen.lua#L1095-L1102) [角色列表](../../../../raw/current/scripts/screens/redux/purchasepackscreen.lua#L642-L667) [首项取位](../../../../raw/current/scripts/screens/redux/purchasepackscreen.lua#L691-L697)

**平台权益展示**　Redux 多人菜单在权益未检查完时调用 `CheckEntitlements`。等 `GetOwnedEntitlements` 就绪且在线资料同步后，对拥有数大于已看数的 ID 查包。映射函数直接查 `ENTITLEMENTLOOKUPS.PSN`；找到包则展示内容，弹窗关闭回调更新 `dlcs_seen`。该字段记录已展示数量，不授予权益。[screens/redux/multiplayermainscreen.lua:1241](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L1241-L1246) [screens/redux/multiplayermainscreen.lua:1285](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L1285-L1297) [screens/redux/multiplayermainscreen.lua:1305](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L1305-L1335) [skinsutils.lua:2097](../../../../raw/current/scripts/skinsutils.lua#L2097-L2104) [entitlementlookups.lua:3](../../../../raw/current/scripts/entitlementlookups.lua#L3-L9) [screens/redux/itemboxopenerpopup.lua:358](../../../../raw/current/scripts/screens/redux/itemboxopenerpopup.lua#L358-L368)

### 三种拆散入口

- **单件**　`ItemExplorer:_DoCommerce` 按当前条目的 `is_owned` 决定方向。编织把物品键和买价传给 `BarterGainItem`；拆散先从完整库存取同键且非临时的首个 ID，找不到报错，找到才用 ID 与卖价调 `BarterLoseItem`。[widgets/redux/itemexplorer.lua:500](../../../../raw/current/scripts/widgets/redux/itemexplorer.lua#L500-L504) [screens/redux/barterscreen.lua:68](../../../../raw/current/scripts/screens/redux/barterscreen.lua#L68-L89) [screens/redux/barterscreen.lua:96](../../../../raw/current/scripts/screens/redux/barterscreen.lua#L96-L123) [skinsutils.lua:1216](../../../../raw/current/scripts/skinsutils.lua#L1216-L1222)
- **同款重复件**　`BarterScreen` 的拆散分支在 `owned_count > 1` 时另备选项。按件数减一估算，确认后以键和单价调用 `BarterLoseDuplicateItems`。[screens/redux/barterscreen.lua:127](../../../../raw/current/scripts/screens/redux/barterscreen.lua#L127-L132) [screens/redux/barterscreen.lua:148](../../../../raw/current/scripts/screens/redux/barterscreen.lua#L148-L159)
- **总览批量拆散**　`IsBarterQueueEnabled()` 为假时队列模块返回 `false`，总览刷新时隐藏按钮；队列控件可见时按钮改为取消，否则有重复件才启用。选择屏按份展开并预选，回传勾选项。队列重算件数和总价，再次确认后调用 `BarterLoseAllDuplicateItems`。[screens/redux/playersummaryscreen.lua:19](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L19) [screens/redux/playersummaryscreen.lua:541](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L541-L563) [screens/redux/playersummaryscreen.lua:570](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L570-L575) [barterqueue.lua:1](../../../../raw/current/scripts/barterqueue.lua#L1-L3) [barterqueue.lua:14](../../../../raw/current/scripts/barterqueue.lua#L14-L35) [barterqueue.lua:53](../../../../raw/current/scripts/barterqueue.lua#L53-L57) [screens/redux/unraveldupesscreen.lua:78](../../../../raw/current/scripts/screens/redux/unraveldupesscreen.lua#L78-L83) [screens/redux/unraveldupesscreen.lua:228](../../../../raw/current/scripts/screens/redux/unraveldupesscreen.lua#L228-L235)
- **进度与取消**　`BarterQueueStartTask` 把任务交给 `BarterWidget`，`UnravelDupes` 按当前序号与总数之比更新进度条；取消走单独的请求。脚本未说明取消后已完成的项能否退回。[barterqueue.lua:65](../../../../raw/current/scripts/barterqueue.lua#L65-L67) [barterqueue.lua:100](../../../../raw/current/scripts/barterqueue.lua#L100-L102) [widgets/redux/barterwidget.lua:49](../../../../raw/current/scripts/widgets/redux/barterwidget.lua#L49-L63)

### 交易小店的普通配方

前端离线或 `TheNet:IsOnlineMode()` 为假时，多人菜单仍允许支持离线皮肤的玩家进入总览。交易小店另有检查，`TradeScreen:OnUpdate` 的离线分支只看 `TheFrontEnd:GetIsOfflineMode()`。前端离线时，若尚无提示窗就弹窗，本次更新提前返回。确认后关闭提示并调用 `Quit`。[screens/redux/multiplayermainscreen.lua:862](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L862-L875) [screens/tradescreen.lua:1222](../../../../raw/current/scripts/screens/tradescreen.lua#L1222-L1245)

1. 交易屏初始化为普通模式。机器空闲且 `IsTradeAllowed` 通过才启用交易按钮；普通分支检查已选数等于 9。配方匹配另取 `pairs` 遇到的首件稀有度找规则，例如 `classy_upgrade`。候选过滤见 [[reference/mechanisms/frontend/dressup-and-skin-presets#排查同一皮肤在衣柜套装和交易中结果不同|交易选择器]]。[screens/tradescreen.lua:331](../../../../raw/current/scripts/screens/tradescreen.lua#L331-L336) [screens/tradescreen.lua:959](../../../../raw/current/scripts/screens/tradescreen.lua#L959-L963) [screens/tradescreen.lua:997](../../../../raw/current/scripts/screens/tradescreen.lua#L997-L1002) [screens/tradescreen.lua:1015](../../../../raw/current/scripts/screens/tradescreen.lua#L1015-L1024) [skinstradeutils.lua:15](../../../../raw/current/scripts/skinstradeutils.lua#L15-L30) [trade_recipes.lua:3](../../../../raw/current/scripts/trade_recipes.lua#L3-L10)
2. 点击进入 `Trade`，若弹出警告，须确认后才继续。普通分支把配方名和已选实例 ID 交给 `SwapItems`。失败弹窗，成功才把返回的物品类型写入 `queued_item`。机器动画处于 `spiral_loop` 时，`FinishTrade` 若取到结果，就调用 `GiveItem` 在机器上展示物品（`skin_in` 接 `idle_skin`），再清空 `queued_item` 与已选列表。店主 `SkinCollector` 负责台词。[screens/tradescreen.lua:315](../../../../raw/current/scripts/screens/tradescreen.lua#L315-L321) [screens/tradescreen.lua:624](../../../../raw/current/scripts/screens/tradescreen.lua#L624-L637) [screens/tradescreen.lua:667](../../../../raw/current/scripts/screens/tradescreen.lua#L667-L673) [screens/tradescreen.lua:697](../../../../raw/current/scripts/screens/tradescreen.lua#L697-L712) [screens/tradescreen.lua:1260](../../../../raw/current/scripts/screens/tradescreen.lua#L1260-L1261) [screens/tradescreen.lua:722](../../../../raw/current/scripts/screens/tradescreen.lua#L722-L745) [screens/tradescreen.lua:142](../../../../raw/current/scripts/screens/tradescreen.lua#L142) [screens/tradescreen.lua:647](../../../../raw/current/scripts/screens/tradescreen.lua#L647) [widgets/skincollector.lua:79](../../../../raw/current/scripts/widgets/skincollector.lua#L79-L93)

## 常见陷阱与限制

- **按目录判断新旧会漏掉调用。** 非 PS4 客户端启动走 Redux 主屏，沿多人菜单进入总览。旧多人菜单的 `OnSkinsButton` 会推入 `SkinsScreen`，它也能进交易屏。另有裤鞋预览用的 `SkinDebugScreen`，总览调试按钮只在 `SKIN_DEBUGGING` 为真时加入，本版默认关闭。[gamelogic.lua:39](../../../../raw/current/scripts/gamelogic.lua#L39-L44) [screens/redux/mainscreen.lua:16](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L16) [screens/redux/mainscreen.lua:216](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L216-L220) [screens/redux/multiplayermainscreen.lua:862](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L862-L875) [screens/multiplayermainscreen.lua:35](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L35) [screens/multiplayermainscreen.lua:502](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L502-L509) [screens/skinsscreen.lua:61](../../../../raw/current/scripts/screens/skinsscreen.lua#L61-L70) [screens/redux/playersummaryscreen.lua:337](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L337-L339) [skinsutils.lua:31](../../../../raw/current/scripts/skinsutils.lua#L31) [screens/redux/skindebugscreen.lua:163](../../../../raw/current/scripts/screens/redux/skindebugscreen.lua#L163-L174)
- **同名和导入都不足以证明挂载。** 在本版 `scripts/**/*.lua` 不分大小写查 `itemservercontactpopup`、`magicskincollector` 及拼接的屏幕和控件导入。前者有独立类，未见外部导入或构造，购买和编织直接构造名为 `ItemServerContactPopup` 的 `GenericWaitingPopup`。后者在宝库被导入，未见构造调用。[screens/redux/itemservercontactpopup.lua:1](../../../../raw/current/scripts/screens/redux/itemservercontactpopup.lua#L1-L7) [商城等待窗](../../../../raw/current/scripts/screens/redux/purchasepackpopup.lua#L515-L516) [screens/redux/barterscreen.lua:37](../../../../raw/current/scripts/screens/redux/barterscreen.lua#L37-L40) [screens/redux/mysteryboxscreen.lua:7](../../../../raw/current/scripts/screens/redux/mysteryboxscreen.lua#L7) [widgets/magicskincollector.lua:11](../../../../raw/current/scripts/widgets/magicskincollector.lua#L11-L19)
- **公告点开的是详情。** `EventAnnouncer` 挂 `SkinAnnouncement`。皮肤名非 `nil` 时点击图标会推入 `SkinsItemPopUp` 并隐藏公告，详情取名称、说明和图标。[widgets/eventannouncer.lua:33](../../../../raw/current/scripts/widgets/eventannouncer.lua#L33-L42) [widgets/skinannouncement.lua:54](../../../../raw/current/scripts/widgets/skinannouncement.lua#L54-L60) [screens/skinsitempopup.lua:106](../../../../raw/current/scripts/screens/skinsitempopup.lua#L106) [screens/skinsitempopup.lua:122](../../../../raw/current/scripts/screens/skinsitempopup.lua#L122-L141)
- **Klump 是暴食资源加载路径。** `main` 导入模块，`LoadAssets` 调 `LoadAccessibleKlumpFiles`。模块的预载开关为假。暴食正在进行，或 `IsPreviousFestivalEvent` 在往季表 `PREVIOUS_FESTIVAL_EVENTS_ORDER` 中找到任一暴食条目时，函数就遍历清单。有档案密钥的条目才交给 `TheSim` 加载文件或字符串。本版 `WORLD_FESTIVAL_EVENT` 仍为 `NONE`（独立的 `WORLD_SPECIAL_EVENT` 默认为冬季盛宴），往季表第二项是暴食第 1 季，故进入遍历分支，但 `klump_files` 返回空表，循环没有可加载项。不要把它当成商城皮肤解锁入口。[main.lua:257](../../../../raw/current/scripts/main.lua#L257) [gamelogic.lua:159](../../../../raw/current/scripts/gamelogic.lua#L159-L163) [klump.lua:1](../../../../raw/current/scripts/klump.lua#L1-L7) [klump.lua:21](../../../../raw/current/scripts/klump.lua#L21-L38) [constants.lua:1146](../../../../raw/current/scripts/constants.lua#L1146-L1157) [两类活动](../../../../raw/current/scripts/constants.lua#L858-L874) [klump.lua:47](../../../../raw/current/scripts/klump.lua#L47-L65) [klump_files.lua:2](../../../../raw/current/scripts/klump_files.lua#L2-L3)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。移除旧预览类，改按商品格和弹窗追踪。展示键、购买回调与库存实例分开，宝库和主菜单各有开箱路径。仅静态核对，未实机测试。
- 2026-12-12 按 Steam build 26797476 静态核对前端入口、面板数据、请求与回调、联机拥有权检查和 Klump 清单。
- 未覆盖原生绑定、平台支付、Klei 服务端鉴权与实际库存结算。未检出调用的结论限于本版 Lua 文本。
- 未运行游戏，未发起交易或兑换。

返回 [[index/reference/mechanisms/boundaries/index|非玩法与源码边界]]。
