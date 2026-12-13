# A practical guide to shipping with Claude Code（用 Claude Code 推进 PR 交付实战指南）——结构化分析与完整中文翻译

> 本文严格参照本仓库 [README.md](../../../README.md) 中的分析框架与硬性约束编写。第一部分按 7 模块框架拆解核心流程、规则体系与批判性审视；第二部分提供忠于原文（含 3 张核心对照表与全部配置示例）的完整中文翻译。

---

## 第一部分：结构化精读分析（按 README.md 框架）

### 1. 基础元数据与一句话结论

- **原文标题**：A practical guide to shipping with Claude Code（URL 路径：`the-work-after-you-open-a-pr`）
- **作者 / 平台**：Addy Osmani / claude.dev Blog
- **发布日期**：2026-11-24
- **原文链接**：https://claude.dev/blog/the-work-after-you-open-a-pr/
- **文档类型**：工程实践与产品落地指南（非同行评审实证论文；无正式实验/Benchmark 数据，对未提供的定量效果均显式标注）
- **领域标签**：`Claude Code`、`Claude Ship`、`PR 自动化`、`Code Review`、`AI 研发工作流`
- **TL;DR（一句话结论）**：通过 `/code-review`、`/ship`、`/steward` 与 Claude Ship，把提 PR 后的修 CI、解冲突、改评审意见交给智能体，并渐进沉淀为团队规则。

---

### 2. 问题定义与研究缺口（Why Now & Gap）

- **研发痛点**：打开 Pull Request（PR）后往往伴随大量零碎后续工作——CI 失败、评审返回多条意见、合入 `main` 产生冲突。单看都很小，但每一项都会打断开发者的专注心流（flow state），造成频繁上下文切换（导语）。
- **落地阻力（面向非管理员开发者）**：很多团队想引入自动化 PR 智能体，但一线开发者或 Tech Lead 通常没有 GitHub 仓库或组织管理员权限，难以一步到位开启云端全自动服务（导语）。
- **本文核心解法**：提出“**个人本地试用 → 仓库规则沉淀 → 团队观察模式（observe mode）灰度 → 强约束上线（enforcement）**”的四阶段无痛落地路径，在不丧失人工架构主导权与安全护栏的前提下自动化 PR 后续流程。

---

### 3. 方法与关键创新（How）

- **三阶段 Post-PR 分工与 Claude Ship 三大智能体**（THE POST-PR PROCESS）：
  1. **发现问题**：`Code Review`（已 GA）与本地 `/code-review`；
  2. **处理问题**：`PR Steward`（beta）与本地 `/ship`、`/steward`；
  3. **合并决策**：`Claude Approvals`（beta）配合 GitHub 分支保护与 `.claude/approvals.yml` 策略文件。
- **四类仓库规则文件的职责切分**（IN YOUR REPO，Table 2）：
  - `CLAUDE.md`：代码规范（Claude Code、本地 `/code-review`、云端 Code Review、PR Steward 均读取）；
  - `REVIEW.md`：PR 评审专用规则（仅云端 Code Review 和 PR Steward 读取，**本地 `/code-review` 不读**）；
  - `.claude/skills/verify/SKILL.md`：端到端启动与验证流程；
  - `.claude/skills/steward/SKILL.md`：PR 维护惯例（如锁文件重生成、已知 flaky test 重跑策略、API 设计留给作者等）。
- **个人模式 vs 团队云端模式结构化对比**：

| 维度 | 个人本地命令（`/code-review` / `/ship` / `/steward`） | 团队云端服务（Claude Ship） | 原文出处 |
| :--- | :--- | :--- | :--- |
| **运行位置与身份** | 开发者本机、以**本人身份**运行，消耗个人配额 | Anthropic 云端运行，以 `claude[bot]` 身份运行 | Letting Claude watch the PR / /steward |
| **前置权限** | 无需仓库/组织管理员权限（需 `gh auth login`） | 需 GitHub 仓库 Admin 配分支保护 + Claude Org Owner 开启服务 | 导语 / Standardizing the post-PR process |
| **规则读取位置** | 本地工作目录（`/code-review` 读 `CLAUDE.md` 但不读 `REVIEW.md`） | 默认分支（受保护后才生效部分 `REVIEW.md` 与 `approvals.yml` 规则） | Repeat comments / Repeat PR maintenance |
| **持续监听条件** | 需保持电脑唤醒、会话开启、独立 checkout/worktree、最多 7 天；Windows 不支持 watch | 云端持续运行；支持 Manual 模式（`@claude steward` 触发） | Letting Claude watch the PR / Standardizing |

---

### 4. 主图 / 核心表格证据链拆解（Evidence Chain）

