
***
Lab 4-2: Packet Tracer - Single Router Lab
In this assignment, we practiced creating two networks and allowed them to communicate through a single router. 

***
# Config / Steps:
## Network `10.10.10.0`:
* First assign default gateway of `10.10.10.1` for the four pcs
* Then add an additional `2950-24 switch` and connect PC4 to that switch as well
* Configure PC4 with `10.10.10.104` and set mask and gateway to same as other pcs.
* Connect switches with crossover
* PCs should now be able to ping each other.
## Network `20.20.20.0`:
* Add an `1841 router` above the two switches
* Connect cables on ports 0 and 1 
* Remove crossover cable
* Reassign IP's to `20.20.20.0` for the new network
* Turn router interfaces to `on`
## Progress:
Overall this lab went very smoothly, and I encountered no real issues so far. 

