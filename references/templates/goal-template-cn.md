# Goal 模板（中文）

本模板对应 SKILL.md 中授权工作流的 Step 5。把方括号占位符替换成 Step 1-4 产出的内容。所有标题不要删，agent 每次唤醒都会重新读取这个 goal 块，标题是它定位章节的锚点。

## 模板

```text
/goal
Objective: [一句陈述句，包含一个变更动词；不要 vibe 词]

Context to read first:
- [AGENTS.md 或 仓库操作手册路径]
- [PLAN.md 路径，如有]
- [与目标相关的源文件路径]
- [与目标相关的测试文件路径]
- [日志/错误报告/历史 run artifact 路径]
- [外部文档 URL，仅在必要时；优先使用仓库内引用]

Done when（验证条件，不是抱负）:
1. [Tier 1 KR：命令 + 期望退出码，例如 `pnpm test` exits 0]
2. [Tier 1 KR：度量 + 阈值 + 测量来源]
3. [Tier 1 KR：artifact 存在性 + 内容检查]
4. [可选 Tier 2 KR：judge-style 评估，必须有具名 rubric 和阈值；如需人工复核，标 JUDGE-PENDING]
5. [最终验证命令，把所有 KR 串起来，例如 `make verify` exits 0]
6. [最终交付报告格式：变更文件清单、运行命令清单、前后度量对比、必要时的截图]

Counter-metrics 与非目标:
- [反指标：不能变差的量——测试数、性能下限、Accessibility 分数、错误率、公开 API 表面]
- [反指标：另一个，如适用]
- 非目标：不改 [公开 API / Schema / UX / 依赖策略 / 安全配置]
- 非目标：不动 [范围之外的文件或目录]
- 非目标：保持 [回滚路径 / 兼容性 / 测试数量 / 性能下限]
- 回滚：所有变更必须能通过对 merge commit 执行单次 git revert 回退；不重写历史；不 force-push。

Human Gate（硬暂停）:
遇到以下任意动作—— `git push`、向任何环境部署、release、publish、删除文件、drop tables、`rm -rf`、`migrate down`、发送邮件、发送 DM、对外公告、修改 DNS、轮换 secrets、付费或购买服务：

1. 只输出一次 BLOCKED 状态行，说明：缺哪个授权、哪个动作触发了 gate、什么具体回复可以解锁（例如："OK push to origin/feature/X"）。
2. 输出 BLOCKED 之后，**不要唤醒、不要 heartbeat、不要重复报 PENDING、不要轮询状态**。
3. 仅在收到明确的、点名该动作的人类授权消息后恢复执行。
4. 若预算内未收到授权，输出最终摘要（已完成进度、剩余阻塞、推荐的下一步交接），干净终止。

Working style:
- Phase A（规划）：在任何代码编辑前先产出 PLAN.md。PLAN.md 必须列出最小变更集（文件级粒度），能合理推动 Done 条件。
- Phase B（执行）：每次只做一个聚焦改动。每改完立即重跑相关 Done 条件的验证。把 checkpoint、证据、下一步写进 progress.log。
- 不要批量改动跨越无关区域。
- 不要顺手做投机性 refactor。
- 两个 Done 条件冲突时，暂停发问。不要自己挑一个把冲突埋掉。
- 实现目标需要变更声明范围之外的内容时，暂停发问。不要静默扩大范围。

Budget:
- Token 预算：[N tokens]，用于本次完整 run。
- 时间预算：[M 小时] wall-clock。
- 任一预算消耗到 50% 时，暂停并输出中期摘要：已完成 Done 项、进行中 Done 项、阻塞 Done 项、推荐的下一步交接。仅在收到明确人类回复后恢复。
- 同一子步骤连续失败 3 次后，暂停并升级，输出三件套：尝试了什么、被什么阻塞、最佳下一步交接是什么。

Final output:
- 包含所有变更的分支（不直接 merge 到 main）。
- PLAN.md（Phase A 产物）。
- progress.log（Phase B 痕迹）。
- 每个度量类 KR 的前后数值对比。
- 如适用，在声明的视口尺寸下的截图集。
- 如适用，部署 URL 和部署日志链接。
- 剩余风险。
```

## 填写要点

- Objective 必须通过"动词测试"：一个变更动词，点名要被改的系统和期望末态。例：「重做 example.com 的营销站点，达到预设的生产质量条，并部署到 staging 成功。」「重构 auth 模块，使 `tests/auth/*.spec.ts` 全部通过，且不改公开 auth API。」「迁移 user-events 表至新 schema，行数对账完整，下游消费者兼容性不变。」
- "Done when" 条目数量应至少是 Objective 句数的 5 倍以上。如果 1 个 Objective 配 3 个 KR，多半 under-spec。
- 反指标是必填项。说不出"不能变差的是什么"，目标就没写完。
- 任何可能触发 Human Gate 动作清单中任一项的 run，都必须包含 Human Gate 子句。拿不准就放进去。
- 预算是必填项。没有预算的 run 不能放任自走。

## 拒绝模式（Anti-Patterns）

- Objective 里出现 vibe 形容词（"高档"、"牛逼"、"专业"、"现代感"、"世界级"）：要么翻译成 KR，要么删掉。
- Objective 里有多个变更动词：挑一个，其余降级到非目标或下一轮 run。
- KR 没有可验证信号："测试要通过"但不点名是哪些测试，不是 KR。
- 没有反指标：agent 会沿最便宜路径达成 Goodhart 化的可见指标。
- 涉及 Human Gate 动作但缺少 Human Gate 子句：这就是 2026-05-09 烧掉 8,456,391 tokens 的失败模式。
- 没有预算：没有停止条件的 run 就是 runaway。

## 最小可用 Goal

最小规模下模板依然适用。一个最小可用 goal 长这样：

```text
/goal
Objective: 修复 `tests/auth/login.spec.ts` 失败的测试，且不变更 public auth API。

Context to read first:
- AGENTS.md
- src/auth/*.ts
- tests/auth/login.spec.ts
- 最近一次 CI 失败日志

Done when:
1. `pnpm test tests/auth/login.spec.ts` exits 0。
2. `pnpm test` exits 0 且测试总数不少于 main。
3. `git diff main -- src/auth/index.ts` 为空（公开 auth API 未变）。
4. PR 描述包含：变更文件、根因一句话、为什么这个修复不会回归其它测试。

Counter-metrics 与非目标:
- 现有测试数量不能减少。
- 不引入新的顶层 npm 依赖。
- 不动 `src/api/`、`src/db/`。
- 回滚：可通过单次 git revert 回退。

Human Gate:
遇到 `git push`、deploy、delete、send、publish：输出一次 BLOCKED 然后停。不 heartbeat、不重复报 PENDING。仅在收到点名授权后恢复。

Working style:
- 先 plan（PLAN.md，文件级粒度）后 execute。
- 每次只做一个聚焦改动，每改完立即重跑失败那条测试。

Budget:
- Token 预算：200,000 tokens。
- 时间预算：1 小时。
- 50% 时输出中期摘要并暂停。
- 同一子步骤连续失败 3 次后升级。

Final output: 分支、PLAN.md、progress.log、根因一句话、剩余风险。
```

这是地板。再小就不需要 goal，写一个普通 prompt 就够了。

## 一句话总结

模板就是一份合同。每一节都是承重的。少一节就回到 8.4M tokens 那个坑里去了。
