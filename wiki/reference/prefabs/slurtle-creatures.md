---
title: "蛞蝓龟与蜗牛龟（slurtle、snurtle）"
created: "2026-11-22"
updated: "2026-12-20"
type: prefab
summary: "查蛞蝓龟窝如何放出两种洞穴龟、进壳与受击差异，以及矿物产黏液、掉壳和烧尽爆炸。"
aliases: ["slurtle", "snurtle", "蛞蝓龟", "蜗牛龟", "蜗牛龟掉壳", "蛞蝓龟吃矿物", "洞穴龟掉壳与黏液"]
tags: [prefab, creature, lifecycle, ai]
dst_build: "steam-buildid:27519578"
sources: ["prefabs/slurtle.lua", "prefabs/slurtlehole.lua", "components/childspawner.lua", "components/combat.lua", "components/eater.lua", "components/lootdropper.lua", "components/periodicspawner.lua", "components/burnable.lua", "components/explosive.lua", "entityscript.lua", "mainfunctions.lua", "stategraph.lua", "stategraphs/SGslurtle.lua", "standardcomponents.lua", "tuning.lua", "languages/chinese_s.po"]
reliability: verified
validation: source-reviewed
status: active
---

# 蛞蝓龟与蜗牛龟（slurtle、snurtle）

## 快速判断

