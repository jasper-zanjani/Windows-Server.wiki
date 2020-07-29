# Shielded VMs
[Shielded VMs]: # 'Shielded Virtual Machine&#10;Windows Server 2016 Datacenter edition feature that provides VMs with protection from compromised administrators that have access to the Hyper-V host computer by encrypting the VM state and virtual disks&#10;A shielded VM is a generation 2 VM that has a virtual TPM, is encrypted using BitLocker, and can run only on healthy and approved hosts in a guarded fabric.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 6'
[guarded host]: # 'Guarded host&#10;Windows Server 2016 Datacenter edition Hyper-V host that can run shielded VMs only if it can prove that it is running in a known, trusted state to the HGS.'

> Shielded VMs are a feature exclusive to the [Datacenter Edition](datacenter-edition.md) of Windows Server 2016.

As a result of increased virtualization, physical servers that were once secured physically were migrated to Hyper-V hosts that are less secure because they are accessible to **fabric administrators**.
[**Shielded VMs**][Shielded VMs] were introduced to protect **tenant workloads** from inspection, theft, and tampering as a result of being run on potentially compromised hosts.

A security concept closely associated to shielded VMs is the **guarded fabric**, which is a collection of nodes cooperating to protect shielded Hyper-V guests. The guarded fabric consists of:
- **Host Guardian Service (HGS)** utilizes **remote attestation** to confirm that a node is trusted; if so, it releases a key enabling the shielded VM to be started. HGS is typically a cluster of 3 nodes.
- [**Guarded hosts**][guarded host]: Windows Server 2016 Datacenter edition Hyper-V hosts that can run shielded VMs only if they can prove they are running in a known, trusted state to the Host Guardian Service.
- Shielded VMs

In a production environment, a **fabric manager** like _Virtual Machine Manager_ would be used to deploy shielded VMs (which are signified by a shield icon).

Shielded VMs must run Windows (8+) or Windows Server (2012+), although Linux shielded VMs are now also supported since version Windows Server version 1709.

Shielded VMs are produced by a three-stage process (VHD -> Shielded template -> Shielded VMs)
1. **Preparation**: Install and configure an OS onto a virtual disk file
2. **Templatization**: Convert virtual disk file into a **shielded template**
3. **Provisioning**: Create one or more shielded VMs from the shielded template

Configure HGS in its own new forest <sup>[YouTube](https://youtu.be/DQI3PX0PEAc)</sup>
```powershell
Install-WindowsFeature HostGuardianServiceRole -Restart
Install-HgsServer -HgsDomainName 'savtechhgs.net' -SafeModeAdministratorPassword $adminPassword -Restart
```

