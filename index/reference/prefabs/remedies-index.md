---
title: "药剂与修补（暂行索引）"
created: "2026-11-11"
updated: "2026-11-18"
type: index
tags: [overview]
---

# 药剂与修补（暂行索引）

26 个物品主注册：直接治疗五件与 healer/maxhealer 链、修补用品、状态消耗药剂、蜘蛛与蚊子相关药剂。buff 类关联注册（healingsalve_acidbuff、healingsalve_fumarolebuff、tillweedsalve_buff、ipecacsyrup_buff、compostheal_buff 五个同文件 buff）随各页正文承载，不另建页；蚊血注射液正文讲解的独立关联 buff merm_healthregenbuff 同样随页承载。

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/healing-salves|治疗药膏族（healingsalve、healingsalve_acid、healingsalve_fumarole、bandage、bandage_butterflywings）]] | healer 链族级主章节：候选／执行／回调三层门禁，healerbuffs 放行禁疗目标出动作（Wanda/墙不回血、仍耗一件，能否真挂 buff 另受 DebuffsEnabled 门禁）；黏糊糊的药膏免宿主酸雨生命伤害（库存腐蚀与装备分摊照旧）、避火膏火焰伤害乘 0＋夏季隔热 +60（buff 实际统一 240 秒，fumarole 专用 120 秒常量是死常量）；蜂蜜药膏 30 点；扑腾绷带 24 点＋仅执行者有 Walter 技能才 +10 理智 | 治疗药膏、黏糊糊的药膏、避火膏、蜂蜜药膏、扑腾绷带、酸蚀药膏（旧称）、healerbuffs / active |
| [[reference/prefabs/lifeinjector|强心针（lifeinjector）]] | 全库唯一 maxhealer 注册：恢复的是生命上限惩罚，默认每用 -0.25（无设置调用）；候选无 healerbuffs 例外，Wanda/墙出不来动作；无惩罚目标照用白耗 | 强心针、生命注入器、Booster Shot、生命上限 / active |
| [[reference/prefabs/tillweedsalve|犁地草膏（tillweedsalve）]] | healer 10 点＋每 3 秒 1 点×20 跳共 30 点；重吃走 Extend 只刷新不叠加；无新鲜度（perishable 整段注释）；show_spoilage 是死标签 | 犁地草膏、荨麻药膏（旧称）、杂草药膏、持续回血 / active |
| [[reference/prefabs/repair-supplies|修补用品（sewing_tape、lunarplant_kit、voidcloth_kit、wagpunkbits_kit）]] | 修补链主章节：胶布双通道（boatpatch 修船漏＋sewing 修衣物 5 天用量耐久），三套件走 forgerepair 材料通道——按 armor→finiteuses→fueled 组件存在性选分支、前项完好时不回退，命中受损项一次回满后按 finiteuses→堆叠→移除消耗；非装备侧另有 storage_robot 直挂接线 | 可靠的胶布、亮茄修补套件、虚空修补套件、自动修理机、修理包、缝纫胶带 / active |
| [[reference/prefabs/ipecacsyrup|泻根糖浆（ipecacsyrup）]] | 沃姆木配方泻药：食用三维为食物基础值（−20 血／+9.375 饥；沃姆木血吸收 0 不掉这 20）；仅猪人／狼猪／月变猪人／皮弗娄牛四 SG 进入 ipecacpoop 中毒（玩家与兔人无 buff），初次挂接无中断无重喂时前 15 次计时各产 1 粪便（末次约 45 秒）、第 16 次约 48 秒只停 buff；扣血合计 −75 为未减免不中断时的名义总量（有 health 才请求、可被无敌／吸收／减伤拦截）；五个 Brain 挂 Panic 条件节点、以行为树选中为前提 | 泻根糖浆、泻根中毒、吐根糖浆（旧称）、泻药 / active |
| [[reference/prefabs/bathbomb|沐浴球（bathbomb）]] | 玩法出口有二：投泉与作 MED_FUEL（45 秒基础当量）燃料。投弹后按月相收尾——满月投弹或后续满月玻璃化并清空两个标志（热 0）、非满月发光发热（ACTIVE=90）；隐居者温泉激活水源＋1 天计时，Pearl 需 bathingpool＋无冷却＋余量 ≥30 秒且被行为树选中才泡；本 build 无 perishable；入口有配方与森林任务集静态布景配置 1 处 | 沐浴球、浴球（旧称）、浴弹、温泉 / active |
| [[reference/prefabs/compostwrap|肥料包（compostwrap）]] | 养分基值 {24, 32, 24}；沃姆木自我施肥触发持续回血（每 2 秒 2 点、首次计时 32.1 秒留第 16 跳，满程名义 32 点受生命上限与提前停止约束，再施取 max 不重启周期）；施肥（FERTILIZE，含沃姆木自施）／部署土格／作燃料（毒云）／SMOTHER 闷熄四用法；落地生苍蝇子实体 | 肥料包、堆肥包（旧称）、堆肥纸、沃姆木回血 / active |
| [[reference/prefabs/coolant|核化液（coolant）]] | waterproofer 效果 0＝仅物品自身不受潮，不提供玩家防水。"coolant" 标签无玩法消费者。旺普已击败时，变异巨兽的固定战利品清单加入 1 个，实际落地仍受宿主的燃烧结算影响。消耗于火花柜（security_pulse_cage）配方，本身不可合成 | 核化液、冷却剂（旧称）、Nucleation Fluid / active |
| [[reference/prefabs/spider-remedies|蜘蛛腺与治疗黏团（spidergland、spider_healer_item）]] | 腺体通用 8 点治疗＋6 条配方料（另蜘蛛帽拆解返还），蜘蛛掉落 25% 共池＋作祟必出；黏团（韦伯专属配方）使用不设角色门禁：spiderwhisperer 主目标 +8、半径 5 内通过排除标签的合格蜘蛛各 +80（主目标是范围内合格蜘蛛时也吃到 +80；不受主目标是否蜘蛛限制），手动 DoDelta 不乘 efficientuser、不查 canheal | 蜘蛛腺、蜘蛛腺体（旧称）、治疗黏团、Healing Glop / active |
| [[reference/prefabs/spider-mutators|蜘蛛变身涂鸦（mutator_warrior、dropper、hider、spitter、moon、healer、water）]] | 7 件同工厂对照：喂食或对蜘蛛使用、通过门禁且变体不同时变身对应变种（MUTATE_SPIDER 动作、SG EAT 拦截与 trader→oneat 三路在自由蜘蛛的 SG mutate 状态汇合；收容蜘蛛绕 SG 同格换新；同型直接动作拒绝、同型喂食照常吃下）；edible MEAT/MONSTER 基础 -3 血；SPIDERCRAFT_ONE 无原版授予途径，实际靠驯服对应蜘蛛解锁 | 变身涂鸦、蜘蛛变异剂、Switcherdoodle / active |
| [[reference/prefabs/mosquitosack|蚊子血囊（mosquitosack）]] | 蚊子击杀按掉落表基础概率 50%（可被有效幸运来源修正）、谋杀逐只掷基值 50%（不经幸运修正）＋气球堆 3 天消失换 2 个（进包清零计时、落地重开）；8 点治疗、fillable 装水变水球（产物交最外层持有者的 inventory／container；不能对海装水）、vitae 鲜度修理（消费者仅小痒痒）、10 条配方材料 | 蚊子血囊、蚊子血袋（旧称）、血袋 / active |
| [[reference/prefabs/mosquitomermsalve|蚊血注射液（mosquitomermsalve）]] | 沃特二技能配方。正常 HEAL 拒绝已死目标、玩家鬼魂与非合法鱼人目标，拒绝时不消耗。合格沃特即时 +16、鱼人 NPC +100。使用者三技能为允许 debuff 的目标追加 10 秒再生，玩家 1 点／跳、鱼人 5 点／跳，末跳可能落空。合格活体禁用 debuff 时仍耗药，无再生。不可燃、无新鲜度 | 蚊血注射液、鱼人药膏（旧称）、Blood Shot、`merm_healthregenbuff`、鱼人再生 / active |

返回 [[index/reference/prefabs/index|原版 Prefab 索引]]。
