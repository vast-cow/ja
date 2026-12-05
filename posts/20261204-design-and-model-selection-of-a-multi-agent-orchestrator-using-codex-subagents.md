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
| Implementer | 割り当てられた変更と回帰テストの実装 | 可 | 不可 |
| Auditor | タスクの累積差分と影響を受ける挙動の独立監査 | 不可 | 不可 |
| Repair Planner | 監査指摘のトリアージと論理的な修正単位の設計 | 不可 | 不可 |

Orchestratorを親スレッドとし、残りの3つをCodexのSubagentとして起動する。ステージングとコミットはOrchestratorに集約し、Implementerは自身の変更をコミットできる状態かどうかの判定を行わない。

### 処理フロー

1. OrchestratorがGitの状態とコミットの許可を確認し、開始時点の `BASE_SHA` を固定する。プロジェクトが定める中間検証、最終検証、コミットごとの必須チェックを調べる。
2. Implementerが回帰テストを含む論理的な変更を1件実装して編集を止め、差分と影響範囲の根拠を添えて `READY_FOR_VALIDATION` を返す。
3. Orchestratorが差分を確認し、必須のコミット前チェックを実行する。許可に基づいて通常のGitフックを有効にしたままコミットし、台帳に `PENDING` を記録する。影響範囲を算出し直し、対象コミットを中間検証する。コミットを省略する場合は引き渡し時点の作業ツリーを検証する。安全に絞り込めない場合やプロジェクトの指定がある場合は全体検証に切り替える。失敗の証拠を保持し、修正可能なら上限内でImplementerに差し戻す。
4. 中間検証に合格したら、親の会話履歴を引き継がない新しいAuditorに、元の要件、`BASE_SHA` からの累積差分、検証範囲と選定根拠、結果、未実行項目を渡す。Auditorは影響を受ける挙動を監査し、検証の不足や中間段階で全体検証が必要かどうかも報告する。
5. Repair Plannerが指摘と検証の不足をトリアージする。Orchestratorは必要に応じて全体検証に切り替え、必須の修正について順序付きの計画を受け取る。承認済みの修正単位ごとに影響分析と中間検証をやり直し、一連の修正がすべて合格した後に、新しいAuditorへ累積差分を渡す。
6. 完了候補に進んだら、Orchestratorは成果物の確定コミットを固定し、プロジェクトが最終段階で要求するすべてのチェックを実行する。同じSHAの有効な独立監査を利用し、必要なら上限内で新たに監査する。全条件を満たし、最終監査、最終全体検証の合格、成果物の `HEAD` が一致したときに `COMPLETE` とする。最終検証の失敗や成果物の変更があれば修正や再検証を経て証拠を取り直す。解消不能な障害や上限があれば `BLOCKED` とする。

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
- 中間検証の選定と最終全体検証の確認
- 対象差分の確認、コミット前チェックの順守、許可に基づくステージングとコミット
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
- 割り当てられた変更ごとに、回帰テストと差分を揃えて検証に引き渡す

Implementerはコードの読み書きやツール実行を頻繁に行うため、システム全体のトークン消費量に占める割合が大きくなりやすい。

通常の機能実装ではGPT-6.2 Solのhighを使用し、難しいアルゴリズムや大規模な設計変更の場合にはAstraへの切り替えを検討する。

修正方法の検討をRepair Plannerに分離することで、Implementerは具体的な実装作業に集中できる。

### 3.3. Auditor：GPT-6.2 Astra / xhigh

Auditorは検証済みの状態を対象に、タスク全体の累積差分を独立して監査する。既存コードでは、対象機能または今回の変更の影響が及ぶ呼び出し元、依存関係、連携箇所まで調べる。各指摘には、対象機能または変更との具体的な関係を示す。

今回の構成では、特に推論能力を重視するエージェントである。

監査対象には以下が含まれる。

- ユーザー要件の充足
- ロジックの正確性
- エッジケース
- 並行処理の競合状態
- セキュリティ上の問題
- 影響を受ける既存機能の回帰
- テストの妥当性、チェックの選定根拠、網羅できていない範囲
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
description = "Implement and remediate code changes and prepare them for validation."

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

## Prepare for Validation

The orchestrator owns intermediate and final verification and any
required pre-commit checks. Report changed files and symbols, callers,
dependencies, shared paths, suggested checks, and selection evidence.
For bug fixes, capture the failure before the fix and the passing
result after it whenever possible. Report preliminary commands,
target states, exit codes, and known gaps.
Never hide failures through test deletion, weaker assertions,
suppression, or retries without a documented basis.

## Remediate

- Follow the assigned repair unit or validation correction and include the required regression tests.
- Prioritize P0/P1 and acceptance violations.
- Address root causes rather than symptoms.
- Apply the smallest effective fixes.
- Cover each fix with relevant regression tests.
- Report disagreements with evidence before deviating
  from the approved plan.

## Atomic Changes

- Implement only one assigned logical change at a time.
- Keep unrelated fixes in separate changes.
- Include relevant regression tests in the same change.
- Preserve changes from previous commits.
- Stop editing after completing the assigned change and regression tests.
- Return the task-owned diff, including any relevant untracked additions.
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

STATUS: READY_FOR_VALIDATION | BLOCKED

- Logical change summary
- Addressed finding IDs
- Intended commit scope and relevant diff
- Suggested commit message
- Changed files and decisions
- Acceptance criteria coverage
- Regression tests added or updated
- Impact evidence and suggested checks
- Preliminary checks, target states, exit codes, and known gaps or failures
- Before-and-after evidence for fixes or the reason it could not be obtained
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

Use the target features, expected behavior, and acceptance criteria
provided for the full series of work in this audit round. Examine
the entire cumulative task diff against its base, including any
unintended changes. Inspect existing callers, dependencies, and
integrations only as far as the target features or current changes
affect them.

If existing code contributes to a failure in a target feature,
follow that path. Leave unrelated pre-existing bugs outside
reproduction, root-cause investigation, and audit findings.
For refresh token rotation, trace existing callers that allow
token reuse. Unrelated display defects are outside the audit scope.

When given BASE_SHA and HEAD_SHA, inspect the cumulative task
diff and code at those revisions. For an uncommitted review, use
the supplied validated working-tree state and cumulative task diff.
Record the exact reviewed state in the report.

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
- The verification selection rationale, including indirect impact and
  uncovered exceptional paths, boundary values, and races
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
- Specific connection to a target feature, its expected behavior, or a current change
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
Target features, changed files, and affected existing code inspected.

