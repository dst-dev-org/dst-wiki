---
title: 镜头抖动与画面后处理
created: 2026-12-12
updated: "2026-12-20"
type: mechanism
summary: 从玩家震屏参数追到本地镜头偏移，区分专服占位、非专服后处理效果注册、启用与撤销。
aliases: [镜头抖动, 震屏, ShakeAllCameras, CameraShake, PostProcessor, AddModShadersInit, 线段扭曲, lighting.lua]
tags: [mechanism, fx, engine, server-client, network-sync]
dst_build: "steam-buildid:27519578"
sources:
  - camerashake.lua
  - postprocesseffects.lua
  - lighting.lua
  - main.lua
  - simutil.lua
  - cameras/followcamera.lua
  - update.lua
  - prefabs/player_common.lua
  - prefabs/player_classified.lua
  - playerprofile.lua
  - constants.lua
  - easing.lua
  - components/caveins.lua
  - prefabs/cave.lua
  - components/colourcube.lua
  - widgets/dronezapover.lua
  - prefabs/rocky_boss.lua
  - modutil.lua
  - mods.lua
reliability: verified
validation: source-reviewed
status: active
---

# 镜头抖动与画面后处理

## 快速判断

- **职责与适用**　震屏改变跟随镜头的位置，调色与扭曲由全局 `PostProcessor` 管理。画面闪动时先区分位置偏移和全屏效果。[位置偏移](../../../../raw/current/scripts/cameras/followcamera.lua#L465-L473) [后处理对象](../../../../raw/current/scripts/main.lua#L463-L474)
- **优先使用**　需要多名玩家收到震屏时，沿 `ShakeAllCameras` 查逐人衰减和网络字段。本地镜头入口 `TheCamera:Shake` 受玩家画面设置控制。[遍历](../../../../raw/current/scripts/simutil.lua#L268-L277) [本地条件](../../../../raw/current/scripts/cameras/followcamera.lua#L211-L213)
- **重要副作用**　新抖动会替换正在更新的对象。线段扭曲另有全局序号，较早请求不能清掉新序号的效果。[替换](../../../../raw/current/scripts/cameras/followcamera.lua#L213) [序号](../../../../raw/current/scripts/postprocesseffects.lua#L394-L402) [清理](../../../../raw/current/scripts/postprocesseffects.lua#L419-L422)
- **修改边界**　专服也创建后处理对象，但脚本装上部分空方法就返回。`IsBloomEnabled` 和 `IsDistortionEnabled` 在此分支固定返回真，不能作为已构建着色器的证据。[创建与分支](../../../../raw/current/scripts/main.lua#L463-L474) [专服实现](../../../../raw/current/scripts/postprocesseffects.lua#L3-L28)

## 关键流程

### 一次震屏怎样到达镜头

1. `ShakeAllCameras(mode, duration, speed, scale, source_or_pt, maxDist)` 遍历 `AllPlayers`，带过滤器的版本先测 `filterfn(v)`。平台版改取该平台组件记录的玩家，缺组件就退出。玩家的 `ShakeCamera` 在主模拟分流前已装到实例上。[三种范围](../../../../raw/current/scripts/simutil.lua#L268-L287) [挂接](../../../../raw/current/scripts/prefabs/player_common.lua#L2293) [安装调用](../../../../raw/current/scripts/prefabs/player_common.lua#L2463) [分流](../../../../raw/current/scripts/prefabs/player_common.lua#L2614)
2. 同时给出来源和最大距离时，实体取实体距离平方，点取坐标距离平方。对正的 `maxDist`，令 `k` 为距离平方除以最大距离平方并夹到 [0, 1]，幅度衰减为 `scale × (1 − k)²`。因此在距离上限处已为零，更近也可能因量化被舍弃。[衰减](../../../../raw/current/scripts/prefabs/player_common.lua#L1625-L1629) [二次缓动](../../../../raw/current/scripts/easing.lua#L49-L51)
3. 玩家方法先把时长、步长、衰减后的幅度分别限制上界为 16、1、8。各值乘对应倍率 16、256、32 后加 0.5 向下取整再减 1，**三个编码都大于零**才继续。主模拟对模式先 `set_local` 后 `set`，再写另外三个网络值。同一方法还单独检查当前玩家实例是否有 HUD，有则将三值加 1 后分别除回倍率，直接交给镜头。[量化与分支](../../../../raw/current/scripts/prefabs/player_common.lua#L1632-L1652)
4. `player_classified` 的模式字段绑定 `playercamerashake`，另三项为 `net_byte`。延后安装监听时，非主模拟走 `RegisterNetListeners_local`。事件触发时需要父玩家及其 HUD 才按同一公式解码并调用本地镜头。[字段](../../../../raw/current/scripts/prefabs/player_classified.lua#L1497-L1500) [延后安装](../../../../raw/current/scripts/prefabs/player_classified.lua#L1658) [分端](../../../../raw/current/scripts/prefabs/player_classified.lua#L1277-L1291) [监听](../../../../raw/current/scripts/prefabs/player_classified.lua#L1229) [消费](../../../../raw/current/scripts/prefabs/player_classified.lua#L679-L685)

例如洞穴的 `caveins` 要求主模拟。预警点允许地震时，请求 `SIDE`、时长 1.5、步长 0.04、幅度 0.05、半径 6。按上式推导，位于中心时幅度编码为 1，可以通过。距离为 3 时衰减后为 0.028125，编码为 0，整次请求被拦下。[安装](../../../../raw/current/scripts/prefabs/cave.lua#L530) [执行端](../../../../raw/current/scripts/components/caveins.lua#L7) [预警](../../../../raw/current/scripts/components/caveins.lua#L55-L59) [编码门槛](../../../../raw/current/scripts/prefabs/player_common.lua#L1633-L1637)

### 为什么指定 SIDE 仍可能上下移动

启动时创建 `FollowCamera`，该模块载入 `camerashake`。若 `Profile:IsScreenShakeEnabled()` 为假，`Shake` 跳过这次赋值，并未主动清理旧抖动。设置未保存时两个读取分支都默认开启。[启动](../../../../raw/current/scripts/main.lua#L443-L444) [模块](../../../../raw/current/scripts/cameras/followcamera.lua#L1) [设置](../../../../raw/current/scripts/playerprofile.lua#L757-L768) [接收](../../../../raw/current/scripts/cameras/followcamera.lua#L211-L213)

- `CameraShake` 构造时将传入模式写到 `self.mode`，缺省模式为 `FULL`，时长、步长、幅度分别默认 1、0.05、1。玩家接口在这之前就要做算术运算，不能依赖这些构造默认值省略参数。[构造](../../../../raw/current/scripts/camerashake.lua#L49-L56) [玩家入口](../../../../raw/current/scripts/prefabs/player_common.lua#L1632-L1637)
- `FULL`、`SIDE`、`VERTICAL` 都有方向表，但更新时用于查表的字段是 **`self.shakeType`**。本版全体 Lua 精确搜索 `shakeType`，除这处读取和注释外未见赋值。按上述原版构造路径，查不到该字段时回落到 `FULL`，不能从传入枚举推断只沿单轴偏移。[枚举](../../../../raw/current/scripts/constants.lua#L2404-L2408) [方向表](../../../../raw/current/scripts/camerashake.lua#L9-L45) [实际取表](../../../../raw/current/scripts/camerashake.lua#L82)
- `speed` 是在方向间切换的时间步长。模式为空、步长或时长为零会停止。正时长和步长下，累计时间超过 `duration + 2 × speed` 才走超时停止。幅度按 `duration` 线性缩放，未截断到非负值，尾段不能按“到时长立刻删除”理解。[停止](../../../../raw/current/scripts/camerashake.lua#L68-L79) [方向与缩放](../../../../raw/current/scripts/camerashake.lua#L87-L106) [插值](../../../../raw/current/scripts/easing.lua#L40-L41)
- `WallUpdate` 把服务器暂停状态作为 `dontupdatepos` 传入。它跳过一段位置跟随计算，抖动更新仍在该条件之外。镜头自身 `paused` 才会在函数开头直接返回。偏移的 x 分量沿镜头右向量应用，y 分量叠加到高度。无返回偏移时清除对象，后续 `Apply` 提交镜头位置。[驱动](../../../../raw/current/scripts/update.lua#L33-L34) [传参](../../../../raw/current/scripts/update.lua#L75-L76) [暂停](../../../../raw/current/scripts/cameras/followcamera.lua#L410-L418) [偏移](../../../../raw/current/scripts/cameras/followcamera.lua#L465-L473) [提交入口](../../../../raw/current/scripts/cameras/followcamera.lua#L527-L529) [引擎调用](../../../../raw/current/scripts/cameras/followcamera.lua#L259-L267)

## 关键接口

### 后处理从登记到启用

`ModSafeStartup` 先加载模组，稍后在全局实体上调用 `AddPostProcessor`，再加载扩展其元表的脚本。非专服才依次构建原版效果、调用 `BuildModShaders` 和 `SortAndEnableShaders`。这也包括非专服主机。[启动入口](../../../../raw/current/scripts/main.lua#L523-L530) [模组加载](../../../../raw/current/scripts/main.lua#L399) [全局实体](../../../../raw/current/scripts/main.lua#L448-L452) [后处理](../../../../raw/current/scripts/main.lua#L463-L474) [元表](../../../../raw/current/scripts/postprocesseffects.lua#L1)

| 阶段 | 如何判断是否生效 |
|---|---|
| 准备资源与效果 | 常量文件提供空的采样器、统一变量和效果表。构建函数取得引擎返回的句柄并接线。例如基础调色与线段扭曲共用合并后的调色采样，Bloom 从横向、纵向模糊结果采样。[容器](../../../../raw/current/scripts/constants.lua#L1881-L1884) [调色](../../../../raw/current/scripts/postprocesseffects.lua#L222-L241) [Bloom](../../../../raw/current/scripts/postprocesseffects.lua#L287-L298) |
| 模组登记 | 运行时可在 `modmain.lua` 用 `AddModShadersInit` 和 `AddModShadersSortAndEnable` 分别登记回调。世界生成环境提前返回。加载模组时尚未执行这里的构建阶段，应把依赖后处理对象的操作放进回调。[加载入口](../../../../raw/current/scripts/mods.lua#L539-L544) [环境边界](../../../../raw/current/scripts/modutil.lua#L436-L437) [登记](../../../../raw/current/scripts/modutil.lua#L544-L553) [收集](../../../../raw/current/scripts/mods.lua#L818-L837) [构建回调](../../../../raw/current/scripts/postprocesseffects.lua#L336-L340) |
| 排序与初始选用 | 以 `ColourCube` 为基准，脚本请求的相对顺序为 `ZoomBlur → Bloom → Distort → ColourCubeLineDistort → ColourCubeRingDistort → ColourCube → Lunacy → MoonPulse → MoonPulseGrading`。接着 `SetVisualEffect(nil)` 选择普通调色，再执行模组排序与启用回调。排序不保证所有效果同时开启。[排序](../../../../raw/current/scripts/postprocesseffects.lua#L344-L359) [回调](../../../../raw/current/scripts/postprocesseffects.lua#L371-L373) [三者互斥](../../../../raw/current/scripts/postprocesseffects.lua#L379-L390) |
| 运行中改参数 | `colourcube` 将环境、低理智、月狂三组纹理送至通道 0、1、2。`SetColourCubeLerp` 的通道 0 写三项插值参数，1 和 2 则分别调层混合参数。具体切换条件见 [[reference/components/colourcube|调色组件]]。[消费端](../../../../raw/current/scripts/components/colourcube.lua#L443-L446) [参数分流](../../../../raw/current/scripts/postprocesseffects.lua#L31-L50) |

### 关闭普通扭曲后还要看哪些状态

画面设置应用时，在有前端的分支按辉光设置和扭曲系数是否大于零调用两个开关。`IsDistortionEnabled` 读取一般扭曲标记，实际提交给 `Distort` 的条件是该标记为真**或**鱼眼镜头半径为正。例如 `DroneZapOver` 启用时设置半径 0.8，禁用且仍有来源时置零。[设置应用](../../../../raw/current/scripts/playerprofile.lua#L1731-L1755) [半径](../../../../raw/current/scripts/postprocesseffects.lua#L125-L129) [查询](../../../../raw/current/scripts/postprocesseffects.lua#L147-L155) [控件](../../../../raw/current/scripts/widgets/dronezapover.lua#L136-L151)

`SetDistortionEnabled` 和 `SetLunacyEnabled` 都会按一般扭曲与月狂标记的逻辑与重算 `ZoomBlur`，鱼眼镜头半径不参与这一判断。直接调用 `SetZoomBlurEnabled` 仍可改动它，直到后续再被写入。[开关关系](../../../../raw/current/scripts/postprocesseffects.lua#L147-L171) [月狂混合分支](../../../../raw/current/scripts/components/colourcube.lua#L225-L233)

## 典型接入

### 线段扭曲如何避免旧对象清掉新效果

`rocky_snip_fx` 在非专服用 `updatelooper` 挂接 `snip_PostUpdate`。动画时间小于 0.5 且屏幕宽高有效时，先把两端坐标转成屏幕比例，再检测线段是否与屏幕相交。首次满足条件时领取序号。推入成功则保留更新和移除清理。结束或失败会尝试清掉自己的效果并移除更新。[注册](../../../../raw/current/scripts/prefabs/rocky_boss.lua#L1167) [挂接](../../../../raw/current/scripts/prefabs/rocky_boss.lua#L1012-L1019) [时间与屏幕](../../../../raw/current/scripts/prefabs/rocky_boss.lua#L938-L960) [推入与退出](../../../../raw/current/scripts/prefabs/rocky_boss.lua#L964-L992)

`GetNextVisualEffectGUID` 递增全局序号。`PushLineDistortion` 拒绝旧序号。当前序号若遇扭曲系数非正，则将宽度和位移清零，恢复普通调色并返回假。成功时宽度与位移都乘设置系数。`ClearLineDistortion` 仅接受当前序号。[系数读取](../../../../raw/current/scripts/playerprofile.lua#L741-L745) [作用与清理](../../../../raw/current/scripts/postprocesseffects.lua#L394-L422)

## 常见陷阱与限制

- `PushRingDistortion` 与线段扭曲共用序号。序号不匹配时返回假，匹配但扭曲系数非正时恢复普通调色并返回假。通过后选中 `ColourCubeRingDistort` 并设置环形参数。普通调色、线段扭曲和环形扭曲互斥，`ClearRingDistortion` 只在序号仍匹配时恢复普通调色。[创建边界](../../../../raw/current/scripts/postprocesseffects.lua#L240-L253) [列表](../../../../raw/current/scripts/postprocesseffects.lua#L379-L390) [请求路径](../../../../raw/current/scripts/postprocesseffects.lua#L433-L458)
- 本快照的 [lighting.lua](../../../../raw/current/scripts/lighting.lua) 为 0 字节，没有可引用行。全体 Lua 中按模块名、文件名及 `require`、`dofile`、`loadfile`、`LoadScript` 的字面路径检索，未见该文件的直接加载。查全屏调色从上面的后处理注册链进入。

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。环形扭曲已参与构建、排序和互斥选择，与线段扭曲共用请求序号。仅静态核对，未实机测试。
- 源码审阅　2026-12-12，Steam buildid 26797476。核对震屏编码与端侧消费、方向回落、后处理构建、开关和线段扭曲清理。
- 未覆盖　引擎及动态拼名加载、网络包时序、实际着色器执行与第三方模组覆盖。
- 游戏运行　未运行。

同一更新函数中的音量切换见 [[reference/mechanisms/core/audio-mixing|声音预加载与混音切换]]。返回 [[index/reference/mechanisms/core/index|核心系统与工具]]。
