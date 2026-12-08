# 2026-12-08 周度学习综合笔记（OpenAI + Loop Engineering + Agent Harness Engineering 审视）

> 学习日期：2026-12-08（间隔 4 周补学：11-16/23/30 三期 cron 未运行）
> 本次恰好落在笔记排定的 **12 月细读窗口**（11-09 笔记："下月细读窗口为 12 月第一周"，实际执行顺延至本月第一周）

---

## 一、OpenAI Harness Engineering（https://openai.com/index/harness-engineering/）

**结论：正文无变化（连续十七周稳定）。按降频策略执行本月细读，发现 2 个此前遗漏细节。**

### 细读确认
九大章节、全部数据点（1,500 PR / 3→7 人 / 3.5 PR/人/天 / 百万行 / 1/10 时间 / 6 小时单任务 / Aardvark）、九大要点清单 + 补充细节 A-L：均与 11-02 笔记一致 ✅

### 本次新发现（2 项，跨 4 周细读的收益证明"稳定≠无矿"）

1. **工作模式细节 "working depth-first" 的原始表述**：早期进展慢"not because Codex was incapable, but because the environment was underspecified"——工程师的第一反应该是"step into the task and ask: **what capability is missing, and how do we make it both legible and enforceable for the agent?**"
   - 已有笔记记录了 depth-first 与"缺什么补什么"，但遗漏了这个**两问式反思框架**：缺什么能力（what）+ 如何让它对 agent 既可读又可执行（legible & enforceable）——后半句是黄金原则"约束而非微观管理"的操作化判据
   - 检索发现 operational-principles.md 已有映射但未含此两问表述 → 已补入 golden-rules.md 细节 O

2. **Onboarding 类比中遗漏的半句**："in the same way you would onboard a new teammate on product principles, engineering norms, and team culture **(emoji preferences included)**"——给 agent 注入的上下文连"表情偏好"这类文化细节都在内。价值：agent 上下文 = 团队文化的完整快照，不是技术规范的子集。轻量但有趣，佐证"给 agent 当队友"的心智模型 → 已补入 golden-rules.md 细节 O

### 维护纪律
2027-01 细读窗口照旧。候选深读项不变（Aardvark 产品页 / execution plans cookbook，连续两月未动——若 1 月仍无产出，考虑降级为"仅在正文变化时处理"）。

---

## 二、Addy Osmani Loop Engineering（https://addyosmani.com/blog/loop-engineering/）

**结论：正文无变化（连续十八周稳定）。本月细读，复核无遗漏。**

- 五大构件表 + State、/goal 双工具（含 pause/resume/clear）、三个越循环越尖锐的问题、核心命题：与 11-02 笔记一致 ✅
- Related reading 入口未列新文（无新增雷达信号）
- **本月增量视角**：Anthropic 11 月两篇新文（Rust 迁移 + tools-for-agents 重写）恰好是本文两对构件的重型实现：
  - Rust 迁移的 inner/outer/memory 三层循环 = **Automations（定时分组扫描）+ Sub-agents（协调者/worker 分工）+ State（memory loop 规则沉淀）** 的生产级合体，并给出 Loop Engineering 未展开的第四维：**验证信号的工程设计**（loop 的质量上限由 verifier 的信噪比决定）
  - tools-for-agents 重写 = **Skills 思想在工具层的应用**（工具描述即 skill 文件：写一次、每次进 prompt、可被评估迭代）

---

## 三、Addy Osmani Agent Harness Engineering（https://addyosmani.com/blog/agent-harness-engineering/）

**结论：正文无变化。文末 Related reading 三篇与 11-02 一致（Brownfield / Skill Decay / Audit your Agent files），无新文章入口。**

- 核心框架复核：Agent = Model + Harness、Ratchet、Context Rot 四技术、Ralph Loop / planner-generator-evaluator / sprint contract、Hooks 执法层、AGENTS.md 60 行、harness 不缩小只移动、模型-harness 训练耦合、HaaS、三个开放问题：均一致 ✅
- 本月细读增量（2 项跨 4 周新发现）：
  1. **AGENTS.md 段的工具侧对偶表述**："**Ten focused tools outperform fifty overlapping ones** because the model can hold the menu in its head"——此前只记录了"AGENTS.md keep it short"，遗漏了工具菜单的同构纪律（后经 tools-for-agents 重写文印证为 Anthropic 官方原则）→ 已补入 golden-rules.md 细节 O
  2. **MCP 信任面的精确表述**："tool descriptions populate the prompt, so any MCP server you install is **trusted text the model will read**. A sloppy or malicious MCP can prompt-inject your agent **before you've typed anything**"——工具描述是预置注入面（零交互即生效）。此前笔记只记了"sloppy MCP 有风险"，未记"before you've typed anything"的时序特征 → 已补入 golden-rules.md 细节 O
- 三个开放问题（多 agent 并行 / agent 自析 trace / 动态组装 harness = 编译器化）仍为行业前沿，Rust 迁移文的 fingerprint 分组可视为"agent 自析 trace"方向的落地实例

---

## 四、跨来源综合观察（本月主线）

1. **验证成为第一主题**：本月 Anthropic 两篇深读文 + 三大稳定来源的交叉点都指向同一命题——生成不再是瓶颈，验证才是（Rust 迁移文原话）。Loop Engineering 的 State、OpenAI 的 observability 接入、Addy 的 maker/checker 分离，本质都是给验证供料
2. **工具层成为新的 harness 前线**：tools-for-agents 重写把"工具设计"提升为一级工程学科（契约视角、affordance、描述工程、评估闭环）——本知识库此前对工具的关注集中在选择与数量，本月补齐了**设计方法论**
3. **评估科学化**：safety evals 文把心理学改革方法论（预注册/校准/不确定性）带入 agent 评估——与 eval-patterns 现有内容合并后，评估体系从"模式"升级为"方法论"
4. **来源同源性注记（持续有效）**：Addy = Anthropic MTS；Addy "Ten focused tools" 与 Anthropic 工具原则逐字同源。交叉印证强度排序：OpenAI↔Anthropic 独立印证 > Addy↔Anthropic 同源复述
5. **运维教训**：cron 三周缺跑导致本次补学成本激增（索引 4 周增量 + 3 篇深读）。"每周核对"策略的前提是**核对真的每周发生**——缺跑时 v3 提取法等运维知识会断层。已在 cron 侧关注调度健康度

---

*学习记录：2026-12-08*
