
***
Lab 3-2: MAC OUI and MAC Spoofing
The purpose of this lab was to understand the use of ouis and how some ouis are permanent. There is also a way to spoof your mac address as well. 

***
### Helpful Steps / Info
## OUI:
* First 24 bits of MAC indicate the specific vendor
* [OUI Lookup Site](https://www.wireshark.org/tools/oui-lookup.html)
* Second 24 bits is unique serial assigned by manufacturer
## MAC Spoofing
* Kali has "macchanger" program built in
* `macchanger --help` to see commands on how to use
* `macchanger -s (interface)` to see current/permanent MAC address
* `macchanger -m xx:xx:xx:xx:xx:xx (interface)` to change MAC address

## Progress / Issues:
Overall the lab went very smoothly, it was straightforwards and I had worked with macchanger before. Looking forwards to the next Lab!