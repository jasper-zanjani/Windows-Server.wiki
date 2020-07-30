# DSC
IaaS management of servers is possible with **Desired State Configuration (DSC)**, a feature of Windows PowerShell where script files stored on a central server can apply specific a specific configuration to nodes.
These scripts are **idempotent**, meaning that they can be applied repeatedly without generating errors.

The DSC model is composed of phases
1. **Authoring** Phase, where MOF definitions are created
2. **Staging** Phase, where declarative MOFs are staged and a Configuration calculated per node
3. **"Make It So"** Phase, where declarative Configurations are implemented through imperative providers

Components of DSC scripts include:
- **Local Configuration Manager**: engine running on the client system that received configurations from the DSC server and applies them to the target.
- **Node block** specifies the names of **target** computers.
- **Resource block** specifies settings or components and the values that the configuration script should assign to them.

DSC configurations can be deployed in two different **refresh modes** 

![](img/pullmodel.png)  | ![](img/pushmodel.png)
--- | ---
**Pull architecture**: target LCM periodically retrieves configuration from a **Pull Server**, which consolidates MOF files. | **Push architecture**: configuration is sent to target in response to explicit invocation of [`Start-DSCConfiguration`](https://docs.microsoft.com/en-us/powershell/module/psdesiredstateconfiguration/Start-DscConfiguration) on the server.

LCM has to be [configured](#tasks "Set LCM to push mode") to accept Configurations of either refresh mode.

#### PowerShell
PowerShell cmdlets for DSC are implemented in the [**psdesiredstateconfiguration**](https://docs.microsoft.com/en-us/powershell/module/psdesiredstateconfiguration/) module.
Only a very few DSC cmdlets remain supported in PowerShell 7: these are marked below.

Cmdlet |  Description
:--- | :--- 
[New-DscCheckSum](https://docs.microsoft.com/en-us/powershell/module/psdesiredstateconfiguration/New-DscCheckSum) | Creates checksum files for DSC documents and DSC resources.
[Get-DscConfiguration](https://docs.microsoft.com/en-us/powershell/module/psdesiredstateconfiguration/Get-DscConfiguration) | Gets the current configuration of the nodes.
[Publish-DscConfiguration](https://docs.microsoft.com/en-us/powershell/module/psdesiredstateconfiguration/Publish-DscConfiguration) | Publishes a DSC configuration to a set of computers.
[Restore-DscConfiguration](https://docs.microsoft.com/en-us/powershell/module/psdesiredstateconfiguration/Restore-DscConfiguration) | Reapplies the previous configuration for the node.
[Start-DscConfiguration](https://docs.microsoft.com/en-us/powershell/module/psdesiredstateconfiguration/Start-DscConfiguration) | Apply configuration to nodes
[Stop-DscConfiguration](https://docs.microsoft.com/en-us/powershell/module/psdesiredstateconfiguration/Stop-DscConfiguration) | Stops a running configuration.
[Test-DscConfiguration](https://docs.microsoft.com/en-us/powershell/module/psdesiredstateconfiguration/Test-DscConfiguration) | Tests whether the actual configuration on the nodes matches the desired configuration.
[Update-DscConfiguration](https://docs.microsoft.com/en-us/powershell/module/psdesiredstateconfiguration/Update-DscConfiguration) | Checks the pull server for an updated configuration and applies it.
[Remove-DscConfigurationDocument](https://docs.microsoft.com/en-us/powershell/module/psdesiredstateconfiguration/Remove-DscConfigurationDocument) <sup>7</sup>| Removes a configuration document from the DSC configuration store.
[Get-DscConfigurationStatus](https://docs.microsoft.com/en-us/powershell/module/psdesiredstateconfiguration/Get-DscConfigurationStatus) | Retrieves data about completed configuration runs.
[Disable-DscDebug](https://docs.microsoft.com/en-us/powershell/module/psdesiredstateconfiguration/Disable-DscDebug) | Stops debugging of DSC resources.
[Enable-DscDebug](https://docs.microsoft.com/en-us/powershell/module/psdesiredstateconfiguration/Enable-DscDebug) | Starts debugging of all DSC resources.
[Get-DscLocalConfigurationManager](https://docs.microsoft.com/en-us/powershell/module/psdesiredstateconfiguration/Get-DscLocalConfigurationManager) <sup>7</sup>| Gets LCM settings and states for the node.
[Set-DscLocalConfigurationManager](https://docs.microsoft.com/en-us/powershell/module/psdesiredstateconfiguration/Set-DscLocalConfigurationManager) <sup>7</sup>| Applies LCM settings to nodes.
[Get-DscResource](https://docs.microsoft.com/en-us/powershell/module/psdesiredstateconfiguration/Get-DscResource) | Gets the DSC resources present on the computer.
[Invoke-DscResource](https://docs.microsoft.com/en-us/powershell/module/psdesiredstateconfiguration/Invoke-DscResource) | Runs a method of a specified DSC resource.


#### Tasks
Set LCM to push mode
```powershell
[DSCLocalConfigurationManager()]
Configuration LCMConfig {
  Node localhost {
    Settings {
      RefreshMode = 'Push'
}}}
```
Install Telnet client
```powershell
Configuration InstallTelnetLocal { 
  Import-DscResource -ModuleName 'PSDesiredStateConfiguration'
  Node localhost {
    WindowsOptionalFeature InstallTelnet {
      Name = "Telnet-Client"
      Ensure = "Present"
}}}
```
Install WSL
```powershell
Configuration InstallWSLLocal { 
  Import-DscResource -ModuleName 'PSDesiredStateConfiguration'
  Node localhost   {
    WindowsOptionalFeature InstallWSL     {
      Name = "Microsoft-Windows-Subsystem-Linux"
      Ensure = "Present" 
}}}
```
