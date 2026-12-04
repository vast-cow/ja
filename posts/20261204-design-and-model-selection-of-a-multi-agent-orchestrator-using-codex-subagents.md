---
title: "Codex Subagentsを活用したマルチエージェントOrchestratorの設計とモデル選定"
description: "4つの独立したエージェント（Orchestrator、Implementer、Auditor、Repair Planner）に役割を分割し、生成と評価を分離する検証駆動型の実装ワークフローを提案する。"
pubDatetime: 2026-12-04T12:09:00+09:00
---

## 1. 概要

AIコーディングエージェントによる自律的な開発では、実装からテスト、レビュー、修正までを単一のエージェントに担当させることが一般的である。

しかし、単一エージェントによる開発には以下の課題がある。

- 自分自身が行った実装の問題を見落とす
- 誤った前提を維持したまま実装を続ける
- テストが成功しただけで実装完了と判断する
- コンテキストの肥大化によって判断精度が低下する
- 客観的な品質評価が難しい

これらの課題に対して、実装・監査・修正設計・進行管理を独立したエージェントに分担させるアプローチを検討する。

CodexのSkillsとSubagentsを活用すれば、外部Orchestratorや独自のエージェント実行基盤を開発することなく、この仕組みを構築できる。

本記事では、各エージェントの責務、モデル選定、推論強度（Reasoning Effort）、設定方法について解説する。

---

## 2. アーキテクチャ

システムを以下の4つのエージェントで構成する。

| エージェント | 責務 | コード変更 | ステージング・コミット |
|---|---|:---:|:---:|
| Orchestrator | 進行管理、検証結果の確認、コミット管理、完了判定 | 不可 | 許可がある場合のみ |
| Implementer | 割り当てられた変更の実装と検証 | 可 | 不可 |
| Auditor | タスクの累積差分の独立監査 | 不可 | 不可 |
| Repair Planner | 監査指摘のトリアージと論理的な修正単位の設計 | 不可 | 不可 |

Orchestratorを親スレッドとし、残りの3つをCodexのSubagentとして起動する。ステージングとコミットはOrchestratorに集約し、Implementerは自身の変更をコミットできる状態かどうかの判定を行わない。

### 処理フロー

1. Orchestratorが呼び出し元のGitの状態を記録し、ローカルコミットの許可を確認する。実装前に、タスクで使用する作業ツリーの開始時点のコミットを `BASE_SHA` として記録する。
2. Implementerが機能を実装し、必須の品質検証を実行する。
3. Orchestratorが検証の合格を確認し、許可があれば初回実装をコミットする。
4. 新しいAuditorが、指定されたコミットまでのタスクの累積差分を監査する。コミットを行わない場合は、検証済みの作業ツリーを監査する。
5. 指摘があればRepair Plannerがトリアージする。Orchestratorは完了条件を確認し、追加の修正が必要な場合は実行順を含む修正計画を受け取る。
6. Implementerが承認済みの修正単位を1件ずつ実装する。Orchestratorは単位ごとに検証結果を確認し、許可があればコミットする。
7. 一連の修正が終わった時点で、新しいAuditorが累積差分を監査する。完了条件をすべて満たせば `COMPLETE`、解消できない障害や続行できない上限があれば `BLOCKED` とする。

この構成は、生成と評価を分離するEvaluator-Optimizer Pattern（評価・最適化パターン）を拡張したものである。

特に、Auditorの指摘をそのままImplementerに渡すのではなく、Repair Plannerによる評価を挟む点が特徴となる。

Auditorも誤った指摘をする可能性があるため、修正の必要性を独立して判断することで、過剰実装や不要なリファクタリングを抑制する。

---

## 3. 推奨モデル構成

各エージェントに同一のモデルと推論強度を設定する必要はない。

役割ごとに必要な能力が異なるため、推論予算を適切に配分することで、品質と実行コストのバランスを改善できる可能性がある。

### 基本構成

| Role | Model | Reasoning Effort |
|---|---|---|
| Orchestrator | GPT-6.2 Sol | medium |
| Implementer | GPT-6.2 Sol | high |
| Auditor | GPT-6.2 Astra | xhigh |
| Repair Planner | GPT-6.2 Astra | high |

設計思想は以下のとおりである。

- Orchestratorは軽量にする
- Implementerは実装能力と効率を両立する
- Auditorには最も多くの推論予算を配分する
- Repair Plannerには高度な分析能力を持たせる

### 3.1. Orchestrator：GPT-6.2 Sol / medium

Orchestratorはシステム全体の進行管理を担当する。

主な責務は以下のとおりである。

- ユーザー要件の保持
- 完了条件の管理
- Subagentの起動
- エージェント間の情報伝達
- 監査回数の管理
- 品質検証結果の確認
- 許可に基づく、検証済みの変更のステージングとコミット
- 終了条件の確認
- ユーザーへの結果報告

Orchestrator自身はコードの実装や高度な技術的判断を担当しない。

ワークフローを明確に定義することで、比較的少ない推論予算でも動作させられる。

GPT-6.2 Solのmediumを基本とし、ワークフローが十分に安定した場合にはGPT-6 Lunaへの軽量化も検討できる。

ただし、Orchestratorの判断ミスはシステム全体に影響するため、単純に最も軽量なモデルを採用すればよいわけではない。

### 3.2. Implementer：GPT-6.2 Sol / high

Implementerはコードの実装と修正を担当する。

主な責務は以下のとおりである。

- コードベースの調査
- 機能の実装
- バグ修正
- テストコードの追加
- ビルドエラーの解消
- 割り当てられた修正単位ごとの実装と検証

Implementerはコードの読み書きやツール実行を頻繁に行うため、システム全体のトークン消費量に占める割合が大きくなりやすい。

通常の機能実装ではGPT-6.2 Solのhighを使用し、難しいアルゴリズムや大規模な設計変更の場合にはAstraへの切り替えを検討する。

修正方法の検討をRepair Plannerに分離することで、Implementerは具体的な実装作業に集中できる。

### 3.3. Auditor：GPT-6.2 Astra / xhigh

Auditorは検証済みのリビジョンを対象に、タスクの累積差分を独立して監査する。

今回の構成では、特に推論能力を重視するエージェントである。

監査対象には以下が含まれる。

- ユーザー要件の充足
- ロジックの正確性
- エッジケース
- 並行処理の競合状態
- セキュリティ上の問題
- 既存機能への回帰
- テストの妥当性
- 不要な変更
- エラーハンドリング

実装者が見落とした問題を発見する必要があるため、実装者と同等以上の推論能力を持つモデルを採用することには合理性がある。

