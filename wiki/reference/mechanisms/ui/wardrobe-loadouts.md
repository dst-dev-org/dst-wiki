---
title: 衣柜与目标换装的网格、预览和提交
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 按玩家、稻草人、皮弗娄牛和寄居蟹隐士区分游戏内提交与取消，另查前端衣柜保存。
aliases: [衣柜换装, 稻草人换装, 皮弗娄牛装扮, 寄居蟹隐士换装, WardrobeScreen, GridGroomerPopupScreen, LoadoutSelect_hermitcrab]
tags: [mechanism, ui, lifecycle]
dst_build: "steam-buildid:27519578"
sources:
  - screens/playerhud.lua
  - screens/wardrobepopup.lua
  - screens/scarecrowclothingpopup.lua
  - screens/redux/playersummaryscreen.lua
  - screens/redux/wardrobescreen.lua
  - playerprofile.lua
  - popupmanager.lua
  - actions.lua
  - components/wardrobe.lua
  - components/groomer.lua
  - stategraphs/SGwilson.lua
  - languages/chinese_s.po
  - prefabs/wardrobe.lua
  - screens/redux/wardrobepopupgridloadout.lua
  - prefabs/scarecrow.lua
  - screens/redux/scarecrowpopupgridloadout.lua
  - screens/redux/groomerpopupgridloadout.lua
  - widgets/redux/loadoutselect_beefalo.lua
  - prefabs/hermithouse.lua
  - screens/redux/hermitcrabwardrobepopupgridloadout.lua
  - widgets/redux/loadoutselect_hermitcrab.lua
  - prefabs/beefalo_groomer.lua
  - stategraphs/SGBeefalo.lua
  - prefabs/hermitcrab.lua
  - widgets/screen.lua
  - widgets/widget.lua
reliability: verified
validation: source-reviewed
status: active
---

# 衣柜与目标换装的网格、预览和提交

## 快速判断

