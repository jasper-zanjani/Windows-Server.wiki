# Hyper-V configuration
[Hyper-V]: # 'Hyper-V&#10;Windows Server 2016 role and Type 1 Hypervisor&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 165'
[partition]: # 'partition&#10;individual environments created by hypervisor, each of which has its own operating system installed and accesses the computer\'s hardware via the hypervisor&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 167'
[Sconfig]: # 'Sconfig&#10;script-based configuration interface for Hyper-V Server&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 168'
[explicit remoting]: # 'explicit remoting&#10;opening a temporary or persistent Powershell session to a remote system&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 176'
[implicit remoting]: # 'implicit remoting&#10;running a cmdlet specifying the `ComputerName` parameter, which directs its function to the remote system&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 177'
[PowerShell Direct]: # 'PowerShell Direct&#10;a means of connecting to a Hyper-V guest operating system from the host operating system, using a PowerShell session&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 180'
[Nested virtualization]: # 'Nested virtualization&#10;ability to configure a Hyper-V guest VM to function as a Hyper-V host&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 181'
[CredSSP]: #hyper-v-configuration 'Credential Security Support Provider (CredSSP)&#10;Authentication protocol used as an alternative to Kerberos when trying to establish a Powershell remoting session between two hosts not in the same domain or forest.&#10;Zacker, Craig. _Installation, Storage and Compute with Windows Server 2016: Exam Ref 70-740_. 2017: 176'

[Hyper-V][Hyper-V] is a Type I hypervisor and role that allows a Windows Server 2016 **host** to create VMs, called **guests**.
In Type I virtualization, the hypervisor forms an abstraction layer that interacts directly with the host hardware.
In this model, the individual environments created by the hypervisor, including the host operating system and guest VMs, are called [partitions][partition].

Hyper-V Server, a free product available for download is limited to the command-line Server Core interface, however it does include [`Sconfig`][Sconfig] to aid configuration.

Hyper-V can be managed remotely using the GUI (Hyper-V Manager, `hyper-v-tools`), or Powershell (`hyper-v-powershell`).
Authentication can be via Kerberos or [CredSSP][CredSSP], which must be [enabled](pwsh.md#enable-credssp "Enable CredSSP") on both server and client.
Powershell remoting in turn, can be [explicit][explicit remoting] or [implicit][implicit remoting].
[PowerShell Direct][PowerShell Direct] allows easy remoting to VMs by using the `-VmName` Powershell parameter.

[Nested virtualization][Nested virtualization] is a new capability where a virtual host running Windows Server 2016 on a physical host also running Windows Server 2016 can host nested VMs, after some [configuration](pwsh.md#implement-nested-virtualization "Implement nested virtualization").