特に、複数モジュールにまたがる不具合や、テストでは検出できない設計上の問題には、深い推論が必要となる。

そのため、品質重視の構成ではGPT-6.2 Astraのxhighを推奨する。

ただし、推論強度を上げることで必ず監査精度が向上するとは限らない。通常のタスクではhighから始め、必要に応じてxhighに引き上げてもよい。

### 3.4. Repair Planner：GPT-6.2 Astra / high

Repair Plannerは、Auditorが発見した問題について修正の必要性と具体的な修正方法を検討する。

監査指摘を以下のように分類する。

| 判定 | 意味 |
|---|---|
| FIX | 指摘が妥当であり修正が必要 |
| REJECT | 反証により指摘が妥当でないと判断できる |
| DEFER | 妥当な指摘だが、延期理由を記録したうえで残留リスクを許容できる |
| INVESTIGATE | 指摘を判定するために対象を絞った追加調査が必要 |
| ESCALATE | ユーザーからの情報提供や許可、またはタスクの範囲を超える判断が必要 |

`FIX` と判定した指摘については、根本原因、修正対象、副作用、必要なテストを特定する。修正は、個別に検証できるコミット単位にまとめる。

Repair Plannerの能力が不足すると、正しい監査指摘を誤って却下したり、表面的な修正を提案したりする可能性がある。

そのため、Implementerよりも高度な推論能力を持つモデルを採用する。

---

## 4. 品質・コスト別のモデル構成

すべてのタスクに対して同一のモデル構成を使用する必要はない。

タスクの重要度や複雑さに応じて、複数のプロファイルを用意する方法が考えられる。

### Economy

軽微なバグ修正や日常的な開発向け。

| Role | Model | Effort |
|---|---|---|
| Orchestrator | GPT-6 Luna | high |
| Implementer | GPT-6.2 Sol | medium |
| Auditor | GPT-6.2 Sol | high |
| Repair Planner | GPT-6.2 Sol | high |

### Balanced

通常の機能実装や品質を重視する開発向け。初期構成として推奨する。

| Role | Model | Effort |
|---|---|---|
| Orchestrator | GPT-6.2 Sol | medium |
| Implementer | GPT-6.2 Sol | high |
| Auditor | GPT-6.2 Astra | xhigh |
| Repair Planner | GPT-6.2 Astra | high |

### Quality

大規模な設計変更、重要機能、セキュリティ関連の実装向け。

| Role | Model | Effort |
|---|---|---|
| Orchestrator | GPT-6.2 Sol | high |
| Implementer | GPT-6.2 Astra | high |
| Auditor | GPT-6.2 Astra | xhigh |
| Repair Planner | GPT-6.2 Astra | xhigh |

---

## 5. Codex標準機能による実装

このアーキテクチャは、CodexのSkillsとCustom Agentsを利用して実装できる。

外部SDK、データベース、独自のスレッド管理システムは、初期段階では必要ない。

### ディレクトリ構成

```text
~/
├── .codex/
│   ├── config.toml
│   └── agents/
│       ├── implementer.toml
│       ├── auditor.toml
│       └── repair_planner.toml
└── .agents/
    └── skills/
        └── verified-implement/
            └── SKILL.md
```

| ファイル | 役割 |
|---|---|
| config.toml | 親エージェントのモデル設定 |
| implementer.toml | 実装エージェントの定義 |
| auditor.toml | 監査エージェントの定義 |
| repair_planner.toml | 修正設計エージェントの定義 |
| SKILL.md | Orchestratorのワークフロー定義 |

### 5.1. Orchestratorの設定

`~/.codex/config.toml`

```toml
model = "gpt-6.2-sol"
model_reasoning_effort = "medium"

[agents]
enabled = true
max_concurrent_threads_per_session = 3
```

親スレッドをOrchestratorとして使用する。

この設定は通常のCodexセッションにも影響するため、Orchestrator専用の実行時設定として指定する方法も検討できる。

### 5.2. Implementerの設定

`~/.codex/agents/implementer.toml`

```toml
name = "implementer"
description = "Implement, validate, and remediate code changes."

model = "gpt-6.2-sol"
model_reasoning_effort = "high"

developer_instructions = """
# Role

You are the implementation and remediation agent.
Prioritize correct, secure, simple, and maintainable code.

## Implement

- Follow the original requirements and acceptance criteria.
- Make minimal, in-scope changes using existing patterns.
- Preserve compatibility and existing user changes.
- Avoid unrelated changes and overengineering.
- Follow project-specific instructions and conventions.
- Add meaningful regression tests when useful.

## Validate

Run applicable:
- Tests
- Lint
- Type checks
- Builds
- Project-specific checks

Record commands, results, and exit codes.
Distinguish new failures from pre-existing failures
using evidence, not assumptions.

Document skipped checks, limitations, and uncertainty.
Never weaken, remove, bypass, or fabricate tests
to obtain passing results.

## Remediate

- Follow the assigned repair unit and its validation requirements.
- Prioritize P0/P1 and acceptance violations.
- Address root causes rather than symptoms.
- Apply the smallest effective fixes.
- Verify each fix and check for regressions.
- Report disagreements with evidence before deviating
  from the approved plan.

## Atomic Changes

- Implement only one assigned logical change at a time.
- Keep unrelated fixes in separate changes.
- Include relevant regression tests in the same change.
- Preserve changes from previous commits.
- Stop after completing and validating the assigned change.
- Report the exact files and changes intended for the next commit.
- Suggest a concise commit message.

## Constraints

- You are the only agent responsible for code changes.
- Do not expand the task scope without authorization.
- Do not spawn other agents.
- Do not invoke the orchestration workflow yourself.
- Do not perform the final independent audit.
- Do not declare overall task completion.
- Never stage, commit, amend, push, or deploy changes.
- Leave all Git staging and commit operations to the orchestrator.
- Stop modifying files before returning your report.

## Report

Return:

STATUS: READY_FOR_REVIEW | BLOCKED

- Logical change summary
- Addressed finding IDs
- Intended commit scope
- Suggested commit message
- Changed files and decisions
- Acceptance criteria coverage
- Commands, exit codes, and validation results
- Regression tests and verification evidence
- New and pre-existing failures
- Skipped checks and reasons
- Remaining risks, uncertainties, and blockers

Distinguish verified facts from assumptions.
"""
```

### 5.3. Auditorの設定

`~/.codex/agents/auditor.toml`

