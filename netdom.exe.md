Rename a computer
```
netdom renamecomputer %computername% /newname: newcomputername
```
Join a computer to a domain <sup>cf. [`Add-Computer`](Microsoft.Powershell.Management), Zacker: 21</sup>
```
netdom join %computername% /domain: domainname /userd: username /password:*
```
