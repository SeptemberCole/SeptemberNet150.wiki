OSI Model
* Devices
> * Hub: Broadcasts data received to all connected devices. Layer 1.
> * Switch: Uses MAC/Ethernet Addresses to determine packet destinations. Layer 2.
> * Multilayer Switch: Still works at layer 2, but also use IP addresses to make routing decisions. Layer 3.
> * Router: Uses the IP address to make decisions about forwarding packets. Layer 3.
* Addresses/Configurations
> * MAC Address: 12 digit hex code, 48 bits total. First 6 digits/first three octets are the OUI which identifies the manufacturer or vendor.
> * IPv4 Address: 32 bit address, four octets. Network ID and host ID space is determined by the network mask. Private ranges are: 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16
> * Wildcard Mask: Inverse of subnet mask, O means bits must match exactly, 1 means it can vary.

![VLSM Table](<img width="1126" height="528" alt="6-Table3-1" src="https://github.com/user-attachments/assets/a0bd7edc-edd5-4524-9300-bd6069b611c8" />)

Switches and Routers
* Wireless terms
> * SSID: Technical name for a Wi-Fi network.
> * Access Point: Acts as a bridge to connect a device to the network.
> * Channel: Range of frequencies.
> * Wireless Protected Access, a protocol for encrypting Wi-Fi traffic.
> * DHCP: Dynamic Host Configuration Protocol, assigns IP addresses and configuration settings to devices.

Commands
* ipconfig: Displays all current TCP/IP network configuration values and refreshes Dynamic Host Configuration Protocol (DHCP) and Domain Name System (DNS) settings.
* ipconfig /all: Gives more detailed information.
* ping: Sends an ICMP packet to the specified computer.
* tracert: Determines the path taken to a destination, and time between hops.
* nslookup: Queries DNS for information on a domain.

Protocols
* ICMP: Internet Control Message Protocol, communicates success or failure, used in ping and tracert.
* ARP: Broadcasts a request for the MAC address correlated with a specific IP address, sought machine responds directly with its MAC address.
* DHCP: Dynamic Host Configuration Protocol, assigns IP addresses and configuration settings to devices.
* HTTP: Application layer web page protocol.
* RIPv2: Routing Information Protocol, exchange routing information between routers.
* OSPF: Open Shortest Path First, routing protocol like RIPv2
* IGP vs EGP: Internal Gateway Protocols determine routing within a system, External Gateway Protocols determine routing between systems.

Security
* CIA Triad: Confidentiality, Integrity, Availability. 
* Firewall: A security protocol that blocks traffic based on a predetermined set of rules.
* IDS vs IPS: Intrusion Detection Systems monitor for suspicious activity then alert system administrators, while Intrusion Prevention Systems can take action against a threat.