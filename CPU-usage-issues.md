## Determine if CPU high usage is due to SQL services
First check if the issue is due to SQL server: [SQLProcesses_SQLPercentage.sql](https://github.com/beumof/SQL-Server-Admin-scripts/blob/master/Processes/SQLProcesses_SQLPercentage.sql)  
![SQLServerPercentage](../wiki/images/2019-04-17_17-19-46.png)
## Find which SQL process is causing the issue
Use: [SQLProcesses_ActiveProcesses+QueryPlan.sql](https://github.com/beumof/SQL-Server-Admin-scripts/blob/master/Processes/SQLProcesses_ActiveProcesses%2BQueryPlan.sql)  
![SQLServerPercentage](../wiki/images/2019-04-17_17-23-11.png)

Or use this other one: [SQLProcesses_ActiveProcesses.sql](https://github.com/beumof/SQL-Server-Admin-scripts/blob/master/Processes/SQLProcesses_ActiveProcesses.sql)  
![SQLServerPercentage](../wiki/images/2019-04-17_17-25-01.png)

Other option: [SQLProcesses_MostCPUbyHandle.sql](https://github.com/beumof/SQL-Server-Admin-scripts/blob/master/Processes/SQLProcesses_MostCPUbyHandle.sql)  
![SQLServerPercentage](../wiki/images/2019-04-17_17-25-58.png)
## Recommended readings
* [LogicalRead website](https://logicalread.com/troubleshoot-high-cpu-sql-server-pd01/#.XHUstohKiM8)
* [Don Castelino: SQL High CPU troubleshooting checklist](https://blogs.msdn.microsoft.com/docast/2017/07/30/sql-high-cpu-troubleshooting-checklist/)