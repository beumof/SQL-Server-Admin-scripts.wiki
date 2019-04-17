View [updated web](https://buildnumbers.wordpress.com/sqlserver/) with SQL Version codes

## How to check the SQL version installed

### Checking ERRORLOG file
Find ERRORLOG file in SQL logs folder:
```
2018-02-16 13:34:22.06 Server      Microsoft SQL Server 2016 (SP1) (KB3182545) - 13.0.4001.0 (X64)
Oct 28 2016 18:17:30 
Copyright (c) Microsoft Corporation
Developer Edition (64-bit) on Windows Server 2012 R2 Standard 6.3 <X64> (Build 9600: ) (Hypervisor)
```

### Executing SQL query
```SQL
SELECT @@version
```

### On the SSMS
Check the version on the right of the instance name.