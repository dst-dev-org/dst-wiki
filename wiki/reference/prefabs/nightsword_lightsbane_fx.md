---
title: "魔光剑攻击像素粒子特效（nightsword_lightsbane_fx）"
created: "2026-10-29"
updated: "2026-12-20"
type: prefab
summary: "暗夜剑魔光剑皮肤的挥击像素风粒子爆发：像素化 reveal 烟与 pixel 纹理火星，攻击动画 0.13 秒处一次性喷出，envelope 沿用 sharp 命名。"
aliases: ["nightsword_lightsbane_fx", "魔光剑特效", "魔光剑", "Lightsbane", "暗夜剑皮肤特效"]
tags: [prefab, fx, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/nightsword_lightsbane_fx.lua", "prefabs/nightsword_sharp_fx.lua", "prefabs/skinprefabs.lua", "prefabskin.lua", "constants.lua", "emitters.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 魔光剑攻击像素粒子特效（nightsword_lightsbane_fx）

## 快速判断

- 职责与适用：暗夜剑皮肤“魔光剑”（nightsword_lightsbane）的挥击粒子实体：联网 FX 壳加本地 VFXEffect，宿主装备时挂到持剑者身上跟随武器符号，攻击动画 0.13 秒处一次性爆发；无组件、无声音、无光照，不改变武器数值。[工厂](../../../raw/current/scripts/prefabs/nightsword_lightsbane_fx.lua#L118-L135)
- 优先使用：查“魔光剑／Lightsbane／暗夜剑皮肤攻击特效”选本页；同族 [[reference/prefabs/nightsword_cotl_fx]]／[[reference/prefabs/nightsword_curve_fx]]／[[reference/prefabs/nightsword_sharp_fx]]／[[reference/prefabs/nightsword_wizard_fx]] 为同一模板改参，装备生成协议完全一致。
- 重要副作用：烟走像素化 reveal 着色器（vfx_particle_pixelated_reveal.ksh），烟粒初始角度只取 0/90/180/270 四档——像素风；发射循环用 `> 1` 判断，设定数各少发一粒。[烟粒角度](../../../raw/current/scripts/prefabs/nightsword_lightsbane_fx.lua#L90-L97)、[循环](../../../raw/current/scripts/prefabs/nightsword_lightsbane_fx.lua#L201-L209)
- 修改边界：专用服务器提前返回不建粒子；客户端各自本地发射；骑乘抑制读取宿主 rider 组件、仅主模拟有效。[端分界](../../../raw/current/scripts/prefabs/nightsword_lightsbane_fx.lua#L128-L135)

## 注册与构造

| 注册名／变体 | 工厂与初始化分界 | 差异与证据 |
|---|---|---|
| `nightsword_lightsbane_fx` | fn：Transform＋Network＋FX 标签 → SetPristine → 专服早退 → 注册 envelope 并配 VFXEffect（2 发射器）→ EmitterManager 回调 | 单一注册。烟（0 号，上限 32，寿命 1.2s，animsmoke.tex＋像素化 reveal）、火星（1 号，上限 128，寿命 0.4s，fx/pixel.tex＋add＋bloom，AddParticle 无 UV）；烟 envelope 缩放 0.4→0.8 递增，火星恒定 0.8。[构造](../../../raw/current/scripts/prefabs/nightsword_lightsbane_fx.lua#L137-L163)、[注册](../../../raw/current/scripts/prefabs/nightsword_lightsbane_fx.lua#L218) |

皮肤 `STRINGS.SKIN_NAMES.nightsword_lightsbane` 官方译名“魔光剑”（msgid Lightsbane）；未发现该 FX 注册名的 NAMES 翻译条目，标题中“攻击像素粒子特效”为已核验效果描述，非官方译名。[译名](../../../raw/current/scripts/languages/chinese_s.po#L404350-L404352)

## 关联机制导航

| 类型／对象 | 本 Prefab 如何使用 | 变体、端与生效条件 | Wiki／源码入口及证据 |
|---|---|---|---|
| 来源皮肤 nightsword_lightsbane | fx_prefab 单项存入 SKIN_FX_PREFAB；皮肤 init_fn 仅主模拟读第 1 项存 inst.vfx_fx 并挂 equipped／unequipped／onremove 监听 | 监听在武器实体上；联网实体复制到各端 | [皮肤定义](../../../raw/current/scripts/prefabs/skinprefabs.lua#L9036-L9047)、[映射保存](../../../raw/current/scripts/prefabskin.lua#L4153-L4155)、[初始化](../../../raw/current/scripts/prefabskin.lua#L3290-L3306) |
| 宿主装备协议 | equipped 时 SpawnPrefab → SetParent(data.owner) → FollowSymbol(owner, "swap_object", 0, -100, 0)；unequipped／onremove 直接 Remove | FX 挂持剑者；再装备生成新实例 | [equipped](../../../raw/current/scripts/prefabskin.lua#L3272-L3281)、[清理](../../../raw/current/scripts/prefabskin.lua#L3283-L3288) |
| 发射驱动：EmitterManager | AddEmitter(inst, nil, fn) 无限寿命注册，每 tick 调回调；实体移除时自动反注册 | 非专服各端独立运行；无父级时空转 | [AddEmitter](../../../raw/current/scripts/emitters.lua#L16-L31)、[回调](../../../raw/current/scripts/prefabs/nightsword_lightsbane_fx.lua#L174-L213) |
| 攻击门禁与骑乘 | 宿主 "atk" 动画时间 > 0.13 时 burst_state 0→1→2 发射一次；mount 非 nil 跳过整段 | 门禁读宿主动画；骑乘抑制仅主模拟有效 | [门禁](../../../raw/current/scripts/prefabs/nightsword_lightsbane_fx.lua#L179-L188)、[骑乘](../../../raw/current/scripts/prefabs/nightsword_lightsbane_fx.lua#L177) |
| envelope 名复用 sharp | 本厂注册名写死为 `nightsword_sharp_colourenvelope_smoke` 等四项，关键帧数据与 sharp 厂并不相同（如烟 .1/200/.72/100 对 sharp 的 .3/175/.52/90） | 两厂 envelope 名冲突；同名重复注册的引擎侧行为未核验 | [本厂命名](../../../raw/current/scripts/prefabs/nightsword_lightsbane_fx.lua#L8-L13)、[sharp 命名](../../../raw/current/scripts/prefabs/nightsword_sharp_fx.lua#L8-L13) |
| 资源 | fx/animsmoke.tex、fx/pixel.tex＋像素化 reveal／add 着色器；爆发设定烟 5 实发 4、火星 60 实发 59 | 声明与使用已核验，贴图内容未解包 | [资源声明](../../../raw/current/scripts/prefabs/nightsword_lightsbane_fx.lua#L1-L24)、[爆发数量](../../../raw/current/scripts/prefabs/nightsword_lightsbane_fx.lua#L192-L193) |

## 典型接入

### 复用挥击爆发协议

原版仅经皮肤系统接入：皮肤 fx_prefab → nightsword_init_fn 装监听 → equipped 生成并挂载跟随。模组直接 SpawnPrefab 后自行 SetParent＋FollowSymbol 亦可，但父实体 AnimState 必须播 "atk" 动画；无父级则回调空转。本厂没有朝向分支（仅 facing 1 加 NIGHTSWORD_FX_OFFSETS 偏移），复用时不需要处理朝向兜底。[偏移](../../../raw/current/scripts/prefabs/nightsword_lightsbane_fx.lua#L196-L199)、[常量](../../../raw/current/scripts/constants.lua#L2943-L2946)

## 常见陷阱与限制

- **误区：爆发数量等于常量值**：发射循环条件是 `> 1` 而非 `> 0`，烟从 5 递减到 2 实发 4 粒、火星从 60 实发 59 粒；复制参数表时应按实发数理解。[循环](../../../raw/current/scripts/prefabs/nightsword_lightsbane_fx.lua#L201-L209)
- **边界：envelope 与 sharp 厂重名**：两文件在同一次客户端会话都可能注册 `nightsword_sharp_*` envelope 且数据不同，后注册者行为属引擎侧，本页未核验；复用本厂配置时应整体改名，避免与 sharp 厂互相覆盖。[重名](../../../raw/current/scripts/prefabs/nightsword_lightsbane_fx.lua#L8-L13)
- **边界：骑乘抑制不分端一致**：组件表仅主模拟存在——主机模拟骑乘时无爆发，纯客户端缺 rider 时 mount 为 nil，此门禁不拦截；仍须满足 atk 动画与时间条件，实际骑乘表现未运行核验。[骑乘](../../../raw/current/scripts/prefabs/nightsword_lightsbane_fx.lua#L177)
- **边界：晚加入与重载时序未核验**：装备状态下重载或晚加入时 equipped 事件是否补挂 FX，本页未核验。

## 验证记录

- 源码审阅：2026-10-30，Steam buildid 26230496；完整 218 行工厂（文件末尾注册名核实为 nightsword_lightsbane_fx）、皮肤定义与 fx_prefab 映射、SKIN_FX_PREFAB 保存与 nightsword_init_fn／equipped／clear_fn、constants 偏移、emitters.lua 注册语义、官方皮肤译名已核验；与 sharp 厂 envelope 名与数据逐项比对确认重名不同据。未覆盖：贴图与 envelope 最终视觉、重复注册 envelope 的引擎行为、多次攻击／骑乘实测、晚加入表现。
- 游戏运行：未运行。
- 结构检查：validate_page、validate_source_links --strict、label-check 通过（结果见本批交付报告）。

返回 [[index/reference/prefabs/fx-skin-index|皮肤与装备挂件]]、[[index/reference/prefabs/index|Prefab 索引]]。
- 2026-11-01 build 26335394：本页随版本迁移升版（机械沿用／锚点迁移；语义修订如有所见上文），批次与共享依据见 [沿用记录](../../updates/build-26335394/index.md#wiki-沿用记录)（批次-1）。
- 2026-11-08 build 26474873：本页随版本迁移升版（机械沿用；引用区间未受本次源码行号位移影响），批次与共享依据见 [沿用记录](../../updates/build-26474873/index.md#wiki-沿用记录)（批V-03）。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。
