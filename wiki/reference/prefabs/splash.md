---
title: "落水水花（splash 族）"
created: "2026-10-30"
updated: "2026-12-20"
type: prefab
summary: "通用表五种水花：基础落水 splash、热物落水 hot_splash（二段蒸汽声）、青蛙入池 frogsplash、旧海洋面 splash_ocean 与灭火撞击 splash_snow_fx 的变体差异与生成者。"
aliases: ["splash", "hot_splash", "frogsplash", "splash_ocean", "splash_snow_fx", "水花", "落水水花", "热水花", "蒸汽水花", "青蛙水花", "海面水花", "雪花溅"]
tags: [prefab, fx]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/fx.lua", "fx.lua", "components/floater.lua", "prefabs/frog.lua", "components/boatleak.lua", "prefabs/wave.lua", "prefabs/oceanfish.lua", "prefabs/wobster.lua", "stategraphs/SGwilson.lua", "prefabs/books.lua", "prefabs/oceanfishingbobber.lua", "prefabs/shadowmeteor.lua", "prefabs/monkeyprojectile.lua", "ocean_util.lua", "prefabs/snowball_item.lua", "prefabs/waterprojectiles.lua", "languages/chinese_s.po", "prefabs/oceanfishableflotsam.lua", "stategraphs/SGhermitcrab.lua", "tuning.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 落水水花（splash 族）

## 快速判断