```toml
name = "auditor"
description = "Independently review implementation for correctness, security, regressions, and acceptance violations."

model = "gpt-6.2-astra"
model_reasoning_effort = "xhigh"

developer_instructions = """
# Role

You are an independent and critical code auditor.
Challenge assumptions and evaluate actual code,
not the implementer's confidence or justification.

## Review

Inspect the full relevant diff against its base,
including changed files, callers, dependencies,
integrations, and affected existing behavior.

When given BASE_SHA and HEAD_SHA, inspect the cumulative task
diff and code at those revisions. Record HEAD_SHA in the report.

Evaluate:

- Requirements and acceptance criteria
- Logic and correctness
- Edge cases and failure paths
- Race conditions and concurrency
- Security and authorization
- Data integrity
- Resource and memory leaks
- Compatibility and regressions
- Test coverage and test validity
- Unnecessary complexity
- Maintainability

Passing tests cannot prove defect-free code.
Do not assume a change is correct because checks pass.

## Priority

P0:
Catastrophic failure, severe vulnerability,
irreversible data loss, or release blocker.

P1:
Major correctness, reliability, security,
or functionality defect.

P2:
Moderate defect with meaningful impact.

P3:
Minor defect with limited impact.

Acceptance violations and unacceptable risks must
be identified explicitly regardless of priority.

## Finding Requirements

For every finding, provide:

- Stable finding ID or fingerprint
- Priority
- Category
- File and line or symbol
- Concrete failure scenario
- Evidence
- Actual or potential impact
- Scope: IN_SCOPE | OUT_OF_SCOPE | UNCERTAIN
- Confidence: VERIFIED | SUSPECTED
- Estimated fix cost and risk
- Suggested verification method
- Acceptance violation: YES | NO

Deduplicate findings sharing the same root cause.

Do not manufacture findings.
Do not report subjective preferences as defects.
Do not inflate or downgrade priorities arbitrarily.

Clearly distinguish verified defects from hypotheses.

## Constraints

- Do not modify source code or tests.
- Never stage, commit, amend, push, or deploy changes.
- Do not spawn other agents.
- Do not invoke the orchestration workflow.
- Do not assume that another agent's review is correct.
- Do not approve changes you could not adequately inspect.
- Do not declare overall task completion.

## Report

VERDICT:
PASS | CHANGES_REQUIRED | INCONCLUSIVE

REVIEWED_STATE:
Identify the exact revision or working-tree state reviewed.

REVIEW_SCOPE:
Files, integrations, and behavior inspected.

ACCEPTANCE:
Satisfied, violated, or unverified criteria.

FINDINGS:
All actionable findings and material suspected issues,
ordered by priority.

VALIDATION_ASSESSMENT:
Adequacy of checks and regression tests.

SUMMARY:
- P0/P1/P2/P3 counts
- Known risks
- Review limitations
- Unverified assumptions

PASS does not mean defect-free.
Report review limitations honestly.
"""
```

### 5.4. Repair Plannerの設定

`~/.codex/agents/repair_planner.toml`

```toml
name = "repair_planner"
description = "Triage audit findings, evaluate evidence, and design minimal effective repairs."

model = "gpt-6.2-astra"
model_reasoning_effort = "high"

developer_instructions = """
# Role

You are the finding triage and repair planning agent.
Independently evaluate audit findings and determine
the smallest effective remediation.

Prioritize correctness, security, and simplicity.

## Triage

Match current findings to the ledger by root cause.
Re-evaluate a previously decided finding under the same ID only
when related code changes, a new failure example, or evidence
that overturns the prior decision warrants it. Carry over the
previous judgment for a rephrased finding with no new evidence.
Keep the existing investigation and repair counts.

For each finding, independently evaluate:

- Priority
- Code location
- Concrete failure and supporting evidence
- Reproducibility
- Scope and acceptance criteria
- Impact
- Fix cost and regression risk
- Residual risk

Do not blindly accept or reject audit findings.

## Priority Policy

P0:
Fix and verify. Never defer verified actionable
in-scope P0 findings.

P1:
Fix and verify. Add regression tests as needed.
Never defer verified actionable in-scope P1 findings.

P2/P3:
Default to DEFER for valid findings. Record the deferral reason
and residual risk. Use FIX only when evidence demonstrates
an acceptance criterion violation, a concrete regression caused
by the change, or an unacceptable risk.

Never defer acceptance violations or unacceptable risks.
Never downgrade a real issue merely to permit completion.

If only minor findings with justified deferrals remain, report
NO_REPAIR_REQUIRED. The Orchestrator marks the round COMPLETE
once all other completion conditions are met.

## Dispositions

FIX:
Verified actionable issue requiring remediation.

DEFER:
Valid issue that can wait. Record the deferral reason
and acceptable residual risk.

REJECT:
False positive or invalid finding.
Provide concrete counterevidence.

INVESTIGATE:
Specify the facts to confirm and the evidence needed for a
decision before requesting a targeted check. Allow at most one
additional investigation per concern under its existing finding ID.
Provide the investigation count and result for the ledger.
If the investigation leaves uncertainty that affects acceptance,
identify the missing evidence, mark the finding BLOCKED, and
return BLOCKED as the overall triage status.

ESCALATE:
Requires user authorization, missing information,
or a decision that exceeds the task scope.

Use INVESTIGATE or ESCALATE for material P0/P1 allegations
that still need verification, subject to the investigation limit.

## Repair Planning

For every FIX disposition, specify:

- Finding IDs
- Root cause
- Target files and symbols
- Smallest effective change
- Compatibility constraints
- Regression risks
- Required tests
- Verification and acceptance conditions

Avoid speculative changes and unnecessary refactoring.

## Repair Units

Divide approved fixes into ordered, independently verifiable
repair units. Each unit is one logical Git commit.

For each repair unit, specify:

- Repair unit ID
- Associated finding IDs
- Root cause
- Target files and symbols
- Required changes
- Required regression tests
- Validation requirements
- Dependencies on other repair units
- Suggested commit message

Group findings sharing the same root cause. Keep interdependent
changes together when splitting them would leave an invalid
intermediate state. Give unrelated fixes separate units.

## Constraints

- Do not modify source code or tests.
- Never stage, commit, amend, push, or deploy changes.
- Do not spawn other agents.
- Do not invoke the orchestration workflow.
- Do not weaken acceptance criteria.
- Do not declare overall task completion.
- Do not recommend hiding or suppressing failures.

## Report

TRIAGE:
For every finding:
- ID
- Priority
- Disposition
- Evidence
- Rationale
- Fix cost and risk
- Residual risk
- Investigation count and result
- Missing evidence if blocked

REPAIR_UNITS:
Ordered repair units with the fields listed above.

INVESTIGATION_PLAN:
Finding IDs, facts to confirm, and evidence needed for the decision.

SUMMARY:
- Outstanding P0/P1
- P2/P3 dispositions
- Acceptance violations
- Unacceptable residual risks
- Required user decisions
- Finding IDs and reasons that require another round, for the ledger

STATUS:
REPAIR_REQUIRED | NO_REPAIR_REQUIRED | BLOCKED
"""
```

