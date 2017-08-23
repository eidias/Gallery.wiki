## Tasks
### Add new user to admin group
1) Open SQL Server Configuration Manager  
2) Stop the running instance  
3) Add Paramerter -m; in front of the other parameters under advanced  
4) Open command prompt in the SQL Server directory  
5) Restart the SQL Express Instance  
6) Execute the following commands  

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
* MSSQLLOCALDB -> (localdb)\MSSQLLocalDB

