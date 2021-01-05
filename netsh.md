Enable port forwarding ("`portproxy`") to a WSL2 distribution ([src](https://docs.microsoft.com/en-us/windows/wsl/compare-versions#accessing-a-wsl-2-distribution-from-your-local-area-network-lan))
```cmd
netsh interface portproxy add v4tov4 listenaddress=0.0.0.0 listenport=2222 connectaddress=172.23.129.80 connectport=2222
```
Configure DNS to be dynamically assigned
```cmd
netsh interface ip set dns "Wi-Fi" dhcp
```
Delete Wi-Fi profiles
```cmd
netsh wlan delete profile name=*
```
Turn off Windows firewall
```cmd
netsh advfirewall set allprofiles state off
```
Enable firewall rule group 
```cmd
netsh advfirewall firewall set rule group=”File and Printer Sharing” new enable=yes
```
Show Wi-Fi passwords ([src](https://helpdeskgeek.com/how-to/find-the-wifi-password-in-windows-10-using-cmd/ "Find the WiFi Password in Windows 10 Using CMD")
```cmd
netsh wlan show profile wifi key=clear
```
Check/reset WinHTTP proxy 
```cmd
netsh winhttp show proxy
netsh winhttp reset proxy
```
