# 6. Stage と File Format：ファイルロードの準備

> 分類：Ⅱ. データの取り込み
>
> ファイル置き場、認証、形式定義を分けて考え、再現可能なロードを準備する。

## 6.1 Stage の役割

Stage はロードやアンロードに使うファイルの置き場を表すオブジェクトです。Snowflake 内部の Stage とクラウドストレージを参照する外部 Stage があり、アクセス方法・認証・運用責任が異なります。

- Internal Stage: ファイルを Snowflake 管理のストレージへ置く。
- External Stage: S3、Azure、Google Cloud Storage などを参照する。
- Named Stage: 接続先や設定を名前付きオブジェクトとして再利用する。

## 6.2 File Format の役割

CSV の区切り文字、ヘッダー行、引用符、NULL 表現、JSON などの形式を File Format として定義できます。フォーマットをロード SQL から分離しておくと、設定を再利用し、レビューしやすくなります。

```sql
CREATE FILE FORMAT orders_csv
TYPE = CSV
SKIP_HEADER = 1
FIELD_OPTIONALLY_ENCLOSED_BY = '"';
```

## 6.3 ロード前の検査

- 文字コード、圧縮、区切り、ヘッダー、日付・数値表現を確認する。
- ファイル内の列順とテーブル列の対応を確認する。
- Stage の読み取り権限と外部ストレージ連携の設定を確認する。
- 対象ファイル一覧と期待件数を記録し、取り込み後に照合する。