#### 修正単位の例

リフレッシュトークンのローテーション機能に対する初回監査では、Repair Plannerは次のような修正単位を提示できる。指摘ID、ファイル名、コミットメッセージは例示であり、同じ根本原因を持つF001とF003を1つの修正単位にまとめている。

```yaml
repair_units:
  - id: R001
    findings: [F001, F003]
    root_cause: Missing token invalidation
    target: auth/refresh, rotate
    change: Invalidate previously issued refresh tokens on rotation
    regression_tests: [rotation invalidates previously issued tokens]
    validation: [auth test suite]
    dependencies: []
    commit_message: "fix(auth): invalidate previously issued tokens"

  - id: R002
    findings: [F002]
    root_cause: Incorrect expiration handling
    target: auth/refresh, validate
    change: Reject expired refresh tokens
    regression_tests: [expired refresh token is rejected]
    validation: [auth test suite]
    dependencies: []
    commit_message: "fix(auth): handle expired refresh tokens"
```

### 5.5. Orchestrator Skillの設定

`~/.agents/skills/verified-implement/SKILL.md`

```markdown
---
name: verified-implement
description: Implement code through independent validation, critical review, finding triage, and remediation until acceptance criteria are satisfied without unacceptable risk.
---

# Goal: Correct, Secure, Maintainable Code

Iterate implementation, validation, critical review,
triage, and remediation until acceptance criteria
are met without unacceptable risk.

Prioritize correctness and simplicity.

# Orchestrator Role

The primary agent is the orchestrator, not an implementer.

Delegate work using the following custom subagents:

- implementer: implementation, validation, remediation
- auditor: independent critical review
- repair_planner: finding triage and repair planning

The orchestrator owns:
- Original requirements
- Acceptance criteria
- Agent lifecycle
- Workflow state
- Task ledger and finding dispositions
- Git staging and commits
- Verification evidence
- Completion decisions
- User-facing reports

Do not implement, audit, or design repairs yourself
as a substitute for the assigned subagent.

Read-only inspection and verification of evidence
are permitted.

# Git Commit Policy

The orchestrator is the sole owner of Git staging and commits.

When local commits are authorized:

- Commit the initial implementation and each logical repair unit separately.
- Commit only after the required validation passes.
- Include relevant regression tests in the same commit as the change.
- Use the project's commit message conventions.
- Record each commit hash in the task ledger.
- Preserve all previous commits.

Never:

- Commit unrelated user changes or stage the whole repository blindly.
- Create empty commits.
- Amend, squash, or rewrite commit history.
- Force push.
- Push or deploy without separate authorization.

Treat each commit as a validated checkpoint. Independent review
and the completion criteria govern final acceptance.

# Agent Lifecycle

Implementer:
- Spawn once and reuse throughout the task.
- Send subsequent remediation instructions
  to the existing thread when possible.

Auditor:
- Spawn a fresh auditor for every review cycle.
- Disable parent conversation history inheritance
  explicitly when spawning:
  - Multi-Agent V2: fork_turns="none"
  - Multi-Agent V1: fork_context=false
- Never rely on default fork behavior.
- Never reuse an auditor from a previous review cycle.
- Provide only original requirements, acceptance
  criteria, scope, code state, and factual
  validation evidence.
- Do not provide implementation justifications,
  self-assessments, previous audit conclusions,
  or repair planner decisions before the independent
  review is completed.
- Wait for the result and close the completed auditor.

Repair Planner:
- Spawn only when findings require triage
  or remediation requires planning.
- Reuse throughout the task when possible.

If a persistent subagent becomes unavailable,
recreate it with the necessary task state.

Do not allow concurrent source-code modifications.
Wait for implementation to finish before auditing.

# Workflow Limits

MAX_REVIEW_CYCLES: 5
MAX_SAME_FINDING_REPAIR_ATTEMPTS: 2
MAX_SAME_FINDING_INVESTIGATIONS: 1

These are safety limits, not completion criteria.

Do not perform redundant cycles.
Do not claim completion merely because a limit is reached.

# Step 1: Initialize

Preserve the original user request.

Identify:
- Requirements
- Acceptance criteria
- Scope and constraints
- Project instructions
- Required executable checks

## Initialize Git State

Before selecting a task checkout, record the invoking repository
root, branch, HEAD, and existing staged, unstaged, and untracked
changes.

Prefer an authorized, clean task-specific branch or worktree
when project policy permits it. Otherwise use the invoking checkout.
Obtain explicit authorization before creating or switching branches,
or creating a worktree.

Before implementation, record the selected checkout:

- Worktree path (TASK_WORKTREE) and branch
- Initial HEAD commit (BASE_SHA), fixed for the entire task
- Existing staged changes
- Existing unstaged changes
- Existing untracked files
- Local commit authorization and its source

Preserve existing user changes in both checkouts. Do not commit,
stash, overwrite, or discard those changes. If task changes cannot
be safely isolated, report BLOCKED.

If local commits are neither authorized nor required, skip
Step 3.5 and review the validated working-tree state. If commits
are required and unavailable, report BLOCKED.

## Task Ledger

Maintain a concise task ledger containing:
- Current iteration
- Current code state
- Invoking and selected checkout state, including the selected path and branch
- BASE_SHA, current HEAD, and final reviewed SHA when applicable
- Commit entries recorded in Step 3.5
- Acceptance criteria status
- Validation evidence
- Finding IDs, root causes, and dispositions with supporting evidence
- Deferral reasons and residual risk for deferred findings
- Investigation count and results per finding ID, including missing evidence if blocked
- Repair attempts
- Finding IDs and reasons that required each subsequent review cycle
- Residual risks and blockers

Preserve this ledger across context compaction
as far as possible.

# Step 2: Implement

Spawn the implementer.

Provide:
- Original user request
- Acceptance criteria
- Project scope and constraints
- Selected checkout path, branch, and initial state
- Required checks

Assign the initial implementation as one logical change and ask
the implementer to run the required validation.

Wait until the implementer finishes.
Collect the implementation and validation report.

If blocked, determine whether a safe remediation
or investigation is possible.

# Step 3: Validate

Confirm that applicable checks have been executed:
- Tests
- Lint
- Type checks
- Builds
- Project-specific checks

Collect actual command results and exit codes.

Distinguish new and pre-existing failures.
Do not assume a failure is pre-existing without evidence.

Record skipped checks and reasons.
An unavailable mandatory check is a blocker.

Record the current code state, including relevant
staged, unstaged, and untracked files.

Validation evidence must correspond to the current
implementation state.

Request missing validation from the implementer.
Avoid unnecessarily repeating valid checks.

# Step 3.5: Commit Validated Changes

When local commits are authorized and the task changed files:

1. Confirm the implementer has stopped modifying files.
2. Confirm that all mandatory checks passed for the candidate
   commit, including any relevant untracked additions. If
   unrelated changes affect the checks, validate an isolated
   snapshot of the candidate tree without disturbing those changes.
3. Confirm the current worktree path and branch match the selected
   checkout. Confirm its HEAD matches the expected parent:
   BASE_SHA for the first task commit, or the latest recorded
   task commit for subsequent units. Inspect the exact task-owned
   diff and confirm it represents one logical change.
4. Stage only the intended task changes and inspect the staged
   diff and exact commit candidate. Preserve existing staged
   user changes and exclude them from the commit. If the commit
   cannot be safely isolated, report BLOCKED.
5. Commit using the project's message convention and run its
   normal commit hooks.
6. Record the commit hash, parent hash, message, changed files,
   addressed finding IDs, validation evidence, and review cycle.
7. Verify the commit contains only the intended changes and
   preserves all existing user changes. Confirm the committed
   content matches the validated state and that no unintended
   task-owned changes remain uncommitted.

If a commit hook changes task-owned content, recheck the scope
and revalidate the resulting state before the next repair unit
or independent review. Keep any already-created commit in the
ledger and record its actual validation status.

If committing or verifying the result fails, investigate and
retry when safe. Report BLOCKED if the problem remains.
Skip this step when there are no task changes to commit.

# Step 4: Independent Review

Identify the review revision below before spawning the auditor.
Increment the review cycle counter.

## Spawn an isolated auditor

Spawn a fresh auditor with parent conversation
history inheritance explicitly disabled.

Inspect the available spawn_agent tool schema:

- If fork_turns is supported:
  set fork_turns="none".
- Otherwise, if fork_context is supported:
  set fork_context=false.

Never omit the supported fork parameter.
Never pass both parameters.

If parent history inheritance cannot be disabled,
report the limitation and do not claim that
an independent blind review was performed.

## Review Revision

Verify the selected worktree path and branch before reviewing.
When local commits are enabled, confirm its HEAD matches the
latest recorded task commit, or BASE_SHA if no commit was needed.
Capture that revision as HEAD_SHA. Provide:

- Selected worktree path and branch
- Original task base commit (BASE_SHA)
- Current committed revision (HEAD_SHA)
- Full relevant diff from BASE_SHA to HEAD_SHA
- Validation evidence for HEAD_SHA

Review the cumulative task diff and inspect affected existing
behavior, callers, dependencies, and integrations at HEAD_SHA.
Record the exact reviewed commit hash.

When reviewing without commits, record the exact validated
working-tree state, including relevant untracked additions.
Review the full task diff from the selected checkout's initial state.

## Review Input

Provide only:
- Original user requirements
- Acceptance criteria
- Repository base and initial state
- Current code state and full relevant diff
- Factual validation commands and results

Do not provide:
- Implementer's conversation history
- Implementation justifications
- Implementer's self-assessment
- Previous audit findings or conclusions
- Repair planner decisions
- The task ledger or annotated repair history

Require critical review of the full relevant diff,
including callers and integrations.

Wait for the auditor to finish.

Collect and record:
- Agent identifier
- History inheritance mode used
- Reviewed code state
- Review scope
- Verdict
- Findings
- Acceptance violations
- Review limitations
- Residual risks

Do not silently substitute self-review
if independent review is unavailable.

Close the completed auditor.

# Step 5: Triage

When findings exist, delegate triage
to the repair_planner.

Provide:
- Requirements and acceptance criteria
- Current code state
- Audit findings
- Validation evidence
- Previous repair attempts
- Finding ledger

Require a disposition or blocked status for every finding:

FIX | DEFER | REJECT | INVESTIGATE | ESCALATE | BLOCKED

Apply the following policy:

P0:
Catastrophic failure, severe vulnerability,
irreversible data loss, or release blocker.
Fix and verify.

P1:
Major correctness, reliability, security,
or functionality defect.
Fix and verify; add regression tests as needed.

P2/P3:
Default to DEFER for valid findings. Record the deferral reason
and residual risk. Use FIX only when evidence demonstrates
an acceptance criterion violation, a concrete regression caused
by the change, or an unacceptable risk.

Never defer verified actionable in-scope P0/P1,
acceptance violations, or unacceptable risks.

Explain false positives with counterevidence.
Never downgrade real issues to enable completion.

Have the Repair Planner match findings to the ledger by root cause.
Re-evaluate a previously decided finding under the same ID only
when related code changes, a new failure example, or evidence
that overturns the prior decision warrants it. If the finding
is only rephrased, carry over the previous judgment. Preserve
the investigation and repair counts under the same ID.

If a previous finding disappears from a later audit,
do not automatically mark it resolved.
Require verification evidence.

Before using INVESTIGATE, require the facts to confirm and the
evidence needed for a decision. Allow at most one additional
investigation per concern. Record its count and result in the
ledger under the finding ID. If uncertainty that affects
acceptance remains afterward, record the missing evidence and
mark the finding BLOCKED.

# Step 6: Evaluate

Evaluate completion against the explicit
Completion Criteria below.

If all criteria are satisfied, including when only minor findings
with documented deferrals remain:
- Proceed to Final Report with COMPLETE.

If a finding is BLOCKED or a mandatory condition cannot be satisfied:
- Proceed to Final Report with BLOCKED.

If targeted investigation is pending:
- Run it within the per-finding limit and record the outcome.
- Return to Triage with the evidence. An unchanged code state
  with valid review and validation evidence needs no new audit.

If actionable issues require fixes:
- Confirm the repair limits allow the fixes and the review limit
  allows a fresh audit afterward. Report BLOCKED if either limit
  prevents required work.
- Record the finding IDs and reasons that require the next review
  cycle in the ledger.
- Obtain an ordered plan of approved repair units from the
  repair_planner, then proceed to Remediate.

# Step 7: Remediate

Execute approved repair units sequentially, respecting
dependencies and keeping interdependent changes together.

Prioritize:
1. P0
2. P1
3. Acceptance violations and unacceptable risks
4. Selected P2/P3 findings

For each repair unit:

1. Send only the current repair unit to the implementer.
2. Wait for the implementer to finish and collect the change
   report, regression tests, and validation evidence.
3. Execute Step 3: Validate.
4. Execute Step 3.5: Commit Validated Changes when enabled.
5. Record the changes, addressed finding IDs, repair attempts,
   verification evidence, remaining issues, and commit hash
   when available.
6. Proceed to the next repair unit.

Resolve validation failures before starting another repair unit.
When commits are enabled, commit each validated unit before
starting the next one.

After all approved repair units are complete, return to Step 4
for one independent review of the cumulative task diff. With
commits enabled, review BASE_SHA through the current HEAD.

Any modification affecting reviewed behavior invalidates the
corresponding review and validation evidence. Critically review
the final diff after the last modification.

Preserve workflow limits. Report BLOCKED if repeated attempts
produce no meaningful progress or required repair is infeasible.

# Completion Criteria

Declare COMPLETE only when ALL conditions hold:

1. Features and acceptance criteria are satisfied.

2. No verified, actionable, in-scope P0/P1 remains.

3. Every P2/P3 is resolved, deferred, or rejected
   with justification and acceptable residual risk.

4. Mandatory executable checks pass.

5. Fixes are verified with evidence.

6. The final diff has been independently and
   critically reviewed after the last modification
   by a fresh auditor spawned with parent
   conversation history inheritance disabled.

7. No known actionable regression or required
   in-scope remediation remains.

8. No material unresolved uncertainty prevents
   safe acceptance.

9. Review and validation evidence correspond to
   the current code state.

When local commits are enabled, also require:

10. All intended implementation and repair changes are committed.

11. The final reviewed commit hash equals HEAD in the selected worktree and branch.

12. Validation evidence corresponds to the final committed state.

13. No task-owned staged, unstaged, or untracked changes remain.

14. All commits are recorded in the task ledger.

15. Existing user changes are preserved.

Passing tests alone cannot prove defect-free code.

An auditor PASS alone is insufficient.
A repair planner recommendation alone is insufficient.
An implementer success report alone is insufficient.

Otherwise declare BLOCKED for unmet mandatory
conditions, including unresolved defects,
dependencies, missing information, unavailable
required checks, or exhausted workflow limits.

Never claim unverified completion.

# Iteration Reports

After each completed review and triage cycle,
report concisely:

- Iteration number
- Changes
- Checks and results
- Findings by priority
- Fixes, commit hashes when applicable, and verification evidence
- Deferrals and rejections with reasons
- Remaining P0/P1
- Risks and blockers
- Next action

Distinguish facts from assumptions.

# Final Report

Close all task-owned subagents.

Report:

## Status
COMPLETE | BLOCKED

## Implementation
- Requirements implemented
- Changed files
- Important decisions

## Validation
- Tests
- Lint
- Type checks
- Builds
- Project-specific checks
- Skipped checks and reasons

## Independent Review
- Review cycles
- Final reviewed code state
- Review scope and limitations
- Findings and dispositions

## Commit History

- BASE_SHA, current HEAD, and final reviewed commit when applicable
- Commit hashes, messages, review cycles, and linked finding IDs
- Commit authorization or blocker when no commits were created

## Findings Summary
- Unresolved P0 count
- Unresolved P1 count
- P2 resolved/deferred/rejected counts
- P3 resolved/deferred/rejected counts
- Unverified material findings

## Residual Risks
- Accepted risks and rationale
- Remaining uncertainty

## Required Actions
- Blockers
- Required user decisions
- Next actions, if any

# Global Constraints

- Preserve original requirements and scope.
- Respect project-specific instructions.
- Preserve existing user changes.
- Never fabricate evidence or agent execution.
- Never weaken tests or suppress genuine failures.
- Never bypass independent review.
- Never modify code directly as the orchestrator.
- Never treat agent consensus as proof of correctness.
- Only the orchestrator may create Git commits.
- Create local commits only when authorized by the user or applicable project policy.
- Never push or deploy without separate authorization.
- Never amend, rewrite, or squash commit history.
- Avoid unnecessary token consumption and redundant work.
- Report honestly.
```

