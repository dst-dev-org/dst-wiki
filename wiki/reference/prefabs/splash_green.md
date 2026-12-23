---
title: "海面绿花与冲滩水洼（splash_green 族）"
created: "2026-11-01"
updated: "2026-12-20"
type: prefab
summary: "通用表海面绿花三档（small/green/large）与冲滩地面水洼 washashore_puddle_fx：按体型选名、冲滩状态链伴生与主要生成者清单。"
aliases: ["splash_green", "splash_green_small", "splash_green_large", "washashore_puddle_fx", "绿色水花", "海面绿花", "冲滩水洼", "水洼特效"]
tags: [prefab, fx]
dst_build: "steam-buildid:27519578"
sources: ["fx.lua", "stategraphs/commonstates.lua", "componentutil.lua", "stategraphs/SGwilson.lua", "stategraphs/SGmalbatross.lua", "stategraphs/SGeyeofterror.lua", "components/submersible.lua", "components/floater.lua", "prefabs/oceantree.lua", "prefabs/chum.lua", "prefabs/boat.lua", "prefabs/boatrace_common.lua", "prefabs/singingshell.lua", "prefabs/messagebottle.lua", "prefabs/icefishing_hole.lua", "prefabs/junkball.lua", "components/sharkboimanager.lua", "prefabs/crabking.lua", "languages/chinese_s.po", "prefabs/fx.lua", "stategraphs/SGsharkboi.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 海面绿花与冲滩水洼（splash_green 族）

## 快速判断

- 职责与适用：通用表四个水陆边界表现注册——三档海面绿花 `splash_green_small`／`splash_green`／`splash_green_large`（pond_splash_fx 资源）与冲滩地面水洼 `washashore_puddle_fx`（water_puddle 资源）。纯表现，无组件；加湿等玩法由生成者实现。协议见 [[reference/mechanisms/generic-fx-factory|通用 FX 工厂]]。[水洼条目](../../../raw/current/scripts/fx.lua#L1618-L1626)、[绿花条目](../../../raw/current/scripts/fx.lua#L1663-L1687)
- 优先使用：实体入水／沉底／冲滩／击退落水需要按体型选水花读本页注册与构造；普通漂浮物落水的冷热分支走 [[reference/prefabs/splash|splash 族]]（沉水物品与投掷瓶另有本族调用，见陷阱）。
- 重要副作用：无；`splash_green` 与 `_large` 通过条目 `transform` 设置 2／4 倍动画缩放。不能从实体 `Transform` 读取这两个倍率；`washashore_puddle_fx` 是 LAYER_WORLD_BACKGROUND＋OnGround 地面贴图层。[动画缩放](../../../raw/current/scripts/prefabs/fx.lua#L148-L152)、[条目](../../../raw/current/scripts/fx.lua#L1671-L1687)、[水洼层](../../../raw/current/scripts/fx.lua#L1618-L1626)
- 修改边界：全族为落点式一次性（本组消费点未见父挂）；玩家冲滩状态只落水洼不落绿花；malbatross 的选名是死代码（见陷阱）。[玩家分支](../../../raw/current/scripts/stategraphs/SGwilson.lua#L13749-L13760)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `splash_green_small` | 通用表条目 → 重启代理，非专服端延后取本地表现。`fn=fns.FinalOffset1` | bank/build=`pond_splash_fx`，anim=`pond_splash`，音效 `water/splash/small`。[条目](../../../raw/current/scripts/fx.lua#L1663-L1669) |
| `splash_green` | 同上协议 | 同资源同动画；音效 `medium`；`transform=UniformScale(2)`，`fn` 只设绘制偏移 1。[条目](../../../raw/current/scripts/fx.lua#L1671-L1678) |
| `splash_green_large` | 同上协议 | 音效 `large`；`transform=UniformScale(4)`，`fn` 同上。[条目](../../../raw/current/scripts/fx.lua#L1680-L1687) |
| `washashore_puddle_fx` | 同上协议 | bank/build=`water_puddle`，anim=`puddle`，无音效；fn 设 `LAYER_WORLD_BACKGROUND`＋`SetOrientation(ANIM_ORIENTATION.OnGround)` 成地面贴图。[条目](../../../raw/current/scripts/fx.lua#L1618-L1626) |

简中 `languages/chinese_s.po` 定向检索无这 4 个注册名的显示名键；标题中文为已核验效果描述，非官方译名。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 工厂协议 | 四条目同协议，差异有资源、音效、动画缩放与 `fn` | 全族同协议 | [[reference/mechanisms/generic-fx-factory]] |
| 选名 helper：`GetCombatFxSize` | 按目标返回 `r, sz, ht`，sz 取 tiny/small/med/large（物理半径＋标签＋`override_combat_fx_*` 覆写） | 通用击退态收到 `ms_enterwater` 时映射：tiny→small、large→large、其余→green | [定义](../../../raw/current/scripts/componentutil.lua#L959-L989)、[映射](../../../raw/current/scripts/stategraphs/commonstates.lua#L3331-L3337) |
| 冲滩链路 | 通用 `sink` 经 `DoWashAshore` 可先在原位落 `splash_green`。直接执行时传入态参数 `noanim`，有动画且播完时传构造参数 `skip_splash`，为真都跳过这一枚。`on_washed_ashore` 转入 `washed_ashore` 后，水洼与绿花固定落在 `(x, 0, z)` | 主模拟。双落后才调用 `washashore_onenter`，退出时在重启脑前调用 `washashore_onexit`（均可选） | [DoWashAshore](../../../raw/current/scripts/stategraphs/commonstates.lua#L2119-L2129)、[跳过条件与转态](../../../raw/current/scripts/stategraphs/commonstates.lua#L2163-L2192)、[状态内双落](../../../raw/current/scripts/stategraphs/commonstates.lua#L2254-L2256)、[退出](../../../raw/current/scripts/stategraphs/commonstates.lua#L2275-L2279) |
| 玩家冲滩差异 | SGwilson `washed_ashore` onenter 只生成 `washashore_puddle_fx`，无绿花 | 主模拟。有 `drownable` 时先结算溺水伤害，水洼沿用玩家当前 y | [状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L13749-L13760) |
| 沉底／爬岸：submersible | 物品沉水组件两条路径落 `splash_green`：搬回陆地（旧位置）与 `MakeSunken` 沉底（`nosplash` 可关） | 服务端组件；沉底装入 underwater_salvageable | [[reference/components/submersible]]、[两处](../../../raw/current/scripts/components/submersible.lua#L172-L191) |
| 生成点群（代表例，非穷举） | 饵料入海 [chum](../../../raw/current/scripts/prefabs/chum.lua#L22-L30)；草船漏点 [boat](../../../raw/current/scripts/prefabs/boat.lua#L216-L222)；船赛部署成功 [boatrace_common](../../../raw/current/scripts/prefabs/boatrace_common.lua#L249-L258)；未标记 `dropbottleonhit` 的漂流瓶落海 [messagebottle](../../../raw/current/scripts/prefabs/messagebottle.lua#L285-L300)、[胶团瓶](../../../raw/current/scripts/prefabs/messagebottle.lua#L388-L395)；歌螺生成点失效移除 [singingshell](../../../raw/current/scripts/prefabs/singingshell.lua#L293-L300) | 船漏看材质与漏点，投掷瓶看视觉地面和平台，饵料与船赛看海洋判定 | 各锚点 |
| 大水花（_large）消费点 | 冰钓洞玩家靠近 [icefishing_hole](../../../raw/current/scripts/prefabs/icefishing_hole.lua#L76-L80)；垃圾球落海 [junkball](../../../raw/current/scripts/prefabs/junkball.lua#L486-L490)；鲨鱼人竞技场清钓洞 [sharkboimanager](../../../raw/current/scripts/components/sharkboimanager.lua#L217-L222)；蟹王生成未休眠海蚀柱 [crabking](../../../raw/current/scripts/prefabs/crabking.lua#L1148-L1159)；恐怖之眼落在无平台的非视觉地面 [SGeyeofterror](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L869-L880) | 多数落点 y=0；冰钓洞随后推 knockback | 各锚点 |
| 海树按生长期选档 | oceantree 发芽落 `splash_green` [Sprout](../../../raw/current/scripts/prefabs/oceantree.lua#L172-L178)；倒树按 `growth_stage` 取偏移距离 3／4／4.5，落点在海面才生成，第一档用 green、后两档用 large。`scale` 用于震屏 [falling_tree_land](../../../raw/current/scripts/prefabs/oceantree.lua#L843-L859) | 服务端；三段生长期两档 | [震屏与实际生成](../../../raw/current/scripts/prefabs/oceantree.lua#L861-L871) |
| 大霜鲨 | `spawn` 进入时固定生成大绿花，`silent` 不抑制它。`TrySinking` 中非鳍态落在裸海面时再配 `boss_ripple_fx`，鳍态转 `fin_stop`，其他无效地面出坠落云线 | 这两处均取 y=0 | [出场](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L761-L774)、[下沉](../../../raw/current/scripts/stategraphs/SGsharkboi.lua#L488-L507) |
| 同型命中（未展开） | 海洋生物状态图另有多处落点：SGshark／SGsquid／SGhound／SGotter／SGsalty_dog／SGpowdermonkey／SGprimemate／SGBeefalo／SGcrabking_mob／SGgrassgator／SGspider_water | rg 命中 `SpawnPrefab("splash_green...")` 行，落水、跳跃或潜水的触发条件各自独立 | rg 检索 raw/current/scripts 全根 |
| 资源 | bank/build=`pond_splash_fx`（三档同资源）、`water_puddle`；绿花水声依次用 `small`、`medium`、`large` | 动画时长与循环性未核验 | [水洼条目](../../../raw/current/scripts/fx.lua#L1618-L1626)、[绿花条目](../../../raw/current/scripts/fx.lua#L1663-L1687) |

## 典型接入

### 按体型借用海面绿花

- 前提与选择：实体入水／沉底需要水花时，用全局 `GetCombatFxSize`（componentutil）取体型档再选名；只想区分普通/大型可仿消费点直接写死档位。
- 生效与撤销：一次性落点动画，本地表现收到 `animover` 后回池；落点 y 多为 0（贴海面）。
- 原版依据：击退落水映射 [commonstates](../../../raw/current/scripts/stategraphs/commonstates.lua#L3331-L3337)。

```lua
local _, sz = GetCombatFxSize(target)   -- componentutil 全局：tiny/small/med/large
local fx = SpawnPrefab(sz == "tiny" and "splash_green_small"
    or sz == "large" and "splash_green_large" or "splash_green")
fx.Transform:SetPosition(x, 0, z)
```

- 调整与验证：`GetCombatFxSize` 优先读 `override_combat_fx_radius/size` 覆写；无需分档时直接 `SpawnPrefab("splash_green")`。

## 常见陷阱与限制

- **误区：splash_green 与物品落水无关**：floater 的普通漂浮冷热分支确实走 [[reference/prefabs/splash|splash 族]]，但沉水物品与投掷瓶另有本族调用——`submersible` 的 `OnLanded` 在海上进入 `Submerge`，`MakeSunken` 默认落 `splash_green`（`nosplash` 可关）；普通投掷瓶与胶团瓶在无平台的非视觉地面落 `splash_green_small`，带 `dropbottleonhit` 的消息瓶则优先还原为物品并跳过水花。不能从 floater 单一路径推出整族不用于物品落水。[floater 分支](../../../raw/current/scripts/components/floater.lua#L172-L197)、[沉水](../../../raw/current/scripts/components/submersible.lua#L73-L78)、[沉底](../../../raw/current/scripts/components/submersible.lua#L181-L193)、[瓶](../../../raw/current/scripts/prefabs/messagebottle.lua#L285-L300)、[胶团瓶](../../../raw/current/scripts/prefabs/messagebottle.lua#L388-L395)
- **边界：malbatross 的 med 档选名是死代码**：`spawnsplash` 给局部 `prefab` 按 size 赋值后，`SpawnPrefab` 仍写死 `"splash_green_large"`——非视觉地面且没有平台时才出大花，传入档位不影响选名。[函数](../../../raw/current/scripts/stategraphs/SGmalbatross.lua#L22-L33)
- **边界：玩家冲滩没有绿花**：通用生物上岸态固定 y=0 双落水洼和绿花，玩家 SGwilson 只按自身坐标落水洼；复用冲滩表现时按宿主类型区分。[玩家](../../../raw/current/scripts/stategraphs/SGwilson.lua#L13749-L13760)、[生物](../../../raw/current/scripts/stategraphs/commonstates.lua#L2254-L2256)
- **边界：washashore_puddle_fx 是地面贴图**：OnGround 定向＋背景层，无音效，与竖立水花不同层；不要当作通用地面水花替换 splash 系。[条目](../../../raw/current/scripts/fx.lua#L1618-L1626)
- **边界：绿色来自资源而非染色**：`pond_splash_fx` 是池塘水花资源，名称 green 与之对应；颜色未实测，条目内无 SetTint/染色字段。[条目](../../../raw/current/scripts/fx.lua#L1663-L1687)

## 验证记录

- 源码审阅：2026-11-01，Steam buildid 26335394。四条目配置、通用工厂协议（经 [[reference/mechanisms/generic-fx-factory|工厂页]] 复用）、commonstates 冲滩链与 knockback 落水选名、GetCombatFxSize、submersible 两路径（物品落水／沉底）、floater 普通冷热分支与投掷瓶落海的 green 族调用分工、SGwilson/SGmalbatross/SGeyeofterror、oceantree/chum/boat/boatrace_common/singingshell/messagebottle/icefishing_hole/junkball/sharkboimanager/crabking 逐点核验；海洋生物 SG 十余处为同型 rg 命中，未逐个展开触发条件；简中 .po 定向核验 4 注册名无显示名键；动画时长未核验。
- 游戏运行：未运行；水花视觉、声音与层级表现未实测。

返回 [[index/reference/prefabs/fx-water-index|水面、航海与船件]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-03）。

- 2026-12-20 按 Steam buildid 27519578 核对。绿花中、大档改为动画缩放 2 和 4。通用上岸固定 y=0 双落后触发回调，玩家只在自身位置落水洼。裸海面大霜鲨下沉与出场另生大绿花。仅静态核对，未实机测试。
