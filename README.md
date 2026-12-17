# claude_japanize

Claude Code などの AI コーディングエージェントの応答を、**常に日本語に強制するスキル（`always-japanese`）**です。
長い会話や英語のエラーログ・ツール出力が続いたあとでも、応答が英語へ引き戻される（Language Drift）のを防ぎます。

## インストール

### CLI で追加（おすすめ）

```bash
npx skills add histrista/claude_japanize
```

### 手動で配置

[`skills/always-japanese/SKILL.md`](./skills/always-japanese/SKILL.md) を以下のいずれかに配置してください。

- **全プロジェクト共通（グローバル）**: `~/.claude/skills/always-japanese/SKILL.md`
- **プロジェクト単位**: `<project>/.claude/skills/always-japanese/SKILL.md`

---

## このスキルでできること

- **英語への引き戻しを防止** — 英語のスタックトレース、CLI ログ、MCP 応答、英語プロンプトの後でも日本語で報告・要約します
- **英語フィラー・進捗報告を禁止** — `Sure!` / `Let me check...` / `Done` といった英語の相槌やステータス更新を出力させません
- **必要な箇所だけ英語を保持** — ソースコード、コマンド、ファイルパス、キー名、エラー原文の引用などはそのまま残し、直後に日本語で解説します

## スキルのルール構成

`skills/always-japanese/SKILL.md` には以下の 4 つの強制ルールを組み込んでいます。

1. **ZERO ENGLISH PROSE** — 説明・進捗・質問・結論など、ユーザー向けの文章はすべて自然な日本語で記述
2. **IMMUNITY TO ENGLISH CONTEXT** — 英語の入力やツールログが続いても日本語を維持
3. **STRICT EXCEPTIONS** — コード・コマンド・パス・公式API名・引用したエラー原文など最小限のみ英語を許可
4. **PRE-OUTPUT VERIFICATION** — 出力前に全文章が日本語になっているかをセルフチェック
