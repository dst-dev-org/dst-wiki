---
title: "弹弓改装容器（slingshotmodscontainer）"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "追踪弹弓改装容器的按需创建、定向打开、部件槽位门禁、跨弹弓转移及关闭收尾。"
aliases: ["slingshotmodscontainer", "弹弓改装容器", "弹弓部件槽", "改装界面打开者"]
tags: [prefab, network, network-sync, server-client, ui]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/slingshotmodscontainer.lua", "prefabs/slingshot.lua", "prefabs/slingshotmodkit.lua", "prefabs/slingshotparts.lua", "prefabs/slingshotpart_defs.lua", "components/slingshotmods.lua", "components/slingshotmodder.lua", "components/container.lua", "components/container_replica.lua", "components/containerinstallableitem.lua", "components/updatelooper.lua", "components/inventoryitem.lua", "components/inventoryitem_replica.lua", "prefabs/container_classified.lua", "prefabs/container_opener.lua", "containers.lua", "actions.lua", "componentactions.lua", "mainfunctions.lua", "entityscript.lua", "entityreplica.lua", "strings.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 弹弓改装容器（slingshotmodscontainer）

## 快速判断

- **职责与适用。** 可靠的弹弓及其变体在主模拟按需创建的 `CLASSIFIED` 部件容器，皮筋、框架、手柄各占一格。
- **优先使用。** 沿弹弓的 `slingshotmods:Open/Close` 开关。该组件同时管理容器的网络 target、打开者及其状态约束。
- **重要副作用。** 安装与卸下的作用对象由 `install_target` 指定，换框导致弹弓替换时，原有部件容器可转给新弹弓。
- **修改边界。** 弹弓实体、部件容器、通用槽位代理与打开标记各持有自己的状态。按所修改的层定位创建、槽位或界面入口。

## 注册与构造

