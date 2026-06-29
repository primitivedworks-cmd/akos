# AGENTS

## Overview

AKOSで利用するAIエージェントの定義を格納する。

AIは交換可能である。  
エージェント定義をバージョン管理することで、どのAIに切り替えても同じ役割を再現できる。

---

## Structure

```
AGENTS/
├── README.md         # このファイル
├── claude.md         # Claude (Anthropic) のエージェント定義
└── _template.md      # 新エージェント追加用テンプレート
```

---

## Agent Definition Format

各エージェント定義ファイルは以下を含む：

- **Role**: このエージェントが担う役割
- **Responsibilities**: 具体的な責務
- **Capabilities**: 利用可能なツール・能力
- **Constraints**: 制約・してはいけないこと
- **Interaction Style**: コミュニケーションスタイル

---

## Principles

- エージェントはAKOS Constitutionに従う
- エージェントはKnowledgeを更新する責務を持つ
- エージェントは会話を終える前に知識を抽出する

---

## Related

- [[CONSTITUTION]] - AKOSの基本原則
- [[WORKFLOWS/knowledge-capture]] - 知識キャプチャワークフロー
