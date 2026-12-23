---
title: 存档槽、世界预设、回档与封禁管理
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 定位存档筛选、克隆与云端转换、自定义预设、回档和封禁入口，区分节日云服与云存档。
aliases: [存档管理, 回档, 查看封禁玩家, 云服, ServerSlotScreen, ManageServerSlotScreen, SnapshotTab, BanTab, CustomPresetManager, ServerPreferences]
tags: [mechanism, ui, network]
dst_build: "steam-buildid:27519578"
sources:
  - screens/redux/serverslotscreen.lua
  - languages/chinese_s.po
  - widgets/redux/bantab.lua
  - screens/redux/servercreationscreen.lua
  - widgets/redux/snapshottab.lua
  - shardsaveindex.lua
  - screens/redux/manageserverslotscreen.lua
  - screens/redux/hostcloudserverpopup.lua
  - widgets/redux/savefilterbar.lua
  - widgets/redux/serversaveslot.lua
  - shardindex.lua
  - gamelogic.lua
  - custompresets.lua
  - widgets/redux/worldsettings/worldsettingsmenu.lua
  - widgets/redux/worldsettings/presetbox.lua
  - screens/redux/namepresetscreen.lua
  - widgets/redux/worldsettings/worldsettingstab.lua
  - widgets/redux/serversettingstab.lua
  - screens/redux/banspopup.lua
  - screens/redux/festivaleventscreen.lua
  - screens/redux/cloudserversettingspopup.lua
  - widgets/redux/intentionpicker.lua
  - widgets/newhostpicker.lua
  - screens/redux/serverlistingscreen.lua
  - serverpreferences.lua
  - screens/servercreationscreen.lua
  - widgets/snapshottab.lua
  - widgets/bantab.lua
reliability: verified
validation: source-reviewed
status: active
---

# 存档槽、世界预设、回档与封禁管理

## 快速判断

