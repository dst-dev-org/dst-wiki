---
title: "海上资源地标：盐堆、海蚀柱与海骨"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "盐堆采掘跨档掉盐晶与石头，挖空可原位长回。海浪区与粗糙海域可抽到海蚀柱簇的定位标记，保留的标记按对应地皮尝试成簇。柱体挖尽掉四块石头，也可用插穗换成海芽。月岛海骨由锤击结算骨头碎片。"
aliases: ["saltstack", "seastack", "seastack_spawner_rough", "seastack_spawner_swell", "dead_sea_bones", "盐堆", "海蚀柱", "海骨", "盐堆再生", "海蚀柱生成器", "海蚀柱在哪生成", "海蚀柱种海草", "海骨怎么敲"]
tags: [prefab, loot, worldgen]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/saltstack.lua", "prefabs/seastack.lua", "prefabs/dead_sea_bones.lua", "prefabs/waterplant_planter.lua", "components/boatphysics.lua", "components/workable.lua", "components/worldsettingstimer.lua", "components/upgradeable.lua", "components/lootdropper.lua", "components/retrofitforestmap_anr.lua", "map/bunches.lua", "map/bunch_spawner.lua", "map/forest_map.lua", "map/ocean_gen.lua", "map/rooms/forest/terrain_ocean.lua", "map/rooms/forest/terrain_moonisland.lua", "map/static_layouts/oceanmonument.lua", "map/terrain.lua", "gamelogic.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 海上资源地标：盐堆、海蚀柱与海骨

## 快速判断

