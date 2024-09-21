# Server Hardware

Depending on your budget and performance requirements, you have a variety of choices.

If you are new to Home Assistant, not super nerdy, and just want a super reliable and easy to use “appliance”, then don’t go the Proxmox VE route. Just grab a cheap used mini/ultra-mini PC and run Home Assistant OS on it “bare metal” and be done with it.

But if you know you want HAOS as a VM, potentially do LXC containers down the road, Proxmox VE is a great (and free) option. Even though Home Assistant can do backups, being able to do a whole HAOS VM snapshot at the hypervisor level can be great for roll-back from failed upgrades or “oh crap” mistakes.

[Home Assistant: Proxmox VE 8.2 Quick Start Guide](https://www.derekseaman.com/2023/10/home-assistant-proxmox-ve-8-0-quick-start-guide-2.html)

https://tteck.github.io/Proxmox/

https://github.com/tteck/Proxmox/blob/main/USER_SUBMITTED_GUIDES.md

https://www.home-assistant.io/installation

https://www.influxdata.com/blog/home-assistant-hardware-requirements-and-recommendations/

## Powerhouse mini-PC for Proxmox

Beelink SER5 MAX Mini PC

- AMD Ryzen 7 5800H, 8 Cores, 16 Threads up to 4,4 GHz
- 64 GB RAM, Crucial RAM CT2K32G4SFD832A (2x32GB), DDR4 3200MHz CL22 (2933MHz oder 2666MHz), Laptop Arbeitsspeicher Kit
- 2TB SSD (internal), Crucial P3 Plus 2TB M.2 PCIe Gen4 NVMe Interne SSD - Bis zu 5000MB/s, CT2000P3PSSD801
- 2TB SSD (internal), Crucial BX500 3D NAND SATA 2,5 Zoll, Bis zu 540MB/s, CT2000BX500SSD1
- 1TB SSD (external), ORICO M.2 NVMe SSD Gehäuse auf USB-C PCIe Adapter 10 Gbps USB3.2 Gen2 für NVMe M-Key/M+B Key SSD 2230/2242/2260/2280, Upgraded M2 SSD Gehäuse aus Aluminium (Kühlweste, UASP, Trim, SMART, 4TB)-M232SV
- 4K@60Hz bis zu 3 Bildschirme (HDMI/DP/Type-C)
- BT5.2
- LAN 1000M
- Wi-Fi6

## Cheaper alternatives

* [Mini-PCs that support Proxmox](https://www.derekseaman.com/2023/04/hands-on-beelink-mini-pcs-for-proxmox-home-assistant-and-plex.html) and can run a variety of workloads without breaking a sweat.
* All are highly power efficient.

|Model|Processor|DDR4|SSD|Price 09/2024|
| --- | --- | --- | --- | --- |
|Beelink Mini S12 Pro|Intel 12th Gen N100 (4C/4T up to 3.4GHz)|16 GB|500 GB|208€|
|Beelink SEi12 Pro|Intel Core i5-12450H (8C/12T up to 4.4 GHz)|16GB|500 GB|380€|
|Beelink SER5 Pro Mini PC|AMD Ryzen 7 5800H (8C/16T up tp 4.4 GHz)|16 GB|500 GB|319€|
|Beelink SER5 MAX Mini PC|AMD Ryzen 7 5800H (8C/16T up to 4,4 GHz|32 GB|1 TB|430€|
