# freee-nunu

Claude Code 用のカスタムスキル集。Mac / Windows 間で共有するためのリポジトリ。

## スキル一覧

| スキル | 説明 | トリガー |
|--------|------|---------|
| [freee-auto-journal](./freee-auto-journal/SKILL.md) | freee口座明細の自動仕訳登録 | `freee仕訳`, `自動仕訳`, `仕訳登録`, `freee明細処理` |

## 導入方法

使いたいスキルのディレクトリを、Claude Code の `.claude/` 配下にコピーする。

### Mac / Linux

```bash
git clone https://github.com/GAKUO-FUJII/freee-nunu.git
cp -R freee-nunu/freee-auto-journal /path/to/project/.claude/
```

### Windows (PowerShell)

```powershell
git clone https://github.com/GAKUO-FUJII/freee-nunu.git
Copy-Item -Recurse freee-nunu\freee-auto-journal C:\path\to\project\.claude\
```

コピー先のプロジェクト `CLAUDE.md` にスキル登録行を追記すれば、トリガーワードで起動する。

## 更新フロー

1. スキルを開発・検証 → 完成したものだけをこのリポジトリに `cp -R` で追加
2. `git add` / `commit` / `push`
3. 他端末では `git pull` → 必要なスキルを再コピー
