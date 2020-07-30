# Hyper-V networking
<!-- Concepts -->
[external virtual switch]: #hyper-v-networking 'external virtual switch&#10;bound to networking protocol stack in the host operating system and connected to a physical network interface adapter on the host, allowing VMs to access the network to which the physical adapter is connected&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 241'
[internal virtual switch]: #hyper-v-networking 'internal virtual switch&#10;Bound to a separate instance of the networking protocol stack in the host operating system, independent from the physical network interface adapter and its connected network, it allows VMs to access the virtual network, including the host operating system.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 241'
[legacy network adapter]: #hyper-v-networking 'legacy network adapter&#10;Also "emulated network adapter", one of two types of virtual network adapter supported by Generation 1 VMs in Hyper-V, which makes calls directly to the hypervisor.&#10;Generation 1 VMs could not boot from PXE without a legacy network adapter, however their performance is worse than that of synthetic network adapters.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 248'
[Microsoft Network Adapter Multiplexor Driver]: #hyper-v-networking 'Microsoft Network Adapter Multiplexor Driver&#10;Network component installed after configuring a NIC team in Window Server 2016&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 249'
[private virtual switch]: #hyper-v-networking 'private virtual switch&#10;Exists only in the Hyper-V server and is accessible only to the VMs running on it, and is inaccessible to the host operating system itself.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 241'
[RDMA]: #hyper-v-networking 'Remote Direct Memory Access (RDMA)&#10;network adapter technology and network transmission method that can send large amounts of data with low latency and without processor intervention&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 253'
[SET]: #hyper-v-networking 'Switch Embedded Teaming (SET)&#10;Hyper-V-only variation of NIC teaming that is implemented wholly within a virtual switch&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 253'
[synthetic network adapter]: #hyper-v-networking 'synthetic network adapter&#10;One of two types of virtual network adapter supported by Generation 1 VMs in Hyper-V, which does not correspond to a real-world product.&#10;Hyper-V synthetic network adapters communicate with the host operating system through the VMBus&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 247'
[VMQ]: #hyper-v-networking 'Virtual Machine Queue (VMQ)&#10;Network performance enhancement feature enabled by Windows Server 2016 automatically when it detects physical network adapters that run at 10 Gbps or faster. &#10;Physical network adapter that support VMQ filters inbound packets based on the destination address and then forwards queues for each to the host operating system&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 251'
[LACP]: # 'Link Aggregation Control Protocol (LACP)&#10;common aggregation protocol that allows multiple physical ports to be bound together&#10;Dulaney, Emmett. _CompTIA Network+ N10-007 Exam Cram, 6th Edition_.: 121'


<!-- Powershell cmdlets-->
[Enable-NetAdapterRdma]: #enable-netadapterrdma '```&#10;PS C:\> Enable-NetAdapterRdma&#10;```&#10;Enable RDMA on adapters&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 254'
[Enable-NetAdapterVmq]: #enable-netadaptervmq '```&#10;PS C:\> Enable-NetAdapterVmq&#10;```&#10;Enable VMQ on a specific adapter&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 252'
[Get-NetAdapterRdma]: #get-netadapterrdma '```&#10;PS C:\> Get-NetAdapterRdma&#10;```&#10;Display the current RDMA status of network adapters&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 254'
[Get-NetAdapterVmq]: #get-netadaptervmq '```&#10;PS C:\> Get-NetAdapterVmq&#10;```&#10;Discover whether physical network adapters support VMQ&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 252'
[Get-NetAdapterVmqQueue]: #get-netadaptervmqqueue '```&#10;PS C:\> Get-NetAdapterVmqQueue&#10;```&#10;See which VMQ queries are assigned to which processors&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 252'
[Set-NetAdapterVmq]: #set-netadaptervmq '```&#10;PS C:\> Set-NetAdapterVmq&#10;```&#10;Modify default VMQ settings&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 253'

Virtual switches can be [external][external virtual switch], [internal][internal virtual switch], or [private][private virtual switch] (in order of decreasing access).
Up to 8 network adapters can be [added][Add-VMNetworkAdapter] to a Windows Server 2016 Hyper-V VM.

Hyper-V maintains a pool of MAC addresses which are assigned to virtual network adapters as they are created.
Hyper-V MAC addresses begin with `00-15-5D`, followed by the last two bytes of the IP address assigned to the server's physical network adapter (i.e. last two octets), then a final byte.

Generation 1 VMs supported [synthetic][synthetic network adapter] and [legacy][legacy network adapter] virtual network adapters, but in Generation 2 VMs only synthetic adapters are used.
Generation 1 VMs can only boot from network (PXE) when using a legacy adapter.

Physical hosts running Windows Server 2016 can support teams of up to 32 NICs, but Hyper-V VMs are limited to teams of two.
The team must first be configured in the host operating system and appears as a single [interface][Microsoft Network Adapter Multiplexor Driver] in the Virtual Switch Manager.
High-performance [embedded teaming][SET], reliant on [RDMA][RDMA], can only be configured with [Powershell](pwsh.md#create-a-virtual-switch-with-set-enabled).
- **Teaming Mode** 
  - **Switch Independent**: switch is unaware of presence of NIC team and does not load balance to members; Windows is performing the teaming
  - **Switch Dependent**: switch determines how to distribute inbound network traffic; only supported by specialty hardware
    - **Static Teaming**: switch and host are manually configured (typically supported by server-class switches)
    - [**Link Aggregation Control Protocol (LACP)**][LACP]: dynamically identifies links that are connected between the host and the switch
- **Load Balancing Mode**
  - **Address Hash**: a hash is created based on address components of the packet, which is used to reasonably balance adapters
  - **Hyper-V Port**: NIC teams configured on Hyper-V hosts give VMs independent MAC addresses
  - **Dynamic**: outbound loads are distributed based on a hash of the TCP ports and IP addresses

[Virtual machine queuing][VMQ] will enhance performance if a physical host [supports][Get-NetAdapterVmq] it and it is [enabled][Enable-NetAdapterVmq].

Bandwidth management is achieved by setting limits on the virtual network adapter, in the GUI or in [Powershell][Set-VMNetworkAdapter].

PXE boot is supported in two scenarios:
- Generation 1 VMs with a [**legacy**][legacy network adapter] virtual network adapter support PXE boot (but not [**synthetic**][synthetic network adapter]). Generation 1 VMs are limited to 2 TB in size and do not support many of the advanced features that Generation 2 VMs do. But PXE Boot remains one of the primary reasons to continue using a Generation 1 VM.
- Generation 2 VMs with a synthetic network adapter also support PXE boot. would also support bandwidth management and VMQ.

Generation 2 VMs also do not support 32-bit OSes, including:
- Windows Server 2008, R2
- Windows 7
- Older Linux distros
- FreeBSD (all)

VMs cannot be upgraded from Generation 1 to Generation 2 easily, although a script named Convert-VMGeneration was once provided by Microsoft and can still be found.
But the VM's **version**, referring to the version of Hyper-V used to create it, **can** be upgraded with **`Upgrade-VMVersion`**.
