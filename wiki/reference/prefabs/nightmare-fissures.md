---
title: "梦魇裂缝与绝望石矿苗（fissure 系列）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "三种梦魇裂缝随相位改变碰撞、灯光和放出影怪。普通和遗迹裂缝可被裂影仆从管理器接管，受控流程开启绝望石矿苗。战线裂缝由档案馆破口事件生成，并把战线位置传给生成的影怪。"
aliases: ["fissure", "fissure_lower", "fissure_grottowar", "梦魇裂缝", "上层梦魇裂缝", "遗迹梦魇裂缝", "档案馆战线裂缝", "受控裂缝矿苗", "裂缝刷怪", "受控裂缝采矿"]
tags: [prefab, worldgen, network-sync, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/nightmarefissure.lua", "prefabs/nightmarelightfx.lua", "prefabs/nightmarecreature.lua", "prefabs/archive_props.lua", "prefabs/cave.lua", "components/grottowarmanager.lua", "components/shadowthrallmanager.lua", "components/childspawner.lua", "components/workable.lua", "components/nightmareclock.lua", "components/worldstate.lua", "brains/nightmarecreaturebrain.lua", "map/rooms/cave/ruins.lua", "map/rooms/cave/spillagmites.lua", "map/graphnode.lua", "map/customize.lua", "map/forest_map.lua", "map/caves_retrofit_land.lua", "map/static_layouts/retrofit_moonmush.lua", "worldsettings_overrides.lua", "worldsettingsutil.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 梦魇裂缝与绝望石矿苗（fissure 系列）

## 快速判断

- 裂缝是可变状态的固定地貌。梦魇相位分别控制碰撞、宿主灯光和生成队列，裂缝外观有独立父挂 FX。战线变体另传 `war_home` 给生成的梦魇生物。[相位](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L111-L208) · [战线回调](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L576-L590)
- 看见裂缝打开只说明相位或受控表现，能否开采要查附着的 `workable` 与受控矿苗冷却。普通 `fissure`、遗迹 `fissure_lower` 有此组件，战线裂缝沿用普通刷怪链。[工厂差异与采矿门禁](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L299-L302) · [采矿接线](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L528-L555)

## 注册与构造

三个变体共用 `Make`。公共端建联网 Transform、AnimState、SoundEmitter 和 Light，初始无碰撞、灯熄灭并播 `idle_closed`；客户端监听 `lightdirty`。主模拟实际生成父挂 FX，再加 `childspawner`，按变体追加组件并接世界相位和存读回调。[共同构造](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L454-L574)

| 注册名 | 工厂调用／注册返回 | 动画与灯 | 专属接线 |
|---|---|---|---|
| `fissure` | [Make 调用](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L588) · [Prefab 返回](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L573) | `nightmare_crack_upper`、偏粉色的灯与 `upper_nightmarefissurefx`。 | 主模拟有 `workable`、`lootdropper`，初始采矿禁用，且可登记给裂影仆从管理器。 |
| `fissure_lower` | [Make 调用](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L589) · [Prefab 返回](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L573) | `nightmare_crack_ruins`、白灯与 `nightmarefissurefx`。 | 与普通裂缝同一套受控／采矿接线。 |
| `fissure_grottowar` | [Make 调用](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L590) · [Prefab 返回](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L573) | `fissure_grottowar`、偏粉色的灯与 `fissure_grottowarfx`。 | 主模拟另有 `knownlocations`，子体生成回调传 `war_home`；无上述采矿和受控登记。 |

专属接线见[登记白名单](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L299-L327)、[组件分支](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L528-L568)和[战线回调](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L576-L585)。三注册的精确 `STRINGS.NAMES` 在简中 PO 无条目。「梦魇裂缝」是世界生成设置 `FISSURE` 的简中名，也用作本页族称。普通和遗迹裂缝进入受控流程并显示矿苗时，宿主读取 `STRINGS.NAMES.DREADSTONE_STACK`，动态实显为「绝望石矿苗」。绝望石的正式名与矿苗显示键见 [[reference/prefabs/dreadstone#名称|绝望石名称]]。[设置简中](../../../raw/current/scripts/languages/chinese_s.po#L432625-L432627) · [矿苗简中](../../../raw/current/scripts/languages/chinese_s.po#L345020-L345022) · [临时检查与显示名](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L341-L385) · [显示函数](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L440-L443) · [安装范围](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L500-L509)

## 布局、档案馆战线与旧档

- 地图生成时，洞穴石笋房间等房间池给 `fissure` 分布权重，遗迹房间给 `fissure_lower` 分布权重。节点生成先过分布抽样，再选候选放置。世界生成设置 `fissure` 的转换表覆盖这两项；运行设置 `nightmarecreatures` 则调整三个变体共用的普通子体配置，设为 `never` 时初始化将巢内计数置零并按开关设置放出／补充计时器。[普通候选](../../../raw/current/scripts/map/rooms/cave/spillagmites.lua#L11-L26) · [遗迹候选](../../../raw/current/scripts/map/rooms/cave/ruins.lua#L14-L27) · [节点选取](../../../raw/current/scripts/map/graphnode.lua#L449-L471) · [生成设置与应用](../../../raw/current/scripts/map/customize.lua#L317) · [转换表](../../../raw/current/scripts/map/forest_map.lua#L216) · [转换逻辑](../../../raw/current/scripts/map/forest_map.lua#L285-L306) · [运行设置](../../../raw/current/scripts/worldsettings_overrides.lua#L882-L934) · [构造实际读取](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L528-L538)
- 战线由世界事件 `ms_archivesbreached` 启动，档案馆补齐宝石开启供电时会请求启战。未开战且没有待执行任务时，延迟 7 秒派发。若存档记录了待发起的 `startwar`，读档也会重走延时入口。`grottowarmanager` 首次启动先布前线，再请求梦魇时钟切到 `wild`。有有效的旧档前线标记及中心时，优先把登记的有效点替换为 `fissure_grottowar` 或 `nightmaregrowth_spawner`；已成功走这条分支就直接返回。新图路径依 `GrottoWarEntrance` 节点选不同深度的邻接边，尝试可走且远离地洞的偏移，再放出战线裂缝或梦魇城墙生成器。置点函数找不到偏移时跳过该点。[排定事件](../../../raw/current/scripts/prefabs/archive_props.lua#L692-L699) · [供电发起](../../../raw/current/scripts/prefabs/archive_props.lua#L803-L807) · [读档续排](../../../raw/current/scripts/prefabs/archive_props.lua#L899-L900) · [战线监听](../../../raw/current/scripts/components/grottowarmanager.lua#L343-L350) · [启动](../../../raw/current/scripts/components/grottowarmanager.lua#L279-L291) · [时钟接线](../../../raw/current/scripts/components/nightmareclock.lua#L212-L215) · [旧档标记注册](../../../raw/current/scripts/map/static_layouts/retrofit_moonmush.lua#L3510-L3521) · [中心标记](../../../raw/current/scripts/map/static_layouts/retrofit_moonmush.lua#L3587) · [补建布置](../../../raw/current/scripts/map/caves_retrofit_land.lua#L145-L147) · [旧档优先](../../../raw/current/scripts/components/grottowarmanager.lua#L133-L177) · [拓扑与选点](../../../raw/current/scripts/components/grottowarmanager.lua#L180-L263)
- 旧档路径用补建中心，新图路径用入口节点中心作为 `war_home`。成功放出的战线裂缝记住该点，`childspawner` 在子体成功生成后才调用回调，把位置写给具备 `knownlocations` 的子体。梦魇生物的游荡节点优先读 `war_home`，无此值才读 `home`。战线管理器的读档字段 `_enabled2` 用来恢复已开战状态，`OnLoad` 本身不重跑布线。[两条布线赋值](../../../raw/current/scripts/components/grottowarmanager.lua#L133-L150) · [拓扑赋值](../../../raw/current/scripts/components/grottowarmanager.lua#L208-L223) · [子体传值](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L576-L585) · [生成消费](../../../raw/current/scripts/components/childspawner.lua#L554-L574) · [生物组件](../../../raw/current/scripts/prefabs/nightmarecreature.lua#L240-L264) · [游荡消费](../../../raw/current/scripts/brains/nightmarecreaturebrain.lua#L61) · [管理器存读](../../../raw/current/scripts/components/grottowarmanager.lua#L360-L371)

## 普通梦魇相位

| 相位 | 碰撞与目标光半径 | 子体处理 |
|---|---|---|
| `calm` | 移除碰撞、渐灭至 0，主动画与 FX 收拢。 | 停止放出、开始补充。遍历在外子体，按组件存在性清战斗目标、清显式掉落与概率掉落表、生命归零。 |
| `warn` | 恢复障碍碰撞、半径 2，播放预警。 | 本相位处理不主动切换生成队列。 |
| `wild` | 障碍碰撞、半径 5，切全开动画。 | 启动放出并暂停补充。 |
| `dawn` | 障碍碰撞、半径 2，切趋于收拢动画。 | 仍启动放出并暂停补充。 |

时钟派发 `nightmarephasechanged`，`worldstate` 更新 `nightmarephase`，裂缝主模拟的世界状态观察器接收。通常延迟随机不到 2 秒开始，休眠或要求即时的分支直接应用。客户端用同步起始／目标半径和帧进度插值，点亮 15 帧、熄灭 10 帧为工厂的插值上限。父挂动画另由宿主调用，与同步半径分开。[时钟派发](../../../raw/current/scripts/components/nightmareclock.lua#L245-L258) · [变量更新](../../../raw/current/scripts/components/worldstate.lua#L108-L113) · [相位监听](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L554-L559) · [相位表](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L111-L208) · [子体处理](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L52-L86) · [应用时机](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L265-L297) · [插值](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L3-L50) · [客户端接线](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L493-L526)

通常子体候选是 `crawlingnightmare`。稀有子体的第一道 `TryLuckRoll` 基值 `.35`；抽中后再由 `GetRareChildFn` 选择 `ruinsnightmare` 或 `nightmarebeak`。后一抽的上古候选基值在活跃暗影裂隙时为 `.9`，否则 `.4`，两次抽取各自使用对应的幸运公式。可走放出点和生成成功都在组件链中另外判定。[稀有候选](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L445-L452) · [工厂配置](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L528-L538) · [基值](../../../raw/current/scripts/tuning.lua#L8416-L8417) · [抽取和落点消费](../../../raw/current/scripts/components/childspawner.lua#L517-L574)

## 受控裂缝、采矿与存读

1. 普通与遗迹裂缝醒来时向 `shadowthrallmanager` 登记，睡眠时撤销。管理器在活跃暗影裂隙路径调用 `TickFindingGoodFissures`，先检查 `TUNING.FISSURE_SHADOWTHRALLS_ENABLED`，关闭时连内部冷却都不检查便返回。开启且冷却结束、尚无受控裂缝时通常搜索已登记候选；拓扑 `overrides.fissure` 为 `never` 时，改尝试找合法位置以生成临时 `fissure`。缺少附近已登记候选本身不会走临时生成分支。临时裂缝平时按 `calm` 处理，被接管时进入 `controlled`。[登记](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L299-L328) · [活跃条件](../../../raw/current/scripts/components/shadowthrallmanager.lua#L141-L157) · [取候选与临时生成](../../../raw/current/scripts/components/shadowthrallmanager.lua#L87-L122) · [临时标志与相位](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L273-L297) · [初始化](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L435-L438)
2. 接管时转红光（目标半径 3）并切 `idle_open_rift` 动画链，清理普通放出的子体。普通运行中的受控动画完成才通知管理器；管理器核对同一受控裂缝、当前无矿苗再生任务后开启 `workable`。非读档路径先恢复 6 工作量并触发生成 FX，再延迟 7 帧挂 `inspectable`、显示矿苗三个符号与名称。因而采矿许可先于显示；开采仍受 `toughworker` 或工具的重型工作能力判定。[受控相位](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L210-L262) · [完成通知](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L88-L96) · [消费与门槛](../../../raw/current/scripts/components/shadowthrallmanager.lua#L502-L511) · [矿苗显示和许可](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L360-L385) · [工作类型](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L540-L552) · [工具判定](../../../raw/current/scripts/components/workable.lua#L189-L205) · [工作量](../../../raw/current/scripts/tuning.lua#L7803)
3. 挖尽时撤检查与外观，在裂缝处调用三次 `SpawnLootPrefab("dreadstone")`，并通知管理器开启一游戏日的矿苗冷却。释放受控裂缝时禁用采矿并清动态名，再恢复默认资源和世界相位。临时裂缝进入动画结束侵蚀移除的路径，先停止存储、相位监听和候选登记。[采矿收尾](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L341-L358) · [冷却](../../../raw/current/scripts/components/shadowthrallmanager.lua#L474-L493) · [冷却常量](../../../raw/current/scripts/tuning.lua#L7804) · [释放与清理](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L388-L438) · [临时裂缝解除](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L98-L109) · [[reference/prefabs/dreadstone#获取|绝望石其他来源]]
4. 读档先迁移旧格式的子体计时器，并按保存记录恢复 `temp`。管理器重建保存的矿苗冷却、在后置阶段重新绑已找回的受控裂缝并直接上受控外观；没有待定的矿苗冷却时走 `fromload` 恢复可采及符号，保留由 `workable.savestate` 恢复的剩余工作量。光、矿苗和单位恢复由各自回调管理。[裂缝预读与保存](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L330-L339) · [兼容计时器](../../../raw/current/scripts/worldsettingsutil.lua#L71-L85) · [工作量读写](../../../raw/current/scripts/components/workable.lua#L106-L121) · [管理器读档](../../../raw/current/scripts/components/shadowthrallmanager.lua#L615-L633) · [后置恢复](../../../raw/current/scripts/components/shadowthrallmanager.lua#L646-L663) · [从档显示](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L370-L385)

## 关联机制导航

| 对象 | 本体如何接入 | 入口 |
|---|---|---|
| 组件 `childspawner`、`worldsettingstimer` | 三变体共用 `childspawner` 产怪。计时 helper 按需要给裂缝加 `worldsettingstimer`，将放出和补充接到外部计时器。 | [[reference/components/childspawner|childspawner]] · [转接](../../../raw/current/scripts/worldsettingsutil.lua#L87-L121) · [洞穴宿主](../../../raw/current/scripts/prefabs/cave.lua#L515-L525) |
| 组件 `workable`、`lootdropper`、动态 `inspectable` | 普通与遗迹裂缝由受控流程打开采矿，矿苗出现时添加检查，开采完或解控移除。 | [主模拟接线](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L540-L552) · [动态检查](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L341-L367) |
| 组件 `knownlocations` | 战线变体存放位置并传给子体；地图业务由洞穴的 `grottowarmanager` 挂载消费。 | [[reference/components/knownlocations|knownlocations]] · [[reference/components/grottowarmanager|grottowarmanager]] · [挂载](../../../raw/current/scripts/prefabs/cave.lua#L524) |
| `shadowthrallmanager` | 受控单位、矿苗、瘴气和裂影仆从由洞穴管理器协调。 | [[reference/components/shadowthrallmanager|shadowthrallmanager]] · [[reference/prefabs/shadowthrall-hands-horns#裂缝三槽和协同索敌|裂影仆从生成槽]] · [挂载](../../../raw/current/scripts/prefabs/cave.lua#L570) · [生成消费](../../../raw/current/scripts/components/shadowthrallmanager.lua#L502-L534) |
| 联网 FX | 三种 FX 由本体生成并父挂；宿主 Light 负责照明。战线 FX 的客户端高亮回调按父级注册名检查，传入 `fissure` 与战线宿主名不匹配。 | [实际生成](../../../raw/current/scripts/prefabs/nightmarefissure.lua#L525-L526) · [FX 工厂与高亮](../../../raw/current/scripts/prefabs/nightmarelightfx.lua#L7-L12) · [参数](../../../raw/current/scripts/prefabs/nightmarelightfx.lua#L45-L48) · [[reference/prefabs/nightmarelightfx#关联机制导航|动画 FX]] · [[reference/prefabs/nightmare-landmarks#梦魇灯座|同相位的梦魇灯座]] |

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。裂影仆从管理器先检查 FISSURE_SHADOWTHRALLS_ENABLED，关闭时不查候选也不找临时裂缝。仅静态核对，未实机测试。
- 源码审阅 2026-11-28，Steam build 26797476。核对三注册、名称、布局候选、实际生成、旧档战线标记、相位、子体位置消费、受控动效及采矿、存读恢复。未实测老地图补建失败、运行端淡光与动画时序、休眠／解控交错和实体父子引擎回收结果。
- 游戏运行未执行。

返回 [[index/reference/prefabs/landmark-ruins-and-relics-index|遗迹机关、雕像与遗骨]]。
