```mermaid
sequenceDiagram
    participant U as ユーザー
    participant A as API
    participant DB as データベース

    U->>A: リクエスト送信
    A->>DB: クエリ実行
    DB-->>A: 結果返却
    A-->>U: レスポンス返却
```