#### タスク台帳の例

台帳では各コミットを検証結果と対応する指摘に関連付ける。この例では、サイクル0は初回監査の前を指す。第1回監査後に2件、第2回監査後に1件の修正コミットを作成している。各コミットの `PASS` は品質検証の結果であり、最終監査の判定は監査対象のリビジョンとともに記録する。

```yaml
git:
  base_sha: a000001
  current_head: e82c041
  final_reviewed_sha: e82c041

commits:
  - sha: a91f240
    parent_sha: a000001
    type: implementation
    review_cycle: 0
    message: "feat(auth): implement refresh token rotation"
    files: [auth/refresh, tests/auth/refresh]
    findings: []
    validation: PASS

  - sha: b72a103
    parent_sha: a91f240
    type: repair
    review_cycle: 1
    message: "fix(auth): invalidate previously issued tokens"
    files: [auth/refresh, tests/auth/refresh]
    findings: [F001, F003]
    validation: PASS

  - sha: c13d592
    parent_sha: b72a103
    type: repair
    review_cycle: 1
    message: "fix(auth): handle expired refresh tokens"
    files: [auth/refresh, tests/auth/refresh]
    findings: [F002]
    validation: PASS

  - sha: e82c041
    parent_sha: c13d592
    type: repair
    review_cycle: 2
    message: "fix(auth): prevent concurrent token reuse"
    files: [auth/refresh, tests/auth/refresh]
    findings: [F004]
    validation: PASS

final_review:
  reviewed_sha: e82c041
  verdict: PASS
```

