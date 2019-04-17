View [updated web](https://buildnumbers.wordpress.com/sqlserver/) with SQL Version codes

## How to check the SQL version installed

### Checking ERRORLOG file
Find ERRORLOG file in SQL logs folder:  
![versionInLog](../wiki/images/2019-04-17_17-04-24.png)

### Executing SQL query
```SQL
SELECT @@version
```  
![versionInQuery](../wiki/images/2019-04-17_16-41-04.png)

### On the SSMS
Check the version on the right of the instance name.  
![versionInSSMS](../wiki/images/2019-04-17_16-43-41.png)