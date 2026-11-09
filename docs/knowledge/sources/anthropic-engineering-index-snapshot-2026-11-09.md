# Anthropic Engineering 完整文章索引快照 (2026-11-09)

> 提取方式：curl 直取 HTML → 反转义内嵌 JSON → 匹配 `"slug":{"current":...}` + `_updatedAt` 对（v2 格式）
> 对比基线：`anthropic-engineering-index-snapshot-2026-11-02.md`
> ⚠️ v2 格式：含 `_updatedAt` 字段，可检测已发布文章的重写

## 本周 diff（vs 2026-11-02 快照）

| 检测项 | 结果 |
|--------|------|
| 新文章 slug | ✅ **components-of-agent-memory**（publishedOn 2026-11-06，upd 2026-11-06T21:15:32Z）——《The components of agent memory》，已深读：`anthropic-agent-memory-components-2026-11-09.md` |
| `_updatedAt` 变化 | ⚠️ **claude-code-best-practices → 2026-10-29T17:35:57Z**（上周快照未记录该文时间戳，本次补录；核对正文 CLAUDE.md 指南无实质变化，判定为路径迁移/轻触更新，无需重读） |
| managed-agents | 无进一步重写（仍为 2026-10-30T15:51:07Z）|
| Antique 专文 | ❌ 仍未发布（**连续第四周盯防**） |
| Featured 替换 | 无变化（Scion / long-running-apps / AI-resistant evals） |

## Engineering 文章索引（publishedOn 降序，含 _updatedAt）

### 2026
- 2026-11-06 components-of-agent-memory ✅✅ **新文章已深读**（upd 2026-11-06T21:15:32Z）— The components of agent memory
- 2026-10-13 redesigning-source-control ✅（upd 2026-10-20T03:28:40Z）
- 2026-05-25 how-we-contain-claude ✅（upd 2026-10-18T21:26:24Z）
- 2026-04-23 april-23-postmortem ✅（upd 2026-10-18T21:26:26Z）
- 2026-04-08 managed-agents ✅✅ 重写版已深读（upd 2026-10-30T15:51:07Z）
- 2026-03-25 claude-code-auto-mode ✅（upd 2026-10-18T21:26:28Z）
- 2026-03-24 harness-design-long-running-apps ✅（upd 2026-10-18T19:57:16Z）
- 2026-03-06 eval-awareness-browsecomp ➖（upd 2026-10-18T21:26:35Z）
- 2026-02-05 building-c-compiler ✅（upd 2026-10-18T21:26:18Z）
- 2026-02-05 infrastructure-noise ➖ 中相关候选补读（upd 2026-10-18T21:26:37Z）
- 2026-01-21 AI-resistant-technical-evaluations ⚠️ Featured 未深读候选（upd 2026-10-18T19:58:11Z）
- 2026-01-09 demystifying-evals-for-ai-agents ➖（upd 2026-10-18T21:26:21Z）

### 2025
- 2025-11-26 effective-harnesses-for-long-running-agents ✅（upd 2026-10-18T21:26:39Z）
- 2025-11-24 advanced-tool-use ➖（upd 2026-10-18T21:26:47Z）
- 2025-11-04 code-execution-with-mcp ➖ 中相关候选补读（upd 2026-10-18T21:26:15Z）
- 2025-10-20 claude-code-sandboxing ✅（upd 2026-10-18T21:26:55Z）
- 2025-10-16 equipping-agents-for-the-real-world-with-agent-skills ➖（upd 2026-10-18T21:26:58Z）
- 2025-09-29 effective-context-engineering-for-ai-agents ✅（upd 2026-10-18T21:28:08Z）
- 2025-09-17 a-postmortem-of-three-recent-issues ✅（upd 2026-10-18T21:27:52Z）
- 2025-09-11 writing-tools-for-agents ➖（upd 2025-10-13T18:18:21Z）
- 2025-06-26 desktop-extensions ➖（upd 2025-10-13T18:13:32Z）
- 2025-06-18 confidential-inference-trusted-vms ➖（upd 2026-10-09T06:10:21Z）
- 2025-06-13 multi-agent-research-system ➖（upd 2026-10-09T06:14:11Z）
- 2025-04-18 claude-code-best-practices ✅（upd **2026-10-29T17:35:57Z**，本周补录；正文无实质变化）

### 更早文章（2024-2025 初）
- 与 10-26 快照一致，无变化（building-effective-agents / think tool 等）

## 深读闭环统计

- harness 强相关文章：均已深读，含本次新文 components-of-agent-memory
- 候选补读池：AI-resistant-technical-evaluations（Featured 未读）、infrastructure-noise、code-execution-with-mcp

## 下周盯防

1. Antique 专文（连续第五周）
2. components-of-agent-memory 的 `_updatedAt`（新文发布后 72h 内微调常见，如 managed-agents 先例）
3. 其余文章 `_updatedAt` 变化
