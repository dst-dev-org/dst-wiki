# 台词、界面与翻译资源

Steam build `26797476` → `27075228`。旧、新链接分别对应[报告快照](index.md)。行数为文件总增删，同文件分项不累加。已核验限于静态证据。

| 编号 | 变化 | 影响接入／条件 | 证据位置 | 核验状态 |
|---|---|---|---|---|
| <a id="script-25"></a>script-25 | `strings.lua`（+110/−4，资源文案）。新增 `STRINGS.NAMES.RECORD_ADVENT`，简中为“冬季盛宴”。 | **建议调整**唱片名静态表。`record_displayname` 非空时按大写键查名，普通唱片回退逻辑保留，选曲见 [prefab-11](detail-prefabs.md#prefab-11)。 | [旧](../../../raw/archive/build-26797476/scripts/strings.lua#L4200-L4203)、[新](../../../raw/current/scripts/strings.lua#L4200-L4204)、[赋值](../../../raw/current/scripts/prefabskin.lua#L2984-L2990)、[读取](../../../raw/current/scripts/prefabs/records.lua#L57-L65)、[简中](../../../raw/current/scripts/languages/chinese_s.po#L348590-L348592) | 已核验 |
| <a id="script-26"></a>script-26 | `strings.lua`（+110/−4，资源文案）。`STRINGS.UI` 增加 95 个上下文，包括软件键盘、制作人员、GameShare、升级、第二玩家协议、渲染、鼠标与控制提示、局域网、商店和邀请文案。 | **建议调整**完整 UI 字典及格式化测试，保留延迟 `%d` 与会员 `%s` 参数。控件 2、39、100、101 新增说明，不能由此推定输入实现或平台服务已开放。 | [旧键盘位置](../../../raw/archive/build-26797476/scripts/strings.lua#L9521-L9525)、[新键盘](../../../raw/current/scripts/strings.lua#L9526-L9535)、[名单](../../../raw/current/scripts/strings.lua#L9796-L9798)、[主界面](../../../raw/current/scripts/strings.lua#L10385-L10413)、[登录](../../../raw/current/scripts/strings.lua#L10462-L10465)、[选项](../../../raw/current/scripts/strings.lua#L11146-L11235)、[提示](../../../raw/current/scripts/strings.lua#L11301-L11375)、[协议](../../../raw/current/scripts/strings.lua#L11615-L11618)、[本地](../../../raw/current/scripts/strings.lua#L12757)、[隐私](../../../raw/current/scripts/strings.lua#L12866-L12867)、[商店](../../../raw/current/scripts/strings.lua#L14482-L14483)、[控件](../../../raw/current/scripts/strings.lua#L15209)、[邀请](../../../raw/current/scripts/strings.lua#L16328) | 已核验 |
| <a id="script-27"></a>script-27 | `strings.lua`（+110/−4，资源文案）。`CHANGE_MODE_TO_OFFLINE` 去掉皮肤、角色与礼物说明，`INPUT_NAMES[13/14]` 去商标符号，`SESSION_NOT_FOUND_BODY` 补句号。 | **必须适配**精确匹配这四条英文文本的接入。原键保留，不能从提示删句推断离线权限变化。 | [旧离线](../../../raw/archive/build-26797476/scripts/strings.lua#L12819)、[新离线](../../../raw/current/scripts/strings.lua#L12921)、[旧输入](../../../raw/archive/build-26797476/scripts/strings.lua#L15130-L15131)、[新输入](../../../raw/current/scripts/strings.lua#L15235-L15236)、[旧会话](../../../raw/archive/build-26797476/scripts/strings.lua#L16175)、[新会话](../../../raw/current/scripts/strings.lua#L16280) | 已核验 |

## 角色检查台词

17 份台词各只新增 `DESCRIBE.RECORD_ADVENT`。[加载](../../../raw/current/scripts/strings.lua#L16336-L16354)、[覆盖](../../../raw/current/scripts/prefabskin.lua#L2984-L2990)、[检查](../../../raw/current/scripts/stringutil.lua#L364-L404)。若物品自身 `nameoverride` 存在则优先，特殊角色分支也可能先返回。下面的判断仅针对进入对应角色字典的检查。参见[留声机与唱片](../../reference/prefabs/phonograph-and-records.md)。

| 编号 | 变化 | 影响接入／条件 | 证据位置 | 核验状态 |
|---|---|---|---|---|
| <a id="script-28"></a>script-28 | `speech_walter.lua`（+1，资源文案）。`WALTER` 增加唱片皮肤检查语。 | **建议调整**整表覆盖，保留该键。其他旧台词按键查询沿用。 | [旧](../../../raw/archive/build-26797476/scripts/speech_walter.lua#L5573-L5574)、[新](../../../raw/current/scripts/speech_walter.lua#L5575) | 已核验 |
| <a id="script-29"></a>script-29 | `speech_wanda.lua`（+1，资源文案）。`WANDA` 增加唱片皮肤检查语。 | **建议调整**整表覆盖，保留该键。其他旧台词按键查询沿用。 | [旧](../../../raw/archive/build-26797476/scripts/speech_wanda.lua#L5531-L5532)、[新](../../../raw/current/scripts/speech_wanda.lua#L5533) | 已核验 |
| <a id="script-30"></a>script-30 | `speech_warly.lua`（+1，资源文案）。`WARLY` 增加唱片皮肤检查语。 | **建议调整**整表覆盖，保留该键。其他旧台词按键查询沿用。 | [旧](../../../raw/archive/build-26797476/scripts/speech_warly.lua#L5531-L5532)、[新](../../../raw/current/scripts/speech_warly.lua#L5533) | 已核验 |
| <a id="script-31"></a>script-31 | `speech_wathgrithr.lua`（+1，资源文案）。`WATHGRITHR` 增加唱片皮肤检查语。 | **建议调整**整表覆盖，保留该键。其他旧台词按键查询沿用。 | [旧](../../../raw/archive/build-26797476/scripts/speech_wathgrithr.lua#L5531-L5532)、[新](../../../raw/current/scripts/speech_wathgrithr.lua#L5533) | 已核验 |
| <a id="script-32"></a>script-32 | `speech_waxwell.lua`（+1，资源文案）。`WAXWELL` 增加唱片皮肤检查语。 | **建议调整**整表覆盖，保留该键。其他旧台词按键查询沿用。 | [旧](../../../raw/archive/build-26797476/scripts/speech_waxwell.lua#L5531-L5532)、[新](../../../raw/current/scripts/speech_waxwell.lua#L5533) | 已核验 |
| <a id="script-33"></a>script-33 | `speech_webber.lua`（+1，资源文案）。`WEBBER` 增加唱片皮肤检查语。 | **建议调整**整表覆盖，保留该键。其他旧台词按键查询沿用。 | [旧](../../../raw/archive/build-26797476/scripts/speech_webber.lua#L5531-L5532)、[新](../../../raw/current/scripts/speech_webber.lua#L5533) | 已核验 |
| <a id="script-34"></a>script-34 | `speech_wendy.lua`（+1，资源文案）。`WENDY` 增加唱片皮肤检查语。 | **建议调整**整表覆盖，保留该键。其他旧台词按键查询沿用。 | [旧](../../../raw/archive/build-26797476/scripts/speech_wendy.lua#L5535-L5536)、[新](../../../raw/current/scripts/speech_wendy.lua#L5537) | 已核验 |
| <a id="script-35"></a>script-35 | `speech_wickerbottom.lua`（+1，资源文案）。`WICKERBOTTOM` 增加唱片皮肤检查语。 | **建议调整**整表覆盖，保留该键。其他旧台词按键查询沿用。 | [旧](../../../raw/archive/build-26797476/scripts/speech_wickerbottom.lua#L5531-L5532)、[新](../../../raw/current/scripts/speech_wickerbottom.lua#L5533) | 已核验 |
| <a id="script-36"></a>script-36 | `speech_willow.lua`（+1，资源文案）。`WILLOW` 增加唱片皮肤检查语。 | **建议调整**整表覆盖，保留该键。其他旧台词按键查询沿用。 | [旧](../../../raw/archive/build-26797476/scripts/speech_willow.lua#L5538-L5539)、[新](../../../raw/current/scripts/speech_willow.lua#L5540) | 已核验 |
| <a id="script-37"></a>script-37 | `speech_wilson.lua`（+1，资源文案）。`GENERIC` 增加唱片皮肤检查语。 | **建议调整**整表覆盖，保留该键。其他旧台词按键查询沿用。 | [旧](../../../raw/archive/build-26797476/scripts/speech_wilson.lua#L5541-L5542)、[新](../../../raw/current/scripts/speech_wilson.lua#L5543) | 已核验 |
| <a id="script-38"></a>script-38 | `speech_winona.lua`（+1，资源文案）。`WINONA` 增加唱片皮肤检查语。 | **建议调整**整表覆盖，保留该键。其他旧台词按键查询沿用。 | [旧](../../../raw/archive/build-26797476/scripts/speech_winona.lua#L5537-L5538)、[新](../../../raw/current/scripts/speech_winona.lua#L5539) | 已核验 |
| <a id="script-39"></a>script-39 | `speech_wolfgang.lua`（+1，资源文案）。`WOLFGANG` 增加唱片皮肤检查语。 | **建议调整**整表覆盖，保留该键。其他旧台词按键查询沿用。 | [旧](../../../raw/archive/build-26797476/scripts/speech_wolfgang.lua#L5532-L5533)、[新](../../../raw/current/scripts/speech_wolfgang.lua#L5534) | 已核验 |
| <a id="script-40"></a>script-40 | `speech_woodie.lua`（+1，资源文案）。`WOODIE` 增加唱片皮肤检查语。 | **建议调整**整表覆盖，保留该键。其他旧台词按键查询沿用。 | [旧](../../../raw/archive/build-26797476/scripts/speech_woodie.lua#L5532-L5533)、[新](../../../raw/current/scripts/speech_woodie.lua#L5534) | 已核验 |
| <a id="script-41"></a>script-41 | `speech_wormwood.lua`（+1，资源文案）。`WORMWOOD` 增加唱片皮肤检查语。 | **建议调整**整表覆盖，保留该键。其他旧台词按键查询沿用。 | [旧](../../../raw/archive/build-26797476/scripts/speech_wormwood.lua#L5535-L5536)、[新](../../../raw/current/scripts/speech_wormwood.lua#L5537) | 已核验 |
| <a id="script-42"></a>script-42 | `speech_wortox.lua`（+1，资源文案）。`WORTOX` 增加唱片皮肤检查语。 | **建议调整**整表覆盖，保留该键。其他旧台词按键查询沿用。 | [旧](../../../raw/archive/build-26797476/scripts/speech_wortox.lua#L5551-L5552)、[新](../../../raw/current/scripts/speech_wortox.lua#L5553) | 已核验 |
| <a id="script-43"></a>script-43 | `speech_wurt.lua`（+1，资源文案）。`WURT` 增加唱片皮肤检查语。 | **建议调整**整表覆盖，保留该键。其他旧台词按键查询沿用。 | [旧](../../../raw/archive/build-26797476/scripts/speech_wurt.lua#L5531-L5532)、[新](../../../raw/current/scripts/speech_wurt.lua#L5533) | 已核验 |
| <a id="script-44"></a>script-44 | `speech_wx78.lua`（+1，资源文案）。`WX78` 增加唱片皮肤检查语。 | **建议调整**整表覆盖，保留该键。其他旧台词按键查询沿用。 | [旧](../../../raw/archive/build-26797476/scripts/speech_wx78.lua#L5531-L5532)、[新](../../../raw/current/scripts/speech_wx78.lua#L5533) | 已核验 |

## 本地化清单

按唯一 `msgctxt` 比较两版所有条目。共同新增 178 键，含 UI 95、皮肤名和描述各 30、标签 5、角色台词 17、唱片名 1。另九种语言各补 `firepit_baker` 名称与描述。无删除，全部文件各有 5 个旧 `msgid` 改值，见 script-17、27。

| 文件 | 新键 | 旧键译文改值 | 新键空译文 |
|---|---:|---:|---:|
| `languages/chinese_s.po` | 178 | 4 | 1 |
| `languages/chinese_t.po` | 178 | 4 | 2 |
| `languages/french.po` | 180 | 235 | 2 |
| `languages/german.po` | 180 | 235 | 2 |
| `languages/italian.po` | 180 | 235 | 2 |
| `languages/japanese.po` | 180 | 232 | 2 |
| `languages/korean.po` | 180 | 231 | 2 |
| `languages/polish.po` | 180 | 235 | 2 |
| `languages/portuguese_br.po` | 180 | 235 | 2 |
| `languages/russian.po` | 180 | 235 | 2 |
| `languages/spanish.po` | 180 | 235 | 2 |
| `languages/strings.pot` | 178 | 0 | 178 |

`.pot` 是模板。简中四条旧译文变化是离线提示、两条手柄名和 `STRINGS.STALKER_NPC_PERFORM_CORRUPT.1` 的句末标点。新键中制作人员第 95 项译文为空。**建议调整**用译文字面值比对的工具，先按上下文匹配，再处理空译文。核对范围为键与原文、译文差异，未评价每种语言的译文质量或运行显示。

[旧离线](../../../raw/archive/build-26797476/scripts/languages/chinese_s.po#L439860-L439862)、[新离线](../../../raw/current/scripts/languages/chinese_s.po#L440675-L440677)、[旧手柄](../../../raw/archive/build-26797476/scripts/languages/chinese_s.po#L425845-L425852)、[新手柄](../../../raw/current/scripts/languages/chinese_s.po#L426265-L426272)、[旧标点](../../../raw/archive/build-26797476/scripts/languages/chinese_s.po#L419930-L419932)、[新标点](../../../raw/current/scripts/languages/chinese_s.po#L420345-L420347)、[名单](../../../raw/current/scripts/languages/chinese_s.po#L428535-L428537)、[法语补名](../../../raw/current/scripts/languages/french.po#L397390-L397392)、[法语补描述](../../../raw/current/scripts/languages/french.po#L376510-L376512)。
