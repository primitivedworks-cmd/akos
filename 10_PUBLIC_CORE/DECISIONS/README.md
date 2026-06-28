# DECISIONS

## Overview

AKOSにおける意思決定の記録（Architecture Decision Records）を格納する。

決定は知識である。  
理由とともに記録することで、将来のAI・人間が文脈を理解できる。

---

## Format

ADR（Architecture Decision Record）形式を採用。  
各ファイルは以下の構造を持つ：

```yaml
---
id: ADR-NNNN
title: "決定タイトル"
status: "Proposed | Accepted | Deprecated | Superseded"
date: YYYY-MM-DD
---
```

セクション: Background / Decision / Consequences

---

## Naming Convention

```
ADR-NNNN-title-slug.md
```

例: `ADR-0002-folder-structure.md`

---

## Related

- [[00_SYSTEM/ADR]] - システムレベルのADR（アーキテクチャ決定）
- [[TEMPLATES/adr-template]] - ADRテンプレート
- [[WORKFLOWS/decision-record]] - 意思決定記録のワークフロー