> 注：原文不含实验图表（Figures），其核心逻辑载体为 **3 张结构化对照表** 与 **4 段可执行配置/规则样例**，按顺序拆解如下：

| 载体 | 子问题 | 覆盖维度 / 规则设置 | 核心内容与关键边界 | 逻辑衔接 |
| :--- | :--- | :--- | :--- | :--- |
| **Table 1（工具选型表）** | 提 PR 后不同需求该用哪个入口？ | 4 类场景 × 运行命令 × 执行环境 | 推前查错用 `/code-review`；建 PR+评审+盯守用 `/ship`；盯守已有 PR 用 `/steward`；团队自动化用 `Claude Ship` | 建立全文总览，先从个人本地零门槛切入 |
| **安全与升级约束（正文）** | 如何防止无人值守 watch 失控或死循环？ | 命令白名单 + 敏感文件排除 + 重试上限 | 禁止直接合并与强推；不自动提交 `.github/`、`CODEOWNERS`、`CLAUDE.md`、`REVIEW.md`、`.claude/` 及疑似密钥文件；公开库不自动 commit；**单个问题最多 push 3 次即升级给作者** | 划清“智能体自动修小问题”与“人工拍板大决策”的边界 |
| **Table 2（规则沉淀表）** | 反复出现的评审意见/踩坑应写进哪个文件？ | 4 类重复模式 × 目标文件 × 读取方 | 区分 `CLAUDE.md`、`REVIEW.md`、`verify/SKILL.md`、`steward/SKILL.md`；团队门槛：**同类模式至少在 2 个 PR 重复出现**才升格为规则，且需人工审批合入 | 完成从“个人试用”到“仓库级团队资产”的跃迁 |
| **Policy YAML + Table 3（观察模式校准矩阵）** | 如何安全上线 `Claude Approvals` 而不误放行？ | `mode: observe` 试跑 1–2 周，对比策略结论 vs 人类评审 2×2 矩阵 | 重点盯防“**策略想批准，但人类要求修改**”的假阴性行，优先补路径强人审规则或修正 `REVIEW.md`；确认无误后再移除 `mode: observe` 并设为 GitHub 必需检查 | 形成可审计、可回退的团队级治理闭环 |

---

### 5. 核心发现与机制总结（What）

- **关键定量与硬性参数汇总**（全部出自原文正文）：
  - **PR 盯守周期**：`/ship` 最长持续盯守 **7 天**（PR 合并或关闭时退出）。
  - **失败升级阈值**：单个问题最多推送 **3 次**修复，仍未通过则停止并汇报已尝试方案，升级给代码作者。
  - **规则升格门槛**：团队经验标准为同类评审模式至少在 **2 个 PR** 上重复出现才考虑写入规则。
  - **观察模式周期**：建议先运行 **1–2 周** `observe` 模式再对比历史已合并 PR；移除 `mode: observe` 后约 **5 分钟**在打开的 PR 上评论 `@claude approvals rerun` 清理旧结果。
  - **性能/效率定量收益**：`[原文未提供]`——本文为工程实践指南，未给出节省工时、缺陷检出率或成本对比的定量实验数据。
- **核心落地机制链**：

```mermaid
flowchart LR
    A["阶段1: 个人本地试用<br/>/code-review → /ship → /steward"] --> B["阶段2: 仓库规则沉淀<br/>(重复≥2个PR后写入)<br/>CLAUDE.md / REVIEW.md / Skills"]
    B --> C["阶段3: 团队 Observe 灰度<br/>单仓试点 + 分支保护 +<br/>approvals.yml (mode: observe)"]
    C --> D["观察 1-2 周<br/>按 2×2 矩阵校准假阴性"]
    D -->|"修复高风险路径规则"| E["阶段4: 正式 Enforcement<br/>移除 observe + 设为 Required Check<br/>高危路径强制非作者人工审批"]
```

---

### 6. 批判性审视（Critical Review）

