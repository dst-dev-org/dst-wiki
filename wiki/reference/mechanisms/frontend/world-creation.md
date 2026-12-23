---
title: 创建游戏、世界定制标签页与开服等待
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 追踪创建游戏的存档入口、风格与洞穴选择、世界选项收集及单层和多层启动分流。
aliases: [创建游戏, 世界定制, ServerCreationScreen, WorldSettingsTab, WorldCustomizationTab, CaveSelectScreen, LaunchingServerPopup]
tags: [mechanism, ui, network]
dst_build: "steam-buildid:27519578"
sources:
  - screens/redux/multiplayermainscreen.lua
  - languages/chinese_s.po
  - screens/redux/serverslotscreen.lua
  - widgets/redux/serversaveslot.lua
  - screens/redux/servercreationscreen.lua
  - widgets/redux/worldsettings/worldsettingstab.lua
  - screens/redux/playstyleselectscreen.lua
  - screens/redux/caveselectscreen.lua
  - playerprofile.lua
  - widgets/redux/serversettingstab.lua
  - widgets/redux/newhostpicker.lua
  - widgets/redux/worldsettings/worldsettingsmenu.lua
  - widgets/redux/worldsettings/settingslist.lua
  - screens/redux/launchingserverpopup.lua
  - screens/redux/genericwaitingpopup.lua
  - screens/multiplayermainscreen.lua
  - screens/servercreationscreen.lua
  - widgets/serversettingstab.lua
  - widgets/customizationtab.lua
  - widgets/customizationlist.lua
  - screens/launchingserverpopup.lua
  - widgets/redux/worldcustomizationtab.lua
reliability: verified
validation: source-reviewed
status: active
---

# 创建游戏、世界定制标签页与开服等待

## 快速判断

