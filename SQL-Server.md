## Articles
* [JSON in SQL Server 2016](https://blogs.technet.microsoft.com/dataplatforminsider/2016/01/05/json-in-sql-server-2016-part-1-of-4/)
* [Query Notifications in SQL Server](https://docs.microsoft.com/en-us/dotnet/framework/data/adonet/sql/query-notifications-in-sql-server)
## Tasks
### Add new user to admin group
Open SQL Server Configuration Manager  
Stop the running instance  
Add Paramerter -m; in front of the other parameters under advanced  
Open command prompt in the SQL Server directory  
Restart the SQL Express Instance  
Execute the following commands  

    cd "\Program Files\Microsoft SQL Server\MSSQL10.SQLEXPRESS\MSSQL\Binn"
    sqlcmd -S .\SQLEXPRESS -E
    CREATE LOGIN [BUILTIN\Administrators] FROM WINDOWS
    GO
    EXEC sp_addsrvrolemember @loginame='BUILTIN\Administrators', @rolename='sysadmin'
    GO

Stop the instance  
Remove the -m; parameter  
Restart the instance  
## Connection strings
Use the "Application Name" in Connection Strings for Activity Monitor or Dynamic Management Views  

    MSSQLLOCALDB -> (localdb)\MSSQLLocalDB
    EXPRESS -> (local)\SQLEXPRESS
    STANDARD -> (local)\MSSQLSERVER

## Commands
Mark a table as system object  

    EXEC sp_ms_marksystemobject 'TableName' Go
Last inserted index plus one (make reusable with a scalar valued function)

    UPDATE Counter
    SET LastValue = LastValue + 1
    OUTPUT INSERTED.LastValue INTO @variable
    WHERE Type = 'Customer';


