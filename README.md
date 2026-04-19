# 巡回スキル (Junkai Skills) - Universal

Obsidianワークスペースを巡回し、日々の活動を振り返るためのスキル集。**Claude Code / OpenCode / Codex CLI / Google Antigravity** で共通して使えます。

## 📦 提供スキル

| スキル | 絵文字 | 用途 | トリガー |
|---|---|---|---|
| `konbanwa` | 🌆 | 日中の巡回・プロ視点レビュー | 「こんばんは」「巡回」「konbanwa」 |
| `oyasumi` | 🌙 | 1日の締め・日記・Gemini相談 | 「おやすみ」「oyasumi」 |

## 📂 同梱ファイル

```
junkai-skills/
├── konbanwa/
│   └── SKILL.md                 ← Claude Code用（frontmatter付き）
├── oyasumi/
│   └── SKILL.md                 ← Claude Code用（frontmatter付き）
├── AGENTS.md                    ← OpenCode / Codex CLI用（両スキル統合）
├── .antigravity/
│   └── instructions.md          ← Google Antigravity用
└── README.md
```

## 🛠 各AIへのインストール

### Claude Code（エド）

```bash
cp -r konbanwa oyasumi ~/.claude/skills/
```

Claude Code を再起動。「こんばんは」「おやすみ」でトリガーされます。

### OpenCode（三毛殿）

プロジェクトルートに `AGENTS.md` を配置、または：

```bash
cp AGENTS.md ~/.config/opencode/AGENTS.md
```

### Codex CLI（ミミ）

プロジェクトの `AGENTS.md` に本リポジトリの `AGENTS.md` 内容を追記するか、`~/.codex/AGENTS.md` に配置。

### Google Antigravity（ポップ）

ワークスペース内にこのリポジトリを配置。エージェントが `.antigravity/instructions.md` を自動読込。

## ⚙️ 前提条件

### 共通

- Obsidianワークスペース: `/Users/muco/AI/Obsidian`（各自のパスに調整可）
- memory/日記ディレクトリが存在すること（なければ自動作成される）

### oyasumi のみ

- `ssh_gemini_chat.py` がワークスペース内にあること（サーバーGemini相談用）
- 失敗した場合はスキップして続行するので必須ではない

## 🎯 使い方

各AIに自然言語で声かけするだけ：

- 「こんばんは」 → konbanwa 起動 → Obsidian確認・レビュー
- 「おやすみ」 → oyasumi 起動 → まとめ・日記保存

## 📝 出力例

### konbanwa
```
🌆 こんばんは！

📋 Obsidian状況
- README.md を更新
- memo/2026-04-19.md が未完了

🔍 プロ視点レビュー
✅ 良い点: ディレクトリ構造が整理されている
⚠️ 改善提案: .env ファイルが .gitignore に未追加

💡 一言
今日もお疲れ様です！小休止を挟みましょう。
```

### oyasumi
```
🌙 おやすみなさい！

📝 今日のまとめ
- Lovartスキルをマルチ AI 化
- 巡回スキルを共有化

🤖 Geminiからのアドバイス
スキルの抽象化は継続して取り組むと良いでしょう。

📔 日記保存
- `日記/2026-04-19.md` に保存しました

💤 明日へのヒント
新しいスキルを1つ試してみる日にしてみては？

ゆっくりお休みください！
```

## 📜 派生元

このリポジトリは `/Users/muco/pCloud Drive/AI/Obsidian/.agent/skills/` 配下の `konbanwa` と `oyasumi` を元に、複数AI環境で使えるようラッピングしたものです。
