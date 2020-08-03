Cmdlet | Description
:--- | :---
[Start-WBApplicationRecovery](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Start-WBApplicationRecovery ) | Starts an application recovery operation.
[Resume-WBBackup](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Resume-WBBackup ) | Resumes a backup operation to a removable device after you add media to the device.
[Start-WBBackup](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Start-WBBackup ) | Starts a one-time backup operation.
[Get-WBBackupSet](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Get-WBBackupSet ) | Gets backups for a server from a location that you specify.
[Remove-WBBackupSet](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Remove-WBBackupSet ) | Deletes backups from a target catalog, a system catalog, or both.
[Add-WBBackupTarget](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Add-WBBackupTarget ) | Adds a backup target to a backup policy.
[Get-WBBackupTarget](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Get-WBBackupTarget ) | Gets backup storage locations that you specified as part of a backup policy.
[New-WBBackupTarget](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/New-WBBackupTarget ) | Creates a backup target object.
[Remove-WBBackupTarget](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Remove-WBBackupTarget ) | Removes backup storage locations from a backup policy.
[Get-WBBackupVolumeBrowsePath](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Get-WBBackupVolumeBrowsePath ) | Mounts a volume inside a backup so that you can browse the files on the volume.
[Add-WBBareMetalRecovery](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Add-WBBareMetalRecovery ) | Adds items to a backup policy so that backups that use the policy can perform bare metal recoveries.
[Get-WBBareMetalRecovery](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Get-WBBareMetalRecovery ) | Indicates whether or not a backup policy can perform bare metal recoveries from backups.
[Remove-WBBareMetalRecovery](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Remove-WBBareMetalRecovery ) | Removes a request to include items that implement bare metal recovery from the current backup policy.
[Remove-WBCatalog](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Remove-WBCatalog ) | Removes the backup catalog from the local computer.
[Restore-WBCatalog](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Restore-WBCatalog ) | Recovers a backup catalog for the local computer from a storage location.
[Get-WBDisk](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Get-WBDisk ) | Gets a list of internal and external disks that are online for the local computer.
[Start-WBFileRecovery](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Start-WBFileRecovery ) | Starts a file recovery operation.
[Add-WBFileSpec](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Add-WBFileSpec ) | Adds a backup file specification to a backup policy.
[Get-WBFileSpec](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Get-WBFileSpec ) | Gets the list of backup file specifications associated with a backup policy.
[New-WBFileSpec](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/New-WBFileSpec ) | Creates a backup file specification.
[Remove-WBFileSpec](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Remove-WBFileSpec ) | Removes a backup file specification from a backup policy.
[Start-WBHyperVRecovery](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Start-WBHyperVRecovery ) | Starts recovery of a hv_win8_2 virtual machine.
[Get-WBJob](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Get-WBJob ) | Gets the current backup operation.
[Stop-WBJob](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Stop-WBJob ) | Stops the current backup or recovery job.
[Get-WBPerformanceConfiguration](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Get-WBPerformanceConfiguration ) | Retrieves the current volume backup performance settings.
[Set-WBPerformanceConfiguration](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Set-WBPerformanceConfiguration ) | Sets the current volume backup performance settings.
[Get-WBPolicy](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Get-WBPolicy ) | Retrieves the current backup policy for the computer.
[New-WBPolicy](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/New-WBPolicy ) | Creates a backup policy object.
[Remove-WBPolicy](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Remove-WBPolicy ) | Removes the backup policy.
[Set-WBPolicy](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Set-WBPolicy ) | Sets the backup policy for scheduled backups.
[Get-WBSchedule](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Get-WBSchedule ) | Retrieves the current schedule for backups.
[Set-WBSchedule](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Set-WBSchedule ) | Sets the current schedule for backups.
[Get-WBSummary](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Get-WBSummary ) | Retrieves the history of backup operations on the computer.
[Add-WBSystemState](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Add-WBSystemState ) | Adds the system state components to the backup policy.
[Get-WBSystemState](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Get-WBSystemState ) | Gets a Boolean value that indicates whether system state recovery was added to the backup policy.
[Remove-WBSystemState](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Remove-WBSystemState ) | Removes the system state components from the backup policy.
[Start-WBSystemStateRecovery](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Start-WBSystemStateRecovery ) | Starts a system state recovery operation.
[Add-WBVirtualMachine](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Add-WBVirtualMachine ) | Adds a list of virtual machines to the backup policy.
[Get-WBVirtualMachine](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Get-WBVirtualMachine ) | Gets all virtual machines and components from the backup policy.
[Remove-WBVirtualMachine](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Remove-WBVirtualMachine ) | Removes the list of virtual machines from the backup policy.
[Add-WBVolume](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Add-WBVolume ) | Adds the list of source volumes to the backup policy.
[Get-WBVolume](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Get-WBVolume ) | Retrieves a list of volumes.
[Remove-WBVolume](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Remove-WBVolume ) | Removes the volume from the backup policy.
[Resume-WBVolumeRecovery](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Resume-WBVolumeRecovery ) | Resumes a volume recovery operation from a removable device and specific media.
[Start-WBVolumeRecovery](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Start-WBVolumeRecovery ) | Starts a volume recovery operation.
[Get-WBVssBackupOption](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Get-WBVssBackupOption ) | Retrieves a VSS setting from the backup policy.
[Set-WBVssBackupOption](https://docs.microsoft.com/en-us/powershell/module/windowsserverbackup/Set-WBVssBackupOption ) | Sets a value that determines the VSS setting in the backup policy.
