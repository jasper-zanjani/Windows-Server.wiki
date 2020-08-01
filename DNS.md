**Zones** can be considered one or more DNS domains or subdomains, associated with **zone files**, which compose the DNS database itself and contain two types of entries:
- **Parser commands**, which provide shorthand ways to enter records: `$ORIGIN`, `$INCLUDE`, and `$TTL`
- **Resource records** are whitespace delimited text files with columns for name, time to live, class, type, and data
In Windows Server, zone files can be file-based or integrated with Active Directory.

The copies of zone files local to individual DNS servers can be **primary** (read/write) or **secondary** (read-only).
A primary zone is a writable copy of a DNS zone that exists on a DNS server.
A secondary zone for a particular FQDN necessitates the presence of a primary zone for the same zone; in fact defining it via PowerShell requires specifying that zone's `MasterServers`.

#### Query traffic
The process of resolving a query by querying other DNS servers is called **recursion**.
Recursion can be disabled outright but Windows Server 2016 supports **recursion scopes** which will allow recursion to be disabled unless certain conditions are met (such as receiving the request on a particular interface).

There are two types of query in the context of recursion:
- **Recursive query** sent by the petitioner: that is, the original query which begins recursion.
- **Iterative query**: individual queries sent out to authoritative name servers in order to resolve a recursive query.

**Root hints** are preconfigured root servers that are necessary to begin the recursion process.
The DNS Server service stores root hints in `%systemroot%\System32\dns\CACHE.DNS`.
These can be edited through the GUI or by using the PowerShell commands `Add-`, `Import-`, `Remove-`, and `Set-DnsServerRootHint`. 

**Forwarding** of a request occurs when a petitioned DNS server is unable to resolve the query because it is both:
- Non-authoritative for the specified zone, and
- Does not have the response cached.

Two actions are possible when forwarding:
- Configure a DNS server only to respond to queries it can satisfy by referencing locally-stored zone information, forwarding all other requests.
- Configure forwarding for specific zones through **conditional forwarding**

A secondary zone is not to be confused with **delegation**, where a DNS server delegates authority over part of its namespace (i.e. a subdomain) to one or more other servers.

Windows Server 2016 supports a DNS **GlobalNames** zone meant to supercede WINS, which served a role similar to DNS for the old NetBIOS naming standard.
NetBIOS names use a nonhierarchical structure (i.e. are a single name and not divisible into sub-domains) based on a name up to 16 characters long (although the 16th character defines a particular service running on the host defined by the previous 15).
An organization must share a single GlobalNames zone, which must be created in PowerShell manually.

#### Resource records 
**Zone scavenging** allows servers with stale records to remove them.
This feature is disabled by default, but can be set at the server or zone level.

Type  | Description
:---  | :---
A     | IPv4 address record
AAAA  | IPv6 address record
CNAME | Hostname or alias for hosts in the domain
MX    | Where mail for the domain should be delivered
NS    | Name servers
PTR   | Reverse lookup
SOA   | Each zone contains a single SOA record
SRV   | Generalized service location record, used for newer protocols instead of protocol-specific records
TXT   | Typically holds machine-readable data

#### Zones
- **Primary zones** use **zone files** can be deployed on DCs, member servers, or even standalone computers.
- **Active Directory Integrated Zones** store all data within AD, not zone files.
These allow **multi-master zones**, meaning any DC can process zone updates and the zone can be replicated to any DC in the domain or forest.
These zones can also secure dynamic updates, which can be performed by clients or DHCP.
- **Secondary zones** are read-only replicas of primary zones and need permission to transfer zones from the primary.
- **Stub zone** contains only name server (NS) records of another zone, but unlike a forwarder is able to update when name servers in a target zone change.
- **Reverse Lookup zones** are used to resolve IP addresses to FQDNs.
Reverse lookup zones for public IP address space are often administered by ISPs, and they are useful in spam filtering to double-check the source domain name with the IP address.
- **GlobalNames zones** provide "single label name resolution" (as opposed to a FQDN) and are intended to replace WINS servers.

