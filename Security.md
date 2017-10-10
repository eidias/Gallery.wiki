## Authentication
* User in HttpContext
* WindowsIdentity of application
* Authentication Module?
* Windows Authentication, AuthPersist (prevent repeated auth requests)
* BUILTIN only for local Windows groups like "Users" or "Administrators"
## Certificate stores
* Edge and Chrome use the Windows Certificate Store i.e. relevant for Client Authentication Certificates
* FF uses its own certificate store -> Can be a bit tricky when you request a code signing certificate
## Other topics
* GeoBlocking
* Captchas
* Cert store of the build agent? Assembly manifest signing
* Strong naming (Justification?)
* [Bcrypt](https://github.com/BcryptNet/bcrypt.net)

