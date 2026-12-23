---
title: 两个实体读档后怎样恢复关联
created: 2026-12-05
updated: 2026-12-20
type: mechanism
summary: 以各自进入世界存档的眼骨和切斯特为例，查眼骨如何按旧 ID 重新登记恢复出的随从，以及目标缺失时如何跳过登记并另行查找。
aliases: [两个实体读档后失去关联, 存档实体引用, 眼骨读档失去切斯特, newents, LoadPostPass]
tags: [mechanism, lifecycle, data, server-client]
dst_build: "steam-buildid:27519578"
sources: [components/follower.lua, components/inventory.lua, components/inventoryitem.lua, components/leader.lua, entityscript.lua, gamelogic.lua, mainfunctions.lua, networking.lua, prefabs/chester.lua, prefabs/chester_eyebone.lua, prefabs/player_common.lua]
reliability: verified
validation: source-reviewed
status: active
size_class: simple
---

# 两个实体读档后怎样恢复关联

## 快速判断

- 在原版主模拟中，以保存时仍关联、各自符合 `SaveGame` 世界实体保存条件的地面眼骨和切斯特为例。眼骨的 `leader` 组件保存切斯特当时的 GUID。读档重建两个实体后，`Leader:LoadPostPass` 按旧 ID 查出新切斯特，再登记随从。[保存条件](../../../../raw/current/scripts/mainfunctions.lua#L1113-L1129) [保存和重绑](../../../../raw/current/scripts/components/leader.lua#L276-L303)
- 如果旧 ID 在载入映射里缺项，后置阶段会跳过该随从。眼骨还会执行独立的 `FixChester` 任务，尝试按 `chester` 标签找到当前实体。读档后看到切斯特继续跟随，可分别检查 ID 恢复和标签补绑这两个入口。[跳过条件](../../../../raw/current/scripts/components/leader.lua#L291-L303) [按标签补绑](../../../../raw/current/scripts/prefabs/chester_eyebone.lua#L140-L151) [补绑任务](../../../../raw/current/scripts/prefabs/chester_eyebone.lua#L167-L184)

## 关键流程

### 关联写在眼骨的组件数据里

眼骨 `chester_eyebone` 在主模拟安装 `leader`，切斯特 `chester` 在主模拟安装 `follower`。眼骨的 prefab `OnSave` 写眼骨形态和仍为正数的剩余冷却。关系由眼骨的 `Leader:OnSave()` 保存，它将普通随从的运行时 GUID 同时写入 `{ followers = ... }` 和第二返回值的引用列表。切斯特这一侧的 `Follower:OnSave()` 处理剩余时间和适用的玩家 `userid` 缓存。[眼骨组件与回调](../../../../raw/current/scripts/prefabs/chester_eyebone.lua#L241-L271) [眼骨字段](../../../../raw/current/scripts/prefabs/chester_eyebone.lua#L186-L194) [切斯特组件](../../../../raw/current/scripts/prefabs/chester.lua#L644-L676) [关系写入](../../../../raw/current/scripts/components/leader.lua#L276-L288) [随从字段](../../../../raw/current/scripts/components/follower.lua#L416-L436)

`GetPersistData` 仅在组件 `OnSave` 的第一返回值是非空表时，按组件名写入该表。组件第二返回值里的引用单独汇总，随后实体自身的 `OnSave(self, data)` 可写入已有的数据表，返回的引用也会汇入同一列表。数据表或引用列表至少有一项非空时，`GetPersistData` 返回两张表，所以有数据的实体也可返回空引用表。[组件数据和引用](../../../../raw/current/scripts/entityscript.lua#L1936-L1954) [实体回调与返回条件](../../../../raw/current/scripts/entityscript.lua#L1957-L1968)

本例眼骨记录的 `data.leader.followers` 含切斯特的旧 GUID，`GetSaveRecord` 还将这个键随引用列表交给 `SaveGame`。只要 `new_references` 非 `nil`，保存循环就收集宿主的 GUID。非空列表还会贡献其中的目标键。随后仅给这些键在 `saved_ents` 中命中的记录回填 `id`。所以切斯特有自己的世界记录时，其 `id` 取切斯特保存时的 GUID。若目标未进入世界保存集合，`SaveGame` 打印 `Missing reference`，眼骨数据里仍可留有旧键。[记录返回值](../../../../raw/current/scripts/entityscript.lua#L308-L315) [宿主和目标登记](../../../../raw/current/scripts/mainfunctions.lua#L1117-L1129) [回填与缺失](../../../../raw/current/scripts/mainfunctions.lua#L1211-L1217)

伙伴各自的形态、容器与冷却见 [[reference/prefabs/chester-hutch#死亡皮肤与存读档|切斯特与哈奇的存读档]]。普通随从列表与玩家归属缓存的边界见 [[reference/components/leader#关系解除与恢复|leader 的关系恢复]]及 [[reference/components/follower#生命周期与实际跟随|follower 的生命周期]]。

### 世界载入分两步恢复对象和关系

复用 [[reference/mechanisms/network-state/axe-durability-save-load#世界实体的映射与后置加载|世界实体的映射与后置加载]]。`SpawnSaveRecord` 构造成功并通过有效性检查后，在 `SetPersistData` 前将 `{ entity = 新实例, data = 记录数据 }` 登记到 `newents`。有 `saved.id` 时以这个旧 ID 为键，缺 `saved.id` 时以新实例本身为键。`saved.id` 在此承担读档映射的查找键，重建实体以自身的运行时 GUID 登记在 `Ents`。恢复存档关系时，通过 `newents[旧 ID].entity` 取得本轮生成的对象。[登记新实例](../../../../raw/current/scripts/mainfunctions.lua#L464-L491) [应用存档](../../../../raw/current/scripts/mainfunctions.lua#L503) [新实体的运行时登记](../../../../raw/current/scripts/mainfunctions.lua#L512-L521)

`PopulateWorld` 跑完世界实体的生成循环，再对 `newents` 内的对象调用 `LoadPostPass`。实体把保存数据按组件名分发给现有组件的 `LoadPostPass`。眼骨这时才按 `data.leader.followers` 里的键处理切斯特引用，因而不依赖两条世界记录先生成哪一条。[生成循环和后置阶段](../../../../raw/current/scripts/gamelogic.lua#L613-L629) [组件后置分派](../../../../raw/current/scripts/entityscript.lua#L1972-L1983) [随从键消费](../../../../raw/current/scripts/components/leader.lua#L291-L303)

| 对照条件 | 眼骨的 `Leader:LoadPostPass` | 眼骨的标签检查 `FixChester` |
|---|---|---|
| 切斯特按旧 ID 一并恢复，且新对象有 `follower` | 以 `newents[旧 ID].entity` 调用 `AddFollower`。普通随从尚未登记时，加入眼骨的集合并在切斯特上执行 `SetLeader` 和 `startfollowing`。[恢复关系](../../../../raw/current/scripts/components/leader.lua#L291-L303) [登记副作用](../../../../raw/current/scripts/components/leader.lua#L189-L205) | 找到带 `chester` 标签的实体后开眼并监听其死亡。若查到的切斯特已经以本眼骨为 leader，跳过 `SetLeader`。[补绑行为](../../../../raw/current/scripts/prefabs/chester_eyebone.lua#L140-L151) |
| 眼骨数据仍带旧 ID，但对应 `newents` 项缺失 | 跳过该引用。缺少目标记录、目标未生成成功，或恢复记录缺少对应 `id`，都可能使旧键查不到对象。[登记条件](../../../../raw/current/scripts/mainfunctions.lua#L464-L491) [跳过条件](../../../../raw/current/scripts/components/leader.lua#L291-L303) | 仍按标签查找。若有带 `chester` 标签的原版切斯特，以当下找到的对象补绑。若世界中也找不到这类实体，眼骨闭眼。地面眼骨此时 `owner` 为 `nil`，该次检查不会启动重生任务。有 owner 时，按当前剩余冷却（最低为 0）排程，任务执行时先找现成切斯特，找不到再尝试生成。[补绑、冷却与重生](../../../../raw/current/scripts/prefabs/chester_eyebone.lua#L140-L184) |

`FixChester` 在眼骨构造时排入 1 秒任务。拾起时，若没有已排的补绑任务，也会排一次。对同批从原版世界档恢复的两者，按 `PopulateWorld` 连续执行生成和后置遍历、眼骨构造时延迟排程的调用链推断，世界后置遍历先于这次 `FixChester`，实际调度顺序未实测。标签查找的结果由任务运行时的世界对象决定，旧 ID 的查找结果由这次世界载入的 `newents` 决定。[构造排程](../../../../raw/current/scripts/prefabs/chester_eyebone.lua#L273) [任务入口](../../../../raw/current/scripts/entityscript.lua#L1555-L1562) [生成与后置遍历](../../../../raw/current/scripts/gamelogic.lua#L613-L629) [拾取排程](../../../../raw/current/scripts/prefabs/chester_eyebone.lua#L180-L184) [切斯特标签](../../../../raw/current/scripts/prefabs/chester.lua#L616-L620)

## 常见陷阱与限制

- 目标与宿主都出现但关联未恢复时，依次核对宿主的组件数据和引用返回值、目标的世界记录及 `id`、旧键命中的新对象以及本轮后置回调的门槛。仅有组件数据里的数字时，若世界保存阶段未收集该键，目标记录就无法借这一条引用得到 ID。[引用收集和回填](../../../../raw/current/scripts/mainfunctions.lua#L1117-L1136) [目标记录门槛](../../../../raw/current/scripts/mainfunctions.lua#L1211-L1217) [回调门槛](../../../../raw/current/scripts/components/leader.lua#L291-L303)
- **保存时在玩家主栏。** `OnPutInInventory` 经 `AddChild` 把眼骨挂到玩家实体下。眼骨保存时若仍有这个父实体，就不满足 `SaveGame` 的顶层世界记录条件 `GetParent() == nil`。主栏中 `persists` 为真的物品仍可写入玩家的物品栏子记录，`SerializeUserSession` 只取玩家记录，省略引用列表。[主栏入位](../../../../raw/current/scripts/components/inventory.lua#L1149-L1151) [入包与父实体](../../../../raw/current/scripts/components/inventoryitem.lua#L348-L353) [设置父实体](../../../../raw/current/scripts/entityscript.lua#L933-L934) [世界保存门槛](../../../../raw/current/scripts/mainfunctions.lua#L1117-L1119) [主栏存档](../../../../raw/current/scripts/components/inventory.lua#L192-L205) [会话保存](../../../../raw/current/scripts/networking.lua#L303-L318)
- **普通玩家会话恢复。** `ResumeExistingUserSession` 调用 `SetPersistData` 时省略 `newents`。组件载入把这个参数传给 `Inventory:OnLoad`，后者用它调用 `SpawnSaveRecord`，因此这条路径新建的眼骨没有登记到世界载入的 `newents`。世界的实体后置遍历按它自己的 `newents` 逐个分发 `LoadPostPass`。这条会话路径的眼骨仍可按自己的 `FixChester` 检查。[会话载入](../../../../raw/current/scripts/mainfunctions.lua#L2120-L2125) [组件载入分派](../../../../raw/current/scripts/entityscript.lua#L2013-L2015) [主栏载入](../../../../raw/current/scripts/components/inventory.lua#L293-L303) [登记条件](../../../../raw/current/scripts/mainfunctions.lua#L485-L491) [世界后置遍历](../../../../raw/current/scripts/gamelogic.lua#L613-L629) [构造排程](../../../../raw/current/scripts/prefabs/chester_eyebone.lua#L273)
- 正常下线按保存时的位置判断。原版眼骨有 `irreplaceable` 标签，玩家清理分支会掉落带该标签的主栏物品。[眼骨掉落标签](../../../../raw/current/scripts/prefabs/chester_eyebone.lua#L232) [玩家清理](../../../../raw/current/scripts/prefabs/player_common.lua#L1439-L1464) [主栏掉落](../../../../raw/current/scripts/components/inventory.lua#L1813-L1821)

## 验证记录

- 源码审阅：2026-12-05，Steam build `26797476`。覆盖原版眼骨与切斯特的引用归属、世界存档 ID 回填、重建映射、后置登记及缺项后的标签补绑；对照普通玩家会话入口。
- 未覆盖：其他伙伴、快照回滚、跨分片，以及多只同标签切斯特时引擎查找结果的顺序。
- 游戏运行：未运行。两实体共同读档与缺目标是源码分支对照。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/network-state/index|网络状态同步与实体生命周期]]。
