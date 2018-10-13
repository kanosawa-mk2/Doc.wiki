[SQL Fiddle](http://sqlfiddle.com/)

### Q1. 2つの表「テーブルA」と「テーブルB」を比較し、「テーブルA」に存在しない行を「テーブルB」からINSERTするSQLを作成してください。
2つのテーブルの構造は同じです。テーブルのPKの数は一つです。SQLのテーブル名、カラム名は仮の名前でよいです。

```sql
insert into テーブルA
select * 
from   テーブルB TAB_B
where not exists(
    select 'X' 
    from   テーブルA TAB_A
    where  TAB_A.キー = TAB_B.キー
)
```

### Q2. 以下のSQLを実行した場合の結果を答えなさい。

select * from table1 order by 2 desc

#### テーブルデータ
| カラム1 | カラム2 | カラム3 |
|:-----------|:------------|:------------|
|a|1|あ| 
|b|9|A|
|c|0|a|
|d|null|0|  

```
問題の条件不足
Oracleの場合、null→0→1→9
SQL Serverの場合、0→1→9→null
My SQLの場合、null→0→1→9
```

# 以下からは、OracleもしくはSQL Serverで回答