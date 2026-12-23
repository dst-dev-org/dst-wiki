---
title: 恐怖之眼与双子魔眼状态图（SGeyeofterror）
created: 2026-11-22
updated: 2026-12-20
type: stategraph
summary: 三个主体共用的状态图，查变身排队、形态冲撞和吐蛋、啃咬落点、进出场无敌与死亡结算帧。
aliases: [SGeyeofterror, 恐怖之眼状态图, 双子魔眼状态图, 恐怖之眼冲撞, 恐怖之眼啃咬帧, 双子何时无敌, 双子死亡掉落帧]
tags: [state-machine, event, loot]
dst_build: "steam-buildid:27519578"
sources: [stategraphs/SGeyeofterror.lua, stategraphs/commonstates.lua, prefabs/eyeofterror.lua, brains/eyeofterrorbrain.lua, tuning.lua, entityscript.lua, componentutil.lua, components/health.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 恐怖之眼与双子魔眼状态图（SGeyeofterror）

## 快速判断

- `eyeofterror`、`twinofterror1` 与 `twinofterror2` 都从共享工厂在主模拟安装 `SGeyeofterror`。图返回名为 `eyeofterror`，默认态 `init` 接入 `idle`。双子协调器按事件转发给各自的状态图。[装配](../../../raw/current/scripts/prefabs/eyeofterror.lua#L443-L454) · [协调器](../../../raw/current/scripts/prefabs/eyeofterror.lua#L947-L979) · [图入口](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L1136-L1139)
- 查出招选择见 [[reference/mechanisms/ai/eyeofterrorbrain|行为树]]。招式请求交到图后按当前状态和生命执行，血量请求与双子清场见 [[reference/prefabs/eyeofterror|首领工厂与协调器]]。[图事件](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L34-L101)
- `charge`、`busy`、`flight` 等在下文均指状态标签。升降函数增删实体的 `flying` 标签并推落地／离地事件。[升降](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L111-L119) · [入场标签](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L809-L845)
- 下文帧号相对各状态入态。双子共用状态和帧点，冲撞按各自工厂的 `_chargedata` 读速度、持续时限及收势嘲讽概率。[工厂接线](../../../raw/current/scripts/prefabs/eyeofterror.lua#L434-L439) · [普通冲撞](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L295-L310) · [嘴形冲撞](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L423-L440)

## 关键流程

### 事件门禁与排队

| 入口 | 当前步骤与结果 | 后续与证据 |
|---|---|---|
| `doattack` | 活着且不忙，或处在非电击的 `hit` 时，改入 `taunt` | 嘲讽第 18 帧尝试恐吓并唤起随从，动画结束回 idle。[事件](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L34-L40) · [恐吓](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L161-L164) · [嘲讽](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L213-L235) |
| `charge`／`chomp` | 当时须存活、未冻、未睡且不忙。使用当前 `combat.target` 入态 | 距离、嘴形和冷却等候选判断见 Brain。SG 事件被拒时这两招没有待办字段。[接收](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L51-L67) · [挑选](../../../raw/current/scripts/brains/eyeofterrorbrain.lua#L30-L57) |
| `spawnminieyes`／`focustarget` | 活着且不忙时直接入态，否则在未处于同类状态时记待办 | idle 入态按 `leave → spawn → focus → transform` 消费待办，召唤在消费时重读形态。[请求](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L42-L49) · [点名](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L69-L75) · [待办顺序](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L185-L211) |
| `health_transform` | 已变身或有离场待办时忽略。仍可响应且活着不忙则进 `transform`，其余非变身态可记变身待办 | 入态显露嘴符号，第 9 帧落地，第 29 帧离地，第 33 帧恐吓。退出才写入 `mem.transformed`、清待办、隐藏眼符号并确保恢复飞行。[请求门禁](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L77-L85) · [变身](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L750-L785) |

### 冲撞、啃咬与随从

| 入口 | 状态流程 | 执行与清理 |
|---|---|---|
| `charge_pre` | 入态起 `charge_cd`，读取普通／嘴形对应冷却，按基值的三分之一作随机偏移。记录目标并跟踪朝向。眼形第 11 帧停止追瞄，嘴形追到第 25 帧 | 预备动画结束后，眼形走单段 `charge_loop`，嘴形抽取 3–5 段计数后进入 `mouthcharge_loop`。嘴形每次超时减计数，正常收势第 17 帧按剩余次数进下一段；目标失效会尝试重选，卡住时也可改用当前 combat 目标。[预备](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L166-L171) · [预备与分支](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L237-L292) · [收势](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L359-L420) · [减计数](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L488-L493) |
| `charge_loop`／`mouthcharge_loop` | 用变体的物理马达和超时参数，朝前按约 3 帧间隔扫描 `tree`／`_health` 候选。扣合实体半径与近身范围后经 `OnCollide` 尝试对活目标发出 combat 攻击 | 本段退出时清物理马达及碰撞名册。名册的时间比较实际是 `prev_value - current_time < 3`，所以时间正常推进时，同一目标在该段被登记后不会因再过 3 秒而重新通过碰撞尝试门。嘴形段另检测命中回调是否已让自己离开该状态。[筛选](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L131-L137) · [普通段](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L294-L357) · [嘴形段](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L422-L494) · [名册](../../../raw/current/scripts/prefabs/eyeofterror.lua#L174-L202) |
| `chomp` | 第 25 帧以当前自身位置扫描，暂换为啃咬基础伤害。距离判定在基础半径 `EYEOFTERROR_AOERANGE`（默认 3）上加各目标的物理半径，并筛标签和存活状态。结算后恢复原伤害。陆地非船区生成地陷和尘爆，非船水面生成水花 | 第 50 帧优先触发现存地陷塌陷，否则按**当时**所在平台决定是否发中型漏水事件，并恢复飞行。提前退出且仍有未塌陷地陷时起一帧修复计时。[范围配置](../../../raw/current/scripts/tuning.lua#L6403) · [范围函数](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L134-L159) · [25 帧](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L848-L904) · [50 帧与退出](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L905-L944) |
| `spawnminieyes`，或嘴形的 `spawnminieyes_mouth` | 进入两种准备态时均起 `spawneyes_cd` 并清待办。眼形第 21 帧在己处落一枚 `eyeofterror_mini_grounded`。嘴形准备动画转循环，每次入循环投一个 `eyeofterror_mini_projectile`，均立即尝试登记为自己的随从 | 嘴形先在 `[2, _mouthspawncount]` 抽次数，续投另重查当时在册数是否小于需求。退出非续投时清计数。弹体着地换蛋和孵化见 [[reference/prefabs/eyeofterror_mini]]。[眼形](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L496-L545) · [嘴形准备](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L548-L586) · [续投与退出](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L588-L654) |
| `focustarget` | 入态起 `focustarget_cd`。第 7 帧唤起随从，第 10 帧读当时的目标和名册 | 名册有对象且当前目标存在时，对带 `FocusTarget` 方法的成员调用点名。未孵蛋及其他登记对象不会仅凭登记就取得幼体点名能力。[点名](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L697-L748) |

### 入场、离场与死亡

| 路径 | 时点与状态 | 上游或清理 |
|---|---|---|
| `arrive`／`arrive_delay` | `arrive` 入态生成 [[reference/prefabs/eyeofterror_arrive_fx|降临传送门]] 并设无敌，第 122 帧撤 `flight`／`noattack` 与无敌，退出也撤无敌。魔焰眼先进延迟态，隐藏并设无敌，10 帧超时后发 `arrive`，离开延迟态恢复可见并撤其无敌 | 协调器分别安排两个入场状态。传送门在主体已有入场状态后生成。[调度](../../../raw/current/scripts/prefabs/eyeofterror.lua#L795-L808) · [入场帧](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L787-L846) |
| `leave` → `flyaway` | 当时活着不忙可入态，其他非离场态记待办。第 23 帧才进 `flight`、`noattack` 并设无敌，动画结束撤无敌发 `finished_leaving` | 盒子或协调器监听后把实体收进 limbo。飞离状态退出也清离场标记和无敌。[请求](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L87-L93) · [飞离](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L998-L1041) · [单眼回收](../../../raw/current/scripts/prefabs/eyeofterror.lua#L213-L228) · [双子回收](../../../raw/current/scripts/prefabs/eyeofterror.lua#L743-L754) |
| `flyback`／`flyback_delay` | 魔焰眼先走 10 帧延迟。`flyback` 入态更新 `spawnpoint`，调用返场生命更新，随后设无敌，第 25 帧解除 `flight`、`noattack` 与无敌 | 通常动画结束转嘲讽，退出也清无敌。返场继承与重置条件见 [[reference/prefabs/eyeofterror#召唤退场与变身|首领召返]]。[返场调度](../../../raw/current/scripts/prefabs/eyeofterror.lua#L826-L848) · [返场状态](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L1043-L1104) |
| `death` | 常规死亡进 `death`，停止移动、移除物理碰撞并加 `NOCLICK`。第 36 帧若仍 `persists`，先置假再过 `DropDeathLoot`，同帧继续发 `forgetme` | 动画结束发 `turnoff_terrarium` 并切 `corpse`。普通眼符合尸体门时可转尸，双子的 `nocorpse` 关闭留尸门。留尸读档分支可从公共死亡监听直接切 `corpse`，符合留尸且实体休眠时，health 也可直接切 `corpse`，早于第 36 帧时会跳过该帧结算，双子额外清单与退场由 [[reference/prefabs/eyeofterror#死亡清场与掉落|协调器段]] 说明。[死亡帧](../../../raw/current/scripts/stategraphs/SGeyeofterror.lua#L947-L995) · [公共死亡监听](../../../raw/current/scripts/stategraphs/commonstates.lua#L367-L385) · [留尸门](../../../raw/current/scripts/componentutil.lua#L1472-L1475) · [休眠直切](../../../raw/current/scripts/components/health.lua#L561-L564) · [休眠触发门](../../../raw/current/scripts/components/health.lua#L584-L609) · [结算接口](../../../raw/current/scripts/entityscript.lua#L2189-L2200) |

## 验证记录

- 同版静态核验共享加载、待办顺序、冲撞与随从出招、啃咬落点、进出场时点及死亡与留尸入口。
- 未逐一展开公共冻眠与受击状态、引擎物理和动画实际长度。未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/stategraphs/giants-and-bosses-index|巨兽与 Boss 状态图]]。
