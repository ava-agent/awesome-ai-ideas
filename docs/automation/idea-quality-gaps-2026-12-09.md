# Idea 质量巡检 - 2026-12-09

## 基线与范围

来源：https://github.com/ava-agent/awesome-ai-ideas.git；远端 main 与初始克隆 HEAD 均为 9c4e305800a45d5f7ef0a8fc6b4519dcb9f23fa3，取证日期 2026-12-09。原目录只读保留。
相对 2026-12-02 同源基线，ideas/、prs/、p/、idea-tracker.json 增删改均为 0。本轮按抽样游标继续读取以下 5 份全文，检查用户、痛点、替代方案、MVP、证据、技术与隐私边界、商业化及重复风险：

- `ideas/issue-1439--for-Elderly-Care-Providers-Family-Caregivers-CogniTwin-AI--From-Manual-Cognitive-Assessments-to-AI-Powered-Language-Based-Digital-Twins-for-Continuous-Elderly-Cognitive-Health-Monitoring.md`
- `ideas/issue-1440--for-Developers-AI-Users-AgentPulse-Mac--From-Mac-Power-Waste-to-Intelligent-Agent-Aware-Power-Management.md`
- `ideas/issue-1441--for-Agent-Developers-Engineers-AgentHarness-Pro--From-agent-performance-friction-to-intelligent-agent-harness-optimization-ecosystem.md`
- `ideas/issue-1441--for-AI-Developers-Agent-Builders-MemoryWeave-AI--From-Agent-Memory-Chaos-to-Intelligent-Semantic-Memory-Continuity-Ecosystem.md`
- `ideas/issue-1441--for-Compliance-Officers-Security-Teams-Data-Analysts-ComplySecure-AI---From-manual-compliance-and-security-burden-to-AI-powered-automated-governance-ecosystem.md`

优先检查 tracker：priority=1 共7项，file直接解析0/7；6项 basename 无匹配，rental-detective/README.md 有2个同名候选，不能推定映射。旧问题持续，解除条件为每项明确唯一真实路径。
核对 main 的 2026-07-01 质量报告和开放 PR #1603、#1605、#1608；没有本轮同分支 PR，也未发现以下两项具体发现已被记录。新发现来自轮换覆盖，不能称为正文新近恶化。

## 新发现 1：AgentPulse 的活动判定和睡眠恢复没有可测试契约

文件：[AgentPulse](../../ideas/issue-1440--for-Developers-AI-Users-AgentPulse-Mac--From-Mac-Power-Waste-to-Intelligent-Agent-Aware-Power-Management.md)；第27–38行列出“监控进程活动、API调用、模型推理”“仅在AI agent活跃时保持唤醒”；第44–48行 MVP 仅列进程监控、唤醒规则和统计。第11行已有 Caffeine/Amphetamine 替代方式，目标开发者和订阅路径已列明。

缺口：全文没有定义等待网络、等待用户、后台子进程、进程退出时的活动状态与超时；没有异常退出后的唤醒断言释放和手动接管规则。因而无法验收是否既避免打断任务，又减少无效唤醒。第13行 HN 链接仍为 item?id=...，不能作为已验证需求证据。这里仅评价文件，不推定 macOS API 的实际能力或节能收益。

最小补齐动作：新增一页状态转换表，先限定一种 agent、一种可观察活动信号及一种供电场景；写明活跃、等待、空闲、退出的信号、超时、断言持有与释放、人工覆盖规则，补充真实来源或标记来源待核验。与手动保持唤醒做同任务回放对照。

验收条件：至少12个合成回放覆盖正常任务、长网络等待、等待用户、子进程、崩溃和手动覆盖；逐案提供期望/实际状态、断言释放与任务是否中断的记录，所有禁止睡眠案例无误释放、所有退出案例在预设时限内释放；记录两种方式的唤醒时长，差异不足则调整或放弃节能假设。这里是建议验收，未执行。

## 新发现 2：MemoryWeave 的遗忘与共享缺少删除传播和隔离边界

文件：[MemoryWeave](../../ideas/issue-1441--for-AI-Developers-Agent-Builders-MemoryWeave-AI--From-Agent-Memory-Chaos-to-Intelligent-Semantic-Memory-Continuity-Ecosystem.md)；第28行“Memory consolidation and intelligent pruning”，第35行“Automatic memory consolidation and forgetting”，第31行“Multi-agent shared memory synchronization”，第63行 Team 包含“shared memory”。第44–55行路线图将基础图引擎、SDK与后续共享分阶段，但全文未给出数据生命周期契约。

缺口：自动合并/裁剪后如何保留来源、撤销错误记忆、删除原始记录及衍生摘要/图边/缓存、阻止共享后重新出现均未定义；租户与agent可读范围、用户授权和备份保留也未明确。无法据此验收“遗忘”，或把共享功能安全地交付给 Team 用户。主题还与既有记忆项目相近，命名/技术相似本身不作为新增重复问题。

最小补齐动作：先限单租户、单agent、一个SDK；新增记录来源、版本、权限、保留期及删除传播表，区分相关度裁剪与用户要求删除，写明备份清除时限和恢复后的删除重放；共享需后续独立授权。用普通向量检索作为相同输入的基线，明确首个付费调试场景。

验收条件：至少10组合成案例覆盖矛盾合并、过期事实、用户删除、共享撤权、备份恢复及跨租户读取；每例展示源记录到摘要/图边/索引/缓存的可追踪关系，删除后所有服务检索面不可返回目标信息，恢复后仍执行删除，越权读取全部拒绝；报告召回质量、耗时和单次成本的基线对照。这里是建议验收，未执行。

## 持续问题与验证

本轮5份中2份已有专门记录：AgentHarness 的分工与验证、ComplySecure 的MVP与责任边界仍按7月报告处理；解除需收窄场景并提交可复核回放证据。其余历史问题不全量重跑：#1603三项、#1605一项、#1608两项共6项未解除，相关正文与上轮同SHA；解除条件仍为对应报告的边界补齐与验收证据。CogniTwin 本轮仅完成文档抽查，临床与论文主张未外部核验，不给出医疗有效性结论。

验证：真实路径与短引文核对、历史报告/待审PR去重、tracker路径解析、Git增量检查、git diff --check。仅交付本报告，不修改idea/proposal/tracker；没有运行产品实验或声称已达验收。
