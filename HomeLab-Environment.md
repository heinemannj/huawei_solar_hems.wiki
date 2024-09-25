
For a home environment a strong proposal is **KISS** (**Keep it simple, stupid!**), unless you REALLY know what you are doing.
<br>Why overly complicated configuration for a **HomeLab**?

# Network

If your server is plugged into the network it should grab a DHCP address and populate the other information. I strongly recommend either using a static IP, or create a DHCP reservation for this server. You don’t want the IP to change on you. 

Consider rebooting the following devices in order:

ISP router/firewall
Wi-Fi access point(s) or router
Ethernet switch(es)
Thread Border Routers (e.g., Apple TVs, HomePods)
Smart Home Controllers (e.g., Home Assistant, Hubitat, SmartThings, etc.)


## DHCP and DNS

Setting Static IP Address (Recommended)
I would strongly recommend that HAOS be configured to use a static IPv4 address. You can do this by either a DHCP reservation in your router, or set a static IP in the Home Assistant user interface. I would leave IPv6 set to Automatic.

 I suggest using DHCP for your APs, but recommending setting a DHCP reservation. This way you will always know the IP address of your APs. Click Next.

In the left pane click on Settings -> System -> Network. Click on IPv4. 
Change to Static and enter the details. Click Save.
Change the address you are connecting to in your bowser and verify HA is using the new IP.


## LAN

* A **cable** based network (with at least **CAT5e**) and with at least **1 Gbps ethernet switches**,
* for all devices on which LAN ports are reachable.

Note:

