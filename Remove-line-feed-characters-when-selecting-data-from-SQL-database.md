Below is an example SQL statement that removes line feed characters when selecting data from a database.

```sql
/* Get case notes without line feed characters */
SELECT ID, REPLACE(REPLACE(Notes, char(10), ''), char(13), '') AS 'Notes'
FROM [CaseNotes]
ORDER BY ID;
```

A line feed is char(10). A carriage return is char(13).