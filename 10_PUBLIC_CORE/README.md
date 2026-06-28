# 10_PUBLIC_CORE

## Overview

AKOSのPublic Core領域。  
共有可能な知識・決定・構造を格納する。

Private情報（個人データ、認証情報、機密コンテキスト）はここに含めない。

---

## Structure

```
10_PUBLIC_CORE/
├── KNOWLEDGE/    # 積み上げた知識ノート
└── DECISIONS/    # 意思決定の記録（ADR形式）
```

---

## Principles

- **Public Core / Private Context 分離**  
  このディレクトリのすべてのファイルは公開可能な内容のみ含む

- **Everything is Versioned**  
  すべての変更はGitで追跡される

- **AI-Readable**  
  AIエージェントが読み込んでコンテキストとして利用できる構造

---

## Related

- [[CONSTITUTION]] - AKOSの基本原則
- [[AGENTS/README]] - エージェント定義
- [[WORKFLOWS/README]] - ワークフロー定義
