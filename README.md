# LLM Custom Commands

LLM（Large Language Model）ツール向けのカスタムコマンド・プロンプト集です。

## 構成

```
llm-custom-commands/
├── claude/           # Claude Code用
│   └── commands/     # スラッシュコマンド
├── codex/            # OpenAI Codex CLI用
│   └── prompts/      # プロンプト
└── README.md
```

## インストール

### Claude Code

`claude/commands/`フォルダの内容を`~/.claude/commands/`にコピーしてください。

```bash
cp -r claude/commands/* ~/.claude/commands/
```

### Codex CLI

`codex/prompts/`フォルダの内容を`~/.codex/prompts/`にコピーしてください。

```bash
cp -r codex/prompts/* ~/.codex/prompts/
```

---

# Claude Code Commands

Claude CodeのPRレビューワークフローを効率化するカスタムコマンド集です。

## コマンド一覧

| コマンド | 説明 |
|---------|------|
| `/startup_status` | プロジェクト起動時にIssue/PRの進捗状況を把握 |
| `/pr_review` | PRの包括的なコードレビューを実行 |
| `/review` | よりフォーカスされたClaude Code PRレビュー |
| `/review_followup` | レビュー指摘への対応（実装者として） |
| `/pr_re_review` | フィードバック適用後の再レビュー |
| `/pr_merge` | PRマージ手順とIssue更新 |

## コマンド詳細

### `/startup_status`

プロジェクト開始時に現在の進捗を把握するためのコマンドです。

**機能:**
- `gh`コマンドを使用してIssue/PRの状態を確認
- Git履歴とCIステータスの確認
- 進捗サマリーを日本語で表示

### `/pr_review`

PRの詳細なコードレビューを実行します。

**レビュー観点:**
- Issue/PRの目標との整合性
- 正確性（エッジケース、エラーハンドリング）
- 再利用性と適切な抽象化
- 命名規則とコードベースの一貫性
- デッドコードや冗長なロジックの検出
- テストカバレッジ

**出力:** 日本語でのレビューコメント（`by.Spock`署名）

### `/review`

Claude Codeの機能をフル活用したフォーカスされたPRレビューです。

**特徴:**
- extended thinking（ultrathink）を使用した深い分析
- 無駄なツール使用を避けた効率的なレビュー
- 重要度順に整理された指摘事項

### `/review_followup`

レビュー指摘への対応を行う実装者向けコマンドです。

**ワークフロー:**
1. PR・レビューコメントの取得
2. 全指摘事項の構造化リスト作成
3. 各コメントの妥当性評価
4. 有効な指摘の実装
5. テスト実行・検証
6. 対応結果の報告（`by.Scotty`署名）

**重要:** 不適切な指摘は根拠とともに丁寧に説明し、盲目的には従いません。

### `/pr_re_review`

フィードバック適用後の再レビューコマンドです。

**フォーカス:**
- レビューコメントと実装の対応確認
- 他レビュアーのフィードバック品質チェック
- 新たに導入された問題の検出
- 未解決のフィードバックの特定

### `/pr_merge`

PRマージの手順と関連Issueの更新を行います。

**手順:**
1. マージ前の状態確認
2. `gh pr merge`でマージ実行
3. 関連Issueへの詳細な日本語コメント投稿（`by.Scotty`署名）

## 使用例

```bash
# プロジェクト開始時
claude /startup_status

# PRレビューを実行
claude /pr_review

# レビュー指摘に対応（実装者として）
claude /review_followup

# 対応後の再レビュー
claude /pr_re_review

# PRをマージしてIssueを更新
claude /pr_merge
```

## 署名について

- `by.Spock` - レビュアーとしてのコメント
- `by.Scotty` - 実装者としてのコメント・対応

---

# Codex CLI Prompts

OpenAI Codex CLI用のPRレビューワークフロープロンプト集です。

## プロンプト一覧

| プロンプト | 説明 |
|-----------|------|
| `startup_status` | プロジェクト起動時にIssue/PRの進捗状況を把握 |
| `pr_review` | PRの包括的なコードレビューを実行 |
| `review_followup` | レビュー指摘への対応（実装者として） |
| `pr_re_review` | フィードバック適用後の再レビュー |
| `pr_merge` | PRマージ手順とIssue更新 |

## 署名について

- `by.codex-review` - レビュアーとしてのコメント
- `by.codex-impl` - 実装者としてのコメント・対応

---

## 共通要件

- [GitHub CLI (gh)](https://cli.github.com/)

## ライセンス

MIT License
