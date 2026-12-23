---
title: 浏览游戏、快速加入与联机等待弹窗
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 区分普通浏览和节日快速匹配，排查筛选、加入提示、取消连接与断线重试。
aliases: [浏览游戏, 快速加入, ServerListingScreen, QuickJoinScreen, JoinServer, NetworkLoginPopup, ConnectingToGamePopup]
tags: [mechanism, ui, network]
dst_build: "steam-buildid:27519578"
sources:
  - gamelogic.lua
  - screens/redux/mainscreen.lua
  - screens/redux/multiplayermainscreen.lua
  - languages/chinese_s.po
  - screens/redux/connectingtogamepopup.lua
  - screens/redux/festivaleventscreen.lua
  - screens/redux/networkloginpopup.lua
  - screens/redux/genericwaitingpopup.lua
  - screens/redux/serverlistingscreen.lua
  - widgets/redux/playstylepicker.lua
  - widgets/redux/worldprogressionfilterpicker.lua
  - screens/redux/viewcustomizationmodalscreen.lua
  - networking.lua
  - screens/redux/quickjoinscreen.lua
  - mainfunctions.lua
  - screens/multiplayermainscreen.lua
  - screens/serverlistingscreen.lua
  - widgets/intentionpicker.lua
  - screens/viewcustomizationmodalscreen.lua
  - screens/quickjoinscreen.lua
  - screens/connectingtogamepopup.lua
reliability: verified
validation: source-reviewed
status: active
---

# 浏览游戏、快速加入与联机等待弹窗

## 快速判断