- **职责与适用**　redux 多人菜单的「创建游戏」先转存档屏。新档入口分配下一槽号，已有非空槽可从存档行直接进创建屏。[导入](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L19) [按钮](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L962) [译名](../../../../raw/current/scripts/languages/chinese_s.po#L436785-L436787) [切屏](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L817-L832) [新槽](../../../../raw/current/scripts/screens/redux/serverslotscreen.lua#L257-L261) [存档行](../../../../raw/current/scripts/screens/redux/serverslotscreen.lua#L266-L275) [确认](../../../../raw/current/scripts/widgets/redux/serversaveslot.lua#L268-L275) [旧槽](../../../../raw/current/scripts/widgets/redux/serversaveslot.lua#L34-L43)
- **优先使用**　改世界定制先找创建屏的 `MakeWorldTab`，实际挂 `widgets/redux/worldsettings/worldsettingstab`，里面分世界设置和世界生成两套菜单。[导入](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L1-L9) [存档页依赖](../../../../raw/current/scripts/screens/redux/serverslotscreen.lua#L6-L10) [挂载](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L822-L832) [内部类别](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingstab.lua#L27-L38)
- **重要副作用**　空槽通过创建检查后会递增 Profile 的 `starts`，在保存回调中继续启动。已有槽直接继续。这个计数不能证明已成功进服。[执行时点](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L424-L429)
- **修改边界**　单层与多层都调 `StartDedicatedServers`。是否先压开服等待窗取决于第二层序列化结果，不能仅凭函数名判断。[第二层](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L318-L321) [等待窗](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L366-L378) [启动](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L392-L404)

## 关键流程

### 新建、风格与洞穴

1. 未接手柄时有新建按钮。释放 `CONTROL_MENU_MISC_1` 且基类未处理时也能新建。[按键入口](../../../../raw/current/scripts/screens/redux/serverslotscreen.lua#L366-L376) 存档屏激活时若没有有效槽，会用 `immediatenewslot` 区分首次自动进风格选择与返回后仍空时将存档屏移出栈。[按钮](../../../../raw/current/scripts/screens/redux/serverslotscreen.lua#L56-L61) [激活](../../../../raw/current/scripts/screens/redux/serverslotscreen.lua#L318-L330)
2. 点风格时，若 `GetCavesStateRemembered()` 为真，直接创建配置屏，把风格默认预设交给首层。否则转洞穴选择屏，同时移除风格屏。首层分别查 SETTINGS、WORLDGEN 的预设 ID，缺失的类别回退到对应类型和地点默认值。[风格点击](../../../../raw/current/scripts/screens/redux/playstyleselectscreen.lua#L97-L108) [首层](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L127-L130) [分类回退](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingstab.lua#L340-L353)
3. 洞穴屏点击后同样先建配置屏、套首层预设，再传 `cave_def.caves`。真值才显式启用并刷新第二层，假值不会主动移除已启用层。勾选记住时调用 `SetCavesStateRemembered`，该回调中只有同时选洞穴才调用 `SetAutoCavesEnabled` 和 `Profile:Save`。这两个偏好各有自己的键。[选项](../../../../raw/current/scripts/screens/redux/caveselectscreen.lua#L21-L40) [回调](../../../../raw/current/scripts/screens/redux/caveselectscreen.lua#L148-L164) [启用条件](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L133-L137) [存取分支](../../../../raw/current/scripts/playerprofile.lua#L1235-L1264)
4. 新槽的 `SetDataForSlot` 对主层或自动洞穴开启的层调用 `AddMultiLevel`。已有槽按分片取选项，缺数据时还要判断是否旧会话路径、是否非主层、存档是否已多层。非旧路径的单层存档缺副层数据时，副层可标作新分片。[初始化](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingstab.lua#L424-L454) [启用与移除](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingstab.lua#L225-L238)

副层未启用时，地点有效且属于新分片才给可用的添加按钮。给非空槽添加会再询问，确认后启用并刷新。副层移除按钮对新分片且非主机平台显示，确认后停用并刷新。这里操作的是当前编辑状态。[显隐](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingstab.lua#L241-L265) [添加](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingstab.lua#L151-L182) [移除](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingstab.lua#L115-L131)

### 页签、焦点和修改

| 入口 | 宿主与消费 |
|---|---|
| `ServerCreationScreen` | `Subscreener` 管设置、按地点建立的世界页、条件启用的模组页、回档页。先给启用的模组页传槽，再设置地点、填服务器和世界页、回档页。初选设置并清脏。L2/R2 释放后按相对方向切页，选择后把焦点交给子屏。[组装](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L75-L93) [模组宿主](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L835-L853) [菜单](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L866-L880) [装载](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L206-L221) [初选](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L110-L118) [输入](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L787-L800) [交焦](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L929-L939) [设置译名](../../../../raw/current/scripts/languages/chinese_s.po#L444810-L444812) |
| `ServerSettingsTab` | 填槽后检查 `SawNewHostPicker`。未看过则挂 redux 选择层并转焦。选择回调标记已看，保存回调内若为 `ALONE` 设人数为 1、刷新隐私，再销毁选择层、恢复滚动列表和焦点、标脏。[实际选择器](../../../../raw/current/scripts/widgets/redux/serversettingstab.lua#L5) [调用](../../../../raw/current/scripts/widgets/redux/serversettingstab.lua#L483-L485) [传数据](../../../../raw/current/scripts/widgets/redux/newhostpicker.lua#L62-L65) [选择与清理](../../../../raw/current/scripts/widgets/redux/serversettingstab.lua#L367-L395) |
| `WorldSettingsMenu` | 新分片或 SETTINGS 类别允许编辑。输入和旋转器对有效选项调用 `SetTweak`，改写类别内的 `tweaks`，非刷新中请求刷新。读取用 Lua 的 `or` 依次取调整、预设覆盖、地点默认值。[接列表](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingsmenu.lua#L57-L58) [接线](../../../../raw/current/scripts/widgets/redux/worldsettings/settingslist.lua#L204-L217) [输入编辑](../../../../raw/current/scripts/widgets/redux/worldsettings/settingslist.lua#L268-L273) [旋转器编辑](../../../../raw/current/scripts/widgets/redux/worldsettings/settingslist.lua#L304-L310) [变更](../../../../raw/current/scripts/widgets/redux/worldsettings/settingslist.lua#L503-L516) [读写](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingsmenu.lua#L86-L101) |
| 退出或返回 | 重新激活时恢复保留的焦点。模组页启用时，创建屏会向它转发激活、失活和销毁回调。取消时若已改动且可继续，才给保存或放弃选择。保存分支写服务器数据、模组与各层选项，调用索引保存并清脏。[生命周期](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L151-L179) [可继续](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L224-L225) [保存与放弃](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L731-L764) |

### 点击创建到启动

1. 创建按钮进入 `Create`。接手柄且前端未跟踪鼠标时，释放 Start 也能进入。先检查首次开服选择、非空服名、群组和密码。密码可空，非空须满足去头尾空白后仍相等。这些检查失败时，确认弹窗后回到 `settings`。随后逐世界页、逐类别检查季节，只有主层（`location_index == 1`）的 `SETTINGS` 会阻断创建，条件是 `autumn`、`winter`、`spring`、`summer` 的 `GetValueForOption` 结果全为 `noseason`。此时校验返回假，确认季节提示后关闭弹窗并切到 `default_world_location`。[按钮](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L888-L898) [手柄](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L801-L811) [返回门槛](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L462-L465) [检查次序](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L574-L608) [字段判断](../../../../raw/current/scripts/widgets/redux/serversettingstab.lua#L566-L580) [各类别](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingstab.lua#L497-L503) [主层判断](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingstab.lua#L310-L311) [四季判定](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingsmenu.lua#L422-L432) [默认地点](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L644-L649)
2. 未确认离线先警告，要求在线而客户端离线则提示并中断。依赖未启用、原模组被禁用、已启用模组过期另有分支。后两种确认继续带已提示标志重入，最终放行才到 `onCreate`。[收集与离线](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L467-L493) [在线和依赖](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L505-L523) [警告与放行](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L530-L570)
3. 每层启用才收集。各类别把最终值写入 `overrides`，合并后地点取世界生成一侧。创建屏把首层中属于 `GetMasterOptions()` 的覆盖项复制给后续非空层，序列化前两层，再将生成串、模组、网络与玩法配置装进 `cluster_info`。[基础数据](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingsmenu.lua#L283-L286) [展开](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingsmenu.lua#L315-L327) [合并](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingstab.lua#L458-L465) [跨层与序列化](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L280-L321) [启动参数](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L324-L357)

## 典型接入

### 点创建后等待窗没有出现

- 先看 `world2datastring`。为空走单层，启动调用成功后经 Master 分片数据保存回调清槽缓存、重取分片、设风格和标签，交 `StartNextInstance` 走 `LOAD_SLOT`。启动立即返回失败则重新启用创建屏，有等待窗才置错。[启动分支](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L395-L420)
- 非空走多层。等待窗先压栈，再发启动请求。每次更新读子进程状态和错误，错误优先，0 或 1 继续等，2 改标题，3 调成功回调。错误和成功分支仅在自身居顶时弹出自身。成功回调尝试 `StartClient`，失败回调报告启动失败并请求停服。[状态与错误](../../../../raw/current/scripts/screens/redux/launchingserverpopup.lua#L13-L38) [就绪](../../../../raw/current/scripts/screens/redux/launchingserverpopup.lua#L42-L49) [置错](../../../../raw/current/scripts/screens/redux/launchingserverpopup.lua#L62-L63) [回调](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L374-L392)
- 开服窗向通用等待基类传 `IsConsole()` 作为禁止取消标志。允许取消时子类禁用自身、停服、弹屏。[标志](../../../../raw/current/scripts/screens/redux/launchingserverpopup.lua#L1-L9) [按钮](../../../../raw/current/scripts/screens/redux/genericwaitingpopup.lua#L12-L21) [按键](../../../../raw/current/scripts/screens/redux/genericwaitingpopup.lua#L57-L64) [清理](../../../../raw/current/scripts/screens/redux/launchingserverpopup.lua#L54-L59)

## 常见陷阱与限制

旧多人菜单的创建屏单独挂 `ServerSettingsTab` 和 `CustomizationTab`，后者用 `CustomizationList`，可编辑标志控制旋转器。它另有旧开服窗。还有一个带 redux 路径的 `WorldCustomizationTab`，也有自己的列表和调整回调。上文实际创建屏的导入与实例化没有选这两种世界页。[旧导入](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L34) [旧入口](../../../../raw/current/scripts/screens/multiplayermainscreen.lua#L491) [旧依赖](../../../../raw/current/scripts/screens/servercreationscreen.lua#L9-L20) [旧标签](../../../../raw/current/scripts/screens/servercreationscreen.lua#L829-L834) [意向](../../../../raw/current/scripts/widgets/serversettingstab.lua#L64) [旧列表挂载](../../../../raw/current/scripts/widgets/customizationtab.lua#L276-L286) [禁用与启用](../../../../raw/current/scripts/widgets/customizationlist.lua#L251-L261) [旧开服](../../../../raw/current/scripts/screens/servercreationscreen.lua#L436-L450) [旧取消](../../../../raw/current/scripts/screens/launchingserverpopup.lua#L134-L148) [另一实现](../../../../raw/current/scripts/widgets/redux/worldcustomizationtab.lua#L319-L329)

## 验证记录

- 2026-12-12 静态核对 Steam build 26797476 的 redux 建档、世界标签、选项采集、创建门槛与两路开服回调。
- 未核各平台存储结果、原生子进程及实际生成内容。
- 未运行游戏。

预设另存和回档操作见 [[reference/mechanisms/frontend/server-slot-management|存档槽、世界预设、回档与封禁管理]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/frontend/index|前端界面]]。
