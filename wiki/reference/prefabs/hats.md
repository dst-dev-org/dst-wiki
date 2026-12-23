---
title: "帽子跟随层与帽灯特效族（lunarplanthat_fx 等 14 注册）"
created: "2026-11-05"
updated: "2026-12-20"
type: prefab
summary: "hats.lua 的 14 个附属注册。11 种 MakeFollowFx 跟随层包括霜鳍帽、小精灵帽与舞台眨眼，另有矿工帽和启迪之冠两盏灯、高礼帽暗影储物间代理。查生成、分端显示与清理。"
aliases: ["hats", "lunarplanthat_fx", "voidclothhat_fx", "wagpunkhat_fx", "inspectacleshat_fx", "rabbithat_fx", "pumpkinhat_fx", "bat_bosscorpsehat_fx", "shadow_thrall_parasitehat_fx", "mask_halfwit_fx", "iceskaterhat_fx", "iceskater_wfhat_fx", "霜鳍帽跟随层", "小精灵帽跟随层", "minerhatlight", "alterguardianhatlight", "tophat_container", "帽子跟随层", "帽灯", "矿工帽灯", "亮茄头盔跟随层", "虚空风帽跟随层", "兔帽跟随层", "南瓜帽脸"]
tags: [prefab, fx, server-client]
size_class: complex
dst_build: "steam-buildid:27519578"
sources: ["prefabs/hats.lua", "play_commonfn.lua", "play_the_veil.lua", "prefabs/wagpunkhat_classified.lua", "languages/chinese_s.po", "components/autojiggle.lua", "components/iceskater.lua", "containers.lua"]
reliability: verified
validation: source-reviewed
status: active
---

# 帽子跟随层与帽灯特效族（lunarplanthat_fx 等 14 注册）

## 快速判断

