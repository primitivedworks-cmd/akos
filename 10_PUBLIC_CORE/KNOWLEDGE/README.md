# KNOWLEDGE

## Overview

AKOSで蓄積された知識ノートを格納する領域。

会話は一時的だが、知識は永続する。  
会話から抽出・構造化した知識をここに保存する。

---

## Format

各ナレッジノートは以下のfrontmatterを持つ：

```yaml
---
id: K-YYYYMMDD-NNN
title: "ノートのタイトル"
tags: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
source: "抽出元（会話/ADR/外部）"
---
```

---

## Naming Convention

```
K-YYYYMMDD-NNN-title-slug.md
```

例: `K-20260628-001-akos-core-principles.md`

---

## Related

- [[TEMPLATES/knowledge-note-template]] - ナレッジノートのテンプレート
- [[WORKFLOWS/knowledge-capture]] - 知識キャプチャのワークフロー
