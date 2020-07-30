# Server storage
[Storage Spaces]: #server-storage 'Storage Spaces&#10;disk virtualization technology that enables a server to combine the storage space from individual physical disks and allocate that space to create virtual disks of any size supported by the hardware.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 123'
[DCB]: #server-storage 'datacenter bridging (DCB)&#10;IEEE standards that define mechanisms for flow control and bandwidth management on a network with multiple traffic types&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 143'
[thinly provisioned]: #server-storage 'thinly provisioned&#10;virtual disk with a maximum size larger than that of currently available storage space&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 126'
[Simple fault tolerance]: #server-storage 'Simple fault tolerance&#10;Data is striped across all of the physical disks in the pool with no fault tolerance&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 127'
[Mirror fault tolerance]: #server-storage 'Mirror fault tolerance&#10;Data is written to two or three physical disks, so that a copy is always immediately available in case of failure.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 127'
[Parity fault tolerance]: #server-storage 'Parity fault tolerance&#10;Data is striped across 3 or more physical disks in the pool along with parity information, which allows reconstruction of data if a physical disk fails&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 128'
[hot spare]: #server-storage 'hot spare&#10;disk that is part of the pool, but its space is not used until a disk failure occurs&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 130'
[tiered storage]: #server-storage 'tiered storage&#10;Storage Spaces feature that enables administrators to use their higher-performance storage devices for their most commonly used files&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 131'

[iSCSI]: #server-storage 'Internet Small Computer System Interface (iSCSI)&#10;SAN technology that enables servers and storage devices to exchange SCSI traffic over an IP network, rather than the more expensive Fibre Channel&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 133'
[iSCSI initiator]: #server-storage 'iSCSI initiator&#10;hardware or software device running on a computer that accesses the storage devices on the SAN and takes the place of the host adapter that traditional SCSI implementations used to connect storage cdevices to a computer&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 133'
[iSCSI target]: #server-storage 'iSCSI target&#10;receives SCSI commands from the initiator and passes them to a storage device, represented by a logical unit number (LUN)&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 134'
[HBA]: #server-storage 'host bus adapter (HBA)&#10;hardware iSCSI initiator, taking the form of an expansion card that includes the functionality of a SCSI host adapter and a Gigabit Ethernet network adapter in one device&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 134'

[iSNS]: #server-storage 'Internet Storage Name Service (iSNS)&#10;Registers the presence of iSCSI initiators and targets on a network and responds to queries from iSNS clients&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 140'
[CNA]: #server-storage 'Converged Network Adapter (CNA)&#10;Combination device that includes Ethernet networking capabilities, a SAN host bus adapter supporting iSCSI, FCoE, or a combination of SAN types.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 143'
[traffic class]: #server-storage 'traffic class&#10;separate types of traffic on a converged network&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 144'
[PFC]: #server-storage 'Priority-based Flow Control (PFC)&#10;method of regulating network traffic to provide lossless data transmissions, as defined by one of the DCB standards&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 145'
[MPIO]: #server-storage 'Multipath I/O (MPIO)&#10;Windows Server 2016 feature that enables a server connected to iSCSI, Fibre Channel, or SAS SAN devices to revert to an alternate path through the network when a connection fails&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 145'

[asymmetric cluster]: #server-storage 'asymmetric cluster&#10;Also "stretch cluster", cluster nodes are divided between two sites, each with its own storage.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 149'

[Storage Spaces][Storage Spaces] can create **storage pools** spanning many drives, from which **virtual disks** (not to be confused with VHD or VHDX files) can be formed.
Fault tolerance of a storage space can be improved by choosing between [Simple][Simple fault tolerance], [Parity][Parity fault tolerance], or [Mirror][Mirror fault tolerance] **layout options**.
Mirror provides better read/write performance than parity.
Individual physical disks can also be configured as [hot spares][hot spare].
If the virtual disk is formatted as **[ReFS][ReFS]**, it can be [thinly provisioned][thinly provisioned] as well.
Storage Spaces also has a featured called [tiered storage][tiered storage], which allows higher-performance devices to be reserved for more commonly used files.

Most modern SANs are based on [iSCSI][iSCSI], and iSCSI devices are of two types: [initiators][iSCSI initiator] that receive I/O requests from the operating system and [targets][iSCSI target] that receive SCSI commands and pass them to storage devices.
Windows Server 2016 includes the **iSCSI Target Server** role service, which allows a drive on one server to be designated as target to the initiator (installed by default) on another computer.
[iSNS][iSNS] facilitates the connection between initiator and target and sees the most use in enterprise networks.
iSNS architecture consists of a **server**, **database**, **clients**, and the **iSNS Protocol (ISNSP)**.

Because the collisions that are typical in Ethernet networks drastically affect the performance of SANs, their traffic is usually isolated from that of other networks.
Windows Server 2016 includes [DCB][DCB] as an installable feature, although a server must have [compatible hardware][CNA].

[Enable-NetQosFlowControl]: #enable-netqosflowcontrol '```&#10;Enable-NetQosFlowControl&#10;```&#10;Enables link level flow control based on the IEEE 802.1p priority.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 145'
[New-NetQosTrafficClass]: #new-netqostrafficclass '```&#10;New-NetQosTrafficClass&#10;```&#10;Creates a traffic class.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 144'

You can [configure][New-NetQosTrafficClass] up to 8 total [traffic classes][traffic class], and a [PFC][PFC] [for each][Enable-NetQosFlowControl].
[Multipath I/O][MPIO] is an installable feature that requires redundant network components and a device specific module (DSM) on every network adapter or host bust adapter that connects to the SAN.

[Storage Replica][Storage Replica] supports one-way replication between standalone servers, between clusters, and between storage devices within an [**asymmetric (stretch) cluster**][asymmetric cluster].
- **Synchronous** replication is possible when the replicated volumes can mirror data immediately, ensuring no data loss in case of failover
- **Asynchronous** replication is preferable when the replication partner is located over a WAN link

Storage Replica improves on DFS Replication, which is exclusively asynchronous and file-based, by using SMBv3 (port 445).
Storage Replica requires two virtual disks, one for logs and one for data, which are the same size for each replication partner, and all the physical disks must use the same sector size.
