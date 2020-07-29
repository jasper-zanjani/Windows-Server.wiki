# Activation
[Activation threshold]: #upgrade-and-migration 'Activation threshold&#10;Minimum of 25 workstation systems or five server systems as clients for KMS&#10;KMS hosts maintain a cache of the 50 most recent workstation requests, and KMS activations expire every 180 days (ref Activation validity interval). &#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 36'
[Activation validity interval]: #upgrade-and-migration 'Activation validity interval&#10;180 days for KMS activations, although clients attempt to renew every 7 days&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 37'
[Active Directory-based activation]: #upgrade-and-migration 'Active Directory-based activation&#10;Use of AD DS for communication and data storage instead of a KMS host&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 39'
[AVMA]: #upgrade-and-migration 'Automatic Virtual Machine Activation (AVMA)&#10;Simplifies the process of activating VMs created on Hyper-V servers, whereby a binding is created between the host server and the activation mechanism on each VM, which are activated automatically and remain so.&#10;Requires Datacenter Edition of WS 2016 or WS 2012 R2 on the host server and a specific key, depending on the version of Windows Server on the VM.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 41'


Server installations are also influenced by choice of activation model. 
[MAK][MAK] is suitable for small networks, but large enterprises may opt for [KMS][KMS].
- **MAK** activations are subdivided into [Independent][MAK Independent] and [Proxy][MAK Proxy], based on whether or not a [VAMT][VAMT] is used.
- **KMS** activations, which distribute [GVLK][GVLK]s, are valid for a [period of time][Activation validity interval] and require the installation of a [role][Volume Activation Services] and [management tools][Volume Activation Tools].
KMS operates on TCP port 1688.
- [**AVMA**][AVMA] simplifies the process of activating Hyper-V VMs running Windows Server 2012 or 2016.

[**Active Directory-based activation**][Active Directory-based activation] is an alternative for enterprises who opt to activate licenses through the existing AD DS domain infrastructure.
Any domain-joined computers running a supported OS with a GVLK will be activated automatically and transparently.
The domain must be extended to the Windows Server 2012 R2 or higher schema level, and a **KMS host key** must be added using the VAMT.
After Microsoft verifies the KMS host key, client computers are activated by receiving an activation object from the DC. <sup>[MS Docs](https://docs.microsoft.com/en-us/windows/deployment/volume-activation/activate-using-active-directory-based-activation-client)</sup>
