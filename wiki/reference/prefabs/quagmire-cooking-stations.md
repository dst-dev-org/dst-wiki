---
title: 暴食的大烤架、小烤架与烤箱
created: 2026-11-28
updated: 2026-12-20
type: prefab
summary: 对照暴食四格大烤架、三格小烤架与烤箱的场上和物品形态，查火坑的公开安装动作及烟、余烬和烟囱火的同步。
aliases: [quagmire_grill, quagmire_grill_item, quagmire_grill_small, quagmire_grill_small_item, quagmire_oven, quagmire_oven_back, quagmire_oven_item, 大烤架, 小烤架, 烤箱, 暴食安装烤架, 暴食安装烤箱, 暴食烤架火力]
tags: [prefab, actions, fx, server-client, network-sync]
dst_build: "steam-buildid:27519578"
sources:
  - actions.lua
  - componentactions.lua
  - containers.lua
  - entityscript.lua
  - languages/chinese_s.po
  - map/static_layouts/events/quagmire_kitchen.lua
  - prefablist.lua
  - prefabs/firepit.lua
  - prefabs/quagmire.lua
  - prefabs/quagmire_crates.lua
  - prefabs/quagmire_grill.lua
  - prefabs/quagmire_oven.lua
  - prefabs/wendy.lua
  - prefabs/wolfgang.lua
reliability: verified
validation: source-reviewed
status: active
---

# 暴食的大烤架、小烤架与烤箱

## 快速判断

