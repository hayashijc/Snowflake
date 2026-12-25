# 5. ロールとアクセス制御：権限をどう渡すか

> 分類：Ⅰ. Snowflake の基礎と構造
>
> Role を中心に最小権限でアクセスを組み立て、読めない原因を切り分ける。

## 5.1 Role と Privilege

Privilege はオブジェクトに対する操作権限、Role は権限をまとめてユーザーへ割り当てる単位です。典型的には、Role に権限を付与し、その Role をユーザーへ付与します。ユーザー個人へ場当たり的に権限を追加するより、職務ごとの Role で管理すると棚卸ししやすくなります。

## 5.2 階層ごとの権限

テーブルを参照するには、テーブルの SELECT だけでなく、親のデータベース・スキーマを使う権限も必要です。ウェアハウスを実行する権限も別に確認します。

```sql
GRANT USAGE ON DATABASE SALES_DB TO ROLE ANALYST_ROLE;
GRANT USAGE ON SCHEMA SALES_DB.REPORTING TO ROLE ANALYST_ROLE;
GRANT SELECT ON ALL TABLES IN SCHEMA SALES_DB.REPORTING TO ROLE ANALYST_ROLE;
GRANT USAGE ON WAREHOUSE ANALYTICS_WH TO ROLE ANALYST_ROLE;
```

> 本番環境では、広範な一括付与を使う前に対象範囲と将来作成されるオブジェクトへの適用要件を確認します。

## 5.3 権限エラーの確認順

1. 現在のロールとその継承関係を確認する。
2. 対象オブジェクトの完全修飾名を確認する。
3. Database、Schema、Table の各階層の権限を確認する。
4. ウェアハウスの USAGE と実行状態を確認する。
5. 必要最小限の権限だけを追加し、再確認する。
