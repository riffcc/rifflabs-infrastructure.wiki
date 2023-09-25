# Physical
Three nodes:
* coheed + cambria - Chatreey AN1 NUC-a-likes.
  * Ryzen 5 3550H (4 cores, 8 threads)
  * 32GiB of DDR4 RAM (coheed), 16GiB (cambria)
  * **Spare**: Corsair P1 1TB NVMe (consumer grade)
  * **Boot**: Samsung 870 EVO 1TB SATA (consumer grade)
  * Single 1gbps Ethernet port each
* creature - ASUS PN62 Core i5 Mini PC
  * i5-10210U (4 cores, 8 threads)
  * 16GiB of DDR4 RAM
  * **Spare**: Kingston KC600 512GB SATA (consumer grade)
  * **Boot**: Samsung SM961 "Opal" MZVKW1T0HMLH-000L7 (prosumer grade)
  * Single 1gbps Ethernet port

# Networking
* Physically wired directly to Ethernet ports on Core Router 1.
* Limited to 1gbps each.

# Software
* Proxmox VE, unmodified
* creature - Media stack
  * MooseFS Pro client, connected to media share
  * Jellyfin running directly on Creature.