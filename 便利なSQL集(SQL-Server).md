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