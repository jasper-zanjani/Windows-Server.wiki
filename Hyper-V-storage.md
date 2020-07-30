# Hyper-V storage
[checkpoint]: #hyper-v-storage 'checkpoint&#10;Captured image of the state, data, and hardware configuration of a virtual machine at a specific moment in time.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 228'
[production checkpoint]: #hyper-v-storage 'production checkpoint&#10;Feature of Windows Server 2016 Hyper-V that uses the Volume Shadow Copy Service in Windows or File System Freeze in Linux to create a snapshot of the data of a VM without saving memory state.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 230'
[differencing disk]: #hyper-v-storage 'differencing disk&#10;Paired with a baseline virtual disk image to preserve it in its original state.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 223'
[VHD set]: #hyper-v-storage 'VHD set&#10;Shared virtual drive option new in Windows Server 2016, that allows resizing, migration, backup, and replication from the host server, none of which are possible with shared VHDX files.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 222'
[pass-through disk]: #hyper-v-storage 'pass-through disk&#10;virtual disk that points to a virtual disk&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 225'


The New Virtual Machine Wizard presents different options for Generation 1 vs. Generation 2 VMs.
- **Generation 1** VMs provide two IDE controllers, which host the hard drive and a DVD drive, and an unpopulated SCSI controller which can host additional disks.
- **Generation 2** VMs, however, have only a single SCSI controller, which hosts all virtual drives.

A new VHD can be created using 
- Hyper-V Manager through the New Virtual Hard Disk Wizard
- Disk Management (`diskmgmt.msc`), however the option to create a [differencing][differencing disk] disk is not available, nor can specific block or sector size be specified
- PowerShell

Shared virtual disk files are preferably created as [VHD sets][VHD set].
[Pass-through][pass-through disk] disks make exclusive use of a physical disk. <sup>[pwsh](pwsh.md#pass-through-disk)</sup>

[**Standard checkpoints**][checkpoint] (previously known as "snapshots" in Windows Server 2012 and before) with the extensions AVHD or AVHDX save the state, data, and hardware configuration of a VM.
They are recommended for development and testing but are not a replacement for backup software nor recommended for production environmentsj, because restoring them in a production environment will interrupt running services.
[**Production checkpoints**][production checkpoint] do not save memory state, but use **Volume Shadow Copy Service** (Windows) or **File System Freeze** (Linux) inside the guest to create "point in time" images of the VM.
