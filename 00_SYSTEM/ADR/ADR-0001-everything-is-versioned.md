# ADR-0001: Everything is Versioned

## Status
Accepted

## Context
AKOSは試行錯誤を前提とした知識OSである。
最適解を一度で決めるのではなく、変更と学習を繰り返す必要がある。

そのため、過去に戻れることが重要となる。

## Decision
AKOSでは、すべての変更をバージョン管理対象とする。

対象には以下を含む：
- 知識（Knowledge）
- 構造（Structure）
- テンプレート（Templates）
- エージェント定義（Agents）
- ワークフロー（Workflows）

## Consequences
- 変更は履歴として保存される
- いつでも過去に戻ることができる
- 試行錯誤が資産になる
- AKOSは進化し続けるシステムとなる