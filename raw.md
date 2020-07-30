[1.1]: #upgrade-and-migration "Install, upgrade and migrate servers and workloads"
[1.2]: #nano-server "Install and configure Nano Server"
[1.3]: #images "Create, manage, and maintain images for deployment"
[2.1]: #disks-and-volumes "Configure disks and volumes"
[2.2]: #server-storage "Implement server storage"
[2.3]: #data-deduplication "Implement data deduplication"
[3.1]: #hyper-v-configuration "Install and configure Hyper-V"
[3.2]: #vm-configuration "Configure virtual machine (VM) settings"
[3.3]: #hyper-v-storage "Configure Hyper-V storage"
[3.4]: #hyper-v-networking "Configure Hyper-V networking"
[4.1]: #container-deployment "Deploy Windows containers"
[4.2]: #container-management "Manage Windows containers"
[5.1]: #high-availability "Implement high availability and disaster recovery options in Hyper-V"
[5.2]: #failover-clustering "Implement failover clustering"
[5.3]: #storage-spaces-direct "Implement Storage Spaces Direct"
[5.4]: #cluster-management "Manage failover clustering"
[5.5]: #moving-cluster-vms "Manage VM movement in clustered nodes"
[5.6]: #nlb "Implement Network Load Balancing"
[6.1]: #maintenance "Maintain server installations"
[6.2]: #monitoring "Monitor server installations"

[Zacker]: https://github.com/jasper-zanjani/notes/master/certs/70-740.md "Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017."
[n/pwsh]: https://github.com/jasper-zanjani/notes/master/win/pwsh.md "Powershell notes"
[pl:70-740]: # 'MeasureUp Practice Lab: Installation, Storage and Compute with Windows Server 2016 (70-740)'
[mu:70-740]: # 'MeasureUp Practice Test. _Installation, Storage and Compute with Windows Server 2016 (70-740)_.'

<!--- CMD commands -->
[Azman.msc]: README.md#azman.msc '```&#10;C:\>Azman.msc&#10;```&#10;Authorization Manager, tool for granting specific privileges to users; deprecated in Windows Server 2012 R2&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 174'
[cmdkey.exe]: README.md#cmdkey.exe '```&#10;C:\>cmdkey.exe&#10;```&#10;Creates, lists, and deletes stored user names and passwords or credentials'
[Configure-SMRemoting.exe]: README.md#configure-smremoting.exe '```&#10;C:\>Configure-SMRemoting.exe&#10;```&#10;Enable remote management using Server Manager'
[ddpeval.exe]: README.md#ddpeval.exe '```&#10;C:\>ddpeval.exe&#10;```&#10;Data Deduplication Savings Evaluation Tool that can be used to test a volume to see how much storage savings can result from optimization'
[dism.exe]: README.md#dism.exe '```&#10;C:\>dism.exe&#10;```&#10;"Deployment Image Servicing and Management", enables modification of VHD and Windows Imaging files while they are offline&#10;Sobell, Mark. _Practical Guide to Linux_. 2017.: 70'
[VMConnect.exe]: README.md#vmconnect.exe '```&#10;C:\>VMConnect.exe&#10;```&#10;"Virtual Machine Connection", Hyper-V tool used to connect to a running VM and access its desktop'

# Installation, Storage and Compute with Windows Server 2016 (70-740)

### Windows containers

### Clusters
#### High availability
[Hyper-V Replica]: #high-availability 'Hyper-V Replica&#10;feature of the Hyper-V role that allows creation of a replica of VMs on a Hyper-V server to another server, locally or remote&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 297'
[replica server]: #high-availability 'replica server&#10;term used to designate the destination server in a failover solution&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 299'
[Shared Nothing Live Migration]: #high-availability 'Shared Nothing Live Migration&#10;migration of VM data, memory, and system state to another host&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 307'
[Live Migration]: #high-availability 'Live Migration&#10;migration of VM state and live memory contents to another host, but not its data&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 303'
[Storage Migration]: #high-availability 'Storage Migration&#10;migration of VM virtual hard disk files to another host, but not its memory and system state&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 371'
[site-aware failover cluster]: #high-availability 'site-aware failover cluster&#10;Contains fault domains based on the values of a site property configured for each node, which are used to determine its behavior during failovers and other role transfers&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 366'
[failover affinity]: #high-availability 'failover affinity&#10;Behavior of a site-aware failover cluster where failover occurs to a node at another site only when all the nodes in the original site are found to be unavailable&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 366'
[node fairness]: #high-availability 'node fairness&#10;Balances distribution of VMs on cluster nodes&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 366'

