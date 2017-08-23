## Reference
* [URL Rewrite Module Configuration Reference](http://www.iis.net/learn/extensions/url-rewrite-module/url-rewrite-module-configuration-reference)
* [Description of default permissions and user rights for IIS 7.0, IIS 7.5, and IIS 8.0] (https://support.microsoft.com/en-us/kb/981949)
### Windows Authentication for IIS and SQL Server
Using IIS as webserver and SQL Server as database is really a common scenario. The question is how do you authenticate IIS against the database? 
Simple answer: Either you can use Windows Authentication or you should forget it. Operating SQL Server in mixed mode gets you directly in password hell. You must have an "sa" account and manage its password and you need a SQL Server account for every single connection. No need to mention that you have to manage this password also and tehn you need to go and encrypt connection strings...
* [Introduction to Kerberos Authentication](http://blogs.msdn.com/b/chiranth/archive/2014/04/17/setting-up-kerberos-authentication-for-a-website-in-iis.aspx)
* [Setting up Kerberos Authentication for a Website in IIS](https://blogs.msdn.microsoft.com/chiranth/2013/09/20/all-about-kerberos-the-three-headed-dog-with-respect-to-iis-and-sql)
## URL Rewriting
    RewriteCond %{HTTP_HOST} ^www\.example\.com
    RewriteCond %{REQUEST_URI} !^/example
    Rewriterule ^(.*)$ /example/$1
## WebDeploy
### Sample commands
    msdeploy -verb:sync -source:dirpath=c:\Site1 -dest:dirpath=c:\Site2,ignoreErrors=0x80070005
    msdeploy -verb:sync -source:contentPath="C:\Test1" -dest:contentPath="C:\Test2" -postSync:runcommand="c:\MyBatchFile.bat"
    msdeploy -verb:sync -source:contentPath="C:\Test1" -dest:contentPath="C:\Test2" -preSync:runcommand="c:\MyBatchFile.bat"
    msdeploy -whatif -verb:sync -source:contentPath=c:\inetpub\Site1 -dest:contentPath=C:\Inetpub\Site2
    msdeploy.exe -verb:sync -source:iisApp=mySite -dest:auto,computername=<publishUrl> -enableRule:AppOffline
    msdeploy -verb:sync -source:apphostconfig="Default Web Site" -dest:apphostconfig="Default Web Site",computername=Server1 -dest:apphostconfig="Default Web Site" -whatif > msdeploysync.log
    msdeploy -verb=sync -source=metakey=/lm/w3svc/1 -dest=metakey=/lm/w3svc/2 -verbose

## Background Intelligent Transfer Service (BITS)
Start by reading the overview [here](http://technet.microsoft.com/en-us/library/dn282296.aspx).
### Components
* Bits IIS Extensions
* Bits Notifications
* Bits Compact Server for Domain internal stuff only
### Advantage of BITS over FTP
* Uses HTTPS
* Easier to implement behind firewalls (PASV)
* Uses a separate VERB -> Fine grained authorizations
* Notifications
* Resilient Down/Uploads
* Implemented in the OS and used e.g. for Windows Updates

