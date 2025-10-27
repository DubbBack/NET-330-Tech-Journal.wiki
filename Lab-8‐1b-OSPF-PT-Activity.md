## Configuring OSPF in Packet Tracer: 
To configure OSPF, you need to set all the necessary ip addresses on computers and routers  
Once done, you are ready to configure OSPF  
### What to do:
Enter CLI mode on the router and put it into config mode with (conf t)  
Then put it into the router OSPF configuration with (router ospf 1)  
For each address on the router, advertise the direct connection by entering (network "ip address" "oppositeofmask" area 0)  
- ex. network 10.29.1.0 0.0.0.7 area 0  

How to verify:   
show ip ospf neighbor  
show ip route ospf  
show ip route  