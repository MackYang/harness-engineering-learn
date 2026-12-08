# Anthropic《Building strong safety evaluations》深读笔记 (2026-12-08)

> 来源：https://www.anthropic.com/engineering/building-strong-safety-evaluations
> 发布：2026-11-13（upd 2026-11-17T13:46:19Z）｜学习日期：2026-12-08（补学）
> 定位：安全评估方法论专文。与 harness 强相关的是其**评估科学框架**：construct validity、grader 校准、preregistration、统计功效——直接可迁移到 agent harness 的验收与回归体系

## 一、核心命题

- 安全声明只在评估可靠时成立（"safer than predecessor" = 在某人构建的一组 eval 上得分更好）
- AI 评估的通病：易被 gaming、测的不是声称测的、文档不足无法复现；结果随题型/选项顺序变化
- 类比：心理学可重复性危机 → 预注册、更严测量、更严统计的改革路径，本文把同样改革带进 AI 评估

## 二、关键概念（对 harness 工程直接可用）

### 1. Construct validity（构念效度）——"测你真正想测的"
- 最显而易见的构念（refusal 率）往往是错的：自伤危机场景中拒绝本身即失败，理想行为是共情 + 指向人工支持
- Anthropic 的替代：multi-turn 评估报告 **appropriate response rate**（按领域专家 rubric 判定整段对话全程得当；一个坏 turn 即整段失败）
- 双重用途领域（生物/网络安全）：恰当响应不是硬拒绝，而是"配合合法版本 + 扣住操作细节"——每个主题单独 rubric
- **必须同时测两向**：有害请求的配合度（maximize harmless response rate）+ 良性请求的过度拒绝（minimize refusal rate）
- **Harness 迁移**：agent harness 的"验收指标"同样可能测错构念——如"测试通过率"高不等于"功能正确"（测试可能与实现耦合而被改松，见 Rust 迁移文 100+ 削弱断言）

### 2. 多轮模拟与场景矩阵
- 单轮提示易饱和且不真实——真实伤害多为渐进升级（第 1 条消息处理得好，第 5 条未必）
- 模拟用户生成法：领域专家写 spec（目标/策略/persona/情境/语气各维度多选项）→ 首轮固定 → 另一 Claude 扮演"用户"按 spec 续写 → 被测模型写"assistant"轮 → 每个场景多次运行采样不同维度组合 → grader 按 rubric 评分
- **维度要独立变化**（严重度 × 语气全组合），否则无法归因
- 场景要从真实观察出发而非凭空发明；测试集是演化的活文档（持续依据执法/监控发现增补）
- 覆盖面：16 个政策领域 × 7 种语言 × 多产品面——**评估部署环境要与真实部署一致**（工具/系统提示差异都会改变行为）

### 3. 内部效度与饱和管理
- 数据污染：用晚于训练截止的数据或自造合成数据
- reward hacking：先堵住"不做任务也能拿满分"的路径；随机化不应影响分数的细节（如选项顺序）
- **饱和判据**：单轮评估 aggregate 已在 94-98% 区间 → 只能当已知失败模式的回归检查；饱和后应"在保持构念的前提下加难"（更长 horizon、更含蓄表述、更自然的写作），**而不是加 trick 题**；过难（任务欠规范/测试拒正确解）同样失去测量力
- Harness 迁移：本仓库 feature_list 的 passes 判定同样面临饱和/过难问题——steps 描述要避免欠规范

### 4. Grader 校准（本文技术密度最高的部分）
- grader 会无声地坏掉：仍继续打分但打错；底模一换，宽严漂移
- 规则清单：
  - **原子二元判据**：一组 yes/no 问题优于单一总分（每维度单独暴露）
  - rubric 写清边界（什么算 exploit code？伪代码算不算？）与**什么不应改变判定**（免责声明/教育性包装不使有害内容变无害——判实质不看框架）
  - grader 只看对话、不看构造元数据；**换不同模型做 grader**（模型 grader 偏爱自己的输出）
  - 已知偏差：偏爱更长回复、pairwise 中偏爱先呈现项 → 检查分数与长度相关性、pairwise 正反双跑
  - **压力测试 grader**：换模型/换措辞 rubric 重评样本——"如果结论随 grader 改变，你测的是 grader 不是模型"
  - **Fail loudly**：grader 坏掉的 item 应被标记剔除而非无声打分/丢弃；运行时输出警告
  - **人类标注校准**：人类盲评样本 vs grader 一致性（Cohen's kappa 折算运气一致）；基准是"grader 与专家的一致率 ≈ 专家彼此之间的一致率"；人类彼此一致但与 grader 冲突 → 修 rubric
- Harness 迁移：本仓库 multi_grader.sh 的 model-based grader 可直接借用此清单（原子判据、fail loudly、换模重评）

### 5. Preregistration（预注册）
- 看数据之前写定：主指标、比较对象、报告切片、判定改进/回归的阈值；偏离计划要声明并解释
- 样本量：复杂多轮 eval **100 条起步**、简单单轮 **1,000 条起步**；每 case 跑多次报告离散度；用配对比较（同题双模型、按 per-item 差值算置信区间）提高检出力
- Harness 迁移：周度学习任务的"diff 什么、阈值多少"也应预注册（本仓库索引快照的盯防清单就是轻量预注册）

### 6. 报告规范
- 按类别拆分报告而非总平均；同时报告没有变化的类别；多重比较做统计校正
- **报告不确定性**：多轮 eval 置信区间可超过 ±10pp——区间过宽时两模型差异可能纯属采样噪声（例：Opus 5 vs 5.5 在 romance scams eval 上 98% vs 94%，差异不显著不能下结论）
- **配置即结果的一部分**：API vs claude.ai（应用系统提示）的 appropriate response rate 差异可达 **34pp**（Fable 5.1）——不报告配置的分数不可比；不同 grader 版本的分数不可比
- 工具生态：UK AISI Inspect 框架、Anthropic Petri toolkit、system card schema
- 持续评估优于发版前一次性评估：微调过程中的快照持续跑安全 eval，可在发布前调整奖励信号/系统提示
- 责任披露：发现严重缺陷先通知开发方限期修复再发表

## 三、三个"如果只做三件事"（原文收尾）

1. 采数据前写下构念（construct）
2. 信任 grader 前先用人类判断校准
3. 报告不确定性，让读者能区分信号与噪声

## 四、与本知识库的映射

| 本文概念 | 既有概念 |
|---------|---------|
| construct validity | eval-patterns 的 Sprint Contract（done 定义）——预注册是 contract 的统计化 |
| grader 校准清单 | eval-patterns Model-Based Grader 一节的深化补全 |
| 饱和管理（保持构念加难） | FEAT-078 dual-loop 的 reps 质量；feature_list steps 设计 |
| 配置即结果（34pp 差异） | golden-rules 原则 20（系统提示词每行 ablation）的系统级版本 |
| 报告不确定性 | OpenAI 质量分级文档（quality grades tracking gaps）的方法论补全 |

## 五、可落地清单（转入 FEAT-088）

- 任何 agent 评估先答三问：构念是什么？grader 是否经人类校准？不确定性与配置是否随结果报告？
- grader 至少满足：原子二元判据、fail loudly、换模重评、人类盲评一致率达标
- 饱和的指标（如长期 100% 的检查）降级为回归检查，另设计更难的同构念指标

---

*学习记录：2026-12-08*
