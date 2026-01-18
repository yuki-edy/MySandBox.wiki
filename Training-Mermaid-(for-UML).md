
## クラス図

### 目的
- 責務の分担
- データと振る舞いの所有者の明確化

### 活用タイミング
- 実装前の設計
- リファクタリング検討

- 1クラス1責務が原則なので、責務が見える粒度でかければOK

### 具体例(ネット注文の例)

```mermaid
classDiagram
  class Order {
    orderId
    orderedAt
    status
  }

  class OrderItem {
    quantity
    purchasePrice
  }

  class Product {
    name
    currentPrice
  }

  class Address {
    postalCode
    address
    receiverName
  }

  class Payment {
    method
    amount
  }

  Order "1" --> "many" OrderItem
  OrderItem --> Product
  Order --> Address
  Order --> Payment
```

このグラフから分かること
- orderは注文番号、注文日時、注文状態を管理している。
- orderは商品の詳細や個数は持っていない。
- 1回の注文に対して複数のorderitemを注文できる。
- orderitem(1つのproductの注文明細)はproductへの参照。
- productのpriceは頻繁に変わりうるので、注文時の価格はorderitemへと移される。
- paymentはorderとわけてあるので、支払い方法追加や返金処理が発生しても、orderを壊す必要がない。


## シーケンス図

### 目的
- 処理の流れを時系列的に理解する
- 呼び出し順や責任境界を明確にする
- 同期/非同期関係を理解する

### 活用タイミング
- API設計
- 非同期処理
- バグ調査


### 具体例(ネット注文の例)

正常系のみを書いた処理の流れは次のようになる。
- 実線は処理の呼び出し(要求)を意味する。
- 点線は呼び出しに対する応答を意味する。

```mermaid
sequenceDiagram
  actor User as ユーザー
  participant UI as Web画面
  participant OrderService as 注文サービス
  participant StockService as 在庫サービス
  participant PaymentService as 支払いサービス

  User ->> UI: 注文ボタンを押す
  UI ->> OrderService: 注文リクエスト送信

  OrderService ->> StockService: 在庫確認
  StockService -->> OrderService: 在庫OK

  OrderService ->> PaymentService: 支払い処理
  PaymentService -->> OrderService: 支払い完了

  OrderService -->> UI: 注文完了レスポンス
  UI -->> User: 注文完了画面表示
```

在庫無し（異常系）も含めた処理の流れは次のようになる。

```mermaid
sequenceDiagram
  actor User as ユーザー
  participant UI as Web画面
  participant OrderService as 注文サービス
  participant StockService as 在庫サービス
  participant PaymentService as 支払いサービス

  User ->> UI: 注文ボタン
  UI ->> OrderService: 注文リクエスト

  OrderService ->> StockService: 在庫確認
  alt 在庫あり
    StockService -->> OrderService: OK
    OrderService ->> PaymentService: 支払い
    PaymentService -->> OrderService: 完了
    OrderService -->> UI: 注文完了
  else 在庫なし
    StockService -->> OrderService: 在庫不足
    OrderService -->> UI: エラー表示
  end
```

### 具体例(フードコートでの注文の例)

別の例として、非同期処理を含めた場合のシーケンス図は次のようになる。

```mermaid
sequenceDiagram
    actor Customer as 客
    participant Shop as 店
    participant Bell as 呼び出しベル

    Customer ->> Shop: 注文する
    Shop ->> Bell: 呼び出しベルを渡す
    Customer ->> Customer: 席に戻って待つ（別の行動）

    Note over Shop: 料理を調理中

    Shop -->> Bell: 料理完成を通知
    Bell -->> Customer: 呼び出し通知
    Customer ->> Shop: 料理を受け取る
```

- このシーケンス図では、客は注文後に他の処理に対して明示的に待機する必要がないことがわかる。
- 例えば、非同期処理が重なると、応答の順序が保証されない(この場合では、別の注文をした場合にどちらが先に完成するかわからない)ので、実装に注意が必要になることが想定される。

## 状態遷移図

### 目的
- 状態とイベントの整理

### 活用タイミング
- UI/業務状態管理
- ワークフロー
- テスト設計における網羅性の確認

### 具体例(アラームの例)

```mermaid
stateDiagram-v2
    [*] --> OFF
    OFF --> ON_待機中 : アラーム設定
    ON_待機中 --> 鳴動中 : 設定時刻になる
    鳴動中 --> 停止済み : 停止ボタン
    鳴動中 --> スヌーズ中 : スヌーズボタン
    スヌーズ中 --> 鳴動中 : スヌーズ時間経過
    停止済み --> OFF : アラームOFF
```

- 同じ操作によっても、今の状態次第で次に遷移する状態が変わることもあるので有効
(アラーム設定のボタンとスヌーズのボタンが同じ場合もある)
- 「スヌーズ中にOFFにしたらどうなるか？」がすぐにわかる。
- シーケンス図は時系列であり、状態ベースではないので、そのような場合に状態遷移図が有効。

### 具体例(アラームの例　例外)

次のように、例外(強制終了、電池切れ)などを考慮すると、次のようになる。

```mermaid
stateDiagram-v2
    [*] --> OFF
    OFF --> ON_WAIT : アラーム設定
    ON_WAIT --> RINGING : 設定時刻になる
    RINGING --> STOPPED : 停止ボタン
    RINGING --> SNOOZE : スヌーズボタン
    SNOOZE --> RINGING : スヌーズ時間経過
    STOPPED --> OFF : アラームOFF

    %% 例外
    ON_WAIT --> POWER_OFF : 電源を切る
    RINGING --> POWER_OFF : 電源を切る
    SNOOZE --> POWER_OFF : 電源を切る
    ON_WAIT --> FORCED_STOP : 電池切れ
    RINGING --> FORCED_STOP : 電池切れ
    SNOOZE --> FORCED_STOP : 電池切れ
    POWER_OFF --> OFF : 電源ON
    FORCED_STOP --> OFF : 充電・再起動

    %% 表示名（ラベル）
    OFF : OFF
    ON_WAIT : ON（待機中）
    STOPPED : 停止済み
    RINGING : 鳴動中
    SNOOZE : スヌーズ中
    POWER_OFF : 電源OFF
    FORCED_STOP : 電池切れ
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
- 並列処理の可視化

### 活用タイミング
- 業務設計
- 手順書
- 非エンジニアへの共有

```mermaid
flowchart TD
    subgraph Customer[客]
        StartC([カフェに入る]) --> Order[注文する]
        Order --> Pay[支払う]
        Pay --> Wait[コーヒーを待つ]
        Wait --> Drink[コーヒーを飲む]
        Drink --> EndC([終了])
    end

    subgraph Barista[店員]
        Prepare[コーヒーを作る] --> Serve[コーヒーを提供]
        Serve --> EndB([待機中])
    end

    %% サブグラフをまたぐ矢印
    Order --> Prepare
    Serve --> Wait
```

- 一方で、同じ処理をフローチャートで表現すると、次のようになる。この方法では、客にしか焦点が当てられておらず、並行処理が表現されていない。

```mermaid
flowchart TD
    Start([カフェに入る]) --> Order[コーヒーを注文]
    Order --> Pay[支払う]
    Pay --> Wait[コーヒーを受け取るまで待つ]
    Wait --> Drink[コーヒーを飲む]
    Drink --> End([終了])
```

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