- **优先使用**　游戏内先查 `PlayerHud` 导入的四个 Redux 网格屏，再按 `POPUPS` 类型和目标选实例。旧 `wardrobepopup`、`scarecrowclothingpopup` 挂的是 `DressupPanel`，未接到这四个构造点。旧屏关闭会从 `dressup` 读取搭配、通知 `WARDROBE` 并调用 `dressup:OnClose`。[wardrobepopup.lua:135](../../../../raw/current/scripts/screens/wardrobepopup.lua#L135-L148) [scarecrowclothingpopup.lua:121](../../../../raw/current/scripts/screens/scarecrowclothingpopup.lua#L121-L134) [playerhud.lua:61](../../../../raw/current/scripts/screens/playerhud.lua#L61-L64) [wardrobepopup.lua:44](../../../../raw/current/scripts/screens/wardrobepopup.lua#L44-L45) [scarecrowclothingpopup.lua:32](../../../../raw/current/scripts/screens/scarecrowclothingpopup.lua#L32-L34)
- **重要副作用**　玩家总览的角色模型点击后走前端 `WardrobeScreen(profile, character)`。它默认选 `base`，激活刷新各子页库存。取消松开若交给该屏处理，会先写角色搭配再淡回。`SetSkinsForCharacter` 标脏、浅拷贝并调用保存。[playersummaryscreen.lua:260](../../../../raw/current/scripts/screens/redux/playersummaryscreen.lua#L260-L268) [wardrobescreen.lua:14](../../../../raw/current/scripts/screens/redux/wardrobescreen.lua#L14-L27) [wardrobescreen.lua:405](../../../../raw/current/scripts/screens/redux/wardrobescreen.lua#L405-L417) [wardrobescreen.lua:448](../../../../raw/current/scripts/screens/redux/wardrobescreen.lua#L448-L459) [wardrobescreen.lua:227](../../../../raw/current/scripts/screens/redux/wardrobescreen.lua#L227-L235) [playerprofile.lua:301](../../../../raw/current/scripts/playerprofile.lua#L301-L314)
- **修改边界**　玩家、稻草人使用 `WARDROBE`，牛和寄居蟹隐士另有各自的消息格式。控件预览、关闭上报和主模拟应用是三个检查点。[popupmanager.lua:105](../../../../raw/current/scripts/popupmanager.lua#L105-L146)

## 关键流程

### 动作返回成功却没有打开换装屏

`CHANGEIN` 选 `wardrobe` 或 `groomer`，后者存在时优先。通过 `CanBeginChanging` 后仍要 `CanEntitySeeTarget` 才调 `BeginChanging`，看不见时该分支也返回真。组件把操作者登记到 `changers`，监听该玩家的 `onremove` 和 `ms_closepopup`。传入 `openwardrobe` 的目标取决于 `canbedressed`。[actions.lua:2801](../../../../raw/current/scripts/actions.lua#L2801-L2824) [wardrobe.lua:109](../../../../raw/current/scripts/components/wardrobe.lua#L109-L140) [groomer.lua:122](../../../../raw/current/scripts/components/groomer.lua#L122-L160)

状态机发现目标带 `groomer`，就取 `GetOccupant()` 并断言非空，优先取组件指定的弹窗类型，缺省 `GROOMER`，传入占用者和操作玩家。其余走 `WARDROBE` 并传原目标。客户端 `fn` 检查 HUD，再开关对应屏。[SGwilson.lua:6826](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L6826-L6834) [popupmanager.lua:109](../../../../raw/current/scripts/popupmanager.lua#L109-L146)

| 对象 | 创建与初值 | 取消与提交 |
|---|---|---|
| 玩家自己，普通衣柜 [chinese_s.po:354550](../../../../raw/current/scripts/languages/chinese_s.po#L354550-L354552) | `WARDROBE` 无目标。HUD 传本地玩家、资料和近期礼物。屏幕从客户端表取初值，备份默认搭配，可用第一件礼物替换对应槽再挂 `LoadoutSelect`。[wardrobe.lua:114](../../../../raw/current/scripts/prefabs/wardrobe.lua#L114-L118) [wardrobe.lua:18](../../../../raw/current/scripts/components/wardrobe.lua#L18-L27) [playerhud.lua:527](../../../../raw/current/scripts/screens/playerhud.lua#L527-L552) [wardrobepopupgridloadout.lua:53](../../../../raw/current/scripts/screens/redux/wardrobepopupgridloadout.lua#L53-L90) | 取消把选中表换回初值，仍走普通关闭。允许离线皮肤或在线时用所选表，再校验基础皮肤、服装及所有权，回传 `base/body/hand/legs/feet`。不满足在线与离线支持条件时从空表走回退。[wardrobepopupgridloadout.lua:179](../../../../raw/current/scripts/screens/redux/wardrobepopupgridloadout.lua#L179-L221) |
| 友善的稻草人 [chinese_s.po:351770](../../../../raw/current/scripts/languages/chinese_s.po#L351770-L351772) | `SetCanBeDressed(true)`。HUD 对 `WARDROBE` 的非空目标直接用稻草人网格，传目标、玩家和资料。控件以目标 prefab 与初值建 `LoadoutSelect`。[scarecrow.lua:200](../../../../raw/current/scripts/prefabs/scarecrow.lua#L200-L202) [playerhud.lua:527](../../../../raw/current/scripts/screens/playerhud.lua#L527-L534) [scarecrowpopupgridloadout.lua:34](../../../../raw/current/scripts/screens/redux/scarecrowpopupgridloadout.lua#L34-L45) | 取消重置后 `Close()` 无皮肤参数，提前弹屏返回。应用分支 `Close(true)` 才提交五槽。[scarecrowpopupgridloadout.lua:132](../../../../raw/current/scripts/screens/redux/scarecrowpopupgridloadout.lua#L132-L178) |
| 皮弗娄牛 [chinese_s.po:342000](../../../../raw/current/scripts/languages/chinese_s.po#L342000-L342002) | `GROOMER` 要有目标，从 `target.skins` 读五个值。选择器在支持离线皮肤或在线时建身体、角、头、脚、尾五个面板，默认身体。[loadoutselect_beefalo.lua:18](../../../../raw/current/scripts/widgets/redux/loadoutselect_beefalo.lua#L18-L22) [playerhud.lua:588](../../../../raw/current/scripts/screens/playerhud.lua#L588-L598) [groomerpopupgridloadout.lua:56](../../../../raw/current/scripts/screens/redux/groomerpopupgridloadout.lua#L56-L69) [loadoutselect_beefalo.lua:57](../../../../raw/current/scripts/widgets/redux/loadoutselect_beefalo.lua#L57-L63) [loadoutselect_beefalo.lua:83](../../../../raw/current/scripts/widgets/redux/loadoutselect_beefalo.lua#L83-L110) [loadoutselect_beefalo.lua:151](../../../../raw/current/scripts/widgets/redux/loadoutselect_beefalo.lua#L151-L155) | 取消重置，再 `Close(true)` 将 `cancel` 置真。回传顺序为 `beef_body/horn/head/feet/tail`（各槽均有 `beef_` 前缀）后接取消标志。[groomerpopupgridloadout.lua:156](../../../../raw/current/scripts/screens/redux/groomerpopupgridloadout.lua#L156-L208) |
| 寄居蟹隐士 [chinese_s.po:346530](../../../../raw/current/scripts/languages/chinese_s.po#L346530-L346532) | 可换装的房屋配置 `occupantisself`，传来的是房子。读取 `target.hermitcrab_skin`，空时回退 `hermitcrab_none`。支持离线皮肤或在线时仅建 `base` 面板，配置 `npccharacter = "hermitcrab"`。[loadoutselect_hermitcrab.lua:15](../../../../raw/current/scripts/widgets/redux/loadoutselect_hermitcrab.lua#L15-L19) [hermithouse.lua:733](../../../../raw/current/scripts/prefabs/hermithouse.lua#L733-L736) [hermithouse.lua:834](../../../../raw/current/scripts/prefabs/hermithouse.lua#L834-L842) [groomer.lua:118](../../../../raw/current/scripts/components/groomer.lua#L118-L120) [playerhud.lua:636](../../../../raw/current/scripts/screens/playerhud.lua#L636-L652) [hermitcrabwardrobepopupgridloadout.lua:54](../../../../raw/current/scripts/screens/redux/hermitcrabwardrobepopupgridloadout.lua#L54-L66) [loadoutselect_hermitcrab.lua:62](../../../../raw/current/scripts/widgets/redux/loadoutselect_hermitcrab.lua#L62-L66) [loadoutselect_hermitcrab.lua:92](../../../../raw/current/scripts/widgets/redux/loadoutselect_hermitcrab.lua#L92-L110) | 取消也走 `Close(true)`，实际只回传 `base, cancel`。基础皮肤缺失、等于角色名、空或未拥有时回退默认。[hermitcrabwardrobepopupgridloadout.lua:153](../../../../raw/current/scripts/screens/redux/hermitcrabwardrobepopupgridloadout.lua#L153-L195) |

### 主模拟收到关闭消息后

弹窗收发与压屏规则见 [[reference/mechanisms/ui/dialogs-and-subscreens|弹窗与子面板切换]]。`openwardrobe` 退出时按保存的类型通知隐藏，未进入换装时另有控制恢复与普通衣柜补关分支。[SGwilson.lua:6852](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L6852-L6870)

- **普通衣柜与稻草人**　`Wardrobe` 对匹配消息按序解包。操作者须在用，提交非空、仍处于 `openwardrobe` 且具备 `skinner` 才进入应用分支。自身搭配比较差异，无变化直接结束。目标换装进 `dressupwardrobe`，稻草人未烧毁时调度变身回调，目标有 `skinner` 才应用服装。`EndChanging` 解绑玩家监听。[wardrobe.lua:35](../../../../raw/current/scripts/components/wardrobe.lua#L35-L50) [wardrobe.lua:152](../../../../raw/current/scripts/components/wardrobe.lua#L152-L173) [wardrobe.lua:186](../../../../raw/current/scripts/components/wardrobe.lua#L186-L257) [wardrobe.lua:260](../../../../raw/current/scripts/components/wardrobe.lua#L260-L275) [scarecrow.lua:84](../../../../raw/current/scripts/prefabs/scarecrow.lua#L84-L107)
- **牛与房屋**　`Groomer` 让宿主解析消息，解析出数据且未取消才尝试激活，然后结束交互、移除玩家和自身 `unhitched` 监听。激活要求仍在开启状态、有占用者、通过宿主检查。换装回调执行时再取占用者。角色进入 `dressupwardrobe` 后超时执行回调，中断退出若回调仍在也会执行。[groomer.lua:35](../../../../raw/current/scripts/components/groomer.lua#L35-L48) [groomer.lua:174](../../../../raw/current/scripts/components/groomer.lua#L174-L196) [groomer.lua:208](../../../../raw/current/scripts/components/groomer.lua#L208-L244) [SGwilson.lua:6996](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L6996-L7018) [SGwilson.lua:7029](../../../../raw/current/scripts/stategraphs/SGwilson.lua#L7029-L7048)
- 牛的装扮站开始检查会拒绝没有占用者或带胡须组件但毛量低于阈值的情形。[beefalo_groomer.lua:142](../../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L142-L149) 激活检查 `skinner_beefalo` 和搭配差异。牛的 `skin_change` 状态到时间点或退出时执行尚未消费的回调，宿主应用五槽并发 `dressedup`。[beefalo_groomer.lua:239](../../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L239-L248) [beefalo_groomer.lua:157](../../../../raw/current/scripts/prefabs/beefalo_groomer.lua#L157-L189) [SGBeefalo.lua:248](../../../../raw/current/scripts/stategraphs/SGBeefalo.lua#L248-L284)
- 房屋比较网络字段与提交的 `base`。有隐士时先写 `hermitcrab_skinrequest`，若其已在 `limbo` 则立即调用，否则入住回调也检查请求。非默认皮肤要求操作者仍有效，默认分支清皮肤，房子有效且有同步字段时更新该字段。[hermithouse.lua:707](../../../../raw/current/scripts/prefabs/hermithouse.lua#L707-L729) [hermithouse.lua:409](../../../../raw/current/scripts/prefabs/hermithouse.lua#L409-L415) [hermithouse.lua:844](../../../../raw/current/scripts/prefabs/hermithouse.lua#L844-L847) [hermitcrab.lua:1780](../../../../raw/current/scripts/prefabs/hermitcrab.lua#L1780-L1796)

## 典型接入

### 预览变化但关窗后没有生效

先在牛或隐士的 `_SelectSkin` 对照 `preview_skins` 和 `selected_skins`。选择或未拥有时可写预览，这个方法只有在已拥有且选中时才把该项写进选中表。再查关闭参数、取消位与宿主门禁。牛屏对各槽的清空条件把活动检查、合法服装检查和拥有检查的否定用 **且** 相连。牛年活动未开启时第一项检查返回真，该清空分支不会执行，不能将它当作独立的所有权门禁。[loadoutselect_beefalo.lua:269](../../../../raw/current/scripts/widgets/redux/loadoutselect_beefalo.lua#L269-L293) [loadoutselect_hermitcrab.lua:207](../../../../raw/current/scripts/widgets/redux/loadoutselect_hermitcrab.lua#L207-L233) [groomerpopupgridloadout.lua:197](../../../../raw/current/scripts/screens/redux/groomerpopupgridloadout.lua#L197-L203) [groomerpopupgridloadout.lua:223](../../../../raw/current/scripts/screens/redux/groomerpopupgridloadout.lua#L223-L239)

检查返回路径时，牛和隐士网格激活会刷新现有子页，销毁会解除自动暂停请求，沿栈顶清理连续标记 `owned_by_wardrobe` 的弹窗。HUD 的关闭方法遇到栈顶 `ItemServerContactPopup` 会延后 0.2 秒再试。[groomerpopupgridloadout.lua:104](../../../../raw/current/scripts/screens/redux/groomerpopupgridloadout.lua#L104-L136) [hermitcrabwardrobepopupgridloadout.lua:101](../../../../raw/current/scripts/screens/redux/hermitcrabwardrobepopupgridloadout.lua#L101-L133) [playerhud.lua:556](../../../../raw/current/scripts/screens/playerhud.lua#L556-L577) [playerhud.lua:612](../../../../raw/current/scripts/screens/playerhud.lua#L612-L633) [playerhud.lua:666](../../../../raw/current/scripts/screens/playerhud.lua#L666-L687)

## 常见陷阱与限制

- 玩家和牛的网格构造都给 `Screen` 传 `GridWardrobePopupScreen`。HUD 的两个查询分别比较 `WardrobePopupScreen` 或稻草人名、`GroomerPopupScreen`。按初始名称，这两个网格不会命中各自的查询。调试先核对 HUD 实例和栈顶身份。[wardrobepopupgridloadout.lua:14](../../../../raw/current/scripts/screens/redux/wardrobepopupgridloadout.lua#L14-L15) [groomerpopupgridloadout.lua:16](../../../../raw/current/scripts/screens/redux/groomerpopupgridloadout.lua#L16-L20) [screen.lua:4](../../../../raw/current/scripts/widgets/screen.lua#L4-L6) [widget.lua:1](../../../../raw/current/scripts/widgets/widget.lua#L1-L5) [playerhud.lua:1193](../../../../raw/current/scripts/screens/playerhud.lua#L1193-L1201)
- 玩家网格销毁时写回此前备份的 `previous_default_skins`。牛和隐士销毁也传同名字段，但核对这两个屏幕文件只见读取，不能照搬玩家屏的恢复结论。[wardrobepopupgridloadout.lua:127](../../../../raw/current/scripts/screens/redux/wardrobepopupgridloadout.lua#L127-L145) [groomerpopupgridloadout.lua:104](../../../../raw/current/scripts/screens/redux/groomerpopupgridloadout.lua#L104-L110) [hermitcrabwardrobepopupgridloadout.lua:101](../../../../raw/current/scripts/screens/redux/hermitcrabwardrobepopupgridloadout.lua#L101-L107)

## 验证记录

- 源码审阅覆盖动作、目标分流、预览、关窗参数、主模拟接收、换装回调与屏幕清理。
- 未覆盖库存服务最终授权、全部礼物与预设、第三方目标及存盘结果。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/ui/screens-and-panels-index|界面控件、聊天与弹窗]]。
