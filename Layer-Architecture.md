## UI Layer (View)
### View: Visualforce
クライアントへの出力(UIの提供を含む)を担う。HTML/PDF/Excel/JSONなど、様々な形式で出力結果を返す。
### view_objects



## Application Layer (Controller)
クライアントとのデータの入出力を制御する層
この層で行う実装は、できるだけ薄く保たれるべきであり、ビジネスルールを含んではいけない。
* データの入出力を行うUI(User Interface)の提供
* クライアントからのリクエストハンドリング
* 入力データの妥当性チェック
* リクエスト内容に対応するドメイン層のコンポーネントの呼び出し

ドメイン層がアプリケーション層に依存しないようにするために、以下の変換処理をアプリケーション層で行う。
* FormからDomain Object(Entity等)への変換処理
* Domain ObjectからFormへの変換処理
これらの変換処理をController内で行うと、ソースコードが長くなり、 本来のControllerの処理(画面遷移など)の見通しが、悪くなりがちである。変換処理のコードが多くなる場合は、以下のいずれか又は両方の対策を行い、 Controller内のソースコードをシンプルな状態に保つこと推奨する。
* Helperクラスを作成して変換処理を委譲する
* Dozer を使用する

### Controller: Apexコントローラ
* 画面遷移の制御(リクエストマッピングと処理結果に対応するViewを返却する)
* ドメイン層のServiceの呼び出し (リクエストに対応する主処理を実行する)
* クライアントとの入出力データをセッションに格納する場合は、 セッションに格納するデータのライフサイクルを制御する役割も担う。

### Form
* HTMLのフォームを表現（フォームのデータをControllerに渡したり、処理結果をフォームに出力する）
* 入力チェックルールの宣言

### Helper
Helperは、Controllerを補助する役割を担う。

### observers
### decorators
### parameters

## Service Layer


## Unit of Work



## Domain Layer (Model)
ドメイン層は、アプリケーションのコアとなる層であり、ビジネスルールを実行(業務処理を提供)する。
* Domain Object
* Domain Objectに対するビジネスルールのチェック(口座へ入金する場合に、残高が十分であるかどうかのチェックなど)
* Domain Objectに対するビジネスルールの実行(ビジネスルールに則った値の反映)
* Domain Objectに対するCRUD操作

### Service
### Repository
続化されたオブジェクトにアクセスする手段を提供する。
Domain Objectのコレクションのような位置づけであり、Domain Objectの問い合わせや、作成、更新、削除のようなCRUD処理を担う。
この層では、インタフェースのみ定義する。実体はインフラストラクチャ層のRepositoryImplで実装する。

### DomainObject
Domain Objectはビジネスを行う上で必要な資源や、ビジネスを行っていく過程で発生するものを表現するモデルである。

### models
### mailers
### callbacks
### validators
### policies
### queries
### services
### value_objects
### factories

### Trigger
### Trigger Handler


## Selector Layer
### query_factory
### selector

## Infrastructure Layer
データストア(RDBMSや、NoSQLなどのデータを格納する場所)への永続化や、メッセージの送信などを担う。
### Repositorylmpl
RepositoryImplは、Repositoryインタフェースの実装として、Domain Objectのライフサイクル管理を行う処理を提供する。

### O/R Mapper
O/R Mapperは、データベースとEntityの相互マッピングを担う。

### Integration System Connector
Integration System Connectorは、 データベース以外のデータストア（メッセージングシステム、Key-Value-Store、Webサービス、既存システム、外部システムなど）との連携を担う。

- [2.4. アプリケーションのレイヤ化 — TERASOLUNA Server Framework for Java (5.x) Development Guideline 5.4.1.RELEASE documentation](http://terasolunaorg.github.io/guideline/5.4.1.RELEASE/ja/Overview/ApplicationLayering.html)
- [中規模Web開発のためのMVC分割とレイヤアーキテクチャ - Qiita](https://qiita.com/yuku_t/items/961194a5443b618a4cac)

