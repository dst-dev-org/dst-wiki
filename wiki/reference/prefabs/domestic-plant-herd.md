---
title: "栽培植物群节点（domesticplantherd）"
created: "2026-11-28"
updated: "2026-12-20"
type: prefab
summary: "定位现代农作物和符合条件的移栽植株怎样建群，世界怎样登记植物群，以及亮茄植物潮怎样从群里取目标。"
aliases: ["domesticplantherd", "栽培植物群节点", "栽培植物群", "亮茄植物潮选目标", "农作物入群", "移栽植物入群"]
tags: [prefab, lifecycle, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/domesticplantherd.lua", "prefabs/farm_plants.lua", "prefabs/plantables.lua", "prefabs/grass.lua", "prefabs/berrybush.lua", "prefabs/sapling.lua", "prefabs/forest.lua", "components/herdmember.lua", "components/herd.lua", "components/lunarthrall_plantspawner.lua", "tuning.lua", "languages/chinese_s.po", "worldsettings_overrides.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 栽培植物群节点（domesticplantherd）

## 快速判断

- 职责与适用：`domesticplantherd` 是亮茄植物潮的非联网成员节点。现代农作物和符合条件的移栽植物可加入，主模拟世界调度器登记节点并取其成员。[节点工厂](../../../raw/current/scripts/prefabs/domesticplantherd.lua#L14-L35) · [现代作物装配](../../../raw/current/scripts/prefabs/farm_plants.lua#L894-L896) · [世界登记](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L179-L193)
- 优先使用：追生成看[生成与登记](#生成与登记)，追裂隙调度及实际附身看[[reference/prefabs/lunarthrall-plant#裂隙调度游离与附身|致命亮茄与入侵型虚影]]。
- 重要副作用：`herd` 搜集范围为 40，常规收集与合并容量为 36；最后一名成员退出会移除节点并从调度器名册注销。[配置](../../../raw/current/scripts/prefabs/domesticplantherd.lua#L25-L33) · [范围常量](../../../raw/current/scripts/tuning.lua#L7666-L7669) · [空群回调](../../../raw/current/scripts/components/herd.lua#L127-L149) · [世界注销](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L179-L193)
- 修改边界：建群资格、候选群排序与实际波次落点各有门禁。给植株设置群类型后，由成员组件决定何时建群，波次逻辑另外筛选目标。[建群](../../../raw/current/scripts/components/herdmember.lua#L43-L61) · [找群](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L365-L395) · [波次落点](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L60-L141)

## 注册与构造

| 注册名 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `domesticplantherd` | `Prefab("domesticplantherd", fn, nil, prefabs)`。只建 Transform，未加 Network；标 `herd`、`NOBLOCK`、`NOCLICK`，装 `herd` | 世界森林 Lua 将其列入依赖；节点保留 `herd` 标签的空间搜索资格。名称「栽培植物群节点」为职责描述，同版简中 `STRINGS.NAMES.DOMESTICPLANTHERD` 无匹配。[注册与标签](../../../raw/current/scripts/prefabs/domesticplantherd.lua#L14-L38) · [依赖](../../../raw/current/scripts/prefabs/forest.lua#L462-L466) · [群节点空间搜索](../../../raw/current/scripts/components/herd.lua#L172-L186) |

## 生成与登记

| 入口 | 调用与条件 |
|---|---|
| 现代农作物构造 | `farm_plants.lua` 在共享构造里给作物加 `plant`、`lunarplant_target`，主模拟安装 `knownlocations` 与 `herdmember`，调用 `SetHerdPrefab("domesticplantherd")`。[标签](../../../raw/current/scripts/prefabs/farm_plants.lua#L807-L815) · [端分界](../../../raw/current/scripts/prefabs/farm_plants.lua#L830-L834) · [设置](../../../raw/current/scripts/prefabs/farm_plants.lua#L894-L896) |
| 移栽植株 | `plantables.lua` 部署成功后，世界已有 `lunarthrall_plantspawner` 且生成的植株含 `lunarplant_target`，才调用 `setHerdsOnPlantable` 安装上述成员组件、改群类型。草、浆果丛、树苗的 `OnPreLoad` 也会在 `was_herd` 和调度器存在时重新接线。[部署](../../../raw/current/scripts/prefabs/plantables.lua#L17-L35) · [安装](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L517-L521) · [草](../../../raw/current/scripts/prefabs/grass.lua#L179-L204) · [浆果丛](../../../raw/current/scripts/prefabs/berrybush.lua#L216-L226) · [树苗](../../../raw/current/scripts/prefabs/sapling.lua#L94-L104) |
| 实际创建节点 | `herdmember` 默认延迟 8.1 秒调用 `CreateHerd`，若仍启用、没有有效群节点且无死亡生命组件，才按配置创建，在成员位置立即收集候选。邻群先收走该成员时，已有有效群就跳过自建。[初次调度](../../../raw/current/scripts/components/herdmember.lua#L9-L29) · [建群与首轮收集](../../../raw/current/scripts/components/herdmember.lua#L43-L61) |
| 世界登记 | 节点构造排延迟 0 的任务，向 `TheWorld` 发送 `plantherdspawned`。森林世界的 `lunarthrall_plantspawner` 把节点放入 `plantherds` 并监听节点移除；最后的成员离开触发节点 `Remove`，名册随之清掉该项。[任务与事件](../../../raw/current/scripts/prefabs/domesticplantherd.lua#L10-L35) · [世界安装](../../../raw/current/scripts/prefabs/forest.lua#L708-L709) · [登记和注销](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L179-L193)、[事件订阅](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L237-L250) · [离群](../../../raw/current/scripts/components/herd.lua#L127-L149) |

## 植物潮如何取目标

1. `lunarthrall_plants` 设为 `never` 时，波次先扣减再跳过选株。允许选株时，`FindHerd` 对已登记的各群计票。默认每个成员周围 30 范围内没有 `lunarthrall_plant` 标签实体，且成员未被占用、无已枯萎状态时，才算 1 票。`always` 档跳过周围亮茄检查，仍查占用和枯萎。忽略零票群，降序排序后从前至多五群随机选一个。没有入围群时，波次尝试野生斑块；野生路径按 `plant`、`lunarplant_target` 搜索，并筛掉已经有占用的对象。[空间常量](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L2-L7) · [群评分](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L365-L395) · [野生斑块](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L333-L363) · [回退](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L44-L82)
2. 选群后，波次从该群**所有**成员抽取，排除已标记目标，除 `always` 档外还排除周围 30 内已有亮茄的目标。与本波每个已选目标的距离默认须在 2.5–8 之间，最多选 3 株。`often` 调为 2–10，`always` 调为 1–14 且最多选 6 株。[默认值](../../../raw/current/scripts/tuning.lua#L7694-L7698) · [设置](../../../raw/current/scripts/worldsettings_overrides.lua#L1527-L1579)。枯萎和占用字段是上一步的群评分条件，波次这段循环未逐个重查它们。选中的目标先记入 `targetedplants` 再排释放任务；实际能否生成或附身还要看裂隙和目标当时的状态。[遍历与调度](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L78-L141) · [释放消费](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L10-L30) · [目标有效性](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L414-L424)
3. 另有 `FindPlant` 为虚影更换目标。从所有登记群取没有 `lunarthrall_plant` 占用字段的成员，随机返回一株。虚影再检查自己的距离门槛；详见[[reference/mechanisms/ai/lunarthrall_plant_gestalt_brain#候选步进和屏外迁移|虚影行为树]]。[候选与选取](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L325-L331)、[替代目标](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L397-L412)

## 关联机制导航

| 类型／对象 | 节点接线与适用条件 | Wiki／源码入口 |
|---|---|---|
| 组件：`herd` | 节点配置收集范围 40、位置更新范围 20、容量 36、成员标签 `lunarplant_target`。实际收集同时要求 `herdmember` 标签与组件；20 用于合资格成员参与中心更新，成员超范围本身不会退群。组件存成员 GUID，读档 PostPass 逐个重连已重建实体 | [[reference/components/herd#中心关联与清理]] · [配置](../../../raw/current/scripts/prefabs/domesticplantherd.lua#L25-L31) · [收集](../../../raw/current/scripts/components/herd.lua#L59-L74)、[成员门禁](../../../raw/current/scripts/components/herd.lua#L151-L170) · [位置更新](../../../raw/current/scripts/components/herd.lua#L195-L231) · [存读](../../../raw/current/scripts/components/herd.lua#L243-L266) |
| 组件：`herdmember`、`knownlocations` | 位于植株。加入时由节点记下群位置、回填成员的群引用，退出清除二者 | [[reference/components/herdmember#关键接口]]、[[reference/components/knownlocations]] · [登记](../../../raw/current/scripts/components/herd.lua#L101-L125) · [退出](../../../raw/current/scripts/components/herd.lua#L127-L149) |
| 世界组件：`lunarthrall_plantspawner` | 在森林世界消费 `plantherdspawned`，裂隙满尺寸事件预约植物潮。节点构造只登记群，实际制造虚影／亮茄走世界组件的释放分支 | [[reference/prefabs/lunarthrall-plant#裂隙调度游离与附身]] · [世界监听](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L237-L250) · [调度](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L147-L177) · [释放](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L10-L30) |

## 常见陷阱与限制

- 36 约束常规搜集和合并后的总人数。允许合并且当前群未满时，待吸收的邻群须有相同成员标签，且该邻群自身成员数严格小于 4。直接 `AddMember` 与读档重连按各自入口执行；亮茄每波的目标上限另读 `LUNARTHRALL_PLANT_WAVES_PLANT_COUNT`。[添加](../../../raw/current/scripts/components/herd.lua#L97-L125) · [收集与合并](../../../raw/current/scripts/components/herd.lua#L151-L193) · [存档重连](../../../raw/current/scripts/components/herd.lua#L243-L266) · [波次上限](../../../raw/current/scripts/components/lunarthrall_plantspawner.lua#L84-L92)
- 单独创建节点会登记到世界。需要初始成员时由建群者定位并调用搜集，随后还会有周期更新；空群自删回调在移除成员后触发。使用 `herdmember` 链能复用入群资格与准备时序。[工厂](../../../raw/current/scripts/prefabs/domesticplantherd.lua#L25-L35) · [创建与搜集](../../../raw/current/scripts/components/herdmember.lua#L51-L61) · [周期与空群](../../../raw/current/scripts/components/herd.lua#L15-L37)、[移除成员](../../../raw/current/scripts/components/herd.lua#L127-L149)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。亮茄波次默认最多选 3 株，最高档改为 6 株、间距 1–14，群评分和逐株选择均跳过近邻亮茄检查。仅静态核对，未实机测试。
- 源码审阅：2026-11-28，Steam buildid 26797476。核对注册、主模拟生成入口、非联网节点、移栽设置与读档接线、收集／保存／注销、候选群与波次的两段筛选；简中名称键定向检索无匹配。
- 待核验：跨存读档实测的节点重连顺序、群合并后的成员反向引用，以及实际波次按屏幕距离释放和附身的表现。
- 游戏运行：未运行。

返回 [[index/reference/prefabs/farming-and-planting-index|农业、栽种与地皮]]。