- **职责与适用**　非 PS4、非专服的启动分支加载 redux 主屏，从多人菜单进入「浏览游戏」。[平台分支](../../../../raw/current/scripts/gamelogic.lua#L39-L44) [显示主屏](../../../../raw/current/scripts/gamelogic.lua#L1195) [导入](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L16-L17) [切屏](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L218) [浏览类](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L17-L19) [按钮](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L961-L962) [简中名](../../../../raw/current/scripts/languages/chinese_s.po#L436710-L436712)
- **优先使用**　按下浏览按钮后先检查新用户分支，再取筛选条件、处理 `SHOWLAN`、传入会话与回调。追列表数据从这里进。[OnBrowseServersButton](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L827-L859)
- **重要副作用**　连接等待窗取消会通知取消加入、断线、弹屏并请求停专服。迁移中还调用 `DoRestart(false)`。[OnCancel](../../../../raw/current/scripts/screens/redux/connectingtogamepopup.lua#L7-L24)
- **修改边界**　普通菜单的「快速加入」受本地常量 `SHOW_QUICKJOIN = false` 阻断。活动启用时另有节日按钮，节日菜单自行创建快速匹配项。[译名](../../../../raw/current/scripts/languages/chinese_s.po#L437545-L437547) [开关](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L37) [插入条件](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L987-L994) [活动屏](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L767-L773) [活动菜单](../../../../raw/current/scripts/screens/redux/festivaleventscreen.lua#L95-L105)

## 关键流程

### 登录等待与入服等待

1. 主屏先检查数据收集设置。未走关闭分支时，若平台已登录或已有令牌，还要通过许可检查才会发起账号登录并压入 redux 登录窗。`OnUpdate` 在账号不再等待、库存不再下载时调 `OnLogin`。传入 `hadPendingConnection` 为真时不创建离线按钮。强制离线会取消两项工作，普通取消还会弹屏并回调恢复按钮。[发起](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L280-L298) [离线按钮](../../../../raw/current/scripts/screens/redux/networkloginpopup.lua#L3-L17) [轮询](../../../../raw/current/scripts/screens/redux/networkloginpopup.lua#L23-L29) [回调与清理](../../../../raw/current/scripts/screens/redux/networkloginpopup.lua#L52-L78) [恢复](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L230-L233)
2. 登录窗结束仍要看主屏回调。封禁、必须升级分支在前，令牌且通信成功或强制离线时，已有待连接请求则弹屏，否则转多人菜单。[onLogin](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L235-L258)
3. `GenericWaitingPopup` 的点号动画只表示等待。基类输入处理未接管且允许取消时，释放取消键调 `self:OnCancel()`，`Close` 也转此方法。替换关闭行为要保留具体子类的清理。[更新与取消](../../../../raw/current/scripts/screens/redux/genericwaitingpopup.lua#L43-L76) [连接窗继承](../../../../raw/current/scripts/screens/redux/connectingtogamepopup.lua#L1-L9)

### 列表、筛选和只读世界详情

| 操作 | 数据来源与边界 |
|---|---|
| 搜索与刷新 | `SearchForServers` 清选择和列表。在线视图且非离线模式调 `SearchServers(event_id)`，其余走 `SearchLANServers`。进入活动状态启动周期任务，重启先取消旧任务，失活停任务。`RefreshView` 淡变中返回，轮询时脏标志为假也返回，否则取列表、过滤并刷新行与所选数据。取消浏览另调 `StopSearchingServers`，淡出后按条件存偏好、执行可选回调并弹屏。[重置](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L902-L908) [搜索](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L927-L936) [切屏](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L392-L402) [任务](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L888-L899) [淡变](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L964-L966) [读取](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L983-L994) [取消](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L1815-L1837) |
| 风格与世界进度 | 风格按钮回传 ID，宿主更新并过滤。读取风格时强制设置优先，否则看 Profile。在线、无查询词且非任意风格时才按风格匹配。进度控件按命名空间与标签改共享表，回调在 `should_save` 下写 Profile。用筛选按钮收起进度层时重置滚动、重做过滤并显示网格。过滤字符串标签时，必须有却未开、禁止却已开或缺指定命名空间都能淘汰服务器。[风格挂载](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L157-L160) [焦点与点击](../../../../raw/current/scripts/widgets/redux/playstylepicker.lua#L58-L65) [读取风格](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L257-L261) [应用风格](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L264-L279) [风格条件](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L1577-L1582) [进度挂载](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L180-L185) [更新表](../../../../raw/current/scripts/widgets/redux/worldprogressionfilterpicker.lua#L109-L122) [读取与保存](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L290-L300) [收起与过滤](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L1970-L1988) [进度判断](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L1612-L1643) |
| 查看世界 | 取选中项缓存，必要时在沙箱解析 `world_gen_data`。处理结果非空才推详情屏。可切层、按类别取设置或生成选项，`IsEditable` 返回假，`SetTweak` 为空，取消弹屏。[解析](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L642-L659) [缓存](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L666-L675) [推屏](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L600-L604) [只读与切层](../../../../raw/current/scripts/screens/redux/viewcustomizationmodalscreen.lua#L190-L208) [退出](../../../../raw/current/scripts/screens/redux/viewcustomizationmodalscreen.lua#L244-L245) |

### 手选加入

1. `Join` 有选中项时，release 的 beta 标记命中先出版本提示。之后依次判断离线、主机平台在线普通列表语言不符、服务器暂停。后三项确认后带已提示标志重新调用 `Join`。放行后按 `should_save` 保存筛选与排序，再刷新最近记录、调用 `JoinServer`。[按钮](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L2141) [版本](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L414-L420) [警告分支](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L431-L465) [提交](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L474-L488)
2. `JoinServer` 在非迁移且满足「专服或无 owner 标志」时，先看服务器是否禁用客户端模组且本机有启用项，命中则提示。再看服务器是否启用模组且 Profile 要求警告。通过后，有密码且没有非空覆盖值时才询问密码。[客户端提示](../../../../raw/current/scripts/networking.lua#L628-L641) [服务器警告](../../../../raw/current/scripts/networking.lua#L557-L561) [继续](../../../../raw/current/scripts/networking.lua#L593-L598) [跳过](../../../../raw/current/scripts/networking.lua#L622-L624) [密码](../../../../raw/current/scripts/networking.lua#L517-L553)
3. `JoinServerResponse(false, guid, password, row)` 返回真才调 `DisableAllDLC`，随后无论返回值都请求显示连接窗。活动屏已为连接窗、快速加入或云服等待时不重复压窗。[实际导入](../../../../raw/current/scripts/networking.lua#L6) [发送、显示与撤销](../../../../raw/current/scripts/networking.lua#L492-L514)

## 典型接入

### 节日匹配失败后为何跳到下一服

从多人菜单进入活动屏前会检查是否需要提示离线或模组问题。活动屏传游戏模式、评分函数及开服和浏览回调。除 dev 指定测试服特例外，该评分要求无密码、未满、允许新人且 ping 非负并小于 300。[活动入口检查](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L777-L793) [活动评分](../../../../raw/current/scripts/screens/redux/festivaleventscreen.lua#L115-L140)

快速加入自行搜索，更新计时到点尝试选服，好友专用与群组资格等先过滤，评分非负才入候选。多项时先按分数和延迟截取，再打乱并按分数重排。同分时不能保证最小延迟先试。[参数](../../../../raw/current/scripts/screens/redux/festivaleventscreen.lua#L143-L148) [搜索](../../../../raw/current/scripts/screens/redux/quickjoinscreen.lua#L35-L48) [资格](../../../../raw/current/scripts/screens/redux/quickjoinscreen.lua#L76-L86) [候选](../../../../raw/current/scripts/screens/redux/quickjoinscreen.lua#L183-L209) [排序](../../../../raw/current/scripts/screens/redux/quickjoinscreen.lua#L148-L180)

有候选时停搜索、排队，由更新函数消费标志。`JoinGame` 用原始索引重取条目，取到后直接发空密码响应。断线处理若走到活动屏分派，普通连接窗被弹出，快速加入则撤销、断线并交 `TryNextServer`，有剩余且未达上限就再次排队，否则出选择框。用户主动取消走 `Close`，停搜索、取消加入并出栈。[候选与超时](../../../../raw/current/scripts/screens/redux/quickjoinscreen.lua#L215-L240) [消费](../../../../raw/current/scripts/screens/redux/quickjoinscreen.lua#L127-L140) [直发](../../../../raw/current/scripts/screens/redux/quickjoinscreen.lua#L282-L296) [断线分派](../../../../raw/current/scripts/mainfunctions.lua#L1901-L1909) [重试上限](../../../../raw/current/scripts/screens/redux/quickjoinscreen.lua#L251-L260) [取消](../../../../raw/current/scripts/screens/redux/quickjoinscreen.lua#L307-L320)

## 常见陷阱与限制

旧多人菜单构造了浏览和快速加入两个按钮，回调分别能推入旧列表和旧快速加入屏。但两套 `menu_items` 都收录了 `browse_button`，`quickjoin_button` 的插入语句则已注释，因而这份菜单没有快速加入项。旧列表用 `IntentionPicker` 回传意向，查看世界挂旧 `CustomizationList`。旧连接窗也定义取消逻辑。按上文主屏与网络模块的导入定位当前入口，修改这些旧分支不会替换所述 redux 实例。[旧导入](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L32-L34) [旧回调](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L541-L564) [绑定与构造](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L735-L742) [实际菜单](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L750-L782) [意向](../../../../raw/current/scripts/screens/serverlistingscreen.lua#L125-L128) [回调](../../../../raw/current/scripts/widgets/intentionpicker.lua#L50-L53) [旧详情](../../../../raw/current/scripts/screens/serverlistingscreen.lua#L489) [旧列表](../../../../raw/current/scripts/screens/viewcustomizationmodalscreen.lua#L136) [旧直发](../../../../raw/current/scripts/screens/quickjoinscreen.lua#L320-L329) [旧取消](../../../../raw/current/scripts/screens/connectingtogamepopup.lua#L98-L109)

## 验证记录

- 2026-12-12 静态核对 Steam build 26797476 的登录回调、搜索刷新、两路加入、弹窗取消和断线分派。
- 未核 PS4 入口、活动实际开放状态、原生联网及认证结果。
- 未运行游戏。

关联入口见 [[reference/mechanisms/frontend/server-slot-management|服名偏好与活动云服]]、[[reference/mechanisms/frontend/lobby-character-selection|入场选人与生成请求]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/frontend/index|前端界面]]。
