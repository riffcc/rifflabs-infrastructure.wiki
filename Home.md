Welcome to the Riff.CC Lab documentation.

# Getting access
For access to the Riff.CC Lab, talk to a Riff.CC Staffer such as Wings.

# Core Services
The core services for the Riff.CC Lab run on a three-node Proxmox cluster called CoreSVC.

* DNS + DHCP (Technitium DNS Server) - ❌ Needs backup + restore, otherwise production ready. ❌ Not HA, massive SPOF
* ACME server (acme-dns) - ✅ Production ready ✅ No need for HA
* Identity Management (KaniDM) - ❌ WIP, not built yet
* Core HAProxy cluster - ❌ WIP - first node needs rebuilding ✅ Highly available
* PXE boot + deploy (Tinkerbell) - ✅ Production ready ✅ Highly available
* VPN/Zero Trust access (Netbird.io) - ❌ WIP