#### Security
- [DNSSEC](DNSSEC) offers security features using public key certificates.
- A **socket pool** can be used to configure the DNS server to use a random source port when issuing DNS queries.
- **Response rate limiting** can pose a defense against DNS DoS attacks by ignoring potentially malicious, repetitive requests.
- **DNS-based Authentication of Named Entities (DANE)** is supported by Windows Server 2016 to reduce man-in-the-middle attacks.
DANE works by informing DNS clients requesting records from the domain which Certification Authoority they must expect digital certificates to be issued from.

#### Policies
**Zone transfer policies** can prevent or allow zone transfers to any server, to name servers, or to servers specified by FQDN or IP address.
DNS Policy is a new feature in Windows Server 2016 that can control DNS server behavior depending on certain criteria.
These criteria include:
- Client subnet
- Recursion scope
- Zone scope

### PowerShell
The cmdlets included within the **dnsserver** module are actually functions; this is especially relevant when implementing [ JEA ](JEA).

Function | Description
:--- | :---
[Get-DnsServer](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServer ) | Retrieves a DNS server configuration.
[Set-DnsServer](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServer ) | Overwrites a DNS server configuration.
[Test-DnsServer](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Test-DnsServer ) | Tests that a specified computer is a functioning DNS server.
[Clear-DnsServerCache](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Clear-DnsServerCache ) | Clears resource records from a cache on the DNS server.
[Get-DnsServerCache](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerCache ) | Retrieves DNS server cache settings.
[Set-DnsServerCache](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerCache ) | Modifies cache settings for a DNS server.
[Show-DnsServerCache](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Show-DnsServerCache ) | Shows the records in a DNS Server Cache.
[Add-DnsServerClientSubnet](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerClientSubnet ) | Adds a client subnet to a DNS server.
[Get-DnsServerClientSubnet](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerClientSubnet ) | Gets client subnets for a DNS server.
[Remove-DnsServerClientSubnet](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Remove-DnsServerClientSubnet ) | Removes a client subnet from a DNS server.
[Set-DnsServerClientSubnet](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerClientSubnet ) | Updates the IP addresses in a client subnet.
[Add-DnsServerConditionalForwarderZone](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerConditionalForwarderZone ) | Adds a conditional forwarder to a DNS server.
[Set-DnsServerConditionalForwarderZone](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerConditionalForwarderZone ) | Changes settings for a DNS conditional forwarder.
[Get-DnsServerDiagnostics](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerDiagnostics ) | Retrieves DNS event logging details.
[Set-DnsServerDiagnostics](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerDiagnostics ) | Sets debugging and logging parameters.
[Add-DnsServerDirectoryPartition](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerDirectoryPartition ) | Creates a DNS application directory partition.
[Get-DnsServerDirectoryPartition](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerDirectoryPartition ) | Gets a DNS application directory partition.
[Register-DnsServerDirectoryPartition](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Register-DnsServerDirectoryPartition ) | Registers a DNS server in a DNS application directory partition.
[Remove-DnsServerDirectoryPartition](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Remove-DnsServerDirectoryPartition ) | Removes a DNS application directory partition.
[Unregister-DnsServerDirectoryPartition](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Unregister-DnsServerDirectoryPartition ) | Deregisters a DNS server from a DNS application directory partition.
[Export-DnsServerDnsSecPublicKey](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Export-DnsServerDnsSecPublicKey ) | Exports DS and DNSKEY information for a DNSSEC-signed zone.
[Get-DnsServerDnsSecZoneSetting](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerDnsSecZoneSetting ) | Gets DNSSEC settings for a zone.
[Set-DnsServerDnsSecZoneSetting](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerDnsSecZoneSetting ) | Changes settings for DNSSEC for a zone.
[Test-DnsServerDnsSecZoneSetting](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Test-DnsServerDnsSecZoneSetting ) | Validates DNSSEC settings for a zone.
[Get-DnsServerDsSetting](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerDsSetting ) | Retrieves DNS Server Active Directory settings
[Set-DnsServerDsSetting](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerDsSetting ) | Modifies DNS Active Directory settings.
[Get-DnsServerEDns](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerEDns ) | Gets EDNS configuration settings on a DNS server.
[Set-DnsServerEDns](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerEDns ) | Changes EDNS settings on a DNS server.
[Add-DnsServerForwarder](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerForwarder ) | Adds server level forwarders to a DNS server.
[Get-DnsServerForwarder](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerForwarder ) | Gets forwarder configuration settings on a DNS server.
[Remove-DnsServerForwarder](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Remove-DnsServerForwarder ) | Removes server level forwarders from a DNS server.
[Set-DnsServerForwarder](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerForwarder ) | Changes forwarder settings on a DNS server.
[Get-DnsServerGlobalNameZone](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerGlobalNameZone ) | Retrieves DNS server GlobalName zone configuration details.
[Set-DnsServerGlobalNameZone](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerGlobalNameZone ) | Changes configuration settings for a GlobalNames zone.
[Get-DnsServerGlobalQueryBlockList](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerGlobalQueryBlockList ) | Gets a global query block list.
[Set-DnsServerGlobalQueryBlockList](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerGlobalQueryBlockList ) | Changes settings of a global query block list.
[Show-DnsServerKeyStorageProvider](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Show-DnsServerKeyStorageProvider ) | Returns a list of key storage providers.
[Disable-DnsServerPolicy](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Disable-DnsServerPolicy ) | Disables DNS server policies.
[Enable-DnsServerPolicy](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Enable-DnsServerPolicy ) | Enables DNS server policies.
[**Add-DnsServerPrimaryZone**](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerPrimaryZone ) | Adds a primary zone to a DNS server.
[ConvertTo-DnsServerPrimaryZone](https://docs.microsoft.com/en-us/powershell/module/dnsserver/ConvertTo-DnsServerPrimaryZone ) | Converts a zone to a DNS primary zone.
[Restore-DnsServerPrimaryZone](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Restore-DnsServerPrimaryZone ) | Restores primary DNS zone contents from Active Directory or from a file.
[**Set-DnsServerPrimaryZone**](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerPrimaryZone ) | Changes settings for a DNS primary zone.
[Add-DnsServerQueryResolutionPolicy](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerQueryResolutionPolicy ) | Adds a policy for query resolution to a DNS server.
[Get-DnsServerQueryResolutionPolicy](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerQueryResolutionPolicy ) | Gets policies for query resolution from a DNS server.
[Remove-DnsServerQueryResolutionPolicy](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Remove-DnsServerQueryResolutionPolicy ) | Removes a policy for query resolution from a DNS server.
[Set-DnsServerQueryResolutionPolicy](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerQueryResolutionPolicy ) | Updates settings of a query resolution policy on a DNS server.
[Get-DnsServerRecursion](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerRecursion ) | Retrieves DNS server recursion settings.
[Set-DnsServerRecursion](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerRecursion ) | Modifies recursion settings for a DNS server.
[Add-DnsServerRecursionScope](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerRecursionScope ) | Adds a recursion scope on a DNS server.
[Get-DnsServerRecursionScope](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerRecursionScope ) | Gets the DNS server recursion scopes.
[Remove-DnsServerRecursionScope](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Remove-DnsServerRecursionScope ) | Removes a recursion scope from a DNS server.
[Set-DnsServerRecursionScope](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerRecursionScope ) | Modifies a recursion scope on a DNS server.
[Add-DnsServerResourceRecord](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerResourceRecord ) | Adds a resource record of a specified type to a specified DNS zone.
[Get-DnsServerResourceRecord](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerResourceRecord ) | Gets resource records from a specified DNS zone.
[Remove-DnsServerResourceRecord](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Remove-DnsServerResourceRecord ) | Removes specified DNS server resource records from a zone.
[Set-DnsServerResourceRecord](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerResourceRecord ) | Changes a resource record in a DNS zone.
[Add-DnsServerResourceRecordA](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerResourceRecordA ) | Adds a type A resource record to a DNS zone.
[Add-DnsServerResourceRecordAAAA](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerResourceRecordAAAA ) | Adds a type AAAA resource record to a DNS server.
[Set-DnsServerResourceRecordAging](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerResourceRecordAging ) | Begins aging of resource records in a specified DNS zone.
[Add-DnsServerResourceRecordCName](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerResourceRecordCName ) | Adds a type CNAME resource record to a DNS zone.
[Add-DnsServerResourceRecordDnsKey](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerResourceRecordDnsKey ) | Adds a type DNSKEY resource record to a DNS zone.
[Add-DnsServerResourceRecordDS](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerResourceRecordDS ) | Adds a type DS resource record to a DNS zone.
[Import-DnsServerResourceRecordDS](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Import-DnsServerResourceRecordDS ) | Imports DS resource record information from a file.
[Add-DnsServerResourceRecordMX](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerResourceRecordMX ) | Adds an MX resource record to a DNS server.
[Add-DnsServerResourceRecordPtr](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerResourceRecordPtr ) | Adds a type PTR resource record to a DNS server.
[Get-DnsServerResponseRateLimiting](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerResponseRateLimiting ) | Displays the RRL settings on a DNS server.
[Set-DnsServerResponseRateLimiting](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerResponseRateLimiting ) | Enables RRL on a DNS server.
[Add-DnsServerResponseRateLimitingExceptionlist](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerResponseRateLimitingExceptionlist ) | Adds an RRL exception list on the DNS server.
[Get-DnsServerResponseRateLimitingExceptionlist](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerResponseRateLimitingExceptionlist ) | Enumerates the RRL exception lists on a DNS Server.
[Remove-DnsServerResponseRateLimitingExceptionlist](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Remove-DnsServerResponseRateLimitingExceptionlist ) | Removes an RRL exception list from a DNS server.
[Set-DnsServerResponseRateLimitingExceptionlist](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerResponseRateLimitingExceptionlist ) | Updates the settings of an RRL exception list.
[Add-DnsServerRootHint](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerRootHint ) | Adds root hints on a DNS server.
[Get-DnsServerRootHint](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerRootHint ) | Gets root hints on a DNS server.
[Import-DnsServerRootHint](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Import-DnsServerRootHint ) | Copies root hints from a DNS server.
[Remove-DnsServerRootHint](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Remove-DnsServerRootHint ) | Removes root hints from a DNS server.
[Set-DnsServerRootHint](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerRootHint ) | Replaces a list of root hints.
[Get-DnsServerScavenging](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerScavenging ) | Gets DNS aging and scavenging settings.
[Set-DnsServerScavenging](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerScavenging ) | Changes DNS server scavenging settings.
[Start-DnsServerScavenging](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Start-DnsServerScavenging ) | Notifies a DNS server to attempt a search for stale resource records.
[**Add-DnsServerSecondaryZone**](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerSecondaryZone ) | Adds a DNS server secondary zone.
[ConvertTo-DnsServerSecondaryZone](https://docs.microsoft.com/en-us/powershell/module/dnsserver/ConvertTo-DnsServerSecondaryZone ) | Converts a primary zone or stub zone to a secondary zone.
[Restore-DnsServerSecondaryZone](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Restore-DnsServerSecondaryZone ) | Restores secondary zone information from its source.
[**Set-DnsServerSecondaryZone**](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerSecondaryZone ) | Changes settings for a DNS secondary zone.
[Get-DnsServerSetting](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerSetting ) | Retrieves DNS server settings.
[Set-DnsServerSetting](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerSetting ) | Modifies DNS server settings.
[Add-DnsServerSigningKey](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerSigningKey ) | Adds a KSK or ZSK to a signed zone.
[Get-DnsServerSigningKey](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerSigningKey ) | Gets zone signing keys.
[Remove-DnsServerSigningKey](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Remove-DnsServerSigningKey ) | Removes signing keys.
[Set-DnsServerSigningKey](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerSigningKey ) | Changes settings of a signing key.
[Disable-DnsServerSigningKeyRollover](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Disable-DnsServerSigningKeyRollover ) | Disables key rollover on an input key.
[Enable-DnsServerSigningKeyRollover](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Enable-DnsServerSigningKeyRollover ) | Enables rollover on the input key.
[Invoke-DnsServerSigningKeyRollover](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Invoke-DnsServerSigningKeyRollover ) | Initiates rollover of signing keys for the zone.
[Step-DnsServerSigningKeyRollover](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Step-DnsServerSigningKeyRollover ) | Rolls over a KSK that is waiting for a parent DS update.
[Clear-DnsServerStatistics](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Clear-DnsServerStatistics ) | Clears all DNS server statistics or statistics for zones.
[Get-DnsServerStatistics](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerStatistics ) | Retrieves DNS server statistics or statistics for zones.
[**Add-DnsServerStubZone**](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerStubZone ) | Adds a DNS stub zone.
[**Set-DnsServerStubZone**](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerStubZone ) | Changes settings for a DNS server stub zone.
[Add-DnsServerTrustAnchor](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerTrustAnchor ) | Adds a trust anchor to a DNS server.
[Get-DnsServerTrustAnchor](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerTrustAnchor ) | Gets trust anchors on a DNS server.
[Import-DnsServerTrustAnchor](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Import-DnsServerTrustAnchor ) | Imports a trust anchor for a DNS server.
[Remove-DnsServerTrustAnchor](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Remove-DnsServerTrustAnchor ) | Removes a trust anchor from a DNS server.
[Get-DnsServerTrustPoint](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerTrustPoint ) | Gets trust points on a DNS server.
[Update-DnsServerTrustPoint](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Update-DnsServerTrustPoint ) | Updates all trust points in a DNS trust anchor zone.
[Add-DnsServerVirtualizationInstance](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerVirtualizationInstance ) | Adds a virtualization instance.
[Get-DnsServerVirtualizationInstance](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerVirtualizationInstance ) | Gets the virtualization instances on the DNS server.
[Remove-DnsServerVirtualizationInstance](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Remove-DnsServerVirtualizationInstance ) | Removes a virtualization instance.
[Set-DnsServerVirtualizationInstance](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerVirtualizationInstance ) | Updates the virtualization instance on the DNS server.
[Export-DnsServerZone](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Export-DnsServerZone ) | Exports contents of a zone to a file.
[Get-DnsServerZone](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerZone ) | Gets details of DNS zones on a DNS server.
[Remove-DnsServerZone](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Remove-DnsServerZone ) | Removes a zone from a DNS server.
[Resume-DnsServerZone](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Resume-DnsServerZone ) | Resumes name resolution on a suspended zone.
[Suspend-DnsServerZone](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Suspend-DnsServerZone ) | Suspends a zone on a DNS server.
[Sync-DnsServerZone](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Sync-DnsServerZone ) | Checks the DNS server memory for changes, and writes them to persistent storage.
[Get-DnsServerZoneAging](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerZoneAging ) | Gets DNS aging settings for a zone.
[Set-DnsServerZoneAging](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerZoneAging ) | Configures DNS aging settings for a zone.
[**Add-DnsServerZoneDelegation**](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerZoneDelegation ) | Adds a new delegated DNS zone to an existing zone.
[Get-DnsServerZoneDelegation](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerZoneDelegation ) | Gets the zone delegations of a DNS server zone.
[Remove-DnsServerZoneDelegation](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Remove-DnsServerZoneDelegation ) | Removes a name server or delegation from a DNS zone.
[**Set-DnsServerZoneDelegation**](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerZoneDelegation ) | Changes delegation settings for a child zone.
[Reset-DnsServerZoneKeyMasterRole](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Reset-DnsServerZoneKeyMasterRole ) | Transfers the role of Key Master for a DNS zone.
[Add-DnsServerZoneScope](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerZoneScope ) | Adds a zone scope to an existing zone.
[Get-DnsServerZoneScope](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerZoneScope ) | Gets the scopes of a zone on a DNS server.
[Remove-DnsServerZoneScope](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Remove-DnsServerZoneScope ) | Removes a zone scope from an existing zone.
[Invoke-DnsServerZoneSign](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Invoke-DnsServerZoneSign ) | Signs a DNS server zone.
[Start-DnsServerZoneTransfer](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Start-DnsServerZoneTransfer ) | Starts a zone transfer for a secondary DNS zone from master servers.
[Add-DnsServerZoneTransferPolicy](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Add-DnsServerZoneTransferPolicy ) | Adds a zone transfer policy to a DNS server.
[Get-DnsServerZoneTransferPolicy](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Get-DnsServerZoneTransferPolicy ) | Gets the zone transfer policies on a DNS server.
[Remove-DnsServerZoneTransferPolicy](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Remove-DnsServerZoneTransferPolicy ) | Removes a zone transfer policy from a DNS server.
[Set-DnsServerZoneTransferPolicy](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Set-DnsServerZoneTransferPolicy ) | Updates a zone transfer policy on a DNS server.
[Invoke-DnsServerZoneUnsign](https://docs.microsoft.com/en-us/powershell/module/dnsserver/Invoke-DnsServerZoneUnsign ) | Unsigns a DNS server zone.
