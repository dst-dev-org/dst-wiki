---
title: 平台配置、发布版本与错误反馈
created: 2026-12-12
updated: "2026-12-20"
type: mechanism
summary: 查平台选项何时读取、界面版本和模组发布标识如何生成，以及已知错误与反馈截图各自的触发条件。
aliases: [TheConfig, CURRENTVERSION, CurrentRelease, versioning_prefabs, versioning_skins, known_assert, TheScreenshotter]
tags: [mechanism, ui, data, modding, callback]
dst_build: "steam-buildid:27519578"
sources:
  - config.lua
  - main.lua
  - screens/playerhud.lua
  - screens/redux/optionsscreen.lua
  - knownerrors.lua
  - gamelogic.lua
  - mainfunctions.lua
  - shardindex.lua
  - versioning.lua
  - versioning_prefabs.lua
  - versioning_skins.lua
  - strings.lua
  - widgets/redux/templates.lua
  - screens/redux/mainscreen.lua
  - mods.lua
  - modutil.lua
  - debugcommands.lua
  - skinsutils.lua
  - util/screenshotter.lua
  - frontend.lua
  - feedback.lua
  - screens/redux/feedbackscreen.lua
reliability: verified
validation: source-reviewed
status: active
---

# 平台配置、发布版本与错误反馈

## 快速判断

