---
title: "厨房与储藏设施"
created: "2026-11-21"
updated: "2026-11-30"
type: index
tags: [overview]
---

# 厨房与储藏设施

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/cookpot|烹饪锅与远古窑（cookpot、archive_cookpot）]] | 两种固定锅共用四格投料与原版共用食谱。开煮时选定产物、清料并锁锅，取出后开放。档案馆远古窑可由布局预装尘土块。普通固定锅 8 个皮肤键，恐怖大锅两键共用 build | 烹饪锅、远古窑、固定锅投料、档案馆尘土块、cookpot、archive_cookpot / active |
| [[reference/prefabs/birdcage|鸟笼（birdcage）]] | 普通笼鸟肉换鸟蛋，有对应种子注册的生作物可换种。月盲乌鸦与奇形鸟改产腐烂鸟蛋或腐烂物。亮喙鸟收月亮碎片，注能碎片累计 3 份开启冷却并置位延迟产出。饿死与中毒走单格货架。8 个皮肤键，恐怖鸟笼两键共用 build | 鸟笼、鸟笼喂食、鸟笼换蛋、鸟笼换种、亮喙鸟投喂、birdcage、birdcage_placer / active |
| [[reference/prefabs/treasurechest|箱子家族（箱子、华丽箱子、大号华丽箱子、显眼箱子、沉底宝箱、损坏的箱子）]] | 普通、华丽与显眼箱为九格，大号华丽箱为十二格。普通箱超堆坍塌后可翻找余货或投料重建，迷宫场景首次开箱判陷阱，守护者死亡奖励入大号箱，显眼箱装入盒中泰拉并按布局接机关。十五格沉底宝箱打捞后仍锁住，锤碎取货。普通箱升级切换对应皮肤，仍为九格 | 箱子开箱条件、箱子坍塌、箱子重建、损坏的箱子、迷宫箱陷阱、远古守护者宝箱、treasurechest、treasurechest_placer、pandoraschest、minotaurchest、terrariumchest、sunkenchest、沉底宝箱、沉底宝箱打捞、collapsed_treasurechest、箱子升级皮肤、钟表匠箱子 / active |
| [[reference/prefabs/saltbox|盐盒（saltbox）]] | 九格，常规准入看新鲜度、cookable、部署及小生物标签和 health Replica。saltbox_valid 可通过专属过滤，仍需通用准入。箱内物品基础腐败速率为 0.25。4 款盐盒皮肤 | 盐盒、盐罐、盐盒能放什么、盐盒保鲜、saltbox、saltbox_placer、saltbox_valid / active |
| [[reference/prefabs/dragonflychest|龙鳞宝箱（dragonflychest）]] | 十二格防火箱。升级解除槽内堆叠上限并切换外观。最后一锤先逐槽卸货，余货够 15 组且落点可通行、限额再卸后仍有余货才成堆。余货达到门槛但落点不可通行时，额外最多卸 15 组，剩余随箱移除。绿杖的宿主事件单独判定。坍塌堆可翻找或重建 | 龙鳞宝箱、龙鳞箱、龙鳞宝箱无限堆叠、龙鳞宝箱坍塌、龙鳞宝箱重建、损坏的箱子、dragonflychest、dragonflychest_placer、collapsed_dragonflychest、猛兽箱子、利维坦箱子 / active |
| [[reference/prefabs/fish_box|锡鱼罐（fish_box）]] | 船或码头的二十格海产容器，按 smalloceancreature 收物并以 −1/3 基础倍率回鲜，温度等修正仍生效。拆除会移除带 fish_def 的槽中物，最多生成五只世界态生物，有当前平台时请求中漏 | 锡鱼罐、鱼箱、海鱼保鲜、鱼箱回鲜、船上存鱼、fish_box、fish_box_placer、银金枪鱼罐、海盗桶 / active |
| [[reference/prefabs/magician_chest|魔术师箱子与暗影共享储藏]] | 魔术师箱子、暗影切斯特与魔术师高礼帽访问当前分片的同一十二格库存。主库拒收 irreplaceable、按格持久化，拆箱只移除该入口 | 魔术师箱子、魔术箱、暗影共享储藏、口袋维度容器、magician_chest、magician_chest_placer、shadow_container、梦魇魔术师箱子 / active |
| [[reference/prefabs/meatrack|晾肉架与晾肉巨架（meatrack、meatrack_hermit、meatrack_hermit_multi）]] | 普通架、隐士旧架、晾肉巨架分别有三、一、九格。各件按原料设定独立晾晒，无雨免疫的架遇雨或酸雨暂停。巨架按槽暂存待取盐，正常取物后延迟结算，并受珍珠小屋装饰区约束。三架皮肤分别 4／2／2 款，换皮按槽更新挂绳 | 晾肉架、晾肉巨架、海边废料、晾晒、海带干产盐、隐士收肉、meatrack、meatrack_hermit、meatrack_hermit_multi、meatrack_placer、meatrack_hermit_multi_placer / active |
| [[reference/prefabs/beebox|蜂箱（beebox、beebox_hermit）]] | 普通与隐士蜂箱共用满粉归巢加蜜，休眠满足鲜花、蜂群和季节门禁可开启基础 300 秒计时，采收上限六份。普通箱能锤拆和烧毁，隐士箱随布局与迁居。普通与隐士蜂箱分别 5 款及 2 款皮肤 | 蜂箱、隐士蜂箱、蜂箱收蜜、蜂箱休眠产蜜、蜂箱不产蜜、beebox、beebox_hermit、beebox_placer / active |
| [[reference/prefabs/beehive|蜂窝（beehive）]] | 200 生命值，日常放工蜂，非致死受击或符合条件的作祟可尝试放杀人蜂。死亡先清出蜂组件，普通固定掉三蜜一脾，烧尽另走灰烬 | 蜂窝、野生蜂窝、蜂窝受击放杀人蜂、蜂窝掉蜜脾、beehive / active |
| [[reference/prefabs/wasphive|杀人蜂蜂窝（wasphive）]] | 250 生命值。可见活玩家按近端距离小于 10、远端维持距离小于 13 的迟滞触发，转近尝试放杀人蜂，wormwood_bugs 可豁免本次接近。受击、点燃与作祟另有入口，成功释放取决于两池资源和落点 | 杀人蜂蜂窝、杀人蜂窝、杀人蜂蜂窝靠近出蜂、杀人蜂蜂窝掉落、wasphive / active |
| [[reference/prefabs/mushroom_farm|蘑菇农场（mushroom_farm）]] | 生菇帽或彩色孢子种下即长第一份，沃姆伍德技能影响加速、上限与月亮菇准入。采收及积雪处理已有产物时各扣一次，耗尽投活木修复。2 款架体皮肤，作物按产物覆盖符号 | 蘑菇农场、孢子种植、月亮蘑菇种植、蘑菇农场修复、mushroom_farm、mushroom_farm_placer / active |
| [[reference/prefabs/compostingbin|堆肥桶（compostingbin）]] | 正常投料逐件计绿、棕色，最多六份、每轮耗两份。料色和装量影响时长，运行中补料重算剩余时间。待采成品积到四份后额外成品抛出，烧拆会卸下已积成品 | 堆肥桶、堆肥桶放什么、堆肥比例、堆肥时间、堆肥桶绿料、堆肥桶棕料、compostingbin、compostingbin_placer / active |
| [[reference/prefabs/scarecrow|友善的稻草人（scarecrow）]] | 地表刷鸟选到乌鸦且预选生成点 12 范围内有稻草人时改选金丝雀，雹后变异仍可覆盖。右键给稻草人换装，提交后延迟更新服装与署名。烧焦后停止引鸟与换装 | 友善的稻草人、稻草人引金丝雀、金丝雀生成条件、稻草人换装、scarecrow、scarecrow_placer / active |

返回 [[index/reference/prefabs/index|原版 Prefab]]。
