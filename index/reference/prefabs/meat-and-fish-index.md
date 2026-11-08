---
title: "肉、鱼与加工食材（暂行索引）"
created: "2026-11-14"
updated: "2026-11-14"
type: index
tags: [overview]
---

# 肉、鱼与加工食材（暂行索引）

肉类与水产加工食材 9 页：肉与小肉、怪物肉、鸟腿、蝙蝠翅膀、叶肉、藤壶、火腺与鱼肉两链。

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/meat|肉、熟肉与肉干及肉类共用工厂（meat、cookedmeat、meat_dried）]] | common() 共用工厂：标签与浮动体先于 SetPristine，其余组件仅主模拟；三维 25／1／−10 与 6／10／20 天；猪王金值 1 收（鱼人交付被拒）、晾肉架 2 天；腐坏倍率三档（0／雨暂停恢复常规／酸雨 1+rate），定时完成与烧架速干均不继承鲜度，燃烧死亡可掉熟肉；作祟整叠换怪物肉 | 肉、熟肉、肉干、大肉 / active |
| [[reference/prefabs/smallmeat|小肉与熟小肉、小肉干（smallmeat、cookedsmallmeat、smallmeat_dried）]] | 三态显式堆叠 40；三维 12.5／0／−10 → 12.5／1／0 → 12.5／8／10；晾晒只用 1 天；符合燃烧掉落条件时可出熟小肉，架子烧毁可速干；作祟只抛飞、不换怪物肉 | 小肉、熟小肉、小肉干 / active |
| [[reference/prefabs/monstermeat|怪物肉三态（monstermeat、cookedmonstermeat、monstermeat_dried）]] | 负值三维 −20／18.75／−15 起；熟态保质 15 天反长于熟大肉；金值 0 猪王拒收；怪物值≥2 且无 inedible 才通过千层饼配方判定 | 怪物肉、熟怪物肉、怪物肉干 / active |
| [[reference/prefabs/drumstick|鸟腿与炸鸟腿（drumstick、drumstick_cooked）]] | 干制 1 天成小肉干、烤成炸鸟腿；炸鸟腿经 `cancook` 派生登记、可进锅只算半份肉；三维 12.5／0／−10；火鸡、秃鹫、企鹅与麋鹿鹅的掉落；符合燃烧掉落条件时可出炸鸟腿 | 鸟腿、炸鸟腿 / active |
| [[reference/prefabs/batwing|洞穴蝙蝠翅膀与裸露鼻孔（batwing、batwing_cooked、batnose、batnose_cooked）]] | 四注册同页对照；翅膀带漂浮与雪人装饰，鼻孔挂架与干好两个 build；干制均成小肉干；蝙蝠 25%、裸鼹蝠约 1/3；符合燃烧掉落条件可出熟翅膀／炭烤鼻孔 | 洞穴蝙蝠翅膀、熟蝙蝠翅膀、裸露鼻孔、炭烤鼻孔 / active |
| [[reference/prefabs/plantmeat|叶肉与熟叶肉（plantmeat、plantmeat_cooked）]] | 植物来源肉仍是 MEAT 食性；无 dryable 组件与标签，不能上晾肉架；食人花按展示诱饵与仆从数生成，另由两种小型海鱼 `_inv` 宰杀掉落，熟叶肉还接胡萝卜鼠与小鱼的 `cooking_product`；货架展示堆 ≤5 不给消化候选、>5 才入候选，按名扣件仍可能扣到展示堆 | 叶肉、熟叶肉 / active |
| [[reference/prefabs/barnacle|藤壶与熟藤壶（barnacle、barnacle_cooked）]] | selfstacker 唤醒自动合堆＋quickeat 优先于 sloweat 的进食状态；金值 0；建造配方只收生藤壶；海草收获上限 3、烧毁掉熟藤壶 | 藤壶、熟藤壶 / active |
| [[reference/prefabs/mitegland|火腺与熟火腺（mitegland、mitegland_cooked）]] | 熟制不延长保质；cattoy／rawmeat；生吃给非生肉食者挂火腺 debuff：温度修正 +60、60 秒；无直接伤害但可越过过热阈值掉血（速率可被角色覆盖），烧着死亡可出熟火腺 | 火腺、熟火腺 / active |
| [[reference/prefabs/fishmeat|鱼肉两链六注册（生鱼肉、小鱼块及熟／干态）]] | 生品 3 天即腐坏成鱼专用 spoiled_fish／spoiled_fish_small；干品 15 天；烤制继承鲜度；海洋鱼按各鱼四张表（宰杀／重鱼／腐坏／上火烤）取值，如 `oceanfish_small_8` 宰杀与上火烤都给熟小鱼块，一角鲸／岩石大白鲨另有掉落 | 生鱼肉、鱼排、鱼肉干、小鱼块、熟小鱼块、小鱼干 / active |

返回 [[index/reference/prefabs/index|原版 Prefab 索引]]。
