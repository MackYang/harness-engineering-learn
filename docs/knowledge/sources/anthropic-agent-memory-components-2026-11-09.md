# Anthropic 新文章深读：The components of agent memory (2026-11-06)

> 来源：https://www.anthropic.com/research/components-of-agent-memory
> 发布：2026-11-06（`_updatedAt: 2026-11-06T21:15:32Z`），作者 Lance Martin
> 学习日期：2026-11-09
> 定位：Anthropic 首篇系统性阐述 **agent 记忆系统**（memory notes + dreaming）的工程文章，是 harness 设计系列（long-running-apps → managed-agents）之后的第三块拼图：前两篇讲"会话内与跨会话的执行"，本篇讲"跨会话的知识沉淀"

## 一、核心概念与定义

### 1. Agent memory 的边界（排除法定义）
- **是**：Claude 从经验（用户交互、分配的任务）中获得、跨会话保留、存为可读上下文的知识
- **不是**（三种被显式排除的机制）：
  - 权重变更（训练期内部参数）
  - in-context learning（单次会话内获得的知识）
  - compaction（Claude 写摘要替换旧轮次以在新上下文窗口继续工作）
- 意义：把"记忆"与"权重学习/会话内学习/上下文压缩"四个概念切割清楚，避免混谈

### 2. Dreaming（做梦）——离线记忆整理
- **神经科学原型**：海马体即时捕获经验 → 巩固主要发生在离线期（睡眠/静息），海马体重放近期经验，逐步蒸馏整合进新皮层（知识库）
- **Agent 映射**：logs/transcripts = 原始经验；**dreaming = 利用交互间空闲算力反思日志**，修错、产出新笔记与新表示
- 学术源头：Letta/UC Berkeley 的 sleep-time compute；Google 的 SLEEP 框架；Claude 平台文档称 "dreams"
- 与 OpenAI doc-gardening agent 同构：gardening 整理的是仓库知识库，dreaming 整理的是 agent 自身记忆——**同一个小模式（离线后台整理 vs 在线即时消费）在两个层的复用**

## 二、记忆作为预测（CL-Bench 学习循环）

- **核心命题**："Memory is, occasionally, a prediction."——写下一条规则 = 预测该模式会再次相关；记录一个已验证事实 = 预测未来会话会不复查地依赖它
- CL-Bench 1.0 实验（Managed Agents，每题新会话，唯一例外是可读持久化 memory directory），**模型代际的记忆能力阶梯**：
  - Sonnet 4.6：只会散落记录未测试的猜测（多个文件各列几条猜测）
  - Opus 4.7：合并为单一参考文档，开始标记"已核实 vs 未确认"事实
  - Sonnet 5：评分器确认后才标记 confirmed，答错写纠正
  - **Opus 5：首个闭合学习循环**——每条记录含规则 + 规则如何被证实的证据 + 早前答案 + 明确的陷阱警告
  - Opus 5.5 / Sonnet 5.5：同样闭环，无记忆基线更高，记忆增益占比缩小
- **与 Ratchet 原则互证**（Addy agent-harness-engineering）："AGENTS.md 每一行应可追溯到一次具体失败" ⇔ Opus 5 的记忆条目自带"how it knew the rule was true"——成熟 agent 的记忆天然长成 Ratchet 形态

## 三、Salience 判断（Pokémon Red 实验）

- **对照组**（各约 10,000 步时）：
  - Sonnet 3.7：无差别记录一切——413 个文件、225 个文件夹，每场战斗/每件物品/每个 NPC 单独成文件；只拿到 **1 枚徽章**
  - Fable 5：2 个文件夹 9 个文件 + 顶层 global.md，拿到 **4 枚徽章**
- **失败机理**：Pokémon 游戏状态持续变化 → 详细记录持续过时 → agent 花越来越多步骤梳理记忆而非玩游戏（Sonnet 3.7 曾在 17 步内创建 6 文件、删 9 文件、游戏内零行动——纯记忆整理停摆）
- **Fable 5 的判据：只记环境不会告诉你的东西**
  - 屏幕每回合可读的（金钱、位置）记了是冗余
  - 策略、计划、已测试规则——不主动写下就消失
  - 结构：global.md 仪表盘（当前目标 + 道馆攻略预写计划 + agent 自定的记忆使用规则）+ locations/（路线导航）+ gameplay/（机制策略）
  - 具体样例："If 3+ balls fail in a row, VARY the timing (insert extra 'wait' presses between menu steps) - the catch landed right after doing this."
