DNS server role requiremenets:
- Statically assigned IP
- Signed-in user must be member of local Administrators group

There are several recommended DNS deployment scenarios, all of which involve installing DNS on a [ Server Core ](Server-Core) or [ Nano Server ](Nano-Server) instance.
This is because these installation options offer a reduced attack surface, a reduced resource footprint, and reduced patching requirements.
- **DNS on DC**: 
All DNS features are available and supports AD-integrated, primary, secondary, and stub zones.
- **DNS on RODC**: 
Passes DNS zone updates to a writeable DC
- **DNS on standalone member server**: 
Supports **file-based** primary, secondary, and stub zones but requiring zone replication 
because there is no integration over AD.

As of early 2017, Nano Server only supported a few roles, including [DNS](DNS), but was only able to do so with some limitations
- Nano Server can only support file-based DNS and cannot host AD-integrated zones.
- Nano Server only supports the [Semi-Annual servicing channel](Servicing-Channels) license.
- Nano Server is not suitable for primary zones, only caching-only, forwarder, or secondary zone DNS servers
