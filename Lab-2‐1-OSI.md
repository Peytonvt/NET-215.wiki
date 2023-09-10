***
Assignment: Lab 2-1: OSI Observation Capture

This lab involved examining ping requests and replies within Wireshark, in order to explore header information.
# Helpful information (Wireshark)
* Know the diffirences betweenn ICMP, UDP, and TCP. Headers will change to reflect type of protocol.
## Finding MAC Addresses:
### Observing Pinging the default gateway:
* acquire default gateway using ipconfig /all
* start packet capture on wireshark
* ping default gateway
* observe packets and stop capture when ping completes.
### Inspecting Results
* Click on ethernet header
* Find Source and Destination Addresses
* Source and Destination MAC's = NIC MAC's
## Pinging outside LAN
* Repeat steps above, 
* Instead of inspecting Ethernet header inspect IPv4
* Source and Destination IP's correspond to MAC's 
## Inspecting headers for more information
* Identify field information
* What fields corespond with what data?
* EtherType = next layers header type
* Protocol Field - next layers header protocol type
* First 6 bytes indicate destination MAC

### Helpful Terms:
* `ping, used to test connection to a domain`
* `MAC, a unique address used to identify hardware`
* `Header, a block of data containing information or instructions`






 