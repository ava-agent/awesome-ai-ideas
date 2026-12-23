# Idea 质量巡检 — 2026-12-23

## 基线与范围

来源：https://github.com/ava-agent/awesome-ai-ideas.git；独占临时克隆 main `9c4e305800a45d5f7ef0a8fc6b4519dcb9f23fa3`（与本轮 ls-remote 一致）。与12月16日同源 SHA 比较，ideas/、prs/、p/、idea-tracker.json 增删改均为0；以下是轮换首次发现，不是正文近期恶化。原目录只读。

已读取 tracker；priority=1 的7条 file 路径均不能直接解析：供应链智能-LogiChain-AI.md、ai-appointment-manager.md、rental-detective/README.md、awesome-ai-ideas/ai-workspace-orchestrator.md、awesome-ai-ideas/ideas/ai-personal-growth-coach.md、ai-collaboration-inspiration-engine.md、prs/0140-ai-resume-doctor.md。解除需维护者逐项提供唯一真实路径，不猜测映射。

抽查5份：SupplyChain OS AI、hot autonomous coding/self-hosting（两个issue-1445），IntellectAI、InvoiceFlow（两个issue-1446），Wayfinder Pro（issue-1447）。检查用户、痛点、替代方案、MVP、证据、技术/隐私边界、商业化及重复风险；不进行排名或市场扫描。核对 main 历史质量报告及待审 #1603/#1605/#1608/#1613/#1619 的报告diff；未发现下列三项已被覆盖。

## 新发现1：IntellectAI 缺少结论到原文的证据契约

- 文件：[ideas/issue-1446--for-Researchers-Analysts-Product-Managers-IntellectAI--From-Manual-Web-Research-to-AI-Powered-Intelligence-Analyst.md](../../ideas/issue-1446--for-Researchers-Analysts-Product-Managers-IntellectAI--From-Manual-Web-Research-to-AI-Powered-Intelligence-Analyst.md)，L26–38、L60–70。
- 证据：正文承诺“多源信息整合和知识图谱构建”“自动研究报告生成和更新”，MVP有“每日更新的情报摘要”；但全文未定义结论级引用、抓取时间、相互矛盾来源和失效页面处理。“参考来源”只有项目名称，不能证明研究结论可靠。已有目标人群和订阅价格，尚缺可回放的验证。
- 最小补齐：新增一页证据输出契约，首个场景限定为产品经理对一个竞品发布页的变更摘要；每条结论保存URL、抓取日期、原文片段及推断标记，取证失败显示未知。与手工书签加摘要流程比较。
- 建议验收：固定10组页面快照，含矛盾、删除、重复和无日期来源；每条事实结论均能定位片段，失效来源不得被当作新事实；记录人工核验耗时。未通过前不宣传已验证情报质量。

## 新发现2：InvoiceFlow 缺少发票状态与金额一致性契约

- 文件：[ideas/issue-1446--for-Small-Business-Owners-Freelancers-InvoiceFlow-AI--From-invoicing-pain-to-AI-powered-smart-billing-ecosystem.md](../../ideas/issue-1446--for-Small-Business-Owners-Freelancers-InvoiceFlow-AI--From-invoicing-pain-to-AI-powered-smart-billing-ecosystem.md)，L23–32、L43–52。
- 证据：“AI驱动的智能发票生成与自动发送”“自动税务计算与财务报表生成”；MVP是“核心发票生成 + 状态跟踪 + 基础报表”，支付集成却排到V1。正文没有定义MVP状态的权威来源、金额校验或作废/更正关系，也未区分草稿和可正式发送的凭证。
- 最小补齐：限定首版为一种币种、人工确认后的账单草稿；列出草稿、已发送、部分付款、已付、作废状态及允许转换。金额由确定性规则校验，付款先用人工凭据，明确不把AI生成结果直接作为税务结论；补上首个付费用户与现有表格流程的对照。
- 建议验收：至少8类合成回放覆盖重复发送、重复付款事件、部分付款、超额付款、舍入、作废、更正和无付款凭据；余额与状态可重建，未经确认不得发送，未接支付时不得宣称自动确认到账。

## 新发现3：Wayfinder Pro 隐私等级未约束路由和故障回退

- 文件：[ideas/issue-1447--for-Developers-LLM-App-Builders-Wayfinder-Pro--From-Manual-LLM-Selection-to-Intelligent-Multi-Model-Routing-Platform.md](../../ideas/issue-1447--for-Developers-LLM-App-Builders-Wayfinder-Pro--From-Manual-LLM-Selection-to-Intelligent-Multi-Model-Routing-Platform.md)，L17、L25–37。
- 证据：“隐私敏感数据需要本地处理”，方案包含“自动识别查询类型、复杂度、隐私需求”及云端/本地API集成；但全文未定义用户强制本地策略、分类不确定时的默认行为、故障回退与日志内容。加权路由无法单凭成本/速度权重保证隐私要求。
- 最小补齐：新增路由决策表，把租户/用户的允许目的地作为硬约束；本地限定请求遇故障应失败或排队，变更目的地须另行确认；定义日志脱敏、保留期及删除边界。先支持一个本地模型与一个云端模型，以固定模型策略作基线。
- 建议验收：至少12条合成请求覆盖本地限定、允许云端、分类不确定、混合敏感内容、本地离线、云端超时及重试；网络调用记录证明本地限定请求及其原文日志不出本地，失败不静默改投云端，并记录成本、时延及任务成功率。

## 持续问题与验证边界

- 前五份待审报告的11项缺口未获解除证据；同源正文无变化。解除仍需各报告规定的边界文档与回放验收，不重复展开。7月历史问题未全量复核。
- 自主编码条目的场景/商业化泛化已在7月报告第10项；SupplyChain OS范围过宽已在6月30日周评估记录，均不计新增。两组共享Issue编号只记索引风险，未核实Issue源内容，不判定为重复产品。
- 本报告仅提建议，以上样本数和阈值均是建议验收，未执行用户实验、付款回放或网络隔离测试；不构成法律/税务合规判定。下轮从ideas/issue-1448开始轮换。
- 仅新增本报告；验证真实路径与短引文、历史/待审报告去重、暂存白名单及git diff --check。未修改idea/proposal/tracker。
