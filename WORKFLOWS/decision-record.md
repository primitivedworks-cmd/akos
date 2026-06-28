---
id: WF-0002
title: "Decision Record"
trigger: "重要な意思決定をしたとき"
agent: "claude"
version: "1.0.0"
updated: 2026-06-29
---

# WF-0002: Decision Record

## Purpose

重要な意思決定をADR（Architecture Decision Record）として記録する。  
決定は知識である。理由とともに残す。

## Trigger

以下のタイミングで実行する：

- アーキテクチャ・構造に関わる決定をしたとき
- 採用するツール・手法を決めたとき
- 方針・ルールを変更したとき
- 「なぜこうなっているか」を将来の自分・AIに伝えたいとき

## Steps

1. **決定を確認する**
   - 何を決めたか？（1文で言えるか？）
   - なぜその決定をしたか？
   - 他の選択肢は何だったか？

2. **ADR番号を決める**
   - `10_PUBLIC_CORE/DECISIONS/` または `00_SYSTEM/ADR/` の既存ファイルを確認
   - 次の番号を採番（例: ADR-0003）

3. **ADRファイルを作成する**
   - `TEMPLATES/adr-template.md` をコピー
   - 適切なディレクトリに `ADR-NNNN-title-slug.md` として保存
     - システム決定 → `00_SYSTEM/ADR/`
     - ドメイン知識の決定 → `10_PUBLIC_CORE/DECISIONS/`
   - 内容を記入（Context / Decision / Consequences）

4. **statusを設定する**
   - `Proposed` → レビュー待ち
   - `Accepted` → 採用確定

5. **コミットする**
   - `git add` → `git commit -m "decision: ADR-NNNN <タイトル>"`

## Output

- `00_SYSTEM/ADR/ADR-NNNN-*.md` または
- `10_PUBLIC_CORE/DECISIONS/ADR-NNNN-*.md`

## Notes

- 小さな決定でも記録を推奨。後で「なぜ？」となる前に
- 決定を覆す場合は古いADRを `Superseded` にして新しいADRを作成
- Everything is Versioned: 間違えても戻せる

## Related

- [[TEMPLATES/adr-template]] - ADRテンプレート
- [[00_SYSTEM/ADR]] - システムADR一覧
- [[10_PUBLIC_CORE/DECISIONS/README]] - ドメインADR一覧
