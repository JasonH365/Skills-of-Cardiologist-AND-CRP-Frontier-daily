---
name: cardio-pharma-frontier-daily-lite
display_name: 心血管相关医药前沿日报（Integrated Lite）
display_name_en: Cardiovascular Pharma Frontier Daily (Integrated Lite)
description: 生成一份发给用户的「X 每日简报」形态晨间日报（热点汇总、内容审核、节日与节气；医学栏含固定子节，空则写「无」），命中时附加生日提醒；另在合稿时采集 25 家药企医药 MNC 三段报（不并入发出的日报，可单独落盘/归档）。一手信源纪律与永久屏蔽清单见 references。触发词：X 每日简报、晨间日报、心血管医药日报、医药前沿日报。
description_zh: 0.9.4：发出的日报 = X 每日简报 +（命中时）生日提醒；医药 MNC 三段报单独采集/归档，不并入发出稿。监测名单恢复 25 家（含中资四家）。医学栏固定子节与节日三日均覆盖，空则写「无」。
description_en: Version 0.9.4. Sent pack = X-style daily briefing plus optional birthday on hit; 25-company MNC three-section brief collected separately (not in the sent daily). Empty medicine subsections and festival days write 「无」. Primary-source discipline and permanent blocklists unchanged in substance.
examples_zh:
- "生成今日晨间日报 / X 每日简报"
- "按本技能规则写今天的 X 每日简报样稿（不含医药 MNC）"
- "单独合一份窗口内 25 家药企 MNC 三段报并归档"
examples_en:
- "Generate today's X-style morning briefing per this skill (no MNC section in the sent pack)"
- "Compose the separate 25-company MNC brief for archive only"
version: 0.9.4
version_name: integrated lite
---

# 心血管相关医药前沿日报（Integrated Lite）

版本：**0.9.4 integrated lite**。

## 零、绝对红线：永久屏蔽信源（最高优先级，无任何例外）

1. **同花顺、东方财富永久屏蔽**：生成日报任一栏目时，一律不得打开、检索、引用、转述其内容，也不得作为检索起点、交叉核对、数据核对、热度或行情参考。
2. **域名与别名清单**（命中即放弃）：`10jqka.com.cn`、`m.10jqka.com.cn`、`news.10jqka.com.cn`、同花顺财经、同花顺 iFinD、同花顺问财；`eastmoney.com`、`forex.eastmoney.com`、`finance.eastmoney.com`、东方财富网、东方财富 Choice、天天基金、股吧。
3. **同类财经门户等同处理**：雪球、证券之星、和讯、财联社、第一财经、每日经济新闻、界面新闻、财新等以行情、个股快讯、财报摘要、公告搬运、榜单盘点为主业的财经门户与资讯聚合站，及其频道页、快讯页、转载页，一律不作信源。
4. **"永不"的含义**：不受时间、栏目、用途、事件重要性、来源唯一性影响。某事件只在此类来源出现时，回到一手来源核实；一手确无披露则整条不写，不以屏蔽来源补位。
5. **成稿自查（必做）**：保存或交付前逐字检索成稿，确认不含 `同花顺`、`东方财富`、`10jqka`、`eastmoney` 字样及其链接；命中则替换为一手来源或删除该条。

## 一、用途与触发

本技能区分两类产出：

1. **发出的日报（用户收到的那一份）**：形态固定为「**X 每日简报**」；命中配置生日日期时附加生日提醒。**不得**把《医药MNC动态每日简报》并入发出稿。不另发一份独立 X 简报。不编造 NCT、试验、获批、交易、金额、链接或帖文。
2. **医药 MNC 三段报（单独采集）**：合稿时仍按 25 家名单与三类信息采集；写入独立文件（路径取配置），并可选择只把 MNC 部分追加到归档目录。**不**写入发出的日报。

发出稿固定块：

1. **热点汇总**：政治、社会新闻、AI 圈、股票投资、**医学**（固定子节，空则写「无」）、有趣的技术。
2. **内容审核**：监测账号取自配置项 `review_x_handle`（见 @references/config-template.md）；勿把个人姓名、邮箱、本机路径写死在技能包内。
3. **节日与节气**：今天及未来两天**三日都写**；某日无节日/节气则写「窗口内无符合标准的节日或节气」。
4. **生日提醒**（可选）：仅命中时写入；无命中则整节省略，不写「无」。

触发示例：「生成今日晨间日报」「写今天的 X 每日简报」「按技能出今日样稿」「单独合 MNC 归档稿」。

## 二、首次使用配置（必需）

1. 首次成稿前，向用户索取一个**本地存档目录的绝对路径**（若用户要求「仅对话展示、不写文件」，本次可跳过并存档说明）。未取得路径前不得猜测或使用示例路径写入文件。
2. 将路径写入工作区配置：`<当前工作区>/config/cardio-pharma-frontier-daily/config.md`（目录不存在则创建）。字段见 @references/config-template.md。该配置**不随技能包分发**。
3. **内容审核**用的 X 账号句柄写入配置项 `review_x_handle`（示例占位即可，勿写死真实个人信息）。
4. 可选：配置生日日期占位字段（公历 / 农历规则见配置模板）；日期只存在于用户本地配置，**不得**写进技能包。
5. 后续运行先读配置；用户更换目录或审核账号时只更新对应字段。

## 三、输入约定

