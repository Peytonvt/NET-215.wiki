
***
Lab 4-3: Packet Tracer - 2 Router Lab
In todays lab we practiced setting up and configuring a two router lab using rip. 

***
# Helpful Steps / Config:
## Adding another network:
* Add a Cisco 2950-24 switch
* Add PC's (PC5 and PC6)
* Config PC's with PC5 > `30.30.30.105`, PC6 > `30.30.30.106`
* Connect Cabling
* Add a `1841 Router`
* Assign Fa0/0 with `30.30.30.1` and a mask of `255.255.255.0`
* Connect Switches
* Verify ICMP between PC5 and PC6
## Config Routers
* Add Serial Ports
* Save config first
* Using `copy run start`
* Select defaults by using enter
* Make sure to do on both routers
* Add ports by turning off then adding WIC-1T interfaces
* Power back on
## Connecting Routers
* under Router0 config tab
* Config Serial 0/1/0 interface with IP `1.1.1.1` with mask of `255.255.255.252`
* Enable interface
* On Router1 config tab
* Config Serial 0/1/0 with IP `1.1.1.2` and mask of `255.255.255.252`
* Connect routers with serial connection
## Testing Communication:
* PC0 > PC4 should be able to ping
* PC5 > PC6 should be able to ping
* PC0 > PC4 should NOT be able to ping
* in order to fix this head to RIP in router0 and add `1.1.1.0`, `10.10.10.0` and `20.20.20.0`
* Now do the same for router1 but add `30.30.30.0` and `1.1.1.0`
* `copy run start` on both routers
* Everything should be able to ping after a few fast forwards.
## Completion:
Overall this lab was not very difficult and I did not run into any errors, looking forward to the next lab.