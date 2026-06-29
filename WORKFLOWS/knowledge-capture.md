---
id: WF-0001
title: "Knowledge Capture"
trigger: "会話終了時 / 重要な発見・学びが生まれたとき"
agent: "claude"
version: "1.0.0"
updated: 2026-06-29
---

# WF-0001: Knowledge Capture

## Purpose

会話・作業から生まれた知識を抽出し、AKOSに永続化する。  
会話は消えるが、知識は残す。

## Trigger

以下のタイミングで実行する：

- 会話・セッションを終える前
- 重要な発見・学び・気づきが生まれたとき
- 問題を解決したとき（解決策を記録する）
- 新しい知識がAKOS構造に追加されたとき

## Steps

1. **会話を振り返る**
   - このセッションで何を学んだか？
   - 何を決定したか？
   - 何を作成・変更したか？

2. **知識を抽出する**
   - 再利用できる情報を特定する
   - 箇条書きで要点をまとめる

3. **ナレッジノートを作成する**
   - `TEMPLATES/knowledge-note-template.md` をコピー
   - `10_PUBLIC_CORE/KNOWLEDGE/K-YYYYMMDD-NNN-title.md` として保存
   - frontmatterを記入（id, title, tags, source）
   - 内容を記述

4. **既存ノートとリンクする**
   - 関連するノートに `[[WikiLink]]` でリンクを追加

5. **コミットする**
   - `git add` → `git commit -m "knowledge: <タイトル>"`

## Output

- `10_PUBLIC_CORE/KNOWLEDGE/K-YYYYMMDD-NNN-*.md`

## Notes

- 完璧を求めない。5分以内に書けることを書く
- 後で更新できる（Everything is Versioned）
- Privateな情報はPublic Coreに含めない

## Related

- [[TEMPLATES/knowledge-note-template]] - ノートテンプレート
- [[10_PUBLIC_CORE/KNOWLEDGE/README]] - 知識ノート一覧