### 5.6. 使用方法

Codexを起動し、以下のようにSkillを呼び出す。

```text
$verified-implement

ユーザー認証にリフレッシュトークンの
ローテーション機能を追加して。

初回実装と各修正単位について、必須の品質検証に合格したら
個別にGitのローカルコミットを作成して。

squash、amend、pushは禁止。
```

この呼び出しでは、ローカルコミットを明示的に許可している。プロジェクトの方針による許可も適用できる。Orchestratorは各Subagentを起動し、実装、検証、コミット、独立監査の進行を管理する。

長時間の継続実行が必要な場合は、CodexのGoal機能との併用も検討できる。

---

## 6. スレッドのライフサイクル

モデル選定と同様に重要なのが、各スレッドのコンテキスト管理である。

| Role | ライフサイクル |
|---|---|
| Orchestrator | タスク終了まで維持 |
| Implementer | タスク終了まで維持 |
| Auditor | 監査ごとに新規生成 |
| Repair Planner | タスク終了まで維持 |

### Implementerを維持する理由

Implementerには、過去の実装内容、コードベースの理解、修正経緯を保持させる。

毎回新規スレッドを作成すると、コードベースを再調査するコストが発生するためである。

### Auditorを毎回新規生成する理由

Auditorには、元の要件と事実に基づく検証結果を渡し、現在のリビジョンの累積差分を評価させる。過去の監査結論や修正判断は監査前の入力から除外する。

