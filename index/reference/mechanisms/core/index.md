---
title: 核心系统与工具索引
created: 2026-12-12
updated: 2026-12-12
type: index
tags: [overview]
---

# 核心系统与工具

## 镜头、声音与地皮

| 页面入口 | 需求摘要 | 必要别名 / 状态 |
|---|---|---|
| [[reference/mechanisms/core/camera-postprocess|镜头抖动与画面后处理]] | 查逐人震屏的量化与方向回落、专服占位和非专服着色器的构建、启用及清理 | 镜头抖动、震屏、ShakeAllCameras、CameraShake、PostProcessor、AddModShadersInit、线段扭曲、lighting.lua / active |
| [[reference/mechanisms/core/audio-mixing|声音预加载与混音切换]] | 查 PS4 启动预读条件、混音优先级、两种暂停及滤镜和循环声的撤销 | TheMixer、PushMix、PopMix、DeleteMix、PreloadSounds、暂停混音、声音预加载 / active |
| [[reference/mechanisms/core/terrain-postload|地皮表现、世界生成替换与平台加载补丁]] | 查生成参数、噪声地皮和资源组选取、世界图层装配、WIN32_RAIL 投票条件及火焰等级表来源 | 地皮边缘、蛛网图层、噪声地皮、PrefabSwaps、prefabswaps_start、dlcsupport_worldgen、platformpostload、FireLevel / active |

## 运行时工具与存档

| 页面入口 | 需求摘要 | 必要别名 / 状态 |
|---|---|---|
| [[reference/mechanisms/core/runtime-objects|制作排序对象、物品代理与输入事件]] | 追踪制作菜单如何迭代排序对象、客户端如何预览同一物品的不同件数，以及输入处理器如何分发和解除回调 | MetaClass、EntityScriptProxy、EventProcessor、stackable_preview_context、traps.lua / active |
| [[reference/mechanisms/core/geometry-and-weights|三维距离、平面碰撞与随机选择]] | 区分三维采样和平面命中，核对加权列表的取值区间及木牌随机文本的生成和提交条件 | Vec3Util_DistSq、HitBox、weighted_list、getChoice、signgenerator / active |
| [[reference/mechanisms/core/shard-storage|分片存档索引、死亡记录与本地键值]] | 区分前端槽位与单分片索引，追踪旧档转换、死亡记录截断、账户键值合并及各自的持久化格式 | ShardSaveGameIndex、ShardGameIndex、PlayerDeaths、Morgue、TheGenericKV、util/savedata、fileutil、json.encode / active |
| [[reference/mechanisms/core/configuration-versioning|平台配置、发布版本与错误反馈]] | 查平台选项何时读取、界面版本和模组发布标识如何生成，以及已知错误与反馈截图各自的触发条件 | TheConfig、CURRENTVERSION、CurrentRelease、versioning_prefabs、versioning_skins、known_assert、TheScreenshotter / active |

## 本地化与角色台词

| 页面入口 | 需求摘要 | 必要别名 / 状态 |
|---|---|---|
| [[reference/mechanisms/core/localization-fonts|翻译、字体加载与加载画面提示]] | 按启动顺序查 PO 覆盖、字体回退和加载提示候选，区分展示计数与构造时权重 | LanguageTranslator、TranslateStringTable、LoadFonts、AddLoadingTip / active |
| [[reference/mechanisms/core/chat-text|聊天文本过滤、词预测、补全与 Emoji]] | 区分服务器名称隐藏与聊天本地过滤，查输入框候选、Emoji 权限及选词写回 | ProfanityFilter、ApplyLocalWordFilter、WordPredictor、TextCompleter / active |
| [[reference/mechanisms/core/character-speech|角色台词表结构与加载边界]] | 按角色键查 15 份台词，对照普通发言、检查描述与动作失败回退到通用表的不同条件 | STRINGS.CHARACTERS、speech_wilson、GetActionFailString / active |

## 调试与性能分析

| 页面入口 | 需求摘要 | 必要别名 / 状态 |
|---|---|---|
| [[reference/mechanisms/core/debug-tools|调试菜单、控制台日志与对象检视]] | 排查调试菜单为何打不开、命令在哪一端执行、日志为何看不到，以及怎样从堆栈、实体和递归表定位问题 | DebugMenuScreen、debugmenu、DEBUG_MENU_ENABLED、CHEATS_ENABLED、CONSOLE_ENABLED、debugprint、stacktrace、debughelpers、inspect、c_dump、dtable、StackTrace / active |
| [[reference/mechanisms/core/profiling|Lua 性能剖析、实体计数与世界快照]] | 区分引擎采样与 Lua 函数统计，核对世界生成报告为何未写入、实体统计口径和性能元数据何时能带上存档 | profiler、perfutil、newProfiler、PROFILE_world_gen、Grab Profile、ToggleFrameProfiler、CountEntities、GetProfilerMetaData、ExpandWorldFromProfile / active |

返回 [[index/reference/mechanisms/index|内部机制]]。
