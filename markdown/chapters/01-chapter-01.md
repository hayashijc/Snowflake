# 1. Snowflake への接続：Snowsight・SnowSQL・コネクター

> 分類：Ⅰ. Snowflake の基礎と構造
>
> 利用者、アプリケーション、運用スクリプトが Snowflake に接続する入口を整理する。

## 1.1 接続手段の役割

**Snowsight** はブラウザー上の操作環境、**SnowSQL** はコマンドラインクライアント、**コネクター** はアプリケーションや他システムとの接続部品です。入口が異なっても、接続先アカウントと認証、ロール、実行ウェアハウスを正しく指定する必要があります。

| 手段 | 使う場面 | 設計時に見る点 |
| --- | --- | --- |
GUI
| Snowsight | SQL の試行、管理、結果の確認 | 利用者のロールと既定のコンテキスト |
CommandLineInterface
| SnowSQL(**Snowflakesql**) | 定型スクリプト、バッチ | 認証情報の安全な保管、終了コードとログ |
| SnowflakeCLI | コマンドラインインターフェイス |
接続方式
| コネクター | アプリケーション連携、ETL/BI 接続 | ドライバー、認証方式、接続プール |
| HTTPAPI | Snowflake REST API、SQL API |

SnowflakeCLI
声明式编程 配置文件 CI/CD

REST API

snow stage copy 下载上传

<img width="721" height="372" alt="image" src="https://github.com/user-attachments/assets/88a95d2a-df8d-4a7f-bcc4-b2bd8c47d4d3" />

Python → Connector → JDBC/ODBCドライバー → Snowflake
Python → Connector → API → Snowflake
Python → API → Snowflake
 
HTTPAPI → REST API → SQL API
REST API是HTTPAPI的一种实现
SQL API是特殊的REST API


## 1.2 セッションのコンテキスト

SQL の実行時には、現在のロール、ウェアハウス、データベース、スキーマが解決に使われます。明示して確認すると、誤った環境へオブジェクトを作る事故を減らせます。

Snowsight
<img width="619" height="70" alt="image" src="https://github.com/user-attachments/assets/eee1de20-0606-4ae0-80cb-78205c188a5f" />

```sql
USE ROLE ANALYST_ROLE;
USE WAREHOUSE ANALYTICS_WH;
USE DATABASE SALES_DB;
USE SCHEMA REPORTING;

SELECT CURRENT_ROLE(), CURRENT_WAREHOUSE(), CURRENT_DATABASE(), CURRENT_SCHEMA();
```

## 1.3 認証と接続の基本チェック
OAuth

<img width="836" height="690" alt="image" src="https://github.com/user-attachments/assets/c5616250-e448-43a2-b496-bd77d506e78d" />

重要
<img width="694" height="336" alt="image" src="https://github.com/user-attachments/assets/f2275c30-0a51-4ed1-b1b7-d3a3b3226265" />


<img width="754" height="370" alt="image" src="https://github.com/user-attachments/assets/edbd0abc-0eb8-414f-bd0c-416519f8243b" />




ネットワークポリシーを作成する
