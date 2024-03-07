# 3営業日の日付を取得するSQL

```
SELECT TOP 1 date  
FROM calendar  
WHERE business_day = 1  -- 1はTRUEを表します（営業日）  
ORDER BY date  
OFFSET 3 ROWS;
```

# 姓名を結合するSQL
```
SELECT 
    COALESCE(CONCAT_WS(' ', FirstName, LastName), FirstName, LastName) AS Fullname
FROM 
    YourTableName;
```


# 姓名ニックネームを結合するSQL
```
SELECT 
    COALESCE(CONCAT_WS(' ', FirstName, LastName, NickName), 
             CONCAT_WS(' ', FirstName, LastName), 
             CONCAT_WS(' ', FirstName, NickName), 
             CONCAT_WS(' ', LastName, NickName),
             FirstName,
             LastName,
             NickName) AS FullName
FROM 
    YourTableName;
```

# カンマ区切りのカラムの中に特定のカラムが含まれるか調べるSQL
```
SELECT *
FROM YourTableName
WHERE EXISTS (
    SELECT 1
    FROM STRING_SPLIT(CommaSeparatedColumn, ',')
    WHERE RTRIM(LTRIM(value)) IN ('特定の文字列1', '特定の文字列2', '特定の文字列3')
);
```

# カンマ区切りのカラムの中に特定のカラムが含まれるか調べるSQL(古いバージョン用)
```
SELECT *
FROM YourTableName
WHERE ',' + CommaSeparatedColumn + ',' LIKE '%,特定の文字列1,%'
    OR ',' + CommaSeparatedColumn + ',' LIKE '%,特定の文字列2,%'
    OR ',' + CommaSeparatedColumn + ',' LIKE '%,特定の文字列3,%';
SELECT *
```
