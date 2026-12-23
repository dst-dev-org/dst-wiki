---
title: "阿比盖尔的三种受击力场"
created: "2026-11-29"
updated: "2026-12-20"
type: prefab
summary: "阿比盖尔在 attacked 回调末尾按药剂选择力场。三种力场共用临时吸收与清理，蒸馏复仇的反击另由受击回调生成。"
aliases: ["abigailforcefield", "abigailforcefieldbuffed", "abigailforcefieldretaliation", "阿比盖尔力场", "阿比盖尔受击护盾", "不屈药剂力场", "蒸馏复仇力场"]
tags: [prefab, fx, server-client]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/abigailforcefield.lua", "prefabs/abigail.lua", "prefabs/ghostly_elixirs.lua", "components/debuff.lua", "components/debuffable.lua", "components/combat.lua", "components/health.lua", "util/sourcemodifierlist.lua", "entityscript.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 阿比盖尔的三种受击力场

## 快速判断

- **职责与适用** — 三种 Prefab 是阿比盖尔受击后挂到自身的联网力场，既播放动画，也向宿主 `health` 写入伤害吸收。[选型](../../../raw/current/scripts/prefabs/abigail.lua#L182-L187) [挂接与吸收](../../../raw/current/scripts/prefabs/abigailforcefield.lua#L6-L18)
- **优先使用** — 查哪种力场出现，读 `StartForceField` 对当前 `elixir_buff` 的取值。查保护持续到何时，读力场自己的 `animover` 和宿主死亡处理。[选择分支](../../../raw/current/scripts/prefabs/abigail.lua#L182-L187) [结束事件](../../../raw/current/scripts/prefabs/abigailforcefield.lua#L46-L57) [宿主死亡](../../../raw/current/scripts/prefabs/abigail.lua#L229-L233)
- **重要副作用** — 常规 `Combat:GetAttacked_Internal` 路径先结算伤害再发 `attacked`。这一击新建的力场保护后续命中。[伤害结算](../../../raw/current/scripts/components/combat.lua#L669-L687) [事件发送](../../../raw/current/scripts/components/combat.lua#L715-L730) [建力场顺序](../../../raw/current/scripts/prefabs/abigail.lua#L206-L219)
- **修改边界** — 反击读的是受击当时已有的力场和当前药剂，实际反击有独立注册 `abigail_retaliation`。玩家使用同名药剂的减伤交由 [[reference/prefabs/ghost-remedies#药剂效果与数值|阿比盖尔药剂]]。[反击入口](../../../raw/current/scripts/prefabs/abigail.lua#L206-L216) [玩家减伤分支](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L233-L243)

## 注册与构造

| 注册名 | 创建条件 | 公共工厂的动画差异 |
|---|---|---|
| `abigailforcefield` | 阿比盖尔受击时满足立盾门禁，当前 `elixir_buff` 为空或未提供 `shield_prefab` | `shield`。[回退选择](../../../raw/current/scripts/prefabs/abigail.lua#L182-L187) [注册](../../../raw/current/scripts/prefabs/abigailforcefield.lua#L62-L68) |
| `abigailforcefieldbuffed` | 同一立盾门禁，当前不屈药剂提供此 `shield_prefab` | `shield_buff`。[药剂配置](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L222-L229) [药剂译名](../../../raw/current/scripts/languages/chinese_s.po#L345990-L345992) [注册](../../../raw/current/scripts/prefabs/abigailforcefield.lua#L67) |
| `abigailforcefieldretaliation` | 同一立盾门禁，当前蒸馏复仇提供此 `shield_prefab` | `shield_retaliation`。[药剂配置](../../../raw/current/scripts/prefabs/ghostly_elixirs.lua#L253-L260) [药剂译名](../../../raw/current/scripts/languages/chinese_s.po#L345975-L345977) [注册](../../../raw/current/scripts/prefabs/abigailforcefield.lua#L68) |

`MakeBuffFx` 为三个名字包装同一个 `fn(anim)`。公共段创建 Transform、AnimState、SoundEmitter、Network，使用 `abigail_shield` 的 bank 与 build 并播放各自动画。主模拟再安装 `debuff`、挂接／脱离回调和 `animover`，并禁用持久化。三个注册未命中独立简中名称键，页名按效果描述，宿主名据 `NAMES.ABIGAIL`。[工厂和包装](../../../raw/current/scripts/prefabs/abigailforcefield.lua#L33-L68) [宿主译名](../../../raw/current/scripts/languages/chinese_s.po#L341195-L341197)

## 关联机制导航

| 对象 | 本页接线与条件 | Wiki／源码入口与证据 |
|---|---|---|
| 宿主阿比盖尔／组件 `debuffable`、`debuff` | 宿主主模拟在 `attacked` 回调末尾给自己加 `forcefield`。组件生成选中的 Prefab 并登记目标，力场在挂接回调中以引擎 `SetParent` 挂到阿比盖尔实体原点 | [[reference/prefabs/abigail|阿比盖尔]]、[[reference/components/debuffable|debuffable]]、[[reference/components/debuff|debuff]]。[宿主安装与监听](../../../raw/current/scripts/prefabs/abigail.lua#L879-L881) [受击监听](../../../raw/current/scripts/prefabs/abigail.lua#L930-L933) [创建与登记](../../../raw/current/scripts/components/debuffable.lua#L72-L105) [附着](../../../raw/current/scripts/prefabs/abigailforcefield.lua#L6-L18) |
| 组件 `health`／吸收修饰 | 宿主存在 `health` 时，力场实体以自身为源、`forcefield` 为键使用 `externalabsorbmodifiers`。`Health:DoDelta` 在负生命值改变量且未跳过吸收时读取合计值 | [[reference/components/health|health]]。[写入](../../../raw/current/scripts/prefabs/abigailforcefield.lua#L6-L14) [吸收值 1.0](../../../raw/current/scripts/tuning.lua#L4807) [读取与结算](../../../raw/current/scripts/components/health.lua#L614-L635) |
| 同步与资源 | 力场自身带 Network，公共段按注册传入的动画名播放，主模拟把阿比盖尔设为引擎父级并处理吸收与脱离。工厂没有配置定向目标、专属 classified 或 Replica | [同步构造](../../../raw/current/scripts/prefabs/abigailforcefield.lua#L33-L57) [宿主父级](../../../raw/current/scripts/prefabs/abigailforcefield.lua#L6-L18) [素材声明](../../../raw/current/scripts/prefabs/abigailforcefield.lua#L1-L4) |
| 关联 Prefab `abigail_retaliation` | 受击时已有力场、攻击者具有 `combat` 且不是绑定玩家，并且当前药剂注册为 `ghostlyelixir_retaliation_buff`，才生成反击并指定攻击者为目标。反击实体的伤害与移除另有各自任务 | [生成与选目标](../../../raw/current/scripts/prefabs/abigail.lua#L206-L216) [反击结算](../../../raw/current/scripts/prefabs/abigail.lua#L974-L999) [定时任务](../../../raw/current/scripts/prefabs/abigail.lua#L1028-L1031)（反击实体 Wiki 待建） |

## 关键流程

1. **触发与选择** — 宿主收到 `attacked` 时先处理已有力场的效果，末尾才尝试开盾。要求状态图无 `dissipate`、当前无同槽 `forcefield`、生命组件不存在或宿主还活着，并通过 `AddDebuff` 的启用与死亡／鬼魂门禁。`blocked` 的单独处理可以因绑定玩家的攻击而召回阿比盖尔。[受击与格挡](../../../raw/current/scripts/prefabs/abigail.lua#L182-L227) [添加门禁](../../../raw/current/scripts/entityscript.lua#L2148-L2162)
2. **附着与使用** — `debuffable` 以 `forcefield` 记录实体，实体挂到宿主，给宿主加同名标签与吸收修饰。三个变体共用吸收常量和算法。已生效的一项对进入该吸收分支的负改变量贡献 1.0，若吸收合计至少为 1，则该乘区归零。后续健康改变量处理、跳过吸收和其他伤害路径仍由各消费者决定。[登记](../../../raw/current/scripts/components/debuffable.lua#L72-L89) [附着](../../../raw/current/scripts/prefabs/abigailforcefield.lua#L6-L18) [常量](../../../raw/current/scripts/tuning.lua#L4807) [健康处理](../../../raw/current/scripts/components/health.lua#L614-L635)
3. **到期与清理** — 力场用 `debuff:Stop()` 响应自身动画结束和宿主死亡，阿比盖尔本体的死亡回调也会显式移除 `forcefield` 槽。正常脱离时组件先清槽，力场回调在宿主仍有效时移除 `forcefield` 标签，再移除力场实体。吸收修饰由 `SourceModifierList` 监听源实体的 `onremove` 并清除。[力场停止与脱离](../../../raw/current/scripts/prefabs/abigailforcefield.lua#L16-L31) [动画结束监听](../../../raw/current/scripts/prefabs/abigailforcefield.lua#L51-L57) [宿主死亡回调](../../../raw/current/scripts/prefabs/abigail.lua#L229-L233) [Stop 执行](../../../raw/current/scripts/components/debuff.lua#L28-L31) [清槽](../../../raw/current/scripts/components/debuffable.lua#L110-L123) [实体源自动清理](../../../raw/current/scripts/util/sourcemodifierlist.lua#L78-L94)

## 常见陷阱与限制

- 刚受击而新建的力场在回调末尾出现。后续命中的反击条件读取当前药剂的注册名，因此正在播放的力场动画与能否触发反击要分别核对。[已存在力场分支与新建顺序](../../../raw/current/scripts/prefabs/abigail.lua#L206-L219)
- 直接移除力场实体时，宿主记录和吸收修饰各通过源的 `onremove` 清理，移除 `forcefield` 标签的代码在正常脱离回调。需要显式结束保护时，沿 `RemoveDebuff("forcefield")` 让脱离回调执行。[记录回收](../../../raw/current/scripts/components/debuffable.lua#L72-L86) [源清理](../../../raw/current/scripts/util/sourcemodifierlist.lua#L78-L94) [脱离路径](../../../raw/current/scripts/components/debuffable.lua#L110-L123) [标签处理](../../../raw/current/scripts/prefabs/abigailforcefield.lua#L22-L26)

## 验证记录

- 源码审阅（2026-11-29，Steam buildid 26797476）核对三注册、主模拟选择和注册、吸收的写入与结算、脱离和反击边界。
- 未覆盖动画实际时长、游戏网络表现、角色公共控制、药剂技能树先导及取得路径。
- 游戏运行未执行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/runtime-character-index|角色附属与装置代理]]。
