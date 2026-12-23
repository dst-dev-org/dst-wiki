---
title: "木牌与指路木牌（homesign、arrowsign_post）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "木牌和指路木牌的建造与题字、检查显示、地图图标、指路牌转向和保存，以及烧焦后拆除的状态边界。"
aliases: ["homesign", "arrowsign_post", "arrowsign_panel", "homesign_placer", "arrowsign_post_placer", "arrowsign_panel_placer", "arrowsign_post_circus", "arrowsign_post_factory", "arrowsign_post_fantasy", "木牌", "指路木牌", "壮观的固定寻路器", "工厂标识", "魔幻路标", "文字招牌", "木牌题字", "木牌怎么写字", "指路木牌旋转", "指路木牌朝向存档"]
tags: [prefab, building, ui, network-sync]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/homesign.lua", "prefabs/arrowsign.lua", "prefabs/skinprefabs.lua", "prefabskins.lua", "prefabskin.lua", "prefabutil.lua", "recipes.lua", "components/writeable.lua", "components/writeable_replica.lua", "components/inspectable.lua", "prefabs/writeable_classified.lua", "entityreplica.lua", "networkclientrpc.lua", "writeables.lua", "widgets/writeablewidget.lua", "screens/playerhud.lua", "components/savedrotation.lua", "components/fencerotator.lua", "prefabs/fence_rotator.lua", "actions.lua", "componentactions.lua", "stategraphs/SGwilson.lua", "entityscript.lua", "standardcomponents.lua", "components/workable.lua", "components/lootdropper.lua", "constants.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 木牌与指路木牌（homesign、arrowsign_post）

## 快速判断