- **职责与适用**　`TheConfig` 保存平台默认选项，`versioning` 提供界面和模组使用的发布信息。模组自定义选项另见 [[reference/api/modinfo/configuration|模组配置项与名称]]。[平台表](../../../../raw/current/scripts/config.lua#L41-L68) · [版本拼接](../../../../raw/current/scripts/versioning.lua#L76-L82)
- **优先使用**　核对主菜单版本看 `GetBuildString`，核对某个 Release ID 是否已登记看 `CurrentRelease.GreaterOrEqualTo`。[菜单版本](../../../../raw/current/scripts/widgets/redux/templates.lua#L190-L202) · [标识判断](../../../../raw/current/scripts/modutil.lua#L18-L29)
- **重要副作用**　`known_assert` 条件为假且键已知时，先设置全局 `known_error_key` 再抛错。错误界面是否采用专用提示还取决于模组分支。[断言](../../../../raw/current/scripts/knownerrors.lua#L39-L48) · [界面分支](../../../../raw/current/scripts/mainfunctions.lua#L1628-L1640)
- **修改边界**　发布表用于标识和展示。查旧索引格式转换与版本升级见 [[reference/mechanisms/core/shard-storage|分片存档索引、死亡记录与本地键值]]。截图实例的创建另受引擎反馈开关控制。[模组登记](../../../../raw/current/scripts/mods.lua#L13-L15) · [截图实例](../../../../raw/current/scripts/main.lua#L382-L384)

## 关键接口

### 平台配置在什么时候生效

[主脚本载入配置](../../../../raw/current/scripts/main.lua#L183) 时先复制默认项，再按 `PLATFORM` 逐键覆盖。`SetOptions` 不清空未提供的键，`IsEnabled` 原样返回值，`Enable` 设为 `true`，`Disable` 删除键。因此显式默认值 `false` 与删除后的 `nil` 在直接比较时有区别。[构造和访问器](../../../../raw/current/scripts/config.lua#L3-L25) · [默认与覆盖](../../../../raw/current/scripts/config.lua#L41-L68)

| 配置 | 默认和平台覆盖 | 实际读取 |
|---|---|---|
| `force_netbookmode` | 默认假，NACL、ANDROID、IOS 为真 | 主脚本检查为真时调用 `TheSim:SetNetbookMode(true)`。选项界面也能按当前设置调用它，启动值不能证明之后的模式。[启动检查](../../../../raw/current/scripts/main.lua#L263-L264) · [界面应用](../../../../raw/current/scripts/screens/redux/optionsscreen.lua#L901-L909) |
| `hide_vignette` | 默认假，ANDROID、IOS 为真 | `PlayerHud:OnUpdate` 中 Profile 与暗角控件存在时，低渲染质量或该选项为真就隐藏，其他情况显示。只关闭平台选项未必显示。[HUD 更新](../../../../raw/current/scripts/screens/playerhud.lua#L979-L985) |

### 界面上的 43.29_189 如何组成

| 片段 | 来源和读取方式 |
|---|---|
| `43` | `GAMEIDS` 末项，来自本版最后一行 `AddVersion`。同一行给出的模组标识是 `R43_SHADOWYDEPTHS`，更新名称为 `Cursed Confrontation Part 2`。[末项](../../../../raw/current/scripts/versioning.lua#L65-L67) · [读数组尾](../../../../raw/current/scripts/versioning.lua#L76-L80) |
| `.29` | `versioning_prefabs` 返回 `LAST_BETA = "43"` 和 `VERSION = 29`。拼接只读后者，若为 nil 则整个点号段为空。[返回表](../../../../raw/current/scripts/versioning_prefabs.lua#L4-L6) · [可选段](../../../../raw/current/scripts/versioning.lua#L77-L78) |
| `_189` | `versioning_skins` 返回表的 `VERSION` 字段为 189，格式串将它接在下划线后。[返回表](../../../../raw/current/scripts/versioning_skins.lua#L3-L4) · [格式串](../../../../raw/current/scripts/versioning.lua#L79) |

`STRINGS.UPDATENAME` 取版本模块的 `UPDATENAME`。主菜单经 `AddBuildString` 创建文字控件。模板首次求值将 `CURRENTVERSION` 和更新名称排在第一行，第二行另列分支名称、`APP_VERSION` 与架构，此后返回缓存。排查名称变化未显示时，需区分模块取值、字符串表赋值和界面缓存三个时点。这里的 `43.29_189` 按 Lua 常量推得，Steam buildid 另记为 `27519578`。[接入字符串表](../../../../raw/current/scripts/strings.lua#L19694) · [主菜单](../../../../raw/current/scripts/screens/redux/mainscreen.lua#L89) · [求值与缓存](../../../../raw/current/scripts/widgets/redux/templates.lua#L190-L202) · [控件赋值](../../../../raw/current/scripts/widgets/redux/templates.lua#L205-L221)

### 模组如何判断某次发布已包含在本版

`mods` 按 `MODIDS` 顺序调用 `AddModReleaseID`，以名称作键和值登记，每次覆盖 `ReleaseID.Current`。注入模组环境的 `ReleaseID` 是其中的 `IDs` 映射，另注入 `CurrentRelease`。`GreaterOrEqualTo(rhs)` 要求参数非 nil 且在映射中存在，未知名称返回假。不要按数字或字典序比较，例如游戏编号 `"10"` 对应的实际标识仍以 `R09_` 开头。模组 API 数字版本也另行定义。[发布清单示例](../../../../raw/current/scripts/versioning.lua#L33-L35) · [注册循环与 API 版本](../../../../raw/current/scripts/mods.lua#L6-L15) · [登记和判断](../../../../raw/current/scripts/modutil.lua#L13-L29) · [环境注入](../../../../raw/current/scripts/modutil.lua#L427-L428) · [[reference/api/modinfo/fields|modinfo 字段]]

## 关键流程

### 已知错误怎样变成界面提示

1. `gamelogic` 引入 `knownerrors`。配置目录读写、日志、协议文件、空间和自定义命令各有键。仅 `BRANCH == "dev"` 时额外登记世界生成和 Prefab 加载两个开发错误。[载入](../../../../raw/current/scripts/gamelogic.lua#L13) · [键表与分支](../../../../raw/current/scripts/knownerrors.lua#L1-L35)
2. `known_assert(condition, key)` 成功时返回原条件。失败且有已知键时记键并抛消息，未知键直接用传入键抛错。启动路径检查配置目录等条件，成功读到自定义命令文件后，`CUSTOM_COMMANDS_ERROR` 检查的是 `loadstring` 是否给出函数，后面的执行另走 `xpcall`。[断言实现](../../../../raw/current/scripts/knownerrors.lua#L39-L48) · [启动调用](../../../../raw/current/scripts/mainfunctions.lua#L1446-L1461)
3. `DisplayError` 先暂停，已有全局错误控件时提前返回。启用了模组时走模组提示分支。另一分支才按已知键重新取消息，`IsNotConsole()` 为真时，已知错误有 URL 时提供帮助按钮，未知错误提供问题入口。[选择分支](../../../../raw/current/scripts/mainfunctions.lua#L1628-L1640) · [提示替换](../../../../raw/current/scripts/mainfunctions.lua#L1668-L1688) · [按钮条件](../../../../raw/current/scripts/mainfunctions.lua#L1705-L1708)

例如 `ShardIndex:SaveCurrent` 对 `TheNet:GetIsClient()` 为真者直接返回，其余先检查磁盘空间。该断言失败会在赋会话号和 `SaveGame` 之前中断。诊断时先确认调用是否到达写入入口。[存档门禁](../../../../raw/current/scripts/shardindex.lua#L307-L319)

### 反馈截图为什么只能等待一个请求

1. `TheSim:FeedbackEnabled()` 为真时，启动代码创建 `TheScreenshotter`。类用模块内标志禁止构造第二个实例。`FrontEnd:OnControl` 在收到反馈控制且开关开启时调用 `StartFeedback`。[初始化](../../../../raw/current/scripts/main.lua#L382-L384) · [单实例约束](../../../../raw/current/scripts/util/screenshotter.lua#L4-L12) · [控制入口](../../../../raw/current/scripts/frontend.lua#L420-L424)
2. 已有截图请求则忽略，错误控件存在时改写其提示并返回。没有已打开的反馈页才请求截图。`RequestScreenshot` 断言回调为真且没有待处理回调，先存回调，再检查引擎方法是否存在。若方法缺失且没有就绪通知，待处理标志会一直保留。[反馈页门禁](../../../../raw/current/scripts/feedback.lua#L13-L33) · [挂起顺序](../../../../raw/current/scripts/util/screenshotter.lua#L15-L25)
3. 全局 `OnScreenshotReady` 转给实例，实例先清掉 `cb`，再无参调用它。回调创建反馈页并压入前端。是否附截图由之后的 `CreateFeedback` 参数 `send_screenshot` 控制，不能据就绪通知断定已经提交。[清理与通知](../../../../raw/current/scripts/util/screenshotter.lua#L28-L36) · [打开页面](../../../../raw/current/scripts/feedback.lua#L7-L10) · [提交参数](../../../../raw/current/scripts/screens/redux/feedbackscreen.lua#L350-L364)

## 常见陷阱与限制

- **三个发布数组不能按下标互查。** `NAMES` 会去重，前几次发布复用 `"n/a"`。`GAMEIDS` 的判重读取 `uniquegameids[gameid]`，实际打标用 `uniquegameids[modid]`。不要依赖它过滤重复游戏编号。[登记函数与样本](../../../../raw/current/scripts/versioning.lua#L7-L27)
- **版本小表有实际消费者。** 除版本字符串外，在 `CHEATS_ENABLED` 下加载的 `debugcommands` 中，`d_spawnitemswithskins` 有玩家 userid 且未给真值分组时取皮肤表的 `VERSION` 作默认发布组（本版为 189），按皮肤分组相等筛选候选。生成前还排除船、草筏、原版角色列表中的键及 `webber_beard`、`wilson_beard`。检索本版 scripts 全部 Lua 的 `LAST_BETA`、`versioning_prefabs` 和 `versioning_skins`，未见 `LAST_BETA` 的外部显式读取。[调试加载门](../../../../raw/current/scripts/main.lua#L541-L543) · [默认分组与调用](../../../../raw/current/scripts/debugcommands.lua#L5310-L5336) · [按组筛选](../../../../raw/current/scripts/skinsutils.lua#L873-L889)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。界面版本为 43.29_189，d_spawnitemswithskins 未给真值分组且有玩家 userid 时默认筛第 189 组。仅静态核对，未实机测试。
- Steam build 27075228 复核版本组成、更新名与调试命令的默认分组和过滤条件。其他来源字节未变。
- 源码审阅覆盖 Steam build 26797476 的平台表及消费者、发布表、显示和模组注册、错误提示分支与反馈截图回调。
- 未核引擎实际支持的平台、外部生成脚本、动态取键、截图传输或反馈提交结果。
- 未运行游戏。

返回 [[index/reference/mechanisms/core/index|核心系统与工具]]。