- **Opus 5.5 通关配置**：小文件夹跟踪当前目标与下一步、边玩边重写——minimal state + 持续重写
- **提炼原则：记忆应持有"不可从环境重新导出"的知识；可随时重读的状态留在环境里**（与上下文工程"上下文是 RAM"原则同源：记忆也是稀缺资源，冗余记忆是负资产）

## 四、Steering 结论：说"为什么"不说"怎么做"

- 对强模型：**只告知 memory folder 存在/用途即可**，Opus 4.7/Opus 5 即可有效使用
- **反直觉发现**：设"record only failures"规则反而让 Opus 5 和 Opus 4.7 **丢失大部分记忆增益**——强模型上，给 salience 判断自由 > 预设固定规则，固定规则可能削弱表现
- 对弱模型 steering 收益最大：Sonnet 4.6 被 prompt"答题前先读记忆文件、显式测试理论"后分数**近乎翻倍**；Sonnet 5 无需提示，10 次有 9 次自发读记忆（Sonnet 4.6 不到一半）
- 前沿模型实践：简单指导（用户要求时或明显值得记时写笔记），判断交给 Claude
- **元原则：harness 约束的粒度应随模型能力升级而放粗**——与本库 golden-rules M（组件生命周期/假设过时）呼应：约束也会从"必要脚手架"退化为"性能天花板"

## 五、Dreaming 修正错误记忆（Mt. Moon 案例）

- 错误记忆的传播链：Claude 误记 PokéCenter 在东侧 → 宣布"Mt Moon is behind me"并写"Mt Moon DONE" → 走上单向断崖回到来路 → 导航工具不显示落差 → 误判"我 overshoot far west"（反而强化原错误）→ 循环 3 次 → 放弃（"I'm going to stop rather than keep looping"）→ 被自动回复强推继续 → 退回 Pewter City 补给 → **全程未到达 Cerulean City**
- Dreaming 修复：对照 session transcript（**ground truth**）检查笔记 → 捕获错误并重写 → 修正后直穿 Mt. Moon 到达 Cerulean City
- **要点：transcript 是记忆校验的 ground truth；错误记忆不仅会传播还会自我强化（agent 用错误记忆解释新观察）**

## 六、Dreaming 构建记忆表示

### 1. Wiki 作为记忆地图
- Wiki = Claude 撰写维护的页面集合，汇聚单一主题知识并互链，链接构成记忆遍历的地图
- Stainless 语料实验（2026 年 5 月收购的公司，35 万文件 ≈ 4.2 亿 token）：25 题评测，128 个 dreaming session（Opus 5 探索/写改链接页/合并重复/对照源校验，session 间用共享日志协调），**得分 13% → 48%**

### 2. Wiki + Search 组合最优
- search+wiki：54% → 61%（随 wiki 增长）；仅 search：53%；仅 wiki 最佳 48%
- 组合还省 ~20K token/题
- 分工：wiki 提供先验导航，search 提供逐字证据

### 3. Wiki 适用边界（Harvey LAB 法律简报基准）
- 跨文档问题：wiki 87% vs search 73%（红色/橙色线项目）
- 单文档可检索的判据：wiki 无明显增益
- **Borges 失效模式**："On Exactitude in Science" 里地图制到与帝国一样大——某 LAB 任务中 wiki 长得比源文档还大，"extremely detailed wiki that effectively abstracted nothing"。**表示不产生抽象 = 纯开销**；记忆表示的价值在压缩比，不在覆盖度

## 七、Dreaming 上浮笔记 + 注入层的克制

