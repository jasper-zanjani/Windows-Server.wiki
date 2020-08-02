[NUMA]: #vm-configuration 'Non-Uniform Memory Access (NUMA)&#10;system architecture used to increase memory efficiency in computers with multiple processors by dividing logical processors and memory into NUMA nodes, with each node containing one or more logical processors and the region of memory closest to them&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 189'
[NUMA ratio]: #vm-configuration 'NUMA ratio&#10;difference between accessing local and remote memory for any processor&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 189'
[Smart paging]: #vm-configuration 'Smart paging&#10;Hyper-V feature that enables the host server to compensate when its memory is overcommitted by using disk space for memory paging only during the boot sequence&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 192'
[Resource metering]: #vm-configuration 'Resource metering&#10;Hyper-V feature that makes it possible to track the resources a VM uses as it operates&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 193'
[DDA]: #vm-configuration 'Discrete Device Assignment (DDA)&#10;Hyper-V feature that enables passthrough of any PCI Express device, including GPUs or network adapters&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 212'
[Integration Services]: #vm-configuration 'Integration Services&#10;software package containing drivers and other components that runs on a guest operating system, enabling it to communicate with the Hyper-V host server&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 195'
[LIS]: #vm-configuration 'Linux Integration Services (LIS)&#10;Linux driver for Hyper-V specific devices&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 204'
[Secure Boot]: #vm-configuration 'Secure Boot&#10;UEFI feature that ensures components loaded during the boot sequence have been digitally signed, and therefore trusted by the computer manufacturer&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 205'
[Enhanced session mode]: # 'Enhanced session mode&#10;Hyper-V feature available when the host and guest are both running a recent version of Windows, whereby a VM being accessed through VMConnect can utilize resources on the host.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 200'

[Set-VMMemory]: #set-vmmemory '```&#10;[PS] Set-VMMemory&#10;```&#10;Configures the memory of a virtual machine.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 185'

VMs are associated with a variety of file types:
Extension | Description
:---      | :---
.vmc      | XML-format VM configuration
.vhd, .vhdx | Virtual hard disks
.vsv      | Saved-state files

VMs can be created in Hyper-V, and a machine's RAM can even be changed dynamically.

Hyper-V guests can take advantage of a suite of features to enhance performance and functionality.
- Virtualization of [NUMA][NUMA] architecture
- [Smart paging][Smart paging] for when VMs that use dynamic memory restart and temporarily need more memory than is available on the host, for example at boot
- [Monitoring][resource metering] resource usage, to minimize cost overruns when guests run in the cloud
- Disk and GPU passthrough, and other PCI-x devices, with [DDA][DDA] <sup>[pwsh](pwsh.md#implement-dda)</sup>
- [Increased performance][Enhanced session mode] of interactive sessions that use [VMConnect][VMConnect.exe]

Microsoft supports some Linux distributions, like Ubuntu, with built-in [Linux][LIS] [Integration Services][Integration Services], which improve performance by providing custom drivers to interface with Hyper-V.
Some distributions like CentOS and Oracle come with integrated LIS packages, but free LIS packages provided by Microsoft for download from the Microsoft Download Center support additional features and come with the additional benefit of being versioned.
These packages are provided as tarballs or ISO images, and must be loaded directly into the running guest operating system.
FreeBSD has included full support for FreeBSD Integration Services (BIS) since version 10.

[Set-VMFirmware]: #set-vmfirmware '```&#10;[PS] Set-VMFirmware&#10;```&#10;Sets the firmware configuration of a virtual machine.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 208'

[Secure Boot][Secure Boot] has to be disabled when loading Hyper-V VMs running Linux distributions, since UEFI does not have certificates for non-Windows operating systems by default. 
Some distributions supported by Microsoft do have certificates in the [UEFI Certificate Authority][Set-VMFirmware].

Different versions of Hyper-V create VMs associated with that version (Windows Server 2016 uses Hyper-V 8.0).
VMs created by older versions of Hyper-V can be [updated][Update-VMVersion], but once updated they may no longer run on a host of a previous version.

Importing an exported VM can be done in three ways: 
- **Register**: exported files are left as-is and the guest's ID is maintained; 
- **Restore**: exported files copied to the host's default locations or ones that are otherwise specified; ID is maintained
- **Copy**: exported files are copied; new ID generated

PXE boot is supported in two scenarios:
- Generation 1 VMs with a [**legacy**][legacy network adapter] virtual network adapter support PXE boot (but not [**synthetic**][synthetic network adapter]). Generation 1 VMs are limited to 2 TB in size and do not support many of the advanced features that Generation 2 VMs do. But PXE Boot remains one of the primary reasons to continue using a Generation 1 VM.
- Generation 2 VMs with a synthetic network adapter also support PXE boot. would also support bandwidth management and VMQ.

Generation 2 VMs also do not support 32-bit OSes, including:
- Windows Server 2008, R2
- Windows 7
- Older Linux distros
- FreeBSD (all)

VMs cannot be upgraded from Generation 1 to Generation 2 easily, although a script named `Convert-VMGeneration` was once provided by Microsoft and can still be found.
But the VM's **version**, referring to the version of Hyper-V used to create it, **can** be upgraded with [ `Upgrade-VMVersion` ](Hyper-V).
