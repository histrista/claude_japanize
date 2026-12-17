# claude_japanize

Claude Code などの応答・説明・進捗報告・要約を、英語ログや長時間の会話の後でも常に**日本語**に強制するスキル（`always-japanese`）です。

## 含まれるスキル

- [`skills/always-japanese/SKILL.md`](./skills/always-japanese/SKILL.md)
  - 英語の地の文・フィラー表現の禁止
  - 英語プロンプトや英語ログ出力時の Language Drift（英語への引き戻し）防止
  - コード・コマンド・エラー原文など最小限の例外のみ許容
  - 出力前の日本語チェック

## インストール方法

### CLI を使う場合

```bash
npx skills add histrista/claude_japanize
```

### 手動で配置する場合

`skills/always-japanese/SKILL.md` を以下のいずれかに配置してください。

- **グローバル（全プロジェクト共通）**: `~/.claude/skills/always-japanese/SKILL.md`
- **プロジェクト単位**: `<project>/.claude/skills/always-japanese/SKILL.md`
