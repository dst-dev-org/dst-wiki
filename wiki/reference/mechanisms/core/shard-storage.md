---
title: 分片存档索引、死亡记录与本地键值
created: 2026-12-12
updated: 2026-12-20
type: mechanism
summary: 区分前端槽位与单分片索引，追踪旧档转换、死亡记录截断、账户键值合并及各自的持久化格式。
aliases: [ShardSaveGameIndex, ShardGameIndex, PlayerDeaths, Morgue, TheGenericKV, util/savedata, fileutil, json.encode]
tags: [mechanism, data, server-client, network]
dst_build: "steam-buildid:27519578"
sources:
  - shardsaveindex.lua
  - shardindex.lua
  - saveindex.lua
  - savefileupgrades.lua
  - gamelogic.lua
  - main.lua
  - mainfunctions.lua
  - prefabs/world.lua
  - widgets/redux/worldcustomizationtab.lua
  - screens/redux/servercreationscreen.lua
  - dumper.lua
  - util.lua
  - json.lua
  - playerdeaths.lua
  - prefabs/player_common_extensions.lua
  - prefabs/player_classified.lua
  - screens/redux/panels/obituariespanel.lua
  - generickv.lua
  - networkclientrpc.lua
  - prefabs/skilltree_defs.lua
  - screens/redux/multiplayermainscreen.lua
  - util/savedata.lua
  - fileutil.lua
reliability: verified
validation: source-reviewed
status: active
---

# 分片存档索引、死亡记录与本地键值

## 快速判断

