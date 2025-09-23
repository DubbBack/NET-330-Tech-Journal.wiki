<img width="628" height="583" alt="image" src="https://github.com/user-attachments/assets/7d093a54-4010-4aeb-86cf-760b8fa6a81b" />  
<img width="628" height="192" alt="image" src="https://github.com/user-attachments/assets/5652226d-a9f0-464d-90c5-301b881773f5" />  

## Major Steps:  
Configure your group’s MLS (MultiLayer Switch)  
Set hostname to proper name (e.g. “hostname West-MLS”)  
Needs layer 3 (ip routing).  
Command:  
ip routing  

Define appropriate VLANs (no GUI - so need to do from CLI)  
> vlan number: 10  
> vlan name: Clinic  
> vlan number: 20  
> vlan name: Admin  

Create appropriate VLAN interfaces to act as the default gateway for the Distribution Area VLANs  
Commands:  
interface vlan 10  
 ip address 192.168.10.1 255.255.255.0  
 no shutdown  

interface vlan 20  
 ip address 192.168.20.1 255.255.255.0  
 no shutdown  

Configure trunk ports to the edge switches  
Before setting switchport trunk mode, you need to configure the “encapsulation”   
On each trunk port, “switchport trunk encapsulation dot1q”  
This defines how the packets are “tagged” 
Commands:  
interface gig0/1  
 switchport trunk encapsulation dot1q  
 switchport mode trunk 

interface gig0/2  
 switchport trunk encapsulation dot1q  
 switchport mode trunk  
  
Save Configuration  

Configure North and South edge switches  
Set hostname to proper name (e.g. “hostname North-West-Wing-SW”). 
Define appropriate VLANs  
> vlan number: 10  
> vlan name: Clinic  
> vlan number: 20  
> vlan name: Admin  
Assign access ports so that there are interfaces for both VLANs on switch  
Configure Trunk Ports
Save Configuration
Attach PC’s to edge switches
Use Foster workstations booted to Kali
Set the proper IP and Subnet Mask
Deliverable - Clinic PC on North can ping Admin PC on South
Screenshot/Photo
Deliverable - Notes
Any new Cisco configuration commands you learned (e.g. hostname, trunking, adding vlans…)
Any troubleshooting/issues you ran into and how they resolved
Can add to Tech Journal

