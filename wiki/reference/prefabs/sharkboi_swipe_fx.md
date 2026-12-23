---
title: "大霜鲨攻击冰面特效族（sharkboi_swipe_fx）"
created: "2026-10-29"
updated: "2026-12-20"
type: prefab
summary: "查大霜鲨挥击、冰犁、撞冰、拖尾与冰洞的五种特效，区分宿主按池复用、提前回收和独立生成时的移除。"
aliases: ["sharkboi_swipe_fx", "sharkboi_iceplow_fx", "sharkboi_iceimpact_fx", "sharkboi_icetrail_fx", "sharkboi_icehole_fx", "大霜鲨特效", "冰犁特效", "冰面裂纹特效", "sharkboi fx"]
tags: [prefab, fx, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/sharkboi_fx.lua", "stategraphs/SGsharkboi.lua", "prefabs/sharkboi.lua", "prefabs/sharkboi_icespike.lua", "prefabs/crabking_icewall.lua", "tuning.lua", "languages/chinese_s.po", "util/pool.lua", "prefabs/sharkboi_arena_shadow.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 大霜鲨攻击冰面特效族（sharkboi_swipe_fx）

## 快速判断

- [[reference/prefabs/sharkboi|大霜鲨]]的五种冰面表现都显式添加 `FX`、`NOCLICK`，除挥击外另加 `nointerpolate`。工厂不挂战斗组件，攻击由宿主状态图结算。[官方译名](../../../raw/current/scripts/languages/chinese_s.po#L352100-L352102) [注册](../../../raw/current/scripts/prefabs/sharkboi_fx.lua#L262-L266) [宿主结算](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L375-L378)
- 查挥击、冰面拖尾、冰犁和冰洞动画见下表。攻击节奏与判伤见 [[reference/stategraphs/SGsharkboi|大霜鲨状态图]]，会生成实物的另一种排程见 [[reference/prefabs/sharkboi-icespike|双列冰刺]]。
- 每只大霜鲨的主模拟各建六个 `EntityPool`，含五种特效和双列出刺排程。`_SpawnPooledFx` 走 `Get()`，新建时写入 `fx.pool`，复用时调用 `RestartFx()`。[池初始化](../../../raw/current/scripts/prefabs/sharkboi.lua#L671-L707) [状态图取用](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L404-L406) [取用回调](../../../raw/current/scripts/util/pool.lua#L86-L101)
- 有池时，挥击、撞冰、冰洞在 `animover` 回收并保留监听。冰犁、拖尾等定时器切到收尾动画后才挂 `animover`，触发时先解绑再回收。独立生成且无池的五种实体在相应回调中直接移除。[两种回调](../../../raw/current/scripts/prefabs/sharkboi_fx.lua#L18-L33) [冰犁](../../../raw/current/scripts/prefabs/sharkboi_fx.lua#L81-L99) [拖尾](../../../raw/current/scripts/prefabs/sharkboi_fx.lua#L169-L188)

## 注册与构造

五种工厂都在公共段添加 Transform、AnimState 和 Network。`SetPristine` 后仅主模拟继续设置 `persists = false`、重启方法和收尾逻辑。冰犁与拖尾的 `variation` 用字符串记录，初建时抽到 1 会沿用公共段的前摇，回收不清空该字段。[资源分组](../../../raw/current/scripts/prefabs/sharkboi_fx.lua#L1-L14) [冰犁重启](../../../raw/current/scripts/prefabs/sharkboi_fx.lua#L86-L99) [拖尾重启](../../../raw/current/scripts/prefabs/sharkboi_fx.lua#L174-L188)

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `sharkboi_swipe_fx` | 四面向，贴地背景层排序 3，初建与复用播 `atk1`。主模拟可用 `Reverse()` 改播 `atk2` | 挥击挂在宿主上，可提前回收。[工厂与反手](../../../raw/current/scripts/prefabs/sharkboi_fx.lua#L37-L77) |
| `sharkboi_iceplow_fx` | `iceplow{1-2}_pre` 接 `_idle`，主模拟每次抽变体、0.6～1.0 的缩放和水平镜像 | 延迟 `1.35 + math.random() × 0.3` 秒切 `_pst`。[冰犁工厂](../../../raw/current/scripts/prefabs/sharkboi_fx.lua#L81-L129) |
| `sharkboi_iceimpact_fx` | 初建与复用播 `ice_impact`，`FinalOffset` 为 1 | 与冰犁共用动画包。[撞冰工厂](../../../raw/current/scripts/prefabs/sharkboi_fx.lua#L133-L165) |
| `sharkboi_icetrail_fx` | 贴地背景层，`crack{1-3}_pre` 接 `_idle`，2 秒后切 `_pst` | 每次重抽变体，宿主另设置朝向。镜像保留问题见下文。[拖尾工厂](../../../raw/current/scripts/prefabs/sharkboi_fx.lua#L169-L220) |
| `sharkboi_icehole_fx` | 初建与复用播 `icehole_pst`，背景层，未设 `OnGround` | 与拖尾共用动画包。[冰洞工厂](../../../raw/current/scripts/prefabs/sharkboi_fx.lua#L224-L258) |

五注册均无 NAMES 中文条目；标题为已核验效果描述，非官方译名。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 挥击 `attack1/2/3` | 依次在第 12 帧、入态、第 8 帧取用，父挂宿主，前偏 2。第二段反手 | 分别在第 16、4、12 帧调 `DoArcAttack`，偏移 2、半径 3.5、扇形角度 240°。宿主基础伤害 75，对玩家另配 0.5 | [常量与挂接](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L398-L426) [第一段](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L980-L988) [第二段](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1047-L1057) [第三段](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1185-L1193) [伤害值](../../../raw/current/scripts/tuning.lua#L6999) [战斗配置](../../../raw/current/scripts/prefabs/sharkboi.lua#L849-L853) |
| 冰犁 `torpedo` | 攻击与下沉检查后仍在冲锋才推进计数。`icedelay` 从 0 起，触发后重设为 3，首次及此后每 4 次更新请求两侧 ±2 的冰犁，另请求一次拖尾 | 先查宿主位置，能通过 `IsIceAtXZ` 才加侧向偏移。陆地也能通过 | [地面判定](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L21-L29) [冰犁落点](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L428-L438) [两路计数](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1440-L1476) |
| 拖尾 `torpedo` 与鳍态 | `traildelay` 从 0 起，触发后重设为 2，首次及此后每 3 次更新请求一次。与冰犁附带的拖尾可在同次更新相遇 | 地面有效时取拖尾并复制朝向，裸海面改为随机一种 `ocean_splash_med` 水花，其他无效位置跳过。鳍态起步和循环也用这组方法 | [落点与水花](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L448-L458) [计数](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1463-L1476) [起步](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2176-L2180) [循环](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2218-L2229) |
| 撞冰 | `dive_jump_pre` 和 `spawn_from_ice` 第 3 帧，以及 `dive_dig_pre`、`dive_dig_stun` 入态 | 可按指定坐标或宿主位置取用 | [取用](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L440-L446) [跃出](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1810-L1822) [出冰](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L848-L858) [入水](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1921-L1927) [眩晕](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2065-L2077) |
| 冰洞 | `dive_jump` 仅非 `fastdig` 时生成，`dive_dig_stun` 也生成 | `dive_dig_pst` 入态取冰洞并暂停，正常第 10 帧恢复，提前离态仍有引用也会恢复 | [取用](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L460-L468) [跳跃](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1854-L1861) [暂停与恢复](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2014-L2061) [眩晕](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L2068-L2075) |
| 依赖声明 | sharkboi prefab 依赖表声明五注册名 | 声明保证资源加载，不代表即时生成 | [依赖表](../../../raw/current/scripts/prefabs/sharkboi.lua#L13-L19) |
| 资源复用 | [[reference/prefabs/sharkboi-icespike|鲨鱼冰刺]]、帝王蟹冰墙和竞技场暗影借用冰犁的 build 与前摇 | 都在自身实体上换动画 | [冰刺](../../../raw/current/scripts/prefabs/sharkboi_icespike.lua#L188-L191) [冰墙](../../../raw/current/scripts/prefabs/crabking_icewall.lua#L41-L45) [暗影](../../../raw/current/scripts/prefabs/sharkboi_arena_shadow.lua#L93-L106) |

## 典型接入

给冲刺生物复用这套表现时，主模拟先按注册名建池，再装状态图。取用时挂父或定位，回收时 `EntityPool` 令实体离场、停跟随并解除父挂接。重新取用时恢复有效实体、清位置历史并重启表现。只拦截 `SpawnPrefab` 或 `onremove` 会漏掉复用。[宿主建池](../../../raw/current/scripts/prefabs/sharkboi.lua#L675-L707) [初始化](../../../raw/current/scripts/prefabs/sharkboi.lua#L814) [装图](../../../raw/current/scripts/prefabs/sharkboi.lua#L871-L873) [池的取还](../../../raw/current/scripts/util/pool.lua#L154-L183)

## 常见陷阱与限制

- **挥击回收时机**。前两击离态调用 `KillSwipeFX`，有效且有池时可提前回收，回收回调只清掉与该对象相同的状态引用。第三击离态仅清速，挥击自身仍可在动画结束时回收。[回收方法](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L418-L426) [第一击](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1008) [第二击](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1077) [第三击](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L1214-L1217) [引用检查](../../../raw/current/scripts/prefabs/sharkboi.lua#L697-L702)
- **拖尾复用可能保留镜像**。只有随机值小于 0.5 才设置 `SetScale(-1, 1)`，另一支未重置缩放。不能据此断言每次最终画面有一半镜像。冰犁每次都写两轴缩放。[拖尾重启](../../../raw/current/scripts/prefabs/sharkboi_fx.lua#L174-L188) [冰犁重启](../../../raw/current/scripts/prefabs/sharkboi_fx.lua#L86-L99)
- **边界：icehole 不贴地**：源码注释明确 NOT ground oriented（保留立体感），复用时别照抄背景层参数加 OnGround。[注释](../../../raw/current/scripts/prefabs/sharkboi_fx.lua#L244)
- **定时收尾与宿主移除分开**。冰犁和拖尾在 `RestartFx` 各排一次定时任务，没有先取消旧任务。不要对仍在播放的实体重复重启。宿主移除时 `Clear()` 遍历已归池的对象，不能据此断言借出的特效全部移除。[宿主清理](../../../raw/current/scripts/prefabs/sharkboi.lua#L665-L669) [挂接](../../../raw/current/scripts/prefabs/sharkboi.lua#L889) [清池](../../../raw/current/scripts/util/pool.lua#L131-L138) [实体移除](../../../raw/current/scripts/util/pool.lua#L185-L188)

## 验证记录

- 源码审阅：2026-10-30，Steam buildid 26230496；209 行工厂全文（五工厂全生命周期）、SGsharkboi 三连击／鱼雷／入水出土全生成点、宿主依赖表与 combat 设值、冰刺与冰墙资源复用、tuning 数值、译名检索已核验；动画 `_idle` 段实际是否重复、冰洞 Pause 的客户端表现未核验。
- 游戏运行：未运行。
- 结构检查：validate_page、validate_source_links --strict、label-check 通过（结果见本批交付报告）。

返回 [[index/reference/prefabs/fx-creature-index|生物、Boss 与遭遇演出]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-2）。
- 2026-11-08 build 26474873：本页随版本迁移升版（锚点迁移 1 处），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-11）。

- 2026-12-20 按 Steam buildid 27519578 核对。五种特效有池归还、无池移除。前两击可提前归还，鱼雷两路每 4 和 3 次连续更新触发，裸海面拖尾改水花。拖尾复用可能保留镜像。仅静态核对，未实机测试。
