基本操作

インポート

バックアップ

リストア

### imageのインポート
```
UPDATE TAB_NAME
SET IMAGE_COL = (SELECT BulkColumn FROM OPENROWSET(BULK N'C:\work\sample.jpg', SINGLE_BLOB) AS [image1])
WHERE SEQ =　1;
```
**インポートファイルはSQLServerのインストールされているPCに配置**