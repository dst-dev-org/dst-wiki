---
title: "池塘与绿洲湖"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "地表蛙塘、蚊塘、洞穴池塘和绿洲湖的布点、取水与钓获。查池边植物与水藻的宿主生成、地表冻融、洞穴酸化采硝石，以及绿洲沙暴充湖与湿袋。"
aliases: ["pond", "pond_mos", "pond_cave", "oasislake", "marsh_plant", "pond_algae", "植物", "池边植物", "水藻", "池塘", "青蛙池塘", "蚊子池塘", "洞穴池塘", "池塘取水", "池塘钓鱼", "池塘结冰", "酸化池塘", "硝石堆", "湖泊", "绿洲湖", "绿洲钓鱼", "绿洲湖干涸", "绿洲湿袋"]
tags: [prefab, worldgen, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/pond.lua", "prefabs/oasislake.lua", "prefabs/bundle.lua", "prefabs/marsh_plant.lua", "map/forest_map.lua", "map/customize.lua", "map/rooms/forest/terrain_forest.lua", "map/rooms/forest/terrain_marsh.lua", "map/rooms/cave/ruins.lua", "map/static_layouts/oasis.lua", "components/childspawner.lua", "worldsettingsutil.lua", "worldsettings_overrides.lua", "components/acidlevel.lua", "components/workable.lua", "components/fishable.lua", "components/fishingrod.lua", "components/watersource.lua", "components/fillable.lua", "components/sandstorms.lua", "actions.lua", "componentactions.lua", "entityscript.lua", "simutil.lua", "tuning.lua", "languages/chinese_s.po", "standardcomponents.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 池塘与绿洲湖

## 快速判断

- [[reference/prefabs/frog#生成裂隙与掉物|青蛙]]池塘和蚊子池塘共用积雪冻融，钓淡水鱼。洞穴池塘常态钓活鳗鱼，酸化饱和后可采硝石并暂停取水、钓鱼。[地表鱼群](../../../raw/current/scripts/prefabs/pond.lua#L327-L335)、[蛙塘](../../../raw/current/scripts/prefabs/pond.lua#L361-L367)、[冻融](../../../raw/current/scripts/prefabs/pond.lua#L145-L186)、[酸化](../../../raw/current/scripts/prefabs/pond.lua#L398-L426)、[洞穴鱼群](../../../raw/current/scripts/prefabs/pond.lua#L480)
- 绿洲湖监听沙尘暴开关，湖面有阻挡时延迟充水。充水可取水，钓获在起皱的包裹与淡水鱼之间抽选。[充水](../../../raw/current/scripts/prefabs/oasislake.lua#L112-L142)、[开关](../../../raw/current/scripts/prefabs/oasislake.lua#L145-L182)、[钓获](../../../raw/current/scripts/prefabs/oasislake.lua#L195-L197)
- 查[取水与钓鱼](#取水与钓鱼)、[地表池塘的冻融与子体](#地表池塘的冻融与子体)、[洞穴池塘的酸化与采掘](#洞穴池塘的酸化与采掘)或[绿洲湖的充水与干涸](#绿洲湖的充水与干涸)。钓获物后续见 [[reference/prefabs/freshwater-fish]] 与 [[reference/prefabs/bundle]]。

## 注册与构造

| 注册 | 简中名与变体 | 工厂与布点 |
|---|---|---|
| `pond` | 池塘，[[reference/prefabs/frog#生成裂隙与掉物|青蛙]]变体 | `pondfrog` → `commonfn("")`。地表 `ponds` 选项包含此注册，森林房间可加权放置。[注册](../../../raw/current/scripts/prefabs/pond.lua#L508)、[工厂](../../../raw/current/scripts/prefabs/pond.lua#L340-L371)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L349935-L349937)、[森林例](../../../raw/current/scripts/map/rooms/forest/terrain_forest.lua#L21) |
| `pond_mos` | 池塘，蚊子变体 | `pondmos` → `commonfn("_mos")`。同属地表 `ponds`，沼泽房间可加权放置。[注册](../../../raw/current/scripts/prefabs/pond.lua#L509)、[工厂](../../../raw/current/scripts/prefabs/pond.lua#L304-L337)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L349960-L349962)、[沼泽例](../../../raw/current/scripts/map/rooms/forest/terrain_marsh.lua#L47) |
| `pond_cave` | 池塘。采掘可用时显示硝石堆 | `pondcave` → `commonfn("_cave")`。洞穴遗迹房间有该注册的加权布点。[注册](../../../raw/current/scripts/prefabs/pond.lua#L510)、[工厂与显示名](../../../raw/current/scripts/prefabs/pond.lua#L465-L501)、[常态译名](../../../raw/current/scripts/languages/chinese_s.po#L349955-L349957)、[硝石堆译名](../../../raw/current/scripts/languages/chinese_s.po#L348985-L348987)、[遗迹例](../../../raw/current/scripts/map/rooms/cave/ruins.lua#L25) |
| `oasislake` | 湖泊，通常称绿洲湖 | 独立工厂。绿洲静态布局安放 `oasislake`。[注册](../../../raw/current/scripts/prefabs/oasislake.lua#L274)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L349025-L349027)、[静态布局](../../../raw/current/scripts/map/static_layouts/oasis.lua#L89) |
| `marsh_plant` | 植物 | 地表蛙塘与蚊塘的附属实体。`fn("marsh_plant", "marsh_plant")`。[注册](../../../raw/current/scripts/prefabs/marsh_plant.lua#L37)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L347845-L347847) |
| `pond_algae` | 水藻 | 洞穴塘的附属实体。`fn("pond_rock", "pond_plant_cave")`。[注册](../../../raw/current/scripts/prefabs/marsh_plant.lua#L38)、[译名](../../../raw/current/scripts/languages/chinese_s.po#L349950-L349952) |

地表 `ponds` 世界生成项映射蛙塘和蚊塘。表中房间条目只说明布点来源。三种池塘在公共端先建联网实体、贴地动画、地图图标和池塘物理，附 `pond`、`watersource` 等标签，主模拟挂水源、鱼群、子体与存档接线。绿洲湖公共端有 `allow_casting`，另以自己的碰撞体和动画构造，主模拟注册 `oasis` 及天气监听。[设置](../../../raw/current/scripts/map/customize.lua#L387)、[映射](../../../raw/current/scripts/map/forest_map.lua#L185)、[池塘构造](../../../raw/current/scripts/prefabs/pond.lua#L214-L275)、[湖公共端](../../../raw/current/scripts/prefabs/oasislake.lua#L199-L242)、[湖主模拟](../../../raw/current/scripts/prefabs/oasislake.lua#L244-L269)

## 取水与钓鱼

- 取水工具的普通 `FILL` 候选查水体的 `watersource` 标签，动作执行把水体交给工具的 `fillable:Fill`。池塘与湖通过 `watersource.available` 加减标签。水源的 `Use` 只调用已设置的回调，这些工厂没有给水体加取水次数计数；工具的实际结果由其 fill 回调或替换物品规则决定。[候选](../../../raw/current/scripts/componentactions.lua#L1266-L1270)、[动作](../../../raw/current/scripts/actions.lua#L2127-L2148)、[交给工具](../../../raw/current/scripts/actions.lua#L2162-L2165)、[水源标签与 Use](../../../raw/current/scripts/components/watersource.lua#L1-L36)、[工具执行](../../../raw/current/scripts/components/fillable.lua#L28-L44)
- 淡水竿的普通 `FISH`／`REEL` 候选查 `fishable` 标签。冰封、酸化或干涸时，宿主调用 `Freeze()` 移掉该标签。该调用只写冻结状态，不清库存或刷新任务。鱼竿等咬钩时按鱼量占比算延时，余量为 0 时不排咬钩。上钩生成产物且仍有余量时扣 1 份，杆收走中钩物后由鱼群安排补充。[候选](../../../raw/current/scripts/componentactions.lua#L1272-L1280)、[冻结与刷新](../../../raw/current/scripts/components/fishable.lua#L113-L128)、[标签](../../../raw/current/scripts/components/fishable.lua#L1-L7)、[咬钩等待](../../../raw/current/scripts/components/fishingrod.lua#L112-L123)、[生成与扣量](../../../raw/current/scripts/components/fishable.lua#L58-L79)、[收竿扣留](../../../raw/current/scripts/components/fishingrod.lua#L166-L170)、[收走与补充](../../../raw/current/scripts/components/fishable.lua#L92-L110)
- 三种池塘沿用初始 10、上限 10。移出鱼后每 100 秒补一份直到上限。蛙塘与蚊塘产 `pondfish`，洞穴池塘产 `pondeel`。绿洲湖只覆写上限为 15，构造的初始余量仍是 10，补充间隔 90 秒。它用 `TryLuckRoll` 的 0.6 基率抽 `wetpouch`，未中为 `pondfish`；钓获包裹也消耗同一份鱼量。[组件默认](../../../raw/current/scripts/components/fishable.lua#L9-L18)、[补量](../../../raw/current/scripts/components/fishable.lua#L45-L56)、[池塘间隔](../../../raw/current/scripts/prefabs/pond.lua#L264-L265)、[池塘鱼种](../../../raw/current/scripts/prefabs/pond.lua#L329)、[蛙塘鱼种](../../../raw/current/scripts/prefabs/pond.lua#L363)、[洞穴鱼种](../../../raw/current/scripts/prefabs/pond.lua#L480)、[湖配置](../../../raw/current/scripts/prefabs/oasislake.lua#L246-L249)、[湖钓获分支](../../../raw/current/scripts/prefabs/oasislake.lua#L195-L197)、[时间基准](../../../raw/current/scripts/tuning.lua#L19-L27)、[池塘常量](../../../raw/current/scripts/tuning.lua#L1147)、[绿洲常量](../../../raw/current/scripts/tuning.lua#L3370-L3371)、[包裹基率](../../../raw/current/scripts/tuning.lua#L9417)

## 地表池塘的冻融与子体

- 蛙塘监听白天，蚊塘监听非白天，切到不合时段时停放并召回在外子体。匹配时段的回调仅在非冬季请求开启。常规配置的子体容量为随机 3～4，放出与补充的基准间隔分别为 `day_time/4` 与 `day_time/2`（75／150 秒）。世界设置可改间隔、容量或禁用放出与补充。子体计时和鱼群补充是两条路径。[相位与召回](../../../raw/current/scripts/prefabs/pond.lua#L278-L301)、[蚊塘](../../../raw/current/scripts/prefabs/pond.lua#L313-L335)、[蛙塘](../../../raw/current/scripts/prefabs/pond.lua#L347-L369)、[常量](../../../raw/current/scripts/tuning.lua#L1138-L1147)、[基准](../../../raw/current/scripts/tuning.lua#L19-L27)、[蛙设置](../../../raw/current/scripts/worldsettings_overrides.lua#L1842-L1865)、[蚊设置](../../../raw/current/scripts/worldsettings_overrides.lua#L1931-L1954)、[接外部计时](../../../raw/current/scripts/worldsettingsutil.lua#L87-L122)
- `snowlevel > 0.02` 进入冻结，停放动物、关钓鱼与取水、切换碰撞、清掉池边附属植株并挂滑脚目标。回到不高于 0.02 时反向切换、恢复植株与水源。解冻回调会直接请求 `StartSpawning()`，相位回调有自己的门禁。[冻结及解冻](../../../raw/current/scripts/prefabs/pond.lua#L145-L186)、[相位回调](../../../raw/current/scripts/prefabs/pond.lua#L287-L301)
- 冻结会清除池边实体与布局偏移，解冻重新抽点。见[池边植物与水藻](#池边植物与水藻)。[生成与清理](../../../raw/current/scripts/prefabs/pond.lua#L84-L134)

## 池边植物与水藻

- 两种植株共用联网工厂，循环播 `idle` 并加 `plant` 标签。主模拟挂 `inspectable`、中型可燃、小型传播与 `MakeHauntableIgnite`，没有可采摘组件。该版本的作祟 helper 仍挂 `hauntable`，回调固定返回假，不点火。[工厂与注册](../../../raw/current/scripts/prefabs/marsh_plant.lua#L7-L38)、[可燃](../../../raw/current/scripts/standardcomponents.lua#L178-L188)、[传播](../../../raw/current/scripts/standardcomponents.lua#L202-L215)、[作祟](../../../raw/current/scripts/standardcomponents.lua#L1121-L1125)、[_hauntempty](../../../raw/current/scripts/standardcomponents.lua#L1060-L1062)
- 蚊塘和蛙塘设 `planttype = "marsh_plant"`，延时初始化时用当前积雪决定是否生成；洞穴塘设 `planttype = "pond_algae"`，构造完直接排一次延时生成。宿主对有效偏移调用 `SpawnPrefab(inst.planttype)`，生成成功才设置引擎父级、局部位置和 `persists = false` 并记录实体引用。没有存档布局时抽 2～4 组偏移。池塘保存布局偏移，读档在生成任务仍待执行且没有布局时恢复；地表冻融清掉实体和偏移后再抽。[蚊塘](../../../raw/current/scripts/prefabs/pond.lua#L331-L333)、[蛙塘](../../../raw/current/scripts/prefabs/pond.lua#L365-L367)、[初始化](../../../raw/current/scripts/prefabs/pond.lua#L296-L302)、[洞穴塘](../../../raw/current/scripts/prefabs/pond.lua#L498-L501)、[生成和清理](../../../raw/current/scripts/prefabs/pond.lua#L84-L134)、[存取偏移](../../../raw/current/scripts/prefabs/pond.lua#L189-L199)

## 洞穴池塘的酸化与采掘

- 洞穴塘走酸度监听。酸雨使组件酸度上升，普通雨使其下降。酸度上升到至少 50% 且之前未酸化时，宿主记酸化状态并把酸度推满，关闭取水与钓鱼，重新开放 `MINE`。工厂初始工作量为 3 点，酸化或去酸只切换采掘许可。同一阶段以随机 3～4 个硝石晶簇作表现。晶簇挂在池塘下，采掘对象是池塘自身。[酸雨与雨](../../../raw/current/scripts/components/acidlevel.lua#L191-L212)、[酸度门槛](../../../raw/current/scripts/prefabs/pond.lua#L414-L439)、[酸化切换](../../../raw/current/scripts/prefabs/pond.lua#L398-L412)、[采掘配置](../../../raw/current/scripts/prefabs/pond.lua#L480-L496)、[采掘许可与余量](../../../raw/current/scripts/components/workable.lua#L79-L94)、[常量](../../../raw/current/scripts/tuning.lua#L7783-L7784)、[晶簇生成](../../../raw/current/scripts/prefabs/pond.lua#L30-L66)
- 带 `MINE_workable` 标签时显示名函数返回「硝石堆」。采完另抽 3～4 个硝石，重置为 3 点工作量，并把酸度归零。若采到一半因降雨去酸，下一次酸化接着消耗余量。连续运行中，已酸化的池塘降到 50% 以下时仍保留硝石态，降到 0 才清晶簇并恢复取水和钓鱼。切回常态会请求子体组件继续放出，但洞穴工厂未配置子体注册名。[显示名](../../../raw/current/scripts/prefabs/pond.lua#L465-L472)、[显示名取值](../../../raw/current/scripts/entityscript.lua#L687-L692)、[采掘完成](../../../raw/current/scripts/prefabs/pond.lua#L456-L463)、[恢复门禁](../../../raw/current/scripts/prefabs/pond.lua#L431-L446)、[旗标与余量](../../../raw/current/scripts/components/workable.lua#L79-L94)、[恢复结果](../../../raw/current/scripts/prefabs/pond.lua#L381-L396)、[洞穴工厂](../../../raw/current/scripts/prefabs/pond.lua#L480-L504)、[子体默认](../../../raw/current/scripts/components/childspawner.lua#L52-L60)、[空名检查](../../../raw/current/scripts/components/childspawner.lua#L554-L557)
- 洞穴塘通过 `workable.savestate=true` 独立保存工作量上限和余量。池塘本身只记录植株和晶簇布局，`acidinfused` 标志不存档。读档时新实例以 0 为起点，恢复非零酸度时会派发酸度变化。存档酸度低于 50% 时采掘仍关闭，至少 50% 时重新开启采掘并将酸度推至 100%。[工作量设置](../../../raw/current/scripts/prefabs/pond.lua#L484-L493)、[工作量读写](../../../raw/current/scripts/components/workable.lua#L106-L119)、[宿主存档](../../../raw/current/scripts/prefabs/pond.lua#L189-L199)、[酸度初值](../../../raw/current/scripts/components/acidlevel.lua#L101-L105)、[酸度读写](../../../raw/current/scripts/components/acidlevel.lua#L275-L300)、[重建门槛](../../../raw/current/scripts/prefabs/pond.lua#L414-L429)

## 绿洲湖的充水与干涸

- 湖响应世界 `ms_stormchanged` 的沙暴项。原版沙暴组件在夏季、湿度和积雪都不大于 0 时判定开启。沙暴停时湖干涸，去掉取水与钓鱼候选，放宽湖面碰撞并加 `NOCLICK`。干湖监听湿润与否以更换干／湿动画，湿动画不会开启取水。[沙暴判定与事件](../../../raw/current/scripts/components/sandstorms.lua#L26-L49)、[湖监听](../../../raw/current/scripts/prefabs/oasislake.lua#L175-L183)、[干涸](../../../raw/current/scripts/prefabs/oasislake.lua#L159-L172)、[湿外观](../../../raw/current/scripts/prefabs/oasislake.lua#L80-L106)
- 沙暴开后，湖发现 3.8 范围内具有 `Physics` 的实体且未命中忽略标签，就隔 5 秒重试；FX、鬼魂、飞行物与建筑等标签在忽略表内。成功充水时才解冻鱼群、恢复水源和湖面阻挡，清除 `NOCLICK`。沙暴再次切换会取消待充水任务。[半径](../../../raw/current/scripts/prefabs/oasislake.lua#L14)、[充水门禁](../../../raw/current/scripts/prefabs/oasislake.lua#L108-L142)、[取消待办](../../../raw/current/scripts/prefabs/oasislake.lua#L145-L153)
- 进入干态会标记一次生态补充。下次沙暴激活时若有标记，就调用萤火虫和多肉补充，充水因障碍重试时也可能已经补充。萤火虫尝试补到 3 只。多肉计数取半径 15 内的 `succulent` 标签，最多补到目标数 18，候选落点要可步行且 2 单位内没有需要避开的实体。存档记录此标记，启动时再按现有沙暴状态执行。[启动、标记与存档](../../../raw/current/scripts/prefabs/oasislake.lua#L145-L193)、[萤火虫](../../../raw/current/scripts/prefabs/oasislake.lua#L16-L53)、[多肉](../../../raw/current/scripts/prefabs/oasislake.lua#L55-L77)、[落点检查](../../../raw/current/scripts/simutil.lua#L330-L347)
- 湖自身在主模拟构造时登记为沙暴的绿洲区域。区域判定见 [[reference/components/oasis]]，冬季盛宴的挂饰替换在打开起皱的包裹时评估，命中特定杂件才有机会换成挂饰。湖里的包裹抽选使用常规幸运回调。详情见 [[reference/prefabs/bundle]]。[绿洲注册](../../../raw/current/scripts/prefabs/oasislake.lua#L254-L266)、[世界登记](../../../raw/current/scripts/components/sandstorms.lua#L51-L69)、[开袋节庆判定](../../../raw/current/scripts/prefabs/bundle.lua#L642-L658)

## 关联机制导航

| 对象 | 本页的使用 |
|---|---|
| [[reference/components/fishable]]、[[reference/components/fishingrod]] | 标签决定普通钓鱼候选，宿主配置鱼种、库存与补充。 |
| [[reference/components/watersource]]、[[reference/components/fillable]] | 可用水源提交给取水工具，工具决定填充结果。 |
| [[reference/components/acidlevel]]、[[reference/components/childspawner]] | 洞穴塘酸度变化驱动水源与采掘切换，地表塘的子体过程接世界设置。 |
| [[reference/components/slipperyfeettarget]]、[[reference/components/sandstorms]] | 冰面滑脚和绿洲天气状态分属不同对象。 |
| [[reference/prefabs/ice_puddle#关联机制导航|硝石晶簇]]、[[reference/prefabs/mosquito-lightflier|蚊子]]、[[reference/prefabs/rock-avocado-fruit|多肉植物]]、[[reference/prefabs/bee-fireflies|蜜蜂、杀人蜂与萤火虫]] | 晶簇表现、出塘子体、湖岸多肉及萤火虫的后续用途。 |

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。MakeHauntableIgnite 设置中档冷却并注册空回调，作祟返回假，不点火。仅静态核对，未实机测试。
- 以 Steam build 26474873 核对四种水体、地表冻融和动物门禁、酸化采掘、取水与鱼群、沙暴充水及两类生态补充。
- 2026-11-28 在 Steam buildid 26797476 核对地表植物和洞穴水藻的构造、名称以及消费者的放置、父级、持久化与冻融清理。
- 未覆盖所有布点、已抛竿时切换水体状态的动作表现、联机碰撞与动画实显。未运行游戏。

返回 [[index/reference/prefabs/landmark-water-and-passage-index|水域、船具与通道]]。
