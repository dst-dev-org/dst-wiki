---
title: "受击测试假人（dummytarget 族）"
created: 2026-11-29
updated: 2026-12-20
type: prefab
summary: "查三种测试假人的普通与位面受击差异、实体伤害标签、回血和熔炉统计登记。"
aliases: [dummytarget, dummytarget_lunar, dummytarget_shadow, 受击测试假人, 月亮阵营假人, 暗影阵营假人, 位面伤害测试, 假人扣血读数]
tags: [prefab, engine, server-client]
dst_build: "steam-buildid:27519578"
sources: [prefabs/dummytarget.lua, prefablist.lua, prefabs/world.lua, scrapbook_prefabs.lua, consolecommands.lua, standardcomponents.lua, entityreplica.lua, components/health.lua, components/combat.lua, components/planarentity.lua, simutil.lua, prefabs/punchingbag.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 受击测试假人（dummytarget 族）

## 快速判断

- **职责与适用**：三种具名测试实体共用 `wilsonstatue` 雕像外观和 `monster` 标签，主模拟均将受击特效符号设为 `ww_torso`。普通型用于看常规受击，月亮与暗影型同时提供阵营标签与位面实体的常规伤害衰减。[共同外观与标签](../../../raw/current/scripts/prefabs/dummytarget.lua#L35-L39) [受击特效符号](../../../raw/current/scripts/prefabs/dummytarget.lua#L60-L61) [变体与注册](../../../raw/current/scripts/prefabs/dummytarget.lua#L87-L103) [衰减实现](../../../raw/current/scripts/components/planarentity.lua#L7-L12)
- **优先使用**：需要原版实体内的即时伤害测试时查下方 `healthdelta` 读数，需要玩家可制作的练习设施或累计读数时查 [[reference/prefabs/punchingbag#打击读数与装备边界|拳击袋]]。[假人标签更新](../../../raw/current/scripts/prefabs/dummytarget.lua#L6-L12)
- **重要副作用**：假人主模拟生命上限为 1,000，每 0.1 秒尝试回复 1,000 点。已死亡的实体跳过回血，致死时走 `health` 的死亡与消退链。[假人生命配置](../../../raw/current/scripts/prefabs/dummytarget.lua#L66-L69) [回复任务](../../../raw/current/scripts/components/health.lua#L319-L345) [死亡与消退](../../../raw/current/scripts/components/health.lua#L584-L609)
- **修改边界**：实体 `Label` 与 `AnimState` 由工厂在 `SetPristine` 前创建，受击回调只在主模拟注册。熔炉另发统计登记事件，事件统计消费和 [[reference/prefabs/runtime-burn-locator-and-damage-number#熔炉伤害数字|熔炉 HUD 数字]] 有各自的源码入口。[两端构造](../../../raw/current/scripts/prefabs/dummytarget.lua#L19-L30) [主模拟与统计](../../../raw/current/scripts/prefabs/dummytarget.lua#L47-L73)

## 注册与构造

共同 `MakeDummy` 创建 `Transform`、`AnimState`、`SoundEmitter`、`Network` 与 `Label`，用 `wilsonstatue` 的 bank/build 和 `idle`。配置部署智能半径 `1`、障碍物理半径 `.3`、`monster` 与初始雪盖。顺序为共同配置 → 变体 `common_postinit` → `SetPristine` → 主模拟组件 → 变体 `master_postinit`。[共同工厂](../../../raw/current/scripts/prefabs/dummytarget.lua#L15-L53) [主模拟末段与工厂返回](../../../raw/current/scripts/prefabs/dummytarget.lua#L66-L85)

| 注册名 | 工厂接线 | 两端配置与主模拟差异 |
|---|---|---|
| `dummytarget` | `MakeDummy("dummytarget")` | 沿用共同构造。[注册](../../../raw/current/scripts/prefabs/dummytarget.lua#L101) |
| `dummytarget_lunar` | `lunar_common_postinit`／`make_planar` | 两端加 `lunar_aligned`，亮度 `3`。主模拟加 `planarentity`。[变体](../../../raw/current/scripts/prefabs/dummytarget.lua#L87-L90) [主模拟回调与注册](../../../raw/current/scripts/prefabs/dummytarget.lua#L97-L103) |
| `dummytarget_shadow` | `shadow_common_postinit`／`make_planar` | 两端加 `shadow_aligned`，亮度 `.3`。主模拟加 `planarentity`。[变体与注册](../../../raw/current/scripts/prefabs/dummytarget.lua#L92-L103) |

世界将三名列入公共 Prefab 依赖，图鉴清单中的三项为注释。所选 `scripts` 内三名的 Lua 字面命中为工厂、加载清单、世界依赖和图鉴注释。通用调试入口 `c_spawn` 接收注册名并交 `DebugSpawn`，正常投放或活动动态创建未核验。[加载清单](../../../raw/current/scripts/prefablist.lua#L387) [世界依赖](../../../raw/current/scripts/prefabs/world.lua#L230-L233) [图鉴条目](../../../raw/current/scripts/scrapbook_prefabs.lua#L2197-L2199) [通用调试入口](../../../raw/current/scripts/consolecommands.lua#L208-L224)

## 关联机制导航

| 对象 | 宿主配置与作用 | 证据 |
|---|---|---|
| 组件 `combat`／`health` | 三型共用。受击符号 `ww_torso`，`healthdelta` 驱动标签，生命组件负责回血和死亡。两者由通用 Replica 注册表支持客户端副本。 | [[reference/components/combat]] · [[reference/components/health#生命周期]] · [挂载](../../../raw/current/scripts/prefabs/dummytarget.lua#L60-L69) [Replica 注册与创建](../../../raw/current/scripts/entityreplica.lua#L5-L25) [客户端副本入口](../../../raw/current/scripts/entityreplica.lua#L74-L83) |
| 组件 `planarentity` | 仅月亮、暗影型。常规伤害为正时，`combat` 才在此处调用 `AbsorbDamage`，保留特殊伤害数据供后续结算。 | [[reference/components/planarentity]] · [宿主接线](../../../raw/current/scripts/prefabs/dummytarget.lua#L97-L103) [战斗消费](../../../raw/current/scripts/components/combat.lua#L651-L667) [函数返回](../../../raw/current/scripts/components/planarentity.lua#L7-L12) |
| 组件 `bloomer`／`colouradder`／`inspectable`／`debuffable` | 主模拟挂载。`debuffable` 把跟随符号设为 `ww_head`、偏移 `(0, -250, 0)`。 | [[reference/components/bloomer]] · [[reference/components/colouradder]] · [[reference/components/inspectable]] · [[reference/components/debuffable]] · [宿主设定](../../../raw/current/scripts/prefabs/dummytarget.lua#L55-L64) |
| 组件 `freezable`／`lunarhailbuildup` | 中型冻结 helper 以 `ww_torso` 作为碎冰效果符号，宿主将抗性设为 `10`。主模拟调用 `MakeSnowCovered`，联网实体由该 helper 间接挂积雹组件。 | [[reference/components/freezable]] · [[reference/components/lunarhailbuildup]] · [宿主冻结设置](../../../raw/current/scripts/prefabs/dummytarget.lua#L75-L79) [冻结 helper](../../../raw/current/scripts/standardcomponents.lua#L352-L358) [雪盖入口](../../../raw/current/scripts/standardcomponents.lua#L843-L862) [挂积雹组件](../../../raw/current/scripts/standardcomponents.lua#L895-L898) |
| `Label`／`AnimState` | 标签使用 `DEFAULTFONT`、字号 `50`、世界高度偏移 `3`。收到非正 `healthdelta` 时写事件的带符号 `amount`、随机调整 UI 偏移，并播放 `hit` 接 `idle`。 | [标签初始化](../../../raw/current/scripts/prefabs/dummytarget.lua#L23-L30) [标签写入](../../../raw/current/scripts/prefabs/dummytarget.lua#L6-L12) |
| `ms_register_for_damage_tracking` | 主模拟在 `GetServerGameMode()` 为 `lavaarena` 时向 `TheWorld` 发送 `{ inst = inst }`。拳击袋也有同名事件的独立发出点。 | [假人登记](../../../raw/current/scripts/prefabs/dummytarget.lua#L66-L73) [拳击袋登记](../../../raw/current/scripts/prefabs/punchingbag.lua#L261-L264) |

## 常见陷阱与限制

- 标签显示事件携带的 `amount`，包括零。`Health:DoDelta` 在 `SetVal` 前计算 `amount`，`SetVal` 会把超限生命值钳住，再将原 `amount` 和新的 `newpercent` 放进事件。用面板读数对照实际扣血时，击穿剩余生命值等场景需同时比较 `oldpercent` 与 `newpercent`。[标签条件](../../../raw/current/scripts/prefabs/dummytarget.lua#L6-L12) [钳制](../../../raw/current/scripts/components/health.lua#L566-L582) [事件值](../../../raw/current/scripts/components/health.lua#L624-L649)
- 回血速度和可致死性是两条路径。生命从正数落到零时，默认死亡收尾将实体标为不持久并安排 `ErodeAway`，后者最终调用 `Remove`。[死亡分界](../../../raw/current/scripts/components/health.lua#L584-L603) [消退和移除](../../../raw/current/scripts/simutil.lua#L575-L595)

## 验证记录

- 2026-11-29，`steam-buildid:26797476`。核验三个包装注册、两端构造和主模拟组件、伤害读数、回血／死亡、位面接线与熔炉登记。三个注册名的简中 `STRINGS.NAMES`、`SKIN_NAMES` 精确键无命中，标题采用效果描述。
- 未运行游戏。未核验 `Label` 的引擎同步时序、正常投放点及熔炉服务端统计消费者。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；未运行游戏。

返回 [[index/reference/prefabs/runtime-system-index|世界、会话与运行代理]]。
