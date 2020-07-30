# Data deduplication
[Data deduplication]: # 'Data deduplication&#10;role service in Windows Server 2016 that conserves storage space on an NTFS volume by locating redundant data and storing only one copy of that data instead of multiple copies; ReFS support was introduced with Windows Server version 1709&#10;Data deduplication replaces the earlier Single Instance Store (SIS) technology in earlier versions of Windows Server.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 155'
[chunk store]: # 'chunk store&#10;separate area of the disk where unique chunks are kept&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 158'
[reparse point]: # 'reparse point&#10;special tag that replaces the location of a chunk that already exists in the store&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 158'
[churn]: # 'churn&#10;accumulation of unoptimized files due to the workload of the volume&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 158'
[garbage collection]: # 'garbage collection&#10;job that searches the chunk store for chunks that no longer have reparse points associatd with them, typically due to modified or deleted files&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 158'
[integrity scrubbing]: # 'integrity scrubbing&#10;job that searches for damage or corruption in the chunk store, replacing missing data with mirror or parity data&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 158'
[unoptimization]: # 'unoptimization&#10;job that restores all of the optimized files on a volume to their original states, disabling Data Deduplication for that volume in the process&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 159'

[**Data deduplication**][Data deduplication] ("dedup") is a role service that conserves storage space by storing only one copy of redundant chunks of files.
Data duplication is appropriate to specific workloads, like backup volumes and file servers.
It is not appropriate for database storage or operating system data or boot volumes.
> Data deduplication **had required NTFS**, although ReFS is supported since 1709.

[Enable-DedupVolume]: pwsh.md#enable-dedupvolume '```&#10;Enable-DedupVolume&#10;```&#10;Enables data deduplication on one or more volumes.'

Data deduplication runs as a low-priority background process when the system is idle, by default; however its behavior can be [configured][Enable-DedupVolume] based on its intended usage.
Deduplication works by scanning files, and breaking them into unique **chunks** of various sizes that are collected in a [chunk store][chunk store].
The original locations of chunks are replaced by [reparse points][reparse point].
When a file is recently written, it is written in the standard, unoptimized form; the accumulation of such files is known as [churn][churn].
Other jobs associated with deduplication include [garbage collection][garbage collection], [integrity scrubbing][integrity scrubbing], and (when disabling deduplication) [unoptimization][unoptimization].

There are several deployment scenarios considered for data deduplication:
- **General purpose file servers** Users often store multiple copies of the same, or similar, documents and files. Up to 30-50% of this space can be reclaimed using deduplication.
- **Virtualized Desktop Infrastructre (VDI) deployments** Virtual hard disks that are used for remote desktops are essentially identical. Data Deduplication can also amelioriate the drop in storage performance when many users simultaneously log in at the start of the day, called a **VDI boot storm**.
- **Backup** snapshots are an ideal deployment scenario because of the data is so duplicative.

Deduplication is especially useful for disk drive backups, since snapshots typically differ little from each other.
### PowerShell
PowerShell support for Data deduplication is implemented in the **deduplication** module.

Cmdlet | Description
:--- | :---
[Expand-DedupFile](https://docs.microsoft.com/en-us/powershell/module/deduplication/Expand-DedupFile ) | Expands an optimized file into its original location.
[Measure-DedupFileMetadata](https://docs.microsoft.com/en-us/powershell/module/deduplication/Measure-DedupFileMetadata ) | Measures potential disk space on a volume.
[Get-DedupJob](https://docs.microsoft.com/en-us/powershell/module/deduplication/Get-DedupJob ) | Returns status and information for currently running or queued deduplication jobs.
[Start-DedupJob](https://docs.microsoft.com/en-us/powershell/module/deduplication/Start-DedupJob ) | Starts a data deduplication job.
[Stop-DedupJob](https://docs.microsoft.com/en-us/powershell/module/deduplication/Stop-DedupJob ) | Cancels one or more specified data deduplication jobs.
[Get-DedupMetadata](https://docs.microsoft.com/en-us/powershell/module/deduplication/Get-DedupMetadata ) | Returns metadata for volumes that have data deduplication metadata.
[Get-DedupSchedule](https://docs.microsoft.com/en-us/powershell/module/deduplication/Get-DedupSchedule ) | Returns the deduplication job schedule defined on the computer.
[New-DedupSchedule](https://docs.microsoft.com/en-us/powershell/module/deduplication/New-DedupSchedule ) | Creates a data deduplication schedule.
[Remove-DedupSchedule](https://docs.microsoft.com/en-us/powershell/module/deduplication/Remove-DedupSchedule ) | Deletes a deduplication schedule.
[Set-DedupSchedule](https://docs.microsoft.com/en-us/powershell/module/deduplication/Set-DedupSchedule ) | Changes configuration settings for data deduplication schedules.
[Get-DedupStatus](https://docs.microsoft.com/en-us/powershell/module/deduplication/Get-DedupStatus ) | Returns deduplication status for volumes that have data deduplication metadata.
[Update-DedupStatus](https://docs.microsoft.com/en-us/powershell/module/deduplication/Update-DedupStatus ) | Scans volumes for fresh data deduplication savings.
[Disable-DedupVolume](https://docs.microsoft.com/en-us/powershell/module/deduplication/Disable-DedupVolume ) | Disables data deduplication activity on one or more volumes.
[Enable-DedupVolume](https://docs.microsoft.com/en-us/powershell/module/deduplication/Enable-DedupVolume ) | Enable deduplication for a volume
[Get-DedupVolume](https://docs.microsoft.com/en-us/powershell/module/deduplication/Get-DedupVolume ) | Returns deduplication volumes that have data deduplication metadata.
[Set-DedupVolume](https://docs.microsoft.com/en-us/powershell/module/deduplication/Set-DedupVolume ) | Changes data deduplication settings on one or more volumes.