* The **most limiting factors** in your home may be the cables running through your walls (especially their **cable length**).
  * Maximum transmission distance for CAT5e at 1 Gbps: **100m**
  * [Cat5 vs. Cat5e vs. Cat6 vs. Cat6a vs. Cat7 vs. Cat8 Ethernet Cables, What Are They?](https://community.fs.com/article/quick-view-ethernet-cables-cat5-cat5e-and-cat6.html)
* Unless you have unusually high bandwidth requirements do not invest in retrofitting your home with CAT6 cabling and >1 Gbps speeds.

## WiFi 5 / WiFi 6 / WiFi 7

* A stable **WLAN mesh with at least WiFi 5** for IoT devices which can't connect via LAN ports.
  * Use **multiple Access Points** (APs) **from the same vendor** that are designed to work together as a mesh. 
* Use **one SSID for both 2.4 GHz and 5 GHz** bands.
* Use at least **WPA2 authentication**.
* Use a **Gigabit Ethernet wired-back haul** between APs. 
* [Mastering Home WiFi: A Guide to Predictive RF Planning](https://www.derekseaman.com/2024/03/mastering-home-wi-fi-a-guide-to-predictive-rf-planning.html)


## Topology - IPv6 mDNS

* Ensure all of your **IoT devices** and all **smart hubs/controllers**, like Home Assistant (HA), are on the **same VLAN** (broadcast domain).
  * Matter relies on IPv6 multicast DNS (mDNS) to advertise services.<br>If multicast is somehow broken on your network, you will likely have BIG random Matter headaches. 
    * Ensure your network gear doesn’t have broken IPv6 multicast, IGMP and MLD support.
  * Do **not isolate** with firewalls (**Keep it simple, stupid!**). 

## Matter and Thread

For a detailed guidances about Matter and Thread, check out [Derek Seaman's Tech Blog](https://www.derekseaman.com/):

* [Part 1: Smart Home Matter and Thread Deep Dive](https://www.derekseaman.com/2023/10/part-1-smart-home-matter-and-thread-deep-dive.html)
* [Part 2: Smart Home Matter and Thread Deep Dive](https://www.derekseaman.com/2023/10/part-2-smart-home-matter-and-thread-deep-dive.html)
* [Part 3: Smart Home Matter and Thread Deep Dive](https://www.derekseaman.com/2023/10/part-3-smart-home-matter-and-thread-deep-dive.html)


# Mini PC server

If you’re **thinking long-term** and want a device that’s both **compact** and **powerful**, a **Mini PC** might be your pick.

Here’s a quick rundown:

* **Versatility**: Mini PCs offers a range of configurations, from energy-efficient quad-core models to 8C/16T powerhouses. This means you can pick one that fits your needs and budget.
  * More powerful hardware will result in faster performance. If you plan on running several Home Assistant (HA) integrations and add-ons (e.g. EMHASS, ...) , you’ll benefit from a machine that can handle the load without lagging.
  * Your HA will likely grow, so choose hardware that can accommodate future expansions.
  * Tech evolves rapidly. Investing in hardware that exceeds the minimum requirements ensures your system can handle future updates and new features.

* **Expandability**: Unlike the Raspberry Pi and Odroid-N2, Mini PCs allows for upgrades. Whether it’s RAM or storage, you can expand as your HA setup grows.
  * More RAM means your system can handle more tasks simultaneously. This is particularly useful if you’re planning to run data-intensive HA add-ons (e.g. databases, media servers, EMHASS, ...).

* **Connectivity**: With multiple USB ports, HDMI outputs and GigaBit Ethernet, WiFi and Bluetooth, Mini PCs ensures you’re always connected.


Notes:

* A **Raspberry Pi 5** with a maximum of 8GB RAM, case, power supply and external SSD storage is **more expensive, but much less performant**.
* I've **moved from a Raspberry Pi 4b** with 8 GB RAM and [external SSD boot](https://community.home-assistant.io/t/installing-home-assistant-on-a-rpi-4b-with-ssd-boot/230948) **for good reasons**.
* **SD cards** in general are not reliable and they are just asking for trouble.<br>Use a SSD or NVMe drive! Your poor SD card WILL **die at some point**. 


## Bare metal

If you are new to Home Assistant (HA), not super nerdy, and just want a super reliable and easy to use appliance, then don’t go the PROXMOX VE route.
<br>Just grab a cheap [mini/ultra-mini PC](https://www.derekseaman.com/2023/04/hands-on-beelink-mini-pcs-for-proxmox-home-assistant-and-plex.html) and run Home Assistant OS (HAOS) on it [bare metal](https://www.home-assistant.io/installation) and be done with it.

|Model|Specification|DDR4|SSD|Price<br><sup>09/2024|
| --- | --- | --- | --- | --- |
|[Beelink Mini S12 Pro](https://www.bee-link.com/en-de/products/beelink-mini-s12-pro-n100)|Intel 12th Gen N100<br><sup>4C/4T up to 3.4GHz|16GB<br><sup>Single Channel|500GB|190€|
||[Upgradeable to](https://xdaforums.com/t/beelink-mini-s12-and-mini-s12-pro-review-budget-mini-pcs-that-checked-all-the-boxes.4562923/)|<sub>32GB-DDR4-3200</sub><br><sub>&nbsp;</sub><br><sup>&nbsp;|<sup>&nbsp;</sup><br><sub>1 x 2TB M.2 2280 PCIe x1 SSD</sub><br><sup>1 x 2TB 2.5-inch SATA III HDD/SSD||

![image](https://github.com/user-attachments/assets/6d398478-ee76-40b4-bd65-afd1d1543e97)

![image](https://github.com/user-attachments/assets/2c417a4e-228b-4fa1-9294-eaf50644f3ad)

![image](https://github.com/user-attachments/assets/39f59f45-423a-4e30-a88b-178bf21c4002)


## PROXMOX VE powerhouse

But if you know you want [HAOS as a Virtual Machine (VM)](https://www.home-assistant.io/installation/alternative), potentially do Linux containers (LXC) down the road, [PROXMOX VE](https://www.proxmox.com/en/) is a great (and free) option. Even though HA can do backups, being able to do a whole **HAOS VM snapshot at the hypervisor level** can be great **for roll-back** from failed upgrades or “oh crap” mistakes.

The HAOS installation under Proxmox VE is properly [documented](https://github.com/tteck/Proxmox/blob/main/USER_SUBMITTED_GUIDES.md) and fully automated by the usage of the awesome [tteck Proxmox VE Helper-Scripts](https://tteck.github.io/Proxmox/).

These [Proxmox VE Helper-Scripts](https://github.com/tteck/Proxmox) empower users to create a Linux container or virtual machine interactively, providing choices for both simple and advanced configurations. The basic setup adheres to default settings, while the advanced setup gives users the ability to customize these defaults.

[Derek Seaman's Tech Blog](https://www.derekseaman.com/) provide the most complete and **easy installation procedure for** both: [PROXMOX VE and HAOS](https://www.derekseaman.com/2023/10/home-assistant-proxmox-ve-8-0-quick-start-guide-2.html)

[PROXMOX VE System Requirements](https://www.proxmox.com/en/proxmox-virtual-environment/requirements) and **Storage Recommendations**:
* CPU: **Intel EMT64 or AMD64**.
* **Intel VT/AMD-V capable CPU/Mainboard flag** (for KVM full virtualization support).
* Memory, minimum 2 GB RAM for OS and Proxmox VE services. Plus designated memory for guests.
  * With only 16 GB RAM you will reach your limits quickly.
  * By thinking long term **at least 32 GB RAM**, better **64 GB RAM will protect your invest**.
* **Fast internal storage**, best results with M.2 PCIe Gen4 NVMe and SATA SSD disks.
  * **OS** and **VM** storage:
    * **Dedicated and single NVMe SSD disk** (M.2 PCIe Gen4, up to 5000MB/s) with at least 1 TB, **2 TB will protect your invest**.
    * Use the EXT4 (default) filesystem with LVM-thin (also default).
  * **Backup** storage:
    * **Dedicated SATA SSD** disk with at least 1 TB, **2 TB will protect your invest**.
    * Network Attached Storage (NAS) is also possible.
    * Use PROXMOXs built-in backup to do nightly backups of all VMs and LXCs.
* **Gbit NIC**
  * Additional NICs depending on the preferred storage technology and cluster setup.
  * 10 Gbit and higher is also supported.
* For **PCI(e) and USB passthrough** a **CPU with VT-d/AMD-d CPU flag** is needed.
  * **WiFi** passthrough **to HAOS VM** is supported.
  * **Homematic IP RF-USB-Stick** passthrough **to RaspberryMatic VM** is supported.

Notes:

* **After setting up** PROXMOX VE and deploying your HA VM, **you'll never want to open your Mini PC case again**.
* Especially **not touching the internal NVMe SSD** where all VM disks and Container volumes are stored.
* **Do the needful before starting** your PROXMOX VE journey!
<br>

|Model|Specification|DDR4|SSD|Use|Price<br><sup>09/2024|
| --- | --- | --- | --- | --- | --- |
|[Beelink SER5 MAX Mini PC](https://www.bee-link.com/en-de/collections/mini-pc/products/beelink-ser5-max-5800h)|**AMD Ryzen 7 5800H**<br><sup>8C/16T up to 4.4GHz|16GB|1TB|21%<br><sup>&nbsp;</sup>|380€|
|Crucial RAM CT2K32G4SFD832A (2x32GB)<br><sup>Laptop RAM Kit|DDR4 3200MHz CL22<br><sup>2933MHz or 2666MHz|64GB|||120€|
|Crucial P3 Plus 2TB<br><sup>CT2000P3PSSD801|M.2 PCIe Gen4 NVMe<br><sup>Up to 5000MB/s||2TB<br><sup>internal NVMe||120€|
|Crucial BX500 SATA SSD 2TB<br><sup>CT2000BX500SSD101|2.5 Inch SATA SSD<br><sup>Up to 540MB/s||2TB<br><sup>internal SATA||125€|
|ORICO M.2 NVMe SSD Enclosure<br><sup>for NVMe M-Key/M+B Key SSD 2230/2242/2260/2280</sup><br><sup>Upgraded M2 SSD Enclosure Made of Aluminium</sup>|USB-C PCIe Adapter<br><sup>10 Gbps USB3.2 Gen2||||25€|
|**Total**|RAM<br>local-lvm<br><sup>/dev/nvme0n1</sup><br>/backup<br><sup>/dev/sda</sup><br>???<br><sup>/dev/sdb</sup>|**64GB**<br>&nbsp;<br><sup>&nbsp;</sup><br>&nbsp;<br><sup>&nbsp;</sup><br>&nbsp;<br><sup>&nbsp;</sup>|&nbsp;<br>**2TB**<br><sup>internal NVMe</sup><br>**2TB**<br><sup>internal SATA</sup><br>**1TB**<br><sup>external SSD</sup>|52%<br>11%<br><sup>&nbsp;</sup><br>44%<br><sup>&nbsp;</sup><br>???<br><sup>&nbsp;</sup>|**770€**|

![image](https://github.com/user-attachments/assets/788f64e0-8f23-4936-b78b-2465ab9443a5)

![image](https://github.com/user-attachments/assets/9dfb51af-c983-4714-bbf0-1f751ceb5920)

![image](https://github.com/user-attachments/assets/a7a796e1-8b0f-492b-9c35-d1307d453617)

![image](https://github.com/user-attachments/assets/2033bca0-604a-47aa-a37f-3b81bf143451)

![image](https://github.com/user-attachments/assets/24d90680-ed5f-4c09-9f84-d83420cf193f)

### Cheaper alternatives

[Mini-PCs that support PROXMOX VE](https://www.derekseaman.com/2023/04/hands-on-beelink-mini-pcs-for-proxmox-home-assistant-and-plex.html) and can run a variety of workloads without breaking a sweat.<br>All are power efficient.

Notes:
* Beelink's entry level model with the `Intel 12th Gen N100 CPU` is fine for Proxmox, HAOS VM, Plex Server LXC and a couple of more LXCs. 
* If you really want a solid HomeLab that can be pushed even harder, the `SER5 MAX` models with the `AMD Ryzen 7 5800H CPU` offers a substantial upgrade in all areas.
* Consider to upgrade at least with an internal 2.5 Inch SATA SSD as dedicated backup storage and much RAM as possible.
<br>

|Model|Specification|DDR4|SSD|Price<br><sup>09/2024|
| --- | --- | --- | --- | --- |
|[Beelink Mini S12 Pro](https://www.bee-link.com/en-de/products/beelink-mini-s12-pro-n100)|Intel 12th Gen N100<br><sup>4C/4T up to 3.4GHz|16GB<br><sup>Single Channel|500GB|190€|
||[Upgradeable to](https://xdaforums.com/t/beelink-mini-s12-and-mini-s12-pro-review-budget-mini-pcs-that-checked-all-the-boxes.4562923/)|<sub>32GB-DDR4-3200</sub>|<sup>&nbsp;</sup>|<sub>55€</sub>|
|**Total**|RAM<br>local-lvm<br><sup>/dev/nvme0n1</sup>|**32GB**<br>&nbsp;<br><sup>&nbsp;</sup>|&nbsp;<br>**500GB**<br><sup>internal NVMe</sup>|**245€**|
||||
|[Beelink Mini S12 Pro](https://www.bee-link.com/en-de/products/beelink-mini-s12-pro-n100)|Intel 12th Gen N100<br><sup>4C/4T up to 3.4GHz|16GB<br><sup>Single Channel|500GB|190€|
||[Upgradeable to](https://xdaforums.com/t/beelink-mini-s12-and-mini-s12-pro-review-budget-mini-pcs-that-checked-all-the-boxes.4562923/)|<sub>32GB-DDR4-3200</sub><br><sub>&nbsp;</sub>|<sup>&nbsp;</sup><br><sub>1 x 1TB M.2 2280 PCIe x1 SSD</sub>|<sub>55€</sub><br><sub>70€</sub>|
|**Total**|RAM<br>local-lvm<br><sup>/dev/nvme0n1</sup>|**32GB**<br>&nbsp;<br><sup>&nbsp;</sup>|&nbsp;<br>**1TB**<br><sup>internal NVMe</sup>|**315€**|
||||
|[Beelink Mini S12 Pro](https://www.bee-link.com/en-de/products/beelink-mini-s12-pro-n100)|Intel 12th Gen N100<br><sup>4C/4T up to 3.4GHz|16GB<br><sup>Single Channel|500GB|190€|
||[Upgradeable to](https://xdaforums.com/t/beelink-mini-s12-and-mini-s12-pro-review-budget-mini-pcs-that-checked-all-the-boxes.4562923/)|<sub>32GB-DDR4-3200</sub><br><sub>&nbsp;</sub><br><sup>&nbsp;|<sup>&nbsp;</sup><br><sub>1 x 2TB M.2 2280 PCIe x1 SSD</sub><br><sup>1 x 2TB 2.5-inch SATA III HDD/SSD|<sub>55€</sub><br><sub>120€</sub><br><sup>125€|
|ORICO M.2 NVMe SSD Enclosure<br><sup>for NVMe M-Key/M+B Key SSD 2230/2242/2260/2280</sup><br><sup>Upgraded M2 SSD Enclosure Made of Aluminium</sup>|USB-C PCIe Adapter<br><sup>10 Gbps USB3.2 Gen2|||25€|
|**Total**|RAM<br>local-lvm<br><sup>/dev/nvme0n1</sup><br>/backup<br><sup>/dev/sda</sup><br>???<br><sup>/dev/sdb</sup>|**32GB**<br>&nbsp;<br><sup>&nbsp;</sup><br>&nbsp;<br><sup>&nbsp;</sup><br>&nbsp;<br><sup>&nbsp;</sup>|&nbsp;<br>**2TB**<br><sup>internal NVMe</sup><br>**2TB**<br><sup>internal SATA</sup><br>**500GB**<br><sup>external SSD</sup>|**515€**|
||||
|[Beelink SER5 MAX Mini PC](https://www.bee-link.com/en-de/collections/mini-pc/products/beelink-ser5-max-5800h)|AMD Ryzen 7 5800H<br><sup>8C/16T up tp 4.4 GHz|16GB|500GB|320€|
|[Beelink SER5 MAX Mini PC](https://www.bee-link.com/en-de/collections/mini-pc/products/beelink-ser5-max-5800h)|AMD Ryzen 7 5800H<br><sup>8C/16T up to 4,4 GHz|32GB|1TB|400€|

# Home Assistant

For the most turnkey solution you want Home Assistant OS (**HAOS**) on [bare metal](#bare-metal) **or** as a [VM on PROXMOX VE](#proxmox-ve-powerhouse):

* **Easiest** method
* Full HA **experience**
* OS is **fully managed**
* Many **pre-built** install images

For much more detailed guidance about **Setup, Backups and Restores**, check out [Derek Seaman's Tech Blog](https://www.derekseaman.com/):

* [Getting Started Guide](https://www.derekseaman.com/2023/03/home-assistant-pt-1-getting-started-guide.html)
* [Ultimate Backup Guide](https://www.derekseaman.com/2023/06/home-assistant-the-ultimate-backup-guide.html)
* [Ultimate Restore Guide](https://www.derekseaman.com/2023/04/home-assistant-pt-3-restoring-your-configuration.html)

Setting Static IP Address (Recommended)
I would strongly recommend that HAOS be configured to use a static IPv4 address. You can do this by either a DHCP reservation in your router, or set a static IP in the Home Assistant user interface. I would leave IPv6 set to Automatic.

In the left pane click on Settings -> System -> Network. Click on IPv4. 
Change to Static and enter the details. Click Save.
Change the address you are connecting to in your bowser and verify HA is using the new IP.