- [[reference/prefabs/slurtlehole|蛞蝓龟窝]]的普通子代是蛞蝓龟，稀有子代蜗牛龟的基础概率是 10%，有放出目标时会走该目标的幸运检定。两种龟共用[[reference/stategraphs/SGslurtle|状态图]]，用不同[[reference/mechanisms/ai/slurtlebrain|行为树]]。 [巢配置](../../../raw/current/scripts/prefabs/slurtlehole.lua#L114-L129) · [选子代](../../../raw/current/scripts/components/childspawner.lua#L517-L529) · [概率](../../../raw/current/scripts/tuning.lua#L6065-L6069) · [实际驱动](../../../raw/current/scripts/prefabs/slurtle.lua#L194-L265)
- 两型都吃元素食物并产[[reference/prefabs/slurtleslime|蛞蝓龟黏液]]，也可因攻击或受惊缩壳。蛞蝓龟受击会尝试反击，蜗牛龟的主动树优先缩壳或逃离。 [食性](../../../raw/current/scripts/prefabs/slurtle.lua#L145-L166) · [受击](../../../raw/current/scripts/prefabs/slurtle.lua#L43-L64)

## 注册、战斗与掉落

| 注册 | 属性与受击 | 死亡表 |
|---|---|---|
| `slurtle`（蛞蝓龟） | 1200 生命，走速 3，普通伤害 25，攻击距离参数 2.5、周期 4 秒。受击尝试设攻击者。 [工厂](../../../raw/current/scripts/prefabs/slurtle.lua#L194-L224) · [参数](../../../raw/current/scripts/tuning.lua#L627-L637) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L352445-L352447) | 固定生成两黏液，另以 10% 基础概率抽[[reference/prefabs/hats-armor|背壳头盔]]。 [掉落表](../../../raw/current/scripts/prefabs/slurtle.lua#L19-L24) |
| `snurtle`（蜗牛龟） | 200 生命，走速 4，覆盖壳外观。未覆盖 combat 默认的普通伤害 0，工厂的受击回调只分享仇恨。 [工厂](../../../raw/current/scripts/prefabs/slurtle.lua#L230-L261) · [默认战斗值](../../../raw/current/scripts/components/combat.lua#L24-L37) · [参数](../../../raw/current/scripts/tuning.lua#L640-L645) · [译名](../../../raw/current/scripts/languages/chinese_s.po#L352515-L352517) | 固定生成两黏液，另以 75% 基础概率抽[[reference/prefabs/armor-classic|蜗壳护甲]]。 [掉落表](../../../raw/current/scripts/prefabs/slurtle.lua#L26-L31) |

- 两型都只向带 `slurtle` 标签的活候选分享攻击者，基础半径 40，最多计五次建议返回真，半径可随春季放大。两型的自定义留敌都要求目标有效、有 `home` 坐标且目标离该坐标严格小于 40，战斗组件仍另做自身门禁。 [受击、标签与留敌](../../../raw/current/scripts/prefabs/slurtle.lua#L33-L64) · [分享门禁](../../../raw/current/scripts/components/combat.lua#L188-L238) · [外层留敌](../../../raw/current/scripts/components/combat.lua#L309-L343)
- 在正常生成一次死亡掉落表时，壳装备是否抽中由概率与死因幸运修正决定。没抽中装备才补[[reference/prefabs/shell-materials|外壳碎片]]并播碎裂声。两条必掉的黏液不会把“抽中概率战利品”标记置真。 [两型掉落装配](../../../raw/current/scripts/prefabs/slurtle.lua#L210-L220) · [蜗牛龟掉落装配](../../../raw/current/scripts/prefabs/slurtle.lua#L250-L257) · [概率与兜底](../../../raw/current/scripts/components/lootdropper.lua#L163-L233) · [碎裂回调](../../../raw/current/scripts/prefabs/slurtle.lua#L96-L98)

## 巢、采食和黏液

- 巢受击尝试立即放出子代，并把攻击者给新实体尝试设为目标。地震结束另开限时放出，点燃会请求释放全部可放子代。出生时子代组件记巢坐标、绑定巢实体；龟工厂的零延时初始化也会用龟当时的位置写 `knownlocations.home`。坐标给仇恨和游荡，返回巢内走独立的 `homeseeker.home` 绑定。 [巢受击与点燃](../../../raw/current/scripts/prefabs/slurtlehole.lua#L34-L69) · [地震](../../../raw/current/scripts/prefabs/slurtlehole.lua#L137-L147) · [放出目标](../../../raw/current/scripts/components/childspawner.lua#L554-L573) · [绑定](../../../raw/current/scripts/components/childspawner.lua#L457-L474) · [坐标初始化](../../../raw/current/scripts/prefabs/slurtle.lua#L100-L102) · [任务](../../../raw/current/scripts/prefabs/slurtle.lua#L154-L166)
- 成功吃下元素食物用该物件的原始饥饿值计入 `stomach`，每满 6 消耗 6、在脚下产 1 黏液，同次多件合成一叠，余量留下。入场的胃值为 0。周期生成则每轮排 40 至不足 100 秒，半径 20 内同类黏液计到 2 或距预定落点严格小于 8 内已有黏液就阻止。作祟反应可另触发一次同组件的尝试。 [进食换算](../../../raw/current/scripts/prefabs/slurtle.lua#L81-L94) · [初始化与作祟](../../../raw/current/scripts/prefabs/slurtle.lua#L180-L189) · [作祟回调](../../../raw/current/scripts/prefabs/slurtle.lua#L104-L107) · [进食提交](../../../raw/current/scripts/components/eater.lua#L270-L278) · [周期](../../../raw/current/scripts/components/periodicspawner.lua#L91-L102) · [密度](../../../raw/current/scripts/components/periodicspawner.lua#L150-L180)
- 点燃会响壳并关闭存档标志，灭火会停声并恢复标志。若烧完回调执行时实体仍有效，爆炸组件按半径 3、基础伤害 300 尝试结算，配置不主动点燃周边。爆炸末尾同步通知实体的死亡监听，给状态图的 `death` 则进入队列。紧接着移除实体时，状态图管理器清掉排队事件，所以这条链不会进入普通死亡态掉壳或掉黏液。 [点燃与灭火](../../../raw/current/scripts/prefabs/slurtle.lua#L66-L79) · [爆炸装配](../../../raw/current/scripts/prefabs/slurtle.lua#L168-L183) · [数值](../../../raw/current/scripts/tuning.lua#L627-L645) · [烧尽次序](../../../raw/current/scripts/components/burnable.lua#L291-L309) · [爆炸末尾](../../../raw/current/scripts/components/explosive.lua#L140-L157) · [事件分派](../../../raw/current/scripts/entityscript.lua#L1312-L1344) · [实体移除](../../../raw/current/scripts/entityscript.lua#L1738-L1754) · [通知状态图管理器](../../../raw/current/scripts/mainfunctions.lua#L527-L541) · [移除时清队列](../../../raw/current/scripts/stategraph.lua#L76-L103)

## 验证记录

- 源码审阅：Steam build 26474873。核对两注册、巢的放出和归巢、采食元素食物产黏液和周期生成、死亡掉落及烧尽爆炸的事件顺序。
- 未覆盖：完整地图布点、烧尽与其他死亡事件同帧的实机表现、多人和组合状态。
- 游戏运行：未运行游戏。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/prefabs/creatures-and-companions-index|生物与伙伴]]。
