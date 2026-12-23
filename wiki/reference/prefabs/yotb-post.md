---
title: "皮弗娄牛舞台（yotb_post）"
created: "2026-11-19"
updated: "2026-12-20"
type: prefab
summary: "牛年时装赛的拴牛评选桩：部署包必须放在裁判席 12 距离内且 5 距离内没有第二根，4 锤拆除按配方半价取整返还 1 木板＋1 金块（拆解魔杖全额）；本体没有 burnable、点不着；桩侧 hitcher 拴牛、markable 用铃铛资格投票并挂玩家色丝带，比赛全程由裁判席的 yotb_stager 锁桩、启停标记并投聚光灯。"
aliases: ["yotb_post", "yotb_post_item", "yotb_post_rug", "yotb_post_ribbon", "yotb_post_spotlight", "yotb_post_item_placer", "皮弗娄牛舞台", "Beefalo Stage", "拴牛柱", "评选柱", "牛年拴牛桩", "聚光灯"]
tags: [prefab, building, item]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/yotb_post.lua", "prefabs/yotb_placer_common.lua", "prefabs/yotb_stage.lua", "components/yotb_stager.lua", "components/markable.lua", "components/deployable.lua", "components/deployhelper.lua", "components/inventoryitem_replica.lua", "components/lootdropper.lua", "prefabutil.lua", "recipes.lua", "tuning.lua", "componentactions.lua", "actions.lua", "brains/pigbrain.lua", "brains/cozy_bunnymanbrain.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 皮弗娄牛舞台（yotb_post）

## 快速判断