- `prefabs/hats.lua` 共注册 101 个 Prefab。[87 顶帽](../../../raw/current/scripts/prefabs/hats.lua#L8300-L8395)分见[[reference/prefabs/hats-armor|防护与战斗帽]]、[[reference/prefabs/hats-environment|环境与功能帽]]、[[reference/prefabs/hats-event|事件与装扮帽]]。本页覆盖 13 个纯 FX（11 个跟随层和 2 盏帽灯）及 1 个技术实体 `tophat_container`。11 个跟随层 [hats.lua#L8397-L8494](../../../raw/current/scripts/prefabs/hats.lua#L8397-L8494)、2 盏灯 [L8496-L8497](../../../raw/current/scripts/prefabs/hats.lua#L8496-L8497)、技术实体 [L8499](../../../raw/current/scripts/prefabs/hats.lua#L8499)
- 优先使用：查"帽子戴上看不到动画层／跟随层"或11 个跟随注册用[跟随层表](#注册与构造)；查"矿工帽／启迪之冠的灯"用帽灯条目；查"高礼帽暗影储物间代理"用 tophat_container；`tophat_shadow_fx`（魔术师高礼帽影子）不在本文件注册，见 [[reference/prefabs/tophat_shadow_fx|魔术师高礼帽影子特效]]。
- 重要副作用：跟随层壳是**无 AnimState 的联网壳**，可见动画层是每台非专服机器自建的非联网实体（`SpawnFollowFxForOwner`，3 层、南瓜帽 2 层）；壳 `persists=false`，其中 10 种随帽装备和卸下创建与移除，眨眼层由舞台剧本创建。帽灯是 Transform＋Light 的联网壳，同样 `persists=false`、随宿主开关移除。
- 修改边界：只覆盖 14 注册的工厂、生成点、端模型与清理；`MakeHat` 骨架与帽本体玩法只在[骨架辨析](#makehat-骨架与-fx-的关系)记到能解释 FX 触发的深度。`wagpunksteam_hat_up/down`（通用表蒸汽）由 [[reference/prefabs/wagpunksteam_hat_up|WAGpunk 装备蒸汽]] 页覆盖、`alterguardian_hat_equipped`（前后层）由 [[reference/prefabs/armor_lunarplant_glow_fx|装备与帽饰跟随光效]] 页覆盖，本页不重复展开。
- 名称：14 个注册名均无 `STRINGS.NAMES.*` 键（定向检索见[验证记录](#验证记录)），标题中文为已核验效果描述，**非官方译名**；宿主帽官方名仅正文指认用。

## MakeHat 骨架与 FX 的关系

`MakeHat(name)` 是 87 顶帽的参数化工厂：`fname = "hat_"..name`（动画 build）、`symname = name.."hat"`（bank 与**注册名**）；`simple()` 骨架建 Transform／AnimState／Network＋`MakeInventoryPhysics`＋`hat` 标签，主模拟装配 inventoryitem／inspectable／tradable／equippable（HEAD 槽）；无专属 fn 的帽落到 `default()`（= 裸 `simple()`）（[骨架](../../../raw/current/scripts/prefabs/hats.lua#L188-L235)、[default](../../../raw/current/scripts/prefabs/hats.lua#L273-L275)、[注册名推导](../../../raw/current/scripts/prefabs/hats.lua#L16-L20)）。

骨架与 FX 的分界：`MakeHat` 注册阶段只声明依赖。装备表现走符号 override（`_onequip`／`opentop_onequip`／`fullhelm_onequip` 把 build 的 `swap_hat` 符号盖到持有者身上，[基础三路](../../../raw/current/scripts/prefabs/hats.lua#L31-L171)），需要动画层的帽在自己的 onequip 回调里显式 `SpawnPrefab` FX 壳并调 `AttachToOwner`；需要照明的帽在开关回调里生成帽灯。`prefabs` 依赖数组只是声明（如 `lunarplant` 声明 `lunarplanthat_fx`），不证明生成。

## 注册与构造

### 共享工厂 MakeFollowFx（11 个跟随层的公共骨架）

壳构造：Transform＋Network（**无 AnimState**）→ `FX` 标签 → `colouraddersync` 组件 → `data.common_postinit`（逐帽 netvar 在此挂）→ `SetPristine` → 客户端把 `OnEntityReplicated` 设为重放跟随 → 主模拟 `AttachToOwner` 方法＋`persists=false`＋`master_postinit`（[工厂](../../../raw/current/scripts/prefabs/hats.lua#L8215-L8273)）。装配协议 `AttachToOwner`（主模拟装备或剧本回调调用）：`SetParent(owner.entity)` → 持有者有 colouradder 则 `AttachChild` → 有 `owningitem` 且带皮肤时写 `skinbuildhash` → **非专服**调 `SpawnFollowFxForOwner`（[装配](../../../raw/current/scripts/prefabs/hats.lua#L8223-L8238)；客户端复制走 [OnEntityReplicated](../../../raw/current/scripts/prefabs/hats.lua#L8216-L8221) 同路径）。

`SpawnFollowFxForOwner`（[实现](../../../raw/current/scripts/prefabs/hats.lua#L8195-L8213)）：按 `framebegin..frameend` 循环建 `createfn(i)` 的本地动画层，父挂持有者、`FollowSymbol(owner.GUID, 跟随符号, nil,nil,nil,true,nil,i-1)`——尾参按层序传帧序参数（同族用法见传送伞持换装层）；全套共享一个随机起始帧 `SetFrame(frame)` 保证相位一致；逐层 `highlightchild:SetOwner(owner)`；层引用存 `inst.fx` 列表，`OnRemoveEntity` 逐层 `Remove`，`colouraddersync` 的染色变化广播到全部层。跟随符号默认 `swap_hat`；`isfullhelm` 的帽还需 `owner.isplayer` 为真且持有者 build 含 `headbase_hat` 符号时才改跟 `headbase_hat`，否则仍回 `swap_hat`。

### 十一个跟随层差异

| 注册名 | 本地动画层（createfn） | netvar 扩展（common_postinit） | 差异与证据 |
|---|---|---|---|
| `lunarplanthat_fx` | bank `lunarplanthat`／build `hat_lunarplant`、循环 `idle1..3`、`glow01`／`float_top` 符号泛光＋半透明 | `skinbuildhash`（net_hash→非专服换 `SetSkin`） | 亮茄头盔（官方名"亮茄头盔"）全头盔跟随层；生成前先 Remove 旧层。[层](../../../raw/current/scripts/prefabs/hats.lua#L7459-L7484)、[皮肤同步](../../../raw/current/scripts/prefabs/hats.lua#L7501-L7506)、[注册](../../../raw/current/scripts/prefabs/hats.lua#L8412-L8419) |
| `voidclothhat_fx` | bank `voidclothhat`／build `hat_voidcloth`、循环 `idle1..3` | `buffed`（net_bool→`idle*_powerup[_pre/pst]` 换装）＋`skinbuildhash` | 虚空风帽暗影 buff 层数驱动 powerup 动画；`IsCurrentAnimation` 判重防重播。[buff 换装](../../../raw/current/scripts/prefabs/hats.lua#L7530-L7549)、[注册](../../../raw/current/scripts/prefabs/hats.lua#L8420-L8427) |
| `wagpunkhat_fx` | bank `wagpunkhat`（5 个可选 build 资产）／build `hat_wagpunk`、循环 `idle1..3` | `level`（net_tinybyte→按 2-5 级切 bank `hat_wagpunk_02..05` 并向持有者推 `wagpunk_changelevel`） | W.A.R.B.I.S. 头戴齿轮的等级外壳；等级由 targettracker 时间阶段写（蒸汽表现另页）。[等级切换](../../../raw/current/scripts/prefabs/hats.lua#L7360-L7381)、[注册](../../../raw/current/scripts/prefabs/hats.lua#L8428-L8438) |
| `inspectacleshat_fx` | bank `inspectacleshat`／build `hat_inspectacles`、初始 `off1..3`、`led_on` 泛光 | `ledstate`（0 关/1 冷却闪烁/2 开）→ activate/deactivate 动画＋LED 符号 override＋**本地闪烁任务**；壳带 SoundEmitter（非专服本地播激活音） | 检查专用镜的小游戏信号层：`SetLedEnabled` 换 `led_off→led_on` 符号并调泛光；blink 周期 0.1/0.75/1.5 秒三档。[LED 协议](../../../raw/current/scripts/prefabs/hats.lua#L7599-L7692)、[注册](../../../raw/current/scripts/prefabs/hats.lua#L8439-L8445) |
| `rabbithat_fx` | bank `rabbithat`／build `rabbit_build`＋`AddOverrideBuild("hat_rabbit")`、循环 `idle1..3`；`insane` 状态客户端换 `beard_monster` build | `iswinter`（net_bool→换 `rabbit_winter_build`） | 洞穴花环（官方名）的活兔层：胡子怪物状态与冬季皮毛都换 build。[层](../../../raw/current/scripts/prefabs/hats.lua#L7694-L7717)、[冬季](../../../raw/current/scripts/prefabs/hats.lua#L7719-L7732)、[注册](../../../raw/current/scripts/prefabs/hats.lua#L8446-L8458) |
| `pumpkinhat_fx` | bank `pumpkinhat`／build `hat_pumpkin`、`idle1..2`（**两层**）、三张脸符号描边常亮 LightOverride 0.3；EightFaced | `face`（net_ushortint：5bit 右眼/5bit 左眼/5bit 嘴）→逐层 override 脸符号＋夜晚开脸灯；非专服挂 updatelooper 逐帧呼吸灯 | 无面南瓜（官方名）的雕刻脸：`CopyFaceSymbols` 从帽本体复制脸数据；光照是符号加色／乘色＋Bloom 的正弦呼吸（[实现](../../../raw/current/scripts/prefabs/hats.lua#L7766-L7845)）。[层](../../../raw/current/scripts/prefabs/hats.lua#L7737-L7764)、[脸解码](../../../raw/current/scripts/prefabs/hats.lua#L7915-L7931)、[注册](../../../raw/current/scripts/prefabs/hats.lua#L8459-L8467) |
| `bat_bosscorpsehat_fx` | bank `bat_bosscorpsehat`／build `hat_bat_bosscorpse`、`idle1..3` | `skinbuildhash`＋0 帧任务向持有者推 `startbatcorpsehatdrain`（onremove 时推 stop）；持有者带 `locomotor` 标签时给壳加 `autojiggle`（进入跑动时 `swing_loop1..3`、停步等单次回调播 `settle1..3`） | 蝙蝠帽（官方名）尸体随步晃动层；drain 事件归 HUD 与头盔衰变玩法。[init](../../../raw/current/scripts/prefabs/hats.lua#L8005-L8035)、[jiggle](../../../raw/current/scripts/prefabs/hats.lua#L7982-L8003)、[注册](../../../raw/current/scripts/prefabs/hats.lua#L8468-L8475) |
| `shadow_thrall_parasitehat_fx` | bank／build `hat_shadow_thrall_parasite`、循环 `idle1..3` | 壳带 SoundEmitter＋`talker` 组件（`MakeChatter`、紫色聊天字） | 虚空面具（宿主怪官方名"虚空面具"，帽本体无 NAMES 键）寄生状态的脸说话层：帽本体 `SaySpeechLine` 指到 FX 的 talker，宿主死亡／被寄生者退场时随帽移除。[talker](../../../raw/current/scripts/prefabs/hats.lua#L7413-L7436)、[层](../../../raw/current/scripts/prefabs/hats.lua#L7438-L7457)、[注册](../../../raw/current/scripts/prefabs/hats.lua#L8404-L8410) |
| `mask_halfwit_fx` | bank `mask_halfwithat`／build `hat_mask_halfwit`、播 `blink` **一次**＋`animover` 自删（11 种中唯一监听本地 animover 自删） | 无 netvar | 蠢人面具（官方名"蠢人面具"）的眨眼层：**帽本体不生成它**，唯一生成点在舞台剧剧本（见生成点表）。[层](../../../raw/current/scripts/prefabs/hats.lua#L7390-L7411)、[注册](../../../raw/current/scripts/prefabs/hats.lua#L8397-L8402) |
| `iceskaterhat_fx` | bank `iceskaterhat`／build `hat_iceskater`，`idle1..3` | 壳的 `showice` 默认真。主模拟 `ShowIce`／`HideIce` 在值变化时直接刷新，客户端监听 `showicedirty`。已有本地层才逐层显隐 `ICE` | [霜鳍帽](../../../raw/current/scripts/languages/chinese_s.po#L346850-L346852)耗尽隐藏冰层，修好恢复。[本地层](../../../raw/current/scripts/prefabs/hats.lua#L8037-L8056)、[显示同步](../../../raw/current/scripts/prefabs/hats.lua#L8111-L8150)、[注册](../../../raw/current/scripts/prefabs/hats.lua#L8476-L8484) |
| `iceskater_wfhat_fx` | bank `iceskater_wfhat`／build `hat_iceskater_wf`，`idle1..3` | 无独立冰层开关。第一层加 `SoundEmitter` 并用作 `sfx` | [小精灵帽](../../../raw/current/scripts/languages/chinese_s.po#L346860-L346862)进入晃动循环后第 4 帧起每 8 帧响铃，单次晃动取消循环并响铃。每次有 50% 机会在 2 帧后再响一次。[层与音源](../../../raw/current/scripts/prefabs/hats.lua#L8152-L8179)、[铃音与动画](../../../raw/current/scripts/prefabs/hats.lua#L8068-L8109)、[注册](../../../raw/current/scripts/prefabs/hats.lua#L8485-L8494) |

两种滑冰帽都建三层本地动画，跟随 `swap_hat`。和蝙蝠帽一样，持有者有 `locomotor` 标签才给壳加 `autojiggle`。换持有者时它重绑滑冰启停事件。玩家处于滑冰循环时，正 `dt` 的第 20、42 帧可触发单次晃动，首次识别非预备阶段也可能触发。滑冰能力另由玩家的 `iceskater` 生成 `iceskater_fx`。[挂接](../../../raw/current/scripts/prefabs/hats.lua#L8058-L8066) [绑定](../../../raw/current/scripts/components/autojiggle.lua#L12-L43) [帧判定](../../../raw/current/scripts/components/autojiggle.lua#L103-L143) [回调选择](../../../raw/current/scripts/components/autojiggle.lua#L175-L193) [运动特效](../../../raw/current/scripts/components/iceskater.lua#L144-L153)

### 两盏帽灯与一个技术实体

| 注册名 | 构造 | 差异与证据 |
|---|---|---|
| `minerhatlight` | Transform＋Light＋Network → `FX` 标签 → 固定光参 falloff 0.4／intensity 0.7／radius 2.5／色 (180,195,150)（暖绿） → SetPristine → 主模拟 `persists=false` | 纯 Light 壳无 AnimState；色温永不变化；矿工帽 fueled 链开关（见生成点表）。[工厂](../../../raw/current/scripts/prefabs/hats.lua#L7287-L7310)、[注册](../../../raw/current/scripts/prefabs/hats.lua#L8496) |
| `alterguardianhatlight` | 同构；falloff 0.5／intensity 0.8／radius 4、**工厂不设色** | 启迪之冠激活时生成；颜色由帽的 `alterguardianhat_updatelight` 按[5 个槽位](../../../raw/current/scripts/containers.lua#L1797-L1824)内孢子红绿蓝计数动态写（无孢子时回落矿工帽同色），与月种玩法结算同函数。[槽数取值](../../../raw/current/scripts/containers.lua#L9-L16)、[配置](../../../raw/current/scripts/prefabs/hats.lua#L3686-L3688)、[工厂](../../../raw/current/scripts/prefabs/hats.lua#L7312-L7334)、[调色](../../../raw/current/scripts/prefabs/hats.lua#L3405-L3429)、[注册](../../../raw/current/scripts/prefabs/hats.lua#L8497) |
| `tophat_container` | Network（**无 Transform**）→ `CLASSIFIED` 标签＋`Hide()` → `container_proxy` 组件 → SetPristine → 主模拟 `SetMaster(暗影储物维度容器)`＋`persists=false` | 高礼帽变魔术师工具后开暗影储物间的隐藏会话代理：无场景实体、只做容器 classified 转发；会话由 magiciantool 开始／停止管理，协议见 [[reference/components/container-proxy|container_proxy 组件]] 和 [[reference/components/magiciantool|magiciantool 组件]]，库存见 [[reference/prefabs/magician_chest#暗影共享储藏|暗影共享储藏]]。[工厂](../../../raw/current/scripts/prefabs/hats.lua#L8277-L8298) |

## 关联机制导航

### 生成点与宿主调用

在 `scripts/` 下对 14 个注册名逐一检索 Lua 字面 `SpawnPrefab`。13 个来自帽本体回调，舞台剧本另生成眨眼层。下表只计生成语句，不含依赖声明。

| 注册名 | 生成语句（file:line） | 触发条件与宿主链 |
|---|---|---|
| `minerhatlight` | [hats.lua#L681](../../../raw/current/scripts/prefabs/hats.lua#L677-L692) | `miner_turnon`：装备或装备中加燃料时检查余量。非空且旧灯无效或不存在才创建，有持有者才 `SetParent(owner.entity)`。[加油](../../../raw/current/scripts/prefabs/hats.lua#L739-L743) |
| `alterguardianhatlight` | [hats.lua#L3480](../../../raw/current/scripts/prefabs/hats.lua#L3451-L3484) | `alterguardian_activate`：装备初查 `GetPercent()`，`sanitydelta` 改查 `GetPercentWithPenalty()`，均须高于 `SANITY_BECOME_ENLIGHTENED_THRESH`。[初查](../../../raw/current/scripts/prefabs/hats.lua#L3579-L3585) [监听](../../../raw/current/scripts/prefabs/hats.lua#L3515-L3522)；同时生成的前后层 `alterguardian_hat_equipped` 归 armor_lunarplant_glow_fx 页 |
| `lunarplanthat_fx` | [hats.lua#L3820](../../../raw/current/scripts/prefabs/hats.lua#L3814-L3828) | `lunarplant_onequip`（每次装备重建：先 Remove 旧层）；`owningitem` 指回帽后 `AttachToOwner` |
| `voidclothhat_fx` | [hats.lua#L4048](../../../raw/current/scripts/prefabs/hats.lua#L4042-L4053) | `voidcloth_onequip`；同上模式；buff 层数由影子武器 attackother 链写 `buffed` |
| `wagpunkhat_fx` | [hats.lua#L4464](../../../raw/current/scripts/prefabs/hats.lua#L4450-L4469) | `wagpunk_onequip`；生成即 `level:set(1)`，后续等级由 targettracker 时间阶段写 |
| `inspectacleshat_fx` | [hats.lua#L4947](../../../raw/current/scripts/prefabs/hats.lua#L4941-L4954) | `inspectacles_onequip`；信号等级决定初始 ledstate |
| `rabbithat_fx` | [hats.lua#L5275](../../../raw/current/scripts/prefabs/hats.lua#L5269-L5278) | `rabbit_equip`；生成后立即写 `iswinter` 季节形态 |
| `pumpkinhat_fx` | [hats.lua#L5868](../../../raw/current/scripts/prefabs/hats.lua#L5851-L5871) | `pumpkin_onequip`；生成后 `CopyFaceSymbols` 从帽本体同步雕刻脸 |
| `shadow_thrall_parasitehat_fx` | [hats.lua#L5634](../../../raw/current/scripts/prefabs/hats.lua#L5625-L5638) | `shadowthrall_parasite_onequip`：寄生面具装备即生成；宿主获得 combat retarget／talker 接管等寄生玩法 |
| `bat_bosscorpsehat_fx` | [hats.lua#L6566](../../../raw/current/scripts/prefabs/hats.lua#L6533-L6568) | `bat_bosscorpse_onequip`；`owningitem` 指回帽（供皮肤同步） |
| `iceskaterhat_fx` | [iceskater_onequip](../../../raw/current/scripts/prefabs/hats.lua#L6833-L6846) | 先移除旧壳，挂接后若已耗尽立即 `HideIce()`。后续随[耗尽和修补](../../../raw/current/scripts/prefabs/hats.lua#L6859-L6895)切换 |
| `iceskater_wfhat_fx` | [iceskater_wf_onequip](../../../raw/current/scripts/prefabs/hats.lua#L6977-L6986) | 先移除旧壳再挂接。两顶帽的穿脱与消耗见[[reference/prefabs/hats-environment|滑冰帽]] |
| `mask_halfwit_fx` | **[play_commonfn.lua#L68](../../../raw/current/scripts/play_commonfn.lua#L65-L71)** | 舞台剧《The Veil》的 `do_mask_blink` 台词动作（[play_the_veil.lua#L151](../../../raw/current/scripts/play_the_veil.lua#L151-L151)）：扮 HALFWIT 角色的演员临时获得眨眼层；hats.lua 的 mask_halfwit 帽本体从不生成它（`prefabs` 数组仅声明） |
| `tophat_container` | [hats.lua#L912](../../../raw/current/scripts/prefabs/hats.lua#L910-L922) | `top_onstartusing`：魔术师高礼帽开始使用时生成，停止使用／关闭容器时移除 |

南瓜帽另有**清单外连带本地实体**：帽本体掉在地上且 `showface` 时，`pumpkin_onshowfacedirty` 用 `CreateEntity` 直构一个非联网"地面脸"层跟 `follow_face` 符号（[实现](../../../raw/current/scripts/prefabs/hats.lua#L5896-L5941)）——未注册 Prefab，不属于本页 14 注册，随帽本体字段 `groundfx` 清理。

### 端模型与同步

| 层次 | 事实 | 证据 |
|---|---|---|
| 联网壳 | 11 个跟随层＋2 盏灯都是 Transform＋Network 的联网壳；壳上无动画（除南瓜脸 netvar 与灯参），可见内容在非联网层 | [MakeFollowFx 工厂](../../../raw/current/scripts/prefabs/hats.lua#L8240-L8270)、[灯工厂](../../../raw/current/scripts/prefabs/hats.lua#L7287-L7334) |
| 本地动画层 | 每台非专服机器（客户端由 `OnEntityReplicated` 触发）经 `SpawnFollowFxForOwner` 自建 2-3 个非联网动画实体，父挂持有者＋FollowSymbol；专服零本地层 | [非专服门控](../../../raw/current/scripts/prefabs/hats.lua#L8234-L8237) |
| netvar 面向客户端 | 逐帽扩展的 net_* 变量（level／buffed／skinbuildhash／iswinter／ledstate／face／showice）都注册在联网壳上、按各自回调在非专服或客户端监听——本地层换 build／动画；`inspectacleshat_fx`／`shadow_thrall_parasitehat_fx` 的 SoundEmitter／talker 挂在联网壳上，激活音在**各客户端本地**播放 | [wagpunk 等级](../../../raw/current/scripts/prefabs/hats.lua#L7383-L7388)、[inspectacles 音](../../../raw/current/scripts/prefabs/hats.lua#L7640-L7644)、[postinit 挂点](../../../raw/current/scripts/prefabs/hats.lua#L8250-L8254) |
| 染色同步 | 壳的 `colouraddersync` 把持有者染色逐层 `SetAddColour`；`highlightchild` 每层独立 SetOwner，随属主同步高亮 | [染色](../../../raw/current/scripts/prefabs/hats.lua#L8189-L8193)、[高亮](../../../raw/current/scripts/prefabs/hats.lua#L8205) |

### 清理路径

| 注册名 | 生成侧移除 | 层体兜底 | 证据 |
|---|---|---|---|
| 10 个帽装备跟随层（lunarplant／voidcloth／wagpunk／inspectacles／rabbit／pumpkin／shadow_thrall_parasite／bat_bosscorpse／iceskater／iceskater_wf） | 帽 `onunequip`（及重建路径的 onequip 前置 Remove）显式 `Remove` 壳；壳 `OnRemoveEntity` 逐层 Remove 本地动画 | 本地层不靠动画结束清理 | [霜鳍帽卸下](../../../raw/current/scripts/prefabs/hats.lua#L6848-L6857)、[小精灵帽卸下](../../../raw/current/scripts/prefabs/hats.lua#L6988-L6996)、[FollowFx_OnRemoveEntity](../../../raw/current/scripts/prefabs/hats.lua#L8183-L8187)、[lunarplant 卸下](../../../raw/current/scripts/prefabs/hats.lua#L3830-L3836)、[parasite 卸下](../../../raw/current/scripts/prefabs/hats.lua#L5724-L5727) |
| `mask_halfwit_fx` | 剧本的 `do_mask_blink` 只创建并挂接壳。本地层 `animover` 只删本地动画，不删联网壳；壳若无人 `Remove` 会残留，演员实体退场是否连带壳未核验 | 唯一自带本地自删的跟随层 | [层自删](../../../raw/current/scripts/prefabs/hats.lua#L7408) |
| `minerhatlight` | `miner_turnoff`（卸帽／掉落／装到模型／燃料耗尽）Remove；帽 `OnRemoveEntity` 兜底 Remove | 无 | [turnoff](../../../raw/current/scripts/prefabs/hats.lua#L695-L709)、[onremove](../../../raw/current/scripts/prefabs/hats.lua#L751-L755) |
| `alterguardianhatlight` | `alterguardian_deactivate`（理智回落）Remove；卸帽也显式移除灯，帽自身的移除回调直接清理前后层 | 无 | [卸帽](../../../raw/current/scripts/prefabs/hats.lua#L3600-L3622)、[移除回调](../../../raw/current/scripts/prefabs/hats.lua#L3644-L3654)、[deactivate](../../../raw/current/scripts/prefabs/hats.lua#L3486-L3495) |
| 关联 Prefab：forcefieldfx | 对照见 [[reference/prefabs/forcefieldfx]] | 同层同族；本页只保留自身差异 | [[reference/prefabs/forcefieldfx]] |
| `tophat_container` | `top_onstopusing`／`top_onclose`（关容器即停用魔术工具）Remove | 无 | [onstopusing](../../../raw/current/scripts/prefabs/hats.lua#L924-L934) |

## 典型接入

### 给装备做三层跟随层

- 前提与选择：需要"随装备符号走、随持有者染色、每端自建动画"的表现时，复刻 MakeFollowFx 模式：联网壳＋`colouraddersync`＋`AttachToOwner` 协议＋非专服 `SpawnFollowFxForOwner`。示例只展示装备侧，需另注册 `myhat_fx` 并实现同类工厂。`MakeFollowFx` 是本文件局部函数。
- 生效与撤销：装备回调里 `SpawnPrefab` → 设 `owningitem`（皮肤同步需要）→ `AttachToOwner(owner)`；卸下回调**必须显式 Remove**，避免旧壳与动画层残留。
- 原版依据：[lunarplant_onequip](../../../raw/current/scripts/prefabs/hats.lua#L3814-L3828)（重建式写法）、[rabbit_equip](../../../raw/current/scripts/prefabs/hats.lua#L5269-L5278)（带状态初值写法）。

```lua
-- 服务端：在装备回调里挂三层跟随层（复刻 lunarplant 模式）
local function myhat_onequip(inst, owner)
    if inst.fx ~= nil then
        inst.fx:Remove()
    end
    inst.fx = SpawnPrefab("myhat_fx")   -- MakeFollowFx 注册的联网壳
    inst.fx.owningitem = inst           -- 供 skinbuildhash 皮肤同步
    inst.fx:AttachToOwner(owner)        -- SetParent + 非专服建本地三层
end
```

- 调整与验证：替换点为注册名与 `MakeFollowFx` 的 `createfn`／netvar 扩展；客户端须实现 `OnEntityReplicated`，取得父实体才重放装配。示例只做语法检查，未在游戏内执行。

## 常见陷阱与限制

- **误区：`mask_halfwit_fx` 由蠢人面具装备生成。** 帽本体（`mask_halfwithat`）的 onequip 是普通 mask 装备，从不引用该 FX；唯一生成点在《The Veil》舞台剧台词动作 `do_mask_blink`，给演员临时挂眨眼层。`prefabs = { "mask_halfwit_fx" }` 只是资源依赖声明。[帽装备](../../../raw/current/scripts/prefabs/hats.lua#L2731-L2751)、[剧本生成](../../../raw/current/scripts/play_the_veil.lua#L151-L151)
- **边界：跟随层不决定帽的静态外观。** 帽的可见外观有静态符号与全跟随层两类：多数帽走 `swap_hat` override，但亮茄头盔 `swap_hat` 为空、外观全靠 follow symbols，蝙蝠帽也有清 `swap_hat` 的装备路径；不能一概说“帽的可见外观仍靠 `swap_hat`”。本地层是叠在符号上的附加动画，清理责任仍在帽回调。[符号 override](../../../raw/current/scripts/prefabs/hats.lua#L31-L47)、[亮茄注释](../../../raw/current/scripts/prefabs/hats.lua#L3814-L3824)、[蝙蝠帽](../../../raw/current/scripts/prefabs/hats.lua#L6533-L6539)
- **边界：本地层的相位靠共享随机帧对齐。** 2-3 层用同一个 `math.random` 帧 `SetFrame`，而 `FollowSymbol` 尾参的帧序参数按层序写死——复制该工厂时漏掉其中一处会出现三层错位。[对齐](../../../raw/current/scripts/prefabs/hats.lua#L8198-L8206)
- **边界：`inspectacleshat_fx` 的激活音是各端本地播。** SoundEmitter 挂在联网壳上，但 `ledstatedirty` 处理器只在非专服注册并带"local fx on clients"注释——同一信号每台客户端各响一次，不做网络音频同步。[注释](../../../raw/current/scripts/prefabs/hats.lua#L7640-L7643)
- **边界：`pumpkinhat_fx` 只有两层，且 fullhelm 路径有条件。** 与多数 3 层跟随层不同；`isfullhelm` 只在 `owner.isplayer` 且持有者 build 含 `headbase_hat` 时才改跟 `headbase_hat`，否则回 `swap_hat`——其他 fullhelm 帽（亮茄、虚布）也受同一条件约束，不能统一写成“其余十个都跟 `swap_hat`”。地面展示态的“脸”另由帽本体的未注册直构实体承担，不要把 `pumpkinhat_fx` 当地面显示用。[工厂帧区间](../../../raw/current/scripts/prefabs/hats.lua#L8459-L8467)、[地面脸](../../../raw/current/scripts/prefabs/hats.lua#L5896-L5941)、[符号选择](../../../raw/current/scripts/prefabs/hats.lua#L8195-L8199)
- **误区：`wagpunkhat_classified` 也是 hats.lua 的 FX。** 它是 W.A.R.B.I.S. 帽的 classified 说话代理，注册在独立文件 `wagpunkhat_classified.lua`（[注册](../../../raw/current/scripts/prefabs/wagpunkhat_classified.lua#L146-L146)），hats.lua 只是生成方（[L4633](../../../raw/current/scripts/prefabs/hats.lua#L4629-L4636)）；不属本页 14 注册。
- **边界：帽灯另查燃料或理智。** `minerhatlight` 的开关挂在 fueled 消耗链上，燃料耗尽会灭灯，仅已装备且有持有者时推 `torchranout`，帽本体仍保留；`alterguardianhatlight` 只在理智激活窗口存在——直接 `SpawnPrefab` 复用得不到开关协议。[miner_perish](../../../raw/current/scripts/prefabs/hats.lua#L721-L737)

## 验证记录

- `steam-buildid:27519578` 静态核对 87 顶帽、11 种跟随层、2 盏灯、1 个代理及后 14 项的 Lua 字面生成点与简中名称键。两种新跟随层无独立名称键。复核滑冰帽晃动、音源、耗尽显隐与清理，未实测首帧同步和声音。
- 以下为历史源码审阅。2026-11-05，steam-buildid:26335394（实读 `raw/current/BUILD.txt`）。完整读取 `prefabs/hats.lua` 的注册区（`MakeHat` 骨架／`MakeFollowFx` 工厂／全部 12 个 FX 工厂函数与 return 注册清单 L7860-L8038）与 12 注册各自的生成／清理回调（miner L654-L787、top L902-L1004、alterguardian L3370-L3522、lunarplant L3814-L3836、voidcloth L4042-L4064、wagpunk L4400-L4660、inspectacles L4890-L4974、rabbit L5249-L5286、shadow_thrall_parasite L5560-L5798、pumpkin L5820-L5947、bat_bosscorpse L6530-L6604）；完整读取 `play_commonfn.lua`（do_mask_blink 及其舞台剧上下文）并按需读取 `play_the_veil.lua` 调用行、`prefabs/wagpunkhat_classified.lua` 注册行。
- 穷举复核：对 12 个注册名在 `raw/current/scripts` 全域 `grep -rn "注册名" --include=*.lua` 反查——9 个 `*hat_fx` 的 SpawnPrefab 仅命中正文生成点表所列语句；`minerhatlight`／`alterguardianhatlight` 命中 hats.lua 生成＋依赖声明＋注册；`mask_halfwit_fx` 在 hats.lua 仅命中声明与注册，**生成点唯一在 play_commonfn.lua:68**；`tophat_container` 命中 hats.lua 生成／声明／注册与 components/container-proxy.md 引述。`hats.lua` return 清单实数：85 `MakeHat`＋9 `MakeFollowFx`＋3 `Prefab`＝97 注册，与台账"85 帽＋11 FX＋1 技术实体"一致。
- 名称核验：`languages/chinese_s.po` 定向检索——`MINERHATLIGHT`／`ALTERGUARDIANHATLIGHT`／`MASK_HALFWIT_FX`／`SHADOW_THRALL_PARASITEHAT_FX`／`LUNARPLANTHAT_FX`／`VOIDCLOTHHAT_FX`／`WAGPUNKHAT_FX`／`INSPECTACLESHAT_FX`／`RABBITHAT_FX`／`PUMPKINHAT_FX`／`BAT_BOSSCORPSEHAT_FX`／`TOPHAT_CONTAINER` 均无 `STRINGS.NAMES.*` 键。宿主官方名（正文指认用）：`LUNARPLANTHAT`＝"亮茄头盔"（[po](../../../raw/current/scripts/languages/chinese_s.po#L347634-L347637)）、`MINERHAT`＝"矿工帽"（[po](../../../raw/current/scripts/languages/chinese_s.po#L348229-L348232)）、`TOPHAT`＝"高礼帽"（[po](../../../raw/current/scripts/languages/chinese_s.po#L353274-L353277)）、`RABBITHAT`＝"洞穴花环"（[po](../../../raw/current/scripts/languages/chinese_s.po#L351209-L351212)）、`PUMPKINHAT`＝"无面南瓜"（[po](../../../raw/current/scripts/languages/chinese_s.po#L350114-L350117)）、`BAT_BOSSCORPSEHAT`＝"蝙蝠帽"（[po](../../../raw/current/scripts/languages/chinese_s.po#L341934-L341937)）、`INSPECTACLESHAT`＝"检查专用镜"（[po](../../../raw/current/scripts/languages/chinese_s.po#L346899-L346902)）、`MASK_HALFWITHAT`＝"蠢人面具"（[po](../../../raw/current/scripts/languages/chinese_s.po#L347904-L347907)）、`VOIDCLOTHHAT`＝"虚空风帽"（[po](../../../raw/current/scripts/languages/chinese_s.po#L354149-L354152)）、`WAGPUNKHAT`＝"W.A.R.B.I.S.头戴齿轮"（[po](../../../raw/current/scripts/languages/chinese_s.po#L354249-L354252)）、`ALTERGUARDIANHAT`＝"启迪之冠"（[po](../../../raw/current/scripts/languages/chinese_s.po#L341244-L341247)）、`SHADOWTHRALL_PARASITE`＝"虚空面具"（[po](../../../raw/current/scripts/languages/chinese_s.po#L352014-L352017)，宿主怪名；帽本体 `shadow_thrall_parasitehat` 无 NAMES 键）。
- 分档说明：`size_class: complex`——跟随层共享参数化工厂且逐帽 netvar 扩展各异；"联网壳＋多本地层＋共享随机相位＋ colouraddersync 广播"的端模型必须整体对照说明；生成点横跨 hats.lua 与舞台剧剧本两个体系；清理分四类（帽回调显式 Remove／animover 自删／fueled 链／容器会话），超出 standard 单页容量。
- 未覆盖：各顶帽本体的玩法组件与获取途径；`wagpunksteam_hat_up/down`（归 wagpunksteam_hat_up 页）、`alterguardian_hat_equipped` 前后层（归 armor_lunarplant_glow_fx 页）、`tophat_shadow_fx`／`tophat_swirl_fx`／`tophat_using_shadow_fx`（归 tophat_shadow_fx 页）、`wagpunkhat_classified`、`alterguardianhat_projectile` 等连带生成物；南瓜帽地面脸直构实体的完整行为；动画包内容与观感；皮肤 build 的实际资源。
- 结构检查：`validate_page.py` 与 `validate_source_links.py --strict` 结果见本页交付记录。
- 游戏运行：未运行；`validation` 保持 `source-reviewed`。

- 第 15 轮补正（2026-11-07）：删除演员退场连带删壳保证、拆分静态符号与全跟随层、补 fullhelm 的 owner／symbol 条件；同步维护日期。

- 2026-12-20 按 Steam buildid 27519578 核对。87 顶帽外有 11 种跟随层、2 盏灯和 1 个代理。新增两种跟随层各建三层，霜鳍帽同步显冰，小精灵帽第一层发声。运动特效由玩家组件另建。仅静态核对，未实机测试。

## 相关链接

- [[reference/prefabs/tophat_shadow_fx|魔术师高礼帽影子特效]]（高礼帽的另一套影子 FX，注册在独立文件 tophat_shadow_fx.lua）
- [[reference/prefabs/armor_lunarplant_glow_fx|装备与帽饰跟随光效]]（启迪之冠前后层 `alterguardian_hat_equipped` 与帽片符号跟随的主要页）
- [[reference/prefabs/wagpunksteam_hat_up|WAGpunk 装备蒸汽]]（W.A.R.B.I.S. 帽等级阶段的蒸汽表现，与 wagpunkhat_fx 同帽协作）
- [[reference/prefabs/wormlight|灯具与生物光源的附属光／FX 实体]]（其他光源类附属实体的族页）
- 返回 [[index/reference/prefabs/fx-skin-index|皮肤与装备挂件]]（装备）
