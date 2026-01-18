
## クラス図

### 目的
- 責務の分担
- データと振る舞いの所有者の明確化

### 活用タイミング
- 実装前の設計
- リファクタリング検討

- 1クラス1責務が原則なので、責務が見える粒度でかければOK

```mermaid
classDiagram
  class User {
    +String name
    +login()
  }
```

## シーケンス図

### 目的
- 処理の流れを時系列的に理解する
- 呼び出し順や責任境界を明確にする

### 活用タイミング
- API設計
- 非同期処理
- バグ調査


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

### 目的
- 状態とイベントの整理

### 活用タイミング
- UI/業務状態管理
- ワークフロー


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

### 目的
- 人や処理の手順整理
- 業務フローの可視化

### 活用タイミング
- 業務設計
- 手順書
- 非エンジニアへの共有

## ユースケース図（フローチャートで代用）

## ER図

### 目的
- データの正規化
- 主キー・外部キーの整理


### 活用タイミング
- DB設計
- 仕様確認

```mermaid
erDiagram
  USER ||--o{ ORDER : places
```


## コンポーネント図

### 目的
- 論理的な部品分割
- 責任の大枠把握

### 活用タイミング
- マイクロサービス
- モジュール構成説明

```mermaid
flowchart LR
  Frontend --> API --> DB
```

## デプロイメント図

### 目的
- 通信経路の把握

### 活用タイミング
- インフラ設計
- 障害調査



```mermaid
flowchart LR
  Browser --> WebServer --> DB
```

## パッケージ図

### 目的
- 依存方向の制御
- レイヤー構造の明示

### 活用タイミング
- 大規模化したいとき
- 境界を守りたいとき


```mermaid
classDiagram
  class core_A
  class core_B
```
