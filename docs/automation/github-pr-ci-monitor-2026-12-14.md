# GitHub PR/CI 监控 2026-12-14

来源：https://github.com/ava-agent/awesome-ai-ideas.git
基线 main：9c4e305800a45d5f7ef0a8fc6b4519dcb9f23fa3（独立临时克隆，远端 SHA 已核对）。

开放 PR 34，开放 Issue 755（仓库 open_issues_count 789 包含 PR）。上次发布前 PR 32；新增为本任务自身 #1616 和周报 #1617。自身监控 PR 排除业务增量。since 查询只返回 #1616、#1617，无 Issue 更新；无确认解除项。

- P2 新增：[审阅周报 #1617](https://github.com/ava-agent/awesome-ai-ideas/pull/1617)。head 58e9cba469a76a35372aff2aa9530341bd6608fc，reviews=0、check-runs=0、statuses=0，合并状态 CLEAN；combined status pending。需要人工内容审阅，空检查不等于 CI 通过。

未变：本周首次抽查最旧 Issue [#1](https://github.com/ava-agent/awesome-ai-ideas/issues/1)、[#4](https://github.com/ava-agent/awesome-ai-ideas/issues/4)、[#8](https://github.com/ava-agent/awesome-ai-ideas/issues/8)，均仍开放，updated_at 仍为 2026-03-21。其余旧 PR 不重复查询详细检查，不能据此宣称其 CI 状态。

验证：列表摘要和增量查询、目标 head 的 checks/status API、发布归属去重、git diff --check。仅文档变更，无产品测试。codex 与 codex-automation 标签当前均不存在。
