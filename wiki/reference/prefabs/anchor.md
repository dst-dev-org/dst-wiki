---
title: "锚与巨爪船锚（anchor、yotd_anchor）"
created: "2026-11-18"
updated: "2026-12-20"
type: prefab
summary: "从锚套装部署到起放锚状态，定位船体阻力登记、协作起锚和在平台上锤拆时的中漏请求。含生锈船锚套装皮肤。"
aliases: ["anchor", "anchor_item", "anchor_item_placer", "yotd_anchor", "yotd_anchor_item", "yotd_anchor_item_placer", "锚", "锚套装", "船锚", "巨爪船锚", "巨爪船锚套装", "放锚", "起锚", "船体阻力", "anchor_nautical", "anchor_nautical_item"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/anchor.lua", "prefabs/yotd_boats.lua", "prefabutil.lua", "components/deployable.lua", "components/map.lua", "components/anchor.lua", "components/boatphysics.lua", "components/lootdropper.lua", "componentactions.lua", "actions.lua", "stategraphs/SGanchor.lua", "stategraphs/SGwilson.lua", "stategraphs/SGwilson_client.lua", "recipes.lua", "tuning.lua", "languages/chinese_s.po", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "components/playercontroller.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 锚与巨爪船锚（anchor、yotd_anchor）

## 快速判断

- 锚套装是库存物品，部署后换成可操作的世界设施。普通锚与巨爪船锚共用起放锚状态、阻力和锤拆回调，各有动画 build。[构造与注册](../../../raw/current/scripts/prefabs/anchor.lua#L85-L161)
- 要改变船锚制动，查设施的 `boatdrag` 配置和 `SGanchor` 的登记时机。正常放锚过程中，船上锚进入 `lowering_pst` 才登记阻力。起锚进入 `raising` 时撤销阻力。[SG 放锚](../../../raw/current/scripts/stategraphs/SGanchor.lua#L321-L337) · [SG 起锚](../../../raw/current/scripts/stategraphs/SGanchor.lua#L110-L119) · [阻力切换](../../../raw/current/scripts/components/anchor.lua#L145-L157)
- 锤拆先结算掉落，若仍有 `anchor` 组件便解除锚状态。若取得当前平台，再向它发出 `med_leak` 漏水请求。船体实际结果按 [[reference/prefabs/boat#漏水生成与修补接入|船体接收分支]] 区分。[锤拆回调](../../../raw/current/scripts/prefabs/anchor.lua#L23-L40)
- 放置合法性、动作候选和主模拟的船上制动各有条件。默认部署的地图检查可接受合规陆地。船上制动要求锚已绑定接有 `boatphysics` 的平台。[部署检查](../../../raw/current/scripts/components/map.lua#L316-L321) · [平台绑定](../../../raw/current/scripts/components/anchor.lua#L32-L44)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `anchor` 锚、`yotd_anchor` 巨爪船锚 | `fn`／`yotd_fn` → `common_fn(build)`。`SetPristine` 后主模拟挂组件、SG、回调 | `boat_anchor` bank，普通版 `boat_anchor` build，巨爪版 `yotd_anchor` build，共用 `boatdrag` 配置。[Prefab](../../../raw/current/scripts/prefabs/anchor.lua#L85-L156) |
| `anchor_item` 锚套装、`yotd_anchor_item` 巨爪船锚套装 | `MakeDeployableKitItem`，分别换成 `anchor` 和 `yotd_anchor` | 普通 build `seafarer_anchor`，巨爪 build `yotd_anchor`。均带 `boat_accessory`，未传漂浮或堆叠参数，工厂将库存物设为会沉且不挂 `stackable`。[注册](../../../raw/current/scripts/prefabs/anchor.lua#L152-L161) · [工厂](../../../raw/current/scripts/prefabutil.lua#L125-L145) |
| `anchor_item_placer`、`yotd_anchor_item_placer` | `MakePlacer` | `boat_anchor` bank 与各自世界态 build 的 `idle` 放置预览。[注册](../../../raw/current/scripts/prefabs/anchor.lua#L152-L161) |

简中名见 [普通版译名](../../../raw/current/scripts/languages/chinese_s.po#L341320-L341327) 与 [巨爪版译名](../../../raw/current/scripts/languages/chinese_s.po#L355815-L355822)。普通套装配方用木板 ×2、绳子 ×3、石砖 ×3，`TECH.SEAFARING_ONE`。巨爪套装为幸运金块 `lucky_goldnugget` ×1 的 `TECH.DRAGONOFFERING_THREE` 供奉配方（`nounlock`、`PERDOFFERING`）。[[reference/prefabs/yotd-boats#部署与随身件|豪华龙蝇船套装]] 的撒件函数也可直接生成 `yotd_anchor` 并推 `onbuilt`。[普通配方](../../../raw/current/scripts/recipes.lua#L616) · [供奉配方](../../../raw/current/scripts/recipes.lua#L1117) · [撒件调用](../../../raw/current/scripts/prefabs/yotd_boats.lua#L497-L506)

### 生锈船锚皮肤

Steam build 26797476 中，`anchor_nautical` 对应设施 `anchor`，`anchor_nautical_item` 对应套装 `anchor_item`。两者均为 `type = "item"`、简中名均为“生锈船锚”，沿用普通锚的起放锚逻辑。巨爪船锚有自己的 `yotd_anchor` 设施与套装。[注册](../../../raw/current/scripts/prefabs/skinprefabs.lua#L678-L697) · [宿主表](../../../raw/current/scripts/prefabskins.lua#L60-L67) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L394320-L394327) · [锚工厂](../../../raw/current/scripts/prefabs/anchor.lua#L144-L161)

套装换肤把 build `anchor_nautical` 写入 `linked_skinname` 并更新物品栏图像，部署预览从动画取该 build，实际落位仍由套装工厂指定 `anchor`，通用部署回调传递 `linked_skinname` 和 `skin_id`。锚本体的皮肤初始化在主模拟或 placer 执行。[皮肤回调](../../../raw/current/scripts/prefabskin.lua#L2696-L2714) · [套装预览](../../../raw/current/scripts/components/playercontroller.lua#L2897-L2918) · [部署](../../../raw/current/scripts/prefabutil.lua#L67-L74)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 套装组件：`inventoryitem`、`deployable`、`inspectable` | 默认 deploy callback 成功生成后设世界坐标、推 `onbuilt`、移除套装 | 主模拟，默认 `DEFAULT` 模式与间距。地图层检查可通行陆地或可走平台与部署净空。实际动作另查骑乘与持漂浮物，并传 `mouseover=nil` | [部署工厂](../../../raw/current/scripts/prefabutil.lua#L67-L79) · [组件](../../../raw/current/scripts/prefabutil.lua#L125-L148) · [动作门禁与默认模式](../../../raw/current/scripts/components/deployable.lua#L89-L117) · [悬停参数](../../../raw/current/scripts/actions.lua#L1608-L1614) · [地图门禁](../../../raw/current/scripts/components/map.lua#L316-L321) |
| 两形态：`burnable`、`propagator`；套装 `fuel` | 套装用小型可燃与蔓延 helper，燃料值 `TUNING.LARGE_FUEL`。设施用中型结构可燃与蔓延 helper | 主模拟。设施烧毁时关闭 `mooring` 并清 SG，已登记的阻力由船体 `onburnt` 监听移除 | [套装](../../../raw/current/scripts/prefabutil.lua#L120-L129) · [燃料](../../../raw/current/scripts/prefabutil.lua#L154-L157) · [锚回调](../../../raw/current/scripts/prefabs/anchor.lua#L46-L49) · [构造](../../../raw/current/scripts/prefabs/anchor.lua#L106-L115) · [船体监听](../../../raw/current/scripts/components/boatphysics.lua#L222-L241) |
| 设施组件：`anchor`、`boatdrag` | 状态切换在已绑定的平台 `boatphysics` 增删阻力。两版共用 `drag=2`、`max_velocity_mod=0.15`、`sailforcemodifier=0.8` | 主模拟。非 `POPULATING` 时零帧任务绑定，读档在 `LoadPostPass` 绑定；已登记阻力项的帆力系数相乘 | [[reference/components/anchor|anchor]] · [[reference/components/boatdrag|boatdrag]] · [[reference/components/boatphysics#每帧合成顺序|推进合成]] · [绑定](../../../raw/current/scripts/components/anchor.lua#L60-L79) · [参数](../../../raw/current/scripts/tuning.lua#L4253-L4259) · [帆力](../../../raw/current/scripts/components/boatphysics.lua#L408-L414) |
| 设施组件：`inspectable`、`hauntable`、`lootdropper`、`workable` | `HAMMER` 工作量 3，敲击推 `workinghit`，完工结算掉落、生成木质 `collapse_small`，有 `anchor` 组件便解除锚状态，有当前平台便推中漏请求。闹鬼值 `TUNING.HAUNT_TINY` | 主模拟。材料掉落按设施注册名查 `AllRecipes`，普通锚有拆解配方，巨爪供奉配方是套装键 | [挂载](../../../raw/current/scripts/prefabs/anchor.lua#L117-L134) · [锤拆](../../../raw/current/scripts/prefabs/anchor.lua#L23-L44) · [掉落查键](../../../raw/current/scripts/components/lootdropper.lua#L242-L254) · [普通锚拆解](../../../raw/current/scripts/recipes.lua#L1639) |
| SG／动作：`SGanchor`、`RAISE_ANCHOR`、`LOWER_ANCHOR` | 设施标签驱动候选。服务器玩家起锚用 `raiseanchor`，登记参与者，状态退出时注销；放锚走 `doshortaction` | 两版设施均加载 `SGanchor`。客户端玩家动作表分别映射到 `dolongaction`、`doshortaction` | [加载](../../../raw/current/scripts/prefabs/anchor.lua#L119-L122) · [候选](../../../raw/current/scripts/componentactions.lua#L158-L166) · [动作](../../../raw/current/scripts/actions.lua#L4893-L4899) · [服务器](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1479-L1482) · [客户端](../../../raw/current/scripts/stategraphs/SGwilson_client.lua#L740-L742) · [进入与退出](../../../raw/current/scripts/stategraphs/SGwilson.lua#L12997-L13054) |
| 表现与资源：`boat_anchor`、`yotd_anchor`、`seafarer_anchor` | `onbuilt` 播放落地动画、声音，`anchor_lowered` 播入水声，有绑定平台时附平台相机震动 | 视觉地面上零帧隐藏 `fx`。动画包按声明与 Lua 调用记录 | [资源](../../../raw/current/scripts/prefabs/anchor.lua#L1-L15) · [回调](../../../raw/current/scripts/prefabs/anchor.lua#L51-L70) |

### 船上起放锚与存档恢复

- 放锚调用 `StartLoweringAnchor`，拒绝烧毁与已放下的锚，未在过渡中才置 `anchor_transitioning` 并推 `lowering_anchor`。船上 `lowering` 期间保持锚抬起。无人起锚时组件每秒增加 3 个 `raiseunits`，达到当前深度阈值时 `AnchorLowered` 清过渡并推事件。SG 随后在 `lowering_pst` 调用 `SetIsAnchorLowered(true)` 登记阻力。陆地走 `lowering_land` → `lowered_land`。[动作入口](../../../raw/current/scripts/components/anchor.lua#L168-L179) · [进度](../../../raw/current/scripts/components/anchor.lua#L227-L265) · [海上 SG](../../../raw/current/scripts/stategraphs/SGanchor.lua#L251-L292) · [阻力](../../../raw/current/scripts/stategraphs/SGanchor.lua#L321-L337) · [陆地 SG](../../../raw/current/scripts/stategraphs/SGanchor.lua#L232-L246)
- 起锚动作调用 `AddAnchorRaiser`，每人的速率取 `expertsailor`（缺省每秒 1 单位）并按 `master_crewman` 调整，更新按合计速率减 `raiseunits`。进入 `raising` 就撤销阻力，进度到 0 才清理参与者并推 `anchor_raised`。最后一人中止且仍在过渡时会推回放锚事件。[起锚和中止](../../../raw/current/scripts/components/anchor.lua#L181-L225) · [进度](../../../raw/current/scripts/components/anchor.lua#L234-L258) · [撤销阻力](../../../raw/current/scripts/stategraphs/SGanchor.lua#L110-L119)
- 组件保存 `raiseunits`，读档后在 `LoadPostPass` 先绑定平台，再按进度恢复抬起、放下或继续下落。水深取设施所处地块的 `ocean_depth` 对照 `TUNING.ANCHOR_DEPTH_TIMES`。无有效船体或深度数据时函数以 `0.1` 回退。设施另存烧毁标记，正在燃烧也存为烧毁，烧毁时跳过组件的锚状态恢复。[存读档与深度](../../../raw/current/scripts/components/anchor.lua#L86-L137) · [深度表](../../../raw/current/scripts/tuning.lua#L4617-L4623) · [烧毁](../../../raw/current/scripts/prefabs/anchor.lua#L72-L83)

## 常见陷阱与限制

- `anchor_lowered` 事件回调用于入水表现。要仿造制动，沿 SG 对 `SetIsAnchorLowered` 的调用核对当前平台及阻力是否已登记。[表现](../../../raw/current/scripts/prefabs/anchor.lua#L57-L63) · [登记](../../../raw/current/scripts/components/anchor.lua#L145-L157) · [SG 完成状态](../../../raw/current/scripts/stategraphs/SGanchor.lua#L321-L337)
- `boat_accessory` 标签不放宽部署门禁。默认模式的地图层接受满足净空与间距要求的陆地或可走平台。骑乘时物品须有 `complexprojectile`，持漂浮物时物品须有 `boatbuilder` 标签，此族套装不满足这两项动作例外。[动作门禁](../../../raw/current/scripts/components/deployable.lua#L89-L117) · [地图门禁](../../../raw/current/scripts/components/map.lua#L316-L321) · [陆地和平台](../../../raw/current/scripts/components/map.lua#L44-L73)
- 锤拆用 `GetCurrentPlatform()` 取漏水事件目标，与 `anchor` 缓存的 `boat` 分开。陆上无平台时不发送。按 [[reference/prefabs/boat#漏水生成与修补接入|船体接收分支]] 判断实际漏点。[锤拆回调](../../../raw/current/scripts/prefabs/anchor.lua#L23-L40)

## 验证记录

- 整页基线 Steam build 26474873。“生锈船锚皮肤”按 Steam build 26797476 定向核对身份、译名、预览与部署传递。

- 源码审阅（2026-11-18，Steam build 26474873）：核对普通／巨爪三形态注册、配方和简中键，默认部署的动作和地图门禁、起放锚、阻力登记、存读档与锤拆的条件漏水请求。
- 待核验：动画包内符号和动画实测耗时、供奉摊位全链、各类地块深度分布和游戏内判定点。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/boats-sailing-index|船体、航海设施与信号（暂行索引）]]。