ACCEPTANCE:
Satisfied, violated, or unverified criteria.

FINDINGS:
All actionable findings and material suspected issues,
ordered by priority.

VALIDATION_ASSESSMENT:
Identify the assessed execution scope and target state. Explain whether
the selection rationale and results cover the change and its dependents.
List material gaps and checks left unrun. State whether intermediate
verification must switch to full and why. Report any new evidence that
would invalidate the review.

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

Confirm each finding's connection to a target feature or current
change before investigating its cause. Reject unrelated pre-existing
issues as out of scope and exclude them from repair units and
re-audit triggers.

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

Triage verification gaps under the same priority and disposition
policy. Evaluate the audit's assessment of check selection and request
full intermediate verification when narrower evidence cannot support
the decision. Provide the rationale and any missing evidence.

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
NO_REPAIR_REQUIRED. The Orchestrator evaluates the candidate and
requires final full verification on the definitive commit.

## Dispositions

FIX:
Verified actionable issue requiring remediation.

DEFER:
Valid issue that can wait. Record the deferral reason
and acceptable residual risk.

REJECT:
False positive, invalid finding, or unrelated pre-existing issue.
Provide the evidence for the rejection.

INVESTIGATE:
Specify the facts to confirm and the evidence needed for a
decision before requesting a targeted check. Allow up to two
additional investigations per concern under its existing finding ID.
Provide the count and result of each investigation for the ledger.
If evidence needed for the acceptance decision is still missing after
the first investigation and can reasonably be obtained, request a second.
If material uncertainty about acceptance remains after the second
investigation, or the necessary evidence cannot reasonably be obtained,
identify the missing evidence, mark the finding BLOCKED, and
return BLOCKED as the overall triage status.

ESCALATE:
Requires user authorization, missing information,
or a decision that exceeds the task scope.

Use INVESTIGATE or ESCALATE for material P0/P1 allegations
that still need verification, subject to the investigation limit.

## Repair Planning

Allow up to four repair attempts per root cause. Include corrections
for intermediate or final verification failures in the same count.
Before proposing a repair, check that the ledger shows fewer than
four attempts for the cause and that the follow-up audit fits within
the task limit of five independent audits, including the initial audit.
If either limit prevents required work, return BLOCKED.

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
repair units. Each unit is intended as one logical Git commit when
commits are enabled. A validation failure may require a separate
corrective commit for the same unit.

For each repair unit, specify:

- Repair unit ID
- Associated finding IDs
- Root cause
- Target files and symbols
- Required changes
- Required regression tests
- Intermediate verification requirements, impact, and full-scope triggers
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
- Do not recommend hiding failures by deleting tests, weakening
  assertions, suppressing evidence, or retrying without a documented basis.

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
- Verification gaps, full verification requests, and rationale
- Required user decisions
- Finding IDs and reasons that require another round, for the ledger

