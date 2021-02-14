Below is an example SQL statement that updates a table with data from another table.

```sql
UPDATE c
SET c.FirstName = e.FirstName, c.LastName = e.LastName
FROM [Case] AS c
INNER JOIN [Employee] AS e ON c.EmployeeID = e.EmployeeID
```

The Case table is being updated to reflect names of employees from the Employee table based on records matching Employee ID.