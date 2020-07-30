# Disks and volumes
[block]: #disks-and-volumes 'allocation unit (block)&#10;smallest amount of disk space that the computer can allocate when storing a file (sometimes incorrectly called a "sector")&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 82'
[sector]: #disks-and-volumes 'sector&#10;subdivision of a track, traditionally 512 bytes (Advanced Format disks use 4,096-byte sectors)&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 82'
[slack space]: #disks-and-volumes 'slack space&#10;space left over when a file occupies only part of a block&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 82'
[VHD]: #disks-and-volumes 'VHD&#10;"Virtual Hard Disk", virtual hard disk image format and file name extension supported by Windows Server.&#10;VHD images are limited to a maximum size of 2 TB and are compatible with servers running Windows Server 2008 or later, or workstations running Windows 7 or later.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 88'
[VHDX]: #disks-and-volumes 'VHDX&#10;Newer hard disk image format and file name extension.&#10;VHDX image files can be as large as 64 TB, and they also support 4 KB logical sector sizes to provide compatibility with 4 KB native drives. VHDX files can be read only by servers running Windows Server 2012 or later or workstations running Windows 8 or later.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 88'
[NTFS]: #disks-and-volumes 'NT File System (NTFS)&#10;Default file system for Windows Server since 1993.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 93'
[ReFS]: #disks-and-volumes 'Resilient File System (ReFS)&#10;New file system that uses checksums to protect volume metadata and supports the same system of permissions as NTFS; intended for use in Storage Spaces pools.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 94'
[MBR]: #images 'Master Boot Record (MBR)&#10;Older partition table type introduced in 1983 that is still common, despite its limitations.&#10;MBR partitions supports volumes up to 2 TB in size with up to 4 primary partitions.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 85'
[GPT]: #images 'GUID partition table (GPT)&#10;Newer partition table type, introduced in the late 1990s, but not supported in Windows prior to Windows Server 2008 and Windows Vista.&#10;The GPT specification supports an unlimited number of partitions on volumes up to 18 exabytes.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 86'

Every track of a hard drive platter is split into disk [sectors][sector], traditionally 512 bytes.
A [block][block] is commonly called an "allocation unit" in Windows, but also commonly called a cluster.
Storage left over unused in partially unused [blocks][block] is known as [slack space][slack space].

A new disk must first be **initialized**, that is, a **partition table** style must be chosen:
- [GPT][GPT]: 128 partitions per disk, maximum volume size of 18 exabytes (2<sup>60</sup> bytes). Booting from a GPT drive is not possible  unless the computer architecture supports EFI-based boot partitions.
- [MBR][MBR]: older format that is commonly used for removable media, supporting volumes up to 2 TB with up to 4 **primary partitions**, although a common workaround is to make one of these partitions an **extended partition**, which can be be further subdivided into logical drives

**Virtual hard disks** can be created with [Powershell][New-VHD] or in `diskmgmt.msc` and come in two formats:
- [VHD][VHD]
- [VHDX][VHDX]

Only 2 filesystem options are available for modern servers:
- [NTFS][NTFS] supports volumes up to 16 TB with the default 4 KB allocation unit size (but 256 TB with the 64 KB allocation unit size) and is required by some Windows Server services like **AD DS**, **File Replication Service**, **Volume Shadow Copy Service**, and **Distributed File System**
- [ReFS][ReFs] uses the same system of permissions as NTFS and offers error checking and repair capabilities that NTFS does not, but it does not support NTFS features like file compression, **Encrypted File System**, and disk quotas. ReFS supports a maximum file size of 16 exabytes and volumes up to **1 yobibyte** (2<sup>80</sup> bytes)

Windows Server 2016 supports file shares via two protocols, both of which require the `fs-fileserver` role service:
- **SMB**, long the standard for Windows networks
- **NFS**, typically used in Linux, requires the installation of `fs-nfs-service` role service

Software RAID can be implemented by creating **Spanned**, **Striped**, or **RAID-5** volumes in `diskmgmt.msc`.
A more modern and preferred technique is to create **storage pools** in  [Storage Spaces][Storage Spaces].

Mounting a **partition** as a single filesystem produces a **volume**, although the distinction can often be lost.
The exception would be a case where a volume spans multiple partitions or physical disks, as is possible with software RAID.

**BranchCache** enables client computers at remote locations to cache files accessed from shares, so that other computers at the same location can access them.
Install the `FS-BranchCache` feature and enable the `File and Printer Sharing` and `Branchcache - Hosted Cache Server (uses HTTPS)` firewall display groups.
