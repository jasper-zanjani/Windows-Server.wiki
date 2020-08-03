Replicate an AD-integrated DNS zone to specific DCs <sup>[ref](# "PluralSight 70-741 course: 027. Primary Zones and Active Directory integrated zones")
```cmd
dnscmd . /CreateDirectoryPartition FQDN
```
Enable GlobalNames zone support
```cmd
dnscmd <servername> /config /enableglobalnamessupport 1
```
Observe status of socket pool
```cmd
dnscmd /info /socketpoolsize
``` 
Configure DNS socket pool size (0 through 10,000)
```cmd
dnscmd /Config /SocketPoolSize <value>
```