#### ① 作者自述的局限性与风险提示
- **安全与信任边界**：本地 watch 会在合入基线分支后在开发者本机以本人凭证运行测试脚本，因此**任何能向基线分支合入代码的人都等价于能在你本机执行命令**——只能用于完全信任所有合入者的仓库（Only run the watch on repos you trust）。
- **Prompt 注入与文本误导风险**：PR Steward 会读取评审评论并执行动作，Claude Approvals 的 `override` 会受 PR 内文本影响，原文明确指出“像任何文本解析型智能体一样，它可能被评论内容欺骗”（Standardizing / Configure your first approval policy）。
- **绕过与误合风险**：watch 期间的 commit/push **不触发本地 git hooks**；开启 GitHub `auto-merge` 且策略允许单作者满足 seats 时，可能出现无人复核即自动合并；Claude Approvals 在 GitHub 上计作**真实 approval**，必须与分支保护规则联合审视。
- **计费陷阱**：`ultra` 云端评审可能单独计费；一旦 `approvals.yml` 引用了 `claude/code_review` 或自定义分类器（`.claude/classifiers/<name>/def.yml`），**即便在 `observe` 模式或关闭了 Code Review 设置，每次 push/rerun 仍可能产生计费**。
- **平台与模式限制**：Windows 上 `/ship` 不会启动 watch；非 `auto mode` 下每次交互都会停住等确认；`bypass-permissions` 模式下不启动 watch；存在针对 Bash 的 `PreToolUse` / `PermissionRequest` hook 时 watch 无法启动。

#### ② 独立审视的潜在短板与待核查点
- **缺乏实证指标支撑**：`[原文未提供]`——全文未公布 Claude Code 团队内部采用 `/ship` 和 `observe` 模式后的量化数据（如 PR 合并周期缩短比例、人工返工次数下降幅度、假阳性/假阴性率及月均 Token/账单开销），团队说服管理者批预算时仍需自行试点采集数据。
- **配置心智负担与规则碎片化风险**：同一仓库可能同时存在 `CLAUDE.md`、`REVIEW.md`、`verify/SKILL.md`、`steward/SKILL.md`、`approvals.yml`、`classifiers/*/def.yml` 以及 GitHub Branch Protection，且部分文件在本地与云端读取行为不一致（如本地 `/code-review` 不读 `REVIEW.md`），若缺乏定期清理机制，容易违背前一篇 *Unhobbling agent harnesses* 强调的“精简规则、避免过时约束”原则。
- **本地 watch 工程实用性受限**：依赖本机不休眠、独立 worktree、且消耗个人配额，在多 PR 并行或频繁合盖移动办公场景下体验不如云端 PR Steward，更适合作为团队开启云端服务前的短期验证手段。

#### ③ 结论分层（严格区分事实与建议）
- **【原文明确的产品机制与硬约束】**：`/ship` 的提交流程、敏感/规则文件排除清单、7 天 watch 上限、单问题 3 次 push 上限、`REVIEW.md` 仅云端读取、`approvals.yml` 中 `advisory`/`override`/`observe` 的触发与计费机制。
- **【作者经验建议与团队习惯】**：“至少 2 个 PR 重复才建规则”、observe 模式观察 1–2 周、“谁调用智能体谁对改动负全责（视同亲手编写）”。

---

### 7. 启发与延伸行动（So What）

- **可立即落地的实践启发**：
  1. **渐进式治理范式**：哪怕不使用 Claude Ship，任何团队引入 AI Code Review / AI 自动修 PR 时，都应照搬本文的 **`observe` 影子模式 + 2×2 人工对齐矩阵 + 高危路径（auth/billing/CI）强制非作者人工审批** 的安全上线方法。
  2. **规则准入与退场机制**：采用“重复 ≥ 2 次才升格规则 + 规则变更必须经人工审批 + 定期删除过时规则”的纪律，避免仓库规则膨胀。
  3. **把验证脚本固化为 Skill**：将项目启动、健康检查、测试账号登录与端到端核验写进 `SKILL.md`，要求智能体汇报实际执行步骤与观察结果而非口头宣称成功。
- **值得延伸阅读的关联内容**：
  - 文中提及的 Claude Code 团队代码评审流程与底层验证流程博文；
  - 结合同日归档的 [Unhobbling_agent_harnesses_翻译与分析.md](./Unhobbling_agent_harnesses_翻译与分析.md)，交叉审视如何精简 `CLAUDE.md` / `REVIEW.md` 规则，避免过度束缚模型。

---

## 第二部分：完整中文翻译

> 翻译原则：忠实还原原文语义、结构、表格、命令与配置代码，专业术语保留英文原词或首次出现时附注英文。

# 用 Claude Code 推进 PR 交付实战指南（A practical guide to shipping with Claude Code）

*打开 Pull Request 后，用 `/ship` 把后续工作交给 Claude Code。以下是如何微调偏好设置以保持心流的方法。*

