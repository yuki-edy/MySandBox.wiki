
## クラス図

```mermaid
classDiagram
  class User {
    +String name
    +login()
  }
```

## シーケンス図

```mermaid
sequenceDiagram
  A->>B: request
  B-->>A: response
```


```mermaid
sequenceDiagram
    Alice->>+John: Hello John, how are you?
    Alice->>+John: John, can you hear me?
    John-->>-Alice: Hi Alice, I can hear you!
    John-->>-Alice: I feel great!
```


## 状態遷移図

```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Running
```

## フローチャート

```mermaid
flowchart LR
  A --> B --> C
```

## アクティビティ図（フローチャートで代用）



## ユースケース図（フローチャートで代用）

## ER図

```mermaid
erDiagram
  USER ||--o{ ORDER : places
```


## コンポーネント図

```mermaid
flowchart LR
  Frontend --> API --> DB
```

## デプロイメント図


```mermaid
flowchart LR
  Browser --> WebServer --> DB
```

## パッケージ図

```mermaid
classDiagram
  package core {
    class A
  }
```
