## Check ownership of all objects in a DB
Execute this script (you can use it also to filter by user)  
[Users/CheckObjectsOwnership.sql](https://github.com/beumof/SQL-Server-Admin-scripts/blob/master/Users/CheckObjectsOwnership.sql)

![CheckObjects](../images/2019-05-09_10-57-45.png)

To check it you can change one ownership: 
```SQL
ALTER AUTHORIZATION ON OBJECT::SCHEMA.OBJECT TO [USERNAME]
```
## Recommended readings
[MS SQL Server official website: Ownership Chains](https://docs.microsoft.com/en-us/previous-versions/sql/sql-server-2008-r2/ms188676%28v=sql.105%29)