- **职责与适用**　前端列世界用 `ShardSaveGameIndex`，运行时单分片用 `ShardGameIndex`。`Morgue` 和 `TheGenericKV` 有各自的存储名和加载入口。[对象初始化](../../../../raw/current/scripts/gamelogic.lua#L1260-L1274) · [账户数据加载](../../../../raw/current/scripts/main.lua#L427-L429)
- **优先使用**　查某层生成选项要传槽号和分片名。查服务器配置先看 Master。实体随世界或玩家保存的路径另见 [[reference/mechanisms/network-state/axe-durability-save-load|物品耐久的存读档实例]]。[槽位读取](../../../../raw/current/scripts/shardsaveindex.lua#L296-L327)
- **重要副作用**　前端成功读取总索引后会检查旧档重试条件并调用保存。死亡记录在脏标记为真时保存并原地排序，超过 40 行时删到剩 39 行。[转换后保存](../../../../raw/current/scripts/shardsaveindex.lua#L93-L103) · [死亡记录截断](../../../../raw/current/scripts/playerdeaths.lua#L59-L69)
- **修改边界**　分片索引使用 Lua 数据，死亡记录和账户键值使用游戏内部 JSON。`GenericKV` 源码特别提示模组另选存储方式。[索引写入](../../../../raw/current/scripts/shardsaveindex.lua#L36-L49) · [键值模块说明](../../../../raw/current/scripts/generickv.lua#L1-L4)

## 关键接口

### 先分清存储名和有效负载

| 存储名 | 写入内容与入口 | 读取条件 |
|---|---|---|
| `shardsaveindex` | 初始版本 1。总表由 `DataDumper` 序列化 `version` 和可选 `failed_slot_conversions`，编码参数为 `false`。[定义](../../../../raw/current/scripts/shardsaveindex.lua#L1-L15) · [保存](../../../../raw/current/scripts/shardsaveindex.lua#L36-L49) | 正常加载要求 `RunInSandbox` 成功、字符串非空且结果为表。`slots` 从 `TheSim:GetSaveFiles()` 重取，`slot_cache` 按需构造。[加载](../../../../raw/current/scripts/shardsaveindex.lua#L126-L153) · [缓存](../../../../raw/current/scripts/shardsaveindex.lua#L21-L33) |
| `shardindex` | 初始版本 5。序列化 `world`、`server`、`session_id`、`enabled_mods` 和 `version`。同时有槽号和分片名则写集群槽内，否则写本进程的持久字符串，编码参数均为 `false`。[定义与保存](../../../../raw/current/scripts/shardindex.lua#L1-L35) | 读到有效 Lua 表后恢复上述字段，按版本进入单分片升级逻辑。[恢复](../../../../raw/current/scripts/shardindex.lua#L98-L128) |
| `morgue`，开发分支用 `morgue_dev` | `json.encode` 直接编码死亡行数组，传 `ENCODE_SAVES` 给 `SavePersistentString`。[名称与写入](../../../../raw/current/scripts/playerdeaths.lua#L54-L69) | `Load` 交给 `Set` 判断字符串，空或缺失时回调 `false`，正常解码后排序并清 `dirty`。[读回](../../../../raw/current/scripts/playerdeaths.lua#L77-L105) |
| `generickv` | JSON 外层是含 `kvs` 字段的表，`SetPersistentString` 的编码参数为 `false`。[写入](../../../../raw/current/scripts/generickv.lua#L36-L41) | `Load` 先清空 `kvs`，读取成功且数据非 nil 时用 `pcall` 解码，成功并取得真值时取其 `kvs`，标记 `loaded`。[读回](../../../../raw/current/scripts/generickv.lua#L45-L56) |

两类索引都给 `DataDumper` 传空变量名参数 `nil`，生成带 `return` 的 Lua 数据。`RunInSandbox` 经 `loadstring` 加载。这里讨论的是传给持久化接口的内容，不推定磁盘压缩或平台封装。[生成表达式](../../../../raw/current/scripts/dumper.lua#L252-L269) · [非快速路径](../../../../raw/current/scripts/dumper.lua#L287-L292) · [还原入口](../../../../raw/current/scripts/util.lua#L799-L803)

`json.encode` 对纯正整数键、值可编码的普通表按最大下标遍历，空表编码为 `[]`，稀疏数组中间的空位编码为 `null`。对象分支检查键和值是否可编码。游戏内部字符串会转义单引号，`encode_compliant` 的字符串分支跳过这一步。上述两份 JSON 记录都调用普通 `encode`，读回走 `decode`。[分派与数组输出](../../../../raw/current/scripts/json.lua#L97-L134) · [数组判定](../../../../raw/current/scripts/json.lua#L495-L511) · [内部转义](../../../../raw/current/scripts/json.lua#L477-L484) · [另一编码入口](../../../../raw/current/scripts/json.lua#L150-L173) · [解码入口](../../../../raw/current/scripts/json.lua#L222-L249)

## 关键流程

### 槽位存在、分片有效与世界非空分别判断

1. 启动时按回调依次加载 Profile、旧 `SaveGameIndex`、`ShardSaveGameIndex`、`ShardGameIndex`。总索引在非前端设置 `invalid` 后直接回调返回，其 `Save` 也受此标志约束。[启动次序](../../../../raw/current/scripts/gamelogic.lua#L1287-L1293) · [前端门](../../../../raw/current/scripts/shardsaveindex.lua#L168-L180) · [保存门](../../../../raw/current/scripts/shardsaveindex.lua#L36-L49)
2. 单分片 `Load` 在专服读本进程 `shardindex`，以槽号 0、分片名 `nil` 进入 `OnLoad`。客户端托管且有 `Settings.save_slot` 时走对应槽的 Master。两条路径都不适用时，`Load` 直接设 `invalid = true`，跳过读取。`IsValid()` 另取 `valid` 字段，由加载结果或新建路径设置。成功加载时索引的 `ismaster` 比较分片名是否等于 `"Master"`。判断运行中的世界是否主分片要看 `TheWorld.ismastershard`，它要求主模拟且 `TheShard:IsSecondary()` 为假。[分流](../../../../raw/current/scripts/shardindex.lua#L166-L193) · [有效性读取](../../../../raw/current/scripts/shardindex.lua#L572-L573) · [索引标记](../../../../raw/current/scripts/shardindex.lua#L103-L108) · [世界标记](../../../../raw/current/scripts/prefabs/world.lua#L426-L431)
3. `GetShardIndex(slot, shard, create_if_missing)` 未命中缓存时先尝试读取。允许创建且读取后无效时才新建，只缓存 `IsValid()` 为真的对象。新对象标为有效且脏，但还没有会话号。`IsSlotEmpty` 先查槽位登记，再查 Master，缺索引或会话号为空都算空。`slots[slot] == true` 才表示多层，值为 `false` 仍可表示已登记的单层世界。[按需读取](../../../../raw/current/scripts/shardsaveindex.lua#L21-L33) · [新建](../../../../raw/current/scripts/shardindex.lua#L258-L268) · [空槽与多层](../../../../raw/current/scripts/shardsaveindex.lua#L237-L249) · [会话判断](../../../../raw/current/scripts/shardindex.lua#L572-L578)
4. 已有非空槽时，`GetSlotServerData` 固定读 Master，`GetSlotGenOptions` 和 `GetSlotSession` 按传入分片取值。世界定制页以位置索引 1 选 Master，其他选 Caves。服务器模组配置在空槽可取暂存表，非空槽走 Master，单分片访问器在非主索引返回空表。创建服务器界面将其序列化到 `cluster_info.mods_config`。[取值分工](../../../../raw/current/scripts/shardsaveindex.lua#L296-L327) · [定制页](../../../../raw/current/scripts/widgets/redux/worldcustomizationtab.lua#L642-L647) · [空槽缓存](../../../../raw/current/scripts/shardsaveindex.lua#L581-L584) · [单分片访问器](../../../../raw/current/scripts/shardindex.lua#L580-L598) · [开服配置](../../../../raw/current/scripts/screens/redux/servercreationscreen.lua#L324-L338)
5. 总索引保存时遍历各槽已缓存的 Master 和 Caves，逐个调用 `Save()`，然后写总表。单分片实际写入要求 `invalid` 不为真，且 `isdirty` 或 `TheNet:GetIsServer()` 为真。总表回调传给最后的总表写入，不能当作所有分片都已写入成功的凭据。[缓存遍历](../../../../raw/current/scripts/shardsaveindex.lua#L36-L49) · [实际写入条件](../../../../raw/current/scripts/shardindex.lua#L19-L39)

### 哪些旧档会转换

这里的版本属于存档格式。主菜单的版本号和模组发布标识另见 [[reference/mechanisms/core/configuration-versioning|平台配置、发布版本与错误反馈]]。

- **总表能正常读出**时，版本不符会调升级函数，但此版总表的 V1 → V2 分支仍在注释中。加载后有失败记录且旧索引来自文件时重试槽位转换。再逐槽检查旧路径，单层且带 `use_legacy_session_path` 的槽有会话号并复制成功才清标志、标脏 Master，最后调总表保存。[升级函数](../../../../raw/current/scripts/shardsaveindex.lua#L53-L63) · [加载分支](../../../../raw/current/scripts/shardsaveindex.lua#L133-L153) · [重试与保存](../../../../raw/current/scripts/shardsaveindex.lua#L66-L103)
- **总表未进入正常加载分支**时，非专服、在前端且旧索引来自文件才调用整表转换。单层尝试创建路径，失败记录槽号。多层分别读 Master 与 Caves 的旧集群槽，取各自旧索引的第 1 槽，分别转换，两边都赋原槽模组数据。其余非专服分支重取槽位并保存。[回退入口](../../../../raw/current/scripts/shardsaveindex.lua#L154-L164) · [单双层分支](../../../../raw/current/scripts/savefileupgrades.lua#L439-L472) · [遍历槽位](../../../../raw/current/scripts/savefileupgrades.lua#L476-L487)
- **单分片未读到有效表**时，`OnLoad` 在非专服清空数据并置 `valid = false`。专服仍置 `valid = true`、`isdirty = true`。若 `SaveGameIndex` 存在且 `loaded_from_file` 为真，按旧索引的 `current_slot` 调用单槽转换，再调用 `Save()`。否则初始化空数据，保留空会话号。[有效表条件](../../../../raw/current/scripts/shardindex.lua#L98-L108) · [专服与非专服回退](../../../../raw/current/scripts/shardindex.lua#L130-L158) · [旧索引加载标记](../../../../raw/current/scripts/saveindex.lua#L264-L272)
- **单槽转换**要求旧槽存在且 `SaveIndex:IsSlotEmpty` 为假，才复制第一层世界选项、服务器数据、会话号和模组数据。旧槽判空检查会话号是否为 `nil`，空字符串也能通过这道门。不符合复制条件则清除 `isdirty`，后续能否写入仍取决于上述保存条件。复制成功后，`ConvertSaveSlotToShardIndex` 先将 `use_legacy_session_path` 设为 `not use_cluster_path or nil`，再删除旧键 `use_cluster_path`。若为专服，或全局 `SaveGameIndex:IsSlotMultiLevel(slot)` 返回真，就清除新标志。多层转换时，Master 和 Caves 分别从各自的旧索引取数据，两次传给转换函数的 `slot` 都是 1，因此非专服在这里查的是全局旧索引的第 1 槽，即使外层集群槽号不同。[旧槽判空与多层判断](../../../../raw/current/scripts/saveindex.lua#L489-L498) · [复制与路径标志](../../../../raw/current/scripts/savefileupgrades.lua#L420-L436) · [多层传参](../../../../raw/current/scripts/savefileupgrades.lua#L463-L471) · [写入门](../../../../raw/current/scripts/shardindex.lua#L19-L35)
- **单分片版本升级**有独立的连续判断。例如从 4 升到 5 时，旧 `wilderness` 与 `endless` 分支应用玩法覆盖，保留相应 `playstyle`，将 `game_mode` 调整为 `survival`，最后更新版本并标脏。[升级调度](../../../../raw/current/scripts/shardindex.lua#L71-L92) · [具体转换](../../../../raw/current/scripts/savefileupgrades.lua#L337-L365)

## 典型接入

### 死亡记录为何没有出现在讣告里

主模拟的 `AddMorgueRecord` 通过 classified 更新 PK 标志和死因，`morguedirty` 绑在布尔变量上。例如进入幽灵的处理分支遇到 `loading_ghost` 会跳过新增记录。两端都注册公共监听，实际进入 `Morgue:OnDeath` 还要求父玩家有 HUD 且模式的 `no_morgue_record` 不为真。[幽灵分支](../../../../raw/current/scripts/prefabs/player_common_extensions.lua#L738-L745) · [变量和分端](../../../../raw/current/scripts/prefabs/player_classified.lua#L1653-L1676) · [写入](../../../../raw/current/scripts/prefabs/player_classified.lua#L189-L192) · [强制脏标记](../../../../raw/current/scripts/prefabs/player_classified.lua#L16-L19) · [事件绑定](../../../../raw/current/scripts/prefabs/player_classified.lua#L1265) · [两端注册](../../../../raw/current/scripts/prefabs/player_classified.lua#L1277-L1294) · [记录条件与字段](../../../../raw/current/scripts/prefabs/player_classified.lua#L1128-L1139)

该行含角色、死因、玩家年龄、世界、服务器和日期等字段。插入后立即标脏并保存，默认按 `days_survived` 降序，缺值按 1。恰好 40 行不裁剪，超过 40 行时从末行倒删到第 40 行，包含第 40 行。因而新记录若生存时间短，可能在这次保存时便被剔除。讣告面板通过 `GetRows` 取得当前表。[排序依据](../../../../raw/current/scripts/playerdeaths.lua#L1-L6) · [插入与取表](../../../../raw/current/scripts/playerdeaths.lua#L16-L36) · [排序执行](../../../../raw/current/scripts/playerdeaths.lua#L39-L49) · [倒删与写出](../../../../raw/current/scripts/playerdeaths.lua#L59-L69) · [面板读取](../../../../raw/current/scripts/screens/redux/panels/obituariespanel.lua#L39-L46)

### 为什么账户计数按字符串比较

`main` 直接把 `require("generickv")` 的返回值赋给 `TheGenericKV`，调用 `Load` 后开启 `save_enabled`。`SetKV` 对相同值直接返回真。值变化时要求字符串，先置脏，未启用保存时返回假且不更新表。启用后非专服还会通知 `TheInventory`，随后改本地表并强制保存。客户端成就 RPC 写 `"1"`，计数路径读回转数字、检查上限、加一再转字符串。技能锁在非只读分支比较字符串 `"1"`。[启动](../../../../raw/current/scripts/main.lua#L427-L429) · [写入和保存](../../../../raw/current/scripts/generickv.lua#L12-L41) · [RPC](../../../../raw/current/scripts/networkclientrpc.lua#L1500-L1511) · [技能锁](../../../../raw/current/scripts/prefabs/skilltree_defs.lua#L165-L170)

多人主界面会重试 `ApplyOnlineProfileData`。尚未同步、库存已下载，且支持离线皮肤或当前满足在线条件时才进入合并。双方都有同一键但值不同时，以转小写后的 `stringidsorter` 结果选值，并标记冲突合并。仅缓存有的键补入本地，仅本地有的键在非专服回写库存。末尾置 `synced`，未加载过或发生冲突合并才强制保存。仅补入缺键本身不会置 `merged`。界面还会把 `dlcs_seen` 作为一层额外的 JSON 字符串读写。[合并与落盘条件](../../../../raw/current/scripts/generickv.lua#L61-L103) · [界面重试与读取](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L1287-L1301) · [更新记录](../../../../raw/current/scripts/screens/redux/multiplayermainscreen.lua#L1330-L1334)

## 常见陷阱与限制

- **回调参数取决于入口。** 死亡记录未脏时直接回调 `true`。脏时走 `SavePersistentString`，有前端时该包装只在隐藏保存提示后调用无参回调。不要统一把首参当成功标志。[记录分支](../../../../raw/current/scripts/playerdeaths.lua#L59-L73) · [前端包装](../../../../raw/current/scripts/mainfunctions.lua#L44-L55)
- **删除列表不能证明文件已删除。** `CheckFiles` 回传文件名到存在状态的映射，`EraseFiles` 回传整体结果和按成功处理的名称列表。非 PS4 分支发现文件不存在时直接调用 `onerased(true, v)`，该名称会入列。文件存在时以及 PS4 直接请求擦除时，调用全局 `ErasePersistentString`。若有 `TheFrontEnd`，包装函数隐藏提示后无参调用回调，`onerased` 收到的成功标志为 `nil`，整体结果置为 `false`，该次名称不入列。无前端时原回调直接传给引擎。待完成表按文件名去重，发请求却遍历原列表，重复名称可能使回调提前或重复触发。[检查](../../../../raw/current/scripts/fileutil.lua#L54-L82) · [请求分流](../../../../raw/current/scripts/fileutil.lua#L34-L45) · [删除包装](../../../../raw/current/scripts/mainfunctions.lua#L59-L70) · [汇总结果](../../../../raw/current/scripts/fileutil.lua#L12-L29)
- **通用 SaveData 有独立的脏标记。** 文件名非空，dev 分支加 `_dev`。`SetValue` 按不等比较，原地改嵌套表后再交回同一引用不会触发置脏。脏时用 `DataDumper` 快速模式和 `ENCODE_SAVES`，成功回调才清脏。读回须非空、沙箱执行成功且结果非 nil。`Erase` 先重置内存再查文件。[构造和写值](../../../../raw/current/scripts/util/savedata.lua#L3-L25) · [保存与加载](../../../../raw/current/scripts/util/savedata.lua#L28-L70) · [清除顺序](../../../../raw/current/scripts/util/savedata.lua#L75-L95)
- 检索本版 scripts 全部 Lua 的 `EraseFiles`、`CheckFiles`、`SaveData`、`util/savedata`、`util.savedata` 和独立 `savedata` 模块字面量，见 [主脚本加载 fileutil](../../../../raw/current/scripts/main.lua#L239)，未见两函数的外部直接调用或 [SaveData 返回类](../../../../raw/current/scripts/util/savedata.lua#L109) 的直接导入。不能由通用工具的行为推断上面各存储都经过该工具。

## 验证记录

- 源码审阅覆盖 Steam build 26797476 的前端与分片索引、旧档转换分支、死亡记录、账户键值、JSON 与两个通用工具的调用边界。
- 未核引擎持久化与回调调度、云端实际同步结果、动态模块名及全部旧档升级组合。
- 未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/core/index|核心系统与工具]]。
