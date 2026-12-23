---
title: 暗影傀儡行为树
created: 2026-11-22
updated: 2026-12-20
type: mechanism
summary: 比较现行暗影仆人自动施工和搬运、守卫追击与驻点、旧版工种跟随，以及空闲退场条件。
aliases: [shadowwaxwellbrain, 暗影仆人怎么工作, 暗影仆人怎么搬运, 暗影角斗士驻防, 麦斯威尔暗影傀儡跟随]
tags: [mechanism, ai, actions]
dst_build: "steam-buildid:27519578"
sources: [prefabs/shadowwaxwell.lua, prefabs/waxwelljournal.lua, play_commonfn.lua, brains/shadowwaxwellbrain.lua, brains/braincommon.lua, behaviourtree.lua, behaviours/doaction.lua, behaviours/leash.lua, simutil.lua, stategraphs/SGshadowwaxwell.lua, components/combat.lua, components/petleash.lua, tuning.lua]
reliability: verified
validation: source-reviewed
status: active
---

# 暗影傀儡行为树

## 快速判断

- [[reference/prefabs/shadowwaxwell|七种暗影傀儡实体]] 共用一个 Brain，启动时按 `shadowworker`、`shadowprotector` 和其余注册分出三棵树。领袖取 `follower:GetLeader()`，正常玩家召唤由 `petleash` 登记。舞台舞者另由剧本发送跳舞事件。[主模拟安装](../../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L551-L569)、[领袖读取](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L56-L62)、[登记](../../../../raw/current/scripts/components/petleash.lua#L160-L173)、[三种根](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L360-L368)、[守卫和旧版根](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L440-L493)
- 现行仆人与守卫以出生点为工作或驻防锚点，启动后的初始化会在尚无出生点记录时补记；原版法术生成后会另行记录落地位置。找不到有效记录时，不能用当前玩家位置推断原驻点。[初始化](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L495-L499)、[法术落点登记](../../../../raw/current/scripts/prefabs/waxwelljournal.lua#L109-L115)、[保存与回读](../../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L20-L59)
- 工人任务、捡物和交付最终排给 locomotor，缓存动作失效可令节点失败。是否真正开始扣工作量、交物和取消看 [[reference/stategraphs/SGshadowwaxwell|状态图]] 的执行点。[DoAction](../../../../raw/current/scripts/behaviours/doaction.lua#L19-L56)

## 关键流程

三根优先树的周期均为 0.25 秒，按选择规则在重评时检查较高节点，周期内可继续访问已在运行的分支。舞蹈与观赛在三根中都较早。领袖处于舞蹈状态时，经半径 2 的跟近再推 `dance`；共享图收到后在非忙条件下消费，抛弃原缓冲动作。观赛条件看领袖参加小游戏，并要求傀儡当前无战斗目标或目标也是小游戏参与者。[舞蹈与观赛条件](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L217-L224)、[观赛门禁](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L254-L279)、[根前置](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L337-L358)、[舞蹈距离](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L29)、[靠拢节点](../../../../raw/current/scripts/behaviours/leash.lua#L10-L29)、[状态接收](../../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L259-L263)、[清缓冲](../../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L958-L983)、[优先节点](../../../../raw/current/scripts/behaviourtree.lua#L582-L636)

### 现行仆人施工与搬运

- **候选。** 避爆与避险在先，工作内层要求没有 `phasing` 或 `recoil`，取候选还要求非 busy 且有领袖。若 `statemem.target` 非空，先验证地面、可见、未燃烧、可工作及共享排除记录，并用目标当前的 `GetWorkAction` 选 CHOP／MINE／DIG；此分支只认当前动作。重新找目标时先查当前位置附近 4；这一近搜只有工人距出生点不超过 16 才保留。失败再从出生点查半径 12。挖掘新候选限定树桩、坟墓或农田残余标签。[筛选](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L125-L162)、[旧目标及近搜](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L169-L214)、[挖掘标签](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L39)、[范围](../../../../raw/current/scripts/tuning.lua#L2833-L2835)、[优先级](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L389-L421)
- **占用与续做。** Brain 启动有领袖时持有其 `_brain_pickup_ignorethese` 表。筛选最后 1 点工作量的候选时登记目标，领袖的 5 秒任务再清记录；近搜在登记之后仍可因为工人距出生点过远而丢弃刚选目标。找到的动作与当前 `pre*` 状态匹配时，Brain 留在等 SG 续做的分支，暂不把新动作压过去。原版砍、矿、挖循环缓存的是 `statemem.action`，工作主要由 SG 尝试续做或 Brain 重新搜寻。[共享表](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L362-L368)、[登记与回收](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L43-L54)、[选择副作用](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L140-L161)、[近搜距离门禁](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L201-L214)、[续做等待](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L404-L426)、[砍](../../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L701-L713)、[矿](../../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L753-L769)、[挖](../../../../raw/current/scripts/stategraphs/SGshadowwaxwell.lua#L929-L942)
- **拾取。** 找不到更优先的工作时先评估远距返回，再尝试拾取。未相移时，拾取助手若发现库存有 active item，会先直接丢下并清其共享预约，再检查容量、领袖及搜寻条件。单格库存里已有堆叠会限制新拾取品种和容量；先查仆人附近，再查出生点周边，无出生点时远搜以领袖为中心。允许采集，陷阱走 CHECKTRAP。[参数与顺序](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L369-L388)、[返回与搬运节点](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L427-L438)、[清预约与库存检查](../../../../raw/current/scripts/brains/braincommon.lua#L463-L518)、[搜索中心](../../../../raw/current/scripts/simutil.lua#L476-L487)、[拾取和交付分支](../../../../raw/current/scripts/brains/braincommon.lua#L581-L614)
- **交付与整堆丢下。** 这两个候选共用门禁，要求仆人未相移、领袖未被判正在战斗，且领袖距出生点严格小于 12；无出生点时从仆人当前位置量。最近 6 秒开始或实际攻击会挡交付；最近受击通常也挡，若留下的攻击者存在但没 combat，则当环境伤害处理。通过门禁后优先试给物，玩家领袖走 `GIVEALLTOPLAYER`，容器无空余等情况可再试整堆 `DROP`。拾取入口丢 active item 走拾取分支的检查。[判战](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L309-L335)、[送回条件](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L369-L388)、[给物半径](../../../../raw/current/scripts/tuning.lua#L2834)、[距离和优先级](../../../../raw/current/scripts/brains/braincommon.lua#L594-L614)、[给／丢候选](../../../../raw/current/scripts/brains/braincommon.lua#L521-L562)

### 现行守卫、旧工种与退场

| 路径 | 优先条件及结果 |
|---|---|
| 现行守卫 `shadowprotector` | 跳舞与观赛后先避爆，再追击。没有选中时让位给回驻点、面向领袖、徘徊及空闲退场。索敌和保持目标由宿主 combat 回调接线，不通过旧版跟随节点。[根](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L440-L457)、[宿主索敌](../../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L252-L284)、[检查安装](../../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L322-L340) |
| 旧四种及舞台 | 共用回退根。领袖在 14 内才考虑内层避爆、旧角斗士的闪避／追击、避险及旧工种的单项工作。旧工种从领袖周围找新目标；若状态有目标引用，会比对其当前工作动作与该工种要求，还验地面、燃烧、可见性和距领袖等条件。其后是 Follow 与面向附近玩家。舞台演员直接发 `dance`，该剧本入口无需有领袖。[旧工作候选](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L87-L123)、[回退根](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L459-L490)、[旧版距离](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L19-L29)、[舞台推事件](../../../../raw/current/scripts/play_commonfn.lua#L226-L237) |
| 空闲退场 | 现行两种只有到了各自根末尾的闲逛并行分支，才用循环等待节点和领袖距出生点检查。等时设 10 秒，领袖存在且距有效出生点达到相应范围才发 `seekoblivion`。工作、追击等优先分支会占用先行位置；宿主 `obliviate` 计时与实体休眠清理各有入口。[等待和距离](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L294-L306)、[仆人挂载](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L427-L438)、[守卫挂载](../../../../raw/current/scripts/brains/shadowwaxwellbrain.lua#L449-L457)、[宿主退场](../../../../raw/current/scripts/prefabs/shadowwaxwell.lua#L79-L128)、[空闲秒数](../../../../raw/current/scripts/tuning.lua#L2837) |

## 验证记录

- 源码审阅：Steam build 26474873 的共享接入、三根选择、工作资源、搬运入口、退场事件及必要消费者。
- 未覆盖：外部修改换领袖、路径绕行、所有自定义拾取或工作标签组合。
- 游戏运行：未运行。
- 2026-12-20，Steam build 27519578：[引用迁移（ALL）](../../../updates/build-27519578/index.md#wiki-沿用记录)仅更新来源行号与显示位置，原结论沿用；早期版本依据既有追溯记录；未运行游戏。

返回 [[index/reference/mechanisms/ai/index|生物 AI 与行为树]]。
