

Description: Examining addresses and information captured from pings by Wireshark.

Conditions: Performed in Kali VM.

Problems Encountered: No major problems were encountered.

Useful Info:

* Upon receiving a ping reply, the MAC address of the source will be the Default Gateway unless the pinged address is within the same network.
* The ARP Protocol works by sending out a request to every other device within the LAN asking for the MAC address associated with a specific IP address. The sought device will respond the the searching device with its MAC address.

