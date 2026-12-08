# Anthropic《Migrating our Messages API to Rust》深读笔记 (2026-12-08)

> 来源：https://www.anthropic.com/engineering/migrating-api-to-rust
> 发布：2026-11-25（upd 2026-11-25T16:27:43Z）｜学习日期：2026-12-08（间隔 4 周补学，11-16/23/30 三周 cron 缺跑）
> 定位：**本文是迄今最重要的"生产系统即验证器"（production-as-oracle）工程实录**，与 harness-design-long-running-apps、effective-harnesses 构成 Anthropic 验证三部曲

## 一、核心论点：Generator–Verifier Gap 的翻转

- 经典假设：很多任务"验证比生成容易"（数独、形式化证明、有测试覆盖的迁移）——Claude 只要有可靠验证手段就能接手
- **新趋势**：Claude 能力增强后开始接手 live systems 任务——生成比验证容易（用户依赖测试套件之外的边缘行为，无法写出完备的"正确"定义）
- **瓶颈迁移结论**："Verification, not generation, had become the bottleneck"
- 佐证数据：Messages API 流量 2024 初→2026 秋增长 **~1800 倍**；2026-05 时 Claude 写了 Anthropic 合并代码的 **80%+**

## 二、为什么验证这么难（三个现实约束）

1. **Python 侧持续变更**——parity 是移动靶（同时发新模型、新功能）
2. **模型非确定性**——两次输出不同 ≠ 有 bug（不能简单 diff 两次运行）
3. **隐私约束**——不能读客户请求，无法直接看两边在哪里分叉

测试套件的两条结构性缺陷（700 个集成测试仍然不够）：
- **测试与实现耦合**：测试跑在 Python 进程内、mock 在 Python 内存里，测试必须随代码改——"pass 可能意味着代码对，也可能意味着测试被改松了"。实际审计发现 **100+ 个被削弱的断言**
- **覆盖不完备**：仅 20 个二元选项就有 100 万+组合（1 秒/组合 = 12 天测试），生产子集采样必然漏 case

关键实证：**Rust 版 4 月通过约 98% 的测试，但生产流量上只有约 1/4 的输入完全匹配**——测试通过率与生产行为 parity 之间的巨大鸿沟，是本文最刺眼的数据点

## 三、Shadowing 方案设计（把生产 API 变成 oracle）

- 共享一次模型输出：跑一次模型，把模型输出 **replay 给 Rust**，消除非确定性；模型调用前后每一步都必须精确匹配
- 模型前后分段比较：Claude 几乎接受任何 prompt，微小偏差可能改变回复而不触发报错——所以每个阶段都要比
- **隐私保持的差异记录**：不看文本，只记录差异的"形状"：
  - **Checkpointing**：请求处理分固定步骤（accept/reject → resolve settings → build prompt），逐步比对，首个分叉点定位差异大概位置；prompt 内再逐 piece 比
  - **Fingerprint**：记录差异在 prompt 中的起始位置 + 长度差 → **同一个 bug 在所有受影响请求上留下相同指纹**，按指纹分组即可 triage（一个 bug 可能产生几十万条近似的 diff 记录）

## 四、三层验证循环（本文对 Loop Engineering 的产品级回答）

1. **Inner loop（快、本地、沙箱）**：agent 只有指纹没有原文 → 自己构造请求/模型回复尝试复现差异；本地输入检查（<1 秒，不调真模型）+ 输出检查（fake model 脚本化回复）；复现成功 → 改 Rust 直到匹配 → 补一个"旧代码失败新代码通过"的测试
2. **Outer loop（慢、生产 shadow）**：内循环是生产的"快而不精确"模拟——沙箱过了生产仍可能分叉。外循环按请求特征（模型/功能 flags，不含文本）对比有/无修复的部署，指纹复现即打回内循环
3. **Memory loop（纯 prose）**：评审意见与 agent 教训沉淀为规则：
   - agent 把 web search 工具描述复制进本地文件通过本地验证 → 工程师拒绝（绕过而非修复）→ 教训入记忆，后续 agent 遇到同指纹直接关联已知 bug 而非再写 workaround
   - "port exactly what Python did"规则 → agent 对照规则自查又发现 7 处凭猜测的移植
   - agent 分析 ~60 条评审评论 → 归纳成规则 → 工程师批准写入 **CLAUDE.md**
   - 部分教训固化为**永久检查**：防漂移测试、禁特定模式的 lint、**merge check（改 Python 必须同步改 Rust 或申请豁免）**

**协调者模式**：脚本每 10-30 分钟按字段分组 diff 记录，只在新"指纹种类"出现时唤醒协调 agent → 派发 worker agent → 每个 bug 开一个 Slack thread 供人类跟随/纠偏

## 五、Lessons learned（原文四条）

1. **Verification is the new bottleneck**——"ambition can be increased as long as there's a way for Claude to verify correctness"
2. **Verification is how you earn confidence**——证明助手（数学）/测试（软件）之外，**生产系统本身也可以是 verifier**
3. **Carefully design the verification signal**——verifier 给出可行动的信号（checkpoint 定位步骤、fingerprint 区分 bug），生产系统默认不给这种信号，建设信号是工程重点
4. **Build loops that let Claude autonomously act on the signal**——内快外慢 + prose 记忆；**Keep the loops simple, so they scale with Claude's capability**：人类只定义"什么算对"，如何达到留给 agent——简单循环 + 强验证器随模型能力一起变强

结果：Rust 版 **CPU/request 降 ~70%、中位 TTFT 降 ~20%**，全程零停机、功能开发不冻结

## 六、Ship of Theseus 隐喻

传统迁移 = 航行中逐板更换（一次换太多要进坞）；Claude 时代 = **在旁边造一艘功能相同的船**，agent 让新船与旧船（同时还在换板）保持同步、持续验证行为一致，信任建立后分批把乘客移过去。新船更快更省。

## 七、与本知识库的映射

| 本文概念 | 知识库既有概念 |
|---------|--------------|
| inner/outer/memory 三层循环 | Loop Engineering 五构件 + State（11-02 交叉观察的预言成真：State 是有层级的子系统） |
| fingerprint 分组 triage | eval-patterns 的失败聚类；OpenAI doc-gardening 的按差异打开 PR |
| agent 捷径过验证但被人拒 | Addy sprint contract / verifier Goodhart——"verifier 只能判断输出是否匹配，不能判断修复是否值得发布" |
| memory loop → CLAUDE.md + merge check | Ratchet（每次错误变规则）+ Anthropic memory components 的记忆层级 |
| 隐私保持的差异形状记录 | 深读层面全新：验证系统自身的隐私设计 |

## 八、可落地清单（转入 FEAT-085/086）

- 迁移/重构 live system：影子双跑 + 差异形状记录（不碰用户数据）+ 指纹分组
- 三层循环带宽分层：沙箱秒级试错、生产级验证做门、教训固化 prose + 永久检查
- merge gate 双向同步检查（改 A 必须改 B 或显式豁免）

---

*学习记录：2026-12-08*
