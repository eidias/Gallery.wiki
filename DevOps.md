## IIS
* [URL Rewrite Module Configuration Reference](http://www.iis.net/learn/extensions/url-rewrite-module/url-rewrite-module-configuration-reference)
* [Description of default permissions and user rights for IIS 7.0, IIS 7.5, and IIS 8.0] (https://support.microsoft.com/en-us/kb/981949)
## Git/GitHub
GitHub short intro -> Repo / Gist, Staging, Push, Pull, Sync, Fork, Clone
Staging = Changes that will be committed
Amend previous commit
Repo names, repo layouts
Fowler, dotnetlayout.md https://gist.github.com/davidfowl/ed7564297c61fe9ab814
md = markdown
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

