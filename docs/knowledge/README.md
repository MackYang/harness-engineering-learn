# Harness Engineering 知识库

> 这是本仓库的知识中心。按需深入，不要一次全部加载。
> 核心理念：给地图不给说明书，渐进式披露。

## 目录结构

```
docs/knowledge/
├── README.md              ← 你正在读的索引文件
├── principles/            ← 核心设计原则
│   ├── golden-rules.md            ← 十五大黄金原则（OpenAI/Anthropic 来源）
│   ├── operational-principles.md  ← 项目操作原则（15 条执行纪律）
│   └── context-engineering.md     ← 上下文工程原则
├── patterns/              ← Agent 工作流和架构模式
│   ├── agent-workflows.md         ← Anthropic 的 5 种工作流模式
│   ├── eval-patterns.md           ← 评估模式（Generator ≠ Evaluator）
│   └── architecture-patterns.md   ← 分层架构与约束执行
└── sources/               ← 权威来源学习笔记（按日期归档）
    ├── anthropic-harness-engineering-knowledge-2026-05-30.md
    ├── anthropic-engineering-2026-06-08.md
    ├── anthropic-engineering-2026-06-09.md
    ├── anthropic-engineering-2026-06-16.md
    ├── anthropic-managed-agents-2026-04-08.md                ← Meta-Harness 接口设计
    ├── anthropic-long-running-apps-2026-03-24.md             ← GAN 三 Agent + Sprint Contract
    ├── addy-loop-engineering-2026-06-07.md                      ← Loop Engineering 首次正式定义
    ├── addy-agent-harness-engineering-2026-06-26.md              ← Agent Harness Engineering 综合指南
```

## 按场景导航

### 我想了解 Harness Engineering 是什么
→ 读 `principles/golden-rules.md`

### 我在设计 Agent 工作流
→ 读 `patterns/agent-workflows.md`（Prompt Chaining、Routing、Parallelization 等）

### 我在做评估/验证
→ 读 `patterns/eval-patterns.md`

### 我想深入看原始学习笔记
→ 读 `sources/` 目录下的文件

### 我想从使用者视角理解 Harness（控制系统框架）
→ 读 `sources/boeckeler-harness-engineering-2026-09-21.md`（Böckeler 用户侧综述：Feedforward/Feedback × Computational/Inferential 矩阵、三类调节对象、Harnessability、覆盖度开放问题）

### 我想了解 Agent Harness Engineering（脚手架工程）
→ 读 `sources/addy-agent-harness-engineering-2026-06-26.md`（Addy Osmani 综合指南，含 Ratchet、HaaS、Context Rot 等）

### 我想了解 Loop Engineering（循环工程）
→ 读 `sources/addy-loop-engineering-2026-06-07.md`（Addy Osmani 首次命名，五大构件）
→ 读 `principles/loop-engineering-principles.md`（六大构件原则 + 检查清单）

### 我想了解 Brownfield 老代码库的 agent 改造
→ 读 `sources/addy-brownfield-agentic-engineering-2026-11-02.md`（Zones 分级自治、characterization-test-first、迁移完整性判据）

### 我想了解 agent 配置的维护与减法
→ 读 `sources/addy-audit-your-agent-files-2026-11-02.md`（配置半衰期、/doctor 审计、删除实验）

### 我想了解 harness 组件生命周期（假设过时与拆除）
→ 读 `sources/anthropic-managed-agents-rewrite-2026-11-02.md`（assumptions go stale + context-anxiety 实证）

### 我想了解 Agent 记忆系统（跨会话知识沉淀）
→ 读 `sources/anthropic-agent-memory-components-2026-11-09.md`（memory notes + dreaming + wiki；记忆即预测、salience 判断、注入层 200 行/25KB 纪律）
→ 原则速查：`principles/context-engineering.md` 第 6 节 + `principles/golden-rules.md` 补充细节 N

### 我想了解生产系统迁移的验证设计（三层循环 + 生产即 oracle）
→ 读 `sources/anthropic-migrating-api-to-rust-2026-12-08.md`（generator-verifier gap 翻转、shadowing + checkpoint/fingerprint、inner/outer/memory 循环、Ship of Theseus）
→ 原则速查：`principles/golden-rules.md` 补充细节 O

### 我想了解为 agent 设计工具（工具层 harness 方法论）
→ 读 `sources/anthropic-writing-tools-for-agents-rewrite-2026-12-08.md`（工具=确定性与非确定性系统间的契约、affordance、评估闭环与 agent 协作改工具、五条设计原则）

### 我想了解评估科学化（构念效度 / grader 校准 / 预注册）
→ 读 `sources/anthropic-safety-evaluations-2026-12-08.md`（construct validity、grader 校准清单、preregistration、不确定性报告）
→ 模式速查：`patterns/eval-patterns.md` 第 8 节

### 我想要单周综合视角
→ 读 `sources/weekly-cross-review-2026-12-08.md`（三大稳定源本月细读 + 跨来源综合：验证第一主题 / 工具层前线 / 评估科学化）

### 我想认知风险管理
→ 读 `docs/org/cognitive-risks.md`（验证责任、理解力萎缩、认知投降）

## 核心参考来源

| 来源 | 链接 | 笔记位置 |
|------|------|----------|
| OpenAI Harness Engineering | https://openai.com/index/harness-engineering/ | `principles/golden-rules.md` |
| Anthropic Building Effective Agents | https://www.anthropic.com/engineering/building-effective-agents | `patterns/agent-workflows.md` |
| Anthropic Harness Design 系列 | https://www.anthropic.com/engineering/ | `sources/`；完整文章索引快照（v3，页面改版后新提取法，含 publishedOn+_updatedAt）：`anthropic-engineering-index-snapshot-2026-12-08.md`（每周 diff 对比基线） |
| Addy Osmani Agent Harness Engineering | https://addyosmani.com/blog/agent-harness-engineering/ | `sources/addy-agent-harness-engineering-2026-06-26.md` |
| Addy Osmani Loop Engineering | https://addyosmani.com/blog/loop-engineering/ | `sources/addy-loop-engineering-2026-06-07.md` |
| Böckeler 用户侧综述（补充参考） | https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html | `sources/boeckeler-harness-engineering-2026-09-21.md` |

## 维护规则

- 每周更新一次知识笔记（cron job 或手动）
- 新增知识必须放到正确的子目录中
- 过时知识标记 `⚠️ STALE` 或删除
- 运行 `make garden` 检查文档健康度
