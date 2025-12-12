## Creating ServerPools
First rename the generic server you enabled in the Lab Prep to DHCP-01  
Next go to the Services tab and enable DHCP  
Change the Start Address of serverPool to 100 in the last octet serverPool is the Default Pool and cannot be removed. You will use this pool for VLAN 1 Management  
### Create a Pool for each of your FacStaff, Student, Lab1, and Lab2 VLANs Default gateway is the router address for that VLAN  
Default gateway is the router address for that VLAN (e.g. FacStaff, Student...)  
Leave DNS at 0.0.0.0  
Start IP address -the first IP that you want to assign (I suggest starting at 20,50, or 100)  
Subnet Mask for that VLAN- get this correct!  
Maximum Users - set this close to the requirements in your Subnet Table  
TFTP leave at 0.0.0.0  
### Test your DHCP Server:
Add a workstation directly to East-Core-Switch on VLAN1  
Workstation should be able to get an IP address from the DHCP server  
May need to use ipconfig /renew to issue a new IP  
### Assigning Helper Addresses
```
config t
interface vlan 100
ip helper-address
```