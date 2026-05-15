# CLAUDE.md

## Project Goal / 项目目标

Build a human-in-the-loop math step normalization and exercise recommendation system.

构建一个人在环中的数学错步骤规范化与精准推题系统。

学生用自然语言描述错误步骤，系统将其归一化到标准教学环节，再基于步骤、错因、章节、难度做混合检索与重排推荐练习题。新内容只能通过老师审核后进入正式记忆库。

---

## Core Rules / 核心规则

- 用户提交的步骤别名不能直接写入 approved taxonomy（必须经过 review）
- LLM 的输出不能直接进入 approved memory（必须经老师审核）
- 在线主流程保持简单：submit → normalize → retrieve → recommend
- 完整解答步骤拆解是异步增强，不能阻塞在线服务
- V1 只覆盖一元一次方程，未经明确指示不扩展范围

---

## Task Workflow / 任务工作流

这套流程的本质不是"多写6个文档"，而是强迫每次都问清楚：
- 我要做什么
- 为什么这样做
- 改了哪里
- 怎么证明它对
- 还有什么风险
- 我真正学到了什么

每个非trivial任务必须按4个阶段推进，不能跳步骤：

1. **SPEC** — 只探索，不写代码
2. **PLAN** — 只计划，不写代码
3. **IMPLEMENT + VERIFY** — 小步实现，每步跑测试
4. **REVIEW** — 切换到reviewer模式，输出 CHANGELOG / RISK / LEARN

每个 L2 任务必须在以下目录产出六件套：
```
docs/tasks/YYYY-MM-DD-task-name/
  SPEC.md       目标、约束、非目标、验收标准
  PLAN.md       文件改动清单、数据流、接口变化、风险
  VERIFY.md     测试、lint、type-check、安全检查、结果
  CHANGELOG.md  这次到底改了什么，为什么这么改
  RISK.md       未解决问题、上线注意点、回滚办法
  LEARN.md      这次新学到什么、还不会什么、下次该补什么
```

### 阶段验收标准（由你判断，AI 不能自己宣布完成）

- **SPEC**：我真的知道要做什么了吗？非目标写清楚了吗？验收标准能测吗？
- **PLAN**：改动范围会不会太大？有没有更小更稳的方案？trade-off 已拍板吗？
- **VERIFY**：真的验证过了吗？只测了 happy path 吗？失败有留痕吗？
- **REVIEW**：有哪些 blocker？如果明天上线最可能出什么事？我能讲清楚这次改动吗？
  > 建议 REVIEW 阶段开一个新对话做独立审查，避免 AI 顺着自己前面的结论自我合理化。

### AI 红线行为（出现以下情况立即打断）

- 没有 SPEC/PLAN 就开始大面积改代码
- 一次改太多文件，无法解释每个文件为什么改
- 删除或跳过测试来让结果变绿
- 新增依赖但不说明原因
- 改数据库结构但没有 migration/rollback 方案
- LLM 生成内容直接写入 approved memory
- 没有 VERIFY 证据就说"完成"

---

## Engineering Standards / 工程规范

- 所有 LLM 输入输出必须使用 Pydantic schema 约束
- 测试必须在实现之前或同步编写，不能事后补
- 不能靠删除或跳过失败测试来让 CI 通过
- 每个 API 响应必须包含可追踪 ID（case_id、request_id）
- 每个推荐结果必须包含 score_breakdown 和 why_recommended
- 每次审核操作必须写入 review_event 记录

---

## V1 Non-goals / V1 明确不做

- 不做 OCR（手写识别）
- 不做自动首错诊断
- 不做多 Agent 编排
- 不做模型微调
- 不做复杂前端（Streamlit 够用）
- 不做 AI 自动审核打分（置信度 Agent 留到 V1.5）

---

## Commands / 常用命令

```bash
make up              # 启动本地环境
make test            # 跑测试
make smoke           # 冒烟测试
make eval-normalize  # 跑规范化评测
make eval-recommend  # 跑推荐评测
```

---

## Documentation & Evidence / 文档与留痕规范

开发过程中必须持续维护以下文档，这是工程留痕和面试资产的核心：

### ADR（架构决策记录）
路径：`docs/adr/ADR-XXX-title.md`
触发条件：每次发生架构级别的取舍时写，一个决策一个文件。
内容：背景、决策、理由、后果。

### Case Study（面试资产）
路径：`docs/case-study/`，包含以下四个文件：

- **interview-assets.md** — 面试加分点台账
  触发条件：出现值得在面试中讲的决策、取舍、问题解决时追加。
  格式：背景 → 决策 → 理由 → 面试怎么说。

- **failure-cases.md** — 系统失败案例记录
  触发条件：发现系统判断错误、推荐质量差、用户反馈不符合预期时记录。
  格式：输入 → 预期 → 实际 → 根因 → 修复。

- **metrics.md** — 指标变化记录
  触发条件：每次 eval 跑完、推荐质量有明显变化时记录。
  格式：时间点 → 指标名称 → 变化值 → 变化原因。

- **tradeoffs.md** — 【PENDING，项目结束前不写】
  来源：从 docs/adr/ 提炼，准备面试前统一整理。

### Devlog（每日开发日志）
路径：`docs/devlog/YYYY-MM.md`
触发条件：每天开发结束时写，5行以内。
格式：Focus / Decision / Learned / Next。
