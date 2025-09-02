# 参考リンク
- [SHIFT the Oracle](https://www.shift-the-oracle.com/)

- [6 SQL Developerチュートリアル: 小規模データベースのオブジェクトの作成](https://docs.oracle.com/cd/F51516_01/rptug/sql-developer-tutorial.html#GUID-FB797652-CEBA-48DC-81BE-23F4DD13A20A)

- [[Oracle SQL Developerを用いたデータベースユーザ作成方法について](https://blog.logical.co.jp/entry/2021/08/20/135808)](https://blog.logical.co.jp/entry/2021/08/20/135808)

- [意外と知らない!? Export/Importの基礎](https://www.oracle.com/jp/a/tech/docs/technical-resources/20100908-expimp-beginner.pdf)

- [[Oracle SQL Developer を使ってサンプルスキーマの SCOTT を RDS for Oracle にインポートしてみた](https://blog.serverworks.co.jp/sqldeveloper-import)](https://blog.serverworks.co.jp/sqldeveloper-import)

- [ユージ＆ギョータの実践データベース講座](https://www.oracle.com/jp/techincal-resource/article/jissenn12c/jissen12c.html)


- [データベースの構築と初期設定](https://www.shift-the-oracle.com/config/)
- [SQL*Plus の使い方](https://www.shift-the-oracle.com/sqlplus/)

# 動画
- [Oracle Database入門 - 概要編](https://www.youtube.com/watch?v=92_F6bMX2r8&ab_channel=JapanOracleDevelopers)
- [Oracle Database入門 - データベース構築編](https://www.youtube.com/watch?v=OKGyf8ta3Ys&ab_channel=JapanOracleDevelopers)
- [Oracle Database入門 - データベース設定編](https://www.youtube.com/watch?v=MDD9A1QAUqg&ab_channel=JapanOracleDevelopers)
- [Oracle Database入門 - アーキテクチャ編](https://www.youtube.com/watch?v=D0zr8Xiof1Q&ab_channel=JapanOracleDevelopers)
- [Oracle Database入門 - バックアップ・リカバリ編](https://www.youtube.com/watch?v=mEMuvnfhb18&ab_channel=JapanOracleDevelopers)
- [Oracle Data Pumpによるエクスポートとインポート](https://www.youtube.com/watch?v=ysJdrpuwkNY&ab_channel=JapanOracleDevelopers)


# SQL Developer でSQLを生成
オブジェクト（テーブル/ビュー）をSQLワークシートにドラッグ＆ドロップする
この方法で簡単にSELECT文を生成できます。

**手順:**

1. SQL Developerを開き、接続したいデータベースに接続します。

1. 左側の「接続」ナビゲータペインで、SELECT文を生成したいテーブルまたはビューを見つけます。

1. そのテーブルまたはビューをSQLワークシートにドラッグ＆ドロップします。

1. ドラッグ＆ドロップすると、いくつかのオプションが表示されます。

` 「Insert into ...」`
` 「Update ...」`
` 「Delete from ...」`
` 「Select ...」`
` 「Select * from ...」`
` 「PL/SQL Block」`


* ここで「Select ...」または「Select * from ...」を選択します。

1. 「Select ...」 を選択すると、テーブルの全列を含むSQL文が生成されます。
1. 「Select * from ...」 を選択すると、SELECT * FROM テーブル名; というシンプルなSQL文が生成されます。
1. 選択したSQL文がSQLワークシートに貼り付けられます。必要に応じてカスタマイズし、実行します。


# エクセルでSQLを動的に生成


#### （シングルクォート） +（値） + （シングルコード ＋カンマ）<br>
_"insert into member values ("_ _&_ **"'" & $B3 & "',"** _&_ **"'" & $C3 & "',"** _&_ **"'" & $D3 & "'"**  _&")"_

#### カラム追加（削除フラグ）
```sql
ALTER TABLE dept ADD (DELETE_FLAG NUMBER(1,0) DEFAULT 0 NOT NULL);
```


