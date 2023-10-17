
***
Lab 7-1:
In this lab, we created a working network and observed Layer 3 header changes as packets crossed a network
We also used IP masquerading via PAT.

***
## Config
Run commands as follows
* `Router(config)#ip nat pool champ 216.93.144.10 216.93.144.10 netmask 255.255.255.0`
* `Router(config)#access-list 1 permit 192.168.0.0 0.0.255.255`
* `Router(config)#ip nat inside source list 1 pool champ overload`
* `Router#sh ip nat translations`
### Output
* Should get a table of nat translations
### Progress:
Overall this lab went very well. 