# Anthropic Engineering 完整文章索引快照 (2026-12-08)

> 提取方式：curl 直取 HTML → 反转义内嵌 JSON（v3 页面格式：`\"slug\":{\"_type\":\"slug\",\"current\":...}`，按 `_id` 记录块切分提取 publishedOn/_updatedAt 对）→ 按 `_id` 记录块防错位
> ⚠️ **页面结构再次变更**：文章链接从 `/engineering/<slug>` 迁移到 `/research/<slug>`；readability 对该页几乎抓空（仅 mission/log in 文案），v2 的正则也失效——v3 提取法见 scripts 笔记
> 对比基线：`anthropic-engineering-index-snapshot-2026-11-09.md`
> ⚠️ 本次为**间隔 4 周的补学快照**（11-16/23/30 三期 cron 未运行）

## 本周（本月）diff（vs 2026-11-09 快照）

| 检测项 | 结果 |
|--------|------|
| 新文章 1 | ✅ **migrating-api-to-rust**（publishedOn 2026-11-25，upd 2026-11-25T16:27:43Z）《Migrating our Messages API to Rust》——已深读：`anthropic-migrating-api-to-rust-2026-12-08.md` |
| 新文章 2 | ✅ **building-strong-safety-evaluations**（publishedOn 2026-11-13，upd 2026-11-17T13:46:19Z）《Building strong safety evaluations》——已深读：`anthropic-safety-evaluations-2026-12-08.md` |
| 旧文重写 | ⚠️ **writing-tools-for-agents**（2025-09-11 → upd **2026-11-29T20:26:12Z**）标题升级为 "Writing effective tools for agents **— with agents**"，实质重写，已深读：`anthropic-writing-tools-for-agents-rewrite-2026-12-08.md` |
| 轻触更新 | how-we-contain-claude（upd 2026-11-13）、claude-code-auto-mode（upd 2026-11-13）、eval-awareness-browsecomp（upd 2026-11-13）——均为 2026-11-13T17-22Z 批量时间戳，疑似批量构建/格式化轻触，未逐一重读正文（风险注记：批量时间戳降低 _updatedAt 信噪比） |
| 索引消失 | ⚠️ claude-code-best-practices（2025-04-18）、multi-agent-research-system（2025-06-13）从 engineering 页面 DOM 移除（数据仍内嵌于页面 JSON 的关联区）。判定：页面改版引发的展示层变化，非下架。历史快照仍保留两文记录 |
| Antique 专文 | ❌ 仍未发布（**连续第八周盯防**） |
| Featured | 页面改版后不再呈现三篇 Featured 结构（Scion / long-running-apps / AI-resistant evals 均在列表中） |

## Engineering 文章索引（publishedOn 降序，含 _updatedAt）

### 2026
- 2026-11-25 migrating-api-to-rust ✅✅ **新文章已深读**（upd 2026-11-25T16:27:43Z）— Migrating our Messages API to Rust
- 2026-11-13 building-strong-safety-evaluations ✅✅ **新文章已深读**（upd 2026-11-17T13:46:19Z）— Building strong safety evaluations
- 2026-11-06 components-of-agent-memory ✅（upd 2026-11-06T21:15:32Z）— The components of agent memory（11-09 已深读）
- 2026-10-13 redesigning-source-control ✅（upd 2026-10-20T03:28:40Z）— Scion
- 2026-05-25 how-we-contain-claude ✅（upd 2026-11-13T17:02:43Z，轻触）
- 2026-04-23 april-23-postmortem ✅（upd 2026-10-18T21:26:26Z）
- 2026-04-08 managed-agents ✅✅ 重写版已深读（upd 2026-10-30T15:51:07Z）
- 2026-03-25 claude-code-auto-mode ✅（upd 2026-11-13T22:37:05Z，轻触）
- 2026-03-24 harness-design-long-running-apps ✅（upd 2026-10-18T19:57:16Z）
- 2026-03-06 eval-awareness-browsecomp ➖（upd 2026-11-13T17:02:43Z，轻触）
- 2026-02-05 building-c-compiler ✅（upd 2026-10-18T21:26:18Z）
- 2026-02-05 infrastructure-noise ➖ 候选补读（upd 2026-10-18T21:26:37Z）
- 2026-01-21 AI-resistant-technical-evaluations ⚠️ Featured 未深读候选（upd 2026-10-18T19:58:11Z）
- 2026-01-09 demystifying-evals-for-ai-agents ➖（upd 2026-10-18T21:26:21Z）

### 2025
- 2025-11-26 effective-harnesses-for-long-running-agents ✅（upd 2026-10-18T21:26:39Z）
- 2025-11-24 advanced-tool-use ➖（upd 2026-10-18T21:26:47Z）
- 2025-11-04 code-execution-with-mcp ➖ 候选补读（upd 2026-10-18T21:26:15Z）
- 2025-10-20 claude-code-sandboxing ✅（upd 2026-10-18T21:26:55Z）
- 2025-10-16 equipping-agents-for-the-real-world-with-agent-skills ➖（upd 2026-10-18T21:26:58Z）
- 2025-09-29 effective-context-engineering-for-ai-agents ✅（upd 2026-10-18T21:28:08Z）
- 2025-09-17 a-postmortem-of-three-recent-issues ✅（upd 2026-10-18T21:27:52Z）
- 2025-09-11 writing-tools-for-agents ✅✅ **重写已深读**（upd **2026-11-29T20:26:12Z**）— 标题加 "— with agents"
- 2025-06-26 desktop-extensions ➖（upd 2026-11-29T20:26:12Z ⚠️ 与 writing-tools 同秒，疑为批量发布动作；未深读）
- 2025-06-18 confidential-inference-trusted-vms ➖（upd 2026-10-09T06:10:21Z）

### 从 DOM 消失（数据仍内嵌，判定为展示层变化）
- 2025-04-18 claude-code-best-practices ✅（upd 2026-10-29T17:35:57Z，11-09 快照补录）
- 2025-06-13 multi-agent-research-system ➖（upd 2026-10-18T21:26:xx，11-02 前快照记录）

## 深读闭环统计

- 本月新增深读 3 篇：migrating-api-to-rust / building-strong-safety-evaluations / writing-tools-for-agents（重写）
- harness 强相关文章：全部深读闭环 ✅
- 候选补读池：AI-resistant-technical-evaluations（连续五周上榜）、infrastructure-noise、code-execution-with-mcp

## 下周盯防

1. Antique 专文（连续第九周）
2. **writing-tools-for-agents 的 _updatedAt**（重写后 72h-2 周内微调常见）
3. **desktop-extensions 的 2026-11-29T20:26:12Z**（与 writing-tools 同秒——若为内容更新而非批量构建，需补读；单凭时间戳无法区分，暂列观察项）
4. **cron 缺跑风险**：本期因 11-16/23/30 三周缺跑累计 4 周增量，补学成本显著高于周更节奏——建议在 cron 侧检查任务调度健康度

---

*学习记录：2026-12-08*
