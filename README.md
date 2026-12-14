# azure-secure-vnet-firewall-lab
Hands-on Microsoft Azure networking lab featuring cross-region VNet Peering, Azure Bastion, NSG rules, and Azure Firewall DNAT routing to a private Nginx VM.
# Secure Web Application Architecture on Microsoft Azure (VNet, Bastion & Firewall DNAT)

A hands-on cloud networking project demonstrating how to host an Nginx web server inside a private Azure Virtual Network without exposing the Virtual Machine directly to the public internet.

## Architecture Overview
- **Secure Admin Access (Azure Bastion):** Used browser-based SSH over port 22 via Azure Bastion (`Basic` SKU) to configure the Linux VM privately without public SSH exposure.
- **Cross-Region Networking (VNet Peering):** Linked two Virtual Networks across **Central India** (Firewall hub) and **India South Central** (Web workload) using VNet Peering.
- **Traffic Filtering & Port Translation (Azure Firewall DNAT):** Configured a Destination NAT (DNAT) rule on the Azure Firewall Policy to forward incoming public traffic on **port `4000`** to the VM's private IP on **port `80`**.
- **Subnet/NIC Security (NSG):** Restricted inbound traffic on the VM's Network Security Group (`ngnix-web1-nsg`) to allow only required HTTP (`80`) and SSH (`22`) traffic.

## Azure Services Used
- **Compute:** Azure Virtual Machine (`Standard_B2ats_v2`, Ubuntu 24.04 LTS)
- **Networking:** Virtual Networks (VNet), Subnets, VNet Peering, Public IP Addresses
- **Security:** Azure Firewall (Standard) + Firewall Policy (DNAT Rules), Azure Bastion, Network Security Groups (NSG)
- **Web Server:** Nginx

## Step-by-Step Implementation
1. **Virtual Networks & Subnets:** Provisioned isolated Virtual Networks with dedicated subnets for the web workload, `AzureBastionSubnet`, and `AzureFirewallSubnet`.
2. **Private VM & Nginx Setup:** Deployed an Ubuntu VM (`ngnix-web1`), connected securely via Azure Bastion, installed Nginx, and hosted a custom HTML page in `/var/www/html/index.html`.
3. **VNet Peering:** Established bidirectional VNet peering between the Firewall VNet (`Central India`) and the VM VNet (`India South Central`).
4. **Firewall DNAT & NSG Rules:**
   - Added an inbound NSG rule allowing TCP port `80` on the VM.
   - Created a DNAT rule mapping `<Firewall-Public-IP>:4000` (TCP) → `<VM-Private-IP>:80`.
5. **Verification:** Accessed `http://<Firewall-Public-IP>:4000` in a web browser and confirmed traffic routed cleanly through the firewall to the private Nginx server.

## Real-World Troubleshooting & Key Learnings
- **VM Architecture vs. SKU Compatibility:** Resolved VM size selection errors by aligning x64 vs. Arm64 OS images with compatible B-series SKUs (`B2ats_v2` / `B2pts_v2`).
- **Cross-Region Routing:** Diagnosed traffic drops between the Firewall and VM by connecting separate regional VNets with VNet Peering and targeting the VM's private IP (`172.16.0.4`) in the DNAT translated address.
- **Cloud Cost Management (FinOps):** Verified that dedicated Azure Bastion and Azure Firewall resources bill hourly until deleted, and cleaned up the Resource Group immediately after validation.

## Screenshots
- Architecture Diagram: `screenshots/1-architecture-diagram.png`
- Firewall DNAT Configuration: `screenshots/2-firewall-dnat-rule.png`
- Live Browser Verification: `screenshots/3-live-output.png`
