# Storage Spaces Direct
[hyper-converged S2D scenario]: # 'hyper-converged S2D scenario&#10;combines S2D with Hyper-V in a single cluster&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 357'
[disaggregated S2D scenario]: # 'disaggregated S2D scenario&#10;has two distinct clusters: a Scale-out File Server cluster that uses S2D to provide the storage for the second, a Hyper-V cluster hosting VMs&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 355'

[Enable-ClusterStorageSpacesDirect]: pwsh.md#enable-clusterstoragespacesdirect '```&#10;[PS] Enable-ClusterStorageSpacesDirect&#10;```&#10;Enables S2D.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 354'

Although a cluster can normally be created in the GUI **Failover Cluster Manager**, in order to use **Storage Spaces Direct** the system must be prevented from automatically creating storage, which necessitates creation in PowerShell with the `NoStorage` switch parameter, and then S2D must be enabled using `Enable-ClusterStorageSpacesDirect`.
This command scans all cluster nodes for **local, unpartitioned disks**, which are added to a single storage pool and classified by media type in order to use the fastest disks for caching.

The recommended drive configuration for a node in an S2D cluster is a minimum of six drives, with at least 2 SSDs and at least 4 HDDs, with no RAID or other intelligence that cannot be disabled.

Caching is configured automatically, depending on the combination of drives present
- NVMe + SSD: NVMe drives are configured as a **write-only** cache for the SSD drives
- NVMe + HDD: NVMe drives are read/write cache
- NVME + SSD + HDD: NVME are write-only for the SSD drives and read/write for HDD drives
- SSD + HDD: SSD drives are read/write cache

Microsoft defined two deployment scenarios for [Storage Spaces Direct (S2D)][S2D]: 
- [**Disaggregated**][disaggregated S2D scenario] which creates two separate clusters, one of which is a [Scale-out File Server][SoFS] dedicated to storage, essentially functioning as a SAN.
This solution requires the [DCB][DCB] role for traffic management.
At least two 10Gbps Ethernet adapters are recommended per node, preferably adapters that use RDMA.
- [**Hyper-converged**][hyper-converged S2D scenario], where a single cluster node hosts VMs and storage.
This solution is much less expensive because it requires less hardware and generates much less network traffic, but storage and compute can't scale independently:
adding a node to storage necessarily entails adding one to the Hyper-V hosts, and vice versa.
