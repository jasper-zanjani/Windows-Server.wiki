[failover cluster]: #high-availability 'failover cluster&#10;group of two or more computers, physical or virtual, running the same application that functions as a single entity to provide high availability, scalability, and fault tolerance&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 311'
[CNO]: #failover-clustering 'cluster name object (CNO)&#10;Computer object in Active Directory associated with a failover cluster&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 313'
[SoFS]: # 'Scale-Out File Server (SoFS)&#10;clustered role that is designed to provide highly available storage for applications, like Hyper-V and SQL Server&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 337'
[Add-ClusterScaleOutFileServer]: #add-clusterscaleoutfileserver '```&#10;PS C:\> Add-ClusterScaleOutFileServer&#10;```&#10;Install the Scale-out File Server role&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 339'
[guest failover cluster]: #failover-clustering 'guest failover cluster&#10;consists solely of VMs running on a single Hyper-V host server&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 341'
[witness]: #high-availability 'witness&#10;resource that casts a vote for the continued operation of a cluster&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 318'
[quorum]: #high-availability 'quorum&#10;provides each node and witness in a cluster with a vote, to prevent a cluster from developing split-brain&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 317'
[Active Directory-detached cluster]: #high-availability 'Active Directory-detached cluster&#10;Cluster whose nodes are joined to a domain but which is not associated with a cluster name object (CNO) in AD&#10;In such a cluster, the name of the cluster and nodes must be registered in DNS, but the nodes still must be joined to an AD DS domain.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 337'
[New-Cluster]: #new-cluster '```&#10;PS> New-Cluster&#10;```&#10;Create a new failover cluster&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 337'

[Failover clusters][failover cluster] are composed of computers called **nodes** and can be created using [`New-Cluster`][New-Cluster].
which typically possess a secondary network adapter, used for cluster communications. 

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

### Cluster management
[Add-ClusterVMMonitoredItem]: pwsh.md#add-clustervmmonitoreditem '```&#10;[PS] Add-ClusterVMMonitoredItem&#10;```&#10;Configures monitoring for a service or an Event Tracing for Windows (ETW) event so that it is monitored on a virtual machine.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 362'

**VM Monitoring** allows specific services to be restarted or failed-over when a problem occurs.
To use VM Monitoring:
- The guest must be joined to the same domain as the host
- The host administrator must be a member of the guest's local Administrators group
- And Windows Firewall rules in the **Virtual Machine Monitoring group** must be enabled.

The service can then be monitored using [`Add-ClusterVMMonitoredItem`][Add-ClusterVMMonitoredItem].

### Migration
[quick migration]: #moving-cluster-vms 'quick migration&#10;move a running or stopped VM after what is usually a brief pause by first copying the memory of the VM to disk and then from the disk to the destination&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 370'

VMs can be moved from node to node of a cluster using [live][Live Migration], [storage][Storage Migration], or [quick][quick migration] migrations.

VM **network health protection** is a feature (enabled by default) that detects whether a VM on a cluster node has a functional connection to a designated network.
If not, the cluster live migrates the VM role to another node that does have such a connection.
This setting can be controlled in **Hyper-V Manager** > VM Settings > Advanced Features > **Protected network**

### Resources
- PowerShell cmdlets in the **failoverclustering** module.