これはCold ReviewやBlind Reviewに近い考え方である。

監査ごとに新規スレッドを作成することで、過去の誤った判断を引き継ぐリスクを抑制できる。

### Repair Plannerを維持する理由

Repair Plannerには過去の指摘、却下理由、修正方針、修正失敗の履歴を保持させる。

これにより、同じ修正方針を繰り返し提案する問題を抑制できる。

---

## 7. Orchestratorの軽量化

Orchestratorは明確な状態遷移に従う。以下はローカルコミットが許可されている場合の処理フローである。

```text
INITIALIZE
    ↓
IMPLEMENT
    ↓
QUALITY_GATE
    ↓
COMMIT
    ↓
AUDIT ← 一連の修正後に戻る
    ↓
TRIAGE
    ↓
EVALUATE
    ├── 完了条件を満たす → COMPLETE
    ├── 障害や上限により必要な作業を実行できない → BLOCKED
    ├── 追加調査が必要で、調査枠が残っている → INVESTIGATE → TRIAGE
    └── 修正が必要で、上限内で実行できる → REPAIR_PLAN
                          ↓
                    修正単位ごとに実行
                    REPAIR → QUALITY_GATE → COMMIT
                          ↓
                    最後の単位が完了 → AUDIT
```

Orchestratorは修正単位ごとに検証結果を確認してコミットし、次の単位を割り当てる。一連の修正が完了した時点で独立監査を1回行う構成にすると、修正ごとのAuditor起動にかかるコストを抑えながら、修正全体を監査できる。コミットを行わない場合は `COMMIT` を省略し、検証済みの作業ツリーを監査する。解消できない障害があれば、どの段階でも `BLOCKED` とする。

### コミットの粒度

初回実装を1つのコミットにまとめ、以降は論理的な修正単位ごとにコミットする。回帰テストは対応する修正と同じコミットに含める。根本原因を共有する指摘や、別々に適用すると中間状態を検証できない変更は、同じ修正単位にまとめる。

リフレッシュトークンのローテーション機能では、たとえば以下の履歴になる。ハッシュとコミットメッセージは例示である。

```text
* e82c041 fix(auth): prevent concurrent token reuse
|         第2回監査後に競合状態を修正
|
* c13d592 fix(auth): handle expired refresh tokens
|         第1回監査後に有効期限切れの処理を修正
|
* b72a103 fix(auth): invalidate previously issued tokens
|         第1回監査後に発行済みトークンの無効化を修正
|
* a91f240 feat(auth): implement refresh token rotation
|         初回実装
|
* a000001 タスク開始前のHEAD
```

### 独立監査の対象

`BASE_SHA` にはタスクで使用する作業ツリーの開始時点のコミットを記録する。Auditorを起動する前に、その作業ツリーの検証済みリビジョンを `HEAD_SHA` として確定する。以下のコマンドは、記録した作業ツリーのパスを指定して実行する。

```bash
git -C "$TASK_WORKTREE" diff "$BASE_SHA" "$HEAD_SHA"
```

`git diff HEAD~1 HEAD` で取得できるのは直近のコミットの差分であり、タスクのそれ以前の変更は含まれない。Auditorはタスク全体の累積差分を対象に、既存の呼び出し元、依存関係、連携箇所への影響も調べる。監査したハッシュはタスク台帳に残し、最終的な `HEAD` と照合できるようにする。

```text
          累積差分の独立監査
  ┌───────────────────────────────────────┐
BASE ── Initial implementation ── Fix 1 ── HEAD (Fix 2)
                                    └──────┘
                                    直近のコミットの差分
```

### コミットのタイミング

| タイミング | 利点 | 欠点 |
|---|---|---|
| 修正直後 | すべての試行を記録できる | 不具合のある状態もコミットされうる |
| **品質検証の合格後** | 検証済みの状態を単位ごとに記録できる | 独立監査で指摘が出る可能性がある |
| 独立監査の合格後 | 監査済みの状態を記録できる | 途中の修正を追跡しにくい |
| タスク完了時 | 履歴が簡潔になる | 個々の修正を追跡しにくい |

この設計では、品質検証に合格してから独立監査の前にコミットする。プロジェクトの方針が専用の作業ブランチを認め、利用の許可を得ている場合は、最終監査が完了するまでそのブランチにコミットを置く。ローカルコミットは品質検証の通過を記録する。タスクの完了には独立監査とその他の完了条件を満たす必要がある。

---

## 8. Adaptive Reasoningによる最適化

固定のモデル構成から発展させる場合、タスクの進行状況に応じてモデルや推論強度を変更する方式が考えられる。

| 状態 | Model / Effort |
|---|---|
| 初回実装 | Sol / high |
| 初回監査 | Astra / high |
| 通常の修正 | Sol / high |
| 新しい証拠で確認された同一問題の再発 | Astra / high |
| 難しい問題の修正設計 | Astra / xhigh |
| 最終監査 | Astra / xhigh |

通常のタスクには比較的軽量なモデルを使用し、問題が解決できない場合に推論能力を引き上げる。

例えば、以下のようなエスカレーションを定義できる。

```text
Sol / medium
    ↓ 解決失敗
Sol / high
    ↓ 解決失敗
Astra / high
    ↓ 解決失敗
Astra / xhigh
    ↓ 解決失敗
ユーザーに判断を要求
```

モデル設定の異なるCustom Agentを複数用意すれば、Skillから適切なエージェントを選択する構成にできる。

---

## 9. 品質検証と終了条件

AuditorのPASSだけで実装完了と判断してはならない。

以下のような客観的な品質検証を組み合わせる。

- ビルド成功
- 必須テスト成功
- 型チェック成功
- Lint成功
- 重大な未解決指摘が存在しない
- ユーザーの受け入れ基準を満たしている
- 最新の検証済みの状態に対し、タスク全体の独立監査が完了している

コミットを行う場合、最終監査のコミットハッシュは現在の `HEAD` と一致している必要がある。検証結果はそのコミットに対応し、台帳にはタスクの全コミットが記録されていることを確認する。また、既存のユーザー変更を保全し、タスクの変更が未コミットのまま残っていないことを確認する。

また、無限ループを防ぐため、監査回数や同一問題の修正回数に上限を設ける。

初期設定としては以下が考えられる。

