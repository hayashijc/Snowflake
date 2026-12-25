# 13. Tasks・タスクグラフ・動的テーブル

> 分類：Ⅳ. データ変更の追跡と自動処理
>
> 定時実行、イベント起動、依存関係のある処理を使い分ける。

## 13.1 Task の実行方式

Task は SQL や対応するストアドプロシージャをスケジュールに従って実行したり、Stream に変更データがある場合などの条件で実行したりします。複数 Task を連結するタスクグラフでは、依存関係、並列実行、失敗時の扱いを設計できます。

```sql
CREATE TASK process_orders
WAREHOUSE = ETL_WH
WHEN SYSTEM$STREAM_HAS_DATA('ORDERS_STREAM')
AS
INSERT INTO CURATED_ORDERS
SELECT order_id, status, updated_at
FROM ORDERS_STREAM;
```

これは形を示す例です。更新や削除を反映する処理では MERGE などを検討し、重複実行しても同じ結果になるよう設計します。

## 13.2 Stream + Task の処理フロー

1. データロードがステージングテーブルへ変更を入れる。
2. Stream が変更差分を表す。
3. Task が Stream のデータ有無を条件に実行する。
4. DML をコミットし、処理済みオフセットを進める。
5. 実行履歴・失敗・処理件数を監視する。

## 13.3 Task と動的テーブルの使い分け

SQL で表せる依存クエリの結果を宣言的に継続更新したい場合は動的テーブルを検討します。処理順、分岐、外部処理、ストアドプロシージャなど細かな制御が要るなら Tasks が合う場合があります。単純な参照ロジックで十分ならビューの方が簡潔です。

> **運用チェック:** Task の状態、有効化、所有ロールの権限、ウェアハウス、実行履歴、連続失敗時の通知を確認します。

## 13.4 Task の失敗通知とメール連携

Task の失敗を通知する方法は、通知頻度と通知先に応じて選びます。個々の Task 実行失敗をクラウドのメッセージングサービスへ送る場合は、通知統合を作成し、タスクグラフのルート Task に `ERROR_INTEGRATION` を設定します。子 Task が失敗した場合も、ルート Task に設定された統合へ通知されます。`ERROR_INTEGRATION` は AWS SNS、Google Cloud Pub/Sub、Azure Event Grid などへのエラー通知に使います。

```sql
CREATE TASK process_orders
  WAREHOUSE = ETL_WH
  ERROR_INTEGRATION = task_error_int
  SCHEDULE = '5 MINUTE'
AS
  CALL process_orders_proc();
```

`task_error_int` は事前に作成して有効化した通知統合の名前です。既存 Task には `ALTER TASK ... SET ERROR_INTEGRATION = ...` で設定できます。Task の所有者ロールには、通知統合への `USAGE` 権限が必要です。失敗率が一定のしきい値を超えたときだけ知らせたい場合は、Task の個別失敗通知とは別に `TASKS_ERROR_RATE` アラートを検討します。

### メールの件名・本文を指定する

メール通知では、`TYPE = EMAIL` の通知統合を作成し、Snowflake のシステムストアドプロシージャ `SYSTEM$SEND_EMAIL` を呼び出します。件名と本文は呼び出しの引数として指定できます。つまり、通知統合は送信経路と許可先を定義し、メール内容はストアドプロシージャの呼び出し側で定義します。

```sql
CALL SYSTEM$SEND_EMAIL(
  'task_email_int',
  'operator@example.com',
  'Task の処理結果',
  '注文データの処理が完了しました。処理件数を確認してください。'
);
```

Task の実行結果に応じて本文を組み立てる場合は、本文を作成して `SYSTEM$SEND_EMAIL` を呼ぶユーザー定義ストアドプロシージャを用意し、そのプロシージャを Task から `CALL` します。Task からメールを送信する場合、通知統合の `USAGE` 権限を Task の所有者ロールへ付与し、受信者のメールアドレスが検証済みであることも確認します。

`ERROR_INTEGRATION` による Task 失敗通知と、`SYSTEM$SEND_EMAIL` による任意のメールは用途が異なります。前者は Task の失敗イベントを通知する仕組み、後者は件名・本文を指定して送るメールです。失敗時に独自のメール本文を送りたい場合は、Task のエラー通知だけに頼らず、Task から呼び出す処理内でエラーを扱い、ストアドプロシージャからメールを送る設計にします。

参考: [Task のエラー通知](https://docs.snowflake.com/en/user-guide/tasks-errors-integrate)、[SYSTEM$SEND_EMAIL](https://docs.snowflake.com/en/sql-reference/stored-procedures/system_send_email)、[メール通知の送信](https://docs.snowflake.com/en/user-guide/notifications/email-stored-procedures)