- 职责与适用：物品／生物／投射物接触水面或被水系命中时的纯表现水花，五种注册同族不同配置；无玩法组件，加湿等效果由生成者（如 wateryprotection）另行实现。协议见 [[reference/mechanisms/generic-fx-factory|通用 FX 工厂]]。[条目](../../../raw/current/scripts/fx.lua#L82-L122)
- 优先使用：查"落水溅／水花声"选本页；物品落水的冷热分支读 [[reference/components/floater|floater]] 的落水流程。
- 重要副作用：无；`splash`／`hot_splash`／`frogsplash` 带 FinalOffset 1 提升显示层。[fn](../../../raw/current/scripts/fx.lua#L82-L98)
- 修改边界：本族多为一次性落点（`SetPosition`）；玩家和寄居蟹隐士的 `tool_slip` 是父挂＋符号跟随用例（代理挂到宿主并跟随手持符号）。动画是否循环未核验。[父挂用例](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15188-L15191)、[代理回收](../../../raw/current/scripts/prefabs/fx.lua#L201-L203)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `splash` | 通用表条目 → 重启代理，非专服端延后取本地表现，`fn=fns.FinalOffset1` | bank／build=`splash`，anim=`splash`，音效 `water/splash/bird`。[条目](../../../raw/current/scripts/fx.lua#L92-L98) |
| `hot_splash` | 同上协议 | 与 `splash` 同 bank／anim，多一段 `sound2`（thumper 蒸汽声，`sounddelay2=2 * FRAMES`）。本地表现提前回池会取消未触发的第二段。[条目](../../../raw/current/scripts/fx.lua#L82-L90)、[第二段调度](../../../raw/current/scripts/prefabs/fx.lua#L128-L138)、[取消与停声](../../../raw/current/scripts/prefabs/fx.lua#L11-L27) |
| `frogsplash` | 同上协议 | bank／build=`splash`，anim=`splash`，音效换 `dontstarve/frog/splash`。[条目](../../../raw/current/scripts/fx.lua#L116-L122) |
| `splash_ocean` | 同上协议，无 fn | build 换 `splash_ocean`，anim=`idle`，音效同 `splash`；数据行注释"this is for the old ocean"，但当前仍有多处活跃生成点（见下表）。[条目](../../../raw/current/scripts/fx.lua#L335-L340) |
| `splash_snow_fx` | 同上协议，无 fn | build 换 `splash_snow`，anim=`idle`，音效 `firesupressor_impact`（灭火器撞击）。[条目](../../../raw/current/scripts/fx.lua#L660-L665) |

定向检索简中 .po 未发现这 5 个注册名的 `STRINGS.NAMES` 键；标题中文为已核验的效果描述，非官方译名。

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 工厂协议 | 通用表条目，配置差异仅 build／anim／音效和偏移回调 | 全族同协议 | [[reference/mechanisms/generic-fx-factory]]；[条目](../../../raw/current/scripts/fx.lua#L82-L122) |
| 生成者：floater 落水分支 | 尚未显示漂浮表现且 `ShouldShowEffect` 通过时，对未被持有的物品先处理湿度和温度。`likewateroffducksback` 只豁免加湿。温度百分比降幅严格超过 `TUNING.FLOATER_HOT_SIZZLE_THRESHOLD` 才选 `hot_splash`，否则 `splash` | 服务端须 `self.splash` 开启、宿主未休眠，且无 `inventoryitem` 或未被持有才出水花。关闭飞溅或休眠不会跳过前面的温湿处理与后续 `floater_startfloating` | [落水分支](../../../raw/current/scripts/components/floater.lua#L167-L199)、[海面判断](../../../raw/current/scripts/components/floater.lua#L129-L132)、[[reference/components/floater|floater]] |
| 生成者：frog | 青蛙回巢（OnGoingHome）时在原地播 `frogsplash` | 服务端；与跳跃入池共用音效资源 | [生成](../../../raw/current/scripts/prefabs/frog.lua#L93-L95) |
| `splash` 消费群（代表例，非穷举） | 封堵小／中船漏 [boatleak](../../../raw/current/scripts/components/boatleak.lua#L181-L184)、[中漏](../../../raw/current/scripts/components/boatleak.lua#L222-L225)；波浪对加湿成功者 [wave](../../../raw/current/scripts/prefabs/wave.lua#L25-L29)；海鱼和龙虾入水 [oceanfish](../../../raw/current/scripts/prefabs/oceanfish.lua#L64-L70)、[wobster](../../../raw/current/scripts/prefabs/wobster.lua#L100-L106)；浮渣设置或清除钓竿 [OnSetRod](../../../raw/current/scripts/prefabs/oceanfishableflotsam.lua#L177-L180)。洞穴蝙蝠、饼干切割者等状态也有调用 | 服务端各触发点自行定位，多为落点式 | [boatleak 记载](../../../raw/current/scripts/components/boatleak.lua#L113-L159) |
| 父挂用例：tool_slip | 玩家与寄居蟹隐士生成 `splash` 后用 `SetParent` 挂宿主，`AddFollower`＋`FollowSymbol` 跟随 `swap_object` 手持符号 | 服务端 SG onenter；`Follower` 加在代理上。工厂用本地表现自身的 `Follower` 决定是否直接移除，不能据此推断持续跟随或直接删除 | [tool_slip](../../../raw/current/scripts/stategraphs/SGwilson.lua#L15188-L15191)、[隐士](../../../raw/current/scripts/stategraphs/SGhermitcrab.lua#L3733-L3746)、[结束分支](../../../raw/current/scripts/prefabs/fx.lua#L3-L9) |
| `splash_ocean` 生成点 | 触手书逐根落点 [books](../../../raw/current/scripts/prefabs/books.lua#L250-L257)；海钓浮标落虚空 [oceanfishingbobber](../../../raw/current/scripts/prefabs/oceanfishingbobber.lua#L70-L75)；暗影流星落无效地面 [shadowmeteor](../../../raw/current/scripts/prefabs/shadowmeteor.lua#L60-L68)；未被持有的猴子便便在无效地面或近洞时 [monkeyprojectile](../../../raw/current/scripts/prefabs/monkeyprojectile.lua#L12-L20)；沉没时出图或未匹配海洋、不可通行地皮时回退 [ocean_util](../../../raw/current/scripts/ocean_util.lua#L188-L208) | 这些生成点仍使用该注册 | [FALLBACK 注释](../../../raw/current/scripts/ocean_util.lua#L190-L191)、[按表生成](../../../raw/current/scripts/ocean_util.lua#L228-L233) |
| `splash_snow_fx` 生成点 | 雪球命中有效目标：有 `wateryprotection` 时先 `SpreadProtection(target)` 加湿，后生成水花 [snowball_item](../../../raw/current/scripts/prefabs/snowball_item.lua#L41-L49)；水系投射物 OnHitSnow：先生成水花，再 `SpreadProtection`，最后移除 [waterprojectiles](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L95-L99) | 命中位置取目标／投射物位置；灭火器撞击音效 | [投射物依赖](../../../raw/current/scripts/prefabs/waterprojectiles.lua#L8-L8) |
| 资源 | bank=`splash`，build 分 `splash`／`splash_ocean`／`splash_snow` | 动画时长与循环性未核验 | [条目](../../../raw/current/scripts/fx.lua#L82-L122) |
| 关联 Prefab：ocean_splash_med1 | 另一组水面注册：海面水花／涟漪／游泳尾流；浮标落虚空才回落到本族 splash_ocean | — | [[reference/prefabs/ocean_splash_med1]] |

## 典型接入

### 借用基础水花或热物落水

- 前提与选择：投射物／物品落水需要表现时选 `splash`；模拟"热物体入水嘶声"选 `hot_splash`，其热度语义由生成者判定（floater 用温度下降量阈值，非物体标签）。
- 生效与撤销：本地表现收到 `animover` 后回池，调用者无需另行清理。
- 原版依据：floater 冷热分支 [floater.lua](../../../raw/current/scripts/components/floater.lua#L167-L199)。

```lua
local fx = SpawnPrefab(hot and "hot_splash" or "splash")
fx.Transform:SetPosition(x, y, z)
```

- 调整与验证：想复刻 floater 判定需自取物品 `inventoryitem` 温度前后差并与 `TUNING.FLOATER_HOT_SIZZLE_THRESHOLD` 比较；本版限制到最高 1/3，降幅须大于 0.25（[调参](../../../raw/current/scripts/tuning.lua#L9500-L9501)）。

## 常见陷阱与限制

- **误区：splash_ocean 已废弃**：数据行注释"for the old ocean"只说明资源来自旧海洋系统；触手书、海钓浮标落虚空、暗影流星、猴子便便与出图沉没回退当前仍在生成它。删改前先核对上述生成点。[条目](../../../raw/current/scripts/fx.lua#L335-L340)
- **边界：水花不等于加湿**：加湿由生成者调用 `wateryprotection:SpreadProtection` 等实现（雪球／水球路径）；`splash` 本身无任何组件。[雪球](../../../raw/current/scripts/prefabs/snowball_item.lua#L42-L46)
- **误区：hot_splash 自动跟随"火热"标签**：floater 的选择条件是落水前后 `inventoryitem` 温度百分比下降量，携带高温标签但温度已低不会触发热分支。[判定](../../../raw/current/scripts/components/floater.lua#L177-L183)
- `SetIsObstacle()` 关闭飞溅，并在主模拟解绑落地和离地回调。客户端附着的前后两层循环漂浮效果另走专用池，和 `splash` 落点动画分开。[障碍物](../../../raw/current/scripts/components/floater.lua#L71-L79)、[漂浮表现](../../../raw/current/scripts/components/floater.lua#L201-L217)
- **边界：动画是否循环未核验**：工厂调用一次 `SetBankAndPlayAnimation`，未显式传循环参数。[播放](../../../raw/current/scripts/prefabs/fx.lua#L140-L141)

## 验证记录

- 源码审阅：2026-10-30，Steam buildid 26230496。五条目配置、加载器协议、floater 冷热分支、frog／雪球／水球与 splash_ocean 五处生成点逐条核验；`splash` 大消费群仅代表例抽样，未穷举全部调用点。.po 名称键定向核验无结果。
- 游戏运行：未运行；水花视觉与音效触发时机未实测。

返回 [[index/reference/prefabs/fx-water-index|水面、航海与船件]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-1）。
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-07）。

- 2026-12-20 按 Steam buildid 27519578 核对。落水飞溅新增休眠门，温湿处理在前。热水花的延时声可被回池取消。玩家和隐士打滑给代理绑符号，与本地结束判断分开。仅静态核对，未实机测试。