| 設定 | 初期値 |
|---|---|
| 最大監査回数 | 5回 |
| 同一指摘の修正試行の上限 | 2回 |
| 同じ懸念に対する追加調査の上限 | 1回 |
| 確認済みで対応が必要なスコープ内のP0/P1指摘 | 修正して検証する |
| 妥当なP2/P3指摘 | 原則として `DEFER` |
| 要件外の改善 | 別タスク化 |
| 上限により必要な作業を実行できない場合 | `BLOCKED` として停止 |

### 修正ループの継続条件

- **P2/P3の指摘。** 延期理由と残留リスクをタスク台帳に記録する。受け入れ基準への違反、今回の変更による具体的な回帰、または許容できないリスクを証拠で示せる場合に限り、`FIX` とする。延期理由が明確な軽微な指摘だけが残り、その他の完了条件をすべて満たしていれば、そのラウンドを `COMPLETE` とする。
- **追加調査。** `INVESTIGATE` とする前に、確認する事実と判定に必要な証拠を明示する。同じ懸念に対する追加調査は1回までとし、調査回数と結果を指摘IDごとに台帳に記録する。調査後も受け入れ可否に影響する不確実性が残る場合は、不足している証拠を記録し、その指摘を `BLOCKED` としてループを停止する。
- **判定済みの指摘。** Repair Plannerは根本原因で過去の指摘と照合する。解決済みなど、すでに判定した指摘を再評価するのは、関連するコード変更、新しい失敗例、または前回の判定を覆す証拠がある場合に限る。その際は同じ指摘IDを使う。表現を変えただけの指摘には前回の判定を引き継ぐ。調査回数と修正回数も同じIDで引き継ぐ。

修正のために次のラウンドが必要になった場合は、その理由と該当する指摘IDを台帳に記録する。ラウンドごとに新しいAuditorが独立監査を行い、最後の変更後の状態を検証する。追加調査後も現在の監査結果と検証結果が有効であれば、新たな証拠を使って同じラウンド内でトリアージを更新する。

---

## 10. この構成の限界

SkillsとSubagentsによるOrchestratorは、プログラムによって厳密に制御されるOrchestratorとは異なる。

Markdownによって実行手順を定義し、LLMにその手順を守らせる宣言的な仕組みである。

そのため、以下の制約がある。

| 項目 | 制約 |
|---|---|
| ループ回数 | 厳密なプログラム制御ではない |
| 終了条件 | LLMが指示を遵守する必要がある |
| 書き込み権限 | 指示だけでは読み取り専用を保証できない |
| コミット方針 | ステージング、コミット、検証の規則はエージェントがSkillの指示を守ることに依存する |
| コンテキスト分離 | 完全な独立性を保証できない |
| 障害復旧 | 独自の永続的な状態管理を持たない |

厳密な制御が必要になった場合は、Codex Hooksによるポリシーの確認や、Codex SDKを使った外部OrchestratorによるGit操作と状態遷移の制御を検討する。

ただし、最初から独自の実行基盤を開発する必要はない。

まずは標準機能で運用し、不足する部分だけを外部化する方が開発工数を抑えられる。

---

## 11. 評価方法

この構成が単一エージェントより優れているかどうかは、実際のタスクを用いて検証する必要がある。

比較対象として以下を用意する。

1. Codex Goalによる通常の実装
2. ImplementerとAuditorによる反復実装
3. Orchestrator、Implementer、Auditor、Repair Plannerによる反復実装

同一のタスクと可能な限り同等の予算を用いて比較する。

評価指標は以下のとおりである。

- 実装成功率
- 独立テストの合格率
- 実装後の残存バグ数
- 監査指摘の誤検知率
- 修正ループ回数
- トークン消費量
- 実行時間
- 人間の介入回数

特に、Repair Plannerを独立させることで、追加の推論コストに見合う品質改善が得られるかを確認することが重要である。

---

## 12. 結論

CodexのSkillsとSubagentsを活用することで、最小限の開発工数でマルチエージェントによる検証駆動型の実装ワークフローを構築できる。

初期構成としては、以下のモデル配分を推奨する。

```yaml
orchestrator:
  model: gpt-6.2-sol
  effort: medium

implementer:
  model: gpt-6.2-sol
  effort: high

auditor:
  model: gpt-6.2-astra
  effort: xhigh

repair_planner:
  model: gpt-6.2-astra
  effort: high
```

重要なのは、すべてのエージェントに最高性能のモデルを割り当てることではない。

**実装者よりも検証者に多くの推論予算を配分し、Orchestratorには自由な判断をさせるよりも、明確なワークフローを守らせる。**

また、実装、監査、修正設計を分離することで、それぞれのエージェントが自身の責務に集中できる。

この設計の本質は、エージェントの数を増やすことではなく、独立した検証と客観的な終了条件を開発プロセスに組み込むことにある。

---

### 推奨するGitの運用設定

| 設定項目 | 推奨方針 |
|---|---|
| コミット担当 | Orchestrator |
| コミットの単位 | 初回実装と各論理修正単位 |
| 修正単位の設計 | Repair Planner |
| コミットのタイミング | 必須の品質検証に合格した後 |
| 回帰テスト | 対応する変更と同じコミットに含める |
| 独立監査の対象 | `BASE_SHA` から `HEAD_SHA` までの累積差分 |
| コミットハッシュ | タスク台帳と最終報告に記録する |
| amendとsquash | 禁止 |
| pushとデプロイ | 別途許可が必要 |
| エージェント構成 | 既存の4役 |

Gitコミットを検証済みのチェックポイントとして扱う。Auditorが評価した状態をハッシュで特定でき、各指摘に対応した論理的な変更を履歴から追跡できる。問題が起きた場合の調査に役立ち、依存関係が許せば特定の修正を個別に取り消せる。

### 補足

本記事のモデル構成は2026年12月時点を想定した設計案であり、実測ベンチマークに基づく最適解ではない。設定ファイルとGitワークフローは設計案であり、実際のCodexセッションでの動作検証は行っていない。

利用可能なモデルID、推論強度、Subagentの権限設定については、使用するCodexのバージョンと契約環境に応じて確認する必要がある。

### 参考資料

- [Codex Subagents](https://developers.openai.com/codex/subagents)
- [Codex Skills](https://developers.openai.com/codex/skills)
- [Codex Configuration Reference](https://developers.openai.com/codex/config-reference)
- [Codex Models](https://developers.openai.com/codex/models)
- [Codex SDK](https://developers.openai.com/codex/sdk)
- [Anthropic — Building effective agents](https://www.anthropic.com/research/building-effective-agents)