1. **时区**默认 `Asia/Shanghai`（北京时间）。
2. **医药 MNC 采集窗口**：前一日 **09:00** 至当日约 **08:30**（可按配置调整）。按条目实际发布/登记时间过滤。文首写窗口与 ClinicalTrials.gov `dataTimestamp`。未过对应美国日历日刷新前，不写「今日 CTG 零登记」。打不开监管原文时须说明「未能打开」或「未能独立核验」，不得装作已核验。
3. **X 热点窗口**：按既有 X 每日简报惯例（通常覆盖「昨日」热点；美股等跨时区事项在采集说明中写清覆盖区间）。与昨日简报重复的数据本身不重复罗列，可只保留新的市场反应或后续进展。
4. **推荐自动化节奏**（本技能本身不含调度器；由客户端另行配置）：约 **08:30** 合稿但不发送；约 **09:00** 只发发出的日报那一份。若 08:30 尚无当日 X 简报定稿，先写一行「X 每日简报 08:30 尚未定稿」，09:00 再补一次；**不用昨日稿**。
5. 发出稿文件名建议：`YYYY-MM-DD日报.md` 或用户指定名称。MNC 独立稿与归档文件名见 @references/mnc-template.md。

## 四、执行流程

1. **读取配置与参考**：配置文件 → @references/watchlist.md（25 家监测名单）→ @references/focus-and-rules.md → @references/sources.md → @references/report-template.md → @references/mnc-template.md。
2. **采集 X 热点**：按权威媒体原帖与既有简报口径整理政治、社会新闻、AI 圈、股票投资、有趣的技术；措辞区分「已证实 / 存疑 / 报道转述」，不擅自裁断未确认事实。
3. **填写医学栏（X 简报内，非 MNC 三段报）**：
   - 标题固定为「医学（心血管 / 临床研究 / 药物 / 重症 / 心血管创新器械 / AI 心血管影像）」。
   - 固定四个子节，**空则写「无」**（或「无当日合格新条目」等与样稿一致的空表述）：重症 / 危重症权威期刊更新；心血管创新器械；AI 心血管影像；其余心血管 / 临床研究 / 药物。
   - AI 心血管影像允许期刊与权威刊规则见 @references/focus-and-rules.md；**不要**为凑篇幅另猎期刊 TOC 或 PubMed。
   - 不编造帖文或 PMID；若条目已核实有 PubMed PMID，可用可点击 PubMed 链接；尚未见刊则写「尚未见刊，暂无 PMID」。
4. **单独采集医药 MNC（不并入发出稿）**：
   - 针对 @references/watchlist.md 的 **25 家**（含中资四家），无排序、无「特别关注」。
   - 只收三类：新开临床研究；新增临床适应症/申报；商业交易（BD、许可、并购）。
   - 固定三节，空节写「无」；每条须有来源名与原文链接。
   - 信源优先级与屏蔽清单见 @references/sources.md 与 @references/mnc-template.md。
   - 若某条本身已对上关注方向，可在原位加标签；**不要**为贴标签去搜期刊或 PubMed。
5. **生日提醒**：仅当「今天 + 7 天」等于配置中的公历或农历生日日期时写入；无命中则整节省略。农历规则（若用户配置了农历生日）：闰月用非闰月；小月无三十则用该月最后一天。
6. **成稿**：发出稿严格按 @references/report-template.md；MNC 按 @references/mnc-template.md。发出稿**不要**加入会员/优惠/促销栏目，**不要**追加 MNC 三段报。
7. **归档（可选）**：仅在配置允许写入时，把 **MNC 部分**追加到 `archive_dir` 下的 `YYYY-MM-DD日报.md`，标注 `writer_name` 与当地时间。不改、不删他人段落。不写 `sandbox` 目录。不把 X 简报、生日或优惠写入该 MNC 归档追加。不把归档文件当发出稿信源。
8. **自查后交付**：完成第零节关键字自查；确认发出稿无 MNC 三段报、无技能包禁止写入的个人敏感信息。

## 五、质量约束

1. 不编造试验、批准、交易、金额、NCT 或 URL；监管页面打不开时明确「未能打开」或「未能独立核验」。受理 / sBLA accepted 不是获批；不得在未打开监管页时写「获批」或「监管已确认」。
2. 监测名单内企业一视同仁，不设固定排序或「特别关注」。
3. 量化数据须附出处；公司新闻稿不能假装成已打开的监管原文。
4. 成稿不得出现同花顺、东方财富及其域名；不得以公众号、动脉网、腾讯新闻、空之客、聚合页等二手源入选医学或 MNC。
5. 技能包与成稿惯例中，勿写入用户真实姓名、真实生日日期、邮箱、机器 ID、本机绝对路径、券商/VPS、会员优惠等与本包无关的个人信息或过期栏目。审核账号与生日日期只放在用户本地配置。

## 六、参考文件

- @references/sources.md — 信源与检索策略、永久屏蔽清单
- @references/focus-and-rules.md — 领域侧重；X 简报医学栏 vs MNC 采集规则
- @references/report-template.md — **发出的日报**模板（X 简报 + 可选生日）
- @references/mnc-template.md — **单独的**医药 MNC 三段报 / 归档模板（不并入发出稿）
- @references/watchlist.md — 默认 25 家监测名单（含中资四家）
- @references/config-template.md — 本地配置字段

## 七、范围说明

本技能的日报模板只覆盖**日更发出稿**与**单独 MNC 合稿/归档**。周报如有，属另一套流程，不在本包日报模板内展开。