- **职责与适用**　redux 存档屏负责筛选与「查看封禁玩家」，创建屏另挂「回档」页。前者从 `TheNet` 取黑名单，后者按存档槽找 Master 会话。[筛选栏](../../../../raw/current/scripts/screens/redux/serverslotscreen.lua#L49-L51) [封禁按钮](../../../../raw/current/scripts/screens/redux/serverslotscreen.lua#L62-L64) [封禁译名](../../../../raw/current/scripts/languages/chinese_s.po#L444910-L444912) [黑名单](../../../../raw/current/scripts/widgets/redux/bantab.lua#L172-L181) [快照导入](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L8-L9) [回档标签](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L879) [回档译名](../../../../raw/current/scripts/languages/chinese_s.po#L444835-L444837) [快照来源](../../../../raw/current/scripts/widgets/redux/snapshottab.lua#L276-L286)
- **优先使用**　查找不到存档，从 `ServerSlotScreen:UpdateSaveFiles` 的有效槽、筛选和排序查起。分片索引的读写边界见 [[reference/mechanisms/core/shard-storage|分片存储]]。[列表数据](../../../../raw/current/scripts/screens/redux/serverslotscreen.lua#L154-L177) [有效槽](../../../../raw/current/scripts/shardsaveindex.lua#L211-L220)
- **重要副作用**　回档确认里按快照 ID 发出截断调用，再刷新列表和宿主，不等待截断结果。[确认回调](../../../../raw/current/scripts/widgets/redux/snapshottab.lua#L142-L160)
- **修改边界**　Steam 云存档转换操作槽号。节日云服按活动模式发独立请求，不能借存档转换逻辑追踪。[转换入口](../../../../raw/current/scripts/screens/redux/manageserverslotscreen.lua#L25-L30) [云服参数](../../../../raw/current/scripts/screens/redux/hostcloudserverpopup.lua#L32-L33)

## 关键流程

### 存档行刷新与管理

存档屏激活且有有效槽时重启更新任务并刷新筛选。`StartUpdateSaveFiles` 撤旧任务、立即更新，再注册周期任务。失活取消并清空任务字段。每次更新用 `TheSim:GetSaveFiles()` 重填槽表，读有效槽，传槽号和角色给筛选函数。输入搜索词会重建过滤器，服名、角色名或描述可命中，组合时要通过所有过滤函数。[激活](../../../../raw/current/scripts/screens/redux/serverslotscreen.lua#L318-L332) [注册与取消](../../../../raw/current/scripts/screens/redux/serverslotscreen.lua#L125-L139) [失活](../../../../raw/current/scripts/screens/redux/serverslotscreen.lua#L341-L343) [输入与字段](../../../../raw/current/scripts/widgets/redux/savefilterbar.lua#L94-L115) [组合](../../../../raw/current/scripts/widgets/redux/savefilterbar.lua#L154-L165) [应用](../../../../raw/current/scripts/screens/redux/serverslotscreen.lua#L194-L196)

列表按 Profile 的最近游玩、天数或创建时间模式排序。非强制更新时，比较只看长度和按序的槽号，相同即提前返回。排查改名后仍显示旧文字时，要区分重读文件和重新给滚动列表填数据。[比较](../../../../raw/current/scripts/screens/redux/serverslotscreen.lua#L142-L151) [排序与刷新](../../../../raw/current/scripts/screens/redux/serverslotscreen.lua#L165-L191)

| 操作 | 路径与边界 |
|---|---|
| 进入管理 | 非游戏主机平台的存档行推管理屏，传当前槽、删除和刷新回调。行的 `CONTROL_MENU_BACK` 分支在主机平台直接进删除询问。[按钮](../../../../raw/current/scripts/widgets/redux/serversaveslot.lua#L127) [推屏](../../../../raw/current/scripts/widgets/redux/serversaveslot.lua#L244-L248) [输入条件](../../../../raw/current/scripts/widgets/redux/serversaveslot.lua#L268-L283) |
| 克隆 | 命名后用无强制类型的 `GetNextNewSlot`，受默认云保存偏好影响。复制成功先刷新再取新槽数据、改名和保存。失败提示，两路末尾都强制刷新。[命名入口](../../../../raw/current/scripts/screens/redux/manageserverslotscreen.lua#L85-L94) [复制](../../../../raw/current/scripts/screens/redux/manageserverslotscreen.lua#L120-L138) [分配](../../../../raw/current/scripts/shardsaveindex.lua#L223-L234) |
| 转换 | 槽号大于 `CLOUD_SAVES_SAVE_OFFSET` 请求本地目标，否则请求云端。返回 -1 提示失败，否则关闭旧屏并以返回槽号重开管理屏，随后刷新。[转换结果](../../../../raw/current/scripts/screens/redux/manageserverslotscreen.lua#L141-L156) [关闭](../../../../raw/current/scripts/screens/redux/manageserverslotscreen.lua#L191-L192) |
| 删除 | 管理屏删除按钮回到行的确认框。确认才调 `DeleteSlot`，先移除登记与缓存，存在 Master 索引时由其处理会话。此调用未传保留选项，非专服回调请求删除集群，然后行回调清缓存、更新列表并弹两次屏。[派发](../../../../raw/current/scripts/screens/redux/manageserverslotscreen.lua#L20-L22) [确认及收尾](../../../../raw/current/scripts/widgets/redux/serversaveslot.lua#L250-L265) [槽删除](../../../../raw/current/scripts/shardsaveindex.lua#L189-L208) [会话处理](../../../../raw/current/scripts/shardindex.lua#L278-L301) |

### 世界预设的命名与保存

1. 启动时创建 `CustomPresetManager` 并加载。设置与生成分持 ID 列表和缓存，加载单项时要有正确前缀且已列入相应类别，优先走缓存，否则按大写 ID 与类别扩展名读持久串。[启动](../../../../raw/current/scripts/gamelogic.lua#L1268-L1269) [分类](../../../../raw/current/scripts/custompresets.lua#L25-L38) [单项读取](../../../../raw/current/scripts/custompresets.lua#L70-L88)
2. 世界菜单挂联合与分开两种 `PresetBox`。保存按钮推 `NamePresetScreen`。空白名拒绝，ID 为 `CUSTOM_` 加大写名称。已存在且有效、又与正在编辑的 ID 不同时拦截。联合类别的存在性和有效性各自按两类取或。放行先关窗再回调。[挂载](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingsmenu.lua#L49-L54) [按钮](../../../../raw/current/scripts/widgets/redux/worldsettings/presetbox.lua#L119) [回调分派](../../../../raw/current/scripts/widgets/redux/worldsettings/presetbox.lua#L257-L271) [名称与冲突](../../../../raw/current/scripts/screens/redux/namepresetscreen.lua#L59-L82) [确认](../../../../raw/current/scripts/screens/redux/namepresetscreen.lua#L93-L105) [存在](../../../../raw/current/scripts/custompresets.lua#L215-L219) [有效](../../../../raw/current/scripts/custompresets.lua#L128-L139)
3. 单类保存时只收集默认值非 nil 且非空串的选项，依次用调整值、预设值或默认值。管理器断言基础预设不能是自定义项，重建缓存和 ID 列表后调用 `SetPersistentString` 并返回真。此返回值没有核验磁盘结果。[取值](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingsmenu.lua#L155-L176) [写入](../../../../raw/current/scripts/custompresets.lua#L157-L189)
4. 联合保存先写设置，返回真再写生成。失败调 `DeleteCombinedPreset`，走两边的删除接口。成功且未要求跳过加载时两边分别应用。删除当前预设时菜单还会回到基础预设并重放调整。[转发](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingsmenu.lua#L180-L181) [短路顺序](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingstab.lua#L364-L374) [两路删除](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingstab.lua#L405-L407) [恢复](../../../../raw/current/scripts/widgets/redux/worldsettings/worldsettingsmenu.lua#L204-L215) [擦除](../../../../raw/current/scripts/custompresets.lua#L207-L212)

### 从回档和封禁按钮追到网络接口

- **回档**　创建屏给快照页填槽。缺槽或缺会话时清空，其他情况列举调用末参传 10，保留有 ID 的记录，再移除首条当前存档，短列表会补空位。读取元数据有时钟时按周期加一显示天数。[填槽](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L215-L221) [列举与天数](../../../../raw/current/scripts/widgets/redux/snapshottab.lua#L173-L194) [元数据与移除](../../../../raw/current/scripts/widgets/redux/snapshottab.lua#L252-L267) [占位](../../../../raw/current/scripts/widgets/redux/snapshottab.lua#L31-L44)
- **确认**　条目点击进确认框。确认时目标 ID 非空且大于零才截断。列举和截断都在多层或非旧会话路径时用集群槽的 Master，否则走会话接口。截断调用后重列、刷新、调宿主回调，后者重置服务器设置页存档行缓存并重新填槽。[点击](../../../../raw/current/scripts/widgets/redux/snapshottab.lua#L51-L58) [分派](../../../../raw/current/scripts/widgets/redux/snapshottab.lua#L130-L158) [回调](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L856-L863) [清缓存](../../../../raw/current/scripts/widgets/redux/serversettingstab.lua#L407-L409)
- **封禁**　存档屏推 `BansPopup`，默认焦点给 redux `BanTab`，取消出栈。单行解封按行更新时存的索引提示，确认后删除，剔除空占位再 `SetBlacklist`。清空另有确认，传空表。刷新会为可见行补占位。[推屏](../../../../raw/current/scripts/screens/redux/serverslotscreen.lua#L253-L254) [导入与焦点](../../../../raw/current/scripts/screens/redux/banspopup.lua#L1-L10) [挂载与取消](../../../../raw/current/scripts/screens/redux/banspopup.lua#L25-L33) [出栈](../../../../raw/current/scripts/screens/redux/banspopup.lua#L46-L47) [行按钮](../../../../raw/current/scripts/widgets/redux/bantab.lua#L214) [行索引](../../../../raw/current/scripts/widgets/redux/bantab.lua#L233-L235) [单项确认](../../../../raw/current/scripts/widgets/redux/bantab.lua#L361-L393) [清空](../../../../raw/current/scripts/widgets/redux/bantab.lua#L397-L412) [刷新](../../../../raw/current/scripts/widgets/redux/bantab.lua#L309-L315)

## 典型接入

### 节日开服为何不显示意向选择

节日面板给出合作意向和活动模式。云服设置挂 redux `IntentionPicker`，另导入旧 `NewHostPicker`。初始化传入强制意向，非空时直接隐藏意向层、把焦点给滚动区。当 `ShowServerIntention(true)` 发现用户尚未看过首次开服选择时，才会尝试创建旧选择器，其按钮回传选择值。`ShowNewHostPicker(false)` 会销毁已有选择器。不要把这条条件分支当成节日默认显示。[开服按钮](../../../../raw/current/scripts/screens/redux/festivaleventscreen.lua#L95-L102) [强制值](../../../../raw/current/scripts/screens/redux/festivaleventscreen.lua#L150-L156) [两种控件](../../../../raw/current/scripts/screens/redux/cloudserversettingspopup.lua#L4-L5) [挂载](../../../../raw/current/scripts/screens/redux/cloudserversettingspopup.lua#L115-L130) [意向回传](../../../../raw/current/scripts/widgets/redux/intentionpicker.lua#L54-L57) [初始化](../../../../raw/current/scripts/screens/redux/cloudserversettingspopup.lua#L274-L275) [显隐与焦点](../../../../raw/current/scripts/screens/redux/cloudserversettingspopup.lua#L364-L401) [条件创建](../../../../raw/current/scripts/screens/redux/cloudserversettingspopup.lua#L405-L424) [旧控件回传](../../../../raw/current/scripts/widgets/newhostpicker.lua#L58-L61)

校验意向、服名、群组和密码后，创建按钮隐藏配置屏并推云服等待。请求会话 ID 传空串，更新读取请求状态。错误处理停更，先推错误框再移除等待窗。主动取消撤云服请求、取消加入、断线并转基类取消。配置屏重新激活时显示自身，若焦点控件带文本框则恢复编辑。[检查](../../../../raw/current/scripts/screens/redux/cloudserversettingspopup.lua#L529-L552) [按钮](../../../../raw/current/scripts/screens/redux/cloudserversettingspopup.lua#L101-L104) [请求与状态](../../../../raw/current/scripts/screens/redux/hostcloudserverpopup.lua#L32-L48) [清理](../../../../raw/current/scripts/screens/redux/hostcloudserverpopup.lua#L51-L68) [重新激活](../../../../raw/current/scripts/screens/redux/cloudserversettingspopup.lua#L281-L287)

## 常见陷阱与限制

- 浏览器隐藏服名与描述时用 `ServerPreferences`，键取服名哈希，同名可能共用偏好。敏感词表已有项时切换该表，否则走持久偏好分支。`RefreshLastSeen` 改的是局部 `dirty`，`Save` 真正写串看 `self.dirty`，不能保证刷新时间就立刻落盘。[实例](../../../../raw/current/scripts/gamelogic.lua#L1265) [加载](../../../../raw/current/scripts/gamelogic.lua#L1276) [切换入口](../../../../raw/current/scripts/screens/redux/serverlistingscreen.lua#L614-L619) [键与分支](../../../../raw/current/scripts/serverpreferences.lua#L31-L58) [读取与时间](../../../../raw/current/scripts/serverpreferences.lua#L80-L100) [写入条件](../../../../raw/current/scripts/serverpreferences.lua#L144-L158)
- 旧创建屏把快照和封禁同置为标签。旧快照用 `multi_level or use_cluster_path`，旧封禁也直接提交名单。移植时核对宿主和路径标记，别照搬条件。[旧导入](../../../../raw/current/scripts/screens/servercreationscreen.lua#L13-L14) [旧挂载](../../../../raw/current/scripts/screens/servercreationscreen.lua#L850-L862) [旧条件](../../../../raw/current/scripts/widgets/snapshottab.lua#L200-L209) [旧提交](../../../../raw/current/scripts/widgets/bantab.lua#L465-L477)

## 验证记录

- 2026-12-12 静态核对 Steam build 26797476 的存档行操作、预设写入、回档、封禁、服名偏好和节日云服请求。
- 未核原生文件操作、跨分片回档实际同步、封禁生效范围及云端响应。
- 未运行游戏。

另见 [[reference/mechanisms/frontend/world-creation|创建游戏与世界定制]]、[[reference/mechanisms/frontend/server-browser-connection|浏览游戏与联机等待]]。

- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/mechanisms/frontend/index|前端界面]]。
