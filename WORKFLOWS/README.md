# WORKFLOWS

## Overview

AKOSで定義された標準ワークフローを格納する。

ワークフローにより、AIエージェントが一貫した手順で作業を実行できる。  
会話のたびに手順を伝える必要がなくなる。

---

## Workflows

| ファイル | トリガー | 概要 |
|---|---|---|
| `knowledge-capture.md` | 会話終了時 / 重要な発見時 | 会話から知識を抽出・保存 |
| `decision-record.md` | 重要な決定をしたとき | ADRを作成・記録 |

---

## Principles

- ワークフローはMarkdownで定義し、AIが読める形式にする
- ステップは明確・具体的に記述する
- バージョン管理し、変更履歴を保つ

---

## Related

- [[TEMPLATES/workflow-template]] - ワークフローテンプレート
- [[AGENTS/README]] - 実行エージェント一覧
