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

| エージェント | 責務 |
|---|---|
| Orchestrator | 全体の進行管理・終了判定 |
| Implementer | コードの実装・修正 |
| Auditor | 実装結果の独立監査 |
| Repair Planner | 監査指摘の評価・修正方針の策定 |

Orchestratorを親スレッドとし、残りの3つをCodexのSubagentとして起動する。

### 処理フロー

1. ユーザーがOrchestratorに実装指示を与える。
2. OrchestratorがImplementerを起動する。
3. Implementerがコードを実装する。
4. テスト・ビルドなどの品質検証を実行する。
5. Auditorが実装結果を独立監査する。
6. 問題があればRepair Plannerが指摘の妥当性と修正方法を検討する。
7. Implementerが修正する。
8. 品質検証と独立監査を再実行する。
9. 完了条件を満たすまで反復する。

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
- 品質検証の実行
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
- Repair Plannerが策定した修正計画の実行

Implementerはコードの読み書きやツール実行を頻繁に行うため、システム全体のトークン消費量に占める割合が大きくなりやすい。

通常の機能実装ではGPT-6.2 Solのhighを使用し、難しいアルゴリズムや大規模な設計変更の場合にはAstraへの切り替えを検討する。

修正方法の検討をRepair Plannerに分離することで、Implementerは具体的な実装作業に集中できる。

### 3.3. Auditor：GPT-6.2 Astra / xhigh

Auditorは実装結果を独立した視点から監査する。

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
| ACCEPT | 指摘が妥当であり修正が必要 |
| REJECT | 指摘が誤っている、または根拠が不足 |
| DEFER | 妥当だが今回の実装範囲外 |
| INVESTIGATE | 追加検証が必要 |
| ESCALATE | ユーザーの判断が必要 |

採用した指摘については、根本原因、修正対象、具体的な修正方法、副作用、必要なテストを検討する。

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
```

親スレッドをOrchestratorとして使用する。

この設定は通常のCodexセッションにも影響するため、Orchestrator専用の実行時設定として指定する方法も検討できる。

### 5.2. Implementerの設定

`~/.codex/agents/implementer.toml`

```toml
name = "implementer"
description = "ユーザー要件と修正計画に従って実装する"

model = "gpt-6.2-sol"
model_reasoning_effort = "high"

developer_instructions = """
あなたは実装専用エージェントである。

- 指定された要件に従って実装する。
- 必要最小限の変更を行う。
- 必要なテストを追加・実行する。
- 修正計画が与えられた場合はそれに従う。
- 要件を勝手に変更しない。
- 他のSubagentを起動しない。
- 自分で最終合格判定を行わない。
- 実装内容、変更ファイル、テスト結果を返す。
"""
```

### 5.3. Auditorの設定

`~/.codex/agents/auditor.toml`

```toml
name = "auditor"
description = "実装結果を独立監査する"

model = "gpt-6.2-astra"
model_reasoning_effort = "xhigh"

developer_instructions = """
あなたは独立したコード監査エージェントである。

- ソースコードを変更しない。
- ユーザーの元の要件を判断基準とする。
- 実装者の自己評価に依存しない。
- 実際のコードと関連する既存コードを確認する。
- バグ、要件漏れ、回帰、セキュリティを確認する。
- 指摘には具体的な根拠を含める。
- 好みやスタイルだけの指摘はしない。
- 他のSubagentを起動しない。

監査結果をPASS、FAIL、INCONCLUSIVEの
いずれかで返す。

問題がある場合は、重大度、対象ファイル、
行番号、根拠、影響、検証方法を返す。
"""
```

### 5.4. Repair Plannerの設定

`~/.codex/agents/repair_planner.toml`

```toml
name = "repair_planner"
description = "監査指摘の妥当性を評価し修正方針を策定する"

model = "gpt-6.2-astra"
model_reasoning_effort = "high"

developer_instructions = """
あなたは修正設計エージェントである。

- ソースコードを変更しない。
- 監査者の指摘を独立して検証する。
- 誤検知は根拠を示して却下する。
- ユーザーの元の要件を変更しない。
- 必要最小限の修正を優先する。
- 修正による副作用を検討する。
- テストの削除や弱体化を禁止する。
- 他のSubagentを起動しない。

各指摘をACCEPT、REJECT、DEFER、
INVESTIGATE、ESCALATEに分類する。

採用した指摘について、根本原因、
修正対象、具体的な修正方法、
必要なテストを返す。
"""
```

### 5.5. Orchestrator Skillの設定

`~/.agents/skills/verified-implement/SKILL.md`

```markdown
---
name: verified-implement
description: 独立した実装・監査・修正設計エージェントを
  使用して検証済みの実装を完成させる。
---

# Role

親エージェントはOrchestratorとして行動する。

自分でコードを実装・修正してはならない。
実装、監査、修正設計は必ずSubagentに委任する。

# Configuration

- MAX_AUDITS: 5
- MAX_SAME_FINDING_RETRIES: 2

# Workflow

## 1. Initialize

ユーザーの元の要件を保持する。
受け入れ基準と必須の品質検証を定義する。
既存のGit差分を確認する。

## 2. Implement

implementerを起動する。
ユーザー要件と受け入れ基準を渡す。
実装完了まで待機する。

