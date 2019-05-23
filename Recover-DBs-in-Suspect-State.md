Sometimes when recovering a drive, you can find some DBs in Suspect status.

## How to solve it
Use this script to check all DBs in SQL instance that are in suspect status and try to repair them automatically.  
Remember to check the output, there could be some corruption and in that case, it's always better to restore a backup.

[SQLInstance_RecoverAllDBsInSuspectState.sql](https://github.com/beumof/SQL-Server-Admin-scripts/blob/master/SQLInstance_RecoverAllDBsInSuspectState.sql)

Use the following script if you just need to recover one DB:

[DB_RepairADBInSuspectState.sql](https://github.com/beumof/SQL-Server-Admin-scripts/blob/master/DB_RepairADBInSuspectState.sql)

## Troubleshooting
If for any reason, your checkdb command is been sacrified because of a deadlock.  
Increase the priority running this command and re-execute:
```SQL
SET DEADLOCK_PRIORITY_HIGH
GO
```