[**Hyper-V Replica**][Hyper-V Replica] allows simple failover to occur between Hyper-V hosts, without the need for a cluster.
To configure a simple **one-way** failover solution using Hyper-V Replica, configure the **destination** VM as a [**replica server**][replica server], either in Hyper-V Manager or PowerShell. <sup>[`Set-VMReplicationServer`][Set-VMReplicationServer] [lab](#hyper-v-replica-lab)</sup>
The destination host must also have firewall ports opened corresponding to the authentication method chosen.
The source VM, which is to be replicated, must have its options configured through the **Enable Replication wizard**. <sup>[`Enable-VMReplication`][Enable-VMReplication]</sup>
To use Hyper-V Replica as a (two-way) failover solution, configure both VMs as replica servers.

Migrations can take place one of three methods:
- [**Live Migration**][Live Migration] moves only the system state and live memory contents, not data files.
Live migration requires that the hosts be, if not clustered, at least part of the same (or a trusted) domain.
Live Migration requires that VHD files be placed on shared storage and both hosts have appropriate permissions to access said storage.
An unpopulated VM is created on the destination with the same resources as the source before transferring memory pages. 
Once the servers have an identical memory state, the source VM is suspended and the destination takes over. 
Hyper-V  notifies the network switch of the change, diverting network traffic to the destination. 
Authentication can be made by [CredSSP][CredSSP] or Kerberos.

[Add-ClusterVirtualMachineRole]: #add-clustervirtualmachinerole '```&#10;[PS] Add-ClusterVirtualMachineRole&#10;```&#10;Creates a clustered virtual machine, that is, a virtual machine that can be failed over if necessary to a different server in the failover cluster.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 304'

When a Hyper-V cluster is created, the Failover Cluster Manager launches the High Availability Wizard, which configures the VM to support Live Migration. 
The same thing can be done with the PowerShell cmdlet [`Add-ClusterVirtualMachineRole`][Add-ClusterVirtualMachineRole].

Additionally, using Kerberos authentication for live migration requires **constrained delegation**, which enables a server to act on behalf of a user for only certain defined services.
This must be configured within **Active Directory Users and Computers**, by opening the Properties of the source Computer object, and changing the setting under the **Delegation** tab.
  - An additional, outdated method of migration is **quick migration**, which was present in Windows Server prior to the introduction of live migration and persists in Windows Server 2016 for backward compatibility.
A quick migration involves pausing the VM, saving its state, moving the VM to the new owner, and starting it again.
A quick migration always involves a short period of VM downtime.

- [**Shared Nothing Live Migration**][Shared Nothing Live Migration] requires that source and destination VMs be members of the same (or trusted) domain, and source and domain servers must be running the same processor family (Intel or AMD) and linked by an Ethernet network running a minimum of 1 Gbps. 
Additionally, both Hyper-V hosts must be running idential virtual switches that use the same name; otherwise the migration process will be interrupted to prompt the operator to select a switch on the destination server. 
The process of migrating is almost identical to a Live Migration, except that you select the "Move the Virtual Machine's Data To a Single Location" option on the Choose Move Options page of the Move Wizard.
- [**Storage Migration**][Storage Migration] works by first creating new VHDs on the destination corresponding to those on the source server.
While the source server continues to operate using local files, Hyper-V begins mirroring disk writes to the destination server and begins a single-pass copy of the source disks to the destination begins, skipping blocks that have already been copied.
Once the copy has completed, the VM begins working from the destination server and the source files are deleted.
For a VM that is shut off, storage migration is equivalent to simply copying files from source to destination.

[Site-aware][site-aware failover cluster] clusters have [failover affinity][failover affinity].
[Node fairnes][node fairness] evalutes memory and CPU loads on cluster nodes over time.

#### Failover clustering
[failover cluster]: #high-availability 'failover cluster&#10;group of two or more computers, physical or virtual, running the same application that functions as a single entity to provide high availability, scalability, and fault tolerance&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 311'
[CNO]: #failover-clustering 'cluster name object (CNO)&#10;Computer object in Active Directory associated with a failover cluster&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 313'
[SoFS]: # 'Scale-Out File Server (SoFS)&#10;clustered role that is designed to provide highly available storage for applications, like Hyper-V and SQL Server&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 337'
[Add-ClusterScaleOutFileServer]: #add-clusterscaleoutfileserver '```&#10;PS C:\> Add-ClusterScaleOutFileServer&#10;```&#10;Install the Scale-out File Server role&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 339'
[guest failover cluster]: #failover-clustering 'guest failover cluster&#10;consists solely of VMs running on a single Hyper-V host server&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 341'
[witness]: #high-availability 'witness&#10;resource that casts a vote for the continued operation of a cluster&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 318'
[quorum]: #high-availability 'quorum&#10;provides each node and witness in a cluster with a vote, to prevent a cluster from developing split-brain&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 317'
[Active Directory-detached cluster]: #high-availability 'Active Directory-detached cluster&#10;Cluster whose nodes are joined to a domain but which is not associated with a cluster name object (CNO) in AD&#10;In such a cluster, the name of the cluster and nodes must be registered in DNS, but the nodes still must be joined to an AD DS domain.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 337'
[New-Cluster]: #new-cluster '```&#10;PS> New-Cluster&#10;```&#10;Create a new failover cluster&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 337'

[Failover clusters][failover cluster] are composed of computers called **nodes** which typically possess a secondary network adapter, used for cluster communications. 
They can be created using [`New-Cluster`][New-Cluster].

Before Windows Server 2016, all cluster nodes had to belong to the same domain, but now this is but one of several possible cluster types called a **single-domain** cluster.
A failover cluster can also be **multi-domain**, or **workgroup**, depending on how or if the servers are joined to domains.
A cluster can also be [detached][Active Directory-detached cluster] from AD, even though its nodes are joined.

A cluster whose servers are joined to a single domain is typically associated with a [cluster name object][CNO] in Active Directory, which serves as its **administrative access point**.
A workgroup cluster or a detached cluster need to have the cluster's network name registered in DNS as its administrative access point, which can be specified in Powershell with the `AdministrativeAccessPoint` named parameter.
Additionally, on a workgroup cluster the same local administrator account must be created on every node, preferably the builtin Administrator account, although a different account can be configured if a particular Registry key is [created][New-ItemProperty] on each node.

Nodes that are domain-joined support CredSSP or Kerberos authentication, but workgroup nodes support NTLM authentication only.

Three types of [**witness**][witness] resources can help to ensure a [**quorum**][quorum] takes place in clusters. 
This is necessary to prevent a **split-brain** situation, where communication failures between nodes cause separate segments of the clusters to continue operating independently of each other.
A witness is created when a cluster has an even number of nodes, and only one can be configured. <sup>[pwsh][Set-ClusterQuorum]
- **Disk witness**: dedicated disk in shared storage that contains a copy of the cluster database
- **File Share witness**: SMB file share containing a Witness.log file with information about the cluster
- **Cloud witness**: blob stored in Azure

[**Scale-out File Server (SoFS)**][SoFS] is a clustered role providing highly available storage to cluster nodes.
SoFS ensures continuous availability in the case of a node failure.
Using SoFS, multiple nodes can also access the same block of storage at the same time, and for this reason is is an **active/active** or **dual active** system, as opposed to one where only one node provides accessible shares, or an **active/passive** system. 

[Add-ClusterScaleOutFileServerRole]: pwsh.md#add-clusterscaleoutfileserverrole '```&#10;[PS] Add-ClusterScaleOutFileServerRole&#10;```&#10;Creates a clustered file server for scale-out application data.'
SoFS is specifically recommended for use on Hyper-V and SQL Server clusters and can be installed with [`Add-ClusterScaleOutFileServer`][Add-ClusterScaleOutFileServer].

[New-SmbShare]: #new-smbshare '```&#10;New-SmbShare&#10;```&#10;Creates an SMB share.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 106'

SoFS shares are created with the [`New-SmbShare`][New-SmbShare] PowerShell cmdlet.
SoFS shares are located on **Cluster Shared Volumes (CSV)**, a shared disk containing an NTFS or ReFS volume that is made accessible for read and write operations by all nodes within a failover cluster.

CSVs solved a historical problem with using NTFS volumes with VMs in previous versions of Windows Server.
NTFS is designed to be accessed by only one operating system instance at a time.
In Windows Server 2008 and earlier, this meant that only one node could access a disk at a time, which had to be mounted and dismounted for every VM.

The solution was to create a pseudo-file system called **CSVFS**, sitting on top of NTFS, that enables multiple drives to modify a disk's content at the same time, but restricting access to the metada to the owner or **coordinator**.
The **coordinator node** refers to the cluster node where NTFS for the clustered CSV disk is mounted, any other node is called a **Data Server (DS)**.

VM resiliency can be configured by adjusting settings in response to changes in VM state:
- **Unmonitored**: VM owning a role is not being monitored by the Cluster Service
- **Isolated**: Node is not currently an active member of the cluster, but still possess the role
- **Quarantine**: Node has been drained of its roles and removed from the cluster for a specified length of time.

**Cluster Operating System Rolling Upgrade** is a new feature that reduces downtime by making it possible for a cluster to have nodes running both Windows Server 2012 R2 and Window Server 2016.
Using this feature, nodes can be brought down for an upgrade.

When [Storage Spaces][Storage Spaces] is combined with a failover cluster, the solution is known as **Clustered Storage Spaces**.


#### Storage Spaces Direct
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

#### Cluster management
[Add-ClusterVMMonitoredItem]: pwsh.md#add-clustervmmonitoreditem '```&#10;[PS] Add-ClusterVMMonitoredItem&#10;```&#10;Configures monitoring for a service or an Event Tracing for Windows (ETW) event so that it is monitored on a virtual machine.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 362'

**VM Monitoring** allows specific services to be restarted or failed-over when a problem occurs.
To use VM Monitoring:
- The guest must be joined to the same domain as the host
- The host administrator must be a member of the guest's local Administrators group
- And Windows Firewall rules in the **Virtual Machine Monitoring group** must be enabled.

The service can then be monitored using [`Add-ClusterVMMonitoredItem`][Add-ClusterVMMonitoredItem].

#### Moving cluster VMs
[quick migration]: #moving-cluster-vms 'quick migration&#10;move a running or stopped VM after what is usually a brief pause by first copying the memory of the VM to disk and then from the disk to the destination&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 370'

VMs can be moved from node to node of a cluster using [live][Live Migration], [storage][Storage Migration], or [quick][quick migration] migrations.

VM **network health protection** is a feature (enabled by default) that detects whether a VM on a cluster node has a functional connection to a designated network.
If not, the cluster live migrates the VM role to another node that does have such a connection.
This setting can be controlled in **Hyper-V Manager** > VM Settings > Advanced Features > **Protected network**


#### NLB
[drain on shutdown]: #nlb 'drain on shutdown&#10;feature of Windows Server 2016 Failover Clustering which automatically live migrates all roles on a node before shutting down the system&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 374'

Cluster VMs can be configured to [drain][drain on shutdown] their workloads to other nodes when being shutdown using `Suspend-ClusterNode`

NLB Clusters are made of **hosts**, while Failover Clusters are made of **nodes**.

NLB **port rules** control how the cluster functions and are defined by two operational parameters:

- **Affinity**: associate client requests to cluster hosts. 
When no affinity is specified, all network requests are load-balanced across the cluster without regard to their source.
- **Filtering mode**: specify how the cluster handles traffic described by port range and protocols; can be single or multiple hosts.

When a port rule is not configured, the default host will receive all network traffic.

Windows Server NLB Clusters can be upgraded to Windows Server 2016 in two ways:
- **Rolling** upgrade brings only a single host down at a time, upgrading it before adding it and proceeding to the next one
- **Simultaneous** upgrade brings the entire NLB cluster goes down

NLB clusters have a **Cluster Operation Mode** setting specifying what kind of TCP/IP traffic the cluster hosts should use
- **Unicast**: NLB replaces the MAC address on the interface with the cluster's virtual MAC address, causing traffic to go to all hosts. 
Cluster hosts are prevented from communicating with each other in this mode.
In this case, a **second network adapter** must be installed in order to facilitate normal communication between NLB cluster hosts.
- **Multicast**: NLB adds a multicast MAC address to the network interface on each host that does not replace the original.

### Maintenance and monitoring
#### Maintenance

**Windows Server Update Services (WSUS)** can be configured from the command-line with [`wsusutil.exe`](README.md#wsusutil)

There are 5 basic WSUS architecture configurations
- **Single** WSUS Server downloads updates from Microsoft Update, and all the computers on the network download updates from it. A single server can usupport up to 25,000 clients.
- **Replica** WSUS Servers: a central WSUS server downloads from Microsoft Update, and after approval the updates are distributed to **downstream servers** at remote locations.
- **Autonomous** WSUS Servers: a central WSUS server downloads from Microsoft Update, all of which are distributed to remote servers; each remote site's administrators are individually responsible for evaluating and approving updates.
- **Low-bandwidth** WSUS Servers at remote sites download only the list of approved updates, which are then retrieved from Microsoft Update over the Internet, minimizing WAN traffic.
- **Disconnected** WSUS Servers have updates imported from offline media (DVD-ROMs, portable drives, etc), utilizing no WAN or Internet bandwidth whatsoever.

When a computer first communicates with a WSUS server, it is added to the All Computers and and Unassigned Computers group automatically, which is created by default.

To back up a VM without any downtime, **integration services** must be installed and enabled, and all disks must be basic disks formatted with **NTFS**.

**Windows Server Backup**
- **System state** includes boot files, Active Directory files, `SYSVOL` (when run on a DC), the registry, and other data.
- **System reserved** is a special partition containing Boot Manager and Boot Configuration data.
#### Monitoring
**Performance Monitor** is a program that allows realtime monitoring of hundreds of different system performance statistics, called **performance counters**.
Counters can be viewed in several ways, including line graph, histogram bar graph, and report views.
Every counter added to a graph is associated with a computer, a **performance object** (hardware or software component to be monitored), a performance counter (statistic), and an instance.

A **data collector set** captures counter statistics for later review.
A single data collector set can gather performance counter data from multiple VMs.
Event trace data cannot be combined with performance data in the same data collector set.
Expiration dates can be set for data collector sets, but if actively collecting data the expiration date will not stop collection.

A **performance alert** is a type of data collector set that can track system performance and log events in the application event log.

**Alerts** can be triggered when a **performance counter** value exceeds a certain threshold.
Only members of the local groups **Administrators** and **Performance Log Users** can create alerts, but the **Log on as a batch user** right must be granted to members of Performance Log Users.

A **hard fault** occurs when data is swapped between memory and disk.

##### Performance counters
[Processor: % Processor Time]: #performance-counters 'Processor: % Processor Time&#10;Percentage of time that the processor is busy, a basic measure of computer activity&#10;85% or less is acceptable&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 434'
[Processor: Interrupts/Sec]: #performance-counters 'Processor: Interrupts/Sec&#10;Number of hardware interrupts processor is servicing each second&#10;Must be baselined&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 435'
[System: Processor Queue Length]: #performance-counters 'System: Processor Queue Length&#10;Number of program threads waiting to be executed by the processor&#10;2 or less is acceptable&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 434'
[Server Work Queues: Queue Length]: #performance-counters 'Server Work Queues: Queue Length&#10;Number of requests waiting to use a specific processor&#10;4 or less is acceptable&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 434'
[Memory: Page Faults/Sec]: #performance-counters 'Memory: Page Faults/Sec&#10;Number of times per second that the code or data needed for processing is not found in memory&#10;5 or less is acceptable&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 435'
[Memory: Pages/Sec]: #performance-counters 'Memory: Pages/Sec&#10;Number of times per second that required information was not in RAM and had to be accessed from disk or had to be written to disk to make room in RAM&#10;20 or less is acceptable&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 435'
[Memory: Available MBytes]: #performance-counters 'Memory: Available MBytes&#10;Amount of available physical memory in MB&#10;At least 5% of physical memory is acceptable&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 436'
[Memory: Committed Bytes]: #performance-counters 'Memory: Committed Bytes&#10;Amount of virtual memory that has space reserved on the disk paging file&#10;Should always be less than the amount of physical RAM&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 436'
[Memory: Pool Non-Paged Bytes]: #performance-counters 'Memory: Pool Non-Paged Bytes&#10;Size of an area in memory used by the operating system for objects that cannot be written to disk&#10;Should be stable, unless directly associated with increased server activity&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 436'
[PhysicalDisk: Disk Bytes/Sec]: #performance-counters 'PhysicalDisk: Disk Bytes/Sec&#10;Average number of bytes transferred to or from the disk each second&#10;Should be compared to baseline&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 436'
[PhysicalDisk: Avg. Disk Bytes/Transfer]: #performance-counters 'PhysicalDisk: Avg. Disk Bytes/Transfer&#10;Average number of bytes transferred during read and write operations&#10;Should be compared to baseline&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 436'
[PhysicalDisk: Current Disk Queue Length]: #performance-counters 'PhysicalDisk: Current Disk Queue Length&#10;Number of pending disk read or write requests&#10;2 or less per disk spindle are acceptable&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 436'
[PhysicalDisk: % Disk Time]: #performance-counters 'PhysicalDisk: % Disk Time&#10;Percentage of time that the disk drive is busy&#10;90% or less is acceptable&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 437'
[LogicalDisk: % Free Space]: #performance-counters 'LogicalDisk: % Free Space&#10;Percentage of free space on the disk&#10;20% or greater is acceptable&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 437'
[Network Interface: Bytes Total/Sec]: #performance-counters 'Network Interface: Bytes Total/Sec&#10;Number of bytes sent and received per second by the selected network interface adapter&#10;Should be compared to baseline&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 437'
[Network Interface: Output Queue Length]: #performance-counters 'Network Interface: Output Queue Length&#10;Number of packets waiting to be transmitted by the network interface adapter&#10;2 or less is acceptable&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 437'
[Server: Bytes Total/Sec]: #performance-counters 'Server: Bytes Total/Sec&#10;Total number of bytes sent and received by the server over all network interfaces&#10;50% of total bandwidth capacity or less is acceptable&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 437'

CPU counter | Acceptable values
--- | ---
[Processor: % Processor Time][Processor: % Processor Time] | &lt;85%
[Processor: Interrupts/Sec][Processor: Interrupts/Sec] | Baseline
[System: Processor Queue Length][System: Processor Queue Length] | &lt;2
[Server Work Queues: Queue Length][Server Work Queues: Queue Length] | &lt;4

Memory counter | Acceptable values
--- | ---
[Memory: Page Faults/Sec][Memory: Page Faults/Sec] | &lt;5
[Memory: Pages/Sec][Memory: Pages/Sec] | &lt;20
[Memory: Available MBytes][Memory: Available MBytes] | &gt;5% of physical memory
[Memory: Committed Bytes][Memory: Committed Bytes] | &lt; physical memory
[Memory: Pool Non-Paged Bytes][Memory: Pool Non-Paged Bytes] | Stable

Disk counters | Acceptable values
--- | ---
[PhysicalDisk: Disk Bytes/Sec][PhysicalDisk: Disk Bytes/Sec] | Baseline
[PhysicalDisk: Avg. Disk Bytes/Transfer][PhysicalDisk: Avg. Disk Bytes/Transfer] | Baseline
[PhysicalDisk: Current Disk Queue Length][PhysicalDisk: Current Disk Queue Length] | &lt;2 per spindle
[PhysicalDisk: % Disk Time][PhysicalDisk: % Disk Time] | &lt;90%
[LogicalDisk: % Free Space][LogicalDisk: % Free Space] | &gt;20%

Network counters | Acceptable values
--- | ---
[Network Interface: Bytes Total/Sec][Network Interface: Bytes Total/Sec] | Baseline
[Network Interface: Output Queue Length][Network Interface: Output Queue Length] | &lt;2
[Server: Bytes Total/Sec][Server: Bytes Total/Sec] | 50% of total bandwidth

# Labs
[Install-WindowsFeature]: #install-windowsfeature '```&#10;Install-WindowsFeature&#10;```&#10;Installs one or more roles, role services, or features on either the local or a specified remote server that is running Windows Server 2012 R2.'
[Uninstall-AdcsCertificationAuthority]: #uninstall-adcscertificationauthority '```&#10;PS> Uninstall-AdcsCertificationAuthority&#10;```&#10;Uninstalls the CA role service and removes the configuration information.'
[Install-AdcsCertificationAuthority]: #install-adcscertificationauthority '```&#10;PS> Install-AdcsCertificationAuthority&#10;```&#10;Performs installation and configuration of the AD CS Certification Authority role service.'

[msdocs:Install-AdcsCertificationAuthority]: https://docs.microsoft.com/en-us/powershell/module/adcsdeployment/Install-AdcsCertificationAuthority "Install-AdcsCertificationAuthority documentation"
[msdocs:Install-AdcsEnrollmentWebService]: https://docs.microsoft.com/en-us/powershell/module/adcsdeployment/Install-AdcsEnrollmentWebService "Install-AdcsEnrollmentWebService documentation"
[msdocs:Install-WindowsFeature]: https://docs.microsoft.com/en-us/powershell/module/servermanager/Install-WindowsFeature "Install-WindowsFeature"


### Server Core
Configure VM
```powershell
Rename-VMSwitch Intel* External
New-VM PLABDMCORE02 1024 1 -SwitchName External -NewVHDPath 'D:\VHD\PLABDMCORE02\Virtual Hard Disks\PLABDMCORE02.vhdx' -NewVHDSize 127gb
Set-VMDvdDrive ... # Can't find way to pass through host drive Z:\ 
```
Add DVD drive Z: of host to VM's DVD drive (no Powershell equivalent found yet).
```powershell
Start-VM PLABDMCORE02
```
Install Windows, then continue configuring VM
```powershell
# PLABDMCORE02
Rename-Computer PLABDMCORE02
New-NetIpAddress 192.168.0.7 -PrefixLength 24 -InterfaceAlias Ethernet
Set-DnsClientServerAddress -InterfaceAlias Ethernet -ServerAddresses 192.168.0.1
Restart-Computer
```
Join computer to domain
```powershell
Add-Computer -DomainName practicelabs.com -DomainCredential practicelabs\administrator
Restart-Computer
```
Install packages remotely
```powershell
# PLABDC01
Enter-PSSession PLABDMCORE02
Add-WindowsFeature -Name dns,rsat-dns-server -IncludeManagementTools
```
Add PLABDMCORE02 as a DNS server while remotely connected to DC (no Powershell equivalent found yet).

Add a secondary lookup zone to PLABDMCORE02 (doesn't work; asks for Zonefile)
```powershell
Add-DnsServerSecondaryZone -Name practicelabs.com -MasterServers 192.168.0.1
```
### Nano Server
```powershell
# PLABDM01
Copy-Item Z:\NanoServer\NanoServerImageGenerator\*.ps* C:\nanoserver
Import-Module C:\nNanoserver\NanoServerImageGenerator.psm1
```
Create the VHD image
```powershell
New-NanoServerImage -Edition Standard -MediaPath z:\ -Basepath c:\nanoserver -Targetpath c:\nanoserver\PLABNANOSRV01.vhdx -DeploymentType Guest -ComputerName PLABNANOSRV01 -Storage -Package Microsoft-NanoServer-DNS-Package
Set-VMHardDiskDrive -VMName PLABNANOSRV01 -Path C:\nanoserver\PLABNANOSRV01.vhdx
```
### Windows Deployment Services
```powershell
# PLABDC01
Set-DHCPServerv4Scope -ScopeId '192.168.0.0' -Type Both -State Active
wdsutil /initialize-server /remInst:"D:\RemoteInstall"
wdsutil /enable-server
wdsutil /start-server
```
Import install and boot images
```powershell
New-WDSInstallImageGroup -Name Win10-DVDImage
Get-WindowsImage -ImagePath \\plabdm01\win10\sources\install.wim
Import-WDSInstallImage -Path \\plabdm01\win10\sources\install.wim -ImageGroup Win10-DVDImage -ImageName 'Windows 10 Enterprise'
Import-WdsBootImage -Path \\plabdm01\win10\sources\boot.wim -NewImageName 'Microsoft Windows Setup (x64)' -NewDescription 'Microsoft Windows Setup (x64)'
```
Configure server to accept clients
```cmd
::wdsutil /start-transportserver
wdsutil /set-server /answerclients:all
wdsutil /set-server /authorize:yes
wdsutil /set-server /NewMachineNamingPolicy:PLABSA%#03
```
Configure VM to boot from PXE
```powershell
# PLABDM01
Rename-VMSwitch Intel* External
Add-VMNetworkAdapter -IsLegacy $true -VMName PLABSA02 -SwitchName External
Remove-VMAssignableDevice -VMName PLABSA02
Start-VM PLABSA02
# While connected to VM, when prompted to "press F12 for network service boot", press F12.
```
### DISM
```powershell
# PLABSA01 
Set-Location C:\
mkdir updates,images,mount,drivers
Copy-Item \\plabdm01\Win10\sources\install.wim C:\updates
(Get-Item C:\updates\install.wim).IsReadOnly = $false
```
Move specified .msu installers to C:\updates and uncompress device driver to C:\drivers

Using Powershell:
```powershell
Mount-WindowsImage -Path C:\mount -ImagePath C:\images\install.wim -Index 1
Add-WindowsPackage -Path C:\mount -PackagePath C:\updates 
Add-WindowsDriver -Path C:\mount -Driver C:\drivers\display.driver\nv_dispi.inf
Save-WindowsImage -Path C:\mount 
Dismount-WindowsImage -Path C:\mount -Save
```
Using `dism.exe`:
```cmd
dism /mount-wim /wimfile:c:\images\install.wim /index:1 /mountdir:c:\mount
dism /image:c:\mount /add-package /packagepath:c:\updates
dism /image:c:\mount /add-driver /driver:c:\drivers\display.driver\nv_dispi.inf
dism /commit-wim /mountdir:c:\mount
dism /unmount-wim /commit /mountdir:c:\mount
```
### NLB lab
Configure a **Network Load Balancing** cluster. <sup>[Practice Lab][pl:70-740]</sup>

```powershell
# PLABDM01 and PLABSA01
Install-WindowsFeature web-server, web-webserver, web-mgmt-tools -IncludeManagementTools

# PLABDM01
New-NetIpAddress 192.168.0.20 -PrefixLength 24 -InterfaceAlias Ethernet1

# PLABSA01
New-NetIpAddress 192.168.0.40 -PrefixLength 24 -InterfaceAlias Ethernet1
Install-WindowsFeature -Name nlb -IncludeAllSubFeature -IncludeManagementTools
```
Using the **Network Load Balancing Manager**, create a new cluster named **PLAB-NLB1** specifying **multicast** operation mode at 192.168.0.25, and create an appropriate DNS record on **PLABDC01**.

Install NLB on **PLABDM01** and add it to the cluster through the NLB Manager.
Edit the image located at `C:\inetpub\wwwroot\iisstart.png` on either server.
Once saved, these edits will now be visible when that server's website is visited at its hostname.
Copy the contents of `C:\inetpub\wwwroot` to new directory `C:\nlbport` on **PLABDM01**.
Host that directory as a website on port 6789, opening the firewall appropriately.
```powershell
New-Website -Name nlbport -PhysicalPath "c:\nlbport" -Port 6789
New-NetFirewallRule -DisplayName NLBPort -Protocol TCP -LocalPort 6789
```
Returning to the NLB Manager, open Cluster Properties > Port Rules and remove the single defined port rule.
Add a new port rule that specifies port 80 for "multiple host" filtering mode, and another that specifies port 6789 for "single host" filtering mode.
Then from the host-specific port rule dialog box, select a handling priority of 10.
### iSCSI Storage
Network topology
```powershell
# PLABDC01
New-NetIpAddress 192.168.0.10 -PrefixLength 24 -InterfaceAlias Ethernet2

# PLABDM01
New-NetIpAddress 192.168.0.20 -PrefixLength 24 -InterfaceAlias Ethernet1
New-NetIpAddress 192.168.1.20 -PrefixLength 24 -InterfaceAlias Ethernet2
Set-DnsClientServerAddress -InterfaceAlias Ethernet1,Ethernet2 -ServerAddresses 192.168.0.1
```
iSCSI target
```powershell
# PLABDC01
Add-WindowsFeature fs-iscsitarget-server -IncludeManagementTools
New-iSCSIVirtualDisk -SizeBytes 5gb -Path 'C:\CorporateHD.vhdx'
New-iSCSIServerTarget -TargetName plabdc01 -InitiatorId @('ipaddress:192.168.0.20','ipaddress:192.168.1.20')
Add-iSCSIVirtualDiskTargetMapping -Path 'C:\CorporateHD.vhdx' -TargetName plabdc01
```
iSCSI initiator
```powershell
# PLABDM01
Start-Service msiscsi
Get-NetFirewallServiceFilter -Service msiscsi | Get-NetFirewallRule | Enable-NetFirewallRule
Connect-iSCSITarget -NodeAddress (Get-iSCSITarget).NodeAddress
```
Multipath
...
Finally, mount the drive
```powershell
New-Volume -DiskNumber 5 -FriendlyName iSCSI-Volume1 -FileSystem NTFS -DriveLetter R
```
### Data deduplication
```powershell
# PLABDM01
Add-WindowsFeature fs-data-deduplication -IncludeManagementTools
Get-DedupVolume
Get-DedupStatus
Enable-DedupVolume -Volume 'D:'
Set-DedupVolume -Volume 'D:' -ExcludeFolder 'D:\win81','D:\virtual machines' 
New-DedupSchedule $name -Days Sunday, Monday, Tuesday, Wednesday, Thursday, Friday, Saturday -DurationHours 6 -Enabled $true -Type Optimization -Memory 50
Start-DedupJob D: -Type Optimization -Memory 50
```
### Failover cluster lab
Network topology
```powershell
# PLABDM01
New-NetIpAddress 192.168.0.20 -PrefixLength 24 -InterfaceAlias Ethernet1
New-NetIpAddress 192.168.0.21 -PrefixLength 24 -InterfaceAlias "vEthernet (Internal network 1)"
New-NetIpAddress 192.168.1.20 -PrefixLength 24 -InterfaceAlias Ethernet2
Set-DnsClientServerAddresses Ethernet1,Ethernet2 -ServerAddresses 192.168.0.1
Disable-NetAdapter "vEthernet (Internal network 1)"

# PLABSA01
New-NetIpAddress 192.168.0.40 -PrefixLength 24 -InterfaceAlias Ethernet1
New-NetIpAddress 192.168.0.41 -PrefixLength 24 -InterfaceAlias "vEthernet (Internal network 1)"
New-NetIpAddress 192.168.1.40 -PrefixLength 24 -InterfaceAlias Ethernet2
Set-DnsClientServerAddress Ethernet1,Ethernet2 -Serveraddresses 192.168.0.1
Disable-NetAdapter "vEthernet (Internal network 1)"
```
iSCSI target
```powershell
# PLABDC01
Add-WindowsFeature FS-iSCSITarget-Server -IncludeManagementTools
```
Then go into Server Manager > File and Storage Services > iSCSI and start the **New iSCSI Virtual Disk Wizard**.
Create a fixed 500 MB iSCSI virtual disk on C:\ named "QuorumHD" and assign it to the `PLABDC01` iSCSI target server.
Add `plabdm01.practicelabs.com` and `plabsa01.practicelabs.com` as initiators, and keep authentication disabled, and confirm the disk has been created.
Create another virtual disk, 30 GB dynamic on D:\ names "CSVHD", and assign it to the same `PLABDC01` iSCSI target server.
###### Configure iSCSI initiators to iSCSI Target Server
On **PLABDM01**, open Server Manager and click on Tools > **iSCSI Initiator** and connect to `plabdc01.practicelabs.com`.
Bring disks 5 and 6 online and initialize them with [MBR][MBR] partition style.
This can be done within `diskmgmt.msc`, where the shared volumes that have been created will appear beneath the local disks, or using PowerShell:
```powershell
# PLABDM01
New-Volume -DiskNumber 5 -DriveLetter Q -FileSystem NTFS -FriendlyName 'Quorum'
New-Volume -DiskNumber 6 -DriveLetter V -FileSystem NTFS -FriendlyName 'CSV'
```
Only bring the disks online on the other client
```powershell
# PLABSA01
Set-Disk -Number 4,5 -IsOffline $false
```
###### Install failover clusters
On both **PLABDM01** and **PLABSA01**:
```powershell
Install-WindowsFeature failover-clustering -IncludeManagementTools
```
Then validate the installation through the [**Failover Cluster Manager**](img/image-m17-c-102.jpg) ([`cluadmin.msc`](README.md)).
Open the **Validate Configuration** wizard and enter `plabdm01.practicelabs.com` and `plabsa01.practicelabs.com` into the list of selected servers.

Open the **Create Cluster Wizard** and create cluster "PLHYPVCL01" using those same two nodes, choosing 192.168.**0**.25 and 192.168.**1**.25 for the administrative access points.

Open the [**Configure Cluster Quorum Wizard**](img/image-m17-c-103.jpg) and configure a disk witness using the Quorum shared volume.

Open **Hyper-V Manager** ([`virtmgmt.msc`](README.md)) and move **PLABDC02** and **PLABWIN811** to `V:\PLABDC02` and `V:\PLABWIN811` respectively, specifying the VM's **storage**.
Confirm the move has taken place by inspecting each VM's hard drive in the settings.

Add the **Virtual Machine** role to the **Failover Cluster Manager**, and select **PLABDC02** and **PLABWIN811**.
This will create the "PLABWIN811" Role, which actually includes both selected VMs.
Open **PLABWIN811 Properties**, then the **Failover** tab, and select "Allow failback" specifying between 1 and 2 hours.

Open **Hyper-V Manager** and start **PLABDC02**.
Wait until it has booted completely, then return to **Failover Cluster Manager**, open Nodes, right-click on **PLABDM01** and then Stop Cluster Service.
This option forces a failover of the VM, which drains to **PLABSA01**.
This can be confirmed by returning to **PLABSA01** and opening **Hyper-V Manager**, where it is revealed that **PLABDC02** is running.
### Scale-Out Fileserver lab
Plan network topology
```powershell
# PLABDM01
New-NetIpAddress 192.168.0.20 -PrefixLength 24 -InterfaceAlias Ethernet1
New-NetIpAddress 192.168.1.20 -PrefixLength 24 -InterfaceAlias Ethernet2
Set-DnsClientServerAddress -InterfaceAlias Ethernet1,Ethernet2 -ServerAddresses 192.168.0.1
Disable-NetAdapter -InterfaceAlias 'vethernet (internal network 1)'
```
```powershell
# PLABSA01
New-NetIpAddress 192.168.0.40 -PrefixLength 24 -InterfaceAlias Ethernet1
New-NetIpAddress 192.168.1.40 -PrefixLength 24 -InterfaceAlias Ethernet2
Set-DnsClientServerAddress -InterfaceAlias Ethernet1,Ethernet2 -ServerAddresses 192.168.0.1
```
Configure iSCSI target
```powershell
# PLABDC01
Install-WindowsFeature fs-iscsitarget-server -IncludeManagementTools
New-IscsiVirtualDisk -Fixed -SizeBytes 500mb -Path 'C:\QuorumHD.vhdx'
New-IscsiVirtualDisk -SizeBytes 30gb -Path 'D:\CSVHD.vhdx'
New-IscsiServerTarget -TargetName PLABDC01 -InitiatorId @('iqn:iqn.1991-05.com.microsoft:plabsa01.practicelabs.com','iqn:iqn.1991-05.com.microsoft:plabdm01.practicelabs.com')
Add-IscsiVirtualDiskTargetMapping -Path 'C:\QuorumHD.vhdx' -TargetName plabdc01
Add-IscsiVirtualDiskTargetMapping -Path 'D:\CSVHD.vhdx' -TargetName plabdc01
```
Configure iSCSI initiator on both clients
```powershell
# PLABDM01 and PLABSA01
Start-Service msiscsi
Get-NetFirewallServiceFilter -Service msiscsi | Get-NetFirewallRule | Enable-NetFirewallRule
Connect-iSCSITarget -NodeAddress (Get-iSCSITarget).NodeAddress
```
Install Failover Clustering role on nodes of the cluster
```powershell
# PLABDM01 and PLABSA01
Install-WindowsFeature failover-clustering -IncludeManagementTools
```
Create a failover cluster through the GUI (the Powershell commands for cluster creation appear not to support adding multiple network networks)
```powershell
# PLABDM01
New-Cluster -Name PLABSCL01 -Node PLABDM01, PLABSA01 -StaticAddress 192.168.0.25 -IgnoreNetwork 192.168.1.0/24
Set-ClusterQuorum -DiskWitness 'Cluster Disk 1'
```
### Hyper-V storage lab
Create a VM with VHDX disks
```powershell
New-VM -Name PLABWIN102 -Generation 1 -MemoryStartupBytes 1536mb -SwitchName 'Private network 1' -NewVHDPath 'C:\Users\Public\Documents\Hyper-V\Virtual hard disks\PLABWIN102.vhdx' -NewVHDSizeBytes 127gb
Set-VMDvdDrive -VMName PLABWIN102 -Path C:\Users\Administrator.PRACTICELABS\Documents\Eval81.iso
New-VHD -Path 'D:\Virtual Machines\PLAB1.vhdx' -Dynamic -SizeBytes 127gb
Add-VMHardDiskDrive -VMName PLABWIN102 -ControllerType IDE -ControllerNumber 0 -Path 'D:\Virtual Machines\PLAB1.vhdx'
```
Add a differencing disk
```powershell
New-VHD -Path 'D:\Virtual Machines\PLAB2.vhdx' -Differencing -ParentPath 'C:\Users\Public\Documents\Hyper-V\Virtual hard disks\PLABWIN102.vhdx'
Add-VMHardDrive PLABWIN102 SCSI -Path 'D:\Virtual Machines\PLAB2.vhdx'
```
Add a passthrough disk
```powershell
Set-Disk -Number 1 -IsOffline $true
Add-VMHardDiskDrive PLABWIN102 IDE 1 -DiskNumber 1
```
Create a SAN
```powershell
New-VMSan -Name "PLABS-Fc"
Add-VMFibreChannelHBA -VMName PLABDC02 -SanName "PLABS-Fc"
```
### Hyper-V replica lab
Emphasizes [**`VMReplication`**](pwsh.md#hyper-v) cmdlets.

```powershell
# PLABDM01
Enable-NetFirewallRule VIRT-HVRHTTPL-In-TCP-NoScope,VIRT-HVRHTTPSL-In-TCP-NoScope
```
Enable incoming replication on the receiving server
```powershell
#PLABSA01
Enable-NetFirewallRule VIRT-HVRHTTPL-In-TCP-NoScope,VIRT-HVRHTTPSL-In-TCP-NoScope
Set-Disk -Number 1,3,4 -IsOffline $false -IsReadOnly $false
New-Volume -DiskNumber 1 -FileSystem NTFS -FriendlyName VMReplica -DriveLetter E
Set-VmReplicationServer -ReplicationEnabled $true -AllowedAuthenticationType kerberos -ReplicationAllowedFromAnyServer $true -DefaultStorageLocation E:\VHD
```
Configure one VM and initiate initial replication
```powershell
# PLABDM01
Test-VMReplicationConnection PLABDC02 plabsa01.practicelabs.com 80 Kerberos
Enable-VMReplication PLABDC02 plabsa01.practicelabs.com 80 Kerberos
Start-VMInitialReplication PLABDC02
```
Repeat for another VM
```powershell
Enable-VMReplication PLABWIN811 plabsa01.practicelabs.com 80 Kerberos
Start-VMInitialReplication PLABWIN811
```
Initiate a planned failover
```powershell
Start-VMFailover PLABDC02
Start-VM PLABDC02
```
### WSUS lab
Almost totally GUI configuration of WSUS server after installation
```powershell
# PLABDM01
Add-WindowsFeature updateservices,updateservices-widdb,updateservices-services -IncludeManagementTools
mkdir C:\updates
'C:\Program Files\Update Services\Tools\wsusutil.exe' postinstall content_dir=C:\updates
```
### WSUS (Sec+)
```powershell
# PLABDM01
Set-Disk -Number 1 -IsOffline $false
Set-Disk -Number 1 -IsReadOnly $false
New-Volume -DiskNumber 1 -Filesystem NTFS - FriendlyName WSUS -DriveLetter E
Add-WindowsFeature updateservices,updateservices-widdb,updateservices-services -IncludeManagementTools
'C:\Program Files\Update Services\Tools\wsusutil.exe' postinstall content_dir=E:\updates
$wsus = Get-WsusServer
$config = $wsus.GetConfiguration()
```
Proxy
```powershell
$config.UseProxy = $true
$config.ProxyName = 'proxy'
$config.ProxyServerPort = 80
```
English language
```powershell
$config.AllUpdateLanguagesEnabled = $false
$config.SetEnabledUpdateLanguages('en')
$config.Save()
```
Upstream server is Microsoft Update
```powershell
Set-WsusServerSynchronization –SyncFromMU
```
Select products and classifications
```powershell
Get-WSUSProduct | Where-Object {$_.Product.Title -In ('Windows 10','Windows 8.1')} | Set-WSUSProduct
Get-WSUSClassification | Where-Object {$_.Classification.Title -eq 'Critical Updates'} | Set-WSUSClassification
```
Get WSUS Subscription and perform initial synchronization
```powershell
$sub = $wsus.GetSubscription()
$sub.StartSynchronization()
$sub.SynchronizeAutomatically = $false
```
### Storage replica lab
Actually from the [Practice test][mu:70-740].
```powershell
# On both origin and replica servers
Install-WindowsFeature storage-replica -Restart

Test-SRTopology
New-SRGroup -ComputerName server1
New-SRPartnership -SourceComputerName server1 -SourceRGName rg1 -SourceVolumeName D: -SourceLogVolumeName E: -DestinationComputerName server2 -DestinationRGName rg2 -DestinationVolumeName D: -DestinationLogVolumeName E:
```
### Certificates
- ADCSCertificationAuthority
[`Install`][Install-AdcsCertificationAuthority]<sup>[?][msdocs:Install-AdcsCertificationAuthority]</sup>
- ADCSWebEnrollment
[`Install`][Install-AdcsWebEnrollment]<sup>[?][msdocs:Install-AdcsWebEnrollment]</sup>
- WindowsFeature
[`Add`][Install-WindowsFeature]<sup>[?][msdocs:Install-WindowsFeature]</sup>

```powershell
Add-WindowsFeature -Name ADCS-Cert-Authority,ADCS-Web-Enrollment -IncludeManagementTools
Install-ADCSCertificationAuthority -CAType EnterpriseRootCA
Install-ADCSWebEnrollment
```
Make a duplicate of the "User" template named "SecureUser", with the following changes
- In the **Request Handling** tab, select "Prompt the user during enrollment"
- In the **Security** tab ensure that Authenticated Users has Autoenroll allowed
- In the **Superseded Templates** tab, select User
- In the **Subject Name** tab, clear checkboxes for "Include e-mail name in subject name" and "E-mail name"
```powershell
Add-CATemplate SecureUser
```
### Hyperconverged failover cluster
[MeasureUp][mu:70-740]
```powershell
New-Cluster -Name HC-CLU1 -Node node1, node2, node3, node4 -NoStorage
Enable-ClusterStorageSpacesDirect -CacheMode Disabled -AutoConfig:0 -SkipEligibilityChecks
New-StoragePool -StorageSubSystemFriendlyName *Cluster* -FriendlyName S2DPool -ProvisioningTyupeDefault Fixed -PhysicalDisk (Get-PhysicalDisk | Where-Object -Property CanPool -eq $true)
$pool = Get-StoragePool S2DPool
New-StorageTier -StoragePoolUniqueID ($pool).UniqueID -FriendlyName Performance -MediaType HDD -ResiliencySettingName Mirror
New-StorageTier -StoragePoolUniqueID ($pool).UniqueID -FriendlyName Capacity -MediaType HDD -ResiliencySettingName Parity
New-Volume -StoragePool $pool -FriendlyName SharedVol1 -FileSystem CSVFS_REFS -StorageTierFriendlyNames Performance, Capacity -StorageTierSizes 2gb, 10gb
```