- 职责与适用：牛年（Year of the Beefalo）时装赛的拴牛评选桩，一个文件返回 6 个注册（结构、地毯、套装、丝带、聚光灯、放置预览）。结构是**拴牛设施＋投票目标**：`hitcher` 接受 HITCHUP 拴上参赛牛，`markable` 按"铃铛牵着拴在裁判席桩上的牛"的资格接受 MARK 投票并挂玩家颜色丝带；正式比赛由裁判席的 `yotb_stager` 组件驱动（比赛语义见 [[reference/components/yotb_stager]]）。注意官方简中名"皮弗娄牛舞台"指的是本柱，裁判席（yotb_stage）的官方名反而是"裁判席"，两者不要按名字混淆。[返回块](../../../raw/current/scripts/prefabs/yotb_post.lua#L493-L498)
- 优先使用：想复刻"拴桩＋投票"结构抄 `fn` 的 hitcher／markable 装配；查部署摆放规则看[部署门禁与放置表现](#部署门禁与放置表现)；查丝带与聚光灯怎么被比赛驱动看[拴牛与评选接线](#拴牛与评选接线)；查拆除返还看[常见陷阱与限制](#常见陷阱与限制)。
- 重要副作用：4 锤拆除先 `DropLoot`（按 `DeconstructRecipe` 半价取整＝1 木板＋1 金块）再播 `collapse_big`（metal）自删；比赛期间 stager 会把桩 `SetWorkable(false)` 并 `hitcher:Lock(true)`；标记丝带 `yotb_post_ribbon` 与聚光灯 `yotb_post_spotlight` 都 `persists=false`，不存档。[拆除](../../../raw/current/scripts/prefabs/yotb_post.lua#L44-L50)、[锁定](../../../raw/current/scripts/components/yotb_stager.lua#L617-L620)
- 修改边界：本体**没有挂 burnable**——全文件无 `Make*Burnable` 调用，点不着、`onsave`／`onload` 里的 `data.burnt` 分支是不可达的死代码；活动期判断不在本文件（桩的生成与拆除都不看事件状态），只有"开赛行动"在动作层要求 `IsSpecialEventActive(YOTB)`（见 [[reference/prefabs/yotb-stage#常见陷阱与限制|裁判席页]]）。[死分支](../../../raw/current/scripts/prefabs/yotb_post.lua#L69-L79)、[开赛门禁](../../../raw/current/scripts/componentactions.lua#L1024-L1027)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `yotb_post`（结构，building） | `fn`：Transform／AnimState／SoundEmitter／MiniMapEntity／Network → 障碍物理半径 0.4 → 打 `structure`＋`yotb_post` 标签 → bank/build 同名 → SetPristine → 主模拟：inspectable／lootdropper／workable(HAMMER 4)／hitcher／talker（源码标注 TEMP 的占位）／markable（初始 `SetMarkable(false)`）／MakeHauntableWork → 监听 `onburnt`／`onremove`／`onbuilt` → 0 拍后铺地毯 | [fn 主体](../../../raw/current/scripts/prefabs/yotb_post.lua#L164-L260)、[物理与标签](../../../raw/current/scripts/prefabs/yotb_post.lua#L173-L183) |
| `yotb_post_rug`（地毯） | 无交互实体：OnGround／LAYER_BACKGROUND／SortOrder 3、`DECOR`＋`NOCLICK` 标签、`persists=false`；由结构 0 拍后生成并跟随结构位置，结构 `onremove` 时一并删除 | 地毯不存档、每次读档随结构重铺（`fn` 里的 `DoTaskInTime(0)` 读档也会执行）。[生成](../../../raw/current/scripts/prefabs/yotb_post.lua#L250-L256)、[rugfn](../../../raw/current/scripts/prefabs/yotb_post.lua#L273-L301) |
| `yotb_post_item`（套装，item） | `MakeDeployableKitItem` 传：floatable `{size="med", scale=0.77}`、`{fuelvalue=TUNING.MED_LARGE_FUEL}`、`deployable_data`（CUSTOM 模式＋自定义 `can_deploy`）；**第 11 参 `stack_size` 未传 → 不堆叠**。工厂通则（堆叠语义、两条返还链、包侧燃烧 10 秒）见 [[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]，本页只记差异 | 基础燃料值 `MED_LARGE_FUEL`＝90（投入增量随受体倍率和剩余容量结算）；包本体被点燃走工厂的 `MakeSmallBurnable` 默认 10 秒、`DefaultBurntFn`（地面掉 1 个 ash、海面不掉）。[注册](../../../raw/current/scripts/prefabs/yotb_post.lua#L495)、[燃料常量](../../../raw/current/scripts/tuning.lua#L1686)、[工厂通则](../../../raw/current/scripts/prefabutil.lua#L76-L176) |
| `yotb_post_ribbon`（丝带 FX） | 无交互、`persists=false`；由 markable 的 `markfn` 生成，跟随结构 `ribbon<id>` 符号（id 取 markable 编号池 1–8，池空的异常分支见下方丝带生命周期），颜色取投票玩家的客户端配色 | [ribbonfn](../../../raw/current/scripts/prefabs/yotb_post.lua#L448-L470)、[跟随符号](../../../raw/current/scripts/prefabs/yotb_post.lua#L97)、[颜色](../../../raw/current/scripts/prefabs/yotb_post.lua#L104-L119)、[编号池](../../../raw/current/scripts/components/markable.lua#L12)、[取号](../../../raw/current/scripts/components/markable.lua#L20-L27) |
| `yotb_post_spotlight`（聚光灯 FX） | Light 强度 0.8、半径 1、黄绿色；`net_float` 强度＋`net_smallbyte` 速率做客户端插值；生成即 `fadein`，对外暴露 `inst.fadeout`；主模拟端听 `animover` 只在当前动画是 `"off"` 时自删，`persists=false` | 本文件是它的家，但**消费者在别处**：裁判席 stager 与兔年胡萝卜赛都用它（见[拴牛与评选接线](#拴牛与评选接线)）。[lightfn](../../../raw/current/scripts/prefabs/yotb_post.lua#L400-L444) |
| `yotb_post_item_placer`（放置预览） | `MakePlacer(..., "post_rug", "yotb_post_rug", "idle", onground=true, …, placer_postinit_fn, nil, invalid_placement_fn)`：预览显示**地毯**造型，`AddPlacerRing` 再叠一圈 `firefighter_placement` 环（scale 2）并设 `deployhelper_key = "yotb_post"`；点击无效位置时播报 `ANNOUNCE_CANTBUILDHERE_YOTB_POST` | [PLACERRING_DATA](../../../raw/current/scripts/prefabs/yotb_post.lua#L35-L41)、[placer 注册](../../../raw/current/scripts/prefabs/yotb_post.lua#L498)、[播报](../../../raw/current/scripts/prefabs/yotb_post.lua#L262-L270) |

名称经简中 `.po` 精确键核验：`YOTB_POST`＝皮弗娄牛舞台、`YOTB_POST_ITEM`＝皮弗娄牛舞台（物品与结构同名，没有"套装"后缀）。[名称键](../../../raw/current/scripts/languages/chinese_s.po#L355685-L355692)

## 部署门禁与放置表现

套装用 `DEPLOYMODE.CUSTOM`＋自定义 `can_deploy`（[deployable_data](../../../raw/current/scripts/prefabs/yotb_post.lua#L487-L491)），工厂把该函数先存到 `inst._custom_candeploy_fn`（pristine 前），因此**主模拟与客户端都执行同一份判定**——客户端的绿／红放置光标也按它算（[工厂](../../../raw/current/scripts/prefabutil.lua#L103-L105)、[主模拟消费](../../../raw/current/scripts/components/deployable.lua#L123-L127)、[客户端消费](../../../raw/current/scripts/components/inventoryitem_replica.lua#L348-L349)）。判定条件（[can_deploy](../../../raw/current/scripts/prefabs/yotb_post.lua#L477-L485)）：

1. `TheWorld.Map:CanDeployAtPoint` 通过；
2. 以落点为圆心 `TUNING.YOTB_STAGERANGE`＝**12** 距离内存在带 `yotb_stage` 标签的裁判席；
3. 同点 `TUNING.YOTB_POSTDISTANCE`＝**5** 距离内**没有**第二根带 `yotb_post` 标签的桩。

[常量](../../../raw/current/scripts/tuning.lua#L6020-L6021)。放置预览的 `deployhelper_key = "yotb_post"` 与裁判席的 `deployhelper` 键过滤器配对：拿着本套装在裁判席附近悬停时，裁判席会高亮并显示辅助环（[裁判席侧过滤器](../../../raw/current/scripts/prefabs/yotb_stage.lua#L95)、[AddDeployHelper](../../../raw/current/scripts/prefabs/yotb_placer_common.lua#L85-L94)、[键配对触发](../../../raw/current/scripts/components/deployhelper.lua#L3-L12)）。

## 拴牛与评选接线

| 环节 | 行为与条件 | 证据 |
|---|---|---|
| 拴牛 | 结构带 `hitcher` 组件（构造即有 `hitcher` 标签）：`hitchedfn` 是空函数、`unhitchfn` 给被解拴的牛推 `unhitch` 事件；HITCHUP 候选要求目标带 `hitcher` 标签且无 `fire`／`burnt`／`hitcher_locked` | [回调](../../../raw/current/scripts/prefabs/yotb_post.lua#L201-L203)、[动作候选](../../../raw/current/scripts/componentactions.lua#L440-L447)；组件语义见 [[reference/components/hitcher]] |
| 投票资格 | `markable.canmarkfn`：投票者背包里要有**牵着牛的铃铛**（`IsLinkedBell`＝带 `bell` 标签且 `HasBeefalo()`），且这头牛拴在 `inst.stage` 的 `yotb_stager.posts` 某根桩上；带 `NPC_contestant` 标签的训练师直接放行；不合格返回 `"not_participant"`，MARK 动作据此给玩家报 `NOT_PARTICIPANT` | [canmarkfn](../../../raw/current/scripts/prefabs/yotb_post.lua#L213-L239)、[IsLinkedBell](../../../raw/current/scripts/prefabs/yotb_post.lua#L160-L162)、[动作结算](../../../raw/current/scripts/actions.lua#L2774-L2793)；组件语义见 [[reference/components/markable]]、铃铛见 [[reference/prefabs/beef-bell]] |
| 标记窗口 | 桩初始 `SetMarkable(false)`；玩家投票实际点的是牛（`markable_proxy` 把 MARK 转交桩）；NPC 训练师由 stager 设置 `yotb_post_to_mark` 后由猪人／鱼人脑直接对桩做 MARK | [代理窗口](../../../raw/current/scripts/components/yotb_stager.lua#L792-L798)、[20 秒收窗](../../../raw/current/scripts/components/yotb_stager.lua#L824-L834)、[训练师指派](../../../raw/current/scripts/components/yotb_stager.lua#L806-L809)、[猪人脑](../../../raw/current/scripts/brains/pigbrain.lua#L248-L249) |
| 丝带生命周期 | `markfn` 先查 `yotb_stager:CheckForMarks`——同一投票者已投过别的桩时改为取消那根的标记（跨柱唯一选择）；再生成丝带跟随 `ribbon<id>` 符号并染玩家色；`unmarkfn`／`unmarkallfn` 删除丝带。编号用尽时，新的合格投票仍进入 `markfn` 并携带 nil。宿主可能先撤掉另一桩的旧标记，随后在 `"ribbon"..id` 拼接处报错，本桩的新标记尚未写入。 | [mark](../../../raw/current/scripts/prefabs/yotb_post.lua#L81-L122)、[unmarkall](../../../raw/current/scripts/prefabs/yotb_post.lua#L135-L143)、[取号与登记](../../../raw/current/scripts/components/markable.lua#L20-L66)、[CheckForMarks](../../../raw/current/scripts/components/yotb_stager.lua#L684-L693) |
| 比赛接管 | `Start_phase2` 在 12 距离重找桩并 `SetWorkable(false)`；phase3 给每根桩 `hitcher:Lock(true)` 并写 `post.stage = self.inst`；开赛检查要求范围内桩数 **＞3**（≤3 报 `notenoughposts`）且至少一头拴牛 | [重找与锁工作](../../../raw/current/scripts/components/yotb_stager.lua#L544-L547)、[锁桩](../../../raw/current/scripts/components/yotb_stager.lua#L617-L620)、[数量检查](../../../raw/current/scripts/components/yotb_stager.lua#L456-L459) |
| 聚光灯 | stager `highlitepost` 在桩位置生成 `yotb_post_spotlight`、`unhighlitepost` 调 `fadeout` 兑现收灯；兔年胡萝卜赛（cozy_bunnyman 脑）也给获胜玩家挂同一聚光灯（缩放 0.75、5 秒后 fadeout）——复用 FX，不是本柱专属 | [highlite](../../../raw/current/scripts/components/yotb_stager.lua#L679-L682)、[兔年复用](../../../raw/current/scripts/brains/cozy_bunnymanbrain.lua#L511-L518) |

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 组件：`workable` | HAMMER、4 下、`onhit` 播 hit 动画、`onhammered` 拆除 | 主模拟；比赛期间被 stager `SetWorkable(false)` | [workable](../../../raw/current/scripts/prefabs/yotb_post.lua#L195-L199) |
| 组件：`lootdropper` | 无 `SetLoot`，靠 `droprecipeloot` 默认 true 取 `AllRecipes["yotb_post"]` 结算 | 主模拟 | [lootdropper](../../../raw/current/scripts/prefabs/yotb_post.lua#L193)、[配方](../../../raw/current/scripts/recipes.lua#L1634)、[结算规则](../../../raw/current/scripts/components/lootdropper.lua#L134-L161) |
| 组件：`hitcher`／`markable` | 见[拴牛与评选接线](#拴牛与评选接线) | 主模拟；`markable` 初始不可标 | [装配](../../../raw/current/scripts/prefabs/yotb_post.lua#L208-L212) |
| 组件：`talker` | 源码标注 TEMP 的占位，无本地化台词内容 | 主模拟装配、客户端表现 | [TEMP 注释](../../../raw/current/scripts/prefabs/yotb_post.lua#L205-L206) |
| Replica／同步 | 结构无 netvar；聚光灯用 `net_float`／`net_smallbyte` 做灯效插值，`deployhelper` 与放置光标走标签与 placer 常规同步 | 聚光灯仅表现 | [netvars](../../../raw/current/scripts/prefabs/yotb_post.lua#L424-L425) |
| 关联 Prefab：`yotb_stage` | 部署门禁与 `post.stage` 回引的宿主；其 `yotb_stager` 驱动整场比赛 | 裁判席须在 12 距离内 | [[reference/prefabs/yotb-stage]] |
| 关联 Prefab：`collapse_big` | 拆除表现，材质 metal | 主模拟 | [生成](../../../raw/current/scripts/prefabs/yotb_post.lua#L46-L48) |
| 资源：`anim/yotb_post*.zip` 等 | 结构／地毯／丝带／聚光灯／套装各一个 build；placer 复用地毯 build | 原版自带 | [assets](../../../raw/current/scripts/prefabs/yotb_post.lua#L3-L33) |

## 常见陷阱与限制

- **误区：`yotb_post` 是"舞台"**——官方名"皮弗娄牛舞台"指的是拴牛评选桩；真正的演出舞台是裁判席 `yotb_stage`（官方名"裁判席"）。检索别名时两条名都可能被混用，按注册名区分。
- **边界：锤击返还不是套装**——桩的 `DeconstructRecipe` 配料是 2 木板＋1 金块（[recipes.lua](../../../raw/current/scripts/recipes.lua#L1634)），锤击按 `HAMMER_LOOT_PERCENT` 0.5 逐项 `ceil` 返 1 木板＋1 金块（[结算](../../../raw/current/scripts/components/lootdropper.lua#L134-L161)）；拆解魔杖不走 0.5 折扣、全额返还（工厂通则见 [[reference/prefabs/carnival-decor#部署包共同口径|部署包共同口径]]）。配方数量改大后锤击只按半价向上取整。
- **边界：桩点不着**——全文件没有 `Make*Burnable`，`ListenForEvent("onburnt")` 与 `OnSave`／`OnLoad` 的 `data.burnt` 分支没有触发来源，是死代码；别把它当成"烧毁后留焦壳"的证据。[死分支](../../../raw/current/scripts/prefabs/yotb_post.lua#L69-L79)
- **边界：套装不堆叠、也不是无限放**——工厂第 11 参未传所以没有 `stackable`；部署被"12 距离内有裁判席＋5 距离内无同款"双重门禁，**桩以裁判席为部署前提（反向不成立）**：裁判席套装自己的部署只查 `CanDeployAtPoint`，没有桩相关检查（见 [[reference/prefabs/yotb-stage]]）。
- **边界：活动结束后桩照常工作**——桩的生成、拴牛、拆除都不读事件状态；只有开赛行动（YOTB_STARTCONTEST）在动作层要求 `IsSpecialEventActive(YOTB)`，不满足时连行动候选都不出现。[门禁](../../../raw/current/scripts/componentactions.lua#L1024-L1027)
- **边界：丝带与聚光灯不存档**——两者 `persists=false`，读档后依赖比赛流程重新生成；比赛中途存读档不会还原丝带（比赛进行态本身也不落档，见 [[reference/components/yotb_stager]]）。

## 验证记录

- 源码审阅：2026-11-19，Steam buildid 26474873。通读 `yotb_post.lua`（498 行）全文；部署链核对工厂 `prefabutil.lua` 传参位与 `_custom_candeploy_fn` 的主模拟／客户端双消费；拆除返还读 `lootdropper` 结算与 `DeconstructRecipe("yotb_post")`；评选接线核对 `yotb_stager` 的重找／锁桩／代理窗口／聚光灯与猪人脑 MARK；HITCHUP／MARK 候选门禁、开赛事件门禁、铃声资格函数、`.po` 两条精确键与播报键。未覆盖：动画外观、hitchable（牛侧）细节、比赛完整演出（归 [[reference/components/yotb_stager]]）。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/year-events-index|新年活动设施（暂行索引）]]、[[index/reference/prefabs/index|原版 Prefab 索引]]。