- 挖盐堆会随档位下降出盐晶与石头，挖空可等原位恢复。海蚀柱可挖到四块石头，或使用插穗换成海芽，两条路径都会移除柱子。月岛海骨用锤子敲，结算骨头碎片。[盐堆掉落与恢复](../../../raw/current/scripts/prefabs/saltstack.lua#L72-L154) [海蚀柱两条路径](../../../raw/current/scripts/prefabs/seastack.lua#L46-L81) [海骨锤击](../../../raw/current/scripts/prefabs/dead_sea_bones.lua#L75-L82)
- 查海蚀柱在哪生成，见[海蚀柱生成器](#海蚀柱生成器)。有海洋的地表新图可在海浪区和粗糙海域抽取各自的定位标记，建图筛选后保留的标记按对应地皮尝试生成普通海蚀柱簇。[海域配置](../../../raw/current/scripts/map/rooms/forest/terrain_ocean.lua#L35-L72) [随机抽取](../../../raw/current/scripts/map/ocean_gen.lua#L757-L771) [聚簇配置](../../../raw/current/scripts/map/bunches.lua#L10-L29) [筛选与展开](../../../raw/current/scripts/map/forest_map.lua#L914-L932)

## 盐堆

`saltstack` 的简中名为「盐堆」。世界生成的粗糙海域聚簇以它作为产物。初始为 10 点 `MINE` 工作量，余量大于 6 为满档，大于 3 到 6 为中档，大于 0 到 3 为低档，0 为挖空。每跨下一档就结算跨过的一张掉落表，一次跨多档就全结。三张表各有一块石头和一块 [[reference/prefabs/saltrock|盐晶]]，满档表再掷一块盐晶，基础概率 0.5，可受最后有效工作者的运气修正。[注册](../../../raw/current/scripts/prefabs/saltstack.lua#L323) [译名](../../../raw/current/scripts/languages/chinese_s.po#L351730-L351732) [生成簇](../../../raw/current/scripts/map/bunches.lua#L30-L39) [初始工作量](../../../raw/current/scripts/tuning.lua#L4134-L4137) [动作接线](../../../raw/current/scripts/prefabs/saltstack.lua#L282-L289) [矿表](../../../raw/current/scripts/prefabs/saltstack.lua#L13-L28) [跨档](../../../raw/current/scripts/prefabs/saltstack.lua#L60-L86) [掉落与运气](../../../raw/current/scripts/components/lootdropper.lua#L163-L184) [共享表结算](../../../raw/current/scripts/components/lootdropper.lua#L213-L224)

- **挖空与长回。** 挖空后原实体保留，撤碰撞并沉入水下层。从挖空长回低档时恢复水面障碍和浮动外观。每次成功计入的工作重排生长计时。默认等待 9 天加 0 到不足 2 天，正的世界再生倍率作为除数。生长开关开启且倍率为正才会推进。计时到点无重叠平台就逐档恢复到 3、6、10 点，遇平台则跳过本次，未满会再次排程。[外观与碰撞](../../../raw/current/scripts/prefabs/saltstack.lua#L98-L115) [排程与回长](../../../raw/current/scripts/prefabs/saltstack.lua#L121-L154) [世界设定开关](../../../raw/current/scripts/prefabs/saltstack.lua#L291-L297) [计时器排程](../../../raw/current/scripts/components/worldsettingstimer.lua#L62-L79) [日长](../../../raw/current/scripts/tuning.lua#L19-L20) [默认倍率](../../../raw/current/scripts/tuning.lua#L3229)
- **读档。** 读档按存档余量重做档位，不重发矿表。余量为 0 时会关闭可采掘标记。赋值接口会把内部余量夹到至少 1，所以源码可推得，挖空读档后若未等长回就再次存档，下一次读档可能从低档还原。已有生长计时按归一化的剩余时间恢复，欠满且没有活动计时才新排。[盐堆存读档](../../../raw/current/scripts/prefabs/saltstack.lua#L199-L232) [余量赋值](../../../raw/current/scripts/components/workable.lua#L79-L94) [计时器存读档](../../../raw/current/scripts/components/worldsettingstimer.lua#L176-L203)

## 海蚀柱

`seastack` 的简中名为「海蚀柱」。柱体是有碰撞的网络实体，也是海芽插穗的升级基座。柱体为 9 点 `MINE`，挖到尽头才按表掉四块石头，随后移除。余量大于 6 显示满档，大于 3 到 6 时仅 `stackid` 为 1、2、4 的造型显示中档，其余显示低档。存档记录工作量、造型编号和是否着色，着色图案在读档时重选。[柱体构造](../../../raw/current/scripts/prefabs/seastack.lua#L164-L199) [译名](../../../raw/current/scripts/languages/chinese_s.po#L351860-L351862) [工作量](../../../raw/current/scripts/tuning.lua#L864) [矿表与采尽](../../../raw/current/scripts/prefabs/seastack.lua#L21-L60) [接线](../../../raw/current/scripts/prefabs/seastack.lua#L210-L228) [造型与着色存读档](../../../raw/current/scripts/prefabs/seastack.lua#L95-L116) [工作量存读档](../../../raw/current/scripts/components/workable.lua#L106-L119)

- **种海草。** 用 [[reference/prefabs/waterplant-planter#升级链|海芽插穗]] 走 `WATERPLANT` 升级，消耗一份插穗，在原柱 X／Z、Y=0 生成海芽（`waterplant_baby`）并调用其可选等待接口。有执行者时世界收到 `itemplanted`。播放破裂效果后移除柱体。这条回调没有采尽的石头掉落步骤。[插穗类型](../../../raw/current/scripts/prefabs/waterplant_planter.lua#L39-L44) [译名](../../../raw/current/scripts/languages/chinese_s.po#L354645-L354657) [扣除物品](../../../raw/current/scripts/components/upgradeable.lua#L75-L92) [升级结算](../../../raw/current/scripts/prefabs/seastack.lua#L62-L81)
- **撞船。** 船碰撞事件附带碰撞法线与速度方向的点积。两种柱体都取船速与该点积乘积的绝对值，乘 0.5、除以船的 `max_velocity`，加 0.5 后向下取整，再乘各自额定工作量。盐堆只在取整值大于 0 时发起工作。海蚀柱也会提交取整为 0 的工作，能进入仍可工作的柱体的工作回调，但不会扣工作量。[船事件](../../../raw/current/scripts/components/boatphysics.lua#L70-L107) [盐堆碰撞](../../../raw/current/scripts/prefabs/saltstack.lua#L156-L167) [海蚀柱系数](../../../raw/current/scripts/prefabs/seastack.lua#L29) [海蚀柱碰撞](../../../raw/current/scripts/prefabs/seastack.lua#L83-L91) [工作入口与计算](../../../raw/current/scripts/components/workable.lua#L123-L153)

### 海蚀柱生成器

两种生成器共用 `spawnerfn`，只创建有坐标的非网络 `CLASSIFIED` 标记。单独实例化任何一个标记只会留下定位实体。生成柱体由建图代码读取标记坐标后执行，柱体工厂里的短延迟任务用于刷新漂浮外观。[标记工厂及注册](../../../raw/current/scripts/prefabs/seastack.lua#L244-L258) [按坐标展开聚簇](../../../raw/current/scripts/map/bunch_spawner.lua#L156-L184) [漂浮任务](../../../raw/current/scripts/prefabs/seastack.lua#L156-L158) [任务排程](../../../raw/current/scripts/prefabs/seastack.lua#L189-L193)

| 标记 | 新图来源与聚簇允许的地皮 | 产物 | 抽取的放置次数／半径／间距参数 |
|---|---|---|---|
| `seastack_spawner_swell` | 海浪区 `OceanSwell`，`OCEAN_SWELL` | `seastack` | 30～50／50／8。[房间](../../../raw/current/scripts/map/rooms/forest/terrain_ocean.lua#L35-L46) [簇参数](../../../raw/current/scripts/map/bunches.lua#L10-L19) |
| `seastack_spawner_rough` | 粗糙海域 `OceanRough`，`OCEAN_ROUGH` | `seastack` | 15～25／30／4。[房间](../../../raw/current/scripts/map/rooms/forest/terrain_ocean.lua#L56-L72) [簇参数](../../../raw/current/scripts/map/bunches.lua#L20-L29) |

- **布点与展开。** 有海洋的地表新图按房间的海域地皮先掷分布概率，再按权重抽取对象，两类标记都是候选项。建图选项「海蚀柱」`ocean_seastack` 映射到散置柱体和两类标记，影响海域增量投放与建图末段的减量。两类标记与散置柱体直接使用同一海洋档位倍率。`ocean_never` 的倍率仍为 0，减量时清空标记记录。聚簇计算只处理最终保留的标记记录，导出的世界数据分别保存标记和实际产出的柱体。房间分布表还可直接散置柱体，海浪区的静态布局 `OceanMonument` 也直接列有 `seastack`。[海洋入口](../../../raw/current/scripts/map/forest_map.lua#L884-L897) [海域抽取](../../../raw/current/scripts/map/ocean_gen.lua#L757-L790) [选项译名](../../../raw/current/scripts/languages/chinese_s.po#L433195-L433197) [设置映射](../../../raw/current/scripts/map/forest_map.lua#L245-L250) [零倍率](../../../raw/current/scripts/map/forest_map.lua#L96) [特殊倍率名单](../../../raw/current/scripts/map/forest_map.lua#L166-L174) [倍率转换](../../../raw/current/scripts/map/forest_map.lua#L297-L304) [增量](../../../raw/current/scripts/map/ocean_gen.lua#L671-L702) [减量与展开](../../../raw/current/scripts/map/forest_map.lua#L914-L932) [世界数据导出](../../../raw/current/scripts/map/forest_map.lua#L986) [实体恢复](../../../raw/current/scripts/gamelogic.lua#L613-L621) [海浪区布局](../../../raw/current/scripts/map/rooms/forest/terrain_ocean.lua#L35-L54) [布局中的柱体](../../../raw/current/scripts/map/static_layouts/oceanmonument.lua#L71)
- **每簇落点。** 放置次数在表列范围内随机抽取，最终落地数取决于候选能否通过地图边界、有效地皮与地皮类型检查。每次放置最多为当前簇内的间距抽 20 次候选。20 次都遇到间距冲突时，最后一次坐标仍会进入后续地皮与阻挡物判断。该版的聚簇阻挡物名单为空，间距参数用于重抽候选。[次数与重置](../../../raw/current/scripts/map/bunch_spawner.lua#L156-L167) [间距与最后候选](../../../raw/current/scripts/map/bunch_spawner.lua#L107-L147) [边界和地皮](../../../raw/current/scripts/map/bunch_spawner.lua#L40-L58) [阻挡物名单](../../../raw/current/scripts/map/bunches.lua#L3-L6)
- **旧档补图。** `retrofit_turnoftides_seastacks` 分支按两类水域另外抽点，抽到簇标记名时直接调用单簇例程，落地回调检查附近船平台。`retrofit_barnacles` 查找现存的 `seastack_spawner_rough`。找到多于 1 个时，取总数的 30% 并向上取整，记下所选标记的坐标后移除标记。接着直接移除与任一这些坐标的 X/Z 平面距离不超过 30 单位的有效 `seastack`，清理完才在原坐标布置海草簇。找到 0 或 1 个标记时，从粗糙海域地皮另抽新点。两条路径都布置 `waterplant_spawner_rough` 并立即调用单簇例程，在通过落点和船平台检查的位置生成海草（`waterplant`）。[旧档入口](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L1483-L1486) [抽取与落地](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L219-L270) [替换入口](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L1535-L1538) [粗糙海域标记查询](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L399-L420) [选取与清理顺序](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L451-L490) [另抽新点](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L492-L512) [海草生成与船平台检查](../../../raw/current/scripts/components/retrofitforestmap_anr.lua#L423-L442) [簇产物](../../../raw/current/scripts/map/bunches.lua#L70-L80) [海草译名](../../../raw/current/scripts/languages/chinese_s.po#L354640-L354642)

## 海骨

`dead_sea_bones` 的简中名为「海骨」。月岛房间的生成配置可放置它，地形过滤允许卵石滩和泥地。工厂用 3 点 `HAMMER` 工作量，敲尽掉两件 [[reference/prefabs/boneshard|骨头碎片]]，第三件基础概率 0.5，可受运气修正。随后生成岩石材质的崩塌效果并移除海骨。显示有三种造型，读档恢复造型编号，工作量采用工厂初始量。[注册](../../../raw/current/scripts/prefabs/dead_sea_bones.lua#L98) [译名](../../../raw/current/scripts/languages/chinese_s.po#L344750-L344752) [月岛配置](../../../raw/current/scripts/map/rooms/forest/terrain_moonisland.lua#L7-L45) [地形过滤](../../../raw/current/scripts/map/terrain.lua#L113) [工作量](../../../raw/current/scripts/tuning.lua#L3841) [锤击接线](../../../raw/current/scripts/prefabs/dead_sea_bones.lua#L75-L93) [掉落与拆除](../../../raw/current/scripts/prefabs/dead_sea_bones.lua#L12-L35) [运气](../../../raw/current/scripts/components/lootdropper.lua#L163-L184) [共享表结算](../../../raw/current/scripts/components/lootdropper.lua#L213-L224) [造型存读档](../../../raw/current/scripts/prefabs/dead_sea_bones.lua#L37-L51) [组件存档默认](../../../raw/current/scripts/components/workable.lua#L27-L35)

## 验证记录

- 2026-12-20 按 Steam buildid 27519578 核对。海蚀柱只有造型 1、2、4 可显示中档，两类聚簇标记与散置柱体同用海洋档位倍率。仅静态核对，未实机测试。
- Steam buildid 26474873 源码核对三种物件的注册、简中名称、工作与掉落结算、船碰撞、盐堆恢复计时、海蚀柱升级及存读档，以及两种海蚀柱标记的新图与指定旧档入口。对两种标记，按注册名精确查过简中 `NAMES` 键，未命中独立译名。
- 未穷举布局与旧世界补丁，也未实测成簇数量、船速、面积重叠判定或盐堆多次存读档。
- 未运行游戏。

返回 [[index/reference/prefabs/landmark-water-and-passage-index|水域、船具与通道]]。
