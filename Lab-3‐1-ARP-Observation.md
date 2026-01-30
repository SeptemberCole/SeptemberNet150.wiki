Description: Familiarization with the principles of the ARP protocol, and practice using Wireshark.

Conditions: Performed in Kali VM.

Problems Encountered: No major problems were encountered.

Useful Info:
* ARP Cache can be cleared in Linux with "arp -d" or "sudo ip -s -s neigh flush all".
* An ARP ping can be sent in Linux with "arp -a".
* ARP broadcast pings are sent to "ff:ff:ff:ff:ff:ff" as the destination.