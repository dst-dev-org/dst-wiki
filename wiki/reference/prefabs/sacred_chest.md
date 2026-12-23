---
title: "远古宝箱（sacred_chest）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "遗迹六格宝箱。主模拟在最后一名玩家关箱时验六格的物品种类和顺序，匹配则整格消耗并延时吐出对应仿制遗物蓝图。未匹配时才检查另一条带在线与近旁玩家条件的报告流程。"
aliases: ["sacred_chest", "远古宝箱", "远古宝箱配方", "远古宝箱六格顺序", "远古宝箱献祭", "仿制遗物蓝图", "远古宝箱锁定", "远古宝箱吐出物品"]
tags: [prefab, building, recipe, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/sacred_chest.lua", "prefabs/blueprint.lua", "containers.lua", "components/container.lua", "components/container_replica.lua", "components/timer.lua", "components/hauntable.lua", "componentactions.lua", "actions.lua", "entityscript.lua", "networking.lua", "simutil.lua", "tuning.lua", "map/static_layouts/altar.lua", "map/layouts.lua", "map/rooms/cave/ruins.lua", "map/tasks/ruins.lua", "components/retrofitcavemap_anr.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 远古宝箱（sacred_chest）

## 快速判断

- 职责与适用：`sacred_chest` 是遗迹的六格容器，末位开箱者关闭时先尝试[本地献祭](#本地献祭)。六格均占用且物品注册名按格序匹配，就消耗整格内容并吐出指定蓝图。[关箱顺序](../../../raw/current/scripts/prefabs/sacred_chest.lua#L146-L182) · [末位关箱](../../../raw/current/scripts/components/container.lua#L682-L712)
- 优先使用：查可复现配方看[六格放置顺序](#六格放置顺序)。要查为什么锁住、退回或没有反应，区分[本地献祭](#本地献祭)与[在线分支](#在线分支)。[箱体锁定](../../../raw/current/scripts/prefabs/sacred_chest.lua#L97-L101)
- 重要副作用：容器允许放堆叠，配方比对只拿格内实体的 `prefab`，命中后销毁整格。献祭每格放一件即可，避免把整组一起交掉。[默认允许堆叠](../../../raw/current/scripts/components/container.lua#L30-L39) · [配方判定与消费](../../../raw/current/scripts/prefabs/sacred_chest.lua#L29-L43) · [销毁格中实体](../../../raw/current/scripts/components/container.lua#L330-L341)
- 修改边界：献祭、报告与锁定都由主模拟执行。箱体在祭坛区域生成，祭坛科技与宝箱交互各自独立，位置来源见[注册与构造](#注册与构造)。[主从分界](../../../raw/current/scripts/prefabs/sacred_chest.lua#L211-L253)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `sacred_chest` | `fn` 创建 Transform、AnimState、声音、缩略图和网络，播放 `closed`。`SetPristine` 后非主模拟提前返回，服务端挂载检查、容器、作祟、计时器。 | 工厂只返回本体。简中键 `STRINGS.NAMES.SACRED_CHEST` 为「远古宝箱」。[工厂与注册](../../../raw/current/scripts/prefabs/sacred_chest.lua#L211-L256) · [简中键](../../../raw/current/scripts/languages/chinese_s.po#L351670-L351672) |

洞穴 `SacredAltar` 任务使用 `Altar` 房间，房间指定 `AltarRoom` 布局并要求 `sacred_chest`，该布局直接写了该注册。旧档补丁在标记存在时找处于 `SacredAltar` 区域的祭坛相关实体，依次试其 7／8 单位外的四方候选，每个候选查半径 0.5，排除带 `locomotor` 的实体。查询结果为空才放箱。宝箱自身挂载与存档路径里没有祭坛换体／遗迹重置监听。[洞穴任务](../../../raw/current/scripts/map/tasks/ruins.lua#L122-L135) · [房间](../../../raw/current/scripts/map/rooms/cave/ruins.lua#L425-L436) · [布局映射](../../../raw/current/scripts/map/layouts.lua#L811-L814) · [实际放置](../../../raw/current/scripts/map/static_layouts/altar.lua#L596-L602) · [排除标签](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L33) · [旧档补箱](../../../raw/current/scripts/components/retrofitcavemap_anr.lua#L727-L773) · [[reference/prefabs/ancient_altar|远古伪科学站]]。

## 关箱与献祭结果

打开前走容器可开、角色门禁及可见性检查，已打开者再用 `RUMMAGE` 可关闭。容器登记的最后一位开箱者离开后才调用 `onclosefn`，以该次关闭的角色为 `doer`。回调先播合盖，再尝试本地配方，未匹配才交给在线流程。锁定把 `canbeopened` 设为 false，同步到容器 Replica，检查状态变为 `LOCKED`。[场景动作](../../../raw/current/scripts/componentactions.lua#L296-L303) · [主模拟动作](../../../raw/current/scripts/actions.lua#L1085-L1134) · [最后关闭者](../../../raw/current/scripts/components/container.lua#L674-L712) · [两条流程顺序](../../../raw/current/scripts/prefabs/sacred_chest.lua#L177-L182) · [锁定](../../../raw/current/scripts/prefabs/sacred_chest.lua#L97-L101) · [状态](../../../raw/current/scripts/prefabs/sacred_chest.lua#L196-L199) · [复制状态](../../../raw/current/scripts/components/container_replica.lua#L277-L283)。

### 六格放置顺序

容器以两行三列布置，编号 1、2、3 为上排从左至右，4、5、6 为下排从左至右。槽位数由界面定义给出，`IsFull` 查已占用格数，`CheckOffering` 按实际槽位索引对照六项，不累计件数。六套配方前三格都依次为铥矿徽章 `nightmare_timepiece`、石砖 `cutstone`、噩梦燃料 `nightmarefuel`。[六格坐标](../../../raw/current/scripts/containers.lua#L1689-L1705) · [槽数配置](../../../raw/current/scripts/containers.lua#L9-L15) · [满格判定](../../../raw/current/scripts/components/container.lua#L107-L109) · [配方表与比对](../../../raw/current/scripts/prefabs/sacred_chest.lua#L15-L43) · [[reference/prefabs/nightmare-timepiece|铥矿徽章]]。

| 蓝图对应物品及注册 | 第 4 格 | 第 5 格 | 第 6 格 |
|---|---|---|---|
| 仿制遗物碟子 `ruinsrelic_plate_blueprint` | 花瓣 `petals` | 浆果 `berries` | 胡萝卜 `carrot` |
| 仿制遗物盘子 `ruinsrelic_chipbowl_blueprint` | 胡萝卜 `carrot` | 浆果 `berries` | 花瓣 `petals` |
| 仿制遗物碗 `ruinsrelic_bowl_blueprint` | 兔子 `rabbit` | 胡萝卜 `carrot` | 花瓣 `petals` |
| 仿制遗物花瓶 `ruinsrelic_vase_blueprint` | 红宝石 `redgem` | 蝴蝶 `butterfly` | 花瓣 `petals` |
| 仿制遗物椅子 `ruinsrelic_chair_blueprint` | 紫宝石 `purplegem` | 兔子 `rabbit` | 花瓣 `petals` |
| 仿制遗物桌子 `ruinsrelic_table_blueprint` | 紫宝石 `purplegem` | 乌鸦 `crow` | 兔子 `rabbit` |

[仿制遗物制成品的简中名](../../../raw/current/scripts/languages/chinese_s.po#L351620-L351647)。

### 本地献祭

命中配方时，关箱回调立即锁箱、销毁槽内材料、在箱内生成并放入匹配的蓝图，然后启动 `localoffering` 计时器。2.5 秒后开盖，0.2 秒的 `localoffering_pst` 到期后把箱内产物抛到外面，再等 0.2 秒合盖解锁。单人也可走这条流程，其入口仅要求满格匹配。[命中结算及计时](../../../raw/current/scripts/prefabs/sacred_chest.lua#L146-L191) · [2.5 秒常量](../../../raw/current/scripts/prefabs/sacred_chest.lua#L47-L51)。

保存时，容器记下仍有效且可存档的槽中物，计时器保存剩余时间。读档仍有 `localoffering` 则重锁并继续原计时。仍有 `localoffering_pst` 则重锁、重播开盖并重新开 0.2 秒计时。吐出以后到解锁前的末段是普通延时任务，后置读档仅检查前述两个计时器。[容器槽位存读](../../../raw/current/scripts/components/container.lua#L979-L1005) · [计时器存读](../../../raw/current/scripts/components/timer.lua#L122-L141) · [后置读档入口](../../../raw/current/scripts/entityscript.lua#L1972-L1983) · [读档回调](../../../raw/current/scripts/prefabs/sacred_chest.lua#L185-L209)。

### 在线分支

未命中本地配方时，只有在线模式、满格且最后关箱者有效才锁箱进入该分支。随后按 40 世界单位严格内、引擎判定可见的 `AllPlayers` 计数，未额外筛除鬼魂。至多一名则直接走返回物品路径。多于一名时调用 `ReportAction`，传槽中注册名与堆叠数，以及范围列表中除关箱人外有 ID 的玩家。引擎端如何判定请求结果超出本页源码覆盖范围。[在线准入](../../../raw/current/scripts/prefabs/sacred_chest.lua#L109-L143) · [可见及距离筛选](../../../raw/current/scripts/simutil.lua#L143-L157) · [发动与回传映射](../../../raw/current/scripts/networking.lua#L332-L344)。

| 回传路径 | 主模拟结果 |
|---|---|
| 默认码 1 | 至少锁满 2.5 秒后合盖解锁，材料留在槽内。有效且有 `talker` 的关箱者可收到拒绝台词。 |
| `NONE` → 2，或人数不足直接走 2 | 至少锁满 2.5 秒后开盖，0.2 秒后对箱内物调用 `DropEverything`，再过 0.2 秒合盖解锁。 |
| `DONE` → 3 | 回调立即销毁槽内物，达到最短锁定期后开盖生成双层特效，0.75 秒后合盖解锁并公告。此路径也没有本地配方的蓝图生成步骤。 |

在线回调先检查箱体仍有效。该锁定与解锁靠运行期字段及普通延时任务，后置读档只认本地献祭的两个计时器。在线回调、网络延时与结果内容均按源码入口说明。[解锁分支](../../../raw/current/scripts/prefabs/sacred_chest.lua#L47-L95) · [回调箱体门禁](../../../raw/current/scripts/prefabs/sacred_chest.lua#L136-L143) · [落物实现](../../../raw/current/scripts/components/container.lua#L182-L203) · [读档范围](../../../raw/current/scripts/prefabs/sacred_chest.lua#L201-L209)。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| `组件：container、container_replica` | 六格箱体，配置开关回调、自带音效，锁定状态由 Replica 提供给候选判断。 | 主模拟处理格子、销毁与弹出。 | [[reference/components/container|容器组件]] · [箱体配置](../../../raw/current/scripts/prefabs/sacred_chest.lua#L235-L243) · [状态写入](../../../raw/current/scripts/components/container.lua#L1-L5) |
| `组件：timer、inspectable、hauntable` | 本地献祭按计时器事件推进，检查会读锁定状态。作祟是默认作祟，设 3 秒的小冷却，没有接入献祭。 | 服务端挂载，客户端显示界面与动画。 | [[reference/components/timer|计时器]] · [工厂接线](../../../raw/current/scripts/prefabs/sacred_chest.lua#L235-L251) · [冷却常量](../../../raw/current/scripts/tuning.lua#L3054) · [默认作祟回调](../../../raw/current/scripts/components/hauntable.lua#L1-L13) |
| `关联 Prefab：六种 ruinsrelic_*_blueprint` | 本地配方按匹配项选一个蓝图放入箱。 | 蓝图由通用工厂注册，开箱交料并不直接授予配方。 | [[reference/prefabs/blueprints|蓝图机制与注册]] · [动态注册](../../../raw/current/scripts/prefabs/blueprint.lua#L237-L244) |
| `关联 Prefab：statue_transition、statue_transition_2` | 在线成功码的开盖演出，在同一点各生成一次。 | 主模拟触发，旧特效页保留自身注册，当前触发见箱体源码。 | [[reference/prefabs/icespike_fx_1|雕像转变特效]] · [生成分支](../../../raw/current/scripts/prefabs/sacred_chest.lua#L59-L74) |

## 验证记录

- 源码审阅：2026-11-21，Steam build `26474873`。核对本体、六格配置、关箱时机、六个本地结果、两层特效、在线回传映射及存读分支。
- 未覆盖：在线服务端规则与返回有效负载、地图各投放与遮挡边界、多人操作及动画资源。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/facility-ruins-index|远古科技与遗迹设施]]。
