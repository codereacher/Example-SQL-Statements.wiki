Below is an example SQL statement that creates a SQL Server login and database user.

```sql
CREATE LOGIN ExampleUser WITH PASSWORD = 'EnterPasswordHere';
CREATE USER ExampleUser FOR LOGIN ExampleUser ;
EXEC sp_addrolemember 'db_owner', 'ExampleUser '
```

The SQL Server login "ExampleUser" and password is created and then the user "ExampleUser" is created with db_owner role.