### Q1. 2つの表「テーブルA」と「テーブルB」を比較し、「テーブルA」に存在しない行を「テーブルB」からINSERTするSQLを作成してください。
   PKの数は一つです。テーブル名、カラム名は仮の名前でよいです。

```sql
insert into テーブルA
select * 
from   テーブルB TAB_B
where not exists(
    select 'X' 
    from   テーブルA TAB_A
    where  TAB_A.キー = TAB_B.キー
)

