---
title: 平台专用界面、试玩与反馈入口
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 按平台和调用方区分 PS4 主屏、Rail 提示、试玩计时与促销，定位片尾字幕、邮件订阅及新旧反馈界面的实际入口。
aliases: [PS4 主菜单, PC 分屏, 健康警告, 试玩到期, DemoTimer, 片尾字幕, 邮件订阅, FeedbackScreen, BugReportScreen]
tags: [mechanism, ui]
dst_build: "steam-buildid:27519578"
sources:
  - consolescreensettings.lua
  - feedback.lua
  - frontend.lua
  - gamelogic.lua
  - main.lua
  - mainfunctions.lua
  - poc_feedback_stack.lua
  - screens/bugreportscreen.lua
  - screens/controlsscreen_ps4.lua
  - screens/creditsscreen.lua
  - screens/demooverpopup.lua
  - screens/emailsignupscreen.lua
  - screens/healthwarningpopup.lua
  - screens/mainscreen_ps4.lua
  - screens/moviedialog.lua
  - screens/multiplayermainscreen.lua
  - screens/optionsscreen_ps4.lua
  - screens/redux/compendiumscreen.lua
  - screens/redux/feedbackscreen.lua
  - screens/redux/mainscreen.lua
  - screens/redux/multiplayermainscreen.lua
  - screens/redux/panels/cinematicspanel.lua
  - screens/submittingbugreportpopup.lua
  - splitscreenutils_pc.lua
  - strings.lua
  - update.lua
  - upsell.lua
  - util/screenshotter.lua
  - widgets/controls.lua
  - widgets/demotimer.lua
reliability: verified
validation: source-reviewed
status: active
---

# 平台专用界面、试玩与反馈入口

## 快速判断

