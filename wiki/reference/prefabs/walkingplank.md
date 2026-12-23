---
title: "跳板、古董跳板与龙鳞跳板（walkingplank 族）"
created: "2026-11-26"
updated: "2026-12-20"
type: prefab
summary: "四种船载跳板共用伸缩、走上与弃船流程。查船体生成和挂接、动作候选与实际执行，以及弃船后的两秒交互锁。含木船、草筏下水的同系皮肤与读档恢复。"
aliases: ["walkingplank", "walkingplank_ancient", "walkingplank_grass", "walkingplank_yotd", "跳板", "古董跳板", "龙鳞跳板", "船踏板", "跳板伸缩", "走上跳板", "弃船", "walkingplank_nautical", "walkingplank_pirate_skin", "walkingplank_shadow", "walkingplank_tesla", "walkingplank_wagstaff", "walkingplank_grass_pirate"]
tags: [prefab, actions, state-machine, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/walkingplank.lua", "prefabs/boat.lua", "prefabs/yotd_boats.lua", "components/hull.lua", "components/walkableplatform.lua", "components/walkingplank.lua", "components/walkingplankuser.lua", "components/hauntable.lua", "components/lootdropper.lua", "actions.lua", "componentactions.lua", "entityscript.lua", "prefabs/player_common.lua", "stategraphs/SGwalkingplank.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwilson_client.lua", "prefabskins.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskin.lua", "skins_defs_data.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 跳板、古董跳板与龙鳞跳板（walkingplank 族）

## 快速判断

- 职责与适用：跳板是由船体主模拟生成的联网附属实体。木船、草筏与古董船各自指定变体，龙蝇船和竞速影船共用龙鳞跳板。四个注册共用 `MakeWalkingPlank` 与 `SGwalkingplank`。[工厂和注册](../../../raw/current/scripts/prefabs/walkingplank.lua#L12-L56)
- 优先使用：换跳板品种或摆位查[宿主挂接、下水与存档](#宿主挂接下水与存档)，查左键走上与右键伸缩、弃船时看[动作候选与执行顺序](#动作候选与执行顺序)。船体的一般挂载入口见 [[reference/prefabs/boat#承载与上船接入|船体的承载与上船接入]]。
- 重要副作用：走上成功会把玩家传送到跳板位置并建立配对。正常弃船先解开占用，再将板锁定两秒，随后恢复伸出状态。[配对与弃船](../../../raw/current/scripts/components/walkingplank.lua#L21-L47) · [跳板状态](../../../raw/current/scripts/stategraphs/SGwalkingplank.lua#L45-L73) · [限时锁定](../../../raw/current/scripts/stategraphs/SGwalkingplank.lua#L96-L106)
- 修改边界：船体门控生成与挂接，板状态图维护伸缩及交互标签，玩家状态图提交动作并执行起跳、漂浮或落水分支。[挂接](../../../raw/current/scripts/prefabs/boat.lua#L534-L545) · [状态图绑定](../../../raw/current/scripts/prefabs/walkingplank.lua#L15-L41) · [玩家动作表](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1494-L1498) · [起跳分支](../../../raw/current/scripts/stategraphs/SGwilson.lua#L13649-L13719)

## 注册与构造

| 注册名／简中名 | 船体注册与构造入口 | 默认动画 build |
|---|---|---|
| `walkingplank` 跳板 | `boat` 的 `wood_fn`，设 `WOOD_BOAT_DATA.plank_prefab`。[宿主](../../../raw/current/scripts/prefabs/boat.lua#L751-L777) | `boat_plank_build`。[注册](../../../raw/current/scripts/prefabs/walkingplank.lua#L53) |
| `walkingplank_ancient` 古董跳板 | `boat_ancient` 的 `ancient_fn`，设 `ANCIENT_BOAT_DATA.plank_prefab`。[宿主](../../../raw/current/scripts/prefabs/boat.lua#L956-L984) | `boat_ancient_plank_build`。[注册](../../../raw/current/scripts/prefabs/walkingplank.lua#L56) |
| `walkingplank_grass` 跳板 | `boat_grass` 的 `grass_fn`，设 `GRASS_BOAT_DATA.plank_prefab`。[宿主](../../../raw/current/scripts/prefabs/boat.lua#L806-L836) | `boat_plank_grass_build`。[注册](../../../raw/current/scripts/prefabs/walkingplank.lua#L54) |
| `walkingplank_yotd` 龙鳞跳板 | `dragonboat_body` 与 `dragonboat_shadowboat` 均设 `plank_prefab`，再进入 `dragonboat_server`。[本体](../../../raw/current/scripts/prefabs/yotd_boats.lua#L536-L556) · [竞速影船](../../../raw/current/scripts/prefabs/yotd_boats.lua#L585-L609) | `boat_plank_yotd_build`。[注册](../../../raw/current/scripts/prefabs/walkingplank.lua#L55) |

四个注册都由 `MakeWalkingPlank(name, build)` 包装 `Prefab(name, fn, assets, prefabs)`。工厂在 `SetPristine` 前创建 Transform、AnimState、SoundEmitter 与 Network，打上 `walkingplank` 和 `ignorewalkableplatforms`，并绑定初始态为 `retracted` 的 `SGwalkingplank`。主模拟继续设 `persists = false` 并挂玩法组件。实体设置默认名时按大写注册名查 `STRINGS.NAMES`，木船与草筏的跳板简中同名。[工厂](../../../raw/current/scripts/prefabs/walkingplank.lua#L6-L56) · [初始状态](../../../raw/current/scripts/stategraphs/SGwalkingplank.lua#L110) · [默认取名](../../../raw/current/scripts/entityscript.lua#L843) · [四个简中键](../../../raw/current/scripts/languages/chinese_s.po#L354400-L354417)

### 宿主挂接、下水与存档

- **挂接与清理**。两套船厂在主模拟读取 `plank_prefab`，生成后先 `hull:AttachEntityToBoat(plank, x, z, true)`，再 `hull:SetPlank(plank)` 登记引用。前者给板设置船体父级和本地坐标，并让板监听船的 `onremove`，船移除时清理仍有效的板。木质、古董及草筏系用 `(0, 0, radius − 0.05)`，龙蝇本体与影船用 `0.75π` 方向、距圆心 `radius + 0.05`，再设旋转 `−45°`。[普通船挂接](../../../raw/current/scripts/prefabs/boat.lua#L518-L545) · [龙蝇船偏移](../../../raw/current/scripts/prefabs/yotd_boats.lua#L296) · [龙蝇船挂接](../../../raw/current/scripts/prefabs/yotd_boats.lua#L403-L420) · [hull 的父级与清理](../../../raw/current/scripts/components/hull.lua#L6-L31)
- **套装下水表现**。两类套装部署回调先落位船体，再调 `hull:OnDeployed()`。有板时隐藏 1.25 秒，随后显示并播 `plank_place`。伸出动作另由板的 `start_extending` 事件进入 `extending`，动画结束才进入 `extended`。[普通套装](../../../raw/current/scripts/prefabs/boat.lua#L722-L746) · [龙蝇套装](../../../raw/current/scripts/prefabs/yotd_boats.lua#L638-L662) · [下水表现](../../../raw/current/scripts/components/hull.lua#L54-L73) · [伸出需求的入口](../../../raw/current/scripts/stategraphs/SGwalkingplank.lua#L8-L20) · [伸出完成](../../../raw/current/scripts/stategraphs/SGwalkingplank.lua#L76-L93)
- **套装皮肤与恢复（Steam build 26797476）**。木船和草筏在套装下水时按板的实际 prefab 拼接船肤后缀，再用船的 `skin_id` 调用 `ReskinEntity`。古董跳板不进该分支。龙蝇船的独立部署回调也有同系名拼接，前提是船已带皮肤并生成了 `walkingplank_yotd`。板不独立存档，随宿主重建并从收起态开始。船的 `hull` 保存板的皮肤名和 ID，读档后有皮肤名且板已存在时重贴。[普通分支](../../../raw/current/scripts/prefabs/boat.lua#L722-L734) · [龙蝇分支](../../../raw/current/scripts/prefabs/yotd_boats.lua#L638-L647) · [板的持久化设置](../../../raw/current/scripts/prefabs/walkingplank.lua#L23-L37) · [皮肤存读](../../../raw/current/scripts/components/hull.lua#L76-L87)

同版 `CreatePrefabSkin` 的六项均为 `type = "item"`，对应的简中 `SKIN_NAMES` 均为 `n/a`。木质板 `walkingplank` 挂 `walkingplank_nautical`、`walkingplank_pirate_skin`、`walkingplank_shadow`、`walkingplank_tesla`、`walkingplank_wagstaff`。草筏板 `walkingplank_grass` 挂 `walkingplank_grass_pirate`。各键链接同系船皮肤并共用对应船肤 build，木质板和草筏板分别以 `boat_plank_build`、`boat_plank_grass_build` 为换肤回退。船体套装键及同名海盗船见 [[reference/prefabs/boat#船体套装与跳板皮肤|船体皮肤]]。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L13914-L13981) · [宿主表](../../../raw/current/scripts/prefabskins.lua#L2110-L2121) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L411765-L411792) · [账户链接](../../../raw/current/scripts/skins_defs_data.lua#L5056-L5061) · [木板肤](../../../raw/current/scripts/prefabskin.lua#L2658-L2666) · [草筏板肤](../../../raw/current/scripts/prefabskin.lua#L686-L694)

## 动作候选与执行顺序

场景动作收集器 `SCENE.walkingplank` 针对鼠标目标板读取标签。正常占用和弃船归主模拟提交，客户端玩家图提供走上及弃船前摇的预测动作。简中动作名是「伸出」「收回」「走上」「弃船」。[候选分支](../../../raw/current/scripts/componentactions.lua#L946-L965) · [客户端状态](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L3782-L3838) · [伸出](../../../raw/current/scripts/languages/chinese_s.po#L930-L932) · [收回](../../../raw/current/scripts/languages/chinese_s.po#L1715-L1717) · [走上](../../../raw/current/scripts/languages/chinese_s.po#L1340-L1342) · [弃船](../../../raw/current/scripts/languages/chinese_s.po#L20-L22)

| 动作 | 候选条件 | 主模拟执行 |
|---|---|---|
| `EXTEND_PLANK`／`RETRACT_PLANK` | 右键且玩家没有 `on_walkable_plank`。目标有 `interactable` 时，按有无 `plank_extended` 选择收回或伸出。 | 玩家 `doshortaction` 第 6 帧提交，动作调用组件推立即事件并返回 `true`。默认板从 `retracted` 接收伸出、从 `extended` 接收收回，过渡时移除 `interactable`，等动画结束再恢复。[玩家动作表](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1494-L1497) · [提交帧](../../../raw/current/scripts/stategraphs/SGwilson.lua#L8049-L8060) · [动作回调](../../../raw/current/scripts/actions.lua#L4914-L4921) · [收回](../../../raw/current/scripts/stategraphs/SGwalkingplank.lua#L8-L59) · [伸出](../../../raw/current/scripts/stategraphs/SGwalkingplank.lua#L76-L93) |
| `MOUNT_PLANK` | 左键且目标同时具有 `interactable` 和 `plank_extended`。 | 玩家进 `mount_plank` 时先加 `on_walkable_plank` 再提交。板已有 `doer` 则拒绝，否则登记玩家、把玩家传送到板坐标、进 `mounted` 去掉 `interactable`，随后登记玩家侧的 `current_plank`。玩家状态最多计时 `180 * FRAMES` 后转回 idle，离态去掉玩家标签并通常 `Dismount()`，挂着 `ABANDON_SHIP` 缓冲动作时保留配对给后续流程。[玩家状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L12969-L12993) · [动作回调](../../../raw/current/scripts/actions.lua#L4901-L4903) · [板占用](../../../raw/current/scripts/components/walkingplank.lua#L21-L36) · [占用态](../../../raw/current/scripts/stategraphs/SGwalkingplank.lua#L62-L73) |
| `ABANDON_SHIP` | 右键且玩家具有 `on_walkable_plank` 即加入目标板的候选，无需目标处于可交互态。 | 玩家 `abandon_ship_pre` 动画结束且缓冲动作仍在时提交。目标板只有登记的 `doer` 能成功改变其状态。同一玩家的 `Dismount()` 先使板回 `extended`，随后 `start_abandoning` 进入 `abandon_ship` 并去掉 `interactable`，两秒后回 `extended`。[玩家前摇](../../../raw/current/scripts/stategraphs/SGwilson.lua#L13625-L13646) · [动作回调](../../../raw/current/scripts/actions.lua#L4910-L4912) · [板的占用校验](../../../raw/current/scripts/components/walkingplank.lua#L34-L47) · [玩家配对清理](../../../raw/current/scripts/components/walkingplankuser.lua#L21-L29) · [板的状态流转](../../../raw/current/scripts/stategraphs/SGwalkingplank.lua#L45-L73) · [限时锁定](../../../raw/current/scripts/stategraphs/SGwalkingplank.lua#L96-L106) |

玩家前摇提交动作后直接进入玩家侧 `abandon_ship`，这一跳转不检查动作返回值。起跳时找到可用漂浮道具才会设置 `statemem.float`，第 19 帧仅在该标记存在时重查。两次都找到才进入 `float_pre_splash`。初查失败会在起跳时调用 `OnFallInOcean()` 并跳过重查，初查成功但重查失败则在第 19 帧调用。第 19 帧未转入漂浮时，脚下可通行或无 `drownable` 组件便回到 `idle`，其余情况调用 `DropInventory()`。动画结束时若仍在弃船态且有 `drownable`，则触发冲上岸。[[reference/prefabs/flotationcushion#关联机制导航|个人漂浮装置]]有漂浮品接入条件。[前摇提交](../../../raw/current/scripts/stategraphs/SGwilson.lua#L13629-L13643) · [查找漂浮品](../../../raw/current/scripts/stategraphs/SGwilson.lua#L749-L757) · [落水与漂浮](../../../raw/current/scripts/stategraphs/SGwilson.lua#L13653-L13723)

## 关联机制导航

| 类型／对象 | 用途、端与生效条件 | Wiki 或源码入口 |
|---|---|---|
| 组件 `walkingplank`／`walkingplankuser` | 板的主模拟组件保存占用并推立即事件，玩家主模拟装配的组件保存当前板；板移除时玩家引用清空。 | [[reference/components/walkingplank#关键接口]] · [[reference/components/walkingplankuser#关键接口]] · [板组件挂载](../../../raw/current/scripts/prefabs/walkingplank.lua#L37-L44) · [立即派发](../../../raw/current/scripts/entityscript.lua#L1330-L1348) · [玩家挂载](../../../raw/current/scripts/prefabs/player_common.lua#L2841-L2844) · [移除监听](../../../raw/current/scripts/components/walkingplankuser.lua#L8-L18) |
| 组件 `inspectable`／`hauntable` | 四变体均在主模拟装配检查和作祟组件，配置 `HAUNT_TINY`，工厂未传专属作祟函数。 | [[reference/components/inspectable#关键接口]] · [[reference/components/hauntable#动作资格与实际执行]] · [挂载](../../../raw/current/scripts/prefabs/walkingplank.lua#L40-L44) · [作祟值写入](../../../raw/current/scripts/components/hauntable.lua#L46-L48) |
| 组件 `lootdropper`／依赖 `collapse_small` | 工厂挂 `lootdropper` 并声明 `collapse_small`。已核验的船移除路径直接移除板；这条清理链不调用掉落组件或生成特效。 | [[reference/components/lootdropper#关键接口]] · [依赖](../../../raw/current/scripts/prefabs/walkingplank.lua#L1-L4) · [组件挂载](../../../raw/current/scripts/prefabs/walkingplank.lua#L37-L44) · [掉落组件初始化](../../../raw/current/scripts/components/lootdropper.lua#L1-L19) · [船移除清理](../../../raw/current/scripts/components/hull.lua#L6-L24) |
| 船体 `hull`／平台扫描 | `hull` 持有父挂板；`ignorewalkableplatforms` 将板排除在自动平台收编和平台移除时的清理扫描之外。 | [[reference/components/hull#关键接口]] · [[reference/prefabs/boat#承载与上船接入]] · [[reference/prefabs/yotd-boats#与船体本体的机制差异|龙蝇船]] · [板标签](../../../raw/current/scripts/prefabs/walkingplank.lua#L20-L21) · [清理排除](../../../raw/current/scripts/components/walkableplatform.lua#L77-L84) · [收编排除](../../../raw/current/scripts/components/walkableplatform.lua#L154-L161) |
| 同步／状态图 | 板用通用 `actionreplica.actioncomponents` 同步动作组件 ID，收集器据 ID 找候选。板图 `SGwalkingplank` 在两端工厂绑定，玩家玩法走 `SGwilson`，远程玩家动作用 `SGwilson_client` 预测。专门的走板状态图知识页待建。 | [联网与监听](../../../raw/current/scripts/entityscript.lua#L174-L198) · [客户端读取](../../../raw/current/scripts/entityscript.lua#L92-L94) · [动作注册](../../../raw/current/scripts/entityscript.lua#L661-L665) · [同步 ID](../../../raw/current/scripts/componentactions.lua#L3192-L3198) · [读 ID 收集](../../../raw/current/scripts/componentactions.lua#L3245-L3256) · [板图绑定](../../../raw/current/scripts/prefabs/walkingplank.lua#L18-L34) · [主模拟动作入口](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1494-L1498) · [客户端动作入口](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L756-L760) |
| 资源 | 共用 `plank` bank 与 `anim/boat_plank.zip`；各 build zip 按注册表选取。伸出和收回音效由板状态图的零帧事件播放。 | [资源与构造](../../../raw/current/scripts/prefabs/walkingplank.lua#L6-L30) · [收回声](../../../raw/current/scripts/stategraphs/SGwalkingplank.lua#L25-L36) · [伸出声](../../../raw/current/scripts/stategraphs/SGwalkingplank.lua#L76-L87) |

## 常见陷阱与限制

- **候选、动作通过和状态切换是三个检查点**。占用中的板移除了 `interactable`，但已走上板的玩家右键时仍会加入弃船候选，目标板随后会检查是不是它的占用者。直接调用伸缩动作时，即使当前板态不接对应事件，动作也会返回 `true`。直接调用 `MountPlank` 会跳过候选里的伸出标签门禁，组件仍可传送玩家并建立配对，使用原版链时应保留候选与状态约束。[候选](../../../raw/current/scripts/componentactions.lua#L946-L965) · [动作返回](../../../raw/current/scripts/actions.lua#L4901-L4921) · [组件门禁](../../../raw/current/scripts/components/walkingplank.lua#L13-L47) · [状态接收条件](../../../raw/current/scripts/stategraphs/SGwalkingplank.lua#L8-L73)
- **离板清理走 `Dismount()`**。原版的 `DISMOUNT_PLANK` 虽有动作定义和玩家图入口，实际回调却调用板组件中不存在的 `DismountPlank`，走板收集器也未将它列为候选。原版配对清理由玩家离态或成功弃船调用 `walkingplankuser:Dismount()`。[动作定义与执行](../../../raw/current/scripts/actions.lua#L4905-L4911) · [玩家图入口](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1494-L1498) · [板组件实现](../../../raw/current/scripts/components/walkingplank.lua#L21-L50) · [玩家退出](../../../raw/current/scripts/stategraphs/SGwilson.lua#L12983-L12992)

## 验证记录

- 整页基线 Steam build 26474873。“套装皮肤与恢复”按 Steam build 26797476 定向核对六个皮肤键、译名占位、共享 build、部署和读档同步。

- 源码审阅：2026-11-26，Steam buildid 26474873。核对四个注册及名称、五个宿主的生成与摆位、套装下水、皮肤恢复、候选与提交、占用和弃船时序。
- 未覆盖：动画资源实显、多人延迟或中断时的预测表现、竞速流程生成影船的条件，以及模组加装掉落或作祟回调后的行为。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/boats-sailing-index|船体、航海设施与信号（暂行索引）]]。
