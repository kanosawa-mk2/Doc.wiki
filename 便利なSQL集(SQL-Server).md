# 3営業日の日付を取得するSQL

```
SELECT TOP 1 date  
FROM calendar  
WHERE business_day = 1  -- 1はTRUEを表します（営業日）  
ORDER BY date  
OFFSET 3 ROWS;`
```