STATUS:
REPAIR_REQUIRED | NO_REPAIR_REQUIRED | BLOCKED
"""
```

#### 修正単位の例

リフレッシュトークンのローテーション機能に対する初回監査では、Repair Plannerは次のような修正単位を提示できる。指摘ID、ファイル名、コミットメッセージは例示であり、同じ根本原因を持つF001とF003を1つの修正単位にまとめている。記載したテストは検証範囲を選ぶための材料であり、Orchestratorが修正単位ごとに影響を算出し直す。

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
description: Use only when the user explicitly requests verified-implement in the current request. Implement code through independent validation, critical review, finding triage, and remediation until acceptance criteria are satisfied without unacceptable risk.
---

# Invocation

Run this workflow only when the user invokes $verified-implement
or explicitly asks to use verified-implement in the current request.
A matching task description, a previous invocation, or a standing
project instruction alone does not activate this skill.

# Goal: Correct, Secure, Maintainable Code

Iterate implementation, validation, critical review,
triage, and remediation until acceptance criteria
are met without unacceptable risk.

Prioritize correctness and simplicity.

# Orchestrator Role

The primary agent is the orchestrator, not an implementer.

Delegate work using the following custom subagents:

- implementer: implementation, regression tests, remediation
- auditor: independent critical review
- repair_planner: finding triage and repair planning

The orchestrator owns:
- Original requirements
- Acceptance criteria
- Agent lifecycle
- Workflow state
- Task ledger and finding dispositions
- Git staging and commits
- Required checks and verification evidence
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
- After READY_FOR_VALIDATION, inspect the diff and run any project-required
  pre-commit checks. Commit with normal hooks, then verify the commit in Step 4.
- Include relevant regression tests in the same commit as the change.
- Use the project's commit message conventions.
- Record each commit hash with intermediate verification PENDING, then record
  the execution scope and results.
- Preserve all commits, including those that fail validation.

Never:

- Commit unrelated user changes or stage the whole repository blindly.
- Create empty commits.
- Amend, squash, or rewrite commit history.
- Force push.
- Push or deploy without separate authorization.

Independent review requires an intermediate pass. Completion
requires independent review and final full verification of the
same definitive commit.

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
- For every audit, provide the full task's target features,
  expected behavior, and acceptance criteria derived from the
  original user request. Include the cumulative task diff,
  exact code state, and verification scope, selection rationale,
  results, and checks left unrun.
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
Wait for editing to stop and intermediate verification to pass
before auditing. Step 9 governs overlap with final full verification.

## Waiting for Agents and Checks

While a subagent works, first advance any work that is independent of
its result and does not interfere with the audit target or verification
results. Collect results as completion notifications arrive.

When a required result is still pending and there is no independent work to
advance, use the dedicated subagent wait tool available in the current
Codex session. Normally wait 300–600 seconds per call, using the tool's
documented timeout unit and allowed range. If the maximum is below
300 seconds, use that maximum. Avoid short polling intervals when a
completion notification can end the wait early.

- On completion, collect the subagent's result and record the outcome
  in the ledger.
- If the wait times out, treat the result as pending. If the subagent is
  still working and its result is required, repeat the long wait when
  there is no independent work to advance.
- On abnormal exit, record the cause if known and any missing results.
  Follow the existing recovery procedure for the affected agent.
- If the user interrupts, review the new instructions before
  deciding whether to resume.

If the dedicated tool is unavailable, rely on completion notifications
or wait on the existing session. If neither is available, check at
intervals suited to the expected duration. Skip redundant status checks,
reasoning, routine progress updates, and duplicate wait calls while
the state is unchanged.

For verification commands, wait on the existing process session and
collect the exit code, output, and failure evidence, including command
timeouts.
Record the outcome in the ledger. Follow the independent review and
verification requirements in Steps 4, 5, and 9.

# Workflow Limits

MAX_REVIEW_CYCLES: 5
MAX_SAME_FINDING_REPAIR_ATTEMPTS: 4
MAX_SAME_FINDING_INVESTIGATIONS: 2

The review limit applies to the whole task, including initial,
repeat, and newly required final audits.
Count repair attempts by root cause, including corrections for
validation failures before auditing. If a failure has no finding ID,
track its cause and carry the count forward if an audit later identifies
a finding with the same cause. Keep the count across corrective commits.
A fourth attempt is allowed if the required audit can still take place.
Report BLOCKED if the limits prevent another required attempt.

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

## Discover Verification Methods

Read AGENTS.md, developer documentation, CI workflows, test and
build configuration, and the actual command definitions. Inventory
the project's intermediate and final checks and the checks
required for every commit, including pre-commit checks and hooks.
Identify project-supported impact analysis and selectors, their
coverage, and the full verification commands and prerequisites.
Use only defined commands. Step 4 selects the scope for each unit.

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

If local commits are omitted under the user and project policy,
skip Step 3 and verify the working tree in Step 4. If commits are
required and unavailable, report BLOCKED. Step 9 still requires a
definitive commit that represents the final artifact.

## Task Ledger

Maintain a concise task ledger containing:
- Current iteration
- Current code state
- Invoking and selected checkout state, including the selected path and branch
- BASE_SHA, current HEAD, final reviewed SHA, and final verification SHA
- Commit entries and links to verification executions
- Acceptance criteria status
- Verification executions with stage (intermediate or final), execution
  scope (partial or full), and status (PENDING, PASS, or FAIL)
- Per execution: target SHA or exact working-tree state, impact baseline
  SHA or snapshot, changed and affected scope, selection rationale,
  commands and exit codes, available counts and durations, checks left
  unrun and reasons, and any switch to full verification and its reason
- Audit scope assessments linked to the reviewed state and executions
- Finding IDs, root causes, and dispositions with supporting evidence
- Deferral reasons and residual risk for deferred findings
- Investigation count and results per finding ID, including missing evidence if blocked
- Repair attempts
- Finding IDs and reasons that required each subsequent review cycle
- Residual risks and blockers

Preserve this ledger across context compaction
as far as possible. Keep superseded results at their original
revision. A historical PASS without a stage cannot satisfy
the final verification requirement.

# Step 2: Implement

Spawn the implementer.

Provide:
- Original user request
- Acceptance criteria
- Project scope and constraints
- Selected checkout path, branch, and initial state
- Discovered checks and any mandatory pre-commit checks

Assign the initial implementation and its regression tests as
one logical change. Wait for READY_FOR_VALIDATION and collect
the relevant diff, including any task-owned untracked additions.
Confirm the implementer has stopped editing. For every handoff,
continue to Step 3 when commits are enabled, or directly to Step 4
when they are omitted.

If blocked, determine whether a safe remediation
or investigation is possible.

# Step 3: Commit

When local commits are authorized and the unit changed files:

1. Confirm commit authorization, the selected worktree and branch,
   and the expected parent. Use BASE_SHA for the first commit or
   the latest recorded task commit for later units and corrections.
2. Review the handed-off diff, including relevant untracked
   additions. Confirm it contains only the assigned logical change
   and its regression tests.
3. Stage only the intended changes and inspect the exact candidate.
   Preserve existing staged user changes and exclude them from the
   commit. If the commit cannot be safely isolated, report BLOCKED.
4. Run project-required pre-commit checks on the intended candidate,
   record their results against that snapshot, and resolve failures
   before committing. Use Step 4's scope rules if the project requires
   scope selection before committing. Commit with the project's message
   convention and standard Git hooks enabled.
5. Record the commit hash, parent hash, message, changed files,
   addressed finding IDs, review cycle, and intermediate verification
   PENDING.
   Link a corrective commit to the failed commit when applicable.
6. Verify the resulting commit and working tree. If a hook changes
   content, inspect the actual commit and confirm its scope before
   validation. Verify existing user changes are preserved and no
   unintended task-owned changes remain uncommitted.

If committing or verifying the result fails, retain any commit
already created, investigate, and retry when safe. Report BLOCKED
if the problem remains. Skip this step when there is nothing to commit.

# Step 4: Intermediate Verification

## Select Scope for Each Unit

Recalculate the impact of the initial implementation, each approved
repair unit, and each correction. Compare the candidate with its
recorded impact baseline, normally its parent commit or the
pre-unit working-tree snapshot. Keep BASE_SHA fixed for cumulative
review. Include earlier changes when assessing interactions and any
gaps carried forward.

Use the project's supported impact analysis first. Check that its
recommendation covers the actual diff and indirect dependencies.
When there is no project mechanism, inspect changed files and
symbols, callers, dependents, integrations, and the existing tests.
Use reliable impact evidence when narrowing checks for shared files.
Check ripple effects for changes to authentication, persistence,
communication, shared state, dependencies, and build or test
infrastructure.

Select relevant type checks, static analysis, new or modified tests,
affected regression tests, and provided smoke tests. If tests are
function-specific, include the changed functions and their affected
dependents. Always include checks mandated for each unit or commit
at the point the project requires them.

Switch to full verification if impact cannot be determined reliably,
effects are unexplained, the Auditor or triage requests it, or the
project specifies it. Use full verification when the project only
provides full checks. Commands such as verify:partial and verify:full
are examples and apply only when the project defines them. Record a
full run here with stage intermediate and execution scope full.

## Execute and Record

Run the selected checks on the exact commit or, if commits are
omitted, the handoff snapshot including task-owned staged, unstaged,
and untracked changes. If unrelated changes affect committed checks,
use an authorized isolated snapshot of the commit. If no change was
needed, verify the current revision.

For a bug fix, pair evidence of the failure before the fix with the
passing result after the fix whenever possible. Use the same
reproduction or regression test and record both target states and
results. Record the reason when a pair cannot be obtained.

Use the execution fields from Step 1. If extra evidence is needed
for a new or changed scope, append an execution for that scope.
Mark PASS only after every check required for the execution passes. Record failed or unavailable
required checks as FAIL with evidence. Record why checks were left
unrun, including deliberate narrowing. Use evidence to identify
pre-existing failures.

Keep failed commits and results. If the failure can be corrected,
count an attempt for that root cause and repeat Steps 2–4 for the
same unit, reusing the Implementer and skipping Step 3 only when
applicable. Report BLOCKED when a mandatory check cannot pass
within the limits. Advance to the next unit or to independent
review only after intermediate verification passes.

# Step 5: Independent Review

Confirm that each unit passed intermediate verification after any
corrections. Identify the exact verified review state before
spawning the auditor.
If MAX_REVIEW_CYCLES audits have already been run, report BLOCKED
when another audit is required. Otherwise, increment the review
cycle counter and proceed with the audit.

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
Capture that validated revision as HEAD_SHA. Collect the entire
cumulative task diff from BASE_SHA to HEAD_SHA.

When reviewing without commits, record the exact validated
working-tree state. Collect the cumulative task diff from the
checkout's initial state, including staged, unstaged, and
untracked task changes. Exclude unrelated pre-existing changes
using the recorded initial state.

## Review Input

For every initial audit and re-audit, derive a self-contained
description of the full task from the original user requirements.
Provide:

- Target features for the full series of changes and their expected behavior
- Acceptance criteria and relevant scope constraints
- Selected worktree path, branch, initial state, and BASE_SHA
- Exact validated state and full cumulative task diff
- Intermediate verification scope, impact baseline and selection rationale,
  commands and results, and checks left unrun with reasons
- Final verification evidence for the same state when already available

The rationale describes check selection and coverage. Keep the input
factual and independent of implementation advocacy.

Do not provide:
- Implementer's conversation history
- Implementation justifications
- Implementer's self-assessment
- Previous audit findings or conclusions
- Repair planner decisions
- The task ledger or annotated repair history

Require review of the entire cumulative task diff and the
existing code specifically affected by the target features or
current changes. Require each finding to identify that connection.
Exclude unrelated pre-existing bugs from reproduction and
root-cause investigation.

Wait for the auditor to finish.

Collect and record:
- Agent identifier
- History inheritance mode used
- Reviewed code state
- Review scope
- Verification scope assessment, including the selection rationale,
  gaps in exceptional paths, boundary values, and races, and whether
  full intermediate verification is required before proceeding
- Verdict
- Findings
- Acceptance violations
- Review limitations
- Residual risks

Do not silently substitute self-review
if independent review is unavailable.

Close the completed auditor.

# Step 6: Triage

Use the connection to a target feature or current change to
determine whether a finding belongs in the task. Exclude unrelated
pre-existing bugs from investigation, repair plans, and reasons
to start a re-audit.

When findings or verification gaps exist, delegate triage
to the repair_planner. Apply the existing priority and disposition
policy to verification findings. Include the Auditor's assessment
of the selected checks and any request for full verification.

Provide:
- Target features, expected behavior, scope, and acceptance criteria
- Current code state
- Audit findings and their connection to the task
- Verification evidence and audit scope assessment
- Review cycles used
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
evidence needed for a decision. Allow up to two additional
investigations per concern. Record the count and result of each
investigation in the ledger under the finding ID. If evidence
needed for the acceptance decision is still missing after the
first investigation and can reasonably be obtained, run a second.
If material uncertainty about acceptance remains after the second
investigation, or the necessary evidence cannot reasonably be
obtained, record the missing evidence and mark the finding BLOCKED.

# Step 7: Evaluate

- If a finding is BLOCKED or a mandatory condition cannot be met,
  report BLOCKED.
- If targeted investigation is pending, run it within the limit and
  return to Step 6 with evidence. Reuse a still-valid audit of the
  unchanged state.
- If the Auditor or triage calls for full intermediate verification,
  record the reason and target. If the request is about the result of
  a mandatory fix, apply it in Step 4 for that repair unit. Otherwise,
  run full checks in Step 4 on the current state. After they pass, send
  the new evidence to Step 6 if the audit remains valid, or to a fresh
  Auditor in Step 5 if the evidence invalidates the review. Record
  when the request is satisfied.
- If mandatory fixes remain, confirm room for the repairs and a
  fresh audit within the limits. Record finding IDs and reasons for
  re-audit, obtain the ordered repair plan, then proceed to Step 8.
- If acceptance criteria and the disposition policy are satisfied
  and no mandatory fixes or investigations remain, proceed to Step 9.
  This is a completion candidate, including when justified minor
  deferrals remain.

# Step 8: Remediate

Execute approved repair units sequentially, respecting
dependencies and keeping interdependent changes together.

Prioritize:
1. P0
2. P1
3. Acceptance violations and unacceptable risks
4. Selected P2/P3 findings

For each repair unit:

1. Confirm that each root cause in the current unit has a repair
   attempt left and record one attempt for each cause. Send only
   the current unit to the implementer.
2. Wait for READY_FOR_VALIDATION and collect the unit's diff,
   including regression tests.
3. Execute Step 3: Commit when enabled.
4. Execute Step 4: Intermediate Verification. Finish any corrections for
   this unit before moving on.
5. Record the changes, addressed finding IDs, repair attempts,
   verification evidence, remaining issues, and commit hashes
   when available.
6. Assign the next repair unit once the required checks pass.

After all approved repair units have been implemented and
validated, return to Step 5 for one independent review of the
cumulative task diff. With commits enabled, review BASE_SHA
through the validated HEAD.

Keep old evidence in the ledger. A change to the candidate requires
new intermediate verification and a fresh independent audit before
that candidate can complete. Report BLOCKED when a required repair
is infeasible or attempts yield no meaningful progress.

# Step 9: Final Full Verification

Pin the definitive artifact commit and check it against HEAD in the
selected worktree and branch. Account for staged, unstaged, and
untracked artifact changes. If those changes remain and a definitive
commit cannot be prepared under the applicable Git policy, report
BLOCKED. Existing unrelated user changes must be preserved and
excluded from the evidence.

Use a valid independent audit of the same commit when available.
Otherwise use or obtain an intermediate pass for that commit in
Step 4, then run Steps 5–6 within the audit limit. If a new final
audit is needed, run it before final full verification by default.
They may run in parallel only after intermediate verification passes,
with the same pinned commit and no conflicts over the work area,
generated artifacts, or shared resources. Collect both results
and finish triage. Return to Step 7 if the audit or triage identifies
more required work. Apply the Completion Criteria once that work
is resolved.

Lift the intermediate narrowing. Run all project-required tests,
type checks, static analysis, builds, and other final checks on that
commit. Record a separate execution with stage final and scope full,
even if Step 4 ran the full checks. Record missing, unimplemented,
failed, or unavailable mandatory checks and their evidence.

If a mandatory check fails, preserve the evidence and determine
the cause. Route fixable issues through triage and approved repair
units within the workflow limits. Recalculate impact, re-audit the
cumulative diff, and run final full verification on the fixed
commit. If HEAD or the artifact changes, retain the old records
and return to intermediate verification, independent audit, and
final full verification for the new definitive commit. Report BLOCKED when required checks, repairs,
or an independent audit cannot be completed within the limits.

# Completion Criteria

Recheck the selected branch, HEAD, and artifact changes after the
audit and full verification finish. Declare COMPLETE only in Step 9,
when ALL conditions hold:

1. Features and acceptance criteria are satisfied.
2. No verified actionable in-scope P0/P1, acceptance violation,
   unacceptable risk, or required in-scope regression fix remains.
3. Each P2/P3 is resolved, deferred, or rejected with supporting
   evidence. Every deferral has an acceptable residual risk.
4. Fixes have verification evidence and no material unresolved
   uncertainty prevents safe acceptance.
5. A valid final audit of the definitive commit covers the
   cumulative diff and affected behavior after the last artifact
   change. A fresh Auditor with parent history inheritance disabled
   conducted it, and triage resolved all mandatory audit findings.
6. Mandatory verification is implemented and has passed, including
   a recorded stage final, scope full, status PASS execution.
7. The final reviewed SHA, final full verification target SHA, and
   artifact HEAD in the selected worktree and branch are identical.
8. All intended changes are committed and recorded. No artifact
   changes remain staged, unstaged, or untracked. Existing user
   changes are preserved.

Intermediate passes, including full runs, and audit verdicts are
inputs to this decision. If a mandatory condition remains unmet
after authorized remedies within the limits, declare BLOCKED.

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
- Intermediate and final execution scopes and target states
- Checks run, exit codes, counts and durations when available
- Checks left unrun and reasons, including any switch to full
- Final full verification status and target SHA

## Independent Review
- Review cycles
- Final reviewed code state
- Review scope, verification scope assessment, gaps, and limitations
- Findings and dispositions

## Commit History

- BASE_SHA, current HEAD, and final reviewed commit when applicable
- Commit hashes, messages, review cycles, validation results, and linked finding IDs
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
- Never hide failures by deleting tests, relaxing assertions,
  suppressing evidence, or retrying without a documented basis.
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

台帳では各コミットを指摘と検証の実行記録に関連付ける。新しいコミットの検証状態は `PENDING` から始まる。以下はStep 4で有効期限の修正に対する検証範囲を選定し、チェックを実行する前の記録である。

```yaml
sha: c13d592
validation: PENDING
verification:
  - id: V03
    target_sha: c13d592
    impact_baseline_sha: b72a103
    stage: intermediate
    scope: partial
    changed: [expiration predicate, expiration tests]
    impact: [refresh validation, session renewal]
    rationale: The refresh validator and its renewal caller share the auth suite
    status: PENDING
```

コミットごとの `validation` は中間検証の要約である。実行記録には段階と範囲、および `PASS` または `FAIL` を記載する。段階を記録していない過去の `PASS` から最終検証の合格を推定することはできない。この例では、プロジェクトが認証と影響を受けるセッション更新の呼び出し元を調べる `verify:partial` と、テスト、型チェック、静的解析、ビルドを実行する `verify:full` を定義している。コマンド、件数、所要時間は例示である。

サイクル0は初回監査の前を指す。サイクル1には2件の修正単位がある。V03は有効期限の境界値での失敗を、V04は同じテストの選定で追加修正コミットが合格したことを記録する。次の監査後にサイクル2へ進む。V05は中間段階のまま全体検証に切り替えた記録である。V06は別途実行した最終全体検証の合格を示し、`final_review` と成果物の `HEAD` と同じ `e82c041` を指す。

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
    verification: [V01]

  - sha: b72a103
    parent_sha: a91f240
    type: repair
    review_cycle: 1
    message: "fix(auth): invalidate previously issued tokens"
    files: [auth/refresh, tests/auth/refresh]
    findings: [F001, F003]
    validation: PASS
    verification: [V02]

  - sha: c13d592
    parent_sha: b72a103
    type: repair
    review_cycle: 1
    message: "fix(auth): handle expired refresh tokens"
    files: [auth/refresh, tests/auth/refresh]
    findings: [F002]
    validation: FAIL
    verification: [V03]

  - sha: d47b8a6
    parent_sha: c13d592
    type: validation_correction
    corrects_sha: c13d592
    review_cycle: 1
    message: "fix(auth): reject tokens at the expiration boundary"
    files: [auth/refresh, tests/auth/refresh]
    findings: [F002]
    validation: PASS
    verification: [V04]

  - sha: e82c041
    parent_sha: d47b8a6
    type: repair
    review_cycle: 2
    message: "fix(auth): prevent concurrent token reuse"
    files: [auth/refresh, tests/auth/refresh]
    findings: [F004]
    validation: PASS
    verification: [V05, V06]

verification:
  - id: V01
    target_sha: a91f240
    impact_baseline_sha: a000001
    stage: intermediate
    scope: partial
    changed: [token rotation, rotation tests]
    impact: [refresh endpoint, session renewal]
    rationale: Project impact analysis selects auth and its session renewal caller
    commands:
      - run: npm run verify:partial -- auth
        exit_code: 0
        tests: {passed: 42, failed: 0}
        duration_seconds: 14
    unrun: [Broader tests and build deferred to final verification]
    status: PASS

  - id: V02
    target_sha: b72a103
    impact_baseline_sha: a91f240
    stage: intermediate
    scope: partial
    changed: [token invalidation, invalidation tests]
    impact: [token store, refresh endpoint, session renewal]
    rationale: Store dependents are enumerated by project impact analysis
    commands:
      - run: npm run verify:partial -- auth
        exit_code: 0
        tests: {passed: 43, failed: 0}
        duration_seconds: 15
    unrun: [Broader tests and build deferred to final verification]
    status: PASS

  - id: V03
    target_sha: c13d592
    impact_baseline_sha: b72a103
    stage: intermediate
    scope: partial
    changed: [expiration predicate, expiration tests]
    impact: [refresh validation, session renewal]
    rationale: The refresh validator and its renewal caller share the auth suite
    commands:
      - run: npm run verify:partial -- auth
        exit_code: 1
        tests: {passed: 44, failed: 1}
        duration_seconds: 16
    failure: A token at the exact expiration boundary is accepted
    unrun: [Broader tests and build deferred to final verification]
    status: FAIL

  - id: V04
    target_sha: d47b8a6
    impact_baseline_sha: c13d592
    stage: intermediate
    scope: partial
    changed: [expiration boundary comparison]
    impact: [refresh validation, session renewal]
    rationale: The changed comparison has the same validator and caller coverage
    reproduces_failure_at: V03
    commands:
      - run: npm run verify:partial -- auth
        exit_code: 0
        tests: {passed: 45, failed: 0}
        duration_seconds: 16
    unrun: [Broader tests and build deferred to final verification]
    status: PASS

  - id: V05
    target_sha: e82c041
    impact_baseline_sha: d47b8a6
    stage: intermediate
    scope: full
    changed: [atomic token consumption, concurrency regression test]
    impact: [token store, refresh endpoint, concurrent session renewal]
    rationale: Triage requests full checks for concurrent use of shared persisted state
    switch_reason: Impact analysis cannot bound indirect shared-store effects
    commands:
      - run: npm run verify:full
        exit_code: 0
        tests: {passed: 281, failed: 0}
        duration_seconds: 93
    unrun: []
    status: PASS

  - id: V06
    target_sha: e82c041
    impact_baseline_sha: a000001
    stage: final
    scope: full
    changed: [rotation, invalidation, expiration, atomic consumption, regression tests]
    impact: [all project-required checks]
    rationale: Lift narrowing on the definitive artifact commit
    commands:
      - run: npm run verify:full
        exit_code: 0
        tests: {passed: 281, failed: 0}
        duration_seconds: 91
    unrun: []
    status: PASS

reviews:
  - cycle: 1
    base_sha: a000001
    reviewed_sha: a91f240
    verification: [V01]
    scope_assessment: Auth selection is justified but invalidation and expiration coverage is insufficient
    findings: [F001, F002, F003]
    verdict: CHANGES_REQUIRED
  - cycle: 2
    base_sha: a000001
    reviewed_sha: d47b8a6
    verification: [V01, V02, V03, V04]
    scope_assessment: Boundary failure verified by V03 and V04. Concurrent reuse remains uncovered.
    full_intermediate_requested_for: F004 repair
    findings: [F004]
    verdict: CHANGES_REQUIRED

finding_attempts:
  F001: {repair_attempts: 1, investigations: 0, disposition: FIX, resolved_by: V02}
  F002: {repair_attempts: 2, investigations: 0, disposition: FIX, resolved_by: V04}
  F003: {same_root_cause_as: F001, disposition: FIX, resolved_by: V02}
  F004: {repair_attempts: 1, investigations: 0, disposition: FIX, resolved_by: V05}

final_review:
  cycle: 3
  base_sha: a000001
  reviewed_sha: e82c041
  history_inheritance: none
  verification: [V05]
  scope_assessment: Full intermediate checks cover the shared store and the audit verifies boundary and concurrent behavior
  full_intermediate_requested: false
  verdict: PASS

completion:
  head_sha: e82c041
  final_verification: V06
  status: COMPLETE
```

### 5.6. 使用方法

Codexを起動し、以下のようにSkillを呼び出す。

```text
$verified-implement

ユーザー認証にリフレッシュトークンのローテーション機能を
追加して。更新が成功したら新しいトークンを発行し、使用済みの
トークンを無効化して。有効期限切れのトークンは拒否し、
同じトークンを使う同時リクエストは最大1件だけ成功させて。

初回実装と各修正単位の実装が完了したら、必須のコミット前
チェックを済ませ、通常のGitフックを有効にしてローカル
コミットを作成して。監査前に影響に応じて中間検証を行い、
要求されている場合や影響範囲を特定できない場合は全体検証を
実行して。検証に失敗したコミットは履歴に残し、上限内で
追加修正をコミットして。完了前に最終全体検証を実行し、
合格したSHAが最終監査とHEADに一致することを確かめて。

squash、amend、pushは禁止。
```

この呼び出しでは、ローカルコミットを明示的に許可している。プロジェクトの方針による許可も適用できる。Orchestratorは各Subagentを起動し、実装、コミット、検証、独立監査の進行を管理する。コミットを省略する場合は、呼び出し時に明示する。その場合は、Implementerの各引き渡し時点の作業ツリーをOrchestratorが検証する。その状態が成果物として残り、確定コミットで特定できない場合は `BLOCKED` とする。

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

新しいAuditorには親の会話履歴を引き継がせず、毎回、元の要件を渡す。現在の状態に対応する累積差分、検証範囲と選定根拠、結果、未実行項目を添える。Auditorは選定根拠と網羅範囲も独立して評価する。過去の監査結論や修正判断は監査前の入力から除外する。

これはCold ReviewやBlind Reviewに近い考え方である。

監査ごとに新規スレッドを作成することで、過去の誤った判断を引き継ぐリスクを抑制できる。

### Repair Plannerを維持する理由

Repair Plannerには過去の指摘、却下理由、修正方針、修正失敗の履歴を保持させる。

これにより、同じ修正方針を繰り返し提案する問題を抑制できる。

### サブエージェントの待機

サブエージェントの作業中、Orchestratorは、その結果に依存せず、監査対象や検証結果にも干渉しない作業を先に進める。その間に完了通知が届いたら、該当するサブエージェントの結果を回収して台帳に記録する。

並行して進められる作業がなく、結果が必要な場合は、利用中のCodexが提供するサブエージェント専用の待機ツールを使う。1回の待機は原則300〜600秒とし、引数の単位と許容範囲はツールの仕様に従う。上限が300秒未満ならその上限を使う。完了通知で待機が早期に解除される場合は、短周期のポーリングを避ける。

待機がタイムアウトしたら結果を未確定として扱う。サブエージェントが作業を継続していて結果が必要なら、独立した作業を進められるか確認し、必要に応じて長時間待機を繰り返す。異常終了時は、判明した原因と未取得の結果を記録し、既存の復旧手順に従う。ユーザーが中断した場合は、新しい指示を確認してから継続を判断する。

専用ツールが使えない場合は、完了通知か既存セッションの待機機能を使う。どちらも使えない場合に限り、予想所要時間に応じた間隔で状態を確認する。状態に変化がない間は、重複する状態確認や待機呼び出し、同じ状況についての再推論、定型的な進捗報告を省く。

検証コマンドの終了コード、出力、失敗の証拠は既存のプロセスセッションから回収し、台帳に記録する。独立監査と最終全体検証は、掲載Skillの手順に従って結果を回収し、終了条件を確認する。

---

## 7. Orchestratorの軽量化

Orchestratorは明確な状態遷移に従う。以下はローカルコミットが許可されている場合の処理フローである。

```text
INITIALIZE → IMPLEMENT → READY_FOR_VALIDATION
    → 必須のコミット前チェック → COMMIT（PENDING、通常のGitフック）
    → INTERMEDIATE_VERIFY（partialまたはfull）
        ├── FAIL、上限内で修正可能 → 同じ単位を修正 → 再引き渡し・再検証
        ├── FAIL、解消不能 → BLOCKED
        ├── PASS、承認済みの単位が残る → 次の単位を修正 → 引き渡し・検証
        └── PASS、最後の単位まで完了 → AUDIT（累積差分）→ TRIAGE → EVALUATE

EVALUATE
    ├── 障害や上限で続行不能 → BLOCKED
    ├── 追加調査 → INVESTIGATE → TRIAGE
    ├── 現在の状態で全体検証が必要 → INTERMEDIATE_VERIFY（full）
    │   └── PASS → 監査が有効ならTRIAGE、再監査が必要ならAUDIT → TRIAGE
    ├── 必須の修正が残る → REPAIR_PLAN → 次の単位を修正し、必要な範囲で検証
    └── 完了候補 → 最終コミットを固定
          ├── 成果物を確定コミットで特定できない → BLOCKED
          └── FINAL_FULL_VERIFYと同じSHAの有効な独立監査
                ├── 必須チェックに失敗 → TRIAGE → 修正して再検証、またはBLOCKED
                ├── 成果物のSHAが変わる → INTERMEDIATE_VERIFY → AUDIT → 最終全体検証
                ├── 上限内に必須の証拠が揃わない → BLOCKED
                └── 最終全体検証PASS・有効な監査とトリアージ・成果物のHEADが一致
                    かつ全完了条件を充足 → COMPLETE
```

中間段階で全体検証を実行しても、段階は中間のまま記録する。コミットを省略する場合の中間検証は、引き渡し時点の作業ツリーを対象とする。最終段階では確定コミットが必要になる。同じSHAの有効な独立監査を再利用し、必要な場合は中間検証の合格後に新しい監査を行う。最終監査と最終全体検証を並行できるのは、同じSHAに固定し、作業領域、生成物、共有リソースの競合を避けられる場合に限る。最終検証が失敗した場合はトリアージに戻り、修正できる場合は修正後のSHAで中間検証、累積差分の監査、最終全体検証をやり直す。

### コミットの粒度

初回実装を1つのコミットにまとめ、以降は論理的な修正単位ごとにコミットする。検証に失敗した場合はそのコミットを残し、同じ単位への追加修正を試行上限内で別のコミットとして記録する。回帰テストは対応する修正と同じコミットに含める。根本原因を共有する指摘や、別々に適用すると中間状態を検証できない変更は、同じ修正単位にまとめる。

リフレッシュトークンのローテーション機能では、たとえば以下の履歴になる。ハッシュとコミットメッセージは例示である。

```text
* e82c041 fix(auth): prevent concurrent token reuse
|         第2回監査後に競合状態を修正
|
* d47b8a6 fix(auth): reject tokens at the expiration boundary
|         検証失敗後の追加修正
|
* c13d592 fix(auth): handle expired refresh tokens
|         第1回監査後に有効期限切れの処理を修正したが検証に失敗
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

`BASE_SHA` にはタスクで使用する作業ツリーの開始時点のコミットを記録する。コミットを使う場合は、Auditorを起動する前に検証済みリビジョンを `HEAD_SHA` として確定する。以下のコマンドは、記録した作業ツリーのパスを指定して実行する。

```bash
git -C "$TASK_WORKTREE" diff "$BASE_SHA" "$HEAD_SHA"
```

`git diff HEAD~1 HEAD` で取得できるのは直近のコミットの差分であり、タスクのそれ以前の変更は含まれない。コミットを省略する場合は、作業ツリーの開始時点から検証済みの状態までのタスク全体の差分を集める。タスクで追加した未追跡ファイルも含める。監査した状態はタスク台帳に記録し、コミットを使った場合は最終的な `HEAD` とハッシュを照合できるようにする。

Auditorは累積差分の全体を監査する。既存コードでは対象機能や今回の変更の影響が及ぶ経路まで追い、指摘ごとにその関係を明示する。たとえば、ローテーション後のトークンを再利用できてしまう既存の呼び出し元は調査の対象になる。トークン処理と無関係な表示の不具合は対象外とする。無関係な既存不具合は再現や根本原因の調査から除外し、修正計画や再監査のきっかけにも使わない。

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
| **実装完了後、必須のコミット前チェックを済ませた後** | 変更ごとに検証対象のリビジョンを特定できる | 検証に失敗したリビジョンが履歴に残り、追加修正が必要になる場合がある |
| 品質検証の合格後 | 事前チェックに合格した状態だけを記録できる | 検証結果が作成されたコミットに対応することを確認する必要がある |
| 独立監査の合格後 | 監査済みの状態を記録できる | 途中の修正を追跡しにくい |
| タスク完了時 | 履歴が簡潔になる | 個々の修正を追跡しにくい |

Orchestratorは必須のコミット前チェックを済ませ、通常のGitフックを有効にしてコミットした後、作成されたリビジョンを検証する。プロジェクトが専用ブランチの使用を認め、必要な許可を得ている場合は、最終全体検証までそのブランチで作業する。完了判定には、最終全体検証と監査のSHAが成果物の `HEAD` に一致することが必要になる。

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

各修正単位は中間検証の合格後に次の単位へ進め、最後の単位が合格すれば監査に進む。Auditorは累積差分と影響を受ける挙動に加え、チェックの選定根拠と例外系、境界値、競合などの検証の不足を確認する。トリアージで中間段階の全体検証を求めることもある。失敗の証拠を残し、原因を解消する。テストの削除、アサーションの緩和、根拠のない再試行で失敗を隠してはならない。

完了には、受け入れ基準の充足、根拠のある指摘の処置、必須修正が有効であることの証拠が必要になる。最終全体検証では、プロジェクトが要求するテスト、型チェック、静的解析、ビルド、その他のチェックをすべて実行する。必須チェックが未実装、未実行、または失敗している場合は、許可された範囲で修正を進めるか `BLOCKED` とする。最終監査と、段階が `final`、範囲が `full`、結果が `PASS` の実行記録は、成果物の `HEAD` と同じSHAを指す必要がある。タスクの全コミットを台帳に記録し、成果物に未コミットの変更が残っていないことを確かめる。無関係な既存のユーザー変更は保全する。

無限ループを防ぐため、独立監査、修正試行、追加調査の回数に上限を設ける。

初期設定としては以下が考えられる。

| 設定 | 初期値 |
|---|---|
| タスク全体の独立監査の上限（初回監査を含む） | 5回 |
| 同じ根本原因に対する修正試行の上限 | 4回 |
| 同じ懸念に対する追加調査の上限 | 2回 |
| 確認済みで対応が必要なスコープ内のP0/P1指摘 | 修正して検証する |
| 妥当なP2/P3指摘 | 原則として `DEFER` |
| 要件外の改善 | 別タスク化 |
| 上限により必要な作業を実行できない場合 | `BLOCKED` として停止 |

### 修正ループの継続条件

- **P2/P3の指摘。** 延期理由と残留リスクをタスク台帳に記録する。受け入れ基準への違反、今回の変更による具体的な回帰、または許容できないリスクを証拠で示せる場合に限り、`FIX` とする。根拠のある延期を記録した軽微な指摘だけが残り、その他の候補条件を満たした場合は最終検証に進む。
- **修正試行。** 中間検証や最終全体検証の失敗に対する修正も含め、同じ根本原因に対する試行を合算する。タスク全体の上限内で必要な監査を実施できる場合は、4回目の修正まで行える。5回目が必要になった場合は `BLOCKED` として停止する。
- **追加調査。** `INVESTIGATE` とする前に、確認する事実と判定に必要な証拠を明示する。同じ懸念に対する追加調査は2回までとし、調査のたびに回数と結果を指摘IDごとに台帳に記録する。1回目の調査後も受け入れ判定に必要な証拠が不足しており、入手が見込める場合は、2回目の調査を行う。2回目の調査後も受け入れ可否に影響する不確実性が残る場合や、必要な証拠の入手が見込めない場合は、不足している証拠を記録し、その指摘を `BLOCKED` としてループを停止する。
- **判定済みの指摘。** Repair Plannerは根本原因で過去の指摘と照合する。解決済みなど、すでに判定した指摘を再評価するのは、関連するコード変更、新しい失敗例、または前回の判定を覆す証拠がある場合に限る。その際は同じ指摘IDを使う。表現を変えただけの指摘には前回の判定を引き継ぐ。調査回数と修正回数も同じIDで引き継ぐ。

対象機能や今回の変更に関係する修正のために次のラウンドが必要になった場合は、その理由と該当する指摘IDを台帳に記録する。監査サイクルごとに新しいAuditorが独立監査を行う。最終検証後にSHAが変わった場合は、古い証拠を元のSHAに残し、新しいSHAで累積差分を再監査して最終全体検証をやり直す。追加調査で証拠だけが増え、現在の監査結果が有効であれば、同じラウンド内でトリアージを更新する。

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
- 中間の部分検証、中間の全体検証、最終全体検証の実行回数
- サブエージェント専用の待機ツールの呼び出し回数
- 検証やエージェントのセッションごとの手動の状態確認回数
- トークン消費量
- 実行時間
- 人間の介入回数

ワークフローの効率を比較するときは、タスク、独立監査の条件、必須の検証項目を揃える。例の台帳では、従来どおり各単位で全体検証を行うと5回になる。段階的な検証では部分検証4回、中間の全体検証1回、最終全体検証1回となり、全体検証は5回から2回になる。コミットごとの必須条件や影響範囲の不確かさによって回数は増える。

専用の待機ツールを呼び出した回数と、ツールによる待機や通知で結果を受け取れず手動で状態を確認した回数を、それぞれ記録する。待機の呼び出し回数、手動の状態確認回数、所要時間、トークン消費量の削減は、実測できた範囲で報告する。

Repair Plannerを独立させた場合に、追加の推論コストに見合う品質改善が得られるかも測る。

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

中間段階では影響に応じたチェックで結果を返し、最後に成果物の確定コミットを全体検証する。独立監査、最終全体検証の合格、成果物の `HEAD` が同じSHAを指すことで完了を判定できる。

---

### 推奨するGitの運用設定

| 設定項目 | 推奨方針 |
|---|---|
| コミット担当 | Orchestrator |
| コミットの単位 | 初回実装と各論理修正単位 |
| 修正単位の設計 | Repair Planner |
| コミットのタイミング | `READY_FOR_VALIDATION` 後に差分と必須のコミット前チェックを確認し、通常のGitフックを有効にして実行 |
| 中間検証 | 単位ごとに影響を算出し、コミットまたは引き渡し時点の作業ツリーを検証。必須の場合や安全に絞れない場合は全体検証を実行 |
| 最終全体検証 | 確定コミットを対象にすべての必須チェックを実行し、合格したSHAを監査のSHAおよび `HEAD` と照合 |
| 検証失敗時 | 失敗したコミットを履歴に残し、試行上限内で追加修正をコミット |
| 回帰テスト | 対応する変更と同じコミットに含める |
| 独立監査の対象 | 検証済みの状態までのタスク全体の累積差分と、対象機能や今回の変更の影響を受ける既存コード |
| コミットハッシュ | タスク台帳と最終報告に記録する |
| amendとsquash | 禁止 |
| pushとデプロイ | 別途許可が必要 |
| エージェント構成 | 既存の4役 |

台帳でGitコミットごとの検証結果を確認できる。Auditorが評価した状態をハッシュで特定し、各指摘に対応した論理的な変更を履歴から追跡できる。問題が起きた場合の調査に役立ち、依存関係が許せば特定の修正を個別に取り消せる。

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