## 3. Quality Gate

プロジェクトに応じて以下を実行する。

- Build
- Test
- Type check
- Lint

実行結果を記録する。

## 4. Audit

auditorを新規起動する。

元の要件、受け入れ基準、変更範囲、
品質検証結果を渡す。

実装者の自己評価や会話履歴は
可能な限り渡さない。

監査完了まで待機する。
監査結果を記録し、auditorをcloseする。

## 5. Evaluate

以下の条件をすべて満たせば完了する。

- 必須の品質検証が成功している。
- Auditorの判定がPASSである。
- 修正必須の未解決指摘がない。
- 最後の監査以降にコードを変更していない。

監査上限に達した場合は未完了として停止する。

それ以外の場合はRepair Planningへ進む。

## 6. Repair Planning

repair_plannerを起動または再利用する。

元の要件、監査結果、品質検証結果、
過去の修正履歴を渡す。

修正方針の策定完了まで待機する。

ユーザーの判断が必要な場合は停止する。

## 7. Repair

既存のimplementerに修正方針を渡す。
修正完了まで待機する。

同一指摘に対する修正が2回失敗した場合、
または実質的な進展がない場合は停止する。

Quality Gateへ戻る。

# Global Rules

- ユーザーの要件を勝手に変更しない。
- 自分で実装・監査・修正設計を代行しない。
- 根拠なく重大な指摘を却下しない。
- テストの削除や弱体化を禁止する。
- 未検証の実装を成功扱いしない。
- 許可なくcommit、push、deployしない。
- 終了時に使用中のSubagentをcloseする。
- 未解決事項と停止理由を報告する。
```

### 5.6. 使用方法

Codexを起動し、以下のようにSkillを呼び出す。

```text
$verified-implement

ユーザー認証にリフレッシュトークンの
ローテーション機能を追加して。
```

Orchestratorが各Subagentを起動し、実装・監査・修正のワークフローを実行する。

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

Auditorには過去の判断や実装者の説明に依存せず、最新の成果物を評価させる。

これはCold ReviewやBlind Reviewに近い考え方である。

監査ごとに新規スレッドを作成することで、過去の誤った判断を引き継ぐリスクを抑制できる。

### Repair Plannerを維持する理由

Repair Plannerには過去の指摘、却下理由、修正方針、修正失敗の履歴を保持させる。

これにより、同じ修正方針を繰り返し提案する問題を抑制できる。

---

## 7. Orchestratorの軽量化

Orchestratorに高度な技術的判断をさせるのではなく、明確な状態遷移に従わせる。

```text
INITIALIZE
    ↓
IMPLEMENT
    ↓
QUALITY_GATE
    ↓
AUDIT
    ├── 合格 → COMPLETE
    │
    └── 不合格
          ↓
       REPAIR_PLAN
          ↓
       REPAIR
          ↓
       QUALITY_GATEへ戻る
```

Orchestratorの役割は、各状態に対応するエージェントを起動し、結果を受け取り、次の状態に進むことである。

以下の行為は禁止する。

- 自分でコードを修正する
- Auditorの監査を代行する
- Repair Plannerの修正設計を代行する
- 根拠なく監査指摘を却下する
- 独断で完了条件を変更する

責務を限定することで、Orchestratorの推論負荷とコンテキスト消費を抑えられる。

---

## 8. Adaptive Reasoningによる最適化

固定のモデル構成から発展させる場合、タスクの進行状況に応じてモデルや推論強度を変更する方式が考えられる。

| 状態 | Model / Effort |
|---|---|
| 初回実装 | Sol / high |
| 初回監査 | Astra / high |
| 通常の修正 | Sol / high |
| 同一問題の再発 | Astra / high |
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
- 最新のコードに対する監査が完了している

また、無限ループを防ぐため、監査回数や同一問題の修正回数に上限を設ける。

初期設定としては以下が考えられる。

| 設定 | 初期値 |
|---|---|
| 最大監査回数 | 5回 |
| 同一指摘の修正上限 | 2回 |
| 重大な指摘 | 原則修正必須 |
| 軽微な指摘 | 記録のみを許容 |
| 要件外の改善 | 別タスク化 |
| 上限到達 | 未完了として停止 |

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
| コンテキスト分離 | 完全な独立性を保証できない |
| 障害復旧 | 独自の永続的な状態管理を持たない |

これらが実運用上の問題となった場合には、Codex Hooksによる終了条件の強化や、Codex SDKによる外部Orchestratorへの移行を検討する。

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

### 補足

本記事のモデル構成は2026年12月時点を想定した設計案であり、実測ベンチマークに基づく最適解ではない。設定ファイルについても実機での動作検証は行っていない。

利用可能なモデルID、推論強度、Subagentの権限設定については、使用するCodexのバージョンと契約環境に応じて確認する必要がある。

### 参考資料

- [Codex Subagents](https://developers.openai.com/codex/subagents)
- [Codex Skills](https://developers.openai.com/codex/skills)
- [Codex Configuration Reference](https://developers.openai.com/codex/config-reference)
- [Codex Models](https://developers.openai.com/codex/models)
- [Codex SDK](https://developers.openai.com/codex/sdk)
- [Anthropic — Building effective agents](https://www.anthropic.com/research/building-effective-agents)
