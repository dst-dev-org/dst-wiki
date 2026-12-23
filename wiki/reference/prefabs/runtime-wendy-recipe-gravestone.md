---
title: "温蒂的墓碑建造代理与预览"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "温蒂的墓碑配方用本地预览吸附遗骸，生成联网代理开启书写。结束书写时，主模拟重新寻找遗骸并在代理位置生成墓碑。"
aliases: ["wendy_recipe_gravestone", "wendy_recipe_gravestone_placer", "温蒂墓碑", "墓碑建造代理", "墓碑放置预览", "书写墓志铭", "遗骸吸附"]
tags: [prefab, recipe, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/wendy_recipe_gravestone.lua", "prefabutil.lua", "recipes.lua", "components/placer.lua", "components/playercontroller.lua", "components/builder.lua", "components/builder_replica.lua", "components/map.lua", "components/writeable.lua", "components/writeable_replica.lua", "prefabs/writeable_classified.lua", "writeables.lua", "widgets/writeablewidget.lua", "widgets/redux/craftingmenu_details.lua", "networkclientrpc.lua", "simutil.lua", "prefabs/gravestone.lua", "entityscript.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 温蒂的墓碑建造代理与预览

## 快速判断

- **职责与适用** — `wendy_recipe_gravestone_placer` 是操作玩家的本地放置预览。`wendy_recipe_gravestone` 是世界中的联网书写代理，结束书写后由主模拟生成真正的 [[reference/prefabs/gravestone|墓碑]]。[配方与两个注册](../../../raw/current/scripts/recipes.lua#L161) [转成墓碑](../../../raw/current/scripts/prefabs/wendy_recipe_gravestone.lua#L28-L55)
- **优先使用** — 查遗骸吸附与实际提交坐标，跟 `onupdatetransform`、`override_testfn` 和 `override_build_point_fn` 三个预览回调。查新增墓志铭的时机，跟 `OnWritingEnded`。[预览回调](../../../raw/current/scripts/prefabs/wendy_recipe_gravestone.lua#L90-L125) [结束写入](../../../raw/current/scripts/prefabs/wendy_recipe_gravestone.lua#L39-L53)
- **重要副作用** — 主模拟会在书写结束时重新扫描。遗骸此时已经消失仍继续立碑，取消书写也会立碑并保留成品默认墓志铭。[取消提交](../../../raw/current/scripts/widgets/writeablewidget.lua#L51-L67) [生成与文本条件](../../../raw/current/scripts/prefabs/wendy_recipe_gravestone.lua#L28-L53)
- **修改边界** — 主模拟建造请求仍走配方地图门禁，遗骸吸附由本地预览决定。这里覆盖这两个注册的建造和书写接线，技能树取得路径与玩家公共输入／预测留待 PC 先导。[配方字段](../../../raw/current/scripts/recipes.lua#L161) [主模拟点位检查](../../../raw/current/scripts/components/builder.lua#L1113-L1124)

## 注册与构造

| 注册名 | 创建端与时点 | 宿主、公共段与主模拟段 |
|---|---|---|
| `wendy_recipe_gravestone_placer` | 本地 `PlayerController:StartBuildPlacementMode` 按配方生成预览，绑定操作玩家与建造配方 | 文件以实际名称调用 `MakePlacer`。本地实体有 Transform、AnimState、`placer`，无 Network，不存档。后置隐藏 `flower`，创建并挂接本地土堆预览和定位回调。[预览创建](../../../raw/current/scripts/components/playercontroller.lua#L1551-L1569) [通用工厂](../../../raw/current/scripts/prefabutil.lua#L1-L18) [组件与后置](../../../raw/current/scripts/prefabutil.lua#L31-L64) [具名注册与后置](../../../raw/current/scripts/prefabs/wendy_recipe_gravestone.lua#L154-L174) |
| `wendy_recipe_gravestone` | 主模拟 `Builder:DoBuild` 取 `recipe.product`，给世界中的代理设置位置与角度并发 `onbuilt` | 公共段有 Transform、Network 和 `NOCLICK`，主模拟再挂 `writeable` 与建造监听。建造者成为书写者及 `writeable_classified` 的同步目标，世界代理仍是该 classified 的父实体。[产物创建](../../../raw/current/scripts/components/builder.lua#L723-L727) [落点与事件](../../../raw/current/scripts/components/builder.lua#L817-L825) [代理工厂](../../../raw/current/scripts/prefabs/wendy_recipe_gravestone.lua#L58-L86) [父子与定向](../../../raw/current/scripts/components/writeable_replica.lua#L3-L19) [目标写入](../../../raw/current/scripts/components/writeable_replica.lua#L122-L127) |

配方键为 `wendy_gravestone`，材料是石砖 1、深色花瓣 4，登记 `TECH.NONE` 和 `builder_skill="wendy_makegravemounds"`。制作界面优先取配方名，缺该名称时读取产物名。此处产物的简中名称键 `NAMES.WENDY_RECIPE_GRAVESTONE` 为「墓碑」，预览注册名用于定位工厂。[配方配置](../../../raw/current/scripts/recipes.lua#L161) [制作界面选名](../../../raw/current/scripts/widgets/redux/craftingmenu_details.lua#L251-L255) [产物译名](../../../raw/current/scripts/languages/chinese_s.po#L354765-L354767) [石砖译名](../../../raw/current/scripts/languages/chinese_s.po#L344715-L344717) [深色花瓣译名](../../../raw/current/scripts/languages/chinese_s.po#L349620-L349622)

## 关联机制导航

| 对象 | 本页接线 | Wiki／源码入口与证据 |
|---|---|---|
| 组件 `placer` | 先更新预览位置，再读取覆写测试的两项返回。本配方以遗骸吸附标记作为可建造值，原版接线提供的第二项为 `nil`。土堆预览以引擎 `SetParent` 挂在预览下，`LinkEntity` 登记到 `placer.linked`，用于预览的亮度、着色和显隐 | [[reference/components/placer|placer]]。[两项返回的消费者](../../../raw/current/scripts/components/placer.lua#L231-L241) [覆写测试](../../../raw/current/scripts/prefabs/wendy_recipe_gravestone.lua#L117-L124) [原版测试接线](../../../raw/current/scripts/components/playercontroller.lua#L1564-L1568) [注册关系](../../../raw/current/scripts/prefabs/wendy_recipe_gravestone.lua#L131-L167) [更新与测试](../../../raw/current/scripts/components/placer.lua#L518-L527) [联动表现](../../../raw/current/scripts/components/placer.lua#L539-L574) |
| 组件 `writeable` | 主模拟关默认书写标签和自动描述，书写距离设为 2，`OnWritten` 为空，立碑逻辑挂在 `OnWritingEnded` | [[reference/components/writeable|writeable]]。[挂载](../../../raw/current/scripts/prefabs/wendy_recipe_gravestone.lua#L77-L84) [结束与距离](../../../raw/current/scripts/components/writeable.lua#L207-L255) |
| 同步 `writeable_replica`／`writeable_classified` | 代理的 Replica 创建隐藏 classified。服务端随 `writer` 改变定向给写作者，清空时目标切回代理。远端取得 classified 后排开窗任务，只有本端 `ThePlayer` 有 HUD 才开窗，提交经 RPC 回到主模拟书写组件 | [writer 变更](../../../raw/current/scripts/components/writeable.lua#L43-L45) [接收关联](../../../raw/current/scripts/prefabs/writeable_classified.lua#L11-L19) [开窗与提交](../../../raw/current/scripts/components/writeable_replica.lua#L49-L101) [定向](../../../raw/current/scripts/components/writeable_replica.lua#L122-L127) [RPC 消费](../../../raw/current/scripts/networkclientrpc.lua#L1066-L1076) |
| 界面与资源 | 预览用 `gravestones` 的 `grave1` 和 `gravedirt`。书写界面按代理 Prefab 名选 `ui_board_5x3`，用温蒂的墓志铭列表抽取默认文案与随机按钮结果 | [资源与预览](../../../raw/current/scripts/prefabs/wendy_recipe_gravestone.lua#L1-L4) [动画配置](../../../raw/current/scripts/prefabs/wendy_recipe_gravestone.lua#L145-L174) [书写界面配置](../../../raw/current/scripts/writeables.lua#L57-L82) [界面译名「书写墓志铭」](../../../raw/current/scripts/languages/chinese_s.po#L368780-L368782) |
| 关联 Prefab | 本地预览和主模拟完成时都查 `skeleton`／`skeleton_standin`。完成时先生成 `attune_out_fx`，再生成 `gravestone` | [[reference/prefabs/world-skeletons#矮坟|矮坟及遗骸]]、[[reference/prefabs/attune_out_fx#关联机制导航|调谐特效复用]]、[[reference/prefabs/gravestone|墓碑]]。[主模拟查找与生成](../../../raw/current/scripts/prefabs/wendy_recipe_gravestone.lua#L26-L45) |

## 关键流程

### 吸附与预览结束

1. 预览每次更新在当前平面位置周围 1 单位查找带两个标签之一的遗骸，剔除 `GetCurrentPlatform()` 非空的候选。筛选后为空便把 `_accept_placement` 设为 false，有结果便将预览移到余下第一项的 X/Z 并设为 true。`override_testfn` 以 `_accept_placement` 作为可建造值，丢弃 `testfn` 的第一项并透传第二项。原版控制器装上的 `testfn` 沿建造 Replica 和地图检查只返回一项，因此覆写的第二项为 `nil`。只有未安装 `testfn` 时才保留初值 `false`。组件随后在 `hide_if_cannot_build` 为真且不可建造时，把 `self.mouse_blocked` 设为 `true`。[吸附与覆写](../../../raw/current/scripts/prefabs/wendy_recipe_gravestone.lua#L90-L125) [普通测试接线](../../../raw/current/scripts/components/playercontroller.lua#L1564-L1568) [Replica 转发](../../../raw/current/scripts/components/builder_replica.lua#L420-L422) [地图检查返回值](../../../raw/current/scripts/components/map.lua#L637-L642) [鼠标遮挡后处理](../../../raw/current/scripts/components/placer.lua#L518-L527)
2. 本地控制器提交建造时取 `override_build_point_fn` 给出的预览位置，经建造 Replica 调主模拟组件，远端则交控制器提交请求。主模拟 `MakeRecipeAtPoint` 检查建造缓存、配方资格和地图部署条件。该配方的遗骸搜索位于预览更新和书写结束，主模拟的通用地图检查读取配方部署字段。[提交点](../../../raw/current/scripts/components/playercontroller.lua#L2322-L2330) [Replica 转发](../../../raw/current/scripts/components/builder_replica.lua#L432-L437) [服务端门禁](../../../raw/current/scripts/components/builder.lua#L1113-L1124) [地图条件](../../../raw/current/scripts/components/map.lua#L624-L643) [配方](../../../raw/current/scripts/recipes.lua#L161)
3. 取消放置或切换预览时，控制器移除原预览。土堆预览由引擎父子关系挂接，`placer.linked` 表负责显示联动。当前 Lua 路径没有用 `AddChild` 登记土堆，也没有在 `Placer:OnRemoveEntity` 中逐项移除 `linked`，土堆跟随预览退休的引擎行为留待运行核验。[控制器移除](../../../raw/current/scripts/components/playercontroller.lua#L1526-L1562) [土堆挂接](../../../raw/current/scripts/prefabs/wendy_recipe_gravestone.lua#L162-L167) [组件清理](../../../raw/current/scripts/components/placer.lua#L29-L41) [Lua 子级与实体退休](../../../raw/current/scripts/entityscript.lua#L1787-L1804)

### 结束书写与立碑

1. 带建造者的 `onbuilt` 启动书写。组件和代理各有一个 `onbuilt` 监听，`BeginWriting` 用已有 writer 防重复。代理自身的回调发现没有 `data.builder` 会直接移除代理。书写界面接受按钮会先修剪并拒绝空文本，取消按钮提交 `nil`。[代理监听](../../../raw/current/scripts/prefabs/wendy_recipe_gravestone.lua#L13-L24) [组件监听](../../../raw/current/scripts/components/writeable.lua#L57-L82) [防重复](../../../raw/current/scripts/components/writeable.lua#L162-L174) [接受与取消](../../../raw/current/scripts/widgets/writeablewidget.lua#L19-L36) [取消发送](../../../raw/current/scripts/widgets/writeablewidget.lua#L51-L67)
2. 服务端 `Write` 验证当前 writer 和文本长度，设置文本后结束书写。书写者骑乘、离开 2 单位范围、目标不可见，以及书写者收到关弹窗或移除事件，也会经 `EndWriting` 结束。结束回调执行时 writer 尚在，随后清空 writer。远端 classified 移除时会取消待开窗任务或关窗，移除代理时服务端 Replica 显式移除 classified。[文本门禁与顺序](../../../raw/current/scripts/components/writeable.lua#L184-L239) [自动结束条件](../../../raw/current/scripts/components/writeable.lua#L246-L254) [关窗监听](../../../raw/current/scripts/components/writeable.lua#L66-L70) [移除与解绑定](../../../raw/current/scripts/components/writeable_replica.lua#L38-L67) [定向清退关窗](../../../raw/current/scripts/components/writeable_replica.lua#L104-L127) [Replica 移除调用](../../../raw/current/scripts/entityscript.lua#L1756-L1765)
3. `OnWritingEnded` 在代理位置 1 单位内通过 `FindEntity` 重查，不再按平台筛选，移除首个符合标签且可见的遗骸，未找到也继续。随后在代理坐标生成特效与墓碑，写板型并播放立碑声。`IsWritten()` 为真才把文本写进成品 `setepitaph` 与检查描述，成品的存读档沿用该字段。代理安排零延迟移除。[查找规则](../../../raw/current/scripts/simutil.lua#L31-L42) [替换与清理](../../../raw/current/scripts/prefabs/wendy_recipe_gravestone.lua#L28-L55) [是否已有文本](../../../raw/current/scripts/components/writeable.lua#L176-L178) [成品读档](../../../raw/current/scripts/prefabs/gravestone.lua#L167-L170) [成品存档](../../../raw/current/scripts/prefabs/gravestone.lua#L182-L188)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。温蒂墓碑预览剔除平台遗骸后吸附剩余首项，结束书写时的重查不做该筛选。仅静态核对，未实机测试。
- 源码审阅（2026-11-29，Steam buildid 26797476）核对两注册、配方与简中名、预览写读、指定书写者、结束与成品落地。
- 未覆盖项包括预览土堆引擎退休、书写未完成时代理的存读档、技能树取得与公共输入／预测。
- 游戏运行未执行。

返回 [[index/reference/prefabs/runtime-character-index|角色附属与装置代理]]。
