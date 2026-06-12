# Sophos XG Firewall Installation on VMware + Security Policy Configuration
> **Tools & Services:** Sophos XG Firewall | VMware Workstation Pro 17 | Sophos Central | Virtual Networking  
> **Domain:** Network Security | Firewall Configuration | Virtualisation | Security Policy  
> **📄 [View Full Technical Documentation](./Sophos_Installation_Security_Policy_Guide.pdf)**

---

## Background 

Hands-on firewall configuration is a foundational skill in network security. Physical firewall hardware is expensive and inaccessible for lab use, but virtualised firewall environments replicate real-world enterprise network security scenarios at no cost. Understanding how to deploy, configure, and validate a next-generation firewall, including network segmentation, port assignment, and policy creation, is directly applicable to SOC, network security, and infrastructure roles.

---

## Objective

Deploy a Sophos XG Firewall as a virtual machine within VMware Workstation Pro 17, configure an isolated internal lab network, set up the firewall's LAN and WAN interfaces, complete the Sophos Central registration, and configure and validate two functional firewall rules, starting with a LAN-to-WAN policy allowing internal hosts to reach the internet.

---

## Approach 

**Firewall Deployment**
- Downloaded the Sophos XG Firewall virtual appliance (VMware-compatible `.ovf` package) from the Sophos support portal, creating a Sophos account to access the download
- Imported the `sf_virtual_vm8` image into VMware Workstation Pro 17, naming the VM and specifying a local storage path

**Virtual Network Configuration**
- Opened VMware's Virtual Network Editor and configured **VMnet1** as a Host-Only network on subnet `192.168.181.0/24`, subnet mask `255.255.255.0`
- Disabled the local VMware DHCP service on VMnet1 to allow Sophos to manage all IP addressing on the internal network

**Firewall Interface Configuration**
- Assigned **Network Adapter 1 (Port A / LAN)** to VMnet1 (Host-Only), connecting the firewall's internal interface to the isolated lab network
- Assigned **Network Adapter 2 (Port B / WAN)** to Bridged mode, connecting the firewall's external interface directly to the physical home network for internet access
- Powered on the VM, accepted the Sophos End User License Agreement, and navigated the CLI network configuration menu to assign a static IP (`192.168.181.3`) to Port A; Port B received its IP automatically via DHCP on the bridged network
- Declined IPv6 configuration as it was out of scope for this lab

**Web Admin Console Setup**
- Accessed the Sophos admin interface at `https://192.168.181.3:4444`, bypassed the self-signed certificate warning, and completed the Basic Configuration wizard including setting an admin password
- Applied the mandatory firmware update through the web interface, allowing the VM to restart automatically
- Registered the firewall via **Sophos Central**, completing MFA setup to claim the firewall serial number and access the full management dashboard

**Firewall Policy Configuration**
- Created an **IP Host** object for the internal LAN network in Hosts & Services
- Configured **Policy 1: LAN-to-WAN**, an outbound firewall rule with Source Zone: LAN, Destination Zone: WAN, Services: Any, Action: Accept, with firewall traffic logging enabled and NAT applied
- **Tested the policy** using the Sophos Diagnostics ping tool: successfully pinged `google.com` (8.8.8.8) from the firewall itself, and verified the Log Viewer showed `LAN TO WAN` firewall rule entries with Allowed status, confirming traffic was flowing through the correct policy

---

## Outcome 

- **Fully operational virtualised next-generation firewall deployed:** Sophos XG running as a VM in an isolated lab environment, accessible via web admin console and registered to Sophos Central
- **Network segmentation achieved:** VMnet1 created a clean internal lab network (`192.168.181.0/24`) with the firewall serving as the gateway and sole IP authority via its DHCP service
- **LAN-to-WAN policy confirmed working:** Log Viewer entries showed outbound traffic from `192.168.181.2` to `8.8.8.8` being allowed by the `LAN TO WAN` rule via Port A → Port B, with zero packet loss on the Sophos ping test
- **Practical troubleshooting experience:** Navigated a password acceptance delay during post-update login, identified as a known timing issue and resolved by waiting before retrying, demonstrating patience and systematic troubleshooting under lab conditions
