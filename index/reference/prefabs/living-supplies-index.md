---
title: "生活用品与建材（暂行索引）"
created: "2026-11-12"
updated: 2026-12-12
type: index
tags: [overview]
---

# 生活用品与建材（暂行索引）

打包链与包裹族、休憩、蜂蜡蜡纸、书写标牌、栅栏墙体两族、化石件与机械建材。minisign_drawn 等变体、brokenwall_* 与 placer 类关联注册随各页正文承载。

| 页面入口 | 需求摘要 | 别名 / 状态 |
|---|---|---|
| [[reference/prefabs/bundle|打包纸与包裹（bundle、bundlewrap、giftwrap、红包族等 24 注册）]] | 打包链主章节：四格临时容器按格数定档、开始即消耗包装纸、黑暗静默失败、中断返还并重生成包装纸（读档只恢复记录、不回打包 SG 态）、拆包按存档重建且必返 1 张蜡纸、点燃锁拆；TECH.LOST 走蓝图教学（蜂后必掉／Klaus 袋随机）或成品扫描。捆绑包装皮肤传给成品 | 捆绑包装、捆绑物资、礼物包装、红包、起皱的包裹、种子包、开包、包装纸皮肤、铁质收容舱 / active |
| [[reference/prefabs/bedroll|草席卷与毛皮铺盖（bedroll_straw、bedroll_furry）]] | 草席卷一次性 10 叠、毛皮铺盖 3 次耐久（第 3 次用完醒来即坏）＋入睡后两路调温（睡眠期环境温度按 40 计、tick 30–45 区间外每秒 ±1）；三层使用门禁（候选/SG 拒绝/ShouldSleep 带原因键）、实时逐秒 tick 不跳世界时间；薇克巴顿不能睡。毛皮铺盖 11 个皮肤键，皮肤传入睡眠者符号 | 草席卷、毛皮铺盖、床卷、睡觉 / active |
| [[reference/prefabs/wrapping-supplies|蜂蜡与蜡纸（beeswax、waxpaper）]] | 蜂蜡收到 firemelt 后 10 秒熔毁（单任务不续时、可被停止/入栏事件取消）、不可燃不传火；可直接蜡封巨型作物与无面南瓜（植物与雪人需蜂蜡喷雾——候选按标签相等枚举）；蜡纸＝bundlewrap 直接材料并随拆包返还（挂 tradable 但猪王拒收） | 蜂蜡、蜡纸、蜡封 / active |
| [[reference/prefabs/signs|羽毛笔与小木牌（featherpencil 1＋minisign 族 5）]] | DRAW 链 1.5 半径取遍历序第一个图样、画一笔消耗一支；小木牌走 drawable 非 writeable、画后锁定——挖起/重部署只转移同一份图样，换图需另立未画牌（无图样动作失败）；烧毁非海洋落点才落灰。另收 21 个小木牌皮肤，三态配套 | 羽毛笔、小木牌、画牌、书写 / active |
| [[reference/prefabs/fences|木栅栏、木门与麻刺节点（fence 族 10＋fence_electric 族 3＋field）]] | WALL 部署吸附 1×1 世界单位格（玩家占格仅外沿分支检查）、health absorb 1 拦常规伤害（绕过吸收可致死）、HAMMER 推进拆除且烧毁直接移除；门开合同步对门；电栅栏玩家动作连接成触电电场（受击两段判定独立执行）；TECH.LOST 走废料堆/Daywalker 蓝图链。木栅栏与门的套件皮肤成对传给部署态，门叶承载门皮肤 | 木栅栏、木门、麻刺节点、垃圾栅栏、铁门、电围栏 / active |
| [[reference/prefabs/propsign|木牌（propsign）]] | 猪王掷金小游戏抛出的手持道具。玩家和精英猪挥击击退合格目标并令木牌碎裂，取消游戏、烧毁或读档也会清理 | 木牌、猪王小游戏木牌、猪王竞技场木牌、propsign / active |
| [[reference/prefabs/walls|九种材料墙（wall_* 27＋brokenwall_* 9）]] | 部署即半血、血量四档破损动画、0 血留实体可修复；锤拆掉落随血量折算；stone_2/ruins_2 两件物品是死材料（修复材质失配）；brokenwall_* 是遗迹布局独立实体（五型零掉落）。六种墙的套件与本体有配对皮肤（34 个注册），沿用同一墙体的血量外观档 | 石墙、档案馆石墙、木墙、草墙、铥墙、月岩墙、绝望石墙、废料墙、brokenwall / active |
| [[reference/prefabs/fossil-piece|化石碎片（fossil_piece 3 注册）]] | 洞穴挖掘产出（石笋/蜘蛛洞/石树藤蔓/暗影静脉）＋骨魔击杀返还 8 枚；部署立起化石堆、FOSSIL 材质唯一修复件 | 化石碎片、化石件、stalker 材料 / active |
| [[reference/prefabs/wagboss-constructionsite|战争瓦器人底座（constructionsite 组 5 注册）]] | kit 部署双门禁（竞技场内＋placerindicator 半径 4）、投 3 枚零件建成 wagboss_robot（材料随底座存档、读档重排合体动画后替换；超额剩余退给有背包的玩家建造者）；零件解锁靠工作台 LearnItem | 战争瓦器人底座、底座套装、零件、W.A.R.B.O.T. / active |
| [[reference/prefabs/wagpunk-floor-kit|基底扩展器（wagpunk_floor_kit 组 4 注册）]] | 引擎瓦片直写 WAGSTAFF_FLOOR（无地皮实体）：一次合成 4 枚、五连检门禁（邻接豁免码头/农田、不查铺地指示点）、76 格都需新铺且每枚用在任务格时需 19 次合成；格上实体循环只处置 winchtarget 宿主（先试挪海、无海位打捞后仍移除宿主） | 基底扩展器、Wagstaff 地板、铺地板 / active |

返回 [[index/reference/prefabs/index|原版 Prefab 索引]]。