**作者**：Addy Osmani ｜ **发布日期**：2026 年 11 月 24 日 ｜ **来源**：[claude.dev Blog](https://claude.dev/blog/the-work-after-you-open-a-pr/)

当你打开一个 Pull Request（PR）后，通常还有一堆后续工作要做：

- CI 失败
- 评审返回六条意见
- 合入 `main` 分支产生冲突

这些都是些琐碎的小任务，但每一件都会把你从专注的工作中拉出来。

在 Claude Code 团队中，这类后续工作通常由智能体完成。例如，它可以接手评审人发现的问题，等代码作者回来时，PR 已经完成了一轮更新。

按我的经验，这是一种更高效也更愉悦的编码方式。它最大限度地减少了上下文切换，让我保持在心流状态（flow state）。

我们此前已经在这里讨论过 Claude Code 团队的代码评审流程，也在这里介绍过背后的验证机制。本文聚焦于如何使用我们随 Claude Ship 发布新增的功能，为你自己的代码仓库搭建这套流程。

本文面向团队使用 GitHub、但**没有管理员权限**的开发者或技术负责人（tech lead）。你现在就可以自己运行几条命令起步，并把积累的经验写入仓库文件供团队评审。只有当你的团队希望智能体自动在全队 PR 上执行这些操作时，才需要管理员介入。

你依然是整个流程的架构师——由你定义要构建什么、如何构建，以及合并的标准是什么。

---

## PR 之后的流程（THE POST-PR PROCESS）

打开 PR 后，你需要做三件事：**发现问题、解决问题，以及最终决定该变更是否可以合并**。

Claude Ship 由三个处理这类工作的智能体组成：**Code Review**、**PR Steward（beta）** 和 **Claude Approvals（beta）**。其中 Code Review 已正式可用（GA），其余两个处于 beta 阶段。`/ship` 是你在 Claude Code 中自己运行的命令，用来在你自己的 PR 上试用 Claude Ship。它已内置于最新版 Claude Code 中，即使管理员尚未开启任何云端智能体也能使用。今天你就可以部分自动化前两个步骤；最后一步的决策则由你的分支保护规则（以及团队若采用的策略文件）决定。以下是 Claude Ship 三个智能体与对应入口的分工：

| 你希望 Claude 做什么 | 运行命令 | 运行位置 |
| :--- | :--- | :--- |
| 在别人看之前先找出 Bug | `/code-review` | 你的本地会话 |
| 创建 PR、评审它，并持续处理后续反馈 | `/ship` | 你的本地会话 |
| 照看你已经打开的 PR | `/steward` | 你的本地会话 |
| 在全团队的 PR 上自动执行这些工作 | `Claude Ship` | 默认在 Anthropic 云端，由团队配置开启 |

---

## 在你自己的 PR 上试用（ON YOUR OWN PRS）

### 今天就从 `/code-review` 开始

如果看完这篇文章你只做一件事，那就是**在推送代码前先评审你的分支**。在这里提前拦截的 Bug，就不会变成后续的评审意见或失败的 CI 检查，也就不会在你投入下一个任务时把你打断。在 Claude Code 提示符下输入：

```bash
/code-review
```

它会检查你当前分支上的提交以及未提交的改动，寻找正确性（correctness）方面的 Bug。以下几个常用变体值得记住：

```bash
/code-review high 1234       # 以高投入度（high effort）评审 PR 1234
/code-review --fix           # 将发现的问题直接修复到工作区
/code-review --comment 1234  # 将评审意见发布到 PR 上
/code-review ultra           # 在云端运行更深度的评审
```

`effort`（投入度）范围从 `low` 到 `max`。在 `low` 档位下，你只会看到评审最有把握的问题；调高档位后会看到更多发现，包括一些把握没那么高的线索。Claude 会记住你上次使用的档位，因此当风险级别变化时请重新指定。

几点注意事项：

- 使用 `ultra` 档位时需格外留意：它在云端运行、需要登录 `claude.ai`，且可能独立于你的套餐单独计费。试用前请先阅读 `ultrareview` 文档。
- 后台评审期间通过 `--fix` 做出的修改可能无法被 `/rewind` 捕获。如果想方便回退，请先做一次 commit。
- 本地 `/code-review` 会读取你的 `CLAUDE.md` 文件，但**不会读取 `REVIEW.md`**。这一点在后面很重要。

第一步你应该多跑几次 `/code-review`，了解它能抓出哪些问题、又会在哪些地方出错。这些观察后面会派上用场。

---

### 下一个 PR 试试 `/ship`

准备好之后，输入：

```bash
/ship
```

如果你的分支还没有对应的 PR，`/ship` 会执行以下步骤：

- **提交待处理改动**：行为等同于 `git add -A`（会遵守 `.gitignore`）。必要时会自动创建分支，并利用当前会话上下文撰写提交信息。提交前会先通知你，按 `Esc` 可中止。
- **以你的身份推送分支并创建 PR**。
- **使用 `/code-review` 执行代码评审**（除非该提交已由 Code Review 评审过）。如果评审报告了问题，它会自动修复它判定为有效的问题。
- **持续盯守（watch）该 PR 最长 7 天**：处理失败的检查项、代码冲突和评审意见，并在 PR 合并或关闭时自动退出。

第一步中 `/ship` 以类似 `git add -A` 的方式提交待处理改动，有时会让人措手不及，因此运行 `/ship` 前务必先执行 `git status`。

该命令**不会**自动提交名称疑似密钥的文件，也不会提交设定规则的文件——如 `CLAUDE.md`、`REVIEW.md`，以及 `.claude/` 或 `.github/` 目录下的任何文件。这些改动需要你事先手动提交。

此外，如果你在**公开仓库（public repository）**中工作，该命令不会替你提交任何改动。你需要提前手动提交待处理改动；如果 PR 已经存在，你的未提交改动也不会被包含进去。

可选参数：指定投入度、PR 编号或额外机器人：

```bash
/ship high            # 以 high effort 运行
/ship 41              # 处理 PR #41
/ship +my-lint-bot    # 同时读取 my-lint-bot 的评论
/ship stop            # 停止盯守
```

默认情况下，该命令会读取你本人、拥有写权限的协作者以及 Claude GitHub App 的评论。你可以用 `+name` 的形式指定额外的机器人；如果该机器人发表了评论，它会被视为需要对照代码核验的断言（assertion）。

#### 让 Claude 盯守 PR（Letting Claude watch the PR）

Claude 会以**你的身份**在**你的机器上**盯守 PR，并消耗你的配额。合上笔记本电脑会使其停止，因此请保持会话打开和机器唤醒。你还需要先登录 GitHub CLI（先运行 `gh auth login`），并且它只会盯守由你本人打开的 PR。

在非 `auto mode`（自动模式）下，盯守过程会在每个交互提示处停下等待你回复；在 `bypass-permissions` 模式下则不会启动盯守。请注意，在 Windows 上，`/ship` 会打开 PR 并进行评审，但不会启动盯守。

请确保盯守拥有独立的检出目录（checkout）——你需要让该分支保持检出状态。如果你打算马上切去做下一个任务，请务必为其中一个任务使用独立的 `git worktree`。

如果盯守未能启动，Claude 会说明原因，但仍会完成 PR 评审。例如，如果你仓库的 `.claude/settings.json` 中对 Bash 配置了 `PreToolUse` 或 `PermissionRequest` hook，就无法启动盯守。

此外，盯守会在你离开时消耗模型轮次，计入你的套餐用量或 API 账单。第一次使用时，建议待在电脑旁确认用量符合预期。

#### 只在你信任的仓库运行盯守（Only run the watch on repos you trust）

盯守会在必要时将基线分支（base branch）合入你的分支，然后运行测试等命令。换句话说，**任何能向基线分支合入代码的人，在盯守期间都具备在你机器上执行命令的能力**。请只在你信任所有能向基线分支合入代码的成员的仓库上运行本地盯守。

Claude 被指示绝不合并 PR，Claude Code 也在无人值守轮次中限制了它能运行的 `gh` 和 `git` 命令，防止直接合并或强制推送（force-push）。盯守自己的提交也会排除设定规则的文件：`.github/`、`CODEOWNERS`、`CLAUDE.md`、`.claude/`、git hooks 等。

但这并不能防范所有攻击向量。例如，测试脚本仍以你的凭证运行；如果你在某个轮次期间输入了消息，该轮次的限制可能会被解除；此外，如果开启了 `auto-merge`，盯守提交的某次修复最终可能成为触发 GitHub 自动合并的临门一脚。

更进一步说，Claude 在盯守期间执行的 commit 和 push **不受你仓库中本地 git hooks 的影响**，因此请确保所有必须执行的检查都已配置到 CI 和分支保护规则中。

首次使用前，请在产品中运行 `/ship terms` 查看完整的盯守条款。

---

### 针对已有 PR 使用 `/steward`

很多 PR 不需要再做一次评审，只需要有人一路跟进直到合并。如果你有这样的 PR，检出对应分支并运行：

```bash
/steward 41
```

它只会运行 `/ship` 中的盯守部分——照看你打开的 PR，处理失败的检查、解决冲突、回应评论，而不会先做评审。

如果不指定 PR 编号，它会盯守当前分支对应的 PR。它同样支持 `+name` 机器人参数，前述所有注意事项也同样适用。

不过，如果某个 PR 已经被打上了 `Steward` 标签，本地盯守不会启动；如果无法启动盯守，`/steward` 不会执行任何操作。

想停止盯守，可以使用 `/steward stop` 或 `/ship stop`。由于一个会话同一时间只能运行一个盯守，启动新盯守会终止前一个。

不要把 `/steward` 与 **PR Steward** 混淆：后者是管理员开启后以 `claude[bot]` 身份运行的团队云端服务，而 `/steward` 命令是以你的身份在你本地会话中运行的。

存在标红检查（red checks）的 PR 是很好的起点，陷入冲突循环的 PR 也很适合；相反，正在进行设计争论（design debate）的 PR 不适合交给它，因为那是需要由你来拍板的讨论。

---

### Claude 会把重大决策升级给你（Claude escalates bigger calls to you）

在盯守过程中，Claude 被要求处理小改动，并把重大事项升级给你，例如：

- 要求重新设计某部分内容（如新 API 或扩大范围）的意见
- 它无法解决的安全问题

对于同一个问题，它最多推送 **3 次**修复，然后汇报已尝试过的方案。

这与我们在验证博客文章中的判断大致一致：如果反复运行同一项检查、经过三轮仍然失败，那么当前思路大概率是错的。

此时，它会将问题升级回代码作者。

---

## 在你的代码仓库中沉淀规则（IN YOUR REPO）

经手几个 PR 之后，你会开始发现一些重复出现的模式，例如：

- 同一个评审人反复提出的同类意见
- Claude 每次都得自己摸索的环境启动说明
- 某个不稳定的检查项（flaky check）

你可以把这些经验写进仓库里供团队共享，具体放在哪个文件取决于需要由哪个工具读取：

| 反复出现的问题 | 写入文件 | 读取方 |
| :--- | :--- | :--- |
| 代码应当遵循的规范 | `CLAUDE.md` | Claude Code、本地 `/code-review`、Code Review 和 PR Steward |
| PR 应当如何评审的规则 | `REVIEW.md` | Code Review 和 PR Steward（**本地 `/code-review` 不读**） |
| 如何启动并验证应用 | `.claude/skills/verify/SKILL.md` | Claude Code 执行变更验证时 |
| 本仓库的 PR 应当如何照看 | `.claude/skills/steward/SKILL.md` | `/ship`、`/steward` 和 PR Steward |

### 重复的评审意见 → 沉淀为评审规则

假设同事两次提醒你确保新查询包含租户校验（tenant check）。如果你用本地评审，可以把它写进 `CLAUDE.md`（因为 `/ship` 使用 `/code-review` 做评审）；如果仓库开启了云端 Code Review，则可以把纯评审规则写进根目录的 `REVIEW.md`：

```markdown
# Review instructions

## What Important means here
Wrong results, leaked data or anything that blocks a rollback.
Style and naming are Nit at most.

## Always check
- Database queries are scoped to the caller's tenant.
- New API routes have an integration test.

## Keep it quiet
- Report at most five Nits.
- Skip generated files and lockfiles.
- Behavior claims need a file and line.
```

Code Review 不会读取**正在被评审的那个 PR 自身**里的 `REVIEW.md`；而且某些指令（例如排除路径和限制 Nit 数量）只有在**默认分支受保护**时才会生效。

并不是每条评审意见都值得升格为规则。在我们团队，有一条原则：**某个模式至少在 2 个 PR 上重复出现**，才考虑提炼为规则，然后由人工审批添加该规则的 PR。这是个很好的标准；同时你也应按需删除过时的规则。

### 重复的环境启动步骤 → 沉淀为验证技能（verify skills）

如果你发现自己总在教 Claude 如何启动应用并打开特定页面，直接把它写下来。创建 `.claude/skills/verify/SKILL.md`（可放在根目录或代码所在目录）：

```markdown
---
name: verify
description: Run the web app and exercise a change end to end. Use before committing.
---

1. Start the stack with npm run dev:stack.
2. Wait for /healthz on port 3000 to return 200.
3. Sign in with the seeded test account.
4. Exercise the changed flow in the browser and take a screenshot.
5. Report the steps you ran and what you saw. Don't report success without them.
```

记得根据你的项目定制命令。让 Claude 多跑几次，把不稳定的地方修好——人们会无视自己不信任的验证结果。

### 重复的 PR 维护动作 → 沉淀为 steward 规则

这一点很容易被忽略：本地盯守会从你的工作目录读取 `.claude/skills/steward/SKILL.md`；而运行在 Anthropic 云端的 PR Steward 会从默认分支读取它。

```markdown
---
name: steward
description: House rules for looking after PRs in this repository
user-invocable: false
disable-model-invocation: true
---

- Regenerate the lockfile with npm install; don't edit it by hand.
- `e2e-nightly` is flaky. Re-run it once before looking for a cause.
- Run npm test and npm run lint before pushing a fix.
- Leave comments about API design to the author.
```

上面的两个配置项（`user-invocable: false`、`disable-model-invocation: true`）会让该技能不出现在 `/` 菜单中，也不会被 Claude 自行挑选调用。

steward 文件无法放宽盯守本身的安全限制。但任何有权合并到该仓库的人都能编辑它，因此请像评审 CI 配置变更一样谨慎评审对它的修改。

如果团队日后开启了 PR Steward，只要这些规则合入了默认分支，它们就会在 Anthropic 云端自动生效。

---

## 推广到全团队的 PR（ACROSS YOUR TEAM'S PRS）

### 标准化 PR 后续流程

在自己的几个 PR 上跑过 `/ship` 之后，你就能清楚判断 Claude Ship 在全队 PR 上的价值。下文是供你与管理员沟通的清单：该申请什么，以及如何安全推开。

起步时，向管理员申请**单个仓库、几位志愿者和一段限定试用期**，在你们自己的 PR 上测试 Claude Ship：

- **提前达成预算上限共识**。
- **保护仓库默认分支**：仓库管理员配置规则，确保所有更新都必须通过 PR 且对最新一次 push 有批准，同时确保 Claude GitHub App 不在绕过（bypass）名单中。
- **为该仓库开启 Code Review**：由 Claude 组织中的 Owner 角色开启。
- **以 Manual（手动）模式开启 PR Steward**：由同一位 Owner 开启，当有写权限的用户评论 `@claude steward` 时触发，或由作者主动选择自动触发。评论 `@claude stop` 可停止 Steward。
- **创建一个观察模式（observe mode）的审批策略文件**：该文件与普通文件一样，你可以在自己的 PR 中创建，但因为合入它会为仓库启用 Approvals，请先与 Owner 沟通确认。

PR Steward 的设计初衷是不批准也不合并 PR，因此请务必利用分支保护规则要求你期望的合并前审批。

PR Steward 会读取评审人评论并据此采取行动。像任何解析文本的智能体一样，它可能被评论内容误导。请确保只在协作者彼此信任的仓库中使用它，并核查 PR Steward 针对不可信用户评论所做的修改。

---

### 配置你的第一个审批策略

对于审批策略，Claude Approvals 会读取默认分支上的 `.claude/approvals.yml`。一个简单的初始策略如下：

```yaml
# .claude/approvals.yml
version: 1
mode: observe
rules:
  - purpose: "A change takes two people."
    paths: ["**"]
    verdict: { claude: comments, seats: 2 }
    advisory: [claude/code_review]
  - purpose: "A change to the review rules takes two people."
    paths: ["**/.claude/**", "**/REVIEW.md", "**/CLAUDE.md", "**/CODEOWNERS", ".github/**"]
    nested: inherit
    verdict: { claude: comments, seats: 2 }
```

`seats` 表示需要批准的人数，PR 作者可以占其中一个席位（seat）。

这里有一个细节：当盯守合入了基线分支后，最新的一次提交会是一个 merge commit，此时没人坐在作者席位上，因此 PR 作者需要评论 `@claude approve`。

当一条规则的 `verdict` 为 `claude: comments` 时，Claude 不会给予批准。如果匹配到多条规则，**最严格的那一条生效**。在 `observe` 模式下，检查项只会告诉你“它本来会做出什么决定”，Claude 不会真正批准任何 PR。

**不要删掉 `advisory` 这一行。** 一旦策略文件合入默认分支，Code Review 只会在匹配到引用它的规则的 PR 上自动触发；删掉这一行，自动评审就会停止。`advisory` 评审不会改变最终判定，且沿用你现有的配置。注意：只要策略引用了 Code Review，即便关闭了 Code Review 开关，它也可能会启动计费评审。

如果你想观察“通过 Claude 评审后降低某路径的审批门槛”的效果，可以把 `advisory` 替换为 `override`，并相应更新 `purpose`（例如：“当 Claude 评审通过时，一人即可且由 Claude 批准”）：

```yaml
    override:
      - { if: "claude/code_review = pass", verdict: { claude: approves, seats: 1 } }
```

`override` 同样引用了 Code Review，因此这些 PR 仍会触发自动评审。当评审通过时，`override` 会将判定替换为“1 个席位 + Claude 批准”。作者本人就能填满这 1 个席位，此时检查项就会报告“Claude 本来会批准”。但请注意，PR 中的文本可能会影响 Claude 的评审结果，一旦受到影响，这条 `override` 就会降低该 PR 的合并门槛。

如果某些路径必须始终需要人工复核，请将它们放进**不带 `override`** 的规则中（见下一节第 1 步）。合入之前，请先通知预算负责人：以这种方式使用 Claude 评审的策略**即使在 `observe` 模式下也会对 Code Review 计费**，并且无论你的 Code Review 设置如何，每次 push 都可能触发计费。

你还可以编写自定义分类器（classifiers）来回答类似“这个 PR 是否涉及数据库迁移？”的问题。自定义分类器位于默认分支的 `.claude/classifiers/<name>/def.yml`，**每次运行都会计费，即使在 `observe` 模式下也是如此**。起步阶段建议先聚焦于路径规则和 Code Review 结果。

---

### 监控并过渡到强制执行（Monitoring and transitioning to enforcement）

我们团队在内部提交门禁（commit gate）中也采用了与 `observe` 模式相同的流程：先记录它在观察模式下会做出的决策，以便在强制执行前分析误报（false positives）。你可以在 Claude Approvals 检查项和关联评论中看到这些决策。

切记，**只有真正去监控它，`observe` 模式才有价值**。运行一两周后，回看已合并的 PR，对比策略决策与你团队评审人的实际行为：

| 策略判定 | 人类评审人行为 | 应对措施 |
| :--- | :--- | :--- |
| 会批准（Would approve） | 无补充意见直接批准 | 保留该规则 |
| 会批准（Would approve） | 要求修改（Asked for changes） | 添加需要人工审核的路径规则，或若是评审本应发现的问题则修正 `REVIEW.md` |
| 需要两人（Needs two people） | 每次都扫一眼即通过 | 积累足够样本后可考虑收窄规则范围 |
| 需要两人（Needs two people） | 提出了实质性问题 | 保留该规则 |

*注：前两行在你添加了 `override` 之后适用。*

抽查几个示例 PR：换作你会怎么判？是哪条规则做的决定？你会修改什么？**最应重点关注第二行**，在放宽任何规则前先修好这些漏洞。

在开启强制执行前，有件事必须清楚：**Claude 的批准在 GitHub 上计作真实批准（real approvals）**。如果某个分支规则集只需要 1 个批准，Claude 自己的批准就足以满足条件。因此务必把审批策略和 GitHub 分支保护规则放在一起核对。

如果你开启了 `auto-merge`，且策略允许仅由作者满足席位（如上面的 `override`），就可能出现“没人点任何按钮 PR 就自动合并了”的情况。请针对每条路径明确决定是否允许这样做，并白纸黑字写下来。

随后按以下顺序逐步锁定：

1. 对必须由第二双眼睛把关的路径，使用**不含 `if` 或 `override`** 的规则。任何分类器结果都无法覆盖它，且 `nested: inherit` 会将其继承到拥有独立策略的子目录：

```yaml
  - purpose: "Auth, billing and CI take a person who isn't an author."
    paths: ["src/auth/**", "src/billing/**", ".github/**"]
    nested: inherit
    verdict:
      claude: comments
      seats: [{ count: 1, from: [humans, "!pr/authors"] }]
```

2. 移除 `mode: observe` 并合并。此后，Claude 就可以在规则允许的地方正式批准 PR。
3. 约 5 分钟后，在仍处于打开状态的 PR 上评论 `@claude approvals rerun`，以清理任何陈旧结果（重新运行可能再次对分类器计费）。
4. 请仓库管理员将 `Claude Approvals` 检查设为**必需检查（required）**，并选择 Claude App 作为其来源。在此之前，无论该检查结果如何，PR 仍可能被合并。

Claude Ship 和本地命令都依赖 AI，它们可能漏掉 Bug、安全问题和其他隐患，因此请保留你现有的全部测试、安全扫描器和人工评审人。

---

## 本周就可以尝试的事（THINGS TO TRY THIS WEEK）

我想明确一点：在 Claude Code 团队中，**调用智能体的人对变更负全责，就如同代码是他亲手敲出来的一样**。

你的团队依然应当对 PR 的范围、设计、验证证据以及合并标准负责。秉持这些原则，你可以从这里开始：

- **今天**：在当前分支上运行 `/code-review`，记下它判断错的地方和漏掉的问题。
- **下一个 PR**：在一个你信任所有合入者的仓库里试用 `/ship`，并留在旁边观察；在另一个终端和独立 git checkout 中，找一个已有 PR 试用 `/steward`。
- **本周五前**：把你重复提过最多次的那条规则做成小 PR，写进 `CLAUDE.md`、`REVIEW.md` 或某个 skill 里（自己手动提交，因为 `/ship` 不会提交规则文件），并把这个 PR 和观察模式策略示例分享给团队。

如果你尝试了，我很想听听哪一份规则文件带来的帮助最大，以及哪些任务你最终选择留给自己亲自来做。
