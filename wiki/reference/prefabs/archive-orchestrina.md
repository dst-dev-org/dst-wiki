---
title: "远古小合奏机（archive_orchestrina_main）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "远古小合奏机生成同位地面基座，档案馆钥匙房布局放置八个乐师座。通电后在主机旁放一只锁箱，按锁箱顺序踩座可触发发放知识。"
aliases: ["archive_orchestrina_main", "远古小合奏机", "远古小合奏机怎么解", "档案馆踩座顺序", "档案馆乐师机关", "小合奏机不亮", "小合奏机蓝图", "archive_orchestrina_base", "archive_orchestrina_small", "远古小合奏机基座", "档案馆乐师座"]
tags: [prefab, worldgen, building]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/archive_orchestrina_main.lua", "prefabs/archive_lockbox.lua", "prefabs/vault_markers.lua", "components/archivemanager.lua", "entityscript.lua", "simutil.lua", "map/tasks/ruins.lua", "languages/chinese_s.po", "components/virtualroommanager.lua", "mainfunctions.lua", "map/forest_map.lua", "map/maze_layouts.lua", "map/static_layouts/rooms/archive_keyroom/keyroom_1.lua", "map/caves_retrofit_land.lua", "map/retrofit_savedata.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 远古小合奏机（archive_orchestrina_main）

## 快速判断

