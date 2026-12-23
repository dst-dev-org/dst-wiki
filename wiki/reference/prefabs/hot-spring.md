---
title: "温泉（hotspring）"
created: "2026-11-21"
updated: "2026-12-20"
type: prefab
summary: "月岛温泉平时可取水并供热。投沐浴球时，满月夜直接玻璃化，其余时间开启泡澡。已激活的泉遇满月夜也会玻璃化，挖空后等月相变化才补水。"
aliases: ["hotspring", "温泉", "月岛温泉", "温泉泡澡", "温泉玻璃化", "温泉挖月光玻璃", "温泉补水"]
tags: [prefab, loot]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/hotspring.lua", "components/bathbombable.lua", "components/bathingpool.lua", "components/watersource.lua", "components/workable.lua", "components/sanity.lua", "components/inventory.lua", "components/worldstate.lua", "componentutil.lua", "componentactions.lua", "actions.lua", "stategraphs/SGwilson.lua", "map/rooms/forest/terrain_moonisland.lua", "map/static_layouts/bathbombedhotspring.lua", "map/tasksets/forest.lua", "map/layouts.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 温泉（hotspring）

## 快速判断

- 月岛的 `hotspring` 平时可以取水，投入 [[reference/prefabs/bathbomb#投弹结算与温泉侧效果|沐浴球]] 后按 `isfullmoon` 分支。该标记在夜间且月相为 `full` 时为真，投球直接玻璃化。标记为假时，投球会开启泡澡并加强供热，随后标记变真时也会玻璃化。[动作门槛](../../../raw/current/scripts/actions.lua#L4826-L4833) [世界相位](../../../raw/current/scripts/components/worldstate.lua#L72-L79) [世界月相](../../../raw/current/scripts/components/worldstate.lua#L89-L94) [温泉分支](../../../raw/current/scripts/prefabs/hotspring.lua#L248-L275)
- 玻璃层可开采，挖尽后温泉本体留下。空泉等待下一次 `moonphase` 变化，再排短延时补水。[[reference/prefabs/hermithotspring|珍珠的温泉]] 使用自己的装饰区、激活计时与复位流程。[挖玻璃及补水](../../../raw/current/scripts/prefabs/hotspring.lua#L145-L193)

## 注册与构造

`hotspring` 独立注册，游戏简中名「温泉」。公共端建立池形物理、网络、小地图图标和默认关闭的灯。主模拟接水源、热源、沐浴球、检视、采掘与掉落。采掘组件起初禁用，泡澡组件由激活分支动态添加。[注册](../../../raw/current/scripts/prefabs/hotspring.lua#L412) [译名](../../../raw/current/scripts/languages/chinese_s.po#L346740-L346742) [端分界](../../../raw/current/scripts/prefabs/hotspring.lua#L328-L371) [初始组件](../../../raw/current/scripts/prefabs/hotspring.lua#L373-L401) [泡澡开关](../../../raw/current/scripts/prefabs/hotspring.lua#L124-L132)

月岛浴场房间可按面积摆放温泉。任务集在 `MoonIsland_Baths` 另有 `BathbombedHotspring` 布景，其静态布局对象标了 `data.isbathbombed`，宿主读取该档字段时调用沐浴球回调。[浴场房间](../../../raw/current/scripts/map/rooms/forest/terrain_moonisland.lua#L122-L126) [任务集](../../../raw/current/scripts/map/tasksets/forest.lua#L58) [布局注册](../../../raw/current/scripts/map/layouts.lua#L1048) [布局对象](../../../raw/current/scripts/map/static_layouts/bathbombedhotspring.lua#L52-L60) [加载入口](../../../raw/current/scripts/prefabs/hotspring.lua#L312-L324)

## 投球、泡澡与供热

| 池的状态 | 供水与入池 | `GetHeat()` |
|---|---|---:|
| 普通有水 | 可取水，可收沐浴球 | 45 |
| 投球时 `isfullmoon` 为假 | 保留取水，播放发光并允许泡澡 | 90 |
| 玻璃或挖空等待 | 关闭供水、泡澡与可投球标志 | 0 |

组件的可取水状态会增删 `watersource` 标签，投弹会先更新 `bathbombable` 的两个标志再执行宿主回调。供热表是热源回调的输出值。[标签同步](../../../raw/current/scripts/components/watersource.lua#L1-L25) [投弹与禁用](../../../raw/current/scripts/components/bathbombable.lua#L30-L46) [有水复位](../../../raw/current/scripts/prefabs/hotspring.lua#L151-L156) [玻璃化](../../../raw/current/scripts/prefabs/hotspring.lua#L204-L215) [热源回调](../../../raw/current/scripts/prefabs/hotspring.lua#L234-L243) [热源常量](../../../raw/current/scripts/tuning.lua#L3810-L3814)

- **入池是动作结算。** 激活泡澡后，主模拟添加半径 1.1 的 `bathingpool`。`SOAKIN` 让组件查找不与已有占用者重叠的落点，无空位会失败。组件发 `ms_enterbathingpool`，玩家状态图记下对应泳池后才登记占用者。[组件接线](../../../raw/current/scripts/prefabs/hotspring.lua#L124-L132) [动作候选](../../../raw/current/scripts/componentactions.lua#L175-L177) [动作结算](../../../raw/current/scripts/actions.lua#L6662-L6666) [选点](../../../raw/current/scripts/components/bathingpool.lua#L110-L140) [入池后校验](../../../raw/current/scripts/components/bathingpool.lua#L173-L187) [跳入状态](../../../raw/current/scripts/stategraphs/SGwilson.lua#L27215-L27223) [占用标记](../../../raw/current/scripts/stategraphs/SGwilson.lua#L27233-L27248)
- 玩家进入跳入状态时，若手部或身体槽有装备，会按整组尝试将其丢到跳入前的位置。装备缺少 `inventoryitem` 或被锁在槽位时，`DropItem` 直接返回。[装备处理](../../../raw/current/scripts/stategraphs/SGwilson.lua#L27250-L27263) [丢弃门槛与坐标](../../../raw/current/scripts/components/inventory.lua#L721-L744)
- **效果跟随占用。** 有健康组件的占用者每秒请求恢复 1 点生命。有理智组件时，池按所在位置给外部理智速率修正，普通区域 +1／秒、启蒙区域 −1／秒，进入立即写入并在每次 tick 重查区域。退出会移除该来源的修正，最后一名退出后取消池的周期任务。玻璃化先对仍占池的人推击退，再移除池组件并走离池清理。[生命和理智请求](../../../raw/current/scripts/prefabs/hotspring.lua#L70-L105) [数值](../../../raw/current/scripts/tuning.lua#L9272-L9274) [理智消费](../../../raw/current/scripts/components/sanity.lua#L587-L590) [离池清理](../../../raw/current/scripts/prefabs/hotspring.lua#L108-L121) [组件移除](../../../raw/current/scripts/components/bathingpool.lua#L15-L26) [击退与关闭](../../../raw/current/scripts/prefabs/hotspring.lua#L200-L215)

## 开采与补水

玻璃化时启用采掘，新玻璃有 6 点 `MINE` 工作量。挖尽固定掉 5 块月光玻璃，另按基础 20% 作一次运气抽签，成功时在蓝宝石和红宝石间等概率选一件。结算后只去掉玻璃并进入空泉。空泉监听下一次 `moonphase` 变化，其回调解除监听并排 0.25～1.25 秒补水。补水恢复 `watersource.available` 与可投球状态，泡澡须再激活。[新玻璃工作量](../../../raw/current/scripts/prefabs/hotspring.lua#L217-L230) [工作量与概率](../../../raw/current/scripts/tuning.lua#L3797-L3804) [固定掉落](../../../raw/current/scripts/prefabs/hotspring.lua#L24) [掉落接线](../../../raw/current/scripts/prefabs/hotspring.lua#L385-L394) [采完结算与等月相](../../../raw/current/scripts/prefabs/hotspring.lua#L169-L193) [运气](../../../raw/current/scripts/componentutil.lua#L2237-L2251) [补水](../../../raw/current/scripts/prefabs/hotspring.lua#L145-L166)

已挖部分保存在 `workable` 中，玻璃态载入按所剩工作量恢复外观。等月相的空泉读档会重挂监听，已经排到短延时补水的存档则直接恢复有水。已激活的存档会重走投弹回调，因此读档时若恰逢 `isfullmoon` 为真，也可直接玻璃化。[组件保存](../../../raw/current/scripts/prefabs/hotspring.lua#L385-L391) [工作量读写](../../../raw/current/scripts/components/workable.lua#L106-L118) [玻璃恢复](../../../raw/current/scripts/prefabs/hotspring.lua#L217-L230) [宿主存读档](../../../raw/current/scripts/prefabs/hotspring.lua#L300-L324)

## 验证记录

- Steam buildid 26474873 核对了布局样例、投球与入池动作、供热和占用结算、玻璃开采、补水及读档状态。
- 未穷举世界预设的布点、临界时序和联机表现。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/landmark-water-and-passage-index|水域、船具与通道]]。
