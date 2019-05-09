## Check ownership of all objects in a DB
Execute this script (you can use it also to filter by user)  
[Users/CheckObjectsOwnership.sql](https://github.com/beumof/SQL-Server-Admin-scripts/blob/master/Users/CheckObjectsOwnership.sql)

![CheckObjects](../wiki/images/2019-05-09_10-57-45.png)

To check it you can change one ownership: 
```SQL
ALTER AUTHORIZATION ON OBJECT::SCHEMA.OBJECT TO [USERNAME]
```
## Recommended readings
[stackexchange article](https://dba.stackexchange.com/questions/33551/can-i-retrieve-all-database-objects-owned-by-a-particular-user)