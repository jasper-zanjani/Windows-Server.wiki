[cmdkey /add]: #cmdkey '```&#10;C:\>cmdkey /add&#10;```&#10;Add a user name and password to the list'
[cmdkey /generic]: #cmdkey '```&#10;C:\>cmdkey /generic&#10;```&#10;Add generic credentials to the list'
[cmdkey /smartcard]: #cmdkey '```&#10;C:\>cmdkey /smartcard&#10;```&#10;Retrieves the credential from a smart card'
[cmdkey /user]: #cmdkey '```&#10;C:\>cmdkey /user&#10;```&#10;Specify user or account name to store with this entry.'
[cmdkey /pass]: #cmdkey '```&#10;C:\>cmdkey /pass&#10;```&#10;Specify password to store with this entry'
[cmdkey /delete]: #cmdkey '```&#10;C:\>cmdkey /delete&#10;```&#10;Delete a user name and password from the list.'
[cmdkey /list]: #cmdkey '```&#10;C:\>cmdkey /list&#10;```&#10;Display the list of stored user names and credentials.'

[`add`][cmdkey /add]
[`delete`][cmdkey /delete]
[`generic`][cmdkey /generic]
[`list`][cmdkey /list]
[`pass`][cmdkey /pass]
[`smartcard`][cmdkey /smartcard]
[`user`][cmdkey /user]

Add a user name and password for user `Mikedan` to access computer `Server01` with the password `Kleo` <sup>[docs.microsoft.com](https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/cmdkey "cmdkey")
```cmd
cmdkey /add:server01 /user:mikedan /pass:Kleo
```
