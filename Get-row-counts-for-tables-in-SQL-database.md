Below are example SQL statements that get row counts for tables in a database.

```sql
/* Get row counts for every table */
SELECT t.name AS TableName, i.rows AS RowCount
FROM sysobjects AS t, sysindexes AS i
WHERE t.xtype = 'U' AND i.id = t.id AND i.indid IN (0,1)
ORDER BY TableName;


/* Get row counts for specific tables */
SELECT t.name AS TableName, i.rows AS RowCount
FROM sysobjects AS t, sysindexes AS i
WHERE t.xtype = 'U' AND i.id = t.id AND i.indid IN (0,1)
AND t.name
IN 
(
'Add table name here', 'Add another table name here'
)
ORDER BY TableName;
```