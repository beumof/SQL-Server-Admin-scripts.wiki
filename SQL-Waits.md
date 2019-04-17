## Types of Waits
Check [sys.dm_os_wait_stats (Transact-SQL)](https://docs.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/sys-dm-os-wait-stats-transact-sql?view=sql-server-2017) to see the full list (SQL Server 2017)

Wait statistics can be checked using sys.dm_os_wait_stats DMV.
These statistics are not persisted across SQL Server restarts, and all data is cumulative since the last time the statistics were reset or the server was started.

```SQL
--Reset to zero Wait statistics
DBCC SQLPERF ('sys.dm_os_wait_stats', CLEAR);  
GO  
```