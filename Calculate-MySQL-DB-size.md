## Запрос для подсчета размера баз в MySQL
```sql
SELECT table_schema AS "Database", 
ROUND(SUM(data_length + index_length) / 1024 / 1024, 2) AS "Size (MB)" 
FROM information_schema.TABLES 
GROUP BY table_schema
ORDER BY Size (MB) desc;
```
## пример работы запроса

![image](https://github.com/user-attachments/assets/8782fe61-3c56-4985-ae5a-f4fad8491b26)
