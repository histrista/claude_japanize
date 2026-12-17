# claude_japanize

Claude Code などの応答を**常に日本語に強制するスキル（`always-japanese`）**です。
最近 Claude が英語で出力してしまう問題（Language Drift）を手軽に防ぎ、無駄なやり直しを減らします。

## インストール（1コマンド）

```bash
npx skills add histrista/claude_japanize
```

<details>
<summary>手動で配置する場合</summary>

[`skills/always-japanese/SKILL.md`](./skills/always-japanese/SKILL.md) を以下のいずれかに配置してください。

- **全プロジェクト共通（グローバル）**: `~/.claude/skills/always-japanese/SKILL.md`
- **プロジェクト単位**: `<project>/.claude/skills/always-japanese/SKILL.md`

</details>

---

## さらに強制力を上げる（コピペ 30 秒・おすすめ）

スキル単体でも効果がありますが、以下の 2 つを足しておくと「スキルが発動しない」「英語ログの直後に英語へ戻る」ケースをほぼ防げます。

### 1. Claude Code の言語設定を日本語にする

`~/.claude/settings.json` に以下を追加：

```json
{
  "language": "Japanese"
}
```

### 2. `CLAUDE.md` に常時ルールを追記する

`~/.claude/CLAUDE.md` に以下を追記：

```markdown
# Global Language Rule
CRITICAL: Always follow the `always-japanese` skill. Every response, status update, and explanation to the user MUST be in Japanese (日本語). Never drift into English even when reading English logs or code.
```

---

## このスキルでできること

- **英語への引き戻しを防止** — 英語のエラーログ、CLI 出力、MCP 応答、英語プロンプトの後でも日本語で報告します
- **英語フィラーを禁止** — `Sure!` / `Let me check...` / `Done` などの英語の相槌や進捗報告を出力させません
- **必要な箇所だけ英語を保持** — コード、コマンド、ファイルパス、キー名、エラー原文の引用などはそのまま残し、直後に日本語で解説します