| 注册名 | 工厂与端分界 | 宿主与界面资源 |
|---|---|---|
| `slingshotmodscontainer` | `fn` 初始化 Transform、Network、`CLASSIFIED`。非专服注册 `itemget`／`itemlose` 并加 `updatelooper`。过 `SetPristine` 后仅主模拟加 `container`，按注册名调用 `WidgetSetup`、设 `skipautoclose = true` 并初始化 `install_target` 为 nil。[构造与注册](../../../raw/current/scripts/prefabs/slingshotmodscontainer.lua#L26-L55) | `MakeSlingshot` 创建的 `slingshot`、`slingshotex`、`slingshot999ex`、`slingshot2`、`slingshot2ex` 都在公共分支加 `slingshotmods`。资源声明为 `anim/ui_slingshotmods.zip`，界面 bank/build 为 `ui_slingshotmods`。[宿主工厂](../../../raw/current/scripts/prefabs/slingshot.lua#L482-L529) [宿主注册](../../../raw/current/scripts/prefabs/slingshot.lua#L912-L916) [资源](../../../raw/current/scripts/prefabs/slingshotmodscontainer.lua#L3) [界面配置](../../../raw/current/scripts/containers.lua#L1560-L1576) |

「弹弓改装容器」描述它的用途。宿主基础款「可靠的弹弓」对应 `STRINGS.NAMES.SLINGSHOT`，容器按注册名检索。[宿主简中名](../../../raw/current/scripts/languages/chinese_s.po#L352260-L352262)

## 创建、打开与关闭

1. 主模拟的 `CreateContainer_Internal` 在尚无容器时生成它，将实体父节点设置为弹弓，令 `install_target` 指向弹弓，且将网络 target 指向容器自身。首次 `Open(opener)` 可在执行 `CanOpen` 与所有权检查前就创建；带 `parts` 的存档恢复也可以先创建。[生成与监听](../../../raw/current/scripts/components/slingshotmods.lua#L91-L104) [打开](../../../raw/current/scripts/components/slingshotmods.lua#L138-L164) [读档](../../../raw/current/scripts/components/slingshotmods.lua#L214-L219)
2. 改装工具的点选校验与 `MODSLINGSHOT` 动作选目标都走 `CanBeOpenedBy`，检查 `walter_slingshot_modding` 及由 `inventoryitem` replica 判定的最终持有者。工具实际执行经 `StartModding`，已有绑定用户且限制装备归属时拒绝其他用户，返回 `NOT_MINE`。`Open` 自己先接受同一打开者的重入，再要求容器有打开名额、宿主 `inventoryitem:GetGrandOwner() == opener`。布局 `openlimit = 1` 限制同时打开者数。[工具校验与转发](../../../raw/current/scripts/prefabs/slingshotmodkit.lua#L10-L21) [动作选目标](../../../raw/current/scripts/actions.lua#L6427-L6443) [候选条件](../../../raw/current/scripts/components/slingshotmods.lua#L10-L22) [持有者判断](../../../raw/current/scripts/components/inventoryitem_replica.lua#L210-L215) [最终持有者](../../../raw/current/scripts/components/inventoryitem.lua#L501-L505) [绑定门禁](../../../raw/current/scripts/components/slingshotmodder.lua#L5-L12) [打开门禁](../../../raw/current/scripts/components/slingshotmods.lua#L138-L161) [人数上限](../../../raw/current/scripts/containers.lua#L1573-L1576) [CanOpen](../../../raw/current/scripts/components/container.lua#L735-L736)
3. 成功时组件记下打开者，在调用 `container:Open(opener)` 前把部件容器自身的网络 target 改为该玩家。[部件容器 target](../../../raw/current/scripts/components/slingshotmods.lua#L154-L161)
4. 宿主掉落调用 `Close()`。组件更新发现已登记的打开者没有 `moddingslingshot` 状态标签时也关闭。主动停止时，候选入口查看执行者可访问的已打开容器，实际动作从主模拟的库存打开记录找到容器并用 `install_target` 转给改装组件。关闭校验传入者与已记录打开者是否一致（省略则关闭所有打开记录），先走普通容器关闭，再将部件容器 target 指回自身，停止更新、清当前打开者并向其发 `ms_slingshotmodsclosed`。容器和其中部件保持在弹弓上，供后续重开。[掉落监听](../../../raw/current/scripts/components/slingshotmods.lua#L87-L103) [停止候选](../../../raw/current/scripts/componentactions.lua#L2982-L2991) [停止动作](../../../raw/current/scripts/actions.lua#L6448-L6456) [调度和收尾](../../../raw/current/scripts/components/slingshotmods.lua#L167-L186) [普通容器关闭](../../../raw/current/scripts/components/container.lua#L674-L708)

## 槽位、音效与部件转移

- 槽位。布局设置 `usespecificslotsforitems = true`、`acceptsstacks = false`、`type = "cooker"`。槽 1／2／3 分别认 `slingshot_band`／`slingshot_frame`／`slingshot_handle`，未指定槽时可识别三类任一标签。当部件声明 `REQUIRED_SKILL` 时，主模拟查当前打开者，远程端在本地玩家打开时用 `ThePlayer`，找到玩家后校验技能，读档等无打开者路径仍执行标签检查。[布局与槽检](../../../raw/current/scripts/containers.lua#L1544-L1602) [部件的技能字段](../../../raw/current/scripts/prefabs/slingshotparts.lua#L67-L76)
- 音效。专服不挂本地音效监听。其余端的 `itemget`／`itemlose` 若发生在容器对 `ThePlayer` 打开且 replica 空闲时，只排一次 post-update。回调执行时直接在 `TheFocalPoint` 播放换件声，随后移除自身并清排队标记。`updatelooper` 在实体移除时清除排队项。开关音在部件容器的 widget 配置中。[排队与本地门禁](../../../raw/current/scripts/prefabs/slingshotmodscontainer.lua#L6-L38) [打开判断](../../../raw/current/scripts/components/container_replica.lua#L410-L414) [忙碌判断](../../../raw/current/scripts/components/container_replica.lua#L539-L540) [移除清队列](../../../raw/current/scripts/components/updatelooper.lua#L20-L21) [开关音](../../../raw/current/scripts/containers.lua#L1569-L1570)
- 安装与换框。部件的 `containerinstallableitem` 将该注册判为有效容器，把进入和退出回调派给 `install_target`。换框走 `ReplaceSlingshot` 时，旧宿主在移除前调用 `TransferPartsTo`。目标还没有容器时转交同一个实体，改挂父节点和 `install_target`，迁移掉落监听并对新宿主重放每件部件的安装。已有打开者时也转移更新与打开者，仍向该玩家定向。[目标识别](../../../raw/current/scripts/prefabs/slingshotparts.lua#L22-L23) [安装与卸下派发](../../../raw/current/scripts/components/containerinstallableitem.lua#L1-L33) [换框替换](../../../raw/current/scripts/prefabs/slingshotpart_defs.lua#L116-L143) [转移条件与收尾](../../../raw/current/scripts/components/slingshotmods.lua#L107-L134)
- 存读档及特殊清理。宿主只在部件槽非空时保存容器的持久化数据，读档重建后经 `SetPersistData` 恢复。普通容器将有效且允许持久化的部件保存为各槽记录，读档把生成的部件放回原槽。世界保存的独立实体记录要求没有父节点。弹弓分解和烧毁会掉出改装部件，掉落期间用 `ignoreuninstall` 抑制卸下回调。[宿主持久化](../../../raw/current/scripts/components/slingshotmods.lua#L207-L219) [组件保存派发](../../../raw/current/scripts/entityscript.lua#L1936-L1953) [组件加载派发](../../../raw/current/scripts/entityscript.lua#L2000-L2014) [槽位存读档](../../../raw/current/scripts/components/container.lua#L979-L1002) [世界保存筛选](../../../raw/current/scripts/mainfunctions.lua#L1117-L1127) [分解与烧毁](../../../raw/current/scripts/prefabs/slingshot.lua#L444-L454) [抑制卸下](../../../raw/current/scripts/components/slingshotmods.lua#L190-L201)

## 关联机制导航

| 对象 | 用途、端与条件 | 入口 |
|---|---|---|
| `slingshotmods`、`slingshotmodder` | 弹弓管理容器与会话，改装工具负责校验和转发。 | [[reference/components/slingshotmods#关键接口|弹弓改装组件]]、[[reference/components/slingshotmodder#关键接口|工具侧组件]] |
| `container`、通用容器 replica | 部件容器沿用普通容器的槽位同步和打开记录。 | [[reference/prefabs/runtime-container-proxies#槽位数据与打开记录|通用槽位与打开标记]] |
| 改装部件、`containerinstallableitem` | 部件层定义安装／卸下回调与实际槽型；弹弓刷新外观和部件功能。 | [[reference/prefabs/slingshot-accessories|弹药袋与弹弓改装部件族]]、[[reference/components/containerinstallableitem#进入替换与退出|物品安装和卸下]]、[弹弓部件变更入口](../../../raw/current/scripts/prefabs/slingshot.lua#L415-L441) |

## 验证记录

- 源码审阅。Steam buildid `26797476`，覆盖注册及宿主、部件槽布局、打开和关闭、网络子实体和 HUD 入口、本地音效、换框转移、保存与特殊掉落。定向核对容器注册名称键和宿主简中名。
- 待先导。玩家状态图切换、通用库存预测和各技能节点的解锁来源。宿主直接移除时，底层 `entity:SetParent` 的连带回收时序仍待运行核验。
- 游戏运行。未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/runtime-character-index|角色附属与装置代理]]。