- 大、小烤架分别复用四格、三格容器配置。场上烤架收到父实体后为其容器 Replica 设置相应界面。烤箱另有背板实体，法国砂锅自己的容器配置见 [[reference/prefabs/quagmire-cooking-vessels#普通锅与法国砂锅的入料规则|法国砂锅的入料规则]]。[烤架配置](../../../raw/current/scripts/containers.lua#L2413-L2419) [父容器配置](../../../raw/current/scripts/prefabs/quagmire_grill.lua#L116-L124) [烤箱注册](../../../raw/current/scripts/prefabs/quagmire_oven.lua#L216-L218)
- 烤架余烬和烧焦烟雾、烤箱烟囱火是联网字段在显示端的表现。燃料到这些字段的映射、点火和出菜结算交活动主模拟回调，当前快照能核到该调用边界。[烤架同步和回调](../../../raw/current/scripts/prefabs/quagmire_grill.lua#L212-L236) [烤箱同步和回调](../../../raw/current/scripts/prefabs/quagmire_oven.lua#L135-L157)
- 两个加载文件均在公开清单。暴食模式下的火坑另带 `installations` 等标签，起始布局列有火坑。建房和进局条件见 [[reference/prefabs/event-dependencies#旧模式入口与世界选择|旧模式入口与世界选择]]。[烤架加载](../../../raw/current/scripts/prefablist.lua#L990) [烤箱加载](../../../raw/current/scripts/prefablist.lua#L999) [模式分支](../../../raw/current/scripts/prefabs/firepit.lua#L170-L188) [布局中的火坑](../../../raw/current/scripts/map/static_layouts/events/quagmire_kitchen.lua#L173-L184)

## 注册与构造

| 注册名／形态 | 工厂、职责与证据 |
|---|---|
| `quagmire_grill` 大烤架、`quagmire_grill_small` 小烤架 | `MakeGrill(name)` 生成场上联网实体，带 `FX` 标签及余烬、烧焦、烟事件同步。主模拟接各自名称和表现回调。调用末尾的 4 和 3 是公开函数未声明接收的额外实参，实际公开格数从容器配置确认。[工厂](../../../raw/current/scripts/prefabs/quagmire_grill.lua#L179-L236) [注册](../../../raw/current/scripts/prefabs/quagmire_grill.lua#L263-L269) [名称](../../../raw/current/scripts/languages/chinese_s.po#L350705-L350722) [格数配置](../../../raw/current/scripts/containers.lua#L2345-L2395) |
| `quagmire_grill_item` 大烤架、`quagmire_grill_small_item` 小烤架 | 库存物理和 `item` 动画，各声明对应场上烤架依赖。主模拟走 `master_postinit_item(inst, name)`。场上形态声明物品形态及 `quagmire_food_plate_burnt` 为依赖。[依赖](../../../raw/current/scripts/prefabs/quagmire_grill.lua#L188-L197) [物品工厂和注册](../../../raw/current/scripts/prefabs/quagmire_grill.lua#L239-L269) [名称](../../../raw/current/scripts/languages/chinese_s.po#L350705-L350722) |
| `quagmire_oven` 烤箱 | 场上前部为联网 FX，公开构造隐藏背板和 `goop_small`，附本地烟囱火，主模拟把高亮、蒸汽和烟囱火回调交活动包。声明物品及背板依赖。[依赖](../../../raw/current/scripts/prefabs/quagmire_oven.lua#L12-L21) [构造](../../../raw/current/scripts/prefabs/quagmire_oven.lua#L119-L157) [注册](../../../raw/current/scripts/prefabs/quagmire_oven.lua#L216-L218) [名称](../../../raw/current/scripts/languages/chinese_s.po#L350800-L350807) |
| `quagmire_oven_back` | 烤箱背板是构造职责。使用联网实体、烤箱动画和独立符号可见性，主模拟不持久化。客端若复制时查到父烤箱和上级实体，登记为父烤箱的 `ovenback`，并尝试加入上级火坑的高亮列表。[高亮条件](../../../raw/current/scripts/prefabs/quagmire_oven.lua#L23-L31) [复制](../../../raw/current/scripts/prefabs/quagmire_oven.lua#L65-L74) [构造与注册](../../../raw/current/scripts/prefabs/quagmire_oven.lua#L160-L218) |
| `quagmire_oven_item` 烤箱 | 库存物理和 `item` 动画，声明场上烤箱依赖，主模拟走 `master_postinit_item(inst)`。[依赖](../../../raw/current/scripts/prefabs/quagmire_oven.lua#L18-L21) [工厂与注册](../../../raw/current/scripts/prefabs/quagmire_oven.lua#L192-L218) [名称](../../../raw/current/scripts/languages/chinese_s.po#L350805-L350807) |

## 安装与木箱

1. 公开 `INSTALL` 的候选来自 `quagmire_installable` 收集器和目标 `installations` 标签。暴食的 `firepit` 公开分支设置该标签，也同步代用 Prefab、交互物品及碰撞半径。旧模式的具体组件挂载交活动回调。火坑和临时的 [[reference/prefabs/campfires#暴食营火|暴食营火]] 是两个注册。[动作候选](../../../raw/current/scripts/componentactions.lua#L1607-L1611) [火坑模式分支](../../../raw/current/scripts/prefabs/firepit.lua#L170-L188) [主模拟后置](../../../raw/current/scripts/prefabs/firepit.lua#L227-L230) [营火注册](../../../raw/current/scripts/prefabs/campfire.lua#L231-L233)
2. 设施安装分支要求手中物品有 `quagmire_installable` 和 `installprefab`，目标有启用的 `quagmire_installations`。成功生成配置的部件后，公开动作先移除物品，再调用目标的 `Install(part)`，然后返回成功。部件挂点、相容性及拆装返还需要相应活动实现。[执行](../../../raw/current/scripts/actions.lua#L4755-L4774)
3. 烤箱和小烤架木箱的暴食配方列在玛姆茜栏，大烤架木箱列在皮普顿栏。公开 `KIT_ITEMS` 将烤箱物品与小法国砂锅列为一套，两种烤架木箱各只列对应烤架物品。木箱构造把套件表交给活动 `master_postinit`，拆包条件见 [[reference/prefabs/quagmire-old-street-and-crates#炊具木箱与拆包|炊具木箱与拆包]]。[玛姆茜栏配方](../../../raw/current/scripts/prefabs/quagmire.lua#L192-L198) [皮普顿栏配方](../../../raw/current/scripts/prefabs/quagmire.lua#L239-L248) [套件数据](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L15-L35) [活动交接](../../../raw/current/scripts/prefabs/quagmire_crates.lua#L85-L94)

## 关联机制导航

| 入口 | 公开的效果和条件 |
|---|---|
| 火坑高亮、名称和容器界面 | 烤架与烤箱前部复制后按父实体登记火坑高亮，烤架另在父实体有容器 Replica 时按烤架名称配置界面。父实体有高亮列表时，移除回调从列表中删去自身，烤箱前部也删去已登记的背板。该回调保留前部实体的 `ovenback` 字段。火坑的 `prefaboverride` 非空时更新显示名，客端容器可打开时也按该 Prefab 更新控件。入料共用 [[reference/prefabs/quagmire-cooking-vessels#普通锅与法国砂锅的入料规则|普通容器的物品测试]]。[烤架同步](../../../raw/current/scripts/prefabs/quagmire_grill.lua#L1-L9) [烤架复制与清理](../../../raw/current/scripts/prefabs/quagmire_grill.lua#L116-L134) [烤箱复制与清理](../../../raw/current/scripts/prefabs/quagmire_oven.lua#L58-L87) [火坑控件和半径](../../../raw/current/scripts/prefabs/firepit.lua#L127-L138) |
| 烤架余烬与烧焦烟雾 | `_embers` 的 0 隐藏余烬，1 显示 `ember1`，2 显示 `ember2`，更高值显示 `ember2` 与 `ember3`。`_burnt` 为正时创建或复用前后层烟，值为 1 时加色并停止循环声，较高值清加色并播放烧焦循环声，0 清引用并让烟在当前动画剩余时间后移除或立即移除。独立的 `_smoke` 事件播放一次性烟，动画结束移除。[余烬](../../../raw/current/scripts/prefabs/quagmire_grill.lua#L136-L155) [烧焦和清理](../../../raw/current/scripts/prefabs/quagmire_grill.lua#L11-L89) [一次性烟](../../../raw/current/scripts/prefabs/quagmire_grill.lua#L91-L114) |
| 烤箱烟囱火与蒸汽 | 烟囱火是创建后先隐藏的非联网子实体，`_chimneyfire` 布尔值决定显隐。`_steam` 事件创建单次本地动画，结束时移除。[烟囱火](../../../raw/current/scripts/prefabs/quagmire_oven.lua#L89-L117) [本地挂载与监听](../../../raw/current/scripts/prefabs/quagmire_oven.lua#L137-L155) [蒸汽](../../../raw/current/scripts/prefabs/quagmire_oven.lua#L33-L56) |
| 暴食角色标签 | 温蒂和沃尔夫冈的模式分支分别设置 `quagmire_grillmaster`、`quagmire_ovenmaster`。标签对应的实际时间或速度修正待活动消费者核验。[温蒂](../../../raw/current/scripts/prefabs/wendy.lua#L153-L160) [沃尔夫冈](../../../raw/current/scripts/prefabs/wolfgang.lua#L610-L614) |

## 验证记录

- 2026-11-28，Steam buildid 26797476。核验七个注册、可见主体名称、公开木箱数据、火坑安装动作、容器配置及烤架和烤箱的同步和本地清理。
- 缺 `quagmire_event_server`。场上部件的主模拟生成与实际绑定、安装组件细节、燃料档位如何驱动烹饪时间、成品与烧焦分支未核。[活动加载](../../../raw/current/scripts/entityscript.lua#L77-L87)
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/quagmire-index|暴食]]。