- **职责与适用**　这些脚本处理平台提示、展示与外部服务。查模组界面为何没出现时，先区分模块加载、控件挂载和服务回调。比如 HUD 加载了试玩计时器，创建条件却写死为 `false`。[widgets/controls.lua:20](../../../../raw/current/scripts/widgets/controls.lua#L20) [widgets/controls.lua:255](../../../../raw/current/scripts/widgets/controls.lua#L255-L259)
- **优先使用**　查主屏从 `gamelogic` 选类处开始。只有 `PLATFORM == "PS4"` 选专用屏，其余平台在非专服分支取 [[reference/mechanisms/frontend/main-menu-options|Redux 主菜单]]。[gamelogic.lua:39](../../../../raw/current/scripts/gamelogic.lua#L39-L44)
- **重要副作用**　反馈屏默认开启日志、截图、存档三个提交标志，发送时交给原生接口。排查界面无需真的提交。[screens/redux/feedbackscreen.lua:183](../../../../raw/current/scripts/screens/redux/feedbackscreen.lua#L183-L185) [screens/redux/feedbackscreen.lua:350](../../../../raw/current/scripts/screens/redux/feedbackscreen.lua#L350-L364)
- **修改边界**　Lua 能确认触发请求和弹窗变化，不能据此判断平台购买状态的来源或反馈是否送达。[mainfunctions.lua:991](../../../../raw/current/scripts/mainfunctions.lua#L991-L996) [screens/redux/feedbackscreen.lua:429](../../../../raw/current/scripts/screens/redux/feedbackscreen.lua#L429-L444)

## 关键流程

### 平台界面与通用工具

| 查询对象 | 挂载与行为 |
|---|---|
| PS4 设置和按键图 | 主屏的 `OnControl` 在存储不可用时直接返回。选项子菜单连接设置、按键图和制作人员名单。设置屏保存时将音量、振动等写给 `Profile`，按键图随设备类型切换 DualShock 4 和 Vita 布局。[screens/mainscreen_ps4.lua:17](../../../../raw/current/scripts/screens/mainscreen_ps4.lua#L17-L18) [screens/mainscreen_ps4.lua:133](../../../../raw/current/scripts/screens/mainscreen_ps4.lua#L133-L137) [screens/mainscreen_ps4.lua:150](../../../../raw/current/scripts/screens/mainscreen_ps4.lua#L150-L156) [screens/mainscreen_ps4.lua:177](../../../../raw/current/scripts/screens/mainscreen_ps4.lua#L177-L200) [screens/optionsscreen_ps4.lua:158](../../../../raw/current/scripts/screens/optionsscreen_ps4.lua#L158-L169) [screens/controlsscreen_ps4.lua:102](../../../../raw/current/scripts/screens/controlsscreen_ps4.lua#L102-L110) [screens/controlsscreen_ps4.lua:141](../../../../raw/current/scripts/screens/controlsscreen_ps4.lua#L141-L160) |
| 分屏判断 | 前端加载 `splitscreenutils_pc`。在本版 `IsConsole()` 识别的 PS4、XBONE、SWITCH 上，模块直接返回。其余分支提供兼容桩，`IsGameInstance` 仅认 Player1，`IsSplitScreen` 和 `HaveMultipleViewports` 均返回假。[frontend.lua:17](../../../../raw/current/scripts/frontend.lua#L17) [main.lua:9](../../../../raw/current/scripts/main.lua#L9-L11) [splitscreenutils_pc.lua:9](../../../../raw/current/scripts/splitscreenutils_pc.lua#L9-L31) |
| 命令控制台 | `ConsoleScreenSettings` 由游戏逻辑实例化并加载，保存命令历史与补全展开状态。查命令回填见 [[reference/mechanisms/ui/player-list-and-console#控制台历史的显示回填与执行|控制台历史]]。[gamelogic.lua:1267](../../../../raw/current/scripts/gamelogic.lua#L1267) [gamelogic.lua:1285](../../../../raw/current/scripts/gamelogic.lua#L1285) [consolescreensettings.lua:16](../../../../raw/current/scripts/consolescreensettings.lua#L16-L22) [consolescreensettings.lua:62](../../../../raw/current/scripts/consolescreensettings.lua#L62-L82) |
| Rail 健康警告 | `Start` 在 `IsRail()` 且 `RUN_GLOBAL_INIT` 为真时推屏。点击全屏图片不会关闭提示，定时任务在 7.75 秒后开始淡出，回调移除栈顶屏幕后再淡入。[main.lua:45](../../../../raw/current/scripts/main.lua#L45-L47) [mainfunctions.lua:1467](../../../../raw/current/scripts/mainfunctions.lua#L1467-L1470) [screens/healthwarningpopup.lua:8](../../../../raw/current/scripts/screens/healthwarningpopup.lua#L8-L21) |

### 片头、片尾与订阅

- **片头与片尾**　PS4 主屏更新时按 `ShouldPlayIntroMovie()` 决定是否推入影片屏。Redux 则可从 [[reference/mechanisms/ui/compendium-panels|资料面板]] 的 `cinematics` 进入影片或制作人员名单，`IsSteam()` 限制的是额外的视频频道按钮。影片屏检测播放完成后清理视频，退出时调用所传回调。名单屏自行翻页，松开取消键可淡回。[screens/mainscreen_ps4.lua:251](../../../../raw/current/scripts/screens/mainscreen_ps4.lua#L251-L262) [screens/redux/multiplayermainscreen.lua:877](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L877-L879) [screens/redux/multiplayermainscreen.lua:964](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L964) [screens/redux/compendiumscreen.lua:66](../../../../raw/current/scripts/screens/redux/compendiumscreen.lua#L66) [screens/redux/compendiumscreen.lua:88](../../../../raw/current/scripts/screens/redux/compendiumscreen.lua#L88) [screens/redux/panels/cinematicspanel.lua:53](../../../../raw/current/scripts/screens/redux/panels/cinematicspanel.lua#L53-L70) [screens/moviedialog.lua:39](../../../../raw/current/scripts/screens/moviedialog.lua#L39-L59) [screens/creditsscreen.lua:199](../../../../raw/current/scripts/screens/creditsscreen.lua#L199-L221)
- **邮件订阅**　Redux 主屏保留 `EmailSignup()` 推屏方法，订阅按钮的回调见旧版多人菜单。Redux 主屏导入的是另一份多人菜单，未见其绑定此按钮。若进入表单，`Save` 检查邮箱和出生日期后才发 POST。回调时仍有提交窗、请求成功且返回码为 200 时才显示成功。[screens/redux/mainscreen.lua:15](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L15-L16) [screens/redux/mainscreen.lua:322](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L322-L324) [screens/multiplayermainscreen.lua:590](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L590-L593) [screens/multiplayermainscreen.lua:845](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L845) [screens/emailsignupscreen.lua:89](../../../../raw/current/scripts/screens/emailsignupscreen.lua#L89-L114) [screens/emailsignupscreen.lua:117](../../../../raw/current/scripts/screens/emailsignupscreen.lua#L117-L134) [screens/emailsignupscreen.lua:50](../../../../raw/current/scripts/screens/emailsignupscreen.lua#L50-L65)

### 试玩计时与到期处理

1. **HUD 倒计时**　`DemoTimer` 的更新逻辑在有持有者且未购买时显示剩余时间或到期文字。购买按钮会调 `ShowUpsellScreen(false)`。HUD 创建分支被常量 `false` 禁用。[widgets/demotimer.lua:13](../../../../raw/current/scripts/widgets/demotimer.lua#L13-L16) [widgets/demotimer.lua:34](../../../../raw/current/scripts/widgets/demotimer.lua#L34-L48)
2. **促销请求**　`Update` 另调 `CheckDemoTimeout`。购买表中没有 `GAME`、游玩时间严格超过 `TUNING.DEMO_TIME`、未处于 `DEMO_QUITTING` 且促销状态为空时，才发超时促销 UI 请求并调 `SetPause(true, "upsell")`。游玩时间取当前时间与激活时记录值之差，未记录时为零。[update.lua:224](../../../../raw/current/scripts/update.lua#L224-L227) [upsell.lua:6](../../../../raw/current/scripts/upsell.lua#L6-L14) [upsell.lua:28](../../../../raw/current/scripts/upsell.lua#L28-L35) [upsell.lua:57](../../../../raw/current/scripts/upsell.lua#L57-L64) [gamelogic.lua:344](../../../../raw/current/scripts/gamelogic.lua#L344-L346) [gamelogic.lua:711](../../../../raw/current/scripts/gamelogic.lua#L711-L724)
3. **关闭促销**　收到 `upsell_closed` 后同步重读购买状态、清掉促销状态并调 `SetPause(false)`。若已标记退出或仍未购买且超时，且 `ThePlayer` 存在，就向它发 `quit` 事件。事件发出不能证明进程已退出。[mainfunctions.lua:1314](../../../../raw/current/scripts/mainfunctions.lua#L1314-L1322) [upsell.lua:66](../../../../raw/current/scripts/upsell.lua#L66-L87)
4. **Rail 到期弹窗**　`DoResetAction` 在无重置动作、未走纹理信息分支并显示主屏后，才对 `WIN32_RAIL` 检查 `TheSim:IsDemoExpired()`。显式 `LOAD_FRONTEND` 分支没有这一步。弹窗退出按钮经动画调用仍保留的 `RequestShutdown` 回调，更新时若已不过期则先清回调再关闭。[gamelogic.lua:1156](../../../../raw/current/scripts/gamelogic.lua#L1156-L1157) [gamelogic.lua:1191](../../../../raw/current/scripts/gamelogic.lua#L1191-L1197) [gamelogic.lua:1204](../../../../raw/current/scripts/gamelogic.lua#L1204-L1221) [gamelogic.lua:1117](../../../../raw/current/scripts/gamelogic.lua#L1117-L1122) [screens/demooverpopup.lua:65](../../../../raw/current/scripts/screens/demooverpopup.lua#L65-L78) [screens/demooverpopup.lua:89](../../../../raw/current/scripts/screens/demooverpopup.lua#L89-L104)

### 反馈从哪里打开，怎样判断提交结果

- **入口**　`TheSim:FeedbackEnabled()` 控制截图器初始化和前端对 `CONTROL_SEND_FEEDBACK` 的处理。已有待处理截图或错误界面时 `StartFeedback` 返回，栈中已有反馈屏也不再请求截图。截图就绪回调才推入 Redux 反馈屏并保存 `TheFeedbackScreen`。[main.lua:382](../../../../raw/current/scripts/main.lua#L382-L385) [frontend.lua:420](../../../../raw/current/scripts/frontend.lua#L420-L424) [feedback.lua:1](../../../../raw/current/scripts/feedback.lua#L1-L10) [feedback.lua:13](../../../../raw/current/scripts/feedback.lua#L13-L34) [util/screenshotter.lua:28](../../../../raw/current/scripts/util/screenshotter.lua#L28-L37)
- **提交**　摘要为空会禁用发送按钮。发送方法用 `submitting` 防重入，推入通用等待窗后调用 `CreateFeedback`，立即返回空串会弹错。[screens/redux/feedbackscreen.lua:278](../../../../raw/current/scripts/screens/redux/feedbackscreen.lua#L278-L286) [screens/redux/feedbackscreen.lua:461](../../../../raw/current/scripts/screens/redux/feedbackscreen.lua#L461-L469) [screens/redux/feedbackscreen.lua:330](../../../../raw/current/scripts/screens/redux/feedbackscreen.lua#L330-L342) [screens/redux/feedbackscreen.lua:353](../../../../raw/current/scripts/screens/redux/feedbackscreen.lua#L353-L382)
- **回调**　全局回调转交给仍在的反馈屏。提交中收到结果就撤等待窗、显示感谢，未按响应码判断成功。确认后经 `CancelFeedback` 撤销暂停请求、清全局引用并弹出反馈屏。[main.lua:548](../../../../raw/current/scripts/main.lua#L548-L557) [screens/redux/feedbackscreen.lua:420](../../../../raw/current/scripts/screens/redux/feedbackscreen.lua#L420-L444)

## 常见陷阱与限制

**旧缺陷报告屏各自处理结果。** `BugReportScreen` 直接按 `FileBugReport` 返回值选结果提示。`SubmittingBugReportPopup` 则轮询系统服务，报告结束后尝试换成结果窗。另有独立测试模块 `poc_feedback_stack`，未见常规入口引用。[screens/bugreportscreen.lua:90](../../../../raw/current/scripts/screens/bugreportscreen.lua#L90-L115) [screens/submittingbugreportpopup.lua:62](../../../../raw/current/scripts/screens/submittingbugreportpopup.lua#L62-L84) [poc_feedback_stack.lua:163](../../../../raw/current/scripts/poc_feedback_stack.lua#L163)

两屏都读取 `STRINGS.UI.BUGREPORTSCREEN.SUBMIT_SUCCESS_TEXT`，但本版成功文案只定义了 `SUBMIT_SUCCESS_TITLE` 与 `SUBMIT_SUCCESS`。若未另行补键，`BugReportScreen` 在成功时把 `nil` 作为结果正文传入，`SubmittingBugReportPopup` 还要在构造结果窗前将该值与用户码拼接，可能在换窗前报错。[strings.lua:10136](../../../../raw/current/scripts/strings.lua#L10136-L10160)

在本版 `scripts/` 下所有可读 `.lua` 文本中按模块名、屏类名及调用名检索，排除定义文件、注释和本地化键后，未找到上述两个旧屏及测试模块的外部直接加载或调用。`SUBMIT_SUCCESS_TEXT` 只命中上述两处读取。另查 `EmailSignup` 的菜单绑定和 `IS_DEMO` 字面量，未见 Redux 订阅按钮接线或统一的 `IS_DEMO` 开关。检索不排除动态拼名、原生代码或其他发行包入口。

## 验证记录

- 2026-12-12，Steam build 26797476。核对平台选屏、试玩分支、展示与订阅入口、反馈提交和回调。
- 未核验原生平台服务、媒体资源和远端处理结果。
- 未运行游戏，未提交表单或执行测试模块。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/boundaries/index|非玩法与源码边界]]。
