Below is an example SQL statement that gets table names from a database.

```sql
/* Get all table names from specific database */
SELECT TABLE_NAME
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_TYPE = 'BASE TABLE' AND TABLE_CATALOG='Put database name here'
ORDER BY TABLE_NAME
```