- Dreaming 可把笔记浮到记忆层级顶端，harness 在每个会话开始时**预加载**（context injection）——agent 无需搜索甚至无需知道有东西可搜
- **三条注入纪律**：
  1. 注入记忆消耗 token；错误笔记会被带进**每一个**会话（错误注入 = 全局污染）
  2. 加载 ≠ 执行：Claude Code 文档警告**更长的指令文件降低遵循度**
  3. 顶层必须保持小——dreaming 的工作之一就是把细节下放、留下链接
- **Claude Code auto memory 的具体机制**：每会话只加载 MEMORY.md 的**前 200 行或 25KB**作为索引头，展示"我知道什么、去哪找"
- 与既有原则闭环：200 行/25KB 上限 ⇔ HumanLayer "AGENTS.md < 60 行" ⇔ OpenAI "AGENTS.md 是目录不是百科"——三方独立收敛于"注入层最小化 + 索引化"

## 八、Dreaming 聚焦目标 + 记忆构建指令的自我进化

- Claude Duet 类助手的记忆应围绕"被帮助的人"组织；dreaming 可按特定目标调优记忆生长方向
- 合同条款任务（LAB）的失败与修复：
  - v1：指令未说明什么重要 → 多 agent 并发写同一共享合同条款表 → **互相覆盖** → wiki 缺关键事实，简报只得 41/57 = **72%**
  - 修复循环：Claude 反思失败 → 提议修改构建指令 → 重建 wiki → 每份合同独立页面、单 agent 撰写、**逐字引用而非摘要进共享表** → **100%**
- **两个独立洞见**：
  1. **并发写共享结构 = 信息销毁**（多 agent 写同一张表互相覆盖；解法是单写者 + 分页 + 逐字引用）——与 worktree 隔离、agent 文件冲突同构，这是记忆层的"并发写冲突"
  2. **元循环**：agent 通过反思失败自我改进"如何构建记忆"的指令——memory-building instructions 本身成为可迭代产物（与 OpenAI"每次失败都由 Codex 自己写修复"同构）

## 九、跨会话补洞

- 会话内笔记只见单会话上下文；dreaming 跨多会话搜索共性模式与共性错误
- 实例：一次二次 dreaming pass 重定向 9 条悬空链接到已有页面、新增 3 页（含 index）

## 十、开放问题（原文列举）

1. **何时创建记忆**：in-session 即时写入（salience 在源头，立即可用，但分散主任务注意力）vs dreaming 后台化（不干扰主任务，但产出不立即可用）——尚无定论
2. **如何保持记忆可靠地新鲜**：dreaming 花算力；持续检查所有记忆不现实——应聚焦易变信息，或按访问频率调优 dreaming 节奏
3. **transcript search 作为记忆基础**：表示（wiki）+ 搜索有时有效，但表示需要算力维护以免累积错误/幻觉
- 原文收束："Memory systems will evolve as Claude gets more capable"——与 harness 组件生命周期原则一致

## 十一、与本知识库的整合映射

| 本文概念 | 本库已有原则 | 关系 |
|----------|--------------|------|
| 只记环境不可重导出的知识 | 上下文是 RAM（context-engineering.md） | 同一稀缺性原则在记忆层的投影 |
| 记忆条目自带证据链 | Ratchet（Addy） | 双源互证，CL-Bench 提供模型代际实证 |
| 注入层最小化（200 行/25KB） | AGENTS.md < 60 行 / 目录非百科 | 三方收敛 |
| dreaming 离线整理 | doc-gardening（OpenAI） | 同模式两层复用 |
| 错误记忆全局污染 | hook 拦截破坏性操作 | 注入层需要与 hook 同级的"守门"意识 |
| 并发写共享结构 | worktree 隔离 | 记忆层的并发写冲突 |
| Borges 失效模式 | 给地图不给说明书 | 地图本身也会过度绘制 |

## 十二、Ratchet 落地

- 索引快照已捕获本文（`components-of-agent-memory`，publishedOn 2026-11-06）
- 新原则进入 `principles/context-engineering.md`（记忆工程节）
- 新 FEAT 条目进入 `evals/feature_list.json`（FEAT-081~084）

---

*学习记录：2026-11-09（每周 Harness Engineering 学习任务）*