- 让档案馆通电，把一只 [[reference/prefabs/archive-lockbox|蒸馏的知识]] 放到主机 3 单位内。主机用地面上的箱子读取谜底，各座由玩家接近触发。已配置产品的箱子在八座次序全对后开始发放知识。[箱子门禁](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L49-L74)、[电源和轮询](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L409-L422)、[座位触发](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L308-L329)、[成功事件](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L235-L249)
- 布置主机时，底图由主机初始化生成。会记录踩踏次序的乐师座需另行布置，见[基座与乐师座](#基座与乐师座)。[主机生成基座](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L398-L413) · [钥匙房布局](../../../raw/current/scripts/map/static_layouts/rooms/archive_keyroom/keyroom_1.lua#L136-L231)

## 基座与乐师座

三者共用 `archive_orchestrina_main` bank/build，以地面朝向绘在背景层。工厂都加 `NOCLICK` 和 `DECOR`，未建立物理体。基座和乐师座是用途称呼，简中 PO 的 `STRINGS.NAMES.ARCHIVE_ORCHESTRINA_BASE` 和 `STRINGS.NAMES.ARCHIVE_ORCHESTRINA_SMALL` 无对应条目，工厂也无名称覆盖。[主机构造](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L368-L402) · [基座与座位构造](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L434-L507) · [默认名称](../../../raw/current/scripts/entityscript.lua#L840-L849) · [简中译文表](../../../raw/current/scripts/languages/chinese_s.po)

| 注册 | 构造与实际消费者 |
|---|---|
| `archive_orchestrina_main` | 背景排序 2，有小地图图标，非专服加 `pointofinterest`。主模拟安装找箱轮询和默认禁用的 `teleporter`，后者设置抵达状态 `abyss_drop`、偏移 3，再向 `TheWorld` 发 `ms_register_virtualroom_entity`。世界的虚拟房管理器收录此宝库标记，钥匙房出口校验取主机为出口目标。[构造与接线](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L368-L431) · [注册](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L512) · [世界监听与收录](../../../raw/current/scripts/components/virtualroommanager.lua#L36-L37) · [出口取目标](../../../raw/current/scripts/prefabs/vault_markers.lua#L209-L222) |
| `archive_orchestrina_base` | 背景排序 1，循环 `floor_idle`。主模拟的主机安排零延迟任务，按执行时的主机坐标生成底图。生成任务只设置坐标。原厂没有为基座设置父实体、自行移除或随主机删除的回调，主机移除后已生成的底图仍留在原位。基座不写档，读档时主机构造任务会再生成一份。[生成](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L398-L413) · [基座工厂](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L434-L461) · [注册](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L514) · [实体保存门禁](../../../raw/current/scripts/mainfunctions.lua#L1117-L1120) |
| `archive_orchestrina_small` | 背景排序 3，初始循环 `small_idle`，带 `resonator_socket`。零延迟任务取查询半径 10 内返回的第一台主机，以连线角减 180°设置朝向。主模拟另每 0.10 秒查询供电，门槛通过时才以同样范围取主机，并在主机存在且不忙时检查 1.7 单位内的可见活玩家。主机反向查询周围 10 单位的该标签实体做排序校验及清理。座位的交互来自轮询，不需要鼠标动作。[构造与轮询](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L463-L509) · [注册](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L513) · [近身判定](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L308-L329) · [玩家筛选](../../../raw/current/scripts/simutil.lua#L64-L85) · [主机查座](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L85-L126) |

- **地图放置。** 新图的 `ArchiveMaze` 选出预留房间格，按 `archive_keyroom` 布置主机和八个乐师座。带档案馆补建标记的旧档找到足够空地时也布置该钥匙房。基座的生成入口始终在主机构造。[任务与布局名](../../../raw/current/scripts/map/tasks/ruins.lua#L235-L248) · [预留格布置](../../../raw/current/scripts/map/forest_map.lua#L741-L758) · [布局映射](../../../raw/current/scripts/map/maze_layouts.lua#L180-L184) · [实体配置](../../../raw/current/scripts/map/static_layouts/rooms/archive_keyroom/keyroom_1.lua#L136-L231) · [旧档标记](../../../raw/current/scripts/map/retrofit_savedata.lua#L202-L205) · [旧档布置](../../../raw/current/scripts/map/caves_retrofit_land.lua#L112-L133) · [主机任务](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L398-L413)
- **读档与运行时复位。** 主机和乐师座沿用常规实体持久化，读档按记录重建位置。座位的 `set/order/close` 和主机计数、忙态与失败标记由运行时逻辑设置，没有自定义存读档接线。锁箱另存谜底和产品。两种工厂均不监听世界的 `arhivepoweron/off`。断电期间定时任务仍查询供电，跳过各自的扫描。已排下的 `onteach` 和 5 秒解忙任务到时照常执行。复电后继续检查箱数、忙态和近身标志。座位的 `smallOff` 清掉 `set/order`，`close` 由下一次实际执行的座位扫描重写。[实体默认值](../../../raw/current/scripts/entityscript.lua#L215-L224) · [按记录重建](../../../raw/current/scripts/mainfunctions.lua#L464-L474) · [箱子存读档](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L29-L45) · [主机清理与解除门禁](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L85-L114) · [座状态清理](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L295-L305) · [主机轮询](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L415-L431) · [座位轮询](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L495-L509) · [电源的世界事件](../../../raw/current/scripts/components/archivemanager.lua#L34-L48) · [解忙任务](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L208) · [发放任务](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L241-L249) · [重写近身标志](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L308-L319)

## 放箱与踩座

`archive_orchestrina_main` 实显「远古小合奏机」，是远古档案馆迷宫的必需布置之一。主机和乐师座在主模拟各每 0.10 秒执行定时回调。没有档案馆管理器，或管理器报告已通电时，主机执行找箱扫描，座位执行近身扫描。原版洞穴的电力来自 [[reference/prefabs/archive_props#华丽基座的供电与取回|华丽基座]]。[注册](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L512)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L341470-L341472)、[布置](../../../raw/current/scripts/map/tasks/ruins.lua#L235-L240)、[电力查询](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L409-L422)、[座位轮询](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L495-L507)、[电力状态](../../../raw/current/scripts/components/archivemanager.lua#L34-L48)

1. 主机通过供电门槛后找半径 3 内带锁箱标签的对象，排除物品组件有持有者的箱子。余下恰一只且主机没有挂失败标志时亮机。取走或放入多个箱子会令主机转暗、重置计数，并可让外圈退回；忙态的外圈清理由其后续流程处理。[找箱及亮暗](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L49-L97)、[轮询接线](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L415-L420)
2. 靠近一座至与活玩家的水平距离严格小于 1.7 时，座位可在有合格箱且主机无忙、失败或回退标志、该座尚未设定的条件下绑定下一顺序号。每次赋序就检查已踏部分。主机按附近座位 GUID 排出固定比较位置，再与箱内随机排列的 `puzzle` 比较，换空间布局时顺序以当前实体为准。[座位门禁](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L308-L329)、[赋序后检查](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L354-L364)、[距离查询](../../../raw/current/scripts/entityscript.lua#L1457-L1465)、[比较顺序](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L117-L168)、[箱子初始谜题](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L140-L146)

## 错步回退与蓝图

- 已设超过两座、且主机计数等于当前已设数时，错步会灭掉错座，并回退最近一座已设座。已设超过五座时再多退一座。较早出错或计数不符时走失败分支，座位回落。要等各座近身标志都清掉才解除失败或回退，再补踩相应座位。[错步和后退](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L211-L234)、[清标志](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L99-L115)、[失败座位落回](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L359-L365)
- 恰有八个已设序的座位且全对时，主机先播放完成动画、短暂置忙。主机确认锁箱配有 `product_orchestrina` 后约 1/3 秒，向该锁箱实体发 `onteach`。锁箱接收后移除物品栏组件、播放开启动画，再等 5.8 秒检查半径 20 内可见活玩家，给带建造组件且未学相应配方者尝试生成蓝图。锁箱在开启动画结束的 `animover` 回调里自行移除。蓝图结算与锁箱的产品表见 [[reference/prefabs/archive-lockbox#发放链onteach--teach--蓝图|知识锁箱的发放链]]。[主机完成](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L165-L178) · [忙态与延时](../../../raw/current/scripts/prefabs/archive_orchestrina_main.lua#L208-L249) · [锁箱监听](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L159-L160) · [锁箱结算](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L62-L108) · [玩家筛选](../../../raw/current/scripts/simutil.lua#L143-L157) · [开启动画结束](../../../raw/current/scripts/prefabs/archive_lockbox.lua#L159-L171)

## 验证记录

- 核验范围为 Steam build `26797476` 的三个工厂、钥匙房布局及补建、读档、供电、踩座与蓝图事件接续。旧版 Lua 引用内容和本页使用的译文条目与该版本相同。
- 未运行游戏。多人同时踩座、自定义布局与动画时序未实测。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/landmark-ruins-and-relics-index|遗迹机关、雕像与遗骨]]。
