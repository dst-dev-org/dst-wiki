---
title: 猪人家族行为树
created: 2026-11-22
updated: 2026-12-20
type: mechanism
summary: 查普通猪、守卫、疯猪和科学怪猪怎样选择跟随、回家、添柴、进食与追击，以及候选动作如何交给状态图执行。
aliases: [pigbrain, pigguardbrain, werepigbrain, frankenpigbrain, 猪人帮砍树, 猪人守卫添柴, 猪人回家]
tags: [mechanism, ai, state-machine]
dst_build: "steam-buildid:27519578"
sources: [prefabs/pigman.lua, brains/pigbrain.lua, brains/pigguardbrain.lua, brains/werepigbrain.lua, brains/frankenpigbrain.lua, brains/braincommon.lua, prefabs/pigtorch.lua, brain.lua, behaviourtree.lua, behaviours/doaction.lua, entityscript.lua, bufferedaction.lua, stategraphs/SGpig.lua, components/fueled.lua, components/locomotor.lua, components/spawner.lua, actions.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 猪人家族行为树

## 快速判断

- 职责与适用：普通猪用 `pigbrain`，守卫用 `pigguardbrain`，两者变疯猪后改用 `werepigbrain`。科学怪猪用 `frankenpigbrain` 和原共用图中的专有状态。宿主入口见 [[reference/prefabs/pigman|猪人与守卫]]。[普通设置](../../../../raw/current/scripts/prefabs/pigman.lua#L338-L343)、[守卫设置](../../../../raw/current/scripts/prefabs/pigman.lua#L460-L467)、[变身设置](../../../../raw/current/scripts/prefabs/pigman.lua#L554-L562)、[科学怪猪设置](../../../../raw/current/scripts/prefabs/pigman.lua#L607-L623)
- 优先使用：行为树段落按宿主划分。判定真正吃到食物、添柴或命中要再查 [[reference/stategraphs/SGpig|执行状态图]] 和对应动作结算。
- 重要副作用：守卫的添柴候选函数本身就可能生成燃料，执行动作之后才会尝试从库存取出并交给火炬。[候选生成](../../../../raw/current/scripts/brains/pigguardbrain.lua#L27-L41)、[执行](../../../../raw/current/scripts/actions.lua#L2189-L2213)
- 修改边界：主模拟宿主可以安装新 Brain 工厂，`SetBrain` 停止已有实例，睡眠或 limbo 等条件可延后实例化和启动，启动后的初始化回调见各树。[替换边界](../../../../raw/current/scripts/entityscript.lua#L1129-L1143)、[启动顺序](../../../../raw/current/scripts/brain.lua#L206-L218)

## 关键流程

各根优先节点按源码顺序重评，普通猪、疯猪、科学怪猪设 0.5 秒，守卫 0.25 秒。普通子节点重评时，抢先返回 `RUNNING` 或 `SUCCESS` 即占当前优先位置；周期内可继续访问上次的运行分支，事件节点有专门的复查规则。普通猪昼间子树为 0.5 秒、非白昼子树为 1 秒。`DoAction` 在 READY 时求取候选，无候选即 FAILED；有候选则给 locomotor，后续接受动作成功／失败回调，也会因动作失效或配置超时而失败。[根设置与昼夜](../../../../raw/current/scripts/brains/pigbrain.lua#L341-L428)、[守卫](../../../../raw/current/scripts/brains/pigguardbrain.lua#L74-L98)、[疯猪](../../../../raw/current/scripts/brains/werepigbrain.lua#L36-L52)、[科学怪猪](../../../../raw/current/scripts/brains/frankenpigbrain.lua#L35-L58)、[周期与优先调度](../../../../raw/current/scripts/behaviourtree.lua#L533-L557)、[重评／继续](../../../../raw/current/scripts/behaviourtree.lua#L582-L636)、[动作节点生命周期](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L56)

### pigbrain 普通猪

| 候选／条件 | 决策及后续 |
|---|---|
| 根节点 | 恐慌等紧急处理优先。无战斗目标或攻击冷却结束时可评估追击，协助被缠住的首领先于冷却中的后撤；随后还有火灾、躲反目猪人、面向交易者、首领礼物、比赛或观赛和昼夜分支。代币礼物以现有首领、足够忠诚度和库存代币为门禁，给出 `DROP` 动作候选。[优先树](../../../../raw/current/scripts/brains/pigbrain.lua#L390-L428)、[礼物候选](../../../../raw/current/scripts/brains/pigbrain.lua#L165-L179)、[DROP 执行](../../../../raw/current/scripts/actions.lua#L1169-L1188) |
| 白昼砍树、跟随 | 找吃的在帮助砍树前，帮助砍树在跟随前。砍树公共 helper 的开始／继续允许已建议的树、首领的相应状态或附近桦树精条件；生成动作还要走搜索及显式树目标的消费逻辑。动作执行时序见 [[reference/stategraphs/SGpig#sgpig-工作交易反馈与回家|SGpig 工作动作]]。[白昼顺序](../../../../raw/current/scripts/brains/pigbrain.lua#L341-L363)、[砍伐默认值](../../../../raw/current/scripts/brains/braincommon.lua#L315-L350)、[节点装配](../../../../raw/current/scripts/brains/braincommon.lua#L414-L442) |
| 觅食 | `busy` 时跳过；先在库存找可吃物。库存找不到时，旁观者不再搜索世界；按上次进食间隔决定是否搜索及是否限肉，地面食物还需存在至少 8 秒、可通行且排除曼德拉草。地面成功给 `EAT` 候选，架上食物给 `TAKEITEM` 候选，取物和进食各自结算。[觅食判定与分支](../../../../raw/current/scripts/brains/pigbrain.lua#L59-L119)、[EAT 执行](../../../../raw/current/scripts/actions.lua#L799-L810) |
| 非白昼回家 | 优先躲蜘蛛、找吃的、避开未尝试交易的玩家；其后如非洞穴白昼或自身不在光中才评估回家。无首领、无战斗目标且房屋仍有效、未燃烧及烧毁时才返回 `GOHOME` 候选；之后还可在光下徘徊、找光、恐慌。[相位分支](../../../../raw/current/scripts/brains/pigbrain.lua#L366-L388)、[房屋门禁](../../../../raw/current/scripts/brains/pigbrain.lua#L121-L139) |

### pigguardbrain 守卫

- 恐慌、追击、冷却中撤离在最前，其后是回巡逻原点、吃库存食物、向火炬添柴、面向附近玩家、徘徊。回原点要求记录的 `home` 坐标与当前位置相距大于 10，且没有战斗目标；生成 `WALKTO` 给 locomotor 按坐标移动。常见的房屋收纳走 `GOHOME`，这条守卫节点走坐标。[守卫顺序](../../../../raw/current/scripts/brains/pigguardbrain.lua#L74-L98)、[坐标候选](../../../../raw/current/scripts/brains/pigguardbrain.lua#L8-L25)、[距离检查](../../../../raw/current/scripts/brains/pigguardbrain.lua#L61-L64)、[WALKTO 消费](../../../../raw/current/scripts/components/locomotor.lua#L1018-L1034)
- 添柴读取 `homeseeker.home` 的 `fueled` 当前段号，至多 1 段才取现有火炬燃料或生成并尝试放进库存。确认存在燃料后才返回 `ADDFUEL`。候选要求 home 有 `fueled`，自定义 home 缺这个组件会出错。火炬通常由 [[reference/prefabs/pigtorch|猪火炬]] 接管住户来建立此关系。[候选](../../../../raw/current/scripts/brains/pigguardbrain.lua#L27-L41)、[段号定义](../../../../raw/current/scripts/components/fueled.lua#L177-L179)、[登记 home](../../../../raw/current/scripts/components/spawner.lua#L186-L209)
- 火炬添柴在 `SGpig` 的 `pickup` 第 10 帧尝试结算。动作有效性与对象归属先复查，当下目标若仍有效但 `fueled` 已消失，执行端取出的燃料走返还分支；低段位是选动作时的门槛。到执行时，`TakeFuelItem` 通过接纳检查就会调用 `DoDelta`、消耗燃料并返回成功。若火炬已被别人加满，但火炬仍接纳该燃料且该动作有效，燃料仍会被消耗，实际槽值被上限截住。[动作捕获及有效性](../../../../raw/current/scripts/bufferedaction.lua#L2-L47)、[动作映射](../../../../raw/current/scripts/stategraphs/SGpig.lua#L3-L15)、[状态时点](../../../../raw/current/scripts/stategraphs/SGpig.lua#L640-L645)、[添加或返还](../../../../raw/current/scripts/actions.lua#L2189-L2213)、[燃料动作接纳及消费](../../../../raw/current/scripts/components/fueled.lua#L169-L175)、[接纳后消费并返回成功](../../../../raw/current/scripts/components/fueled.lua#L197-L228)、[上限截断](../../../../raw/current/scripts/components/fueled.lua#L305-L322)、[火炬接纳与燃料类型](../../../../raw/current/scripts/prefabs/pigtorch.lua#L128-L134)、[燃料类型](../../../../raw/current/scripts/prefabs/pigtorch.lua#L177-L178)

### werepigbrain 疯猪

外层按 `jumping` 状态标签守护。进入子树后先处理恐慌／电围栏／吐药，再在当前战斗目标未积极攻击自己时尝试吃地面食物，最后追击与徘徊。积极攻击由目标有 combat、默认伤害大于 0、目标当前锁定自己三项决定。节点名 `EatMeat` 的实际食物判定使用 eater 与可通行位置；初始化成功时记当前位置为徘徊参考的 `home` 坐标。[食物和目标判定](../../../../raw/current/scripts/brains/werepigbrain.lua#L6-L30)、[子树与初始化](../../../../raw/current/scripts/brains/werepigbrain.lua#L36-L57)

### frankenpigbrain 科学怪猪

外层同样看 `jumping`。若有目标、当前没在跑，且 `hn_walk_t0` 尚未设或离起走不超过 3 秒，优先以步行追击；之后在不处于冷却时可改走跑动追击。其后才在世界白昼、无目标且家仍有效时准备 `GOHOME`；空闲时围绕记录位置游荡。回家完成由当时存在的 home 组件决定。[科学怪猪条件与顺序](../../../../raw/current/scripts/brains/frankenpigbrain.lua#L17-L63)、[科学怪猪行走状态](../../../../raw/current/scripts/stategraphs/SGpig.lua#L402-L445)、[GOHOME 结算](../../../../raw/current/scripts/actions.lua#L2957-L2977)

## 常见陷阱与限制

- 普通猪与科学怪猪的 `GOHOME` 动作在 SG 第 4 帧执行。若房屋实体仍有效但执行前移除了 `spawner`，消费者依次尝试 `childspawner`、`hideout`；三个组件都没有时发 `onwenthome` 给目标并移除行动者。原版 `spawner` 存在时，还需该行动者是登记子体且房屋未被占用，才收纳入屋。[状态时间](../../../../raw/current/scripts/stategraphs/SGpig.lua#L643-L644)、[GOHOME 执行](../../../../raw/current/scripts/actions.lua#L2957-L2977)、[收纳门禁](../../../../raw/current/scripts/components/spawner.lua#L295-L322)

## 验证记录

- 源码审阅：2026-11-22，Steam build 26474873。核验四树的安装和优先分支、普通砍树与回屋、守卫补燃料、疯猪觅食和科学怪猪追击。
- 未覆盖：比赛车道各赛事接入、月猪的行为树、所有移动节点的路径搜寻细节。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