- 木牌（`homesign`）和指路木牌（`arrowsign_post`）是可题字、可检查的建筑，各耗一块木板，配方门槛为科学一级。两者都有 `sign.png` 小地图图标。[配方](../../../raw/current/scripts/recipes.lua#L667-L668) · [木牌图标](../../../raw/current/scripts/prefabs/homesign.lua#L52-L65) · [指路牌图标](../../../raw/current/scripts/prefabs/arrowsign.lua#L61-L74)
- 两建筑建成时经 `onbuilt` 为建造者开启题字会话。平时用 `WRITE` 给未题字的牌子写字，已题字后的内容通过检查读取。共用布局的服务端提交上限为 200 个 UTF-8 字符，文本和作者标识随组件保存。[宿主事件与作者数据](../../../raw/current/scripts/components/writeable.lua#L21-L45) · [保存](../../../raw/current/scripts/components/writeable.lua#L91-L109) · [动作](../../../raw/current/scripts/actions.lua#L4084-L4100) · [提交门禁](../../../raw/current/scripts/components/writeable.lua#L184-L205) · [上限](../../../raw/current/scripts/constants.lua#L2355)
- 指路木牌的箭头有八朝向，可用栅栏击剑右键旋转，每次 45 度。方向和题字分开保存。箭头的作用由朝向和显示组成，牌子自身的组件与动作链不提供路径规划或传送。[箭头牌构造](../../../raw/current/scripts/prefabs/arrowsign.lua#L76-L119) · [转动](../../../raw/current/scripts/components/fencerotator.lua#L5-L19) · [栅栏击剑译名](../../../raw/current/scripts/languages/chinese_s.po#L345480-L345482) · [角度](../../../raw/current/scripts/tuning.lua#L6864) · [角度保存](../../../raw/current/scripts/components/savedrotation.lua#L7-L25)
- 画物品图样用 [[reference/prefabs/signs|羽毛笔与小木牌]] 的 `drawable` 链。本页两种建筑的点燃、烧焦和拆除由宿主与燃烧、工作量组件共同处理。[木牌接线](../../../raw/current/scripts/prefabs/homesign.lua#L84-L101) · [箭头牌接线](../../../raw/current/scripts/prefabs/arrowsign.lua#L97-L119)

## 注册与构造

| 注册名 | 形态与主模拟初始化 | 差异与证据 |
|---|---|---|
| `homesign` | 建筑。端分界后加 `inspectable`、`writeable`、`lootdropper`、`workable` 和燃烧等 helper | `sign_home` 的立牌，默认 HAMMER 工作量 4。简中键 `STRINGS.NAMES.HOMESIGN` 为木牌。[构造](../../../raw/current/scripts/prefabs/homesign.lua#L49-L101) · [注册](../../../raw/current/scripts/prefabs/homesign.lua#L103-L107) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L346690-L346692) |
| `arrowsign_post` | 建筑。与木牌的写字、锤击和木质烧焦流程相同，另加 `savedrotation` 并接入宿主 `OnLoadPostPass` | `sign_arrow_post`、八朝向、`directionsign` 与 `rotatableobject`。简中键 `STRINGS.NAMES.ARROWSIGN_POST` 为指路木牌。[构造](../../../raw/current/scripts/prefabs/arrowsign.lua#L58-L121) · [注册](../../../raw/current/scripts/prefabs/arrowsign.lua#L165-L168) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L341610-L341612) |
| `arrowsign_panel` | 同厂另返的独立牌面，有自己的 `sign_arrow_panel`、`inspectable`、`writeable`、`lootdropper` 和 `savedrotation` | 同名指路木牌。构造无主杆的地图图标、旋转候选标签、锤击组件和燃烧器。主杆声明了牌面依赖，主杆构造未生成或挂接牌面。普通建造配方对应 `arrowsign_post`。[依赖](../../../raw/current/scripts/prefabs/arrowsign.lua#L11-L15) · [牌面构造](../../../raw/current/scripts/prefabs/arrowsign.lua#L124-L168) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L341605-L341607) · [配方](../../../raw/current/scripts/recipes.lua#L667-L668) |
| `homesign_placer`、`arrowsign_post_placer`、`arrowsign_panel_placer` | 本地不联网放置预览 | 两种箭头预览用八朝向和固定相机偏移 −90。预览不承载实际文字或存档。[预览构造](../../../raw/current/scripts/prefabutil.lua#L1-L29) · [木牌返回](../../../raw/current/scripts/prefabs/homesign.lua#L106-L107) · [箭头返回](../../../raw/current/scripts/prefabs/arrowsign.lua#L165-L168) |

指路木牌杆体有三个另厂皮肤。`arrowsign_post_circus` 为壮观的固定寻路器，`arrowsign_post_factory` 为工厂标识，`arrowsign_post_fantasy` 为魔幻路标。接线使用普通皮肤设置，底层默认 build 为 `sign_arrow_post`，题字与指向仍走杆体实现。[皮肤表](../../../raw/current/scripts/prefabskins.lua#L148-L153) · [皮肤工厂](../../../raw/current/scripts/prefabs/skinprefabs.lua#L1126-L1156) · [初始化](../../../raw/current/scripts/prefabskin.lua#L106-L121) · [杆体皮肤回调](../../../raw/current/scripts/prefabskin.lua#L1532-L1533) · [皮肤译名](../../../raw/current/scripts/languages/chinese_s.po#L394520-L394532)

## 关联机制导航

| 对象 | 两类牌子的接入 | 证据与相关入口 |
|---|---|---|
| `writeable`／`inspectable` | 三个主体注册都先挂 `inspectable` 再挂 `writeable`。后者默认给前者安装文本描述函数，接 `onbuilt` 和单 writer 会话 | [木牌](../../../raw/current/scripts/prefabs/homesign.lua#L81-L86) · [指路杆](../../../raw/current/scripts/prefabs/arrowsign.lua#L94-L99) · [牌面](../../../raw/current/scripts/prefabs/arrowsign.lua#L143-L151) · [写字组件](../../../raw/current/scripts/components/writeable.lua#L47-L88) · [[reference/components/writeable|通用会话入口，旧页版本 26335394]] |
| Replica／`writeable_classified` | `_writeable` 是预置的 Replica 相关标签，`writeable` 是动作候选标签。主模拟的 Replica 创建共同的 classified 对象并挂到主体，访问目标随 writer 变更。远端依 classified 到达开窗，提交走 RPC，组件在主模拟决定写入 | [实体 Replica 名单](../../../raw/current/scripts/entityreplica.lua#L25) · [Replica 构造与销毁](../../../raw/current/scripts/components/writeable_replica.lua#L3-L43) · [远端开窗](../../../raw/current/scripts/components/writeable_replica.lua#L49-L100) · [访问目标](../../../raw/current/scripts/components/writeable_replica.lua#L122-L128) · [代理挂接](../../../raw/current/scripts/prefabs/writeable_classified.lua#L5-L19) · [提交](../../../raw/current/scripts/networkclientrpc.lua#L1066-L1075) |
| 玩家动作／SG | `WRITE` 从场景候选出发，主模拟玩家走 `doshortaction` 第 6 帧执行。栅栏击剑触发的 `ROTATE_FENCE` 走 `doswipeaction` 第 7 帧执行，动作调用工具组件转动对象 | [候选](../../../raw/current/scripts/componentactions.lua#L974-L978) · [旋转候选](../../../raw/current/scripts/componentactions.lua#L2327-L2333) · [写字状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1456) · [写字执行帧](../../../raw/current/scripts/stategraphs/SGwilson.lua#L8031-L8060) · [挥击状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L1692) · [旋转执行帧](../../../raw/current/scripts/stategraphs/SGwilson.lua#L8742-L8766) |
| `savedrotation`／`fencerotator` | 旋转工具作用于带 `rotatableobject` 的指路木牌杆体。箭头厂的杆和牌面都挂角度组件，杆体另在宿主 postpass 延迟到下一次任务，按旧记录重设朝向以处理转过的船 | [规约](../../../raw/current/scripts/components/savedrotation.lua#L7-L25) · [主杆 postpass](../../../raw/current/scripts/prefabs/arrowsign.lua#L47-L52) · [工具挂载](../../../raw/current/scripts/prefabs/fence_rotator.lua#L78) · [旋转动作](../../../raw/current/scripts/actions.lua#L5884-L5898) · [[reference/components/fencerotator]] |
| `workable`／`lootdropper`／`burnable`／`propagator`／`hauntable` | 两建筑把工作完成接到拆除，安装小型结构燃烧器和传播器。作祟 helper 安装组件，但当前默认回调对这类宿主不触发工作 | [木牌接线](../../../raw/current/scripts/prefabs/homesign.lua#L84-L101) · [指路牌接线](../../../raw/current/scripts/prefabs/arrowsign.lua#L97-L119) · [燃烧器和传播器](../../../raw/current/scripts/standardcomponents.lua#L166-L214) · [作祟回调](../../../raw/current/scripts/standardcomponents.lua#L1104-L1108)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062) |
| 附属对象与资源 | 两建筑拆除时出木质 `collapse_small`。三种牌共用 `ui_board_5x3` 题字界面。两张建造蓝图各沿已有页 | [木牌拆除](../../../raw/current/scripts/prefabs/homesign.lua#L15-L24) · [指路牌拆除](../../../raw/current/scripts/prefabs/arrowsign.lua#L17-L26) · [题字布局](../../../raw/current/scripts/writeables.lua#L7-L22) · [[reference/prefabs/collapse_big|结构倒塌特效]] · [[reference/prefabs/blueprints|蓝图]] |

## 题字、检查与保存

1. 两建筑的 `onbuilt` 分别播造牌音，组件同事件直接用 `data.builder` 开会话。走普通写字动作时服务端先查目标组件与未写状态，有 writer 返回 `INUSE`，通过可见性才开窗。黑暗时该动作可返回成功但不开始题字。会话保持要求写入者未骑乘、距离严格小于默认的 3 世界单位且仍可看见牌子。组件也监听写入者的 `ms_closepopups` 和移除事件来结束会话。正常确认或取消先经 Replica 提交，服务端接受后才结束写入；单独调用 HUD 的 `CloseWriteableWidget` 只关闭画面和清掉 HUD 引用，组件的 writer 仍由会话逻辑释放。[建造音](../../../raw/current/scripts/prefabs/homesign.lua#L45-L47) · [建造入口](../../../raw/current/scripts/components/writeable.lua#L21-L23) · [会话](../../../raw/current/scripts/components/writeable.lua#L57-L88) · [写入者监听](../../../raw/current/scripts/components/writeable.lua#L162-L173) · [HUD 关闭](../../../raw/current/scripts/screens/playerhud.lua#L909-L914) · [画面关闭](../../../raw/current/scripts/widgets/writeablewidget.lua#L226-L252) · [距离计算](../../../raw/current/scripts/entityscript.lua#L1439-L1441) · [自动关闭](../../../raw/current/scripts/components/writeable.lua#L246-L255) · [动作](../../../raw/current/scripts/actions.lua#L4084-L4100)
2. 确认键去掉首尾空白，整条为空会继续编辑。随机按钮只填入当前输入框。取消走 `Write(doer, nil)`。主机直调组件，远端 Replica 检查 200 字符限制再送 `SetWriteableText`。主模拟再次按当前 writer 和长度检查，Rail 路径进行词语过滤，成功后写文本并结束会话。结束会话的玩家身份记录也可发生于取消。[布局与随机填字](../../../raw/current/scripts/writeables.lua#L7-L22) · [确认与取消](../../../raw/current/scripts/widgets/writeablewidget.lua#L13-L67) · [Replica 提交](../../../raw/current/scripts/components/writeable_replica.lua#L93-L102) · [RPC 转发](../../../raw/current/scripts/networkclientrpc.lua#L1066-L1075) · [提交与结算](../../../raw/current/scripts/components/writeable.lua#L184-L228)
3. 非 nil 文本隐藏写字候选并显示动画里的 `WRITING` 标记。检查时经 `inspectable` 的特殊描述读内容。未题字或烧焦分别走 `UNWRITTEN`／`BURNT` 描述，普通平台文本带过滤上下文和作者标识，XB1 分支有特殊格式。检查仍受可见性、鬼魂／默剧和阴燃检查分支影响。[标记与特殊描述](../../../raw/current/scripts/components/writeable.lua#L3-L41) · [XB1 文本](../../../raw/current/scripts/components/writeable.lua#L119-L126) · [检查选择](../../../raw/current/scripts/components/inspectable.lua#L53-L85)
4. 组件保存 `text`、作者网络标识和用户 ID，先于宿主 `OnLoad` 恢复。编辑窗口与 writer 会话不在这组数据里。角度另由 `savedrotation` 存非零角度，指路木牌杆体在宿主 postpass 再按记录角度延迟设置，无记录时用 0。[文本存读](../../../raw/current/scripts/components/writeable.lua#L91-L109) · [组件先读](../../../raw/current/scripts/entityscript.lua#L2000-L2021) · [角度读写](../../../raw/current/scripts/components/savedrotation.lua#L7-L25) · [指路木牌杆体](../../../raw/current/scripts/prefabs/arrowsign.lua#L47-L52)

## 拆除与烧焦

- 两建筑普通 HAMMER 工作量 4，每次正常受击播短动画。完工时如仍在燃烧先熄灭，随后落料、出木质倒塌特效并移除主体。普通返料走配方比例 0.5 逐项向上取整，两配方各得一块木板。实体移除会结束题字会话，主模拟 Replica 随之移除自身的 classified 对象。[工作量与回调](../../../raw/current/scripts/components/workable.lua#L130-L164) · [木牌拆除](../../../raw/current/scripts/prefabs/homesign.lua#L15-L31) · [指路牌拆除](../../../raw/current/scripts/prefabs/arrowsign.lua#L17-L33) · [返料算法](../../../raw/current/scripts/components/lootdropper.lua#L134-L160) · [默认返料与木炭](../../../raw/current/scripts/components/lootdropper.lua#L242-L254) · [比例](../../../raw/current/scripts/tuning.lua#L155-L156) · [组件结束](../../../raw/current/scripts/components/writeable.lua#L259-L269) · [代理清理](../../../raw/current/scripts/components/writeable_replica.lua#L38-L43)
- 小型结构燃烧器默认 10 秒达到烧焦回调。`DefaultBurntStructureFn` 留下焦架、停地图图标并改为 1 工作量。检查显示焦态描述，helper 本身仍保留 `writeable`。再拆焦架时按焦态比例 0.25 向上取整返一块木板，并有 40% 的木炭额外掉落机会。宿主保存时对着火中和已烧焦都记录 `burnt`，重载直接重放焦态。[小型燃烧器](../../../raw/current/scripts/standardcomponents.lua#L166-L175) · [焦架回调](../../../raw/current/scripts/standardcomponents.lua#L52-L129) · [落料改写](../../../raw/current/scripts/components/lootdropper.lua#L415-L445) · [木牌焦态存读](../../../raw/current/scripts/prefabs/homesign.lua#L33-L43) · [指路牌焦态存读](../../../raw/current/scripts/prefabs/arrowsign.lua#L35-L45)

## 常见陷阱与限制

- 建造后自动开窗和普通 `WRITE` 共用组件，但建造分支直接进入会话。组件本身的 `SetText` 可直接设值，正常多人提交则检查当前 writer。两种入口的门禁和副作用不能互推。[直设与提交](../../../raw/current/scripts/components/writeable.lua#L128-L130) · [会话与作者门禁](../../../raw/current/scripts/components/writeable.lua#L162-L205)
- `arrowsign_panel` 的 `OnSave`／`OnLoad` 指向同一对宿主函数，正常工厂未装燃烧器。外部存档若硬带 `burnt=true`，该 `OnLoad` 会直接访问缺失的 `burnable`。牌面构造范围以实际挂载为准，工厂内的 TODO 未实现牌面与主杆的锤击转交。[牌面构造](../../../raw/current/scripts/prefabs/arrowsign.lua#L147-L160) · [焦态回放](../../../raw/current/scripts/prefabs/arrowsign.lua#L35-L45)

## 验证记录

- 源码审阅：2026-11-21，Steam build 26474873。核对两建筑及同厂牌面／预览的注册和译名、杆体皮肤挂接、写字与检查链、旋转和焦态存读。
- 未覆盖各皮肤实显、旧档实机迁移、地图实际布点、平台过滤显示和网络竞态表现。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-camp-index|营地与生活设施]]。
